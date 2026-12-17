# DTO

Data Transfer Objects decode API responses into typed Swift structs. They mirror the API shape exactly — no normalization, no logic.

## Contents
- Core Shape
- Where It Lives
- CodingKeys
- Rules
- Testing — only DTOs with custom keys or decoding

## Core Shape

```swift
public struct PointPassLandingDTO: Decodable, Sendable, Hashable {
    public let seasonID: String
    public let title: String
    public let progress: ProgressDTO
    public let rewards: [RewardDTO]
    public let status: String          // NOT an enum — backward compat
    public let imageURL: String?       // String, not URL — parse in mapper
    public let startDate: String       // String, not Date — parse in mapper
}

public struct ProgressDTO: Decodable, Sendable, Hashable {
    public let current: Int
    public let total: Int
}

public struct RewardDTO: Decodable, Sendable, Hashable {
    public let id: String
    public let type: String            // "points", "perk" — String, not enum
    public let value: Int?
    public let title: String?
}
```

## Where It Lives

```
DTO/
├── PointPassLandingDTO.swift
├── ProgressDTO.swift
└── RewardDTO.swift
```

One file per type — nested DTOs get their own files, never grouped into a shared one.

## CodingKeys

Use when the API uses snake_case or non-standard naming:

```swift
public struct OfferDetailDTO: Decodable, Sendable, Hashable {
    public let offerID: String
    public let pointsAward: Int
    public let deepLinkURL: String?

    enum CodingKeys: String, CodingKey {
        case offerID = "offer_id"
        case pointsAward = "points_award"
        case deepLinkURL = "deep_link_url"
    }
}
```

## Rules

| Rule | Why |
|------|-----|
| `Decodable`, not `Codable` | DTOs only flow inward from the network |
| No enums | New API values won't crash the decoder |
| `String` for URLs | Parse to `URL` in the mapper, not here |
| `String` or `Int` for dates | Use the raw API type; parse to `Date` in the mapper |
| `String` for type/status fields | Map to domain enums in the mapper |
| All properties `let` | DTOs are immutable snapshots |
| Optional for nullable API fields | Matches API contract exactly |
| `Sendable + Hashable` | Concurrency-safe, usable as dictionary keys |
| One file per type in `DTO/` | Types stay findable; diffs stay per-type |
| Decoding test only with custom keys or `init(from:)` | Plain decoding is the compiler's job |

## Testing

Write a decoding test only when the DTO has custom `CodingKeys` or a custom `init(from:)`. Plain field decoding is `Decodable`'s job; skip it. The test decodes a JSON fixture and checks the mapped keys and the null optionals:

```swift
@Suite
struct OfferDetailDTOTests {
    @Test("decodes snake_case keys")
    func decodesKeys() throws {
        let json = Data("""
        { "offer_id": "o1", "points_award": 500, "deep_link_url": "https://example.com/o1" }
        """.utf8)

        let dto = try JSONDecoder().decode(OfferDetailDTO.self, from: json)

        #expect(dto.offerID == "o1")
        #expect(dto.pointsAward == 500)
        #expect(dto.deepLinkURL == "https://example.com/o1")
    }

    @Test("decodes a null optional field")
    func decodesNull() throws {
        let json = Data("""
        { "offer_id": "o1", "points_award": 500, "deep_link_url": null }
        """.utf8)

        let dto = try JSONDecoder().decode(OfferDetailDTO.self, from: json)

        #expect(dto.deepLinkURL == nil)
    }
}
```
