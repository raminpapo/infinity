# Keywords Index: synchronous_factory.h

**Source:** `third_party/spdlog/include/spdlog/details/synchronous_factory.h`
**Total Keywords:** 50

---


## A

### `args`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `auto`

```
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
        auto sink = std::make_shared<Sink>(std::forwa...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `class`

```
// Default logger factory-  creates synchronous loggers
class logger;

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `create`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `creates`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## D

### `Default`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `details`

```
        auto new_logger = std::make_shared<spdlog::logger>(std::move(logger_name), std::move(sink));
        details::registry::instance().initialize_...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## F

### `factory`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `forward`

```
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
        auto sink = std::make_shared<Sink>(std::forwa...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)


## I

### `include`

```

#include "registry.h"

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `initialize_logger`

```
        auto new_logger = std::make_shared<spdlog::logger>(std::move(logger_name), std::move(sink));
        details::registry::instance().initialize_...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `instance`

```
        auto new_logger = std::make_shared<spdlog::logger>(std::move(logger_name), std::move(sink));
        details::registry::instance().initialize_...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `logger`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `logger_name`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `loggers`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `make_shared`

```
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
        auto sink = std::make_shared<Sink>(std::forwa...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `move`

```
        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<spdlog::logger>(std::move(logg...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `new_logger`

```
        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<spdlog::logger>(std::move(logg...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## R

### `registry`

```

#include "registry.h"

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `return`

```
        details::registry::instance().initialize_logger(new_logger);
        return new_logger;
    }
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## S

### `Sink`

```
struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_n...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `SinkArgs`

```
struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_n...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `shared_ptr`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `sink`

```
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
        auto sink = std::make_shared<Sink>(std::forwa...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `static`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `std`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `string`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...args) {
  ...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `struct`

```

struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `synchronous`

```

// Default logger factory-  creates synchronous loggers
class logger;
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `synchronous_factory`

```

struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## T

### `template`

```
struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_n...
```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)

### `typename`

```
struct synchronous_factory {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<spdlog::logger> create(std::string logger_n...
```

[↑ Back to docs](synchronous_factory_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](synchronous_factory_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
