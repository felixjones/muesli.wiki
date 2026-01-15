# muesli/monostate_codec

Defined in header `<muesli/monostate_codec>`

## monostate_codec

```cpp
inline constexpr constant_codec<std::monostate> monostate_codec{};
```

Codec for [std::monostate](https://en.cppreference.com/w/cpp/utility/variant/monostate) (empty variant state).

Encodes and decodes [std::monostate](https://en.cppreference.com/w/cpp/utility/variant/monostate), the empty state type used in [std::variant](https://en.cppreference.com/w/cpp/utility/variant).
Useful as a placeholder codec when representing absence of data, particularly
in optional or nullable contexts where no actual value needs to be encoded.

### Example

```cpp
// Used internally by optional_codec to represent absent values
auto opt_codec = muesli::int32_codec.optional();
std::optional<int32_t> absent = std::nullopt;
auto encoded = opt_codec.encode(absent);  // Uses monostate_codec for the empty variant
```

### Related

- [constant_codec](API-muesli-constant_codec#constant_codec)
- [optional_codec](API-muesli-optional_codec#optional_codec)
- [nullable_codec](API-muesli-nullable_codec#nullable_codec)


---

