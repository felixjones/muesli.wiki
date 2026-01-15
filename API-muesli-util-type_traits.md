# muesli/util/type_traits

Defined in header `<muesli/util/type_traits>`

## range_holder

```cpp
template<T>
struct range_holder
```

Forward declaration of range_holder utility type


---

## alignof

```cpp
template<typename T> constexpr std::size_t alignment_or_zero = std::same_as<T, std::monostate> ? 0 : alignof(T); /** @brief Trait to compute alignment of a variant type */ template<typename T> struct variant_alignment; /** @brief Specialisation for std::variant - returns max alignment of alternatives */ template<typename... Ts> struct variant_alignment<std::variant<Ts...>>
```

Helper constant for alignment, returns 0 for monostate


---

## variant_alignment

```cpp
template<T>
struct variant_alignment
```

Trait to compute alignment of a variant type


---

## is_optional

```cpp
struct is_optional : std::false_type
```

Trait to detect [std::optional](https://en.cppreference.com/w/cpp/utility/optional) types

### Related

- Inherits from: `std::false_type`


---

## is_tuple

```cpp
struct is_tuple : std::false_type
```

Trait to detect [std::tuple](https://en.cppreference.com/w/cpp/utility/tuple) types

### Related

- Inherits from: `std::false_type`


---

## is_range_holder

```cpp
struct is_range_holder : std::false_type
```

Trait to detect range_holder types

### Related

- Inherits from: `std::false_type`


---

## types

```cpp
template<typename T> inline constexpr bool is_range_holder_v = is_range_holder<T>::value; /** @brief Trait to detect move-only types (move constructible but not copy constructible) */ template<typename T> struct is_move_only : std::bool_constant<std::move_constructible<T> && !std::copy_constructible<T>>
```

Value template to detect range_holder types


---

## is_move_only

```cpp
template<T>
struct is_move_only : std::bool_constant<std::move_constructible<T> && !std::copy_constructible<T>>
```

Trait to detect move-only types (move constructible but not copy constructible)

### Related

- Inherits from: `std::bool_constant<std::move_constructible<T> && !std::copy_constructible<T>>`


---

## pointers

```cpp
template<typename T> inline constexpr bool is_move_only_v = is_move_only<T>::value; /** @brief Trait to extract owner and member types from pointers-to-members and member functions */ template<typename> struct member_pointer_traits; /** @brief Specialisation for data member pointers (T Owner::*) */ template<typename Owner, typename Member> struct member_pointer_traits<Member Owner::*>
```

Value template to detect move-only types


---

## member_pointer_traits

```cpp
struct member_pointer_traits
```

Trait to extract owner and member types from pointers-to-members and member functions


---

