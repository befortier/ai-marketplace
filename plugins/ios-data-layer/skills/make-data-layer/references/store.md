# Store (AsyncStream)

Actor-based in-memory stores that publish domain models via `AsyncStream`. Thread-safe by design — no locks or queues needed.

## Contents
- Core Shape
- Store Contract — the only members a store has
- Streams and Events — buffering policy, events as streams
- Fallible Stores Throw
- Persistent Store Rules
- Storage Roots Are Injected — `UserDefaults`, files, caches
- Package Dependency
- Where It Lives / Naming / Rules
- Testing

## Core Shape

```swift
@Mocked
public protocol PointPassStore: AnyObject, Sendable {
    func upsert(_ model: PointPassLanding) async
    func stream(replayCurrentValue: Bool) async -> AsyncStream<PointPassLanding?>
    func removeAll() async
}

public actor InMemoryPointPassStore: PointPassStore {
    private var currentValue: PointPassLanding?
    private var continuations: [UUID: AsyncStream<PointPassLanding?>.Continuation] = [:]

    public init() {}

    public func upsert(_ model: PointPassLanding) {
        currentValue = model
        for continuation in continuations.values {
            continuation.yield(model)
        }
    }

    public func stream(replayCurrentValue: Bool) -> AsyncStream<PointPassLanding?> {
        let id = UUID()
        let (stream, continuation) = AsyncStream.makeStream(
            of: PointPassLanding?.self,
            bufferingPolicy: .bufferingNewest(1)
        )

        continuations[id] = continuation

        if replayCurrentValue {
            continuation.yield(currentValue)
        }

        continuation.onTermination = { [weak self] _ in
            Task { [weak self] in
                await self?.removeContinuation(id)
            }
        }

        return stream
    }

    public func removeAll() {
        currentValue = nil
        for continuation in continuations.values {
            continuation.yield(nil)
        }
    }

    private func removeContinuation(_ id: UUID) {
        continuations.removeValue(forKey: id)
    }

    deinit {
        for continuation in continuations.values {
            continuation.finish()
        }
    }
}
```

## Store Contract

A store holds raw, thread-safe data and streams it. Its protocol has only these members: streams (state, and `events()` for events) and one method per named change.

```swift
@Mocked
public protocol RewardClaimStore: AnyObject, Sendable {
    // Read: streams of state or events
    func stream(replayCurrentValue: Bool) async -> AsyncStream<[Reward.ID: RewardClaimState]>
    // Write: one method per named change
    func upsert(_ states: [Reward.ID: RewardClaimState]) async
    func markClaimed(id: Reward.ID) async throws   // returns `Bool` when the change can be a no-op (see Persistent Store Rules)
    func removeAll() async
}
```

- **Nothing else.** A store does not log or record analytics, poll, show UX, or hold a repository, a service or another store. Repositories own stores and services, never the reverse. Use cases record analytics; the view decides UX.
- **Mutation lives in the store.** The stored state is plain data with no `mutating` funcs. Each change is a named store method.
- **An unknown id throws** a typed error, never a silent no-op:

```swift
public func markClaimed(id: Reward.ID) throws {
    guard states[id] != nil else { throw RewardClaimStoreError.unknownID(id) }
    states[id] = .claimed
    yieldCurrentStates()
}
```

## Streams and Events

- **Say the buffering policy.** A state stream (the latest value wins) uses `.bufferingNewest(1)`. An event stream whose consumers must see every event uses `.unbounded`.
- **Events are an `AsyncStream`, never stored closures** (`var onEvent: ((Event) -> Void)?`). An event is a struct with an `id` and a lifecycle enum:

```swift
public struct RewardClaimEvent: Sendable, Hashable {
    public let id: Reward.ID
    public let phase: Phase

    public enum Phase: Sendable, Hashable {
        case started
        case claimed
        case failed(RewardClaimError)
    }
}

// On the store; built with `.unbounded`
func events() async -> AsyncStream<RewardClaimEvent>
```

## Fallible Stores Throw

A store whose backing can fail to open (a database, a file) throws from its accessors — never swallow an open error into an empty stream:

```swift
// Don't — an open failure becomes silence
func activeItemsStream() async -> AsyncStream<[Item]> {
    guard let realm = try? openRealm() else {
        return AsyncStream { $0.finish() }
    }
    ...
}

// Do — the getter throws; the caller renders failure
func activeItemsStream() async throws -> AsyncStream<[Item]>
```

## Persistent Store Rules

- **Actor-isolated end to end.** No `nonisolated` mutation paths, no implicitly-unwrapped snapshots captured outside the actor.
- **Mutations report whether they transitioned.** A mutation that may be a no-op returns whether it actually changed state, so callers can act exactly once on a real transition:

```swift
@discardableResult
func markSeen(_ ids: Set<Item.ID>) async throws -> Bool   // true iff something changed
```

- **Record ↔ model conversion lives in a two-way mapper** — see [record-mapping.md](record-mapping.md).

## Storage Roots Are Injected

A type never names `UserDefaults.standard` or `FileManager.default`; it takes the root by injection, so tests get isolated state. Only the injection site (the app's composition code) passes `.standard` / `.default`:

```swift
// Don't — a global root inside the type; tests share real state
let claimed = UserDefaults.standard.stringArray(forKey: "claimedRewardIDs")

// Do — the store takes the root
public init(defaults: UserDefaults) { self.defaults = defaults }

// Test — an isolated suite per run
let defaults = try #require(UserDefaults(suiteName: UUID().uuidString))
```

- **File access goes through an injected file-system protocol**, or a `<Thing>FileStore` that owns its directory and exposes intent (`fileStore.removeAll()`). A use case never builds paths or matches file names.
- **Caches go in files, not `UserDefaults`.**

## Package Dependency

Add `swift-async-algorithms` to `Package.swift` when a `Get<Thing>StreamUseCase` joins stores. It provides `combineLatest` and `chain`. The join lives in that use case, never in a ViewModel — see the `ios-join-async-stream` skill.

```swift
// Package.swift
.package(url: "https://github.com/apple/swift-async-algorithms", from: "1.0.0")

// Target dependency
.product(name: "AsyncAlgorithms", package: "swift-async-algorithms")
```

## Where It Lives

```
Store/
├── <Domain>Store.swift              (protocol)
└── InMemory<Domain>Store.swift      (actor implementation)
```

## Naming

| Protocol | Implementation |
|----------|---------------|
| `<Domain>Store` | `InMemory<Domain>Store` |

Name any type that holds state `<Thing>Store`, never `Manifest`, `InFlight` or `Held…`. The property is `<thing>Store`.

## Rules

| Rule | Why |
|------|-----|
| `actor` implementation, for in-memory state with continuations | Thread-safe without manual synchronization |
| `struct` when the store only wraps an injected thread-safe root (`UserDefaults`, a file-system protocol) | No state to isolate; an actor adds hops for nothing |
| `@Mocked` protocol | Auto-generates test mocks |
| `AsyncStream.makeStream(of:)` | Synchronous access to stream + continuation |
| Stores domain models, not DTOs | Consumers shouldn't know about wire format |
| `replayCurrentValue` parameter | Lets new subscribers get current state immediately |
| Clean up continuations on termination + deinit | Prevents memory leaks |
| `AnyObject` on protocol | Allows `weak self` capture in continuations |
| Only streams and named mutations | A store is raw, thread-safe data; logging, polling and UX live layers up |
| Repositories own stores, never the reverse | Dependencies point one way |
| Unknown id throws a typed error | A silent no-op hides a caller bug |
| `.bufferingNewest(1)` for state, `.unbounded` for events | Latest state wins; no event is dropped |
| Events are an `AsyncStream` of `{ id, phase }` | Any number of consumers; cancellation ends the subscription |
| Throw from accessors when opening can fail | An empty stream hides real failures |
| Mutations return whether they transitioned | Callers act exactly once on real changes |
| Inject `UserDefaults` and file-system roots; only the injection site names `.standard` / `.default` | Tests isolate state; no global writes |

## Testing

Test stream emission, replay behavior, and cleanup:

```swift
@Suite
struct InMemoryPointPassStoreTests {
    private let sut = InMemoryPointPassStore()

    @Test("upsert emits to stream subscribers")
    func upsertEmits() async {
        let model = PointPassLanding.stub()
        let stream = await sut.stream(replayCurrentValue: false)
        var iterator = stream.makeAsyncIterator()

        await sut.upsert(model)
        let emitted = await iterator.next()

        #expect(emitted == model)
    }

    @Test("stream replays current value when requested")
    func streamReplay() async {
        let model = PointPassLanding.stub()
        await sut.upsert(model)

        let stream = await sut.stream(replayCurrentValue: true)
        var iterator = stream.makeAsyncIterator()
        let replayed = await iterator.next()

        #expect(replayed == model)
    }

    @Test("stream without replay does not emit current value")
    func streamNoReplay() async {
        let model = PointPassLanding.stub()
        await sut.upsert(model)

        let stream = await sut.stream(replayCurrentValue: false)
        var iterator = stream.makeAsyncIterator()

        // Upsert a new value to verify the stream is listening
        let newModel = PointPassLanding.stub(id: "new")
        await sut.upsert(newModel)
        let emitted = await iterator.next()

        #expect(emitted == newModel)
    }

    @Test("removeAll emits nil to subscribers")
    func removeAllEmitsNil() async {
        let model = PointPassLanding.stub()
        await sut.upsert(model)

        let stream = await sut.stream(replayCurrentValue: false)
        var iterator = stream.makeAsyncIterator()

        await sut.removeAll()
        let emitted = await iterator.next()

        #expect(emitted == .some(nil))
    }
}
```
