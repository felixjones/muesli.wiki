# muesli/varint_codecs

Defined in header `<muesli/varint_codecs>`

## unsigned_varint_codec

```cpp
inline constexpr auto unsigned_varint_codec = transform_codec(
    delimited_codec(uint8_codec,
                    [](std::uint8_t b) { return (b & 0x80) == 0;
```

Codec for variable-length encoded unsigned integers (varint).

Uses the upper bit in each byte as a continuation marker for compact
representation of non-negative integers: Smaller values take fewer bytes.

Example:
```cpp
// 0 encodes to 1 byte: 0x00
// 127 encodes to 1 byte: 0x7F
// 128 encodes to 2 bytes: 0x80, 0x01
auto encoded = unsigned_varint_codec.encode(128u);
```

### Example

```cpp
// 0 encodes to 1 byte: 0x00
// 127 encodes to 1 byte: 0x7F
// 128 encodes to 2 bytes: 0x80, 0x01
auto encoded = unsigned_varint_codec.encode(128u);
```


---

## signed_varint_codec

```cpp
inline constexpr auto signed_varint_codec = transform_codec(
    unsigned_varint_codec,
    // ZigZag encode: intmax_t -> uintmax_t
    [](std::intmax_t n) -> std::uintmax_t {
        constexpr int bits = sizeof(std::intmax_t) * 8;
```

Codec for signed integers using zigzag encoding with variable-length encoding

Converts signed integers to unsigned using zigzag encoding before applying varint encoding.
This ensures small negative numbers also encode efficiently.


---

