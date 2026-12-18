# Mapper

The Mapper transforms domain models into view state. It is the only place where domain types are converted to view-renderable types.

## Contents

- [Core Shape](#core-shape)
- [Where It Lives](#where-it-lives)
- [Reusable Component Mappers](#reusable-component-mappers)
- [Injection](#injection)
- [Feature Flags That Only Hide or Show UI](#feature-flags-that-only-hide-or-show-ui)
- [Mapping Errors](#mapping-errors)
- [Rules](#rules)

## Core Shape

The protocol is `<X>ViewStateMapping`; the implementation is `Default<X>ViewStateMapper`. `map` does not throw (for the one exception, see [Mapping Errors](#mapping-errors)).

```swift
@Mocked
public protocol MyViewStateMapping: Sendable {
    func map(_ model: MyDomainModel) -> MyViewState
    func map(_ error: LoadError) -> ErrorViewState
}

public struct DefaultMyViewStateMapper: MyViewStateMapping {
    public init() {}

    public func map(_ model: MyDomainModel) -> MyViewState {
        MyViewState(
            title: model.name,
            isButtonEnabled: model.status == .active
        )
    }

    public func map(_ error: LoadError) -> ErrorViewState {
        ErrorViewState(title: "Something went wrong", message: "Try again.", retryButtonTitle: "Retry")
    }
}
```

Map with a mapper, never with an `init(from:)` extension on a view state or model: an init hides the mapping from injection and tests.

## Where It Lives

```
MyFeature/
└── Mapper/
    ├── MyViewStateMapping.swift        // Protocol
    └── DefaultMyViewStateMapper.swift  // Implementation
```

When a mapper builds more than one sub-ViewState, split it: one sub-mapper per sub-ViewState, injected into the parent mapper.

```
Mapper/
├── MyViewStateMapping.swift
├── DefaultMyViewStateMapper.swift
├── DefaultHeaderViewStateMapper.swift
└── Sections/
    ├── DefaultSectionAViewStateMapper.swift
    └── DefaultSectionBViewStateMapper.swift
```

## Reusable Component Mappers

When a component is reused across features, its mapper lives next to the component — not inside any one feature's `Mapper/` directory. This lets other mappers inject and compose it.

```
SharedComponents/
├── RewardBadge/
│   ├── RewardBadgeView.swift
│   ├── RewardBadgeViewState.swift
│   ├── RewardBadgeViewStateMapping.swift          // Lives with the component
│   └── DefaultRewardBadgeViewStateMapper.swift
```

Other mappers inject it as a dependency. The designated init takes it as a required parameter:

```swift
public struct DefaultItemDetailViewStateMapper: ItemDetailViewStateMapping {
    private let badgeMapper: any RewardBadgeViewStateMapping

    public init(badgeMapper: any RewardBadgeViewStateMapping) {
        self.badgeMapper = badgeMapper
    }

    public func map(_ item: Item) -> ItemDetailViewState {
        ItemDetailViewState(
            badge: badgeMapper.map(item.reward),
            ...
        )
    }
}
```

The default wiring lives in a convenience init in `<Type>+Init.swift`, never as a default argument:

```swift
// DefaultItemDetailViewStateMapper+Init.swift
extension DefaultItemDetailViewStateMapper {
    public init() {
        self.init(badgeMapper: DefaultRewardBadgeViewStateMapper())
    }
}
```

## Injection

The Mapper is injected into the ViewModel as a protocol dependency, as a required parameter with no default value:

```swift
final class ViewModel: ObservableObject {
    private let mapper: any MyViewStateMapping

    init(mapper: any MyViewStateMapping) { ... }
}
```

## Feature Flags That Only Hide or Show UI

If a feature flag only decides whether some UI shows, the mapper takes it as an init `Bool`. Composition reads the flag and passes the `Bool`; use cases and views never read it. Use this only when the data is already fetched today and nothing new runs because of the flag. If the feature adds a fetch, write, analytics event or subscription, that behavior needs its own check in the layer that owns it; composition passes the same flag to both the owner and the mapper. See the `ios-composition` skill, Feature flags and remote values.

```swift
public struct DefaultRowViewStateMapper: RowViewStateMapping {
    private let showsUnreadBadge: Bool

    public init(showsUnreadBadge: Bool) {
        self.showsUnreadBadge = showsUnreadBadge
    }

    public func map(_ item: Item) -> RowViewState {
        RowViewState(title: item.title, showsUnreadBadge: showsUnreadBadge && item.isUnread)
    }
}
```

## Mapping Errors

If the domain model can hold a value the view cannot render, `map` throws a typed error instead of a generic one: `func map(_ model: MyDomainModel) throws(MyMappingError) -> MyViewState`. The caller maps the error to its failure view state.

```swift
enum MyMappingError: Error {
    case missingRequiredField(String)
    case unsupportedVariant(String)
}
```

## Rules

| Rule | Why |
|------|-----|
| `<X>ViewStateMapping` protocol + `Default<X>ViewStateMapper` | Enables mock injection in tests |
| Mapper conforms to `Sendable` | May be called from async contexts |
| No domain types leak into ViewState | Views are isolated from API changes |
| A mapper, never an `init(from:)` on a view state or model | The mapping stays injectable and testable |
| One sub-mapper per sub-ViewState | Each mapper stays small, with a small test surface |
| Dependencies are required init parameters; defaults live in `+Init` | No hidden wiring in the designated init |
| A flag that only hides UI over data that already flows is a mapper init `Bool` | One layer decides visibility; new behavior needs its own check in its owning layer |
| `map` does not throw, except a typed error for unrenderable input | Callers handle specific failures |
