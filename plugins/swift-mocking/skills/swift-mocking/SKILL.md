---
name: swift-mocking
description: Guidance on the swift-mocking package (@Mocked macro) for generating test mocks from protocols in Swift. Use when mocking protocols, stubbing dependencies, asserting on invocations in Swift unit tests, setting up a package for @Mocked, or choosing between a generated mock and a handwritten fake.
---

# Swift Mocking

## Overview

[swift-mocking](https://github.com/fetch-rewards/swift-mocking) is a macro that
generates a mock class from a protocol. It is Swift 6 / concurrency-safe and the
generated mocks are conditionally compiled (wrapped in `#if SWIFT_MOCKING_ENABLED` by
default). It is designed for the Swift Testing framework (`#expect`/`#require`).

- **Import:** `import Mocking` (`public import Mocking` from a module that vends
  `public` mockable protocols)
- **Why protocols:** a dependency must be a protocol to get an `@Mocked` mock — inject
  the mock in tests and the real implementation in production.

## Quick Start

Annotate a protocol; `@Mocked` generates `<Protocol>Mock`:

```swift
import Mocking

@Mocked
public protocol TokenRepository: Sendable {
    func retrieveCredentials(id: String?) throws -> AuthCredential
    func refreshAuthToken(credential: AuthCredential?) async throws
}
```

Use it in a test — stub behavior, inject, then assert on exact invocations:

```swift
let mock = TokenRepositoryMock()
mock._retrieveCredentials.implementation = .returns(mockCredential)

let sut = MyService(repository: mock)
try await sut.performOperation()

let call = try #require(mock._retrieveCredentials.lastInvocation)
#expect(call == nil)               // assert the exact argument passed
#expect(mock._retrieveCredentials.callCount == 1)
```

## Package Setup

Mocks compile only where `SWIFT_MOCKING_ENABLED` is defined. Without it, tests fail with
"cannot find `TokenRepositoryMock` in scope". In `Package.swift`, give every target that
declares `@Mocked` protocols, and any test target that declares its own `@Mocked` protocols, the `Mocking` product and the define:

```swift
.target(
    name: "Auth",
    dependencies: [.product(name: "Mocking", package: "swift-mocking")],
    swiftSettings: [.define("SWIFT_MOCKING_ENABLED", .when(configuration: .debug))]
),
.testTarget(
    name: "AuthTests",
    dependencies: ["Auth", .product(name: "Mocking", package: "swift-mocking")],
    swiftSettings: [.define("SWIFT_MOCKING_ENABLED", .when(configuration: .debug))]
),
```

Tests run in Debug. A Release test run cannot compile the mocks. In a package, `.debug` matches Xcode configurations whose names start with Debug or Development.

In an Xcode app target, add `SWIFT_MOCKING_ENABLED` to the Debug configuration's Active
Compilation Conditions.

## Core API

Each protocol member generates a `_member` handle on the mock.

**Stub behavior** via `.implementation`:

```swift
mock._method.implementation = .returns(value)        // fixed value
mock._method.implementation = .throws(MyError.case)  // throw
mock._method.implementation = .invokes { param in    // computed
    return compute(param)
}
```

**Inspect calls** — always verify *what* was passed, not just that it happened:

```swift
mock._method.callCount                          // number of calls
try #require(mock._method.lastInvocation)       // args of the last call
mock._method.invocations                        // [args] for all calls
mock._method.returnedValues                     // values returned
```

Assert on `lastInvocation` / `invocations` (deep input verification) — never assert on
call count alone.

**No-argument methods have no `invocations`.** Their handles
(`MockVoidNonParameterizedMethod`, `MockReturningNonParameterizedMethod` and the
async/throwing variants) expose `callCount` (plus `returnedValues` or `thrownErrors`), but no
`invocations` or `lastInvocation`: there are no arguments to record. For these methods,
`callCount` is the assertion.

## Beyond the basics → references

| Topic | Read |
|-------|------|
| Compilation conditions, `Sendable`/`@MainActor`/actor conformance, `unchecked` variants | [references/configuration.md](references/configuration.md) |
| Property mocking (get/set), static members + reset, manual mocks (`@MockedMembers`), implementation-type table | [references/advanced-mocks.md](references/advanced-mocks.md) |

## Guidelines

- **`@Mocked` by default.** Pick the test double by what the test needs:

  | The test needs… | Use |
  |---|---|
  | Stubbed returns, thrown errors, argument checks | The generated `<Protocol>Mock` |
  | A mock of a protocol that inherits another (the macro can't apply) | A hand-written `@MockedMembers` mock (references/advanced-mocks.md) |
  | Control over timing: a stream gate the test opens, or a signal on the second `next()` | A handwritten fake in the test target |

- **Test doubles live in test targets.** A hand-written protocol implementation that exists
  only for tests (an `InMemoryXManifest`, an `XServiceStub`) does not go in a production
  target: give the protocol `@Mocked` and use the generated mock.
- **Prefer checked implementations** (`.returns`/`.invokes`). Use the `unchecked`
  variants only for genuinely non-`Sendable` types.
- **Reset static mocks** between tests: `SomeMock.resetMockedStaticMembers()`.
- **Conform protocols to `Sendable`** where possible for concurrency safety.

## Common Mistakes

- **Asserting only `callCount` on a method that takes arguments.** Verify arguments via
  `lastInvocation`/`invocations`.
- **Reaching for a manual mock first.** `@Mocked` covers almost everything; manual
  mocks are the fallback.
- **A test-only fixture in a production target.** Mock the protocol with `@Mocked` instead.
- **No `SWIFT_MOCKING_ENABLED` define** in the target's `swiftSettings`: the mock never
  compiles.
- **Using `unchecked` returns/invokes by habit.** They're only for non-`Sendable` types.
- **Forgetting `resetMockedStaticMembers()`** — static stubs leak across tests.
- **No `#if SWIFT_MOCKING_ENABLED` guard** around hand-written mocks.

## Reference Files

| File | When to read |
|------|-------------|
| [references/configuration.md](references/configuration.md) | `@Mocked` options: compilation conditions, Sendable/actor conformance, unchecked implementations |
| [references/advanced-mocks.md](references/advanced-mocks.md) | Property mocking, static members, manual `@MockedMembers` mocks, implementation-type reference table |
