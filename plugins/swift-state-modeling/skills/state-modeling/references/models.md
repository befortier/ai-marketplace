# Model Examples

Bad → Good pairs for domain models, DTOs, requests and result types. Each heading is a row of
the table in `SKILL.md`. The examples use one media library domain.

## Contents

- [No default parameter values](#no-default-parameter-values)
- [A Bool that names a kind](#a-bool-that-names-a-kind)
- [Kind-specific fields are associated values](#kind-specific-fields-are-associated-values)
- [Counts per kind are a dictionary](#counts-per-kind-are-a-dictionary)
- [One fact lives in one place](#one-fact-lives-in-one-place)
- [Optional means absent, never failed](#optional-means-absent-never-failed)

## No default parameter values

A default hides a new field from every call site. Nothing forces a caller to decide, so the
field ships with the default where it should not.

```swift
// Bad: no caller is made to choose
public init(id: String, title: String, thumbnailURL: URL?, isDesign: Bool = false)
public init(id: String, title: String, kindCounts: ProjectKindCounts? = nil)

// Good: required; the compiler lists every call site
public init(id: String, title: String, thumbnailURL: URL?, kind: ProjectKind)
public init(id: String, title: String, countsByKind: [ProjectKind: Int])
```

- This applies to DTOs, domain models, view states and requests. When you add a field, pass it
  at every call site, tests included.
- Test stub factories (`static func stub(id: String = "1", …)`) keep their defaults. They fill
  the fields a test does not read.
- Dependencies follow the same rule: the designated init requires each one, and a convenience
  init in `Type+Init.swift` supplies the live ones.

## A Bool that names a kind

A second kind needs a second `Bool`, and then both can be `true`.

```swift
// Bad
public let isPhoto: Bool

// Good
public enum MediaKind: Sendable, Hashable, CaseIterable {
    case photo
    case video
}
public let kind: MediaKind
```

Every read of `kind` is an exhaustive `switch` (see `views.md`, "Exhaustive switch, no default").
DTOs keep the wire `String`; the mapper builds the enum.

## Kind-specific fields are associated values

A field that only some kinds use is `nil` for the others, and nothing stops a photo with a duration.

```swift
// Bad
public struct MediaItem: Sendable, Hashable, Identifiable {
    public let id: String
    public let kind: MediaKind
    public let durationSeconds: Double?   // nil for photos
}

// Good: only a video can carry a duration
public enum MediaContent: Sendable, Hashable {
    case photo
    case video(duration: Duration)
}

public struct MediaItem: Sendable, Hashable, Identifiable {
    public let id: String
    public let content: MediaContent
}
```

If callers also need the bare kind, derive it; do not store it beside `content`:

```swift
extension MediaContent {
    public var kind: MediaKind {
        switch self {
        case .photo: .photo
        case .video: .video
        }
    }
}
```

## Counts per kind are a dictionary

One field per kind means each new kind adds a field, an init parameter, a mapper branch and a
display branch.

```swift
// Bad
public struct AlbumKindCounts: Sendable, Hashable {
    public let photos: Int?
    public let videos: Int?
}

// Good: a new kind is one enum case
public let countsByKind: [MediaKind: Int]
```

The DTO keeps `[String: Int]`; the mapper builds `[MediaKind: Int]`. Consumers iterate the
enum, so a new kind needs no new branch:

```swift
let badges = MediaKind.allCases.compactMap { kind -> CountBadgeViewState? in
    guard let count = album.countsByKind[kind], count > 0 else { return nil }
    return CountBadgeViewState(kind: kind, count: count)
}
```

## One fact lives in one place

A copy of a fact goes stale when the original changes. Before you add a field, check the types
this one holds or is held by. If one already has the fact, read it from there.

```swift
// Bad: the entry copies a fact the item already holds; it is stale once the item downloads
public struct SelectionEntry: Sendable, Hashable {
    public let item: MediaItem        // has isInCloud
    public let isInCloud: Bool
}

// Good: one owner; read entry.item.isInCloud
public struct SelectionEntry: Sendable, Hashable {
    public let item: MediaItem
}
```

The same holds across stores: two stores that both track which items are claimed become one.

## Optional means absent, never failed

`nil` answers "there is no value". A failure (no access, a missing record that must exist, an I/O
error) throws an error enum that names the reason. The caller can then log the reason and choose
the UX. In the same way, a `Bool` return means the answer, never "it failed".

```swift
// Bad: nil covers "no permission", "asset deleted" and "unsupported type"
func details(for assetID: String) async -> AssetDetails?

// Bad: false hides why the write failed
func writeThumbnail(for assetID: String, to url: URL) async -> Bool

// Good
public enum AssetDetailsError: Error, Sendable, Hashable {
    case noReadAccess
    case notFound(assetID: String)
    case unsupportedMediaType
}

func details(for assetID: String) async throws -> AssetDetails       // throws AssetDetailsError
func writeThumbnail(for assetID: String, to url: URL) async throws   // throws ThumbnailWriteError
```

When you wrap an error, keep the reason:

```swift
// Bad: the reason is dropped
catch { throw DescribeAssetError.needsFallback }

// Good
catch let reason as AssetDetailsError { throw DescribeAssetError.detailsUnavailable(reason) }
```

- `Optional` is right when absence is a normal answer and nothing failed:
  `func cachedThumbnailURL(for assetID: String) -> URL?`.
- A mutation on an unknown id throws (`AssetStoreError.unknownID`). It does not return silently.
- A server error code becomes an enum case in the mapper (`ConnectError.accountNotEligible`).
  Do not pass the raw `String` code up.
