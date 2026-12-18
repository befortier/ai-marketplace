---
name: create-view
description: Scaffolds iOS SwiftUI features in a consistent architecture — ViewModel, ViewState, Mapper, loading and error states, previews, and navigation — and gives the recipe for adding a feature to an existing ViewModel. Use when creating a new view, feature, or screen in a SwiftUI project, or when adding state, actions, or one-time effects to an existing ViewModel or view.
---

# Create View

Scaffold a new SwiftUI feature: ViewState, ViewModel, Mapper, loading states, and navigation exit.

## Quick Start

Gather these inputs, then generate:

1. **Feature name** — e.g. `OrderDetail`, `ProfileSettings`
2. **Data source** — What domain model drives this view? Does it load async?
3. **Sections** — What distinct visual sections does the screen have?
4. **Navigation exits** — Where can the user go? How many distinct destinations?

If the feature is a **multi-step flow driven by a single ViewModel** (not independent screens), read [references/engine-variant.md](references/engine-variant.md) first — it has a different shape.

## Architecture Overview

```
MyFeature/
├── MyFeatureView.swift              # SwiftUI view (stateless, receives ViewState)
├── MyFeatureViewModel.swift         # Owns state, handles actions, orchestrates
├── MyFeatureViewState.swift         # Immutable value types the view renders
├── MyFeatureViewState+Preview.swift # `#if DEBUG` static fixtures for the #Previews
├── MyFeatureAction.swift            # Exit action; omit for a payload-free single exit
├── MyFeatureNavigationDestination.swift # Multi-destination only; omit for single-exit
└── Mapper/
    ├── MyFeatureViewStateMapping.swift      # Protocol
    └── DefaultMyFeatureViewStateMapper.swift
```

For sub-views, place them under `Views/` — see [File Structure](#file-structure).

## Steps

**1. ViewState** — Read [references/view-state.md](references/view-state.md). Key rules:
- `Sendable, Hashable` (struct or enum)
- `let` for data from outside; `var` only for view-owned transitions
- No domain types; compose nested view states for complex screens

**2. Exit pattern** — Read [references/navigation-exit.md](references/navigation-exit.md). Key rules:
- One injected async closure: `onAction: (MyFeatureAction) async -> Void` — non-throwing, awaited from handlers
- No published navigation state; navigation payloads are a `NavigationDestination` enum (`Sendable, Hashable`)
- Feature never navigates itself

**3. Mapper** — Read [references/mapper.md](references/mapper.md). `MyFeatureViewStateMapping` protocol + `DefaultMyFeatureViewStateMapper`; `Sendable`; domain in, view state out; injected into ViewModel.

**4. ViewModel** — Read [references/view-model.md](references/view-model.md). `@MainActor final class` + `ObservableObject` + `@Published` (`@Observable` needs iOS 17); `@Published private(set) viewState` is the **only** stored state; dependencies as protocols; async handlers, one per view layer — the view owns task lifetimes. Adding a feature to an existing ViewModel that does not follow this shape? Use [Editing a Legacy ViewModel](references/view-model.md#editing-a-legacy-viewmodel).

**5. Loading strategy** — Read [references/loading-states.md](references/loading-states.md) for `LoadingState` vs `FailableLoadingState`.

**6. Views** — Read [references/view.md](references/view.md). Key rules:
- Only the root view holds `@StateObject`
- Every child view is stateless: `(viewState:, onAction:)` — data in, actions out. Red flag: a child view that stores a ViewModel, or that filters, sorts or derives display values (the mapper does that)
- Action enum per view layer; parents wrap child actions before routing to ViewModel
- Bodies under 30 lines; extract sections as `@ViewBuilder` computed properties
- Lists and sections stay non-generic about row parts. When a row needs a caller-supplied part (a trailing menu, a badge), make the **row** generic over that slot and give the list/section a row builder `(RowViewState) -> Row`; the caller composes the row. Do not thread slot generics through list or section types.
- A view with more than one visual state gets one `#Preview` per state, at the bottom of its file; fixtures live in `<X>ViewState+Preview.swift`

## File Structure

One entity per file. Co-locate each view's ViewState and Action/Event enum in the same folder.

```
Views/
├── ContentView/
│   ├── MyFeatureContentView.swift
│   ├── MyFeatureContentViewState.swift
│   └── MyFeatureContentViewEvent.swift
├── Header/
│   ├── HeaderView.swift
│   ├── HeaderViewState.swift
│   └── HeaderAction.swift
├── Components/          # reusable sub-views shared across sections
└── Shared/
    ├── SkeletonView.swift
    └── ErrorView.swift
```

For an engine-style view target (one VM, many phases) the layout is more structured — see [references/engine-variant.md](references/engine-variant.md) for `Views/<Engine>/`, `Controls/<Name>/`, `Components/`, `Phases/`.

**Rules:**
- One entity per file — never pair two unrelated view states in one file
- Folder only when a section has 2+ files
- `Runner/` is **not** a valid folder name for a view target

## Guidelines

- **Scan the project first.** Use existing names and layout when you edit existing code. A NEW type follows this skill, not a neighbour's legacy pattern (flat flags, statics, a `Mapper` protocol). When the surrounding ViewModel holds flat flags, do not copy them: follow [Editing a Legacy ViewModel](references/view-model.md#editing-a-legacy-viewmodel).
- **Don't over-generate.** A static info view doesn't need a Mapper or NavigationDestination.
- **Actions bubble up, state flows down.** Views never mutate state directly.
- **Each sub-view gets only its slice.** Don't pass the full screen state to a child.
- **Single exit = payload-free closure.** Only introduce `NavigationDestination` for multiple distinct destinations.
