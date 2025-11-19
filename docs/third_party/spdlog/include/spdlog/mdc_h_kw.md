# Keywords Index: mdc.h

**Source:** `third_party/spdlog/include/spdlog/mdc.h`
**Total Keywords:** 84

---


## A

### `async`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)

### `auto`

```
    static std::string get(const std::string &key) {
        auto &context = get_context();
        auto it = context.find(key);
```

[↑ Back to docs](mdc_h_docs.md)


## B

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `class`

```
namespace spdlog {
class SPDLOG_API mdc {
public:
```

[↑ Back to docs](mdc_h_docs.md)

### `clear`

```

    static void clear() { get_context().clear(); }

```

[↑ Back to docs](mdc_h_docs.md)

### `common`

```

#include <spdlog/common.h>

```

[↑ Back to docs](mdc_h_docs.md)

### `const`

```

    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
```

[↑ Back to docs](mdc_h_docs.md)

### `content`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `context`

```
    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
    }
```

[↑ Back to docs](mdc_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `copy`

```
// printed by the loggers. Note: Not supported in async mode (thread local storage - so the async
// thread pool have different copy).
//
```

[↑ Back to docs](mdc_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `defined`

```

#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
```

[↑ Back to docs](mdc_h_docs.md)

### `different`

```
// printed by the loggers. Note: Not supported in async mode (thread local storage - so the async
// thread pool have different copy).
//
```

[↑ Back to docs](mdc_h_docs.md)


## E

### `end`

```
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif

```

[↑ Back to docs](mdc_h_docs.md)

### `endif`

```
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif

```

[↑ Back to docs](mdc_h_docs.md)

### `erase`

```

    static void remove(const std::string &key) { get_context().erase(key); }

```

[↑ Back to docs](mdc_h_docs.md)

### `error`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `example`

```
//
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
```

[↑ Back to docs](mdc_h_docs.md)


## F

### `find`

```
        auto &context = get_context();
        auto it = context.find(key);
        if (it != context.end()) {
```

[↑ Back to docs](mdc_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `get`

```
    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
    }
```

[↑ Back to docs](mdc_h_docs.md)

### `get_context`

```
    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
    }
```

[↑ Back to docs](mdc_h_docs.md)


## H

### `Hello`

```
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
// [mdc_key_1:mdc_val...
```

[↑ Back to docs](mdc_h_docs.md)

### `have`

```
// printed by the loggers. Note: Not supported in async mode (thread local storage - so the async
// thread pool have different copy).
//
```

[↑ Back to docs](mdc_h_docs.md)

### `header`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)


## I

### `include`

```

#include <map>
#include <string>
```

[↑ Back to docs](mdc_h_docs.md)

### `info`

```
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
// [mdc_key_1:mdc_val...
```

[↑ Back to docs](mdc_h_docs.md)


## K

### `key`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `local`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `loggers`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)


## M

### `MDC`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](mdc_h_docs.md)

### `mdc`

```
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
```

[↑ Back to docs](mdc_h_docs.md)

### `mdc_key_1`

```
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
```

[↑ Back to docs](mdc_h_docs.md)

### `mdc_map_t`

```
public:
    using mdc_map_t = std::map<std::string, std::string>;

```

[↑ Back to docs](mdc_h_docs.md)

### `mdc_value_1`

```
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
```

[↑ Back to docs](mdc_h_docs.md)

### `mode`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)


## N

### `Not`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)

### `Note`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)

### `namespace`

```

namespace spdlog {
class SPDLOG_API mdc {
```

[↑ Back to docs](mdc_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](mdc_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)


## P

### `pool`

```
// printed by the loggers. Note: Not supported in async mode (thread local storage - so the async
// thread pool have different copy).
//
```

[↑ Back to docs](mdc_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mdc_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `printed`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)

### `public`

```
class SPDLOG_API mdc {
public:
    using mdc_map_t = std::map<std::string, std::string>;
```

[↑ Back to docs](mdc_h_docs.md)

### `put`

```
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
```

[↑ Back to docs](mdc_h_docs.md)


## R

### `remove`

```

    static void remove(const std::string &key) { get_context().erase(key); }

```

[↑ Back to docs](mdc_h_docs.md)

### `requires`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `return`

```
        if (it != context.end()) {
            return it->second;
        }
```

[↑ Back to docs](mdc_h_docs.md)


## S

### `SPDLOG_API`

```
namespace spdlog {
class SPDLOG_API mdc {
public:
```

[↑ Back to docs](mdc_h_docs.md)

### `SPDLOG_NO_TLS`

```

#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
```

[↑ Back to docs](mdc_h_docs.md)

### `second`

```
        if (it != context.end()) {
            return it->second;
        }
```

[↑ Back to docs](mdc_h_docs.md)

### `simple`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mdc_h_docs.md)

### `static`

```

    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
```

[↑ Back to docs](mdc_h_docs.md)

### `std`

```
public:
    using mdc_map_t = std::map<std::string, std::string>;

```

[↑ Back to docs](mdc_h_docs.md)

### `storage`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `stored`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `string`

```
#include <map>
#include <string>

```

[↑ Back to docs](mdc_h_docs.md)

### `support`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `supported`

```
// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in as...
```

[↑ Back to docs](mdc_h_docs.md)


## T

### `This`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `thread`

```
#if defined(SPDLOG_NO_TLS)
    #error "This header requires thread local storage support, but SPDLOG_NO_TLS is defined."
#endif
```

[↑ Back to docs](mdc_h_docs.md)

### `thread_local`

```
    static mdc_map_t &get_context() {
        static thread_local mdc_map_t context;
        return context;
```

[↑ Back to docs](mdc_h_docs.md)


## U

### `Usage`

```
//
// Usage example:
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
```

[↑ Back to docs](mdc_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mdc_h_docs.md)

### `using`

```
public:
    using mdc_map_t = std::map<std::string, std::string>;

```

[↑ Back to docs](mdc_h_docs.md)


## V

### `value`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `values`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `void`

```

    static void put(const std::string &key, const std::string &value) {
        get_context()[key] = value;
```

[↑ Back to docs](mdc_h_docs.md)


## W

### `World`

```
// spdlog::mdc::put("mdc_key_1", "mdc_value_1");
// spdlog::info("Hello, {}", "World!");  // => [2024-04-26 02:08:05.040] [info]
// [mdc_key_1:mdc_val...
```

[↑ Back to docs](mdc_h_docs.md)

### `whose`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)

### `will`

```

// MDC is a simple map of key->string values stored in thread local storage whose content will be
// printed by the loggers. Note: Not supported in a...
```

[↑ Back to docs](mdc_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
