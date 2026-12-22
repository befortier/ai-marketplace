# Navigation with SwiftUI navigation roots

For apps that navigate with SwiftUI navigation roots (`NavigationStack`). The feature surfaces a navigation value; the composer receives it and returns the composed destination view.

```swift
enum ProductListViewComposer {
    @MainActor
    static func make(session: AppSession) -> some View {
        ProductListView(viewModel: ProductListView.ViewModel(session: session))
            .navigationDestination(for: ProductListNavigationDestination.self) { destination in
                switch destination {
                case .details(let id):
                    ProductDetailsViewComposer.make(session: session, id: id)
                case .support:
                    SupportViewComposer.make(session: session)
                }
            }
    }
}
```

- The feature package defines `ProductListNavigationDestination` (`Sendable, Hashable`), and the view pushes it with `NavigationLink(value:)`. The view still takes only its ViewModel.
- `ProductListView` knows nothing about the screens it leads to. The composer maps each case to the destination composer, passing `session` and the local state each needs.
- `navigationDestination(for:)` works only inside a `NavigationStack`. The app owns the stack: its root, or the composer that presents a flow, wraps the composed view in one.
