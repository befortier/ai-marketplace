# Infrastructure packages

## Contents
- What counts as infrastructure
- One package per capability
- The abstraction / `Live` split
- When to split (and when not to)
- Infra behavior lives in the infra layer

## What counts as infrastructure

A cross-cutting technical capability that is provider- and domain-agnostic — nothing
about it is specific to a product feature. Examples: HTTP networking, web sockets,
persistence/Keychain, shared `Sendable` utilities.

If a type only makes sense within one product domain, it is not infrastructure — it
belongs in that domain's `…Data` target.

## One package per capability

An infrastructure capability is **one package, named for the area**, exposing one or
more library targets — not a separate package per module. The `Networking` package
exposes the `Networking` and `NetworkingLive` products; the `Persistence` package exposes
`CoreDataStore` and `CoreDataStoreLive`.

## The abstraction / `Live` split

Infrastructure that other code must inject as a dependency is split into two **targets**
in that package: an **abstraction** target (the protocols plus plain request/response
models) and a **`Live`** target (the concrete implementation, depending on the
abstraction). Each is its own `.library` product. Consumers compile only against the
abstraction product; the `Live` product is added only at the composition root, so
nothing else can depend on it and tests substitute a mock.

- `Networking` package → `Networking` (protocols + models) + `NetworkingLive` (URLSession)
- `Websockets` package → `Websockets` + `WebsocketsLive`

> **Avoid system-framework name collisions.** Don't name a module `Network` — it
> shadows Apple's system `Network.framework` (e.g. WebKit pulls
> `Network.ProxyConfiguration`), breaking any target that imports both. Use
> `Networking`/`NetworkingLive`. Same caution for other Apple framework names.

```swift
products: [
    .library(name: "Networking", targets: ["Networking"]),
    .library(name: "NetworkingLive", targets: ["NetworkingLive"]),
],
targets: [
    .target(name: "Networking"),
    .target(name: "NetworkingLive", dependencies: ["Networking"]),
]
```

## When to split (and when not to)

The split is driven by injection need. If other code must inject this capability as a
dependency, give it the abstraction + `Live` target pair. If nothing needs to inject it
(e.g. pure `Sendable` utilities), a single target is enough. Add the `Live` target when a
real consumer or test requires injection, not speculatively — but it stays a target in
the same area package either way.

## Infra behavior lives in the infra layer

Code that several infrastructure consumers need, and that is not specific to one feature,
gets one clean integration in the infrastructure package. Do not rebuild it downstream in
each feature.
