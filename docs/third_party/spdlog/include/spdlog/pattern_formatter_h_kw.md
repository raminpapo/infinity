# Keywords Index: pattern_formatter.h

**Source:** `third_party/spdlog/include/spdlog/pattern_formatter.h`
**Total Keywords:** 134

---


## A

### `Advance`

```
    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `Args`

```

    template <typename T, typename... Args>
    pattern_formatter &add_flag(char flag, Args &&...args) {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `add_flag`

```
    template <typename T, typename... Args>
    pattern_formatter &add_flag(char flag, Args &&...args) {
        custom_handlers_[flag] = details::mak...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `any`

```
    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `args`

```
    template <typename T, typename... Args>
    pattern_formatter &add_flag(char flag, Args &&...args) {
        custom_handlers_[flag] = details::mak...
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## B

### `bool`

```
    padding_info() = default;
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
        : width_(width),
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `cached_tm_`

```
    bool need_localtime_;
    std::tm cached_tm_;
    std::chrono::seconds last_log_secs_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `center`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `char`

```
public:
    using custom_flags = std::unordered_map<char, std::unique_ptr<custom_flag_formatter>>;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `chrono`

```

#include <chrono>
#include <ctime>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `class`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `clone`

```
public:
    virtual std::unique_ptr<custom_flag_formatter> clone() const = 0;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `compile_pattern_`

```

    void compile_pattern_(const std::string &pattern);
};
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `const`

```

    bool enabled() const { return enabled_; }
    size_t width_ = 0;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `const_iterator`

```
    // Return padding.
    static details::padding_info handle_padspec_(std::string::const_iterator &it,
                                             ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `ctime`

```
#include <chrono>
#include <ctime>
#include <memory>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `custom_flag_formatter`

```

class SPDLOG_API custom_flag_formatter : public details::flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `custom_flags`

```
public:
    using custom_flags = std::unordered_map<char, std::unique_ptr<custom_flag_formatter>>;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `custom_handlers_`

```
    pattern_formatter &add_flag(char flag, Args &&...args) {
        custom_handlers_[flag] = details::make_unique<T>(std::forward<Args>(args)...);
  ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `custom_user_flags`

```
                               std::string eol = spdlog::details::os::default_eol,
                               custom_flags custom_user_flags = cus...
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `default`

```

    padding_info() = default;
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `default_eol`

```
                               pattern_time_type time_type = pattern_time_type::local,
                               std::string eol = spdlog::detail...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `delete`

```

    pattern_formatter(const pattern_formatter &other) = delete;
    pattern_formatter &operator=(const pattern_formatter &other) = delete;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `dest`

```
                        const std::tm &tm_time,
                        memory_buf_t &dest) = 0;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## E

### `Extract`

```

    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `enabled`

```
          truncate_(truncate),
          enabled_(true) {}

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `enabled_`

```
          truncate_(truncate),
          enabled_(true) {}

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `end`

```
    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `endif`

```
    #include "pattern_formatter-inl.h"
#endif

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `enum`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `eol`

```
                               pattern_time_type time_type = pattern_time_type::local,
                               std::string eol = spdlog::detail...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `eol_`

```
    std::string pattern_;
    std::string eol_;
    pattern_time_type pattern_time_type_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `explicit`

```
public:
    explicit flag_formatter(padding_info padinfo)
        : padinfo_(padinfo) {}
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## F

### `false`

```
    pad_side side_ = pad_side::left;
    bool truncate_ = false;
    bool enabled_ = false;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `final`

```

class SPDLOG_API pattern_formatter final : public formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `flag`

```

class SPDLOG_API flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `flag_formatter`

```

class SPDLOG_API flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `format`

```
#include <spdlog/details/os.h>
#include <spdlog/formatter.h>

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `formatter`

```
#include <spdlog/details/os.h>
#include <spdlog/formatter.h>

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `formatters_`

```
    std::chrono::seconds last_log_secs_;
    std::vector<std::unique_ptr<details::flag_formatter>> formatters_;
    custom_flags custom_handlers_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `forward`

```
    pattern_formatter &add_flag(char flag, Args &&...args) {
        custom_handlers_[flag] = details::make_unique<T>(std::forward<Args>(args)...);
  ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `found`

```
    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `get_time_`

```

    std::tm get_time_(const details::log_msg &msg);
    template <typename Padder>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `given`

```

    // use default pattern is not given
    explicit pattern_formatter(pattern_time_type time_type = pattern_time_type::local,
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## H

### `handle_flag_`

```
    template <typename Padder>
    void handle_flag_(char flag, details::padding_info padding);

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `handle_padspec_`

```
    // Return padding.
    static details::padding_info handle_padspec_(std::string::const_iterator &it,
                                             ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "pattern_formatter-inl.h"
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `information`

```

// padding information.
struct padding_info {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "pattern_formatter-inl.h"
#endif
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `last_log_secs_`

```
    std::tm cached_tm_;
    std::chrono::seconds last_log_secs_;
    std::vector<std::unique_ptr<details::flag_formatter>> formatters_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `left`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `local`

```
    explicit pattern_formatter(std::string pattern,
                               pattern_time_type time_type = pattern_time_type::local,
           ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `log_msg`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `make_unique`

```
    pattern_formatter &add_flag(char flag, Args &&...args) {
        custom_handlers_[flag] = details::make_unique<T>(std::forward<Args>(args)...);
  ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `memory`

```
#include <ctime>
#include <memory>

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `memory_buf_t`

```
                        const std::tm &tm_time,
                        memory_buf_t &dest) = 0;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `msg`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `need`

```
    void set_pattern(std::string pattern);
    void need_localtime(bool need = true);

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `need_localtime`

```
    void set_pattern(std::string pattern);
    void need_localtime(bool need = true);

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `need_localtime_`

```
    pattern_time_type pattern_time_type_;
    bool need_localtime_;
    std::tm cached_tm_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `not`

```

    // use default pattern is not given
    explicit pattern_formatter(pattern_time_type time_type = pattern_time_type::local,
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `operator`

```
    pattern_formatter(const pattern_formatter &other) = delete;
    pattern_formatter &operator=(const pattern_formatter &other) = delete;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `other`

```

    pattern_formatter(const pattern_formatter &other) = delete;
    pattern_formatter &operator=(const pattern_formatter &other) = delete;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `override`

```

    std::unique_ptr<formatter> clone() const override;
    void format(const details::log_msg &msg, memory_buf_t &dest) override;
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## P

### `Padder`

```
    std::tm get_time_(const details::log_msg &msg);
    template <typename Padder>
    void handle_flag_(char flag, details::padding_info padding);
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pad`

```

// padding information.
struct padding_info {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pad_side`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `padding`

```

// padding information.
struct padding_info {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `padding_info`

```
// padding information.
struct padding_info {
    enum class pad_side { left, right, center };
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `padinfo`

```
public:
    explicit flag_formatter(padding_info padinfo)
        : padinfo_(padinfo) {}
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `padinfo_`

```
    explicit flag_formatter(padding_info padinfo)
        : padinfo_(padinfo) {}
    flag_formatter() = default;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pass`

```
    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pattern`

```

class SPDLOG_API pattern_formatter final : public formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pattern_`

```

class SPDLOG_API pattern_formatter final : public formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pattern_formatter`

```

class SPDLOG_API pattern_formatter final : public formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pattern_time_type`

```
    explicit pattern_formatter(std::string pattern,
                               pattern_time_type time_type = pattern_time_type::local,
           ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pattern_time_type_`

```
    std::string eol_;
    pattern_time_type pattern_time_type_;
    bool need_localtime_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `private`

```

private:
    std::string pattern_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `protected`

```

protected:
    padding_info padinfo_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `public`

```
class SPDLOG_API flag_formatter {
public:
    explicit flag_formatter(padding_info padinfo)
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## R

### `Return`

```
    // Advance the given it pass the end of the padding spec found (if any)
    // Return padding.
    static details::padding_info handle_padspec_(st...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `return`

```

    bool enabled() const { return enabled_; }
    size_t width_ = 0;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `right`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API flag_formatter {
public:
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "pattern_formatter-inl.h"
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `seconds`

```
    std::tm cached_tm_;
    std::chrono::seconds last_log_secs_;
    std::vector<std::unique_ptr<details::flag_formatter>> formatters_;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `set_padding_info`

```

    void set_padding_info(const details::padding_info &padding) {
        flag_formatter::padinfo_ = padding;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `set_pattern`

```
    }
    void set_pattern(std::string pattern);
    void need_localtime(bool need = true);
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `side`

```
struct padding_info {
    enum class pad_side { left, right, center };

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `side_`

```
        : width_(width),
          side_(side),
          truncate_(truncate),
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `size_t`

```
    padding_info() = default;
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
        : width_(width),
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `spec`

```

    // Extract given pad spec (e.g. %8X)
    // Advance the given it pass the end of the padding spec found (if any)
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `static`

```
    // Return padding.
    static details::padding_info handle_padspec_(std::string::const_iterator &it,
                                             ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `std`

```
    virtual void format(const details::log_msg &msg,
                        const std::tm &tm_time,
                        memory_buf_t &dest) = 0;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `string`

```

#include <string>
#include <unordered_map>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `struct`

```
// padding information.
struct padding_info {
    enum class pad_side { left, right, center };
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## T

### `template`

```

    template <typename T, typename... Args>
    pattern_formatter &add_flag(char flag, Args &&...args) {
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `this`

```
        custom_handlers_[flag] = details::make_unique<T>(std::forward<Args>(args)...);
        return *this;
    }
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `time_type`

```
    explicit pattern_formatter(std::string pattern,
                               pattern_time_type time_type = pattern_time_type::local,
           ...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `tm_time`

```
    virtual void format(const details::log_msg &msg,
                        const std::tm &tm_time,
                        memory_buf_t &dest) = 0;
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `true`

```
          truncate_(truncate),
          enabled_(true) {}

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `truncate`

```
    padding_info() = default;
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
        : width_(width),
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `truncate_`

```
          side_(side),
          truncate_(truncate),
          enabled_(true) {}
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `typename`

```

    template <typename T, typename... Args>
    pattern_formatter &add_flag(char flag, Args &&...args) {
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `unique_ptr`

```
public:
    virtual std::unique_ptr<custom_flag_formatter> clone() const = 0;

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `unordered_map`

```
#include <string>
#include <unordered_map>
#include <vector>
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `use`

```
                               std::string eol = spdlog::details::os::default_eol,
                               custom_flags custom_user_flags = cus...
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `using`

```
public:
    using custom_flags = std::unordered_map<char, std::unique_ptr<custom_flag_formatter>>;

```

[↑ Back to docs](pattern_formatter_h_docs.md)


## V

### `vector`

```
#include <unordered_map>
#include <vector>

```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `virtual`

```
    flag_formatter() = default;
    virtual ~flag_formatter() = default;
    virtual void format(const details::log_msg &msg,
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `void`

```
    virtual ~flag_formatter() = default;
    virtual void format(const details::log_msg &msg,
                        const std::tm &tm_time,
```

[↑ Back to docs](pattern_formatter_h_docs.md)


## W

### `width`

```
    padding_info() = default;
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
        : width_(width),
```

[↑ Back to docs](pattern_formatter_h_docs.md)

### `width_`

```
    padding_info(size_t width, padding_info::pad_side side, bool truncate)
        : width_(width),
          side_(side),
```

[↑ Back to docs](pattern_formatter_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
