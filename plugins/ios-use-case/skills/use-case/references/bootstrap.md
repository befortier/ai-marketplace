# Bootstrap Use Cases

Launch or cleanup work is a bootstrap use case that the app starts at session start. Never start it from a ViewModel or the app delegate. A bootstrap use case is a plain `Sendable` struct, not `@MainActor`.

There are two kinds:

- **Per feature domain** — e.g. `BootstrapPointPassUseCase`: sets up the domain's stores and subscriptions. The `ios-container` skill has the sample.
- **Cross-cutting** — e.g. `PruneStaleDataUseCase`: checks several domains for stale data and prunes it. One use case runs every sweep; a new domain extends it instead of adding a sibling.

Bootstrap work lives as long as the scope, never a view. Work that must stop on sign-out is sync and stores its `Task` in its container; work that may run to the end is async.
