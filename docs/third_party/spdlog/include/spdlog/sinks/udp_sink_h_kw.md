# Keywords Index: udp_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/udp_sink.h`
**Total Keywords:** 92

---


## A

### `address`

```
public:
    // host can be hostname or ip address
    explicit udp_sink(udp_sink_config sink_config)
```

[↑ Back to docs](udp_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](udp_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `can`

```
public:
    // host can be hostname or ip address
    explicit udp_sink(udp_sink_config sink_config)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `chrono`

```

#include <chrono>
#include <functional>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class udp_sink : public spdlog::sinks::base_sink<Mutex> {
public:
```

[↑ Back to docs](udp_sink_h_docs.md)

### `client`

```
#ifdef _WIN32
    #include <spdlog/details/udp_client-windows.h>
#else
```

[↑ Back to docs](udp_sink_h_docs.md)

### `client_`

```
    explicit udp_sink(udp_sink_config sink_config)
        : client_{sink_config.server_host, sink_config.server_port} {}

```

[↑ Back to docs](udp_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `const`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `create`

```
                                             sinks::udp_sink_config skin_config) {
    return Factory::template create<sinks::udp_sink_mt>(logger_name...
```

[↑ Back to docs](udp_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `data`

```
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        client_.send(formatted.data(), formatted.size());
    }
```

[↑ Back to docs](udp_sink_h_docs.md)

### `default`

```

    ~udp_sink() override = default;

```

[↑ Back to docs](udp_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](udp_sink_h_docs.md)


## E

### `else`

```
    #include <spdlog/details/udp_client-windows.h>
#else
    #include <spdlog/details/udp_client.h>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `endif`

```
    #include <spdlog/details/udp_client.h>
#endif

```

[↑ Back to docs](udp_sink_h_docs.md)

### `explicit`

```
    // host can be hostname or ip address
    explicit udp_sink(udp_sink_config sink_config)
        : client_{sink_config.server_host, sink_config.se...
```

[↑ Back to docs](udp_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](udp_sink_h_docs.md)

### `factory`

```
//
// factory functions
//
```

[↑ Back to docs](udp_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}
    details::udp_client client_;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `format`

```
// Simple udp client sink
// Sends formatted log via udp

```

[↑ Back to docs](udp_sink_h_docs.md)

### `formatted`

```
// Simple udp client sink
// Sends formatted log via udp

```

[↑ Back to docs](udp_sink_h_docs.md)

### `formatter_`

```
        spdlog::memory_buf_t formatted;
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        client_.send(formatted.da...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <mutex>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](udp_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)


## H

### `host`

```
struct udp_sink_config {
    std::string server_host;
    uint16_t server_port;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `hostname`

```
public:
    // host can be hostname or ip address
    explicit udp_sink(udp_sink_config sink_config)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)


## I

### `ifdef`

```
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
    #include <spdlog/details/udp_client-windows.h>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](udp_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
               ...
```

[↑ Back to docs](udp_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
               ...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
               ...
```

[↑ Back to docs](udp_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `Mutex`

```

template <typename Mutex>
class udp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](udp_sink_h_docs.md)

### `memory_buf_t`

```
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
        spdlog::sinks::base_sink<Mutex>::for...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `move`

```
    udp_sink_config(std::string host, uint16_t port)
        : server_host{std::move(host)},
          server_port{port} {}
```

[↑ Back to docs](udp_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `mutex`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](udp_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](udp_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](udp_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](udp_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `override`

```

    ~udp_sink() override = default;

```

[↑ Back to docs](udp_sink_h_docs.md)


## P

### `port`

```
    std::string server_host;
    uint16_t server_port;

```

[↑ Back to docs](udp_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](udp_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
```

[↑ Back to docs](udp_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class udp_sink : public spdlog::sinks::base_sink<Mutex> {
public:
```

[↑ Back to docs](udp_sink_h_docs.md)


## R

### `return`

```
                                             sinks::udp_sink_config skin_config) {
    return Factory::template create<sinks::udp_sink_mt>(logger_name...
```

[↑ Back to docs](udp_sink_h_docs.md)


## S

### `Sends`

```
// Simple udp client sink
// Sends formatted log via udp

```

[↑ Back to docs](udp_sink_h_docs.md)

### `Simple`

```

// Simple udp client sink
// Sends formatted log via udp
```

[↑ Back to docs](udp_sink_h_docs.md)

### `send`

```
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        client_.send(formatted.data(), formatted.size());
    }
```

[↑ Back to docs](udp_sink_h_docs.md)

### `server_host`

```
struct udp_sink_config {
    std::string server_host;
    uint16_t server_port;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `server_port`

```
    std::string server_host;
    uint16_t server_port;

```

[↑ Back to docs](udp_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
               ...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](udp_sink_h_docs.md)

### `sink_config`

```

struct udp_sink_config {
    std::string server_host;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](udp_sink_h_docs.md)

### `size`

```
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        client_.send(formatted.data(), formatted.size());
    }
```

[↑ Back to docs](udp_sink_h_docs.md)

### `skin_config`

```
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
                                             sinks::udp_sink_config skin_...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_sink_h_docs.md)

### `std`

```
struct udp_sink_config {
    std::string server_host;
    uint16_t server_port;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](udp_sink_h_docs.md)

### `struct`

```

struct udp_sink_config {
    std::string server_host;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `synchronous_factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](udp_sink_h_docs.md)


## T

### `template`

```

template <typename Mutex>
class udp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](udp_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `typename`

```

template <typename Mutex>
class udp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](udp_sink_h_docs.md)


## U

### `udp`

```
#ifdef _WIN32
    #include <spdlog/details/udp_client-windows.h>
#else
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_client`

```
#ifdef _WIN32
    #include <spdlog/details/udp_client-windows.h>
#else
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> udp_logger_mt(const std::string &logger_name,
               ...
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_sink`

```

struct udp_sink_config {
    std::string server_host;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_sink_config`

```

struct udp_sink_config {
    std::string server_host;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_sink_mt`

```

using udp_sink_mt = udp_sink<std::mutex>;
using udp_sink_st = udp_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](udp_sink_h_docs.md)

### `udp_sink_st`

```
using udp_sink_mt = udp_sink<std::mutex>;
using udp_sink_st = udp_sink<spdlog::details::null_mutex>;

```

[↑ Back to docs](udp_sink_h_docs.md)

### `uint16_t`

```
    std::string server_host;
    uint16_t server_port;

```

[↑ Back to docs](udp_sink_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_sink_h_docs.md)

### `using`

```

using udp_sink_mt = udp_sink<std::mutex>;
using udp_sink_st = udp_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](udp_sink_h_docs.md)


## V

### `via`

```
// Simple udp client sink
// Sends formatted log via udp

```

[↑ Back to docs](udp_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](udp_sink_h_docs.md)


## W

### `windows`

```
#ifdef _WIN32
    #include <spdlog/details/udp_client-windows.h>
#else
```

[↑ Back to docs](udp_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
