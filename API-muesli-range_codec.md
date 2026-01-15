# muesli/range_codec

Defined in header `<muesli/range_codec>`

## range_codec

```cpp
struct range_codec : fluent::optionable<range_codec<ElementCodec>>,
                     fluent::constrainable<range_codec<ElementCodec>>,
                     fluent::transformable<range_codec<ElementCodec>>,
                     fluent::projectable<range_codec<ElementCodec>>,
                     fluent::constructable<range_codec<ElementCodec>>,
                     fluent::nullableable<range_codec<ElementCodec>>
```

Codec for range-based iteration over encoded sequences.

The range_codec transforms a codec for individual elements into a codec
for range_holder<T>, enabling lazy iteration over encoded element sequences.
Used internally by vector_codec and array_codec for element iteration.

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `ElementCodec` | Codec for individual range elements |

### Member Types

**`value_type`**

```cpp
using value_type = range_holder<typename ElementCodec::value_type>
```

Value type is a range holder of element values

**`next_codec_type`**

```cpp
using next_codec_type = std::decay_t<decltype(std::declval<ElementCodec>().next_codec())>
```

Next codec type in the encoding chain

**`encoded_type`**

```cpp
using encoded_type = range_holder<typename next_codec_type::value_type>
```

Encoded type is a range holder of encoded elements

### Member Functions

#### `element_codec`

Constructs a range_codec with the given element codec

```cpp
explicit constexpr range_codec(const ElementCodec& codec) noexcept : element_codec(codec)
```

### Example

```cpp
auto codec = range_codec(int32_codec);
range_holder<int32_t> rh = {...};
auto encoded = codec.encode(rh);
```

### Related

- Related codecs: [`array_codec`](API-muesli-array_codec#array_codec), [`vector_codec`](API-muesli-vector_codec#vector_codec)


---

## element_codec

```cpp
using value_type = range_holder<typename ElementCodec::value_type>; /** @brief Next codec type in the encoding chain */ using next_codec_type = std::decay_t<decltype(std::declval<ElementCodec>().next_codec())>; /** @brief Encoded type is a range holder of encoded elements */ using encoded_type = range_holder<typename next_codec_type::value_type>; /** @brief Codec for individual range elements */ ElementCodec element_codec; /** @brief Constructs a range_codec with the given element codec */ explicit constexpr range_codec(const ElementCodec& codec) noexcept : element_codec(codec)
```

Value type is a range holder of element values


---

## next_codec

```cpp
constexpr auto next_codec() const noexcept
```

Returns a range_codec wrapping the next codec in the chain


---

## encode

```cpp
encoded_type encode(auto&& value) const
```

Encodes a range by lazily encoding each element


---

## decode

```cpp
template<typename E> value_type decode(E&& encoded) const
```

Decodes a range by lazily decoding each encoded element


---

