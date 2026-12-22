# Navigation with a navigation handler

For apps that navigate through an imperative navigator (push, present, dismiss) instead of SwiftUI navigation roots. `Navigator` below stands for the app's own navigation type.

The feature sends its `Action` out through `onAction`. Some cases navigate; some do not (`.changeUserName`). The app maps the navigation cases to a small app-side `<Feature>NavigationRequest`, and the handler switches exhaustively over that type only. A non-navigation action goes to other app code, never to the handler.

```swift
// Feature package: the feature's exit.
public enum ProfileAction: Sendable, Hashable {
    case openRow(id: String)
    case openSettings
    case changeUserName(String)
}

// App target: only the navigation this app handles.
enum ProfileNavigationRequest {
    case openRow(id: String)
    case openSettings
}

enum ProfileViewComposer {
    @MainActor
    static func make(session: AppSession, navigator: Navigator) -> ProfileView {
        let handler = DefaultProfileNavigationHandler(session: session, navigator: navigator)
        let changeUserName = DefaultChangeUserNameUseCase(session: session)
        let onAction: (ProfileAction) async -> Void = { action in
            switch action {
            case .openRow(let id): handler.handle(.openRow(id: id))
            case .openSettings: handler.handle(.openSettings)
            case .changeUserName(let name): await changeUserName(name)  // not navigation: other app code
            }
        }
        return ProfileView(viewModel: ProfileView.ViewModel(session: session, onAction: onAction))
    }
}

@MainActor
final class DefaultProfileNavigationHandler {
    private let session: AppSession
    private let navigator: Navigator

    init(session: AppSession, navigator: Navigator) {
        self.session = session
        self.navigator = navigator
    }

    func handle(_ request: ProfileNavigationRequest) {
        switch request {
        case .openRow(let id):
            navigator.push(RowDetailViewComposer.make(session: session, id: id))
        case .openSettings:
            navigator.present(SettingsViewComposer.make(session: session))
        }
    }
}
```

The composer's `onAction` closure is the mapping: one exhaustive switch, no logic. The handler lives in the app next to the composers, performs the effects (push, present, dismiss, a failure toast) inline or in private funcs, and holds nothing worth a test.
