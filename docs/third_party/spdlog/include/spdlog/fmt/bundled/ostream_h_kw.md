# Keywords Index: ostream.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/ostream.h`
**Total Keywords:** 177

---


## A

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](ostream_h_docs.md)

### `always`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `anonymous`

```
// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
namespace {
```

[↑ Back to docs](ostream_h_docs.md)

### `args`

```

inline void vprint(std::ostream& os, string_view fmt, format_args args) {
  auto buffer = memory_buffer();
```

[↑ Back to docs](ostream_h_docs.md)

### `auto`

```
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return obj.*FileMemberPtr; }
};
```

[↑ Back to docs](ostream_h_docs.md)


## B

### `BufType`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)

### `badbit`

```
    output << value;
    output.exceptions(std::ios_base::failbit | std::ios_base::badbit);
    return formatter<basic_string_view<Char>, Char>::forma...
```

[↑ Back to docs](ostream_h_docs.md)

### `basic_memory_buffer`

```
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
    auto buffer = basic_memory_buffer<Char>();
    auto&& formatbuf = detai...
```

[↑ Back to docs](ostream_h_docs.md)

### `basic_ostream`

```
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
```

[↑ Back to docs](ostream_h_docs.md)

### `basic_ostream_formatter`

```
template <typename Char>
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;
```

[↑ Back to docs](ostream_h_docs.md)

### `basic_streambuf`

```
    auto buffer = basic_memory_buffer<Char>();
    auto&& formatbuf = detail::formatbuf<std::basic_streambuf<Char>>(buffer);
    auto&& output = std::...
```

[↑ Back to docs](ostream_h_docs.md)

### `basic_string_view`

```
template <typename Char>
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;
```

[↑ Back to docs](ostream_h_docs.md)

### `buf`

```
#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
#endif
```

[↑ Back to docs](ostream_h_docs.md)

### `buf_data`

```
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_...
```

[↑ Back to docs](ostream_h_docs.md)

### `buffer`

```
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
```

[↑ Back to docs](ostream_h_docs.md)


## C

### `Char`

```
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os...
```

[↑ Back to docs](ostream_h_docs.md)

### `Context`

```

  template <typename T, typename Context>
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
```

[↑ Back to docs](ostream_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](ostream_h_docs.md)

### `Current`

```
 *
 *     fmt::print("Current thread id: {}\n",
 *                fmt::streamed(std::this_thread::get_id()));
```

[↑ Back to docs](ostream_h_docs.md)

### `cerr`

```
 *
 *     fmt::print(cerr, "Don't {}!", "panic");
 */
```

[↑ Back to docs](ostream_h_docs.md)

### `char`

```

using ostream_formatter = basic_ostream_formatter<char>;

```

[↑ Back to docs](ostream_h_docs.md)

### `chrono`

```

#include "chrono.h"  // formatbuf

```

[↑ Back to docs](ostream_h_docs.md)

### `class`

```
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return ob...
```

[↑ Back to docs](ostream_h_docs.md)

### `classic`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `const`

```
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_...
```

[↑ Back to docs](ostream_h_docs.md)

### `const_check`

```
  fmt::vargs<T...> vargs = {{args...}};
  if (detail::const_check(detail::use_utf8)) return vprint(os, fmt.str, vargs);
  auto buffer = memory_buffer(...
```

[↑ Back to docs](ostream_h_docs.md)

### `constexpr`

```
template <typename T>
constexpr auto streamed(const T& value) -> detail::streamed_view<T> {
  return {value};
```

[↑ Back to docs](ostream_h_docs.md)

### `content`

```

// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
```

[↑ Back to docs](ostream_h_docs.md)

### `ctx`

```
  template <typename T, typename Context>
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
    auto buffer = basic_memory_bu...
```

[↑ Back to docs](ostream_h_docs.md)


## D

### `Don`

```
 *
 *     fmt::print(cerr, "Don't {}!", "panic");
 */
```

[↑ Back to docs](ostream_h_docs.md)

### `data`

```
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_...
```

[↑ Back to docs](ostream_h_docs.md)

### `decltype`

```
  template <typename T, typename Context>
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
    auto buffer = basic_memory_bu...
```

[↑ Back to docs](ostream_h_docs.md)

### `default`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `define`

```
#ifndef FMT_OSTREAM_H_
#define FMT_OSTREAM_H_

```

[↑ Back to docs](ostream_h_docs.md)

### `defined`

```
#  define FMT_MSVC_STL_UPDATE _MSVC_STL_UPDATE
#elif defined(_MSC_VER) && _MSC_VER < 1912  // VS 15.5
#  define FMT_MSVC_STL_UPDATE _MSVC_LANG
```

[↑ Back to docs](ostream_h_docs.md)

### `delete`

```
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;

```

[↑ Back to docs](ostream_h_docs.md)

### `detail`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](ostream_h_docs.md)

### `dynamic_cast`

```
#if FMT_MSVC_STL_UPDATE && FMT_USE_RTTI
  if (auto* buf = dynamic_cast<std::filebuf*>(os.rdbuf()))
    f = detail::get_file(*buf);
```

[↑ Back to docs](ostream_h_docs.md)


## E

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `elif`

```
#  define FMT_MSVC_STL_UPDATE _MSVC_STL_UPDATE
#elif defined(_MSC_VER) && _MSC_VER < 1912  // VS 15.5
#  define FMT_MSVC_STL_UPDATE _MSVC_LANG
```

[↑ Back to docs](ostream_h_docs.md)

### `else`

```
#  define FMT_MSVC_STL_UPDATE _MSVC_LANG
#else
#  define FMT_MSVC_STL_UPDATE 0
```

[↑ Back to docs](ostream_h_docs.md)

### `endif`

```
#  include <fstream>  // std::filebuf
#endif

```

[↑ Back to docs](ostream_h_docs.md)

### `every`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `exceptions`

```
    output << value;
    output.exceptions(std::ios_base::failbit | std::ios_base::badbit);
    return formatter<basic_string_view<Char>, Char>::forma...
```

[↑ Back to docs](ostream_h_docs.md)

### `explicit`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `ext`

```
#  ifdef __GLIBCXX__
#    include <ext/stdio_filebuf.h>
#    include <ext/stdio_sync_filebuf.h>
```

[↑ Back to docs](ostream_h_docs.md)


## F

### `FILE`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_END_NAMESPACE`

```

FMT_END_NAMESPACE

```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_EXPORT`

```
 */
FMT_EXPORT template <typename... T>
void print(std::ostream& os, format_string<T...> fmt, T&&... args) {
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_MSVC_STL_UPDATE`

```
#ifdef _MSVC_STL_UPDATE
#  define FMT_MSVC_STL_UPDATE _MSVC_STL_UPDATE
#elif defined(_MSC_VER) && _MSC_VER < 1912  // VS 15.5
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_OSTREAM_H_`

```

#ifndef FMT_OSTREAM_H_
#define FMT_OSTREAM_H_
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_STRING`

```
void println(std::ostream& os, format_string<T...> fmt, T&&... args) {
  fmt::print(os, FMT_STRING("{}\n"),
             fmt::format(fmt, std::forward...
```

[↑ Back to docs](ostream_h_docs.md)

### `FMT_USE_RTTI`

```
  FILE* f = nullptr;
#if FMT_MSVC_STL_UPDATE && FMT_USE_RTTI
  if (auto* buf = dynamic_cast<std::filebuf*>(os.rdbuf()))
```

[↑ Back to docs](ostream_h_docs.md)

### `FileMemberPtr`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)

### `For`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `Formats`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `failbit`

```
    output << value;
    output.exceptions(std::ios_base::failbit | std::ios_base::badbit);
    return formatter<basic_string_view<Char>, Char>::forma...
```

[↑ Back to docs](ostream_h_docs.md)

### `fbuf`

```
  auto* rdbuf = os.rdbuf();
  if (auto* sfbuf = dynamic_cast<__gnu_cxx::stdio_sync_filebuf<char>*>(rdbuf))
    f = sfbuf->file();
```

[↑ Back to docs](ostream_h_docs.md)

### `file`

```
#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
#endif
```

[↑ Back to docs](ostream_h_docs.md)

### `file_access`

```
namespace {
struct file_access_tag {};
}  // namespace
```

[↑ Back to docs](ostream_h_docs.md)

### `file_access_tag`

```
namespace {
struct file_access_tag {};
}  // namespace
```

[↑ Back to docs](ostream_h_docs.md)

### `filebuf`

```
#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
#endif
```

[↑ Back to docs](ostream_h_docs.md)

### `flush`

```
    if (_isatty(fd)) {
      os.flush();
      if (detail::write_console(fd, {buffer.data(), buffer.size()})) return;
```

[↑ Back to docs](ostream_h_docs.md)

### `fmt`

```
 *
 *     fmt::print("Current thread id: {}\n",
 *                fmt::streamed(std::this_thread::get_id()));
```

[↑ Back to docs](ostream_h_docs.md)

### `for`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ostream_h_docs.md)

### `format_args`

```

inline void vprint(std::ostream& os, string_view fmt, format_args args) {
  auto buffer = memory_buffer();
```

[↑ Back to docs](ostream_h_docs.md)

### `format_string`

```
FMT_EXPORT template <typename... T>
void print(std::ostream& os, format_string<T...> fmt, T&&... args) {
  fmt::vargs<T...> vargs = {{args...}};
```

[↑ Back to docs](ostream_h_docs.md)

### `formatbuf`

```

#include "chrono.h"  // formatbuf

```

[↑ Back to docs](ostream_h_docs.md)

### `formats`

```
/**
 * Returns a view that formats `value` via an ostream `operator<<`.
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `formatted`

```
/**
 * Prints formatted data to the stream `os`.
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `formatter`

```
template <typename Char>
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;
```

[↑ Back to docs](ostream_h_docs.md)

### `forward`

```
  fmt::print(os, FMT_STRING("{}\n"),
             fmt::format(fmt, std::forward<T>(args)...));
}
```

[↑ Back to docs](ostream_h_docs.md)

### `friend`

```
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return obj.*FileMemberPtr; }
};
```

[↑ Back to docs](ostream_h_docs.md)

### `fstream`

```
#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
#endif
```

[↑ Back to docs](ostream_h_docs.md)

### `function`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)


## G

### `Generate`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `get_file`

```
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return obj.*FileMemberPtr; }
};
```

[↑ Back to docs](ostream_h_docs.md)

### `get_id`

```
 *     fmt::print("Current thread id: {}\n",
 *                fmt::streamed(std::this_thread::get_id()));
 */
```

[↑ Back to docs](ostream_h_docs.md)


## H

### `has`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)


## I

### `ifdef`

```

#ifdef _WIN32
#  ifdef __GLIBCXX__
```

[↑ Back to docs](ostream_h_docs.md)

### `ifndef`

```

#ifndef FMT_OSTREAM_H_
#define FMT_OSTREAM_H_
```

[↑ Back to docs](ostream_h_docs.md)

### `ignore_unused`

```
#endif
  detail::ignore_unused(f);
  detail::write_buffer(os, buffer);
```

[↑ Back to docs](ostream_h_docs.md)

### `imbue`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <fstream>  // std::filebuf
#endif
```

[↑ Back to docs](ostream_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ostream_h_docs.md)

### `inline`

```

inline void vprint(std::ostream& os, string_view fmt, format_args args) {
  auto buffer = memory_buffer();
```

[↑ Back to docs](ostream_h_docs.md)

### `instantion`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `int`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `ios_base`

```
    output << value;
    output.exceptions(std::ios_base::failbit | std::ios_base::badbit);
    return formatter<basic_string_view<Char>, Char>::forma...
```

[↑ Back to docs](ostream_h_docs.md)


## L

### `library`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ostream_h_docs.md)

### `locale`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)


## M

### `make_unsigned_t`

```
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_t<std::streamsize>;
  unsigned_streamsize size = buf.size();
```

[↑ Back to docs](ostream_h_docs.md)

### `max_size`

```
  unsigned_streamsize size = buf.size();
  unsigned_streamsize max_size = to_unsigned(max_value<std::streamsize>());
  do {
```

[↑ Back to docs](ostream_h_docs.md)

### `max_value`

```
  unsigned_streamsize size = buf.size();
  unsigned_streamsize max_size = to_unsigned(max_value<std::streamsize>());
  do {
```

[↑ Back to docs](ostream_h_docs.md)

### `memory_buffer`

```
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
    auto buffer = basic_memory_buffer<Char>();
    auto&& formatbuf = detai...
```

[↑ Back to docs](ostream_h_docs.md)


## N

### `namespace`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](ostream_h_docs.md)

### `nullptr`

```
  detail::vformat_to(buffer, fmt, args);
  FILE* f = nullptr;
#if FMT_MSVC_STL_UPDATE && FMT_USE_RTTI
```

[↑ Back to docs](ostream_h_docs.md)


## O

### `obj`

```
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return obj.*FileMemberPtr; }
};
```

[↑ Back to docs](ostream_h_docs.md)

### `object`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `operator`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `ostream`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `ostream_formatter`

```
template <typename Char>
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;
```

[↑ Back to docs](ostream_h_docs.md)

### `out`

```
  template <typename T, typename Context>
  auto format(const T& value, Context& ctx) const -> decltype(ctx.out()) {
    auto buffer = basic_memory_bu...
```

[↑ Back to docs](ostream_h_docs.md)

### `output`

```
    auto&& formatbuf = detail::formatbuf<std::basic_streambuf<Char>>(buffer);
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imb...
```

[↑ Back to docs](ostream_h_docs.md)

### `overloaded`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)


## P

### `Prints`

```
/**
 * Prints formatted data to the stream `os`.
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `panic`

```
 *
 *     fmt::print(cerr, "Don't {}!", "panic");
 */
```

[↑ Back to docs](ostream_h_docs.md)

### `part`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](ostream_h_docs.md)

### `print`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `println`

```
FMT_EXPORT template <typename... T>
void println(std::ostream& os, format_string<T...> fmt, T&&... args) {
  fmt::print(os, FMT_STRING("{}\n"),
```

[↑ Back to docs](ostream_h_docs.md)


## R

### `Returns`

```
/**
 * Returns a view that formats `value` via an ostream `operator<<`.
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `rather`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `rdbuf`

```
#if FMT_MSVC_STL_UPDATE && FMT_USE_RTTI
  if (auto* buf = dynamic_cast<std::filebuf*>(os.rdbuf()))
    f = detail::get_file(*buf);
```

[↑ Back to docs](ostream_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ostream_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](ostream_h_docs.md)

### `return`

```
class file_access {
  friend auto get_file(BufType& obj) -> FILE* { return obj.*FileMemberPtr; }
};
```

[↑ Back to docs](ostream_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](ostream_h_docs.md)


## S

### `separate`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `set_debug_format`

```
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;

```

[↑ Back to docs](ostream_h_docs.md)

### `sfbuf`

```
  auto* rdbuf = os.rdbuf();
  if (auto* sfbuf = dynamic_cast<__gnu_cxx::stdio_sync_filebuf<char>*>(rdbuf))
    f = sfbuf->file();
```

[↑ Back to docs](ostream_h_docs.md)

### `simplify`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `size`

```
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_t<std::streamsize>;
  unsigned_streamsize size = buf.size();
```

[↑ Back to docs](ostream_h_docs.md)

### `static_cast`

```
    unsigned_streamsize n = size <= max_size ? size : max_size;
    os.write(buf_data, static_cast<std::streamsize>(n));
    buf_data += n;
```

[↑ Back to docs](ostream_h_docs.md)

### `std`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `stdio_filebuf`

```
#  ifdef __GLIBCXX__
#    include <ext/stdio_filebuf.h>
#    include <ext/stdio_sync_filebuf.h>
```

[↑ Back to docs](ostream_h_docs.md)

### `stdio_sync_filebuf`

```
#    include <ext/stdio_filebuf.h>
#    include <ext/stdio_sync_filebuf.h>
#  endif
```

[↑ Back to docs](ostream_h_docs.md)

### `str`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `stream`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)

### `streamed`

```

template <typename T> struct streamed_view {
  const T& value;
```

[↑ Back to docs](ostream_h_docs.md)

### `streamed_view`

```

template <typename T> struct streamed_view {
  const T& value;
```

[↑ Back to docs](ostream_h_docs.md)

### `streamsize`

```
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_t<std::streamsize>;
  unsigned_streamsize size = buf.size();
```

[↑ Back to docs](ostream_h_docs.md)

### `string_view`

```
template <typename Char>
struct basic_ostream_formatter : formatter<basic_string_view<Char>, Char> {
  void set_debug_format() = delete;
```

[↑ Back to docs](ostream_h_docs.md)

### `struct`

```
namespace {
struct file_access_tag {};
}  // namespace
```

[↑ Back to docs](ostream_h_docs.md)

### `support`

```
// Formatting library for C++ - std::ostream support
//
```

[↑ Back to docs](ostream_h_docs.md)


## T

### `T`

```

#ifndef FMT_OSTREAM_H_
#define FMT_OSTREAM_H_
```

[↑ Back to docs](ostream_h_docs.md)

### `Tag`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)

### `The`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `tag`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `template`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)

### `testing`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `than`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `that`

```

// Formats an object of type T that has an overloaded ostream operator<<.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](ostream_h_docs.md)

### `this_thread`

```
 *     fmt::print("Current thread id: {}\n",
 *                fmt::streamed(std::this_thread::get_id()));
 */
```

[↑ Back to docs](ostream_h_docs.md)

### `thread`

```
 *
 *     fmt::print("Current thread id: {}\n",
 *                fmt::streamed(std::this_thread::get_id()));
```

[↑ Back to docs](ostream_h_docs.md)

### `to_unsigned`

```
  unsigned_streamsize size = buf.size();
  unsigned_streamsize max_size = to_unsigned(max_value<std::streamsize>());
  do {
```

[↑ Back to docs](ostream_h_docs.md)

### `translation`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `type`

```
// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
namespace {
```

[↑ Back to docs](ostream_h_docs.md)

### `typename`

```
}  // namespace
template <typename Tag, typename BufType, FILE* BufType::*FileMemberPtr>
class file_access {
```

[↑ Back to docs](ostream_h_docs.md)


## U

### `unique`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `unit`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)

### `unlocalized`

```
    auto&& output = std::basic_ostream<Char>(&formatbuf);
    output.imbue(std::locale::classic());  // The default is always unlocalized.
    output ...
```

[↑ Back to docs](ostream_h_docs.md)

### `unsigned_streamsize`

```
  const Char* buf_data = buf.data();
  using unsigned_streamsize = make_unsigned_t<std::streamsize>;
  unsigned_streamsize size = buf.size();
```

[↑ Back to docs](ostream_h_docs.md)

### `use_utf8`

```
  fmt::vargs<T...> vargs = {{args...}};
  if (detail::const_check(detail::use_utf8)) return vprint(os, fmt.str, vargs);
  auto buffer = memory_buffer(...
```

[↑ Back to docs](ostream_h_docs.md)

### `using`

```

// Generate a unique explicit instantion in every translation unit using a tag
// type in an anonymous namespace.
```

[↑ Back to docs](ostream_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](ostream_h_docs.md)

### `value`

```
  unsigned_streamsize size = buf.size();
  unsigned_streamsize max_size = to_unsigned(max_value<std::streamsize>());
  do {
```

[↑ Back to docs](ostream_h_docs.md)

### `vargs`

```
void print(std::ostream& os, format_string<T...> fmt, T&&... args) {
  fmt::vargs<T...> vargs = {{args...}};
  if (detail::const_check(detail::use_utf...
```

[↑ Back to docs](ostream_h_docs.md)

### `vformat_to`

```
  auto buffer = memory_buffer();
  detail::vformat_to(buffer, fmt, args);
  FILE* f = nullptr;
```

[↑ Back to docs](ostream_h_docs.md)

### `via`

```
/**
 * Returns a view that formats `value` via an ostream `operator<<`.
 *
```

[↑ Back to docs](ostream_h_docs.md)

### `view`

```

template <typename T> struct streamed_view {
  const T& value;
```

[↑ Back to docs](ostream_h_docs.md)

### `void`

```
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
```

[↑ Back to docs](ostream_h_docs.md)

### `vprint`

```
// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
template <typename Char>
```

[↑ Back to docs](ostream_h_docs.md)


## W

### `Write`

```

// Write the content of buf to os.
// It is a separate function rather than a part of vprint to simplify testing.
```

[↑ Back to docs](ostream_h_docs.md)

### `while`

```
    size -= n;
  } while (size != 0);
}
```

[↑ Back to docs](ostream_h_docs.md)

### `write`

```
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
```

[↑ Back to docs](ostream_h_docs.md)

### `write_buffer`

```
template <typename Char>
void write_buffer(std::basic_ostream<Char>& os, buffer<Char>& buf) {
  const Char* buf_data = buf.data();
```

[↑ Back to docs](ostream_h_docs.md)

### `write_console`

```
      os.flush();
      if (detail::write_console(fd, {buffer.data(), buffer.size()})) return;
    }
```

[↑ Back to docs](ostream_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](ostream_h_docs.md)


## _

### `_fileno`

```
  if (f) {
    int fd = _fileno(f);
    if (_isatty(fd)) {
```

[↑ Back to docs](ostream_h_docs.md)

### `_isatty`

```
    int fd = _fileno(f);
    if (_isatty(fd)) {
      os.flush();
```

[↑ Back to docs](ostream_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
