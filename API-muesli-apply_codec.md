# muesli/apply_codec

Defined in header `<muesli/apply_codec>`

## apply_codec

```cpp
template<ValueType>
struct apply_codec : fluent::optionable<apply_codec<ArgCodec, ValueType>>,
                     fluent::constrainable<apply_codec<ArgCodec, ValueType>>,
                     fluent::transformable<apply_codec<ArgCodec, ValueType>>,
                     fluent::projectable<apply_codec<ArgCodec, ValueType>>,
                     fluent::constructable<apply_codec<ArgCodec, ValueType>>,
                     fluent::nullableable<apply_codec<ArgCodec, ValueType>>
```

Codec adapter that enables encoding/decoding to a different value_type than the underlying codec.

Converts between ValueType and ArgCodec::value_type via projection, variant/optional handling,
range conversion, tuple decomposition, direct construction, or static_cast.

### Member Types

**`value_type`**

```cpp
using value_type = ValueType
```

The desired value type after type conversion

**`encoded_type`**

```cpp
using encoded_type = typename ArgCodec::value_type
```

The encoded type produced by the underlying codec

### Member Functions

#### `arg_codec`

Constructs an apply_codec wrapping the given codec

```cpp
explicit constexpr apply_codec(const ArgCodec& codec) noexcept : arg_codec(codec)
```

### Example

```cpp
auto codec = muesli::identity_codec<int>{}.apply<float>();
int enc = codec.encode(42.7f);
float dec = codec.decode(enc);
```

### Related

- construct_as

Example:


---

## arg_codec

```cpp
using value_type = ValueType; /** @brief The encoded type produced by the underlying codec */ using encoded_type = typename ArgCodec::value_type; /** @brief The underlying codec used for encoding/decoding */ ArgCodec arg_codec; /** @brief Constructs an apply_codec wrapping the given codec */ explicit constexpr apply_codec(const ArgCodec& codec) noexcept : arg_codec(codec)
```

The desired value type after type conversion


---

## next_codec

```cpp
constexpr ArgCodec next_codec() const noexcept
```

Returns the next codec in the encoding chain


---

## encode

```cpp
constexpr encoded_type encode(const value_type& value) const noexcept
```

Encodes a value by converting from value_type to encoded_type


---

## decode

```cpp
static constexpr value_type decode(const encoded_type& value)
```

Decodes from encoded_type to value_type


---

## construct_as

```cpp
template<typename ValueType, Codec ElementCodec> constexpr auto construct_as(const ElementCodec& elem)
```

Helper to construct an apply_codec for a specific ValueType.

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `ValueType` | The target type to construct |
| `ElementCodec` | The codec to adapt |


---

