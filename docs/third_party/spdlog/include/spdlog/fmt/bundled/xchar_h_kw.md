# Keywords Index: xchar.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/xchar.h`
**Total Keywords:** 210

---


## A

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](xchar_h_docs.md)

### `Args`

```

template <typename Locale, typename S, typename OutputIt, typename... Args,
          typename Char = detail::format_string_char_t<S>,
```

[↑ Back to docs](xchar_h_docs.md)

### `and`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `arg_pack`

```

  using arg_pack = detail::arg_pack<T...>;

```

[↑ Back to docs](xchar_h_docs.md)

### `args`

```
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wformat_context>;
using wmemory_buffer = basic_memory_buffer...
```

[↑ Back to docs](xchar_h_docs.md)

### `auto`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)


## B

### `basic_appender`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)

### `basic_format_args`

```
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wformat_context>;
using wmemory_buffer = basic_memory_buffer...
```

[↑ Back to docs](xchar_h_docs.md)

### `basic_format_string`

```
template <typename Char, typename... T>
using basic_format_string = basic_fstring<Char, T...>;

```

[↑ Back to docs](xchar_h_docs.md)

### `basic_fstring`

```

template <typename Char, typename... T> struct basic_fstring {
 private:
```

[↑ Back to docs](xchar_h_docs.md)

### `basic_memory_buffer`

```
using wformat_args = basic_format_args<wformat_context>;
using wmemory_buffer = basic_memory_buffer<wchar_t>;

```

[↑ Back to docs](xchar_h_docs.md)

### `basic_string`

```

using wstring_view = basic_string_view<wchar_t>;
using wformat_parse_context = parse_context<wchar_t>;
```

[↑ Back to docs](xchar_h_docs.md)

### `basic_string_view`

```

using wstring_view = basic_string_view<wchar_t>;
using wformat_parse_context = parse_context<wchar_t>;
```

[↑ Back to docs](xchar_h_docs.md)

### `begin`

```
template <typename It, typename Sentinel>
auto join(It begin, Sentinel end, wstring_view sep)
    -> join_view<It, Sentinel, wchar_t> {
```

[↑ Back to docs](xchar_h_docs.md)

### `bool`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `bool_constant`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `buf`

```
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wforma...
```

[↑ Back to docs](xchar_h_docs.md)

### `buffer`

```
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wforma...
```

[↑ Back to docs](xchar_h_docs.md)

### `buffered_context`

```
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wforma...
```

[↑ Back to docs](xchar_h_docs.md)


## C

### `Char`

```

template <typename Char, typename... T> struct basic_fstring {
 private:
```

[↑ Back to docs](xchar_h_docs.md)

### `Converts`

```

/// Converts `value` to `std::wstring` using the default format for type `T`.
template <typename T> inline auto to_wstring(const T& value) -> std::ws...
```

[↑ Back to docs](xchar_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](xchar_h_docs.md)

### `cannot`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `char`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `char8_t`

```

#ifdef __cpp_char8_t
template <> struct is_char<char8_t> : bool_constant<detail::is_utf8_enabled> {};
```

[↑ Back to docs](xchar_h_docs.md)

### `char_t`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `char_type`

```
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
};
```

[↑ Back to docs](xchar_h_docs.md)

### `character`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `checker`

```

  using checker = detail::format_string_checker<
      Char, static_cast<int>(sizeof...(T)), num_static_named_args,
```

[↑ Back to docs](xchar_h_docs.md)

### `color`

```

#include "color.h"
#include "format.h"
```

[↑ Back to docs](xchar_h_docs.md)

### `compile_string`

```
struct format_string_char<
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
```

[↑ Back to docs](xchar_h_docs.md)

### `const`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `constexpr`

```

  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();
```

[↑ Back to docs](xchar_h_docs.md)

### `count`

```
  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();

```

[↑ Back to docs](xchar_h_docs.md)

### `count_named_args`

```
      Char, static_cast<int>(sizeof...(T)), num_static_named_args,
      num_static_named_args != detail::count_named_args<T...>()>;

```

[↑ Back to docs](xchar_h_docs.md)

### `count_static_named_args`

```
  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();

```

[↑ Back to docs](xchar_h_docs.md)

### `counting_buffer`

```
inline auto formatted_size(const S& fmt, T&&... args) -> size_t {
  auto buf = detail::counting_buffer<Char>();
  detail::vformat_to(buf, detail::to_s...
```

[↑ Back to docs](xchar_h_docs.md)

### `cwchar`

```
#ifndef FMT_MODULE
#  include <cwchar>
#  if FMT_USE_LOCALE
```

[↑ Back to docs](xchar_h_docs.md)


## D

### `data`

```
  detail::vformat_to(buf, fmt, args);
  return {buf.data(), buf.size()};
}
```

[↑ Back to docs](xchar_h_docs.md)

### `decltype`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `declval`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `default`

```

// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
```

[↑ Back to docs](xchar_h_docs.md)

### `define`

```
#ifndef FMT_XCHAR_H_
#define FMT_XCHAR_H_

```

[↑ Back to docs](xchar_h_docs.md)

### `detail`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](xchar_h_docs.md)


## E

### `empty`

```
  auto grouping = numpunct.grouping();
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep());
  return value.visit(loc_writer...
```

[↑ Back to docs](xchar_h_docs.md)

### `enable`

```
struct format_string_char<
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
```

[↑ Back to docs](xchar_h_docs.md)

### `enable_if`

```
struct format_string_char<
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
```

[↑ Back to docs](xchar_h_docs.md)

### `enable_if_t`

```
struct format_string_char<
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
```

[↑ Back to docs](xchar_h_docs.md)

### `end`

```
#    include <locale>
#  endif
#endif
```

[↑ Back to docs](xchar_h_docs.md)

### `endif`

```
#    include <locale>
#  endif
#endif
```

[↑ Back to docs](xchar_h_docs.md)

### `errno`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `exotic`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)


## F

### `FILE`

```

inline void vprint(std::FILE* f, wstring_view fmt, wformat_args args) {
  auto buf = wmemory_buffer();
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_ALWAYS_INLINE`

```
                std::is_convertible<const S&, basic_string_view<Char>>::value)>
  FMT_CONSTEVAL FMT_ALWAYS_INLINE basic_fstring(const S& s) : str_(s) ...
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_BEGIN_EXPORT`

```

FMT_BEGIN_EXPORT

```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_CONSTEVAL`

```
                std::is_convertible<const S&, basic_string_view<Char>>::value)>
  FMT_CONSTEVAL FMT_ALWAYS_INLINE basic_fstring(const S& s) : str_(s) ...
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_CONSTEXPR`

```
  FMT_ALWAYS_INLINE basic_fstring(const S&) : str_(S()) {
    FMT_CONSTEXPR auto sv = basic_string_view<Char>(S());
    FMT_CONSTEXPR int ignore =
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_DEPRECATED`

```
template <typename... T>
FMT_DEPRECATED void print(std::FILE* f, text_style ts, wformat_string<T...> fmt,
                          const T&... args) ...
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_ENABLE_IF`

```
  template <typename S,
            FMT_ENABLE_IF(
                std::is_convertible<const S&, basic_string_view<Char>>::value)>
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_END_EXPORT`

```
}
FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <cwchar>
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_STRING`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_THROW`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_USE_CONSTEVAL`

```
  FMT_CONSTEVAL FMT_ALWAYS_INLINE basic_fstring(const S& s) : str_(s) {
    if (FMT_USE_CONSTEVAL)
      detail::parse_format_string<Char>(s, checker(...
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_USE_LOCALE`

```
#  include <cwchar>
#  if FMT_USE_LOCALE
#    include <locale>
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_USE_NONTYPE_TEMPLATE_ARGS`

```

#if !FMT_USE_NONTYPE_TEMPLATE_ARGS
inline namespace literals {
```

[↑ Back to docs](xchar_h_docs.md)

### `FMT_XCHAR_H_`

```

#ifndef FMT_XCHAR_H_
#define FMT_XCHAR_H_
```

[↑ Back to docs](xchar_h_docs.md)

### `For`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `false`

```
#endif
  return false;
}
```

[↑ Back to docs](xchar_h_docs.md)

### `file`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `fixed_buffer_traits`

```
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, Char, traits>(out, ...
```

[↑ Back to docs](xchar_h_docs.md)

### `fmt`

```
  }
  basic_fstring(runtime_format_string<Char> fmt) : str_(fmt.str) {}

```

[↑ Back to docs](xchar_h_docs.md)

### `for`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](xchar_h_docs.md)

### `format_specs`

```
inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
#if FMT...
```

[↑ Back to docs](xchar_h_docs.md)

### `format_string_char`

```

template <typename S, typename = void> struct format_string_char {};

```

[↑ Back to docs](xchar_h_docs.md)

### `format_string_char_t`

```
template <typename S>
using format_string_char_t = typename format_string_char<S>::type;

```

[↑ Back to docs](xchar_h_docs.md)

### `format_string_checker`

```

  using checker = detail::format_string_checker<
      Char, static_cast<int>(sizeof...(T)), num_static_named_args,
```

[↑ Back to docs](xchar_h_docs.md)

### `format_to`

```
  auto buf = basic_memory_buffer<Char>();
  detail::vformat_to(buf, fmt, args);
  return {buf.data(), buf.size()};
```

[↑ Back to docs](xchar_h_docs.md)

### `format_to_n`

```
                            detail::is_exotic_char<Char>::value)>
inline auto vformat_to_n(OutputIt out, size_t n, basic_string_view<Char> fmt,
      ...
```

[↑ Back to docs](xchar_h_docs.md)

### `format_to_n_result`

```
                         typename detail::vformat_args<Char>::type args)
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_t...
```

[↑ Back to docs](xchar_h_docs.md)

### `formatted_size`

```
          FMT_ENABLE_IF(detail::is_exotic_char<Char>::value)>
inline auto formatted_size(const S& fmt, T&&... args) -> size_t {
  auto buf = detail::c...
```

[↑ Back to docs](xchar_h_docs.md)

### `forward`

```
void println(std::FILE* f, wformat_string<T...> fmt, T&&... args) {
  return print(f, L"{}\n", fmt::format(fmt, std::forward<T>(args)...));
}
```

[↑ Back to docs](xchar_h_docs.md)

### `fputws`

```
  buf.push_back(L'\0');
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
```

[↑ Back to docs](xchar_h_docs.md)


## G

### `get`

```
  auto& numpunct =
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
  auto separator = std::wstring();
```

[↑ Back to docs](xchar_h_docs.md)

### `get_buffer`

```
                typename detail::vformat_args<Char>::type args) -> OutputIt {
  auto&& buf = detail::get_buffer<Char>(out);
  detail::vformat_to(buf, ...
```

[↑ Back to docs](xchar_h_docs.md)

### `get_iterator`

```
  detail::vformat_to(buf, detail::to_string_view(fmt), args);
  return detail::get_iterator(buf, out);
}
```

[↑ Back to docs](xchar_h_docs.md)

### `grouping`

```
  auto separator = std::wstring();
  auto grouping = numpunct.grouping();
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep(...
```

[↑ Back to docs](xchar_h_docs.md)


## I

### `ifdef`

```

#ifdef __cpp_char8_t
template <> struct is_char<char8_t> : bool_constant<detail::is_utf8_enabled> {};
```

[↑ Back to docs](xchar_h_docs.md)

### `ifndef`

```

#ifndef FMT_XCHAR_H_
#define FMT_XCHAR_H_
```

[↑ Back to docs](xchar_h_docs.md)

### `ignore`

```
    FMT_CONSTEXPR auto sv = basic_string_view<Char>(S());
    FMT_CONSTEXPR int ignore =
        (parse_format_string(sv, checker(sv, arg_pack())), 0)...
```

[↑ Back to docs](xchar_h_docs.md)

### `ignore_unused`

```
        (parse_format_string(sv, checker(sv, arg_pack())), 0);
    detail::ignore_unused(ignore);
  }
```

[↑ Back to docs](xchar_h_docs.md)

### `include`

```

#include "color.h"
#include "format.h"
```

[↑ Back to docs](xchar_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](xchar_h_docs.md)

### `initializer_list`

```
template <typename T>
auto join(std::initializer_list<T> list, wstring_view sep)
    -> join_view<const T*, const T*, wchar_t> {
```

[↑ Back to docs](xchar_h_docs.md)

### `inline`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)

### `instead`

```

// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
```

[↑ Back to docs](xchar_h_docs.md)

### `int`

```

  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();
```

[↑ Back to docs](xchar_h_docs.md)

### `is_base_of`

```
struct format_string_char<
    S, enable_if_t<std::is_base_of<detail::compile_string, S>::value>> {
  using type = typename S::char_type;
```

[↑ Back to docs](xchar_h_docs.md)

### `is_char`

```
#ifdef __cpp_char8_t
template <> struct is_char<char8_t> : bool_constant<detail::is_utf8_enabled> {};
#endif
```

[↑ Back to docs](xchar_h_docs.md)

### `is_convertible`

```
            FMT_ENABLE_IF(
                std::is_convertible<const S&, basic_string_view<Char>>::value)>
  FMT_CONSTEVAL FMT_ALWAYS_INLINE basic_fst...
```

[↑ Back to docs](xchar_h_docs.md)

### `is_exotic_char`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `is_locale`

```
          typename Char = detail::format_string_char_t<S>,
          FMT_ENABLE_IF(detail::is_locale<Locale>::value&&
                            deta...
```

[↑ Back to docs](xchar_h_docs.md)

### `is_output_iterator`

```
          typename Char = detail::format_string_char_t<S>,
          FMT_ENABLE_IF(detail::is_output_iterator<OutputIt, Char>::value&&
               ...
```

[↑ Back to docs](xchar_h_docs.md)

### `is_same`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `is_tuple_like`

```

template <typename Range, FMT_ENABLE_IF(!is_tuple_like<Range>::value)>
auto join(Range&& range, wstring_view sep)
```

[↑ Back to docs](xchar_h_docs.md)

### `is_utf8_enabled`

```
#ifdef __cpp_char8_t
template <> struct is_char<char8_t> : bool_constant<detail::is_utf8_enabled> {};
#endif
```

[↑ Back to docs](xchar_h_docs.md)

### `iterator_buffer`

```
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, Char, traits>(out, n);
  detail::vformat_to(buf, fmt, arg...
```

[↑ Back to docs](xchar_h_docs.md)


## J

### `join`

```
template <typename It, typename Sentinel>
auto join(It begin, Sentinel end, wstring_view sep)
    -> join_view<It, Sentinel, wchar_t> {
```

[↑ Back to docs](xchar_h_docs.md)

### `join_view`

```
auto join(It begin, Sentinel end, wstring_view sep)
    -> join_view<It, Sentinel, wchar_t> {
  return {begin, end, sep};
```

[↑ Back to docs](xchar_h_docs.md)


## L

### `Locale`

```

template <typename Locale, typename S,
          typename Char = detail::format_string_char_t<S>,
```

[↑ Back to docs](xchar_h_docs.md)

### `library`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](xchar_h_docs.md)

### `list`

```
template <typename T>
auto join(std::initializer_list<T> list, wstring_view sep)
    -> join_view<const T*, const T*, wchar_t> {
```

[↑ Back to docs](xchar_h_docs.md)

### `literals`

```
#if !FMT_USE_NONTYPE_TEMPLATE_ARGS
inline namespace literals {
inline auto operator""_a(const wchar_t* s, size_t) -> detail::udl_arg<wchar_t> {
```

[↑ Back to docs](xchar_h_docs.md)

### `loc`

```
#  if FMT_USE_LOCALE
#    include <locale>
#  endif
```

[↑ Back to docs](xchar_h_docs.md)

### `loc_value`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)

### `loc_writer`

```
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep());
  return value.visit(loc_writer<wchar_t>{out, specs, separator, groupi...
```

[↑ Back to docs](xchar_h_docs.md)

### `locale`

```
#  if FMT_USE_LOCALE
#    include <locale>
#  endif
```

[↑ Back to docs](xchar_h_docs.md)

### `locale_ref`

```
inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
#if FMT...
```

[↑ Back to docs](xchar_h_docs.md)


## M

### `make_format_args`

```
constexpr auto make_wformat_args(T&... args)
    -> decltype(fmt::make_format_args<wformat_context>(args...)) {
  return fmt::make_format_args<wformat...
```

[↑ Back to docs](xchar_h_docs.md)

### `make_wformat_args`

```
template <typename... T>
constexpr auto make_wformat_args(T&... args)
    -> decltype(fmt::make_format_args<wformat_context>(args...)) {
```

[↑ Back to docs](xchar_h_docs.md)


## N

### `namespace`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](xchar_h_docs.md)

### `num_static_named_args`

```

  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();
```

[↑ Back to docs](xchar_h_docs.md)

### `numpunct`

```
#if FMT_USE_LOCALE
  auto& numpunct =
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
```

[↑ Back to docs](xchar_h_docs.md)


## O

### `OutputIt`

```

template <typename OutputIt, typename... T>
auto format_to(OutputIt out, wformat_string<T...> fmt, T&&... args)
```

[↑ Back to docs](xchar_h_docs.md)

### `operator`

```

  operator basic_string_view<Char>() const { return str_; }
  auto get() const -> basic_string_view<Char> { return str_; }
```

[↑ Back to docs](xchar_h_docs.md)

### `optional`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `ostream`

```
#include "format.h"
#include "ostream.h"
#include "ranges.h"
```

[↑ Back to docs](xchar_h_docs.md)

### `out`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)


## P

### `Pass`

```

// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
```

[↑ Back to docs](xchar_h_docs.md)

### `parameter`

```

// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
```

[↑ Back to docs](xchar_h_docs.md)

### `parse_context`

```
using wstring_view = basic_string_view<wchar_t>;
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_...
```

[↑ Back to docs](xchar_h_docs.md)

### `parse_format_string`

```
    if (FMT_USE_CONSTEVAL)
      detail::parse_format_string<Char>(s, checker(s, arg_pack()));
  }
```

[↑ Back to docs](xchar_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](xchar_h_docs.md)

### `print`

```

inline void vprint(std::FILE* f, wstring_view fmt, wformat_args args) {
  auto buf = wmemory_buffer();
```

[↑ Back to docs](xchar_h_docs.md)

### `println`

```
template <typename... T>
void println(std::FILE* f, wformat_string<T...> fmt, T&&... args) {
  return print(f, L"{}\n", fmt::format(fmt, std::forward<...
```

[↑ Back to docs](xchar_h_docs.md)

### `private`

```
template <typename Char, typename... T> struct basic_fstring {
 private:
  basic_string_view<Char> str_;
```

[↑ Back to docs](xchar_h_docs.md)

### `public`

```

 public:
  using t = basic_fstring;
```

[↑ Back to docs](xchar_h_docs.md)

### `push_back`

```
  detail::vformat_to(buf, fmt, args);
  buf.push_back(L'\0');
  if (std::fputws(buf.data(), f) == -1)
```

[↑ Back to docs](xchar_h_docs.md)


## R

### `Range`

```

template <typename Range, FMT_ENABLE_IF(!is_tuple_like<Range>::value)>
auto join(Range&& range, wstring_view sep)
```

[↑ Back to docs](xchar_h_docs.md)

### `range`

```
#include "ostream.h"
#include "ranges.h"

```

[↑ Back to docs](xchar_h_docs.md)

### `ranges`

```
#include "ostream.h"
#include "ranges.h"

```

[↑ Back to docs](xchar_h_docs.md)

### `reduce`

```
// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
template <typename S, typen...
```

[↑ Back to docs](xchar_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](xchar_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](xchar_h_docs.md)

### `return`

```
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep());
  return value.visit(loc_writer<wchar_t>{out, specs, separator, groupi...
```

[↑ Back to docs](xchar_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](xchar_h_docs.md)

### `runtime`

```
  }
  basic_fstring(runtime_format_string<Char> fmt) : str_(fmt.str) {}

```

[↑ Back to docs](xchar_h_docs.md)

### `runtime_format_string`

```
  }
  basic_fstring(runtime_format_string<Char> fmt) : str_(fmt.str) {}

```

[↑ Back to docs](xchar_h_docs.md)


## S

### `S`

```
#  include <cwchar>
#  if FMT_USE_LOCALE
#    include <locale>
```

[↑ Back to docs](xchar_h_docs.md)

### `Sentinel`

```

template <typename It, typename Sentinel>
auto join(It begin, Sentinel end, wstring_view sep)
```

[↑ Back to docs](xchar_h_docs.md)

### `sep`

```
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
  auto separator = std::wstring();
  auto grouping = numpunct.grouping();
```

[↑ Back to docs](xchar_h_docs.md)

### `separator`

```
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
  auto separator = std::wstring();
  auto grouping = numpunct.grouping();
```

[↑ Back to docs](xchar_h_docs.md)

### `size`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `size_t`

```
inline namespace literals {
inline auto operator""_a(const wchar_t* s, size_t) -> detail::udl_arg<wchar_t> {
  return {s};
```

[↑ Back to docs](xchar_h_docs.md)

### `sizeof`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `specs`

```
inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
#if FMT...
```

[↑ Back to docs](xchar_h_docs.md)

### `static`

```

  static constexpr int num_static_named_args =
      detail::count_static_named_args<T...>();
```

[↑ Back to docs](xchar_h_docs.md)

### `static_cast`

```
  using checker = detail::format_string_checker<
      Char, static_cast<int>(sizeof...(T)), num_static_named_args,
      num_static_named_args != det...
```

[↑ Back to docs](xchar_h_docs.md)

### `std`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `stdout`

```
inline void vprint(wstring_view fmt, wformat_args args) {
  vprint(stdout, fmt, args);
}
```

[↑ Back to docs](xchar_h_docs.md)

### `str`

```
#include "format.h"
#include "ostream.h"
#include "ranges.h"
```

[↑ Back to docs](xchar_h_docs.md)

### `str_`

```
 private:
  basic_string_view<Char> str_;

```

[↑ Back to docs](xchar_h_docs.md)

### `struct`

```

template <typename S, typename = void> struct format_string_char {};

```

[↑ Back to docs](xchar_h_docs.md)

### `support`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `symbol`

```
// Pass char_t as a default template parameter instead of using
// std::basic_string<char_t<S>> to reduce the symbol size.
template <typename S, typen...
```

[↑ Back to docs](xchar_h_docs.md)

### `system_error`

```
  if (std::fputws(buf.data(), f) == -1)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](xchar_h_docs.md)


## T

### `T`

```

#ifndef FMT_XCHAR_H_
#define FMT_XCHAR_H_
```

[↑ Back to docs](xchar_h_docs.md)

### `Tuple`

```

template <typename Tuple, FMT_ENABLE_IF(is_tuple_like<Tuple>::value)>
auto join(const Tuple& tuple, basic_string_view<wchar_t> sep)
```

[↑ Back to docs](xchar_h_docs.md)

### `template`

```

template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;
```

[↑ Back to docs](xchar_h_docs.md)

### `text_style`

```

inline auto vformat(text_style ts, wstring_view fmt, wformat_args args)
    -> std::wstring {
```

[↑ Back to docs](xchar_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](xchar_h_docs.md)

### `thousands_sep`

```
  auto grouping = numpunct.grouping();
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep());
  return value.visit(loc_writer...
```

[↑ Back to docs](xchar_h_docs.md)

### `to_string_view`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `to_wstring`

```
/// Converts `value` to `std::wstring` using the default format for type `T`.
template <typename T> inline auto to_wstring(const T& value) -> std::wst...
```

[↑ Back to docs](xchar_h_docs.md)

### `traits`

```
    -> format_to_n_result<OutputIt> {
  using traits = detail::fixed_buffer_traits;
  auto buf = detail::iterator_buffer<OutputIt, Char, traits>(out, ...
```

[↑ Back to docs](xchar_h_docs.md)

### `tuple`

```

template <typename Range, FMT_ENABLE_IF(!is_tuple_like<Range>::value)>
auto join(Range&& range, wstring_view sep)
```

[↑ Back to docs](xchar_h_docs.md)

### `tuple_join_view`

```
auto join(const Tuple& tuple, basic_string_view<wchar_t> sep)
    -> tuple_join_view<wchar_t, Tuple> {
  return {tuple, sep};
```

[↑ Back to docs](xchar_h_docs.md)

### `type`

```

template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;
```

[↑ Back to docs](xchar_h_docs.md)

### `typename`

```

template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;
```

[↑ Back to docs](xchar_h_docs.md)


## U

### `udl_arg`

```
inline namespace literals {
inline auto operator""_a(const wchar_t* s, size_t) -> detail::udl_arg<wchar_t> {
  return {s};
```

[↑ Back to docs](xchar_h_docs.md)

### `use_facet`

```
  auto& numpunct =
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
  auto separator = std::wstring();
```

[↑ Back to docs](xchar_h_docs.md)

### `using`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](xchar_h_docs.md)

### `value`

```
template <typename T>
using is_exotic_char = bool_constant<!std::is_same<T, char>::value>;

```

[↑ Back to docs](xchar_h_docs.md)

### `vformat`

```
template <typename Char, FMT_ENABLE_IF(!std::is_same<Char, char>::value)>
auto vformat(basic_string_view<Char> fmt,
             typename detail::vfor...
```

[↑ Back to docs](xchar_h_docs.md)

### `vformat_args`

```
auto vformat(basic_string_view<Char> fmt,
             typename detail::vformat_args<Char>::type args)
    -> std::basic_string<Char> {
```

[↑ Back to docs](xchar_h_docs.md)

### `vformat_to`

```
  auto buf = basic_memory_buffer<Char>();
  detail::vformat_to(buf, fmt, args);
  return {buf.data(), buf.size()};
```

[↑ Back to docs](xchar_h_docs.md)

### `vformat_to_n`

```
                            detail::is_exotic_char<Char>::value)>
inline auto vformat_to_n(OutputIt out, size_t n, basic_string_view<Char> fmt,
      ...
```

[↑ Back to docs](xchar_h_docs.md)

### `visit`

```
  if (!grouping.empty()) separator = std::wstring(1, numpunct.thousands_sep());
  return value.visit(loc_writer<wchar_t>{out, specs, separator, groupi...
```

[↑ Back to docs](xchar_h_docs.md)

### `void`

```

template <typename S, typename = void> struct format_string_char {};

```

[↑ Back to docs](xchar_h_docs.md)

### `void_t`

```
struct format_string_char<
    S, void_t<decltype(sizeof(detail::to_string_view(std::declval<S>())))>> {
  using type = char_t<S>;
```

[↑ Back to docs](xchar_h_docs.md)

### `vprint`

```

inline void vprint(std::FILE* f, wstring_view fmt, wformat_args args) {
  auto buf = wmemory_buffer();
```

[↑ Back to docs](xchar_h_docs.md)


## W

### `wchar_t`

```
// Formatting library for C++ - optional wchar_t and exotic character support
//
```

[↑ Back to docs](xchar_h_docs.md)

### `wformat_args`

```
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wformat_context>;
using wmemory_buffer = basic_memory_buffer...
```

[↑ Back to docs](xchar_h_docs.md)

### `wformat_context`

```
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_t>;
using wformat_args = basic_format_args<wforma...
```

[↑ Back to docs](xchar_h_docs.md)

### `wformat_parse_context`

```
using wstring_view = basic_string_view<wchar_t>;
using wformat_parse_context = parse_context<wchar_t>;
using wformat_context = buffered_context<wchar_...
```

[↑ Back to docs](xchar_h_docs.md)

### `wformat_string`

```
template <typename... T>
using wformat_string = typename basic_format_string<wchar_t, T...>::t;
inline auto runtime(wstring_view s) -> runtime_format_...
```

[↑ Back to docs](xchar_h_docs.md)

### `wmemory_buffer`

```
using wformat_args = basic_format_args<wformat_context>;
using wmemory_buffer = basic_memory_buffer<wchar_t>;

```

[↑ Back to docs](xchar_h_docs.md)

### `wostream`

```

inline void vprint(std::wostream& os, wstring_view fmt, wformat_args args) {
  auto buffer = basic_memory_buffer<wchar_t>();
```

[↑ Back to docs](xchar_h_docs.md)

### `write`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)

### `write_buffer`

```
  detail::vformat_to(buffer, fmt, args);
  detail::write_buffer(os, buffer);
}
```

[↑ Back to docs](xchar_h_docs.md)

### `write_loc`

```

inline auto write_loc(basic_appender<wchar_t> out, loc_value value,
                      const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](xchar_h_docs.md)

### `wstring`

```
      std::use_facet<std::numpunct<wchar_t>>(loc.get<std::locale>());
  auto separator = std::wstring();
  auto grouping = numpunct.grouping();
```

[↑ Back to docs](xchar_h_docs.md)

### `wstring_view`

```

using wstring_view = basic_string_view<wchar_t>;
using wformat_parse_context = parse_context<wchar_t>;
```

[↑ Back to docs](xchar_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](xchar_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
