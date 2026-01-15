# muesli/fundamental_codecs

Defined in header `<muesli/fundamental_codecs>`

## int_codec

```cpp
inline constexpr identity_codec<int> int_codec{};
```

Codec for int values.

Identity codec for platform int; handy for IDs and counters.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## long_codec

```cpp
inline constexpr identity_codec<long> long_codec{};
```

Codec for long values.

Identity codec for long; useful when ABI requires long width.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## long_long_codec

```cpp
inline constexpr identity_codec<long long> long_long_codec{};
```

Codec for long long values.

Identity codec for long long; common for large counters/timestamps.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## unsigned_int_codec

```cpp
inline constexpr identity_codec<unsigned int> unsigned_int_codec{};
```

Codec for unsigned int values.

Identity codec for unsigned int; good for sizes and flags.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## unsigned_long_codec

```cpp
inline constexpr identity_codec<unsigned long> unsigned_long_codec{};
```

Codec for unsigned long values.

Identity codec for unsigned long; often used for platform-sized counts.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## unsigned_long_long_codec

```cpp
inline constexpr identity_codec<unsigned long long> unsigned_long_long_codec{};
```

Codec for unsigned long long values.

Identity codec for unsigned long long; useful for large IDs and hashes.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## short_codec

```cpp
inline constexpr identity_codec<short> short_codec{};
```

Codec for short values.

Identity codec for short; suited to compact integer fields.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## unsigned_short_codec

```cpp
inline constexpr identity_codec<unsigned short> unsigned_short_codec{};
```

Codec for unsigned short values.

Identity codec for unsigned short; compact length/flag fields.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## float_codec

```cpp
inline constexpr identity_codec<float> float_codec{};
```

Codec for float values.

Identity codec for single-precision floats; binary round-trip.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## double_codec

```cpp
inline constexpr identity_codec<double> double_codec{};
```

Codec for double values.

Identity codec for double-precision floats; binary round-trip.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## long_double_codec

```cpp
inline constexpr identity_codec<long double> long_double_codec{};
```

Codec for long double values.

Identity codec for extended-precision floats when supported.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## char_codec

```cpp
inline constexpr identity_codec<char> char_codec{};
```

Codec for char values.

Identity codec for char; encodes raw character byte.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## signed_char_codec

```cpp
inline constexpr identity_codec<signed char> signed_char_codec{};
```

Codec for signed char values.

Identity codec for signed char; explicit signedness control.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## unsigned_char_codec

```cpp
inline constexpr identity_codec<unsigned char> unsigned_char_codec{};
```

Codec for unsigned char values.

Identity codec for unsigned char; common for raw bytes.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## wchar_codec

```cpp
inline constexpr identity_codec<wchar_t> wchar_codec{};
```

Codec for wchar_t values.

Identity codec for wide characters; platform-dependent width.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## char8_codec

```cpp
inline constexpr identity_codec<char8_t> char8_codec{};
```

Codec for char8_t values.

Identity codec for UTF-8 code units (C++20 char8_t).

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## char16_codec

```cpp
inline constexpr identity_codec<char16_t> char16_codec{};
```

Codec for char16_t values.

Identity codec for UTF-16 code units.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## char32_codec

```cpp
inline constexpr identity_codec<char32_t> char32_codec{};
```

Codec for char32_t values.

Identity codec for UTF-32 code units.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## bool_codec

```cpp
inline constexpr identity_codec<bool> bool_codec{};
```

Codec for bool values.

Identity codec for bool; serializes boolean flags.

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

