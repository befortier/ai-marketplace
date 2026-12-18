# ViewModel

The ViewModel is the single source of truth for a feature. It owns the view state and handles all actions from views.

## Contents

- [Core Shape](#core-shape)
- [`viewState` Is the Only Stored State](#viewstate-is-the-only-stored-state)
- [Editing a Legacy ViewModel](#editing-a-legacy-viewmodel)
- [Nesting Convention](#nesting-convention)
- [Dependencies](#dependencies)
- [Handlers Are Async; the View Owns Task Lifetimes](#handlers-are-async-the-view-owns-task-lifetimes)
- [Action Handling](#action-handling)
- [State Mutation](#state-mutation)
- [Observing Stores via AsyncStream](#observing-stores-via-asyncstream)
- [One-Time Effects](#one-time-effects)
- [Failures](#failures)
- [Exit Pattern](#exit-pattern)
- [Rules](#rules)

## Core Shape

```swift
@MainActor
public final class ViewModel: ObservableObject {
    @Published private(set) var viewState: FailableLoadingState<Nothing, MyContentViewState, ErrorViewState> = .loading

    private let getModelStream: any GetModelStreamUseCase
    private let mapper: any MyViewStateMapping
    private let onAction: (MyFeatureAction) async -> Void

    public init(
        getModelStream: any GetModelStreamUseCase,
        mapper: any MyViewStateMapping,
        onAction: @escaping (MyFeatureAction) async -> Void
    ) {
        self.getModelStream = getModelStream
        self.mapper = mapper
        self.onAction = onAction
    }
}
```

`init` only stores dependencies — no work, no tasks. The view runs `start()`.

## `viewState` Is the Only Stored State

`viewState` is the ViewModel's **only** stored `var`. No stored tasks, no domain snapshots or dictionaries, no in-flight ID sets, no `didStart`/`retryEmitted` flags, no loggers.

About to add a second `var`? It is one of:

| It's actually… | Put it… |
|----------------|---------|
| A derived value | In the Mapper — computed there and **set** on the view state; view states carry set values, never computed vars |
| Something a handler needs | In the action payload — payloads are complete (see [view.md](view.md)) |
| A task lifetime | In the view — `.task` / `Task { }` |

## Editing a Legacy ViewModel

An existing ViewModel full of stored flags is not a pattern to copy. To add a feature to one:

1. **One state value.** Add ONE `@Published private(set) var <feature>State: <Feature>ViewState` (struct or enum). It holds everything the feature shows.
2. **A mapper builds it.** Where the data arrives, map and publish: `<feature>State = <feature>Mapper.map(model)`.
3. **One action enum.** The feature's views emit `<Feature>Action`; the ViewModel handles it in one `handle<Feature>Action(_:) async`. No new closure per button.
4. **One-time effects use a first-appear modifier** (`.onFirstAppear`, see [One-Time Effects](#one-time-effects)), not `logged*`/`has*` Bool flags.
5. **No work in `init`.** Loads and subscriptions start from the view's `.task`.
6. **Derive, don't store.** A value computed from other state is set by the mapper on `<feature>State`, or is a local at its one use site. It never gets another `@Published`.

```swift
// Bad: parallel flags that can disagree
@Published var upsellCardTitle: String?
@Published var isUpsellSheetPresented = false
@Published var upsellAttempt = 0
private var loggedUpsellCardShown = false

// Good: one value (card, sheet, attempt) the mapper builds; one handler
@Published private(set) var upsellState: UpsellViewState?
func handleUpsellAction(_ action: UpsellAction) async { ... }
```

## Nesting Convention

ViewModels are nested inside their view when they are private to it:

```swift
extension MyFeatureView {
    @MainActor
    public final class ViewModel: ObservableObject { ... }
}
```

Use a standalone file when the ViewModel is instantiated externally (e.g., by a Composer).

## Dependencies

Inject all meaningful concerns as protocol dependencies — use cases, analytics, mappers, and any other collaborators. This keeps the ViewModel light and each concern independently testable.

```swift
public init(
    fetchData: any FetchDataUseCase,
    mapper: any MyViewStateMapping,
    analyticsRecorder: any MyFeatureAnalyticsRecording,
    onAction: @escaping (MyFeatureAction) async -> Void
) { ... }
```

Every dependency is a required parameter with no default value. Default wiring goes in a `+Init` convenience init (see the `ios-composition` skill).

The ViewModel orchestrates; it doesn't implement. Business logic belongs in use cases, mapping belongs in mappers, tracking belongs in recorders.

**Analytics:** the ViewModel may call its injected `<Feature>AnalyticsRecording` (a protocol, not a static) where the outcome happens — in the handler that sees the tap or the result. Never a static analytics call, never a logger.

## Handlers Are Async; the View Owns Task Lifetimes

Every action handler is `async`, and the ViewModel never spawns `Task { }`. The view fires unstructured tasks for actions and runs the observation loop from `.task`:

```swift
// View — the view owns every task lifetime
Button("Save") { Task { await viewModel.save() } }

.task(id: loadAttempt) { await viewModel.start() }   // Retry bumps loadAttempt
```

## Action Handling

One `async` handler per view layer — mirrors the action bubbling hierarchy. Two artifacts:

**1. The view passes the loaded view state into the handler:**

```swift
// Root view, .success case
MyContentView(viewState: loadedViewState) { action in
    Task { await viewModel.handleContentAction(action, viewState: loadedViewState) }
}
```

**2. Handlers pull what they need off the action's associated values** — payloads are complete, often literally the row view state (see [view.md](view.md)):

```swift
public func handleContentAction(_ action: ContentAction, viewState: MyContentViewState) async {
    switch action {
    case .rowTapped(let rowTappedInfo):
        analyticsRecorder.rowTapped(rowTappedInfo.id)
        await onAction(.open(.detail(id: rowTappedInfo.id)))
    }
}
```

The handler never re-derives state from the published enum — the loaded view state comes in from the view, and the action's associated value carries how to respond.

## State Mutation

Always replace, never mutate nested structs in-place through a published property chain:

```swift
// Copy, modify, reassign
var updated = viewState
updated.header.isVisible = true
viewState = updated

// Direct nested mutation — SwiftUI may not observe this
viewState.header.isVisible = true
```

## Observing Stores via AsyncStream

When the ViewModel receives live data from a repository or store, **prefer AsyncStream observation over Combine**. `start()` is an async method the view runs from `.task` — it sets `.loading`, then maps every emission into `viewState`:

```swift
public func start() async {
    viewState = .loading
    do {
        for await model in try await getModelStream() {
            guard !Task.isCancelled else { return }
            viewState = .success(mapper.map(model))
        }
        // Cancellation can end the loop normally: keep the last state.
        guard !Task.isCancelled else { return }
        viewState = .failure(mapper.map(LoadError.streamEnded))
    } catch {
        guard !Task.isCancelled else { return }
        viewState = .failure(mapper.map(LoadError.loadFailed))
    }
}
```

A throw or an unexpected stream end both land in `.failure` (see [loading-states.md](loading-states.md) for how the view renders it). No stored task, no `deinit` — cancellation is the view's job. When the view cancels `.task` while `start()` waits for the next value, the stream can finish normally; the check after the loop keeps the last state instead of publishing the stream-ended failure.

`LoadError` stays inside the ViewModel and the mapper; the published failure is the mapper's `ErrorViewState`.

The ViewModel consumes exactly **one** stream. When a view depends on more than one source, the join happens in the use case, not here — see the `ios-join-async-stream` skill.

Retry does not call the ViewModel. The root view's Retry bumps a `@State loadAttempt` that keys `.task(id:)`; SwiftUI cancels the old task and calls `start()` again (see [view.md](view.md#the-root-composing-view)).

### Testing the Cancellation Guard

This test needs a handwritten fake, not `@Mocked`: it must know when the second read has started.

```swift
import os

// Signals on the second next(), then waits until the consumer is cancelled.
struct SecondReadSignalingStream: GetModelStreamUseCase {
    let model: MyModel
    let secondRead: AsyncStream<Void>.Continuation

    func callAsFunction() async throws -> AsyncStream<MyModel> {
        let reads = OSAllocatedUnfairLock(initialState: 0)
        return AsyncStream {
            let read = reads.withLock { $0 += 1; return $0 }
            guard read > 1 else { return model }
            secondRead.yield()
            try? await Task.sleep(for: .seconds(60)) // never yields; the cancel ends it
            return nil
        }
    }
}

@Test(.timeLimit(.minutes(1))) @MainActor
func cancelWhileWaitingKeepsTheLastValue() async {
    let (secondRead, signal) = AsyncStream<Void>.makeStream()
    let mapper = DefaultMyViewStateMapper()
    let viewModel = ViewModel(
        getModelStream: SecondReadSignalingStream(model: .fixture, secondRead: signal),
        mapper: mapper,
        onAction: { _ in }
    )
    let consumer = Task { await viewModel.start() }
    for await _ in secondRead { break } // first value published; second read waiting
    consumer.cancel()
    await consumer.value
    #expect(viewModel.viewState == .success(mapper.map(.fixture)))
}
```

Pair it with the completion case: a `@Mocked` use case returns a stream that yields one value and finishes, with no cancel, and the state must end in `.failure(mapper.map(LoadError.streamEnded))`. Without the check after the loop, the cancel test fails and the completion test passes.

## One-Time Effects

One-shot work tied to the loaded content — a seen watermark, a batch mark-seen mutation — fires from the loaded content view's `.onFirstAppear`, calling a ViewModel method that receives the loaded view state:

```swift
// Content view (rendered only in .success)
.onFirstAppear { Task { await viewModel.contentDidAppear(viewState) } }

// ViewModel
public func contentDidAppear(_ viewState: MyContentViewState) async {
    await markSeen(viewState.unseenIDs)
}
```

Once-ness is the **view's** guarantee. Never a `didStart`, `logged*` or `has*` flag in the ViewModel (a second stored property), and never a once-guard buried inside the dependency being called. `.onFirstAppear` is not built into SwiftUI: use the project's first-appear modifier, or add one that runs its action once per view identity.

## Failures

ViewModels don't hold loggers. A failed load or action becomes the `.failure` view state — that is the ViewModel's entire failure job. Diagnostics belong to the use case that saw the failure. Analytics events still go through the injected recorder (see [Dependencies](#dependencies)).

## Exit Pattern

See [navigation-exit.md](navigation-exit.md): a single injected `onAction: (MyFeatureAction) async -> Void`, awaited from handlers — no published navigation state.

## Rules

| Rule | Why |
|------|-----|
| `@MainActor` | All UI state mutations on main thread |
| `viewState` is the only stored state | Everything else is mapper-set, action-carried, or view-owned |
| `@Published private(set)` | Views read state; only ViewModel writes it |
| Handlers are `async`; no `Task { }` in the ViewModel | The view owns task lifetimes (`Task { }` per action, `.task` for observation) |
| AsyncStream for store observation | Preferred over Combine — composable, cancellable, no `AnyCancellable` storage |
| One stream per ViewModel; joins live in use cases | See the `ios-join-async-stream` skill |
| Throw or stream end → `.failure` | A silent stop is indistinguishable from loading forever |
| Cancellation check after the `for await` loop | A cancelled stream can finish normally; without the check it publishes `.streamEnded` |
| Dependencies are `let` | Immutable after init |
| Dependencies are required init parameters, no defaults | Default wiring lives in a `+Init` convenience init |
| `final class` | Not designed for subclassing |
