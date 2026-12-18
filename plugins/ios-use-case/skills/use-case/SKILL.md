---
name: use-case
description: Defines the use case pattern — one unit of business logic as a Sendable struct behind a @Mocked protocol, invoked through callAsFunction. Use when the user asks to "create a use case", "add a use case" or "new use case", when deciding whether logic earns one, when adding launch or cleanup work, when any layer reads a feature flag, or when discussing use case injection, callAsFunction, or the DefaultXxxUseCase naming convention.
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

### Extend before adding

A use case joins domains. Before adding one, extend the use case that owns the noun: new delete logic for a thread goes into `DeleteThreadUseCase`, not a sibling. A prune or cleanup use case grows to cover more domains instead of gaining a sibling.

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

A use case takes the members it uses (a store, a lock slot), never the container that holds them. Its designated `init` takes every dependency the app supplies as a required parameter, with no default values, and is `public` when the use case lives in a package. A `+Init` file in the app target reads the members off the container:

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

## Stream Use Cases

- **One stream per question.** When nothing applies, the stream finishes. Don't pair a `Check<Thing>UseCase` with a `Get<Thing>StreamUseCase`.
- **One observer per responsibility.** A new job gets its own listener use case. Don't add a second job to an existing listener.

## References

- **Outcome enum** — when the caller branches on the result: [references/outcomes.md](references/outcomes.md). To shape any result type, use the `swift-state-modeling:state-modeling` skill.
- **Feature flags** — how a flag reaches any layer and where that layer checks it: [references/feature-flags.md](references/feature-flags.md).
- **Bootstrap** — launch or cleanup work, started at session start: [references/bootstrap.md](references/bootstrap.md).

## Key Rules

1. **Protocol first** — always define a `@Mocked` protocol for the use case.
2. **Sendable** — both the protocol and the struct must be `Sendable`.
3. **Struct, not class** — use cases are value types.
4. **`callAsFunction()`** — the single entry point. This enables clean call-site syntax.
5. **Earn its keep** — `callAsFunction` does more than forward to a single dependency (see above).
6. **Inject by intent** — consumers receive the use case named by its purpose, not its implementation.
7. **Naming** — protocol: `VerbNounUseCase` (e.g., `ToggleUserReactionUseCase`). Implementation: `DefaultVerbNounUseCase`. Stream getters: `Get<Thing>StreamUseCase` (e.g., `GetActiveOrdersStreamUseCase`), still invoked via `callAsFunction()`.
8. **Narrow, required dependencies** — the designated `init` takes only the members it uses, never a container; each dependency the app supplies is required, with no default value.

## Injection and Invocation

Inject use cases by their protocol, named after their intent:

```swift
private let toggleUserReaction: any ToggleUserReactionUseCase

try await toggleUserReaction(for: userId)
```

The call site reads as `toggleUserReaction(for: userId)`: `callAsFunction()` lets the property be called like a function. For the ViewModel that holds it, see the `ios-view-architecture:create-view` skill.

## Reusable Infrastructure Use Cases

Infrastructure helpers are use cases too — the pattern isn't limited to feature logic. A reusable `OpenRealmUseCase` in the storage package is the canonical example: one protocol, one `Default` struct, injected wherever a store needs to open the database.

## Checklist

- [ ] Protocol defined with `Sendable` conformance and `@Mocked`
- [ ] Protocol declares `callAsFunction()` as its single method
- [ ] `callAsFunction` owns a real job — not a one-line pass-through, and no existing use case owns the noun
- [ ] Implementation is a `struct` prefixed with `Default`
- [ ] Implementation conforms to `Sendable`
- [ ] Dependencies injected via `init`: required, narrow members, never a container
- [ ] A flag read follows [references/feature-flags.md](references/feature-flags.md)
- [ ] Launch or cleanup work is a bootstrap use case started at session start, never from a ViewModel
- [ ] Consumers inject the use case by its protocol type, named by intent
- [ ] Call site invokes the use case directly (e.g., `toggleUserReaction(...)`)
