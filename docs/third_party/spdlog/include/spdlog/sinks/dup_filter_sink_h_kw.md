# Keywords Index: dup_filter_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/dup_filter_sink.h`
**Total Keywords:** 121

---


## A

### `add_sink`

```
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->add_sink(std::make_sha...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `and`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `assign`

```
        skip_counter_ = 0;
        last_msg_payload_.assign(msg.payload.data(), msg.payload.data() + msg.payload.size());
    }
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `auto`

```
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->ad...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## B

### `bool`

```
    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
        if (!filtered) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `buf`

```
        if (skip_counter_ > 0) {
            char buf[64];
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `char`

```
        if (skip_counter_ > 0) {
            char buf[64];
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `chrono`

```

#include <chrono>
#include <cstdio>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class dup_filter_sink : public dist_sink<Mutex> {
public:
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `const`

```

    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <mutex>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `current`

```

        // log current message
        dist_sink<Mutex>::sink_it_(msg);
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## D

### `Different`

```
//         l.info("Hello");
//         l.info("Different Hello");
//     }
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `Duplicate`

```

// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `data`

```
        skip_counter_ = 0;
        last_msg_payload_.assign(msg.payload.data(), msg.payload.data() + msg.payload.size());
    }
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `details`

```
#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `displayed`

```

    // return whether the log msg should be displayed (true) or skipped (false)
    bool filter_(const details::log_msg &msg) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `dist_sink`

```

#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `dup_filter`

```
//
//     #include <spdlog/sinks/dup_filter_sink.h>
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `dup_filter_sink`

```
//
//     #include <spdlog/sinks/dup_filter_sink.h>
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `dup_filter_sink_mt`

```

using dup_filter_sink_mt = dup_filter_sink<std::mutex>;
using dup_filter_sink_st = dup_filter_sink<details::null_mutex>;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `dup_filter_sink_st`

```
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->ad...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `duplicate`

```
//       [2019-06-25 17:50:56.511] [logger] [info] Hello
//       [2019-06-25 17:50:56.512] [logger] [info] Skipped 3 duplicate messages..
//       [2...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `duration`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## E

### `Example`

```
//
// Example:
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `explicit`

```
    template <class Rep, class Period>
    explicit dup_filter_sink(std::chrono::duration<Rep, Period> max_skip_duration)
        : max_skip_duration_...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## F

### `false`

```

    // return whether the log msg should be displayed (true) or skipped (false)
    bool filter_(const details::log_msg &msg) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `filter_`

```
//
//     #include <spdlog/sinks/dup_filter_sink.h>
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `filter_duration`

```
    bool filter_(const details::log_msg &msg) {
        auto filter_duration = msg.time - last_msg_time_;
        return (filter_duration > max_skip_d...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `filtered`

```
    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
        if (!filtered) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## H

### `Hello`

```
//         spdlog::logger l("logger", dup_filter);
//         l.info("Hello");
//         l.info("Hello");
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `have`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## I

### `identical`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `include`

```

#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `info`

```
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->add_sink(std::make_sha...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `int`

```
//
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `last_msg_payload_`

```
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
    size_t skip_counter_ = 0;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `last_msg_time_`

```
    std::chrono::microseconds max_skip_duration_;
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `less`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `level`

```
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->add_sink(std::make_sha...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `level_enum`

```
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `log_clock`

```
    std::chrono::microseconds max_skip_duration_;
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `log_msg`

```
#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `logger`

```
//         level::info); dup_filter->add_sink(std::make_shared<stdout_color_sink_mt>());
//         spdlog::logger l("logger", dup_filter);
//        ...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `logger_name`

```
            if (msg_size > 0 && static_cast<size_t>(msg_size) < sizeof(buf)) {
                details::log_msg skipped_msg{msg.source, msg.logger_nam...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `Mutex`

```
namespace sinks {
template <typename Mutex>
class dup_filter_sink : public dist_sink<Mutex> {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `main`

```
//
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `make_shared`

```
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->ad...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `max_skip_duration`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `max_skip_duration_`

```
    explicit dup_filter_sink(std::chrono::duration<Rep, Period> max_skip_duration)
        : max_skip_duration_{max_skip_duration} {}

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `message`

```

// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `messages`

```
//       [2019-06-25 17:50:56.511] [logger] [info] Hello
//       [2019-06-25 17:50:56.512] [logger] [info] Skipped 3 duplicate messages..
//       [2...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `microseconds`

```
protected:
    std::chrono::microseconds max_skip_duration_;
    log_clock::time_point last_msg_time_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `msg`

```
#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `msg_size`

```
            char buf[64];
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
                                ...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>

```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>

```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## O

### `off`

```
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `one`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `override`

```

    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## P

### `Period`

```
public:
    template <class Rep, class Period>
    explicit dup_filter_sink(std::chrono::duration<Rep, Period> max_skip_duration)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `passed`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `payload`

```
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
    size_t skip_counter_ = 0;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `previous`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `produce`

```
//
// Will produce:
//       [2019-06-25 17:50:56.511] [logger] [info] Hello
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `protected`

```

protected:
    std::chrono::microseconds max_skip_duration_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class dup_filter_sink : public dist_sink<Mutex> {
public:
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## R

### `Rep`

```
public:
    template <class Rep, class Period>
    explicit dup_filter_sink(std::chrono::duration<Rep, Period> max_skip_duration)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `removal`

```

// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `return`

```
            skipped_msg_log_level_ = msg.level;
            return;
        }
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## S

### `Skip`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `Skipped`

```
//       [2019-06-25 17:50:56.511] [logger] [info] Hello
//       [2019-06-25 17:50:56.512] [logger] [info] Skipped 3 duplicate messages..
//       [2...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `seconds`

```
//     int main() {
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->ad...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `should`

```

    // return whether the log msg should be displayed (true) or skipped (false)
    bool filter_(const details::log_msg &msg) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `sink`

```

#include "dist_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `sink_it_`

```

    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `sinks`

```
//
//     #include <spdlog/sinks/dup_filter_sink.h>
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `size`

```
    std::string last_msg_payload_;
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `size_t`

```
    std::string last_msg_payload_;
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `sizeof`

```
            char buf[64];
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
                                ...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `skip_counter_`

```
    std::string last_msg_payload_;
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `skipped`

```
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `skipped_msg`

```
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `skipped_msg_log_level_`

```
    size_t skip_counter_ = 0;
    level::level_enum skipped_msg_log_level_ = spdlog::level::level_enum::off;

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `snprintf`

```
            char buf[64];
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
                                ...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `static_cast`

```
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
                                       static_cast<unsigne...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <mutex>
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `stdout_color_sink_mt`

```
//         auto dup_filter = std::make_shared<dup_filter_sink_st>(std::chrono::seconds(5),
//         level::info); dup_filter->add_sink(std::make_sha...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `string_view_t`

```
                details::log_msg skipped_msg{msg.source, msg.logger_name, skipped_msg_log_level_,
                                             string_...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## T

### `template`

```
namespace sinks {
template <typename Mutex>
class dup_filter_sink : public dist_sink<Mutex> {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `than`

```
// Duplicate message removal sink.
// Skip the message if previous one is identical and less than "max_skip_duration" have passed
//
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `time`

```
    std::chrono::microseconds max_skip_duration_;
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `time_point`

```
    std::chrono::microseconds max_skip_duration_;
    log_clock::time_point last_msg_time_;
    std::string last_msg_payload_;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `true`

```

    // return whether the log msg should be displayed (true) or skipped (false)
    bool filter_(const details::log_msg &msg) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `typename`

```
namespace sinks {
template <typename Mutex>
class dup_filter_sink : public dist_sink<Mutex> {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `unsigned`

```
            auto msg_size = ::snprintf(buf, sizeof(buf), "Skipped %u duplicate messages..",
                                       static_cast<unsigne...
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `using`

```

using dup_filter_sink_mt = dup_filter_sink<std::mutex>;
using dup_filter_sink_st = dup_filter_sink<details::null_mutex>;
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## V

### `void`

```

    void sink_it_(const details::log_msg &msg) override {
        bool filtered = filter_(msg);
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


## W

### `Will`

```
//
// Will produce:
//       [2019-06-25 17:50:56.511] [logger] [info] Hello
```

[↑ Back to docs](dup_filter_sink_h_docs.md)

### `whether`

```

    // return whether the log msg should be displayed (true) or skipped (false)
    bool filter_(const details::log_msg &msg) {
```

[↑ Back to docs](dup_filter_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
