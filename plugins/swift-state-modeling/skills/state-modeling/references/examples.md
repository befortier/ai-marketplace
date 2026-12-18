# Examples

## Contents

- [Bool pairs become an enum](#bool-pairs-become-an-enum)
- [A Bool that names a kind](#a-bool-that-names-a-kind)
- [A nil that means a state](#a-nil-that-means-a-state)
- [Fields only one case uses](#fields-only-one-case-uses)
- [No sentinels](#no-sentinels)
- [Exhaustive switch, no default](#exhaustive-switch-no-default)
- [No default parameter values](#no-default-parameter-values)
- [One fact in one place](#one-fact-in-one-place)
- [Optional means absent, never failed](#optional-means-absent-never-failed)

## Bool pairs become an enum

```swift
// Bad: isUploading && didFail compiles, but never happens
let isUploading: Bool
let didFail: Bool

// Good: one case per valid state
enum UploadStatus { case uploading, failed, done }
```

## A Bool that names a kind

```swift
// Bad: a third role needs a second Bool, and then both can be true
let isAdmin: Bool

// Good
enum Role { case admin, member }
let role: Role
```

## A nil that means a state

```swift
// Bad: nil quietly means "read-only"
let editTitle: String?

// Good: the type names the state nil stood for
enum EditAccess { case readOnly, editable(title: String) }
```

## Fields only one case uses

```swift
// Bad: a cash payment with a card number compiles
let method: PaymentMethod  // .card or .cash
let cardLast4: String?     // nil for cash

// Good: only a card carries a card number
enum Payment { case card(last4: String), cash }
```

## No sentinels

```swift
// Bad: blank values pass every check a real value passes
static let empty = Profile(name: "", email: "")
let nickname: String  // "" when unset

// Good: "nothing" is nil, and each reader must handle it
let profile: Profile?
let nickname: String?
```

## Exhaustive switch, no default

```swift
// Bad: a new role silently takes the else branch
let label = role == .admin ? "Admin" : "Member"

// Good: a new case is a compile error here
let label = switch role {
case .admin: "Admin"
case .member: "Member"
}
```

Group cases that share a branch (`case .a, .b:`). `@unknown default:` is only for non-frozen enums from another module.

## No default parameter values

```swift
// Bad: a new field ships with its default; no caller decides
init(id: String, title: String, isPinned: Bool = false)

// Good: the compiler lists every call site
init(id: String, title: String, isPinned: Bool)
```

Test stub factories keep their defaults.

## One fact in one place

```swift
// Bad: isLocked restates lock; the two can disagree
let lock: Lock?
let isLocked: Bool

// Good: one owner; readers check lock != nil
let lock: Lock?
```

## Optional means absent, never failed

`nil` means "there is no value". A failure throws an error that names the reason.

```swift
// Bad: nil covers "not found", "no access" and "corrupt"
func loadDraft(id: String) async -> Draft?

// Good
enum LoadDraftError: Error { case notFound, noAccess, corrupt }
func loadDraft(id: String) async throws -> Draft  // throws LoadDraftError
```
