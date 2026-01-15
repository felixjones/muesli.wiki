# muesli/fluent/nullable

Defined in header `<muesli/fluent/nullable>`

## make_nullable

```cpp
template<typename Storage, typename InnerCodec> constexpr auto make_nullable(const InnerCodec& inner); /** @brief Forward declaration of make_nullable with template template parameter */ template<template<typename...> class StorageTemplate, typename InnerCodec> constexpr auto make_nullable(const InnerCodec& inner); } // namespace muesli namespace muesli::fluent
```

Forward declaration of make_nullable for non-pointer storage


---

## nullableable

```cpp
template<Derived>
struct nullableable
```

Mixin providing .nullable<>() to support nullable storage types

This mixin provides the .nullable<Storage>() method for wrapping codecs
to work with nullable types like [std::shared_ptr](https://en.cppreference.com/w/cpp/memory/shared_ptr), [std::unique_ptr](https://en.cppreference.com/w/cpp/memory/unique_ptr), [std::optional](https://en.cppreference.com/w/cpp/utility/optional),
and raw pointers.

Example:
```cpp
auto codec = muesli::vector_codec(...)
.nullable<[std::shared_ptr](https://en.cppreference.com/w/cpp/memory/shared_ptr)>();
[std::shared_ptr](https://en.cppreference.com/w/cpp/memory/shared_ptr)<[std::vector](https://en.cppreference.com/w/cpp/container/vector)<int>> ptr = ...;
auto encoded = codec.encode(ptr);
```

### Member Functions

#### `nullable`

Wraps codec to support a nullable storage type

```cpp
template<typename Storage> constexpr auto nullable() const
template<template<typename...> class StorageTemplate> constexpr auto nullable() const
```

**Returns:** A nullable_codec wrapping this codec

### Example

```cpp
auto codec = muesli::vector_codec(...)
    .nullable<std::shared_ptr>();
std::shared_ptr<std::vector<int>> ptr = ...;
auto encoded = codec.encode(ptr);
```

### Related

- Related codecs: [`vector_codec`](API-muesli-vector_codec#vector_codec)


---

## nullable

```cpp
template<typename Storage> constexpr auto nullable() const
```

Wraps codec to support a nullable storage type

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `Storage` | The nullable storage type (std::shared_ptr<T>, std::optional<T>, etc) |

**Returns:** A nullable_codec wrapping this codec


---

