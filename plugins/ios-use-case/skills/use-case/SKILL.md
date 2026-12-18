---
name: use-case
description: Defines the use case pattern — one unit of business logic as a Sendable struct behind a @Mocked protocol, invoked through callAsFunction. Use when the user asks to "create a use case", "add a use case", "implement a use case", "write a use case", "new use case", when deciding whether logic earns a use case, when adding launch or cleanup work, when business logic reads a feature flag, or when discussing use case injection, callAsFunction, or the DefaultXxxUseCase naming convention.
---

# Use Case Pattern

Encapsulate a single unit of business logic as a `Sendable` struct that conforms to a protocol and is invoked via `callAsFunction()`. This pattern provides clear separation of concerns, testability through protocol-based injection, and a clean call-site syntax.

## Earn Its Keep

A use case must own a real job: multi-dependency orchestration, a guard (e.g. auth), a vendor side effect. If `callAsFunction` only forwards to one repository or store method, delete the use case and inject the repository (or a closure) directly — pass-throughs don't survive review.

```swift
// Don't — a one-line pass-through; inject the repository instead
struct DefaultToggleUserReactionUseCase: ToggleUserReactionUseCase {
    private let reactionRepository: any ReactionRepository

    func callAsFunction(for userId: String) async throws {
        try await reactionRepository.toggleReaction(for: userId)
    }
}
```

### Add, skip, or extend

The first row that matches wins.

| If the logic… | Then |
|---|---|
| belongs to a noun that already has a use case (deleting a thread's files → `DeleteThreadUseCase`) | Extend that use case; don't add a sibling |
| only loops over another use case | Don't add one; call that use case from its caller |
| reads a flag that changes behavior, and no lower layer (infra type, repository) owns that behavior | Add one and read the flag there (see [Feature Flags](#feature-flags)). If a lower layer owns it, the check goes there; if the flag only hides UI, it belongs in the mapper |
| only calls a store or one repository method | Don't add one; inject the store or repository |
| is ViewModel logic that touches 2+ dependencies | Add one |
| sits in a client or service and goes beyond one request (a follow-up call, a fan-out, a sync) | Add one; the client keeps one request per method |
| logs an analytics event as part of an outcome a use case already decides (store work + event) | That use case records it through the recorder; a store never does. A tap or "shown" event stays in the ViewModel's recorder call (see the `ios-view-architecture:create-view` skill) |
| deletes, prunes or cleans up across 2+ stores or files | Add one (one call to one store: inject the store) |
| has outcomes the caller branches on | Add one that returns an outcome enum |

An outcome enum names each branch; `nil` means "nothing new applies" and the caller keeps its existing path:

```swift
enum InsufficientCreditOutcome: Sendable, Equatable {
    case topUp(TopUpOffer)
    case paywall(PaywallConfig)
}

@Mocked
protocol HandleInsufficientCreditUseCase: Sendable {
    func callAsFunction() async -> InsufficientCreditOutcome?
}
```

To shape a result type (enum, optional or flags), use the `swift-state-modeling:state-modeling` skill.

## Structure

Every use case consists of two parts:

### 1. Protocol

Define a protocol named after the use case's intent (e.g., `ToggleUserReactionUseCase`). The protocol must:

- Inherit from `Sendable`
- Carry `@Mocked`, so consumers' tests get a generated `ToggleUserReactionUseCaseMock` (see the `swift-mocking` skill)
- Declare a single `callAsFunction()` method with the appropriate signature

```swift
import Mocking

@Mocked
protocol ToggleUserReactionUseCase: Sendable {
    func callAsFunction(for userId: String) async throws
}
```

### 2. Default Implementation

Create a struct prefixed with `Default` that conforms to the protocol. Note that it owns a job — orchestrating the repository and a follow-up side effect — not just forwarding:

```swift
struct DefaultToggleUserReactionUseCase: ToggleUserReactionUseCase {
    private let reactionRepository: any ReactionRepository
    private let reminderScheduler: any ReactionReminderScheduling

    init(
        reactionRepository: any ReactionRepository,
        reminderScheduler: any ReactionReminderScheduling
    ) {
        self.reactionRepository = reactionRepository
        self.reminderScheduler = reminderScheduler
    }

    func callAsFunction(for userId: String) async throws {
        let isNowActive = try await reactionRepository.toggleReaction(for: userId)
        if isNowActive {
            try await reminderScheduler.scheduleReminder(for: userId)
        } else {
            await reminderScheduler.cancelReminder(for: userId)
        }
    }
}
```

## Narrow Dependencies

A use case takes the members it uses (a store, a lock slot), never the container that holds them. Its designated `init` takes every dependency as a required parameter, with no default values, and is `public` when the use case lives in a package. A `+Init` file in the app target reads the members off the container:

```swift
// Don't: a hard dependency on the whole container
struct DefaultDiscardDraftsUseCase: DiscardDraftsUseCase {
    private let container: DraftsContainer
}

// Do: only the members it uses
public struct DefaultDiscardDraftsUseCase: DiscardDraftsUseCase {
    private let store: any DraftStore
    private let files: any DraftFileStore

    public init(store: any DraftStore, files: any DraftFileStore) {
        self.store = store
        self.files = files
    }
}

// DefaultDiscardDraftsUseCase+Init.swift (app target)
extension DefaultDiscardDraftsUseCase {
    init(container: DraftsContainer) {
        self.init(store: container.store, files: container.files)
    }
}
```

## Feature Flags

A kill switch is checked once, first, in the entry point of the layer that owns the behavior, as an injected `Bool` or `@Sendable () -> Bool`. A flag that records an exposure (an experiment, or any read logged against the user) is a `@Sendable () -> Bool` checked once, last: after every other guard has decided the user reached the affected condition. Every other dependency is injected non-optional: the flag decides whether a dependency is used, never whether it exists. A flag that only decides whether the UI shows an entry is not a use case input: the mapper takes it (see the `ios-view-architecture:create-view` skill, mapper reference). Composition hands over the value; see the `ios-composition` skill, Feature flags and remote values.

```swift
struct DefaultSyncProjectUseCase: SyncProjectUseCase {
    private let isEnabled: @Sendable () -> Bool    // the flag can flip after launch
    private let repository: any ProjectRepository  // never `(any ProjectRepository)?`

    init(isEnabled: @escaping @Sendable () -> Bool, repository: any ProjectRepository) {
        self.isEnabled = isEnabled
        self.repository = repository
    }

    func callAsFunction(projectId: String) async throws {
        guard isEnabled() else { return }  // off: nothing new runs; an existing behavior calls its old path here
        try await repository.sync(projectId: projectId)
    }
}
```

## Stream Use Cases

- **One stream per question.** When nothing applies, the stream finishes. Don't pair a `Check<Thing>UseCase` with a `Get<Thing>StreamUseCase`.
- **One observer per responsibility.** A new job gets its own listener use case. Don't add a second job to an existing listener.

## Bootstrap Use Cases

Launch or cleanup work is a bootstrap use case that the app calls at session start, grouped by purpose: one `SweepStaleFilesUseCase` runs every sweep. Never start this work from a ViewModel or the app delegate.

The session's bootstrap use case runs every step. Its `callAsFunction()` is sync and `@MainActor`: it starts one task per step and returns. `@MainActor` matches its caller, the app's session start; each step's async work runs off the main actor. Each step latches in its own owner, so a repeat call is a no-op:

```swift
@Mocked
protocol BootstrapSessionUseCase: Sendable {
    @MainActor func callAsFunction()
}

struct DefaultBootstrapSessionUseCase: BootstrapSessionUseCase {
    private let bootstrapFeed: any BootstrapFeedUseCase
    private let sweepStaleFiles: any SweepStaleFilesUseCase  // one use case for every sweep

    init(bootstrapFeed: any BootstrapFeedUseCase, sweepStaleFiles: any SweepStaleFilesUseCase) {
        self.bootstrapFeed = bootstrapFeed
        self.sweepStaleFiles = sweepStaleFiles
    }

    @MainActor
    func callAsFunction() {
        Task { [bootstrapFeed] in await bootstrapFeed() }
        Task(priority: .utility) { [sweepStaleFiles] in await sweepStaleFiles() }
    }
}
```

Bootstrap tasks are scope-lifetime work, never view-lifetime. A step that must be cancelled on sign-out is sync: it starts and stores its own `Task` in its container (see the `ios-container` skill). A step that may run to the end is async and is awaited inside the session's `Task`, as above.

## Key Rules

1. **Protocol first** — always define a `@Mocked` protocol for the use case.
2. **Sendable** — both the protocol and the struct must be `Sendable`.
3. **Struct, not class** — use cases are value types.
4. **`callAsFunction()`** — the single entry point. This enables clean call-site syntax.
5. **Earn its keep** — `callAsFunction` does more than forward to a single dependency (see above).
6. **Inject by intent** — consumers receive the use case named by its purpose, not its implementation.
7. **Naming** — protocol: `VerbNounUseCase` (e.g., `ToggleUserReactionUseCase`). Implementation: `DefaultVerbNounUseCase`. Stream getters: `Get<Thing>StreamUseCase` (e.g., `GetActiveOrdersStreamUseCase`), still invoked via `callAsFunction()`.
8. **Narrow, required dependencies** — the designated `init` takes the members it uses, each required; no containers, no default values.

## Injection and Invocation

Inject use cases by their protocol, named after their intent:

```swift
@MainActor
final class SomeViewModel: ObservableObject {
    @Published private(set) var viewState: ReactionViewState
    private let toggleUserReaction: any ToggleUserReactionUseCase

    init(toggleUserReaction: any ToggleUserReactionUseCase) {
        self.toggleUserReaction = toggleUserReaction
        self.viewState = .idle
    }

    // Handlers don't throw: a failure becomes view state.
    func handleReactionTapped(userId: String) async {
        do {
            try await toggleUserReaction(for: userId)
        } catch {
            viewState = .failed
        }
    }
}
```

Notice the call site reads as `toggleUserReaction(for: userId)` — the `callAsFunction()` method allows invoking the use case like a function directly on the property.

## Reusable Infrastructure Use Cases

Infrastructure helpers are use cases too — the pattern isn't limited to feature logic. A reusable `OpenRealmUseCase` in the storage package is the canonical example: one protocol, one `Default` struct, injected wherever a store needs to open the database.

## Checklist

- [ ] Protocol defined with `Sendable` conformance and `@Mocked`
- [ ] Protocol declares `callAsFunction()` as its single method
- [ ] `callAsFunction` owns a real job — not a one-line pass-through, and no existing use case owns the noun
- [ ] Implementation is a `struct` prefixed with `Default`
- [ ] Implementation conforms to `Sendable`
- [ ] Dependencies injected via `init`: required, narrow members, never a container
- [ ] A flag is read in one place: kill switches first, exposure-recording experiments last. Never read in a layer below
- [ ] Launch or cleanup work is started by the session's bootstrap use case
- [ ] Consumers inject the use case by its protocol type, named by intent
- [ ] Call site invokes the use case directly (e.g., `toggleUserReaction(...)`)
