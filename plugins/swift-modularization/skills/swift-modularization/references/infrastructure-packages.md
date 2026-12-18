# Infrastructure packages

## Contents
- What counts as infrastructure
- One package per capability
- The abstraction / `Live` split
- When to split (and when not to)
- Infra behavior lives in the infra layer (reuse, keys, retry)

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

A cross-cutting behavior (reuse an earlier upload, content/fingerprint keys, retry) belongs
to the infra type every caller already goes through. Product code only opts in.

| Bad | Good |
|---|---|
| Each product call site checks the flag, then reuses or uploads | The infra type checks its injected flag once, at the top of its entry point; off runs today's path (a kill switch; an exposure-recording experiment is checked last, after the key is found) |
| The infra keys items on a feature type (`Recording`) | The infra abstraction declares a protocol; the caller's type conforms and supplies the key |
| Each service copies a retry loop | One loop in the transport; the request carries a policy (`retry: .transient`) |
| A downstream layer checks the same flag again | One read, where the behavior lives |

```swift
// Uploading (abstraction target): a caller opts in by conforming.
public protocol Uploadable: Sendable {
    var fileURL: URL { get }
    var reuseKey: String? { get }  // nil: never reused
}

@Mocked
public protocol Uploading: Sendable {
    func upload(_ item: some Uploadable) async throws -> RemoteFileID
}
```

```swift
// UploadingLive: the only type that knows about reuse.
// UploadReuseStoring is its Sendable key → file-ID store (also `@Mocked`).
public struct ReusingUploader: Uploading {
    private let base: any Uploading
    private let store: any UploadReuseStoring
    private let isReuseEnabled: Bool  // injected by composition; checked once, in upload

    public init(base: any Uploading, store: any UploadReuseStoring, isReuseEnabled: Bool) {
        self.base = base
        self.store = store
        self.isReuseEnabled = isReuseEnabled
    }

    public func upload(_ item: some Uploadable) async throws -> RemoteFileID {
        guard isReuseEnabled, let key = item.reuseKey else {
            return try await base.upload(item)  // flag off: today's path
        }
        if let id = try await store.fileID(for: key) { return id }
        let id = try await base.upload(item)
        try await store.save(id, for: key)
        return id
    }
}
```

The feature conforms once (`extension Recording: Uploadable`) and every call site stays
`try await uploader.upload(recording)`. See the `ios-composition` skill, Feature flags and remote values, for who hands over the flag. A new caller gets reuse by conforming, and removing
the flag later touches one file.
