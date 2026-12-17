# Domain clusters

A domain is **one package** exposing a cluster of small **targets**, never one fat
target and never a package per module. Slice it by concern; each slice is a target +
`.library` product in the same package.

## The three slices

### `<Domain>Data`
The domain's shared core: domain models, network services (built on the `Networking`
abstraction), and data stores.

### `<Domain>UI`
Small, reusable SwiftUI components for the domain. Depends on `<Domain>Data` for the
value types it renders.

### `<Domain><Experience>` — one target per screen
Each screen/experience is its own target (its View, ViewModel, ViewState, mapper). A new
experience is a new target in the domain package, not a fatter existing one.

```swift
// Chat package
products: [
    .library(name: "ChatData", targets: ["ChatData"]),
    .library(name: "ChatUI",   targets: ["ChatUI"]),
    .library(name: "ChatView", targets: ["ChatView"]),
],
targets: [
    .target(name: "ChatData", dependencies: [.product(name: "Networking", package: "Networking")]),
    .target(name: "ChatUI",   dependencies: ["ChatData"]),
    .target(name: "ChatView", dependencies: ["ChatUI", "ChatData"]),
]
```

## Dependency direction

```
<Domain><Experience>  →  <Domain>UI  →  <Domain>Data  →  infra ABSTRACTIONS
                                                          (never …Live)
```

- An experience target depends on its domain's UI and Data targets, plus infrastructure
  abstraction products — never on `…Live`.
- Domains do not reach into other domains' internals. If two domains need the same thing,
  go through the other domain's public product, or lift the shared piece into an
  infrastructure package.

## One target per source

A shared domain that shows items from several sources (a media library fed by the photo
library, files and a cloud drive) knows nothing about any one source.

- `<Domain>Data` holds the protocols and the shared models only.
- Each source is its own `<Source><Domain>Data` target. It depends on `<Domain>Data`,
  conforms to its protocols, and holds everything source-specific: framework calls,
  authorization, mapping from the source's types.
- `<Domain>UI` and the experience targets depend on `<Domain>Data` only. As with `…Live`,
  only the composition root imports a source target and injects it as the protocol.

```
MediaLibraryView  →  MediaLibraryUI  →  MediaLibraryData   (protocols + shared models)
                                              ↑
                     PhotosLibraryData, FilesLibraryData   (one target per source)
```

**Red flag:** a `switch` over source kinds, or a source's own type (`PHAsset`, a vendor SDK
model), inside `<Domain>Data`, `<Domain>UI` or an experience target. Move it into that
source's target; a new source is then a new target, not edits across the shared ones.
