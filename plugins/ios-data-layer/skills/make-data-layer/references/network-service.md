# Network Service

Each domain gets its own service — a stateless struct that hits the API and returns DTOs.

## Contents
- Core Shape
- Endpoints
- Tuned Values — on the request
- Where It Lives / Naming / Rules
- Testing

## Core Shape

Feature services inject `NetworkService` from NetworkKit and define their own endpoint types:

```swift
@Mocked
public protocol PointPassService: Sendable {
    func getLanding() async throws -> PointPassLandingDTO
    func getDetails(for id: String) async throws -> PointPassDetailsDTO
}

public struct RemotePointPassService: PointPassService {
    private let networkService: any NetworkService

    public init(networkService: any NetworkService) {
        self.networkService = networkService
    }

    public func getLanding() async throws -> PointPassLandingDTO {
        try await networkService.fetch(from: GetPointPassLandingEndpoint())
    }

    public func getDetails(for id: String) async throws -> PointPassDetailsDTO {
        try await networkService.fetch(from: GetPointPassDetailsEndpoint(id: id))
    }
}
```

## Endpoints

Each service method gets its own endpoint type conforming to `GetEndpoint`, `PostEndpoint`, or `DeleteEndpoint`:

```swift
struct GetPointPassLandingEndpoint: GetEndpoint {
    var baseURL: BaseURL { .api }
    var path: String { "/api/v1/pointpass/landing" }
    var queryParameters: [String: String]? { nil }
    var headers: [String: String]? { nil }
}

struct GetPointPassDetailsEndpoint: GetEndpoint {
    let id: String
    var baseURL: BaseURL { .api }
    var path: String { "/api/v1/pointpass/\(id)/details" }
    var queryParameters: [String: String]? { nil }
    var headers: [String: String]? { nil }
}
```

**Scan the target package** for `NetworkService` usage and the project's `BaseURL` cases before generating. If NetworkKit is not present, use the `create-network-layer` agent to scaffold it first.

## Tuned Values

**A tuned value rides on the request.** A value tuned per caller or remotely (a page limit, a batch size) is a request parameter at every layer: service, repository, use case. It is never an init parameter of the service or repository, nor a static read in a leaf. The package owns the type and its default:

```swift
public struct RewardPageLimit: Sendable, Hashable {
    public let value: Int
    public init(value: Int) { self.value = value }
    public static let `default` = RewardPageLimit(value: 50)
}

// Each layer takes it per request
func getRewards(after cursor: String?, limit: RewardPageLimit) async throws -> RewardPageDTO  // service
func loadRewards(after cursor: String?, limit: RewardPageLimit) async throws -> RewardPage    // repository
```

## Where It Lives

```
Network/
├── <Domain>Service.swift              (protocol)
├── Remote<Domain>Service.swift        (implementation)
└── Get<Resource>Endpoint.swift
```

## Naming

| Protocol | Implementation |
|----------|---------------|
| `<Domain>Service` | `Remote<Domain>Service` |

Endpoint naming: `Get<Resource>Endpoint`, `Post<Resource>Endpoint`, `Delete<Resource>Endpoint`

## Rules

| Rule | Why |
|------|-----|
| Sendable struct | Stateless, concurrency-safe |
| Returns DTO, not domain model | Mapping is the mapper's job |
| `async throws` | Propagates network errors to caller |
| `@Mocked` protocol | Auto-generates test mocks |
| One service per domain | Prevents god-service bloat |
| Inject `any NetworkService` | Mockable in tests without touching HTTP |
| One endpoint type per call | Keeps request configs explicit and testable |
| Tuned values are request params with a package `static let default` | One default; the caller picks the value per request |

## Testing

Assert the endpoint the service passed, not only that `NetworkService` was called:

```swift
@Suite
struct RemotePointPassServiceTests {
    private let networkServiceMock = NetworkServiceMock()
    private let sut: RemotePointPassService

    init() {
        sut = RemotePointPassService(networkService: networkServiceMock)
    }

    @Test("getLanding fetches from correct endpoint and returns DTO")
    func getLanding() async throws {
        let expectedDTO = PointPassLandingDTO.stub()
        networkServiceMock._fetch.implementation = .returns(expectedDTO)

        let result = try await sut.getLanding()

        let invocation = try #require(networkServiceMock._fetch.lastInvocation)
        let endpoint = try #require(invocation.endpoint as? GetPointPassLandingEndpoint)
        #expect(endpoint.path == "/api/v1/pointpass/landing")
        #expect(result == expectedDTO)
    }
}
```
