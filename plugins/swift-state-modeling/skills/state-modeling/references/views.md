# View State Examples

Bad → Good pairs for SwiftUI view state. Each heading is a row of the table in `SKILL.md`.

## Contents

- [Bool pairs that exclude each other](#bool-pairs-that-exclude-each-other)
- [An optional that drives behavior](#an-optional-that-drives-behavior)
- [A nil that means a specific state](#a-nil-that-means-a-specific-state)
- [A none or empty sentinel](#a-none-or-empty-sentinel)
- [One optional item for a sheet or alert](#one-optional-item-for-a-sheet-or-alert)
- [Flags that overlap](#flags-that-overlap)
- [A value that is one thing or another](#a-value-that-is-one-thing-or-another)
- [Exhaustive switch, no default](#exhaustive-switch-no-default)
- [Empty strings as parameters](#empty-strings-as-parameters)
- [A second property for the same fact](#a-second-property-for-the-same-fact)

## Bool pairs that exclude each other

Two `Bool`s allow four combinations. If only three can happen, the fourth still compiles, and
every reader must know that it never happens.

```swift
// Bad: isLoading && isEnabled compiles, but never happens
public struct PlaceOrderButtonViewState: Sendable, Hashable {
    public let title: String
    public let isLoading: Bool
    public let isEnabled: Bool
}

// Good: one case per state the button can be in
public enum PlaceOrderButtonViewState: Sendable, Hashable {
    case loading
    case enabled(title: String)
    case disabled(title: String)
}
```

When a case needs several fields, give it a struct: `case enabled(ActivePaymentPickerViewState)`.
The struct holds what only that case needs (the selection, the lock); the other cases carry nothing.

## An optional that drives behavior

The view reads `nil` as a decision ("this row is not a button"), but the type only says "maybe a title".

```swift
// Bad: nil quietly means "the row ignores taps"
public struct DocumentRowViewState: Sendable, Hashable {
    public let name: String
    public let openTitle: String?
}

// Good: the type names what it drives
public enum DocumentOpenState: Sendable, Hashable {
    case unavailable
    case available(title: String)
}

public struct DocumentRowViewState: Sendable, Hashable {
    public let name: String
    public let open: DocumentOpenState
}
```

The body switches once and passes the payload on:

```swift
switch viewState.open {
case .unavailable: rowContent
case .available(let title): openButton(title: title)
}
```

## A nil that means a specific state

Use `Optional` when `nil` means "there is no value". When `nil` stands for a state the view
renders or branches on, give that state a name.

```swift
// Bad: nil means "every asset is already on the device"; only a doc comment says so
public let cloudDownload: CloudDownloadSummary?

// Good
public enum CloudDownloadState: Sendable, Hashable {
    case allLocal
    case downloading(CloudDownloadSummary)
}
```

## A none or empty sentinel

A blank instance passes every check a real value passes. Below, `HostStatus.none.canSubmit` is
`true`. With `nil`, the compiler makes each reader handle "nothing yet".

```swift
// Bad: blank instances stand in for "nothing yet"
public static let none = HostStatus(banners: [], summary: nil, canSubmit: true)
public static let empty = DocumentSheetViewState(rows: [], countText: "", seeAllTitle: "")

// Good: "nothing yet" is nil
@Published private(set) var hostStatus: HostStatus?
public let sheet: DocumentSheetViewState?
```

The same holds for an enum `case none` or `case empty` that carries nothing: remove the case and
make the property optional. (A `case none` also collides with `Optional.none` when the value is optional.)

If the view renders the empty state (copy, an illustration, a button), it is a real state. Keep
it as a case with its own view state: `case empty(EmptyStateViewState)`.

## One optional item for a sheet or alert

A `Bool` beside the item it presents is two sources of truth. When they disagree, the sheet
shows with no item, or the title falls back to `""`.

```swift
// Bad: the title is nil whenever the two states disagree
@State private var isDeleteAlertPresented = false
@State private var pendingDelete: PendingDelete?

.alert(Text(pendingDelete?.title ?? ""), isPresented: $isDeleteAlertPresented) { … }
```

**Sheets.** One `.sheet(item:)` per view, driven by one enum of the sheets the view can show.
No second `.sheet` modifier, no pending-action state, no computed route beside the stored one.

```swift
enum LibrarySheet: String, Identifiable {
    case sort, filter

    var id: String { rawValue }
}

@State private var sheet: LibrarySheet?

.sheet(item: $sheet) { presented in
    switch presented {
    case .sort: SortSheet(viewState: viewState.sortSheet, onAction: onSortAction)
    case .filter: FilterSheet(viewState: viewState.filterSheet, onAction: onFilterAction)
    }
}
```

`@State` holds only which sheet is up. The sheet closure reads its content from `viewState`, so it never goes stale. When the ViewModel presents or dismisses a sheet after async work, publish the optional on the view state instead (as below).

**Alerts.** The optional item is part of the view state the ViewModel publishes. The view builds the binding from it, and a dismissal sends an action, so there is nothing to keep in sync:

```swift
// viewState.deleteAlert: PendingDelete?
.alert(
    viewState.deleteAlert?.title ?? "",
    isPresented: Binding(
        get: { viewState.deleteAlert != nil },
        set: { if !$0 { onAction(.deleteAlertDismissed) } }
    ),
    presenting: viewState.deleteAlert
) { pending in
    Button(pending.confirmTitle, role: .destructive) { onAction(.deleteConfirmed(pending.documentID)) }
} message: { pending in
    Text(pending.message)
}
```

## Flags that overlap

A flag added beside an existing status can contradict it: unread while still uploading.

```swift
// Bad: status and isUnread overlap
public let status: UploadStatus   // .uploading, .ready, .failed
public let isUnread: Bool
```

If the flag applies to one case only, fold it into that case:

```swift
public enum DocumentStatus: Sendable, Hashable {
    case uploading
    case ready(isUnread: Bool)
    case failed
}
```

If the flags are independent and combine freely, use an option set:

```swift
public struct DocumentBadges: OptionSet, Sendable, Hashable {
    public let rawValue: Int
    public init(rawValue: Int) { self.rawValue = rawValue }

    public static let unread = DocumentBadges(rawValue: 1 << 0)
    public static let shared = DocumentBadges(rawValue: 1 << 1)
    public static let pinned = DocumentBadges(rawValue: 1 << 2)
}
```

## A value that is one thing or another

If the view checks one optional and falls back to another field, the state is an enum.

```swift
// Bad: title is read only when albumPicker is nil
public struct LibraryHeaderViewState: Sendable, Hashable {
    public let albumPicker: AlbumPickerViewState?
    public let title: String
}

// Good
public enum LibraryHeaderCenterViewState: Sendable, Hashable {
    case albumPicker(AlbumPickerViewState)
    case title(String)
}
```

```swift
switch viewState.center {
case .albumPicker(let picker): AlbumPickerButton(viewState: picker, onAction: onAction)
case .title(let title): Text(title)
}
```

## Exhaustive switch, no default

An `if`/`else` or a ternary on a kind sends every new case into the `else` branch, and nothing
fails to compile. A `switch` with no `default:` makes each new case a compile error at each
place that must decide.

```swift
// Bad: a third kind silently renders as video
if item.kind == .photo { PhotoView(url: item.url) } else { VideoPlayerView(url: item.url) }
Image(systemName: item.kind == .photo ? "photo" : "film")

// Good
switch item.kind {
case .photo: PhotoView(url: item.url)
case .video: VideoPlayerView(url: item.url)
}
```

Derived values switch too: `var iconName: String { switch kind { case .photo: "photo"; case .video: "film" } }`.

- No `default:` on an enum you own. Group cases that share a branch: `case .photo, .livePhoto:`.
- A server-driven enum's `unknown` case gets its own branch, like any other case.
- `@unknown default:` is only for non-frozen enums from another module, such as SDK enums.

## Empty strings as parameters

`""` for "does not apply" compiles everywhere, and a typo in a raw string compiles too.

```swift
// Bad
struct LibraryEventContext: Sendable {
    let libraryType: String
    let importKind: String
}
static let library = LibraryEventContext(libraryType: "library", importKind: "")

// Good: the import kind exists only on the surface that has one
enum LibrarySurface: Sendable, Hashable {
    case library
    case importPicker(ImportKind)
}
```

The layer that writes the wire format (an analytics recorder, a DTO mapper) maps the enum to strings.

## A second property for the same fact

Two answers to one question drift apart. Keep one owner, and make every reader use it.

```swift
// Bad: isPaymentLocked restates paymentPicker.lock
public struct PaymentPickerViewState: Sendable, Hashable {
    public let selection: PaymentMethodViewState
    public let lock: PaymentLock?
}
var isPaymentLocked: Bool { isProcessing || viewState.paymentPicker.lock != nil }

// Good: the mapper folds each reason into the one lock; all reads use paymentPicker.lock
public enum PaymentLock: Sendable, Hashable {
    case processing
    case orderPlaced
}
```

The same goes for a computed route beside a stored sheet state, and for a `@Published` copy of a
value the view state already holds.
