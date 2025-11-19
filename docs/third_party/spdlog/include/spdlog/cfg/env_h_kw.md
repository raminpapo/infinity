# Keywords Index: env.h

**Source:** `third_party/spdlog/include/spdlog/cfg/env.h`
**Total Keywords:** 66

---


## A

### `all`

```
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note - fallback to "info" level on unrecognized levels
//
```

[↑ Back to docs](env_h_docs.md)

### `and`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `auto`

```
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
    if (!env_val.empty()) {
```

[↑ Back to docs](env_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)

### `cfg`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](env_h_docs.md)

### `char`

```
namespace cfg {
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
```

[↑ Back to docs](env_h_docs.md)

### `const`

```
namespace cfg {
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
```

[↑ Back to docs](env_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)

### `crate`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)

### `crates`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `debug`

```
//
// set global level to debug:
// export SPDLOG_LEVEL=debug
```

[↑ Back to docs](env_h_docs.md)

### `details`

```
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/os.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](env_h_docs.md)


## E

### `Examples`

```
//
// Examples:
//
```

[↑ Back to docs](env_h_docs.md)

### `empty`

```
    auto env_val = details::os::getenv(var);
    if (!env_val.empty()) {
        helpers::load_levels(env_val);
```

[↑ Back to docs](env_h_docs.md)

### `env`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `env_logger`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)

### `env_val`

```
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
    if (!env_val.empty()) {
```

[↑ Back to docs](env_h_docs.md)

### `except`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)

### `export`

```
// set global level to debug:
// export SPDLOG_LEVEL=debug
//
```

[↑ Back to docs](env_h_docs.md)


## F

### `fallback`

```
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note - fallback to "info" level on unrecognized levels
//
```

[↑ Back to docs](env_h_docs.md)

### `for`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)

### `from`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)

### `getenv`

```
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
    if (!env_val.empty()) {
```

[↑ Back to docs](env_h_docs.md)

### `global`

```
//
// set global level to debug:
// export SPDLOG_LEVEL=debug
```

[↑ Back to docs](env_h_docs.md)


## H

### `helpers`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](env_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `https`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)


## I

### `Init`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `Inspired`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)

### `include`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](env_h_docs.md)

### `info`

```
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note - fallback to "info" level on unrecognized levels
//
```

[↑ Back to docs](env_h_docs.md)

### `inline`

```
namespace cfg {
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
```

[↑ Back to docs](env_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `level`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `levels`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `load_env_levels`

```
namespace cfg {
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
```

[↑ Back to docs](env_h_docs.md)

### `load_levels`

```
    if (!env_val.empty()) {
        helpers::load_levels(env_val);
    }
```

[↑ Back to docs](env_h_docs.md)

### `logger1`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)

### `logger2`

```

// turn off all logging except for logger1 and logger2:
// export SPDLOG_LEVEL="off,logger1=debug,logger2=info"
```

[↑ Back to docs](env_h_docs.md)

### `logging`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)


## N

### `Note`

```
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note - fallback to "info" level on unrecognized levels
//
```

[↑ Back to docs](env_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace cfg {
```

[↑ Back to docs](env_h_docs.md)


## O

### `off`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)

### `once`

```

#pragma once
#include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](env_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)


## P

### `patterns`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `pragma`

```

#pragma once
#include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](env_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)


## R

### `Rust`

```
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note ...
```

[↑ Back to docs](env_h_docs.md)

### `registry`

```
#include <spdlog/details/os.h>
#include <spdlog/details/registry.h>

```

[↑ Back to docs](env_h_docs.md)


## S

### `SPDLOG_LEVEL`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `set`

```
//
// set global level to debug:
// export SPDLOG_LEVEL=debug
```

[↑ Back to docs](env_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](env_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `turn`

```
//
// turn off all logging except for logger1:
// export SPDLOG_LEVEL="*=off,logger1=debug"
```

[↑ Back to docs](env_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](env_h_docs.md)

### `unrecognized`

```
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
// Note - fallback to "info" level on unrecognized levels
//
```

[↑ Back to docs](env_h_docs.md)


## V

### `var`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `variables`

```
//
// Init levels and patterns from env variables SPDLOG_LEVEL
// Inspired from Rust's "env_logger" crate (https://crates.io/crates/env_logger).
```

[↑ Back to docs](env_h_docs.md)

### `void`

```
namespace cfg {
inline void load_env_levels(const char* var = "SPDLOG_LEVEL") {
    auto env_val = details::os::getenv(var);
```

[↑ Back to docs](env_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
