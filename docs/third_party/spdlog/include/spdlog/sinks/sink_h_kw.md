# Keywords Index: sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/sink.h`
**Total Keywords:** 57

---


## A

### `all`

```
protected:
    // sink log level - default is all
    level_t level_{level::trace};
```

[↑ Back to docs](sink_h_docs.md)


## B

### `bool`

```
    level::level_enum level() const;
    bool should_log(level::level_enum msg_level) const;

```

[↑ Back to docs](sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)

### `class`

```
namespace sinks {
class SPDLOG_API sink {
public:
```

[↑ Back to docs](sink_h_docs.md)

### `const`

```
    virtual ~sink() = default;
    virtual void log(const details::log_msg &msg) = 0;
    virtual void flush() = 0;
```

[↑ Back to docs](sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `default`

```
public:
    virtual ~sink() = default;
    virtual void log(const details::log_msg &msg) = 0;
```

[↑ Back to docs](sink_h_docs.md)

### `details`

```

#include <spdlog/details/log_msg.h>
#include <spdlog/formatter.h>
```

[↑ Back to docs](sink_h_docs.md)


## E

### `endif`

```
    #include "sink-inl.h"
#endif

```

[↑ Back to docs](sink_h_docs.md)


## F

### `flush`

```
    virtual void log(const details::log_msg &msg) = 0;
    virtual void flush() = 0;
    virtual void set_pattern(const std::string &pattern) = 0;
```

[↑ Back to docs](sink_h_docs.md)

### `formatter`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/formatter.h>

```

[↑ Back to docs](sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "sink-inl.h"
```

[↑ Back to docs](sink_h_docs.md)

### `include`

```

#include <spdlog/details/log_msg.h>
#include <spdlog/formatter.h>
```

[↑ Back to docs](sink_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "sink-inl.h"
#endif
```

[↑ Back to docs](sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `level`

```

    void set_level(level::level_enum log_level);
    level::level_enum level() const;
```

[↑ Back to docs](sink_h_docs.md)

### `level_`

```

    void set_level(level::level_enum log_level);
    level::level_enum level() const;
```

[↑ Back to docs](sink_h_docs.md)

### `level_enum`

```

    void set_level(level::level_enum log_level);
    level::level_enum level() const;
```

[↑ Back to docs](sink_h_docs.md)

### `level_t`

```
    // sink log level - default is all
    level_t level_{level::trace};
};
```

[↑ Back to docs](sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)

### `log_level`

```

    void set_level(level::level_enum log_level);
    level::level_enum level() const;
```

[↑ Back to docs](sink_h_docs.md)

### `log_msg`

```

#include <spdlog/details/log_msg.h>
#include <spdlog/formatter.h>
```

[↑ Back to docs](sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)

### `msg`

```

#include <spdlog/details/log_msg.h>
#include <spdlog/formatter.h>
```

[↑ Back to docs](sink_h_docs.md)

### `msg_level`

```
    level::level_enum level() const;
    bool should_log(level::level_enum msg_level) const;

```

[↑ Back to docs](sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)


## P

### `pattern`

```
    virtual void flush() = 0;
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::for...
```

[↑ Back to docs](sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)

### `protected`

```

protected:
    // sink log level - default is all
```

[↑ Back to docs](sink_h_docs.md)

### `public`

```
class SPDLOG_API sink {
public:
    virtual ~sink() = default;
```

[↑ Back to docs](sink_h_docs.md)


## S

### `SPDLOG_API`

```
namespace sinks {
class SPDLOG_API sink {
public:
```

[↑ Back to docs](sink_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "sink-inl.h"
```

[↑ Back to docs](sink_h_docs.md)

### `set_formatter`

```
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) = 0;

```

[↑ Back to docs](sink_h_docs.md)

### `set_level`

```

    void set_level(level::level_enum log_level);
    level::level_enum level() const;
```

[↑ Back to docs](sink_h_docs.md)

### `set_pattern`

```
    virtual void flush() = 0;
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::for...
```

[↑ Back to docs](sink_h_docs.md)

### `should_log`

```
    level::level_enum level() const;
    bool should_log(level::level_enum msg_level) const;

```

[↑ Back to docs](sink_h_docs.md)

### `sink`

```

namespace sinks {
class SPDLOG_API sink {
```

[↑ Back to docs](sink_h_docs.md)

### `sink_formatter`

```
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) = 0;

```

[↑ Back to docs](sink_h_docs.md)

### `sinks`

```

namespace sinks {
class SPDLOG_API sink {
```

[↑ Back to docs](sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](sink_h_docs.md)

### `std`

```
    virtual void flush() = 0;
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::for...
```

[↑ Back to docs](sink_h_docs.md)

### `string`

```
    virtual void flush() = 0;
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::for...
```

[↑ Back to docs](sink_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `trace`

```
    // sink log level - default is all
    level_t level_{level::trace};
};
```

[↑ Back to docs](sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](sink_h_docs.md)

### `unique_ptr`

```
    virtual void set_pattern(const std::string &pattern) = 0;
    virtual void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) = 0;

```

[↑ Back to docs](sink_h_docs.md)


## V

### `virtual`

```
public:
    virtual ~sink() = default;
    virtual void log(const details::log_msg &msg) = 0;
```

[↑ Back to docs](sink_h_docs.md)

### `void`

```
    virtual ~sink() = default;
    virtual void log(const details::log_msg &msg) = 0;
    virtual void flush() = 0;
```

[↑ Back to docs](sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
