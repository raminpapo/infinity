# Keywords Index: os.h

**Source:** `third_party/zsv/include/zsv/utils/os.h`
**Total Keywords:** 55

---


## A

### `ARRAY_SIZE`

```

#ifndef ARRAY_SIZE
#define ARRAY_SIZE(array) (sizeof(array) / sizeof(array[0]))
```

[↑ Back to docs](os_h_docs.md)

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](os_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)

### `array`

```
#ifndef ARRAY_SIZE
#define ARRAY_SIZE(array) (sizeof(array) / sizeof(array[0]))
#endif
```

[↑ Back to docs](os_h_docs.md)


## C

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)

### `char`

```

void zsv_perror(const char *);

```

[↑ Back to docs](os_h_docs.md)

### `const`

```

void zsv_perror(const char *);

```

[↑ Back to docs](os_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)


## D

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `dest`

```
#ifndef _WIN32
#define zsv_replace_file(src, dest) (rename((const char *)src, (const char *)dest))

```

[↑ Back to docs](os_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `does`

```
/**
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
```

[↑ Back to docs](os_h_docs.md)


## E

### `else`

```

#else

```

[↑ Back to docs](os_h_docs.md)

### `endif`

```
#define ARRAY_SIZE(array) (sizeof(array) / sizeof(array[0]))
#endif

```

[↑ Back to docs](os_h_docs.md)


## F

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)


## H

### `have`

```
/**
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
```

[↑ Back to docs](os_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)


## I

### `ifndef`

```

#ifndef ZSV_OS_H
#define ZSV_OS_H
```

[↑ Back to docs](os_h_docs.md)

### `include`

```

#include <windows.h>

```

[↑ Back to docs](os_h_docs.md)

### `int`

```

int zsv_replace_file(const void *src, const void *dest);

```

[↑ Back to docs](os_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)


## N

### `not`

```
/**
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
```

[↑ Back to docs](os_h_docs.md)


## O

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)

### `our`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](os_h_docs.md)

### `own`

```
/**
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
```

[↑ Back to docs](os_h_docs.md)


## P

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `path`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)

### `perror`

```

void zsv_perror(const char *);

```

[↑ Back to docs](os_h_docs.md)

### `prefix`

```
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
 */
```

[↑ Back to docs](os_h_docs.md)


## R

### `rename`

```
#ifndef _WIN32
#define zsv_replace_file(src, dest) (rename((const char *)src, (const char *)dest))

```

[↑ Back to docs](os_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](os_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](os_h_docs.md)


## S

### `size_t`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)

### `sizeof`

```
#ifndef ARRAY_SIZE
#define ARRAY_SIZE(array) (sizeof(array) / sizeof(array[0]))
#endif
```

[↑ Back to docs](os_h_docs.md)

### `src`

```
#ifndef _WIN32
#define zsv_replace_file(src, dest) (rename((const char *)src, (const char *)dest))

```

[↑ Back to docs](os_h_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](os_h_docs.md)


## V

### `void`

```

void zsv_perror(const char *);

```

[↑ Back to docs](os_h_docs.md)


## W

### `Windows`

```
/**
 * Windows does not have perror(), so we define our own printLastError()
void zsv_win_printLastError(const char *prefix);
```

[↑ Back to docs](os_h_docs.md)

### `wbuf`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)

### `wbuf_len`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)

### `wchar_t`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)

### `windows`

```

#include <windows.h>

```

[↑ Back to docs](os_h_docs.md)


## Z

### `ZSV_OS_H`

```

#ifndef ZSV_OS_H
#define ZSV_OS_H
```

[↑ Back to docs](os_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](os_h_docs.md)

### `zsv_perror`

```

void zsv_perror(const char *);

```

[↑ Back to docs](os_h_docs.md)

### `zsv_replace_file`

```
#ifndef _WIN32
#define zsv_replace_file(src, dest) (rename((const char *)src, (const char *)dest))

```

[↑ Back to docs](os_h_docs.md)

### `zsv_win_to_unicode`

```

void zsv_win_to_unicode(const void *path, wchar_t *wbuf, size_t wbuf_len);

```

[↑ Back to docs](os_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
