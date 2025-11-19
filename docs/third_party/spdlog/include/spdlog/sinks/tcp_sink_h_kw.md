# Keywords Index: tcp_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/tcp_sink.h`
**Total Keywords:** 109

---


## A

### `address`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `and`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `attempt`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `behaviour`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `bool`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)


## C

### `Connects`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `call`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `can`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `chrono`

```

#include <chrono>
#include <functional>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class tcp_sink : public spdlog::sinks::base_sink<Mutex> {
public:
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `client`

```
#ifdef _WIN32
    #include <spdlog/details/tcp_client-windows.h>
#else
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `client_`

```
        if (!config_.lazy_connect) {
            this->client_.connect(config_.server_host, config_.server_port);
        }
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `complicated`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `config_`

```
    explicit tcp_sink(tcp_sink_config sink_config)
        : config_{std::move(sink_config)} {
        if (!config_.lazy_connect) {
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `connect`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `connection`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `const`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `construction`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `data`

```
        }
        client_.send(formatted.data(), formatted.size());
    }
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `default`

```

    ~tcp_sink() override = default;

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `drops`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## E

### `else`

```
    #include <spdlog/details/tcp_client-windows.h>
#else
    #include <spdlog/details/tcp_client.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `endif`

```
    #include <spdlog/details/tcp_client.h>
#endif

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `explicit`

```

    explicit tcp_sink(tcp_sink_config sink_config)
        : config_{std::move(sink_config)} {
```

[↑ Back to docs](tcp_sink_h_docs.md)


## F

### `failed`

```
public:
    // connect to tcp host/port or throw if failed
    // host can be hostname or ip address
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `false`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `first`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}
    tcp_sink_config config_;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `format`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `formatted`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `formatter_`

```
        spdlog::memory_buf_t formatted;
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        if (!client_.is_connected...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <mutex>
```

[↑ Back to docs](tcp_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `get`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## H

### `host`

```
struct tcp_sink_config {
    std::string server_host;
    int server_port;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `hostname`

```
    // connect to tcp host/port or throw if failed
    // host can be hostname or ip address

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)


## I

### `ifdef`

```
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
    #include <spdlog/details/tcp_client-windows.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `inherit`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `instead`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `int`

```
    std::string server_host;
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `is_connected`

```
        spdlog::sinks::base_sink<Mutex>::formatter_->format(msg, formatted);
        if (!client_.is_connected()) {
            client_.connect(config...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `lazy_connect`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](tcp_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `Mutex`

```

template <typename Mutex>
class tcp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `memory_buf_t`

```
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
        spdlog::sinks::base_sink<Mutex>::for...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `method`

```
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
// sink_it_ method.

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `more`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `move`

```
    tcp_sink_config(std::string host, int port)
        : server_host{std::move(host)},
          server_port{port} {}
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `mutex`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `needed`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/common.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](tcp_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `override`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## P

### `port`

```
    std::string server_host;
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class tcp_sink : public spdlog::sinks::base_sink<Mutex> {
public:
```

[↑ Back to docs](tcp_sink_h_docs.md)


## R

### `reconnect`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `remote`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `responses`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)


## S

### `Simple`

```

// Simple tcp client sink
// Connects to remote address and send the formatted log.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `send`

```
// Simple tcp client sink
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `server_host`

```
struct tcp_sink_config {
    std::string server_host;
    int server_port;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `server_port`

```
    std::string server_host;
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `sink_config`

```

struct tcp_sink_config {
    std::string server_host;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `sink_it_`

```
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
// sink_it_ method.

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
#ifdef _WIN32
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `size`

```
        }
        client_.send(formatted.data(), formatted.size());
    }
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `std`

```
struct tcp_sink_config {
    std::string server_host;
    int server_port;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `struct`

```

struct tcp_sink_config {
    std::string server_host;
```

[↑ Back to docs](tcp_sink_h_docs.md)


## T

### `tcp`

```
#ifdef _WIN32
    #include <spdlog/details/tcp_client-windows.h>
#else
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `tcp_client`

```
#ifdef _WIN32
    #include <spdlog/details/tcp_client-windows.h>
#else
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `tcp_sink`

```

struct tcp_sink_config {
    std::string server_host;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `tcp_sink_config`

```

struct tcp_sink_config {
    std::string server_host;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `tcp_sink_mt`

```

using tcp_sink_mt = tcp_sink<std::mutex>;
using tcp_sink_st = tcp_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `tcp_sink_st`

```
using tcp_sink_mt = tcp_sink<std::mutex>;
using tcp_sink_st = tcp_sink<spdlog::details::null_mutex>;

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `template`

```

template <typename Mutex>
class tcp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `this`

```
        if (!config_.lazy_connect) {
            this->client_.connect(config_.server_host, config_.server_port);
        }
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `throw`

```
public:
    // connect to tcp host/port or throw if failed
    // host can be hostname or ip address
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `true`

```
    int server_port;
    bool lazy_connect = false;  // if true connect on first log call instead of on construction

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `typename`

```

template <typename Mutex>
class tcp_sink : public spdlog::sinks::base_sink<Mutex> {
```

[↑ Back to docs](tcp_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_sink_h_docs.md)

### `using`

```

using tcp_sink_mt = tcp_sink<std::mutex>;
using tcp_sink_st = tcp_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](tcp_sink_h_docs.md)


## V

### `void`

```
protected:
    void sink_it_(const spdlog::details::log_msg &msg) override {
        spdlog::memory_buf_t formatted;
```

[↑ Back to docs](tcp_sink_h_docs.md)


## W

### `Will`

```
// Connects to remote address and send the formatted log.
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed...
```

[↑ Back to docs](tcp_sink_h_docs.md)

### `windows`

```
#ifdef _WIN32
    #include <spdlog/details/tcp_client-windows.h>
#else
```

[↑ Back to docs](tcp_sink_h_docs.md)


## Y

### `you`

```
// Will attempt to reconnect if connection drops.
// If more complicated behaviour is needed (i.e get responses), you can inherit it and override the
...
```

[↑ Back to docs](tcp_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
