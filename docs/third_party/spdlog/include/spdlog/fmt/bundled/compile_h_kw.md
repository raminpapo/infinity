# Keywords Index: compile.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/compile.h`
**Total Keywords:** 272

---


## A

### `ARG_INDEX`

```

template <typename T, typename Args, size_t END_POS, int ARG_INDEX, int NEXT_ID,
          typename S>
```

[↑ Back to docs](compile_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](compile_h_docs.md)

### `Args`

```
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
template <typename... Args> struct type_list {};

```

[↑ Back to docs](compile_h_docs.md)

### `about`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)

### `and`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `appender`

```
  auto buf = detail::counting_buffer<>();
  fmt::format_to(appender(buf), fmt, args...);
  return buf.count();
```

[↑ Back to docs](compile_h_docs.md)

### `arg`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id`

```
  size_t end;
  int next_arg_id;
};
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id_end`

```
  arg_ref<Char> arg_id;
  const Char* arg_id_end;
};
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id_end_pos`

```
          parse_arg_id<ID>(str.data() + POS + 1, str.data() + str.size());
      constexpr auto arg_id_end_pos = arg_id_result.arg_id_end - str.data()...
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id_handler`

```

template <typename Char> struct arg_id_handler {
  arg_id_kind kind;
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id_kind`

```
template <typename Char> struct arg_id_handler {
  arg_id_kind kind;
  arg_ref<Char> arg_id;
```

[↑ Back to docs](compile_h_docs.md)

### `arg_id_result`

```

template <typename Char> struct parse_arg_id_result {
  arg_id_kind kind;
```

[↑ Back to docs](compile_h_docs.md)

### `arg_index`

```
template <int N, typename T, typename... Args, typename Char>
constexpr auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
  if constex...
```

[↑ Back to docs](compile_h_docs.md)

### `arg_name`

```
      // [[maybe_unused]] due to unused-but-set-parameter warning in GCC 7,8,9
      [[maybe_unused]] basic_string_view<Char> arg_name, const T& arg) ...
```

[↑ Back to docs](compile_h_docs.md)

### `arg_ref`

```
  arg_id_kind kind;
  arg_ref<Char> arg_id;

```

[↑ Back to docs](compile_h_docs.md)

### `args`

```
template <typename T, int N, typename... Args>
constexpr const T& get_arg_checked(const Args&... args) {
  const auto& arg = detail::get<N>(args...);
```

[↑ Back to docs](compile_h_docs.md)

### `argument`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `auto`

```
template <typename T, typename... Tail>
auto first(const T& value, const Tail&...) -> const T& {
  return value;
```

[↑ Back to docs](compile_h_docs.md)

### `automatic`

```
  constexpr int on_auto() {
    FMT_ASSERT(false, "handler cannot be used with automatic indexing");
    return 0;
```

[↑ Back to docs](compile_h_docs.md)


## B

### `back_inserter`

```
#ifndef FMT_MODULE
#  include <iterator>  // std::back_inserter
#endif
```

[↑ Back to docs](compile_h_docs.md)

### `basic_format_context`

```
    const auto& vargs =
        fmt::make_format_args<basic_format_context<OutputIt, Char>>(args...);
    basic_format_context<OutputIt, Char> ctx(out...
```

[↑ Back to docs](compile_h_docs.md)

### `basic_string`

```
template <int N, typename T, typename... Args, typename Char>
constexpr auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
  if constex...
```

[↑ Back to docs](compile_h_docs.md)

### `basic_string_view`

```
template <int N, typename T, typename... Args, typename Char>
constexpr auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
  if constex...
```

[↑ Back to docs](compile_h_docs.md)

### `begin`

```
      auto s = basic_string_view<Char>(arg);
      return copy<Char>(s.begin(), s.end(), out);
    } else {
```

[↑ Back to docs](compile_h_docs.md)

### `bool`

```
  template <typename OutputIt, typename T>
  constexpr static bool try_format_argument(
      OutputIt& out,
```

[↑ Back to docs](compile_h_docs.md)

### `bounds`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)

### `break`

```
  for (size_t size = str.size(); pos != size; ++pos) {
    if (str[pos] == '{' || str[pos] == '}') break;
  }
```

[↑ Back to docs](compile_h_docs.md)

### `buf`

```
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, char, traits>(out, ...
```

[↑ Back to docs](compile_h_docs.md)

### `bug`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)

### `but`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)


## C

### `Char`

```
#  if FMT_USE_NONTYPE_TEMPLATE_ARGS
template <int N, typename T, typename... Args, typename Char>
constexpr auto get_arg_index_by_name(basic_string_vi...
```

[↑ Back to docs](compile_h_docs.md)

### `CompiledFormat`

```

template <typename CompiledFormat, typename... Args,
          typename Char = typename CompiledFormat::char_type,
```

[↑ Back to docs](compile_h_docs.md)

### `Compiles`

```

// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
```

[↑ Back to docs](compile_h_docs.md)

### `Converts`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `cannot`

```
  constexpr int on_auto() {
    FMT_ASSERT(false, "handler cannot be used with automatic indexing");
    return 0;
```

[↑ Back to docs](compile_h_docs.md)

### `char`

```
  basic_string_view<Char> data;
  using char_type = Char;

```

[↑ Back to docs](compile_h_docs.md)

### `char_type`

```
  basic_string_view<Char> data;
  using char_type = Char;

```

[↑ Back to docs](compile_h_docs.md)

### `class`

```
// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};

```

[↑ Back to docs](compile_h_docs.md)

### `code`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `code_unit`

```

template <typename Char> struct code_unit {
  Char value;
```

[↑ Back to docs](compile_h_docs.md)

### `compilation`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `compile`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `compile_format_string`

```
template <typename Args, size_t POS, int ID, typename S>
constexpr auto compile_format_string(S fmt);

```

[↑ Back to docs](compile_h_docs.md)

### `compile_parse_context`

```
  auto ctx =
      compile_parse_context<Char>(str, max_value<int>(), nullptr, next_arg_id);
  auto f = formatter<T, Char>();
```

[↑ Back to docs](compile_h_docs.md)

### `compiled`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `compiled_string`

```
// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};

```

[↑ Back to docs](compile_h_docs.md)

### `compiler`

```
 * compile time and converted into efficient formatting code. Requires C++17
 * `constexpr if` compiler support.
 *
```

[↑ Back to docs](compile_h_docs.md)

### `concat`

```

template <typename L, typename R> struct concat {
  L lhs;
```

[↑ Back to docs](compile_h_docs.md)

### `const`

```
 * compile time and converted into efficient formatting code. Requires C++17
 * `constexpr if` compiler support.
 *
```

[↑ Back to docs](compile_h_docs.md)

### `constexpr`

```
 * compile time and converted into efficient formatting code. Requires C++17
 * `constexpr if` compiler support.
 *
```

[↑ Back to docs](compile_h_docs.md)

### `contributors`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `converted`

```
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Requires C+...
```

[↑ Back to docs](compile_h_docs.md)

### `convertible`

```

// This ensures that the argument type is convertible to `const T&`.
template <typename T, int N, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `copy`

```
      auto s = basic_string_view<Char>(arg);
      return copy<Char>(s.begin(), s.end(), out);
    } else {
```

[↑ Back to docs](compile_h_docs.md)

### `count`

```
  fmt::format_to(std::back_inserter(buf), fmt, std::forward<Args>(args)...);
  return {buf.out(), buf.count()};
}
```

[↑ Back to docs](compile_h_docs.md)

### `counting_buffer`

```
    -> size_t {
  auto buf = detail::counting_buffer<>();
  fmt::format_to(appender(buf), fmt, args...);
```

[↑ Back to docs](compile_h_docs.md)

### `ctx`

```
        fmt::make_format_args<basic_format_context<OutputIt, Char>>(args...);
    basic_format_context<OutputIt, Char> ctx(out, vargs);
    return fmt...
```

[↑ Back to docs](compile_h_docs.md)


## D

### `data`

```
template <typename Char> struct text {
  basic_string_view<Char> data;
  using char_type = Char;
```

[↑ Back to docs](compile_h_docs.md)

### `decltype`

```
  using type =
      remove_cvref_t<decltype(detail::get<N>(std::declval<Args>()...))>;
};
```

[↑ Back to docs](compile_h_docs.md)

### `declval`

```
  using type =
      remove_cvref_t<decltype(detail::get<N>(std::declval<Args>()...))>;
};
```

[↑ Back to docs](compile_h_docs.md)

### `define`

```
#ifndef FMT_COMPILE_H_
#define FMT_COMPILE_H_

```

[↑ Back to docs](compile_h_docs.md)

### `defined`

```
 */
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
#  define FMT_COMPILE(s) FMT_STRING_IMPL(s, fmt::compiled_string)
```

[↑ Back to docs](compile_h_docs.md)

### `detail`

```

namespace detail {

```

[↑ Back to docs](compile_h_docs.md)

### `due`

```
      OutputIt& out,
      // [[maybe_unused]] due to unused-but-set-parameter warning in GCC 7,8,9
      [[maybe_unused]] basic_string_view<Char> arg...
```

[↑ Back to docs](compile_h_docs.md)


## E

### `END_POS`

```

template <typename T, typename Args, size_t END_POS, int ARG_INDEX, int NEXT_ID,
          typename S>
```

[↑ Back to docs](compile_h_docs.md)

### `Enable`

```

template <typename T, typename Enable = void> struct field_type {
  using type = remove_cvref_t<T>;
```

[↑ Back to docs](compile_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](compile_h_docs.md)

### `efficient`

```
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Requires C+...
```

[↑ Back to docs](compile_h_docs.md)

### `else`

```
#  define FMT_COMPILE(s) FMT_STRING_IMPL(s, fmt::compiled_string)
#else
#  define FMT_COMPILE(s) FMT_STRING(s)
```

[↑ Back to docs](compile_h_docs.md)

### `empty`

```

// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
```

[↑ Back to docs](compile_h_docs.md)

### `enable_if_t`

```
template <typename T>
struct field_type<T, enable_if_t<detail::is_named_arg<T>::value>> {
  using type = remove_cvref_t<decltype(T::value)>;
```

[↑ Back to docs](compile_h_docs.md)

### `end`

```
#  include <iterator>  // std::back_inserter
#endif

```

[↑ Back to docs](compile_h_docs.md)

### `endif`

```
#  include <iterator>  // std::back_inserter
#endif

```

[↑ Back to docs](compile_h_docs.md)

### `ensures`

```

// This ensures that the argument type is convertible to `const T&`.
template <typename T, int N, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `enum`

```

enum { manual_indexing_id = -1 };

```

[↑ Back to docs](compile_h_docs.md)

### `expected`

```
  } else if constexpr (c != ':') {
    FMT_THROW(format_error("expected ':'"));
  } else {
```

[↑ Back to docs](compile_h_docs.md)

### `experimental`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)


## F

### `FILE`

```
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
void print(std::FILE* f, const S& fmt, const Args&... args) {
  auto buf = memory_buffer();
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_ASSERT`

```
  constexpr int on_auto() {
    FMT_ASSERT(false, "handler cannot be used with automatic indexing");
    return 0;
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_BEGIN_EXPORT`

```

FMT_BEGIN_EXPORT

```

[↑ Back to docs](compile_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE

```

[↑ Back to docs](compile_h_docs.md)

### `FMT_COMPILE`

```

#ifndef FMT_COMPILE_H_
#define FMT_COMPILE_H_
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_COMPILE_H_`

```

#ifndef FMT_COMPILE_H_
#define FMT_COMPILE_H_
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_CONSTEXPR`

```
template <typename... Args, typename Char>
FMT_CONSTEXPR auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
#  if FMT_USE_NONTYPE_TEMPL...
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_CONSTEXPR20`

```
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
FMT_CONSTEXPR20 auto formatted_size(const S& fmt, const Args&... args)
    -> size_t {
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_ENABLE_IF`

```
template <typename... Args, typename S,
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
constexpr auto compile(S fmt) {
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](compile_h_docs.md)

### `FMT_EXPORT`

```
// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};

```

[↑ Back to docs](compile_h_docs.md)

### `FMT_INLINE`

```
  template <typename OutputIt, typename... Args>
  constexpr FMT_INLINE OutputIt format(OutputIt out,
                                       const Arg...
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <iterator>  // std::back_inserter
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_STRING`

```
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
#  define FMT_COMPILE(s) FMT_STRING_IMPL(s, fmt::compiled_string)
#else
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_STRING_IMPL`

```
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
#  define FMT_COMPILE(s) FMT_STRING_IMPL(s, fmt::compiled_string)
#else
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_THROW`

```
    if (!found) {
      FMT_THROW(format_error("argument with specified name is not found"));
    }
```

[↑ Back to docs](compile_h_docs.md)

### `FMT_USE_NONTYPE_TEMPLATE_ARGS`

```

#  if FMT_USE_NONTYPE_TEMPLATE_ARGS
template <int N, typename T, typename... Args, typename Char>
```

[↑ Back to docs](compile_h_docs.md)

### `For`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `false`

```

template <typename T> struct is_compiled_format : std::false_type {};

```

[↑ Back to docs](compile_h_docs.md)

### `false_type`

```

template <typename T> struct is_compiled_format : std::false_type {};

```

[↑ Back to docs](compile_h_docs.md)

### `fast`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `field`

```

// A replacement field that refers to argument N.
template <typename Char, typename T, int N> struct field {
```

[↑ Back to docs](compile_h_docs.md)

### `field_type`

```

template <typename T, typename Enable = void> struct field_type {
  using type = remove_cvref_t<T>;
```

[↑ Back to docs](compile_h_docs.md)

### `first`

```
template <typename T, typename... Tail>
auto first(const T& value, const Tail&...) -> const T& {
  return value;
```

[↑ Back to docs](compile_h_docs.md)

### `fixed_buffer_traits`

```
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, char, traits>(out, ...
```

[↑ Back to docs](compile_h_docs.md)

### `fixed_string`

```
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
  return FMT_COMPILE(Str.data);
```

[↑ Back to docs](compile_h_docs.md)

### `fmt`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `for`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `format`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `format_error`

```
    if (!found) {
      FMT_THROW(format_error("argument with specified name is not found"));
    }
```

[↑ Back to docs](compile_h_docs.md)

### `format_to`

```
          FMT_ENABLE_IF(detail::is_compiled_format<CompiledFormat>::value)>
constexpr FMT_INLINE OutputIt format_to(OutputIt out, const CompiledFormat...
```

[↑ Back to docs](compile_h_docs.md)

### `format_to_n`

```
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
auto format_to_n(OutputIt out, size_t n, const S& fmt, Args&&... args)
    -> format_to_n_resul...
```

[↑ Back to docs](compile_h_docs.md)

### `format_to_n_result`

```
auto format_to_n(OutputIt out, size_t n, const S& fmt, Args&&... args)
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_tra...
```

[↑ Back to docs](compile_h_docs.md)

### `formatted_size`

```
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
FMT_CONSTEXPR20 auto formatted_size(const S& fmt, const Args&... args)
    -> size_t {
```

[↑ Back to docs](compile_h_docs.md)

### `formatter`

```
  using char_type = Char;
  formatter<T, Char> fmt;

```

[↑ Back to docs](compile_h_docs.md)

### `formatting`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `forward`

```
        static_cast<basic_string_view<typename S::char_type>>(S()),
        std::forward<Args>(args)...);
  } else {
```

[↑ Back to docs](compile_h_docs.md)

### `found`

```
  constexpr OutputIt format(OutputIt out, const Args&... args) const {
    bool found = (try_format_argument(out, name, args) || ...);
    if (!found)...
```

[↑ Back to docs](compile_h_docs.md)

### `from`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)


## G

### `GCC`

```
      OutputIt& out,
      // [[maybe_unused]] due to unused-but-set-parameter warning in GCC 7,8,9
      [[maybe_unused]] basic_string_view<Char> arg...
```

[↑ Back to docs](compile_h_docs.md)

### `get`

```
template <int N, typename T, typename... Args>
constexpr const auto& get([[maybe_unused]] const T& first,
                          [[maybe_unused]] c...
```

[↑ Back to docs](compile_h_docs.md)

### `get_arg_checked`

```
template <typename T, int N, typename... Args>
constexpr const T& get_arg_checked(const Args&... args) {
  const auto& arg = detail::get<N>(args...);
```

[↑ Back to docs](compile_h_docs.md)

### `get_arg_index_by_name`

```
template <int N, typename T, typename... Args, typename Char>
constexpr auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
  if constex...
```

[↑ Back to docs](compile_h_docs.md)

### `get_type`

```

template <int N, typename> struct get_type_impl;

```

[↑ Back to docs](compile_h_docs.md)

### `get_type_impl`

```

template <int N, typename> struct get_type_impl;

```

[↑ Back to docs](compile_h_docs.md)


## H

### `handler`

```

template <typename Char> struct arg_id_handler {
  arg_id_kind kind;
```

[↑ Back to docs](compile_h_docs.md)

### `has`

```

// A replacement field that refers to argument N and has format specifiers.
template <typename Char, typename T, int N> struct spec_field {
```

[↑ Back to docs](compile_h_docs.md)

### `head`

```
template <typename Args, size_t POS, int ID, typename T, typename S>
constexpr auto parse_tail(T head, S fmt) {
  if constexpr (POS != basic_string_vi...
```

[↑ Back to docs](compile_h_docs.md)


## I

### `ifndef`

```

#ifndef FMT_COMPILE_H_
#define FMT_COMPILE_H_
```

[↑ Back to docs](compile_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <iterator>  // std::back_inserter
#endif
```

[↑ Back to docs](compile_h_docs.md)

### `index`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `indexing`

```

enum { manual_indexing_id = -1 };

```

[↑ Back to docs](compile_h_docs.md)

### `info`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](compile_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](compile_h_docs.md)

### `inline`

```
#if FMT_USE_NONTYPE_TEMPLATE_ARGS
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
```

[↑ Back to docs](compile_h_docs.md)

### `input`

```
// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
template <typename Args, s...
```

[↑ Back to docs](compile_h_docs.md)

### `int`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `into`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `is_base_of`

```
template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};

```

[↑ Back to docs](compile_h_docs.md)

### `is_compiled_format`

```

template <typename T> struct is_compiled_format : std::false_type {};

```

[↑ Back to docs](compile_h_docs.md)

### `is_compiled_string`

```
template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};

```

[↑ Back to docs](compile_h_docs.md)

### `is_convertible`

```
    const T& arg = get_arg_checked<T, N>(args...);
    if constexpr (std::is_convertible<T, basic_string_view<Char>>::value) {
      auto s = basic_st...
```

[↑ Back to docs](compile_h_docs.md)

### `is_named_arg`

```
  const auto& arg = detail::get<N>(args...);
  if constexpr (detail::is_named_arg<remove_cvref_t<decltype(arg)>>()) {
    return arg.value;
```

[↑ Back to docs](compile_h_docs.md)

### `is_same`

```
    constexpr auto tail = compile_format_string<Args, POS, ID>(fmt);
    if constexpr (std::is_same<remove_cvref_t<decltype(tail)>,
                  ...
```

[↑ Back to docs](compile_h_docs.md)

### `is_static_named_arg`

```
constexpr auto get_arg_index_by_name(basic_string_view<Char> name) -> int {
  if constexpr (is_static_named_arg<T>()) {
    if (name == T::name) retur...
```

[↑ Back to docs](compile_h_docs.md)

### `iterator`

```
#ifndef FMT_MODULE
#  include <iterator>  // std::back_inserter
#endif
```

[↑ Back to docs](compile_h_docs.md)

### `iterator_buffer`

```
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, char, traits>(out, n);
  fmt::format_to(std::back_inserte...
```

[↑ Back to docs](compile_h_docs.md)


## K

### `kind`

```
template <typename Char> struct arg_id_handler {
  arg_id_kind kind;
  arg_ref<Char> arg_id;
```

[↑ Back to docs](compile_h_docs.md)


## L

### `lhs`

```
template <typename L, typename R> struct concat {
  L lhs;
  R rhs;
```

[↑ Back to docs](compile_h_docs.md)

### `library`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](compile_h_docs.md)

### `literal`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `literals`

```
#if FMT_USE_NONTYPE_TEMPLATE_ARGS
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
```

[↑ Back to docs](compile_h_docs.md)


## M

### `MSVC`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)

### `make_concat`

```
template <typename L, typename R>
constexpr concat<L, R> make_concat(L lhs, R rhs) {
  return {lhs, rhs};
```

[↑ Back to docs](compile_h_docs.md)

### `make_format_args`

```
    const auto& vargs =
        fmt::make_format_args<basic_format_context<OutputIt, Char>>(args...);
    basic_format_context<OutputIt, Char> ctx(out...
```

[↑ Back to docs](compile_h_docs.md)

### `make_text`

```
template <typename Char>
constexpr text<Char> make_text(basic_string_view<Char> s, size_t pos,
                               size_t size) {
```

[↑ Back to docs](compile_h_docs.md)

### `manual`

```

enum { manual_indexing_id = -1 };

```

[↑ Back to docs](compile_h_docs.md)

### `manual_indexing_id`

```

enum { manual_indexing_id = -1 };

```

[↑ Back to docs](compile_h_docs.md)

### `max_value`

```
  auto ctx =
      compile_parse_context<Char>(str, max_value<int>(), nullptr, next_arg_id);
  auto f = formatter<T, Char>();
```

[↑ Back to docs](compile_h_docs.md)

### `maybe_unused`

```
template <int N, typename T, typename... Args>
constexpr const auto& get([[maybe_unused]] const T& first,
                          [[maybe_unused]] c...
```

[↑ Back to docs](compile_h_docs.md)

### `memory_buffer`

```
void print(std::FILE* f, const S& fmt, const Args&... args) {
  auto buf = memory_buffer();
  fmt::format_to(appender(buf), fmt, args...);
```

[↑ Back to docs](compile_h_docs.md)

### `method`

```
 *
 *     // Converts 42 into std::string using the most efficient method and no
 *     // runtime format string processing.
```

[↑ Back to docs](compile_h_docs.md)

### `missing`

```
          arg_id_end_pos != str.size() ? str[arg_id_end_pos] : char_type();
      static_assert(c == '}' || c == ':', "missing '}' in format string");...
```

[↑ Back to docs](compile_h_docs.md)

### `most`

```
 *
 *     // Converts 42 into std::string using the most efficient method and no
 *     // runtime format string processing.
```

[↑ Back to docs](compile_h_docs.md)


## N

### `NEXT_ID`

```

template <typename T, typename Args, size_t END_POS, int ARG_INDEX, int NEXT_ID,
          typename S>
```

[↑ Back to docs](compile_h_docs.md)

### `name`

```

template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};
```

[↑ Back to docs](compile_h_docs.md)

### `namespace`

```

namespace detail {

```

[↑ Back to docs](compile_h_docs.md)

### `next_arg_id`

```
  size_t end;
  int next_arg_id;
};
```

[↑ Back to docs](compile_h_docs.md)

### `next_id`

```
                    "cannot switch from manual to automatic argument indexing");
      constexpr auto next_id =
          ID != manual_indexing_id ? I...
```

[↑ Back to docs](compile_h_docs.md)

### `non`

```
constexpr auto parse_arg_id(const Char* begin, const Char* end) {
  auto handler = arg_id_handler<Char>{arg_id_kind::none, arg_ref<Char>{}};
  auto ar...
```

[↑ Back to docs](compile_h_docs.md)

### `none`

```
constexpr auto parse_arg_id(const Char* begin, const Char* end) {
  auto handler = arg_id_handler<Char>{arg_id_kind::none, arg_ref<Char>{}};
  auto ar...
```

[↑ Back to docs](compile_h_docs.md)

### `not`

```
    if (!found) {
      FMT_THROW(format_error("argument with specified name is not found"));
    }
```

[↑ Back to docs](compile_h_docs.md)

### `nullptr`

```
  auto ctx =
      compile_parse_context<Char>(str, max_value<int>(), nullptr, next_arg_id);
  auto f = formatter<T, Char>();
```

[↑ Back to docs](compile_h_docs.md)


## O

### `OutputIt`

```

  template <typename OutputIt, typename... Args>
  constexpr OutputIt format(OutputIt out, const Args&...) const {
```

[↑ Back to docs](compile_h_docs.md)

### `on_auto`

```

  constexpr int on_auto() {
    FMT_ASSERT(false, "handler cannot be used with automatic indexing");
```

[↑ Back to docs](compile_h_docs.md)

### `on_index`

```
  }
  constexpr int on_index(int id) {
    kind = arg_id_kind::index;
```

[↑ Back to docs](compile_h_docs.md)

### `on_name`

```
  }
  constexpr int on_name(basic_string_view<Char> id) {
    kind = arg_id_kind::name;
```

[↑ Back to docs](compile_h_docs.md)

### `operator`

```
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
  return FMT_COMPILE(Str.data);
```

[↑ Back to docs](compile_h_docs.md)

### `out`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)


## P

### `POS`

```

template <typename Args, size_t POS, int ID, typename S>
constexpr auto compile_format_string(S fmt);
```

[↑ Back to docs](compile_h_docs.md)

### `parameter`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)

### `parse`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `parse_arg_id`

```

template <typename Char> struct parse_arg_id_result {
  arg_id_kind kind;
```

[↑ Back to docs](compile_h_docs.md)

### `parse_arg_id_result`

```

template <typename Char> struct parse_arg_id_result {
  arg_id_kind kind;
```

[↑ Back to docs](compile_h_docs.md)

### `parse_replacement_field_then_tail`

```
          typename S>
constexpr auto parse_replacement_field_then_tail(S fmt) {
  using char_type = typename S::char_type;
```

[↑ Back to docs](compile_h_docs.md)

### `parse_specs`

```

template <typename T, typename Char> struct parse_specs_result {
  formatter<T, Char> fmt;
```

[↑ Back to docs](compile_h_docs.md)

### `parse_specs_result`

```

template <typename T, typename Char> struct parse_specs_result {
  formatter<T, Char> fmt;
```

[↑ Back to docs](compile_h_docs.md)

### `parse_tail`

```
template <typename Args, size_t POS, int ID, typename T, typename S>
constexpr auto parse_tail(T head, S fmt) {
  if constexpr (POS != basic_string_vi...
```

[↑ Back to docs](compile_h_docs.md)

### `parse_text`

```
template <typename Char>
constexpr size_t parse_text(basic_string_view<Char> str, size_t pos) {
  for (size_t size = str.size(); pos != size; ++pos) {
```

[↑ Back to docs](compile_h_docs.md)

### `parsed`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `parsing`

```
        } else if constexpr (c == ':') {
          return unknown_format();  // no type info for specs parsing
        }
```

[↑ Back to docs](compile_h_docs.md)

### `pos`

```
template <typename Char>
constexpr text<Char> make_text(basic_string_view<Char> s, size_t pos,
                               size_t size) {
```

[↑ Back to docs](compile_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `print`

```
          FMT_ENABLE_IF(is_compiled_string<S>::value)>
void print(std::FILE* f, const S& fmt, const Args&... args) {
  auto buf = memory_buffer();
```

[↑ Back to docs](compile_h_docs.md)

### `processing`

```
 *     // Converts 42 into std::string using the most efficient method and no
 *     // runtime format string processing.
 *     std::string s = fmt::...
```

[↑ Back to docs](compile_h_docs.md)


## R

### `Requires`

```
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Requires C+...
```

[↑ Back to docs](compile_h_docs.md)

### `Returns`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](compile_h_docs.md)

### `reference`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `refers`

```

// A replacement field that refers to argument N.
template <typename Char, typename T, int N> struct field {
```

[↑ Back to docs](compile_h_docs.md)

### `remove_cv`

```
  using type =
      remove_cvref_t<decltype(detail::get<N>(std::declval<Args>()...))>;
};
```

[↑ Back to docs](compile_h_docs.md)

### `remove_cvref_t`

```
  using type =
      remove_cvref_t<decltype(detail::get<N>(std::declval<Args>()...))>;
};
```

[↑ Back to docs](compile_h_docs.md)

### `remove_prefix`

```
                                                  size_t pos, int next_arg_id) {
  str.remove_prefix(pos);
  auto ctx =
```

[↑ Back to docs](compile_h_docs.md)

### `replacement`

```

// A replacement field that refers to argument N.
template <typename Char, typename T, int N> struct field {
```

[↑ Back to docs](compile_h_docs.md)

### `representation`

```

// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
```

[↑ Back to docs](compile_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](compile_h_docs.md)

### `rest`

```

// Returns a reference to the argument at index N from [first, rest...].
template <int N, typename T, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `result`

```

template <typename T, typename Char> struct parse_specs_result {
  formatter<T, Char> fmt;
```

[↑ Back to docs](compile_h_docs.md)

### `return`

```
 */
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
#  define FMT_COMPILE(s) FMT_STRING_IMPL(s, fmt::compiled_string)
```

[↑ Back to docs](compile_h_docs.md)

### `returns`

```

// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
```

[↑ Back to docs](compile_h_docs.md)

### `rhs`

```
  L lhs;
  R rhs;
  using char_type = typename L::char_type;
```

[↑ Back to docs](compile_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](compile_h_docs.md)

### `runtime`

```
 *     // Converts 42 into std::string using the most efficient method and no
 *     // runtime format string processing.
 *     std::string s = fmt::...
```

[↑ Back to docs](compile_h_docs.md)

### `runtime_named_field`

```
// A replacement field that refers to argument with name.
template <typename Char> struct runtime_named_field {
  using char_type = Char;
```

[↑ Back to docs](compile_h_docs.md)


## S

### `S`

```

FMT_BEGIN_NAMESPACE

```

[↑ Back to docs](compile_h_docs.md)

### `Str`

```
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
  return FMT_COMPILE(Str.data);
```

[↑ Back to docs](compile_h_docs.md)

### `set`

```
      OutputIt& out,
      // [[maybe_unused]] due to unused-but-set-parameter warning in GCC 7,8,9
      [[maybe_unused]] basic_string_view<Char> arg...
```

[↑ Back to docs](compile_h_docs.md)

### `size`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)

### `size_t`

```
template <typename Char>
constexpr text<Char> make_text(basic_string_view<Char> s, size_t pos,
                               size_t size) {
```

[↑ Back to docs](compile_h_docs.md)

### `sizeof`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)

### `spec_field`

```
// A replacement field that refers to argument N and has format specifiers.
template <typename Char, typename T, int N> struct spec_field {
  using ch...
```

[↑ Back to docs](compile_h_docs.md)

### `specified`

```
    if (!found) {
      FMT_THROW(format_error("argument with specified name is not found"));
    }
```

[↑ Back to docs](compile_h_docs.md)

### `specifiers`

```

// A replacement field that refers to argument N and has format specifiers.
template <typename Char, typename T, int N> struct spec_field {
```

[↑ Back to docs](compile_h_docs.md)

### `specs`

```

template <typename T, typename Char> struct parse_specs_result {
  formatter<T, Char> fmt;
```

[↑ Back to docs](compile_h_docs.md)

### `static`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)

### `static_assert`

```
                          [[maybe_unused]] const Args&... rest) {
  static_assert(N < 1 + sizeof...(Args), "index is out of bounds");
  if constexpr (...
```

[↑ Back to docs](compile_h_docs.md)

### `static_cast`

```
    return fmt::format(
        static_cast<basic_string_view<typename S::char_type>>(S()),
        std::forward<Args>(args)...);
```

[↑ Back to docs](compile_h_docs.md)

### `std`

```
#ifndef FMT_MODULE
#  include <iterator>  // std::back_inserter
#endif
```

[↑ Back to docs](compile_h_docs.md)

### `stdout`

```
void print(const S& fmt, const Args&... args) {
  print(stdout, fmt, args...);
}
```

[↑ Back to docs](compile_h_docs.md)

### `str`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `string`

```
// Formatting library for C++ - experimental format string compilation
//
```

[↑ Back to docs](compile_h_docs.md)

### `struct`

```
template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};

```

[↑ Back to docs](compile_h_docs.md)

### `support`

```
 * compile time and converted into efficient formatting code. Requires C++17
 * `constexpr if` compiler support.
 *
```

[↑ Back to docs](compile_h_docs.md)

### `switch`

```
      static_assert(ID != manual_indexing_id,
                    "cannot switch from manual to automatic argument indexing");
      constexpr auto ne...
```

[↑ Back to docs](compile_h_docs.md)


## T

### `T`

```

#ifndef FMT_COMPILE_H_
#define FMT_COMPILE_H_
```

[↑ Back to docs](compile_h_docs.md)

### `Tail`

```

template <typename T, typename... Tail>
auto first(const T& value, const Tail&...) -> const T& {
```

[↑ Back to docs](compile_h_docs.md)

### `This`

```

// This ensures that the argument type is convertible to `const T&`.
template <typename T, int N, typename... Args>
```

[↑ Back to docs](compile_h_docs.md)

### `tail`

```

namespace detail {

```

[↑ Back to docs](compile_h_docs.md)

### `template`

```

template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};
```

[↑ Back to docs](compile_h_docs.md)

### `text`

```

template <typename Char> struct text {
  basic_string_view<Char> data;
```

[↑ Back to docs](compile_h_docs.md)

### `that`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](compile_h_docs.md)

### `time`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `to_string`

```
                        remove_cvref_t<decltype(first)>>::value) {
        return fmt::to_string(first.value);
      } else {
```

[↑ Back to docs](compile_h_docs.md)

### `to_unsigned`

```
  auto end = f.parse(ctx);
  return {f, pos + fmt::detail::to_unsigned(end - str.data()),
          next_arg_id == 0 ? manual_indexing_id : ctx.next_a...
```

[↑ Back to docs](compile_h_docs.md)

### `traits`

```
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, char, traits>(out, ...
```

[↑ Back to docs](compile_h_docs.md)

### `true`

```
template <typename Char>
struct is_compiled_format<text<Char>> : std::true_type {};

```

[↑ Back to docs](compile_h_docs.md)

### `true_type`

```
template <typename Char>
struct is_compiled_format<text<Char>> : std::true_type {};

```

[↑ Back to docs](compile_h_docs.md)

### `try_format_argument`

```
  template <typename OutputIt, typename T>
  constexpr static bool try_format_argument(
      OutputIt& out,
```

[↑ Back to docs](compile_h_docs.md)

### `type`

```

template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};
```

[↑ Back to docs](compile_h_docs.md)

### `type_list`

```
#if defined(__cpp_if_constexpr) && defined(__cpp_return_type_deduction)
template <typename... Args> struct type_list {};

```

[↑ Back to docs](compile_h_docs.md)

### `typename`

```

template <typename S>
struct is_compiled_string : std::is_base_of<compiled_string, S> {};
```

[↑ Back to docs](compile_h_docs.md)


## U

### `unknown_format`

```

struct unknown_format {};

```

[↑ Back to docs](compile_h_docs.md)

### `unmatched`

```
    if constexpr (POS + 1 == str.size())
      FMT_THROW(format_error("unmatched '{' in format string"));
    if constexpr (str[POS + 1] == '{') {
```

[↑ Back to docs](compile_h_docs.md)

### `unrecognized`

```
// Compiles a non-empty format string and returns the compiled representation
// or unknown_format() on unrecognized input.
template <typename Args, s...
```

[↑ Back to docs](compile_h_docs.md)

### `unused`

```
template <int N, typename T, typename... Args>
constexpr const auto& get([[maybe_unused]] const T& first,
                          [[maybe_unused]] c...
```

[↑ Back to docs](compile_h_docs.md)

### `used`

```
template <int N, typename T, typename... Args>
constexpr const auto& get([[maybe_unused]] const T& first,
                          [[maybe_unused]] c...
```

[↑ Back to docs](compile_h_docs.md)

### `using`

```
 *
 *     // Converts 42 into std::string using the most efficient method and no
 *     // runtime format string processing.
```

[↑ Back to docs](compile_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)

### `value`

```
template <typename T, typename... Tail>
auto first(const T& value, const Tail&...) -> const T& {
  return value;
```

[↑ Back to docs](compile_h_docs.md)

### `vargs`

```
                                       const Args&... args) const {
    const auto& vargs =
        fmt::make_format_args<basic_format_context<OutputI...
```

[↑ Back to docs](compile_h_docs.md)

### `void`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)


## W

### `Workaround`

```
    return get_arg_index_by_name<N + 1, Args...>(name);
  (void)name;  // Workaround an MSVC bug about "unused" parameter.
  return -1;
```

[↑ Back to docs](compile_h_docs.md)

### `warning`

```
      OutputIt& out,
      // [[maybe_unused]] due to unused-but-set-parameter warning in GCC 7,8,9
      [[maybe_unused]] basic_string_view<Char> arg...
```

[↑ Back to docs](compile_h_docs.md)

### `which`

```

// A compile-time string which is compiled into fast formatting code.
FMT_EXPORT class compiled_string {};
```

[↑ Back to docs](compile_h_docs.md)

### `will`

```
/**
 * Converts a string literal `s` into a format string that will be parsed at
 * compile time and converted into efficient formatting code. Require...
```

[↑ Back to docs](compile_h_docs.md)

### `with`

```

// A replacement field that refers to argument with name.
template <typename Char> struct runtime_named_field {
```

[↑ Back to docs](compile_h_docs.md)

### `write`

```
  constexpr OutputIt format(OutputIt out, const Args&...) const {
    return write<Char>(out, data);
  }
```

[↑ Back to docs](compile_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](compile_h_docs.md)


## _

### `_cf`

```
inline namespace literals {
template <detail::fixed_string Str> constexpr auto operator""_cf() {
  return FMT_COMPILE(Str.data);
```

[↑ Back to docs](compile_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
