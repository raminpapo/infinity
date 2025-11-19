# Keywords Index: std.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/std.h`
**Total Keywords:** 345

---


## A

### `According`

```
// Workaround for libc++ incompatibility with C++ standard.
// According to the Standard, `bitset::operator[] const` returns bool.
template <typename ...
```

[↑ Back to docs](std_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](std_h_docs.md)

### `Allocator`

```

// We can't use std::vector<bool, Allocator>::reference and
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
```

[↑ Back to docs](std_h_docs.md)

### `Android`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `abi`

```
// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
#  include <cxxabi.h>
```

[↑ Back to docs](std_h_docs.md)

### `advance_to`

```
    out = detail::write<Char>(out, optional);
    ctx.advance_to(out);
    out = underlying_.format(*opt, ctx);
```

[↑ Back to docs](std_h_docs.md)

### `after`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)

### `align`

```

    it = detail::parse_align(it, end, specs_);
    if (it == end) return it;
```

[↑ Back to docs](std_h_docs.md)

### `and`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `append`

```
    if (specs_.type() == presentation_type::string) {
      buf.append(ec.message());
    } else {
```

[↑ Back to docs](std_h_docs.md)

### `appender`

```
      buf.push_back(':');
      detail::write<char>(appender(buf), ec.value());
    }
```

[↑ Back to docs](std_h_docs.md)

### `architectures`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `are`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `arg_ref`

```
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
```

[↑ Back to docs](std_h_docs.md)

### `atomic`

```
#ifndef FMT_MODULE
#  include <atomic>
#  include <bitset>
```

[↑ Back to docs](std_h_docs.md)

### `atomic_flag`

```

#ifdef __cpp_lib_atomic_flag_test
template <typename Char>
```

[↑ Back to docs](std_h_docs.md)

### `auto`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `available`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)


## B

### `BitRef`

```
// in partial specialization.
template <typename BitRef, typename Char>
struct formatter<BitRef, Char,
```

[↑ Back to docs](std_h_docs.md)

### `back_inserter`

```
    auto buf = basic_memory_buffer<wchar_t>();
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::...
```

[↑ Back to docs](std_h_docs.md)

### `bad_variant_access`

```
    }
    FMT_CATCH(const std::bad_variant_access&) {
      detail::write<Char>(out, "valueless by exception");
```

[↑ Back to docs](std_h_docs.md)

### `base`

```
  auto display_string() const -> std::string {
    const std::filesystem::path& base = *this;
    return fmt::format(FMT_STRING("{}"), base);
```

[↑ Back to docs](std_h_docs.md)

### `basic_appender`

```

    do_format(c, specs, ctx, basic_appender<Char>(buf));
    return detail::write<Char>(ctx.out(),
```

[↑ Back to docs](std_h_docs.md)

### `basic_memory_buffer`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `basic_ostream_formatter`

```
template <typename Char>
struct formatter<std::thread::id, Char> : basic_ostream_formatter<Char> {};
FMT_END_NAMESPACE
```

[↑ Back to docs](std_h_docs.md)

### `basic_string`

```
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<...
```

[↑ Back to docs](std_h_docs.md)

### `basic_string_view`

```
      auto s = detail::get_path_string<Char>(p, path_string);
      return detail::write(ctx.out(), basic_string_view<Char>(s), specs);
    }
```

[↑ Back to docs](std_h_docs.md)

### `because`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `before`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)

### `begin`

```
  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) {
    auto it = ctx.begin(), end = ctx.end();
    if (it == end) return it;
```

[↑ Back to docs](std_h_docs.md)

### `bitset`

```
#  include <atomic>
#  include <bitset>
#  include <complex>
```

[↑ Back to docs](std_h_docs.md)

### `bogus`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `bool`

```
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    ...
```

[↑ Back to docs](std_h_docs.md)

### `buf`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `but`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)


## C

### `Char`

```

template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
```

[↑ Back to docs](std_h_docs.md)

### `Check`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `Context`

```

  template <typename FormatContext>
  auto format(const std::filesystem::path& p, FormatContext& ctx) const {
```

[↑ Back to docs](std_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](std_h_docs.md)

### `can`

```

// We can't use std::vector<bool, Allocator>::reference and
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
```

[↑ Back to docs](std_h_docs.md)

### `category`

```
    } else {
      buf.append(string_view(ec.category().name()));
      buf.push_back(':');
```

[↑ Back to docs](std_h_docs.md)

### `char`

```
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
   ...
```

[↑ Back to docs](std_h_docs.md)

### `check`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `class`

```

class path : public std::filesystem::path {
 public:
```

[↑ Back to docs](std_h_docs.md)

### `code`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `column`

```
    out = detail::write(out, ':');
    out = detail::write<char>(out, loc.column());
    out = detail::write(out, ": ");
```

[↑ Back to docs](std_h_docs.md)

### `compiler`

```
// We can't use std::vector<bool, Allocator>::reference and
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
// in parti...
```

[↑ Back to docs](std_h_docs.md)

### `complex`

```
#  include <bitset>
#  include <complex>
#  include <cstdlib>
```

[↑ Back to docs](std_h_docs.md)

### `conjunction`

```
  template <std::size_t... Is>
  static std::conjunction<
      is_formattable<std::variant_alternative_t<Is, T>, C>...>
```

[↑ Back to docs](std_h_docs.md)

### `conjunction_v`

```
    Variant, Char,
    std::enable_if_t<std::conjunction_v<
        is_variant_like<Variant>, is_variant_formattable<Variant, Char>>>> {
```

[↑ Back to docs](std_h_docs.md)

### `const`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `constexpr`

```
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
   ...
```

[↑ Back to docs](std_h_docs.md)

### `continue`

```
            from = next + 2;
            continue;
          }
```

[↑ Back to docs](std_h_docs.md)

### `convert`

```
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    ...
```

[↑ Back to docs](std_h_docs.md)

### `copy_fill_from`

```
    outer_specs.width = specs.width;
    outer_specs.copy_fill_from(specs);
    outer_specs.set_align(specs.align());
```

[↑ Back to docs](std_h_docs.md)

### `cstdlib`

```
#  include <complex>
#  include <cstdlib>
#  include <exception>
```

[↑ Back to docs](std_h_docs.md)

### `ctx`

```

  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) {
    auto it = ctx.begin(), end = ctx.end();
```

[↑ Back to docs](std_h_docs.md)

### `cxxabi`

```
// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
#  include <cxxabi.h>
```

[↑ Back to docs](std_h_docs.md)


## D

### `DEPRECATED`

```
template <typename Char>
struct formatter<std::type_info, Char  // DEPRECATED! Mixing code unit types.
                 > {
```

[↑ Back to docs](std_h_docs.md)

### `Deleter`

```

template <typename T, typename Deleter>
auto ptr(const std::unique_ptr<T, Deleter>& p) -> const void* {
```

[↑ Back to docs](std_h_docs.md)

### `data`

```
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    ...
```

[↑ Back to docs](std_h_docs.md)

### `debug_`

```
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
  char path_type_ = 0;
```

[↑ Back to docs](std_h_docs.md)

### `decltype`

```
  auto format(const std::bitset<N>& bs, FormatContext& ctx) const
      -> decltype(ctx.out()) {
    return this->write_padded(ctx, writer{bs});
```

[↑ Back to docs](std_h_docs.md)

### `declval`

```
template <typename T>
struct has_flip<T, void_t<decltype(std::declval<T>().flip())>>
    : std::true_type {};
```

[↑ Back to docs](std_h_docs.md)

### `deduce`

```
// We can't use std::vector<bool, Allocator>::reference and
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
// in parti...
```

[↑ Back to docs](std_h_docs.md)

### `define`

```
#ifndef FMT_STD_H_
#define FMT_STD_H_

```

[↑ Back to docs](std_h_docs.md)

### `defined`

```
#    if FMT_HAS_INCLUDE(<filesystem>) && \
        (!defined(FMT_CPP_LIB_FILESYSTEM) || FMT_CPP_LIB_FILESYSTEM != 0)
#      include <filesystem>
```

[↑ Back to docs](std_h_docs.md)

### `demangled_name`

```
template <typename Char, typename OutputIt>
auto write_demangled_name(OutputIt out, const std::type_info& ti) -> OutputIt {
#  ifdef FMT_HAS_ABI_CXA_D...
```

[↑ Back to docs](std_h_docs.md)

### `demangled_name_ptr`

```
  std::size_t size = 0;
  std::unique_ptr<char, void (*)(void*)> demangled_name_ptr(
      abi::__cxa_demangle(ti.name(), nullptr, &size, &status), &s...
```

[↑ Back to docs](std_h_docs.md)

### `demangled_name_view`

```

  string_view demangled_name_view;
  if (demangled_name_ptr) {
```

[↑ Back to docs](std_h_docs.md)

### `detail`

```

namespace detail {

```

[↑ Back to docs](std_h_docs.md)

### `display_string`

```
 public:
  auto display_string() const -> std::string {
    const std::filesystem::path& base = *this;
```

[↑ Back to docs](std_h_docs.md)

### `do_format`

```
  template <typename FormatContext, typename OutputIt>
  FMT_CONSTEXPR auto do_format(const std::complex<T>& c,
                               detail:...
```

[↑ Back to docs](std_h_docs.md)

### `does`

```

// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
```

[↑ Back to docs](std_h_docs.md)

### `doesn`

```
 private:
  // Functor because C++11 doesn't support generic lambdas.
  struct writer {
```

[↑ Back to docs](std_h_docs.md)

### `dynamic`

```

    detail::handle_dynamic_spec(specs.dynamic_width(), specs.width, width_ref_,
                                ctx);
```

[↑ Back to docs](std_h_docs.md)

### `dynamic_format_specs`

```
 private:
  detail::dynamic_format_specs<Char> specs_;

```

[↑ Back to docs](std_h_docs.md)

### `dynamic_precision`

```
                                  specs.width_ref, ctx);
      detail::handle_dynamic_spec(specs.dynamic_precision(), specs.precision,
               ...
```

[↑ Back to docs](std_h_docs.md)

### `dynamic_width`

```

    detail::handle_dynamic_spec(specs.dynamic_width(), specs.width, width_ref_,
                                ctx);
```

[↑ Back to docs](std_h_docs.md)


## E

### `Enable`

```

template <typename T, typename Enable = void>
struct has_flip : std::false_type {};
```

[↑ Back to docs](std_h_docs.md)

### `element`

```

// formattable element check.
template <typename T, typename C> class is_variant_formattable_ {
```

[↑ Back to docs](std_h_docs.md)

### `elif`

```
  return detail::write_bytes<Char>(out, demangled_name_view);
#  elif FMT_MSC_VERSION
  const string_view demangled_name(ti.name());
```

[↑ Back to docs](std_h_docs.md)

### `else`

```
#    define FMT_CPP_LIB_FILESYSTEM __cpp_lib_filesystem
#  else
#    define FMT_CPP_LIB_FILESYSTEM 0
```

[↑ Back to docs](std_h_docs.md)

### `enable_if`

```
struct formatter<std::optional<T>, Char,
                 std::enable_if_t<is_formattable<T, Char>::value>> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `enable_if_t`

```
struct formatter<std::optional<T>, Char,
                 std::enable_if_t<is_formattable<T, Char>::value>> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `end`

```
#      include <filesystem>
#    endif
#    if FMT_HAS_INCLUDE(<variant>)
```

[↑ Back to docs](std_h_docs.md)

### `endif`

```
#      include <filesystem>
#    endif
#    if FMT_HAS_INCLUDE(<variant>)
```

[↑ Back to docs](std_h_docs.md)

### `enum`

```
    sub.remove_prefix(i);
    if (sub.starts_with("enum ")) {
      i += 4;
```

[↑ Back to docs](std_h_docs.md)

### `error`

```
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
    return to_utf8<wchar_t>(native, to_utf8_error_policy::replace);
 ...
```

[↑ Back to docs](std_h_docs.md)

### `error_code`

```
FMT_BEGIN_NAMESPACE
template <> struct formatter<std::error_code> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `exception`

```
#  include <cstdlib>
#  include <exception>
#  include <functional>
```

[↑ Back to docs](std_h_docs.md)

### `expected`

```
#  endif
#  if FMT_CPLUSPLUS > 202002L && FMT_HAS_INCLUDE(<expected>)
#    include <expected>
```

[↑ Back to docs](std_h_docs.md)


## F

### `FMT_ASSERT`

```
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    FMT_ASSERT(valid, "invalid utf16");
  } else if constexpr (std::is_s...
```

[↑ Back to docs](std_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```
#if FMT_CPP_LIB_FILESYSTEM
FMT_BEGIN_NAMESPACE

```

[↑ Back to docs](std_h_docs.md)

### `FMT_CATCH`

```
    }
    FMT_CATCH(const std::bad_variant_access&) {
      detail::write<Char>(out, "valueless by exception");
```

[↑ Back to docs](std_h_docs.md)

### `FMT_CONSTEXPR`

```
 public:
  FMT_CONSTEXPR void set_debug_format(bool set = true) { debug_ = set; }

```

[↑ Back to docs](std_h_docs.md)

### `FMT_CONSTEXPR20`

```
  template <typename FormatContext>
  FMT_CONSTEXPR20 auto format(const std::error_code& ec,
                              FormatContext& ctx) const -...
```

[↑ Back to docs](std_h_docs.md)

### `FMT_CPLUSPLUS`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `FMT_CPP_LIB_FILESYSTEM`

```
#    if FMT_HAS_INCLUDE(<filesystem>) && \
        (!defined(FMT_CPP_LIB_FILESYSTEM) || FMT_CPP_LIB_FILESYSTEM != 0)
#      include <filesystem>
```

[↑ Back to docs](std_h_docs.md)

### `FMT_CPP_LIB_VARIANT`

```

#ifndef FMT_CPP_LIB_VARIANT
#  ifdef __cpp_lib_variant
```

[↑ Back to docs](std_h_docs.md)

### `FMT_END_NAMESPACE`

```

FMT_END_NAMESPACE
#endif  // FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `FMT_HAS_ABI_CXA_DEMANGLE`

```
#  ifndef __GABIXX_CXXABI_H__
#    define FMT_HAS_ABI_CXA_DEMANGLE
#  endif
```

[↑ Back to docs](std_h_docs.md)

### `FMT_HAS_INCLUDE`

```
#  if FMT_CPLUSPLUS >= 201703L
#    if FMT_HAS_INCLUDE(<filesystem>) && \
        (!defined(FMT_CPP_LIB_FILESYSTEM) || FMT_CPP_LIB_FILESYSTEM != 0)
```

[↑ Back to docs](std_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <atomic>
```

[↑ Back to docs](std_h_docs.md)

### `FMT_MSC_VERSION`

```
  return detail::write_bytes<Char>(out, demangled_name_view);
#  elif FMT_MSC_VERSION
  const string_view demangled_name(ti.name());
```

[↑ Back to docs](std_h_docs.md)

### `FMT_STD_H_`

```

#ifndef FMT_STD_H_
#define FMT_STD_H_
```

[↑ Back to docs](std_h_docs.md)

### `FMT_STRING`

```
    const std::filesystem::path& base = *this;
    return fmt::format(FMT_STRING("{}"), base);
  }
```

[↑ Back to docs](std_h_docs.md)

### `FMT_TRY`

```
    out = detail::write<Char>(out, "variant(");
    FMT_TRY {
      std::visit(
```

[↑ Back to docs](std_h_docs.md)

### `FMT_USE_RTTI`

```

#if FMT_USE_RTTI
namespace detail {
```

[↑ Back to docs](std_h_docs.md)

### `For`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `FormatContext`

```

  template <typename FormatContext>
  auto format(const std::filesystem::path& p, FormatContext& ctx) const {
```

[↑ Back to docs](std_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `Functor`

```
 private:
  // Functor because C++11 doesn't support generic lambdas.
  struct writer {
```

[↑ Back to docs](std_h_docs.md)

### `false`

```
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
  char path_type_ = 0;
```

[↑ Back to docs](std_h_docs.md)

### `false_type`

```

template <typename> struct is_variant_like_ : std::false_type {};
template <typename... Types>
```

[↑ Back to docs](std_h_docs.md)

### `file_name`

```
    auto out = ctx.out();
    out = detail::write(out, loc.file_name());
    out = detail::write(out, ':');
```

[↑ Back to docs](std_h_docs.md)

### `filesystem`

```
#  if FMT_CPLUSPLUS >= 201703L
#    if FMT_HAS_INCLUDE(<filesystem>) && \
        (!defined(FMT_CPP_LIB_FILESYSTEM) || FMT_CPP_LIB_FILESYSTEM != 0)
```

[↑ Back to docs](std_h_docs.md)

### `flags`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `flip`

```
template <typename T, typename Enable = void>
struct has_flip : std::false_type {};

```

[↑ Back to docs](std_h_docs.md)

### `fmt`

```
    const std::filesystem::path& base = *this;
    return fmt::format(FMT_STRING("{}"), base);
  }
```

[↑ Back to docs](std_h_docs.md)

### `for`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `format`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `format_specs`

```
 private:
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
```

[↑ Back to docs](std_h_docs.md)

### `formattable`

```
struct formatter<std::optional<T>, Char,
                 std::enable_if_t<is_formattable<T, Char>::value>> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `formatter`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `formatters`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `free`

```
  std::unique_ptr<char, void (*)(void*)> demangled_name_ptr(
      abi::__cxa_demangle(ti.name(), nullptr, &size, &status), &std::free);

```

[↑ Back to docs](std_h_docs.md)

### `from`

```
      char* to = begin + 5;  // std::
      for (char *from = to, *end = begin + demangled_name_view.size();
           from < end;) {
```

[↑ Back to docs](std_h_docs.md)

### `function_name`

```
    out = detail::write(out, ": ");
    out = detail::write(out, loc.function_name());
    return out;
```

[↑ Back to docs](std_h_docs.md)

### `functional`

```
#  include <exception>
#  include <functional>
#  include <memory>
```

[↑ Back to docs](std_h_docs.md)


## G

### `GCC`

```

// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
```

[↑ Back to docs](std_h_docs.md)

### `gabi`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `generic`

```
        !path_type_ ? p.native()
                    : p.generic_string<std::filesystem::path::value_type>();

```

[↑ Back to docs](std_h_docs.md)

### `generic_display_string`

```

  auto generic_display_string() const -> std::string {
    const std::filesystem::path& base = *this;
```

[↑ Back to docs](std_h_docs.md)

### `generic_string`

```
        !path_type_ ? p.native()
                    : p.generic_string<std::filesystem::path::value_type>();

```

[↑ Back to docs](std_h_docs.md)

### `generic_system_string`

```
  }
  auto generic_system_string() const -> std::string { return generic_string(); }
};
```

[↑ Back to docs](std_h_docs.md)

### `get`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `get_path_string`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)


## H

### `handle_dynamic_spec`

```

    detail::handle_dynamic_spec(specs.dynamic_width(), specs.width, width_ref_,
                                ctx);
```

[↑ Back to docs](std_h_docs.md)

### `has_flip`

```
template <typename T, typename Enable = void>
struct has_flip : std::false_type {};

```

[↑ Back to docs](std_h_docs.md)

### `has_to_string_view`

```
auto write_escaped_alternative(OutputIt out, const T& v) -> OutputIt {
  if constexpr (has_to_string_view<T>::value)
    return write_escaped_string<C...
```

[↑ Back to docs](std_h_docs.md)

### `has_value`

```

    if (value.has_value()) {
      out = detail::write<Char>(out, "expected(");
```

[↑ Back to docs](std_h_docs.md)


## I

### `ifdef`

```
#ifndef FMT_CPP_LIB_FILESYSTEM
#  ifdef __cpp_lib_filesystem
#    define FMT_CPP_LIB_FILESYSTEM __cpp_lib_filesystem
```

[↑ Back to docs](std_h_docs.md)

### `ifndef`

```

#ifndef FMT_STD_H_
#define FMT_STD_H_
```

[↑ Back to docs](std_h_docs.md)

### `imag`

```
      specs.set_sign(sign::plus);
      out = detail::write<Char>(out, c.imag(), specs, ctx.locale());
      if (!detail::isfinite(c.imag())) *out++ =...
```

[↑ Back to docs](std_h_docs.md)

### `implement`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)

### `implemented`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)

### `inaccurately`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `include`

```

#include "format.h"
#include "ostream.h"
```

[↑ Back to docs](std_h_docs.md)

### `incompatibility`

```

// Workaround for libc++ incompatibility with C++ standard.
// According to the Standard, `bitset::operator[] const` returns bool.
```

[↑ Back to docs](std_h_docs.md)

### `index_sequence`

```
template <typename T>
using variant_index_sequence =
    std::make_index_sequence<std::variant_size<T>::value>;
```

[↑ Back to docs](std_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](std_h_docs.md)

### `inline`

```

    // Normalization of stdlib inline namespace names.
    // libc++ inline namespaces.
```

[↑ Back to docs](std_h_docs.md)

### `instead`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `int`

```
#  ifdef FMT_HAS_ABI_CXA_DEMANGLE
  int status = 0;
  std::size_t size = 0;
```

[↑ Back to docs](std_h_docs.md)

### `invalid`

```
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    FMT_ASSERT(valid, "invalid utf16");
  } else if constexpr (std::is_s...
```

[↑ Back to docs](std_h_docs.md)

### `is_base_of`

```
    T, Char,  // DEPRECATED! Mixing code unit types.
    typename std::enable_if<std::is_base_of<std::exception, T>::value>::type> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `is_bit_reference_like`

```

template <typename T> struct is_bit_reference_like {
  static constexpr const bool value =
```

[↑ Back to docs](std_h_docs.md)

### `is_convertible`

```
  static constexpr const bool value =
      std::is_convertible<T, bool>::value &&
      std::is_nothrow_assignable<T, bool>::value && has_flip<T>::va...
```

[↑ Back to docs](std_h_docs.md)

### `is_formattable`

```
struct formatter<std::optional<T>, Char,
                 std::enable_if_t<is_formattable<T, Char>::value>> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `is_nothrow_assignable`

```
      std::is_convertible<T, bool>::value &&
      std::is_nothrow_assignable<T, bool>::value && has_flip<T>::value;
};
```

[↑ Back to docs](std_h_docs.md)

### `is_same_v`

```
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
   ...
```

[↑ Back to docs](std_h_docs.md)

### `is_variant_formattable`

```
// formattable element check.
template <typename T, typename C> class is_variant_formattable_ {
  template <std::size_t... Is>
```

[↑ Back to docs](std_h_docs.md)

### `is_variant_formattable_`

```
// formattable element check.
template <typename T, typename C> class is_variant_formattable_ {
  template <std::size_t... Is>
```

[↑ Back to docs](std_h_docs.md)

### `is_variant_like`

```

template <typename> struct is_variant_like_ : std::false_type {};
template <typename... Types>
```

[↑ Back to docs](std_h_docs.md)

### `is_variant_like_`

```

template <typename> struct is_variant_like_ : std::false_type {};
template <typename... Types>
```

[↑ Back to docs](std_h_docs.md)

### `is_void`

```
struct formatter<std::expected<T, E>, Char,
                 std::enable_if_t<(std::is_void<T>::value ||
                                   is_formatt...
```

[↑ Back to docs](std_h_docs.md)

### `isfinite`

```
      out = detail::write<Char>(out, c.imag(), specs, ctx.locale());
      if (!detail::isfinite(c.imag())) *out++ = Char(' ');
      *out++ = Char('i...
```

[↑ Back to docs](std_h_docs.md)


## L

### `lambdas`

```
 private:
  // Functor because C++11 doesn't support generic lambdas.
  struct writer {
```

[↑ Back to docs](std_h_docs.md)

### `libc`

```
    // Normalization of stdlib inline namespace names.
    // libc++ inline namespaces.
    //  std::__1::*       -> std::*
```

[↑ Back to docs](std_h_docs.md)

### `library`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `libstdc`

```
    //  std::__1::__fs::* -> std::*
    // libstdc++ inline namespaces.
    //  std::__cxx11::*             -> std::*
```

[↑ Back to docs](std_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](std_h_docs.md)

### `line`

```
    out = detail::write(out, ':');
    out = detail::write<char>(out, loc.line());
    out = detail::write(out, ':');
```

[↑ Back to docs](std_h_docs.md)

### `load`

```
      -> decltype(ctx.out()) {
    return formatter<T, Char>::format(v.load(), ctx);
  }
```

[↑ Back to docs](std_h_docs.md)

### `loc`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `locale`

```
      *out++ = Char('(');
      out = detail::write<Char>(out, c.real(), specs, ctx.locale());
      specs.set_sign(sign::plus);
```

[↑ Back to docs](std_h_docs.md)


## M

### `MSVC`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `Mixing`

```
template <typename Char>
struct formatter<std::type_info, Char  // DEPRECATED! Mixing code unit types.
                 > {
```

[↑ Back to docs](std_h_docs.md)

### `make_index_sequence`

```
using variant_index_sequence =
    std::make_index_sequence<std::variant_size<T>::value>;

```

[↑ Back to docs](std_h_docs.md)

### `marked`

```
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implemented.
#  if...
```

[↑ Back to docs](std_h_docs.md)

### `may`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `maybe_set_debug_format`

```
  template <class U>
  FMT_CONSTEXPR static auto maybe_set_debug_format(U& u, bool set)
      -> decltype(u.set_debug_format(set)) {
```

[↑ Back to docs](std_h_docs.md)

### `memory`

```
#  include <functional>
#  include <memory>
#  include <thread>
```

[↑ Back to docs](std_h_docs.md)

### `memory_buffer`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `message`

```
    if (specs_.type() == presentation_type::string) {
      buf.append(ec.message());
    } else {
```

[↑ Back to docs](std_h_docs.md)

### `monostate`

```

template <typename Char> struct formatter<std::monostate, Char> {
  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) -> const Char* {
```

[↑ Back to docs](std_h_docs.md)


## N

### `NDK`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `NUL`

```
           from < end;) {
        // This is safe, because demangled_name is NUL-terminated.
        if (from[0] == '_' && from[1] == '_') {
```

[↑ Back to docs](std_h_docs.md)

### `Normalization`

```

    // Normalization of stdlib inline namespace names.
    // libc++ inline namespaces.
```

[↑ Back to docs](std_h_docs.md)

### `name`

```

namespace detail {

```

[↑ Back to docs](std_h_docs.md)

### `names`

```

namespace detail {

```

[↑ Back to docs](std_h_docs.md)

### `namespace`

```

namespace detail {

```

[↑ Back to docs](std_h_docs.md)

### `namespaces`

```
    // Normalization of stdlib inline namespace names.
    // libc++ inline namespaces.
    //  std::__1::*       -> std::*
```

[↑ Back to docs](std_h_docs.md)

### `native`

```
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<...
```

[↑ Back to docs](std_h_docs.md)

### `nested_formatter`

```
struct formatter<std::bitset<N>, Char>
    : nested_formatter<basic_string_view<Char>, Char> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `next`

```
        if (from[0] == '_' && from[1] == '_') {
          char* next = from + 1;
          while (next < end && *next != ':') next++;
```

[↑ Back to docs](std_h_docs.md)

### `none`

```
                             '('>{};
  static constexpr basic_string_view<Char> none =
      detail::string_literal<Char, 'n', 'o', 'n', 'e'>{};
```

[↑ Back to docs](std_h_docs.md)

### `not`

```

// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
```

[↑ Back to docs](std_h_docs.md)

### `nullptr`

```
  std::unique_ptr<char, void (*)(void*)> demangled_name_ptr(
      abi::__cxa_demangle(ti.name(), nullptr, &size, &status), &std::free);

```

[↑ Back to docs](std_h_docs.md)


## O

### `OutputIt`

```

    template <typename OutputIt>
    FMT_CONSTEXPR auto operator()(OutputIt out) -> OutputIt {
```

[↑ Back to docs](std_h_docs.md)

### `older`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `operator`

```
    template <typename OutputIt>
    FMT_CONSTEXPR auto operator()(OutputIt out) -> OutputIt {
      for (auto pos = N; pos > 0; --pos) {
```

[↑ Back to docs](std_h_docs.md)

### `opt`

```
#    endif
#    if FMT_HAS_INCLUDE(<optional>)
#      include <optional>
```

[↑ Back to docs](std_h_docs.md)

### `optional`

```
#    endif
#    if FMT_HAS_INCLUDE(<optional>)
#      include <optional>
```

[↑ Back to docs](std_h_docs.md)

### `ostream`

```
#include "format.h"
#include "ostream.h"

```

[↑ Back to docs](std_h_docs.md)

### `out`

```
      auto s = detail::get_path_string<Char>(p, path_string);
      return detail::write(ctx.out(), basic_string_view<Char>(s), specs);
    }
```

[↑ Back to docs](std_h_docs.md)

### `outer_specs`

```

    auto outer_specs = format_specs();
    outer_specs.width = specs.width;
```

[↑ Back to docs](std_h_docs.md)


## P

### `PathChar`

```

template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
```

[↑ Back to docs](std_h_docs.md)

### `parse`

```

  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) {
    auto it = ctx.begin(), end = ctx.end();
```

[↑ Back to docs](std_h_docs.md)

### `parse_align`

```

    it = detail::parse_align(it, end, specs_);
    if (it == end) return it;
```

[↑ Back to docs](std_h_docs.md)

### `parse_context`

```

  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) {
    auto it = ctx.begin(), end = ctx.end();
```

[↑ Back to docs](std_h_docs.md)

### `parse_format_specs`

```
    if (ctx.begin() == ctx.end() || *ctx.begin() == '}') return ctx.begin();
    return parse_format_specs(ctx.begin(), ctx.end(), specs_, ctx,
      ...
```

[↑ Back to docs](std_h_docs.md)

### `parse_width`

```
    if ((c >= '0' && c <= '9') || c == '{')
      it = detail::parse_width(it, end, specs_, width_ref_, ctx);
    if (it != end && *it == '?') {
```

[↑ Back to docs](std_h_docs.md)

### `partial`

```
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
// in partial specialization.
template <typename BitRef, typename Char>
```

[↑ Back to docs](std_h_docs.md)

### `path`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `path_string`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `path_type_`

```
  bool debug_ = false;
  char path_type_ = 0;

```

[↑ Back to docs](std_h_docs.md)

### `plus`

```
      out = detail::write<Char>(out, c.real(), specs, ctx.locale());
      specs.set_sign(sign::plus);
      out = detail::write<Char>(out, c.imag(), ...
```

[↑ Back to docs](std_h_docs.md)

### `pos`

```
    FMT_CONSTEXPR auto operator()(OutputIt out) -> OutputIt {
      for (auto pos = N; pos > 0; --pos) {
        out = detail::write<Char>(out, bs[pos...
```

[↑ Back to docs](std_h_docs.md)

### `precision`

```
                                  specs.width_ref, ctx);
      detail::handle_dynamic_spec(specs.dynamic_precision(), specs.precision,
               ...
```

[↑ Back to docs](std_h_docs.md)

### `precision_ref`

```
      detail::handle_dynamic_spec(specs.dynamic_precision(), specs.precision,
                                  specs.precision_ref, ctx);
    }
```

[↑ Back to docs](std_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](std_h_docs.md)

### `presentation_type`

```
    if (it != end && *it == 's') {
      specs_.set_type(presentation_type::string);
      ++it;
```

[↑ Back to docs](std_h_docs.md)

### `private`

```
template <typename Char> struct formatter<std::filesystem::path, Char> {
 private:
  format_specs specs_;
```

[↑ Back to docs](std_h_docs.md)

### `ptr`

```
  std::size_t size = 0;
  std::unique_ptr<char, void (*)(void*)> demangled_name_ptr(
      abi::__cxa_demangle(ti.name(), nullptr, &size, &status), &s...
```

[↑ Back to docs](std_h_docs.md)

### `public`

```

 public:
  FMT_CONSTEXPR void set_debug_format(bool set = true) { debug_ = set; }
```

[↑ Back to docs](std_h_docs.md)

### `push_back`

```
      buf.append(string_view(ec.category().name()));
      buf.push_back(':');
      detail::write<char>(appender(buf), ec.value());
```

[↑ Back to docs](std_h_docs.md)


## Q

### `quoted`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)


## R

### `real`

```
      -> OutputIt {
    if (c.real() != 0) {
      *out++ = Char('(');
```

[↑ Back to docs](std_h_docs.md)

### `ref`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](std_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](std_h_docs.md)

### `reference`

```

template <typename T> struct is_bit_reference_like {
  static constexpr const bool value =
```

[↑ Back to docs](std_h_docs.md)

### `reference_wrapper`

```
template <typename T, typename Char>
struct formatter<std::reference_wrapper<T>, Char,
                 enable_if_t<is_formattable<remove_cvref_t<T>, ...
```

[↑ Back to docs](std_h_docs.md)

### `remove_cvref_t`

```
struct formatter<std::reference_wrapper<T>, Char,
                 enable_if_t<is_formattable<remove_cvref_t<T>, Char>::value>>
    : formatter<remove...
```

[↑ Back to docs](std_h_docs.md)

### `remove_prefix`

```
    auto sub = demangled_name;
    sub.remove_prefix(i);
    if (sub.starts_with("enum ")) {
```

[↑ Back to docs](std_h_docs.md)

### `replace`

```
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
    return to_utf8<wchar_t>(native, to_utf8_error_policy::replace);
 ...
```

[↑ Back to docs](std_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](std_h_docs.md)

### `return`

```
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
    return to_utf8<wchar_t>(native, to_utf8_error_policy::replace);
 ...
```

[↑ Back to docs](std_h_docs.md)

### `returns`

```
// Workaround for libc++ incompatibility with C++ standard.
// According to the Standard, `bitset::operator[] const` returns bool.
template <typename ...
```

[↑ Back to docs](std_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](std_h_docs.md)


## S

### `Standard`

```
// Workaround for libc++ incompatibility with C++ standard.
// According to the Standard, `bitset::operator[] const` returns bool.
template <typename ...
```

[↑ Back to docs](std_h_docs.md)

### `safe`

```
           from < end;) {
        // This is safe, because demangled_name is NUL-terminated.
        if (from[0] == '_' && from[1] == '_') {
```

[↑ Back to docs](std_h_docs.md)

### `set`

```
#  include <atomic>
#  include <bitset>
#  include <complex>
```

[↑ Back to docs](std_h_docs.md)

### `set_align`

```
    outer_specs.copy_fill_from(specs);
    outer_specs.set_align(specs.align());

```

[↑ Back to docs](std_h_docs.md)

### `set_debug_format`

```
 public:
  FMT_CONSTEXPR void set_debug_format(bool set = true) { debug_ = set; }

```

[↑ Back to docs](std_h_docs.md)

### `set_fill`

```
    specs.width = 0;
    specs.set_fill({});
    specs.set_align(align::none);
```

[↑ Back to docs](std_h_docs.md)

### `set_sign`

```
      out = detail::write<Char>(out, c.real(), specs, ctx.locale());
      specs.set_sign(sign::plus);
      out = detail::write<Char>(out, c.imag(), ...
```

[↑ Back to docs](std_h_docs.md)

### `set_type`

```
    if (it != end && *it == 's') {
      specs_.set_type(presentation_type::string);
      ++it;
```

[↑ Back to docs](std_h_docs.md)

### `shared_ptr`

```
}
template <typename T> auto ptr(const std::shared_ptr<T>& p) -> const void* {
  return p.get();
```

[↑ Back to docs](std_h_docs.md)

### `sign`

```
      }
      demangled_name_view = {begin, detail::to_unsigned(to - begin)};
    }
```

[↑ Back to docs](std_h_docs.md)

### `size`

```
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    ...
```

[↑ Back to docs](std_h_docs.md)

### `size_t`

```
FMT_BEGIN_NAMESPACE
template <std::size_t N, typename Char>
struct formatter<std::bitset<N>, Char>
```

[↑ Back to docs](std_h_docs.md)

### `some`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `source_location`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `specialization`

```
// std::bitset<N>::reference because the compiler can't deduce Allocator and N
// in partial specialization.
template <typename BitRef, typename Char>
```

[↑ Back to docs](std_h_docs.md)

### `specs`

```
 private:
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
```

[↑ Back to docs](std_h_docs.md)

### `specs_`

```
 private:
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
```

[↑ Back to docs](std_h_docs.md)

### `standard`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `starts_with`

```
    //  std::filesystem::__cxx11::* -> std::filesystem::*
    if (demangled_name_view.starts_with("std::")) {
      char* begin = demangled_name_ptr.g...
```

[↑ Back to docs](std_h_docs.md)

### `static`

```
  formatter<T, Char> underlying_;
  static constexpr basic_string_view<Char> optional =
      detail::string_literal<Char, 'o', 'p', 't', 'i', 'o', 'n...
```

[↑ Back to docs](std_h_docs.md)

### `status`

```
#  ifdef FMT_HAS_ABI_CXA_DEMANGLE
  int status = 0;
  std::size_t size = 0;
```

[↑ Back to docs](std_h_docs.md)

### `std`

```
#  include <complex>
#  include <cstdlib>
#  include <exception>
```

[↑ Back to docs](std_h_docs.md)

### `stdlib`

```
#  include <complex>
#  include <cstdlib>
#  include <exception>
```

[↑ Back to docs](std_h_docs.md)

### `str`

```
#include "format.h"
#include "ostream.h"

```

[↑ Back to docs](std_h_docs.md)

### `string`

```
template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
                     const std::basic_string<PathChar...
```

[↑ Back to docs](std_h_docs.md)

### `string_literal`

```
  static constexpr basic_string_view<Char> optional =
      detail::string_literal<Char, 'o', 'p', 't', 'i', 'o', 'n', 'a', 'l',
                     ...
```

[↑ Back to docs](std_h_docs.md)

### `string_view`

```
      auto s = detail::get_path_string<Char>(p, path_string);
      return detail::write(ctx.out(), basic_string_view<Char>(s), specs);
    }
```

[↑ Back to docs](std_h_docs.md)

### `struct`

```

template <typename Char> struct formatter<std::filesystem::path, Char> {
 private:
```

[↑ Back to docs](std_h_docs.md)

### `sub`

```
  for (std::size_t i = 0; i < demangled_name.size(); ++i) {
    auto sub = demangled_name;
    sub.remove_prefix(i);
```

[↑ Back to docs](std_h_docs.md)

### `support`

```

// GCC 4 does not support FMT_HAS_INCLUDE.
#if FMT_HAS_INCLUDE(<cxxabi.h>) || defined(__GLIBCXX__)
```

[↑ Back to docs](std_h_docs.md)

### `suppress`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `system_string`

```
  }
  auto system_string() const -> std::string { return string(); }

```

[↑ Back to docs](std_h_docs.md)


## T

### `T`

```

#ifndef FMT_STD_H_
#define FMT_STD_H_
```

[↑ Back to docs](std_h_docs.md)

### `This`

```
           from < end;) {
        // This is safe, because demangled_name is NUL-terminated.
        if (from[0] == '_' && from[1] == '_') {
```

[↑ Back to docs](std_h_docs.md)

### `Types`

```
template <typename> struct is_variant_like_ : std::false_type {};
template <typename... Types>
struct is_variant_like_<std::variant<Types...>> : std::...
```

[↑ Back to docs](std_h_docs.md)

### `template`

```

template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
```

[↑ Back to docs](std_h_docs.md)

### `terminated`

```
           from < end;) {
        // This is safe, because demangled_name is NUL-terminated.
        if (from[0] == '_' && from[1] == '_') {
```

[↑ Back to docs](std_h_docs.md)

### `test`

```

#ifdef __cpp_lib_atomic_flag_test
template <typename Char>
```

[↑ Back to docs](std_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](std_h_docs.md)

### `this`

```
  auto display_string() const -> std::string {
    const std::filesystem::path& base = *this;
    return fmt::format(FMT_STRING("{}"), base);
```

[↑ Back to docs](std_h_docs.md)

### `thread`

```
#  include <memory>
#  include <thread>
#  include <type_traits>
```

[↑ Back to docs](std_h_docs.md)

### `to_ascii`

```
    }
    if (it != end && (*it == 'g')) path_type_ = detail::to_ascii(*it++);
    return it;
```

[↑ Back to docs](std_h_docs.md)

### `to_string_view`

```
auto write_escaped_alternative(OutputIt out, const T& v) -> OutputIt {
  if constexpr (has_to_string_view<T>::value)
    return write_escaped_string<C...
```

[↑ Back to docs](std_h_docs.md)

### `to_unsigned`

```
      }
      demangled_name_view = {begin, detail::to_unsigned(to - begin)};
    }
```

[↑ Back to docs](std_h_docs.md)

### `to_utf8`

```
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
    return to_utf8<wchar_t>(native, to_utf8_error_policy::replace);
 ...
```

[↑ Back to docs](std_h_docs.md)

### `to_utf8_error_policy`

```
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
    return to_utf8<wchar_t>(native, to_utf8_error_policy::replace);
 ...
```

[↑ Back to docs](std_h_docs.md)

### `true`

```
 public:
  FMT_CONSTEXPR void set_debug_format(bool set = true) { debug_ = set; }

```

[↑ Back to docs](std_h_docs.md)

### `true_type`

```
template <typename... Types>
struct is_variant_like_<std::variant<Types...>> : std::true_type {};

```

[↑ Back to docs](std_h_docs.md)

### `type`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)

### `type_constant`

```
    return parse_format_specs(ctx.begin(), ctx.end(), specs_, ctx,
                              detail::type_constant<T, Char>::value);
  }
```

[↑ Back to docs](std_h_docs.md)

### `type_info`

```
template <typename Char, typename OutputIt>
auto write_demangled_name(OutputIt out, const std::type_info& ti) -> OutputIt {
#  ifdef FMT_HAS_ABI_CXA_D...
```

[↑ Back to docs](std_h_docs.md)

### `type_traits`

```
#  include <thread>
#  include <type_traits>
#  include <typeinfo>
```

[↑ Back to docs](std_h_docs.md)

### `typeid`

```
    if (with_typename_) {
      out = detail::write_demangled_name<Char>(out, typeid(ex));
      *out++ = ':';
```

[↑ Back to docs](std_h_docs.md)

### `typeinfo`

```
#  include <type_traits>
#  include <typeinfo>
#  include <utility>
```

[↑ Back to docs](std_h_docs.md)

### `typename`

```

template <typename Char, typename PathChar>
auto get_path_string(const std::filesystem::path& p,
```

[↑ Back to docs](std_h_docs.md)

### `types`

```
// Formatting library for C++ - formatters for standard library types
//
```

[↑ Back to docs](std_h_docs.md)


## U

### `U`

```

#ifndef FMT_MODULE
#  include <atomic>
```

[↑ Back to docs](std_h_docs.md)

### `Use`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `underlying_`

```
 private:
  formatter<T, Char> underlying_;
  static constexpr basic_string_view<Char> optional =
```

[↑ Back to docs](std_h_docs.md)

### `unexpected`

```
    } else {
      out = detail::write<Char>(out, "unexpected(");
      out = detail::write_escaped_alternative<Char>(out, value.error());
```

[↑ Back to docs](std_h_docs.md)

### `union`

```
    }
    if (sub.starts_with("class ") || sub.starts_with("union ")) {
      i += 5;
```

[↑ Back to docs](std_h_docs.md)

### `unique_ptr`

```
  std::size_t size = 0;
  std::unique_ptr<char, void (*)(void*)> demangled_name_ptr(
      abi::__cxa_demangle(ti.name(), nullptr, &size, &status), &s...
```

[↑ Back to docs](std_h_docs.md)

### `unit`

```
template <typename Char>
struct formatter<std::type_info, Char  // DEPRECATED! Mixing code unit types.
                 > {
```

[↑ Back to docs](std_h_docs.md)

### `use`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `using`

```
template <typename T>
using variant_index_sequence =
    std::make_index_sequence<std::variant_size<T>::value>;
```

[↑ Back to docs](std_h_docs.md)

### `utf16`

```
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    FMT_ASSERT(valid, "invalid utf16");
  } else if constexpr (std::is_s...
```

[↑ Back to docs](std_h_docs.md)

### `utility`

```
#  include <typeinfo>
#  include <utility>
#  include <vector>
```

[↑ Back to docs](std_h_docs.md)


## V

### `Variant`

```

template <typename Variant, typename Char>
struct formatter<
```

[↑ Back to docs](std_h_docs.md)

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](std_h_docs.md)

### `valid`

```
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::convert(quoted, {buf.data(), buf.size()});
    ...
```

[↑ Back to docs](std_h_docs.md)

### `value`

```
  } else if constexpr (std::is_same_v<Char, PathChar>) {
    write_escaped_string<std::filesystem::path::value_type>(
        std::back_inserter(quote...
```

[↑ Back to docs](std_h_docs.md)

### `value_type`

```
  } else if constexpr (std::is_same_v<Char, PathChar>) {
    write_escaped_string<std::filesystem::path::value_type>(
        std::back_inserter(quote...
```

[↑ Back to docs](std_h_docs.md)

### `valueless`

```
    FMT_CATCH(const std::bad_variant_access&) {
      detail::write<Char>(out, "valueless by exception");
    }
```

[↑ Back to docs](std_h_docs.md)

### `variant`

```
#    endif
#    if FMT_HAS_INCLUDE(<variant>)
#      include <variant>
```

[↑ Back to docs](std_h_docs.md)

### `variant_alternative_t`

```
  static std::conjunction<
      is_formattable<std::variant_alternative_t<Is, T>, C>...>
      check(std::index_sequence<Is...>);
```

[↑ Back to docs](std_h_docs.md)

### `variant_index_sequence`

```
template <typename T>
using variant_index_sequence =
    std::make_index_sequence<std::variant_size<T>::value>;
```

[↑ Back to docs](std_h_docs.md)

### `variant_size`

```
using variant_index_sequence =
    std::make_index_sequence<std::variant_size<T>::value>;

```

[↑ Back to docs](std_h_docs.md)

### `vector`

```
#  include <utility>
#  include <vector>

```

[↑ Back to docs](std_h_docs.md)

### `version`

```
#  endif
// Use > instead of >= in the version check because <source_location> may be
// available after C++17 but before C++20 is marked as implement...
```

[↑ Back to docs](std_h_docs.md)

### `versions`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)

### `visit`

```
    FMT_TRY {
      std::visit(
          [&](const auto& v) {
```

[↑ Back to docs](std_h_docs.md)

### `void`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `void_t`

```
template <typename T>
struct has_flip<T, void_t<decltype(std::declval<T>().flip())>>
    : std::true_type {};
```

[↑ Back to docs](std_h_docs.md)


## W

### `Workaround`

```

// Workaround for libc++ incompatibility with C++ standard.
// According to the Standard, `bitset::operator[] const` returns bool.
```

[↑ Back to docs](std_h_docs.md)

### `warning`

```

// Check FMT_CPLUSPLUS to suppress a bogus warning in MSVC.
#  if FMT_CPLUSPLUS >= 201703L
```

[↑ Back to docs](std_h_docs.md)

### `wchar_t`

```
                     const std::basic_string<PathChar>& native) {
  if constexpr (std::is_same_v<Char, char> && std::is_same_v<PathChar, wchar_t>)
   ...
```

[↑ Back to docs](std_h_docs.md)

### `what`

```
#endif
    return detail::write_bytes<Char>(out, string_view(ex.what()));
  }
```

[↑ Back to docs](std_h_docs.md)

### `while`

```
          char* next = from + 1;
          while (next < end && *next != ':') next++;
          if (next[0] == ':' && next[1] == ':') {
```

[↑ Back to docs](std_h_docs.md)

### `width`

```
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
```

[↑ Back to docs](std_h_docs.md)

### `width_ref`

```
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
```

[↑ Back to docs](std_h_docs.md)

### `width_ref_`

```
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
  bool debug_ = false;
```

[↑ Back to docs](std_h_docs.md)

### `with`

```
#  include <cxxabi.h>
// Android NDK with gabi++ library on some architectures does not implement
// abi::__cxa_demangle().
```

[↑ Back to docs](std_h_docs.md)

### `with_typename_`

```
 private:
  bool with_typename_ = false;

```

[↑ Back to docs](std_h_docs.md)

### `write`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `write_bytes`

```
  }
  return detail::write_bytes<Char>(out, demangled_name_view);
#  elif FMT_MSC_VERSION
```

[↑ Back to docs](std_h_docs.md)

### `write_demangled_name`

```
template <typename Char, typename OutputIt>
auto write_demangled_name(OutputIt out, const std::type_info& ti) -> OutputIt {
#  ifdef FMT_HAS_ABI_CXA_D...
```

[↑ Back to docs](std_h_docs.md)

### `write_escaped_alternative`

```
template <typename Char, typename OutputIt, typename T>
auto write_escaped_alternative(OutputIt out, const T& v) -> OutputIt {
  if constexpr (has_to_...
```

[↑ Back to docs](std_h_docs.md)

### `write_escaped_char`

```
    return write_escaped_string<Char>(out, detail::to_string_view(v));
  if constexpr (std::is_same_v<T, Char>) return write_escaped_char(out, v);
  r...
```

[↑ Back to docs](std_h_docs.md)

### `write_escaped_path`

```
template <typename Char, typename PathChar>
void write_escaped_path(basic_memory_buffer<Char>& quoted,
                        const std::filesystem::...
```

[↑ Back to docs](std_h_docs.md)

### `write_escaped_string`

```
    auto buf = basic_memory_buffer<wchar_t>();
    write_escaped_string<wchar_t>(std::back_inserter(buf), native);
    bool valid = to_utf8<wchar_t>::...
```

[↑ Back to docs](std_h_docs.md)

### `write_padded`

```
      -> decltype(ctx.out()) {
    return this->write_padded(ctx, writer{bs});
  }
```

[↑ Back to docs](std_h_docs.md)

### `writer`

```
  // Functor because C++11 doesn't support generic lambdas.
  struct writer {
    const std::bitset<N>& bs;
```

[↑ Back to docs](std_h_docs.md)


## X

### `Xcode`

```

// For older Xcode versions, __cpp_lib_xxx flags are inaccurately defined.
#ifndef FMT_CPP_LIB_FILESYSTEM
```

[↑ Back to docs](std_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](std_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
