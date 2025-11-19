# Keywords Index: format-inl.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/format-inl.h`
**Total Keywords:** 500

---


## A

### `API`

```
template <>
FMT_API FMT_FUNC auto format_facet<std::locale>::do_put(
    appender out, loc_value val, const format_specs& specs) const -> bool {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Add`

```

  // Add dist / 10^kappa to the significand.
  ret_value.significand += dist;
```

[↑ Back to docs](format-inl_h_docs.md)

### `All`

```
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `Also`

```
  // Since there are only 2 possibilities, we only need to care about the
  // parity. Also, zi and r should have the same parity since the divisor
  ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Apple`

```

// A FILE wrapper for Apple's libc.
template <typename F> class apple_file : public file_base<F> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `able`

```
#if FMT_USE_EXCEPTIONS
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
  // from MSVC.
```

[↑ Back to docs](format-inl_h_docs.md)

### `abort`

```
  fprintf(stderr, "%s:%d: assertion failed: %s", file, line, message);
  abort();
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `about`

```
  // where yi == zi - epsiloni if and only if z^(f) >= epsilon^(f).
  // Since there are only 2 possibilities, we only need to care about the
  // par...
```

[↑ Back to docs](format-inl_h_docs.md)

### `abs_value`

```
  size_t error_code_size = sizeof(SEP) + sizeof(ERROR_STR) - 2;
  auto abs_value = static_cast<uint32_or_64_or_128_t<int>>(error_code);
  if (detail::...
```

[↑ Back to docs](format-inl_h_docs.md)

### `according`

```

  // When tie occurs, choose one of them according to the rule
  if (exponent >= float_info<T>::shorter_interval_tie_lower_threshold &&
```

[↑ Back to docs](format-inl_h_docs.md)

### `account`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `advance_write_buffer`

```

  void advance_write_buffer(size_t size) { this->file_->_IO_write_ptr += size; }

```

[↑ Back to docs](format-inl_h_docs.md)

### `algorithm`

```
#ifndef FMT_MODULE
#  include <algorithm>
#  include <cerrno>  // errno
```

[↑ Back to docs](format-inl_h_docs.md)

### `allocation`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `alpha`

```
    // Compute the required amount of bit-shift.
    int alpha = floor_log2_pow10(kb + offset) - floor_log2_pow10(kb) - offset;
    FMT_ASSERT(alpha >...
```

[↑ Back to docs](format-inl_h_docs.md)

### `always`

```
  } else {
    // Subnormal case; the interval is always regular.
    if (significand == 0) return {0, 0};
```

[↑ Back to docs](format-inl_h_docs.md)

### `amount`

```
  uint32_t divisor;
  int shift_amount;
} div_small_pow10_infos[] = {{10, 16}, {100, 16}};
```

[↑ Back to docs](format-inl_h_docs.md)

### `and`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `another`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `any`

```
    // In fact, when exponent == 1 and significand == 0, the interval is
    // regular. However, it can be shown that the end-results are anyway same...
```

[↑ Back to docs](format-inl_h_docs.md)

### `anyway`

```
    // In fact, when exponent == 1 and significand == 0, the interval is
    // regular. However, it can be shown that the end-results are anyway same...
```

[↑ Back to docs](format-inl_h_docs.md)

### `appender`

```
  error_code_size += detail::to_unsigned(detail::count_digits(abs_value));
  auto it = appender(out);
  if (message.size() <= inline_buffer_size - err...
```

[↑ Back to docs](format-inl_h_docs.md)

### `apple_file`

```
// A FILE wrapper for Apple's libc.
template <typename F> class apple_file : public file_base<F> {
 private:
```

[↑ Back to docs](format-inl_h_docs.md)

### `approx_y_parity`

```
  uint32_t dist = r - (deltai / 2) + (float_info<T>::small_divisor / 2);
  const bool approx_y_parity =
      ((dist ^ (float_info<T>::small_divisor /...
```

[↑ Back to docs](format-inl_h_docs.md)

### `are`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `args`

```

FMT_FUNC auto vsystem_error(int error_code, string_view fmt, format_args args)
    -> std::system_error {
```

[↑ Back to docs](format-inl_h_docs.md)

### `around`

```

// A wrapper around fwrite that throws on error.
inline void fwrite_all(const void* ptr, size_t count, FILE* stream) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `assert_fail`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `assertion`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `assuming`

```
#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
```

[↑ Back to docs](format-inl_h_docs.md)

### `auto`

```
  size_t error_code_size = sizeof(SEP) + sizeof(ERROR_STR) - 2;
  auto abs_value = static_cast<uint32_or_64_or_128_t<int>>(error_code);
  if (detail::...
```

[↑ Back to docs](format-inl_h_docs.md)

### `avoid`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)


## B

### `back`

```
// 128-bit unsigned integer.
inline auto umul192_lower128(uint64_t x, uint128_fallback y) noexcept
    -> uint128_fallback {
```

[↑ Back to docs](format-inl_h_docs.md)

### `bad_alloc`

```
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
  out.try_resize(0);
```

[↑ Back to docs](format-inl_h_docs.md)

### `base`

```

    // Compute base index.
    int cache_index = (k - float_info<double>::min_k) / compression_ratio;
```

[↑ Back to docs](format-inl_h_docs.md)

### `base_cache`

```
    // Get base cache.
    uint128_fallback base_cache = pow10_significands[cache_index];
    if (offset == 0) return base_cache;
```

[↑ Back to docs](format-inl_h_docs.md)

### `basic_fp`

```
template <typename F>
inline auto operator==(basic_fp<F> x, basic_fp<F> y) -> bool {
  return x.f == y.f && x.e == y.e;
```

[↑ Back to docs](format-inl_h_docs.md)

### `because`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `begin`

```
      -> format_parse_context::iterator {
    return ctx.begin();
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `below`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `beta`

```

  static auto compute_delta(const cache_entry_type& cache, int beta) noexcept
      -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `better`

```
  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
  de...
```

[↑ Back to docs](format-inl_h_docs.md)

### `big_divisor`

```
  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
  de...
```

[↑ Back to docs](format-inl_h_docs.md)

### `bigger`

```

  // Try bigger divisor
  ret_value.significand = zi / 10;
```

[↑ Back to docs](format-inl_h_docs.md)

### `bigint`

```

template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
```

[↑ Back to docs](format-inl_h_docs.md)

### `bigit_bits`

```
      out = fmt::format_to(out, FMT_STRING("p{}"),
                           n.exp_ * detail::bigint::bigit_bits);
    return out;
```

[↑ Back to docs](format-inl_h_docs.md)

### `bigits_`

```
    bool first = true;
    for (auto i = n.bigits_.size(); i > 0; --i) {
      auto value = n.bigits_[i - 1u];
```

[↑ Back to docs](format-inl_h_docs.md)

### `binary`

```

  // For the case of binary32, the result of integer check is not correct for
  // 29711844 * 2^-82
```

[↑ Back to docs](format-inl_h_docs.md)

### `binary32`

```

  // For the case of binary32, the result of integer check is not correct for
  // 29711844 * 2^-82
```

[↑ Back to docs](format-inl_h_docs.md)

### `bit`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `bit_cast`

```
  using cache_entry_type = typename cache_accessor<T>::cache_entry_type;
  auto br = bit_cast<carrier_uint>(x);

```

[↑ Back to docs](format-inl_h_docs.md)

### `bits`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `bogus`

```
#if FMT_USE_EXCEPTIONS
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
  // from MSVC.
```

[↑ Back to docs](format-inl_h_docs.md)

### `bool`

```
FMT_FUNC auto write_loc(appender out, loc_value value,
                        const format_specs& specs, locale_ref loc) -> bool {
  auto locale = lo...
```

[↑ Back to docs](format-inl_h_docs.md)

### `bound`

```

  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
```

[↑ Back to docs](format-inl_h_docs.md)

### `branch`

```
  // cause a problem when we need to perform integer check for the center.
  // Fortunately, with these inputs, that branch is never executed, so we a...
```

[↑ Back to docs](format-inl_h_docs.md)

### `break`

```
    auto q = rotr(n * mod_inv_25, 2);
    if (q > max_value<uint32_t>() / 100) break;
    n = q;
```

[↑ Back to docs](format-inl_h_docs.md)

### `buf`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `buffer`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `buffer_`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)


## C

### `Char`

```
struct locale {};
template <typename Char> struct numpunct {
  auto grouping() const -> std::string { return "\03"; }
```

[↑ Back to docs](format-inl_h_docs.md)

### `Check`

```

  if (exponent != 0) {  // Check if normal.
    exponent -= exponent_bias<T>() + num_significand_bits<T>();
```

[↑ Back to docs](format-inl_h_docs.md)

### `Compilers`

```

// Compilers should be able to optimize this into the ror instruction.
FMT_CONSTEXPR inline auto rotr(uint32_t n, uint32_t r) noexcept -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Compute`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `Computes`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](format-inl_h_docs.md)

### `c_str`

```
  auto u16 = utf8_to_utf16(text);
  return WriteConsoleW(reinterpret_cast<void*>(_get_osfhandle(fd)), u16.c_str(),
                       static_cast<...
```

[↑ Back to docs](format-inl_h_docs.md)

### `cache`

```

// Various subroutines using pow10 cache
template <typename T> struct cache_accessor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `cache_accessor`

```
// Various subroutines using pow10 cache
template <typename T> struct cache_accessor;

```

[↑ Back to docs](format-inl_h_docs.md)

### `cache_entry_type`

```
  using carrier_uint = float_info<float>::carrier_uint;
  using cache_entry_type = uint64_t;

```

[↑ Back to docs](format-inl_h_docs.md)

### `cache_index`

```
    // Compute base index.
    int cache_index = (k - float_info<double>::min_k) / compression_ratio;
    int kb = cache_index * compression_ratio + f...
```

[↑ Back to docs](format-inl_h_docs.md)

### `calculation`

```
template <typename T> auto to_decimal(T x) noexcept -> decimal_fp<T> {
  // Step 1: integer promotion & Schubfach multiplier calculation.

```

[↑ Back to docs](format-inl_h_docs.md)

### `calculations`

```
  // and they are the unique counterexamples. However, since 29711844 is even,
  // this does not cause any problem for the endpoints calculations; it...
```

[↑ Back to docs](format-inl_h_docs.md)

### `can`

```
  if (written < count)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `cannot`

```
  if (written < count)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `care`

```
  // where yi == zi - epsiloni if and only if z^(f) >= epsilon^(f).
  // Since there are only 2 possibilities, we only need to care about the
  // par...
```

[↑ Back to docs](format-inl_h_docs.md)

### `carrier_uint`

```
template <> struct cache_accessor<float> {
  using carrier_uint = float_info<float>::carrier_uint;
  using cache_entry_type = uint64_t;
```

[↑ Back to docs](format-inl_h_docs.md)

### `case`

```

  static auto compute_left_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `case_shorter_interval_left_endpoint_lower_threshold`

```
auto is_left_endpoint_integer_shorter_interval(int exponent) noexcept -> bool {
  const int case_shorter_interval_left_endpoint_lower_threshold = 2;
 ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `case_shorter_interval_left_endpoint_upper_threshold`

```
  const int case_shorter_interval_left_endpoint_lower_threshold = 2;
  const int case_shorter_interval_left_endpoint_upper_threshold = 3;
  return exp...
```

[↑ Back to docs](format-inl_h_docs.md)

### `cause`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `ceil`

```
  // Multiplication" by Granlund and Montgomery (1994). magic_number (m) is set
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 origi...
```

[↑ Back to docs](format-inl_h_docs.md)

### `center`

```
  // this does not cause any problem for the endpoints calculations; it can only
  // cause a problem when we need to perform integer check for the ce...
```

[↑ Back to docs](format-inl_h_docs.md)

### `cerrno`

```
#  include <algorithm>
#  include <cerrno>  // errno
#  include <climits>
```

[↑ Back to docs](format-inl_h_docs.md)

### `char`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `character`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `characters`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `check`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `check_divisibility_and_divide_by_pow10`

```
template <int N>
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
```

[↑ Back to docs](format-inl_h_docs.md)

### `checks`

```

// Various integer checks
template <typename T>
```

[↑ Back to docs](format-inl_h_docs.md)

### `choose`

```

  // When tie occurs, choose one of them according to the rule
  if (exponent >= float_info<T>::shorter_interval_tie_lower_threshold &&
```

[↑ Back to docs](format-inl_h_docs.md)

### `chosen`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `class`

```
// detection work.
template <typename F> class file_base {
 public:
```

[↑ Back to docs](format-inl_h_docs.md)

### `clear`

```
    self.set(buf.data, buf.size);
    self.clear();
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `climits`

```
#  include <cerrno>  // errno
#  include <climits>
#  include <cmath>
```

[↑ Back to docs](format-inl_h_docs.md)

### `cmath`

```
#  include <climits>
#  include <cmath>
#  include <exception>
```

[↑ Back to docs](format-inl_h_docs.md)

### `code`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `com`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)

### `common`

```
  //
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
```

[↑ Back to docs](format-inl_h_docs.md)

### `compare`

```
  } else {
    // r == deltai; compare fractional parts.
    const typename cache_accessor<T>::compute_mul_parity_result x_mul =
```

[↑ Back to docs](format-inl_h_docs.md)

### `comparison_mask`

```
  n *= magic_number;
  const uint32_t comparison_mask = (1u << info.shift_amount) - 1;
  bool result = (n & comparison_mask) < magic_number;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compiler`

```
  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
  de...
```

[↑ Back to docs](format-inl_h_docs.md)

### `compression_ratio`

```

    static const int compression_ratio = 27;

```

[↑ Back to docs](format-inl_h_docs.md)

### `computations`

```

// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute`

```

  struct compute_mul_result {
    carrier_uint result;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_delta`

```

  static auto compute_delta(const cache_entry_type& cache, int beta) noexcept
      -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_left_endpoint_for_shorter_interval_case`

```

  static auto compute_left_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_mul`

```

  struct compute_mul_result {
    carrier_uint result;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_mul_parity`

```
  };
  struct compute_mul_parity_result {
    bool parity;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_mul_parity_result`

```
  };
  struct compute_mul_parity_result {
    bool parity;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_mul_result`

```

  struct compute_mul_result {
    carrier_uint result;
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_right_endpoint_for_shorter_interval_case`

```

  static auto compute_right_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `compute_round_up_for_shorter_interval_case`

```

  static auto compute_round_up_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `computing`

```
  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
  de...
```

[↑ Back to docs](format-inl_h_docs.md)

### `conditional_t`

```
#else
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
```

[↑ Back to docs](format-inl_h_docs.md)

### `const`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `constant`

```
  //
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
```

[↑ Back to docs](format-inl_h_docs.md)

### `constexpr`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `continue`

```
        first = false;
        continue;
      }
```

[↑ Back to docs](format-inl_h_docs.md)

### `correct`

```

  // For the case of binary32, the result of integer check is not correct for
  // 29711844 * 2^-82
```

[↑ Back to docs](format-inl_h_docs.md)

### `count`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `count_digits`

```
  }
  error_code_size += detail::to_unsigned(detail::count_digits(abs_value));
  auto it = appender(out);
```

[↑ Back to docs](format-inl_h_docs.md)

### `counterexamples`

```
  // = 1.2288530660000000001731007559513386695471126586198806762695... * 10^-17,
  // and they are the unique counterexamples. However, since 29711844...
```

[↑ Back to docs](format-inl_h_docs.md)

### `ctx`

```
template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
      -> format_parse_context::iterator {
```

[↑ Back to docs](format-inl_h_docs.md)

### `current`

```
  auto xsigned = static_cast<int>(x);
  auto current = true;
  for (size_t i = 0; i < normal_size; ++i) {
```

[↑ Back to docs](format-inl_h_docs.md)


## D

### `Division`

```
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Mu...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Don`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Dragonbox`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)

### `data`

```
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message.size(), 1, stderr) > 0)
    std::fputc('\n...
```

[↑ Back to docs](format-inl_h_docs.md)

### `decimal_fp`

```
template <typename T>
FMT_INLINE decimal_fp<T> shorter_interval_case(int exponent) noexcept {
  decimal_fp<T> ret_value;
```

[↑ Back to docs](format-inl_h_docs.md)

### `decimal_point`

```
  auto thousands_sep() const -> Char { return ','; }
  auto decimal_point() const -> Char { return '.'; }
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `decimal_point_`

```
template <typename Char>
FMT_FUNC auto decimal_point_impl(locale_ref loc) -> Char {
  return use_facet<numpunct<Char>>(loc.get<locale>()).decimal_poin...
```

[↑ Back to docs](format-inl_h_docs.md)

### `decimal_point_impl`

```
template <typename Char>
FMT_FUNC auto decimal_point_impl(locale_ref loc) -> Char {
  return use_facet<numpunct<Char>>(loc.get<locale>()).decimal_poin...
```

[↑ Back to docs](format-inl_h_docs.md)

### `decltype`

```

template <typename F> auto flockfile(F* f) -> decltype(_lock_file(f)) {
  _lock_file(f);
```

[↑ Back to docs](format-inl_h_docs.md)

### `declval`

```
template <typename F>
struct has_flockfile<F, void_t<decltype(flockfile(&std::declval<F&>()))>>
    : std::true_type {};
```

[↑ Back to docs](format-inl_h_docs.md)

### `default_arg_formatter`

```
  if (fmt.size() == 2 && equal2(fmt.data(), "{}"))
    return args.get(0).visit(default_arg_formatter<char>{out});
  parse_format_string(
```

[↑ Back to docs](format-inl_h_docs.md)

### `define`

```
#ifndef FMT_FORMAT_INL_H_
#define FMT_FORMAT_INL_H_

```

[↑ Back to docs](format-inl_h_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(FMT_USE_WRITE_CONSOLE)
#  include <io.h>  // _isatty
```

[↑ Back to docs](format-inl_h_docs.md)

### `deltai`

```

  // Compute zi and deltai.
  // 10^kappa <= deltai < 10^(kappa + 1)
```

[↑ Back to docs](format-inl_h_docs.md)

### `depend`

```
    bool flush = file_.needs_flush();
    F* f = file_;    // Make funlockfile depend on the template parameter F
    funlockfile(f);  // for the syst...
```

[↑ Back to docs](format-inl_h_docs.md)

### `detail`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](format-inl_h_docs.md)

### `detected`

```
    int alpha = floor_log2_pow10(kb + offset) - floor_log2_pow10(kb) - offset;
    FMT_ASSERT(alpha > 0 && alpha < 64, "shifting error detected");

```

[↑ Back to docs](format-inl_h_docs.md)

### `detection`

```
// A FILE wrapper. F is FILE defined as a template parameter to make system API
// detection work.
template <typename F> class file_base {
```

[↑ Back to docs](format-inl_h_docs.md)

### `dist`

```

  uint32_t dist = r - (deltai / 2) + (float_info<T>::small_divisor / 2);
  const bool approx_y_parity =
```

[↑ Back to docs](format-inl_h_docs.md)

### `div_small_pow10_infos`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `div_small_pow10_infos_struct`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `divide_by_10_to_kappa_plus_1`

```
// Computes floor(n / 10^(kappa + 1)) (float)
inline auto divide_by_10_to_kappa_plus_1(uint32_t n) noexcept -> uint32_t {
  // 1374389535 = ceil(2^37/...
```

[↑ Back to docs](format-inl_h_docs.md)

### `divisible`

```
// Replaces n by floor(n / pow(10, N)) returning true if and only if n is
// divisible by pow(10, N).
// Precondition: n <= pow(10, N + 1).
```

[↑ Back to docs](format-inl_h_docs.md)

### `divisible_by_small_divisor`

```
  // Is dist divisible by 10^kappa?
  const bool divisible_by_small_divisor =
      check_divisibility_and_divide_by_pow10<float_info<T>::kappa>(dist)...
```

[↑ Back to docs](format-inl_h_docs.md)

### `division`

```
  //
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
```

[↑ Back to docs](format-inl_h_docs.md)

### `divisor`

```
FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
  int shift_amount;
```

[↑ Back to docs](format-inl_h_docs.md)

### `dllimport`

```
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
    void*, ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `do_put`

```
template <>
FMT_API FMT_FUNC auto format_facet<std::locale>::do_put(
    appender out, loc_value val, const format_specs& specs) const -> bool {
```

[↑ Back to docs](format-inl_h_docs.md)

### `do_report_error`

```

FMT_FUNC void do_report_error(format_func func, int error_code,
                              const char* message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `does`

```
  // and they are the unique counterexamples. However, since 29711844 is even,
  // this does not cause any problem for the endpoints calculations; it...
```

[↑ Back to docs](format-inl_h_docs.md)

### `double`

```
}
// Computes floor(n / 10^(kappa + 1)) (double)
inline auto divide_by_10_to_kappa_plus_1(uint64_t n) noexcept -> uint64_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `dragonbox`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)

### `dword`

```
#else
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
```

[↑ Back to docs](format-inl_h_docs.md)

### `dynamic`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)


## E

### `EOF`

```
    int result = getc_unlocked(file_);
    if (result == EOF && ferror(file_) != 0)
      FMT_THROW(system_error(errno, FMT_STRING("getc failed")));
```

[↑ Back to docs](format-inl_h_docs.md)

### `ERROR_STR`

```
  static const char SEP[] = ": ";
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ER...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Enable`

```

template <typename F = FILE, typename Enable = void>
struct has_flockfile : std::false_type {};
```

[↑ Back to docs](format-inl_h_docs.md)

### `Exclude`

```
  if (r < deltai) {
    // Exclude the right endpoint if necessary.
    if (r == 0 && (z_mul.is_integer & !include_right_endpoint)) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Extract`

```

  // Extract significand bits and exponent bits.
  const carrier_uint significand_mask =
```

[↑ Back to docs](format-inl_h_docs.md)

### `either`

```
  // Check z^(f) >= epsilon^(f).
  // We have either yi == zi - epsiloni or yi == (zi - epsiloni) - 1,
  // where yi == zi - epsiloni if and only if z...
```

[↑ Back to docs](format-inl_h_docs.md)

### `else`

```
}
#else
struct locale {};
```

[↑ Back to docs](format-inl_h_docs.md)

### `empty`

```
  auto grouping = facet.grouping();
  auto thousands_sep = grouping.empty() ? Char() : facet.thousands_sep();
  return {std::move(grouping), thousands...
```

[↑ Back to docs](format-inl_h_docs.md)

### `enable_if_t`

```
template <typename F>
class file_print_buffer<F, enable_if_t<has_flockfile<F>::value>>
    : public buffer<char> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `encoding`

```
  // We cannot use the num_put<char> facet because it may produce output in
  // a wrong encoding.
  using facet = format_facet<std::locale>;
```

[↑ Back to docs](format-inl_h_docs.md)

### `end`

```
#  include <exception>
#endif

```

[↑ Back to docs](format-inl_h_docs.md)

### `endif`

```
#  include <exception>
#endif

```

[↑ Back to docs](format-inl_h_docs.md)

### `endpoint`

```

  static auto compute_left_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `endpoints`

```
  // and they are the unique counterexamples. However, since 29711844 is even,
  // this does not cause any problem for the endpoints calculations; it...
```

[↑ Back to docs](format-inl_h_docs.md)

### `enough`

```
  // Multiplication" by Granlund and Montgomery (1994). magic_number (m) is set
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 origi...
```

[↑ Back to docs](format-inl_h_docs.md)

### `enum`

```
 private:
  enum {
    line_buffered = 0x200,  // _IO_LINE_BUF
```

[↑ Back to docs](format-inl_h_docs.md)

### `epsilon`

```

  // Check z^(f) >= epsilon^(f).
  // We have either yi == zi - epsiloni or yi == (zi - epsiloni) - 1,
```

[↑ Back to docs](format-inl_h_docs.md)

### `epsiloni`

```
  // Check z^(f) >= epsilon^(f).
  // We have either yi == zi - epsiloni or yi == (zi - epsiloni) - 1,
  // where yi == zi - epsiloni if and only if z...
```

[↑ Back to docs](format-inl_h_docs.md)

### `equal2`

```
  auto out = appender(buf);
  if (fmt.size() == 2 && equal2(fmt.data(), "{}"))
    return args.get(0).visit(default_arg_formatter<char>{out});
```

[↑ Back to docs](format-inl_h_docs.md)

### `equivalently`

```
  // If z^(f) >= epsilon^(f), we might have a tie when z^(f) == epsilon^(f),
  // or equivalently, when y is an integer.
  if (y_mul.parity != approx_...
```

[↑ Back to docs](format-inl_h_docs.md)

### `errno`

```
#  include <algorithm>
#  include <cerrno>  // errno
#  include <climits>
```

[↑ Back to docs](format-inl_h_docs.md)

### `error`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `error_code`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `error_code_size`

```
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size = sizeof(SEP) + sizeof(ERROR_STR) - 2;
  aut...
```

[↑ Back to docs](format-inl_h_docs.md)

### `even`

```
  // = 1.2288530660000000001731007559513386695471126586198806762695... * 10^-17,
  // and they are the unique counterexamples. However, since 29711844...
```

[↑ Back to docs](format-inl_h_docs.md)

### `exception`

```
#  include <cmath>
#  include <exception>
#endif
```

[↑ Back to docs](format-inl_h_docs.md)

### `executed`

```
  // cause a problem when we need to perform integer check for the center.
  // Fortunately, with these inputs, that branch is never executed, so we a...
```

[↑ Back to docs](format-inl_h_docs.md)

### `exp_`

```
    }
    if (n.exp_ > 0)
      out = fmt::format_to(out, FMT_STRING("p{}"),
```

[↑ Back to docs](format-inl_h_docs.md)

### `explicit`

```
 public:
  explicit file_print_buffer(F*) : buffer(nullptr, size_t()) {}
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `exponent`

```
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "too large exponent");
  return (e * ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `exponent_bias`

```
  if (exponent != 0) {  // Check if normal.
    exponent -= exponent_bias<T>() + num_significand_bits<T>();

```

[↑ Back to docs](format-inl_h_docs.md)

### `exponent_mask`

```
  int exponent =
      static_cast<int>((br & exponent_mask<T>()) >> num_significand_bits<T>());

```

[↑ Back to docs](format-inl_h_docs.md)

### `extern`

```
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
    void*, ...
```

[↑ Back to docs](format-inl_h_docs.md)


## F

### `FILE`

```
// A wrapper around fwrite that throws on error.
inline void fwrite_all(const void* ptr, size_t count, FILE* stream) {
  size_t written = std::fwrite(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_API`

```
template <>
FMT_API FMT_FUNC auto format_facet<std::locale>::do_put(
    appender out, loc_value val, const format_specs& specs) const -> bool {
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_ASSERT`

```
  fmt::format_to(it, FMT_STRING("{}{}"), ERROR_STR, error_code);
  FMT_ASSERT(out.size() <= inline_buffer_size, "");
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_CATCH`

```
  }
  FMT_CATCH(...) {}
  format_error_code(out, error_code, message);
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_CONSTEXPR`

```
// Compilers should be able to optimize this into the ror instruction.
FMT_CONSTEXPR inline auto rotr(uint32_t n, uint32_t r) noexcept -> uint32_t {
 ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_ENABLE_IF`

```
template <typename F,
          FMT_ENABLE_IF(sizeof(F::_p) != 0 && !FMT_USE_FALLBACK_FILE)>
auto get_file(F* f, int) -> apple_file<F> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_END_NAMESPACE`

```

FMT_END_NAMESPACE

```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_FORMAT_INL_H_`

```

#ifndef FMT_FORMAT_INL_H_
#define FMT_FORMAT_INL_H_
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_FUNC`

```

#ifndef FMT_FUNC
#  define FMT_FUNC
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_INLINE`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_INLINE_VARIABLE`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <algorithm>
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_STRING`

```
  if (message.size() <= inline_buffer_size - error_code_size)
    fmt::format_to(it, FMT_STRING("{}{}"), message, SEP);
  fmt::format_to(it, FMT_STRIN...
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_THROW`

```
  if (written < count)
    FMT_THROW(system_error(errno, FMT_STRING("cannot write to file")));
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_TRY`

```
                                  const char* message) noexcept {
  FMT_TRY {
    auto ec = std::error_code(error_code, std::generic_category());
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_USE_EXCEPTIONS`

```
FMT_FUNC void report_error(const char* message) {
#if FMT_USE_EXCEPTIONS
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_USE_FALLBACK_FILE`

```

#ifndef FMT_USE_FALLBACK_FILE
#  define FMT_USE_FALLBACK_FILE 0
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_USE_FULL_CACHE_DRAGONBOX`

```
    static constexpr const uint128_fallback pow10_significands[] = {
#if FMT_USE_FULL_CACHE_DRAGONBOX
      {0xff77b1fcbebcdc4f, 0x25e8e89c13bb0f7b},
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_USE_LOCALE`

```

#if FMT_USE_LOCALE
#  include <locale>
```

[↑ Back to docs](format-inl_h_docs.md)

### `FMT_USE_WRITE_CONSOLE`

```

#if defined(_WIN32) && !defined(FMT_USE_WRITE_CONSOLE)
#  include <io.h>  // _isatty
```

[↑ Back to docs](format-inl_h_docs.md)

### `Facet`

```
};
template <typename Facet> Facet use_facet(locale) { return {}; }
#endif  // FMT_USE_LOCALE
```

[↑ Back to docs](format-inl_h_docs.md)

### `Find`

```

  // Step 3: Find the significand with the smaller divisor.

```

[↑ Back to docs](format-inl_h_docs.md)

### `For`

```
// Formatting library for C++ - implementation
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `Force`

```
    if (this->file_->_IO_write_ptr < this->file_->_IO_write_end) return;
    // Force buffer initialization by placing and removing a char in a buffer...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - implementation
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `Fortunately`

```
  // cause a problem when we need to perform integer check for the center.
  // Fortunately, with these inputs, that branch is never executed, so we a...
```

[↑ Back to docs](format-inl_h_docs.md)

### `facet`

```
using std::numpunct;
using std::use_facet;

```

[↑ Back to docs](format-inl_h_docs.md)

### `fact`

```
    // Shorter interval case; proceed like Schubfach.
    // In fact, when exponent == 1 and significand == 0, the interval is
    // regular. However...
```

[↑ Back to docs](format-inl_h_docs.md)

### `failed`

```
  // writing to stderr fails.
  fprintf(stderr, "%s:%d: assertion failed: %s", file, line, message);
  abort();
```

[↑ Back to docs](format-inl_h_docs.md)

### `fails`

```
  // Use unchecked std::fprintf to avoid triggering another assertion when
  // writing to stderr fails.
  fprintf(stderr, "%s:%d: assertion failed: %...
```

[↑ Back to docs](format-inl_h_docs.md)

### `fallback`

```
// 128-bit unsigned integer.
inline auto umul192_lower128(uint64_t x, uint128_fallback y) noexcept
    -> uint128_fallback {
```

[↑ Back to docs](format-inl_h_docs.md)

### `fallback_file`

```
// A fallback FILE wrapper.
template <typename F> class fallback_file : public file_base<F> {
 private:
```

[↑ Back to docs](format-inl_h_docs.md)

### `false`

```
        out = fmt::format_to(out, FMT_STRING("{:x}"), value);
        first = false;
        continue;
```

[↑ Back to docs](format-inl_h_docs.md)

### `false_type`

```
template <typename F = FILE, typename Enable = void>
struct has_flockfile : std::false_type {};

```

[↑ Back to docs](format-inl_h_docs.md)

### `fast`

```

// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
```

[↑ Back to docs](format-inl_h_docs.md)

### `ferror`

```
    int result = getc_unlocked(file_);
    if (result == EOF && ferror(file_) != 0)
      FMT_THROW(system_error(errno, FMT_STRING("getc failed")));
```

[↑ Back to docs](format-inl_h_docs.md)

### `fflush`

```

  void flush() { fflush(this->file_); }
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `fflush_unlocked`

```

  void flush() { fflush_unlocked(this->file_); }
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `file`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `file_`

```
// detection work.
template <typename F> class file_base {
 public:
```

[↑ Back to docs](format-inl_h_docs.md)

### `file_base`

```
// detection work.
template <typename F> class file_base {
 public:
```

[↑ Back to docs](format-inl_h_docs.md)

### `file_print_buffer`

```
template <typename F = FILE, typename Enable = void>
class file_print_buffer : public buffer<char> {
 public:
```

[↑ Back to docs](format-inl_h_docs.md)

### `file_ref`

```

using file_ref = decltype(get_file(static_cast<FILE*>(nullptr), 0));

```

[↑ Back to docs](format-inl_h_docs.md)

### `fine`

```
#ifndef FMT_FORMAT_INL_H_
#define FMT_FORMAT_INL_H_

```

[↑ Back to docs](format-inl_h_docs.md)

### `first`

```
    auto out = ctx.out();
    bool first = true;
    for (auto i = n.bigits_.size(); i > 0; --i) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `fits`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)

### `float`

```

// Computes floor(n / 10^(kappa + 1)) (float)
inline auto divide_by_10_to_kappa_plus_1(uint32_t n) noexcept -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `float_info`

```
template <> struct cache_accessor<float> {
  using carrier_uint = float_info<float>::carrier_uint;
  using cache_entry_type = uint64_t;
```

[↑ Back to docs](format-inl_h_docs.md)

### `flockfile`

```

template <typename F> auto flockfile(F* f) -> decltype(_lock_file(f)) {
  _lock_file(f);
```

[↑ Back to docs](format-inl_h_docs.md)

### `floor`

```
// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "to...
```

[↑ Back to docs](format-inl_h_docs.md)

### `floor_log10_pow2`

```
// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "to...
```

[↑ Back to docs](format-inl_h_docs.md)

### `floor_log10_pow2_minus_log10_4_over_3`

```
// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "to...
```

[↑ Back to docs](format-inl_h_docs.md)

### `floor_log2_pow10`

```
    // Compute the required amount of bit-shift.
    int alpha = floor_log2_pow10(kb + offset) - floor_log2_pow10(kb) - offset;
    FMT_ASSERT(alpha >...
```

[↑ Back to docs](format-inl_h_docs.md)

### `flush`

```

  void flush() { fflush(this->file_); }
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `fmt`

```
  if (message.size() <= inline_buffer_size - error_code_size)
    fmt::format_to(it, FMT_STRING("{}{}"), message, SEP);
  fmt::format_to(it, FMT_STRIN...
```

[↑ Back to docs](format-inl_h_docs.md)

### `for`

```
// Formatting library for C++ - implementation
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `for_each_codepoint`

```
FMT_FUNC detail::utf8_to_utf16::utf8_to_utf16(string_view s) {
  for_each_codepoint(s, [this](uint32_t cp, string_view) {
    if (cp == invalid_code_p...
```

[↑ Back to docs](format-inl_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](format-inl_h_docs.md)

### `format_args`

```

FMT_FUNC auto vsystem_error(int error_code, string_view fmt, format_args args)
    -> std::system_error {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_context`

```

  auto format(const detail::bigint& n, format_context& ctx) const
      -> format_context::iterator {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_error`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_error_code`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_facet`

```
  // a wrong encoding.
  using facet = format_facet<std::locale>;
  if (std::has_facet<facet>(locale))
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_func`

```

FMT_FUNC void do_report_error(format_func func, int error_code,
                              const char* message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_handler`

```
  parse_format_string(
      fmt, format_handler<char>{parse_context<char>(fmt), {out, args, loc}});
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_parse_context`

```
template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
      -> format_parse_context::iterator {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_specs`

```
FMT_FUNC auto write_loc(appender out, loc_value value,
                        const format_specs& specs, locale_ref loc) -> bool {
  auto locale = lo...
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_system_error`

```

FMT_FUNC void format_system_error(detail::buffer<char>& out, int error_code,
                                  const char* message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `format_to`

```
  if (message.size() <= inline_buffer_size - error_code_size)
    fmt::format_to(it, FMT_STRING("{}{}"), message, SEP);
  fmt::format_to(it, FMT_STRIN...
```

[↑ Back to docs](format-inl_h_docs.md)

### `formatter`

```

template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
```

[↑ Back to docs](format-inl_h_docs.md)

### `fprintf`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `fputc`

```
  if (std::fwrite(full_message.data(), full_message.size(), 1, stderr) > 0)
    std::fputc('\n', stderr);
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `fputs`

```
#else
  fputs(message, stderr);
  abort();
```

[↑ Back to docs](format-inl_h_docs.md)

### `fractional`

```
  } else {
    // r == deltai; compare fractional parts.
    const typename cache_accessor<T>::compute_mul_parity_result x_mul =
```

[↑ Back to docs](format-inl_h_docs.md)

### `from`

```
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
  // from MSVC.
  FMT_THROW(format_error(message));
```

[↑ Back to docs](format-inl_h_docs.md)

### `full_message`

```
                              const char* message) noexcept {
  memory_buffer full_message;
  func(full_message, error_code, message);
```

[↑ Back to docs](format-inl_h_docs.md)

### `func`

```

FMT_FUNC void do_report_error(format_func func, int error_code,
                              const char* message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `function`

```
    auto n32 = static_cast<uint32_t>(nm.high() >> (90 - 64));
    // ... and use the 32 bit variant of the function
    int s = remove_trailing_zeros(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `funlockfile`

```
}
template <typename F> auto funlockfile(F* f) -> decltype(_unlock_file(f)) {
  _unlock_file(f);
```

[↑ Back to docs](format-inl_h_docs.md)

### `fwrite`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `fwrite_all`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)


## G

### `Get`

```

    // Get base cache.
    uint128_fallback base_cache = pow10_significands[cache_index];
```

[↑ Back to docs](format-inl_h_docs.md)

### `Granlund`

```
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Multiplication" by Granlund and Montgomery (1994). magic_number (m) is set
  ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `generated`

```

// This code is generated by support/printable.py.
FMT_FUNC auto is_printable(uint32_t cp) -> bool {
```

[↑ Back to docs](format-inl_h_docs.md)

### `generic_category`

```
    -> std::system_error {
  auto ec = std::error_code(error_code, std::generic_category());
  return std::system_error(ec, vformat(fmt, args));
```

[↑ Back to docs](format-inl_h_docs.md)

### `get`

```

template <typename Locale> auto locale_ref::get() const -> Locale {
  static_assert(std::is_same<Locale, locale>::value, "");
```

[↑ Back to docs](format-inl_h_docs.md)

### `get_cached_power`

```

  static auto get_cached_power(int k) noexcept -> uint64_t {
    FMT_ASSERT(k >= float_info<float>::min_k && k <= float_info<float>::max_k,
```

[↑ Back to docs](format-inl_h_docs.md)

### `get_file`

```
          FMT_ENABLE_IF(sizeof(F::_p) != 0 && !FMT_USE_FALLBACK_FILE)>
auto get_file(F* f, int) -> apple_file<F> {
  return f;
```

[↑ Back to docs](format-inl_h_docs.md)

### `get_read_buffer`

```
  // Returns the file's read buffer.
  auto get_read_buffer() const -> span<const char> {
    auto ptr = this->file_->_IO_read_ptr;
```

[↑ Back to docs](format-inl_h_docs.md)

### `get_write_buffer`

```
  // Returns the file's write buffer.
  auto get_write_buffer() const -> span<char> {
    auto ptr = this->file_->_IO_write_ptr;
```

[↑ Back to docs](format-inl_h_docs.md)

### `getc`

```

#ifndef getc_unlocked
template <typename F> auto getc_unlocked(F* f) -> decltype(_fgetc_nolock(f)) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `getc_unlocked`

```

#ifndef getc_unlocked
template <typename F> auto getc_unlocked(F* f) -> decltype(_fgetc_nolock(f)) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `github`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)

### `glibc`

```

// A FILE wrapper for glibc.
template <typename F> class glibc_file : public file_base<F> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `glibc_file`

```
// A FILE wrapper for glibc.
template <typename F> class glibc_file : public file_base<F> {
 private:
```

[↑ Back to docs](format-inl_h_docs.md)

### `goto`

```
      r = float_info<T>::big_divisor;
      goto small_divisor_case_label;
    }
```

[↑ Back to docs](format-inl_h_docs.md)

### `grouping`

```
template <typename Char> struct numpunct {
  auto grouping() const -> std::string { return "\03"; }
  auto thousands_sep() const -> Char { return ',';...
```

[↑ Back to docs](format-inl_h_docs.md)

### `grouping_`

```
  auto& np = detail::use_facet<detail::numpunct<char>>(loc);
  grouping_ = np.grouping();
  if (!grouping_.empty()) separator_ = std::string(1, np.tho...
```

[↑ Back to docs](format-inl_h_docs.md)

### `grow`

```

  static void grow(buffer<char>& base, size_t) {
    auto& self = static_cast<file_print_buffer&>(base);
```

[↑ Back to docs](format-inl_h_docs.md)


## H

### `However`

```
    // In fact, when exponent == 1 and significand == 0, the interval is
    // regular. However, it can be shown that the end-results are anyway same...
```

[↑ Back to docs](format-inl_h_docs.md)

### `has_facet`

```
  using facet = format_facet<std::locale>;
  if (std::has_facet<facet>(locale))
    return use_facet<facet>(locale).put(out, value, specs);
```

[↑ Back to docs](format-inl_h_docs.md)

### `has_flockfile`

```
template <typename F = FILE, typename Enable = void>
struct has_flockfile : std::false_type {};

```

[↑ Back to docs](format-inl_h_docs.md)

### `has_next_`

```
  char next_;  // The next unconsumed character in the buffer.
  bool has_next_ = false;

```

[↑ Back to docs](format-inl_h_docs.md)

### `have`

```
  // Check z^(f) >= epsilon^(f).
  // We have either yi == zi - epsiloni or yi == (zi - epsiloni) - 1,
  // where yi == zi - epsiloni if and only if z...
```

[↑ Back to docs](format-inl_h_docs.md)

### `here`

```
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(nm / 2^k) where d=10 or d=100,
  //   2. nm mod 2^k < m if and only if n is ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `high`

```
    -> uint128_fallback {
  uint64_t high = x * y.high();
  uint128_fallback high_low = umul128(x, y.low());
```

[↑ Back to docs](format-inl_h_docs.md)

### `high_low`

```
  uint64_t high = x * y.high();
  uint128_fallback high_low = umul128(x, y.low());
  return {high + high_low.high(), high_low.low()};
```

[↑ Back to docs](format-inl_h_docs.md)

### `high_to_middle`

```

    uint64_t high_to_middle = recovered_cache.high() << (64 - alpha);
    uint64_t middle_to_low = recovered_cache.low() << (64 - alpha);
```

[↑ Back to docs](format-inl_h_docs.md)

### `https`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)


## I

### `Implementation`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Integers`

```
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Mu...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Invariant`

```
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Mu...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Item`

```
  //
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
```

[↑ Back to docs](format-inl_h_docs.md)

### `idea`

```
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 originates from Schubfach.
  constexpr auto info = div_small_pow10_infos[N - 1];
```

[↑ Back to docs](format-inl_h_docs.md)

### `ifdef`

```

#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
```

[↑ Back to docs](format-inl_h_docs.md)

### `ifndef`

```

#ifndef FMT_FORMAT_INL_H_
#define FMT_FORMAT_INL_H_
```

[↑ Back to docs](format-inl_h_docs.md)

### `implementation`

```
// Formatting library for C++ - implementation
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <algorithm>
#  include <cerrno>  // errno
```

[↑ Back to docs](format-inl_h_docs.md)

### `include_left_endpoint`

```

  const bool include_left_endpoint = (significand % 2 == 0);
  const bool include_right_endpoint = include_left_endpoint;
```

[↑ Back to docs](format-inl_h_docs.md)

### `include_right_endpoint`

```
  const bool include_left_endpoint = (significand % 2 == 0);
  const bool include_right_endpoint = include_left_endpoint;

```

[↑ Back to docs](format-inl_h_docs.md)

### `increase`

```

  // If the left endpoint is not an integer, increase it
  if (!is_left_endpoint_integer_shorter_interval<T>(exponent)) ++xi;
```

[↑ Back to docs](format-inl_h_docs.md)

### `index`

```

    // Compute base index.
    int cache_index = (k - float_info<double>::min_k) / compression_ratio;
```

[↑ Back to docs](format-inl_h_docs.md)

### `info`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](format-inl_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](format-inl_h_docs.md)

### `init_buffer`

```

  void init_buffer() {
    if (this->file_->_IO_write_ptr < this->file_->_IO_write_end) return;
```

[↑ Back to docs](format-inl_h_docs.md)

### `initialization`

```
    if (this->file_->_IO_write_ptr < this->file_->_IO_write_end) return;
    // Force buffer initialization by placing and removing a char in a buffer...
```

[↑ Back to docs](format-inl_h_docs.md)

### `inline`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `inline_buffer_size`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `inputs`

```
  // cause a problem when we need to perform integer check for the center.
  // Fortunately, with these inputs, that branch is never executed, so we a...
```

[↑ Back to docs](format-inl_h_docs.md)

### `instead`

```
#if FMT_USE_EXCEPTIONS
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
  // from MSVC.
```

[↑ Back to docs](format-inl_h_docs.md)

### `instruction`

```

// Compilers should be able to optimize this into the ror instruction.
FMT_CONSTEXPR inline auto rotr(uint32_t n, uint32_t r) noexcept -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `int`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `integer`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `interval`

```

  static auto compute_left_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `into`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)

### `invalid`

```
  for_each_codepoint(s, [this](uint32_t cp, string_view) {
    if (cp == invalid_code_point) FMT_THROW(std::runtime_error("invalid utf8"));
    if (cp...
```

[↑ Back to docs](format-inl_h_docs.md)

### `invalid_code_point`

```
  for_each_codepoint(s, [this](uint32_t cp, string_view) {
    if (cp == invalid_code_point) FMT_THROW(std::runtime_error("invalid utf8"));
    if (cp...
```

[↑ Back to docs](format-inl_h_docs.md)

### `inverse`

```
  FMT_ASSERT(n != 0, "");
  // Modular inverse of 5 (mod 2^32): (mod_inv_5 * 5) mod 2^32 = 1.
  constexpr uint32_t mod_inv_5 = 0xcccccccd;
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_buffered`

```

  auto is_buffered() const -> bool {
    return (this->file_->_flags & unbuffered) == 0;
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_integer`

```
    carrier_uint result;
    bool is_integer;
  };
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_left_endpoint_integer_shorter_interval`

```
template <typename T>
auto is_left_endpoint_integer_shorter_interval(int exponent) noexcept -> bool {
  const int case_shorter_interval_left_endpoint_...
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_negative`

```
  auto abs_value = static_cast<uint32_or_64_or_128_t<int>>(error_code);
  if (detail::is_negative(error_code)) {
    abs_value = 0 - abs_value;
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_printable`

```

inline auto is_printable(uint16_t x, const singleton* singletons,
                         size_t singletons_size,
```

[↑ Back to docs](format-inl_h_docs.md)

### `is_same`

```
locale_ref::locale_ref(const Locale& loc) : locale_(&loc) {
  static_assert(std::is_same<Locale, locale>::value, "");
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `item`

```
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 originates from Schubfach.
  constexpr auto info = div_small_pow10_infos[N - 1];
```

[↑ Back to docs](format-inl_h_docs.md)

### `iterator`

```
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
      -> format_parse_context::iterator {
    return ctx.begin();
```

[↑ Back to docs](format-inl_h_docs.md)

### `itself`

```

  // If n is not divisible by 10^8, work with n itself.
  constexpr uint64_t mod_inv_5 = 0xcccccccccccccccd;
```

[↑ Back to docs](format-inl_h_docs.md)


## J

### `jeon`

```

// Implementation of Dragonbox algorithm: https://github.com/jk-jeon/dragonbox.
namespace dragonbox {
```

[↑ Back to docs](format-inl_h_docs.md)


## K

### `kappa`

```

// Computes floor(n / 10^(kappa + 1)) (float)
inline auto divide_by_10_to_kappa_plus_1(uint32_t n) noexcept -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `keep`

```
FMT_FUNC auto vformat(string_view fmt, format_args args) -> std::string {
  // Don't optimize the "{}" case to keep the binary size small and because ...
```

[↑ Back to docs](format-inl_h_docs.md)


## L

### `Locale`

```

template <typename Locale>
locale_ref::locale_ref(const Locale& loc) : locale_(&loc) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `large`

```
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "too large exponent");
  return (e * ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `larger`

```

  // Step 2: Try larger divisor; remove trailing zeros if necessary.

```

[↑ Back to docs](format-inl_h_docs.md)

### `latter`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `left`

```

  static auto compute_left_endpoint_for_shorter_interval_case(
      const cache_entry_type& cache, int beta) noexcept -> carrier_uint {
```

[↑ Back to docs](format-inl_h_docs.md)

### `legacy`

```
#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
```

[↑ Back to docs](format-inl_h_docs.md)

### `len`

```
  // If z^(f) >= epsilon^(f), we might have a tie when z^(f) == epsilon^(f),
  // or equivalently, when y is an integer.
  if (y_mul.parity != approx_...
```

[↑ Back to docs](format-inl_h_docs.md)

### `libc`

```

// A FILE wrapper for glibc.
template <typename F> class glibc_file : public file_base<F> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `library`

```
// Formatting library for C++ - implementation
//
```

[↑ Back to docs](format-inl_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](format-inl_h_docs.md)

### `like`

```

    // Shorter interval case; proceed like Schubfach.
    // In fact, when exponent == 1 and significand == 0, the interval is
```

[↑ Back to docs](format-inl_h_docs.md)

### `line`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `line_buffered`

```
  enum {
    line_buffered = 0x200,  // _IO_LINE_BUF
    unbuffered = 2          // _IO_UNBUFFERED
```

[↑ Back to docs](format-inl_h_docs.md)

### `loc`

```
#if FMT_USE_LOCALE
#  include <locale>
#endif
```

[↑ Back to docs](format-inl_h_docs.md)

### `loc_value`

```
#if FMT_USE_LOCALE
FMT_FUNC auto write_loc(appender out, loc_value value,
                        const format_specs& specs, locale_ref loc) -> bool {
```

[↑ Back to docs](format-inl_h_docs.md)

### `loc_writer`

```
  return val.visit(
      detail::loc_writer<>{out, specs, separator_, grouping_, decimal_point_});
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `locale`

```
#if FMT_USE_LOCALE
#  include <locale>
#endif
```

[↑ Back to docs](format-inl_h_docs.md)

### `locale_`

```
template <typename Locale>
locale_ref::locale_ref(const Locale& loc) : locale_(&loc) {
  static_assert(std::is_same<Locale, locale>::value, "");
```

[↑ Back to docs](format-inl_h_docs.md)

### `locale_ref`

```
template <typename Locale>
locale_ref::locale_ref(const Locale& loc) : locale_(&loc) {
  static_assert(std::is_same<Locale, locale>::value, "");
```

[↑ Back to docs](format-inl_h_docs.md)

### `log`

```

// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
```

[↑ Back to docs](format-inl_h_docs.md)

### `long`

```
#else
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
```

[↑ Back to docs](format-inl_h_docs.md)

### `low`

```

// Computes lower 128 bits of multiplication of a 64-bit unsigned integer and a
// 128-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `lower`

```

// Computes lower 128 bits of multiplication of a 64-bit unsigned integer and a
// 128-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `lower_count`

```
  unsigned char upper;
  unsigned char lower_count;
};
```

[↑ Back to docs](format-inl_h_docs.md)

### `lower_end`

```
    auto s = singletons[i];
    auto lower_end = lower_start + s.lower_count;
    if (upper < s.upper) break;
```

[↑ Back to docs](format-inl_h_docs.md)

### `lower_start`

```
  auto upper = x >> 8;
  auto lower_start = 0;
  for (size_t i = 0; i < singletons_size; ++i) {
```

[↑ Back to docs](format-inl_h_docs.md)


## M

### `MSVC`

```
  // Use FMT_THROW instead of throw to avoid bogus unreachable code warnings
  // from MSVC.
  FMT_THROW(format_error(message));
```

[↑ Back to docs](format-inl_h_docs.md)

### `Make`

```
    bool flush = file_.needs_flush();
    F* f = file_;    // Make funlockfile depend on the template parameter F
    funlockfile(f);  // for the syst...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Modular`

```
  FMT_ASSERT(n != 0, "");
  // Modular inverse of 5 (mod 2^32): (mod_inv_5 * 5) mod 2^32 = 1.
  constexpr uint32_t mod_inv_5 = 0xcccccccd;
```

[↑ Back to docs](format-inl_h_docs.md)

### `Montgomery`

```
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Multiplication" by Granlund and Montgomery (1994). magic_number (m) is set
  ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Multiplication`

```
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Multiplication" by Granlund and Montgomery (1994). magic_number (m) is set
  ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `magic`

```
  //   2. nm mod 2^k < m if and only if n is divisible by d,
  // where m is magic_number, k is shift_amount
  // and d is divisor.
```

[↑ Back to docs](format-inl_h_docs.md)

### `magic_number`

```
  //   2. nm mod 2^k < m if and only if n is divisible by d,
  // where m is magic_number, k is shift_amount
  // and d is divisor.
```

[↑ Back to docs](format-inl_h_docs.md)

### `main`

```

// The main algorithm for shorter interval case
template <typename T>
```

[↑ Back to docs](format-inl_h_docs.md)

### `make`

```

// A FILE wrapper. F is FILE defined as a template parameter to make system API
// detection work.
```

[↑ Back to docs](format-inl_h_docs.md)

### `making`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)

### `max_k`

```
  static auto get_cached_power(int k) noexcept -> uint64_t {
    FMT_ASSERT(k >= float_info<float>::min_k && k <= float_info<float>::max_k,
          ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `max_value`

```
    auto q = rotr(n * mod_inv_25, 2);
    if (q > max_value<uint32_t>() / 100) break;
    n = q;
```

[↑ Back to docs](format-inl_h_docs.md)

### `may`

```
  func(full_message, error_code, message);
  // Don't use fwrite_all because the latter may throw.
  if (std::fwrite(full_message.data(), full_message...
```

[↑ Back to docs](format-inl_h_docs.md)

### `memchr`

```
    char* end = this->file_->_IO_write_end;
    return memchr(end, '\n', to_unsigned(this->file_->_IO_write_ptr - end));
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `memory`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `memory_buffer`

```
                              const char* message) noexcept {
  memory_buffer full_message;
  func(full_message, error_code, message);
```

[↑ Back to docs](format-inl_h_docs.md)

### `message`

```

FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion wh...
```

[↑ Back to docs](format-inl_h_docs.md)

### `middle_low`

```
    uint128_fallback recovered_cache = umul128(base_cache.high(), pow5);
    uint128_fallback middle_low = umul128(base_cache.low(), pow5);

```

[↑ Back to docs](format-inl_h_docs.md)

### `middle_to_low`

```
    uint64_t high_to_middle = recovered_cache.high() << (64 - alpha);
    uint64_t middle_to_low = recovered_cache.low() << (64 - alpha);

```

[↑ Back to docs](format-inl_h_docs.md)

### `might`

```

  // Using an upper bound on zi, we might be able to optimize the division
  // better than the compiler; we are computing zi / big_divisor here.
```

[↑ Back to docs](format-inl_h_docs.md)

### `min_exponent`

```
    exponent =
        std::numeric_limits<T>::min_exponent - num_significand_bits<T>() - 1;
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `min_k`

```
  static auto get_cached_power(int k) noexcept -> uint64_t {
    FMT_ASSERT(k >= float_info<float>::min_k && k <= float_info<float>::max_k,
          ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `minus_k`

```
  // Compute k and beta
  const int minus_k = floor_log10_pow2_minus_log10_4_over_3(exponent);
  const int beta = exponent + floor_log2_pow10(-minus_k...
```

[↑ Back to docs](format-inl_h_docs.md)

### `mod`

```
  //   1. floor(n/d) = floor(nm / 2^k) where d=10 or d=100,
  //   2. nm mod 2^k < m if and only if n is divisible by d,
  // where m is magic_number,...
```

[↑ Back to docs](format-inl_h_docs.md)

### `mod_inv_25`

```
  constexpr uint32_t mod_inv_5 = 0xcccccccd;
  constexpr uint32_t mod_inv_25 = 0xc28f5c29;  // = mod_inv_5 * mod_inv_5

```

[↑ Back to docs](format-inl_h_docs.md)

### `mod_inv_5`

```
  FMT_ASSERT(n != 0, "");
  // Modular inverse of 5 (mod 2^32): (mod_inv_5 * 5) mod 2^32 = 1.
  constexpr uint32_t mod_inv_5 = 0xcccccccd;
```

[↑ Back to docs](format-inl_h_docs.md)

### `move`

```
  auto thousands_sep = grouping.empty() ? Char() : facet.thousands_sep();
  return {std::move(grouping), thousands_sep};
}
```

[↑ Back to docs](format-inl_h_docs.md)

### `multiplication`

```
namespace dragonbox {
// Computes upper 64 bits of multiplication of a 32-bit unsigned integer and a
// 64-bit unsigned integer.
```

[↑ Back to docs](format-inl_h_docs.md)

### `multiplier`

```
template <typename T> auto to_decimal(T x) noexcept -> decimal_fp<T> {
  // Step 1: integer promotion & Schubfach multiplier calculation.

```

[↑ Back to docs](format-inl_h_docs.md)


## N

### `n32`

```
    // If yes, work with the quotient...
    auto n32 = static_cast<uint32_t>(nm.high() >> (90 - 64));
    // ... and use the 32 bit variant of the fu...
```

[↑ Back to docs](format-inl_h_docs.md)

### `namespace`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](format-inl_h_docs.md)

### `necessary`

```

  // If succeed, remove trailing zeros if necessary and return
  if (ret_value.significand * 10 >= xi) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `need`

```
  // this does not cause any problem for the endpoints calculations; it can only
  // cause a problem when we need to perform integer check for the ce...
```

[↑ Back to docs](format-inl_h_docs.md)

### `needs_flush`

```

  bool needs_flush() const {
    if ((this->file_->_flags & line_buffered) == 0) return false;
```

[↑ Back to docs](format-inl_h_docs.md)

### `never`

```
  // cause a problem when we need to perform integer check for the center.
  // Fortunately, with these inputs, that branch is never executed, so we a...
```

[↑ Back to docs](format-inl_h_docs.md)

### `newline`

```
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
                              bool newline) {
  auto buffer = memory_bu...
```

[↑ Back to docs](format-inl_h_docs.md)

### `next`

```
 private:
  char next_;  // The next unconsumed character in the buffer.
  bool has_next_ = false;
```

[↑ Back to docs](format-inl_h_docs.md)

### `next_`

```
 private:
  char next_;  // The next unconsumed character in the buffer.
  bool has_next_ = false;
```

[↑ Back to docs](format-inl_h_docs.md)

### `noexcept`

```
FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
  // Report...
```

[↑ Back to docs](format-inl_h_docs.md)

### `non`

```
#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
```

[↑ Back to docs](format-inl_h_docs.md)

### `normal`

```

  if (exponent != 0) {  // Check if normal.
    exponent -= exponent_bias<T>() + num_significand_bits<T>();
```

[↑ Back to docs](format-inl_h_docs.md)

### `normal0`

```
  };
  static constexpr unsigned char normal0[] = {
      0x00, 0x20, 0x5f, 0x22, 0x82, 0xdf, 0x04, 0x82, 0x44, 0x08, 0x1b, 0x04,
```

[↑ Back to docs](format-inl_h_docs.md)

### `normal1`

```
  };
  static constexpr unsigned char normal1[] = {
      0x5e, 0x22, 0x7b, 0x05, 0x03, 0x04, 0x2d, 0x03, 0x66, 0x03, 0x01, 0x2f,
```

[↑ Back to docs](format-inl_h_docs.md)

### `normal_size`

```
                         const unsigned char* singleton_lowers,
                         const unsigned char* normal, size_t normal_size)
    -> bool ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `not`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `null`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `nullptr`

```

  auto get_write_buffer() const -> span<char> { return {nullptr, 0}; }

```

[↑ Back to docs](format-inl_h_docs.md)

### `num_put`

```
  auto locale = loc.get<std::locale>();
  // We cannot use the num_put<char> facet because it may produce output in
  // a wrong encoding.
```

[↑ Back to docs](format-inl_h_docs.md)

### `num_significand_bits`

```
    return static_cast<carrier_uint>(
        (cache - (cache >> (num_significand_bits<float>() + 2))) >>
        (64 - num_significand_bits<float>() ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `number`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `numbers`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `numeric_limits`

```
    exponent =
        std::numeric_limits<T>::min_exponent - num_significand_bits<T>() - 1;
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `numpunct`

```
using std::locale;
using std::numpunct;
using std::use_facet;
```

[↑ Back to docs](format-inl_h_docs.md)


## O

### `Otherwise`

```

  // Otherwise, compute the round-up of y
  ret_value.significand =
```

[↑ Back to docs](format-inl_h_docs.md)

### `occurs`

```

  // When tie occurs, choose one of them according to the rule
  if (exponent >= float_info<T>::shorter_interval_tie_lower_threshold &&
```

[↑ Back to docs](format-inl_h_docs.md)

### `offset`

```
    int kb = cache_index * compression_ratio + float_info<double>::min_k;
    int offset = k - kb;

```

[↑ Back to docs](format-inl_h_docs.md)

### `one`

```
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "too large exponent");
  return (e * ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `only`

```

// Replaces n by floor(n / pow(10, N)) returning true if and only if n is
// divisible by pow(10, N).
```

[↑ Back to docs](format-inl_h_docs.md)

### `operator`

```
template <typename F>
inline auto operator==(basic_fp<F> x, basic_fp<F> y) -> bool {
  return x.f == y.f && x.e == y.e;
```

[↑ Back to docs](format-inl_h_docs.md)

### `optimize`

```

// Compilers should be able to optimize this into the ror instruction.
FMT_CONSTEXPR inline auto rotr(uint32_t n, uint32_t r) noexcept -> uint32_t {
```

[↑ Back to docs](format-inl_h_docs.md)

### `optimized`

```
  // Don't optimize the "{}" case to keep the binary size small and because it
  // can be better optimized in fmt::format anyway.
  auto buffer = mem...
```

[↑ Back to docs](format-inl_h_docs.md)

### `originates`

```
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 originates from Schubfach.
  constexpr auto info = div_small_pow10_infos[N - 1];
```

[↑ Back to docs](format-inl_h_docs.md)

### `out`

```

FMT_FUNC void format_error_code(detail::buffer<char>& out, int error_code,
                                string_view message) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `output`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)


## P

### `Precondition`

```
// divisible by pow(10, N).
// Precondition: n <= pow(10, N + 1).
template <int N>
```

[↑ Back to docs](format-inl_h_docs.md)

### `Print`

```
#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
```

[↑ Back to docs](format-inl_h_docs.md)

### `Puts`

```

  // Puts the code unit back into the stream buffer.
  void unget(char c) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `parameter`

```

// A FILE wrapper. F is FILE defined as a template parameter to make system API
// detection work.
```

[↑ Back to docs](format-inl_h_docs.md)

### `parity`

```
  };
  struct compute_mul_parity_result {
    bool parity;
```

[↑ Back to docs](format-inl_h_docs.md)

### `parse`

```
template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
      -> format_parse_context::iterator {
```

[↑ Back to docs](format-inl_h_docs.md)

### `parse_context`

```
template <> struct formatter<detail::bigint> {
  FMT_CONSTEXPR auto parse(format_parse_context& ctx)
      -> format_parse_context::iterator {
```

[↑ Back to docs](format-inl_h_docs.md)

### `parse_format_string`

```
    return args.get(0).visit(default_arg_formatter<char>{out});
  parse_format_string(
      fmt, format_handler<char>{parse_context<char>(fmt), {out,...
```

[↑ Back to docs](format-inl_h_docs.md)

### `parts`

```
  } else {
    // r == deltai; compare fractional parts.
    const typename cache_accessor<T>::compute_mul_parity_result x_mul =
```

[↑ Back to docs](format-inl_h_docs.md)

### `perform`

```
  // this does not cause any problem for the endpoints calculations; it can only
  // cause a problem when we need to perform integer check for the ce...
```

[↑ Back to docs](format-inl_h_docs.md)

### `placing`

```
  //
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
```

[↑ Back to docs](format-inl_h_docs.md)

### `possibilities`

```
  // where yi == zi - epsiloni if and only if z^(f) >= epsilon^(f).
  // Since there are only 2 possibilities, we only need to care about the
  // par...
```

[↑ Back to docs](format-inl_h_docs.md)

### `potential`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `pow`

```
// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
  FMT_ASSERT(e <= 2936 && e >= -2985, "to...
```

[↑ Back to docs](format-inl_h_docs.md)

### `pow10`

```

FMT_INLINE_VARIABLE constexpr struct div_small_pow10_infos_struct {
  uint32_t divisor;
```

[↑ Back to docs](format-inl_h_docs.md)

### `pow10_significands`

```
               "k is out of range");
    static constexpr const uint64_t pow10_significands[] = {
        0x81ceb32c4b43fcf5, 0xa2425ff75e14fc32, 0xca...
```

[↑ Back to docs](format-inl_h_docs.md)

### `pow5`

```
    // Try to recover the real cache.
    uint64_t pow5 = powers_of_5_64[offset];
    uint128_fallback recovered_cache = umul128(base_cache.high(), po...
```

[↑ Back to docs](format-inl_h_docs.md)

### `powers_of_5_64`

```
#else
    static constexpr const uint64_t powers_of_5_64[] = {
        0x0000000000000001, 0x0000000000000005, 0x0000000000000019,
```

[↑ Back to docs](format-inl_h_docs.md)

### `print`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `printable`

```

inline auto is_printable(uint16_t x, const singleton* singletons,
                         size_t singletons_size,
```

[↑ Back to docs](format-inl_h_docs.md)

### `private`

```
template <typename F> class glibc_file : public file_base<F> {
 private:
  enum {
```

[↑ Back to docs](format-inl_h_docs.md)

### `problem`

```
  // and they are the unique counterexamples. However, since 29711844 is even,
  // this does not cause any problem for the endpoints calculations; it...
```

[↑ Back to docs](format-inl_h_docs.md)

### `proceed`

```

    // Shorter interval case; proceed like Schubfach.
    // In fact, when exponent == 1 and significand == 0, the interval is
```

[↑ Back to docs](format-inl_h_docs.md)

### `produce`

```
  auto locale = loc.get<std::locale>();
  // We cannot use the num_put<char> facet because it may produce output in
  // a wrong encoding.
```

[↑ Back to docs](format-inl_h_docs.md)

### `promotion`

```
template <typename T> auto to_decimal(T x) noexcept -> decimal_fp<T> {
  // Step 1: integer promotion & Schubfach multiplier calculation.

```

[↑ Back to docs](format-inl_h_docs.md)

### `ptr`

```
// A wrapper around fwrite that throws on error.
inline void fwrite_all(const void* ptr, size_t count, FILE* stream) {
  size_t written = std::fwrite(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `public`

```
template <typename F> class file_base {
 public:
  F* file_;
```

[↑ Back to docs](format-inl_h_docs.md)

### `push_back`

```
    if (cp <= 0xFFFF) {
      buffer_.push_back(static_cast<wchar_t>(cp));
    } else {
```

[↑ Back to docs](format-inl_h_docs.md)

### `put`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)

### `putc_unlocked`

```
    // Force buffer initialization by placing and removing a char in a buffer.
    putc_unlocked(0, this->file_);
    --this->file_->_IO_write_ptr;
```

[↑ Back to docs](format-inl_h_docs.md)


## Q

### `quotient`

```
  if ((nm.high() & ((1ull << (90 - 64)) - 1)) == 0 && nm.low() < magic_number) {
    // If yes, work with the quotient...
    auto n32 = static_cast<u...
```

[↑ Back to docs](format-inl_h_docs.md)


## R

### `Reads`

```

  // Reads a code unit from the stream.
  auto get() -> int {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Remove`

```

// Remove trailing zeros from n and return the number of zeros removed (float)
FMT_INLINE int remove_trailing_zeros(uint32_t& n, int s = 0) noexcept ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Removes`

```

// Removes trailing zeros and returns the number of zeros removed (double)
FMT_INLINE int remove_trailing_zeros(uint64_t& n) noexcept {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Replaces`

```

// Replaces n by floor(n / pow(10, N)) returning true if and only if n is
// divisible by pow(10, N).
```

[↑ Back to docs](format-inl_h_docs.md)

### `Report`

```
                                string_view message) noexcept {
  // Report error code making sure that the output fits into
  // inline_buffer_size t...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Returns`

```

  // Returns the file's read buffer.
  auto get_read_buffer() const -> span<const char> {
```

[↑ Back to docs](format-inl_h_docs.md)

### `range`

```
    FMT_ASSERT(k >= float_info<float>::min_k && k <= float_info<float>::max_k,
               "k is out of range");
    static constexpr const uint64_...
```

[↑ Back to docs](format-inl_h_docs.md)

### `read`

```

  // Returns the file's read buffer.
  auto get_read_buffer() const -> span<const char> {
```

[↑ Back to docs](format-inl_h_docs.md)


## S

### `SEP`

```
  out.try_resize(0);
  static const char SEP[] = ": ";
  static const char ERROR_STR[] = "error ";
```

[↑ Back to docs](format-inl_h_docs.md)

### `Schubfach`

```
  // to ceil(2^k/d) for large enough k.
  // The idea for item 2 originates from Schubfach.
  constexpr auto info = div_small_pow10_infos[N - 1];
```

[↑ Back to docs](format-inl_h_docs.md)

### `Shorter`

```

    // Shorter interval case; proceed like Schubfach.
    // In fact, when exponent == 1 and significand == 0, the interval is
```

[↑ Back to docs](format-inl_h_docs.md)

### `Since`

```
  // where yi == zi - epsiloni if and only if z^(f) >= epsilon^(f).
  // Since there are only 2 possibilities, we only need to care about the
  // par...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Step`

```
template <typename T> auto to_decimal(T x) noexcept -> decimal_fp<T> {
  // Step 1: integer promotion & Schubfach multiplier calculation.

```

[↑ Back to docs](format-inl_h_docs.md)

### `Subnormal`

```
  } else {
    // Subnormal case; the interval is always regular.
    if (significand == 0) return {0, 0};
```

[↑ Back to docs](format-inl_h_docs.md)

### `Subtract`

```
  static const char ERROR_STR[] = "error ";
  // Subtract 2 to account for terminating null characters in SEP and ERROR_STR.
  size_t error_code_size ...
```

[↑ Back to docs](format-inl_h_docs.md)


## T

### `The`

```
auto check_divisibility_and_divide_by_pow10(uint32_t& n) noexcept -> bool {
  // The numbers below are chosen such that:
  //   1. floor(n/d) = floor(...
```

[↑ Back to docs](format-inl_h_docs.md)

### `This`

```

  // This magic number is ceil(2^90 / 10^8).
  constexpr uint64_t magic_number = 12379400392853802749ull;
```

[↑ Back to docs](format-inl_h_docs.md)

### `Try`

```

    // Try to recover the real cache.
    uint64_t pow5 = powers_of_5_64[offset];
```

[↑ Back to docs](format-inl_h_docs.md)


## U

### `Unicode`

```
#ifdef _WIN32
// Print assuming legacy (non-Unicode) encoding.
FMT_FUNC void vprint_mojibake(std::FILE* f, string_view fmt, format_args args,
```

[↑ Back to docs](format-inl_h_docs.md)

### `Use`

```
FMT_FUNC void assert_fail(const char* file, int line, const char* message) {
  // Use unchecked std::fprintf to avoid triggering another assertion whe...
```

[↑ Back to docs](format-inl_h_docs.md)

### `Using`

```
  // Item 1 is a common technique of replacing division by a constant with
  // multiplication, see e.g. "Division by Invariant Integers Using
  // Mu...
```

[↑ Back to docs](format-inl_h_docs.md)


## V

### `Various`

```

// Various fast log computations.
inline auto floor_log10_pow2_minus_log10_4_over_3(int e) noexcept -> int {
```

[↑ Back to docs](format-inl_h_docs.md)

### `Victor`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](format-inl_h_docs.md)


## W

### `When`

```

  // When tie occurs, choose one of them according to the rule
  if (exponent >= float_info<T>::shorter_interval_tie_lower_threshold &&
```

[↑ Back to docs](format-inl_h_docs.md)

### `WriteConsoleW`

```
using dword = conditional_t<sizeof(long) == 4, unsigned long, unsigned>;
extern "C" __declspec(dllimport) int __stdcall WriteConsoleW(  //
    void*, ...
```

[↑ Back to docs](format-inl_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - 2016, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](format-inl_h_docs.md)


## _

### `_base`

```
// detection work.
template <typename F> class file_base {
 public:
```

[↑ Back to docs](format-inl_h_docs.md)

### `_bf`

```
    return {reinterpret_cast<char*>(this->file_->_p),
            to_unsigned(this->file_->_bf._base + this->file_->_bf._size -
                      ...
```

[↑ Back to docs](format-inl_h_docs.md)

### `_fgetc_nolock`

```
#ifndef getc_unlocked
template <typename F> auto getc_unlocked(F* f) -> decltype(_fgetc_nolock(f)) {
  return _fgetc_nolock(f);
```

[↑ Back to docs](format-inl_h_docs.md)

### `_fileno`

```
#if defined(_WIN32) && !defined(FMT_USE_WRITE_CONSOLE)
  int fd = _fileno(f);
  if (_isatty(fd)) {
```

[↑ Back to docs](format-inl_h_docs.md)

### `_flags`

```
  auto is_buffered() const -> bool {
    return (this->file_->_flags & unbuffered) == 0;
  }
```

[↑ Back to docs](format-inl_h_docs.md)

### `_get_osfhandle`

```
  auto u16 = utf8_to_utf16(text);
  return WriteConsoleW(reinterpret_cast<void*>(_get_osfhandle(fd)), u16.c_str(),
                       static_cast<...
```

[↑ Back to docs](format-inl_h_docs.md)

### `_isatty`

```
#if defined(_WIN32) && !defined(FMT_USE_WRITE_CONSOLE)
#  include <io.h>  // _isatty
#endif
```

[↑ Back to docs](format-inl_h_docs.md)

### `_lock_file`

```

template <typename F> auto flockfile(F* f) -> decltype(_lock_file(f)) {
  _lock_file(f);
```

[↑ Back to docs](format-inl_h_docs.md)

### `_size`

```
  // Report error code making sure that the output fits into
  // inline_buffer_size to avoid dynamic memory allocation and potential
  // bad_alloc.
```

[↑ Back to docs](format-inl_h_docs.md)

### `_unlock_file`

```
}
template <typename F> auto funlockfile(F* f) -> decltype(_unlock_file(f)) {
  _unlock_file(f);
```

[↑ Back to docs](format-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
