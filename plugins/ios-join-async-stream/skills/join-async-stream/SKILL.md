---
name: join-async-stream
description: This skill should be used when the user asks to "join async streams", "combine async streams", "merge two streams", "map data from two streams", "combine latest streams", "join repository streams", or when implementing a pattern that combines multiple AsyncStream sources into a single mapped output stream.
---

# Join Async Streams

Combine multiple `AsyncStream` sources into a single mapped output stream using the `combineLatest` pattern. This is the standard approach for joining data from two or more async sources (e.g., a repository stream and a store stream) and producing a unified, transformed stream.

## When to Use

- Joining data from two async sources (e.g., a repository and a store) into a single stream
- Mapping or enriching models by combining streams of related data
- Producing a reactive stream that updates whenever either source emits a new value

**When not to use:** to correlate two sources whose producers you own — first check the write order (see [Don't Join What You Can Order](#dont-join-what-you-can-order)).

## Where Joins Live

Joins live in a **use case** (`Get<Thing>StreamUseCase` — a `callAsFunction()` that returns the joined, mapped output stream), never in a ViewModel. The ViewModel consumes exactly one stream and maps each emission to view state; when it needs data from two sources, the use case joins them first:

```swift
@Mocked
protocol GetMappedModelsStreamUseCase: Sendable {
    func callAsFunction() async throws -> AsyncStream<[MappedModel]>
}
```

The `Default` implementation injects both repositories/stores and applies the pattern below.

## Don't Join What You Can Order

Before joining (or polling) to correlate a signal stream with the record it announces, check the producers. If the signal is emitted before the record is written, fix the write order at the producer — record first, then signal — and the join collapses to a single read on the signal. A poll/sleep/deadline loop in a consumer waiting for the second source to catch up is the smell that the producers' write order is wrong; fix it there, not in the join.

## Re-sourcing a Join

When a join's sources change (a new store, a new repository), keep its merge, order and dedupe logic verbatim; only the source types and wiring change. A logic change is a separate decision, named as before → after.

## Pattern

```swift
let sourceStreamA = await repositoryA.stream(replayCurrentValue: true)
let sourceStreamB = await storeB.stream(replayCurrentValue: true)
let (stream, continuation) = AsyncStream<[MappedModel]>.makeStream(
    bufferingPolicy: .bufferingNewest(1)   // a state stream: a slow consumer gets the latest join
)
let task = Task {
    for await (itemsA, itemsB) in combineLatest(sourceStreamA, sourceStreamB) {
        continuation.yield(
            itemsA.map { item in
                MappedModel(
                    source: item,
                    derivedValue: itemsB.contains(item.id)
                )
            }
        )
    }
    guard !Task.isCancelled else { return }   // cancellation also ends the loop; it is not a source end
    continuation.finish()
}
continuation.onTermination = { _ in task.cancel() }
return stream
```

## Key Implementation Details

1. **Create the output stream** using `AsyncStream<T>.makeStream()` to get a `(stream, continuation)` pair. A join emits state, so buffer `.bufferingNewest(1)`; keep `.unbounded` only for an event stream that must not drop.
2. **Wrap the `for await` loop in a `Task`** so the combination runs concurrently.
3. **Use `combineLatest`** to receive the latest values from both streams whenever either emits.
4. **Call `continuation.yield(...)`** inside the loop to push each mapped result downstream.
5. **Guard cancellation after the loop:** `guard !Task.isCancelled else { return }`. A cancelled task came from `onTermination`, so the consumer is gone; only a real source end reaches `finish()` or any end-of-stream value.
6. **Call `continuation.finish()`** after the guard to signal stream completion.
7. **Set `continuation.onTermination`** to cancel the task when the consumer stops listening — this prevents leaked tasks.
8. **Return the stream**, not the continuation.

## Replay Behavior

When calling `.stream(replayCurrentValue: true)` on a source, the stream immediately emits the current cached value. This ensures the combined stream produces an initial value without waiting for a live update. Use this on sources where the current state matters at subscription time (e.g., a repository with cached data).

## Initial Values with `chain`

`combineLatest` waits for every source to emit once. When a source has no replay and may not have emitted yet, prepend an initial value with `chain` so the join starts immediately:

```swift
for await (item, liked) in combineLatest(
    itemStream,
    chain(
        AsyncStream { $0.yield(LikedState(isLiked: false)); $0.finish() },
        likedStream
    )
) {
    // liked is the initial value until the real stream emits
}
```

> `combineLatest` and `chain` come from `swift-async-algorithms`. Add it to `Package.swift` if not already present.

## Checklist

- [ ] Both source streams are `await`-ed before use
- [ ] `AsyncStream<T>.makeStream()` is used to create the output
- [ ] The output stream buffers `.bufferingNewest(1)` (state), or `.unbounded` only for events that must not drop
- [ ] `combineLatest` is used inside a `Task { ... }` block
- [ ] `guard !Task.isCancelled else { return }` follows the `for await` loop
- [ ] `continuation.finish()` is called after the `for await` loop
- [ ] `continuation.onTermination` cancels the task
- [ ] The returned type is `AsyncStream<T>`, not the continuation
