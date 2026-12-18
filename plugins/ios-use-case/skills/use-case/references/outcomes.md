# Outcome Enums

When the caller branches on what a use case decides, the use case returns an outcome enum. Each case names a branch; `nil` means nothing new applies and the caller keeps its existing path.

```swift
enum InsufficientCreditOutcome: Sendable, Equatable {
    case topUp(TopUpOffer)
    case paywall(PaywallConfig)
}

@Mocked
protocol HandleInsufficientCreditUseCase: Sendable {
    func callAsFunction() async -> InsufficientCreditOutcome?
}
```
