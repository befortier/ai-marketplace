# View

Views are stateless structs that render ViewState and bubble actions upward. Only the root composing view holds a ViewModel.

## Contents

- The Stateless View Contract
- Action Enums Per Layer
- Action Wrapping
- The Root Composing View
- Body Decomposition
- Each View Gets Only Its Slice
- File Organization
- Previews
- Rules

## The Stateless View Contract

Every child view follows the same two-parameter pattern — data in, actions out:

```swift
struct HeaderView: View {
    let viewState: HeaderViewState
    let onAction: @MainActor (HeaderAction) -> Void

    var body: some View {
        HStack {
            Text(viewState.title)
            Button("Close") { onAction(.closeTapped) }
        }
    }
}
```

Views never own `@State` for data that comes from outside. They never call services, fetch data, or navigate. They render what they're given and report what happened.

**Red flag:** a non-root view that stores a ViewModel, takes a feature-specific type, or filters, sorts or derives display values. It cannot be reused, and the same filter ends up in several layers. Give it the state it shows and the actions it emits; the mapper does the filtering:

```swift
// Bad: coupled to one screen's ViewModel; filters in body
struct ThumbnailStrip: View {
    @ObservedObject var viewModel: PostSheetViewModel
    var body: some View {
        ForEach(viewModel.items.filter(\.isVisible)) { ThumbnailView(item: $0) }
    }
}

// Good: the mapper already filtered; the view renders and reports
struct ThumbnailStrip: View {
    let viewState: ThumbnailStripViewState
    let onAction: @MainActor (ThumbnailStripAction) -> Void
    var body: some View {
        ForEach(viewState.thumbnails) { ThumbnailView(viewState: $0) }
    }
}
```

## Action Enums Per Layer

Each view defines its own action enum describing what can happen in that view:

```swift
enum HeaderAction: Sendable {
    case closeTapped
    case helpTapped
}

enum ContentAction: Sendable {
    case itemTapped(id: String)
    case retryTapped
}
```

Name actions after **what the user did**, not what should happen next. The ViewModel decides the consequence.

**Payloads are complete.** An action carries everything its handler needs — often literally the row's view state (`case rowTapped(RowViewState)`), or the exact fields (`case rowTapped(type: RowType, id: String)`). The ViewModel pulls what it needs off the action's associated values instead of re-deriving it from published state.

## Action Wrapping

Parent views wrap child actions into their own enum so the ViewModel receives a single, routable type:

```swift
enum MyFeatureContentViewEvent: Sendable {
    case headerEvent(HeaderAction)
    case contentEvent(ContentAction)
    case footerEvent(FooterAction)
    case contactSupportTapped
}
```

The parent view wires child closures into the wrapper:

```swift
struct MyFeatureContentView: View {
    let viewState: MyFeatureContentViewState
    let onEvent: @MainActor (MyFeatureContentViewEvent) -> Void

    var body: some View {
        VStack {
            HeaderView(
                viewState: viewState.header,
                onAction: { onEvent(.headerEvent($0)) }
            )
            ContentSectionView(
                viewState: viewState.content,
                onAction: { onEvent(.contentEvent($0)) }
            )
        }
    }
}
```

The ViewModel receives one async handler per layer. Navigation leaves through the injected `onAction` (see [navigation-exit.md](navigation-exit.md)):

```swift
func handleContentViewEvent(_ event: MyFeatureContentViewEvent) async {
    switch event {
    case .headerEvent(let action):
        await handleHeaderAction(action)
    case .contentEvent(let action):
        await handleContentAction(action)
    case .footerEvent(let action):
        await handleFooterAction(action)
    case .contactSupportTapped:
        await onAction(.open(.support))
    }
}
```

## The Root Composing View

The root view is the only view that holds a `@StateObject` ViewModel. It is responsible for:

1. Owning the ViewModel
2. Starting the observation from `.task(id: loadAttempt)`; Retry bumps `loadAttempt`
3. Switching on loading state
4. Wiring child `onAction`/`onEvent` closures to the ViewModel's async handlers

The ViewModel **must** be injected as an `@autoclosure` — `viewModel: @autoclosure @escaping () -> ViewModel`. The feature's exit is the `onAction: (MyFeatureAction) async -> Void` closure injected into that ViewModel, with a `MyFeatureNavigationDestination` payload (see [navigation-exit.md](navigation-exit.md)). The root view takes no navigation closure of its own and observes no published navigation state.

```swift
public struct MyFeatureView: View {
    @StateObject private var viewModel: ViewModel
    @State private var loadAttempt = 0

    public init(viewModel: @autoclosure @escaping () -> ViewModel) {
        self._viewModel = StateObject(wrappedValue: viewModel())
    }

    public var body: some View {
        content
            .task(id: loadAttempt) { await viewModel.start() }
    }

    @ViewBuilder
    private var content: some View {
        switch viewModel.viewState {
        case .loading:
            SkeletonView()
        case .success(let viewState):
            MyFeatureContentView(
                viewState: viewState.content,
                onEvent: { event in Task { await viewModel.handleContentViewEvent(event) } }
            )
        case .failure(let errorViewState):
            ErrorView(
                viewState: errorViewState,
                onRetry: { loadAttempt += 1 }
            )
        }
    }
}
```

Retry bumps `loadAttempt`: SwiftUI cancels the old task and runs `start()` again, which resets to `.loading`. Never start the observation from a `Task { }` in a button: that task outlives the view.

This switches over `FailableLoadingState` (`.loading` / `.success` / `.failure`). The `.failure` case is a real, renderable state — an `ErrorView` with a retry affordance — not a fall-through (see [loading-states.md](loading-states.md#the-failure-case-is-a-real-renderable-view-state)). A feature that can't fail (its parent renders failure) uses `LoadingState` with just `.loading` / `.completed` instead.

No child view below this point knows about the ViewModel, navigation, or loading state.

## Body Decomposition

Keep `body` small by extracting logical sections into `@ViewBuilder` private computed properties:

```swift
// MyFeatureContentView
var body: some View {
    VStack(spacing: 0) {
        headerView
        contentView
        Spacer()
        footerView
    }
    .background(backgroundView)
}

@ViewBuilder
private var headerView: some View {
    HeaderView(
        viewState: viewState.header,
        onAction: { onEvent(.headerEvent($0)) }
    )
}

@ViewBuilder
private var footerView: some View {
    FooterView(
        viewState: viewState.footer,
        onAction: { onEvent(.footerEvent($0)) }
    )
}
```

**Guidelines:**
- Aim for bodies under 30 lines
- One `@ViewBuilder` var per logical section
- Name vars as nouns describing the section (`headerView`, `footerView`, not `makeHeader`)
- Use `@ViewBuilder` when the property needs conditional logic (`if`/`switch`)

**Layout values and animation:**
- A value used once is written at its use site (`.padding(12)`). Only a value shared by two or more places becomes a named constant.
- No manual layout math (computed heights, offsets, progress fractions passed between views). Use `.transition`, `.animation`, `onGeometryChange` or system sheet detents.

## Each View Gets Only Its Slice

Never pass the entire screen state to a child. Each child receives the smallest ViewState it needs:

```swift
// Root passes slices, not the whole thing
HeaderView(viewState: viewState.header, onAction: ...)
ContentView(viewState: viewState.content, onAction: ...)
FooterView(viewState: viewState.footer, onAction: ...)
```

## File Organization

Mirror the view hierarchy in the directory structure. Co-locate each view with its action enum and ViewState. **One entity per file** — never pair two unrelated view states or views in the same file.

```
MyFeature/
├── MyFeatureView.swift                    # Root composing view
├── MyFeatureViewModel.swift
├── MyFeatureViewState.swift               # Top-level state (may wrap content state)
├── MyFeatureViewState+Preview.swift       # `#if DEBUG` preview fixtures
├── MyFeatureAction.swift                  # Exit action; omit for a payload-free single exit
├── MyFeatureNavigationDestination.swift   # Omit for single-exit features
├── Mapper/
│   ├── MyFeatureViewStateMapping.swift
│   └── DefaultMyFeatureViewStateMapper.swift
└── Views/
    ├── ContentView/
    │   ├── MyFeatureContentView.swift
    │   ├── MyFeatureContentViewState.swift
    │   └── MyFeatureContentViewEvent.swift
    ├── Header/
    │   ├── HeaderView.swift
    │   ├── HeaderViewState.swift
    │   └── HeaderAction.swift
    ├── Footer/
    │   ├── FooterView.swift
    │   ├── FooterViewState.swift
    │   └── FooterAction.swift
    ├── Components/              # reusable sub-views shared across sections
    │   └── AvatarView.swift
    └── Shared/
        ├── SkeletonView.swift
        └── ErrorView.swift
```

**Engine-style target (one VM, many phases):** the `Views/` subtree is more structured — the engine core goes in `Views/<EngineName>/`, controls go in `Views/Controls/<ControlName>/`, reusable atoms go in `Views/Components/`, and phase screens go in `Views/Phases/`. See [engine-variant.md](engine-variant.md) for the full layout.

A sub-view with its own ViewState goes in its own file, even when it starts small. For simple features with few views, a flat structure is fine — don't create folders for a single file. `Runner/` is not a valid folder name for a view target.

## Previews

A view with more than one visual state gets one `#Preview` per state, at the bottom of the view file. The fixtures are `#if DEBUG` statics on the view state, in `<X>ViewState+Preview.swift`:

```swift
// HeaderViewState+Preview.swift
#if DEBUG
extension HeaderViewState {
    static let preview = HeaderViewState(title: "Weekly summary")
    static let longTitlePreview = HeaderViewState(title: "A weekly summary title long enough to wrap")
}
#endif

// Bottom of HeaderView.swift (DEBUG-only, like the fixtures)
#if DEBUG
#Preview("Default") { HeaderView(viewState: .preview, onAction: { _ in }) }
#Preview("Long title") { HeaderView(viewState: .longTitlePreview, onAction: { _ in }) }
#endif
```

Commit these per-state previews. Delete scratch preview files made only to check a render.

## Rules

| Rule | Why |
|------|-----|
| Only root view holds `@StateObject` | Single source of truth; children are stateless |
| `viewState + onAction` is the standard contract | Consistent, testable, composable |
| Action enums per layer, wrapped by parents | Type-safe routing without leaking child details |
| Bodies under 30 lines | Readable, scannable, easy to modify |
| Each child gets only its slice of state | No unnecessary coupling between siblings |
| A child never stores a ViewModel or derives display values | Reusable anywhere; the mapper is the one place that decides what shows |
| Values used once sit at the use site; no manual layout math | Fewer constants to keep in sync; system layout adapts |
| No `AnyView` outside preview fixtures | It erases view identity and costs performance |
| One `#Preview` per visual state; fixtures in `<X>ViewState+Preview.swift` | Every state is visible without running the app |
| File structure mirrors view hierarchy | Easy to find and navigate |
