# muesli/fluent/optionable

Defined in header `<muesli/fluent/optionable>`

## optional_codec

```cpp
struct optional_codec
```

Forward declaration of optional_codec

### Member Functions

#### `optional`

Wraps this codec to encode/decode [std::optional](https://en.cppreference.com/w/cpp/utility/optional) values

Creates an optional_codec that represents the value type as [std::optional](https://en.cppreference.com/w/cpp/utility/optional).
Absent values ([std::nullopt](https://en.cppreference.com/w/cpp/utility/optional/nullopt)) encode as variant index 0 (monostate).
Present values encode as variant index 1 plus the encoded value.

```cpp
constexpr auto optional() const noexcept requires Codec<Derived>
```

**Returns:** An optional_codec<Derived> wrapping this codec

**Example:**

```cpp
auto opt = my_codec.optional();
std::optional<MyType> value = my_type_instance;
auto encoded = opt.encode(value);
```


---

## optionable

```cpp
template<Derived>
struct optionable
```

Mixin providing .optional() method to wrap values in [std::optional](https://en.cppreference.com/w/cpp/utility/optional)

This mixin allows any codec to be transformed into a codec for [std::optional](https://en.cppreference.com/w/cpp/utility/optional)<T>,
where absent values are encoded as [std::monostate](https://en.cppreference.com/w/cpp/utility/variant/monostate) in a variant. This is the
foundation for optional field serialisation in formats.

Encoding strategy:
- Present value: encodes variant index 1 + encoded value
- Absent value: encodes variant index 0 (monostate)

### Member Functions

#### `optional`

Wraps this codec to encode/decode [std::optional](https://en.cppreference.com/w/cpp/utility/optional) values

Creates an optional_codec that represents the value type as [std::optional](https://en.cppreference.com/w/cpp/utility/optional).
Absent values ([std::nullopt](https://en.cppreference.com/w/cpp/utility/optional/nullopt)) encode as variant index 0 (monostate).
Present values encode as variant index 1 plus the encoded value.

```cpp
constexpr auto optional() const noexcept requires Codec<Derived>
```

**Returns:** An optional_codec<Derived> wrapping this codec

**Example:**

```cpp
auto opt = my_codec.optional();
std::optional<MyType> value = my_type_instance;
auto encoded = opt.encode(value);
```


---

## optional

```cpp
constexpr auto optional() const noexcept requires Codec<Derived>
```

Wraps this codec to encode/decode [std::optional](https://en.cppreference.com/w/cpp/utility/optional) values

Creates an optional_codec that represents the value type as [std::optional](https://en.cppreference.com/w/cpp/utility/optional).
Absent values ([std::nullopt](https://en.cppreference.com/w/cpp/utility/optional/nullopt)) encode as variant index 0 (monostate).
Present values encode as variant index 1 plus the encoded value.

**Returns:** An optional_codec<Derived> wrapping this codec

### Example

```cpp
auto opt = my_codec.optional();
std::optional<MyType> value = my_type_instance;
auto encoded = opt.encode(value);
```


---

