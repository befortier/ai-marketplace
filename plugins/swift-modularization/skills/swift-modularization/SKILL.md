---
name: swift-modularization
description: Conventions for structuring a Swift app into SwiftPM packages — infrastructure vs domain clusters, Live/non-Live splits for injection, dependency direction, and a thin composition root. Use when organizing modules or deciding where code lives, including where a logger, a feature's analytics events, source-specific code in a shared package, or a cross-cutting behavior such as retry or upload reuse belongs.
---

# Swift Modularization

## Overview

Structure a Swift app as SwiftPM packages organized **by area** — one package per
infrastructure capability or product domain, each exposing several small library
**targets** — with a clear dependency direction and a thin app target that only wires
things together. There are two package kinds — infrastructure and domain — and
everything testable is a protocol.

**Group by area, not by module.** The package is the unit for a capability or domain;
the modules inside it are targets + products. A `Networking` package exposes `Networking`
+ `NetworkingLive`; a `Chat` package exposes `ChatData` + `ChatUI` + `ChatView`. Prefer one
package with several targets over a package per module — far fewer manifests, cleaner
area boundaries, same enforced dependency direction.

## One type per file

A file holds **one primary type**. Name the file after it (`ChatMessage.swift` holds
`ChatMessage`). Small, tightly-coupled companions of that type may share its file — a
private helper, a nested enum, the type's own `extension`s — but a second top-level type
that stands on its own gets its own file. If a file accretes unrelated types, split it.
This keeps types findable by filename and packages reviewable by directory.

## Where code lives

The app target only composes. Code that does work lives in the package that owns it.

| Bad | Good |
|---|---|
| Infra (a logger, an analytics client, a file-system wrapper) written in the app target | An infrastructure package; the app target only wires it |
| A feature's analytics events or its recorder defined in the app target | The package whose code records them owns the events and the recorder protocol |
| Source-specific code (one provider's fetch, auth or mapping) inside a shared package | A `<Source><Domain>Data` target that conforms to the shared package's protocols → [domain-clusters.md](references/domain-clusters.md) |
| A cross-cutting behavior (reuse, content keys, retry) flag-checked and wired at each product call site, or keyed on a feature type | The infra layer owns it behind one flag, keyed by a protocol the caller conforms to → [infrastructure-packages.md](references/infrastructure-packages.md) |

## Where to look

Open the reference for what you're doing:

- **An infrastructure capability and its abstraction / `Live` target split, or a
  cross-cutting behavior every caller should get for free** →
  [references/infrastructure-packages.md](references/infrastructure-packages.md)
- **Slicing a product domain into targets (Data / UI / per-experience) within one
  package, the dependency direction between them, and one target per source** →
  [references/domain-clusters.md](references/domain-clusters.md)
- **Authoring a package that exposes multiple targets/products** →
  [references/package-new-package.md](references/package-new-package.md)
- **Maintaining the app target's `Package.swift` dependencies** →
  [references/package-app-dependencies.md](references/package-app-dependencies.md)
- **What goes in a per-package / per-target `CLAUDE.md` — the content model, per-type
  conventions, and best-practices** → the **`ios-package-context`** skill (authoritative).
- **Generating the `CLAUDE.md` skeletons (scaffold scripts + templates + the additive-tier
  model)** → [references/claude-md-scaffolding.md](references/claude-md-scaffolding.md)

## Composition is a separate skill

This skill stops at the package boundary: each package exposes raw initializers and
abstractions and does **not** wire itself. The app target is a thin composition root that
pulls the `…Live` products and assembles the graph — but the rules for *how* to compose
(stateless composers, session scopes, navigation inference) belong to the dedicated
**`ios-composition`** skill, and the scope-lived state holders they assemble belong to the
**`ios-container`** skill. Defer all composition and container specifics to those skills.
