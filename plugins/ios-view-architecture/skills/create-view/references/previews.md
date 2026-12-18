# Writing Previews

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
