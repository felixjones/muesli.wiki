# muesli/stddef_codecs

Defined in header `<muesli/stddef_codecs>`

## size_codec

```cpp
inline constexpr identity_codec<std::size_t> size_codec{};
```

Codec for [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) values.

An identity codec that encodes/decodes [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) without transformation.
Commonly used for array sizes, counts, and container lengths.

### Example

```cpp
auto size = size_codec.encode(42);  // size_t -> size_t
auto decoded = size_codec.decode(size);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## ptrdiff_codec

```cpp
inline constexpr identity_codec<std::ptrdiff_t> ptrdiff_codec{};
```

Codec for [std::ptrdiff_t](https://en.cppreference.com/w/cpp/types/ptrdiff_t) values.

An identity codec that encodes/decodes [std::ptrdiff_t](https://en.cppreference.com/w/cpp/types/ptrdiff_t) without transformation.
Used for pointer differences and signed offsets.

### Example

```cpp
auto diff = ptrdiff_codec.encode(-5);
auto decoded = ptrdiff_codec.decode(diff);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

## nullptr_codec

```cpp
inline constexpr constant_codec<std::nullptr_t> nullptr_codec{};
```

Codec for nullptr_t values.

A constant codec that always encodes/decodes as nullptr.
Useful for optional pointer fields or sentinel values.

### Example

```cpp
auto encoded = nullptr_codec.encode(nullptr);
auto decoded = nullptr_codec.decode(nullptr);  // Always nullptr
```

### Related

- [constant_codec](API-muesli-constant_codec#constant_codec)


---

## byte_codec

```cpp
inline constexpr identity_codec<std::byte> byte_codec{};
```

Codec for [std::byte](https://en.cppreference.com/w/cpp/types/byte) values.

An identity codec that encodes/decodes [std::byte](https://en.cppreference.com/w/cpp/types/byte) without transformation.
Used for raw byte data and binary serialisation.

### Example

```cpp
std::byte b{0x42};
auto encoded = byte_codec.encode(b);
auto decoded = byte_codec.decode(encoded);
```

### Related

- [identity_codec](API-muesli-identity_codec#identity_codec)


---

