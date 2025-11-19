# Keywords Index: printf.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/printf.h`
**Total Keywords:** 392

---


## A

### `All`

```
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](printf_h_docs.md)

### `about`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `according`

```
/**
 * Formats `args` according to specifications in `fmt` and returns the result
 * as as string.
```

[↑ Back to docs](printf_h_docs.md)

### `advance_to`

```
  auto out() -> basic_appender<Char> { return out_; }
  void advance_to(basic_appender<Char>) {}

```

[↑ Back to docs](printf_h_docs.md)

### `again`

```
        // Nonzero value means that we parsed width and don't need to
        // parse it or flags again, so return now.
        if (value == -1) repo...
```

[↑ Back to docs](printf_h_docs.md)

### `algorithm`

```
#ifndef FMT_MODULE
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
```

[↑ Back to docs](printf_h_docs.md)

### `align`

```
// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
class printf_width_handler {
```

[↑ Back to docs](printf_h_docs.md)

### `alignment`

```
// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
class printf_width_handler {
```

[↑ Back to docs](printf_h_docs.md)

### `also`

```
      } else {
        // Ignore '0' flag for non-numeric types or if '-' flag is also present.
        specs.set_fill(' ');
```

[↑ Back to docs](printf_h_docs.md)

### `alt`

```
    s.set_sign(sign::none);
    s.clear_alt();
    s.set_fill(' ');  // Ignore '0' flag for char types.
```

[↑ Back to docs](printf_h_docs.md)

### `and`

```
// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
template <bool IsSigned> struct int_checker...
```

[↑ Back to docs](printf_h_docs.md)

### `answer`

```
 *
 *     std::string message = fmt::sprintf("The answer is %d", 42);
 */
```

[↑ Back to docs](printf_h_docs.md)

### `appropriate`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `are`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `arg`

```
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;

```

[↑ Back to docs](printf_h_docs.md)

### `arg_`

```

template <typename T, typename Context> class arg_converter {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `arg_converter`

```

template <typename T, typename Context> class arg_converter {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `arg_formatter`

```
// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
template <typename Char>
```

[↑ Back to docs](printf_h_docs.md)

### `arg_index`

```
                  GetArg get_arg) -> int {
  int arg_index = -1;
  Char c = *it;
```

[↑ Back to docs](printf_h_docs.md)

### `args`

```
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;

```

[↑ Back to docs](printf_h_docs.md)

### `args_`

```
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;

```

[↑ Back to docs](printf_h_docs.md)

### `argument`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `arguments`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `auto`

```

  auto out() -> basic_appender<Char> { return out_; }
  void advance_to(basic_appender<Char>) {}
```

[↑ Back to docs](printf_h_docs.md)

### `avoid`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)


## B

### `base`

```
// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
template <typename Char>
```

[↑ Back to docs](printf_h_docs.md)

### `basic_appender`

```
 private:
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;
```

[↑ Back to docs](printf_h_docs.md)

### `basic_format_arg`

```
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;

```

[↑ Back to docs](printf_h_docs.md)

### `basic_format_args`

```
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;

```

[↑ Back to docs](printf_h_docs.md)

### `basic_memory_buffer`

```
    -> std::basic_string<Char> {
  auto buf = basic_memory_buffer<Char>();
  detail::vprintf(buf, fmt, args);
```

[↑ Back to docs](printf_h_docs.md)

### `basic_printf_context`

```

template <typename Char> class basic_printf_context {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `basic_string`

```

  void operator()(basic_string_view<Char> value) { write(value); }

```

[↑ Back to docs](printf_h_docs.md)

### `basic_string_view`

```

  void operator()(basic_string_view<Char> value) { write(value); }

```

[↑ Back to docs](printf_h_docs.md)

### `because`

```
      //   std::printf("%lld", -42);  // prints "4294967254"
      // but we don't have to do the same because it's a UB.
      if (is_signed)
```

[↑ Back to docs](printf_h_docs.md)

### `begin`

```

  const Char* start = parse_ctx.begin();
  const Char* end = parse_ctx.end();
```

[↑ Back to docs](printf_h_docs.md)

### `big`

```
    if (!int_checker<std::numeric_limits<T>::is_signed>::fits_in_int(value))
      report_error("number is too big");
    return (std::max)(static_cas...
```

[↑ Back to docs](printf_h_docs.md)

### `bool`

```
// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR au...
```

[↑ Back to docs](printf_h_docs.md)

### `bool_set`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `break`

```
    switch (*it) {
    case '-': specs.set_align(align::left); break;
    case '+': specs.set_sign(sign::plus); break;
```

[↑ Back to docs](printf_h_docs.md)

### `buf`

```
template <typename Char, typename Context>
void vprintf(buffer<Char>& buf, basic_string_view<Char> format,
             basic_format_args<Context> arg...
```

[↑ Back to docs](printf_h_docs.md)

### `buffer`

```
template <typename Char, typename Context>
void vprintf(buffer<Char>& buf, basic_string_view<Char> format,
             basic_format_args<Context> arg...
```

[↑ Back to docs](printf_h_docs.md)

### `bug`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `builtin_types`

```
  template <typename T> using formatter_type = printf_formatter<T>;
  enum { builtin_types = 1 };

```

[↑ Back to docs](printf_h_docs.md)

### `but`

```
      //   std::printf("%lld", -42);  // prints "4294967254"
      // but we don't have to do the same because it's a UB.
      if (is_signed)
```

[↑ Back to docs](printf_h_docs.md)


## C

### `Char`

```

template <typename Char> class basic_printf_context {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `Checks`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `Constructs`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `Context`

```

template <typename T, typename Context> class arg_converter {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `Converts`

```

// Converts an integer argument to T for printf, if T is an integral type.
// If T is void, the argument is converted to corresponding signed or unsi...
```

[↑ Back to docs](printf_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](printf_h_docs.md)

### `can`

```
/// Constructs an `format_arg_store` object that contains references to
/// arguments and can be implicitly converted to `printf_args`.
template <type...
```

[↑ Back to docs](printf_h_docs.md)

### `case`

```
    switch (*it) {
    case '-': specs.set_align(align::left); break;
    case '+': specs.set_sign(sign::plus); break;
```

[↑ Back to docs](printf_h_docs.md)

### `casts`

```
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra casts are used to silence warnings.
      using unsigned_type = typename mak...
```

[↑ Back to docs](printf_h_docs.md)

### `char`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `char_converter`

```
// Converts an integer argument to char for printf.
template <typename Context> class char_converter {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `char_set`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `char_t`

```
  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
                "Unsupported code unit type...
```

[↑ Back to docs](printf_h_docs.md)

### `char_type`

```
 public:
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
```

[↑ Back to docs](printf_h_docs.md)

### `check_arg_id`

```
    else
      parse_ctx.check_arg_id(--arg_index);
    return detail::get_arg(context, arg_index);
```

[↑ Back to docs](printf_h_docs.md)

### `chr`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `class`

```

template <typename Char> class basic_printf_context {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `clear_alt`

```
    s.set_sign(sign::none);
    s.clear_alt();
    s.set_fill(' ');  // Ignore '0' flag for char types.
```

[↑ Back to docs](printf_h_docs.md)

### `code`

```
                    std::is_same<Char, wchar_t>::value,
                "Unsupported code unit type.");

```

[↑ Back to docs](printf_h_docs.md)

### `comparing`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `compile`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `compiler`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `conditional_t`

```
    bool is_signed = type_ == 'd' || type_ == 'i';
    using target_type = conditional_t<std::is_same<T, void>::value, U, T>;
    if (const_check(size...
```

[↑ Back to docs](printf_h_docs.md)

### `const`

```

  auto arg(int id) const -> basic_format_arg<basic_printf_context> {
    return args_.get(id);
```

[↑ Back to docs](printf_h_docs.md)

### `const_check`

```
    using target_type = conditional_t<std::is_same<T, void>::value, U, T>;
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra c...
```

[↑ Back to docs](printf_h_docs.md)

### `constexpr`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `contains`

```

/// Constructs an `format_arg_store` object that contains references to
/// arguments and can be implicitly converted to `printf_args`.
```

[↑ Back to docs](printf_h_docs.md)

### `context`

```

template <typename Char> class basic_printf_context {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `context_`

```
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
```

[↑ Back to docs](printf_h_docs.md)

### `context_type`

```
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
```

[↑ Back to docs](printf_h_docs.md)

### `continue`

```
      start = ++it;
      continue;
    }
```

[↑ Back to docs](printf_h_docs.md)

### `conversion`

```
  template <typename U, FMT_ENABLE_IF(!std::is_integral<U>::value)>
  void operator()(U) {}  // No conversion needed for non-integral types.
};
```

[↑ Back to docs](printf_h_docs.md)

### `convert`

```

template <typename T, typename Context> class arg_converter {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `convert_arg`

```
template <typename T, typename Context, typename Char>
void convert_arg(basic_format_arg<Context>& arg, Char type) {
  arg.visit(arg_converter<T, Cont...
```

[↑ Back to docs](printf_h_docs.md)

### `converted`

```
// Converts an integer argument to T for printf, if T is an integral type.
// If T is void, the argument is converted to corresponding signed or unsig...
```

[↑ Back to docs](printf_h_docs.md)

### `corresponding`

```
// Converts an integer argument to T for printf, if T is an integral type.
// If T is void, the argument is converted to corresponding signed or unsig...
```

[↑ Back to docs](printf_h_docs.md)

### `cstring_set`

```
  case 'c': return in(t, integral_set) ? pt::chr : pt::none;
  case 's': return in(t, string_set | cstring_set) ? pt::string : pt::none;
  case 'p': r...
```

[↑ Back to docs](printf_h_docs.md)

### `cstring_type`

```
    }
    if (specs.precision >= 0 && arg.type() == type::cstring_type) {
      auto str = arg.visit(get_cstring<Char>());
```

[↑ Back to docs](printf_h_docs.md)

### `ctx`

```
  printf_arg_formatter(basic_appender<Char> iter, format_specs& s,
                       context_type& ctx)
      : base(make_arg_formatter(iter, s))...
```

[↑ Back to docs](printf_h_docs.md)


## D

### `Don`

```
 *
 *     fmt::fprintf(stderr, "Don't %s!", "panic");
 */
```

[↑ Back to docs](printf_h_docs.md)

### `data`

```
  detail::vprintf(buf, fmt, args);
  return {buf.data(), buf.size()};
}
```

[↑ Back to docs](printf_h_docs.md)

### `dec`

```
  switch (c) {
  case 'd': return in(t, integral_set) ? pt::dec : pt::none;
  case 'o': return in(t, integral_set) ? pt::oct : pt::none;
```

[↑ Back to docs](printf_h_docs.md)

### `decltype`

```
inline auto make_printf_args(T&... args)
    -> decltype(fmt::make_format_args<basic_printf_context<Char>>(args...)) {
  return fmt::make_format_args<...
```

[↑ Back to docs](printf_h_docs.md)

### `default`

```
    case '#': specs.set_alt(); break;
    default:  return;
    }
```

[↑ Back to docs](printf_h_docs.md)

### `define`

```
#ifndef FMT_PRINTF_H_
#define FMT_PRINTF_H_

```

[↑ Back to docs](printf_h_docs.md)

### `delete`

```
template <typename T> struct printf_formatter {
  printf_formatter() = delete;
};
```

[↑ Back to docs](printf_h_docs.md)

### `depending`

```
// If T is void, the argument is converted to corresponding signed or unsigned
// type depending on the type specifier: 'd' and 'i' - signed, other -
...
```

[↑ Back to docs](printf_h_docs.md)

### `detail`

```

  auto locale() -> detail::locale_ref { return {}; }

```

[↑ Back to docs](printf_h_docs.md)

### `doesn`

```
    } else {
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
```

[↑ Back to docs](printf_h_docs.md)

### `don`

```
      //   std::printf("%lld", -42);  // prints "4294967254"
      // but we don't have to do the same because it's a UB.
      if (is_signed)
```

[↑ Back to docs](printf_h_docs.md)

### `double`

```
    case 'L':
      // printf produces garbage when 'L' is omitted for long double, no
      // need to do the same.
```

[↑ Back to docs](printf_h_docs.md)


## E

### `Elapsed`

```
 *
 *   fmt::printf("Elapsed time: %.2f seconds", 1.23);
 */
```

[↑ Back to docs](printf_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](printf_h_docs.md)

### `Extra`

```
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra casts are used to silence warnings.
      using unsigned_type = typename mak...
```

[↑ Back to docs](printf_h_docs.md)

### `else`

```
        arg_ = static_cast<int>(static_cast<target_type>(value));
      else
        arg_ = static_cast<unsigned>(static_cast<unsigned_type>(value));
```

[↑ Back to docs](printf_h_docs.md)

### `end`

```
#  include <limits>     // std::numeric_limits
#endif

```

[↑ Back to docs](printf_h_docs.md)

### `endif`

```
#  include <limits>     // std::numeric_limits
#endif

```

[↑ Back to docs](printf_h_docs.md)

### `enum`

```
  template <typename T> using formatter_type = printf_formatter<T>;
  enum { builtin_types = 1 };

```

[↑ Back to docs](printf_h_docs.md)

### `exp`

```
 public:
  explicit char_converter(basic_format_arg<Context>& arg) : arg_(arg) {}

```

[↑ Back to docs](printf_h_docs.md)

### `explicit`

```
 public:
  explicit char_converter(basic_format_arg<Context>& arg) : arg_(arg) {}

```

[↑ Back to docs](printf_h_docs.md)

### `extend`

```
    } else {
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
```

[↑ Back to docs](printf_h_docs.md)


## F

### `FILE`

```
template <typename Char>
inline auto vfprintf(std::FILE* f, basic_string_view<Char> fmt,
                     typename vprintf_args<Char>::type args) ...
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_BEGIN_EXPORT`

```
FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT

```

[↑ Back to docs](printf_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_CONSTEXPR`

```
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR auto find(Ptr first, Ptr last, T value, Ptr& out) -> bool {
  for (out...
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_DEPRECATED`

```
template <typename Char>
FMT_DEPRECATED inline auto vprintf(basic_string_view<Char> fmt,
                                   typename vprintf_args<Char...
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_ENABLE_IF`

```
struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
  auto operator()(T value) -> int {
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](printf_h_docs.md)

### `FMT_FALLTHROUGH`

```
  case 'o': return in(t, integral_set) ? pt::oct : pt::none;
  case 'X': upper = true; FMT_FALLTHROUGH;
  case 'x': return in(t, integral_set) ? pt::h...
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <algorithm>  // std::max
```

[↑ Back to docs](printf_h_docs.md)

### `FMT_PRINTF_H_`

```

#ifndef FMT_PRINTF_H_
#define FMT_PRINTF_H_
```

[↑ Back to docs](printf_h_docs.md)

### `For`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `Format`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `Formats`

```
/**
 * Formats `args` according to specifications in `fmt` and returns the result
 * as as string.
```

[↑ Back to docs](printf_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `fails`

```
  void operator()(T value) {
    // MSVC2013 fails to compile separate overloads for bool and Char so use
    // std::is_same instead.
```

[↑ Back to docs](printf_h_docs.md)

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](printf_h_docs.md)

### `fill_unit`

```
    if (specs.alt() && arg.visit(is_zero_int())) specs.clear_alt();
    if (specs.fill_unit<Char>() == '0') {
      if (is_arithmetic_type(arg.type())...
```

[↑ Back to docs](printf_h_docs.md)

### `find`

```
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR auto find(Ptr first, Ptr last, T value, Ptr& out) -> bool {
  for (out...
```

[↑ Back to docs](printf_h_docs.md)

### `first`

```
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR auto find(Ptr first, Ptr last, T value, Ptr& out) -> bool {
  for (out...
```

[↑ Back to docs](printf_h_docs.md)

### `fits`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `fits_in_int`

```
template <bool IsSigned> struct int_checker {
  template <typename T> static auto fits_in_int(T value) -> bool {
    unsigned max = to_unsigned(max_va...
```

[↑ Back to docs](printf_h_docs.md)

### `fixed`

```
  case 'F': upper = true; FMT_FALLTHROUGH;
  case 'f': return in(t, float_set) ? pt::fixed : pt::none;
  case 'G': upper = true; FMT_FALLTHROUGH;
```

[↑ Back to docs](printf_h_docs.md)

### `flag`

```
    s.clear_alt();
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
```

[↑ Back to docs](printf_h_docs.md)

### `flags`

```
template <typename Char>
void parse_flags(format_specs& specs, const Char*& it, const Char* end) {
  for (; it != end; ++it) {
```

[↑ Back to docs](printf_h_docs.md)

### `float_set`

```
  case 'E': upper = true; FMT_FALLTHROUGH;
  case 'e': return in(t, float_set) ? pt::exp : pt::none;
  case 'F': upper = true; FMT_FALLTHROUGH;
```

[↑ Back to docs](printf_h_docs.md)

### `fmt`

```
inline auto make_printf_args(T&... args)
    -> decltype(fmt::make_format_args<basic_printf_context<Char>>(args...)) {
  return fmt::make_format_args<...
```

[↑ Back to docs](printf_h_docs.md)

### `followed`

```
  if (c >= '0' && c <= '9') {
    // Parse an argument index (if followed by '$') or a width possibly
    // preceded with '0' flag(s).
```

[↑ Back to docs](printf_h_docs.md)

### `for`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](printf_h_docs.md)

### `format_arg_store`

```

/// Constructs an `format_arg_store` object that contains references to
/// arguments and can be implicitly converted to `printf_args`.
```

[↑ Back to docs](printf_h_docs.md)

### `format_specs`

```
 private:
  format_specs& specs_;

```

[↑ Back to docs](printf_h_docs.md)

### `formatter`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `formatter_type`

```
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
  enum { builtin_types = 1 };
```

[↑ Back to docs](printf_h_docs.md)

### `found`

```
    int arg_index = parse_header(it, end, specs, get_arg);
    if (arg_index == 0) report_error("argument not found");

```

[↑ Back to docs](printf_h_docs.md)

### `fprintf`

```
template <typename Char>
inline auto vfprintf(std::FILE* f, basic_string_view<Char> fmt,
                     typename vprintf_args<Char>::type args) ...
```

[↑ Back to docs](printf_h_docs.md)

### `fwrite`

```
  size_t size = buf.size();
  return std::fwrite(buf.data(), sizeof(Char), size, f) < size
             ? -1
```

[↑ Back to docs](printf_h_docs.md)


## G

### `GetArg`

```

template <typename Char, typename GetArg>
auto parse_header(const Char*& it, const Char* end, format_specs& specs,
```

[↑ Back to docs](printf_h_docs.md)

### `garbage`

```
    case 'L':
      // printf produces garbage when 'L' is omitted for long double, no
      // need to do the same.
```

[↑ Back to docs](printf_h_docs.md)

### `gcc`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `general`

```
  case 'G': upper = true; FMT_FALLTHROUGH;
  case 'g': return in(t, float_set) ? pt::general : pt::none;
  case 'A': upper = true; FMT_FALLTHROUGH;
```

[↑ Back to docs](printf_h_docs.md)

### `get`

```
  auto arg(int id) const -> basic_format_arg<basic_printf_context> {
    return args_.get(id);
  }
```

[↑ Back to docs](printf_h_docs.md)

### `get_arg`

```
auto parse_header(const Char*& it, const Char* end, format_specs& specs,
                  GetArg get_arg) -> int {
  int arg_index = -1;
```

[↑ Back to docs](printf_h_docs.md)

### `get_cstring`

```
// string or null otherwise.
template <typename Char> struct get_cstring {
  template <typename T> auto operator()(T) -> const Char* { return nullptr;...
```

[↑ Back to docs](printf_h_docs.md)

### `glibc`

```
    } else {
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
```

[↑ Back to docs](printf_h_docs.md)


## H

### `handle`

```

struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
```

[↑ Back to docs](printf_h_docs.md)

### `have`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `here`

```
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
    // ignored for n...
```

[↑ Back to docs](printf_h_docs.md)

### `hex`

```
  case 'X': upper = true; FMT_FALLTHROUGH;
  case 'x': return in(t, integral_set) ? pt::hex : pt::none;
  case 'E': upper = true; FMT_FALLTHROUGH;
```

[↑ Back to docs](printf_h_docs.md)

### `hexfloat`

```
  case 'A': upper = true; FMT_FALLTHROUGH;
  case 'a': return in(t, float_set) ? pt::hexfloat : pt::none;
  case 'c': return in(t, integral_set) ? pt:...
```

[↑ Back to docs](printf_h_docs.md)


## I

### `IS_CONSTEXPR`

```
// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR au...
```

[↑ Back to docs](printf_h_docs.md)

### `Ignore`

```
    s.clear_alt();
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
```

[↑ Back to docs](printf_h_docs.md)

### `IsSigned`

```
// signed and unsigned integers.
template <bool IsSigned> struct int_checker {
  template <typename T> static auto fits_in_int(T value) -> bool {
```

[↑ Back to docs](printf_h_docs.md)

### `iff`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)

### `ifndef`

```

#ifndef FMT_PRINTF_H_
#define FMT_PRINTF_H_
```

[↑ Back to docs](printf_h_docs.md)

### `ignored`

```
    // align::numeric needs to be overwritten here since the '0' flag is
    // ignored for non-numeric types
    if (s.align() == align::none || s.al...
```

[↑ Back to docs](printf_h_docs.md)

### `implementation`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `implicitly`

```
/// Constructs an `format_arg_store` object that contains references to
/// arguments and can be implicitly converted to `printf_args`.
template <type...
```

[↑ Back to docs](printf_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
```

[↑ Back to docs](printf_h_docs.md)

### `index`

```
                  GetArg get_arg) -> int {
  int arg_index = -1;
  Char c = *it;
```

[↑ Back to docs](printf_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](printf_h_docs.md)

### `initializing`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `inline`

```
template <>
inline auto find<false, char>(const char* first, const char* last, char value,
                              const char*& out) -> bool {
```

[↑ Back to docs](printf_h_docs.md)

### `instead`

```
    // MSVC2013 fails to compile separate overloads for bool and Char so use
    // std::is_same instead.
    if (!std::is_same<T, Char>::value) {
```

[↑ Back to docs](printf_h_docs.md)

### `int`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `int_checker`

```
// signed and unsigned integers.
template <bool IsSigned> struct int_checker {
  template <typename T> static auto fits_in_int(T value) -> bool {
```

[↑ Back to docs](printf_h_docs.md)

### `int_max`

```
    }
    unsigned int_max = to_unsigned(max_value<int>());
    if (width > int_max) report_error("number is too big");
```

[↑ Back to docs](printf_h_docs.md)

### `integer`

```
// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
template <bool IsSigned> struct int_checker...
```

[↑ Back to docs](printf_h_docs.md)

### `integers`

```
// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
template <bool IsSigned> struct int_checker...
```

[↑ Back to docs](printf_h_docs.md)

### `integral`

```
struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
  auto operator()(T value) -> int {
```

[↑ Back to docs](printf_h_docs.md)

### `integral_set`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `intmax_t`

```
      break;
    case 'j': convert_arg<intmax_t>(arg, t); break;
    case 'z': convert_arg<size_t>(arg, t); break;
```

[↑ Back to docs](printf_h_docs.md)

### `invalid`

```
    // Parse type.
    if (it == end) report_error("invalid format string");
    char type = static_cast<char>(*it++);
```

[↑ Back to docs](printf_h_docs.md)

### `is_arithmetic_type`

```
    if (specs.fill_unit<Char>() == '0') {
      if (is_arithmetic_type(arg.type()) && specs.align() != align::left) {
        specs.set_align(align::n...
```

[↑ Back to docs](printf_h_docs.md)

### `is_floating_point`

```

  template <typename T, FMT_ENABLE_IF(std::is_floating_point<T>::value)>
  void operator()(T value) {
```

[↑ Back to docs](printf_h_docs.md)

### `is_integral`

```
struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
  auto operator()(T value) -> int {
```

[↑ Back to docs](printf_h_docs.md)

### `is_integral_type`

```
    // specified, the '0' flag is ignored
    if (specs.precision >= 0 && is_integral_type(arg.type())) {
      // Ignore '0' for non-numeric types or...
```

[↑ Back to docs](printf_h_docs.md)

### `is_negative`

```
    auto width = static_cast<uint32_or_64_or_128_t<T>>(value);
    if (detail::is_negative(value)) {
      specs_.set_align(align::left);
```

[↑ Back to docs](printf_h_docs.md)

### `is_same`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `is_signed`

```
  auto operator()(T value) -> int {
    if (!int_checker<std::numeric_limits<T>::is_signed>::fits_in_int(value))
      report_error("number is too big...
```

[↑ Back to docs](printf_h_docs.md)

### `is_string`

```

  void write_null_pointer(bool is_string = false) {
    auto s = this->specs;
```

[↑ Back to docs](printf_h_docs.md)

### `is_zero_int`

```
// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::va...
```

[↑ Back to docs](printf_h_docs.md)

### `iter`

```
template <typename Char>
auto make_arg_formatter(basic_appender<Char> iter, format_specs& s)
    -> arg_formatter<Char> {
```

[↑ Back to docs](printf_h_docs.md)

### `iterator`

```
             basic_format_args<Context> args) {
  using iterator = basic_appender<Char>;
  auto out = iterator(buf);
```

[↑ Back to docs](printf_h_docs.md)


## L

### `last`

```
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR auto find(Ptr first, Ptr last, T value, Ptr& out) -> bool {
  for (out...
```

[↑ Back to docs](printf_h_docs.md)

### `leaves`

```
    if (!find<false, Char>(it, end, '%', it)) {
      it = end;  // find leaves it == nullptr if it doesn't find '%'.
      break;
```

[↑ Back to docs](printf_h_docs.md)

### `left`

```
// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
class printf_width_handler {
```

[↑ Back to docs](printf_h_docs.md)

### `legacy`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `length`

```

    // Parse length and convert the argument to the required type.
    c = it != end ? *it++ : 0;
```

[↑ Back to docs](printf_h_docs.md)

### `library`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](printf_h_docs.md)

### `lifetimes`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `limits`

```
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
#endif
```

[↑ Back to docs](printf_h_docs.md)

### `lld`

```
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
      // but we d...
```

[↑ Back to docs](printf_h_docs.md)

### `locale`

```

  auto locale() -> detail::locale_ref { return {}; }

```

[↑ Back to docs](printf_h_docs.md)

### `locale_ref`

```

  auto locale() -> detail::locale_ref { return {}; }

```

[↑ Back to docs](printf_h_docs.md)

### `long`

```
      if (is_signed)
        arg_ = static_cast<long long>(value);
      else
```

[↑ Back to docs](printf_h_docs.md)


## M

### `MSVC2013`

```
  void operator()(T value) {
    // MSVC2013 fails to compile separate overloads for bool and Char so use
    // std::is_same instead.
```

[↑ Back to docs](printf_h_docs.md)

### `make`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `make_arg_formatter`

```
template <typename Char>
auto make_arg_formatter(basic_appender<Char> iter, format_specs& s)
    -> arg_formatter<Char> {
```

[↑ Back to docs](printf_h_docs.md)

### `make_format_args`

```
inline auto make_printf_args(T&... args)
    -> decltype(fmt::make_format_args<basic_printf_context<Char>>(args...)) {
  return fmt::make_format_args<...
```

[↑ Back to docs](printf_h_docs.md)

### `make_printf_args`

```
template <typename Char = char, typename... T>
inline auto make_printf_args(T&... args)
    -> decltype(fmt::make_format_args<basic_printf_context<Cha...
```

[↑ Back to docs](printf_h_docs.md)

### `make_unsigned`

```

template <typename T> struct make_unsigned_or_bool : std::make_unsigned<T> {};

```

[↑ Back to docs](printf_h_docs.md)

### `make_unsigned_or_bool`

```

template <typename T> struct make_unsigned_or_bool : std::make_unsigned<T> {};

```

[↑ Back to docs](printf_h_docs.md)

### `max`

```
#ifndef FMT_MODULE
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
```

[↑ Back to docs](printf_h_docs.md)

### `max_value`

```
  template <typename T> static auto fits_in_int(T value) -> bool {
    unsigned max = to_unsigned(max_value<int>());
    return value <= max;
```

[↑ Back to docs](printf_h_docs.md)

### `means`

```
      if (value != 0) {
        // Nonzero value means that we parsed width and don't need to
        // parse it or flags again, so return now.
```

[↑ Back to docs](printf_h_docs.md)

### `memchr`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `message`

```
 *
 *     std::string message = fmt::sprintf("The answer is %d", 42);
 */
```

[↑ Back to docs](printf_h_docs.md)

### `min`

```
  template <typename T> static auto fits_in_int(T value) -> bool {
    return value >= (std::numeric_limits<int>::min)() &&
           value <= max_va...
```

[↑ Back to docs](printf_h_docs.md)

### `monostate`

```

  void operator()(monostate value) { write(value); }

```

[↑ Back to docs](printf_h_docs.md)


## N

### `Nonzero`

```
      if (value != 0) {
        // Nonzero value means that we parsed width and don't need to
        // parse it or flags again, so return now.
```

[↑ Back to docs](printf_h_docs.md)

### `Normalize`

```
    if (is_integral_type(arg.type())) {
      // Normalize type.
      switch (type) {
```

[↑ Back to docs](printf_h_docs.md)

### `namespace`

```

namespace detail {

```

[↑ Back to docs](printf_h_docs.md)

### `need`

```
  template <typename U, FMT_ENABLE_IF(!std::is_integral<U>::value)>
  void operator()(U) {}  // No conversion needed for non-integral types.
};
```

[↑ Back to docs](printf_h_docs.md)

### `needed`

```
  template <typename U, FMT_ENABLE_IF(!std::is_integral<U>::value)>
  void operator()(U) {}  // No conversion needed for non-integral types.
};
```

[↑ Back to docs](printf_h_docs.md)

### `needs`

```
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
    // ignored for n...
```

[↑ Back to docs](printf_h_docs.md)

### `negative`

```
// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
class printf_width_handler {
```

[↑ Back to docs](printf_h_docs.md)

### `next`

```

  // Returns the argument with specified index or, if arg_index is -1, the next
  // argument.
```

[↑ Back to docs](printf_h_docs.md)

### `next_arg_id`

```
    if (arg_index < 0)
      arg_index = parse_ctx.next_arg_id();
    else
```

[↑ Back to docs](printf_h_docs.md)

### `nil`

```
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
  }
```

[↑ Back to docs](printf_h_docs.md)

### `non`

```
  template <typename U, FMT_ENABLE_IF(!std::is_integral<U>::value)>
  void operator()(U) {}  // No conversion needed for non-integral types.
};
```

[↑ Back to docs](printf_h_docs.md)

### `none`

```
    auto s = this->specs;
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
```

[↑ Back to docs](printf_h_docs.md)

### `not`

```
  auto operator()(T) -> int {
    report_error("precision is not integer");
    return 0;
```

[↑ Back to docs](printf_h_docs.md)

### `now`

```
        // Nonzero value means that we parsed width and don't need to
        // parse it or flags again, so return now.
        if (value == -1) repo...
```

[↑ Back to docs](printf_h_docs.md)

### `nul`

```
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
}
```

[↑ Back to docs](printf_h_docs.md)

### `null`

```
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
}
```

[↑ Back to docs](printf_h_docs.md)

### `nullptr`

```
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
}
```

[↑ Back to docs](printf_h_docs.md)

### `number`

```
    if (!int_checker<std::numeric_limits<T>::is_signed>::fits_in_int(value))
      report_error("number is too big");
    return (std::max)(static_cas...
```

[↑ Back to docs](printf_h_docs.md)

### `numeric`

```
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
#endif
```

[↑ Back to docs](printf_h_docs.md)

### `numeric_limits`

```
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
#endif
```

[↑ Back to docs](printf_h_docs.md)


## O

### `object`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `oct`

```
  case 'd': return in(t, integral_set) ? pt::dec : pt::none;
  case 'o': return in(t, integral_set) ? pt::oct : pt::none;
  case 'X': upper = true; FM...
```

[↑ Back to docs](printf_h_docs.md)

### `omitted`

```
    case 'L':
      // printf produces garbage when 'L' is omitted for long double, no
      // need to do the same.
```

[↑ Back to docs](printf_h_docs.md)

### `operator`

```
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
  auto operator()(T value) -> int {
    if (!int_checker<std::numeric_limits<T>::is...
```

[↑ Back to docs](printf_h_docs.md)

### `other`

```
// If T is void, the argument is converted to corresponding signed or unsigned
// type depending on the type specifier: 'd' and 'i' - signed, other -
...
```

[↑ Back to docs](printf_h_docs.md)

### `otherwise`

```
// An argument visitor that return a pointer to a C string if argument is a
// string or null otherwise.
template <typename Char> struct get_cstring {
```

[↑ Back to docs](printf_h_docs.md)

### `out`

```
 private:
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;
```

[↑ Back to docs](printf_h_docs.md)

### `out_`

```
 private:
  basic_appender<Char> out_;
  basic_format_args<basic_printf_context> args_;
```

[↑ Back to docs](printf_h_docs.md)

### `output`

```
/**
 * Formats `args` according to specifications in `fmt` and writes the output
 * to `f`.
```

[↑ Back to docs](printf_h_docs.md)

### `overloads`

```
  void operator()(T value) {
    // MSVC2013 fails to compile separate overloads for bool and Char so use
    // std::is_same instead.
```

[↑ Back to docs](printf_h_docs.md)

### `overwritten`

```
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
    // ignored for n...
```

[↑ Back to docs](printf_h_docs.md)


## P

### `Parse`

```
  if (c >= '0' && c <= '9') {
    // Parse an argument index (if followed by '$') or a width possibly
    // preceded with '0' flag(s).
```

[↑ Back to docs](printf_h_docs.md)

### `Ptr`

```
// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
FMT_CONSTEXPR au...
```

[↑ Back to docs](printf_h_docs.md)

### `panic`

```
 *
 *     fmt::fprintf(stderr, "Don't %s!", "panic");
 */
```

[↑ Back to docs](printf_h_docs.md)

### `param`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `parse`

```
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
```

[↑ Back to docs](printf_h_docs.md)

### `parse_context`

```
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
```

[↑ Back to docs](printf_h_docs.md)

### `parse_context_type`

```
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
  template <typename T> using formatter_type = printf_formatter<T>;
```

[↑ Back to docs](printf_h_docs.md)

### `parse_ctx`

```
  void operator()(typename basic_format_arg<context_type>::handle handle) {
    auto parse_ctx = parse_context<Char>({});
    handle.format(parse_ctx,...
```

[↑ Back to docs](printf_h_docs.md)

### `parse_flags`

```
template <typename Char>
void parse_flags(format_specs& specs, const Char*& it, const Char* end) {
  for (; it != end; ++it) {
```

[↑ Back to docs](printf_h_docs.md)

### `parse_header`

```
template <typename Char, typename GetArg>
auto parse_header(const Char*& it, const Char* end, format_specs& specs,
                  GetArg get_arg) -...
```

[↑ Back to docs](printf_h_docs.md)

### `parse_nonnegative_int`

```
    // preceded with '0' flag(s).
    int value = parse_nonnegative_int(it, end, -1);
    if (it != end && *it == '$') {  // value is an argument inde...
```

[↑ Back to docs](printf_h_docs.md)

### `parse_printf_presentation_type`

```

inline auto parse_printf_presentation_type(char c, type t, bool& upper)
    -> presentation_type {
```

[↑ Back to docs](printf_h_docs.md)

### `parsed`

```
      if (value != 0) {
        // Nonzero value means that we parsed width and don't need to
        // parse it or flags again, so return now.
```

[↑ Back to docs](printf_h_docs.md)

### `plus`

```
    case '-': specs.set_align(align::left); break;
    case '+': specs.set_sign(sign::plus); break;
    case '0': specs.set_fill('0'); break;
```

[↑ Back to docs](printf_h_docs.md)

### `pointer`

```

// An argument visitor that return a pointer to a C string if argument is a
// string or null otherwise.
```

[↑ Back to docs](printf_h_docs.md)

### `pointer_set`

```
  case 's': return in(t, string_set | cstring_set) ? pt::string : pt::none;
  case 'p': return in(t, pointer_set | cstring_set) ? pt::pointer : pt::no...
```

[↑ Back to docs](printf_h_docs.md)

### `possibly`

```
  if (c >= '0' && c <= '9') {
    // Parse an argument index (if followed by '$') or a width possibly
    // preceded with '0' flag(s).
```

[↑ Back to docs](printf_h_docs.md)

### `preceded`

```
    // Parse an argument index (if followed by '$') or a width possibly
    // preceded with '0' flag(s).
    int value = parse_nonnegative_int(it, en...
```

[↑ Back to docs](printf_h_docs.md)

### `precision`

```

struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
```

[↑ Back to docs](printf_h_docs.md)

### `present`

```
    auto s = this->specs;
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
```

[↑ Back to docs](printf_h_docs.md)

### `presentation_type`

```
    auto s = this->specs;
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
```

[↑ Back to docs](printf_h_docs.md)

### `printf`

```
// Formatting library for C++ - legacy printf implementation
//
```

[↑ Back to docs](printf_h_docs.md)

### `printf_arg_formatter`

```
// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
template <typename Char>
```

[↑ Back to docs](printf_h_docs.md)

### `printf_args`

```

using printf_args = basic_format_args<printf_context>;
using wprintf_args = basic_format_args<wprintf_context>;
```

[↑ Back to docs](printf_h_docs.md)

### `printf_context`

```

template <typename Char> class basic_printf_context {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `printf_formatter`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `printf_precision_handler`

```

struct printf_precision_handler {
  template <typename T, FMT_ENABLE_IF(std::is_integral<T>::value)>
```

[↑ Back to docs](printf_h_docs.md)

### `printf_width_handler`

```
// left alignment if it is negative.
class printf_width_handler {
 private:
```

[↑ Back to docs](printf_h_docs.md)

### `prints`

```
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
      // but we d...
```

[↑ Back to docs](printf_h_docs.md)

### `private`

```
template <typename Char> class basic_printf_context {
 private:
  basic_appender<Char> out_;
```

[↑ Back to docs](printf_h_docs.md)

### `produces`

```
    case 'L':
      // printf produces garbage when 'L' is omitted for long double, no
      // need to do the same.
```

[↑ Back to docs](printf_h_docs.md)

### `ptrdiff_t`

```
    case 'z': convert_arg<size_t>(arg, t); break;
    case 't': convert_arg<std::ptrdiff_t>(arg, t); break;
    case 'L':
```

[↑ Back to docs](printf_h_docs.md)

### `public`

```

 public:
  using char_type = Char;
```

[↑ Back to docs](printf_h_docs.md)


## R

### `References`

```

  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate lif...
```

[↑ Back to docs](printf_h_docs.md)

### `Return`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `Returns`

```

  // Returns the argument with specified index or, if arg_index is -1, the next
  // argument.
```

[↑ Back to docs](printf_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](printf_h_docs.md)

### `references`

```

/// Constructs an `format_arg_store` object that contains references to
/// arguments and can be implicitly converted to `printf_args`.
```

[↑ Back to docs](printf_h_docs.md)

### `report_error`

```
    if (!int_checker<std::numeric_limits<T>::is_signed>::fits_in_int(value))
      report_error("number is too big");
    return (std::max)(static_cas...
```

[↑ Back to docs](printf_h_docs.md)

### `required`

```

    // Parse length and convert the argument to the required type.
    c = it != end ? *it++ : 0;
```

[↑ Back to docs](printf_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](printf_h_docs.md)

### `result`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `return`

```

  auto out() -> basic_appender<Char> { return out_; }
  void advance_to(basic_appender<Char>) {}
```

[↑ Back to docs](printf_h_docs.md)

### `returns`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)

### `right`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](printf_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](printf_h_docs.md)


## S

### `S`

```

FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT
```

[↑ Back to docs](printf_h_docs.md)

### `same`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `seconds`

```
 *
 *   fmt::printf("Elapsed time: %.2f seconds", 1.23);
 */
```

[↑ Back to docs](printf_h_docs.md)

### `separate`

```
  void operator()(T value) {
    // MSVC2013 fails to compile separate overloads for bool and Char so use
    // std::is_same instead.
```

[↑ Back to docs](printf_h_docs.md)

### `set_align`

```
    if (detail::is_negative(value)) {
      specs_.set_align(align::left);
      width = 0 - width;
```

[↑ Back to docs](printf_h_docs.md)

### `set_alt`

```
      break;
    case '#': specs.set_alt(); break;
    default:  return;
```

[↑ Back to docs](printf_h_docs.md)

### `set_fill`

```
    s.clear_alt();
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
```

[↑ Back to docs](printf_h_docs.md)

### `set_sign`

```
    }
    s.set_sign(sign::none);
    s.clear_alt();
```

[↑ Back to docs](printf_h_docs.md)

### `set_type`

```
    auto s = this->specs;
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
```

[↑ Back to docs](printf_h_docs.md)

### `set_upper`

```
      report_error("invalid format specifier");
    if (upper) specs.set_upper();

```

[↑ Back to docs](printf_h_docs.md)

### `sets`

```

// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
```

[↑ Back to docs](printf_h_docs.md)

### `short`

```
      } else {
        convert_arg<short>(arg, t);
      }
```

[↑ Back to docs](printf_h_docs.md)

### `sign`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `signed`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `silence`

```
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra casts are used to silence warnings.
      using unsigned_type = typename mak...
```

[↑ Back to docs](printf_h_docs.md)

### `since`

```
    s.set_fill(' ');  // Ignore '0' flag for char types.
    // align::numeric needs to be overwritten here since the '0' flag is
    // ignored for n...
```

[↑ Back to docs](printf_h_docs.md)

### `sint_set`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `size`

```
    using target_type = conditional_t<std::is_same<T, void>::value, U, T>;
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra c...
```

[↑ Back to docs](printf_h_docs.md)

### `size_t`

```
    case 'j': convert_arg<intmax_t>(arg, t); break;
    case 'z': convert_arg<size_t>(arg, t); break;
    case 't': convert_arg<std::ptrdiff_t>(arg, t...
```

[↑ Back to docs](printf_h_docs.md)

### `sizeof`

```
    using target_type = conditional_t<std::is_same<T, void>::value, U, T>;
    if (const_check(sizeof(target_type) <= sizeof(int))) {
      // Extra c...
```

[↑ Back to docs](printf_h_docs.md)

### `smaller`

```
    } else {
      // glibc's printf doesn't sign extend arguments of smaller types:
      //   std::printf("%lld", -42);  // prints "4294967254"
```

[↑ Back to docs](printf_h_docs.md)

### `space`

```

namespace detail {

```

[↑ Back to docs](printf_h_docs.md)

### `specifications`

```
/**
 * Formats `args` according to specifications in `fmt` and returns the result
 * as as string.
```

[↑ Back to docs](printf_h_docs.md)

### `specified`

```

  // Returns the argument with specified index or, if arg_index is -1, the next
  // argument.
```

[↑ Back to docs](printf_h_docs.md)

### `specifier`

```
// If T is void, the argument is converted to corresponding signed or unsigned
// type depending on the type specifier: 'd' and 'i' - signed, other -
...
```

[↑ Back to docs](printf_h_docs.md)

### `specifiers`

```
    auto arg = get_arg(arg_index);
    // For d, i, o, u, x, and X conversion specifiers, if a precision is
    // specified, the '0' flag is ignored
```

[↑ Back to docs](printf_h_docs.md)

### `specs`

```
 private:
  format_specs& specs_;

```

[↑ Back to docs](printf_h_docs.md)

### `specs_`

```
 private:
  format_specs& specs_;

```

[↑ Back to docs](printf_h_docs.md)

### `sprintf`

```
template <typename Char>
inline auto vsprintf(basic_string_view<Char> fmt,
                     typename vprintf_args<Char>::type args)
```

[↑ Back to docs](printf_h_docs.md)

### `start`

```

  const Char* start = parse_ctx.begin();
  const Char* end = parse_ctx.end();
```

[↑ Back to docs](printf_h_docs.md)

### `static`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `static_assert`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `static_cast`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `std`

```
#ifndef FMT_MODULE
#  include <algorithm>  // std::max
#  include <limits>     // std::numeric_limits
```

[↑ Back to docs](printf_h_docs.md)

### `stderr`

```
 *
 *     fmt::fprintf(stderr, "Don't %s!", "panic");
 */
```

[↑ Back to docs](printf_h_docs.md)

### `stdout`

```
    -> int {
  return vfprintf(stdout, fmt, args);
}
```

[↑ Back to docs](printf_h_docs.md)

### `stored`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `str`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `str_end`

```
      auto str = arg.visit(get_cstring<Char>());
      auto str_end = str + specs.precision;
      auto nul = std::find(str, str_end, Char());
```

[↑ Back to docs](printf_h_docs.md)

### `string`

```

// An argument visitor that return a pointer to a C string if argument is a
// string or null otherwise.
```

[↑ Back to docs](printf_h_docs.md)

### `string_set`

```
  case 'c': return in(t, integral_set) ? pt::chr : pt::none;
  case 's': return in(t, string_set | cstring_set) ? pt::string : pt::none;
  case 'p': r...
```

[↑ Back to docs](printf_h_docs.md)

### `string_view`

```

  void operator()(basic_string_view<Char> value) { write(value); }

```

[↑ Back to docs](printf_h_docs.md)

### `struct`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `sure`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `switch`

```
  for (; it != end; ++it) {
    switch (*it) {
    case '-': specs.set_align(align::left); break;
```

[↑ Back to docs](printf_h_docs.md)


## T

### `T`

```

#ifndef FMT_PRINTF_H_
#define FMT_PRINTF_H_
```

[↑ Back to docs](printf_h_docs.md)

### `The`

```

// The `printf` argument formatter.
template <typename Char>
```

[↑ Back to docs](printf_h_docs.md)

### `target_type`

```
    bool is_signed = type_ == 'd' || type_ == 'i';
    using target_type = conditional_t<std::is_same<T, void>::value, U, T>;
    if (const_check(size...
```

[↑ Back to docs](printf_h_docs.md)

### `template`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `that`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](printf_h_docs.md)

### `they`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `this`

```
  void write_null_pointer(bool is_string = false) {
    auto s = this->specs;
    s.set_type(presentation_type::none);
```

[↑ Back to docs](printf_h_docs.md)

### `time`

```
  /// Constructs a `printf_context` object. References to the arguments are
  /// stored in the context object so make sure they have appropriate life...
```

[↑ Back to docs](printf_h_docs.md)

### `to_string_view`

```
inline auto sprintf(const S& fmt, const T&... args) -> std::basic_string<Char> {
  return vsprintf(detail::to_string_view(fmt),
                  fmt:...
```

[↑ Back to docs](printf_h_docs.md)

### `to_unsigned`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `too`

```
    if (!int_checker<std::numeric_limits<T>::is_signed>::fits_in_int(value))
      report_error("number is too big");
    return (std::max)(static_cas...
```

[↑ Back to docs](printf_h_docs.md)

### `true`

```
  for (out = first; out != last; ++out) {
    if (*out == value) return true;
  }
```

[↑ Back to docs](printf_h_docs.md)

### `type`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `type_`

```
  basic_format_arg<Context>& arg_;
  char_type type_;

```

[↑ Back to docs](printf_h_docs.md)

### `typename`

```

template <typename T> struct printf_formatter {
  printf_formatter() = delete;
```

[↑ Back to docs](printf_h_docs.md)

### `types`

```
  template <typename T> using formatter_type = printf_formatter<T>;
  enum { builtin_types = 1 };

```

[↑ Back to docs](printf_h_docs.md)


## U

### `Unsupported`

```
                    std::is_same<Char, wchar_t>::value,
                "Unsupported code unit type.");

```

[↑ Back to docs](printf_h_docs.md)

### `uint32_or_64_or_128_t`

```
  auto operator()(T value) -> unsigned {
    auto width = static_cast<uint32_or_64_or_128_t<T>>(value);
    if (detail::is_negative(value)) {
```

[↑ Back to docs](printf_h_docs.md)

### `uint_set`

```
  using pt = presentation_type;
  constexpr auto integral_set = sint_set | uint_set | bool_set | char_set;
  switch (c) {
```

[↑ Back to docs](printf_h_docs.md)

### `unit`

```
                    std::is_same<Char, wchar_t>::value,
                "Unsupported code unit type.");

```

[↑ Back to docs](printf_h_docs.md)

### `unsigned`

```
  out =
      static_cast<const char*>(memchr(first, value, to_unsigned(last - first)));
  return out != nullptr;
```

[↑ Back to docs](printf_h_docs.md)

### `unsigned_type`

```
      // Extra casts are used to silence warnings.
      using unsigned_type = typename make_unsigned_or_bool<target_type>::type;
      if (is_signed)
```

[↑ Back to docs](printf_h_docs.md)

### `upper`

```

inline auto parse_printf_presentation_type(char c, type t, bool& upper)
    -> presentation_type {
```

[↑ Back to docs](printf_h_docs.md)

### `use`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `used`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `using`

```
 public:
  using char_type = Char;
  using parse_context_type = parse_context<Char>;
```

[↑ Back to docs](printf_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](printf_h_docs.md)

### `valid`

```

// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
```

[↑ Back to docs](printf_h_docs.md)

### `value`

```

  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
```

[↑ Back to docs](printf_h_docs.md)

### `vfprintf`

```
template <typename Char>
inline auto vfprintf(std::FILE* f, basic_string_view<Char> fmt,
                     typename vprintf_args<Char>::type args) ...
```

[↑ Back to docs](printf_h_docs.md)

### `via`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `visit`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)

### `visitor`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)

### `void`

```
  auto out() -> basic_appender<Char> { return out_; }
  void advance_to(basic_appender<Char>) {}

```

[↑ Back to docs](printf_h_docs.md)

### `vprintf`

```
template <typename Char, typename Context>
void vprintf(buffer<Char>& buf, basic_string_view<Char> format,
             basic_format_args<Context> arg...
```

[↑ Back to docs](printf_h_docs.md)

### `vprintf_args`

```

template <typename Char> struct vprintf_args {
  using type = basic_format_args<basic_printf_context<Char>>;
```

[↑ Back to docs](printf_h_docs.md)

### `vsprintf`

```
template <typename Char>
inline auto vsprintf(basic_string_view<Char> fmt,
                     typename vprintf_args<Char>::type args)
```

[↑ Back to docs](printf_h_docs.md)


## W

### `Workaround`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `warnings`

```

// Checks if a value fits in int - used to avoid warnings about comparing
// signed and unsigned integers.
```

[↑ Back to docs](printf_h_docs.md)

### `wchar_t`

```
  static_assert(std::is_same<Char, char>::value ||
                    std::is_same<Char, wchar_t>::value,
                "Unsupported code unit type...
```

[↑ Back to docs](printf_h_docs.md)

### `when`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `while`

```
  auto it = start;
  while (it != end) {
    if (!find<false, Char>(it, end, '%', it)) {
```

[↑ Back to docs](printf_h_docs.md)

### `width`

```

// Checks if an argument is a valid printf width specifier and sets
// left alignment if it is negative.
```

[↑ Back to docs](printf_h_docs.md)

### `with`

```

// Workaround for a bug with the XL compiler when initializing
// printf_arg_formatter's base class.
```

[↑ Back to docs](printf_h_docs.md)

### `workaround`

```

// Return the result via the out param to workaround gcc bug 77539.
template <bool IS_CONSTEXPR, typename T, typename Ptr = const T*>
```

[↑ Back to docs](printf_h_docs.md)

### `wprintf_args`

```
using printf_args = basic_format_args<printf_context>;
using wprintf_args = basic_format_args<wprintf_context>;

```

[↑ Back to docs](printf_h_docs.md)

### `wprintf_context`

```
using printf_context = basic_printf_context<char>;
using wprintf_context = basic_printf_context<wchar_t>;

```

[↑ Back to docs](printf_h_docs.md)

### `write`

```

  void write_null_pointer(bool is_string = false) {
    auto s = this->specs;
```

[↑ Back to docs](printf_h_docs.md)

### `write_bytes`

```
    s.set_type(presentation_type::none);
    write_bytes<Char>(this->out, is_string ? "(null)" : "(nil)", s);
  }
```

[↑ Back to docs](printf_h_docs.md)

### `write_null_pointer`

```

  void write_null_pointer(bool is_string = false) {
    auto s = this->specs;
```

[↑ Back to docs](printf_h_docs.md)

### `writes`

```
/**
 * Formats `args` according to specifications in `fmt` and writes the output
 * to `f`.
```

[↑ Back to docs](printf_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](printf_h_docs.md)

### `zero`

```

// An argument visitor that returns true iff arg is a zero integer.
struct is_zero_int {
```

[↑ Back to docs](printf_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
