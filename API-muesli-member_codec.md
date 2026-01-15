# muesli/member_codec

Defined in header `<muesli/member_codec>`

## member_codec

```cpp
struct member_codec : fluent::optionable<member_codec<FieldCodec, MemberPtr>>,
                      fluent::constrainable<member_codec<FieldCodec, MemberPtr>>,
                      fluent::transformable<member_codec<FieldCodec, MemberPtr>>,
                      fluent::constructable<member_codec<FieldCodec, MemberPtr>>
```

Codec for extracting values from struct members.

The member_codec binds a field codec to a specific struct member pointer,
extracting/applying values to that member during encode/decode operations.

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `FieldCodec` | The codec for the member field type |
| `MemberPtr` | Pointer-to-member of form &OwnerType::memberName |

### Member Types

**`traits`**

```cpp
using traits = member_pointer_traits<decltype(MemberPtr)>
```

Traits extracted from the member pointer

**`owner_type`**

```cpp
using owner_type = typename traits::owner_type
```

The owner type that contains this member

**`value_type`**

```cpp
using value_type = typename traits::member_type
```

The member's type

**`next_codec_type`**

```cpp
using next_codec_type = std::decay_t<decltype(std::declval<FieldCodec>().next_codec())>
```

The next codec in the encoding chain

**`field_value_type`**

```cpp
using field_value_type = typename FieldCodec::value_type
```

The field codec's value type

**`transport_type`**

```cpp
using transport_type = typename next_codec_type::value_type
```

The transport type produced by the next codec

### Member Functions

#### `field_codec`

Constructs a member_codec with the given field codec

```cpp
explicit constexpr member_codec(const FieldCodec& codec) noexcept : field_codec(codec)
```

### Example

```cpp
struct Person { int id; std::string name; };
auto codec = tuple_codec(
    int_codec.member<&Person::id>(),
    string_codec.member<&Person::name>()
);
```


---

## field_codec

```cpp
using traits = member_pointer_traits<decltype(MemberPtr)>; /** @brief The owner type that contains this member */ using owner_type = typename traits::owner_type; /** @brief The member's type */ using value_type = typename traits::member_type; /** @brief The next codec in the encoding chain */ using next_codec_type = std::decay_t<decltype(std::declval<FieldCodec>().next_codec())>; /** @brief The field codec's value type */ using field_value_type = typename FieldCodec::value_type; /** @brief The transport type produced by the next codec */ using transport_type = typename next_codec_type::value_type; static_assert(std::same_as<value_type, field_value_type>, "member_codec: FieldCodec's value_type must match member_type"); /** @brief The codec used for encoding/decoding the member value */ FieldCodec field_codec; /** @brief Constructs a member_codec with the given field codec */ explicit constexpr member_codec(const FieldCodec& codec) noexcept : field_codec(codec)
```

Traits extracted from the member pointer


---

## next_codec

```cpp
constexpr next_codec_type next_codec() const noexcept
```

Returns the next codec in the encoding chain


---

## encode

```cpp
constexpr transport_type encode(const value_type& value) const noexcept
```

Encodes the member value using the field codec


---

## decode

```cpp
constexpr value_type decode(const transport_type& value) const noexcept
```

Decodes the transport value back to the member value


---

## project

```cpp
constexpr value_type project(const owner_type& obj) const noexcept
```

Projects an owning object to extract the member value


---

## member_of

```cpp
template<auto MemberPtr, Codec ElementCodec> constexpr auto member_of(const ElementCodec& elem)
```

Helper function to create a member_codec

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `MemberPtr` | Pointer to member variable or function |

### Parameters

- `elem` — The codec for the member

**Returns:** A member_codec for the specified member


---

