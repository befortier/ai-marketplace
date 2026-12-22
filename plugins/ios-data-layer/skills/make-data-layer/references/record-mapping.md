# Record Mapping

Persistent stores convert between storage records (Realm objects, managed objects) and domain models. One mapper type owns **both** directions.

## Contents
- Core Shape
- Both Directions on One Type
- Kind Strings Are Shared Raw-Value Enums
- Encode Failures — fatal throws, non-fatal skips and logs
- Mocking / Rules
- Testing

## Core Shape

```swift
/// `.unchecked`: `ItemRecord` is thread-confined to the store's actor and Swift 6
/// rejects any cross-actor move, so unchecked Sendable is safe here.
@Mocked(sendableConformance: .unchecked)
protocol ItemRecordMapping {
    func model(from record: ItemRecord) throws -> Item
    func record(from model: Item) throws -> ItemRecord
}

struct DefaultItemRecordMapper: ItemRecordMapping {
    func model(from record: ItemRecord) throws -> Item {
        guard let kind = ItemKindRecordValue(rawValue: record.kind)?.domain else {
            throw ItemRecordMappingError.unknownKind(record.kind)
        }
        return Item(id: record.id, kind: kind, title: record.title)
    }

    func record(from model: Item) throws -> ItemRecord {
        let record = ItemRecord()
        record.id = model.id
        record.kind = ItemKindRecordValue(model.kind).rawValue
        record.title = model.title
        return record
    }
}
```

## Both Directions on One Type

Never split the directions — no `init(record:)` extensions on the model with the encode path living somewhere else. Split directions drift:

```swift
// Don't — decode in an init extension, encode in the store
extension Item {
    init(record: ItemRecord) { ... }
}

// Do — one protocol + struct owning both directions
struct DefaultItemRecordMapper: ItemRecordMapping { ... }
```

## Kind Strings Are Shared Raw-Value Enums

The string written to storage and the string parsed from it come from **one** raw-value enum, so the directions can't diverge:

```swift
/// Shared by both directions — the string written is the string parsed.
enum ItemKindRecordValue: String {
    case standard
    case featured

    init(_ kind: Item.Kind) {
        switch kind {
        case .standard: self = .standard
        case .featured: self = .featured
        }
    }

    var domain: Item.Kind {
        switch self {
        case .standard: .standard
        case .featured: .featured
        }
    }
}
```

Never write `record.kind = "standard"` in the encode path and `switch record.kind { case "standard": ... }` in the decode path.

## Encode Failures

Stores never log. Whether an encode failure is fatal decides who reports it.

**Fatal** — the item cannot be stored. The store skips the write and throws a typed error; the calling use case records it:

```swift
enum ItemRecordError: Error {
    case encodeFailed(id: Item.ID, underlying: any Error)
}

// Store — throws, never logs
let record: ItemRecord
do {
    record = try mapper.record(from: model)
} catch {
    throw ItemRecordError.encodeFailed(id: model.id, underlying: error)
}
realm.add(record, update: .modified)

// Calling use case — records the event, then goes on without the write
do {
    try await repository.save(item)
} catch ItemRecordError.encodeFailed(let id, let underlying) {
    analytics.recordEncodeFailure(id: id, error: underlying)
}
```

**Non-fatal** — the rest is still useful. The mapper skips the bad field or item, logs through an injected logger protocol, and returns the rest:

```swift
@Mocked
protocol ItemMappingLogging: Sendable {
    func skippedRecord(id: String, error: any Error)
}

struct DefaultItemRecordMapper: ItemRecordMapping {
    let logger: any ItemMappingLogging

    func models(from records: [ItemRecord]) -> [Item] {
        records.compactMap { record in
            do {
                return try model(from: record)
            } catch {
                logger.skippedRecord(id: record.id, error: error)
                return nil
            }
        }
    }
}
```

## Mocking

Records are thread-confined, so the mapping protocol can't be checked `Sendable`. Mock it with `@Mocked(sendableConformance: .unchecked)` and document the rationale in a comment at the annotation — see the `swift-mocking` skill's configuration reference.

## Rules

| Rule | Why |
|------|-----|
| One mapper owns both directions | Split directions drift apart silently |
| Protocol + struct — never `init(record:)` extensions | Keeps conversion injectable and testable |
| Kind strings via shared raw-value enums | Write and parse can't diverge |
| Fatal encode failure: the store throws `<X>RecordError.encodeFailed`; the use case records it | Stores never log; dropped writes stay visible in production |
| Non-fatal: the mapper skips the item and logs through an injected `@Mocked` logger | The rest of the data still loads; the skip stays visible |
| `@Mocked(sendableConformance: .unchecked)` with a rationale comment | Records are thread-confined; the compiler can't check it |

## Testing

Round-trip both directions and cover the unknown-kind path:

```swift
@Suite
struct ItemRecordMapperTests {
    private let sut = DefaultItemRecordMapper()

    @Test("model round-trips through a record")
    func roundTrip() throws {
        let model = Item.stub()
        let record = try sut.record(from: model)
        let decoded = try sut.model(from: record)
        #expect(decoded == model)
    }

    @Test("unknown kind throws")
    func unknownKind() {
        let record = ItemRecord.stub(kind: "brand_new_kind")
        #expect(throws: ItemRecordMappingError.self) {
            try sut.model(from: record)
        }
    }
}
```
