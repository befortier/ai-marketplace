---
name: composition
description: Composes a feature's dependency graph and infers the app's navigation tree with stateless enum composers that take the app session (a pure-holder scope), local state, and closures. Wiring and navigation only — no business logic, analytics, network, or unit tests. Use when wiring a feature, building the composition root or app-session builder, adding convenience initializers, deciding where a feature flag or remote value is read, or discussing composers, feature containers, and scopes.
---

# Composition

Composition assembles a feature's raw dependencies into a working graph and infers the app's **navigation tree**. It lives in **one place** — the main app target — and nowhere else. Feature packages expose raw initializers and stay ignorant of how they are wired or navigated; the app composes them.

## Rules

1. **Composers are stateless enums.** `enum XComposer { @MainActor static func make(...) -> SomeView }`. Never a struct, never holding state, never an init.
2. **Packages do not compose.** They expose raw initializers and abstractions; they are handed everything they need.
3. **Composition lives in one place** — the main app target. Never in a feature package.
4. **Composers take the app session (the scope) + local state + closures** (and the app's navigator, where the composer pushes or presents). Read held containers and clients *off the session*; never thread them in as separate parameters. Local state means state inferable from a local action/state, not global state.
5. **Composers return composed views with their dependencies wired**, and infer the navigation tree between them.
6. **Navigation is inferred only in composition.** Packages defer navigation upward — the app is the only layer that sees every feature.
7. **Composition is wiring + navigation only.** No business logic, no analytics, no network calls. A composer builds the thing that calls; it never calls.
8. **Composition has no unit tests.** Composition is wiring — there is nothing to unit-test, and the *urge* to test a composer means logic leaked in. Move that logic out, and test it there.
9. **Composition reads feature flags and remote values** and passes them on as `Bool`s, and closures for late reads. Nothing below it touches the flag source (see [Feature flags and remote values](#feature-flags-and-remote-values)).

## What composition is — and is not

Composition is **only two things**:

1. **Composition of dependencies** — taking the raw pieces and constructing the wired graph.
2. **The navigation tree** — deciding how composed screens relate.

If you find any of the following in a composer, it belongs in a use case, a repository, a service, or a view model — not here:

- **No business logic.** No decisions, no branching on domain rules.
- **No analytics.** No event firing, no tracking.
- **No network calls.** A composer constructs the thing that makes the call; it never makes the call itself.

## Composers are stateless enums

A composer is a stateless `enum` with a single `static func make(...)`. It takes raw inputs, builds the dependency graph, returns the composed view, and forgets. It never holds state and never has an init — there is nothing to instantiate.

```swift
enum SomeFeatureViewComposer {
    @MainActor
    static func make(
        session: AppSession,
        entryPoint: EntryPoint,
        onAction: @escaping (SomeFeatureAction) async -> Void
    ) -> SomeFeatureView {
        // The view takes its ViewModel as an @autoclosure; @StateObject builds it once.
        SomeFeatureView(
            viewModel: SomeFeatureView.ViewModel(
                session: session,
                entryPoint: entryPoint,
                onAction: onAction
            )
        )
    }
}

// SomeFeatureViewModel+Init.swift (app target): pure wiring off the session.
extension SomeFeatureView.ViewModel {
    convenience init(
        session: AppSession,
        entryPoint: EntryPoint,
        onAction: @escaping (SomeFeatureAction) async -> Void
    ) {
        let repository = DefaultSomeFeatureRepository(
            networkService: session.networkService,
            store: session.someFeatureContainer.store
        )
        self.init(
            entryPoint: entryPoint,
            getModelStream: DefaultGetSomeModelStreamUseCase(repository: repository),
            mapper: DefaultSomeFeatureViewStateMapper(),
            onAction: onAction
        )
    }
}
```

The view never takes services or use cases: it takes its ViewModel, built through a `+Init` convenience initializer (see [The `+Init` convention](#the-init-convention)). The `+Init` **constructs** the repository that makes network calls; nothing here makes a call itself. There is no business logic and no analytics — just wiring, the first allowed job. `someFeatureContainer` comes off the session (Rule 4), not as a separate parameter.

Mark `make` `@MainActor` only when it must be — e.g. when it constructs a `View` or touches main-actor-isolated state. Put `@MainActor` on the `static func`, never on a struct or init: composers are enums and have neither.

## The app session is a pure holder; a builder composes it

The **app session** (the authenticated scope) is a `Sendable` value that *holds* the session-lived dependencies — the signed-in session, the shared clients (HTTP, socket), and the feature containers. It has **no functions and no composition logic in its `init`**: it only stores already-built dependencies.

The wiring that *builds* those dependencies lives in a **builder** — itself a composer (`enum AppSessionComposer { static func make(...) -> AppSession }`) that constructs each piece and hands them to the session's memberwise initializer. Keep composition out of the session's `init`: a holder that also composes is doing two jobs, and every consumer pays for the conflation.

Hold in the session **only what must live for the whole session** — live state: a current-user store, a run-state store, a socket subscription (see the `ios-container` skill). Audit each held thing: if it carries no live state and is cheap to rebuild, it does not belong in the session — build it on demand instead (next section).

## AppSession is optional — don't over-apply

The app session is the default scope owner **only when the app has no DI root**. If the host app already has one (e.g. Factory), do **not** introduce an AppSession beside it — two scope owners is one too many. Instead:

- Register exactly **one** object in the existing DI root: the feature container.
- Compose everything else via `Type+Init.swift` convenience initializers over the container (next section).
- The existing DI root stays the app-lifetime scope owner.

```swift
// Existing DI root (Factory) — one registration, the container:
extension Container {
    var myFeatureContainer: Factory<MyFeatureContainer> {
        self { MyFeatureContainer(store: InMemoryMyFeatureStore()) }.cached
    }
}
```

## The `+Init` convention

A composed type's wiring lives in `TypeName+Init.swift` in the app target — a convenience initializer over the feature container (or over the app session, when the app has one). Not a bespoke per-feature composer file, not in the package:

```swift
// MyFeatureViewModel+Init.swift (app target)
extension MyFeatureView.ViewModel {
    convenience init(
        container: MyFeatureContainer,
        onAction: @escaping (MyFeatureAction) async -> Void
    ) {
        self.init(
            getModelStream: DefaultGetModelStreamUseCase(store: container.store),
            mapper: DefaultMyViewStateMapper(routeMapping: DefaultRouteMapping()),
            onAction: onAction
        )
    }
}
```

Bootstrap wiring follows the same convention: `DefaultBootstrapFeatureUseCase+Init.swift` holds `init(container:)` for the bootstrap use case.

## A registration constructs; it never decides

A DI registration, a `+Init` and a composer only construct. Logic found there (a `guard`, a lookup, a loop) moves into a use case. When that logic calls a legacy singleton, wrap the singleton in an `@Mocked` protocol so the use case can take it as a dependency:

```swift
// Don't: logic stranded in composition, calling a singleton nobody can mock
let prefetch: @Sendable (String) async -> Void = { id in
    guard await !FetchQueue.shared.contains(id) else { return }
    await FetchQueue.shared.enqueue(id)
}

// Do: composition constructs; the use case owns the logic and takes the singleton by protocol
@Mocked
protocol FetchQueueing: Sendable {
    func contains(_ id: String) async -> Bool
    func enqueue(_ id: String) async
}
extension FetchQueue: FetchQueueing {}

struct DefaultPrefetchProjectUseCase: PrefetchProjectUseCase {
    private let queue: any FetchQueueing

    init(queue: any FetchQueueing) { self.queue = queue }

    func callAsFunction(id: String) async {
        guard await !queue.contains(id) else { return }
        await queue.enqueue(id)
    }
}

let prefetch = DefaultPrefetchProjectUseCase(queue: FetchQueue.shared)  // the only line left in composition
```

## Feature flags and remote values

Composition is the only code that touches the flag source. It hands over a `Bool` (a kill switch whose value may be fixed for the life of the type) or a `@Sendable () -> Bool` (any flag that may change after the type is built, any flag the provider may not have loaded yet, and every flag that records an exposure, such as an experiment). Exactly one type consumes it: the layer that owns the behavior, or for a visibility-only flag the mapper. "Read once" means one consumer decides; no layer below it checks again. Every other dependency stays non-optional.

- **Kill switch:** checked once, first, in the entry point of the owning layer. Off runs today's path.
- **Experiment, or any read that records an exposure:** a closure, checked once, last, after every other guard has decided the user reached the affected condition.
- **Not ready:** a read before the provider has loaded counts as off for that call. Never store the result, never read through a lazy property. If a mid-session flip would split one user's experience, decide once and hold the result in the session's scope-lived holder (see the `ios-container` skill), only after the provider is ready.
- **Mapper-only:** a flag that only hides UI over data that already flows goes to the mapper. If the feature also adds a fetch, write, event or subscription, the owning layer needs the same flag as a second consumer.

```swift
DefaultSyncProjectUseCase(
    isEnabled: { session.featureFlags.isEnabled(.projectSync) },  // late read: the flag can flip
    repository: DefaultProjectRepository(session: session)        // always injected, never nil when off
)
```

A remote-tuned value that is not a flag (a limit, a batch size) is not a type-level input. The use case at the top takes the closure and passes the value down as a request parameter (see the `ios-data-layer:make-data-layer` skill, Request Policy). Never an init parameter on a service or repository.

## Composers take the app session, not a bag of fields

A composer's signature is **`(session, local state, closures)`**. Read the held containers and clients off the session *inside* the composer — never thread them in as separate parameters. A composer that takes six or nine individual session fields is the smell this rule exists to kill: take the session and read what you need.

```swift
// Don't — a bag of individual session fields:
static func make(session: AppSession, networkService: any NetworkService,
                 baseURL: BaseURL, catalogContainer: CatalogContainer,
                 socket: any Socket) -> some View { ... }

// Do — take the session; read fields off it:
static func make(session: AppSession) -> some View {
    HomeNavigationHost(session: session) // reads session.catalogContainer, session.networkService, …
}
```

Local state (a selected id, a launch mode) and closures (navigation callbacks) stay explicit — they are per-invocation, not session-lived. A presentation **host** view that needs `@State` holds the `session` too, and threads it down to the composers it calls — not a re-listed set of fields.

## Convenience initializers for leaf dependencies

Small, stateless, frequently-reused **leaf** dependencies — an SSE client, a remote service, a per-feature repository — are **not** held in the session. Each gets one `+Init` that builds it from the session, so composers stay thin and the wiring lives in one place:

```swift
// RemoteOrderService+Init.swift (app target)
extension RemoteOrderService {
    init(session: AppSession) {
        self.init(networkService: session.networkService)  // designated init is `public` when the type lives in a package
    }
}
```

One `+Init` per leaf type; no `make…` method on the session. A composer then writes `RemoteOrderService(session: session)` instead of re-deriving it inline. These are pure wiring over the session — they take no extra state and store nothing. This is the dividing line: **held** = live session state (in the session, via a container); **`+Init`** = stateless leaf deps (built per use).

Stateless leaves — recorders, vendor clients wrapping static APIs — are constructed inline at each use site (or inside a `+Init`). Never register them as `.cached` DI entries: caching a stateless struct buys nothing and grows the root.

## Don't unit-test composition

Composition is wiring + navigation, so there is nothing to unit-test: a test that only asserts "the graph builds" or "this field is wired" is low value and churns on every refactor. More importantly, the *temptation* to write a composition test is a signal — if a composer has behavior worth asserting, that behavior is logic that leaked into composition. Move it to a use case, view model, or repository, and test it there. Keep the composition layer test-free.

The navigation handler (see [The navigation handler](#the-navigation-handler)) sits below the composer and follows the same rule — it performs navigation effects; logic that wants a test belongs elsewhere.

## Navigation belongs to composition, only

**Composition is the ONLY place it is okay to infer the navigation tree.** A composed view defers navigation upward: its ViewModel sends the destination out through `onAction`, and composition decides what comes next by composing the destination. This bubbles navigation out of the feature and up to the app — the only layer that can see every feature.

```swift
enum MyFeatureViewComposer {
    @MainActor
    static func make(session: AppSession, navigator: Navigator) -> MyFeatureView {
        let handler = DefaultMyFeatureNavigationHandler(session: session, navigator: navigator)
        return MyFeatureView(
            viewModel: MyFeatureView.ViewModel(
                container: session.myFeatureContainer,
                onAction: { await handler.handle($0) }
            )
        )
    }
}
```

`MyFeatureView` knows nothing about the screens it leads to. Its ViewModel awaits `onAction(.open(destination))` with a `MyFeatureNavigationDestination`; the handler maps each destination to the destination composer (passing `session` + the local state each needs). `onAction` is the feature's only exit: the view takes no second navigation closure, and the ViewModel publishes no navigation state. The `create-view` skill defines the action and destination enums.

## The navigation handler

The ViewModel splits view actions in two:

- **Internal** — handled inside the ViewModel (archiving a row is internal state; no navigation).
- **External navigation** — bubbled out through `onAction` as `.open(MyFeatureNavigationDestination)`. The destination enum models *only* the external destinations, so the handler can switch over them exhaustively.

```swift
// ViewModel
func handleContentAction(_ action: ContentAction) async {
    switch action {
    case .archiveTapped(let row):
        await archiveItem(row.id)                     // internal — no navigation
    case .rowTapped(let row):
        await onAction(.open(.detail(id: row.id)))    // external — bubbled out
    }
}
```

A `Default<Feature>NavigationHandler` in the main app — where the composition lives — handles the feature's action enum. The effects (push, present, dismiss, toast) happen right there, inline or as private funcs:

```swift
@MainActor
final class DefaultMyFeatureNavigationHandler {
    private let session: AppSession
    private let navigator: Navigator

    init(session: AppSession, navigator: Navigator) {
        self.session = session
        self.navigator = navigator
    }

    func handle(_ action: MyFeatureAction) async {
        switch action {
        case .open(.detail(let id)):
            navigator.push(DetailComposer.make(session: session, id: id))
        case .open(.settings):
            navigator.push(SettingsComposer.make(session: session))
        case .open(.support):
            navigator.present(SupportComposer.make(session: session))
        case .dismissed:
            navigator.dismiss()
        }
    }
}
```

The composer builds the handler and passes `{ await handler.handle($0) }` as the ViewModel's `onAction`.

## Packages just expose raw initializers

A feature package exposes its **raw initializers** and abstractions. It does not build its own graph, does not reach for another package's dependencies, and does not know how it is wired or navigated — it is handed everything it needs. The view takes only its ViewModel; the ViewModel takes the dependencies:

```swift
public struct SomeFeatureView: View {
    public init(viewModel: @autoclosure @escaping () -> ViewModel) {
        /* store the ViewModel in @StateObject — no wiring, no navigation decisions */
    }
}

extension SomeFeatureView {
    @MainActor
    public final class ViewModel: ObservableObject {
        public init(
            entryPoint: EntryPoint,
            getModelStream: any GetSomeModelStreamUseCase,
            mapper: any SomeFeatureViewStateMapping,
            onAction: @escaping (SomeFeatureAction) async -> Void
        ) { /* store dependencies only */ }
    }
}
```

## Inputs, in one place

- **App session (the scope)** — the signed-in pure-holder value (`AppSession`) that owns the session-lived dependencies: the session, the shared clients, and the feature containers. Authenticated dependencies cannot be composed without it. Built by its builder; never composes in its own `init`.
- **Feature containers** — `Sendable` per-feature holders of scope-lived state (a socket subscription, an in-memory store), **held by the session** and read off it (not a separate composer parameter). They hold no functions and no init logic; mutable state sits behind a lock (`OSAllocatedUnfairLock` below iOS 18). See the `ios-container` skill.
- **Local state** — state inferable only from a local action or local state, **not** global state. A navigation phase or a selected id is the canonical example.
- **Closures** — the `onAction` exit the composer wires to its navigation handler, and flag reads that must stay live.

## See also

- **`ios-container` skill** — feature containers that hold scope-lived state, created on auth and torn down with the scope. Held by the app session.
