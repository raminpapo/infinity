# Keywords Index: log_msg_buffer-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/log_msg_buffer-inl.h`
**Total Keywords:** 47

---


## A

### `append`

```
    : log_msg{orig_msg} {
    buffer.append(logger_name.begin(), logger_name.end());
    buffer.append(payload.begin(), payload.end());
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## B

### `begin`

```
    : log_msg{orig_msg} {
    buffer.append(logger_name.begin(), logger_name.end());
    buffer.append(payload.begin(), payload.end());
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `buffer`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
#endif
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `clear`

```
    log_msg::operator=(other);
    buffer.clear();
    buffer.append(other.buffer.data(), other.buffer.data() + other.buffer.size());
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `const`

```

SPDLOG_INLINE log_msg_buffer::log_msg_buffer(const log_msg &orig_msg)
    : log_msg{orig_msg} {
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `data`

```
    buffer.clear();
    buffer.append(other.buffer.data(), other.buffer.data() + other.buffer.size());
    update_string_views();
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
#endif
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## E

### `end`

```
    #include <spdlog/details/log_msg_buffer.h>
#endif

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/log_msg_buffer.h>
#endif

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
#endif
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `log_msg`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
#endif
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `log_msg_buffer`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
#endif
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `logger_name`

```
    : log_msg{orig_msg} {
    buffer.append(logger_name.begin(), logger_name.end());
    buffer.append(payload.begin(), payload.end());
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `move`

```
    : log_msg{other},
      buffer{std::move(other.buffer)} {
    update_string_views();
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `operator`

```

SPDLOG_INLINE log_msg_buffer &log_msg_buffer::operator=(const log_msg_buffer &other) {
    log_msg::operator=(other);
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `orig_msg`

```

SPDLOG_INLINE log_msg_buffer::log_msg_buffer(const log_msg &orig_msg)
    : log_msg{orig_msg} {
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `other`

```

SPDLOG_INLINE log_msg_buffer::log_msg_buffer(const log_msg_buffer &other)
    : log_msg{other} {
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## P

### `payload`

```
    buffer.append(logger_name.begin(), logger_name.end());
    buffer.append(payload.begin(), payload.end());
    update_string_views();
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## R

### `return`

```
    update_string_views();
    return *this;
}
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE log_msg_buffer::log_msg_buffer(const log_msg &orig_msg)
    : log_msg{orig_msg} {
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_INLINE log_msg_buffer::log_msg_buffer(log_msg_buffer &&other) SPDLOG_NOEXCEPT
    : log_msg{other},
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `size`

```
    buffer.clear();
    buffer.append(other.buffer.data(), other.buffer.data() + other.buffer.size());
    update_string_views();
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `std`

```
    : log_msg{other},
      buffer{std::move(other.buffer)} {
    update_string_views();
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `string_view_t`

```
SPDLOG_INLINE void log_msg_buffer::update_string_views() {
    logger_name = string_view_t{buffer.data(), logger_name.size()};
    payload = string_vi...
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `this`

```
    update_string_views();
    return *this;
}
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)

### `update_string_views`

```
    buffer.append(payload.begin(), payload.end());
    update_string_views();
}
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


## V

### `void`

```

SPDLOG_INLINE void log_msg_buffer::update_string_views() {
    logger_name = string_view_t{buffer.data(), logger_name.size()};
```

[↑ Back to docs](log_msg_buffer-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
