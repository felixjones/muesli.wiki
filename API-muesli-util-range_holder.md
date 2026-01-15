# muesli/util/range_holder

Defined in header `<muesli/util/range_holder>`

## move_only_generator

```cpp
template<T>
struct move_only_generator
```

Move-only generator function wrapper

Wraps generator functions that return [std::optional](https://en.cppreference.com/w/cpp/utility/optional)<T>.
Uses type erasure to allow different generator function types.

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `T` | The element type yielded by the generator |

### Member Functions

#### `m_callable`

Constructs a generator from a callable yielding [std::optional](https://en.cppreference.com/w/cpp/utility/optional)<T>

```cpp
template<typename F> move_only_generator(F&& f) : m_callable(std::make_unique<callable_impl<std::decay_t<F>>>(std::forward<F>(f)))
```

**Parameters:**

- `f` — Callable invoked on each iteration to produce the next element

#### `move_only_generator`

Default-constructs an empty generator that throws if invoked until assigned

```cpp
move_only_generator() = default
```


---

## m_callable

```cpp
move_only_generator() = default; /** * @brief Constructs a generator from a callable yielding std::optional<T> * @param f Callable invoked on each iteration to produce the next element */ template<typename F> move_only_generator(F&& f) : m_callable(std::make_unique<callable_impl<std::decay_t<F>>>(std::forward<F>(f)))
```

Default-constructs an empty generator that throws if invoked until assigned


---

## operator

```cpp
move_only_generator(const move_only_generator&) = delete; /** @brief Deleted copy assignment to preserve move-only semantics */ move_only_generator& operator=(const move_only_generator&) = delete; /** @brief Invokes the underlying generator to produce the next element */ std::optional<T> operator()() const
```

Deleted copy constructor to preserve move-only semantics


---

## bool

```cpp
explicit operator bool() const noexcept
```

Returns true when a callable is present


---

## range_holder

```cpp
template<T>
struct range_holder
```

Holder for ranges that can be either owned or generated on-the-fly

### Member Functions

#### `iterator`

Default constructor

```cpp
iterator() = default
```

#### `m_span_it`

Span-based iterator constructor

```cpp
explicit iterator(typename std::span<const T>::iterator it) : m_type(Type::Span), m_span_it(it)
```

#### `move`

Move-constructs from another holder, taking its storage/generator

```cpp
constexpr range_holder(range_holder&& other) noexcept : m_data(std::move(other.m_data))
```

#### `range_holder`

Default-constructs an empty holder

```cpp
constexpr range_holder() = default
```


---

## iterator

```cpp
struct iterator
```

Iterator for range_holder supporting both span and generator modes

### Member Functions

#### `iterator`

Default constructor

```cpp
iterator() = default
```

#### `m_span_it`

Span-based iterator constructor

```cpp
explicit iterator(typename std::span<const T>::iterator it) : m_type(Type::Span), m_span_it(it)
```


---

## m_span_it

```cpp
iterator() = default; /** @brief Span-based iterator constructor */ explicit iterator(typename std::span<const T>::iterator it) : m_type(Type::Span), m_span_it(it)
```

Default constructor


---

## m_cached_value

```cpp
explicit iterator(generator_type& gen, bool is_end = false) : m_type(is_end ? Type::GeneratorEnd : Type::Generator), m_generator(&gen), m_cached_value()
```

Constructs a generator-backed iterator; optionally as end sentinel


---

## move

```cpp
explicit iterator(generator_type& gen, std::optional<T> initial) : m_type(initial.has_value() ? Type::Generator : Type::GeneratorEnd), m_generator(&gen), m_cached_value(std::move(initial))
```

Constructs a generator iterator with an initial cached value


---

## m_data

```cpp
range_holder(const range_holder&) = delete; /** @brief Deleted copy assignment to enforce move-only semantics */ range_holder& operator=(const range_holder&) = delete; /** * @brief Takes ownership of an rvalue range and exposes it via a generator * @tparam R Movable range whose value_type matches T * @param r Rvalue range to consume */ template<std::ranges::range R> requires std::same_as<std::ranges::range_value_t<R>, T> && std::is_rvalue_reference_v<R&&> explicit range_holder(R&& r) : m_data(std::in_place_type<generator_type>, [owned = std::decay_t<R>(std::forward<R>(r)), init = true, it = typename std::decay_t<R>::iterator
```

Deleted copy constructor to enforce move-only semantics


---

## end

```cpp
template<std::ranges::contiguous_range R> requires std::same_as<std::ranges::range_value_t<R>, T> constexpr explicit range_holder(const R& r) : m_data(std::span<const T>(r.begin(), r.end()))
```

Wraps a contiguous range by referencing its span (caller must keep it alive)

### Template Parameters

| Parameter | Description |
|-----------|-------------|
| `R` | Contiguous range whose value_type matches T |

### Parameters

- `r` — Range to reference


---

## begin

```cpp
iterator begin() const
```

Iterator to the first element (throws if holder is invalid)


---

