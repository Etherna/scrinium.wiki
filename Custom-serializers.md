MongODM ships serializers for common shapes and lets you register your own for value types. You attach
a serializer in one of two places:

- **On a member**, inside a [[Model mapping|model map]]: `map.GetMemberMap(x => x.Member).SetSerializer(...)`.
- **On a type**, engine-wide: `dbContextEngine.MapRegistry.AddCustomSerializerMap(new MySerializer())`.

## Built-in serializers

All live in `Etherna.MongODM.Core.Serialization.Serializers`.

| Serializer | For | Notes |
|---|---|---|
| `EnumerableSerializer<TItem>` | `IEnumerable<TItem>` | Wrap a child item serializer — e.g. a collection of [[References and denormalization|references]]. |
| `DictionarySerializer<TKey, TValue>` | `IDictionary<TKey, TValue>` | Configurable representation and key/value serializers. |
| `ReadOnlyDictionarySerializer<TKey, TValue>` | `IReadOnlyDictionary<TKey, TValue>` | As above, read-only. |
| `HexToBinaryDataSerializer` | `string` (hex) | Stores a hex string as BSON `Binary` — compact for hashes/addresses. |
| `GeoPointSerializer<TInModel>` | a model with lon/lat members | Stores it as a GeoJSON `Point` for geospatial [[Indexes|indexes]]/queries. |
| `ExtraElementsSerializer` | `object` | Migration helper: read legacy values out of `ExtraElements`. |
| `ReferenceSerializer<TModelBase, TKey>` | an entity reference | Denormalized summary + lazy load — see [[References and denormalization]]. |

### EnumerableSerializer

Wrap another serializer to serialize a collection of it. The key use is a **collection of references**:

```csharp
map.GetMemberMap(r => r.OfferingUsers)
   .SetSerializer(new EnumerableSerializer<User>(UserReference(dbContextEngine)));
```

With no argument it serializes items with their default serializer.

### Dictionary serializers

```csharp
map.GetMemberMap(x => x.Labels)
   .SetSerializer(new DictionarySerializer<string, string>(DictionaryRepresentation.Document));
```

Pass key/value serializers to the three-arg constructor when the values need special handling (e.g. a
dictionary whose values are references). `ReadOnlyDictionarySerializer` is the `IReadOnlyDictionary`
counterpart.

### HexToBinaryDataSerializer

Store a hex string (a hash, an address) as binary instead of text:

```csharp
map.GetMemberMap(x => x.Hash).SetSerializer(new HexToBinaryDataSerializer());
```

### GeoPointSerializer

Serialize a model's longitude/latitude pair as a GeoJSON point (enabling `2dsphere` queries):

```csharp
map.GetMemberMap(x => x.Location)
   .SetSerializer(new GeoPointSerializer<Location>(dbContextEngine, l => l.Longitude, l => l.Latitude));
```

### ExtraElementsSerializer

A helper for [[Versioned schemas|schema fix functions]] and [[Migrations|migrations]]: pull a typed
value out of the raw `ExtraElements` bag of a legacy document.

```csharp
var serializer = new ExtraElementsSerializer(dbContextEngine);
var legacy = serializer.DeserializeValue<LegacyShape>(model.ExtraElements!["oldField"]);
```

## Writing your own

Derive from the driver's `SerializerBase<T>` and register it type-wide with `AddCustomSerializerMap`.
A common case is representing a value differently on disk — money as `Decimal128`, an encrypted string,
a domain primitive:

```csharp
public sealed class MoneySerializer : SerializerBase<decimal>
{
    private readonly IBsonSerializer<decimal> inner = new DecimalSerializer(BsonType.Decimal128);

    public override decimal Deserialize(BsonDeserializationContext context, BsonDeserializationArgs args) =>
        inner.Deserialize(context, args);

    public override void Serialize(BsonSerializationContext context, BsonSerializationArgs args, decimal value) =>
        inner.Serialize(context, args, value);
}
```

```csharp
class MoneyMap : IModelMapsCollector
{
    public void Register(IDbContextEngine dbContextEngine) =>
        dbContextEngine.MapRegistry.AddCustomSerializerMap(new MoneySerializer());
}
```

The Etherna services do exactly this: money as `Decimal128`, Ethereum addresses as normalized strings,
and even AES-GCM encrypted-at-rest strings — each a small `SerializerBase<T>` registered with
`AddCustomSerializerMap`.

---

Next: [[Model mapping]] for attaching serializers to members, [[References and denormalization]] for
reference serializers, or [[Indexes]] for geospatial and other indexes.
