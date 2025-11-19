# Keywords Index: pattern_formatter-inl.h

**Source:** `third_party/spdlog/include/spdlog/pattern_formatter-inl.h`
**Total Keywords:** 481

---


## A

### `A_formatter`

```
template <typename ScopedPadder>
class A_formatter : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Abbreviated`

```

// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Advance`

```
// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
/...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Apr`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `April`

```
// Full month name
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                   ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Aug`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `August`

```
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `a_formatter`

```
template <typename ScopedPadder>
class a_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `add`

```

class scoped_padder {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `add_ch`

```

    void add_ch(char ch) { str_ += ch; }
    void format(const details::log_msg &, const std::tm &, memory_buf_t &dest) override {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `aggregate`

```

// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `aggregate_formatter`

```
// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `algorithm`

```

#include <algorithm>
#include <array>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ampm`

```

static const char *ampm(const tm &t) { return t.tm_hour >= 12 ? "PM" : "AM"; }

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `and`

```

// Date and time representation (Thu Aug 23 15:35:46 2014)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `any`

```
// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
/...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `appears`

```

        default:  // Unknown flag appears as is
            auto unknown_flag = details::make_unique<details::aggregate_formatter>();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `append`

```
///////////////////////////////////////////////////////////////////////
// name & level pattern appender
/////////////////////////////////////////////...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `append_int`

```
        dest.push_back(' ');
        fmt_helper::append_int(tm_time.tm_mday, dest);
        dest.push_back(' ');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `append_string_view`

```
    void pad_it(long count) {
        fmt_helper::append_string_view(string_view_t(spaces_.data(), static_cast<size_t>(count)),
                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `appender`

```
///////////////////////////////////////////////////////////////////////
// name & level pattern appender
/////////////////////////////////////////////...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `appenders`

```
///////////////////////////////////////////////////////////////////////
// Date time pattern appenders
///////////////////////////////////////////////...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `array`

```
#include <algorithm>
#include <array>
#include <cctype>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `auto`

```
        } else if (padinfo_.side_ == padding_info::pad_side::center) {
            auto half_pad = remaining_pad_ / 2;
            auto reminder = rem...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## B

### `B_formatter`

```
template <typename ScopedPadder>
class B_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `b_formatter`

```
template <typename ScopedPadder>
class b_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `base`

```
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::l...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `based`

```
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::l...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `basename`

```
#endif                               // _MSC_VER
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + nu...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `been`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `begin`

```
        } else {
            const std::reverse_iterator<const char *> begin(filename + std::strlen(filename));
            const std::reverse_iterato...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `bool`

```
        auto total_minutes = get_cached_offset(msg, tm_time);
        bool is_negative = total_minutes < 0;
        if (is_negative) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `branch`

```
        // if the size is 2 (1 character + null terminator) we can use the more efficient strrchr
        // the branch will be elided by optimization...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `break`

```
            need_localtime_ = true;
            break;

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `built`

```

    // process built-in flags
    switch (flag) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## C

### `C_formatter`

```
template <typename ScopedPadder>
class C_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Class`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Context`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Current`

```

// Current pid
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `c_formatter`

```
template <typename ScopedPadder>
class c_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cache`

```

        auto total_minutes = get_cached_offset(msg, tm_time);
        bool is_negative = total_minutes < 0;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cache_timestamp_`

```

        if (cache_timestamp_ != secs || cached_datetime_.size() == 0) {
            cached_datetime_.clear();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cached_datetime_`

```

        if (cache_timestamp_ != secs || cached_datetime_.size() == 0) {
            cached_datetime_.clear();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cached_tm_`

```
      custom_handlers_(std::move(custom_user_flags)) {
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
    compile_pattern_(pattern_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `calc`

```
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::l...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `can`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `case`

```
    switch (flag) {
        case ('+'):  // default formatter
            formatters_.push_back(details::make_unique<details::full_formatter>(padding)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cctype`

```
#include <array>
#include <cctype>
#include <chrono>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `center`

```
            remaining_pad_ = 0;
        } else if (padinfo_.side_ == padding_info::pad_side::center) {
            auto half_pad = remaining_pad_ / 2;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ch_`

```

class ch_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ch_formatter`

```

class ch_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `char`

```

static const char *ampm(const tm &t) { return t.tm_hour >= 12 ? "PM" : "AM"; }

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `char_traits`

```
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::length(msg.source.filename) +
     ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `character`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `chars`

```

// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `chrono`

```
#include <cctype>
#include <chrono>
#include <cstring>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `class`

```

class scoped_padder {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `clear`

```
        if (cache_timestamp_ != secs || cached_datetime_.size() == 0) {
            cached_datetime_.clear();
            cached_datetime_.push_back('...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `clock`

```

// 12 hour clock 02:55:02 pm
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `clone`

```

SPDLOG_INLINE std::unique_ptr<formatter> pattern_formatter::clone() const {
    custom_flags cloned_custom_formatters;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cloned`

```
SPDLOG_INLINE std::unique_ptr<formatter> pattern_formatter::clone() const {
    custom_flags cloned_custom_formatters;
    for (auto &it : custom_hand...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cloned_custom_formatters`

```
SPDLOG_INLINE std::unique_ptr<formatter> pattern_formatter::clone() const {
    custom_flags cloned_custom_formatters;
    for (auto &it : custom_hand...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `color`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `color_range_end`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        msg.color_range_end = dest.size();
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `color_range_start`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        msg.color_range_start = dest.size();
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `color_start_formatter`

```
// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `color_stop_formatter`

```

class color_stop_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `colored`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `compile_pattern_`

```
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
    compile_pattern_(pattern_);
}
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `consider`

```
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
#endif                               // _MSC_V...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `const`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `const_iterator`

```
SPDLOG_INLINE details::padding_info pattern_formatter::handle_padspec_(
    std::string::const_iterator &it, std::string::const_iterator end) {
    us...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `constexpr`

```
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
#endif                               // _MSC_V...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `content_size`

```
            const auto &value = pair.second;
            size_t content_size = key.size() + value.size() + 1;  // 1 for ':'

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `count`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `count_digits`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `cstring`

```
#include <chrono>
#include <cstring>
#include <ctime>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ctime`

```
#include <cstring>
#include <ctime>
#include <iterator>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `custom`

```
                                                   std::string eol,
                                                   custom_flags custom_user_flags)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `custom_flags`

```
                                                   std::string eol,
                                                   custom_flags custom_user_flags)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `custom_handler`

```
      last_log_secs_(0),
      custom_handlers_(std::move(custom_user_flags)) {
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `custom_handlers_`

```
      last_log_secs_(0),
      custom_handlers_(std::move(custom_user_flags)) {
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `custom_user_flags`

```
                                                   std::string eol,
                                                   custom_flags custom_user_flags)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## D

### `D_formatter`

```
template <typename ScopedPadder>
class D_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Date`

```
///////////////////////////////////////////////////////////////////////
// Date time pattern appenders
///////////////////////////////////////////////...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Dec`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `December`

```
                                                       "May", "June", "July", "August", "September",
                                                 ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Diagnostic`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `DurationUnits`

```
public:
    using DurationUnits = Units;

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `d_formatter`

```
template <typename ScopedPadder>
class d_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `data`

```
    void pad_it(long count) {
        fmt_helper::append_string_view(string_view_t(spaces_.data(), static_cast<size_t>(count)),
                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `date`

```

// Short MM/DD/YY date, equivalent to %m/%d/%y 08/23/01
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `datetime`

```

        if (cache_timestamp_ != secs || cached_datetime_.size() == 0) {
            cached_datetime_.clear();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `day`

```

// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `days`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `default`

```

    z_formatter() = default;
    z_formatter(const z_formatter &) = delete;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `defined`

```
    cloned->need_localtime(need_localtime_);
#if defined(__GNUC__) && __GNUC__ < 5
    return std::move(cloned);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `delete`

```
    z_formatter() = default;
    z_formatter(const z_formatter &) = delete;
    z_formatter &operator=(const z_formatter &) = delete;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `delta`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        auto delta = (std::max)(msg.time - last_message_t...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `delta_count`

```
        last_message_time_ = msg.time;
        auto delta_count = static_cast<size_t>(delta_units.count());
        auto n_digits = static_cast<size_t...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `delta_units`

```
        auto delta = (std::max)(msg.time - last_message_time_, log_clock::duration::zero());
        auto delta_units = std::chrono::duration_cast<Dur...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `dest`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `dest_`

```
        : padinfo_(padinfo),
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `details`

```

#include <spdlog/details/fmt_helper.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `digit`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `digits`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `directory`

```

        case ('s'):  // short source filename - without directory name
            formatters_.push_back(
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `disable`

```
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
#endif                               // _MSC_V...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `display`

```

// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `displayed`

```
            }
        } else  // chars not following the % sign should be displayed as is
        {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `duration`

```
        ScopedPadder p(field_size, padinfo_, dest);
        auto duration = msg.time.time_since_epoch();
        auto seconds = std::chrono::duration_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `duration_cast`

```
        auto duration = msg.time.time_since_epoch();
        auto seconds = std::chrono::duration_cast<std::chrono::seconds>(duration).count();
      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## E

### `E_formatter`

```
template <typename ScopedPadder>
class E_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Example`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Extract`

```

// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `e_formatter`

```
template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `efficient`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `elapsed`

```

// print elapsed time since last message
template <typename ScopedPadder, typename Units>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `elapsed_formatter`

```
template <typename ScopedPadder, typename Units>
class elapsed_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `elided`

```
        // if the size is 2 (1 character + null terminator) we can use the more efficient strrchr
        // the branch will be elided by optimization...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `else`

```
            remaining_pad_ = 0;
        } else if (padinfo_.side_ == padding_info::pad_side::center) {
            auto half_pad = remaining_pad_ / 2;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `empty`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        if (msg.source.empty()) {
            ScopedPadde...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `enabled`

```
        size_t text_size;
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `end`

```
    #include <spdlog/pattern_formatter.h>
#endif

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `endif`

```
    #include <spdlog/pattern_formatter.h>
#endif

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `eol`

```
                                                   pattern_time_type time_type,
                                                   std::string eol,
  ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `eol_`

```
    : pattern_(std::move(pattern)),
      eol_(std::move(eol)),
      pattern_time_type_(time_type),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `epoch`

```

// seconds since epoch
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `equivalent`

```

// Short MM/DD/YY date, equivalent to %m/%d/%y 08/23/01
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `every`

```
    int get_cached_offset(const log_msg &msg, const std::tm &tm_time) {
        // refresh every 10 seconds
        if (msg.time - last_update_ >= std...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `exists`

```

        // append logger name if exists
        if (msg.logger_name.size() > 0) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `expect`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `explicit`

```
public:
    explicit name_formatter(padding_info padinfo)
        : flag_formatter(padinfo) {}
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## F

### `F_formatter`

```
template <typename ScopedPadder>
class F_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Feb`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `February`

```
// Full month name
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                   ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Fri`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Friday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Full`

```

// Full weekday name
static std::array<const char *, 7> full_days{
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `f_formatter`

```
template <typename ScopedPadder>
class f_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `false`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `far`

```
        if (*it == '%') {
            if (user_chars)  // append user chars found so far
            {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `field_size`

```
    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        const size_t field_size = 24;
        ScopedP...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `field_value`

```
    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        string_view_t field_value{days[static_cast<si...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `filename`

```
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::l...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `filenumber`

```

        case ('@'):  // source location (filename:filenumber)
            formatters_.push_back(
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `final`

```
template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `find`

```

            const auto it = std::find_first_of(begin, end, std::begin(os::folder_seps),
                                               std::end(os::f...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `find_first_of`

```

            const auto it = std::find_first_of(begin, end, std::begin(os::folder_seps),
                                               std::end(os::f...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `first`

```

            const auto it = std::find_first_of(begin, end, std::begin(os::folder_seps),
                                               std::end(os::f...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `fix`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `flag`

```
template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `flag_formatter`

```
template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `flags`

```
                                                   std::string eol,
                                                   custom_flags custom_user_flags)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `fmt`

```

#include <spdlog/details/fmt_helper.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `fmt_helper`

```

#include <spdlog/details/fmt_helper.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `folder_seps`

```
        // the branch will be elided by optimizations
        if (sizeof(os::folder_seps) == 2) {
            const char *rv = std::strrchr(filename, ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `following`

```
            }
        } else  // chars not following the % sign should be displayed as is
        {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `for`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `form`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `format`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `format_mdc`

```
        } else {
            format_mdc(mdc_map, dest);
        }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `formatter`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `formatters_`

```
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
    formatters_.push_back(details::make_unique<details::full_formatter>(details::padding_info{}))...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `formatting`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `found`

```
// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
/...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `from`

```

// ISO 8601 offset from UTC in timezone (+-HH:MM)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `full`

```
// Full weekday name
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}}...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `full_days`

```
// Full weekday name
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}}...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `full_formatter`

```
// pattern: [%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v
class full_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `full_months`

```
// Full month name
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                   ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `funcname`

```

// print source funcname
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `get_cached_offset`

```

        auto total_minutes = get_cached_offset(msg, tm_time);
        bool is_negative = total_minutes < 0;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `get_context`

```
    void format(const details::log_msg &, const std::tm &, memory_buf_t &dest) override {
        auto &mdc_map = mdc::get_context();
        if (mdc_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `get_time_`

```
        if (secs != last_log_secs_) {
            cached_tm_ = get_time_(msg);
            last_log_secs_ = secs;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `given`

```

// use by default full formatter for if pattern is not given
SPDLOG_INLINE pattern_formatter::pattern_formatter(pattern_time_type time_type, std::str...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `gmtime`

```
    }
    return details::os::gmtime(log_clock::to_time_t(msg.time));
}
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## H

### `H_formatter`

```
template <typename ScopedPadder>
class H_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `half_pad`

```
        } else if (padinfo_.side_ == padding_info::pad_side::center) {
            auto half_pad = remaining_pad_ / 2;
            auto reminder = rem...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `handle_flag_`

```
template <typename Padder>
SPDLOG_INLINE void pattern_formatter::handle_flag_(char flag, details::padding_info padding) {
    // process custom flags
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `handle_padspec_`

```
// Return padding.
SPDLOG_INLINE details::padding_info pattern_formatter::handle_padspec_(
    std::string::const_iterator &it, std::string::const_ite...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `have`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `here`

```
    if (it == end || !std::isdigit(static_cast<unsigned char>(*it))) {
        return padding_info{};  // no padding if no digit found here
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `hour`

```

static const char *ampm(const tm &t) { return t.tm_hour >= 12 ? "PM" : "AM"; }

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `hours`

```

// hours in 24 format 0-23
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## I

### `ISO`

```

// ISO 8601 time format (HH:MM:SS), equivalent to %H:%M:%S
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `I_formatter`

```
template <typename ScopedPadder>
class I_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ifdef`

```

#ifdef _MSC_VER
    #pragma warning(push)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `info`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `instead`

```
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
#endif                               // _MSC_V...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `int`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `is_negative`

```
        auto total_minutes = get_cached_offset(msg, tm_time);
        bool is_negative = total_minutes < 0;
        if (is_negative) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `isdigit`

```

    if (it == end || !std::isdigit(static_cast<unsigned char>(*it))) {
        return padding_info{};  // no padding if no digit found here
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `issue`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `iterator`

```
#include <ctime>
#include <iterator>
#include <memory>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## J

### `Jan`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `January`

```
// Full month name
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                   ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Jul`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `July`

```
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Jun`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `June`

```
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## K

### `key`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `last`

```
private:
    log_clock::time_point last_update_{std::chrono::seconds(0)};
    int offset_minutes_{0};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `last_element`

```
    void format_mdc(const mdc::mdc_map_t &mdc_map, memory_buf_t &dest) {
        auto last_element = --mdc_map.end();
        for (auto it = mdc_map.b...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `last_log_secs_`

```
      need_localtime_(false),
      last_log_secs_(0),
      custom_handlers_(std::move(custom_user_flags)) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `last_message_time_`

```
        : flag_formatter(padinfo),
          last_message_time_(log_clock::now()) {}

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `last_update_`

```
private:
    log_clock::time_point last_update_{std::chrono::seconds(0)};
    int offset_minutes_{0};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `left`

```

        if (padinfo_.side_ == padding_info::pad_side::left) {
            pad_it(remaining_pad_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `length`

```
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::length(msg.source.filename) +
     ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `level`

```
///////////////////////////////////////////////////////////////////////
// name & level pattern appender
/////////////////////////////////////////////...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `level_formatter`

```
template <typename ScopedPadder>
class level_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `level_name`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        const string_view_t &level_name = level::to_strin...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `line`

```
        if (padinfo_.enabled()) {
            // calc text size for padding based on "filename:line"
            text_size = std::char_traits<char>::l...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `local`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `localtime`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `location`

```

// print source location
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `log_clock`

```
private:
    log_clock::time_point last_update_{std::chrono::seconds(0)};
    int offset_minutes_{0};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `log_msg`

```
#include <spdlog/details/fmt_helper.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `logger`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.logger_name.size(), padinfo_, ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `logger_name`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.logger_name.size(), padinfo_, ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `long`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## M

### `MDC`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `M_formatter`

```
template <typename ScopedPadder>
class M_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Mapped`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Mar`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `March`

```
// Full month name
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                   ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `May`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Mon`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Monday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `m_formatter`

```
template <typename ScopedPadder>
class m_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mai`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `main`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `make_unique`

```
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
    formatters_.push_back(details::make_unique<details::full_formatter>(details::padding_info{}))...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mark`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `marker`

```

    // search for the optional truncate marker '!'
    bool truncate;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `max`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        auto delta = (std::max)(msg.time - last_message_t...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `max_width`

```
    using details::scoped_padder;
    const size_t max_width = 64;
    if (it == end) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc`

```
#ifndef SPDLOG_NO_TLS
    #include <spdlog/mdc.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_formatter`

```
template <typename ScopedPadder>
class mdc_formatter : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_formatter_`

```
            dest.push_back('[');
            mdc_formatter_.format_mdc(mdc_map, dest);
            dest.push_back(']');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_key_1`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_key_2`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_map`

```
    void format(const details::log_msg &, const std::tm &, memory_buf_t &dest) override {
        auto &mdc_map = mdc::get_context();
        if (mdc_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_map_t`

```

    void format_mdc(const mdc::mdc_map_t &mdc_map, memory_buf_t &dest) {
        auto last_element = --mdc_map.end();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_value_1`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mdc_value_2`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `memory`

```
#include <iterator>
#include <memory>
#include <mutex>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `memory_buf_t`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `memset`

```
      custom_handlers_(std::move(custom_user_flags)) {
    std::memset(&cached_tm_, 0, sizeof(cached_tm_));
    compile_pattern_(pattern_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `message`

```

// print elapsed time since last message
template <typename ScopedPadder, typename Units>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `messages`

```

// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `micros`

```

// microseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `microseconds`

```

// microseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `millis`

```

// milliseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `milliseconds`

```

// milliseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `min`

```
            auto half_pad = remaining_pad_ / 2;
            auto reminder = remaining_pad_ & 1;
            pad_it(half_pad);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `minutes`

```

// minutes 0-59
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `month`

```

// Abbreviated month
static const std::array<const char *, 12> months{
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `months`

```
// Abbreviated month
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `more`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `move`

```
                                                   custom_flags custom_user_flags)
    : pattern_(std::move(pattern)),
      eol_(std::move(eol)),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `msg`

```
#include <spdlog/details/fmt_helper.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `mutex`

```
#include <memory>
#include <mutex>
#include <string>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## N

### `Nov`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `November`

```
                                                       "May", "June", "July", "August", "September",
                                                 ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `n_digits`

```
        auto delta_count = static_cast<size_t>(delta_units.count());
        auto n_digits = static_cast<size_t>(ScopedPadder::count_digits(delta_coun...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `name`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `name_formatter`

```
template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `nanos`

```

// nanoseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `nanoseconds`

```

// nanoseconds
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `need`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `need_localtime`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `need_localtime_`

```
      pattern_time_type_(time_type),
      need_localtime_(false),
      last_log_secs_(0),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `new_size`

```
        } else if (padinfo_.truncate_) {
            long new_size = static_cast<long>(dest_.size()) + remaining_pad_;
            if (new_size < 0) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `next`

```

        // cache the date/time part for the next second.
        auto duration = msg.time.time_since_epoch();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `not`

```

// use by default full formatter for if pattern is not given
SPDLOG_INLINE pattern_formatter::pattern_formatter(pattern_time_type time_type, std::str...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `now`

```
        : flag_formatter(padinfo),
          last_message_time_(log_clock::now()) {}

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `null`

```

struct null_scoped_padder {
    null_scoped_padder(size_t /*wrapped_size*/,
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `null_scoped_padder`

```

struct null_scoped_padder {
    null_scoped_padder(size_t /*wrapped_size*/,
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `nullptr`

```
            const char *rv = std::strrchr(filename, os::folder_seps[0]);
            return rv != nullptr ? rv + 1 : filename;
        } else {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `number`

```
    template <typename T>
    static unsigned int count_digits(T /* number */) {
        return 0;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## O

### `Oct`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `October`

```
                                                       "May", "June", "July", "August", "September",
                                                 ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `offset`

```

// ISO 8601 offset from UTC in timezone (+-HH:MM)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `offset_minutes_`

```
    log_clock::time_point last_update_{std::chrono::seconds(0)};
    int offset_minutes_{0};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `operator`

```
    z_formatter(const z_formatter &) = delete;
    z_formatter &operator=(const z_formatter &) = delete;

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `optimizations`

```
        // if the size is 2 (1 character + null terminator) we can use the more efficient strrchr
        // the branch will be elided by optimization...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `optional`

```

    // search for the optional truncate marker '!'
    bool truncate;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `override`

```

    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.logger_name.size(), padinfo_,...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## P

### `Padder`

```

template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `p_formatter`

```
template <typename ScopedPadder>
class p_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad`

```

class scoped_padder {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad2`

```

        fmt_helper::pad2(tm_time.tm_hour, dest);
        dest.push_back(':');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad3`

```
        ScopedPadder p(field_size, padinfo_, dest);
        fmt_helper::pad3(static_cast<uint32_t>(millis.count()), dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad6`

```
        ScopedPadder p(field_size, padinfo_, dest);
        fmt_helper::pad6(static_cast<size_t>(micros.count()), dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad9`

```
        ScopedPadder p(field_size, padinfo_, dest);
        fmt_helper::pad9(static_cast<size_t>(ns.count()), dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad_it`

```
        if (padinfo_.side_ == padding_info::pad_side::left) {
            pad_it(remaining_pad_);
            remaining_pad_ = 0;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pad_side`

```

        if (padinfo_.side_ == padding_info::pad_side::left) {
            pad_it(remaining_pad_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `padding`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `padding_info`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `padinfo`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `padinfo_`

```
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
          dest_(dest) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pair`

```
        for (auto it = mdc_map.begin(); it != mdc_map.end(); ++it) {
            auto &pair = *it;
            const auto &key = pair.first;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `part`

```

        // cache the date/time part for the next second.
        auto duration = msg.time.time_since_epoch();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pass`

```
// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
/...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pattern`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pattern_`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pattern_formatter`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
#endif
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pattern_time_type`

```
SPDLOG_INLINE pattern_formatter::pattern_formatter(std::string pattern,
                                                   pattern_time_type time_type...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pattern_time_type_`

```
      eol_(std::move(eol)),
      pattern_time_type_(time_type),
      need_localtime_(false),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `payload`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.payload.size(), padinfo_, dest...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pid`

```

// Current pid
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pid_formatter`

```
template <typename ScopedPadder>
class pid_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pop`

```
#ifdef _MSC_VER
    #pragma warning(pop)
#endif  // _MSC_VER
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `prev`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `print`

```

// print source location
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `private`

```

private:
    void pad_it(long count) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `process`

```
SPDLOG_INLINE void pattern_formatter::handle_flag_(char flag, details::padding_info padding) {
    // process custom flags
    auto it = custom_handle...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `public`

```
class scoped_padder {
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `push`

```
        fmt_helper::append_string_view(days[static_cast<size_t>(tm_time.tm_wday)], dest);
        dest.push_back(' ');
        fmt_helper::append_stri...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `push_back`

```
        fmt_helper::append_string_view(days[static_cast<size_t>(tm_time.tm_wday)], dest);
        dest.push_back(' ');
        fmt_helper::append_stri...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## R

### `R_formatter`

```
template <typename ScopedPadder>
class R_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Return`

```
// Advance the given it pass the end of the padding spec found (if any)
// Return padding.
SPDLOG_INLINE details::padding_info pattern_formatter::hand...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `r_formatter`

```
template <typename ScopedPadder>
class r_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `range`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `raw`

```
    }
    if (user_chars)  // append raw chars found so far
    {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `refresh`

```
    int get_cached_offset(const log_msg &msg, const std::tm &tm_time) {
        // refresh every 10 seconds
        if (msg.time - last_update_ >= std...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `remaining_pad_`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `reminder`

```
            auto half_pad = remaining_pad_ / 2;
            auto reminder = remaining_pad_ & 1;
            pad_it(half_pad);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `representation`

```

// Date and time representation (Thu Aug 23 15:35:46 2014)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `requires`

```

#ifndef SPDLOG_NO_TLS  // mdc formatter requires TLS support
        case ('&'):
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `resize`

```
            }
            dest_.resize(static_cast<size_t>(new_size));
        }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `return`

```
        if (remaining_pad_ <= 0) {
            return;
        }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `reverse_iterator`

```
        } else {
            const std::reverse_iterator<const char *> begin(filename + std::strlen(filename));
            const std::reverse_iterato...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `right`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE pattern_formatter::pattern_formatter(std::string pattern,
                                                   pattern_time_type time_typ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `SPDLOG_NO_TLS`

```

#ifndef SPDLOG_NO_TLS
    #include <spdlog/mdc.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `S_formatter`

```
template <typename ScopedPadder>
class S_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Sat`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Saturday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `ScopedPadder`

```

template <typename ScopedPadder>
class name_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Sep`

```
static const std::array<const char *, 12> months{
    {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `September`

```
static const std::array<const char *, 12> full_months{{"January", "February", "March", "April",
                                                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Short`

```

// Short MM/DD/YY date, equivalent to %m/%d/%y 08/23/01
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Sun`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Sunday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `scoped_padder`

```

class scoped_padder {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `search`

```

    // search for the optional truncate marker '!'
    bool truncate;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `second`

```

// seconds 0-59
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `seconds`

```

// seconds 0-59
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `secs`

```
        auto duration = msg.time.time_since_epoch();
        auto secs = duration_cast<seconds>(duration);

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `set_padding_info`

```
        auto custom_handler = it->second->clone();
        custom_handler->set_padding_info(padding);
        formatters_.push_back(std::move(custom_h...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `set_pattern`

```

SPDLOG_INLINE void pattern_formatter::set_pattern(std::string pattern) {
    pattern_ = std::move(pattern);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `short`

```

// short log level appender
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `short_filename_formatter`

```
template <typename ScopedPadder>
class short_filename_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `short_level_formatter`

```
template <typename ScopedPadder>
class short_level_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `should`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `side`

```

        if (padinfo_.side_ == padding_info::pad_side::left) {
            pad_it(remaining_pad_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `side_`

```

        if (padinfo_.side_ == padding_info::pad_side::left) {
            pad_it(remaining_pad_);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `sign`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `since`

```

// seconds since epoch
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `size`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `size_t`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `sizeof`

```
        // the branch will be elided by optimizations
        if (sizeof(os::folder_seps) == 2) {
            const char *rv = std::strrchr(filename, ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `some`

```
// Class for formatting Mapped Diagnostic Context (MDC) in log messages.
// Example: [logger-name] [info] [mdc_key_1:mdc_value_1 mdc_key_2:mdc_value_2...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `source_filename_formatter`

```
template <typename ScopedPadder>
class source_filename_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `source_funcname_formatter`

```
template <typename ScopedPadder>
class source_funcname_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `source_linenum_formatter`

```
template <typename ScopedPadder>
class source_linenum_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `source_location_formatter`

```
template <typename ScopedPadder>
class source_location_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `spaces_`

```
    void pad_it(long count) {
        fmt_helper::append_string_view(string_view_t(spaces_.data(), static_cast<size_t>(count)),
                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `spec`

```

// Extract given pad spec (e.g. %8X, %=8X, %-8!X, %8!X, %=8!X, %-8!X, %+8!X)
// Advance the given it pass the end of the padding spec found (if any)
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `start`

```
// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `static`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `static_cast`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `std`

```

    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.logger_name.size(), padinfo_,...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `str_`

```

    void add_ch(char ch) { str_ += ch; }
    void format(const details::log_msg &, const std::tm &, memory_buf_t &dest) override {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `string`

```
#include <chrono>
#include <cstring>
#include <ctime>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `string_view_t`

```
    void pad_it(long count) {
        fmt_helper::append_string_view(string_view_t(spaces_.data(), static_cast<size_t>(count)),
                      ...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `strlen`

```
        } else {
            const std::reverse_iterator<const char *> begin(filename + std::strlen(filename));
            const std::reverse_iterato...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `strrchr`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `struct`

```

struct null_scoped_padder {
    null_scoped_padder(size_t /*wrapped_size*/,
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `support`

```

#ifndef SPDLOG_NO_TLS  // mdc formatter requires TLS support
        case ('&'):
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `switch`

```
    // process built-in flags
    switch (flag) {
        case ('+'):  // default formatter
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## T

### `TLS`

```

#ifndef SPDLOG_NO_TLS
    #include <spdlog/mdc.h>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `T_formatter`

```
template <typename ScopedPadder>
class T_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Thread`

```

// Thread id
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Thu`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Thursday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Tue`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Tuesday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `t_formatter`

```
template <typename ScopedPadder>
class t_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `template`

```

    template <typename T>
    static unsigned int count_digits(T n) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `terminator`

```
    static const char *basename(const char *filename) {
        // if the size is 2 (1 character + null terminator) we can use the more efficient strr...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `text`

```

// mark the color range. expect it to be in the form of "%^colored text%$"
class color_start_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `text_size`

```

        size_t text_size;
        if (padinfo_.enabled()) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `thread`

```
#include <string>
#include <thread>
#include <utility>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `thread_id`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        const auto field_size = ScopedPadder::count_digit...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `time`

```
#include <cstring>
#include <ctime>
#include <iterator>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `time_fraction`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        auto millis = fmt_helper::time_fraction<std::chro...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `time_point`

```
private:
    log_clock::time_point last_update_{std::chrono::seconds(0)};
    int offset_minutes_{0};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `time_since_epoch`

```
        ScopedPadder p(field_size, padinfo_, dest);
        auto duration = msg.time.time_since_epoch();
        auto seconds = std::chrono::duration_...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `time_type`

```
SPDLOG_INLINE pattern_formatter::pattern_formatter(std::string pattern,
                                                   pattern_time_type time_type...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `timezone`

```

// ISO 8601 offset from UTC in timezone (+-HH:MM)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm`

```

    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        ScopedPadder p(msg.logger_name.size(), padinfo_,...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_hour`

```

static const char *ampm(const tm &t) { return t.tm_hour >= 12 ? "PM" : "AM"; }

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_mday`

```
        dest.push_back(' ');
        fmt_helper::append_int(tm_time.tm_mday, dest);
        dest.push_back(' ');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_min`

```
        dest.push_back(':');
        fmt_helper::pad2(tm_time.tm_min, dest);
        dest.push_back(':');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_mon`

```
    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        string_view_t field_value{months[static_cast<...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_sec`

```
        dest.push_back(':');
        fmt_helper::pad2(tm_time.tm_sec, dest);
        dest.push_back(' ');
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_time`

```

    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        string_view_t field_value{days[static_cast<s...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_wday`

```
    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        string_view_t field_value{days[static_cast<si...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `tm_year`

```
        dest.push_back(' ');
        fmt_helper::append_int(tm_time.tm_year + 1900, dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `to12h`

```

static int to12h(const tm &t) { return t.tm_hour > 12 ? t.tm_hour - 12 : t.tm_hour; }

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `to_c_str`

```
        msg.color_range_start = dest.size();
        // fmt_helper::append_string_view(level::to_c_str(msg.level), dest);
        fmt_helper::append_s...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `to_short_c_str`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        string_view_t level_name{level::to_short_c_str(ms...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `to_string_view`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        const string_view_t &level_name = level::to_strin...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `to_time_t`

```
    if (pattern_time_type_ == pattern_time_type::local) {
        return details::os::localtime(log_clock::to_time_t(msg.time));
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `total_minutes`

```

        auto total_minutes = get_cached_offset(msg, tm_time);
        bool is_negative = total_minutes < 0;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `treated`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `true`

```
      pattern_time_type_(time_type),
      need_localtime_(true),
      last_log_secs_(0) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `truncate`

```
            pad_it(remaining_pad_);
        } else if (padinfo_.truncate_) {
            long new_size = static_cast<long>(dest_.size()) + remaining_p...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `truncate_`

```
            pad_it(remaining_pad_);
        } else if (padinfo_.truncate_) {
            long new_size = static_cast<long>(dest_.size()) + remaining_p...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `truncating`

```
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating flag) spdlog::set...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `typename`

```

    template <typename T>
    static unsigned int count_digits(T n) {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## U

### `UTC`

```

// ISO 8601 offset from UTC in timezone (+-HH:MM)
template <typename ScopedPadder>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Units`

```
// print elapsed time since last message
template <typename ScopedPadder, typename Units>
class elapsed_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Unknown`

```

        default:  // Unknown flag appears as is
            auto unknown_flag = details::make_unique<details::aggregate_formatter>();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `uint32_t`

```
        ScopedPadder p(field_size, padinfo_, dest);
        fmt_helper::pad3(static_cast<uint32_t>(millis.count()), dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `unique_ptr`

```

SPDLOG_INLINE std::unique_ptr<formatter> pattern_formatter::clone() const {
    custom_flags cloned_custom_formatters;
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `unknown_flag`

```
        default:  // Unknown flag appears as is
            auto unknown_flag = details::make_unique<details::aggregate_formatter>();

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `unsigned`

```
    template <typename T>
    static unsigned int count_digits(T n) {
        return fmt_helper::count_digits(n);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `use`

```

// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `user`

```

// aggregate user chars to display as is
class aggregate_formatter final : public flag_formatter {
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `user_chars`

```
    auto end = pattern.end();
    std::unique_ptr<details::aggregate_formatter> user_chars;
    formatters_.clear();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `using`

```
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
#endif                               // _MSC_V...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `utc_minutes_offset`

```
        if (msg.time - last_update_ >= std::chrono::seconds(10)) {
            offset_minutes_ = os::utc_minutes_offset(tm_time);
            last_upd...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `utility`

```
#include <thread>
#include <utility>
#include <vector>
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## V

### `v_formatter`

```
template <typename ScopedPadder>
class v_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `value`

```
    void format(const details::log_msg &, const std::tm &tm_time, memory_buf_t &dest) override {
        string_view_t field_value{days[static_cast<si...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `vector`

```
#include <utility>
#include <vector>

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `void`

```
private:
    void pad_it(long count) {
        fmt_helper::append_string_view(string_view_t(spaces_.data(), static_cast<size_t>(count)),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## W

### `Wed`

```
// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `Wednesday`

```
static std::array<const char *, 7> full_days{
    {"Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"}};

```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `warning`

```
#ifdef _MSC_VER
    #pragma warning(push)
    #pragma warning(disable : 4127)  // consider using 'if constexpr' instead
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `was`

```
            }
            // fix issue #1617 (prev char was '!' and should have been treated as funcname flag
            // instead of truncating fla...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `weekday`

```

// Abbreviated weekday name
static std::array<const char *, 7> days{{"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"}};
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `width`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `width_`

```
          dest_(dest) {
        remaining_pad_ = static_cast<long>(padinfo.width_) - static_cast<long>(wrapped_size);
        if (remaining_pad_ <= 0)...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `will`

```
        // if the size is 2 (1 character + null terminator) we can use the more efficient strrchr
        // the branch will be elided by optimization...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `with`

```
        dest.push_back('[');
        // wrap the level name with color
        msg.color_range_start = dest.size();
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `without`

```

        case ('s'):  // short source filename - without directory name
            formatters_.push_back(
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `wrap`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `wrapped_size`

```
public:
    scoped_padder(size_t wrapped_size, const padding_info &padinfo, memory_buf_t &dest)
        : padinfo_(padinfo),
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `write`

```
    }
    // write eol
    details::fmt_helper::append_string_view(eol_, dest);
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## Y

### `Y_formatter`

```
template <typename ScopedPadder>
class Y_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `year`

```
        dest.push_back(' ');
        fmt_helper::append_int(tm_time.tm_year + 1900, dest);
    }
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


## Z

### `z_formatter`

```
template <typename ScopedPadder>
class z_formatter final : public flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)

### `zero`

```
    void format(const details::log_msg &msg, const std::tm &, memory_buf_t &dest) override {
        auto delta = (std::max)(msg.time - last_message_t...
```

[↑ Back to docs](pattern_formatter-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
