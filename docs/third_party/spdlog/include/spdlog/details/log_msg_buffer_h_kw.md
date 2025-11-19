# Keywords Index: log_msg_buffer.h

**Source:** `third_party/spdlog/include/spdlog/details/log_msg_buffer.h`
**Total Keywords:** 55

---


## B

### `buffer`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `class`

```

class SPDLOG_API log_msg_buffer : public log_msg {
    memory_buf_t buffer;
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `const`

```
    log_msg_buffer() = default;
    explicit log_msg_buffer(const log_msg &orig_msg);
    log_msg_buffer(const log_msg_buffer &other);
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `data`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `default`

```
public:
    log_msg_buffer() = default;
    explicit log_msg_buffer(const log_msg &orig_msg);
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `details`

```

#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## E

### `Extend`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `endif`

```
    #include "log_msg_buffer-inl.h"
#endif

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `explicit`

```
    log_msg_buffer() = default;
    explicit log_msg_buffer(const log_msg &orig_msg);
    log_msg_buffer(const log_msg_buffer &other);
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## H

### `holds`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg_buffer-inl.h"
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `include`

```

#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg_buffer-inl.h"
#endif
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `internal`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `its`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `log_msg`

```

#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `log_msg_buffer`

```

class SPDLOG_API log_msg_buffer : public log_msg {
    memory_buf_t buffer;
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `memory_buf_t`

```
class SPDLOG_API log_msg_buffer : public log_msg {
    memory_buf_t buffer;
    void update_string_views();
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `needed`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `operator`

```
    log_msg_buffer(log_msg_buffer &&other) SPDLOG_NOEXCEPT;
    log_msg_buffer &operator=(const log_msg_buffer &other);
    log_msg_buffer &operator=(...
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `orig_msg`

```
    log_msg_buffer() = default;
    explicit log_msg_buffer(const log_msg &orig_msg);
    log_msg_buffer(const log_msg_buffer &other);
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `other`

```
    explicit log_msg_buffer(const log_msg &orig_msg);
    log_msg_buffer(const log_msg_buffer &other);
    log_msg_buffer(log_msg_buffer &&other) SPDL...
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## P

### `payload`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `points`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `public`

```

class SPDLOG_API log_msg_buffer : public log_msg {
    memory_buf_t buffer;
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API log_msg_buffer : public log_msg {
    memory_buf_t buffer;
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg_buffer-inl.h"
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `SPDLOG_NOEXCEPT`

```
    log_msg_buffer(const log_msg_buffer &other);
    log_msg_buffer(log_msg_buffer &&other) SPDLOG_NOEXCEPT;
    log_msg_buffer &operator=(const log_m...
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `since`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `stack`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `store`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `string_views`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## T

### `This`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `that`

```
// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_buffer_h_docs.md)

### `update_string_views`

```
    memory_buf_t buffer;
    void update_string_views();

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## V

### `void`

```
    memory_buf_t buffer;
    void update_string_views();

```

[↑ Back to docs](log_msg_buffer_h_docs.md)


## W

### `with`

```

// Extend log_msg with internal buffer to store its payload.
// This is needed since log_msg holds string_views that points to stack data.
```

[↑ Back to docs](log_msg_buffer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
