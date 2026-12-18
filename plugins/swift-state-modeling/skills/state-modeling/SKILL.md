---
name: state-modeling
description: Models Swift view state, domain models, DTOs and result types so invalid combinations cannot be written - enums over Bool pairs, Optional over sentinel cases, associated values for kind-specific fields, exhaustive switches with no default branch, required init parameters, one fact in one place, and thrown errors instead of a failure nil. Use when adding a Bool, an optional, a .none or .empty case, a kind or type field, a `default:` branch, a defaulted parameter, or a second property for a fact that a type already holds.
---

# State Modeling

A type holds only the states that can happen. If two fields can disagree, or a reader needs a
comment to know what `nil`, `false` or `""` means, change the type.

A lone `Bool` for one independent yes/no fact (`isSelected`) is fine. The table covers the rest.

## Before you add a field

| I am about to add… | Do this instead | Example |
|---|---|---|
| A second `Bool` whose combinations are not all valid (`isLoading` + `isEnabled`) | One enum, one case per valid state | [views](references/views.md#bool-pairs-that-exclude-each-other) |
| A `Bool` that names a kind (`isPhoto`, `isDesign`) | A `Kind` enum, switched exhaustively | [models](references/models.md#a-bool-that-names-a-kind) |
| An optional whose `nil` decides behavior (`openTitle: String?` decides if a row is a button) | An enum that names the states: `.unavailable`, `.available(title:)` | [views](references/views.md#an-optional-that-drives-behavior) |
| An optional whose `nil` means one specific state ("every asset is local") | A named case: `.allLocal`, `.downloading(Summary)` | [views](references/views.md#a-nil-that-means-a-specific-state) |
| A `.none` or `.empty` case, or a blank `static let empty` instance, for "nothing yet" | `Optional`: `nil` is the nothing. If the view renders the empty state, keep `case empty(EmptyStateViewState)` | [views](references/views.md#a-none-or-empty-sentinel) |
| `isPresented: Bool` beside the item a sheet or alert shows | One optional item drives the presentation | [views](references/views.md#one-optional-item-for-a-sheet-or-alert) |
| A flag that overlaps an existing status (`status` + `isUnread`) | Fold it into the case it applies to, or an `OptionSet` if the flags combine freely | [views](references/views.md#flags-that-overlap) |
| A field that is read only when another is `nil` (`picker?` + `title`) | `enum { case picker(…); case title(String) }` | [views](references/views.md#a-value-that-is-one-thing-or-another) |
| `if kind == .a { } else { }`, a ternary on a kind, or `default:` over your own enum | An exhaustive `switch`, no `default:` | [views](references/views.md#exhaustive-switch-no-default) |
| A `String` parameter that is `""` when it does not apply | An enum, or an optional | [views](references/views.md#empty-strings-as-parameters) |
| A field that only some kinds use (`duration` on a photo) | An associated value on that kind's case | [models](references/models.md#kind-specific-fields-are-associated-values) |
| One field per kind (`photoCount`, `videoCount`) | `[Kind: Int]` | [models](references/models.md#counts-per-kind-are-a-dictionary) |
| A default value on a DTO, model, view state or request init (`= nil`, `= false`) | A required parameter, passed at every call site, tests too | [models](references/models.md#no-default-parameter-values) |
| A property that restates a fact another property holds (`isLocked` beside `lock`, `isInCloud` copied onto a wrapper) | One owner; read through it | [views](references/views.md#a-second-property-for-the-same-fact), [models](references/models.md#one-fact-lives-in-one-place) |
| A `nil` or `false` return that means "it failed" | `throws` an error enum that names the reason; `nil` only for "absent" | [models](references/models.md#optional-means-absent-never-failed) |

## Scope

- Apply the table to new types and to the fields you add. Leave existing types you do not change as they are, and flag them.
- Before you finish, find the row for each new `Bool`, optional, `default:`, `""` and defaulted parameter in your diff.

## References

- [references/views.md](references/views.md): view state, SwiftUI presentation and switches.
- [references/models.md](references/models.md): domain models, DTOs, requests, and absence vs failure.
