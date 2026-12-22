View target: a feature/screen. Composes this domain's UI + Data behind a ViewModel.

- Common Folders or file structure: `View`, `ViewModel`, `ViewState`, `<Feature>NavigationDestination`, `Mapper/` (protocol + `Default*` in separate files).
- ViewModel owns state and handles actions; map domain → `ViewState`, modelling loading/failure states.
- Defer navigation upward through one `onAction: (<Feature>Action) async -> Void`; navigation leaves as a `<Feature>NavigationDestination` and the composer decides where it goes. No published navigation state.
- IMPORTANT: no composition or dependency-graph wiring here — the ViewModel receives its dependencies, it does not build them.

See the ios-view-architecture skill for rationale + structure.
