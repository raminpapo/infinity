# Keywords Index: chrono.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/chrono.h`
**Total Keywords:** 500

---


## A

### `ASCII`

```
  auto usep = static_cast<unsigned long long>(sep);
  // Add ASCII '0' to each digit byte and insert separators.
  digits |= 0x3030003030003030 | (use...
```

[↑ Back to docs](chrono_h_docs.md)

### `Add`

```
  auto usep = static_cast<unsigned long long>(sep);
  // Add ASCII '0' to each digit byte and insert separators.
  digits |= 0x3030003030003030 | (use...
```

[↑ Back to docs](chrono_h_docs.md)

### `Algorithm`

```

  // Algorithm: https://en.wikipedia.org/wiki/ISO_week_date.
  auto iso_year_weeks(long long curr_year) const noexcept -> int {
```

[↑ Back to docs](chrono_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](chrono_h_docs.md)

### `Alternative`

```
  standard,
  // Alternative numeric system, e.g. 十二 instead of 12 in ja_JP locale.
  alternative
```

[↑ Back to docs](chrono_h_docs.md)

### `Apr`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `April`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `Args`

```

  template <typename Callback, typename... Args>
  void format_tm(const tm& time, Callback cb, Args... args) {
```

[↑ Back to docs](chrono_h_docs.md)

### `Aug`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `August`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `about`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `according`

```

// Counts the number of fractional digits in the range [0, 18] according to the
// C++20 spec. If more than 18 fractional digits are required then re...
```

[↑ Back to docs](chrono_h_docs.md)

### `actions`

```

// Parses a put_time-like format string and invokes handler actions.
template <typename Char, typename Handler>
```

[↑ Back to docs](chrono_h_docs.md)

### `advantage`

```
  // The put area is always empty. This makes the implementation simpler and has
  // the advantage that the streambuf and the buffer are always in sy...
```

[↑ Back to docs](chrono_h_docs.md)

### `algorithm`

```
#ifndef FMT_MODULE
#  include <algorithm>
#  include <chrono>
```

[↑ Back to docs](chrono_h_docs.md)

### `all`

```
  if (detail::const_check(F::is_signed && !T::is_signed)) {
    // From may be negative, not allowed!
    if (fmt::detail::is_negative(from)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `allowed`

```
  if (detail::const_check(F::is_signed && !T::is_signed)) {
    // From may be negative, not allowed!
    if (fmt::detail::is_negative(from)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `also`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `alternative`

```
  // Alternative numeric system, e.g. 十二 instead of 12 in ja_JP locale.
  alternative
};
```

[↑ Back to docs](chrono_h_docs.md)

### `always`

```
  } else {
    // From does not always fit in To, resort to a dynamic check.
    if (from < (T::min)() || from > (T::max)()) {
```

[↑ Back to docs](chrono_h_docs.md)

### `and`

```

  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `another`

```

// Cast one integral duration to another with an overflow check.
template <typename To, typename FromRep, typename FromPeriod,
```

[↑ Back to docs](chrono_h_docs.md)

### `any`

```
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
  } else {
```

[↑ Back to docs](chrono_h_docs.md)

### `append`

```
  auto xsputn(const char_type* s, streamsize count) -> streamsize override {
    buffer_.append(s, s + count);
    return count;
```

[↑ Back to docs](chrono_h_docs.md)

### `apply`

```

  // These apply to chrono durations but not tm.
  void on_duration_value() {}
```

[↑ Back to docs](chrono_h_docs.md)

### `appropriate`

```

// Format subseconds which are given as an integer type with an appropriate
// number of digits.
```

[↑ Back to docs](chrono_h_docs.md)

### `are`

```

  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `area`

```
 protected:
  // The put area is always empty. This makes the implementation simpler and has
  // the advantage that the streambuf and the buffer are ...
```

[↑ Back to docs](chrono_h_docs.md)

### `arg_ref`

```
  format_specs specs_;
  detail::arg_ref<Char> width_ref_;
  detail::arg_ref<Char> precision_ref_;
```

[↑ Back to docs](chrono_h_docs.md)

### `args`

```
  template <typename Callback, typename... Args>
  void format_tm(const tm& time, Callback cb, Args... args) {
    if (isnan(val)) return write_nan();
```

[↑ Back to docs](chrono_h_docs.md)

### `argument`

```
    if (has_precision_integral)
      FMT_THROW(format_error("precision not allowed for this argument type"));
  }
```

[↑ Back to docs](chrono_h_docs.md)

### `atto`

```
FMT_CONSTEXPR inline auto get_units() -> const char* {
  if (std::is_same<Period, std::atto>::value) return "as";
  if (std::is_same<Period, std::femt...
```

[↑ Back to docs](chrono_h_docs.md)

### `auto`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `available`

```

// Check if std::chrono::utc_time is available.
#ifdef FMT_USE_UTC_TIME
```

[↑ Back to docs](chrono_h_docs.md)

### `avoid`

```
// Base case that doesn't instantiate any more templates
// in order to avoid overflow.
template <long long Num, long long Den, int N>
```

[↑ Back to docs](chrono_h_docs.md)


## B

### `BCD`

```
      a | (b << 24) | (static_cast<unsigned long long>(c) << 48);
  // Convert each value to BCD.
  // We have x = a * 10 + b and we want to convert i...
```

[↑ Back to docs](chrono_h_docs.md)

### `Base`

```

// Base case that doesn't instantiate any more templates
// in order to avoid overflow.
```

[↑ Back to docs](chrono_h_docs.md)

### `back_inserter`

```

  fmt::format_to(std::back_inserter(buf), FMT_STRING("{:.{}f}"),
                 std::fmod(val * static_cast<rep>(Duration::period::num) /
```

[↑ Back to docs](chrono_h_docs.md)

### `based`

```
// Writes two-digit numbers a, b and c separated by sep to buf.
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsign...
```

[↑ Back to docs](chrono_h_docs.md)

### `basic`

```

  // the basic idea is that we need to convert from count() in the from type
  // to count() in the To type, by multiplying it with this:
```

[↑ Back to docs](chrono_h_docs.md)

### `basic_appender`

```
struct duration_formatter {
  using iterator = basic_appender<Char>;
  iterator out;
```

[↑ Back to docs](chrono_h_docs.md)

### `basic_memory_buffer`

```
    auto u =
        to_utf8<code_unit, basic_memory_buffer<char, unit_t::max_size * 4>>();
    if (!u.convert({unit.buf, to_unsigned(unit.end - unit....
```

[↑ Back to docs](chrono_h_docs.md)

### `basic_ostream`

```
  auto&& format_buf = formatbuf<std::basic_streambuf<Char>>(buf);
  auto&& os = std::basic_ostream<Char>(&format_buf);
  os.imbue(loc);
```

[↑ Back to docs](chrono_h_docs.md)

### `basic_streambuf`

```
                     const std::locale& loc, char format, char modifier) {
  auto&& format_buf = formatbuf<std::basic_streambuf<Char>>(buf);
  auto&& ...
```

[↑ Back to docs](chrono_h_docs.md)

### `basic_string_view`

```
  detail::arg_ref<Char> precision_ref_;
  basic_string_view<Char> fmt_;

```

[↑ Back to docs](chrono_h_docs.md)

### `because`

```

// It is defined here and not in ostream.h because the latter has expensive
// includes.
```

[↑ Back to docs](chrono_h_docs.md)

### `begin`

```
  const char* from_next = nullptr;
  auto result = f.in(mb, in.begin(), in.end(), from_next, std::begin(out.buf),
                     std::end(out.bu...
```

[↑ Back to docs](chrono_h_docs.md)

### `behaviour`

```
// For conversion between std::chrono::durations without undefined
// behaviour or erroneous results.
// This is a stripped down version of duration_c...
```

[↑ Back to docs](chrono_h_docs.md)

### `best`

```
 * normal, does not fit in output   | ec is set
 * subnormal                        | best effort
 * -Inf                             | -Inf
```

[↑ Back to docs](chrono_h_docs.md)

### `between`

```

// For conversion between std::chrono::durations without undefined
// behaviour or erroneous results.
```

[↑ Back to docs](chrono_h_docs.md)

### `big`

```
  dispatcher lt(time);
  // Too big time values may be unsupported.
  if (!lt.run()) FMT_THROW(format_error("time_t value out of range"));
```

[↑ Back to docs](chrono_h_docs.md)

### `bits`

```
  //   y = x + a * 6 = x + floor(x / 10) * 6
  // floor(x / 10) is (x * 205) >> 11 (needs 16 bits).
  digits += (((digits * 205) >> 11) & 0x000f00000f...
```

[↑ Back to docs](chrono_h_docs.md)

### `bool`

```
using is_similar_arithmetic_type =
    bool_constant<(std::is_integral<T>::value && std::is_integral<U>::value) ||
                  (std::is_floating...
```

[↑ Back to docs](chrono_h_docs.md)

### `bool_constant`

```
using is_similar_arithmetic_type =
    bool_constant<(std::is_integral<T>::value && std::is_integral<U>::value) ||
                  (std::is_floating...
```

[↑ Back to docs](chrono_h_docs.md)

### `both`

```

  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `break`

```
    auto c = *ptr;
    if (c == '}') break;
    if (c != '%') {
```

[↑ Back to docs](chrono_h_docs.md)

### `broken`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `buf`

```
// includes.
template <typename StreamBuf> class formatbuf : public StreamBuf {
 private:
```

[↑ Back to docs](chrono_h_docs.md)

### `buffer`

```

  buffer<char_type>& buffer_;

```

[↑ Back to docs](chrono_h_docs.md)

### `buffer_`

```

  buffer<char_type>& buffer_;

```

[↑ Back to docs](chrono_h_docs.md)

### `but`

```

  // These apply to chrono durations but not tm.
  void on_duration_value() {}
```

[↑ Back to docs](chrono_h_docs.md)

### `byte`

```
    write_codecvt(unit, in, loc);
    // In UTF-8 is used one to four one-byte code units.
    auto u =
```

[↑ Back to docs](chrono_h_docs.md)

### `bytes`

```
  digits += (((digits * 205) >> 11) & 0x000f00000f00000f) * 6;
  // Put low nibbles to high bytes and high nibbles to low bytes.
  digits = ((digits &...
```

[↑ Back to docs](chrono_h_docs.md)


## C

### `Callback`

```

  template <typename Callback, typename... Args>
  void format_tm(const tm& time, Callback cb, Args... args) {
```

[↑ Back to docs](chrono_h_docs.md)

### `Can`

```
    }
    // From is positive. Can it always fit in To?
    if (detail::const_check(F::digits > T::digits) &&
```

[↑ Back to docs](chrono_h_docs.md)

### `Cannot`

```
auto to_time_t(sys_time<Duration> time_point) -> std::time_t {
  // Cannot use std::chrono::system_clock::to_time_t since this would first
  // requir...
```

[↑ Back to docs](chrono_h_docs.md)

### `Cast`

```

// Cast one integral duration to another with an overflow check.
template <typename To, typename FromRep, typename FromPeriod,
```

[↑ Back to docs](chrono_h_docs.md)

### `Char`

```

template <typename Char, typename OutputIt,
          FMT_ENABLE_IF(!std::is_same<Char, char>::value)>
```

[↑ Back to docs](chrono_h_docs.md)

### `Check`

```

// Check if std::chrono::utc_time is available.
#ifdef FMT_USE_UTC_TIME
```

[↑ Back to docs](chrono_h_docs.md)

### `CodeUnit`

```

template <typename CodeUnit> struct codecvt_result {
  static constexpr const size_t max_size = 32;
```

[↑ Back to docs](chrono_h_docs.md)

### `Convert`

```

/// Converts From to To, without loss. If the dynamic value of from
/// can't be converted to To without loss, ec is set.
```

[↑ Back to docs](chrono_h_docs.md)

### `Converts`

```

/// Converts From to To, without loss. If the dynamic value of from
/// can't be converted to To without loss, ec is set.
```

[↑ Back to docs](chrono_h_docs.md)

### `Coordinated`

```
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in Coordinated Universal Time (UTC). Unlike `std::gmtime`, ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](chrono_h_docs.md)

### `Counts`

```

// Counts the number of fractional digits in the range [0, 18] according to the
// C++20 spec. If more than 18 fractional digits are required then re...
```

[↑ Back to docs](chrono_h_docs.md)

### `Currently`

```
    } else {
      // Currently no formatting of subseconds when a locale is set.
      format_localized('S', 'O');
```

[↑ Back to docs](chrono_h_docs.md)

### `c_encoding`

```
      : value_(static_cast<unsigned char>(wd != 7 ? wd : 0)) {}
  constexpr auto c_encoding() const noexcept -> unsigned { return value_; }
};
```

[↑ Back to docs](chrono_h_docs.md)

### `c_str`

```
      FMT_THROW(format_error("failed to format time"));
    return copy<char>(u.c_str(), u.c_str() + u.size(), out);
  }
```

[↑ Back to docs](chrono_h_docs.md)

### `calendar`

```
/**
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in local time. Unlike `std::localtime`, this function i...
```

[↑ Back to docs](chrono_h_docs.md)

### `call`

```
  // sputc never writes into uninitialized memory. A disadvantage is that each
  // call to sputc always results in a (virtual) call to overflow. Ther...
```

[↑ Back to docs](chrono_h_docs.md)

### `can`

```
/// Converts From to To, without loss. If the dynamic value of from
/// can't be converted to To without loss, ec is set.
template <typename To, typen...
```

[↑ Back to docs](chrono_h_docs.md)

### `cannot`

```
FMT_NORETURN inline void throw_duration_error() {
  FMT_THROW(format_error("cannot format duration"));
}
```

[↑ Back to docs](chrono_h_docs.md)

### `case`

```

  // catch the only happy case
  if (std::isfinite(from)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `cast`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `casts`

```
  // Throwing version of safe_duration_cast is only available for
  // integer to integer or float to float casts.
  int ec;
```

[↑ Back to docs](chrono_h_docs.md)

### `catch`

```

  // catch the only happy case
  if (std::isfinite(from)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `centi`

```
  if (std::is_same<Period, std::milli>::value) return "ms";
  if (std::is_same<Period, std::centi>::value) return "cs";
  if (std::is_same<Period, std...
```

[↑ Back to docs](chrono_h_docs.md)

### `char`

```
 private:
  using char_type = typename StreamBuf::char_type;
  using streamsize = decltype(std::declval<StreamBuf>().sputn(nullptr, 0));
```

[↑ Back to docs](chrono_h_docs.md)

### `char16_t`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `char32_t`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `char_type`

```
 private:
  using char_type = typename StreamBuf::char_type;
  using streamsize = decltype(std::declval<StreamBuf>().sputn(nullptr, 0));
```

[↑ Back to docs](chrono_h_docs.md)

### `characters`

```
  // concatenated with %y yields the same output as %Y, and that %Y contains at
  // least 4 characters, with more only if necessary.
  auto split_yea...
```

[↑ Back to docs](chrono_h_docs.md)

### `check`

```
  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
```

[↑ Back to docs](chrono_h_docs.md)

### `checked`

```

  // this can't go wrong, right? den>0 is checked earlier.
  if (detail::const_check(Factor::den != 1)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `checker`

```

class tm_format_checker : public null_chrono_spec_handler<tm_format_checker> {
 private:
```

[↑ Back to docs](chrono_h_docs.md)

### `checks`

```

// Converts value to Int and checks that it's in the range [0, upper).
template <typename T, typename Int, FMT_ENABLE_IF(std::is_integral<T>::value)>
```

[↑ Back to docs](chrono_h_docs.md)

### `chrono`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `chrono_format_checker`

```

struct chrono_format_checker : null_chrono_spec_handler<chrono_format_checker> {
  bool has_precision_integral = false;
```

[↑ Back to docs](chrono_h_docs.md)

### `clang`

```

// clang-format off
/**
```

[↑ Back to docs](chrono_h_docs.md)

### `class`

```

template <class Duration>
using local_time = std::chrono::time_point<detail::local_t, Duration>;
```

[↑ Back to docs](chrono_h_docs.md)

### `classic`

```

inline auto get_classic_locale() -> const std::locale& {
  static const auto& locale = std::locale::classic();
```

[↑ Back to docs](chrono_h_docs.md)

### `cmath`

```
#  include <chrono>
#  include <cmath>    // std::isfinite
#  include <cstring>  // std::memcpy
```

[↑ Back to docs](chrono_h_docs.md)

### `code`

```

template <typename CodeUnit> struct codecvt_result {
  static constexpr const size_t max_size = 32;
```

[↑ Back to docs](chrono_h_docs.md)

### `code_unit`

```
    // and newer.
    using code_unit = wchar_t;
#else
```

[↑ Back to docs](chrono_h_docs.md)

### `codecvt`

```

template <typename CodeUnit> struct codecvt_result {
  static constexpr const size_t max_size = 32;
```

[↑ Back to docs](chrono_h_docs.md)

### `codecvt_base`

```
                     std::end(out.buf), out.end);
  if (result != std::codecvt_base::ok)
    FMT_THROW(format_error("failed to format time"));
```

[↑ Back to docs](chrono_h_docs.md)

### `codecvt_result`

```

template <typename CodeUnit> struct codecvt_result {
  static constexpr const size_t max_size = 32;
```

[↑ Back to docs](chrono_h_docs.md)

### `codecvts`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `com`

```
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe_duration_cast
//
```

[↑ Back to docs](chrono_h_docs.md)

### `common_rep`

```

  using common_rep = typename std::common_type<FromRep, typename To::rep,
                                               decltype(factor::num)>::type...
```

[↑ Back to docs](chrono_h_docs.md)

### `common_seconds_type`

```
#if FMT_SAFE_DURATION_CAST
  using common_seconds_type =
      typename std::common_type<decltype(d), std::chrono::seconds>::type;
```

[↑ Back to docs](chrono_h_docs.md)

### `common_t`

```
  using IntermediateRep =
      typename std::common_type<typename From::rep, typename To::rep,
                                decltype(Factor::num)>...
```

[↑ Back to docs](chrono_h_docs.md)

### `common_type`

```
  using IntermediateRep =
      typename std::common_type<typename From::rep, typename To::rep,
                                decltype(Factor::num)>...
```

[↑ Back to docs](chrono_h_docs.md)

### `concatenated`

```
  // do if the year is negative or exceeds 9999. Use the convention that %C
  // concatenated with %y yields the same output as %Y, and that %Y contai...
```

[↑ Back to docs](chrono_h_docs.md)

### `conditional_t`

```
  using rep =
      conditional_t<std::is_integral<Rep>::value && sizeof(Rep) < sizeof(int),
                    unsigned, typename make_unsigned_or_u...
```

[↑ Back to docs](chrono_h_docs.md)

### `const`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `const_check`

```
  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
```

[↑ Back to docs](chrono_h_docs.md)

### `constexpr`

```
  if (detail::const_check(Factor::num != 1)) {
    constexpr auto max1 = detail::max_value<IntermediateRep>() /
                          static_cast<...
```

[↑ Back to docs](chrono_h_docs.md)

### `consume`

```
    if (begin != ptr) handler.on_text(begin, ptr);
    ++ptr;  // consume '%'
    if (ptr == end) FMT_THROW(format_error("invalid format"));
```

[↑ Back to docs](chrono_h_docs.md)

### `contain`

```
  // do if the year is negative or exceeds 9999. Use the convention that %C
  // concatenated with %y yields the same output as %Y, and that %Y contai...
```

[↑ Back to docs](chrono_h_docs.md)

### `contains`

```
  // do if the year is negative or exceeds 9999. Use the convention that %C
  // concatenated with %y yields the same output as %Y, and that %Y contai...
```

[↑ Back to docs](chrono_h_docs.md)

### `context`

```
  // force conversion of From::rep -> IntermediateRep to be safe,
  // even if it will never happen be narrowing in this context.
  IntermediateRep co...
```

[↑ Back to docs](chrono_h_docs.md)

### `continue`

```
      ++ptr;
      continue;
    }
```

[↑ Back to docs](chrono_h_docs.md)

### `convention`

```
  // POSIX and the C Standard are unclear or inconsistent about what %C and %y
  // do if the year is negative or exceeds 9999. Use the convention tha...
```

[↑ Back to docs](chrono_h_docs.md)

### `conversion`

```

// For conversion between std::chrono::durations without undefined
// behaviour or erroneous results.
```

[↑ Back to docs](chrono_h_docs.md)

### `convert`

```
/// Converts From to To, without loss. If the dynamic value of from
/// can't be converted to To without loss, ec is set.
template <typename To, typen...
```

[↑ Back to docs](chrono_h_docs.md)

### `converted`

```
/// Converts From to To, without loss. If the dynamic value of from
/// can't be converted to To without loss, ec is set.
template <typename To, typen...
```

[↑ Back to docs](chrono_h_docs.md)

### `converts`

```
/**
 * converts From to To if possible, otherwise ec is set.
 *
```

[↑ Back to docs](chrono_h_docs.md)

### `copy`

```
      FMT_THROW(format_error("failed to format time"));
    return copy<char>(u.c_str(), u.c_str() + u.size(), out);
  }
```

[↑ Back to docs](chrono_h_docs.md)

### `copy_n`

```
  void format_tz_name(const T&) {
    out_ = std::copy_n(utc(), 3, out_);
  }
```

[↑ Back to docs](chrono_h_docs.md)

### `copy_unit`

```
template <typename Char, typename OutputIt>
auto copy_unit(string_view unit, OutputIt out, Char) -> OutputIt {
  return copy<Char>(unit.begin(), unit....
```

[↑ Back to docs](chrono_h_docs.md)

### `copying`

```
    auto begin = fmt_.begin(), end = fmt_.end();
    // As a possible future optimization, we could avoid extra copying if width
    // is not specifi...
```

[↑ Back to docs](chrono_h_docs.md)

### `could`

```
  // Cannot use std::chrono::system_clock::to_time_t since this would first
  // require a cast to std::chrono::system_clock::time_point, which could
...
```

[↑ Back to docs](chrono_h_docs.md)

### `count`

```
  ec = 0;
  if (std::isnan(from.count())) {
    // nan in, gives nan out. easy.
```

[↑ Back to docs](chrono_h_docs.md)

### `count_digits`

```
  auto n = static_cast<uint32_or_64_or_128_t<long long>>(subseconds);
  const int num_digits = count_digits(n);

```

[↑ Back to docs](chrono_h_docs.md)

### `count_fractional_digits`

```
          bool Enabled = (N < 19) && (Num <= max_value<long long>() / 10)>
struct count_fractional_digits {
  static constexpr int value =
```

[↑ Back to docs](chrono_h_docs.md)

### `counterpart`

```

// If T is an integral type, maps T to its unsigned counterpart, otherwise
// leaves it unchanged (unlike std::make_unsigned).
```

[↑ Back to docs](chrono_h_docs.md)

### `cstring`

```
#  include <cmath>    // std::isfinite
#  include <cstring>  // std::memcpy
#  include <ctime>
```

[↑ Back to docs](chrono_h_docs.md)

### `ctime`

```
#  include <cstring>  // std::memcpy
#  include <ctime>
#  include <iterator>
```

[↑ Back to docs](chrono_h_docs.md)

### `ctx`

```
 public:
  FMT_CONSTEXPR auto parse(parse_context<Char>& ctx) -> const Char* {
    auto it = ctx.begin(), end = ctx.end();
```

[↑ Back to docs](chrono_h_docs.md)

### `curr_p`

```
    auto prev_year = curr_year - 1;
    auto curr_p =
        (curr_year + curr_year / 4 - curr_year / 100 + curr_year / 400) %
```

[↑ Back to docs](chrono_h_docs.md)

### `curr_year`

```
  // Algorithm: https://en.wikipedia.org/wiki/ISO_week_date.
  auto iso_year_weeks(long long curr_year) const noexcept -> int {
    auto prev_year = c...
```

[↑ Back to docs](chrono_h_docs.md)

### `current_zone`

```
};
template <typename... T> auto current_zone(T...) -> time_zone* {
  return nullptr;
```

[↑ Back to docs](chrono_h_docs.md)


## D

### `DEPRECATED`

```

// DEPRECATED!
struct time_zone {
```

[↑ Back to docs](chrono_h_docs.md)

### `Day`

```
    case 'g': handler.on_iso_week_based_short_year(); break;
    // Day of the week:
    case 'a': handler.on_abbr_weekday(); break;
```

[↑ Back to docs](chrono_h_docs.md)

### `Dec`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `December`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `Den`

```
// microseconds precision.
template <long long Num, long long Den, int N = 0,
          bool Enabled = (N < 19) && (Num <= max_value<long long>() / 10...
```

[↑ Back to docs](chrono_h_docs.md)

### `Derived`

```

template <typename Derived> struct null_chrono_spec_handler {
  FMT_CONSTEXPR void unsupported() {
```

[↑ Back to docs](chrono_h_docs.md)

### `Dreik`

```
//
// Copyright Paul Dreik 2019
namespace safe_duration_cast {
```

[↑ Back to docs](chrono_h_docs.md)

### `Duration`

```

template <typename Duration>
using sys_time = std::chrono::time_point<std::chrono::system_clock, Duration>;
```

[↑ Back to docs](chrono_h_docs.md)

### `d_as_common`

```
      typename std::common_type<decltype(d), std::chrono::seconds>::type;
  auto d_as_common = detail::duration_cast<common_seconds_type>(d);
  auto d...
```

[↑ Back to docs](chrono_h_docs.md)

### `d_as_whole_seconds`

```
  auto d_as_common = detail::duration_cast<common_seconds_type>(d);
  auto d_as_whole_seconds =
      detail::duration_cast<std::chrono::seconds>(d_as...
```

[↑ Back to docs](chrono_h_docs.md)

### `das`

```
  if (std::is_same<Period, std::ratio<1>>::value) return "s";
  if (std::is_same<Period, std::deca>::value) return "das";
  if (std::is_same<Period, s...
```

[↑ Back to docs](chrono_h_docs.md)

### `data`

```
  }
  return copy<char>(in.data(), in.data() + in.size(), out);
}
```

[↑ Back to docs](chrono_h_docs.md)

### `date`

```
    // Other:
    case 'c': handler.on_datetime(numeric_system::standard); break;
    case 'x': handler.on_loc_date(numeric_system::standard); break;
```

[↑ Back to docs](chrono_h_docs.md)

### `day`

```
    // Day of the week:
    case 'a': handler.on_abbr_weekday(); break;
    case 'A': handler.on_full_weekday(); break;
```

[↑ Back to docs](chrono_h_docs.md)

### `day_`

```
    case 'V': handler.on_iso_week_of_year(numeric_system::standard, pad); break;
    case 'j': handler.on_day_of_year(pad); break;
    case 'd': handl...
```

[↑ Back to docs](chrono_h_docs.md)

### `days`

```
 private:
  static constexpr int days_per_week = 7;

```

[↑ Back to docs](chrono_h_docs.md)

### `days_per_week`

```
 private:
  static constexpr int days_per_week = 7;

```

[↑ Back to docs](chrono_h_docs.md)

### `deca`

```
  if (std::is_same<Period, std::ratio<1>>::value) return "s";
  if (std::is_same<Period, std::deca>::value) return "das";
  if (std::is_same<Period, s...
```

[↑ Back to docs](chrono_h_docs.md)

### `deci`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `decide`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `decltype`

```
      typename std::common_type<typename From::rep, typename To::rep,
                                decltype(Factor::num)>::type;

```

[↑ Back to docs](chrono_h_docs.md)

### `declval`

```
  using char_type = typename StreamBuf::char_type;
  using streamsize = decltype(std::declval<StreamBuf>().sputn(nullptr, 0));
  using int_type = type...
```

[↑ Back to docs](chrono_h_docs.md)

### `default`

```
enum class pad_type {
  // Pad a numeric result string with zeros (the default).
  zero,
```

[↑ Back to docs](chrono_h_docs.md)

### `define`

```
#ifndef FMT_CHRONO_H_
#define FMT_CHRONO_H_

```

[↑ Back to docs](chrono_h_docs.md)

### `defined`

```

// For conversion between std::chrono::durations without undefined
// behaviour or erroneous results.
```

[↑ Back to docs](chrono_h_docs.md)

### `definition`

```
#ifdef FMT_USE_UTC_TIME
// Use the provided definition.
#elif defined(__cpp_lib_chrono)
```

[↑ Back to docs](chrono_h_docs.md)

### `den`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `denormal`

```
  }
  // maybe we should also check if from is denormal, and decide what to do about
  // it.
```

[↑ Back to docs](chrono_h_docs.md)

### `detail`

```
  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
```

[↑ Back to docs](chrono_h_docs.md)

### `diagnostic`

```
                   const std::locale& loc) {
  FMT_PRAGMA_CLANG(diagnostic push)
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wdeprecated")
```

[↑ Back to docs](chrono_h_docs.md)

### `diff`

```
  // We have x = a * 10 + b and we want to convert it to BCD y = a * 16 + b.
  // The difference is
  //   y - x = a * 6
```

[↑ Back to docs](chrono_h_docs.md)

### `difference`

```
  // We have x = a * 10 + b and we want to convert it to BCD y = a * 16 + b.
  // The difference is
  //   y - x = a * 6
```

[↑ Back to docs](chrono_h_docs.md)

### `digit`

```
  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
```

[↑ Back to docs](chrono_h_docs.md)

### `digit1`

```
    auto yday = tm_yday() + 1;
    auto digit1 = yday / 100;
    if (digit1 != 0)
```

[↑ Back to docs](chrono_h_docs.md)

### `digits`

```
  // A and B are both signed, or both unsigned.
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
```

[↑ Back to docs](chrono_h_docs.md)

### `digits2`

```
  void write2(int value) {
    const char* d = digits2(to_unsigned(value) % 100);
    *out_++ = *d++;
```

[↑ Back to docs](chrono_h_docs.md)

### `disabled`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `disadvantage`

```
  // the advantage that the streambuf and the buffer are always in sync and
  // sputc never writes into uninitialized memory. A disadvantage is that ...
```

[↑ Back to docs](chrono_h_docs.md)

### `dispatcher`

```
FMT_DEPRECATED inline auto localtime(std::time_t time) -> std::tm {
  struct dispatcher {
    std::time_t time_;
```

[↑ Back to docs](chrono_h_docs.md)

### `do_format`

```
  template <typename Duration, typename FormatContext>
  auto do_format(const std::tm& tm, FormatContext& ctx,
                 const Duration* subsec...
```

[↑ Back to docs](chrono_h_docs.md)

### `do_parse`

```

  FMT_CONSTEXPR auto do_parse(parse_context<Char>& ctx, bool has_timezone)
      -> const Char* {
```

[↑ Back to docs](chrono_h_docs.md)

### `do_write`

```
template <typename Char>
inline void do_write(buffer<Char>& buf, const std::tm& time,
                     const std::locale& loc, char format, char m...
```

[↑ Back to docs](chrono_h_docs.md)

### `does`

```
  } else {
    // From does not always fit in To, resort to a dynamic check.
    if (from < (T::min)() || from > (T::max)()) {
```

[↑ Back to docs](chrono_h_docs.md)

### `doesn`

```

// Base case that doesn't instantiate any more templates
// in order to avoid overflow.
```

[↑ Back to docs](chrono_h_docs.md)

### `don`

```

  // These are not implemented because durations don't have date information.
  void on_abbr_weekday() {}
```

[↑ Back to docs](chrono_h_docs.md)

### `down`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `duration`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `duration_cast`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `duration_formatter`

```
// appropriate number of digits. We cannot pass the Duration here, as we
// explicitly need to pass the Rep value in the duration_formatter.
template ...
```

[↑ Back to docs](chrono_h_docs.md)

### `durations`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `dynamic`

```
  } else {
    // From does not always fit in To, resort to a dynamic check.
    if (from < (T::min)() || from > (T::max)()) {
```

[↑ Back to docs](chrono_h_docs.md)

### `dynamic_precision`

```
                                ctx);
    detail::handle_dynamic_spec(specs.dynamic_precision(), precision,
                                precision_...
```

[↑ Back to docs](chrono_h_docs.md)

### `dynamic_width`

```
    auto out = basic_appender<Char>(buf);
    detail::handle_dynamic_spec(specs.dynamic_width(), specs.width, width_ref_,
                            ...
```

[↑ Back to docs](chrono_h_docs.md)


## E

### `Enable`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `Enabled`

```
template <long long Num, long long Den, int N = 0,
          bool Enabled = (N < 19) && (Num <= max_value<long long>() / 10)>
struct count_fractional_...
```

[↑ Back to docs](chrono_h_docs.md)

### `each`

```
  // the advantage that the streambuf and the buffer are always in sync and
  // sputc never writes into uninitialized memory. A disadvantage is that ...
```

[↑ Back to docs](chrono_h_docs.md)

### `earlier`

```

  // this can't go wrong, right? den>0 is checked earlier.
  if (detail::const_check(Factor::den != 1)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `easy`

```
  if (std::isnan(from.count())) {
    // nan in, gives nan out. easy.
    return To{std::numeric_limits<typename To::rep>::quiet_NaN()};
```

[↑ Back to docs](chrono_h_docs.md)

### `effort`

```
 * normal, does not fit in output   | ec is set
 * subnormal                        | best effort
 * -Inf                             | -Inf
```

[↑ Back to docs](chrono_h_docs.md)

### `elif`

```
// Use the provided definition.
#elif defined(__cpp_lib_chrono)
#  define FMT_USE_UTC_TIME (__cpp_lib_chrono >= 201907L)
```

[↑ Back to docs](chrono_h_docs.md)

### `else`

```
    // From fits in To without any problem.
  } else {
    // From does not always fit in To, resort to a dynamic check.
```

[↑ Back to docs](chrono_h_docs.md)

### `empty`

```
 protected:
  // The put area is always empty. This makes the implementation simpler and has
  // the advantage that the streambuf and the buffer are ...
```

[↑ Back to docs](chrono_h_docs.md)

### `end`

```
#  include <type_traits>
#endif

```

[↑ Back to docs](chrono_h_docs.md)

### `endif`

```
#  include <type_traits>
#endif

```

[↑ Back to docs](chrono_h_docs.md)

### `enum`

```

enum class numeric_system {
  standard,
```

[↑ Back to docs](chrono_h_docs.md)

### `eof`

```
  auto overflow(int_type ch) -> int_type override {
    if (!traits_type::eq_int_type(ch, traits_type::eof()))
      buffer_.push_back(static_cast<cha...
```

[↑ Back to docs](chrono_h_docs.md)

### `epoch`

```
  return detail::duration_cast<std::chrono::duration<std::time_t>>(
             time_point.time_since_epoch())
      .count();
```

[↑ Back to docs](chrono_h_docs.md)

### `eq_int_type`

```
  auto overflow(int_type ch) -> int_type override {
    if (!traits_type::eq_int_type(ch, traits_type::eof()))
      buffer_.push_back(static_cast<cha...
```

[↑ Back to docs](chrono_h_docs.md)

### `erroneous`

```
// For conversion between std::chrono::durations without undefined
// behaviour or erroneous results.
// This is a stripped down version of duration_c...
```

[↑ Back to docs](chrono_h_docs.md)

### `errors`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `even`

```
  // force conversion of From::rep -> IntermediateRep to be safe,
  // even if it will never happen be narrowing in this context.
  IntermediateRep co...
```

[↑ Back to docs](chrono_h_docs.md)

### `exa`

```
  if (std::is_same<Period, std::peta>::value) return "Ps";
  if (std::is_same<Period, std::exa>::value) return "Es";
  if (std::is_same<Period, std::r...
```

[↑ Back to docs](chrono_h_docs.md)

### `exceeds`

```
  // POSIX and the C Standard are unclear or inconsistent about what %C and %y
  // do if the year is negative or exceeds 9999. Use the convention tha...
```

[↑ Back to docs](chrono_h_docs.md)

### `expansion`

```

// Prevents expansion of a preceding token as a function-style macro.
// Usage: f FMT_NOMACRO()
```

[↑ Back to docs](chrono_h_docs.md)

### `expensive`

```

// It is defined here and not in ostream.h because the latter has expensive
// includes.
```

[↑ Back to docs](chrono_h_docs.md)

### `explicit`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `explicitly`

```

// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
```

[↑ Back to docs](chrono_h_docs.md)

### `expressed`

```
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in local time. Unlike `std::localtime`, this function is
 *...
```

[↑ Back to docs](chrono_h_docs.md)

### `extensions`

```

// Glibc extensions for formatting numeric values.
enum class pad_type {
```

[↑ Back to docs](chrono_h_docs.md)

### `extra`

```
    auto begin = fmt_.begin(), end = fmt_.end();
    // As a possible future optimization, we could avoid extra copying if width
    // is not specifi...
```

[↑ Back to docs](chrono_h_docs.md)


## F

### `FMT_ASSERT`

```
  if (precision < 0) {
    FMT_ASSERT(!std::is_floating_point<typename Duration::rep>::value, "");
    if (std::ratio_less<typename subsecond_precisio...
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_BEGIN_EXPORT`

```

FMT_BEGIN_EXPORT

```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE

```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_CHRONO_H_`

```

#ifndef FMT_CHRONO_H_
#define FMT_CHRONO_H_
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_CONSTEXPR`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_DEPRECATED`

```
 */
FMT_DEPRECATED inline auto localtime(std::time_t time) -> std::tm {
  struct dispatcher {
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_ENABLE_IF`

```
template <typename To, typename From,
          FMT_ENABLE_IF(!std::is_same<From, To>::value &&
                        std::numeric_limits<From>::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <algorithm>
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_MSC_VERSION`

```
    // gcc-4.
#if FMT_MSC_VERSION != 0 ||  \
    (defined(__GLIBCXX__) && \
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_NOMACRO`

```
// Prevents expansion of a preceding token as a function-style macro.
// Usage: f FMT_NOMACRO()
#define FMT_NOMACRO
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_NORETURN`

```

FMT_NORETURN inline void throw_duration_error() {
  FMT_THROW(format_error("cannot format duration"));
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_PRAGMA_CLANG`

```
                   const std::locale& loc) {
  FMT_PRAGMA_CLANG(diagnostic push)
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wdeprecated")
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_SAFE_DURATION_CAST`

```
// Enable safe chrono durations, unless explicitly disabled.
#ifndef FMT_SAFE_DURATION_CAST
#  define FMT_SAFE_DURATION_CAST 1
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_STRING`

```

  fmt::format_to(std::back_inserter(buf), FMT_STRING("{:.{}f}"),
                 std::fmod(val * static_cast<rep>(Duration::period::num) /
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_THROW`

```
  if (result != std::codecvt_base::ok)
    FMT_THROW(format_error("failed to format time"));
}
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_USE_LOCAL_TIME`

```
// Check if std::chrono::local_time is available.
#ifdef FMT_USE_LOCAL_TIME
// Use the provided definition.
```

[↑ Back to docs](chrono_h_docs.md)

### `FMT_USE_UTC_TIME`

```
// Check if std::chrono::utc_time is available.
#ifdef FMT_USE_UTC_TIME
// Use the provided definition.
```

[↑ Back to docs](chrono_h_docs.md)

### `Factor`

```
  // to count() in the To type, by multiplying it with this:
  struct Factor
      : std::ratio_divide<typename From::period, typename To::period> {};
```

[↑ Back to docs](chrono_h_docs.md)

### `Fast`

```
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsigned-integer-to-time-string/.
inline void write_digit2_separated(c...
```

[↑ Back to docs](chrono_h_docs.md)

### `Feb`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `February`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `For`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `Format`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `FormatContext`

```

  template <typename FormatContext>
  auto format(weekday wd, FormatContext& ctx) const -> decltype(ctx.out()) {
```

[↑ Back to docs](chrono_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `Fri`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Friday`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `From`

```

template <typename To, typename From,
          FMT_ENABLE_IF(!std::is_same<From, To>::value &&
```

[↑ Back to docs](chrono_h_docs.md)

### `FromPeriod`

```
/// Safe duration_cast between floating point durations
template <typename To, typename FromRep, typename FromPeriod,
          FMT_ENABLE_IF(std::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `FromRep`

```
/// Safe duration_cast between floating point durations
template <typename To, typename FromRep, typename FromPeriod,
          FMT_ENABLE_IF(std::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `facet`

```
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wdeprecated")
  auto& f = std::use_facet<std::codecvt<CodeUnit, char, std::mbstate_t>>(loc);
  FMT_PRAGMA_CLAN...
```

[↑ Back to docs](chrono_h_docs.md)

### `factor`

```
#else
  // The conversion factor: to.count() == factor * from.count().
  using factor = std::ratio_divide<FromPeriod, typename To::period>;
```

[↑ Back to docs](chrono_h_docs.md)

### `failed`

```
  if (result != std::codecvt_base::ok)
    FMT_THROW(format_error("failed to format time"));
}
```

[↑ Back to docs](chrono_h_docs.md)

### `fallback`

```
      using namespace fmt::detail;
      return fallback(localtime_s(&tm_, &time_));
    }
```

[↑ Back to docs](chrono_h_docs.md)

### `false`

```
    _tzset();
    return false;
  }();
```

[↑ Back to docs](chrono_h_docs.md)

### `false_type`

```
template <typename T, typename = void>
struct has_tm_gmtoff : std::false_type {};
template <typename T>
```

[↑ Back to docs](chrono_h_docs.md)

### `femto`

```
  if (std::is_same<Period, std::atto>::value) return "as";
  if (std::is_same<Period, std::femto>::value) return "fs";
  if (std::is_same<Period, std:...
```

[↑ Back to docs](chrono_h_docs.md)

### `fill_n`

```
  if (pad == pad_type::none) return out;
  return detail::fill_n(out, width, pad == pad_type::space ? ' ' : '0');
}
```

[↑ Back to docs](chrono_h_docs.md)

### `finding`

```
  // /Factor::den and convert it to To::rep, all this without
  // overflow/underflow. let's start by finding a suitable type that can hold
  // both ...
```

[↑ Back to docs](chrono_h_docs.md)

### `first`

```
auto to_time_t(sys_time<Duration> time_point) -> std::time_t {
  // Cannot use std::chrono::system_clock::to_time_t since this would first
  // requir...
```

[↑ Back to docs](chrono_h_docs.md)

### `fit`

```
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
  } else {
```

[↑ Back to docs](chrono_h_docs.md)

### `fits`

```
  if (detail::const_check(F::digits <= T::digits)) {
    // From fits in To without any problem.
  } else {
```

[↑ Back to docs](chrono_h_docs.md)

### `fixed`

```
  specs.precision = precision;
  specs.set_type(precision >= 0 ? presentation_type::fixed
                                : presentation_type::general...
```

[↑ Back to docs](chrono_h_docs.md)

### `float`

```
          FMT_ENABLE_IF(!std::is_same<From, To>::value)>
FMT_CONSTEXPR auto safe_float_conversion(const From from, int& ec) -> To {
  ec = 0;
```

[↑ Back to docs](chrono_h_docs.md)

### `floating`

```
  using T = std::numeric_limits<To>;
  static_assert(std::is_floating_point<From>::value, "From must be floating");
  static_assert(std::is_floating_p...
```

[↑ Back to docs](chrono_h_docs.md)

### `floor`

```
  // a can be found from x:
  //   a = floor(x / 10)
  // then
```

[↑ Back to docs](chrono_h_docs.md)

### `fmod`

```
  fmt::format_to(std::back_inserter(buf), FMT_STRING("{:.{}f}"),
                 std::fmod(val * static_cast<rep>(Duration::period::num) /
          ...
```

[↑ Back to docs](chrono_h_docs.md)

### `fmt`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `fmt_`

```
  detail::arg_ref<Char> precision_ref_;
  basic_string_view<Char> fmt_;

```

[↑ Back to docs](chrono_h_docs.md)

### `for`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `force`

```

  // force conversion of From::rep -> IntermediateRep to be safe,
  // even if it will never happen be narrowing in this context.
```

[↑ Back to docs](chrono_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](chrono_h_docs.md)

### `format_buf`

```
                     const std::locale& loc, char format, char modifier) {
  auto&& format_buf = formatbuf<std::basic_streambuf<Char>>(buf);
  auto&& ...
```

[↑ Back to docs](chrono_h_docs.md)

### `format_decimal`

```
      out = detail::fill_n(out, leading_zeroes, '0');
      out = format_decimal<Char>(out, n, num_digits);
    }
```

[↑ Back to docs](chrono_h_docs.md)

### `format_duration_unit`

```
template <typename Char, typename Period, typename OutputIt>
auto format_duration_unit(OutputIt out) -> OutputIt {
  if (const char* unit = get_units<...
```

[↑ Back to docs](chrono_h_docs.md)

### `format_duration_value`

```
          FMT_ENABLE_IF(std::is_integral<Rep>::value)>
auto format_duration_value(OutputIt out, Rep val, int) -> OutputIt {
  return write<Char>(out, ...
```

[↑ Back to docs](chrono_h_docs.md)

### `format_error`

```
  if (result != std::codecvt_base::ok)
    FMT_THROW(format_error("failed to format time"));
}
```

[↑ Back to docs](chrono_h_docs.md)

### `format_localized`

```

  void format_localized(char format, char modifier = 0) {
    out_ = write<Char>(out_, tm_, loc_, format, modifier);
```

[↑ Back to docs](chrono_h_docs.md)

### `format_specs`

```
auto format_duration_value(OutputIt out, Rep val, int precision) -> OutputIt {
  auto specs = format_specs();
  specs.precision = precision;
```

[↑ Back to docs](chrono_h_docs.md)

### `format_tm`

```
  template <typename Callback, typename... Args>
  void format_tm(const tm& time, Callback cb, Args... args) {
    if (isnan(val)) return write_nan();
```

[↑ Back to docs](chrono_h_docs.md)

### `format_to`

```

  fmt::format_to(std::back_inserter(buf), FMT_STRING("{:.{}f}"),
                 std::fmod(val * static_cast<rep>(Duration::period::num) /
```

[↑ Back to docs](chrono_h_docs.md)

### `format_tz_name`

```
  template <typename T, FMT_ENABLE_IF(has_tm_zone<T>::value)>
  void format_tz_name(const T& tm) {
    out_ = write_tm_str<Char>(out_, tm.tm_zone, loc...
```

[↑ Back to docs](chrono_h_docs.md)

### `format_utc_offset`

```
  template <typename T, FMT_ENABLE_IF(has_tm_gmtoff<T>::value)>
  void format_utc_offset(const T& tm, numeric_system ns) {
    write_utc_offset(tm.tm_...
```

[↑ Back to docs](chrono_h_docs.md)

### `formatbuf`

```
// includes.
template <typename StreamBuf> class formatbuf : public StreamBuf {
 private:
```

[↑ Back to docs](chrono_h_docs.md)

### `formatter`

```
// appropriate number of digits. We cannot pass the Duration here, as we
// explicitly need to pass the Rep value in the duration_formatter.
template ...
```

[↑ Back to docs](chrono_h_docs.md)

### `formatting`

```

// Glibc extensions for formatting numeric values.
enum class pad_type {
```

[↑ Back to docs](chrono_h_docs.md)

### `found`

```
  //   y - x = a * 6
  // a can be found from x:
  //   a = floor(x / 10)
```

[↑ Back to docs](chrono_h_docs.md)

### `four`

```
    write_codecvt(unit, in, loc);
    // In UTF-8 is used one to four one-byte code units.
    auto u =
```

[↑ Back to docs](chrono_h_docs.md)

### `fractional`

```

// Counts the number of fractional digits in the range [0, 18] according to the
// C++20 spec. If more than 18 fractional digits are required then re...
```

[↑ Back to docs](chrono_h_docs.md)

### `from`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `from_next`

```
  auto mb = std::mbstate_t();
  const char* from_next = nullptr;
  auto result = f.in(mb, in.begin(), in.end(), from_next, std::begin(out.buf),
```

[↑ Back to docs](chrono_h_docs.md)

### `full_name_list`

```
inline auto tm_wday_full_name(int wday) -> const char* {
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "W...
```

[↑ Back to docs](chrono_h_docs.md)

### `function`

```
  return from;
}  // function

```

[↑ Back to docs](chrono_h_docs.md)

### `future`

```
    auto begin = fmt_.begin(), end = fmt_.end();
    // As a possible future optimization, we could avoid extra copying if width
    // is not specifi...
```

[↑ Back to docs](chrono_h_docs.md)


## G

### `GCC`

```
    // For `std::round` with fallback to `round`:
    // On some toolchains `std::round` is not available (e.g. GCC 6).
    using namespace std;
```

[↑ Back to docs](chrono_h_docs.md)

### `Glibc`

```

// Glibc extensions for formatting numeric values.
enum class pad_type {
```

[↑ Back to docs](chrono_h_docs.md)

### `gcc`

```
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
    // gcc-4.
#if FMT_MSC_VERSION != 0 ||  \
```

[↑ Back to docs](chrono_h_docs.md)

### `general`

```
  specs.set_type(precision >= 0 ? presentation_type::fixed
                                : presentation_type::general);
  return write<Char>(out, va...
```

[↑ Back to docs](chrono_h_docs.md)

### `get`

```

inline auto get_classic_locale() -> const std::locale& {
  static const auto& locale = std::locale::classic();
```

[↑ Back to docs](chrono_h_docs.md)

### `get_buffer`

```
           char format, char modifier = 0) -> OutputIt {
  auto&& buf = get_buffer<Char>(out);
  do_write<Char>(buf, time, loc, format, modifier);
```

[↑ Back to docs](chrono_h_docs.md)

### `get_classic_locale`

```

inline auto get_classic_locale() -> const std::locale& {
  static const auto& locale = std::locale::classic();
```

[↑ Back to docs](chrono_h_docs.md)

### `get_iterator`

```
  do_write<Char>(buf, time, loc, format, modifier);
  return get_iterator(buf, out);
}
```

[↑ Back to docs](chrono_h_docs.md)

### `get_locale`

```

class get_locale {
 private:
```

[↑ Back to docs](chrono_h_docs.md)

### `get_milliseconds`

```
          FMT_ENABLE_IF(std::is_integral<Rep>::value)>
inline auto get_milliseconds(std::chrono::duration<Rep, Period> d)
    -> std::chrono::duration...
```

[↑ Back to docs](chrono_h_docs.md)

### `get_units`

```
template <typename Period>
FMT_CONSTEXPR inline auto get_units() -> const char* {
  if (std::is_same<Period, std::atto>::value) return "as";
```

[↑ Back to docs](chrono_h_docs.md)

### `giga`

```
  if (std::is_same<Period, std::mega>::value) return "Ms";
  if (std::is_same<Period, std::giga>::value) return "Gs";
  if (std::is_same<Period, std::...
```

[↑ Back to docs](chrono_h_docs.md)

### `github`

```
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe_duration_cast
//
```

[↑ Back to docs](chrono_h_docs.md)

### `given`

```
/**
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in local time. Unlike `std::localtime`, this function i...
```

[↑ Back to docs](chrono_h_docs.md)

### `gives`

```
  if (std::isnan(from.count())) {
    // nan in, gives nan out. easy.
    return To{std::numeric_limits<typename To::rep>::quiet_NaN()};
```

[↑ Back to docs](chrono_h_docs.md)

### `gmtime`

```
inline auto localtime_s(...) -> null<> { return null<>(); }
inline auto gmtime_r(...) -> null<> { return null<>(); }
inline auto gmtime_s(...) -> null...
```

[↑ Back to docs](chrono_h_docs.md)

### `gmtime_r`

```
inline auto localtime_s(...) -> null<> { return null<>(); }
inline auto gmtime_r(...) -> null<> { return null<>(); }
inline auto gmtime_s(...) -> null...
```

[↑ Back to docs](chrono_h_docs.md)

### `gmtime_s`

```
inline auto gmtime_r(...) -> null<> { return null<>(); }
inline auto gmtime_s(...) -> null<> { return null<>(); }

```

[↑ Back to docs](chrono_h_docs.md)


## H

### `Handler`

```
// Parses a put_time-like format string and invokes handler actions.
template <typename Char, typename Handler>
FMT_CONSTEXPR auto parse_chrono_format...
```

[↑ Back to docs](chrono_h_docs.md)

### `Hour`

```
      break;
    // Hour, minute, second:
    case 'H': handler.on_24_hour(numeric_system::standard, pad); break;
```

[↑ Back to docs](chrono_h_docs.md)

### `handle`

```
      using namespace fmt::detail;
      return handle(localtime_r(&time_, &tm_));
    }
```

[↑ Back to docs](chrono_h_docs.md)

### `handle_dynamic_spec`

```
    auto out = basic_appender<Char>(buf);
    detail::handle_dynamic_spec(specs.dynamic_width(), specs.width, width_ref_,
                            ...
```

[↑ Back to docs](chrono_h_docs.md)

### `handle_nan_inf`

```
  // returns true if nan or inf, writes to out.
  auto handle_nan_inf() -> bool {
    if (isfinite(val)) return false;
```

[↑ Back to docs](chrono_h_docs.md)

### `handler`

```

// Parses a put_time-like format string and invokes handler actions.
template <typename Char, typename Handler>
```

[↑ Back to docs](chrono_h_docs.md)

### `happen`

```
  // force conversion of From::rep -> IntermediateRep to be safe,
  // even if it will never happen be narrowing in this context.
  IntermediateRep co...
```

[↑ Back to docs](chrono_h_docs.md)

### `happy`

```

  // catch the only happy case
  if (std::isfinite(from)) {
```

[↑ Back to docs](chrono_h_docs.md)

### `has`

```

// It is defined here and not in ostream.h because the latter has expensive
// includes.
```

[↑ Back to docs](chrono_h_docs.md)

### `has_isfinite`

```
template <typename T,
          FMT_ENABLE_IF(std::is_integral<T>::value&& has_isfinite<T>::value)>
inline auto isfinite(T) -> bool {
```

[↑ Back to docs](chrono_h_docs.md)

### `has_locale_`

```
  };
  bool has_locale_ = false;

```

[↑ Back to docs](chrono_h_docs.md)

### `has_precision_integral`

```
struct chrono_format_checker : null_chrono_spec_handler<chrono_format_checker> {
  bool has_precision_integral = false;

```

[↑ Back to docs](chrono_h_docs.md)

### `has_timezone`

```
 private:
  bool has_timezone_ = false;

```

[↑ Back to docs](chrono_h_docs.md)

### `has_timezone_`

```
 private:
  bool has_timezone_ = false;

```

[↑ Back to docs](chrono_h_docs.md)

### `has_tm_gmtoff`

```
template <typename T, typename = void>
struct has_tm_gmtoff : std::false_type {};
template <typename T>
```

[↑ Back to docs](chrono_h_docs.md)

### `has_tm_zone`

```

template <typename T, typename = void> struct has_tm_zone : std::false_type {};
template <typename T>
```

[↑ Back to docs](chrono_h_docs.md)

### `have`

```
  // Convert each value to BCD.
  // We have x = a * 10 + b and we want to convert it to BCD y = a * 16 + b.
  // The difference is
```

[↑ Back to docs](chrono_h_docs.md)

### `hecto`

```
  if (std::is_same<Period, std::deca>::value) return "das";
  if (std::is_same<Period, std::hecto>::value) return "hs";
  if (std::is_same<Period, std...
```

[↑ Back to docs](chrono_h_docs.md)

### `here`

```

// It is defined here and not in ostream.h because the latter has expensive
// includes.
```

[↑ Back to docs](chrono_h_docs.md)

### `high`

```
  digits += (((digits * 205) >> 11) & 0x000f00000f00000f) * 6;
  // Put low nibbles to high bytes and high nibbles to low bytes.
  digits = ((digits &...
```

[↑ Back to docs](chrono_h_docs.md)

### `hold`

```
  // /Factor::den and convert it to To::rep, all this without
  // overflow/underflow. let's start by finding a suitable type that can hold
  // both ...
```

[↑ Back to docs](chrono_h_docs.md)

### `hour`

```
    // Hour, minute, second:
    case 'H': handler.on_24_hour(numeric_system::standard, pad); break;
    case 'I': handler.on_12_hour(numeric_system::...
```

[↑ Back to docs](chrono_h_docs.md)

### `hour12`

```

  auto tm_hour12() const noexcept -> int {
    auto h = tm_hour();
```

[↑ Back to docs](chrono_h_docs.md)

### `https`

```
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe_duration_cast
//
```

[↑ Back to docs](chrono_h_docs.md)


## I

### `INTEGRAL`

```
// leaves it unchanged (unlike std::make_unsigned).
template <typename T, bool INTEGRAL = std::is_integral<T>::value>
struct make_unsigned_or_unchange...
```

[↑ Back to docs](chrono_h_docs.md)

### `ISO_week_date`

```

  // Algorithm: https://en.wikipedia.org/wiki/ISO_week_date.
  auto iso_year_weeks(long long curr_year) const noexcept -> int {
```

[↑ Back to docs](chrono_h_docs.md)

### `Inf`

```
 * NaN                              | NaN
 * Inf                              | Inf
 * normal, fits in output           | converted (possibly lossy)
```

[↑ Back to docs](chrono_h_docs.md)

### `Int`

```
  // both To, From and Factor::num
  using IntermediateRep =
      typename std::common_type<typename From::rep, typename To::rep,
```

[↑ Back to docs](chrono_h_docs.md)

### `IntermediateRep`

```
  // both To, From and Factor::num
  using IntermediateRep =
      typename std::common_type<typename From::rep, typename To::rep,
```

[↑ Back to docs](chrono_h_docs.md)

### `idea`

```

  // the basic idea is that we need to convert from count() in the from type
  // to count() in the To type, by multiplying it with this:
```

[↑ Back to docs](chrono_h_docs.md)

### `ifdef`

```
// Check if std::chrono::utc_time is available.
#ifdef FMT_USE_UTC_TIME
// Use the provided definition.
```

[↑ Back to docs](chrono_h_docs.md)

### `ifndef`

```

#ifndef FMT_CHRONO_H_
#define FMT_CHRONO_H_
```

[↑ Back to docs](chrono_h_docs.md)

### `ignore_unused`

```
  }();
  ignore_unused(init);
}
```

[↑ Back to docs](chrono_h_docs.md)

### `ignored`

```
  FMT_PRAGMA_CLANG(diagnostic push)
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wdeprecated")
  auto& f = std::use_facet<std::codecvt<CodeUnit, char, std:...
```

[↑ Back to docs](chrono_h_docs.md)

### `imbue`

```
  auto&& os = std::basic_ostream<Char>(&format_buf);
  os.imbue(loc);
  const auto& facet = std::use_facet<std::time_put<Char>>(loc);
```

[↑ Back to docs](chrono_h_docs.md)

### `implementation`

```
 protected:
  // The put area is always empty. This makes the implementation simpler and has
  // the advantage that the streambuf and the buffer are ...
```

[↑ Back to docs](chrono_h_docs.md)

### `implemented`

```

  // These are not implemented because durations don't have date information.
  void on_abbr_weekday() {}
```

[↑ Back to docs](chrono_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <algorithm>
#  include <chrono>
```

[↑ Back to docs](chrono_h_docs.md)

### `includes`

```
// It is defined here and not in ostream.h because the latter has expensive
// includes.
template <typename StreamBuf> class formatbuf : public Stream...
```

[↑ Back to docs](chrono_h_docs.md)

### `inclusion`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `inconsistent`

```

  // POSIX and the C Standard are unclear or inconsistent about what %C and %y
  // do if the year is negative or exceeds 9999. Use the convention th...
```

[↑ Back to docs](chrono_h_docs.md)

### `inf`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](chrono_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](chrono_h_docs.md)

### `init`

```
#  include <chrono>
#  include <cmath>    // std::isfinite
#  include <cstring>  // std::memcpy
```

[↑ Back to docs](chrono_h_docs.md)

### `inline`

```
template <typename T = void> struct null {};
inline auto localtime_r FMT_NOMACRO(...) -> null<> { return null<>(); }
inline auto localtime_s(...) -> n...
```

[↑ Back to docs](chrono_h_docs.md)

### `input`

```
 *
 * input                            |    output
 * ---------------------------------|---------------
```

[↑ Back to docs](chrono_h_docs.md)

### `insert`

```
  auto usep = static_cast<unsigned long long>(sep);
  // Add ASCII '0' to each digit byte and insert separators.
  digits |= 0x3030003030003030 | (use...
```

[↑ Back to docs](chrono_h_docs.md)

### `instantiate`

```

// Base case that doesn't instantiate any more templates
// in order to avoid overflow.
```

[↑ Back to docs](chrono_h_docs.md)

### `instead`

```
  standard,
  // Alternative numeric system, e.g. 十二 instead of 12 in ja_JP locale.
  alternative
```

[↑ Back to docs](chrono_h_docs.md)

### `int`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `int_type`

```
  using streamsize = decltype(std::declval<StreamBuf>().sputn(nullptr, 0));
  using int_type = typename StreamBuf::int_type;
  using traits_type = typ...
```

[↑ Back to docs](chrono_h_docs.md)

### `int_value`

```
inline auto to_nonnegative_int(T value, Int upper) -> Int {
  auto int_value = static_cast<Int>(value);
  if (int_value < 0 || value > static_cast<T>(...
```

[↑ Back to docs](chrono_h_docs.md)

### `integer`

```
  using T = std::numeric_limits<To>;
  static_assert(F::is_integer, "From must be integral");
  static_assert(T::is_integer, "To must be integral");
```

[↑ Back to docs](chrono_h_docs.md)

### `integral`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `intmax_t`

```
  if (detail::const_check(Factor::den != 1)) {
    using common_t = typename std::common_type<IntermediateRep, intmax_t>::type;
    count /= static_ca...
```

[↑ Back to docs](chrono_h_docs.md)

### `into`

```
  // the advantage that the streambuf and the buffer are always in sync and
  // sputc never writes into uninitialized memory. A disadvantage is that ...
```

[↑ Back to docs](chrono_h_docs.md)

### `invalid`

```
  if (begin == end || *begin == '}') return begin;
  if (*begin != '%') FMT_THROW(format_error("invalid format"));
  auto ptr = begin;
```

[↑ Back to docs](chrono_h_docs.md)

### `invokes`

```

// Parses a put_time-like format string and invokes handler actions.
template <typename Char, typename Handler>
```

[↑ Back to docs](chrono_h_docs.md)

### `is`

```
#  include <chrono>
#  include <cmath>    // std::isfinite
#  include <cstring>  // std::memcpy
```

[↑ Back to docs](chrono_h_docs.md)

### `is_big_endian`

```
  constexpr const size_t len = 8;
  if (const_check(is_big_endian())) {
    char tmp[len];
```

[↑ Back to docs](chrono_h_docs.md)

### `is_classic_`

```
  const std::locale& loc_;
  bool is_classic_;
  OutputIt out_;
```

[↑ Back to docs](chrono_h_docs.md)

### `is_floating_point`

```
  using T = std::numeric_limits<To>;
  static_assert(std::is_floating_point<From>::value, "From must be floating");
  static_assert(std::is_floating_p...
```

[↑ Back to docs](chrono_h_docs.md)

### `is_integer`

```
  using T = std::numeric_limits<To>;
  static_assert(F::is_integer, "From must be integral");
  static_assert(T::is_integer, "To must be integral");
```

[↑ Back to docs](chrono_h_docs.md)

### `is_integral`

```
using is_similar_arithmetic_type =
    bool_constant<(std::is_integral<T>::value && std::is_integral<U>::value) ||
                  (std::is_floating...
```

[↑ Back to docs](chrono_h_docs.md)

### `is_negative`

```
    // From may be negative, not allowed!
    if (fmt::detail::is_negative(from)) {
      ec = 1;
```

[↑ Back to docs](chrono_h_docs.md)

### `is_same`

```
template <typename To, typename From,
          FMT_ENABLE_IF(!std::is_same<From, To>::value &&
                        std::numeric_limits<From>::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `is_signed`

```
          FMT_ENABLE_IF(!std::is_same<From, To>::value &&
                        std::numeric_limits<From>::is_signed ==
                            ...
```

[↑ Back to docs](chrono_h_docs.md)

### `is_similar_arithmetic_type`

```
template <typename T, typename U>
using is_similar_arithmetic_type =
    bool_constant<(std::is_integral<T>::value && std::is_integral<U>::value) ||
```

[↑ Back to docs](chrono_h_docs.md)

### `is_unsigned`

```
    const auto min = (std::numeric_limits<common_rep>::min)() / factor::num;
    if (const_check(!std::is_unsigned<common_rep>::value) && count < min)...
```

[↑ Back to docs](chrono_h_docs.md)

### `isfinite`

```
#  include <chrono>
#  include <cmath>    // std::isfinite
#  include <cstring>  // std::memcpy
```

[↑ Back to docs](chrono_h_docs.md)

### `isinf`

```
  // +-inf should be preserved.
  if (std::isinf(from.count())) {
    return To{from.count()};
```

[↑ Back to docs](chrono_h_docs.md)

### `isnan`

```
  ec = 0;
  if (std::isnan(from.count())) {
    // nan in, gives nan out. easy.
```

[↑ Back to docs](chrono_h_docs.md)

### `iso_week_num`

```
  }
  auto iso_week_num(int tm_yday, int tm_wday) const noexcept -> int {
    return (tm_yday + 11 - (tm_wday == 0 ? days_per_week : tm_wday)) /
```

[↑ Back to docs](chrono_h_docs.md)

### `iso_year_weeks`

```
  // Algorithm: https://en.wikipedia.org/wiki/ISO_week_date.
  auto iso_year_weeks(long long curr_year) const noexcept -> int {
    auto prev_year = c...
```

[↑ Back to docs](chrono_h_docs.md)

### `iterator`

```
#  include <ctime>
#  include <iterator>
#  include <locale>
```

[↑ Back to docs](chrono_h_docs.md)

### `its`

```
#  include <ostream>
#  include <type_traits>
#endif
```

[↑ Back to docs](chrono_h_docs.md)


## J

### `Jan`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `January`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `Jul`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `July`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `Jun`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `June`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `johnnylee`

```
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsigned-integer-to-time-string/.
inline void write_digit2_separated(c...
```

[↑ Back to docs](chrono_h_docs.md)


## K

### `kilo`

```
  if (std::is_same<Period, std::hecto>::value) return "hs";
  if (std::is_same<Period, std::kilo>::value) return "ks";
  if (std::is_same<Period, std:...
```

[↑ Back to docs](chrono_h_docs.md)


## L

### `LocalTime`

```
struct time_zone {
  template <typename Duration, typename LocalTime>
  auto to_sys(LocalTime) -> sys_time<Duration> {
```

[↑ Back to docs](chrono_h_docs.md)

### `Lossless`

```
  }
  return static_cast<To>(from);  // Lossless conversion.
}
```

[↑ Back to docs](chrono_h_docs.md)

### `latter`

```

// It is defined here and not in ostream.h because the latter has expensive
// includes.
```

[↑ Back to docs](chrono_h_docs.md)

### `leading`

```

  int leading_zeroes = (std::max)(0, num_fractional_digits - num_digits);
  if (precision < 0) {
```

[↑ Back to docs](chrono_h_docs.md)

### `leading_zeroes`

```

  int leading_zeroes = (std::max)(0, num_fractional_digits - num_digits);
  if (precision < 0) {
```

[↑ Back to docs](chrono_h_docs.md)

### `least`

```
  // concatenated with %y yields the same output as %Y, and that %Y contains at
  // least 4 characters, with more only if necessary.
  auto split_yea...
```

[↑ Back to docs](chrono_h_docs.md)

### `leaves`

```
// If T is an integral type, maps T to its unsigned counterpart, otherwise
// leaves it unchanged (unlike std::make_unsigned).
template <typename T, b...
```

[↑ Back to docs](chrono_h_docs.md)

### `len`

```
/**
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in local time. Unlike `std::localtime`, this function i...
```

[↑ Back to docs](chrono_h_docs.md)

### `let`

```
  // /Factor::den and convert it to To::rep, all this without
  // overflow/underflow. let's start by finding a suitable type that can hold
  // both ...
```

[↑ Back to docs](chrono_h_docs.md)

### `library`

```
// Formatting library for C++ - chrono support
//
```

[↑ Back to docs](chrono_h_docs.md)

### `libstdc`

```
     (!defined(_GLIBCXX_USE_DUAL_ABI) || _GLIBCXX_USE_DUAL_ABI == 0))
    // The _GLIBCXX_USE_DUAL_ABI macro is always defined in libstdc++ from gcc-5...
```

[↑ Back to docs](chrono_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](chrono_h_docs.md)

### `like`

```

  // the conversion is like this: multiply from.count() with Factor::num
  // /Factor::den and convert it to To::rep, all this without
```

[↑ Back to docs](chrono_h_docs.md)

### `linkage`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `loc`

```
#  include <iterator>
#  include <locale>
#  include <ostream>
```

[↑ Back to docs](chrono_h_docs.md)

### `loc_`

```
    case 'c': handler.on_datetime(numeric_system::standard); break;
    case 'x': handler.on_loc_date(numeric_system::standard); break;
    case 'X': ...
```

[↑ Back to docs](chrono_h_docs.md)

### `loc_ref`

```

    auto loc_ref = specs.localized() ? ctx.locale() : detail::locale_ref();
    detail::get_locale loc(static_cast<bool>(loc_ref), loc_ref);
```

[↑ Back to docs](chrono_h_docs.md)

### `local`

```
#  include <iterator>
#  include <locale>
#  include <ostream>
```

[↑ Back to docs](chrono_h_docs.md)

### `local_t`

```

// Check if std::chrono::local_time is available.
#ifdef FMT_USE_LOCAL_TIME
```

[↑ Back to docs](chrono_h_docs.md)

### `local_time`

```

// Check if std::chrono::local_time is available.
#ifdef FMT_USE_LOCAL_TIME
```

[↑ Back to docs](chrono_h_docs.md)

### `locale`

```
#  include <iterator>
#  include <locale>
#  include <ostream>
```

[↑ Back to docs](chrono_h_docs.md)

### `locale_`

```
  union {
    std::locale locale_;
  };
```

[↑ Back to docs](chrono_h_docs.md)

### `locale_ref`

```
 public:
  inline get_locale(bool localized, locale_ref loc) : has_locale_(localized) {
    if (localized)
```

[↑ Back to docs](chrono_h_docs.md)

### `localized`

```

  void format_localized(char format, char modifier = 0) {
    out_ = write<Char>(out_, tm_, loc_, format, modifier);
```

[↑ Back to docs](chrono_h_docs.md)

### `localtime`

```
template <typename T = void> struct null {};
inline auto localtime_r FMT_NOMACRO(...) -> null<> { return null<>(); }
inline auto localtime_s(...) -> n...
```

[↑ Back to docs](chrono_h_docs.md)

### `localtime_r`

```
template <typename T = void> struct null {};
inline auto localtime_r FMT_NOMACRO(...) -> null<> { return null<>(); }
inline auto localtime_s(...) -> n...
```

[↑ Back to docs](chrono_h_docs.md)

### `localtime_s`

```
inline auto localtime_r FMT_NOMACRO(...) -> null<> { return null<>(); }
inline auto localtime_s(...) -> null<> { return null<>(); }
inline auto gmtime...
```

[↑ Back to docs](chrono_h_docs.md)

### `long`

```
                                   unsigned c, char sep) {
  unsigned long long digits =
      a | (b << 24) | (static_cast<unsigned long long>(c) << ...
```

[↑ Back to docs](chrono_h_docs.md)

### `loss`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `lossless_integral_conversion`

```
                            std::numeric_limits<To>::is_signed)>
FMT_CONSTEXPR auto lossless_integral_conversion(const From from, int& ec)
    -> To {
```

[↑ Back to docs](chrono_h_docs.md)

### `lossy`

```
 * Inf                              | Inf
 * normal, fits in output           | converted (possibly lossy)
 * normal, does not fit in output   | ec is...
```

[↑ Back to docs](chrono_h_docs.md)


## M

### `MSVC`

```
  if (const_check(detail::use_utf8) && loc != get_classic_locale()) {
    // char16_t and char32_t codecvts are broken in MSVC (linkage errors) and
  ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Mar`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `March`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `May`

```
  static constexpr const char* full_name_list[] = {
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August"...
```

[↑ Back to docs](chrono_h_docs.md)

### `Mixed`

```
auto duration_cast(std::chrono::duration<FromRep, FromPeriod> from) -> To {
  // Mixed integer <-> float cast is not supported by safe_duration_cast.
...
```

[↑ Back to docs](chrono_h_docs.md)

### `Mon`

```
    case 'u': handler.on_dec1_weekday(numeric_system::standard); break;
    // Month:
    case 'b':
```

[↑ Back to docs](chrono_h_docs.md)

### `Monday`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)

### `Month`

```
    case 'u': handler.on_dec1_weekday(numeric_system::standard); break;
    // Month:
    case 'b':
```

[↑ Back to docs](chrono_h_docs.md)

### `Multiply`

```

  // Multiply from.count() by factor and check for overflow.
  if (const_check(factor::num != 1)) {
```

[↑ Back to docs](chrono_h_docs.md)


## N

### `NaN`

```
 * ---------------------------------|---------------
 * NaN                              | NaN
 * Inf                              | Inf
```

[↑ Back to docs](chrono_h_docs.md)

### `Nov`

```
// Writes two-digit numbers a, b and c separated by sep to buf.
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsign...
```

[↑ Back to docs](chrono_h_docs.md)

### `November`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `Novikov`

```
// Writes two-digit numbers a, b and c separated by sep to buf.
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsign...
```

[↑ Back to docs](chrono_h_docs.md)

### `Num`

```
// microseconds precision.
template <long long Num, long long Den, int N = 0,
          bool Enabled = (N < 19) && (Num <= max_value<long long>() / 10...
```

[↑ Back to docs](chrono_h_docs.md)


## O

### `Oct`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `October`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `Other`

```
    case 'S': handler.on_second(numeric_system::standard, pad); break;
    // Other:
    case 'c': handler.on_datetime(numeric_system::standard); brea...
```

[↑ Back to docs](chrono_h_docs.md)

### `OutputIt`

```

template <typename OutputIt>
auto write_encoded_tm_str(OutputIt out, string_view in, const std::locale& loc)
```

[↑ Back to docs](chrono_h_docs.md)


## P

### `POSIX`

```

  // POSIX and the C Standard are unclear or inconsistent about what %C and %y
  // do if the year is negative or exceeds 9999. Use the convention th...
```

[↑ Back to docs](chrono_h_docs.md)

### `Pad`

```
enum class pad_type {
  // Pad a numeric result string with zeros (the default).
  zero,
```

[↑ Back to docs](chrono_h_docs.md)

### `Parses`

```

// Parses a put_time-like format string and invokes handler actions.
template <typename Char, typename Handler>
```

[↑ Back to docs](chrono_h_docs.md)

### `Paul`

```
//
// Copyright Paul Dreik 2019
namespace safe_duration_cast {
```

[↑ Back to docs](chrono_h_docs.md)

### `Pavel`

```
// Writes two-digit numbers a, b and c separated by sep to buf.
// The method by Pavel Novikov based on
// https://johnnylee-sde.github.io/Fast-unsign...
```

[↑ Back to docs](chrono_h_docs.md)

### `Period`

```
/// Safe duration_cast between floating point durations
template <typename To, typename FromRep, typename FromPeriod,
          FMT_ENABLE_IF(std::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `Prevents`

```

// Prevents expansion of a preceding token as a function-style macro.
// Usage: f FMT_NOMACRO()
```

[↑ Back to docs](chrono_h_docs.md)

### `Put`

```
  digits += (((digits * 205) >> 11) & 0x000f00000f00000f) * 6;
  // Put low nibbles to high bytes and high nibbles to low bytes.
  digits = ((digits &...
```

[↑ Back to docs](chrono_h_docs.md)


## R

### `Remove`

```
          if (buf.size() > 1) {
            // Remove the leading "0", write something like ".123".
            out_ = copy<Char>(buf.begin() + 1, buf...
```

[↑ Back to docs](chrono_h_docs.md)

### `Rep`

```
/// Safe duration_cast between floating point durations
template <typename To, typename FromRep, typename FromPeriod,
          FMT_ENABLE_IF(std::is_...
```

[↑ Back to docs](chrono_h_docs.md)

### `Replace`

```
                                      detail::tm_format_checker(has_timezone));
    // Replace the default format string only if the new spec is not e...
```

[↑ Back to docs](chrono_h_docs.md)

### `Reversed`

```

// DEPRECATED! Reversed order of template parameters.
template <typename Char, typename Duration>
```

[↑ Back to docs](chrono_h_docs.md)


## S

### `Safe`

```

/// Safe duration_cast between floating point durations
template <typename To, typename FromRep, typename FromPeriod,
```

[↑ Back to docs](chrono_h_docs.md)

### `Sat`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Saturday`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `See`

```
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe_duration_cast
//
```

[↑ Back to docs](chrono_h_docs.md)

### `Sep`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `September`

```
      "January", "February", "March",     "April",   "May",      "June",
      "July",    "August",   "September", "October", "November", "December"};...
```

[↑ Back to docs](chrono_h_docs.md)

### `Standard`

```
#else
  // Standard duration cast, may overflow.
  return std::chrono::duration_cast<To>(from);
```

[↑ Back to docs](chrono_h_docs.md)

### `StreamBuf`

```
// includes.
template <typename StreamBuf> class formatbuf : public StreamBuf {
 private:
```

[↑ Back to docs](chrono_h_docs.md)

### `Sun`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)

### `Sunday`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)


## T

### `T`

```

#ifndef FMT_CHRONO_H_
#define FMT_CHRONO_H_
```

[↑ Back to docs](chrono_h_docs.md)

### `The`

```
 protected:
  // The put area is always empty. This makes the implementation simpler and has
  // the advantage that the streambuf and the buffer are ...
```

[↑ Back to docs](chrono_h_docs.md)

### `There`

```
  // sputc never writes into uninitialized memory. A disadvantage is that each
  // call to sputc always results in a (virtual) call to overflow. Ther...
```

[↑ Back to docs](chrono_h_docs.md)

### `These`

```

  // These apply to chrono durations but not tm.
  void on_duration_value() {}
```

[↑ Back to docs](chrono_h_docs.md)

### `This`

```
// behaviour or erroneous results.
// This is a stripped down version of duration_cast, for inclusion in fmt.
// See https://github.com/pauldreik/safe...
```

[↑ Back to docs](chrono_h_docs.md)

### `Throwing`

```
#if FMT_SAFE_DURATION_CAST
  // Throwing version of safe_duration_cast is only available for
  // integer to integer or float to float casts.
```

[↑ Back to docs](chrono_h_docs.md)

### `Thu`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Thursday`

```
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
  return wday >= 0 && wday <= 6 ? full_name_list[wday] : ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Time`

```
struct time_zone {
  template <typename Duration, typename LocalTime>
  auto to_sys(LocalTime) -> sys_time<Duration> {
```

[↑ Back to docs](chrono_h_docs.md)

### `ToRep`

```
  // convert to the to type, safely
  using ToRep = typename To::rep;

```

[↑ Back to docs](chrono_h_docs.md)

### `Too`

```
  dispatcher lt(time);
  // Too big time values may be unsupported.
  if (!lt.run()) FMT_THROW(format_error("time_t value out of range"));
```

[↑ Back to docs](chrono_h_docs.md)

### `Tue`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)

### `Tuesday`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)


## U

### `UTC`

```
// Check if std::chrono::utc_time is available.
#ifdef FMT_USE_UTC_TIME
// Use the provided definition.
```

[↑ Back to docs](chrono_h_docs.md)

### `UTF`

```
    write_codecvt(unit, in, loc);
    // In UTF-8 is used one to four one-byte code units.
    auto u =
```

[↑ Back to docs](chrono_h_docs.md)

### `Universal`

```
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in Coordinated Universal Time (UTC). Unlike `std::gmtime`, ...
```

[↑ Back to docs](chrono_h_docs.md)

### `Unlike`

```
 * Converts given time since epoch as `std::time_t` value into calendar time,
 * expressed in local time. Unlike `std::localtime`, this function is
 *...
```

[↑ Back to docs](chrono_h_docs.md)

### `Usage`

```
// Prevents expansion of a preceding token as a function-style macro.
// Usage: f FMT_NOMACRO()
#define FMT_NOMACRO
```

[↑ Back to docs](chrono_h_docs.md)

### `Use`

```
#ifdef FMT_USE_UTC_TIME
// Use the provided definition.
#elif defined(__cpp_lib_chrono)
```

[↑ Back to docs](chrono_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](chrono_h_docs.md)


## W

### `Wdeprecated`

```
  FMT_PRAGMA_CLANG(diagnostic push)
  FMT_PRAGMA_CLANG(diagnostic ignored "-Wdeprecated")
  auto& f = std::use_facet<std::codecvt<CodeUnit, char, std:...
```

[↑ Back to docs](chrono_h_docs.md)

### `Wed`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)

### `Wednesday`

```
  static constexpr const char* full_name_list[] = {
      "Sunday",   "Monday", "Tuesday", "Wednesday",
      "Thursday", "Friday", "Saturday"};
```

[↑ Back to docs](chrono_h_docs.md)

### `Writes`

```

// Writes two-digit numbers a, b and c separated by sep to buf.
// The method by Pavel Novikov based on
```

[↑ Back to docs](chrono_h_docs.md)


## Y

### `Year`

```
    }
    // Year:
    case 'Y': handler.on_year(numeric_system::standard, pad); break;
```

[↑ Back to docs](chrono_h_docs.md)


## Z

### `Zero`

```
      if (year >= -99 && year < 0) {
        // Zero upper on negative year.
        *out_++ = '-';
```

[↑ Back to docs](chrono_h_docs.md)

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](chrono_h_docs.md)


## _

### `_tzset`

```

template <typename... T> void _tzset(T...) {}
}  // namespace tz
```

[↑ Back to docs](chrono_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
