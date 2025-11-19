# Keywords Index: threadutil.h

**Source:** `benchmark/common/threadutil.h`
**Total Keywords:** 40

---


## A

### `access`

```

// Encapsulates methods for thread access.
class ThreadUtil {
```

[↑ Back to docs](threadutil_h_docs.md)


## B

### `bool`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)


## C

### `CPU_SET`

```
        CPU_ZERO(&cpu_set);
        CPU_SET(cpu_id, &cpu_set);

```

[↑ Back to docs](threadutil_h_docs.md)

### `CPU_ZERO`

```
        cpu_set_t cpu_set;
        CPU_ZERO(&cpu_set);
        CPU_SET(cpu_id, &cpu_set);
```

[↑ Back to docs](threadutil_h_docs.md)

### `Can`

```
        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std:...
```

[↑ Back to docs](threadutil_h_docs.md)

### `cerr`

```
        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std:...
```

[↑ Back to docs](threadutil_h_docs.md)

### `chrono`

```

#include <chrono>
#include <cstdint>
```

[↑ Back to docs](threadutil_h_docs.md)

### `class`

```
// Encapsulates methods for thread access.
class ThreadUtil {
public:
```

[↑ Back to docs](threadutil_h_docs.md)

### `const`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)

### `cpu_id`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)

### `cpu_set`

```
#else
        cpu_set_t cpu_set;
        CPU_ZERO(&cpu_set);
```

[↑ Back to docs](threadutil_h_docs.md)

### `cpu_set_t`

```
#else
        cpu_set_t cpu_set;
        CPU_ZERO(&cpu_set);
```

[↑ Back to docs](threadutil_h_docs.md)

### `cstdint`

```
#include <chrono>
#include <cstdint>
#include <iostream>
```

[↑ Back to docs](threadutil_h_docs.md)


## D

### `defined`

```
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
        return false;
```

[↑ Back to docs](threadutil_h_docs.md)


## E

### `Encapsulates`

```

// Encapsulates methods for thread access.
class ThreadUtil {
```

[↑ Back to docs](threadutil_h_docs.md)

### `else`

```
        return false;
#else
        cpu_set_t cpu_set;
```

[↑ Back to docs](threadutil_h_docs.md)

### `endif`

```
        return true;
#endif
    }
```

[↑ Back to docs](threadutil_h_docs.md)

### `endl`

```
        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std:...
```

[↑ Back to docs](threadutil_h_docs.md)


## F

### `false`

```
#if defined(__APPLE__)
        return false;
#else
```

[↑ Back to docs](threadutil_h_docs.md)

### `for`

```

// Encapsulates methods for thread access.
class ThreadUtil {
```

[↑ Back to docs](threadutil_h_docs.md)


## I

### `include`

```

#include <chrono>
#include <cstdint>
```

[↑ Back to docs](threadutil_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](threadutil_h_docs.md)

### `iostream`

```
#include <cstdint>
#include <iostream>
#include <thread>
```

[↑ Back to docs](threadutil_h_docs.md)


## M

### `methods`

```

// Encapsulates methods for thread access.
class ThreadUtil {
```

[↑ Back to docs](threadutil_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](threadutil_h_docs.md)

### `native_handle`

```

        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std...
```

[↑ Back to docs](threadutil_h_docs.md)

### `not`

```
        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std:...
```

[↑ Back to docs](threadutil_h_docs.md)


## O

### `once`

```
#pragma once

```

[↑ Back to docs](threadutil_h_docs.md)


## P

### `pin`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](threadutil_h_docs.md)

### `pthread_setaffinity_np`

```

        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std...
```

[↑ Back to docs](threadutil_h_docs.md)

### `public`

```
class ThreadUtil {
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
```

[↑ Back to docs](threadutil_h_docs.md)


## R

### `return`

```
#if defined(__APPLE__)
        return false;
#else
```

[↑ Back to docs](threadutil_h_docs.md)


## S

### `sizeof`

```

        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std...
```

[↑ Back to docs](threadutil_h_docs.md)

### `static`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdint>
#include <iostream>
```

[↑ Back to docs](threadutil_h_docs.md)


## T

### `ThreadUtil`

```
// Encapsulates methods for thread access.
class ThreadUtil {
public:
```

[↑ Back to docs](threadutil_h_docs.md)

### `thread`

```
#include <iostream>
#include <thread>

```

[↑ Back to docs](threadutil_h_docs.md)

### `true`

```
        }
        return true;
#endif
```

[↑ Back to docs](threadutil_h_docs.md)


## U

### `uint16_t`

```
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
