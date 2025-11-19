# Keywords Index: format.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/format.h`
**Total Keywords:** 500

---


## A

### `ACTION`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `AND`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `ANGLE`

```
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
            cp == 0x232a ||  ...
```

[↑ Back to docs](format_h_docs.md)

### `ANY`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `ARISING`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `AUTHORS`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `Accumulate`

```

  // Accumulate the various error conditions.
  *e = (*c < mins[len]) << 6;       // non-canonical encoding
```

[↑ Back to docs](format_h_docs.md)

### `Adjust`

```
inline FMT_CONSTEXPR20 void adjust_precision(int& precision, int exp10) {
  // Adjust fixed precision by exponent because it is relative to decimal
  ...
```

[↑ Back to docs](format_h_docs.md)

### `Alexandrescu`

```
    // Integer division is slow so do it for a group of four digits instead
    // of for every digit. The idea comes from the talk by Alexandrescu
  ...
```

[↑ Back to docs](format_h_docs.md)

### `Align`

```
inline auto digits2(size_t value) -> const char* {
  // Align data since unaligned access may be slower when crossing a
  // hardware-specific boundar...
```

[↑ Back to docs](format_h_docs.md)

### `Allocator`

```

template <typename Char, typename Traits, typename Allocator>
struct is_contiguous<std::basic_string<Char, Traits, Allocator>>
```

[↑ Back to docs](format_h_docs.md)

### `Applies`

```

  // Applies grouping to digits and write the output to out.
  template <typename Out, typename C>
```

[↑ Back to docs](format_h_docs.md)

### `Assigns`

```

  // Assigns n to this and return true iff predecessor is closer than successor.
  template <typename Float, FMT_ENABLE_IF(!is_double_double<Float>::...
```

[↑ Back to docs](format_h_docs.md)

### `Assume`

```

  // Assume a four-byte character and load four bytes. Unused bits are
  // shifted out.
```

[↑ Back to docs](format_h_docs.md)

### `Attempts`

```

// Attempts to reserve space for n extra characters in the output range.
// Returns a pointer to the reserved range or a reference to it.
```

[↑ Back to docs](format_h_docs.md)

### `Avoid`

```
#if FMT_MSC_VERSION && !defined(FMT_BUILTIN_CLZLL)
// Avoid Clang with Microsoft CodeGen's -Wunknown-pragmas warning.
#  ifndef __clang__
```

[↑ Back to docs](format_h_docs.md)

### `abort`

```

FMT_CONSTEXPR inline void abort_fuzzing_if(bool condition) {
  ignore_unused(condition);
```

[↑ Back to docs](format_h_docs.md)

### `abort_fuzzing_if`

```

FMT_CONSTEXPR inline void abort_fuzzing_if(bool condition) {
  ignore_unused(condition);
```

[↑ Back to docs](format_h_docs.md)

### `above`

```

  The above copyright notice and this permission notice shall be
  included in all copies or substantial portions of the Software.
```

[↑ Back to docs](format_h_docs.md)

### `abs_e`

```

  uint32_t abs_e;
  if (f.e < 0) {
```

[↑ Back to docs](format_h_docs.md)

### `abs_output_exp`

```
    }
    auto abs_output_exp = output_exp >= 0 ? output_exp : -output_exp;
    int exp_digits = 2;
```

[↑ Back to docs](format_h_docs.md)

### `abs_value`

```
template <typename UInt> struct write_int_arg {
  UInt abs_value;
  unsigned prefix;
```

[↑ Back to docs](format_h_docs.md)

### `access`

```
  auto to = To();
  // The cast suppresses a bogus -Wclass-memaccess on GCC.
  std::memcpy(static_cast<void*>(&to), &from, sizeof(to));
```

[↑ Back to docs](format_h_docs.md)

### `according`

```
    self.set(new_data, new_capacity);
    // deallocate must not throw according to the standard, but even if it does,
    // the buffer already uses ...
```

[↑ Back to docs](format_h_docs.md)

### `account`

```
  }
  // Subtract 1 to account for hidden bit.
  const auto offset = basic_fp<F>::num_significand_bits -
```

[↑ Back to docs](format_h_docs.md)

### `across`

```
                         locale_ref loc = {}) -> OutputIt {
  // char is formatted as unsigned char for consistency across platforms.
  using unsigned...
```

[↑ Back to docs](format_h_docs.md)

### `actual`

```
 * Since this is a branchless decoder, four bytes will be read from the
 * buffer regardless of the actual length of the next character. This
 * means...
```

[↑ Back to docs](format_h_docs.md)

### `add`

```
    }
#if FMT_HAS_BUILTIN(__builtin_addcll) && !defined(__ibmxl__)
    unsigned long long carry;
```

[↑ Back to docs](format_h_docs.md)

### `add_compare`

```
  // Returns compare(lhs1 + lhs2, rhs).
  friend FMT_CONSTEXPR auto add_compare(const bigint& lhs1, const bigint& lhs2,
                              ...
```

[↑ Back to docs](format_h_docs.md)

### `added`

```
// An optimization by Kendall Willets from https://bit.ly/3uOIQrB.
// This increments the upper 32 bits (log10(T) - 1) when >= T is added.
#  define F...
```

[↑ Back to docs](format_h_docs.md)

### `adding`

```
 * buffer regardless of the actual length of the next character. This
 * means the buffer _must_ have at least three bytes of zero padding
 * followin...
```

[↑ Back to docs](format_h_docs.md)

### `additional`

```
          // second_third_subsegments to find out a better magic number which
          // allows us to eliminate an additional shift. 184467440737095...
```

[↑ Back to docs](format_h_docs.md)

### `adds`

```

  // If this bigint has a bigger exponent than other, adds trailing zero to make
  // exponents equal. This simplifies some operations such as subtra...
```

[↑ Back to docs](format_h_docs.md)

### `adjust_precision`

```

inline FMT_CONSTEXPR20 void adjust_precision(int& precision, int exp10) {
  // Adjust fixed precision by exponent because it is relative to decimal
```

[↑ Back to docs](format_h_docs.md)

### `advance`

```
 * occurs, this pointer will be a guess that depends on the particular
 * error, but it will always advance at least one byte.
 */
```

[↑ Back to docs](format_h_docs.md)

### `advance_to`

```

  void advance_to(iterator it) {
    if (!detail::is_back_insert_iterator<iterator>()) out_ = it;
```

[↑ Back to docs](format_h_docs.md)

### `affected`

```
// Returns the largest possible value for type T. Same as
// std::numeric_limits<T>::max() but shorter and not affected by the max macro.
template <ty...
```

[↑ Back to docs](format_h_docs.md)

### `after`

```
      if (s != sign::none) *it++ = detail::getsign<Char>(s);
      // Insert a decimal point after the first digit and add an exponent.
      it = wri...
```

[↑ Back to docs](format_h_docs.md)

### `algorithm`

```

// <algorithm> is spectacularly slow to compile in C++20 so use a simple fill_n
// instead (#1998).
```

[↑ Back to docs](format_h_docs.md)

### `alias`

```
 * types with the first `SIZE` elements stored in the object itself. Most
 * commonly used via the `memory_buffer` alias for `char`.
 *
```

[↑ Back to docs](format_h_docs.md)

### `align`

```
inline auto digits2(size_t value) -> const char* {
  // Align data since unaligned access may be slower when crossing a
  // hardware-specific boundar...
```

[↑ Back to docs](format_h_docs.md)

### `alignas`

```
  // hardware-specific boundary.
  alignas(2) static const char data[] =
      "0001020304050607080910111213141516171819"
```

[↑ Back to docs](format_h_docs.md)

### `aligned`

```
inline auto digits2(size_t value) -> const char* {
  // Align data since unaligned access may be slower when crossing a
  // hardware-specific boundar...
```

[↑ Back to docs](format_h_docs.md)

### `alignment`

```
  FMT_ASSERT(begin != end, "");
  auto alignment = align::none;
  auto p = begin + code_point_length(begin);
```

[↑ Back to docs](format_h_docs.md)

### `all`

```

  The above copyright notice and this permission notice shall be
  included in all copies or substantial portions of the Software.
```

[↑ Back to docs](format_h_docs.md)

### `alloc`

```
#  include <limits>   // std::numeric_limits
#  include <new>      // std::bad_alloc
#  if defined(__GLIBCXX__) && !defined(_GLIBCXX_USE_DUAL_ABI)
```

[↑ Back to docs](format_h_docs.md)

### `alloc_`

```
  // Don't inherit from Allocator to avoid generating type_info for it.
  FMT_NO_UNIQUE_ADDRESS Allocator alloc_;

```

[↑ Back to docs](format_h_docs.md)

### `allocate`

```

  T* allocate(size_t n) {
    FMT_ASSERT(n <= max_value<size_t>() / sizeof(T), "");
```

[↑ Back to docs](format_h_docs.md)

### `allocated`

```

  // Deallocate memory allocated by the buffer.
  FMT_CONSTEXPR20 void deallocate() {
```

[↑ Back to docs](format_h_docs.md)

### `allocation`

```
// The number of characters to store in the basic_memory_buffer object itself
// to avoid dynamic memory allocation.
enum { inline_buffer_size = 500 }...
```

[↑ Back to docs](format_h_docs.md)

### `allocator`

```
// Workaround for pre gcc 5 libstdc++.
#    include <memory>  // std::allocator_traits
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `allocator_traits`

```
// Workaround for pre gcc 5 libstdc++.
#    include <memory>  // std::allocator_traits
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `allow`

```

// An allocator that uses malloc/free to allow removing dependency on the C++
// standard libary runtime.
```

[↑ Back to docs](format_h_docs.md)

### `allows`

```
        // subsegments, each with 9, 9, and 0 ~ 1 digits so that each fits
        // in 32-bits which usually allows faster calculation than in
     ...
```

[↑ Back to docs](format_h_docs.md)

### `already`

```
    // deallocate must not throw according to the standard, but even if it does,
    // the buffer already uses the new storage and will deallocate it...
```

[↑ Back to docs](format_h_docs.md)

### `alt`

```
  case presentation_type::hex:
    if (specs.alt())
      prefix_append(prefix, unsigned(specs.upper() ? 'X' : 'x') << 8 | '0');
```

[↑ Back to docs](format_h_docs.md)

### `always`

```
 * occurs, this pointer will be a guess that depends on the particular
 * error, but it will always advance at least one byte.
 */
```

[↑ Back to docs](format_h_docs.md)

### `analysis`

```
  FMT_ASSERT(x != 0, "");
  FMT_MSC_WARNING(suppress : 6102)  // Suppress a bogus static analysis warning.
  unsigned long r = 0;
```

[↑ Back to docs](format_h_docs.md)

### `and`

```
  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
  "Software"...
```

[↑ Back to docs](format_h_docs.md)

### `answer`

```
 *     auto out = fmt::memory_buffer();
 *     fmt::format_to(std::back_inserter(out), "The answer is {}.", 42);
 *
```

[↑ Back to docs](format_h_docs.md)

### `any`

```

  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
```

[↑ Back to docs](format_h_docs.md)

### `appear`

```
      // Normalize subnormal inputs.
      FMT_ASSERT(significand != 0, "zeros should not appear here");
      int shift = countl_zero(significand);
```

[↑ Back to docs](format_h_docs.md)

### `append`

```
namespace std {
template <typename T> struct iterator_traits<fmt::basic_appender<T>> {
  using iterator_category = output_iterator_tag;
```

[↑ Back to docs](format_h_docs.md)

### `appended`

```
  /// Returns a pointer to the output buffer content. No terminating null
  /// character is appended.
  FMT_CONSTEXPR20 auto data() const -> const ch...
```

[↑ Back to docs](format_h_docs.md)

### `appender`

```
namespace std {
template <typename T> struct iterator_traits<fmt::basic_appender<T>> {
  using iterator_category = output_iterator_tag;
```

[↑ Back to docs](format_h_docs.md)

### `apply`

```
  template <typename Out, typename C>
  auto apply(Out out, basic_string_view<C> digits) const -> Out {
    auto num_digits = static_cast<int>(digits....
```

[↑ Back to docs](format_h_docs.md)

### `approximate`

```

// Computes approximate display width of a UTF-8 string.
FMT_CONSTEXPR inline auto compute_width(string_view s) -> size_t {
```

[↑ Back to docs](format_h_docs.md)

### `approximation`

```
    //   10^(exp - 1) <= value < 10^exp or 10^exp <= value < 10^(exp + 1).
    // This is based on log10(value) == log2(value) / log2(10) and approxim...
```

[↑ Back to docs](format_h_docs.md)

### `are`

```
  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
  "Software"...
```

[↑ Back to docs](format_h_docs.md)

### `arg`

```

  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
```

[↑ Back to docs](format_h_docs.md)

### `arg_formatter`

```
// iterator. It's a class and not a generic lambda for compatibility with C++11.
template <typename Char> struct default_arg_formatter {
  using conte...
```

[↑ Back to docs](format_h_docs.md)

### `arg_id`

```
FMT_CONSTEXPR int get_dynamic_spec(
    arg_id_kind kind, const arg_ref<typename Context::char_type>& ref,
    Context& ctx) {
```

[↑ Back to docs](format_h_docs.md)

### `arg_id_kind`

```
FMT_CONSTEXPR int get_dynamic_spec(
    arg_id_kind kind, const arg_ref<typename Context::char_type>& ref,
    Context& ctx) {
```

[↑ Back to docs](format_h_docs.md)

### `arg_ref`

```
FMT_CONSTEXPR int get_dynamic_spec(
    arg_id_kind kind, const arg_ref<typename Context::char_type>& ref,
    Context& ctx) {
```

[↑ Back to docs](format_h_docs.md)

### `args`

```
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 1
#elif defined(__cpp_nontype_template_args) && \
    __cpp_nontype_template_args >= 201911L
```

[↑ Back to docs](format_h_docs.md)

### `args_`

```
  OutputIt out_;
  basic_format_args<generic_context> args_;
  detail::locale_ref loc_;
```

[↑ Back to docs](format_h_docs.md)

### `argument`

```

// An argument visitor that formats the argument and writes it via the output
// iterator. It's a class and not a generic lambda for compatibility wi...
```

[↑ Back to docs](format_h_docs.md)

### `arithmetic`

```
  FMT_ASSERT(e <= 2620 && e >= -2620, "too large exponent");
  static_assert((-1 >> 1) == -1, "right shift is not arithmetic");
  return (e * 315653) ...
```

[↑ Back to docs](format_h_docs.md)

### `array`

```
      this->set(data, capacity);
      // Set pointer to the inline array so that delete is not called
      // when deallocating.
```

[↑ Back to docs](format_h_docs.md)

### `arrays`

```
  // It is equal to ceil(2^31 + 2^32/10^(k + 1)).
  // These are stored in a string literal because we cannot have static arrays
  // in constexpr fun...
```

[↑ Back to docs](format_h_docs.md)

### `assert_fail`

```
#    define FMT_THROW(x) \
      ::fmt::detail::assert_fail(__FILE__, __LINE__, (x).what())
#  endif  // FMT_USE_EXCEPTIONS
```

[↑ Back to docs](format_h_docs.md)

### `assign`

```
  // Constructs fp from an IEEE754 floating-point number.
  template <typename Float> FMT_CONSTEXPR basic_fp(Float n) { assign(n); }

```

[↑ Back to docs](format_h_docs.md)

### `assign_pow10`

```
  // Assigns pow(10, exp) to this bigint.
  FMT_CONSTEXPR20 void assign_pow10(int exp) {
    FMT_ASSERT(exp >= 0, "");
```

[↑ Back to docs](format_h_docs.md)

### `assigning`

```

  // Divides this bignum by divisor, assigning the remainder to this and
  // returning the quotient.
```

[↑ Back to docs](format_h_docs.md)

### `associated`

```
  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
  "Software"...
```

[↑ Back to docs](format_h_docs.md)

### `assume`

```

FMT_INLINE void assume(bool condition) {
  (void)condition;
```

[↑ Back to docs](format_h_docs.md)

### `assuming`

```

  // Computes *this -= other assuming aligned bigints and *this >= other.
  FMT_CONSTEXPR void subtract_aligned(const bigint& other) {
```

[↑ Back to docs](format_h_docs.md)

### `auto`

```

inline auto clz(uint32_t x) -> int {
  FMT_ASSERT(x != 0, "");
```

[↑ Back to docs](format_h_docs.md)

### `available`

```
// __builtin_clz and __builtin_clzll, so only define FMT_BUILTIN_CLZ using the
// MSVC intrinsics if the clz and clzll builtins are not available.
#if...
```

[↑ Back to docs](format_h_docs.md)

### `avoid`

```

// Check FMT_CPLUSPLUS to avoid a warning in MSVC.
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
```

[↑ Back to docs](format_h_docs.md)

### `avoids`

```
#endif
  // Lambda avoids unreachable code warnings from NVHPC.
  return [](UInt m) {
```

[↑ Back to docs](format_h_docs.md)

### `aware`

```
        else {
          // Compilers are not aware of how to leverage the maximum value of
          // second_third_subsegments to find out a better...
```

[↑ Back to docs](format_h_docs.md)


## B

### `BITS`

```

// Counts the number of digits in n. BITS = log2(radix).
template <int BITS, typename UInt>
```

[↑ Back to docs](format_h_docs.md)

### `BRACKET`

```
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
            cp == 0x232a ||  ...
```

[↑ Back to docs](format_h_docs.md)

### `BUT`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `Base`

```

#define FMT_FORMAT_AS(Type, Base)                                   \
  template <typename Char>                                          \
```

[↑ Back to docs](format_h_docs.md)

### `Buffer`

```
  }
  // Buffer is large enough to hold all digits (digits10 + 1).
  char buffer[digits10<UInt>() + 1];
```

[↑ Back to docs](format_h_docs.md)

### `b1_bigit`

```
    for (; i >= end; --i, --j) {
      bigit b1_bigit = b1.bigits_[i], b2_bigit = b2.bigits_[j];
      if (b1_bigit != b2_bigit) return b1_bigit > b2_...
```

[↑ Back to docs](format_h_docs.md)

### `b2_bigit`

```
    for (; i >= end; --i, --j) {
      bigit b1_bigit = b1.bigits_[i], b2_bigit = b2.bigits_[j];
      if (b1_bigit != b2_bigit) return b1_bigit > b2_...
```

[↑ Back to docs](format_h_docs.md)

### `back`

```

class uint128_fallback {
 private:
```

[↑ Back to docs](format_h_docs.md)

### `back_inserter`

```
 *     auto out = fmt::memory_buffer();
 *     fmt::format_to(std::back_inserter(out), "The answer is {}.", 42);
 *
```

[↑ Back to docs](format_h_docs.md)

### `bad_alloc`

```
#  include <limits>   // std::numeric_limits
#  include <new>      // std::bad_alloc
#  if defined(__GLIBCXX__) && !defined(_GLIBCXX_USE_DUAL_ABI)
```

[↑ Back to docs](format_h_docs.md)

### `base`

```

#include "base.h"

```

[↑ Back to docs](format_h_docs.md)

### `base_bits`

```
template <typename Char, typename UInt>
FMT_CONSTEXPR auto do_format_base2e(int base_bits, Char* out, UInt value,
                                    ...
```

[↑ Back to docs](format_h_docs.md)

### `base_iterator`

```
                            is_contiguous<typename OutputIt::container>::value)>
inline auto base_iterator(OutputIt it,
                          type...
```

[↑ Back to docs](format_h_docs.md)

### `based`

```
    //   10^(exp - 1) <= value < 10^exp or 10^exp <= value < 10^(exp + 1).
    // This is based on log10(value) == log2(value) / log2(10) and approxim...
```

[↑ Back to docs](format_h_docs.md)

### `basic_appender`

```
namespace std {
template <typename T> struct iterator_traits<fmt::basic_appender<T>> {
  using iterator_category = output_iterator_tag;
```

[↑ Back to docs](format_h_docs.md)

### `basic_format_arg`

```

  void operator()(typename basic_format_arg<context>::handle h) {
    // Use a null locale since the default format must be unlocalized.
```

[↑ Back to docs](format_h_docs.md)

### `basic_format_args`

```
template <typename Char = char> struct vformat_args {
  using type = basic_format_args<buffered_context<Char>>;
};
```

[↑ Back to docs](format_h_docs.md)

### `basic_format_context`

```
  f.parse(parse_ctx);
  auto ctx = basic_format_context<OutputIt, Char>(out, {}, {});
  return f.format(value, ctx);
```

[↑ Back to docs](format_h_docs.md)

### `basic_fp`

```
// A floating-point number f * pow(2, e) where F is an unsigned type.
template <typename F> struct basic_fp {
  F f;
```

[↑ Back to docs](format_h_docs.md)

### `basic_memory_buffer`

```

// The number of characters to store in the basic_memory_buffer object itself
// to avoid dynamic memory allocation.
```

[↑ Back to docs](format_h_docs.md)

### `basic_specs`

```
FMT_CONSTEXPR FMT_NOINLINE auto fill(OutputIt it, size_t n,
                                     const basic_specs& specs) -> OutputIt {
  auto fill_s...
```

[↑ Back to docs](format_h_docs.md)

### `basic_string`

```
template <typename Char, typename Traits, typename Allocator>
struct is_contiguous<std::basic_string<Char, Traits, Allocator>>
    : std::true_type {}...
```

[↑ Back to docs](format_h_docs.md)

### `basic_string_view`

```
#if defined(FMT_USE_STRING_VIEW)
template <typename Char> using std_string_view = std::basic_string_view<Char>;
#else
```

[↑ Back to docs](format_h_docs.md)

### `because`

```
template <typename Exception> inline void do_throw(const Exception& x) {
  // Silence unreachable code warnings in MSVC and NVCC because these
  // ar...
```

[↑ Back to docs](format_h_docs.md)

### `begin`

```
template <typename OutChar, typename InputIt, typename OutputIt>
FMT_CONSTEXPR FMT_NOINLINE auto copy_noinline(InputIt begin, InputIt end,
           ...
```

[↑ Back to docs](format_h_docs.md)

### `being`

```

// Invokes f(cp, sv) for every code point cp in s with sv being the string view
// corresponding to the code point. cp is invalid_code_point on error...
```

[↑ Back to docs](format_h_docs.md)

### `below`

```
        // division-by-constant for large 64-bit divisors, we do it here
        // manually. The magic number 7922816251426433760 below is equal to
 ...
```

[↑ Back to docs](format_h_docs.md)

### `benchmark`

```
  // This has comparable performance to the version by Kendall Willets
  // (https://github.com/fmtlib/format-benchmark/blob/master/digits10)
  // but...
```

[↑ Back to docs](format_h_docs.md)

### `beta`

```
    exp = -k;
    const int beta = exponent + dragonbox::floor_log2_pow10(k);
    uint64_t first_segment;
```

[↑ Back to docs](format_h_docs.md)

### `better`

```
// Converts value in the range [0, 100) to a string.
// GCC generates slightly better code when value is pointer-size.
inline auto digits2(size_t valu...
```

[↑ Back to docs](format_h_docs.md)

### `between`

```
  bigint denominator;  // 2 * S in (FPP)^2.
  // lower and upper are differences between value and corresponding boundaries.
  bigint lower;          ...
```

[↑ Back to docs](format_h_docs.md)

### `biased`

```
    f = static_cast<F>(u & significand_mask);
    auto biased_e = static_cast<int>((u & exponent_mask<Float>()) >>
                                   ...
```

[↑ Back to docs](format_h_docs.md)

### `biased_e`

```
    f = static_cast<F>(u & significand_mask);
    auto biased_e = static_cast<int>((u & exponent_mask<Float>()) >>
                                   ...
```

[↑ Back to docs](format_h_docs.md)

### `big`

```

inline auto is_big_endian() -> bool {
#ifdef _WIN32
```

[↑ Back to docs](format_h_docs.md)

### `big_decimal_fp`

```
// A decimal floating-point number significand * pow(10, exp).
struct big_decimal_fp {
  const char* significand;
```

[↑ Back to docs](format_h_docs.md)

### `big_divisor`

```
  static const int kappa = 1;
  static const int big_divisor = 100;
  static const int small_divisor = 10;
```

[↑ Back to docs](format_h_docs.md)

### `bigger`

```

  // If this bigint has a bigger exponent than other, adds trailing zero to make
  // exponents equal. This simplifies some operations such as subtra...
```

[↑ Back to docs](format_h_docs.md)

### `bigint`

```

class bigint {
 private:
```

[↑ Back to docs](format_h_docs.md)

### `bigints`

```

  // Computes *this -= other assuming aligned bigints and *this >= other.
  FMT_CONSTEXPR void subtract_aligned(const bigint& other) {
```

[↑ Back to docs](format_h_docs.md)

### `bigit`

```
 private:
  // A bigint is a number in the form bigit_[N - 1] ... bigit_[0] * 32^exp_.
  using bigit = uint32_t;  // A big digit.
```

[↑ Back to docs](format_h_docs.md)

### `bigit_`

```
 private:
  // A bigint is a number in the form bigit_[N - 1] ... bigit_[0] * 32^exp_.
  using bigit = uint32_t;  // A big digit.
```

[↑ Back to docs](format_h_docs.md)

### `bigit_bits`

```
  using double_bigit = uint64_t;
  enum { bigit_bits = num_bits<bigit>() };
  enum { bigits_capacity = 32 };
```

[↑ Back to docs](format_h_docs.md)

### `bigit_index`

```
    auto sum = uint128_t();
    for (int bigit_index = 0; bigit_index < num_bigits; ++bigit_index) {
      // Compute bigit at position bigit_index of...
```

[↑ Back to docs](format_h_docs.md)

### `bigits_`

```
  enum { bigit_bits = num_bits<bigit>() };
  enum { bigits_capacity = 32 };
  basic_memory_buffer<bigit, bigits_capacity> bigits_;
```

[↑ Back to docs](format_h_docs.md)

### `bigits_capacity`

```
  enum { bigit_bits = num_bits<bigit>() };
  enum { bigits_capacity = 32 };
  basic_memory_buffer<bigit, bigits_capacity> bigits_;
```

[↑ Back to docs](format_h_docs.md)

### `bignum`

```

  // Divides this bignum by divisor, assigning the remainder to this and
  // returning the quotient.
```

[↑ Back to docs](format_h_docs.md)

### `bin`

```
// integer formatter template instantiations to just one by only using the
// largest integer type. This results in a reduction in binary size but wil...
```

[↑ Back to docs](format_h_docs.md)

### `binary`

```
// integer formatter template instantiations to just one by only using the
// largest integer type. This results in a reduction in binary size but wil...
```

[↑ Back to docs](format_h_docs.md)

### `binary32`

```
FMT_CONSTEXPR20 auto format_float(Float value, int precision,
                                  const format_specs& specs, bool binary32,
            ...
```

[↑ Back to docs](format_h_docs.md)

### `bit`

```
#ifndef FMT_MODULE
#  include <cmath>    // std::signbit
#  include <cstddef>  // std::byte
```

[↑ Back to docs](format_h_docs.md)

### `bit_cast`

```
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
#    include <bit>  // std::bit_cast
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `bitint`

```
template <int N, typename Char>
struct formatter<detail::bitint<N>, Char> : formatter<long long, Char> {};
template <int N, typename Char>
```

[↑ Back to docs](format_h_docs.md)

### `bitmask`

```
    if (exp == 0) return *this = 1;
    int bitmask = 1 << (num_bits<unsigned>() -
                        countl_zero(static_cast<uint32_t>(exp)) - 1...
```

[↑ Back to docs](format_h_docs.md)

### `bits`

```
#  else
  // Scan the high 32 bits.
  if (_BitScanReverse(&r, static_cast<uint32_t>(x >> 32)))
```

[↑ Back to docs](format_h_docs.md)

### `bloat`

```

// Size and padding computation separate from write_int to avoid template bloat.
struct size_padding {
```

[↑ Back to docs](format_h_docs.md)

### `blob`

```
  // This has comparable performance to the version by Kendall Willets
  // (https://github.com/fmtlib/format-benchmark/blob/master/digits10)
  // but...
```

[↑ Back to docs](format_h_docs.md)

### `block_size`

```
  auto p = s.data();
  const size_t block_size = 4;  // utf8_decode always reads blocks of 4 chars.
  if (s.size() >= block_size) {
```

[↑ Back to docs](format_h_docs.md)

### `blocks`

```
  auto p = s.data();
  const size_t block_size = 4;  // utf8_decode always reads blocks of 4 chars.
  if (s.size() >= block_size) {
```

[↑ Back to docs](format_h_docs.md)

### `blue`

```
 *
 *     enum class color { red, green, blue };
 *     auto s = fmt::format("{}", fmt::underlying(color::red));  // s == "0"
```

[↑ Back to docs](format_h_docs.md)

### `bogus`

```
  FMT_ASSERT(x != 0, "");
  FMT_MSC_WARNING(suppress : 6102)  // Suppress a bogus static analysis warning.
  unsigned long r = 0;
```

[↑ Back to docs](format_h_docs.md)

### `bool`

```
  // are nearly impossible to fix in a generic code.
  volatile bool b = true;
  if (b) throw x;
```

[↑ Back to docs](format_h_docs.md)

### `bool_constant`

```
using is_integer =
    bool_constant<is_integral<T>::value && !std::is_same<T, bool>::value &&
                  !std::is_same<T, char>::value &&
```

[↑ Back to docs](format_h_docs.md)

### `borrow`

```

  FMT_CONSTEXPR void subtract_bigits(int index, bigit other, bigit& borrow) {
    auto result = double_bigit(bigits_[index]) - other - borrow;
```

[↑ Back to docs](format_h_docs.md)

### `both`

```

// Some compilers masquerade as both MSVC and GCC but otherwise support
// __builtin_clz and __builtin_clzll, so only define FMT_BUILTIN_CLZ using th...
```

[↑ Back to docs](format_h_docs.md)

### `boundaries`

```
  bigint denominator;  // 2 * S in (FPP)^2.
  // lower and upper are differences between value and corresponding boundaries.
  bigint lower;          ...
```

[↑ Back to docs](format_h_docs.md)

### `boundary`

```
  // Align data since unaligned access may be slower when crossing a
  // hardware-specific boundary.
  alignas(2) static const char data[] =
```

[↑ Back to docs](format_h_docs.md)

### `branches`

```
  };
  // We could avoid branches by using utf8_decode directly.
  for_each_codepoint(s, count_code_points{&num_code_points});
```

[↑ Back to docs](format_h_docs.md)

### `branchless`

```

// A public domain branchless UTF-8 decoder by Christopher Wellons:
// https://github.com/skeeto/branchless-utf8
```

[↑ Back to docs](format_h_docs.md)

### `break`

```

// Computes lhs * rhs / pow(2, 64) rounded to nearest with half-up tie breaking.
FMT_CONSTEXPR inline auto multiply(uint64_t lhs, uint64_t rhs) -> ui...
```

[↑ Back to docs](format_h_docs.md)

### `breaking`

```

// Computes lhs * rhs / pow(2, 64) rounded to nearest with half-up tie breaking.
FMT_CONSTEXPR inline auto multiply(uint64_t lhs, uint64_t rhs) -> ui...
```

[↑ Back to docs](format_h_docs.md)

### `broken`

```

// __builtin_clz is broken in clang with Microsoft codegen:
// https://github.com/fmtlib/fmt/issues/519.
```

[↑ Back to docs](format_h_docs.md)

### `bsr`

```
  // but uses smaller tables.
  // Maps bsr(n) to ceil(log10(pow(2, bsr(n) + 1) - 1)).
  static constexpr uint8_t bsr2log10[] = {
```

[↑ Back to docs](format_h_docs.md)

### `bsr2log10`

```
  // Maps bsr(n) to ceil(log10(pow(2, bsr(n) + 1) - 1)).
  static constexpr uint8_t bsr2log10[] = {
      1,  1,  1,  2,  2,  2,  3,  3,  3,  4,  4,  ...
```

[↑ Back to docs](format_h_docs.md)

### `buf`

```
    -> basic_appender<T> {
  buffer<T>& buf = get_container(it);
  buf.try_reserve(buf.size() + n);
```

[↑ Back to docs](format_h_docs.md)

### `buf_`

```
FMT_CONSTEXPR void for_each_codepoint(string_view s, F f) {
  auto decode = [f](const char* buf_ptr, const char* ptr) {
    auto cp = uint32_t();
```

[↑ Back to docs](format_h_docs.md)

### `buf_ptr`

```
FMT_CONSTEXPR void for_each_codepoint(string_view s, F f) {
  auto decode = [f](const char* buf_ptr, const char* ptr) {
    auto cp = uint32_t();
```

[↑ Back to docs](format_h_docs.md)

### `buffer`

```
    -> basic_appender<T> {
  buffer<T>& buf = get_container(it);
  buf.try_reserve(buf.size() + n);
```

[↑ Back to docs](format_h_docs.md)

### `buffer_`

```
// to avoid dynamic memory allocation.
enum { inline_buffer_size = 500 };

```

[↑ Back to docs](format_h_docs.md)

### `buffer_size`

```
// to avoid dynamic memory allocation.
enum { inline_buffer_size = 500 };

```

[↑ Back to docs](format_h_docs.md)

### `buffered`

```

// A writer to a buffered stream. It doesn't own the underlying stream.
class writer {
```

[↑ Back to docs](format_h_docs.md)

### `buffered_context`

```
template <typename Char> struct default_arg_formatter {
  using context = buffered_context<Char>;

```

[↑ Back to docs](format_h_docs.md)

### `bug`

```
                              const format_specs& specs) -> OutputIt {
  bool is_debug = specs.type() == presentation_type::debug;
  return write_padd...
```

[↑ Back to docs](format_h_docs.md)

### `builtin_types`

```
  using formatter_type FMT_DEPRECATED = formatter<T, Char>;
  enum { builtin_types = FMT_BUILTIN_TYPES };

```

[↑ Back to docs](format_h_docs.md)

### `builtins`

```
// __builtin_clz and __builtin_clzll, so only define FMT_BUILTIN_CLZ using the
// MSVC intrinsics if the clz and clzll builtins are not available.
#if...
```

[↑ Back to docs](format_h_docs.md)

### `but`

```
  without limitation the rights to use, copy, modify, merge, publish,
  distribute, sublicense, and/or sell copies of the Software, and to
  permit pe...
```

[↑ Back to docs](format_h_docs.md)

### `byte`

```
#  include <cmath>    // std::signbit
#  include <cstddef>  // std::byte
#  include <cstdint>  // uint32_t
```

[↑ Back to docs](format_h_docs.md)

### `bytes`

```
#else
  struct bytes {
    char data[sizeof(int)];
```

[↑ Back to docs](format_h_docs.md)


## C

### `CJK`

```
            cp == 0x232a ||  // RIGHT-POINTING ANGLE BRACKET
            // CJK ... Yi except IDEOGRAPHIC HALF FILL SPACE:
            (cp >= 0x2e80 &...
```

[↑ Back to docs](format_h_docs.md)

### `CLAIM`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `CONNECTION`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `CONTRACT`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `COPYRIGHT`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `Calculates`

```

// Calculates the index of the nth code point in a UTF-8 string.
inline auto code_point_index(string_view s, size_t n) -> size_t {
```

[↑ Back to docs](format_h_docs.md)

### `Can`

```
// Reports a system error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_system_error(int error_...
```

[↑ Back to docs](format_h_docs.md)

### `Char`

```

template <typename Char, typename Traits, typename Allocator>
struct is_contiguous<std::basic_string<Char, Traits, Allocator>>
```

[↑ Back to docs](format_h_docs.md)

### `Check`

```

// Check FMT_CPLUSPLUS to avoid a warning in MSVC.
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
```

[↑ Back to docs](format_h_docs.md)

### `Christopher`

```

// A public domain branchless UTF-8 decoder by Christopher Wellons:
// https://github.com/skeeto/branchless-utf8
```

[↑ Back to docs](format_h_docs.md)

### `Clang`

```
#if FMT_MSC_VERSION && !defined(FMT_BUILTIN_CLZLL)
// Avoid Clang with Microsoft CodeGen's -Wunknown-pragmas warning.
#  ifndef __clang__
```

[↑ Back to docs](format_h_docs.md)

### `CodeGen`

```
#if FMT_MSC_VERSION && !defined(FMT_BUILTIN_CLZLL)
// Avoid Clang with Microsoft CodeGen's -Wunknown-pragmas warning.
#  ifndef __clang__
```

[↑ Back to docs](format_h_docs.md)

### `Compares`

```

// Compares two characters for equality.
template <typename Char> auto equal2(const Char* lhs, const char* rhs) -> bool {
```

[↑ Back to docs](format_h_docs.md)

### `Compatibility`

```
            (cp >= 0xac00 && cp <= 0xd7a3) ||    // Hangul Syllables
            (cp >= 0xf900 && cp <= 0xfaff) ||    // CJK Compatibility Ideographs
...
```

[↑ Back to docs](format_h_docs.md)

### `Compilers`

```
        else {
          // Compilers are not aware of how to leverage the maximum value of
          // second_third_subsegments to find out a better...
```

[↑ Back to docs](format_h_docs.md)

### `Compute`

```
      [static_cast<unsigned char>(*s) >> 3];
  // Compute the pointer to the next character early so that the next
  // iteration can start working on...
```

[↑ Back to docs](format_h_docs.md)

### `Computes`

```

// Computes approximate display width of a UTF-8 string.
FMT_CONSTEXPR inline auto compute_width(string_view s) -> size_t {
```

[↑ Back to docs](format_h_docs.md)

### `Constructs`

```
 public:
  /// Constructs a `basic_memory_buffer` object moving the content of the other
  /// object to it.
```

[↑ Back to docs](format_h_docs.md)

### `Context`

```

template <typename Context, typename ID>
FMT_CONSTEXPR auto get_arg(Context& ctx, ID id) -> basic_format_arg<Context> {
```

[↑ Back to docs](format_h_docs.md)

### `ContiguousRange`

```
  using detail::buffer<T>::append;
  template <typename ContiguousRange>
  FMT_CONSTEXPR20 void append(const ContiguousRange& range) {
```

[↑ Back to docs](format_h_docs.md)

### `Convert`

```

// Converts a compile-time string to basic_string_view.
FMT_EXPORT template <typename Char, size_t N>
```

[↑ Back to docs](format_h_docs.md)

### `Converts`

```

// Converts a compile-time string to basic_string_view.
FMT_EXPORT template <typename Char, size_t N>
```

[↑ Back to docs](format_h_docs.md)

### `Copyright`

```

  Copyright (c) 2012 - present, Victor Zverovich

```

[↑ Back to docs](format_h_docs.md)

### `Counts`

```

// Counts the number of digits in n. BITS = log2(radix).
template <int BITS, typename UInt>
```

[↑ Back to docs](format_h_docs.md)

### `c_str`

```
template <typename Char, typename Traits, typename Allocator>
struct is_contiguous<std::basic_string<Char, Traits, Allocator>>
    : std::true_type {}...
```

[↑ Back to docs](format_h_docs.md)

### `calculation`

```
        // subsegments, each with 9, 9, and 0 ~ 1 digits so that each fits
        // in 32-bits which usually allows faster calculation than in
     ...
```

[↑ Back to docs](format_h_docs.md)

### `call`

```
/**
 * A dynamically growing memory buffer for trivially copyable/constructible
 * types with the first `SIZE` elements stored in the object itself. M...
```

[↑ Back to docs](format_h_docs.md)

### `called`

```
      this->set(data, capacity);
      // Set pointer to the inline array so that delete is not called
      // when deallocating.
```

[↑ Back to docs](format_h_docs.md)

### `caller`

```
// Formats a decimal unsigned integer value writing to out pointing to a buffer
// of specified size. The caller must ensure that the buffer is large ...
```

[↑ Back to docs](format_h_docs.md)

### `can`

```
#  if FMT_MSC_VERSION
#    include <intrin.h>  // _BitScanReverse[64], _umul128
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `cannot`

```

  // We cannot create a file buffer in advance because any write to a FILE may
  // invalidate it.
```

[↑ Back to docs](format_h_docs.md)

### `canonical`

```
 * Errors are reported in e, which will be non-zero if the parsed
 * character was somehow invalid: invalid byte sequence, non-canonical
 * encoding, ...
```

[↑ Back to docs](format_h_docs.md)

### `capacity`

```
  auto size = buf.size();
  if (buf.capacity() < size + n) return nullptr;
  buf.try_resize(size + n);
```

[↑ Back to docs](format_h_docs.md)

### `carrier_uint`

```
template <> struct float_info<float> {
  using carrier_uint = uint32_t;
  static const int exponent_bits = 8;
```

[↑ Back to docs](format_h_docs.md)

### `carry`

```
#if FMT_HAS_BUILTIN(__builtin_addcll) && !defined(__ibmxl__)
    unsigned long long carry;
    lo_ = __builtin_addcll(lo_, n, 0, &carry);
```

[↑ Back to docs](format_h_docs.md)

### `case`

```
// Returns the number of decimal digits in n. Leading zeros are not counted
// except for n == 0 in which case count_digits returns 1.
FMT_CONSTEXPR20...
```

[↑ Back to docs](format_h_docs.md)

### `cast`

```
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
#    include <bit>  // std::bit_cast
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `cause`

```
template <typename Exception> inline void do_throw(const Exception& x) {
  // Silence unreachable code warnings in MSVC and NVCC because these
  // ar...
```

[↑ Back to docs](format_h_docs.md)

### `ceil`

```
  // but uses smaller tables.
  // Maps bsr(n) to ceil(log10(pow(2, bsr(n) + 1) - 1)).
  static constexpr uint8_t bsr2log10[] = {
```

[↑ Back to docs](format_h_docs.md)

### `center`

```
    case '>': alignment = align::right; break;
    case '^': alignment = align::center; break;
    }
```

[↑ Back to docs](format_h_docs.md)

### `char`

```

  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
```

[↑ Back to docs](format_h_docs.md)

### `char_t`

```
                  !std::is_same<T, char>::value &&
                  !std::is_same<T, wchar_t>::value>;

```

[↑ Back to docs](format_h_docs.md)

### `char_traits`

```
  // with a raw character array (i.e. not defined as a string).
  return {s, N - (std::char_traits<Char>::to_int_type(s[N - 1]) == 0 ? 1 : 0)};
}
```

[↑ Back to docs](format_h_docs.md)

### `char_type`

```
FMT_CONSTEXPR int get_dynamic_spec(
    arg_id_kind kind, const arg_ref<typename Context::char_type>& ref,
    Context& ctx) {
```

[↑ Back to docs](format_h_docs.md)

### `character`

```

// Attempts to reserve space for n extra characters in the output range.
// Returns a pointer to the reserved range or a reference to it.
```

[↑ Back to docs](format_h_docs.md)

### `characters`

```

// Attempts to reserve space for n extra characters in the output range.
// Returns a pointer to the reserved range or a reference to it.
```

[↑ Back to docs](format_h_docs.md)

### `charge`

```

  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
```

[↑ Back to docs](format_h_docs.md)

### `chars`

```
  auto p = s.data();
  const size_t block_size = 4;  // utf8_decode always reads blocks of 4 chars.
  if (s.size() >= block_size) {
```

[↑ Back to docs](format_h_docs.md)

### `check`

```
  auto result = To();
  if (const_check(is_big_endian())) {
    for (int i = 0; i < size; ++i)
```

[↑ Back to docs](format_h_docs.md)

### `check_arg_id`

```
  FMT_CONSTEXPR auto on_arg_id(int id) -> int {
    parse_ctx.check_arg_id(id);
    return id;
```

[↑ Back to docs](format_h_docs.md)

### `check_char_specs`

```
      conditional_t<std::is_same<Char, char>::value, unsigned char, unsigned>;
  return check_char_specs(specs)
             ? write_char<Char>(out, v...
```

[↑ Back to docs](format_h_docs.md)

### `checking`

```
constexpr auto fractional_part_rounding_thresholds(int index) -> uint32_t {
  // For checking rounding thresholds.
  // The kth entry is chosen to be ...
```

[↑ Back to docs](format_h_docs.md)

### `chosen`

```
  // For checking rounding thresholds.
  // The kth entry is chosen to be the smallest integer such that the
  // upper 32-bits of 10^(k+1) times it i...
```

[↑ Back to docs](format_h_docs.md)

### `chr`

```
    break;
  case presentation_type::chr:
    return write_char<Char>(out, static_cast<Char>(value), specs);
```

[↑ Back to docs](format_h_docs.md)

### `clang`

```

// __builtin_clz is broken in clang with Microsoft codegen:
// https://github.com/fmtlib/fmt/issues/519.
```

[↑ Back to docs](format_h_docs.md)

### `class`

```
  auto to = To();
  // The cast suppresses a bogus -Wclass-memaccess on GCC.
  std::memcpy(static_cast<void*>(&to), &from, sizeof(to));
```

[↑ Back to docs](format_h_docs.md)

### `classic`

```
template <typename T>
struct is_locale<T, void_t<decltype(T::classic())>> : std::true_type {};

```

[↑ Back to docs](format_h_docs.md)

### `clear`

```
      other.set(other.store_, 0);
      other.clear();
    }
```

[↑ Back to docs](format_h_docs.md)


## D

### `DAMAGES`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `DEALINGS`

```
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

```

[↑ Back to docs](format_h_docs.md)

### `DEPRECATED`

```

// DEPRECATED! https://github.com/fmtlib/fmt/issues/4292.
template <typename T, typename Enable = void>
```

[↑ Back to docs](format_h_docs.md)

### `Deallocate`

```

  // Deallocate memory allocated by the buffer.
  FMT_CONSTEXPR20 void deallocate() {
```

[↑ Back to docs](format_h_docs.md)

### `DecimalFP`

```

template <typename Char, typename OutputIt, typename DecimalFP,
          typename Grouping = digit_grouping<Char>>
```

[↑ Back to docs](format_h_docs.md)

### `Decode`

```
// https://github.com/skeeto/branchless-utf8
/* Decode the next character, c, from s, reporting errors in e.
 *
```

[↑ Back to docs](format_h_docs.md)

### `Defining`

```

// Defining FMT_REDUCE_INT_INSTANTIATIONS to 1, will reduce the number of
// integer formatter template instantiations to just one by only using the
```

[↑ Back to docs](format_h_docs.md)

### `Divides`

```

  // Divides this bignum by divisor, assigning the remainder to this and
  // returning the quotient.
```

[↑ Back to docs](format_h_docs.md)

### `Don`

```

  // Don't inherit from Allocator to avoid generating type_info for it.
  FMT_NO_UNIQUE_ADDRESS Allocator alloc_;
```

[↑ Back to docs](format_h_docs.md)

### `Dragon4`

```

    // Use Dragon4 only when there might be not enough digits in the first
    // segment.
```

[↑ Back to docs](format_h_docs.md)

### `Dragonbox`

```
// Computes floor(log10(pow(2, e))) for e in [-2620, 2620] using the method from
// https://fmt.dev/papers/Dragonbox.pdf#page=28, section 6.1.
inline ...
```

[↑ Back to docs](format_h_docs.md)


## E

### `EDG`

```
    defined(__INTEL_RTTI__) || defined(__RTTI)
// __RTTI is for EDG compilers. _CPPRTTI is for MSVC.
#  define FMT_USE_RTTI 1
```

[↑ Back to docs](format_h_docs.md)

### `EVENT`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `EXPRESS`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `Emoticons`

```
            (cp >= 0x30000 && cp <= 0x3fffd) ||
            // Miscellaneous Symbols and Pictographs + Emoticons:
            (cp >= 0x1f300 && cp <= ...
```

[↑ Back to docs](format_h_docs.md)

### `Enable`

```
// Type-specific information that Dragonbox uses.
template <typename T, typename Enable = void> struct float_info;

```

[↑ Back to docs](format_h_docs.md)

### `Enum`

```
 */
template <typename Enum>
constexpr auto underlying(Enum e) noexcept -> underlying_t<Enum> {
```

[↑ Back to docs](format_h_docs.md)

### `Errors`

```
 *
 * Errors are reported in e, which will be non-zero if the parsed
 * character was somehow invalid: invalid byte sequence, non-canonical
```

[↑ Back to docs](format_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](format_h_docs.md)

### `Exception`

```
namespace detail {
template <typename Exception> inline void do_throw(const Exception& x) {
  // Silence unreachable code warnings in MSVC and NVCC be...
```

[↑ Back to docs](format_h_docs.md)

### `Expect`

```
    static_assert(sizeof(WChar) == 2 || sizeof(WChar) == 4,
                  "Expect utf16 or utf32");
    if (!convert(s, policy))
```

[↑ Back to docs](format_h_docs.md)

### `Extract`

```
  } else {
    // Extract significand bits and exponent bits.
    using info = dragonbox::float_info<double>;
```

[↑ Back to docs](format_h_docs.md)


## F

### `FILE`

```
#    define FMT_THROW(x) \
      ::fmt::detail::assert_fail(__FILE__, __LINE__, (x).what())
#  endif  // FMT_USE_EXCEPTIONS
```

[↑ Back to docs](format_h_docs.md)

### `FILL`

```
            cp == 0x232a ||  // RIGHT-POINTING ANGLE BRACKET
            // CJK ... Yi except IDEOGRAPHIC HALF FILL SPACE:
            (cp >= 0x2e80 &...
```

[↑ Back to docs](format_h_docs.md)

### `FITNESS`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_API`

```
namespace detail {
FMT_API auto write_console(int fd, string_view text) -> bool;
FMT_API void print(FILE*, string_view);
```

[↑ Back to docs](format_h_docs.md)

### `FMT_ASSERT`

```
inline auto clz(uint32_t x) -> int {
  FMT_ASSERT(x != 0, "");
  FMT_MSC_WARNING(suppress : 6102)  // Suppress a bogus static analysis warning.
```

[↑ Back to docs](format_h_docs.md)

### `FMT_BEGIN_EXPORT`

```

FMT_BEGIN_EXPORT

```

[↑ Back to docs](format_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```
#    if FMT_MSC_VERSION || defined(__NVCC__)
FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](format_h_docs.md)

### `FMT_BUILTIN_CLZ`

```
#  if FMT_HAS_BUILTIN(__builtin_clz) || FMT_GCC_VERSION || FMT_ICC_VERSION
#    define FMT_BUILTIN_CLZ(n) __builtin_clz(n)
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `FMT_BUILTIN_CLZLL`

```
#  if FMT_HAS_BUILTIN(__builtin_clzll) || FMT_GCC_VERSION || FMT_ICC_VERSION
#    define FMT_BUILTIN_CLZLL(n) __builtin_clzll(n)
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `FMT_BUILTIN_TYPES`

```
using is_builtin =
    bool_constant<std::is_same<T, int>::value || FMT_BUILTIN_TYPES>;

```

[↑ Back to docs](format_h_docs.md)

### `FMT_CLANG_VERSION`

```
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 1
#elif FMT_CLANG_VERSION >= 1200 && FMT_CPLUSPLUS >= 202002L
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 1
```

[↑ Back to docs](format_h_docs.md)

### `FMT_COMPILE_STRING`

```
    /* Use a macro-like name to avoid shadowing warnings. */                  \
    struct FMT_VISIBILITY("hidden") FMT_COMPILE_STRING : base {       ...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_CONSTEXPR`

```

FMT_CONSTEXPR inline void abort_fuzzing_if(bool condition) {
  ignore_unused(condition);
```

[↑ Back to docs](format_h_docs.md)

### `FMT_CONSTEXPR20`

```
template <typename To, typename From, FMT_ENABLE_IF(sizeof(To) == sizeof(From))>
FMT_CONSTEXPR20 auto bit_cast(const From& from) -> To {
#ifdef __cpp_...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_CPLUSPLUS`

```

// Check FMT_CPLUSPLUS to avoid a warning in MSVC.
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
```

[↑ Back to docs](format_h_docs.md)

### `FMT_DEPRECATED`

```
  using iterator = OutputIt;
  using parse_context_type FMT_DEPRECATED = parse_context<Char>;
  template <typename T>
```

[↑ Back to docs](format_h_docs.md)

### `FMT_ENABLE_IF`

```
// Implementation of std::bit_cast for pre-C++20.
template <typename To, typename From, FMT_ENABLE_IF(sizeof(To) == sizeof(From))>
FMT_CONSTEXPR20 aut...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
namespace detail {
```

[↑ Back to docs](format_h_docs.md)

### `FMT_END_NAMESPACE`

```
}  // namespace detail
FMT_END_NAMESPACE
#      define FMT_THROW(x) detail::do_throw(x)
```

[↑ Back to docs](format_h_docs.md)

### `FMT_EXPORT`

```
// Converts a compile-time string to basic_string_view.
FMT_EXPORT template <typename Char, size_t N>
constexpr auto compile_string_to_view(const Char...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_FALLTHROUGH`

```
    break;
  case '"':  FMT_FALLTHROUGH;
  case '\'': FMT_FALLTHROUGH;
```

[↑ Back to docs](format_h_docs.md)

### `FMT_FORMAT_AS`

```

#define FMT_FORMAT_AS(Type, Base)                                   \
  template <typename Char>                                          \
```

[↑ Back to docs](format_h_docs.md)

### `FMT_FORMAT_H_`

```

#ifndef FMT_FORMAT_H_
#define FMT_FORMAT_H_
```

[↑ Back to docs](format_h_docs.md)

### `FMT_FUNC`

```
#ifdef FMT_HEADER_ONLY
#  define FMT_FUNC inline
#  include "format-inl.h"
```

[↑ Back to docs](format_h_docs.md)

### `FMT_FUZZ`

```
  ignore_unused(condition);
#ifdef FMT_FUZZ
  if (condition) throw std::runtime_error("fuzzing limit reached");
```

[↑ Back to docs](format_h_docs.md)

### `FMT_GCC_VERSION`

```
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 0
#elif FMT_GCC_VERSION >= 903 && FMT_CPLUSPLUS >= 201709L
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 1
```

[↑ Back to docs](format_h_docs.md)

### `FMT_HAS_BUILTIN`

```
#if !FMT_MSC_VERSION
#  if FMT_HAS_BUILTIN(__builtin_clz) || FMT_GCC_VERSION || FMT_ICC_VERSION
#    define FMT_BUILTIN_CLZ(n) __builtin_clz(n)
```

[↑ Back to docs](format_h_docs.md)

### `FMT_HAS_FEATURE`

```
// Use the provided definition.
#elif defined(__GXX_RTTI) || FMT_HAS_FEATURE(cxx_rtti) || defined(_CPPRTTI) || \
    defined(__INTEL_RTTI__) || define...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_HAS_INCLUDE`

```
// Check FMT_CPLUSPLUS to avoid a warning in MSVC.
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
#    include <bit>  // std::bit_cast
```

[↑ Back to docs](format_h_docs.md)

### `FMT_HEADER_ONLY`

```

#ifndef FMT_HEADER_ONLY
FMT_BEGIN_EXPORT
```

[↑ Back to docs](format_h_docs.md)

### `FMT_ICC_VERSION`

```
#if !FMT_MSC_VERSION
#  if FMT_HAS_BUILTIN(__builtin_clz) || FMT_GCC_VERSION || FMT_ICC_VERSION
#    define FMT_BUILTIN_CLZ(n) __builtin_clz(n)
```

[↑ Back to docs](format_h_docs.md)

### `FMT_INC`

```
// This increments the upper 32 bits (log10(T) - 1) when >= T is added.
#  define FMT_INC(T) (((sizeof(#T) - 1ull) << 32) - T)
  static constexpr uint...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_INLINE`

```
#if defined __cpp_inline_variables && __cpp_inline_variables >= 201606L
#  define FMT_INLINE_VARIABLE inline
#else
```

[↑ Back to docs](format_h_docs.md)

### `FMT_INLINE_VARIABLE`

```
#if defined __cpp_inline_variables && __cpp_inline_variables >= 201606L
#  define FMT_INLINE_VARIABLE inline
#else
```

[↑ Back to docs](format_h_docs.md)

### `FMT_LIB_EXPORT`

```
// Visibility when compiled as a shared library/object.
#if defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
#  define FMT_SO_VISIBILITY(value) FMT_VISI...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <cmath>    // std::signbit
```

[↑ Back to docs](format_h_docs.md)

### `FMT_MSC_VERSION`

```

#  if FMT_MSC_VERSION
#    include <intrin.h>  // _BitScanReverse[64], _umul128
```

[↑ Back to docs](format_h_docs.md)

### `FMT_MSC_WARNING`

```
  FMT_ASSERT(x != 0, "");
  FMT_MSC_WARNING(suppress : 6102)  // Suppress a bogus static analysis warning.
  unsigned long r = 0;
```

[↑ Back to docs](format_h_docs.md)

### `FMT_NODISCARD`

```
template <size_t SIZE>
FMT_NODISCARD auto to_string(const basic_memory_buffer<char, SIZE>& buf)
    -> std::string {
```

[↑ Back to docs](format_h_docs.md)

### `FMT_NOINLINE`

```
#if FMT_GCC_VERSION || FMT_CLANG_VERSION
#  define FMT_NOINLINE __attribute__((noinline))
#else
```

[↑ Back to docs](format_h_docs.md)

### `FMT_NORETURN`

```

  FMT_NORETURN void on_error(const char* message) { report_error(message); }
};
```

[↑ Back to docs](format_h_docs.md)

### `FMT_NO_UNIQUE_ADDRESS`

```
  // Don't inherit from Allocator to avoid generating type_info for it.
  FMT_NO_UNIQUE_ADDRESS Allocator alloc_;

```

[↑ Back to docs](format_h_docs.md)

### `FMT_OPTIMIZE_SIZE`

```
#ifdef FMT_BUILTIN_CLZLL
  if (!is_constant_evaluated() && !FMT_OPTIMIZE_SIZE) return do_count_digits(n);
#endif
```

[↑ Back to docs](format_h_docs.md)

### `FMT_POWERS_OF_10`

```

#define FMT_POWERS_OF_10(factor)                                  \
  factor * 10, (factor) * 100, (factor) * 1000, (factor) * 10000, \
```

[↑ Back to docs](format_h_docs.md)

### `FMT_PRAGMA_CLANG`

```
// Suppress a misleading warning in older versions of clang.
FMT_PRAGMA_CLANG(diagnostic ignored "-Wweak-vtables")

```

[↑ Back to docs](format_h_docs.md)

### `FMT_REDUCE_INT_INSTANTIATIONS`

```

// Defining FMT_REDUCE_INT_INSTANTIATIONS to 1, will reduce the number of
// integer formatter template instantiations to just one by only using the
```

[↑ Back to docs](format_h_docs.md)

### `FMT_REMOVE_TRANSITIVE_INCLUDES`

```
#  define _LIBCPP_REMOVE_TRANSITIVE_INCLUDES
#  define FMT_REMOVE_TRANSITIVE_INCLUDES
#endif
```

[↑ Back to docs](format_h_docs.md)

### `FMT_SHARED`

```
// Visibility when compiled as a shared library/object.
#if defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
#  define FMT_SO_VISIBILITY(value) FMT_VISI...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_SO_VISIBILITY`

```
#if defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
#  define FMT_SO_VISIBILITY(value) FMT_VISIBILITY(value)
#else
```

[↑ Back to docs](format_h_docs.md)

### `FMT_STRING`

```

#define FMT_STRING_IMPL(s, base)                                              \
  [] {                                                               ...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_STRING_IMPL`

```

#define FMT_STRING_IMPL(s, base)                                              \
  [] {                                                               ...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_STRING_VIEW`

```
    };                                                                        \
    using FMT_STRING_VIEW =                                           ...
```

[↑ Back to docs](format_h_docs.md)

### `FMT_THROW`

```

#ifndef FMT_THROW
#  if FMT_USE_EXCEPTIONS
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_EXCEPTIONS`

```
#ifndef FMT_THROW
#  if FMT_USE_EXCEPTIONS
#    if FMT_MSC_VERSION || defined(__NVCC__)
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_FLOAT128`

```

#if defined(FMT_USE_FLOAT128)
// Use the provided definition.
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_FULL_CACHE_DRAGONBOX`

```

#ifndef FMT_USE_FULL_CACHE_DRAGONBOX
#  define FMT_USE_FULL_CACHE_DRAGONBOX 0
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_INT128`

```

using uint128_t = conditional_t<FMT_USE_INT128, uint128_opt, uint128_fallback>;

```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_LOCALE`

```

#if FMT_USE_LOCALE
// Writes a localized value.
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_NONTYPE_TEMPLATE_ARGS`

```

#if defined(FMT_USE_NONTYPE_TEMPLATE_ARGS)
// Use the provided definition.
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_RTTI`

```
// Check if RTTI is disabled.
#ifdef FMT_USE_RTTI
// Use the provided definition.
```

[↑ Back to docs](format_h_docs.md)

### `FMT_USE_STRING_VIEW`

```
#    include <string_view>
#    define FMT_USE_STRING_VIEW
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `FMT_VISIBILITY`

```
#if defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
#  define FMT_SO_VISIBILITY(value) FMT_VISIBILITY(value)
#else
```

[↑ Back to docs](format_h_docs.md)

### `FOR`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `FPP`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `FROM`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `First`

```
                        countl_zero(static_cast<uint32_t>(exp)) - 1);
    // pow(10, exp) = pow(5, exp) * pow(2, exp). First compute pow(5, exp) by
  ...
```

[↑ Back to docs](format_h_docs.md)

### `Fixed`

```

// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White...
```

[↑ Back to docs](format_h_docs.md)

### `Float`

```

// Returns true iff Float has the implicit bit which is not stored.
template <typename Float> constexpr auto has_implicit_bit() -> bool {
```

[↑ Back to docs](format_h_docs.md)

### `Floating`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `For`

```
/*
  Formatting library for C++

```

[↑ Back to docs](format_h_docs.md)

### `FormatContext`

```
template <typename T, typename Char, type TYPE>
template <typename FormatContext>
FMT_CONSTEXPR auto native_formatter<T, Char, TYPE>::format(
```

[↑ Back to docs](format_h_docs.md)

### `Formats`

```

  /// Formats `args` according to specifications in `fmt` and writes the
  /// output to the file.
```

[↑ Back to docs](format_h_docs.md)

### `Formatting`

```
/*
  Formatting library for C++

```

[↑ Back to docs](format_h_docs.md)

### `Forms`

```
            (cp >= 0xf900 && cp <= 0xfaff) ||    // CJK Compatibility Ideographs
            (cp >= 0xfe10 && cp <= 0xfe19) ||    // Vertical Forms
  ...
```

[↑ Back to docs](format_h_docs.md)

### `From`

```
// Implementation of std::bit_cast for pre-C++20.
template <typename To, typename From, FMT_ENABLE_IF(sizeof(To) == sizeof(From))>
FMT_CONSTEXPR20 aut...
```

[↑ Back to docs](format_h_docs.md)

### `Fullwidth`

```
            (cp >= 0xfe30 && cp <= 0xfe6f) ||    // CJK Compatibility Forms
            (cp >= 0xff00 && cp <= 0xff60) ||    // Fullwidth Forms
      ...
```

[↑ Back to docs](format_h_docs.md)


## G

### `GCC`

```
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 0
#elif FMT_GCC_VERSION >= 903 && FMT_CPLUSPLUS >= 201709L
#  define FMT_USE_NONTYPE_TEMPLATE_ARGS 1
```

[↑ Back to docs](format_h_docs.md)

### `Generate`

```
  if (shortest) {
    // Generate the shortest representation.
    num_digits = 0;
```

[↑ Back to docs](format_h_docs.md)

### `Grouping`

```
}
template <typename Char, typename OutputIt, typename T, typename Grouping>
FMT_CONSTEXPR20 auto write_significand(OutputIt out, T significand,
```

[↑ Back to docs](format_h_docs.md)


## H

### `HALF`

```
            cp == 0x232a ||  // RIGHT-POINTING ANGLE BRACKET
            // CJK ... Yi except IDEOGRAPHIC HALF FILL SPACE:
            (cp >= 0x2e80 &...
```

[↑ Back to docs](format_h_docs.md)

### `HOLDERS`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `Handle`

```
      if (sizeof(WChar) == 2 && c >= 0xd800 && c <= 0xdfff) {
        // Handle a surrogate pair.
        ++p;
```

[↑ Back to docs](format_h_docs.md)

### `Hangul`

```
          (cp >= 0x1100 &&
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
```

[↑ Back to docs](format_h_docs.md)


## I

### `IDEOGRAPHIC`

```
            cp == 0x232a ||  // RIGHT-POINTING ANGLE BRACKET
            // CJK ... Yi except IDEOGRAPHIC HALF FILL SPACE:
            (cp >= 0x2e80 &...
```

[↑ Back to docs](format_h_docs.md)

### `IEEE754`

```

  // Constructs fp from an IEEE754 floating-point number.
  template <typename Float> FMT_CONSTEXPR basic_fp(Float n) { assign(n); }
```

[↑ Back to docs](format_h_docs.md)

### `IMPLIED`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `INCLUDING`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `INF`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `Ideographs`

```
            (cp >= 0xac00 && cp <= 0xd7a3) ||    // Hangul Syllables
            (cp >= 0xf900 && cp <= 0xfaff) ||    // CJK Compatibility Ideographs
...
```

[↑ Back to docs](format_h_docs.md)

### `Implementation`

```

// Implementation of std::bit_cast for pre-C++20.
template <typename To, typename From, FMT_ENABLE_IF(sizeof(To) == sizeof(From))>
```

[↑ Back to docs](format_h_docs.md)

### `Increases`

```

  /// Increases the buffer capacity to `new_capacity`.
  void reserve(size_t new_capacity) { this->try_reserve(new_capacity); }
```

[↑ Back to docs](format_h_docs.md)

### `InputIt`

```

template <typename OutChar, typename InputIt, typename OutputIt>
FMT_CONSTEXPR FMT_NOINLINE auto copy_noinline(InputIt begin, InputIt end,
```

[↑ Back to docs](format_h_docs.md)

### `Insert`

```
      if (s != sign::none) *it++ = detail::getsign<Char>(s);
      // Insert a decimal point after the first digit and add an exponent.
      it = wri...
```

[↑ Back to docs](format_h_docs.md)

### `Int`

```

template <typename UInt>
FMT_CONSTEXPR20 inline auto countl_zero_fallback(UInt n) -> int {
```

[↑ Back to docs](format_h_docs.md)

### `Integer`

```
  for (;;) {
    // Integer division is slow so do it for a group of four digits instead
    // of for every digit. The idea comes from the talk by Al...
```

[↑ Back to docs](format_h_docs.md)

### `Invariant`

```
  }
  // Invariant: value == (numerator / denominator) * pow(10, exp10).
  if (shortest) {
```

[↑ Back to docs](format_h_docs.md)

### `Invokes`

```

// Invokes f(cp, sv) for every code point cp in s with sv being the string view
// corresponding to the code point. cp is invalid_code_point on error...
```

[↑ Back to docs](format_h_docs.md)

### `Iterator`

```

template <typename Iterator>
constexpr auto reserve(Iterator& it, size_t) -> Iterator& {
```

[↑ Back to docs](format_h_docs.md)


## J

### `Jamo`

```
          (cp >= 0x1100 &&
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
```

[↑ Back to docs](format_h_docs.md)


## K

### `KIND`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `Kendall`

```
inline auto do_count_digits(uint64_t n) -> int {
  // This has comparable performance to the version by Kendall Willets
  // (https://github.com/fmtli...
```

[↑ Back to docs](format_h_docs.md)


## L

### `LEFT`

```
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
            cp == 0x232a ||  ...
```

[↑ Back to docs](format_h_docs.md)

### `LIABILITY`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `LIABLE`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `LIMITED`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `Lambda`

```
#endif
  // Lambda avoids unreachable code warnings from NVHPC.
  return [](UInt m) {
```

[↑ Back to docs](format_h_docs.md)

### `Leading`

```

// Returns the number of decimal digits in n. Leading zeros are not counted
// except for n == 0 in which case count_digits returns 1.
```

[↑ Back to docs](format_h_docs.md)

### `Limit`

```
    if (fixed) dragon_flags |= dragon::fixed;
    // Limit precision to the maximum possible number of significant digits in
    // an IEEE754 double ...
```

[↑ Back to docs](format_h_docs.md)

### `Locale`

```
 public:
  template <typename Locale,
            FMT_ENABLE_IF(std::is_same<Locale, locale_ref>::value)>
```

[↑ Back to docs](format_h_docs.md)


## M

### `MERCHANTABILITY`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `MSB`

```
          //    strictly larger than 1/2.
          //  - If the MSB of fractional_part is set, then the fractional part
          //    must be at le...
```

[↑ Back to docs](format_h_docs.md)

### `MSVC`

```

// Check FMT_CPLUSPLUS to avoid a warning in MSVC.
#  if FMT_HAS_INCLUDE(<bit>) && FMT_CPLUSPLUS > 201703L
```

[↑ Back to docs](format_h_docs.md)

### `Make`

```
  }
  // Make buffer large enough for any base.
  char buffer[num_bits<UInt>()];
```

[↑ Back to docs](format_h_docs.md)

### `Maps`

```
  // but uses smaller tables.
  // Maps bsr(n) to ceil(log10(pow(2, bsr(n) + 1) - 1)).
  static constexpr uint8_t bsr2log10[] = {
```

[↑ Back to docs](format_h_docs.md)

### `Microsoft`

```

// __builtin_clz is broken in clang with Microsoft codegen:
// https://github.com/fmtlib/fmt/issues/519.
```

[↑ Back to docs](format_h_docs.md)

### `Miscellaneous`

```
            (cp >= 0x30000 && cp <= 0x3fffd) ||
            // Miscellaneous Symbols and Pictographs + Emoticons:
            (cp >= 0x1f300 && cp <= ...
```

[↑ Back to docs](format_h_docs.md)

### `Most`

```
 * A dynamically growing memory buffer for trivially copyable/constructible
 * types with the first `SIZE` elements stored in the object itself. Most
...
```

[↑ Back to docs](format_h_docs.md)

### `Move`

```
 private:
  // Move data from other to this buffer.
  FMT_CONSTEXPR20 void move(basic_memory_buffer& other) {
```

[↑ Back to docs](format_h_docs.md)

### `Moves`

```

  /// Moves the content of the other `basic_memory_buffer` object to this one.
  auto operator=(basic_memory_buffer&& other) noexcept -> basic_memory...
```

[↑ Back to docs](format_h_docs.md)

### `Multiply`

```
#else
  // Multiply 32-bit parts of significands.
  uint64_t mask = (1ULL << 32) - 1;
```

[↑ Back to docs](format_h_docs.md)


## N

### `NAN`

```
  auto str =
      isnan ? (specs.upper() ? "NAN" : "nan") : (specs.upper() ? "INF" : "inf");
  constexpr size_t str_size = 3;
```

[↑ Back to docs](format_h_docs.md)

### `NONINFRINGEMENT`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `NOT`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `NUL`

```
    -> basic_string_view<Char> {
  // Remove trailing NUL character if needed. Won't be present if this is used
  // with a raw character array (i.e. ...
```

[↑ Back to docs](format_h_docs.md)

### `NVCC`

```
#  if FMT_USE_EXCEPTIONS
#    if FMT_MSC_VERSION || defined(__NVCC__)
FMT_BEGIN_NAMESPACE
```

[↑ Back to docs](format_h_docs.md)

### `NVHPC`

```
#endif
  // Lambda avoids unreachable code warnings from NVHPC.
  return [](UInt m) {
```

[↑ Back to docs](format_h_docs.md)

### `NaN`

```
                                 locale_ref loc) -> OutputIt {
  // Use signbit because value < 0 is false for NaN.
  sign s = detail::signbit(value) ...
```

[↑ Back to docs](format_h_docs.md)

### `Neither`

```
  // Compute the pointer to the next character early so that the next
  // iteration can start working on the next character. Neither Clang
  // nor G...
```

[↑ Back to docs](format_h_docs.md)

### `Normalize`

```

// Normalizes the value converted from double and multiplied by (1 << SHIFT).
template <int SHIFT = 0, typename F>
```

[↑ Back to docs](format_h_docs.md)

### `Normalizes`

```

// Normalizes the value converted from double and multiplied by (1 << SHIFT).
template <int SHIFT = 0, typename F>
```

[↑ Back to docs](format_h_docs.md)

### `Not`

```
        if (precision < 0) {
          // Nothing to do, since all we have are just leading zeros.
          buf.try_resize(0);
```

[↑ Back to docs](format_h_docs.md)

### `Nothing`

```
        if (precision < 0) {
          // Nothing to do, since all we have are just leading zeros.
          buf.try_resize(0);
```

[↑ Back to docs](format_h_docs.md)

### `Numbers`

```

// Numbers with exponents greater or equal to the returned value will use
// the exponential notation.
```

[↑ Back to docs](format_h_docs.md)


## O

### `OTHER`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `OTHERWISE`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `OUT`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `Octal`

```
    num_digits = count_digits<3>(value);
    // Octal prefix '0' is counted as a digit, so only add it if precision
    // is not greater than the num...
```

[↑ Back to docs](format_h_docs.md)

### `Optimization`

```
    // of for every digit. The idea comes from the talk by Alexandrescu
    // "Three Optimization Tips for C++". See speed-test for a comparison.
   ...
```

[↑ Back to docs](format_h_docs.md)

### `Optional`

```

  --- Optional exception to the license ---

```

[↑ Back to docs](format_h_docs.md)

### `Otherwise`

```
    // Use the fixed notation if the exponent is in [exp_lower, exp_upper),
    // e.g. 0.0001 instead of 1e-04. Otherwise use the exponent notation.
...
```

[↑ Back to docs](format_h_docs.md)

### `Out`

```
// Returns a pointer to the reserved range or a reference to it.
template <typename OutputIt,
          FMT_ENABLE_IF(is_back_insert_iterator<OutputIt...
```

[↑ Back to docs](format_h_docs.md)

### `OutChar`

```

template <typename OutChar, typename InputIt, typename OutputIt>
FMT_CONSTEXPR FMT_NOINLINE auto copy_noinline(InputIt begin, InputIt end,
```

[↑ Back to docs](format_h_docs.md)

### `Output`

```
// Returns a pointer to the reserved range or a reference to it.
template <typename OutputIt,
          FMT_ENABLE_IF(is_back_insert_iterator<OutputIt...
```

[↑ Back to docs](format_h_docs.md)

### `OutputIt`

```
// Returns a pointer to the reserved range or a reference to it.
template <typename OutputIt,
          FMT_ENABLE_IF(is_back_insert_iterator<OutputIt...
```

[↑ Back to docs](format_h_docs.md)


## P

### `PARTICULAR`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `POD`

```

  /// Resizes the buffer to contain `count` elements. If T is a POD type new
  /// elements may not be initialized.
```

[↑ Back to docs](format_h_docs.md)

### `POINTING`

```
           (cp <= 0x115f ||  // Hangul Jamo init. consonants
            cp == 0x2329 ||  // LEFT-POINTING ANGLE BRACKET
            cp == 0x232a ||  ...
```

[↑ Back to docs](format_h_docs.md)

### `PROVIDED`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `PURPOSE`

```
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO ...
```

[↑ Back to docs](format_h_docs.md)

### `Perform`

```

  // Performs conversion returning a bool instead of throwing exception on
  // conversion error. This method may still throw in case of memory alloc...
```

[↑ Back to docs](format_h_docs.md)

### `Performs`

```

  // Performs conversion returning a bool instead of throwing exception on
  // conversion error. This method may still throw in case of memory alloc...
```

[↑ Back to docs](format_h_docs.md)

### `Permission`

```

  Permission is hereby granted, free of charge, to any person obtaining
  a copy of this software and associated documentation files (the
```

[↑ Back to docs](format_h_docs.md)

### `Pictographs`

```
            (cp >= 0x30000 && cp <= 0x3fffd) ||
            // Miscellaneous Symbols and Pictographs + Emoticons:
            (cp >= 0x1f300 && cp <= ...
```

[↑ Back to docs](format_h_docs.md)

### `Point`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Positive`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Precision`

```

// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White...
```

[↑ Back to docs](format_h_docs.md)

### `Print`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Printout`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Propagate`

```
      buf[num_digits - 1] = overflow;
      // Propagate the carry.
      for (int i = num_digits - 1; i > 0 && buf[i] == overflow; --i) {
```

[↑ Back to docs](format_h_docs.md)


## R

### `RIGHT`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `RTTI`

```

// Check if RTTI is disabled.
#ifdef FMT_USE_RTTI
```

[↑ Back to docs](format_h_docs.md)

### `Remove`

```
    -> basic_string_view<Char> {
  // Remove trailing NUL character if needed. Won't be present if this is used
  // with a raw character array (i.e. ...
```

[↑ Back to docs](format_h_docs.md)

### `Replace`

```
  auto size = str_size + (s != sign::none ? 1 : 0);
  // Replace '0'-padding with space for non-finite values.
  const bool is_zero_fill =
```

[↑ Back to docs](format_h_docs.md)

### `Reports`

```

// Reports a system error without throwing an exception.
// Can be used to report errors from destructors.
```

[↑ Back to docs](format_h_docs.md)

### `Resizes`

```

  /// Resizes the buffer to contain `count` elements. If T is a POD type new
  /// elements may not be initialized.
```

[↑ Back to docs](format_h_docs.md)

### `Restore`

```

// Restore _LIBCPP_REMOVE_TRANSITIVE_INCLUDES.
#ifdef FMT_REMOVE_TRANSITIVE_INCLUDES
```

[↑ Back to docs](format_h_docs.md)

### `Returns`

```

// Returns the largest possible value for type T. Same as
// std::numeric_limits<T>::max() but shorter and not affected by the max macro.
```

[↑ Back to docs](format_h_docs.md)

### `Round`

```
          int result = add_compare(numerator, numerator, denominator);
          // Round half to even.
          if (result > 0 || (result == 0 && (d...
```

[↑ Back to docs](format_h_docs.md)

### `Rounding`

```
        if (precision <= 9) {
          // Rounding inside the subsegment.
          // We round-up if:
```

[↑ Back to docs](format_h_docs.md)

### `Run`

```
  predecessor_closer = 1,
  fixup = 2,  // Run fixup to correct exp10 which can be off by one.
  fixed = 4,
```

[↑ Back to docs](format_h_docs.md)


## S

### `SHALL`

```
  MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAI...
```

[↑ Back to docs](format_h_docs.md)

### `SHIFT`

```

// Normalizes the value converted from double and multiplied by (1 << SHIFT).
template <int SHIFT = 0, typename F>
```

[↑ Back to docs](format_h_docs.md)

### `SIZE`

```
 * A dynamically growing memory buffer for trivially copyable/constructible
 * types with the first `SIZE` elements stored in the object itself. Most
...
```

[↑ Back to docs](format_h_docs.md)

### `SOFTWARE`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `SPACE`

```
#    if FMT_MSC_VERSION || defined(__NVCC__)
FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](format_h_docs.md)

### `Same`

```

// Returns the largest possible value for type T. Same as
// std::numeric_limits<T>::max() but shorter and not affected by the max macro.
```

[↑ Back to docs](format_h_docs.md)

### `Scan`

```
#  if FMT_MSC_VERSION
#    include <intrin.h>  // _BitScanReverse[64], _umul128
#  endif
```

[↑ Back to docs](format_h_docs.md)

### `See`

```
    // of for every digit. The idea comes from the talk by Alexandrescu
    // "Three Optimization Tips for C++". See speed-test for a comparison.
   ...
```

[↑ Back to docs](format_h_docs.md)

### `Set`

```
      this->set(data, capacity);
      // Set pointer to the inline array so that delete is not called
      // when deallocating.
```

[↑ Back to docs](format_h_docs.md)

### `Shift`

```
  size_t padding = spec_width > width ? spec_width - width : 0;
  // Shifts are encoded as string literals because static constexpr is not
  // suppor...
```

[↑ Back to docs](format_h_docs.md)

### `Shifts`

```
  size_t padding = spec_width > width ? spec_width - width : 0;
  // Shifts are encoded as string literals because static constexpr is not
  // suppor...
```

[↑ Back to docs](format_h_docs.md)

### `Silence`

```
template <typename Exception> inline void do_throw(const Exception& x) {
  // Silence unreachable code warnings in MSVC and NVCC because these
  // ar...
```

[↑ Back to docs](format_h_docs.md)

### `Since`

```
 *
 * Since this is a branchless decoder, four bytes will be read from the
 * buffer regardless of the actual length of the next character. This
```

[↑ Back to docs](format_h_docs.md)

### `Size`

```
// instead (#1998).
template <typename OutputIt, typename Size, typename T>
FMT_CONSTEXPR auto fill_n(OutputIt out, Size count, const T& value)
```

[↑ Back to docs](format_h_docs.md)

### `Slightly`

```
  int num_digits = static_cast<int>(end - begin);
  // Slightly faster check for specs.width == 0 && specs.precision == -1.
  if ((specs.width | (spec...
```

[↑ Back to docs](format_h_docs.md)

### `Smallest`

```

// Smallest of uint32_t, uint64_t, uint128_t that is large enough to
// represent all values of an integral type T.
```

[↑ Back to docs](format_h_docs.md)

### `Software`

```
  a copy of this software and associated documentation files (the
  "Software"), to deal in the Software without restriction, including
  without limi...
```

[↑ Back to docs](format_h_docs.md)

### `Some`

```

// Some compilers masquerade as both MSVC and GCC but otherwise support
// __builtin_clz and __builtin_clzll, so only define FMT_BUILTIN_CLZ using th...
```

[↑ Back to docs](format_h_docs.md)

### `Steele`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Str`

```
template <typename T, typename Char, size_t N,
          fmt::detail::fixed_string<Char, N> Str>
struct static_named_arg : view {
```

[↑ Back to docs](format_h_docs.md)

### `Subnormals`

```
    if (biased_e == 0)
      biased_e = 1;  // Subnormals use biased exponent 1 (min exponent).
    else if (has_implicit_bit<Float>())
```

[↑ Back to docs](format_h_docs.md)

### `Subtract`

```
  }
  // Subtract 1 to account for hidden bit.
  const auto offset = basic_fp<F>::num_significand_bits -
```

[↑ Back to docs](format_h_docs.md)

### `Supplemental`

```
            (cp >= 0x1f300 && cp <= 0x1f64f) ||
            // Supplemental Symbols and Pictographs:
            (cp >= 0x1f900 && cp <= 0x1f9ff))));
```

[↑ Back to docs](format_h_docs.md)

### `Suppress`

```
  FMT_ASSERT(x != 0, "");
  FMT_MSC_WARNING(suppress : 6102)  // Suppress a bogus static analysis warning.
  unsigned long r = 0;
```

[↑ Back to docs](format_h_docs.md)

### `Syllables`

```
            (cp >= 0x2e80 && cp <= 0xa4cf && cp != 0x303f) ||
            (cp >= 0xac00 && cp <= 0xd7a3) ||    // Hangul Syllables
            (cp >= ...
```

[↑ Back to docs](format_h_docs.md)

### `Symbols`

```
            (cp >= 0x30000 && cp <= 0x3fffd) ||
            // Miscellaneous Symbols and Pictographs + Emoticons:
            (cp >= 0x1f300 && cp <= ...
```

[↑ Back to docs](format_h_docs.md)


## T

### `T`

```

  The above copyright notice and this permission notice shall be
  included in all copies or substantial portions of the Software.
```

[↑ Back to docs](format_h_docs.md)

### `THE`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `TORT`

```
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WIT...
```

[↑ Back to docs](format_h_docs.md)

### `TYPE`

```

#if defined(FMT_USE_NONTYPE_TEMPLATE_ARGS)
// Use the provided definition.
```

[↑ Back to docs](format_h_docs.md)

### `The`

```

  The above copyright notice and this permission notice shall be
  included in all copies or substantial portions of the Software.
```

[↑ Back to docs](format_h_docs.md)

### `These`

```
  // It is equal to ceil(2^31 + 2^32/10^(k + 1)).
  // These are stored in a string literal because we cannot have static arrays
  // in constexpr fun...
```

[↑ Back to docs](format_h_docs.md)

### `This`

```
// integer formatter template instantiations to just one by only using the
// largest integer type. This results in a reduction in binary size but wil...
```

[↑ Back to docs](format_h_docs.md)

### `Three`

```
    // of for every digit. The idea comes from the talk by Alexandrescu
    // "Three Optimization Tips for C++". See speed-test for a comparison.
   ...
```

[↑ Back to docs](format_h_docs.md)

### `Tips`

```
    // of for every digit. The idea comes from the talk by Alexandrescu
    // "Three Optimization Tips for C++". See speed-test for a comparison.
   ...
```

[↑ Back to docs](format_h_docs.md)

### `Traits`

```

template <typename Char, typename Traits, typename Allocator>
struct is_contiguous<std::basic_string<Char, Traits, Allocator>>
```

[↑ Back to docs](format_h_docs.md)

### `Type`

```

// Type-specific information that Dragonbox uses.
template <typename T, typename Enable = void> struct float_info;
```

[↑ Back to docs](format_h_docs.md)


## U

### `UINTPTR_MAX`

```

#ifdef UINTPTR_MAX
using uintptr_t = ::uintptr_t;
```

[↑ Back to docs](format_h_docs.md)

### `UInt`

```

template <typename UInt>
FMT_CONSTEXPR20 inline auto countl_zero_fallback(UInt n) -> int {
```

[↑ Back to docs](format_h_docs.md)

### `UIntPtr`

```

template <typename Char, typename OutputIt, typename UIntPtr>
auto write_ptr(OutputIt out, UIntPtr value, const format_specs* specs)
```

[↑ Back to docs](format_h_docs.md)

### `USE`

```
  OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
  WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

```

[↑ Back to docs](format_h_docs.md)

### `UTF`

```

// A public domain branchless UTF-8 decoder by Christopher Wellons:
// https://github.com/skeeto/branchless-utf8
```

[↑ Back to docs](format_h_docs.md)

### `Unused`

```

  // Assume a four-byte character and load four bytes. Unused bits are
  // shifted out.
```

[↑ Back to docs](format_h_docs.md)

### `Use`

```
#if defined(FMT_USE_NONTYPE_TEMPLATE_ARGS)
// Use the provided definition.
#elif defined(__NVCOMPILER)
```

[↑ Back to docs](format_h_docs.md)

### `User`

```
  void operator()(typename basic_format_arg<buffered_context<Char>>::handle) {
    // User-defined types are handled separately because they require a...
```

[↑ Back to docs](format_h_docs.md)


## V

### `Vertical`

```
            (cp >= 0xf900 && cp <= 0xfaff) ||    // CJK Compatibility Ideographs
            (cp >= 0xfe10 && cp <= 0xfe19) ||    // Vertical Forms
  ...
```

[↑ Back to docs](format_h_docs.md)

### `Victor`

```

  Copyright (c) 2012 - present, Victor Zverovich

```

[↑ Back to docs](format_h_docs.md)

### `Visibility`

```

// Visibility when compiled as a shared library/object.
#if defined(FMT_LIB_EXPORT) || defined(FMT_SHARED)
```

[↑ Back to docs](format_h_docs.md)

### `Visitor`

```

  template <typename Visitor> auto visit(Visitor&& vis) -> decltype(vis(0)) {
    return value_.visit(vis);
```

[↑ Back to docs](format_h_docs.md)


## W

### `WARRANTIES`

```
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
  MERCHANTABILI...
```

[↑ Back to docs](format_h_docs.md)

### `WARRANTY`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `WChar`

```
// A converter from UTF-16/UTF-32 (host endian) to UTF-8.
template <typename WChar, typename Buffer = memory_buffer> class to_utf8 {
 private:
```

[↑ Back to docs](format_h_docs.md)

### `WHETHER`

```
  NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
  LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
  OF...
```

[↑ Back to docs](format_h_docs.md)

### `WITH`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `WITHOUT`

```

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
  EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](format_h_docs.md)

### `Wclass`

```
  auto to = To();
  // The cast suppresses a bogus -Wclass-memaccess on GCC.
  std::memcpy(static_cast<void*>(&to), &from, sizeof(to));
```

[↑ Back to docs](format_h_docs.md)

### `Wellons`

```

// A public domain branchless UTF-8 decoder by Christopher Wellons:
// https://github.com/skeeto/branchless-utf8
```

[↑ Back to docs](format_h_docs.md)

### `When`

```
 *
 * The function returns a pointer to the next character. When an error
 * occurs, this pointer will be a guess that depends on the particular
```

[↑ Back to docs](format_h_docs.md)

### `White`

```
// Formats a floating-point number using a variation of the Fixed-Precision
// Positive Floating-Point Printout ((FPP)^2) algorithm by Steele & White:...
```

[↑ Back to docs](format_h_docs.md)

### `Willets`

```
inline auto do_count_digits(uint64_t n) -> int {
  // This has comparable performance to the version by Kendall Willets
  // (https://github.com/fmtli...
```

[↑ Back to docs](format_h_docs.md)

### `Won`

```
    -> basic_string_view<Char> {
  // Remove trailing NUL character if needed. Won't be present if this is used
  // with a raw character array (i.e. ...
```

[↑ Back to docs](format_h_docs.md)

### `Workaround`

```
#  if defined(__GLIBCXX__) && !defined(_GLIBCXX_USE_DUAL_ABI)
// Workaround for pre gcc 5 libstdc++.
#    include <memory>  // std::allocator_traits
```

[↑ Back to docs](format_h_docs.md)

### `Write`

```

// Writes a two-digit value to out.
template <typename Char>
```

[↑ Back to docs](format_h_docs.md)

### `Writes`

```

// Writes a two-digit value to out.
template <typename Char>
```

[↑ Back to docs](format_h_docs.md)

### `Wstringop`

```

  // Suppress bogus -Wstringop-overflow.
  if (FMT_GCC_VERSION) num_chars_left &= 3;
```

[↑ Back to docs](format_h_docs.md)

### `Wunknown`

```
#if FMT_MSC_VERSION && !defined(FMT_BUILTIN_CLZLL)
// Avoid Clang with Microsoft CodeGen's -Wunknown-pragmas warning.
#  ifndef __clang__
```

[↑ Back to docs](format_h_docs.md)

### `Wweak`

```
// Suppress a misleading warning in older versions of clang.
FMT_PRAGMA_CLANG(diagnostic ignored "-Wweak-vtables")

```

[↑ Back to docs](format_h_docs.md)


## Z

### `Zverovich`

```

  Copyright (c) 2012 - present, Victor Zverovich

```

[↑ Back to docs](format_h_docs.md)


## _

### `_addcarry_u64`

```
#elif defined(_MSC_VER) && defined(_M_X64)
    auto carry = _addcarry_u64(0, lo_, n, &lo_);
    _addcarry_u64(carry, hi_, 0, &hi_);
```

[↑ Back to docs](format_h_docs.md)

### `_must_`

```
 * buffer regardless of the actual length of the next character. This
 * means the buffer _must_ have at least three bytes of zero padding
 * followin...
```

[↑ Back to docs](format_h_docs.md)

### `_umul128`

```
#  if FMT_MSC_VERSION
#    include <intrin.h>  // _BitScanReverse[64], _umul128
#  endif
```

[↑ Back to docs](format_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
