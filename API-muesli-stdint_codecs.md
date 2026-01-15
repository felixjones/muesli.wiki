# muesli/stdint_codecs

Defined in header `<muesli/stdint_codecs>`

## int8_codec

```cpp
inline constexpr identity_codec<std::int8_t> int8_codec{};
```

Codec for [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec that encodes/decodes 8-bit signed integers without transformation.
Useful for byte-level formats where exact width matters.

### Example

```cpp
auto encoded = int8_codec.encode(static_cast<std::int8_t>(-42));
auto decoded = int8_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uint8_codec

```cpp
inline constexpr identity_codec<std::uint8_t> uint8_codec{};
```

Codec for [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 8-bit unsigned integers. Ideal for raw byte payloads.

### Example

```cpp
auto encoded = uint8_codec.encode(static_cast<std::uint8_t>(0xAB));
auto decoded = uint8_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## int16_codec

```cpp
inline constexpr identity_codec<std::int16_t> int16_codec{};
```

Codec for [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 16-bit signed integers (network fields, small counters).

### Example

```cpp
auto encoded = int16_codec.encode(static_cast<std::int16_t>(12345));
auto decoded = int16_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uint16_codec

```cpp
inline constexpr identity_codec<std::uint16_t> uint16_codec{};
```

Codec for [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 16-bit unsigned integers (length prefixes, flags).

### Example

```cpp
auto encoded = uint16_codec.encode(static_cast<std::uint16_t>(65535));
auto decoded = uint16_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## int32_codec

```cpp
inline constexpr identity_codec<std::int32_t> int32_codec{};
```

Codec for [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 32-bit signed integers. Common for IDs and counters.

### Example

```cpp
auto encoded = int32_codec.encode(123'456); // int32_t literal
auto decoded = int32_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uint32_codec

```cpp
inline constexpr identity_codec<std::uint32_t> uint32_codec{};
```

Codec for [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 32-bit unsigned integers (sizes, hashes, bitmasks).

### Example

```cpp
auto encoded = uint32_codec.encode(0xDEADBEEF_u32);
auto decoded = uint32_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## int64_codec

```cpp
inline constexpr identity_codec<std::int64_t> int64_codec{};
```

Codec for [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 64-bit signed integers (timestamps, large counters).

### Example

```cpp
auto encoded = int64_codec.encode(1'000'000'000LL);
auto decoded = int64_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uint64_codec

```cpp
inline constexpr identity_codec<std::uint64_t> uint64_codec{};
```

Codec for [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) values.

Identity codec for 64-bit unsigned integers (IDs, checksums, sizes).

### Example

```cpp
auto encoded = uint64_codec.encode(0xFFFFFFFFFFFFFFFFULL);
auto decoded = uint64_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## intmax_codec

```cpp
inline constexpr identity_codec<std::intmax_t> intmax_codec{};
```

Codec for the widest signed integer type ([std::intmax_t](https://en.cppreference.com/w/cpp/types/integer)).

Identity codec for platforms where maximum signed width is needed.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uintmax_codec

```cpp
inline constexpr identity_codec<std::uintmax_t> uintmax_codec{};
```

Codec for the widest unsigned integer type ([std::uintmax_t](https://en.cppreference.com/w/cpp/types/integer)).

Identity codec for maximum-width unsigned values.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## intptr_codec

```cpp
inline constexpr identity_codec<std::intptr_t> intptr_codec{};
```

Codec for pointer-sized signed integers ([std::intptr_t](https://en.cppreference.com/w/cpp/types/integer)).

Identity codec suited for pointer arithmetic results.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## uintptr_codec

```cpp
inline constexpr identity_codec<std::uintptr_t> uintptr_codec{};
```

Codec for pointer-sized unsigned integers ([std::uintptr_t](https://en.cppreference.com/w/cpp/types/integer)).

Identity codec suitable for serialising pointer-like values as integers.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

