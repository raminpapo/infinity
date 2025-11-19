# Keywords Index: mongo_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/mongo_sink.h`
**Total Keywords:** 122

---


## A

### `and`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `auto`

```
        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                    ...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## B

### `Building`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `b_date`

```
        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                    ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `base_sink`

```
#include "spdlog/details/log_msg.h"
#include "spdlog/sinks/base_sink.h"
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `begin`

```
                                  << msg.level << "message"
                                  << std::string(msg.payload.begin(), msg.payload.end())
 ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `below`

```
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `bsoncxx`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `builder`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `building`

```
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
```

[↑ Back to docs](mongo_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `Custom`

```
//
// Custom sink for mongodb
// Building and using requires mongocxx library.
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `catch`

```
        : mongo_sink(std::make_shared<mongocxx::instance>(), db_name, collection_name, uri) {
    } catch (const std::exception &e) {
        throw_sp...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `check`

```
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `client`

```

#include <mongocxx/client.hpp>
#include <mongocxx/instance.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `client_`

```
        try {
            client_ = spdlog::details::make_unique<mongocxx::client>(mongocxx::uri{uri});
        } catch (const std::exception &e) {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `coll_name_`

```
          db_name_(db_name),
          coll_name_(collection_name) {
        try {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `collection`

```
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
               const std::string &uri = "mongodb://local...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `collection_name`

```
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
               const std::string &uri = "mongodb://local...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `common`

```

#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `const`

```
public:
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `create`

```
    const std::string &uri = "mongodb://localhost:27017") {
    return Factory::template create<sinks::mongo_sink_mt>(logger_name, db_name, collection...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `data`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `database`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `db_name`

```
public:
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `db_name_`

```
        : instance_(std::move(instance)),
          db_name_(db_name),
          coll_name_(collection_name) {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `details`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `doc`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `document`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)


## E

### `Error`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `end`

```
                                  << msg.level << "message"
                                  << std::string(msg.payload.begin(), msg.payload.end())
 ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `exception`

```
        : mongo_sink(std::make_shared<mongocxx::instance>(), db_name, collection_name, uri) {
    } catch (const std::exception &e) {
        throw_sp...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## F

### `Factory`

```

template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> mongo_logger_mt(
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `For`

```
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `finalize`

```
        using bsoncxx::builder::stream::document;
        using bsoncxx::builder::stream::finalize;

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `flush_`

```

    ~mongo_sink() { flush_(); }

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `fmt_lib`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `for`

```
//
// Custom sink for mongodb
// Building and using requires mongocxx library.
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `format`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)


## H

### `hpp`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)


## I

### `include`

```

#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> mongo_logger_mt(
    const std::string &logger_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `insert_one`

```
                                  << "thread_id" << static_cast<int>(msg.thread_id) << finalize;
            client_->database(db_name_).collection(co...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `installation`

```
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
//
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `instance`

```
#include <mongocxx/client.hpp>
#include <mongocxx/instance.hpp>
#include <mongocxx/uri.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `instance_`

```
               const std::string &uri = "mongodb://localhost:27017")
        : instance_(std::move(instance)),
          db_name_(db_name),
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `int`

```
                                  << std::string(msg.logger_name.begin(), msg.logger_name.end())
                                  << "thread_id" << s...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `level`

```
        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                    ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `level_num`

```
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                                  << level::to_string_...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `library`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `localhost`

```
               const std::string &collection_name,
               const std::string &uri = "mongodb://localhost:27017") try
        : mongo_sink(std::...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `log_msg`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `logger`

```
                                  << std::string(msg.payload.begin(), msg.payload.end())
                                  << "logger_name"
          ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `logger_name`

```
                                  << std::string(msg.payload.begin(), msg.payload.end())
                                  << "logger_name"
          ...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `Mutex`

```
namespace sinks {
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `make_shared`

```
               const std::string &uri = "mongodb://localhost:27017") try
        : mongo_sink(std::make_shared<mongocxx::instance>(), db_name, collect...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `make_unique`

```
        try {
            client_ = spdlog::details::make_unique<mongocxx::client>(mongocxx::uri{uri});
        } catch (const std::exception &e) {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `message`

```
                                  << level::to_string_view(msg.level).data() << "level_num"
                                  << msg.level << "message...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongo_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> mongo_logger_mt(
    const std::string &logger_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongo_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> mongo_logger_st(
    const std::string &logger_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongo_sink`

```
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongo_sink_mt`

```
#include <mutex>
using mongo_sink_mt = mongo_sink<std::mutex>;
using mongo_sink_st = mongo_sink<spdlog::details::null_mutex>;
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongo_sink_st`

```
using mongo_sink_mt = mongo_sink<std::mutex>;
using mongo_sink_st = mongo_sink<spdlog::details::null_mutex>;

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongocxx`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mongodb`

```
//
// Custom sink for mongodb
// Building and using requires mongocxx library.
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `move`

```
               const std::string &uri = "mongodb://localhost:27017")
        : instance_(std::move(instance)),
          db_name_(db_name),
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `msg`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `mutex`

```

#include "spdlog/details/null_mutex.h"
#include <mutex>
```

[↑ Back to docs](mongo_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `null_mutex`

```

#include "spdlog/details/null_mutex.h"
#include <mutex>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `nullptr`

```

        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
```

[↑ Back to docs](mongo_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `opening`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using bsoncxx::builder::stream::document;
```

[↑ Back to docs](mongo_sink_h_docs.md)


## P

### `payload`

```
                                  << msg.level << "message"
                                  << std::string(msg.payload.begin(), msg.payload.end())
 ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `private`

```

private:
    std::shared_ptr<mongocxx::instance> instance_;
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](mongo_sink_h_docs.md)


## R

### `requires`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `return`

```
    const std::string &uri = "mongodb://localhost:27017") {
    return Factory::template create<sinks::mongo_sink_mt>(logger_name, db_name, collection...
```

[↑ Back to docs](mongo_sink_h_docs.md)


## S

### `shared_ptr`

```

    mongo_sink(std::shared_ptr<mongocxx::instance> instance,
               const std::string &db_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `sink`

```
//
// Custom sink for mongodb
// Building and using requires mongocxx library.
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using bsoncxx::builder::stream::document;
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `sinks`

```
#include "spdlog/details/log_msg.h"
#include "spdlog/sinks/base_sink.h"
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `static_cast`

```
                                  << std::string(msg.logger_name.begin(), msg.logger_name.end())
                                  << "thread_id" << s...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `std`

```
public:
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `stream`

```

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `string`

```
public:
    mongo_sink(const std::string &db_name,
               const std::string &collection_name,
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `synchronous_factory`

```
#include "spdlog/sinks/base_sink.h"
#include <spdlog/details/synchronous_factory.h>

```

[↑ Back to docs](mongo_sink_h_docs.md)


## T

### `template`

```
namespace sinks {
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `thread_id`

```
                                  << std::string(msg.logger_name.begin(), msg.logger_name.end())
                                  << "thread_id" << s...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `throw_spdlog_ex`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `time`

```
        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                    ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `timestamp`

```
        if (client_ != nullptr) {
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                    ...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `to_string_view`

```
            auto doc = document{} << "timestamp" << bsoncxx::types::b_date(msg.time) << "level"
                                  << level::to_string_...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `try`

```
               const std::string &collection_name,
               const std::string &uri = "mongodb://localhost:27017") try
        : mongo_sink(std::...
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `typename`

```
namespace sinks {
template <typename Mutex>
class mongo_sink : public base_sink<Mutex> {
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `types`

```
#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/types.hpp>
#include <bsoncxx/view_or_value.hpp>
```

[↑ Back to docs](mongo_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `unique_ptr`

```
    std::string coll_name_;
    std::unique_ptr<mongocxx::client> client_ = nullptr;
};
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `uri`

```
#include <mongocxx/instance.hpp>
#include <mongocxx/uri.hpp>

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `url`

```
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
// http://mongocxx.org/mongocxx-v3/installation/
```

[↑ Back to docs](mongo_sink_h_docs.md)

### `using`

```
// Custom sink for mongodb
// Building and using requires mongocxx library.
// For building mongocxx library check the url below
```

[↑ Back to docs](mongo_sink_h_docs.md)


## V

### `view`

```
#include <bsoncxx/types.hpp>
#include <bsoncxx/view_or_value.hpp>

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `view_or_value`

```
#include <bsoncxx/types.hpp>
#include <bsoncxx/view_or_value.hpp>

```

[↑ Back to docs](mongo_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using bsoncxx::builder::stream::document;
```

[↑ Back to docs](mongo_sink_h_docs.md)


## W

### `what`

```
    } catch (const std::exception &e) {
        throw_spdlog_ex(fmt_lib::format("Error opening database: {}", e.what()));
    }
```

[↑ Back to docs](mongo_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
