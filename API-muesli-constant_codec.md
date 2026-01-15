# muesli/constant_codec

Defined in header `<muesli/constant_codec>`

## constrained_codec

```cpp
template<Predicate>
struct constrained_codec
```

Forward declaration of constrained_codec


---

## constant_codec

```cpp
template<T>
struct constant_codec : fluent::optionable<constant_codec<T, ConstantValue>>,
                        fluent::transformable<constant_codec<T, ConstantValue>>,
                        fluent::constructable<constant_codec<T, ConstantValue>>
```

Codec for constant values with compile-time enforcement.

The constant_codec encodes/decodes a single constant value of type T.
The encoded value is always the constant, ignoring input during encoding.
Useful for fixed header fields, protocol magic bytes, version markers,
or sentinel values that don't vary across instances.

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `T` | The constant value type |
| `ConstantValue` | The compile-time constant value (default: T{}) Useful for: - Protocol magic numbers/signatures - Fixed version fields - Sentinel/marker values - Default/zero padding - Fixed-size null/empty markers |

### Member Types

**`value_type`**

```cpp
using value_type = T
```

The type of the constant value

### Member Constants

**`value`** — `auto`

```cpp
static constexpr auto value = ConstantValue;
```

The constant value this codec represents

### Member Functions

#### `constrain`

Creates a constrained version that validates the constant value

```cpp
constexpr auto constrain() const noexcept
template<typename Predicate> constexpr auto constrain(Predicate pred) const noexcept
```

**Parameters:**

- `pred` — The predicate to validate values

**Returns:** A constrained_codec that checks decoded values match the constant

#### `decode`

Always returns the constant value, ignoring input

```cpp
static constexpr const value_type& decode(const value_type&) noexcept
```

#### `encode`

Always returns the constant value, ignoring input

```cpp
static constexpr const value_type& encode(const value_type&) noexcept
```

#### `next_codec`

Returns itself as the next codec

```cpp
constexpr const constant_codec& next_codec() const noexcept
```

### Notes

Encoding ignores input - always returns the constant value

### Example

```cpp
// Protocol header with magic number
const uint32_t PROTOCOL_MAGIC = 0xDEADBEEF;
auto magic = constant_codec<uint32_t, PROTOCOL_MAGIC>();
auto encoded = magic.encode(0);           // Always returns 0xDEADBEEF
auto decoded = magic.decode(0xDEADBEEF); // Always returns 0xDEADBEEF

// Version marker (always encodes as 1)
auto version = constant_codec<uint8_t, 1>();
auto header = tuple_codec(version, uint32_codec, string_codec);
std::tuple<uint8_t, uint32_t, std::string> data = {1, 12345, "data"};
auto encoded = header.encode(data);  // Version field is always encoded as 1

// Validation: ensure received value matches expected constant
auto validated_magic = magic.constrain();
try {
    auto decoded = validated_magic.decode(0xDEADBEEF);  // OK
    auto bad_decoded = validated_magic.decode(0x12345678); // Throws!
} catch (const std::invalid_argument&) {
    // Handle protocol version/magic mismatch
}

// Empty/null marker
auto null_marker = constant_codec<uint8_t, 0xFF>();
std::optional<std::vector<int>> maybe_data;
auto nullable_data = tuple_codec(null_marker, vector_codec(int32_codec));
```


---

## next_codec

```cpp
static constexpr auto value = ConstantValue; /** @brief The type of the constant value */ using value_type = T; /** @brief Returns itself as the next codec */ constexpr const constant_codec& next_codec() const noexcept
```

The constant value this codec represents


---

## encode

```cpp
static constexpr const value_type& encode(const value_type&) noexcept
```

Always returns the constant value, ignoring input


---

## decode

```cpp
static constexpr const value_type& decode(const value_type&) noexcept
```

Always returns the constant value, ignoring input


---

## constrain

```cpp
constexpr auto constrain() const noexcept
```

Creates a constrained version that validates the constant value

**Returns:** A constrained_codec that checks decoded values match the constant


---

