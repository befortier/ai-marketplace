# Feature Flags

How a flag reaches the code it gates, and where that code checks it. These rules apply to every layer, not only use cases.

## Who reads the flag

Composition reads the flag source and hands over one of:

- a `Bool`, for a kill switch whose value is fixed for the life of the type;
- a `@Sendable () -> Bool`, for a late read: a flag that may flip after the type is built, a flag the provider may not have loaded yet, and any read that records an exposure, such as an experiment.

Nothing below composition touches the flag source.

## Where it is checked

- **Kill switch:** checked once, first, at the entry of the layer that owns the behavior. Off runs today's path.
- **Experiment, or any read that records an exposure:** checked once, last, after every other guard has decided the user reached the affected condition.
- **Not loaded:** a read before the provider has loaded counts as off for that call. Never store the result; never read it through a lazy property.
- **One consumer:** aim for one consumer per flag. When the UI and a behavior both need it, each checks it once, in its own layer.
- **UI only:** a flag that only shows or hides UI over data that already flows is a mapper init `Bool` (see the `ios-view-architecture:create-view` skill, mapper reference).
- **Dependencies stay non-optional:** the flag decides whether a dependency is used, never whether it exists.

```swift
struct DefaultSyncProjectUseCase: SyncProjectUseCase {
    private let isEnabled: @Sendable () -> Bool    // late read: the flag can flip after launch
    private let repository: any ProjectRepository  // never `(any ProjectRepository)?`

    init(isEnabled: @escaping @Sendable () -> Bool, repository: any ProjectRepository) {
        self.isEnabled = isEnabled
        self.repository = repository
    }

    func callAsFunction(projectId: String) async throws {
        guard isEnabled() else { return }  // off: nothing new runs; an existing behavior calls its old path here
        try await repository.sync(projectId: projectId)
    }
}
```
