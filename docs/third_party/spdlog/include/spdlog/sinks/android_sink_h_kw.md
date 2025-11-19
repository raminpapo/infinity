# Keywords Index: android_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/android_sink.h`
**Total Keywords:** 166

---


## A

### `ANDROID_LOG_DEBUG`

```
            case spdlog::level::debug:
                return ANDROID_LOG_DEBUG;
            case spdlog::level::info:
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_DEFAULT`

```
            default:
                return ANDROID_LOG_DEFAULT;
        }
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_ERROR`

```
            case spdlog::level::err:
                return ANDROID_LOG_ERROR;
            case spdlog::level::critical:
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_FATAL`

```
            case spdlog::level::critical:
                return ANDROID_LOG_FATAL;
            default:
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_INFO`

```
            case spdlog::level::info:
                return ANDROID_LOG_INFO;
            case spdlog::level::warn:
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_VERBOSE`

```
            case spdlog::level::trace:
                return ANDROID_LOG_VERBOSE;
            case spdlog::level::debug:
```

[↑ Back to docs](android_sink_h_docs.md)

### `ANDROID_LOG_WARN`

```
            case spdlog::level::warn:
                return ANDROID_LOG_WARN;
            case spdlog::level::err:
```

[↑ Back to docs](android_sink_h_docs.md)

### `Android`

```
/*
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
```

[↑ Back to docs](android_sink_h_docs.md)

### `against`

```
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
    // __android_l...
```

[↑ Back to docs](android_sink_h_docs.md)

### `always`

```
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the default log buffer, always log ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `and`

```

    #include <android/log.h>
    #include <chrono>
```

[↑ Back to docs](android_sink_h_docs.md)

### `android`

```

    #include <android/log.h>
    #include <chrono>
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_LogPriority`

```
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_log`

```
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_st(const std::string &logger_name,
           ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_sink`

```
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_sink_buf_mt`

```
template <int BufferId = log_id::LOG_ID_MAIN>
using android_sink_buf_mt = android_sink<std::mutex, BufferId>;
template <int BufferId = log_id::LOG_ID_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_sink_buf_st`

```
template <int BufferId = log_id::LOG_ID_MAIN>
using android_sink_buf_st = android_sink<details::null_mutex, BufferId>;

```

[↑ Back to docs](android_sink_h_docs.md)

### `android_sink_mt`

```

using android_sink_mt = android_sink<std::mutex>;
using android_sink_st = android_sink<details::null_mutex>;
```

[↑ Back to docs](android_sink_h_docs.md)

### `android_sink_st`

```
using android_sink_mt = android_sink<std::mutex>;
using android_sink_st = android_sink<details::null_mutex>;

```

[↑ Back to docs](android_sink_h_docs.md)

### `append_string_view`

```
        if (use_raw_msg_) {
            details::fmt_helper::append_string_view(msg.payload, formatted);
        } else {
```

[↑ Back to docs](android_sink_h_docs.md)


## B

### `BufferID`

```
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
 */
```

[↑ Back to docs](android_sink_h_docs.md)

### `BufferId`

```

template <int BufferId = log_id::LOG_ID_MAIN>
using android_sink_buf_mt = android_sink<std::mutex, BufferId>;
```

[↑ Back to docs](android_sink_h_docs.md)

### `base_sink`

```
    #include <spdlog/details/synchronous_factory.h>
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](android_sink_h_docs.md)

### `bool`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `buffer`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `Create`

```

// Create and register android syslog logger

```

[↑ Back to docs](android_sink_h_docs.md)

### `c_str`

```
        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
  ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `case`

```
        switch (level) {
            case spdlog::level::trace:
                return ANDROID_LOG_VERBOSE;
```

[↑ Back to docs](android_sink_h_docs.md)

### `char`

```
        formatted.push_back('\0');
        const char *msg_output = formatted.data();

```

[↑ Back to docs](android_sink_h_docs.md)

### `chrono`

```
    #include <spdlog/details/os.h>
    #include <spdlog/details/synchronous_factory.h>
    #include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](android_sink_h_docs.md)

### `class`

```
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](android_sink_h_docs.md)

### `compile`

```
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
    // __android_l...
```

[↑ Back to docs](android_sink_h_docs.md)

### `const`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `convert_to_android_`

```
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `core`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `create`

```
                                                 const std::string &tag = "spdlog") {
    return Factory::template create<sinks::android_sink_mt>(logg...
```

[↑ Back to docs](android_sink_h_docs.md)

### `critical`

```
                return ANDROID_LOG_ERROR;
            case spdlog::level::critical:
                return ANDROID_LOG_FATAL;
```

[↑ Back to docs](android_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `data`

```
        formatted.push_back('\0');
        const char *msg_output = formatted.data();

```

[↑ Back to docs](android_sink_h_docs.md)

### `debug`

```
                return ANDROID_LOG_VERBOSE;
            case spdlog::level::debug:
                return ANDROID_LOG_DEBUG;
```

[↑ Back to docs](android_sink_h_docs.md)

### `default`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)

### `define`

```

    #if !defined(SPDLOG_ANDROID_RETRIES)
        #define SPDLOG_ANDROID_RETRIES 2
```

[↑ Back to docs](android_sink_h_docs.md)

### `defined`

```

    #if !defined(SPDLOG_ANDROID_RETRIES)
        #define SPDLOG_ANDROID_RETRIES 2
```

[↑ Back to docs](android_sink_h_docs.md)

### `depending`

```
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
```

[↑ Back to docs](android_sink_h_docs.md)

### `details`

```

    #include <spdlog/details/fmt_helper.h>
    #include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](android_sink_h_docs.md)


## E

### `EAGAIN`

```
        int retry_count = 0;
        while ((ret == -11 /*EAGAIN*/) && (retry_count < SPDLOG_ANDROID_RETRIES)) {
            details::os::sleep_for_mi...
```

[↑ Back to docs](android_sink_h_docs.md)

### `EPERM`

```
        int ret = android_log(priority, tag_.c_str(), msg_output);
        if (ret == -EPERM) {
            return;  // !__android_log_is_loggable
```

[↑ Back to docs](android_sink_h_docs.md)

### `else`

```
            details::fmt_helper::append_string_view(msg.payload, formatted);
        } else {
            base_sink<Mutex>::formatter_->format(msg, fo...
```

[↑ Back to docs](android_sink_h_docs.md)

### `enable_if`

```
    template <int ID = BufferID>
    typename std::enable_if<ID == static_cast<int>(log_id::LOG_ID_MAIN), int>::type android_log(
        int prio, co...
```

[↑ Back to docs](android_sink_h_docs.md)

### `endif`

```
        #define SPDLOG_ANDROID_RETRIES 2
    #endif

```

[↑ Back to docs](android_sink_h_docs.md)

### `err`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)

### `explanation`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `explicit`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `explicitly`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)


## F

### `Factory`

```

template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](android_sink_h_docs.md)

### `failed`

```
        if (ret < 0) {
            throw_spdlog_ex("logging to Android failed", ret);
        }
```

[↑ Back to docs](android_sink_h_docs.md)

### `false`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `final`

```
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](android_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}

```

[↑ Back to docs](android_sink_h_docs.md)

### `fmt_helper`

```

    #include <spdlog/details/fmt_helper.h>
    #include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](android_sink_h_docs.md)

### `for`

```
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_buf_t formatted;
        if (use_raw_msg_) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `format`

```
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_buf_t formatted;
        if (use_raw_msg_) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `formatted`

```
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_buf_t formatted;
        if (use_raw_msg_) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `formatter_`

```
        } else {
            base_sink<Mutex>::formatter_->format(msg, formatted);
        }
```

[↑ Back to docs](android_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef __ANDROID__

```

[↑ Back to docs](android_sink_h_docs.md)

### `include`

```

    #include <spdlog/details/fmt_helper.h>
    #include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](android_sink_h_docs.md)

### `info`

```
                return ANDROID_LOG_DEBUG;
            case spdlog::level::info:
                return ANDROID_LOG_INFO;
```

[↑ Back to docs](android_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `int`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)


## L

### `LOG_ID_MAIN`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `level`

```
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `level_enum`

```

    static android_LogPriority convert_to_android_(spdlog::level::level_enum level) {
        switch (level) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `liblog`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `link`

```
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
    // __android_l...
```

[↑ Back to docs](android_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `log_id`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)

### `logger`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `logger_write`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `logging`

```
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
```

[↑ Back to docs](android_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)

### `memory_buf_t`

```
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_buf_t formatted;
        if (use_raw_msg_) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `might`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `move`

```
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
          use_raw_msg_(use_raw_msg) {}
```

[↑ Back to docs](android_sink_h_docs.md)

### `msg`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `msg_output`

```
        formatted.push_back('\0');
        const char *msg_output = formatted.data();

```

[↑ Back to docs](android_sink_h_docs.md)

### `mutex`

```
    #include <spdlog/details/fmt_helper.h>
    #include <spdlog/details/null_mutex.h>
    #include <spdlog/details/os.h>
```

[↑ Back to docs](android_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](android_sink_h_docs.md)

### `non`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)

### `not`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `null_mutex`

```
    #include <spdlog/details/fmt_helper.h>
    #include <spdlog/details/null_mutex.h>
    #include <spdlog/details/os.h>
```

[↑ Back to docs](android_sink_h_docs.md)


## O

### `Otherwise`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](android_sink_h_docs.md)

### `only`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)


## P

### `payload`

```
        if (use_raw_msg_) {
            details::fmt_helper::append_string_view(msg.payload, formatted);
        } else {
```

[↑ Back to docs](android_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](android_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `prio`

```
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `priority`

```
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
        memory_...
```

[↑ Back to docs](android_sink_h_docs.md)

### `private`

```

private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
```

[↑ Back to docs](android_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](android_sink_h_docs.md)

### `provides`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)

### `public`

```
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](android_sink_h_docs.md)

### `push_back`

```
        }
        formatted.push_back('\0');
        const char *msg_output = formatted.data();
```

[↑ Back to docs](android_sink_h_docs.md)


## R

### `register`

```

// Create and register android syslog logger

```

[↑ Back to docs](android_sink_h_docs.md)

### `ret`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `retry_count`

```
        }
        int retry_count = 0;
        while ((ret == -11 /*EAGAIN*/) && (retry_count < SPDLOG_ANDROID_RETRIES)) {
```

[↑ Back to docs](android_sink_h_docs.md)

### `return`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)


## S

### `SPDLOG_ANDROID_RETRIES`

```

    #if !defined(SPDLOG_ANDROID_RETRIES)
        #define SPDLOG_ANDROID_RETRIES 2
```

[↑ Back to docs](android_sink_h_docs.md)

### `See`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> android_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `sink`

```
    #include <spdlog/details/synchronous_factory.h>
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](android_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)

### `sinks`

```
    #include <spdlog/details/synchronous_factory.h>
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](android_sink_h_docs.md)

### `sleep_for_millis`

```
        while ((ret == -11 /*EAGAIN*/) && (retry_count < SPDLOG_ANDROID_RETRIES)) {
            details::os::sleep_for_millis(5);
            ret = an...
```

[↑ Back to docs](android_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](android_sink_h_docs.md)

### `specified`

```
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
```

[↑ Back to docs](android_sink_h_docs.md)

### `static`

```
    template <int ID = BufferID>
    typename std::enable_if<ID == static_cast<int>(log_id::LOG_ID_MAIN), int>::type android_log(
        int prio, co...
```

[↑ Back to docs](android_sink_h_docs.md)

### `static_cast`

```
    template <int ID = BufferID>
    typename std::enable_if<ID == static_cast<int>(log_id::LOG_ID_MAIN), int>::type android_log(
        int prio, co...
```

[↑ Back to docs](android_sink_h_docs.md)

### `std`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `string`

```
    #include <mutex>
    #include <string>
    #include <thread>
```

[↑ Back to docs](android_sink_h_docs.md)

### `support`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `switch`

```
    static android_LogPriority convert_to_android_(spdlog::level::level_enum level) {
        switch (level) {
            case spdlog::level::trace:
```

[↑ Back to docs](android_sink_h_docs.md)

### `synchronous_factory`

```
    #include <spdlog/details/os.h>
    #include <spdlog/details/synchronous_factory.h>
    #include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](android_sink_h_docs.md)

### `syslog`

```

// Create and register android syslog logger

```

[↑ Back to docs](android_sink_h_docs.md)

### `system`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)


## T

### `There`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `tag`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `tag_`

```
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
          use_raw_msg_(use_raw_msg) {}
```

[↑ Back to docs](android_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)

### `text`

```
    typename std::enable_if<ID == static_cast<int>(log_id::LOG_ID_MAIN), int>::type android_log(
        int prio, const char *tag, const char *text) ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `that`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `thread`

```
    #include <string>
    #include <thread>
    #include <type_traits>
```

[↑ Back to docs](android_sink_h_docs.md)

### `throw_spdlog_ex`

```
        if (ret < 0) {
            throw_spdlog_ex("logging to Android failed", ret);
        }
```

[↑ Back to docs](android_sink_h_docs.md)

### `trace`

```
        switch (level) {
            case spdlog::level::trace:
                return ANDROID_LOG_VERBOSE;
```

[↑ Back to docs](android_sink_h_docs.md)

### `type`

```
    #include <thread>
    #include <type_traits>

```

[↑ Back to docs](android_sink_h_docs.md)

### `type_traits`

```
    #include <thread>
    #include <type_traits>

```

[↑ Back to docs](android_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex, int BufferID = log_id::LOG_ID_MAIN>
class android_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](android_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](android_sink_h_docs.md)

### `use_raw_msg`

```
public:
    explicit android_sink(std::string tag = "spdlog", bool use_raw_msg = false)
        : tag_(std::move(tag)),
```

[↑ Back to docs](android_sink_h_docs.md)

### `use_raw_msg_`

```
        : tag_(std::move(tag)),
          use_raw_msg_(use_raw_msg) {}

```

[↑ Back to docs](android_sink_h_docs.md)

### `used`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `user`

```
    // compile and link against
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the...
```

[↑ Back to docs](android_sink_h_docs.md)

### `using`

```
 * Android sink
 * (logging using __android_log_write or __android_log_buf_write depending on the specified
 * BufferID)
```

[↑ Back to docs](android_sink_h_docs.md)


## V

### `value`

```

        // See system/core/liblog/logger_write.c for explanation of return value
        int ret = android_log(priority, tag_.c_str(), msg_output);
```

[↑ Back to docs](android_sink_h_docs.md)

### `versions`

```
private:
    // There might be liblog versions used, that do not support __android_log_buf_write. So we only
    // compile and link against
```

[↑ Back to docs](android_sink_h_docs.md)

### `via`

```
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the default log buffer, always log ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        const android_LogPriority priority = convert_to_android_(msg.level);
```

[↑ Back to docs](android_sink_h_docs.md)


## W

### `warn`

```
                return ANDROID_LOG_INFO;
            case spdlog::level::warn:
                return ANDROID_LOG_WARN;
```

[↑ Back to docs](android_sink_h_docs.md)

### `when`

```
    // __android_log_buf_write, if user explicitly provides a non-default log buffer. Otherwise,
    // when using the default log buffer, always log ...
```

[↑ Back to docs](android_sink_h_docs.md)

### `while`

```
        int retry_count = 0;
        while ((ret == -11 /*EAGAIN*/) && (retry_count < SPDLOG_ANDROID_RETRIES)) {
            details::os::sleep_for_mi...
```

[↑ Back to docs](android_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
