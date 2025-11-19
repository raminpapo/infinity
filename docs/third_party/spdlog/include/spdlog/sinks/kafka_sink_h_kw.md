# Keywords Index: kafka_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/kafka_sink.h`
**Total Keywords:** 131

---


## A

### `addr`

```
struct kafka_sink_config {
    std::string server_addr;
    std::string produce_topic;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `and`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `async`

```

#include "spdlog/async.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `async_factory`

```

template <typename Factory = spdlog::async_factory>
inline std::shared_ptr<spdlog::logger> kafka_logger_async_mt(
```

[↑ Back to docs](kafka_sink_h_docs.md)


## B

### `Building`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `base_sink`

```
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
#include <mutex>
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `below`

```
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafk...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `bootstrap`

```
            RdKafka::Conf::ConfResult confRes =
                conf_->set("bootstrap.servers", config_.server_addr, errstr);
            if (confRes ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `building`

```
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafk...
```

[↑ Back to docs](kafka_sink_h_docs.md)


## C

### `CONF_GLOBAL`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `CONF_OK`

```
                conf_->set("bootstrap.servers", config_.server_addr, errstr);
            if (confRes != RdKafka::Conf::CONF_OK) {
                thr...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `CONF_TOPIC`

```

            tconf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_TOPIC));
            if (tconf_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `Conf`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `ConfResult`

```
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult confRes =
                conf_->set...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `Custom`

```
//
// Custom sink for kafka
// Building and using requires librdkafka library.
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `catch`

```
            }
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `check`

```
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafk...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class kafka_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `com`

```
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafka
//
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `common`

```
#include <mutex>
#include <spdlog/common.h>

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `conf`

```
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafka
//
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `conf_`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `config`

```

struct kafka_sink_config {
    std::string server_addr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `config_`

```
    kafka_sink(kafka_sink_config config)
        : config_{std::move(config)} {
        try {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `confluentinc`

```
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafka
//
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `const`

```
            }
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `create`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `data`

```
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
                           (void *)msg.payload.data(), msg.payload.size(),...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `details`

```
#include "spdlog/async.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)


## E

### `err`

```
        try {
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `error`

```
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
        }
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `errstr`

```
        try {
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `exception`

```
            }
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
```

[↑ Back to docs](kafka_sink_h_docs.md)


## F

### `Factory`

```

template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `For`

```
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafk...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `failed`

```
                throw_spdlog_ex(
                    fmt_lib::format("conf set bootstrap.servers failed err:{}", errstr));
            }
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `flush`

```
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `flush_`

```
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `flush_timeout_ms`

```
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `fmt_lib`

```
                throw_spdlog_ex(
                    fmt_lib::format("conf set bootstrap.servers failed err:{}", errstr));
            }
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `for`

```
//
// Custom sink for kafka
// Building and using requires librdkafka library.
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `format`

```
                throw_spdlog_ex(
                    fmt_lib::format("conf set bootstrap.servers failed err:{}", errstr));
            }
```

[↑ Back to docs](kafka_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `get`

```

            producer_.reset(RdKafka::Producer::create(conf_.get(), errstr));
            if (producer_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `github`

```
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafka
//
```

[↑ Back to docs](kafka_sink_h_docs.md)


## H

### `header`

```

// kafka header
#include <librdkafka/rdkafkacpp.h>
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `https`

```
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafka
//
```

[↑ Back to docs](kafka_sink_h_docs.md)


## I

### `include`

```

#include "spdlog/async.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `instance`

```
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
        }
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `int`

```
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `int32_t`

```
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;

```

[↑ Back to docs](kafka_sink_h_docs.md)


## K

### `kafka`

```
//
// Custom sink for kafka
// Building and using requires librdkafka library.
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_logger_async_mt`

```
template <typename Factory = spdlog::async_factory>
inline std::shared_ptr<spdlog::logger> kafka_logger_async_mt(
    std::string logger_name, spdlog:...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_logger_async_st`

```
template <typename Factory = spdlog::async_factory>
inline std::shared_ptr<spdlog::logger> kafka_logger_async_st(
    std::string logger_name, spdlog:...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_st(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_sink`

```

struct kafka_sink_config {
    std::string server_addr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_sink_config`

```

struct kafka_sink_config {
    std::string server_addr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_sink_mt`

```

using kafka_sink_mt = kafka_sink<std::mutex>;
using kafka_sink_st = kafka_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `kafka_sink_st`

```
using kafka_sink_mt = kafka_sink<std::mutex>;
using kafka_sink_st = kafka_sink<spdlog::details::null_mutex>;

```

[↑ Back to docs](kafka_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `library`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `librdkafka`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `log_msg`

```
#include "spdlog/async.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `Mutex`

```

template <typename Mutex>
class kafka_sink : public base_sink<Mutex> {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `move`

```
    kafka_sink_config(std::string addr, std::string topic, int flush_timeout_ms = 1000)
        : server_addr{std::move(addr)},
          produce_topi...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `msg`

```
#include "spdlog/async.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `mutex`

```
#include "spdlog/details/log_msg.h"
#include "spdlog/details/null_mutex.h"
#include "spdlog/details/synchronous_factory.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)


## N

### `NULL`

```
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
                           (void *)msg.payload.data(), msg.payload.size(),...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `null_mutex`

```
#include "spdlog/details/log_msg.h"
#include "spdlog/details/null_mutex.h"
#include "spdlog/details/synchronous_factory.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `nullptr`

```
            tconf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_TOPIC));
            if (tconf_ == nullptr) {
                throw_spdlog_ex(fmt_l...
```

[↑ Back to docs](kafka_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
```

[↑ Back to docs](kafka_sink_h_docs.md)


## P

### `Producer`

```

            producer_.reset(RdKafka::Producer::create(conf_.get(), errstr));
            if (producer_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `payload`

```
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
                           (void *)msg.payload.data(), msg.payload.size(),...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `private`

```

private:
    kafka_sink_config config_;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `produce`

```
    std::string server_addr;
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `produce_topic`

```
    std::string server_addr;
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `producer`

```

            producer_.reset(RdKafka::Producer::create(conf_.get(), errstr));
            if (producer_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `producer_`

```

            producer_.reset(RdKafka::Producer::create(conf_.get(), errstr));
            if (producer_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class kafka_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](kafka_sink_h_docs.md)


## R

### `RK_MSG_COPY`

```
    void sink_it_(const details::log_msg &msg) override {
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
                ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `RdKafka`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `rdkafkacpp`

```
// kafka header
#include <librdkafka/rdkafkacpp.h>

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `requires`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `reset`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `return`

```
                                               spdlog::sinks::kafka_sink_config config) {
    return Factory::template create<sinks::kafka_sink_mt>(lo...
```

[↑ Back to docs](kafka_sink_h_docs.md)


## S

### `server_addr`

```
struct kafka_sink_config {
    std::string server_addr;
    std::string produce_topic;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `servers`

```
            RdKafka::Conf::ConfResult confRes =
                conf_->set("bootstrap.servers", config_.server_addr, errstr);
            if (confRes ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `set`

```
            std::string errstr;
            conf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_GLOBAL));
            RdKafka::Conf::ConfResult conf...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> kafka_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `sink`

```
//
// Custom sink for kafka
// Building and using requires librdkafka library.
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `sinks`

```
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
#include <mutex>
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `size`

```
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
                           (void *)msg.payload.data(), msg.payload.size(),...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `std`

```
struct kafka_sink_config {
    std::string server_addr;
    std::string produce_topic;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `string`

```
struct kafka_sink_config {
    std::string server_addr;
    std::string produce_topic;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `struct`

```

struct kafka_sink_config {
    std::string server_addr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `synchronous_factory`

```
#include "spdlog/details/null_mutex.h"
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](kafka_sink_h_docs.md)


## T

### `Topic`

```
            }
            topic_.reset(RdKafka::Topic::create(producer_.get(), config_.produce_topic,
                                                ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `tconf_`

```

            tconf_.reset(RdKafka::Conf::create(RdKafka::Conf::CONF_TOPIC));
            if (tconf_ == nullptr) {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `template`

```

template <typename Mutex>
class kafka_sink : public base_sink<Mutex> {
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `throw_spdlog_ex`

```
            if (confRes != RdKafka::Conf::CONF_OK) {
                throw_spdlog_ex(
                    fmt_lib::format("conf set bootstrap.servers ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `topic`

```
    std::string server_addr;
    std::string produce_topic;
    int32_t flush_timeout_ms = 1000;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `topic_`

```
            }
            topic_.reset(RdKafka::Topic::create(producer_.get(), config_.produce_topic,
                                                ...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `try`

```
        : config_{std::move(config)} {
        try {
            std::string errstr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `typename`

```

template <typename Mutex>
class kafka_sink : public base_sink<Mutex> {
```

[↑ Back to docs](kafka_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](kafka_sink_h_docs.md)

### `unique_ptr`

```
    kafka_sink_config config_;
    std::unique_ptr<RdKafka::Producer> producer_ = nullptr;
    std::unique_ptr<RdKafka::Conf> conf_ = nullptr;
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `url`

```
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
// https://github.com/confluentinc/librdkafk...
```

[↑ Back to docs](kafka_sink_h_docs.md)

### `using`

```
// Custom sink for kafka
// Building and using requires librdkafka library.
// For building librdkafka library check the url below
```

[↑ Back to docs](kafka_sink_h_docs.md)


## V

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        producer_->produce(topic_.get(), 0, RdKafka::Producer::RK_MSG_COPY,
```

[↑ Back to docs](kafka_sink_h_docs.md)


## W

### `what`

```
        } catch (const std::exception &e) {
            throw_spdlog_ex(fmt_lib::format("error create kafka instance: {}", e.what()));
        }
```

[↑ Back to docs](kafka_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
