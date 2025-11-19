# Keywords Index: argv.h

**Source:** `third_party/spdlog/include/spdlog/cfg/argv.h`
**Total Keywords:** 73

---


## A

### `all`

```
//
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"
```

[↑ Back to docs](argv_h_docs.md)

### `and`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)

### `arg`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `argc`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)

### `args`

```

// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
```

[↑ Back to docs](argv_h_docs.md)

### `argv`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `auto`

```
        if (arg.find(spdlog_level_prefix) == 0) {
            auto levels_string = arg.substr(spdlog_level_prefix.size());
            helpers::load_l...
```

[↑ Back to docs](argv_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)

### `cfg`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](argv_h_docs.md)

### `char`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)

### `const`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)

### `const_cast`

```
inline void load_argv_levels(int argc, char **argv) {
    load_argv_levels(argc, const_cast<const char **>(argv));
}
```

[↑ Back to docs](argv_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `debug`

```
//
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"
```

[↑ Back to docs](argv_h_docs.md)

### `details`

```
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/registry.h>

```

[↑ Back to docs](argv_h_docs.md)


## E

### `each`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `entry`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `example`

```
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"

```

[↑ Back to docs](argv_h_docs.md)

### `except`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)

### `exe`

```
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"

```

[↑ Back to docs](argv_h_docs.md)


## F

### `find`

```
        std::string arg = argv[i];
        if (arg.find(spdlog_level_prefix) == 0) {
            auto levels_string = arg.substr(spdlog_level_prefix.s...
```

[↑ Back to docs](argv_h_docs.md)

### `for`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)


## H

### `helpers`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](argv_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)


## I

### `Init`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `include`

```
#pragma once
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](argv_h_docs.md)

### `info`

```
// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"

```

[↑ Back to docs](argv_h_docs.md)

### `init`

```

// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
```

[↑ Back to docs](argv_h_docs.md)

### `inline`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)

### `int`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `level`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `levels`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `levels_string`

```
        if (arg.find(spdlog_level_prefix) == 0) {
            auto levels_string = arg.substr(spdlog_level_prefix.size());
            helpers::load_l...
```

[↑ Back to docs](argv_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `load_argv_levels`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)

### `load_levels`

```
            auto levels_string = arg.substr(spdlog_level_prefix.size());
            helpers::load_levels(levels_string);
        }
```

[↑ Back to docs](argv_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)

### `logger1`

```

// set logger1 to trace level
// example.exe "SPDLOG_LEVEL=logger1=trace"
```

[↑ Back to docs](argv_h_docs.md)

### `logger2`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)

### `loggers`

```
//
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"
```

[↑ Back to docs](argv_h_docs.md)

### `logging`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace cfg {
```

[↑ Back to docs](argv_h_docs.md)


## O

### `off`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)

### `once`

```

#pragma once
#include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](argv_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)


## P

### `pragma`

```

#pragma once
#include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](argv_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)


## R

### `registry`

```
#include <spdlog/cfg/helpers.h>
#include <spdlog/details/registry.h>

```

[↑ Back to docs](argv_h_docs.md)


## S

### `SPDLOG_LEVEL`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `search`

```

// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
```

[↑ Back to docs](argv_h_docs.md)

### `set`

```
//
// set all loggers to debug level:
// example.exe "SPDLOG_LEVEL=debug"
```

[↑ Back to docs](argv_h_docs.md)

### `size`

```
        if (arg.find(spdlog_level_prefix) == 0) {
            auto levels_string = arg.substr(spdlog_level_prefix.size());
            helpers::load_l...
```

[↑ Back to docs](argv_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](argv_h_docs.md)

### `spdlog_level_prefix`

```
inline void load_argv_levels(int argc, const char **argv) {
    const std::string spdlog_level_prefix = "SPDLOG_LEVEL=";
    for (int i = 1; i < argc;...
```

[↑ Back to docs](argv_h_docs.md)

### `starts`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `std`

```
inline void load_argv_levels(int argc, const char **argv) {
    const std::string spdlog_level_prefix = "SPDLOG_LEVEL=";
    for (int i = 1; i < argc;...
```

[↑ Back to docs](argv_h_docs.md)

### `string`

```
inline void load_argv_levels(int argc, const char **argv) {
    const std::string spdlog_level_prefix = "SPDLOG_LEVEL=";
    for (int i = 1; i < argc;...
```

[↑ Back to docs](argv_h_docs.md)

### `substr`

```
        if (arg.find(spdlog_level_prefix) == 0) {
            auto levels_string = arg.substr(spdlog_level_prefix.size());
            helpers::load_l...
```

[↑ Back to docs](argv_h_docs.md)


## T

### `that`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `trace`

```

// set logger1 to trace level
// example.exe "SPDLOG_LEVEL=logger1=trace"
```

[↑ Back to docs](argv_h_docs.md)

### `turn`

```

// turn off all logging except for logger1 and logger2:
// example.exe "SPDLOG_LEVEL=off,logger1=debug,logger2=info"
```

[↑ Back to docs](argv_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](argv_h_docs.md)

### `use`

```

// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
```

[↑ Back to docs](argv_h_docs.md)

### `using`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)


## V

### `void`

```
// search for SPDLOG_LEVEL= in the args and use it to init the levels
inline void load_argv_levels(int argc, const char **argv) {
    const std::strin...
```

[↑ Back to docs](argv_h_docs.md)


## W

### `with`

```
//
// Init log levels using each argv entry that starts with "SPDLOG_LEVEL="
//
```

[↑ Back to docs](argv_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
