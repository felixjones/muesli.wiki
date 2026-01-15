# API Reference

Complete API documentation for muesli.

## Codec Implementations

Core codec types for serializing different data types

### Fundamental Types

- [`int_codec`](API-muesli-fundamental_codecs#int_codec) — Codec for int values.
- [`long_codec`](API-muesli-fundamental_codecs#long_codec) — Codec for long values.
- [`long_long_codec`](API-muesli-fundamental_codecs#long_long_codec) — Codec for long long values.
- [`unsigned_int_codec`](API-muesli-fundamental_codecs#unsigned_int_codec) — Codec for unsigned int values.
- [`unsigned_long_codec`](API-muesli-fundamental_codecs#unsigned_long_codec) — Codec for unsigned long values.
- [`unsigned_long_long_codec`](API-muesli-fundamental_codecs#unsigned_long_long_codec) — Codec for unsigned long long values.
- [`short_codec`](API-muesli-fundamental_codecs#short_codec) — Codec for short values.
- [`unsigned_short_codec`](API-muesli-fundamental_codecs#unsigned_short_codec) — Codec for unsigned short values.
- [`float_codec`](API-muesli-fundamental_codecs#float_codec) — Codec for float values.
- [`double_codec`](API-muesli-fundamental_codecs#double_codec) — Codec for double values.
- [`long_double_codec`](API-muesli-fundamental_codecs#long_double_codec) — Codec for long double values.
- [`char_codec`](API-muesli-fundamental_codecs#char_codec) — Codec for char values.
- [`signed_char_codec`](API-muesli-fundamental_codecs#signed_char_codec) — Codec for signed char values.
- [`unsigned_char_codec`](API-muesli-fundamental_codecs#unsigned_char_codec) — Codec for unsigned char values.
- [`wchar_codec`](API-muesli-fundamental_codecs#wchar_codec) — Codec for wchar_t values.
- [`char8_codec`](API-muesli-fundamental_codecs#char8_codec) — Codec for char8_t values.
- [`char16_codec`](API-muesli-fundamental_codecs#char16_codec) — Codec for char16_t values.
- [`char32_codec`](API-muesli-fundamental_codecs#char32_codec) — Codec for char32_t values.
- [`bool_codec`](API-muesli-fundamental_codecs#bool_codec) — Codec for bool values.
- [`size_codec`](API-muesli-stddef_codecs#size_codec) — Codec for [std::size_t](https://en.cppreference.com/w/cpp/types/size_t) values.
- [`ptrdiff_codec`](API-muesli-stddef_codecs#ptrdiff_codec) — Codec for [std::ptrdiff_t](https://en.cppreference.com/w/cpp/types/ptrdiff_t) values.
- [`nullptr_codec`](API-muesli-stddef_codecs#nullptr_codec) — Codec for nullptr_t values.
- [`byte_codec`](API-muesli-stddef_codecs#byte_codec) — Codec for [std::byte](https://en.cppreference.com/w/cpp/types/byte) values.
- [`int8_codec`](API-muesli-stdint_codecs#int8_codec) — Codec for [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`uint8_codec`](API-muesli-stdint_codecs#uint8_codec) — Codec for [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`int16_codec`](API-muesli-stdint_codecs#int16_codec) — Codec for [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`uint16_codec`](API-muesli-stdint_codecs#uint16_codec) — Codec for [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`int32_codec`](API-muesli-stdint_codecs#int32_codec) — Codec for [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`uint32_codec`](API-muesli-stdint_codecs#uint32_codec) — Codec for [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`int64_codec`](API-muesli-stdint_codecs#int64_codec) — Codec for [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`uint64_codec`](API-muesli-stdint_codecs#uint64_codec) — Codec for [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) values.
- [`intmax_codec`](API-muesli-stdint_codecs#intmax_codec) — Codec for the widest signed integer type ([std::intmax_t](https://en.cppreference.com/w/cpp/types/integer)).
- [`uintmax_codec`](API-muesli-stdint_codecs#uintmax_codec) — Codec for the widest unsigned integer type ([std::uintmax_t](https://en.cppreference.com/w/cpp/types/integer)).
- [`intptr_codec`](API-muesli-stdint_codecs#intptr_codec) — Codec for pointer-sized signed integers ([std::intptr_t](https://en.cppreference.com/w/cpp/types/integer)).
- [`uintptr_codec`](API-muesli-stdint_codecs#uintptr_codec) — Codec for pointer-sized unsigned integers ([std::uintptr_t](https://en.cppreference.com/w/cpp/types/integer)).

### Strings

- [`delimited_codec`](API-muesli-string_codecs#delimited_codec) — Codec for std::basic_string with configurable char traits and allocator.
- [`string_codec`](API-muesli-string_codecs#string_codec) — Codec for [std::string](https://en.cppreference.com/w/cpp/string/basic_string).
- [`wstring_codec`](API-muesli-string_codecs#wstring_codec) — Codec for [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string).
- [`u8string_codec`](API-muesli-string_codecs#u8string_codec) — Codec for [std::u8string](https://en.cppreference.com/w/cpp/string/basic_string).
- [`u16string_codec`](API-muesli-string_codecs#u16string_codec) — Codec for [std::u16string](https://en.cppreference.com/w/cpp/string/basic_string).
- [`u32string_codec`](API-muesli-string_codecs#u32string_codec) — Codec for [std::u32string](https://en.cppreference.com/w/cpp/string/basic_string).

### Containers

- [`array_codec`](API-muesli-array_codec#array_codec) — Codec for fixed-size arrays.
- [`element_codec`](API-muesli-array_codec#element_codec) — Value type is a fixed-size array of element values
- [`next_codec`](API-muesli-array_codec#next_codec) — Returns the next codec in the encoding chain
- [`encode`](API-muesli-array_codec#encode) — Encodes an array as a range
- [`decode`](API-muesli-array_codec#decode) — Decodes a range back into a fixed-size array
- [`array_of`](API-muesli-array_codec#array_of) — Helper function to create an array_codec with deduced element type
- [`range_codec`](API-muesli-range_codec#range_codec) — Codec for range-based iteration over encoded sequences.
- [`vector_codec`](API-muesli-vector_codec#vector_codec) — Codec for encoding/decoding [std::vector](https://en.cppreference.com/w/cpp/container/vector) containers
- [`vector_of`](API-muesli-vector_codec#vector_of) — Helper function to create a vector_codec

### Composite Types

- [`tuple_codec`](API-muesli-tuple_codec#tuple_codec) — Codec for tuples of codecs.
- [`codecs`](API-muesli-tuple_codec#codecs) — Value type is a tuple of all codec value types
- [`requires`](API-muesli-tuple_codec#requires) — Projects values from an owner object using each codec's projector
- [`pair_codec`](API-muesli-tuple_codec#pair_codec) — Codec for [std::pair](https://en.cppreference.com/w/cpp/utility/pair) that delegates to tuple_codec
- [`codec`](API-muesli-tuple_codec#codec) — Value type is a [std::pair](https://en.cppreference.com/w/cpp/utility/pair) of the codec value types
- [`variant_codec`](API-muesli-variant_codec#variant_codec) — Codec for [std::variant](https://en.cppreference.com/w/cpp/utility/variant) types.

### Value Wrappers

- [`make_nullable`](API-muesli-nullable_codec#make_nullable) — Creates a nullable codec for smart pointers and optional-like types
- [`make_nullable_range`](API-muesli-nullable_codec#make_nullable_range) — Creates a nullable codec that treats empty ranges as null
- [`optional_codec`](API-muesli-optional_codec#optional_codec) — Wraps a codec to encode/decode [std::optional](https://en.cppreference.com/w/cpp/utility/optional) values
- [`constrain`](API-muesli-optional_codec#constrain) — Constrains this codec to reject null values

### Transformations

- [`constant_codec`](API-muesli-constant_codec#constant_codec) — Codec for constant values with compile-time enforcement.
- [`constrained_codec`](API-muesli-constrained_codec#constrained_codec) — Codec for constrained values with validation predicates.
- [`move`](API-muesli-constrained_codec#move) — The value type from the inner codec
- [`optional`](API-muesli-constrained_codec#optional) — Implementation of constrained_codec::optional() method
- [`delimiter_predicate`](API-muesli-delimited_codec#delimiter_predicate) — Element value type from the element codec
- [`decode_state`](API-muesli-delimited_codec#decode_state) — Internal state for decoding delimited ranges
- [`identity_codec`](API-muesli-identity_codec#identity_codec) — The simplest codec - passes values through unchanged

### Utility Codecs

- [`monostate_codec`](API-muesli-monostate_codec#monostate_codec) — Codec for [std::monostate](https://en.cppreference.com/w/cpp/utility/variant/monostate) (empty variant state).
- [`unsigned_varint_codec`](API-muesli-varint_codecs#unsigned_varint_codec) — Codec for variable-length encoded unsigned integers (varint).
- [`signed_varint_codec`](API-muesli-varint_codecs#signed_varint_codec) — Codec for signed integers using zigzag encoding with variable-length encoding

- [`member_codec`](API-muesli-member_codec#member_codec) — Codec for extracting values from struct members.
- [`field_codec`](API-muesli-member_codec#field_codec) — Traits extracted from the member pointer
- [`project`](API-muesli-member_codec#project) — Projects an owning object to extract the member value
- [`member_of`](API-muesli-member_codec#member_of) — Helper function to create a member_codec
- [`projector_codec`](API-muesli-projector_codec#projector_codec) — Codec for projecting values from an owner type via custom lambda.
- [`projector_of`](API-muesli-projector_codec#projector_of) — Helper function to create a projector_codec

## Fluent API Mixins

Trait-based mixins that extend codecs with method chains

### Core Mixins

- [`constrainable`](API-muesli-fluent-constrainable#constrainable) — Mixin providing .
- [`constructable`](API-muesli-fluent-constructable#constructable) — Mixin providing .
- [`apply`](API-muesli-fluent-constructable#apply) — Creates an apply_codec targeting the specified type
- [`nullableable`](API-muesli-fluent-nullable#nullableable) — Mixin providing .
- [`nullable`](API-muesli-fluent-nullable#nullable) — Wraps codec to support a nullable storage type
- [`optionable`](API-muesli-fluent-optionable#optionable) — Mixin providing .
- [`projectable`](API-muesli-fluent-projectable#projectable) — Mixin providing .
- [`member`](API-muesli-fluent-projectable#member) — Binds this codec to a member of a struct
- [`transformable`](API-muesli-fluent-transformable#transformable) — Mixin providing transformation methods (.
- [`transform`](API-muesli-fluent-transformable#transform) — Applies bidirectional transformation to encode and decode
- [`transform_input`](API-muesli-fluent-transformable#transform_input) — Transforms only during deserialisation (decode)
- [`transform_output`](API-muesli-fluent-transformable#transform_output) — Transforms only during serialisation (encode)


## Format Handlers

Serialization format implementations

### Binary Format

- [`StreamPush`](API-muesli-format-binary_format#StreamPush) — Concept for streams that support push operations for move-only types
- [`StreamPeekPop`](API-muesli-format-binary_format#StreamPeekPop) — Concept for streams that support peek and pop operations for move-only types
- [`OutputStream`](API-muesli-format-binary_format#OutputStream) — Concept for output streams that can write values of type T
- [`InputStream`](API-muesli-format-binary_format#InputStream) — Concept for input streams that can read values of type T
- [`binary_format`](API-muesli-format-binary_format#binary_format) — Binary serialisation format for encoding/decoding codec values
- [`serialize`](API-muesli-format-binary_format#serialize) — Serialises multiple values from an input stream to a byte output stream
- [`deserialize`](API-muesli-format-binary_format#deserialize) — Deserialises multiple values from a byte input stream to an output stream
- [`make_binary_format`](API-muesli-format-binary_format#make_binary_format) — Deduction guide for binary_format.


## Utilities

Type traits, concepts, and helper utilities

### Type Traits

- [`alignof`](API-muesli-util-type_traits#alignof) — Helper constant for alignment, returns 0 for monostate
- [`variant_alignment`](API-muesli-util-type_traits#variant_alignment) — Trait to compute alignment of a variant type
- [`is_optional`](API-muesli-util-type_traits#is_optional) — Trait to detect [std::optional](https://en.cppreference.com/w/cpp/utility/optional) types
- [`is_tuple`](API-muesli-util-type_traits#is_tuple) — Trait to detect [std::tuple](https://en.cppreference.com/w/cpp/utility/tuple) types
- [`is_range_holder`](API-muesli-util-type_traits#is_range_holder) — Trait to detect range_holder types
- [`types`](API-muesli-util-type_traits#types) — Value template to detect range_holder types
- [`is_move_only`](API-muesli-util-type_traits#is_move_only) — Trait to detect move-only types (move constructible but not copy constructible)
- [`pointers`](API-muesli-util-type_traits#pointers) — Value template to detect move-only types
- [`member_pointer_traits`](API-muesli-util-type_traits#member_pointer_traits) — Trait to extract owner and member types from pointers-to-members and member functions

### Concepts

- [`is_variant`](API-muesli-util-concepts#is_variant) — Trait to detect [std::variant](https://en.cppreference.com/w/cpp/utility/variant) types
- [`bool`](API-muesli-util-concepts#bool) — Value template for detecting [std::variant](https://en.cppreference.com/w/cpp/utility/variant) types
- [`HasBoolConversion`](API-muesli-util-concepts#HasBoolConversion) — Concept for types that can be converted to bool
- [`HasHasValue`](API-muesli-util-concepts#HasHasValue) — Concept for types with a has_value() method
- [`HasOptionalValueCheck`](API-muesli-util-concepts#HasOptionalValueCheck) — Concept for optional-like types with value checking
- [`HasValueType`](API-muesli-util-concepts#HasValueType) — Concept for types with a value_type member
- [`HasNextCodec`](API-muesli-util-concepts#HasNextCodec) — Concept for codecs with a next_codec() method
- [`CanEncodeRvalue`](API-muesli-util-concepts#CanEncodeRvalue) — Concept for codecs that can encode rvalue references
- [`CanEncodeConstRef`](API-muesli-util-concepts#CanEncodeConstRef) — Concept for codecs that can encode const references
- [`CanDecodeRvalue`](API-muesli-util-concepts#CanDecodeRvalue) — Concept for codecs that can decode rvalue references
- [`CanDecodeConstRef`](API-muesli-util-concepts#CanDecodeConstRef) — Concept for codecs that can decode const references
- [`Codec`](API-muesli-util-concepts#Codec) — Main Codec concept - defines the encoding/decoding interface
- [`HasProjectToEncoded`](API-muesli-util-concepts#HasProjectToEncoded) — Concept for types with a project() method that returns an encoded type
- [`HasProjectFromOwner`](API-muesli-util-concepts#HasProjectFromOwner) — Concept for types with a project() method given an owner type
- [`has_tuple_get_range`](API-muesli-util-concepts#has_tuple_get_range) — Helper trait for checking tuple element access
- [`HasTupleGetUpTo`](API-muesli-util-concepts#HasTupleGetUpTo) — Concept for tuples that support get<0> through get<N-1>
- [`HasNulloptConstructible`](API-muesli-util-concepts#HasNulloptConstructible) — Concept for types constructible from [std::nullopt](https://en.cppreference.com/w/cpp/utility/optional/nullopt)
- [`is_constructible_from_all_variant_alternatives`](API-muesli-util-concepts#is_constructible_from_all_variant_alternatives) — Trait to check if type is constructible from all variant alternatives
- [`ConstructibleFromAllVariantAlternatives`](API-muesli-util-concepts#ConstructibleFromAllVariantAlternatives) — Concept for types constructible from all alternatives in a variant
- [`HasTupleSize`](API-muesli-util-concepts#HasTupleSize) — Concept that detects presence of std::tuple_size specialisation

### Ranges

- [`move_only_generator`](API-muesli-util-range_holder#move_only_generator) — Move-only generator function wrapper
- [`m_callable`](API-muesli-util-range_holder#m_callable) — Default-constructs an empty generator that throws if invoked until assigned
- [`operator`](API-muesli-util-range_holder#operator) — Deleted copy constructor to preserve move-only semantics
- [`range_holder`](API-muesli-util-range_holder#range_holder) — Holder for ranges that can be either owned or generated on-the-fly
- [`iterator`](API-muesli-util-range_holder#iterator) — Iterator for range_holder supporting both span and generator modes
- [`m_span_it`](API-muesli-util-range_holder#m_span_it) — Default constructor
- [`m_cached_value`](API-muesli-util-range_holder#m_cached_value) — Constructs a generator-backed iterator; optionally as end sentinel
- [`m_data`](API-muesli-util-range_holder#m_data) — Deleted copy constructor to enforce move-only semantics
- [`end`](API-muesli-util-range_holder#end) — Wraps a contiguous range by referencing its span (caller must keep it alive)
- [`begin`](API-muesli-util-range_holder#begin) — Iterator to the first element (throws if holder is invalid)


