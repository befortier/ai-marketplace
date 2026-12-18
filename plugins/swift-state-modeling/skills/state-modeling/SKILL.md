---
name: state-modeling
description: Shapes Swift view states, domain models and DTOs so invalid states cannot be written — enums over Bool pairs, no sentinels, exhaustive switches, required parameters, one fact in one place, thrown errors instead of a failure nil. Use when adding a Bool, an optional, a .none or .empty case, a kind field, a `default:` branch or a defaulted parameter.
---

# State Modeling

A type holds only the states that can happen. If two fields can disagree, or a reader needs a
comment to know what `nil`, `false` or `""` means, change the type.

A lone `Bool` for one independent yes/no fact (`isSelected`) is fine. The table covers the rest.

A domain model stores plain, readable facts. Transformed and derived values belong to the view state; the mapper builds them.

## Before you add a field

| I am about to add… | Do this instead | Example |
|---|---|---|
| A second `Bool`, or a flag beside a status, whose combinations are not all valid (`isLoading` + `isEnabled`) | One enum, one case per valid state. A flag that applies to one case moves into it; flags that combine freely are an `OptionSet` | [example](references/examples.md#bool-pairs-become-an-enum) |
| A `Bool` that names a kind (`isAdmin`) | A `Kind` enum, switched exhaustively | [example](references/examples.md#a-bool-that-names-a-kind) |
| An optional whose `nil` stands for a state the reader branches on | An enum that names each state | [example](references/examples.md#a-nil-that-means-a-state) |
| A field that only one case or kind uses, or that is read only when another field is `nil` | An associated value on the case that uses it | [example](references/examples.md#fields-only-one-case-uses) |
| A stand-in for "nothing": `case none`, `case empty`, a blank `static let empty`, a `""` | `Optional`: `nil` is the nothing. An empty state with its own content is a real case | [example](references/examples.md#no-sentinels) |
| `if`/`else` or a ternary on a kind, or `default:` over your own enum | An exhaustive `switch`, no `default:` | [example](references/examples.md#exhaustive-switch-no-default) |
| A default value on a data type's init (`= nil`, `= false`) | A required parameter, passed at every call site, tests too | [example](references/examples.md#no-default-parameter-values) |
| A property that restates a fact another property holds (`isLocked` beside `lock`) | One owner; read through it | [example](references/examples.md#one-fact-in-one-place) |
| A `nil` or `false` return that means "it failed" | `throws` an error that names the reason; `nil` only for "absent" | [example](references/examples.md#optional-means-absent-never-failed) |

## Scope

- Apply the table to new types and to the fields you add. Leave existing types you do not change as they are, and flag them.
- Before you finish, find the row for each new `Bool`, optional, `default:`, `""` and defaulted parameter in your diff.

## References

- [references/examples.md](references/examples.md): one short Bad → Good pair per row.
