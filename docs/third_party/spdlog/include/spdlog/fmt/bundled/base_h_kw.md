# Keywords Index: base.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/base.h`
**Total Keywords:** 500

---


## A

### `ABI`

```

// A separate type would result in shorter symbols but break ABI compatibility
// between clang and gcc on ARM (#1919).
```

[↑ Back to docs](base_h_docs.md)

### `ADL`

```

/// String's character (code unit) type. detail:: is intentional to prevent ADL.
template <typename S,
```

[↑ Back to docs](base_h_docs.md)

### `API`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `ARM`

```
// A separate type would result in shorter symbols but break ABI compatibility
// between clang and gcc on ARM (#1919).
using format_args = basic_form...
```

[↑ Back to docs](base_h_docs.md)

### `ASCII`

```

// Converts a character to ASCII. Returns '\0' on conversion failure.
template <typename Char, FMT_ENABLE_IF(std::is_integral<Char>::value)>
```

[↑ Back to docs](base_h_docs.md)

### `Advances`

```

  /// Advances the begin iterator to `it`.
  FMT_CONSTEXPR void advance_to(iterator it) {
```

[↑ Back to docs](base_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](base_h_docs.md)

### `Appends`

```

  /// Appends data to the end of the buffer.
  template <typename U>
```

[↑ Back to docs](base_h_docs.md)

### `Apple`

```
#elif defined(__apple_build_version__) && __apple_build_version__ < 14000029L
#  define FMT_USE_CONSTEVAL 0  // consteval is broken in Apple clang < 1...
```

[↑ Back to docs](base_h_docs.md)

### `Arg`

```

template <typename... Args> constexpr auto count_named_args() -> int {
  return count<is_named_arg<Args>::value...>();
```

[↑ Back to docs](base_h_docs.md)

### `Args`

```

template <typename... Args> constexpr auto count_named_args() -> int {
  return count<is_named_arg<Args>::value...>();
```

[↑ Back to docs](base_h_docs.md)

### `Argument`

```
FMT_CONSTEXPR void parse_context<Char>::do_check_arg_id(int arg_id) {
  // Argument id is only checked at compile time during parsing because
  // for...
```

[↑ Back to docs](base_h_docs.md)

### `ability`

```

/// A contiguous memory buffer with an optional growing ability. It is an
/// internal class and shouldn't be used directly, only via `memory_buffer`...
```

[↑ Back to docs](base_h_docs.md)

### `about`

```
 private:
  // A descriptor that contains information about formatting arguments.
  // If the number of arguments is less or equal to max_packed_args ...
```

[↑ Back to docs](base_h_docs.md)

### `accessed`

```
 protected:
  // Don't initialize ptr_ since it is not accessed to save a few cycles.
  FMT_MSC_WARNING(suppress : 26495)
```

[↑ Back to docs](base_h_docs.md)

### `accessor`

```
    typename OutputIt::container_type& {
  struct accessor : OutputIt {
    FMT_CONSTEXPR20 accessor(OutputIt base) : OutputIt(base) {}
```

[↑ Back to docs](base_h_docs.md)

### `according`

```
/**
 * Formats `args` according to specifications in `fmt`, writes the result to
 * the output iterator `out` and returns the iterator past the end of...
```

[↑ Back to docs](base_h_docs.md)

### `accounting`

```
    // the format at compile time. Instead, skip over content until we finish
    // the format spec, accounting for any nested replacements.
    for ...
```

[↑ Back to docs](base_h_docs.md)

### `actually`

```
    // may require more code (at least on x86-64) even if the same amount of
    // data is actually copied to stack. It saves ~10% on the bloat test....
```

[↑ Back to docs](base_h_docs.md)

### `adapter`

```
  default:  {
    struct id_adapter {
      Handler& handler;
```

[↑ Back to docs](base_h_docs.md)

### `additional`

```
  // capacity by a smaller amount than requested but guarantees there is space
  // for at least one additional element either by increasing the capac...
```

[↑ Back to docs](base_h_docs.md)

### `adl`

```

namespace adl {
using namespace std;
```

[↑ Back to docs](base_h_docs.md)

### `advance_to`

```
  /// Advances the begin iterator to `it`.
  FMT_CONSTEXPR void advance_to(iterator it) {
    fmt_.remove_prefix(detail::to_unsigned(it - begin()));
```

[↑ Back to docs](base_h_docs.md)

### `after`

```

// A type constant after applying type_mapper.
template <typename T, typename Char = char>
```

[↑ Back to docs](base_h_docs.md)

### `aliases`

```

// Longer aliases for C++20 compatibility.
template <typename Char> using basic_format_parse_context = parse_context<Char>;
```

[↑ Back to docs](base_h_docs.md)

### `align`

```

enum class align { none, left, right, center, numeric };
enum class sign { none, minus, plus, space };
```

[↑ Back to docs](base_h_docs.md)

### `align_mask`

```
    type_mask = 0x00007,
    align_mask = 0x00038,
    width_mask = 0x000C0,
```

[↑ Back to docs](base_h_docs.md)

### `align_shift`

```

    align_shift = 3,
    width_shift = 6,
```

[↑ Back to docs](base_h_docs.md)

### `alignment`

```
      if (*begin == '}') return begin;
      // Parse fill and alignment.
      auto fill_end = begin + code_point_length(begin);
```

[↑ Back to docs](base_h_docs.md)

### `allow`

```
#elif FMT_GCC_VERSION >= 702 && FMT_CPLUSPLUS >= 201402L
// GCC only allows constexpr member functions in non-literal types since 7.2:
// https://gcc....
```

[↑ Back to docs](base_h_docs.md)

### `allows`

```
#elif FMT_GCC_VERSION >= 702 && FMT_CPLUSPLUS >= 201402L
// GCC only allows constexpr member functions in non-literal types since 7.2:
// https://gcc....
```

[↑ Back to docs](base_h_docs.md)

### `alt`

```
  //   u - uppercase (e.g. 'X' for 'x')
  //   # - alternate form ('#')
  //   L - localized
```

[↑ Back to docs](base_h_docs.md)

### `alternate`

```
  //   u - uppercase (e.g. 'X' for 'x')
  //   # - alternate form ('#')
  //   L - localized
```

[↑ Back to docs](base_h_docs.md)

### `alternate_mask`

```
    uppercase_mask = 0x01000,
    alternate_mask = 0x02000,
    localized_mask = 0x04000,
```

[↑ Back to docs](base_h_docs.md)

### `always_inline`

```
#elif FMT_GCC_VERSION || FMT_CLANG_VERSION
#  define FMT_ALWAYS_INLINE inline __attribute__((always_inline))
#else
```

[↑ Back to docs](base_h_docs.md)

### `amount`

```
  // Tries increasing the buffer capacity to `new_capacity`. It can increase the
  // capacity by a smaller amount than requested but guarantees there...
```

[↑ Back to docs](base_h_docs.md)

### `and`

```

// Detect standard library versions.
#ifdef _GLIBCXX_RELEASE
```

[↑ Back to docs](base_h_docs.md)

### `answer`

```
 *
 *     fmt::print("The answer is {answer}.", fmt::arg("answer", 42));
 */
```

[↑ Back to docs](base_h_docs.md)

### `any`

```
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-compiler-warnings/.
// (void)var does not work on many Intel compilers.
template <typename......
```

[↑ Back to docs](base_h_docs.md)

### `api`

```
    // Cannot format an argument; to make type T formattable provide a
    // formatter<T> specialization: https://fmt.dev/latest/api.html#udt.
    ty...
```

[↑ Back to docs](base_h_docs.md)

### `append`

```

template <typename T> class basic_appender;
using appender = basic_appender<char>;
```

[↑ Back to docs](base_h_docs.md)

### `appender`

```

template <typename T> class basic_appender;
using appender = basic_appender<char>;
```

[↑ Back to docs](base_h_docs.md)

### `appends`

```

// An output iterator that appends to a buffer. It is used instead of
// back_insert_iterator to reduce symbol sizes and avoid <iterator> dependency.
```

[↑ Back to docs](base_h_docs.md)

### `applying`

```

// A type constant after applying type_mapper.
template <typename T, typename Char = char>
```

[↑ Back to docs](base_h_docs.md)

### `appropriate`

```
  /**
   * Visits an argument dispatching to the appropriate visit method based on
   * the argument type. For example, if the argument type is `doubl...
```

[↑ Back to docs](base_h_docs.md)

### `arbitrary`

```
  value(const T&) {
    // Formatting of arbitrary pointers is disallowed. If you want to format a
    // pointer cast it to `void*` or `const void*`....
```

[↑ Back to docs](base_h_docs.md)

### `are`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `arg`

```

template <typename Context> class basic_format_arg;
template <typename Context> class basic_format_args;
```

[↑ Back to docs](base_h_docs.md)

### `arg_id`

```
enum class sign { none, minus, plus, space };
enum class arg_id_kind { none, index, name };

```

[↑ Back to docs](base_h_docs.md)

### `arg_id_kind`

```
enum class sign { none, minus, plus, space };
enum class arg_id_kind { none, index, name };

```

[↑ Back to docs](base_h_docs.md)

### `arg_index`

```
FMT_CONSTEXPR void check_for_duplicate(named_arg_info<Char>* named_args,
                                       int named_arg_index,
                 ...
```

[↑ Back to docs](base_h_docs.md)

### `arg_name`

```
                                       int named_arg_index,
                                       basic_string_view<Char> arg_name) {
  for (int i = ...
```

[↑ Back to docs](base_h_docs.md)

### `arg_pack`

```

template <typename... T> struct arg_pack {};

```

[↑ Back to docs](base_h_docs.md)

### `arg_ref`

```
// An argument reference.
template <typename Char> union arg_ref {
  FMT_CONSTEXPR arg_ref(int idx = 0) : index(idx) {}
```

[↑ Back to docs](base_h_docs.md)

### `arg_t`

```
  constexpr auto num_args() const -> int { return num_args_; }
  constexpr auto arg_type(int id) const -> type { return types_[id]; }

```

[↑ Back to docs](base_h_docs.md)

### `arg_type`

```
  constexpr auto num_args() const -> int { return num_args_; }
  constexpr auto arg_type(int id) const -> type { return types_[id]; }

```

[↑ Back to docs](base_h_docs.md)

### `args`

```
template <typename Context> class basic_format_arg;
template <typename Context> class basic_format_args;

```

[↑ Back to docs](base_h_docs.md)

### `args_`

```
 private:
  int num_args_;
  const type* types_;
```

[↑ Back to docs](base_h_docs.md)

### `argument`

```
 * Parsing context consisting of a format string range being parsed and an
 * argument counter for automatic indexing.
 */
```

[↑ Back to docs](base_h_docs.md)

### `arguments`

```
  named_arg(const Char* n, const T& v) : name(n), value(v) {}
  static_assert(!is_named_arg<T>::value, "nested named arguments");
};
```

[↑ Back to docs](base_h_docs.md)

### `arranged`

```
 private:
  // Data is arranged as follows:
  //
```

[↑ Back to docs](base_h_docs.md)

### `array`

```
    bool_constant<(std::is_class<T>::value || std::is_enum<T>::value ||
                   std::is_union<T>::value || std::is_array<T>::value) &&
    ...
```

[↑ Back to docs](base_h_docs.md)

### `assert_fail`

```

FMT_NORETURN FMT_API void assert_fail(const char* file, int line,
                                      const char* message);
```

[↑ Back to docs](base_h_docs.md)

### `assumes`

```

// Parses the range [begin, end) as an unsigned integer. This function assumes
// that the range is non-empty and the first character is a digit.
```

[↑ Back to docs](base_h_docs.md)

### `attribute`

```
#endif
#ifdef __has_cpp_attribute
#  define FMT_HAS_CPP_ATTRIBUTE(x) __has_cpp_attribute(x)
```

[↑ Back to docs](base_h_docs.md)

### `auto`

```

template <typename T> constexpr auto min_of(T a, T b) -> T {
  return a < b ? a : b;
```

[↑ Back to docs](base_h_docs.md)

### `automatic`

```
 * Parsing context consisting of a format string range being parsed and an
 * argument counter for automatic indexing.
 */
```

[↑ Back to docs](base_h_docs.md)

### `available`

```
 * subset of the API. `fmt::basic_string_view` is used for format strings even
 * if `std::basic_string_view` is available to prevent issues when a li...
```

[↑ Back to docs](base_h_docs.md)

### `avoid`

```
#elif defined(NDEBUG)
// FMT_ASSERT is not empty to avoid -Wempty-body.
#  define FMT_ASSERT(condition, message) \
```

[↑ Back to docs](base_h_docs.md)


## B

### `Basic`

```

// Basic format specifiers for built-in and string types.
class basic_specs {
```

[↑ Back to docs](base_h_docs.md)

### `Bitfields`

```
  //
  // Bitfields are not used because of compiler bugs such as gcc bug 61414.
  enum : unsigned {
```

[↑ Back to docs](base_h_docs.md)

### `Bitsets`

```

// Bitsets of types.
enum {
```

[↑ Back to docs](base_h_docs.md)

### `Buf`

```

template <typename Buf, typename OutputIt>
auto get_iterator(Buf& buf, OutputIt) -> decltype(buf.out()) {
```

[↑ Back to docs](base_h_docs.md)

### `back_insert_iterator`

```
template <typename It, typename Enable = std::true_type>
struct is_back_insert_iterator : std::false_type {};

```

[↑ Back to docs](base_h_docs.md)

### `back_inserter`

```
template <typename Container>
auto invoke_back_inserter()
    -> decltype(back_inserter(std::declval<Container&>()));
```

[↑ Back to docs](base_h_docs.md)

### `base`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `based`

```
    -> bool {
// Workaround for incompatibility between clang 14 and libstdc++ consteval-based
// std::is_constant_evaluated: https://github.com/fmtli...
```

[↑ Back to docs](base_h_docs.md)

### `basic_appender`

```

template <typename T> class basic_appender;
using appender = basic_appender<char>;
```

[↑ Back to docs](base_h_docs.md)

### `basic_format_arg`

```

template <typename Context> class basic_format_arg;
template <typename Context> class basic_format_args;
```

[↑ Back to docs](base_h_docs.md)

### `basic_format_args`

```
template <typename Context> class basic_format_arg;
template <typename Context> class basic_format_args;

```

[↑ Back to docs](base_h_docs.md)

### `basic_format_context`

```
template <typename OutputIt, typename Char>
using basic_format_context =
    conditional_t<std::is_same<OutputIt, appender>::value, context,
```

[↑ Back to docs](base_h_docs.md)

### `basic_format_parse_context`

```
// Longer aliases for C++20 compatibility.
template <typename Char> using basic_format_parse_context = parse_context<Char>;
using format_parse_context...
```

[↑ Back to docs](base_h_docs.md)

### `basic_specs`

```
// Basic format specifiers for built-in and string types.
class basic_specs {
 private:
```

[↑ Back to docs](base_h_docs.md)

### `basic_string`

```
/**
 * An implementation of `std::basic_string_view` for pre-C++17. It provides a
 * subset of the API. `fmt::basic_string_view` is used for format st...
```

[↑ Back to docs](base_h_docs.md)

### `basic_string_view`

```
/**
 * An implementation of `std::basic_string_view` for pre-C++17. It provides a
 * subset of the API. `fmt::basic_string_view` is used for format st...
```

[↑ Back to docs](base_h_docs.md)

### `because`

```

// Disable [[noreturn]] on MSVC/NVCC because of bogus unreachable code warnings.
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(...
```

[↑ Back to docs](base_h_docs.md)

### `begin`

```

  constexpr auto begin() const noexcept -> iterator { return data_; }
  constexpr auto end() const noexcept -> iterator { return data_ + size_; }
```

[↑ Back to docs](base_h_docs.md)

### `beginning`

```

  /// Returns an iterator to the beginning of the format string range being
  /// parsed.
```

[↑ Back to docs](base_h_docs.md)

### `being`

```
/**
 * Parsing context consisting of a format string range being parsed and an
 * argument counter for automatic indexing.
```

[↑ Back to docs](base_h_docs.md)

### `better`

```

  // Returning by reference generates better code in debug mode.
  FMT_ALWAYS_INLINE operator const string_view&() const { return str; }
```

[↑ Back to docs](base_h_docs.md)

### `between`

```
    -> bool {
// Workaround for incompatibility between clang 14 and libstdc++ consteval-based
// std::is_constant_evaluated: https://github.com/fmtli...
```

[↑ Back to docs](base_h_docs.md)

### `big`

```
    int val = parse_nonnegative_int(begin, end, -1);
    if (val == -1) report_error("number is too big");
    value = val;
```

[↑ Back to docs](base_h_docs.md)

### `bin`

```
// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extension...
```

[↑ Back to docs](base_h_docs.md)

### `binary`

```
// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extension...
```

[↑ Back to docs](base_h_docs.md)

### `bit`

```
#  define FMT_USE_INT128 1
using int128_opt = __int128_t;  // An optional native 128-bit integer.
using uint128_opt = __uint128_t;
```

[↑ Back to docs](base_h_docs.md)

### `bitint`

```
FMT_PRAGMA_CLANG(diagnostic ignored "-Wbit-int-extension")
template <int N> using bitint = _BitInt(N);
template <int N> using ubitint = unsigned _BitI...
```

[↑ Back to docs](base_h_docs.md)

### `bloat`

```
#endif
// A version of FMT_ALWAYS_INLINE to prevent code bloat in debug mode.
#if defined(NDEBUG) || defined(FMT_GCC_OPTIMIZED)
```

[↑ Back to docs](base_h_docs.md)

### `bloating`

```
struct named_arg_store {
  // args_[0].named_args points to named_args to avoid bloating format_args.
  arg_t<Context, NUM_ARGS> args[1 + NUM_ARGS];
```

[↑ Back to docs](base_h_docs.md)

### `body`

```
#elif defined(NDEBUG)
// FMT_ASSERT is not empty to avoid -Wempty-body.
#  define FMT_ASSERT(condition, message) \
```

[↑ Back to docs](base_h_docs.md)

### `bogus`

```

// Disable [[noreturn]] on MSVC/NVCC because of bogus unreachable code warnings.
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(...
```

[↑ Back to docs](base_h_docs.md)

### `bool`

```
// Implementations of enable_if_t and other metafunctions for older systems.
template <bool B, typename T = void>
using enable_if_t = typename std::en...
```

[↑ Back to docs](base_h_docs.md)

### `bool_constant`

```
using conditional_t = typename std::conditional<B, T, F>::type;
template <bool B> using bool_constant = std::integral_constant<bool, B>;
template <typ...
```

[↑ Back to docs](base_h_docs.md)

### `bool_set`

```
             set(type::uint128_type),
  bool_set = set(type::bool_type),
  char_set = set(type::char_type),
```

[↑ Back to docs](base_h_docs.md)

### `bool_type`

```
  uint128_type,
  bool_type,
  char_type,
```

[↑ Back to docs](base_h_docs.md)

### `bool_value`

```
    uint128_opt uint128_value;
    bool bool_value;
    char_type char_value;
```

[↑ Back to docs](base_h_docs.md)

### `bracket_count`

```
    // the format spec, accounting for any nested replacements.
    for (int bracket_count = 0;
         begin != end && (bracket_count > 0 || *begin ...
```

[↑ Back to docs](base_h_docs.md)

### `branches`

```
struct format_arg_store {
  // +1 to workaround a bug in gcc 7.5 that causes duplicated-branches warning.
  using type =
```

[↑ Back to docs](base_h_docs.md)

### `break`

```

// A separate type would result in shorter symbols but break ABI compatibility
// between clang and gcc on ARM (#1919).
```

[↑ Back to docs](base_h_docs.md)

### `broken`

```
#elif defined(__apple_build_version__) && __apple_build_version__ < 14000029L
#  define FMT_USE_CONSTEVAL 0  // consteval is broken in Apple clang < 1...
```

[↑ Back to docs](base_h_docs.md)

### `buf`

```
template <typename Char>
using buffered_context =
    conditional_t<std::is_same<Char, char>::value, context,
```

[↑ Back to docs](base_h_docs.md)

### `buf_capacity`

```
  /// Sets the buffer data and capacity.
  FMT_CONSTEXPR void set(T* buf_data, size_t buf_capacity) noexcept {
    ptr_ = buf_data;
```

[↑ Back to docs](base_h_docs.md)

### `buf_data`

```
  /// Sets the buffer data and capacity.
  FMT_CONSTEXPR void set(T* buf_data, size_t buf_capacity) noexcept {
    ptr_ = buf_data;
```

[↑ Back to docs](base_h_docs.md)

### `buffer`

```
template <typename Char>
using buffered_context =
    conditional_t<std::is_same<Char, char>::value, context,
```

[↑ Back to docs](base_h_docs.md)

### `buffer_size`

```
  OutputIt out_;
  enum { buffer_size = 256 };
  T data_[buffer_size];
```

[↑ Back to docs](base_h_docs.md)

### `buffer_traits`

```

struct buffer_traits {
  constexpr explicit buffer_traits(size_t) {}
```

[↑ Back to docs](base_h_docs.md)

### `buffered_context`

```
template <typename Char>
using buffered_context =
    conditional_t<std::is_same<Char, char>::value, context,
```

[↑ Back to docs](base_h_docs.md)

### `bug`

```
// GCC only allows constexpr member functions in non-literal types since 7.2:
// https://gcc.gnu.org/bugzilla/show_bug.cgi?id=66297.
#  define FMT_USE...
```

[↑ Back to docs](base_h_docs.md)

### `bugs`

```
  //
  // Bitfields are not used because of compiler bugs such as gcc bug 61414.
  enum : unsigned {
```

[↑ Back to docs](base_h_docs.md)

### `bugzilla`

```
// GCC only allows constexpr member functions in non-literal types since 7.2:
// https://gcc.gnu.org/bugzilla/show_bug.cgi?id=66297.
#  define FMT_USE...
```

[↑ Back to docs](base_h_docs.md)

### `built`

```
#endif
#ifdef __has_builtin
#  define FMT_HAS_BUILTIN(x) __has_builtin(x)
```

[↑ Back to docs](base_h_docs.md)

### `builtin_types`

```
using stored_type_constant = std::integral_constant<
    type, Context::builtin_types || TYPE == type::int_type ? TYPE
                               ...
```

[↑ Back to docs](base_h_docs.md)

### `but`

```
#endif
#ifdef __has_cpp_attribute
#  define FMT_HAS_CPP_ATTRIBUTE(x) __has_cpp_attribute(x)
```

[↑ Back to docs](base_h_docs.md)


## C

### `C2893`

```
  template <typename U>
// Workaround for MSVC2019 to fix error C2893: Failed to specialize function
// template 'void fmt::v11::detail::buffer<T>::ap...
```

[↑ Back to docs](base_h_docs.md)

### `CHAR_BIT`

```
#ifndef FMT_MODULE
#  include <limits.h>  // CHAR_BIT
#  include <stdio.h>   // FILE
```

[↑ Back to docs](base_h_docs.md)

### `Call`

```
  FMT_CONSTEXPR void on_replacement_field(int id, const Char* begin) {
    on_format_specs(id, begin, begin);  // Call parse() on empty specs.
  }
```

[↑ Back to docs](base_h_docs.md)

### `Cannot`

```
  FMT_CONSTEXPR value(const T&, custom_tag) {
    // Cannot format an argument; to make type T formattable provide a
    // formatter<T> specializatio...
```

[↑ Back to docs](base_h_docs.md)

### `Casts`

```

// Casts a nonnegative integer to unsigned.
template <typename Int>
```

[↑ Back to docs](base_h_docs.md)

### `Char`

```

template <typename Char>
using unsigned_char = conditional_t<sizeof(Char) == 1, unsigned char, unsigned>;
```

[↑ Back to docs](base_h_docs.md)

### `Character`

```

  // Character (code unit) type is erased to prevent template bloat.
  char fill_data_[max_fill_size] = {' '};
```

[↑ Back to docs](base_h_docs.md)

### `Check`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `Checks`

```

// Checks whether T is a container with contiguous storage.
template <typename T> struct is_contiguous : std::false_type {};
```

[↑ Back to docs](base_h_docs.md)

### `Clears`

```

  /// Clears this buffer.
  FMT_CONSTEXPR void clear() { size_ = 0; }
```

[↑ Back to docs](base_h_docs.md)

### `Common`

```
enum class presentation_type : unsigned char {
  // Common specifiers:
  none = 0,
```

[↑ Back to docs](base_h_docs.md)

### `Constructs`

```

  /// Constructs a string view object from a C string and a size.
  constexpr basic_string_view(const Char* s, size_t count) noexcept
```

[↑ Back to docs](base_h_docs.md)

### `Container`

```

template <typename Container>
auto invoke_back_inserter()
```

[↑ Back to docs](base_h_docs.md)

### `Context`

```

template <typename Context> class basic_format_arg;
template <typename Context> class basic_format_args;
```

[↑ Back to docs](base_h_docs.md)

### `Converts`

```

// Converts a character to ASCII. Returns '\0' on conversion failure.
template <typename Char, FMT_ENABLE_IF(std::is_integral<Char>::value)>
```

[↑ Back to docs](base_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](base_h_docs.md)

### `Creates`

```
/**
 * Creates a runtime format string.
 *
```

[↑ Back to docs](base_h_docs.md)

### `cache`

```
    // If is_packed() returns true then argument values are stored in values_;
    // otherwise they are stored in args_. This is done to improve cach...
```

[↑ Back to docs](base_h_docs.md)

### `call`

```
// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extension...
```

[↑ Back to docs](base_h_docs.md)

### `called`

```
   * the argument type. For example, if the argument type is `double` then
   * `vis(value)` will be called with the value of type `double`.
   */
```

[↑ Back to docs](base_h_docs.md)

### `can`

```
    if (next_arg_id_ < 0) {
      report_error("cannot switch from manual to automatic argument indexing");
      return 0;
```

[↑ Back to docs](base_h_docs.md)

### `cannot`

```
    if (next_arg_id_ < 0) {
      report_error("cannot switch from manual to automatic argument indexing");
      return 0;
```

[↑ Back to docs](base_h_docs.md)

### `cap`

```
  size_t size_;
  size_t capacity_;

```

[↑ Back to docs](base_h_docs.md)

### `capacity`

```
  size_t size_;
  size_t capacity_;

```

[↑ Back to docs](base_h_docs.md)

### `capacity_`

```
  size_t size_;
  size_t capacity_;

```

[↑ Back to docs](base_h_docs.md)

### `case`

```
  //   s - sign
  //   u - uppercase (e.g. 'X' for 'x')
  //   # - alternate form ('#')
```

[↑ Back to docs](base_h_docs.md)

### `cast`

```
  FMT_ASSERT(std::is_unsigned<Int>::value || value >= 0, "negative value");
  return static_cast<make_unsigned_t<Int>>(value);
}
```

[↑ Back to docs](base_h_docs.md)

### `catch`

```
#  define FMT_TRY try
#  define FMT_CATCH(x) catch (x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `causes`

```
struct format_arg_store {
  // +1 to workaround a bug in gcc 7.5 that causes duplicated-branches warning.
  using type =
```

[↑ Back to docs](base_h_docs.md)

### `center`

```

enum class align { none, left, right, center, numeric };
enum class sign { none, minus, plus, space };
```

[↑ Back to docs](base_h_docs.md)

### `cgi`

```
// GCC only allows constexpr member functions in non-literal types since 7.2:
// https://gcc.gnu.org/bugzilla/show_bug.cgi?id=66297.
#  define FMT_USE...
```

[↑ Back to docs](base_h_docs.md)

### `char`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `char16_t`

```
template <> struct is_xchar<wchar_t> : std::true_type {};
template <> struct is_xchar<char16_t> : std::true_type {};
template <> struct is_xchar<char3...
```

[↑ Back to docs](base_h_docs.md)

### `char32_t`

```
template <> struct is_xchar<char16_t> : std::true_type {};
template <> struct is_xchar<char32_t> : std::true_type {};
#ifdef __cpp_char8_t
```

[↑ Back to docs](base_h_docs.md)

### `char8_t`

```
template <> struct is_xchar<char32_t> : std::true_type {};
#ifdef __cpp_char8_t
template <> struct is_xchar<char8_t> : std::true_type {};
```

[↑ Back to docs](base_h_docs.md)

### `char_set`

```
  bool_set = set(type::bool_type),
  char_set = set(type::char_type),
  float_set = set(type::float_type) | set(type::double_type) |
```

[↑ Back to docs](base_h_docs.md)

### `char_t`

```
template <typename T> struct is_xchar : std::false_type {};
template <> struct is_xchar<wchar_t> : std::true_type {};
template <> struct is_xchar<char...
```

[↑ Back to docs](base_h_docs.md)

### `char_type`

```
 public:
  using char_type = Char;
  using iterator = const Char*;
```

[↑ Back to docs](base_h_docs.md)

### `char_value`

```
    bool bool_value;
    char_type char_value;
    float float_value;
```

[↑ Back to docs](base_h_docs.md)

### `character`

```

// Specifies if `T` is a character (code unit) type.
template <typename T> struct is_char : is_xchar<T> {};
```

[↑ Back to docs](base_h_docs.md)

### `characters`

```
 * Formats `args` according to specifications in `fmt`, writes up to `n`
 * characters of the result to the output iterator `out` and returns the tota...
```

[↑ Back to docs](base_h_docs.md)

### `chars`

```

/// Returns the number of chars in the output of `format(fmt, args...)`.
template <typename... T>
```

[↑ Back to docs](base_h_docs.md)

### `check`

```
// Suppresses "conditional expression is constant" warnings.
template <typename T> FMT_ALWAYS_INLINE constexpr auto const_check(T val) -> T {
  return...
```

[↑ Back to docs](base_h_docs.md)

### `check_arg_id`

```

  FMT_CONSTEXPR void do_check_arg_id(int arg_id);

```

[↑ Back to docs](base_h_docs.md)

### `check_char_specs`

```
// Checks char specs and returns true iff the presentation type is char-like.
FMT_CONSTEXPR inline auto check_char_specs(const format_specs& specs) ->...
```

[↑ Back to docs](base_h_docs.md)

### `check_dynamic_spec`

```
  }
  FMT_CONSTEXPR void check_dynamic_spec(int arg_id);
};
```

[↑ Back to docs](base_h_docs.md)

### `check_for_duplicate`

```
template <typename Char>
FMT_CONSTEXPR void check_for_duplicate(named_arg_info<Char>* named_args,
                                       int named_arg...
```

[↑ Back to docs](base_h_docs.md)

### `checked`

```
FMT_CONSTEXPR void parse_context<Char>::do_check_arg_id(int arg_id) {
  // Argument id is only checked at compile time during parsing because
  // for...
```

[↑ Back to docs](base_h_docs.md)

### `checker`

```
template <typename Char, int NUM_ARGS, int NUM_NAMED_ARGS, bool DYNAMIC_NAMES>
class format_string_checker {
 private:
```

[↑ Back to docs](base_h_docs.md)

### `checks`

```
                                                           : type::custom_type>;
// A parse context with extra data used only in compile-time checks.
...
```

[↑ Back to docs](base_h_docs.md)

### `chr`

```
  bin,      // 'b' or 'B'
  chr,      // 'c'

```

[↑ Back to docs](base_h_docs.md)

### `clang`

```
// Detect compiler versions.
#if defined(__clang__) && !defined(__ibmxl__)
#  define FMT_CLANG_VERSION (__clang_major__ * 100 + __clang_minor__)
```

[↑ Back to docs](base_h_docs.md)

### `class`

```
#if !FMT_USE_INT128
enum class int128_opt {};
enum class uint128_opt {};
```

[↑ Back to docs](base_h_docs.md)

### `clear`

```
  FMT_CONSTEXPR void set_alt() { data_ |= alternate_mask; }
  FMT_CONSTEXPR void clear_alt() { data_ &= ~alternate_mask; }

```

[↑ Back to docs](base_h_docs.md)

### `clear_alt`

```
  FMT_CONSTEXPR void set_alt() { data_ |= alternate_mask; }
  FMT_CONSTEXPR void clear_alt() { data_ &= ~alternate_mask; }

```

[↑ Back to docs](base_h_docs.md)

### `client`

```
 * if `std::basic_string_view` is available to prevent issues when a library is
 * compiled with a different `-std` option than the client code (which...
```

[↑ Back to docs](base_h_docs.md)

### `code`

```

// Disable [[noreturn]] on MSVC/NVCC because of bogus unreachable code warnings.
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(...
```

[↑ Back to docs](base_h_docs.md)

### `code_point_length`

```
template <typename Char>
FMT_CONSTEXPR auto code_point_length(const Char* begin) -> int {
  if (const_check(sizeof(Char) != 1)) return 1;
```

[↑ Back to docs](base_h_docs.md)

### `collection`

```
/**
 * A view of a collection of formatting arguments. To avoid lifetime issues it
 * should only be used as a parameter type in type-erased functions...
```

[↑ Back to docs](base_h_docs.md)

### `com`

```

// Detect compiler versions.
#if defined(__clang__) && !defined(__ibmxl__)
```

[↑ Back to docs](base_h_docs.md)

### `compact`

```

// Enable minimal optimizations for more compact code in debug mode.
FMT_PRAGMA_GCC(push_options)
```

[↑ Back to docs](base_h_docs.md)

### `compare`

```
template <typename Char>
FMT_CONSTEXPR auto compare(const Char* s1, const Char* s2, std::size_t n)
    -> int {
```

[↑ Back to docs](base_h_docs.md)

### `compatibility`

```
    -> bool {
// Workaround for incompatibility between clang 14 and libstdc++ consteval-based
// std::is_constant_evaluated: https://github.com/fmtli...
```

[↑ Back to docs](base_h_docs.md)

### `compilation`

```
// than parsing time to allow reusing the same parsed specifiers with
// different sets of arguments (precompilation of format strings).
template <typ...
```

[↑ Back to docs](base_h_docs.md)

### `compile`

```

// Detect compiler versions.
#if defined(__clang__) && !defined(__ibmxl__)
```

[↑ Back to docs](base_h_docs.md)

### `compile_parse_context`

```
template <typename Char>
class compile_parse_context : public parse_context<Char> {
 private:
```

[↑ Back to docs](base_h_docs.md)

### `compile_string`

```
// A base class for compile-time strings.
struct compile_string {};

```

[↑ Back to docs](base_h_docs.md)

### `compiled`

```
 * if `std::basic_string_view` is available to prevent issues when a library is
 * compiled with a different `-std` option than the client code (which...
```

[↑ Back to docs](base_h_docs.md)

### `compiler`

```

// Detect compiler versions.
#if defined(__clang__) && !defined(__ibmxl__)
```

[↑ Back to docs](base_h_docs.md)

### `compilers`

```
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-compiler-warnings/.
// (void)var does not work on many Intel compilers.
template <typename......
```

[↑ Back to docs](base_h_docs.md)

### `compiling`

```
static_assert(!FMT_UNICODE || use_utf8,
              "Unicode support requires compiling with /utf-8");

```

[↑ Back to docs](base_h_docs.md)

### `concept`

```
    void>::value>;
#ifdef __cpp_concepts
template <typename T, typename Char = char>
```

[↑ Back to docs](base_h_docs.md)

### `condition`

```
template <bool B, typename T, typename F>
using conditional_t = typename std::conditional<B, T, F>::type;
template <bool B> using bool_constant = std:...
```

[↑ Back to docs](base_h_docs.md)

### `conditional`

```
template <bool B, typename T, typename F>
using conditional_t = typename std::conditional<B, T, F>::type;
template <bool B> using bool_constant = std:...
```

[↑ Back to docs](base_h_docs.md)

### `conditional_t`

```
template <bool B, typename T, typename F>
using conditional_t = typename std::conditional<B, T, F>::type;
template <bool B> using bool_constant = std:...
```

[↑ Back to docs](base_h_docs.md)

### `considerations`

```
 * implicitly converted to `format_args`. `Context` can be omitted in which case
 * it defaults to `context`. See `arg` for lifetime considerations.
 ...
```

[↑ Back to docs](base_h_docs.md)

### `consisting`

```
/**
 * Parsing context consisting of a format string range being parsed and an
 * argument counter for automatic indexing.
```

[↑ Back to docs](base_h_docs.md)

### `const`

```

// Detect C++14 relaxed constexpr.
#ifdef FMT_USE_CONSTEXPR
```

[↑ Back to docs](base_h_docs.md)

### `const_cast`

```
  FMT_INLINE value(volatile void* x FMT_BUILTIN)
      : pointer(const_cast<const void*>(x)) {}
  FMT_INLINE value(const volatile void* x FMT_BUILTIN)
```

[↑ Back to docs](base_h_docs.md)

### `const_check`

```
// Suppresses "conditional expression is constant" warnings.
template <typename T> FMT_ALWAYS_INLINE constexpr auto const_check(T val) -> T {
  return...
```

[↑ Back to docs](base_h_docs.md)

### `const_reference`

```
  using value_type = T;
  using const_reference = const T&;

```

[↑ Back to docs](base_h_docs.md)

### `constant`

```

// Detect consteval, C++20 constexpr extensions and std::is_constant_evaluated.
#if !defined(__cpp_lib_is_constant_evaluated)
```

[↑ Back to docs](base_h_docs.md)

### `consteval`

```

// Detect consteval, C++20 constexpr extensions and std::is_constant_evaluated.
#if !defined(__cpp_lib_is_constant_evaluated)
```

[↑ Back to docs](base_h_docs.md)

### `constexpr`

```

// Detect C++14 relaxed constexpr.
#ifdef FMT_USE_CONSTEXPR
```

[↑ Back to docs](base_h_docs.md)

### `constructor`

```
struct formatter {
  // A deleted default constructor indicates a disabled formatter.
  formatter() = delete;
```

[↑ Back to docs](base_h_docs.md)

### `contain`

```
    It, bool_constant<std::is_same<
            decltype(adl::invoke_back_inserter<typename It::container_type>()),
            It>::value>> : std::tr...
```

[↑ Back to docs](base_h_docs.md)

### `container`

```
    It, bool_constant<std::is_same<
            decltype(adl::invoke_back_inserter<typename It::container_type>()),
            It>::value>> : std::tr...
```

[↑ Back to docs](base_h_docs.md)

### `container_buffer`

```
template <typename Container>
class container_buffer : public buffer<typename Container::value_type> {
 private:
```

[↑ Back to docs](base_h_docs.md)

### `container_type`

```
    It, bool_constant<std::is_same<
            decltype(adl::invoke_back_inserter<typename It::container_type>()),
            It>::value>> : std::tr...
```

[↑ Back to docs](base_h_docs.md)

### `contains`

```
 private:
  // A descriptor that contains information about formatting arguments.
  // If the number of arguments is less or equal to max_packed_args ...
```

[↑ Back to docs](base_h_docs.md)

### `content`

```
    // If id is out of range, it means we do not know the type and cannot parse
    // the format at compile time. Instead, skip over content until we...
```

[↑ Back to docs](base_h_docs.md)

### `context`

```
#if (FMT_GCC_VERSION && FMT_GCC_VERSION < 500) || FMT_MSC_VERSION
// A workaround for gcc 4.9 & MSVC v141 to make void_t work in a SFINAE context.
tem...
```

[↑ Back to docs](base_h_docs.md)

### `context_`

```
  named_arg_info<Char> named_args_[max_of(1, NUM_NAMED_ARGS)];
  compile_parse_context<Char> context_;

```

[↑ Back to docs](base_h_docs.md)

### `contiguous`

```

// Checks whether T is a container with contiguous storage.
template <typename T> struct is_contiguous : std::false_type {};
```

[↑ Back to docs](base_h_docs.md)

### `conversion`

```

// Converts a character to ASCII. Returns '\0' on conversion failure.
template <typename Char, FMT_ENABLE_IF(std::is_integral<Char>::value)>
```

[↑ Back to docs](base_h_docs.md)

### `converted`

```

// An array of references to arguments. It can be implicitly converted to
// `basic_format_args` for passing into type-erased formatting functions
```

[↑ Back to docs](base_h_docs.md)

### `convertible`

```
                                 typename T::value_type(), 0))>>
    : std::is_convertible<decltype(std::declval<T>().data()),
                       ...
```

[↑ Back to docs](base_h_docs.md)

### `copied`

```
    // may require more code (at least on x86-64) even if the same amount of
    // data is actually copied to stack. It saves ~10% on the bloat test....
```

[↑ Back to docs](base_h_docs.md)

### `copy`

```

  FMT_CONSTEXPR void copy_fill_from(const basic_specs& specs) {
    set_fill_size(specs.fill_size());
```

[↑ Back to docs](base_h_docs.md)

### `copy_fill_from`

```

  FMT_CONSTEXPR void copy_fill_from(const basic_specs& specs) {
    set_fill_size(specs.fill_size());
```

[↑ Back to docs](base_h_docs.md)

### `core`

```

// Maps core type T to the corresponding type enum constant.
template <typename T, typename Char>
```

[↑ Back to docs](base_h_docs.md)

### `corresponding`

```

// Maps core type T to the corresponding type enum constant.
template <typename T, typename Char>
```

[↑ Back to docs](base_h_docs.md)

### `cost`

```

// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extensio...
```

[↑ Back to docs](base_h_docs.md)

### `costexpr`

```
    if (std::is_same<Char, char>::value && !detail::is_constant_evaluated()) {
      size_ = __builtin_strlen(detail::narrow(s));  // strlen is not co...
```

[↑ Back to docs](base_h_docs.md)

### `count`

```
  /// Constructs a string view object from a C string and a size.
  constexpr basic_string_view(const Char* s, size_t count) noexcept
      : data_(s)...
```

[↑ Back to docs](base_h_docs.md)

### `count_`

```

template <typename... Args> constexpr auto count_named_args() -> int {
  return count<is_named_arg<Args>::value...>();
```

[↑ Back to docs](base_h_docs.md)

### `count_named_args`

```

template <typename... Args> constexpr auto count_named_args() -> int {
  return count<is_named_arg<Args>::value...>();
```

[↑ Back to docs](base_h_docs.md)

### `count_static_named_args`

```
}
template <typename... Args> constexpr auto count_static_named_args() -> int {
  return count<is_static_named_arg<Args>::value...>();
```

[↑ Back to docs](base_h_docs.md)

### `counter`

```
 * Parsing context consisting of a format string range being parsed and an
 * argument counter for automatic indexing.
 */
```

[↑ Back to docs](base_h_docs.md)

### `counting_buffer`

```
// A buffer that counts the number of code units written discarding the output.
template <typename T = char> class counting_buffer : public buffer<T> ...
```

[↑ Back to docs](base_h_docs.md)

### `counts`

```

// A buffer that counts the number of code units written discarding the output.
template <typename T = char> class counting_buffer : public buffer<T>...
```

[↑ Back to docs](base_h_docs.md)

### `crash`

```
  ~iterator_buffer() {
    // Don't crash if flush fails during unwinding.
    FMT_TRY { flush(); }
```

[↑ Back to docs](base_h_docs.md)

### `cstring_set`

```
  string_set = set(type::string_type),
  cstring_set = set(type::cstring_type),
  pointer_set = set(type::pointer_type)
```

[↑ Back to docs](base_h_docs.md)

### `cstring_type`

```
  last_numeric_type = long_double_type,
  cstring_type,
  string_type,
```

[↑ Back to docs](base_h_docs.md)

### `ctor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](base_h_docs.md)

### `ctx`

```
template <typename Char, typename T, typename U = remove_const_t<T>>
auto has_formatter_impl(T* p, buffered_context<Char>* ctx = nullptr)
    -> declt...
```

[↑ Back to docs](base_h_docs.md)

### `current_state`

```
  struct {
    state current_state = state::start;
    FMT_CONSTEXPR void operator()(state s, bool valid = true) {
```

[↑ Back to docs](base_h_docs.md)

### `custom`

```
  pointer_type,
  custom_type
};
```

[↑ Back to docs](base_h_docs.md)

### `custom_`

```
  pointer_type,
  custom_type
};
```

[↑ Back to docs](base_h_docs.md)

### `custom_tag`

```

struct custom_tag {};

```

[↑ Back to docs](base_h_docs.md)

### `custom_type`

```
  pointer_type,
  custom_type
};
```

[↑ Back to docs](base_h_docs.md)

### `custom_value`

```

template <typename Context> struct custom_value {
  using char_type = typename Context::char_type;
```

[↑ Back to docs](base_h_docs.md)

### `cxx_relaxed_constexpr`

```
#  define FMT_USE_CONSTEXPR 0  // https://github.com/fmtlib/fmt/issues/1628
#elif FMT_HAS_FEATURE(cxx_relaxed_constexpr) || FMT_MSC_VERSION >= 1912
# ...
```

[↑ Back to docs](base_h_docs.md)

### `cycles`

```
 protected:
  // Don't initialize ptr_ since it is not accessed to save a few cycles.
  FMT_MSC_WARNING(suppress : 26495)
```

[↑ Back to docs](base_h_docs.md)


## D

### `D110485`

```
#  define FMT_NO_UNIQUE_ADDRESS [[no_unique_address]]
// VS2019 v16.10 and later except clang-cl (https://reviews.llvm.org/D110485).
#elif FMT_MSC_VER...
```

[↑ Back to docs](base_h_docs.md)

### `DEPRECATED`

```

#ifdef FMT_DEPRECATED
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `DESC`

```
template <typename Context, int NUM_ARGS, int NUM_NAMED_ARGS,
          unsigned long long DESC>
struct named_arg_store {
```

[↑ Back to docs](base_h_docs.md)

### `DYNAMIC_NAMES`

```

template <typename Char, int NUM_ARGS, int NUM_NAMED_ARGS, bool DYNAMIC_NAMES>
class format_string_checker {
```

[↑ Back to docs](base_h_docs.md)

### `Dangling`

```
 *     void vlog(fmt::string_view fmt, fmt::format_args args);  // OK
 *     fmt::format_args args = fmt::make_format_args();  // Dangling reference
 ...
```

[↑ Back to docs](base_h_docs.md)

### `Data`

```
 private:
  // Data is arranged as follows:
  //
```

[↑ Back to docs](base_h_docs.md)

### `Detect`

```

// Detect compiler versions.
#if defined(__clang__) && !defined(__ibmxl__)
```

[↑ Back to docs](base_h_docs.md)

### `Disable`

```

// Disable [[noreturn]] on MSVC/NVCC because of bogus unreachable code warnings.
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(...
```

[↑ Back to docs](base_h_docs.md)

### `Don`

```
 protected:
  // Don't initialize ptr_ since it is not accessed to save a few cycles.
  FMT_MSC_WARNING(suppress : 26495)
```

[↑ Back to docs](base_h_docs.md)

### `data`

```
                                 typename T::value_type(), 0))>>
    : std::is_convertible<decltype(std::declval<T>().data()),
                       ...
```

[↑ Back to docs](base_h_docs.md)

### `data_`

```
 private:
  const Char* data_;
  size_t size_;
```

[↑ Back to docs](base_h_docs.md)

### `deal`

```

// To minimize the number of types we need to deal with, long is translated
// either to int or to long long depending on its size.
```

[↑ Back to docs](base_h_docs.md)

### `debug`

```

// Enable minimal optimizations for more compact code in debug mode.
FMT_PRAGMA_GCC(push_options)
```

[↑ Back to docs](base_h_docs.md)

### `dec`

```
#  if defined(FMT_LIB_EXPORT)
#    define FMT_API __declspec(dllexport)
#  elif defined(FMT_SHARED)
```

[↑ Back to docs](base_h_docs.md)

### `decay`

```
using underlying_t = typename std::underlying_type<T>::type;
template <typename T> using decay_t = typename std::decay<T>::type;
using nullptr_t = dec...
```

[↑ Back to docs](base_h_docs.md)

### `decay_t`

```
using underlying_t = typename std::underlying_type<T>::type;
template <typename T> using decay_t = typename std::decay<T>::type;
using nullptr_t = dec...
```

[↑ Back to docs](base_h_docs.md)

### `declarations`

```

// Parsing-related public API and forward declarations.
FMT_BEGIN_EXPORT
```

[↑ Back to docs](base_h_docs.md)

### `decltype`

```
template <typename T> using decay_t = typename std::decay<T>::type;
using nullptr_t = decltype(nullptr);

```

[↑ Back to docs](base_h_docs.md)

### `declval`

```
template <typename T>
struct is_std_string_like<T, void_t<decltype(std::declval<T>().find_first_of(
                                 typename T::value...
```

[↑ Back to docs](base_h_docs.md)

### `deducing`

```
// Constructs fmt::basic_string_view<Char> from types implicitly convertible
// to it, deducing Char. Explicitly convertible types such as the ones re...
```

[↑ Back to docs](base_h_docs.md)

### `deduction`

```
/// A compile-time format string. Use `format_string` in the public API to
/// prevent type deduction.
template <typename... T> struct fstring {
```

[↑ Back to docs](base_h_docs.md)

### `default`

```
#elif defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
#  define FMT_API FMT_VISIBILITY("default")
#endif
```

[↑ Back to docs](base_h_docs.md)

### `default_value`

```

constexpr auto is_constant_evaluated(bool default_value = false) noexcept
    -> bool {
```

[↑ Back to docs](base_h_docs.md)

### `defaults`

```
 * implicitly converted to `format_args`. `Context` can be omitted in which case
 * it defaults to `context`. See `arg` for lifetime considerations.
 ...
```

[↑ Back to docs](base_h_docs.md)

### `define`

```
#ifndef FMT_BASE_H_
#define FMT_BASE_H_

```

[↑ Back to docs](base_h_docs.md)

### `defined`

```

#if defined(FMT_IMPORT_STD) && !defined(FMT_MODULE)
#  define FMT_MODULE
```

[↑ Back to docs](base_h_docs.md)

### `definition`

```
#ifdef FMT_USE_CONSTEXPR
// Use the provided definition.
#elif FMT_GCC_VERSION >= 702 && FMT_CPLUSPLUS >= 201402L
```

[↑ Back to docs](base_h_docs.md)

### `delete`

```

  constexpr basic_string_view(nullptr_t) = delete;

```

[↑ Back to docs](base_h_docs.md)

### `deleted`

```
struct formatter {
  // A deleted default constructor indicates a disabled formatter.
  formatter() = delete;
```

[↑ Back to docs](base_h_docs.md)

### `dependency`

```
// A heuristic to detect std::string and std::[experimental::]string_view.
// It is mainly used to avoid dependency on <[experimental/]string_view>.
t...
```

[↑ Back to docs](base_h_docs.md)

### `depending`

```
// To minimize the number of types we need to deal with, long is translated
// either to int or to long long depending on its size.
enum { long_short ...
```

[↑ Back to docs](base_h_docs.md)

### `deprecated`

```
// Use the provided definition.
#elif FMT_HAS_CPP14_ATTRIBUTE(deprecated)
#  define FMT_DEPRECATED [[deprecated]]
```

[↑ Back to docs](base_h_docs.md)

### `desc_`

```
  // per formatting function call.
  unsigned long long desc_;
  union {
```

[↑ Back to docs](base_h_docs.md)

### `described`

```
namespace detail {
// Suppresses "unused variable" warnings with the method described in
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-comp...
```

[↑ Back to docs](base_h_docs.md)

### `descriptor`

```
template <typename Context, typename... T, size_t NUM_ARGS = sizeof...(T)>
constexpr auto make_descriptor() -> unsigned long long {
  return NUM_ARGS ...
```

[↑ Back to docs](base_h_docs.md)

### `detail`

```

namespace detail {
// Suppresses "unused variable" warnings with the method described in
```

[↑ Back to docs](base_h_docs.md)

### `detect`

```

// A heuristic to detect std::string and std::[experimental::]string_view.
// It is mainly used to avoid dependency on <[experimental/]string_view>.
```

[↑ Back to docs](base_h_docs.md)

### `dev`

```
    // Cannot format an argument; to make type T formattable provide a
    // formatter<T> specialization: https://fmt.dev/latest/api.html#udt.
    ty...
```

[↑ Back to docs](base_h_docs.md)

### `diagnostic`

```
#endif
FMT_PRAGMA_CLANG(diagnostic push)

```

[↑ Back to docs](base_h_docs.md)

### `different`

```
 * if `std::basic_string_view` is available to prevent issues when a library is
 * compiled with a different `-std` option than the client code (which...
```

[↑ Back to docs](base_h_docs.md)

### `digit`

```
// Parses the range [begin, end) as an unsigned integer. This function assumes
// that the range is non-empty and the first character is a digit.
temp...
```

[↑ Back to docs](base_h_docs.md)

### `digits10`

```
  begin = p;
  int digits10 = static_cast<int>(sizeof(int) * CHAR_BIT * 3 / 10);
  if (num_digits <= digits10) return static_cast<int>(value);
```

[↑ Back to docs](base_h_docs.md)

### `directly`

```
/// A contiguous memory buffer with an optional growing ability. It is an
/// internal class and shouldn't be used directly, only via `memory_buffer`....
```

[↑ Back to docs](base_h_docs.md)

### `disabled`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `disallowed`

```
        std::is_same<T, char>::value || std::is_same<T, char_type>::value,
        "mixing character types is disallowed");
  }
```

[↑ Back to docs](base_h_docs.md)

### `discarding`

```

// A buffer that counts the number of code units written discarding the output.
template <typename T = char> class counting_buffer : public buffer<T>...
```

[↑ Back to docs](base_h_docs.md)

### `dispatching`

```
  /**
   * Visits an argument dispatching to the appropriate visit method based on
   * the argument type. For example, if the argument type is `doubl...
```

[↑ Back to docs](base_h_docs.md)

### `dllexport`

```
#  if defined(FMT_LIB_EXPORT)
#    define FMT_API __declspec(dllexport)
#  elif defined(FMT_SHARED)
```

[↑ Back to docs](base_h_docs.md)

### `dllimport`

```
#  elif defined(FMT_SHARED)
#    define FMT_API __declspec(dllimport)
#  endif
```

[↑ Back to docs](base_h_docs.md)

### `do_check_arg_id`

```

  FMT_CONSTEXPR void do_check_arg_id(int arg_id);

```

[↑ Back to docs](base_h_docs.md)

### `does`

```
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-compiler-warnings/.
// (void)var does not work on many Intel compilers.
template <typename......
```

[↑ Back to docs](base_h_docs.md)

### `done`

```
    // If is_packed() returns true then argument values are stored in values_;
    // otherwise they are stored in args_. This is done to improve cach...
```

[↑ Back to docs](base_h_docs.md)

### `double`

```
  float_type,
  double_type,
  long_double_type,
```

[↑ Back to docs](base_h_docs.md)

### `double_type`

```
  float_type,
  double_type,
  long_double_type,
```

[↑ Back to docs](base_h_docs.md)

### `double_value`

```
    float float_value;
    double double_value;
    long double long_double_value;
```

[↑ Back to docs](base_h_docs.md)

### `duplicate`

```
template <typename Char>
FMT_CONSTEXPR void check_for_duplicate(named_arg_info<Char>* named_args,
                                       int named_arg...
```

[↑ Back to docs](base_h_docs.md)

### `duplicated`

```
struct format_arg_store {
  // +1 to workaround a bug in gcc 7.5 that causes duplicated-branches warning.
  using type =
```

[↑ Back to docs](base_h_docs.md)

### `during`

```
  ~iterator_buffer() {
    // Don't crash if flush fails during unwinding.
    FMT_TRY { flush(); }
```

[↑ Back to docs](base_h_docs.md)

### `dynamic`

```
  //
  //   w - dynamic width info
  //   p - dynamic precision info
```

[↑ Back to docs](base_h_docs.md)

### `dynamic_format_specs`

```
// different sets of arguments (precompilation of format strings).
template <typename Char = char> struct dynamic_format_specs : format_specs {
  arg_...
```

[↑ Back to docs](base_h_docs.md)

### `dynamic_precision`

```

  FMT_CONSTEXPR auto dynamic_precision() const -> arg_id_kind {
    return static_cast<arg_id_kind>((data_ & precision_mask) >>
```

[↑ Back to docs](base_h_docs.md)

### `dynamic_spec_handler`

```

template <typename Char> struct dynamic_spec_handler {
  parse_context<Char>& ctx;
```

[↑ Back to docs](base_h_docs.md)

### `dynamic_width`

```

  constexpr auto dynamic_width() const -> arg_id_kind {
    return static_cast<arg_id_kind>((data_ & width_mask) >> width_shift);
```

[↑ Back to docs](base_h_docs.md)


## E

### `Enable`

```

// Enable minimal optimizations for more compact code in debug mode.
FMT_PRAGMA_GCC(push_options)
```

[↑ Back to docs](base_h_docs.md)

### `Error`

```
      std::is_constructible<formatter<mapped_type, Char>>::value;
  if (!formattable) return ctx.begin();  // Error is reported in the value ctor.
  u...
```

[↑ Back to docs](base_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](base_h_docs.md)

### `Explicitly`

```
// Constructs fmt::basic_string_view<Char> from types implicitly convertible
// to it, deducing Char. Explicitly convertible types such as the ones re...
```

[↑ Back to docs](base_h_docs.md)

### `Extra`

```
// An enable_if helper to be used in template parameters which results in much
// shorter symbols: https://godbolt.org/z/sWw4vP. Extra parentheses are...
```

[↑ Back to docs](base_h_docs.md)

### `Extracts`

```

// Extracts a reference to the container from *insert_iterator.
template <typename OutputIt>
```

[↑ Back to docs](base_h_docs.md)

### `either`

```
// To minimize the number of types we need to deal with, long is translated
// either to int or to long long depending on its size.
enum { long_short ...
```

[↑ Back to docs](base_h_docs.md)

### `element`

```

  // Tries resizing the buffer to contain `count` elements. If T is a POD type
  // the new elements may not be initialized.
```

[↑ Back to docs](base_h_docs.md)

### `elements`

```

  // Tries resizing the buffer to contain `count` elements. If T is a POD type
  // the new elements may not be initialized.
```

[↑ Back to docs](base_h_docs.md)

### `elif`

```
#  define FMT_ICC_VERSION __ICL
#elif defined(__INTEL_COMPILER)
#  define FMT_ICC_VERSION __INTEL_COMPILER
```

[↑ Back to docs](base_h_docs.md)

### `else`

```
#  define FMT_CLANG_VERSION (__clang_major__ * 100 + __clang_minor__)
#else
#  define FMT_CLANG_VERSION 0
```

[↑ Back to docs](base_h_docs.md)

### `empty`

```
#elif defined(NDEBUG)
// FMT_ASSERT is not empty to avoid -Wempty-body.
#  define FMT_ASSERT(condition, message) \
```

[↑ Back to docs](base_h_docs.md)

### `enable_if`

```

#  include <type_traits>  // std::enable_if
#endif
```

[↑ Back to docs](base_h_docs.md)

### `enable_if_t`

```

// Implementations of enable_if_t and other metafunctions for older systems.
template <bool B, typename T = void>
```

[↑ Back to docs](base_h_docs.md)

### `encode_types`

```

template <typename> constexpr auto encode_types() -> unsigned long long {
  return 0;
```

[↑ Back to docs](base_h_docs.md)

### `encoding`

```

// Check if the literal encoding is UTF-8.
enum { is_utf8_enabled = "\u00A7"[1] == '\xA7' };
```

[↑ Back to docs](base_h_docs.md)

### `end`

```
#  define FMT_MODULE
#endif

```

[↑ Back to docs](base_h_docs.md)

### `endif`

```
#  define FMT_MODULE
#endif

```

[↑ Back to docs](base_h_docs.md)

### `enter_state`

```
    }
  } enter_state;

```

[↑ Back to docs](base_h_docs.md)

### `enum`

```
#if !FMT_USE_INT128
enum class int128_opt {};
enum class uint128_opt {};
```

[↑ Back to docs](base_h_docs.md)

### `equal`

```
  // A descriptor that contains information about formatting arguments.
  // If the number of arguments is less or equal to max_packed_args then
  // ...
```

[↑ Back to docs](base_h_docs.md)

### `erased`

```

  // Character (code unit) type is erased to prevent template bloat.
  char fill_data_[max_fill_size] = {' '};
```

[↑ Back to docs](base_h_docs.md)

### `error`

```

/// Reports a format error at compile time or, via a `format_error` exception,
/// at runtime.
```

[↑ Back to docs](base_h_docs.md)

### `error_value`

```
FMT_CONSTEXPR auto parse_nonnegative_int(const Char*& begin, const Char* end,
                                         int error_value) noexcept -> in...
```

[↑ Back to docs](base_h_docs.md)

### `errors`

```
// Maps formatting argument types to natively supported types or user-defined
// types with formatters. Returns void on errors to be SFINAE-friendly.
...
```

[↑ Back to docs](base_h_docs.md)

### `even`

```
#endif
// A version of FMT_ALWAYS_INLINE to prevent code bloat in debug mode.
#if defined(NDEBUG) || defined(FMT_GCC_OPTIMIZED)
```

[↑ Back to docs](base_h_docs.md)

### `example`

```
   * Visits an argument dispatching to the appropriate visit method based on
   * the argument type. For example, if the argument type is `double` the...
```

[↑ Back to docs](base_h_docs.md)

### `except`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `exception`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `exceptions`

```

// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
```

[↑ Back to docs](base_h_docs.md)

### `excluded`

```
// to it, deducing Char. Explicitly convertible types such as the ones returned
// from FMT_STRING are intentionally excluded.
template <typename Char...
```

[↑ Back to docs](base_h_docs.md)

### `exp`

```

// Detect C++14 relaxed constexpr.
#ifdef FMT_USE_CONSTEXPR
```

[↑ Back to docs](base_h_docs.md)

### `experimental`

```

// A heuristic to detect std::string and std::[experimental::]string_view.
// It is mainly used to avoid dependency on <[experimental/]string_view>.
```

[↑ Back to docs](base_h_docs.md)

### `explicit`

```

  constexpr explicit parse_context(basic_string_view<Char> fmt,
                                   int next_arg_id = 0)
```

[↑ Back to docs](base_h_docs.md)

### `expr`

```

// Detect C++14 relaxed constexpr.
#ifdef FMT_USE_CONSTEXPR
```

[↑ Back to docs](base_h_docs.md)

### `expression`

```

// Suppresses "conditional expression is constant" warnings.
template <typename T> FMT_ALWAYS_INLINE constexpr auto const_check(T val) -> T {
```

[↑ Back to docs](base_h_docs.md)

### `extension`

```

// Detect consteval, C++20 constexpr extensions and std::is_constant_evaluated.
#if !defined(__cpp_lib_is_constant_evaluated)
```

[↑ Back to docs](base_h_docs.md)

### `extensions`

```

// Detect consteval, C++20 constexpr extensions and std::is_constant_evaluated.
#if !defined(__cpp_lib_is_constant_evaluated)
```

[↑ Back to docs](base_h_docs.md)

### `extra`

```
                                                           : type::custom_type>;
// A parse context with extra data used only in compile-time checks.
...
```

[↑ Back to docs](base_h_docs.md)


## F

### `FILE`

```
#  include <limits.h>  // CHAR_BIT
#  include <stdio.h>   // FILE
#  include <string.h>  // memcmp
```

[↑ Back to docs](base_h_docs.md)

### `FMT_ALWAYS_INLINE`

```

#ifdef FMT_ALWAYS_INLINE
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_API`

```
#  if defined(FMT_LIB_EXPORT)
#    define FMT_API __declspec(dllexport)
#  elif defined(FMT_SHARED)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_APPLY_VARIADIC`

```

#define FMT_APPLY_VARIADIC(expr) \
  using unused = int[];          \
```

[↑ Back to docs](base_h_docs.md)

### `FMT_ASSERT`

```

#if defined(FMT_ASSERT)
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BASE_H_`

```

#ifndef FMT_BASE_H_
#define FMT_BASE_H_
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BEGIN_EXPORT`

```
#  define FMT_EXPORT
#  define FMT_BEGIN_EXPORT
#  define FMT_END_EXPORT
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

#ifndef FMT_BEGIN_NAMESPACE
#  define FMT_BEGIN_NAMESPACE \
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BUILTIN`

```

// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extensio...
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BUILTIN_TYPE`

```

// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extensio...
```

[↑ Back to docs](base_h_docs.md)

### `FMT_BUILTIN_TYPES`

```
// per-call binary size by passing built-in types through the extension API.
#ifndef FMT_BUILTIN_TYPES
#  define FMT_BUILTIN_TYPES 1
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CATCH`

```
#  define FMT_TRY try
#  define FMT_CATCH(x) catch (x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CLANG_VERSION`

```
#if defined(__clang__) && !defined(__ibmxl__)
#  define FMT_CLANG_VERSION (__clang_major__ * 100 + __clang_minor__)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CONSTEVAL`

```
#if FMT_USE_CONSTEVAL
#  define FMT_CONSTEVAL consteval
#  define FMT_CONSTEXPR20 constexpr
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CONSTEXPR`

```
#if FMT_USE_CONSTEXPR
#  define FMT_CONSTEXPR constexpr
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CONSTEXPR20`

```
#  define FMT_CONSTEVAL consteval
#  define FMT_CONSTEXPR20 constexpr
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_CPLUSPLUS`

```
#ifdef _MSVC_LANG
#  define FMT_CPLUSPLUS _MSVC_LANG
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_DEPRECATED`

```

#ifdef FMT_DEPRECATED
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_DOC`

```
// to workaround a bug in MSVC 2019 (see #1140 and #1186).
#ifdef FMT_DOC
#  define FMT_ENABLE_IF(...)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_ENABLE_IF`

```
#ifdef FMT_DOC
#  define FMT_ENABLE_IF(...)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_END_EXPORT`

```
#  define FMT_BEGIN_EXPORT
#  define FMT_END_EXPORT
#endif
```

[↑ Back to docs](base_h_docs.md)

### `FMT_END_NAMESPACE`

```
    inline namespace v11 {
#  define FMT_END_NAMESPACE \
    }                       \
```

[↑ Back to docs](base_h_docs.md)

### `FMT_ENFORCE_COMPILE_STRING`

```
    if (FMT_USE_CONSTEVAL) parse_format_string<char>(s, checker(s, arg_pack()));
#ifdef FMT_ENFORCE_COMPILE_STRING
    static_assert(
```

[↑ Back to docs](base_h_docs.md)

### `FMT_EXPORT`

```

#ifndef FMT_EXPORT
#  define FMT_EXPORT
```

[↑ Back to docs](base_h_docs.md)

### `FMT_FALLTHROUGH`

```
#if FMT_HAS_CPP17_ATTRIBUTE(fallthrough)
#  define FMT_FALLTHROUGH [[fallthrough]]
#elif defined(__clang__)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_GCC_OPTIMIZED`

```
FMT_PRAGMA_GCC(optimize("Og"))
#  define FMT_GCC_OPTIMIZED
#endif
```

[↑ Back to docs](base_h_docs.md)

### `FMT_GCC_VERSION`

```
#if defined(__GNUC__) && !defined(__clang__) && !defined(__INTEL_COMPILER)
#  define FMT_GCC_VERSION (__GNUC__ * 100 + __GNUC_MINOR__)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_GLIBCXX_RELEASE`

```
#ifdef _GLIBCXX_RELEASE
#  define FMT_GLIBCXX_RELEASE _GLIBCXX_RELEASE
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_BUILTIN`

```
#ifdef __has_builtin
#  define FMT_HAS_BUILTIN(x) __has_builtin(x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_CPP14_ATTRIBUTE`

```

#define FMT_HAS_CPP14_ATTRIBUTE(attribute) \
  (FMT_CPLUSPLUS >= 201402L && FMT_HAS_CPP_ATTRIBUTE(attribute))
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_CPP17_ATTRIBUTE`

```

#define FMT_HAS_CPP17_ATTRIBUTE(attribute) \
  (FMT_CPLUSPLUS >= 201703L && FMT_HAS_CPP_ATTRIBUTE(attribute))
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_CPP_ATTRIBUTE`

```
#ifdef __has_cpp_attribute
#  define FMT_HAS_CPP_ATTRIBUTE(x) __has_cpp_attribute(x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_FEATURE`

```
#ifdef __has_feature
#  define FMT_HAS_FEATURE(x) __has_feature(x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HAS_INCLUDE`

```
#ifdef __has_include
#  define FMT_HAS_INCLUDE(x) __has_include(x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_HEADER_ONLY`

```

#if !defined(FMT_HEADER_ONLY) && FMT_WIN32
#  if defined(FMT_LIB_EXPORT)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_ICC_VERSION`

```
#if defined(__ICL)
#  define FMT_ICC_VERSION __ICL
#elif defined(__INTEL_COMPILER)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_IMPORT_STD`

```

#if defined(FMT_IMPORT_STD) && !defined(FMT_MODULE)
#  define FMT_MODULE
```

[↑ Back to docs](base_h_docs.md)

### `FMT_INLINE`

```
#if defined(NDEBUG) || defined(FMT_GCC_OPTIMIZED)
#  define FMT_INLINE FMT_ALWAYS_INLINE
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_LIBCPP_VERSION`

```
#ifdef _LIBCPP_VERSION
#  define FMT_LIBCPP_VERSION _LIBCPP_VERSION
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_LIB_EXPORT`

```
#if !defined(FMT_HEADER_ONLY) && FMT_WIN32
#  if defined(FMT_LIB_EXPORT)
#    define FMT_API __declspec(dllexport)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_MODULE`

```

#if defined(FMT_IMPORT_STD) && !defined(FMT_MODULE)
#  define FMT_MODULE
```

[↑ Back to docs](base_h_docs.md)

### `FMT_MSC_VERSION`

```
#if defined(_MSC_VER)
#  define FMT_MSC_VERSION _MSC_VER
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_MSC_WARNING`

```
#if FMT_MSC_VERSION
#  define FMT_MSC_WARNING(...) __pragma(warning(__VA_ARGS__))
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_NODISCARD`

```

#ifdef FMT_NODISCARD
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_NORETURN`

```
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(__NVCC__)
#  define FMT_NORETURN [[noreturn]]
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_NO_UNIQUE_ADDRESS`

```

#ifdef FMT_NO_UNIQUE_ADDRESS
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_OPTIMIZE_SIZE`

```

#ifndef FMT_OPTIMIZE_SIZE
#  define FMT_OPTIMIZE_SIZE 0
```

[↑ Back to docs](base_h_docs.md)

### `FMT_PRAGMA_CLANG`

```
#if FMT_CLANG_VERSION
#  define FMT_PRAGMA_CLANG(x) FMT_PRAGMA_IMPL(clang x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_PRAGMA_GCC`

```
// and an nvhpc warning: https://github.com/fmtlib/fmt/pull/2582.
#  define FMT_PRAGMA_GCC(x) FMT_PRAGMA_IMPL(GCC x)
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_PRAGMA_IMPL`

```
// Detect pragmas.
#define FMT_PRAGMA_IMPL(x) _Pragma(#x)
#if FMT_GCC_VERSION >= 504 && !defined(__NVCOMPILER)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_SHARED`

```
#    define FMT_API __declspec(dllexport)
#  elif defined(FMT_SHARED)
#    define FMT_API __declspec(dllimport)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_STRING`

```
// to it, deducing Char. Explicitly convertible types such as the ones returned
// from FMT_STRING are intentionally excluded.
template <typename Char...
```

[↑ Back to docs](base_h_docs.md)

### `FMT_TRY`

```
#if FMT_USE_EXCEPTIONS
#  define FMT_TRY try
#  define FMT_CATCH(x) catch (x)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_TYPE_CONSTANT`

```

#define FMT_TYPE_CONSTANT(Type, constant) \
  template <typename Char>                \
```

[↑ Back to docs](base_h_docs.md)

### `FMT_UNICODE`

```

#ifndef FMT_UNICODE
#  define FMT_UNICODE 1
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_BITINT`

```

#ifndef FMT_USE_BITINT
#  define FMT_USE_BITINT (FMT_CLANG_VERSION >= 1500)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_CONSTEVAL`

```
#if !defined(__cpp_lib_is_constant_evaluated)
#  define FMT_USE_CONSTEVAL 0
#elif FMT_CPLUSPLUS < 201709L
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_CONSTEXPR`

```
// Detect C++14 relaxed constexpr.
#ifdef FMT_USE_CONSTEXPR
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_EXCEPTIONS`

```
// Check if exceptions are disabled.
#ifdef FMT_USE_EXCEPTIONS
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_INT128`

```

#ifdef FMT_USE_INT128
// Use the provided definition.
```

[↑ Back to docs](base_h_docs.md)

### `FMT_USE_LOCALE`

```

#ifndef FMT_USE_LOCALE
#  define FMT_USE_LOCALE (FMT_OPTIMIZE_SIZE <= 1)
```

[↑ Back to docs](base_h_docs.md)

### `FMT_VERSION`

```
// The fmt library version in the form major * 10000 + minor * 100 + patch.
#define FMT_VERSION 110200

```

[↑ Back to docs](base_h_docs.md)

### `FMT_VISIBILITY`

```
#if FMT_GCC_VERSION || FMT_CLANG_VERSION
#  define FMT_VISIBILITY(value) __attribute__((visibility(value)))
#else
```

[↑ Back to docs](base_h_docs.md)

### `FMT_WIN32`

```
#ifdef _WIN32
#  define FMT_WIN32 1
#else
```

[↑ Back to docs](base_h_docs.md)

### `Failed`

```
  template <typename U>
// Workaround for MSVC2019 to fix error C2893: Failed to specialize function
// template 'void fmt::v11::detail::buffer<T>::ap...
```

[↑ Back to docs](base_h_docs.md)

### `Floating`

```

  // Floating-point specifiers:
  exp = 1,  // 'e' or 'E' (1 since there is no FP debug presentation)
```

[↑ Back to docs](base_h_docs.md)

### `For`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `Format`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `FormatContext`

```
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wundefined-inline")
  template <typename FormatContext>
  FMT_CONSTEXPR auto format(const T& val, FormatContex...
```

[↑ Back to docs](base_h_docs.md)

### `Formats`

```

  // Formats an argument of a custom type, such as a user-defined class.
  template <typename T, typename Formatter>
```

[↑ Back to docs](base_h_docs.md)

### `Formatter`

```
  // Formats an argument of a custom type, such as a user-defined class.
  template <typename T, typename Formatter>
  static void format_custom(void*...
```

[↑ Back to docs](base_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `fails`

```
#  define FMT_ASSERT(condition, message)                                    \
    ((condition) /* void() fails with -Winvalid-constexpr on clang 4.0.1...
```

[↑ Back to docs](base_h_docs.md)

### `failure`

```

// Converts a character to ASCII. Returns '\0' on conversion failure.
template <typename Char, FMT_ENABLE_IF(std::is_integral<Char>::value)>
```

[↑ Back to docs](base_h_docs.md)

### `fallthrough`

```

#if FMT_HAS_CPP17_ATTRIBUTE(fallthrough)
#  define FMT_FALLTHROUGH [[fallthrough]]
```

[↑ Back to docs](base_h_docs.md)

### `false`

```
#  define FMT_TRY if (true)
#  define FMT_CATCH(x) if (false)
#endif
```

[↑ Back to docs](base_h_docs.md)

### `false_type`

```
template <typename T, typename Enable = void>
struct is_std_string_like : std::false_type {};
template <typename T>
```

[↑ Back to docs](base_h_docs.md)

### `faster`

```
      if (free_cap < count) count = free_cap;
      // A loop is faster than memcpy on small sizes.
      T* out = ptr_ + size_;
```

[↑ Back to docs](base_h_docs.md)

### `few`

```
 protected:
  // Don't initialize ptr_ since it is not accessed to save a few cycles.
  FMT_MSC_WARNING(suppress : 26495)
```

[↑ Back to docs](base_h_docs.md)

### `file`

```

FMT_NORETURN FMT_API void assert_fail(const char* file, int line,
                                      const char* message);
```

[↑ Back to docs](base_h_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) && !defined(__clang__) && !defined(__INTEL_COMPILER)
#  define FMT_GCC_VERSION (__GNUC__ * 100 + __GNUC_MINOR__)
#else
```

[↑ Back to docs](base_h_docs.md)


## H

### `Handler`

```

template <typename Char, typename Handler>
FMT_CONSTEXPR auto parse_arg_id(const Char* begin, const Char* end,
```

[↑ Back to docs](base_h_docs.md)


## I

### `INT_MAX`

```
  // Check for overflow.
  unsigned max = INT_MAX;
  return num_digits == digits10 + 1 &&
```

[↑ Back to docs](base_h_docs.md)

### `Idx`

```

  template <typename Idx> FMT_CONSTEXPR auto operator[](Idx index) -> T& {
    return ptr_[index];
```

[↑ Back to docs](base_h_docs.md)

### `Ignore`

```
      if (specs.align() == align::none) {
        // Ignore 0 if align is specified for compatibility with std::format.
        specs.set_align(align:...
```

[↑ Back to docs](base_h_docs.md)

### `Implementations`

```

// Implementations of enable_if_t and other metafunctions for older systems.
template <bool B, typename T = void>
```

[↑ Back to docs](base_h_docs.md)

### `InputIt`

```

template <typename OutputIt, typename InputIt, typename = void>
struct has_back_insert_iterator_container_append : std::false_type {};
```

[↑ Back to docs](base_h_docs.md)

### `Instead`

```
    // If id is out of range, it means we do not know the type and cannot parse
    // the format at compile time. Instead, skip over content until we...
```

[↑ Back to docs](base_h_docs.md)

### `Int`

```
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-compiler-warnings/.
// (void)var does not work on many Intel compilers.
template <typename......
```

[↑ Back to docs](base_h_docs.md)

### `Integer`

```
  none_type,
  // Integer types should go first,
  int_type,
```

[↑ Back to docs](base_h_docs.md)

### `Integral`

```

  // Integral, bool and character specifiers:
  dec = 3,  // 'd'
```

[↑ Back to docs](base_h_docs.md)

### `Intel`

```
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-compiler-warnings/.
// (void)var does not work on many Intel compilers.
template <typename......
```

[↑ Back to docs](base_h_docs.md)

### `Iterator`

```
template <typename OutputIt> struct format_to_n_result {
  /// Iterator past the end of the output range.
  OutputIt out;
```

[↑ Back to docs](base_h_docs.md)


## L

### `Locale`

```
  constexpr locale_ref() : locale_(nullptr) {}
  template <typename Locale> locale_ref(const Locale& loc);

```

[↑ Back to docs](base_h_docs.md)

### `Longer`

```

// Longer aliases for C++20 compatibility.
template <typename Char> using basic_format_parse_context = parse_context<Char>;
```

[↑ Back to docs](base_h_docs.md)


## M

### `MSVC`

```

#ifdef _MSVC_LANG
#  define FMT_CPLUSPLUS _MSVC_LANG
```

[↑ Back to docs](base_h_docs.md)

### `MSVC2019`

```
  template <typename U>
// Workaround for MSVC2019 to fix error C2893: Failed to specialize function
// template 'void fmt::v11::detail::buffer<T>::ap...
```

[↑ Back to docs](base_h_docs.md)

### `Maps`

```

// Maps core type T to the corresponding type enum constant.
template <typename T, typename Char>
```

[↑ Back to docs](base_h_docs.md)

### `Maximum`

```
enum { packed_arg_bits = 4 };
// Maximum number of arguments with packed types.
enum { max_packed_args = 62 / packed_arg_bits };
```

[↑ Back to docs](base_h_docs.md)


## N

### `NDEBUG`

```
// A version of FMT_ALWAYS_INLINE to prevent code bloat in debug mode.
#if defined(NDEBUG) || defined(FMT_GCC_OPTIMIZED)
#  define FMT_INLINE FMT_ALWA...
```

[↑ Back to docs](base_h_docs.md)

### `NUM_ARGS`

```

template <typename Char, int NUM_ARGS, int NUM_NAMED_ARGS, bool DYNAMIC_NAMES>
class format_string_checker {
```

[↑ Back to docs](base_h_docs.md)

### `NUM_NAMED_ARGS`

```

template <typename Char, int NUM_ARGS, int NUM_NAMED_ARGS, bool DYNAMIC_NAMES>
class format_string_checker {
```

[↑ Back to docs](base_h_docs.md)

### `NVCC`

```

// Disable [[noreturn]] on MSVC/NVCC because of bogus unreachable code warnings.
#if FMT_HAS_CPP_ATTRIBUTE(noreturn) && !FMT_MSC_VERSION && !defined(...
```

[↑ Back to docs](base_h_docs.md)

### `Not`

```
#elif FMT_CPLUSPLUS < 202002L
// Not supported.
#elif FMT_HAS_CPP_ATTRIBUTE(no_unique_address)
```

[↑ Back to docs](base_h_docs.md)


## O

### `Only`

```

// Only map owning types because mapping views can be unsafe.
template <typename T>
```

[↑ Back to docs](base_h_docs.md)

### `OutputIt`

```
// Extracts a reference to the container from *insert_iterator.
template <typename OutputIt>
inline FMT_CONSTEXPR20 auto get_container(OutputIt it) ->
```

[↑ Back to docs](base_h_docs.md)


## P

### `POD`

```

  // Tries resizing the buffer to contain `count` elements. If T is a POD type
  // the new elements may not be initialized.
```

[↑ Back to docs](base_h_docs.md)

### `Parse`

```

// Parses the range [begin, end) as an unsigned integer. This function assumes
// that the range is non-empty and the first character is a digit.
```

[↑ Back to docs](base_h_docs.md)

### `Parses`

```

// Parses the range [begin, end) as an unsigned integer. This function assumes
// that the range is non-empty and the first character is a digit.
```

[↑ Back to docs](base_h_docs.md)

### `Parsing`

```

// Parsing-related public API and forward declarations.
FMT_BEGIN_EXPORT
```

[↑ Back to docs](base_h_docs.md)

### `Pointer`

```
struct format_to_result {
  /// Pointer to just after the last successful write in the array.
  char* out;
```

[↑ Back to docs](base_h_docs.md)


## R

### `Reduce`

```
enum class uint128_opt {};
// Reduce template instantiations.
inline auto map(int128_opt) -> monostate { return {}; }
```

[↑ Back to docs](base_h_docs.md)

### `References`

```

  /// Constructs a `context` object. References to the arguments are stored
  /// in the object so make sure they have appropriate lifetimes.
```

[↑ Back to docs](base_h_docs.md)

### `Report`

```

/// Reports a format error at compile time or, via a `format_error` exception,
/// at runtime.
```

[↑ Back to docs](base_h_docs.md)

### `Reports`

```

/// Reports a format error at compile time or, via a `format_error` exception,
/// at runtime.
```

[↑ Back to docs](base_h_docs.md)

### `Returning`

```

  // Returning by reference generates better code in debug mode.
  FMT_ALWAYS_INLINE operator const string_view&() const { return str; }
```

[↑ Back to docs](base_h_docs.md)

### `Returns`

```

  /// Returns a pointer to the string data.
  constexpr auto data() const noexcept -> const Char* { return data_; }
```

[↑ Back to docs](base_h_docs.md)


## S

### `S`

```

#ifndef FMT_BASE_H_
#define FMT_BASE_H_
```

[↑ Back to docs](base_h_docs.md)

### `SFINAE`

```
#if (FMT_GCC_VERSION && FMT_GCC_VERSION < 500) || FMT_MSC_VERSION
// A workaround for gcc 4.9 & MSVC v141 to make void_t work in a SFINAE context.
tem...
```

[↑ Back to docs](base_h_docs.md)

### `See`

```
 * implicitly converted to `format_args`. `Context` can be omitted in which case
 * it defaults to `context`. See `arg` for lifetime considerations.
 ...
```

[↑ Back to docs](base_h_docs.md)

### `Sets`

```

  /// Sets the buffer data and capacity.
  FMT_CONSTEXPR void set(T* buf_data, size_t buf_capacity) noexcept {
```

[↑ Back to docs](base_h_docs.md)

### `Specifies`

```

// Specifies if `T` is a character (code unit) type.
template <typename T> struct is_char : is_xchar<T> {};
```

[↑ Back to docs](base_h_docs.md)

### `String`

```

  // String and pointer specifiers:
  pointer = 3,  // 'p'
```

[↑ Back to docs](base_h_docs.md)

### `Suppress`

```
namespace detail {
// Suppresses "unused variable" warnings with the method described in
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-comp...
```

[↑ Back to docs](base_h_docs.md)

### `Suppresses`

```
namespace detail {
// Suppresses "unused variable" warnings with the method described in
// https://herbsutter.com/2009/10/18/mailbag-shutting-up-comp...
```

[↑ Back to docs](base_h_docs.md)


## T

### `T`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `TYPE`

```

// FMT_BUILTIN_TYPE=0 may result in smaller library size at the cost of higher
// per-call binary size by passing built-in types through the extensio...
```

[↑ Back to docs](base_h_docs.md)

### `Tail`

```
template <bool B = false> constexpr auto count() -> int { return B ? 1 : 0; }
template <bool B1, bool B2, bool... Tail> constexpr auto count() -> int ...
```

[↑ Back to docs](base_h_docs.md)

### `Take`

```
 */
// Take arguments by lvalue references to avoid some lifetime issues, e.g.
//   auto args = make_format_args(std::string());
```

[↑ Back to docs](base_h_docs.md)

### `The`

```

// The fmt library version in the form major * 10000 + minor * 100 + patch.
#define FMT_VERSION 110200
```

[↑ Back to docs](base_h_docs.md)

### `This`

```
/// at runtime.
// This function is intentionally not constexpr to give a compile-time error.
FMT_NORETURN FMT_API void report_error(const char* messa...
```

[↑ Back to docs](base_h_docs.md)

### `Total`

```
  OutputIt out;
  /// Total (not truncated) output size.
  size_t size;
```

[↑ Back to docs](base_h_docs.md)

### `Traits`

```
// A buffer that writes to an output iterator when flushed.
template <typename OutputIt, typename T, typename Traits = buffer_traits>
class iterator_b...
```

[↑ Back to docs](base_h_docs.md)

### `Tries`

```

  // Tries resizing the buffer to contain `count` elements. If T is a POD type
  // the new elements may not be initialized.
```

[↑ Back to docs](base_h_docs.md)

### `Type`

```

#define FMT_TYPE_CONSTANT(Type, constant) \
  template <typename Char>                \
```

[↑ Back to docs](base_h_docs.md)


## U

### `U`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `UTF`

```
// Formatting library for C++ - the base API for char/UTF-8
//
```

[↑ Back to docs](base_h_docs.md)

### `Unicode`

```
static_assert(!FMT_UNICODE || use_utf8,
              "Unicode support requires compiling with /utf-8");

```

[↑ Back to docs](base_h_docs.md)

### `Use`

```
#ifdef FMT_USE_CONSTEXPR
// Use the provided definition.
#elif FMT_GCC_VERSION >= 702 && FMT_CPLUSPLUS >= 201402L
```

[↑ Back to docs](base_h_docs.md)


## V

### `VS2019`

```
#elif FMT_MSC_VERSION && FMT_MSC_VERSION < 1929
#  define FMT_USE_CONSTEVAL 0  // consteval is broken in MSVC VS2019 < 16.10.
#elif defined(__cpp_cons...
```

[↑ Back to docs](base_h_docs.md)

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](base_h_docs.md)

### `Visitor`

```
   */
  template <typename Visitor>
  FMT_CONSTEXPR FMT_INLINE auto visit(Visitor&& vis) const -> decltype(vis(0)) {
```

[↑ Back to docs](base_h_docs.md)

### `Visits`

```
  /**
   * Visits an argument dispatching to the appropriate visit method based on
   * the argument type. For example, if the argument type is `doubl...
```

[↑ Back to docs](base_h_docs.md)


## W

### `Wbit`

```
#if FMT_USE_BITINT
FMT_PRAGMA_CLANG(diagnostic ignored "-Wbit-int-extension")
template <int N> using bitint = _BitInt(N);
```

[↑ Back to docs](base_h_docs.md)

### `Wconversion`

```
  // Suppress warnings for pathological types convertible to detail::value.
  FMT_PRAGMA_GCC(diagnostic ignored "-Wconversion")
  return {{args...}};
```

[↑ Back to docs](base_h_docs.md)

### `Wempty`

```
#elif defined(NDEBUG)
// FMT_ASSERT is not empty to avoid -Wempty-body.
#  define FMT_ASSERT(condition, message) \
```

[↑ Back to docs](base_h_docs.md)

### `Will`

```

// DEPRECATED! Will be merged with is_char and moved to detail.
template <typename T> struct is_xchar : std::false_type {};
```

[↑ Back to docs](base_h_docs.md)

### `Winvalid`

```
#  define FMT_ASSERT(condition, message)                                    \
    ((condition) /* void() fails with -Winvalid-constexpr on clang 4.0.1...
```

[↑ Back to docs](base_h_docs.md)

### `Wmaybe`

```

// named_args is non-const to suppress a bogus -Wmaybe-uninitalized in gcc 13.
template <typename Char>
```

[↑ Back to docs](base_h_docs.md)

### `Workaround`

```
#if FMT_GCC_VERSION >= 504 && !defined(__NVCOMPILER)
// Workaround a _Pragma bug https://gcc.gnu.org/bugzilla/show_bug.cgi?id=59884
// and an nvhpc wa...
```

[↑ Back to docs](base_h_docs.md)

### `Wundefined`

```

  FMT_PRAGMA_CLANG(diagnostic ignored "-Wundefined-inline")
  template <typename FormatContext>
```

[↑ Back to docs](base_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](base_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
