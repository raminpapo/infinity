# Keywords Index: async_logger-inl.h

**Source:** `third_party/spdlog/include/spdlog/async_logger-inl.h`
**Total Keywords:** 94

---


## A

### `actual`

```
//
// backend functions - called from the thread pool to do the actual job
//
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `anymore`

```
else {
    throw_spdlog_ex("async log: thread pool doesn't exist anymore");
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `async`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
#endif
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `async_logger`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
#endif
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `async_overflow_policy`

```
                                                 std::weak_ptr<details::thread_pool> tp,
                                                 async_overfl...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `auto`

```
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## B

### `backend`

```
//
// backend functions - called from the thread pool to do the actual job
//
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `backend_flush_`

```
    if (should_flush_(msg)) {
        backend_flush_();
    }
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `backend_sink_it_`

```
//
SPDLOG_INLINE void spdlog::async_logger::backend_sink_it_(const details::log_msg &msg) {
    for (auto &sink : sinks_) {
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `begin`

```
    : async_logger(std::move(logger_name),
                   sinks_list.begin(),
                   sinks_list.end(),
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `called`

```
//
// backend functions - called from the thread pool to do the actual job
//
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `clone`

```

SPDLOG_INLINE std::shared_ptr<spdlog::logger> spdlog::async_logger::clone(std::string new_name) {
    auto cloned = std::make_shared<spdlog::async_lo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `cloned`

```
SPDLOG_INLINE std::shared_ptr<spdlog::logger> spdlog::async_logger::clone(std::string new_name) {
    auto cloned = std::make_shared<spdlog::async_log...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `const`

```
// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto poo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `details`

```

#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `doesn`

```
else {
    throw_spdlog_ex("async log: thread pool doesn't exist anymore");
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## E

### `else`

```
}
else {
    throw_spdlog_ex("async log: thread pool doesn't exist anymore");
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `end`

```
    #include <spdlog/async_logger.h>
#endif

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `endif`

```
    #include <spdlog/async_logger.h>
#endif

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `exist`

```
else {
    throw_spdlog_ex("async log: thread pool doesn't exist anymore");
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## F

### `flush`

```

// send flush request to the thread pool
SPDLOG_INLINE void spdlog::async_logger::flush_(){
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `flush_`

```
// send flush request to the thread pool
SPDLOG_INLINE void spdlog::async_logger::flush_(){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `for`

```
SPDLOG_INLINE void spdlog::async_logger::backend_sink_it_(const details::log_msg &msg) {
    for (auto &sink : sinks_) {
        if (sink->should_log(...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `from`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_log(shared_from_this(), msg, overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `functions`

```
//
// backend functions - called from the thread pool to do the actual job
//
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
#endif
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## J

### `job`

```
//
// backend functions - called from the thread pool to do the actual job
//
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `level`

```
    for (auto &sink : sinks_) {
        if (sink->should_log(msg.level)) {
            SPDLOG_TRY { sink->log(msg); }
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `lock`

```
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `log_msg`

```
// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto poo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `logger`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
#endif
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `logger_name`

```

SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `make_shared`

```
SPDLOG_INLINE std::shared_ptr<spdlog::logger> spdlog::async_logger::clone(std::string new_name) {
    auto cloned = std::make_shared<spdlog::async_log...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `memory`

```

#include <memory>
#include <string>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `message`

```

// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `move`

```
                                                 async_overflow_policy overflow_policy)
    : async_logger(std::move(logger_name),
                   ...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `msg`

```
// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto poo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## N

### `name_`

```
    auto cloned = std::make_shared<spdlog::async_logger>(*this);
    cloned->name_ = std::move(new_name);
    return cloned;
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `new_name`

```

SPDLOG_INLINE std::shared_ptr<spdlog::logger> spdlog::async_logger::clone(std::string new_name) {
    auto cloned = std::make_shared<spdlog::async_lo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `overflow_policy`

```
                                                 std::weak_ptr<details::thread_pool> tp,
                                                 async_overfl...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `overflow_policy_`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_log(shared_from_this(), msg, overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## P

### `pool`

```

#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `pool_ptr`

```
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `post_flush`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_flush(shared_from_this(), overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `post_log`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_log(shared_from_this(), msg, overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## R

### `request`

```

// send flush request to the thread pool
SPDLOG_INLINE void spdlog::async_logger::flush_(){
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `return`

```
    cloned->name_ = std::move(new_name);
    return cloned;
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/async_logger.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `SPDLOG_LOGGER_CATCH`

```
}
SPDLOG_LOGGER_CATCH(msg.source)
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `SPDLOG_TRY`

```
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `send`

```

// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `shared_from_this`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_log(shared_from_this(), msg, overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `shared_ptr`

```

SPDLOG_INLINE std::shared_ptr<spdlog::logger> spdlog::async_logger::clone(std::string new_name) {
    auto cloned = std::make_shared<spdlog::async_lo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `should_flush_`

```

    if (should_flush_(msg)) {
        backend_flush_();
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `should_log`

```
    for (auto &sink : sinks_) {
        if (sink->should_log(msg.level)) {
            SPDLOG_TRY { sink->log(msg); }
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `single_sink`

```
SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sink_ptr single_sink,
     ...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sink`

```
#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sink_it_`

```
// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto poo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sink_ptr`

```
SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sink_ptr single_sink,
     ...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sinks`

```
#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sinks_`

```
SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list,...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sinks_init_list`

```
SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list,...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `sinks_list`

```
SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list,...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `source_loc`

```
}
SPDLOG_LOGGER_CATCH(source_loc())
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `std`

```

SPDLOG_INLINE spdlog::async_logger::async_logger(std::string logger_name,
                                                 sinks_init_list sinks_list...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `string`

```
#include <memory>
#include <string>

```

[↑ Back to docs](async_logger-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `this`

```
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_ptr -> post_log(shared_from_this(), msg, overflow_policy_);
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `thread`

```

#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `thread_pool`

```

#include <spdlog/details/thread_pool.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `thread_pool_`

```
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto pool_ptr = thread_pool_.lock()){
        pool_...
```

[↑ Back to docs](async_logger-inl_h_docs.md)

### `throw_spdlog_ex`

```
else {
    throw_spdlog_ex("async log: thread pool doesn't exist anymore");
}
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger-inl_h_docs.md)


## V

### `void`

```
// send the log message to the thread pool
SPDLOG_INLINE void spdlog::async_logger::sink_it_(const details::log_msg &msg){
    SPDLOG_TRY{if (auto poo...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


## W

### `weak_ptr`

```
                                                 sinks_init_list sinks_list,
                                                 std::weak_ptr<details::t...
```

[↑ Back to docs](async_logger-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
