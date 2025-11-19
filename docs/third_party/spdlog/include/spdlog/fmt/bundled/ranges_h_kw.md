# Keywords Index: ranges.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/ranges.h`
**Total Keywords:** 323

---


## A

### `ADL`

```

// ADL overloads. Only participate in overload resolution if member functions
// are not found.
```

[↑ Back to docs](ranges_h_docs.md)

### `Access`

```
      static auto get(const T& v) -> all {
        return {v.*(&getter::c)};  // Access c through the derived class.
      }
```

[↑ Back to docs](ranges_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
//
```

[↑ Back to docs](ranges_h_docs.md)

### `adaptor`

```
namespace detail {
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
```

[↑ Back to docs](ranges_h_docs.md)

### `advance_to`

```
  void operator()(const formatter<T, char_type>& f, const T& v) {
    if (i > 0) ctx.advance_to(detail::copy<char_type>(separator, ctx.out()));
    ct...
```

[↑ Back to docs](ranges_h_docs.md)

### `all`

```
  template <size_t... Is>
  static auto all_true(index_sequence<Is...>,
                       integer_sequence<bool, (Is >= 0)...>) -> std::true_type...
```

[↑ Back to docs](ranges_h_docs.md)

### `all_true`

```
  template <size_t... Is>
  static auto all_true(index_sequence<Is...>,
                       integer_sequence<bool, (Is >= 0)...>) -> std::true_type...
```

[↑ Back to docs](ranges_h_docs.md)

### `and`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `anything`

```

// We don't use the Range's value_type for anything, but we do need the Range's
// reference type, with cv-ref stripped.
```

[↑ Back to docs](ranges_h_docs.md)

### `applies`

```
 *
 * `fmt::join` applies passed format specifiers to the range elements:
 *
```

[↑ Back to docs](ranges_h_docs.md)

### `are`

```
// ADL overloads. Only participate in overload resolution if member functions
// are not found.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `arr`

```

// C array overload
template <typename T, std::size_t N>
```

[↑ Back to docs](ranges_h_docs.md)

### `array`

```

// C array overload
template <typename T, std::size_t N>
```

[↑ Back to docs](ranges_h_docs.md)

### `arrays`

```
#if FMT_MSC_VERSION && FMT_MSC_VERSION < 1920
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_re...
```

[↑ Back to docs](ranges_h_docs.md)

### `auto`

```
template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
  template <typename> static void check...
```

[↑ Back to docs](ranges_h_docs.md)


## B

### `basic_memory_buffer`

```
  auto write_debug_string(Output& out, It it, Sentinel end) const -> Output {
    auto buf = basic_memory_buffer<Char>();
    for (; it != end; ++it) ...
```

[↑ Back to docs](ranges_h_docs.md)

### `basic_string`

```
  FormatContext& ctx;
  basic_string_view<char_type> separator;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `basic_string_view`

```
  FormatContext& ctx;
  basic_string_view<char_type> separator;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `because`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `begin`

```
template <typename T, std::size_t N>
auto range_begin(const T (&arr)[N]) -> const T* {
  return arr;
```

[↑ Back to docs](ranges_h_docs.md)

### `bool`

```
 public:
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
```

[↑ Back to docs](ranges_h_docs.md)

### `bool_constant`

```
    enable_if_t<conjunction<
        bool_constant<
            range_format_kind<R, Char>::value != range_format::disabled &&
```

[↑ Back to docs](ranges_h_docs.md)

### `break`

```
      ++it;
      break;
    case '?':
```

[↑ Back to docs](ranges_h_docs.md)

### `buf`

```
  auto write_debug_string(Output& out, It it, Sentinel end) const -> Output {
    auto buf = basic_memory_buffer<Char>();
    for (; it != end; ++it) ...
```

[↑ Back to docs](ranges_h_docs.md)

### `bug`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `but`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)


## C

### `Char`

```
// Workaround a bug in MSVC 2019 (v140).
template <typename Char, typename... T>
using result_t = std::tuple<formatter<remove_cvref_t<T>, Char>...>;
```

[↑ Back to docs](ranges_h_docs.md)

### `Check`

```

// Check for integer_sequence
#if defined(__cpp_lib_integer_sequence) || FMT_MSC_VERSION >= 1900
```

[↑ Back to docs](ranges_h_docs.md)

### `Container`

```

template <typename Container> struct all {
  const Container& c;
```

[↑ Back to docs](ranges_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)

### `case`

```
    switch (detail::to_ascii(*it)) {
    case 'n':
      set_brackets({}, {});
```

[↑ Back to docs](ranges_h_docs.md)

### `char`

```
template <typename FormatContext> struct format_tuple_element {
  using char_type = typename FormatContext::char_type;

```

[↑ Back to docs](ranges_h_docs.md)

### `char_type`

```
template <typename FormatContext> struct format_tuple_element {
  using char_type = typename FormatContext::char_type;

```

[↑ Back to docs](ranges_h_docs.md)

### `check`

```
template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
  template <typename> static void check...
```

[↑ Back to docs](ranges_h_docs.md)

### `class`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `close`

```
  FMT_CONSTEXPR void set_brackets(basic_string_view<Char> open,
                                  basic_string_view<Char> close) {
    opening_bracket...
```

[↑ Back to docs](ranges_h_docs.md)

### `closing_bracket_`

```
      detail::string_literal<Char, '('>{};
  basic_string_view<Char> closing_bracket_ =
      detail::string_literal<Char, ')'>{};
```

[↑ Back to docs](ranges_h_docs.md)

### `compatibility`

```

// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
```

[↑ Back to docs](ranges_h_docs.md)

### `conditional_t`

```
using maybe_const_range =
    conditional_t<has_const_begin_end<R>::value, const R, R>;

```

[↑ Back to docs](ranges_h_docs.md)

### `conjunction`

```

template <typename...> struct conjunction : std::true_type {};
template <typename P> struct conjunction<P> : P {};
```

[↑ Back to docs](ranges_h_docs.md)

### `const`

```
 public:
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
```

[↑ Back to docs](ranges_h_docs.md)

### `const_check`

```
  FMT_CONSTEXPR formatter() {
    if (detail::const_check(range_format_kind<R, Char>::value !=
                            range_format::set))
```

[↑ Back to docs](ranges_h_docs.md)

### `const_iterator`

```
  const Container& c;
  auto begin() const -> typename Container::const_iterator { return c.begin(); }
  auto end() const -> typename Container::const...
```

[↑ Back to docs](ranges_h_docs.md)

### `constexpr`

```
 public:
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
```

[↑ Back to docs](ranges_h_docs.md)

### `container`

```
namespace detail {
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
```

[↑ Back to docs](ranges_h_docs.md)

### `container_type`

```
template <typename T> class is_container_adaptor_like {
  template <typename U> static auto check(U* p) -> typename U::container_type;
  template <typ...
```

[↑ Back to docs](ranges_h_docs.md)

### `contributors`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)

### `copy`

```
  void operator()(const formatter<T, char_type>& f, const T& v) {
    if (i > 0) ctx.advance_to(detail::copy<char_type>(separator, ctx.out()));
    ct...
```

[↑ Back to docs](ranges_h_docs.md)

### `correctly`

```
#if FMT_MSC_VERSION && FMT_MSC_VERSION < 1920
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_re...
```

[↑ Back to docs](ranges_h_docs.md)

### `ctx`

```
  template <typename Formatter> FMT_CONSTEXPR void operator()(Formatter& f) {
    f.parse(ctx);
    detail::maybe_set_debug_format(f, true);
```

[↑ Back to docs](ranges_h_docs.md)


## D

### `Define`

```

// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wi...
```

[↑ Back to docs](ranges_h_docs.md)

### `data`

```
    return detail::write<Char>(
        out, basic_string_view<Char>(buf.data(), buf.size()), specs);
  }
```

[↑ Back to docs](ranges_h_docs.md)

### `debug`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `debug_`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `debug_string`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `decltype`

```
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `declval`

```
template <typename T>
struct has_member_fn_begin_end_t<T, void_t<decltype(*std::declval<T>().begin()),
                                           decl...
```

[↑ Back to docs](ranges_h_docs.md)

### `default`

```
// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wit...
```

[↑ Back to docs](ranges_h_docs.md)

### `define`

```
#ifndef FMT_RANGES_H_
#define FMT_RANGES_H_

```

[↑ Back to docs](ranges_h_docs.md)

### `defined`

```
// Check for integer_sequence
#if defined(__cpp_lib_integer_sequence) || FMT_MSC_VERSION >= 1900
template <typename T, T... N>
```

[↑ Back to docs](ranges_h_docs.md)

### `derived`

```
      static auto get(const T& v) -> all {
        return {v.*(&getter::c)};  // Access c through the derived class.
      }
```

[↑ Back to docs](ranges_h_docs.md)

### `detail`

```

namespace detail {

```

[↑ Back to docs](ranges_h_docs.md)

### `disabled`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `distinct`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)

### `do_format`

```
              FormatContext& ctx) const -> typename FormatContext::iterator {
    return do_format(value, ctx, std::tuple_size<Tuple>());
  }
```

[↑ Back to docs](ranges_h_docs.md)

### `do_parse`

```
  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) -> const Char* {
    return do_parse(ctx, std::tuple_size<Tuple>());
  }
```

[↑ Back to docs](ranges_h_docs.md)

### `doesn`

```
#if FMT_MSC_VERSION && FMT_MSC_VERSION < 1920
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_re...
```

[↑ Back to docs](ranges_h_docs.md)

### `don`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `dynamic`

```
// support in tuple_join. It is disabled by default because of issues with
// the dynamic width and precision.
#ifndef FMT_TUPLE_JOIN_SPECIFIERS
```

[↑ Back to docs](ranges_h_docs.md)


## E

### `Element`

```

template <typename Char, typename Element>
using range_formatter_type = formatter<remove_cvref_t<Element>, Char>;
```

[↑ Back to docs](ranges_h_docs.md)

### `Enable`

```

template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};
```

[↑ Back to docs](ranges_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](ranges_h_docs.md)

### `element_type`

```
  using map_type = detail::maybe_const_range<R>;
  using element_type = detail::uncvref_type<map_type>;

```

[↑ Back to docs](ranges_h_docs.md)

### `elements`

```
      if (end != end1)
        report_error("incompatible format specs for tuple elements");
    }
```

[↑ Back to docs](ranges_h_docs.md)

### `else`

```
template <size_t N> using make_index_sequence = std::make_index_sequence<N>;
#else
template <typename T, T... N> struct integer_sequence {
```

[↑ Back to docs](ranges_h_docs.md)

### `enable`

```
auto range_begin(T&& rng)
    -> enable_if_t<!has_member_fn_begin_end_t<T&&>::value,
                   decltype(begin(static_cast<T&&>(rng)))> {
```

[↑ Back to docs](ranges_h_docs.md)

### `enable_if_t`

```
auto range_begin(T&& rng)
    -> enable_if_t<!has_member_fn_begin_end_t<T&&>::value,
                   decltype(begin(static_cast<T&&>(rng)))> {
```

[↑ Back to docs](ranges_h_docs.md)

### `end`

```
#  include <utility>
#endif

```

[↑ Back to docs](ranges_h_docs.md)

### `end1`

```
    if (N > 1) {
      auto end1 = do_parse(ctx, std::integral_constant<size_t, N - 1>());
      if (end != end1)
```

[↑ Back to docs](ranges_h_docs.md)

### `endif`

```
#  include <utility>
#endif

```

[↑ Back to docs](ranges_h_docs.md)

### `enum`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `experimental`

```

// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wi...
```

[↑ Back to docs](ranges_h_docs.md)

### `extra`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)


## F

### `FMT_BEGIN_EXPORT`

```

FMT_BEGIN_EXPORT

```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE

```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_CONSTEXPR`

```

  static FMT_CONSTEXPR auto size() -> size_t { return sizeof...(N); }
};
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_ENABLE_IF`

```
  template <typename Output, typename It, typename Sentinel, typename U = T,
            FMT_ENABLE_IF(std::is_same<U, Char>::value)>
  auto write_deb...
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_EXPORT`

```

FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_FALLTHROUGH`

```
      if (it == end || *it != 's') report_error("invalid format specifier");
      FMT_FALLTHROUGH;
    case 's':
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <initializer_list>
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_MSC_VERSION`

```
// Check for integer_sequence
#if defined(__cpp_lib_integer_sequence) || FMT_MSC_VERSION >= 1900
template <typename T, T... N>
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_RANGES_H_`

```

#ifndef FMT_RANGES_H_
#define FMT_RANGES_H_
```

[↑ Back to docs](ranges_h_docs.md)

### `FMT_TUPLE_JOIN_SPECIFIERS`

```

// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wi...
```

[↑ Back to docs](ranges_h_docs.md)

### `For`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `FormatContext`

```
};
template <typename FormatContext> struct format_tuple_element {
  using char_type = typename FormatContext::char_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `Formatter`

```

template <typename Formatter>
FMT_CONSTEXPR auto maybe_set_debug_format(Formatter& f, bool set)
```

[↑ Back to docs](ranges_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `false`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `false_type`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `fmt`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)

### `for`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `for_each`

```
template <typename Tuple, typename F, size_t... Is>
FMT_CONSTEXPR void for_each(index_sequence<Is...>, Tuple&& t, F&& f) {
  using std::get;
```

[↑ Back to docs](ranges_h_docs.md)

### `for_each2`

```
template <typename Tuple1, typename Tuple2, typename F, size_t... Is>
void for_each2(index_sequence<Is...>, Tuple1&& t1, Tuple2&& t2, F&& f) {
  using...
```

[↑ Back to docs](ranges_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `format_specs`

```
    for (; it != end; ++it) buf.push_back(*it);
    auto specs = format_specs();
    specs.set_type(presentation_type::debug);
```

[↑ Back to docs](ranges_h_docs.md)

### `format_tuple_element`

```
};
template <typename FormatContext> struct format_tuple_element {
  using char_type = typename FormatContext::char_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `formats`

```

/// Returns a view that formats the iterator range `[begin, end)` with elements
/// separated by `sep`.
```

[↑ Back to docs](ranges_h_docs.md)

### `formatter`

```
template <typename Char, typename... T>
using result_t = std::tuple<formatter<remove_cvref_t<T>, Char>...>;

```

[↑ Back to docs](ranges_h_docs.md)

### `formatters_`

```
  decltype(detail::tuple::get_formatters<Tuple, Char>(
      detail::tuple_index_sequence<Tuple>())) formatters_;

```

[↑ Back to docs](ranges_h_docs.md)

### `forward`

```
  for_each(tuple_index_sequence<remove_cvref_t<Tuple>>(),
           std::forward<Tuple>(t), std::forward<F>(f));
}
```

[↑ Back to docs](ranges_h_docs.md)

### `found`

```
// ADL overloads. Only participate in overload resolution if member functions
// are not found.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `free`

```
  using std::get;
  // Using a free function get<Is>(Tuple) now.
  const int unused[] = {0, ((void)f(get<Is>(t)), 0)...};
```

[↑ Back to docs](ranges_h_docs.md)

### `function`

```

// Member function overloads.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `functions`

```

// ADL overloads. Only participate in overload resolution if member functions
// are not found.
```

[↑ Back to docs](ranges_h_docs.md)


## G

### `generic`

```

// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
```

[↑ Back to docs](ranges_h_docs.md)

### `get`

```
FMT_CONSTEXPR void for_each(index_sequence<Is...>, Tuple&& t, F&& f) {
  using std::get;
  // Using a free function get<Is>(Tuple) now.
```

[↑ Back to docs](ranges_h_docs.md)

### `get_formatters`

```
template <typename Tuple, typename Char, std::size_t... Is>
auto get_formatters(index_sequence<Is...>)
    -> result_t<Char, decltype(get<Is>(std::dec...
```

[↑ Back to docs](ranges_h_docs.md)

### `getter`

```
  auto format(const T& value, FormatContext& ctx) const -> decltype(ctx.out()) {
    struct getter : T {
      static auto get(const T& v) -> all {
```

[↑ Back to docs](ranges_h_docs.md)


## H

### `has`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `has_const_begin_end`

```
template <typename T, typename Enable = void>
struct has_const_begin_end : std::false_type {};
template <typename T, typename Enable = void>
```

[↑ Back to docs](ranges_h_docs.md)

### `has_member_fn_begin_end_t`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `has_mutable_begin_end`

```
template <typename T, typename Enable = void>
struct has_mutable_begin_end : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `has_to_string_view`

```
  static constexpr const bool value =
      detail::is_range_<T>::value && !detail::has_to_string_view<T>::value;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `here`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)


## I

### `ifdef`

```
  using value_type =
#ifdef __cpp_lib_ranges
      std::iter_value_t<It>;
```

[↑ Back to docs](ranges_h_docs.md)

### `ifndef`

```

#ifndef FMT_RANGES_H_
#define FMT_RANGES_H_
```

[↑ Back to docs](ranges_h_docs.md)

### `ignore_unused`

```
  const int unused[] = {0, ((void)f(get<Is>(t)), 0)...};
  ignore_unused(unused);
}
```

[↑ Back to docs](ranges_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <initializer_list>
#  include <iterator>
```

[↑ Back to docs](ranges_h_docs.md)

### `incompatible`

```
      if (end != end1)
        report_error("incompatible format specs for tuple elements");
    }
```

[↑ Back to docs](ranges_h_docs.md)

### `index_sequence`

```
using integer_sequence = std::integer_sequence<T, N...>;
template <size_t... N> using index_sequence = std::index_sequence<N...>;
template <size_t N> ...
```

[↑ Back to docs](ranges_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `initializer_list`

```
#ifndef FMT_MODULE
#  include <initializer_list>
#  include <iterator>
```

[↑ Back to docs](ranges_h_docs.md)

### `int`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `integer_sequence`

```

// Check for integer_sequence
#if defined(__cpp_lib_integer_sequence) || FMT_MSC_VERSION >= 1900
```

[↑ Back to docs](ranges_h_docs.md)

### `integral_constant`

```
struct is_range_<T, void>
    : std::integral_constant<bool, (has_const_begin_end<T>::value ||
                                    has_mutable_begin_e...
```

[↑ Back to docs](ranges_h_docs.md)

### `interface`

```
namespace detail {
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
```

[↑ Back to docs](ranges_h_docs.md)

### `invalid`

```
    }
    if (it != end && *it != '}') report_error("invalid format specifier");
    ctx.advance_to(it);
```

[↑ Back to docs](ranges_h_docs.md)

### `is_constructible`

```
  using string_type =
      conditional_t<std::is_constructible<
                        detail::std_string_view<Char>,
```

[↑ Back to docs](ranges_h_docs.md)

### `is_container_adaptor_like`

```
// std::queue, std::priority_queue).
template <typename T> class is_container_adaptor_like {
  template <typename U> static auto check(U* p) -> typena...
```

[↑ Back to docs](ranges_h_docs.md)

### `is_copy_constructible`

```

  using view = conditional_t<std::is_copy_constructible<It>::value,
                             const join_view<It, Sentinel, Char>,
```

[↑ Back to docs](ranges_h_docs.md)

### `is_debug`

```
      detail::string_literal<Char, ']'>{};
  bool is_debug = false;

```

[↑ Back to docs](ranges_h_docs.md)

### `is_formattable`

```
      integer_sequence<bool,
                       (is_formattable<typename std::tuple_element<Is, T>::type,
                                       C...
```

[↑ Back to docs](ranges_h_docs.md)

### `is_formattable_delayed`

```
template <typename R, typename Char>
struct is_formattable_delayed
    : is_formattable<uncvref_type<maybe_const_range<R>>, Char> {};
```

[↑ Back to docs](ranges_h_docs.md)

### `is_map`

```

template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `is_range`

```

template <typename T, typename _ = void> struct is_range_ : std::false_type {};
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `is_range_`

```

template <typename T, typename _ = void> struct is_range_ : std::false_type {};
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `is_same`

```
    : std::integral_constant<range_format,
                             std::is_same<uncvref_type<T>, T>::value
                                 ? ran...
```

[↑ Back to docs](ranges_h_docs.md)

### `is_set`

```

template <typename T> class is_set {
  template <typename U> static auto check(U*) -> typename U::key_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `is_tuple_formattable`

```
template <typename T, typename C, bool = is_tuple_like_<T>::value>
class is_tuple_formattable_ {
 public:
```

[↑ Back to docs](ranges_h_docs.md)

### `is_tuple_formattable_`

```
template <typename T, typename C, bool = is_tuple_like_<T>::value>
class is_tuple_formattable_ {
 public:
```

[↑ Back to docs](ranges_h_docs.md)

### `is_tuple_like`

```
// tuple_size and tuple_element check.
template <typename T> class is_tuple_like_ {
  template <typename U, typename V = typename std::remove_cv<U>::t...
```

[↑ Back to docs](ranges_h_docs.md)

### `is_tuple_like_`

```
// tuple_size and tuple_element check.
template <typename T> class is_tuple_like_ {
  template <typename U, typename V = typename std::remove_cv<U>::t...
```

[↑ Back to docs](ranges_h_docs.md)

### `is_void`

```
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `issues`

```
// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wit...
```

[↑ Back to docs](ranges_h_docs.md)

### `item`

```
      ctx.advance_to(out);
      auto&& item = *it;  // Need an lvalue
      out = underlying_.format(item, ctx);
```

[↑ Back to docs](ranges_h_docs.md)

### `iter`

```
#  include <initializer_list>
#  include <iterator>
#  include <string>
```

[↑ Back to docs](ranges_h_docs.md)

### `iter_value_t`

```
#ifdef __cpp_lib_ranges
      std::iter_value_t<It>;
#else
```

[↑ Back to docs](ranges_h_docs.md)

### `iterator`

```
#  include <initializer_list>
#  include <iterator>
#  include <string>
```

[↑ Back to docs](ranges_h_docs.md)

### `iterator_traits`

```
#else
      typename std::iterator_traits<It>::value_type;
#endif
```

[↑ Back to docs](ranges_h_docs.md)


## J

### `join`

```
template <typename It, typename Sentinel, typename Char = char>
struct join_view : detail::view {
  It begin;
```

[↑ Back to docs](ranges_h_docs.md)

### `join_view`

```
template <typename It, typename Sentinel, typename Char = char>
struct join_view : detail::view {
  It begin;
```

[↑ Back to docs](ranges_h_docs.md)


## K

### `key_type`

```
template <typename T> class is_set {
  template <typename U> static auto check(U*) -> typename U::key_type;
  template <typename> static void check(.....
```

[↑ Back to docs](ranges_h_docs.md)


## L

### `lambdas`

```

// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
```

[↑ Back to docs](ranges_h_docs.md)

### `library`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `like`

```
// tuple_size and tuple_element check.
template <typename T> class is_tuple_like_ {
  template <typename U, typename V = typename std::remove_cv<U>::t...
```

[↑ Back to docs](ranges_h_docs.md)

### `list`

```
#ifndef FMT_MODULE
#  include <initializer_list>
#  include <iterator>
```

[↑ Back to docs](ranges_h_docs.md)

### `lvalue`

```
      ctx.advance_to(out);
      auto&& item = *it;  // Need an lvalue
      out = underlying_.format(item, ctx);
```

[↑ Back to docs](ranges_h_docs.md)


## M

### `MSVC`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `Member`

```

// Member function overloads.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `make_index_sequence`

```
template <size_t... N> using index_sequence = std::index_sequence<N...>;
template <size_t N> using make_index_sequence = std::make_index_sequence<N>;
...
```

[↑ Back to docs](ranges_h_docs.md)

### `make_integer_sequence`

```
template <typename T, size_t N, T... Ns>
struct make_integer_sequence : make_integer_sequence<T, N - 1, N - 1, Ns...> {};
template <typename T, T... N...
```

[↑ Back to docs](ranges_h_docs.md)

### `map`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `map_type`

```
 private:
  using map_type = detail::maybe_const_range<R>;
  using element_type = detail::uncvref_type<map_type>;
```

[↑ Back to docs](ranges_h_docs.md)

### `mapped_type`

```
template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
  template <typename> static void check...
```

[↑ Back to docs](ranges_h_docs.md)

### `maybe_const_range`

```
template <typename R>
using maybe_const_range =
    conditional_t<has_const_begin_end<R>::value, const R, R>;
```

[↑ Back to docs](ranges_h_docs.md)

### `maybe_set_debug_format`

```
template <typename Formatter>
FMT_CONSTEXPR auto maybe_set_debug_format(Formatter& f, bool set)
    -> decltype(f.set_debug_format(set)) {
```

[↑ Back to docs](ranges_h_docs.md)

### `member`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `move`

```
    T, void_t<decltype(*detail::range_begin(
                  std::declval<const remove_cvref_t<T>&>())),
              decltype(detail::range_end(
```

[↑ Back to docs](ranges_h_docs.md)


## N

### `Need`

```
      ctx.advance_to(out);
      auto&& item = *it;  // Need an lvalue
      out = underlying_.format(item, ctx);
```

[↑ Back to docs](ranges_h_docs.md)

### `namespace`

```

namespace detail {

```

[↑ Back to docs](ranges_h_docs.md)

### `need`

```

// We don't use the Range's value_type for anything, but we do need the Range's
// reference type, with cv-ref stripped.
```

[↑ Back to docs](ranges_h_docs.md)

### `no_delimiters_`

```
      detail::tuple_index_sequence<element_type>())) formatters_;
  bool no_delimiters_ = false;

```

[↑ Back to docs](ranges_h_docs.md)

### `nonlocking`

```
 public:
  using nonlocking = void;

```

[↑ Back to docs](ranges_h_docs.md)

### `not`

```
// ADL overloads. Only participate in overload resolution if member functions
// are not found.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)

### `now`

```
  using std::get;
  // Using a free function get<Is>(Tuple) now.
  const int unused[] = {0, ((void)f(get<Is>(t)), 0)...};
```

[↑ Back to docs](ranges_h_docs.md)

### `nullptr`

```
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
};
```

[↑ Back to docs](ranges_h_docs.md)


## O

### `Older`

```
#if FMT_MSC_VERSION && FMT_MSC_VERSION < 1920
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_re...
```

[↑ Back to docs](ranges_h_docs.md)

### `Only`

```

// ADL overloads. Only participate in overload resolution if member functions
// are not found.
```

[↑ Back to docs](ranges_h_docs.md)

### `Output`

```

  template <typename Output, typename It, typename Sentinel, typename U = T,
            FMT_ENABLE_IF(std::is_same<U, Char>::value)>
```

[↑ Back to docs](ranges_h_docs.md)

### `object`

```
/**
 * Returns an object that formats `std::tuple` with elements separated by `sep`.
 *
```

[↑ Back to docs](ranges_h_docs.md)

### `older`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `open`

```
  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
  basic_string_view<Char> opening_bracket_ =
      detail::string_lit...
```

[↑ Back to docs](ranges_h_docs.md)

### `opening_bracket_`

```
  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
  basic_string_view<Char> opening_bracket_ =
      detail::string_lit...
```

[↑ Back to docs](ranges_h_docs.md)

### `operator`

```
template <typename Char> struct parse_empty_specs {
  template <typename Formatter> FMT_CONSTEXPR void operator()(Formatter& f) {
    f.parse(ctx);
```

[↑ Back to docs](ranges_h_docs.md)

### `out`

```
  void operator()(const formatter<T, char_type>& f, const T& v) {
    if (i > 0) ctx.advance_to(detail::copy<char_type>(separator, ctx.out()));
    ct...
```

[↑ Back to docs](ranges_h_docs.md)

### `overload`

```

// C array overload
template <typename T, std::size_t N>
```

[↑ Back to docs](ranges_h_docs.md)

### `overloads`

```

// Member function overloads.
template <typename T>
```

[↑ Back to docs](ranges_h_docs.md)


## P

### `parse`

```
// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
  template <typename Formatter> FMT...
```

[↑ Back to docs](ranges_h_docs.md)

### `parse_context`

```
  }
  parse_context<Char>& ctx;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `parse_empty_specs`

```
// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
  template <typename Formatter> FMT...
```

[↑ Back to docs](ranges_h_docs.md)

### `participate`

```

// ADL overloads. Only participate in overload resolution if member functions
// are not found.
```

[↑ Back to docs](ranges_h_docs.md)

### `passed`

```
 *
 * `fmt::join` applies passed format specifiers to the range elements:
 *
```

[↑ Back to docs](ranges_h_docs.md)

### `precision`

```
// support in tuple_join. It is disabled by default because of issues with
// the dynamic width and precision.
#ifndef FMT_TUPLE_JOIN_SPECIFIERS
```

[↑ Back to docs](ranges_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)

### `presentation_type`

```
    auto specs = format_specs();
    specs.set_type(presentation_type::debug);
    return detail::write<Char>(
```

[↑ Back to docs](ranges_h_docs.md)

### `print`

```
 *     auto v = std::vector<int>{1, 2, 3};
 *     fmt::print("{}", fmt::join(v, ", "));
 *     // Output: 1, 2, 3
```

[↑ Back to docs](ranges_h_docs.md)

### `priority_queue`

```
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
template <typename T> class is_containe...
```

[↑ Back to docs](ranges_h_docs.md)

### `private`

```
                             fmt::is_tuple_formattable<Tuple, Char>::value>> {
 private:
  decltype(detail::tuple::get_formatters<Tuple, Char>(
```

[↑ Back to docs](ranges_h_docs.md)

### `properly`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)

### `public`

```

 public:
  static constexpr const bool value =
```

[↑ Back to docs](ranges_h_docs.md)

### `push_back`

```
    auto buf = basic_memory_buffer<Char>();
    for (; it != end; ++it) buf.push_back(*it);
    auto specs = format_specs();
```

[↑ Back to docs](ranges_h_docs.md)


## Q

### `queue`

```
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
template <typename T> class is_containe...
```

[↑ Back to docs](ranges_h_docs.md)


## R

### `R`

```

#ifndef FMT_RANGES_H_
#define FMT_RANGES_H_
```

[↑ Back to docs](ranges_h_docs.md)

### `Range`

```
#else
template <typename Range>
using range_reference_type =
```

[↑ Back to docs](ranges_h_docs.md)

### `Returns`

```

/// Returns a view that formats the iterator range `[begin, end)` with elements
/// separated by `sep`.
```

[↑ Back to docs](ranges_h_docs.md)

### `range`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `range_begin`

```
template <typename T, std::size_t N>
auto range_begin(const T (&arr)[N]) -> const T* {
  return arr;
```

[↑ Back to docs](ranges_h_docs.md)

### `range_end`

```
template <typename T, std::size_t N>
auto range_end(const T (&arr)[N]) -> const T* {
  return arr + N;
```

[↑ Back to docs](ranges_h_docs.md)

### `range_format`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `range_format_constant`

```
template <range_format K>
using range_format_constant = std::integral_constant<range_format, K>;

```

[↑ Back to docs](ranges_h_docs.md)

### `range_format_kind`

```
template <typename T>
struct range_format_kind_
    : std::integral_constant<range_format,
```

[↑ Back to docs](ranges_h_docs.md)

### `range_format_kind_`

```
template <typename T>
struct range_format_kind_
    : std::integral_constant<range_format,
```

[↑ Back to docs](ranges_h_docs.md)

### `range_formatter`

```
template <typename Char, typename Element>
using range_formatter_type = formatter<remove_cvref_t<Element>, Char>;

```

[↑ Back to docs](ranges_h_docs.md)

### `range_formatter_`

```
template <typename Char, typename Element>
using range_formatter_type = formatter<remove_cvref_t<Element>, Char>;

```

[↑ Back to docs](ranges_h_docs.md)

### `range_formatter_type`

```
template <typename Char, typename Element>
using range_formatter_type = formatter<remove_cvref_t<Element>, Char>;

```

[↑ Back to docs](ranges_h_docs.md)

### `range_reference_type`

```
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_reference_type_impl {
  using type = decltype(*d...
```

[↑ Back to docs](ranges_h_docs.md)

### `range_reference_type_impl`

```
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_reference_type_impl {
  using type = decltype(*d...
```

[↑ Back to docs](ranges_h_docs.md)

### `range_type`

```
 private:
  using range_type = detail::maybe_const_range<R>;
  range_formatter<detail::uncvref_type<range_type>, Char> range_formatter_;
```

[↑ Back to docs](ranges_h_docs.md)

### `ref`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `reference`

```
#if FMT_MSC_VERSION && FMT_MSC_VERSION < 1920
// Older MSVC doesn't get the reference type correctly for arrays.
template <typename R> struct range_re...
```

[↑ Back to docs](ranges_h_docs.md)

### `remove_cv`

```
    T, void_t<decltype(*detail::range_begin(
                  std::declval<const remove_cvref_t<T>&>())),
              decltype(detail::range_end(
```

[↑ Back to docs](ranges_h_docs.md)

### `remove_cvref_t`

```
    T, void_t<decltype(*detail::range_begin(
                  std::declval<const remove_cvref_t<T>&>())),
              decltype(detail::range_end(
```

[↑ Back to docs](ranges_h_docs.md)

### `report_error`

```
    }
    if (it != end && *it != '}') report_error("invalid format specifier");
    ctx.advance_to(it);
```

[↑ Back to docs](ranges_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
//
```

[↑ Back to docs](ranges_h_docs.md)

### `resolution`

```

// ADL overloads. Only participate in overload resolution if member functions
// are not found.
```

[↑ Back to docs](ranges_h_docs.md)

### `result_t`

```
template <typename Char, typename... T>
using result_t = std::tuple<formatter<remove_cvref_t<T>, Char>...>;

```

[↑ Back to docs](ranges_h_docs.md)

### `return`

```
auto range_begin(const T (&arr)[N]) -> const T* {
  return arr;
}
```

[↑ Back to docs](ranges_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
//
```

[↑ Back to docs](ranges_h_docs.md)

### `rng`

```
template <typename T>
auto range_begin(T&& rng) -> decltype(static_cast<T&&>(rng).begin()) {
  return static_cast<T&&>(rng).begin();
```

[↑ Back to docs](ranges_h_docs.md)


## S

### `SFINAE`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)

### `Sentinel`

```

  template <typename Output, typename It, typename Sentinel, typename U = T,
            FMT_ENABLE_IF(std::is_same<U, Char>::value)>
```

[↑ Back to docs](ranges_h_docs.md)

### `sep`

```
  void operator()(const formatter<T, char_type>& f, const T& v) {
    if (i > 0) ctx.advance_to(detail::copy<char_type>(separator, ctx.out()));
    ct...
```

[↑ Back to docs](ranges_h_docs.md)

### `separated`

```
/// Returns a view that formats the iterator range `[begin, end)` with elements
/// separated by `sep`.
template <typename It, typename Sentinel>
```

[↑ Back to docs](ranges_h_docs.md)

### `separator`

```
  void operator()(const formatter<T, char_type>& f, const T& v) {
    if (i > 0) ctx.advance_to(detail::copy<char_type>(separator, ctx.out()));
    ct...
```

[↑ Back to docs](ranges_h_docs.md)

### `separator_`

```

  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
  basic_string_view<Char> opening_bracket_ =
```

[↑ Back to docs](ranges_h_docs.md)

### `sequence`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `set`

```
FMT_EXPORT
enum class range_format { disabled, map, set, sequence, string, debug_string };

```

[↑ Back to docs](ranges_h_docs.md)

### `set_brackets`

```

  FMT_CONSTEXPR void set_brackets(basic_string_view<Char> open,
                                  basic_string_view<Char> close) {
```

[↑ Back to docs](ranges_h_docs.md)

### `set_debug_format`

```
template <typename Formatter>
FMT_CONSTEXPR auto maybe_set_debug_format(Formatter& f, bool set)
    -> decltype(f.set_debug_format(set)) {
```

[↑ Back to docs](ranges_h_docs.md)

### `set_separator`

```

  FMT_CONSTEXPR void set_separator(basic_string_view<Char> sep) {
    separator_ = sep;
```

[↑ Back to docs](ranges_h_docs.md)

### `set_type`

```
    auto specs = format_specs();
    specs.set_type(presentation_type::debug);
    return detail::write<Char>(
```

[↑ Back to docs](ranges_h_docs.md)

### `size`

```
// C array overload
template <typename T, std::size_t N>
auto range_begin(const T (&arr)[N]) -> const T* {
```

[↑ Back to docs](ranges_h_docs.md)

### `size_t`

```
// C array overload
template <typename T, std::size_t N>
auto range_begin(const T (&arr)[N]) -> const T* {
```

[↑ Back to docs](ranges_h_docs.md)

### `sizeof`

```

  static FMT_CONSTEXPR auto size() -> size_t { return sizeof...(N); }
};
```

[↑ Back to docs](ranges_h_docs.md)

### `specifier`

```
    }
    if (it != end && *it != '}') report_error("invalid format specifier");
    ctx.advance_to(it);
```

[↑ Back to docs](ranges_h_docs.md)

### `specifiers`

```

// Define FMT_TUPLE_JOIN_SPECIFIERS to enable experimental format specifiers
// support in tuple_join. It is disabled by default because of issues wi...
```

[↑ Back to docs](ranges_h_docs.md)

### `specs`

```
// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
  template <typename Formatter> FMT...
```

[↑ Back to docs](ranges_h_docs.md)

### `stack`

```
namespace detail {
// Check if T has an interface like a container adaptor (e.g. std::stack,
// std::queue, std::priority_queue).
```

[↑ Back to docs](ranges_h_docs.md)

### `static`

```
template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
  template <typename> static void check...
```

[↑ Back to docs](ranges_h_docs.md)

### `static_cast`

```
template <typename T>
auto range_begin(T&& rng) -> decltype(static_cast<T&&>(rng).begin()) {
  return static_cast<T&&>(rng).begin();
```

[↑ Back to docs](ranges_h_docs.md)

### `std`

```
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `std_string_view`

```
      conditional_t<std::is_constructible<
                        detail::std_string_view<Char>,
                        decltype(detail::range_begin...
```

[↑ Back to docs](ranges_h_docs.md)

### `string`

```
#  include <iterator>
#  include <string>
#  include <tuple>
```

[↑ Back to docs](ranges_h_docs.md)

### `string_literal`

```

  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
  basic_string_view<Char> opening_bracket_ =
```

[↑ Back to docs](ranges_h_docs.md)

### `string_type`

```
  using range_type = detail::maybe_const_range<R>;
  using string_type =
      conditional_t<std::is_constructible<
```

[↑ Back to docs](ranges_h_docs.md)

### `string_view`

```
  FormatContext& ctx;
  basic_string_view<char_type> separator;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `stripped`

```
// We don't use the Range's value_type for anything, but we do need the Range's
// reference type, with cv-ref stripped.
template <typename Range>
```

[↑ Back to docs](ranges_h_docs.md)

### `struct`

```
template <typename T, typename Enable = void>
struct has_member_fn_begin_end_t : std::false_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `support`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `switch`

```

    switch (detail::to_ascii(*it)) {
    case 'n':
```

[↑ Back to docs](ranges_h_docs.md)


## T

### `T`

```

#ifndef FMT_RANGES_H_
#define FMT_RANGES_H_
```

[↑ Back to docs](ranges_h_docs.md)

### `These`

```

// These are not generic lambdas for compatibility with C++11.
template <typename Char> struct parse_empty_specs {
```

[↑ Back to docs](ranges_h_docs.md)

### `Tuple`

```

template <typename Tuple, typename F, size_t... Is>
FMT_CONSTEXPR void for_each(index_sequence<Is...>, Tuple&& t, F&& f) {
```

[↑ Back to docs](ranges_h_docs.md)

### `Tuple1`

```

template <typename Tuple1, typename Tuple2, typename F, size_t... Is>
void for_each2(index_sequence<Is...>, Tuple1&& t1, Tuple2&& t2, F&& f) {
```

[↑ Back to docs](ranges_h_docs.md)

### `Tuple2`

```

template <typename Tuple1, typename Tuple2, typename F, size_t... Is>
void for_each2(index_sequence<Is...>, Tuple1&& t1, Tuple2&& t2, F&& f) {
```

[↑ Back to docs](ranges_h_docs.md)

### `template`

```

template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `that`

```

/// Returns a view that formats the iterator range `[begin, end)` with elements
/// separated by `sep`.
```

[↑ Back to docs](ranges_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ranges_h_docs.md)

### `there`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)

### `through`

```
      static auto get(const T& v) -> all {
        return {v.*(&getter::c)};  // Access c through the derived class.
      }
```

[↑ Back to docs](ranges_h_docs.md)

### `to_ascii`

```
    auto end = ctx.end();
    if (it != end && detail::to_ascii(*it) == 'n') {
      ++it;
```

[↑ Back to docs](ranges_h_docs.md)

### `true`

```
                                           decltype(std::declval<T>().end())>>
    : std::true_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `true_type`

```
                                           decltype(std::declval<T>().end())>>
    : std::true_type {};

```

[↑ Back to docs](ranges_h_docs.md)

### `tuple`

```
// Formatting library for C++ - range and tuple support
//
```

[↑ Back to docs](ranges_h_docs.md)

### `tuple_element`

```

// tuple_size and tuple_element check.
template <typename T> class is_tuple_like_ {
```

[↑ Back to docs](ranges_h_docs.md)

### `tuple_index_sequence`

```
template <typename T>
using tuple_index_sequence = make_index_sequence<std::tuple_size<T>::value>;

```

[↑ Back to docs](ranges_h_docs.md)

### `tuple_join`

```

template <typename Char, typename Tuple> struct tuple_join_view : detail::view {
  const Tuple& tuple;
```

[↑ Back to docs](ranges_h_docs.md)

### `tuple_join_view`

```

template <typename Char, typename Tuple> struct tuple_join_view : detail::view {
  const Tuple& tuple;
```

[↑ Back to docs](ranges_h_docs.md)

### `tuple_size`

```

// tuple_size and tuple_element check.
template <typename T> class is_tuple_like_ {
```

[↑ Back to docs](ranges_h_docs.md)

### `type`

```
#  include <tuple>
#  include <type_traits>
#  include <utility>
```

[↑ Back to docs](ranges_h_docs.md)

### `type_traits`

```
#  include <tuple>
#  include <type_traits>
#  include <utility>
```

[↑ Back to docs](ranges_h_docs.md)

### `typename`

```

template <typename T> class is_map {
  template <typename U> static auto check(U*) -> typename U::mapped_type;
```

[↑ Back to docs](ranges_h_docs.md)

### `types`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)


## U

### `Using`

```
  using std::get;
  // Using a free function get<Is>(Tuple) now.
  const int unused[] = {0, ((void)f(get<Is>(t)), 0)...};
```

[↑ Back to docs](ranges_h_docs.md)

### `uncvref_type`

```
template <typename Range>
using uncvref_type = remove_cvref_t<range_reference_type<Range>>;

```

[↑ Back to docs](ranges_h_docs.md)

### `underlying`

```
 private:
  detail::range_formatter_type<Char, T> underlying_;
  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
```

[↑ Back to docs](ranges_h_docs.md)

### `underlying_`

```
 private:
  detail::range_formatter_type<Char, T> underlying_;
  basic_string_view<Char> separator_ = detail::string_literal<Char, ',', ' '>{};
```

[↑ Back to docs](ranges_h_docs.md)

### `unless`

```
              // the extra int here is because older versions of MSVC don't
              // SFINAE properly unless there are distinct types
         ...
```

[↑ Back to docs](ranges_h_docs.md)

### `unused`

```
  // Using a free function get<Is>(Tuple) now.
  const int unused[] = {0, ((void)f(get<Is>(t)), 0)...};
  ignore_unused(unused);
```

[↑ Back to docs](ranges_h_docs.md)

### `use`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `using`

```
template <typename T, T... N>
using integer_sequence = std::integer_sequence<T, N...>;
template <size_t... N> using index_sequence = std::index_sequen...
```

[↑ Back to docs](ranges_h_docs.md)

### `utility`

```
#  include <type_traits>
#  include <utility>
#endif
```

[↑ Back to docs](ranges_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)

### `v140`

```
namespace tuple {
// Workaround a bug in MSVC 2019 (v140).
template <typename Char, typename... T>
```

[↑ Back to docs](ranges_h_docs.md)

### `value`

```
 public:
  static constexpr const bool value =
      !std::is_void<decltype(check<T>(nullptr))>::value;
```

[↑ Back to docs](ranges_h_docs.md)

### `value_formatter_`

```
#endif
  formatter<remove_cvref_t<value_type>, Char> value_formatter_;

```

[↑ Back to docs](ranges_h_docs.md)

### `value_type`

```
template <typename T, T... N> struct integer_sequence {
  using value_type = T;

```

[↑ Back to docs](ranges_h_docs.md)

### `vector`

```
 *
 *     auto v = std::vector<int>{1, 2, 3};
 *     fmt::print("{}", fmt::join(v, ", "));
```

[↑ Back to docs](ranges_h_docs.md)

### `versions`

```
              decltype(detail::range_end(std::declval<T&>())),
              // the extra int here is because older versions of MSVC don't
           ...
```

[↑ Back to docs](ranges_h_docs.md)

### `view`

```
  FormatContext& ctx;
  basic_string_view<char_type> separator;
};
```

[↑ Back to docs](ranges_h_docs.md)

### `void`

```
  template <typename U> static auto check(U*) -> typename U::mapped_type;
  template <typename> static void check(...);

```

[↑ Back to docs](ranges_h_docs.md)

### `void_t`

```
template <typename T>
struct has_member_fn_begin_end_t<T, void_t<decltype(*std::declval<T>().begin()),
                                           decl...
```

[↑ Back to docs](ranges_h_docs.md)


## W

### `Workaround`

```
namespace tuple {
// Workaround a bug in MSVC 2019 (v140).
template <typename Char, typename... T>
```

[↑ Back to docs](ranges_h_docs.md)

### `while`

```
    ++it;
    while (it != value.end) {
      out = detail::copy<Char>(value.sep.begin(), value.sep.end(), out);
```

[↑ Back to docs](ranges_h_docs.md)

### `width`

```
// support in tuple_join. It is disabled by default because of issues with
// the dynamic width and precision.
#ifndef FMT_TUPLE_JOIN_SPECIFIERS
```

[↑ Back to docs](ranges_h_docs.md)

### `with`

```
// We don't use the Range's value_type for anything, but we do need the Range's
// reference type, with cv-ref stripped.
template <typename Range>
```

[↑ Back to docs](ranges_h_docs.md)

### `write`

```
            FMT_ENABLE_IF(std::is_same<U, Char>::value)>
  auto write_debug_string(Output& out, It it, Sentinel end) const -> Output {
    auto buf = ...
```

[↑ Back to docs](ranges_h_docs.md)

### `write_debug_string`

```
            FMT_ENABLE_IF(std::is_same<U, Char>::value)>
  auto write_debug_string(Output& out, It it, Sentinel end) const -> Output {
    auto buf = ...
```

[↑ Back to docs](ranges_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich and {fmt} contributors
// All rights reserved.
```

[↑ Back to docs](ranges_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
