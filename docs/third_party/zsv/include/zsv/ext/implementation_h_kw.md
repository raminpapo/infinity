# Keywords Index: implementation.h

**Source:** `third_party/zsv/include/zsv/ext/implementation.h`
**Total Keywords:** 76

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)

### `are`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)


## B

### `brief`

```
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)

### `build`

```
/**
 * To build a zsv extension:
 * - implement the following required functions:
```

[↑ Back to docs](implementation_h_docs.md)


## C

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)

### `compiler`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `compiling`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)


## D

### `decorate`

```
 *
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)

### `defgroup`

```
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
```

[↑ Back to docs](implementation_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `definitions`

```
 *
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `dllexport`

```
#ifdef _WIN32
#define ZSV_EXT_EXPORT __declspec(dllexport)
#elif __EMSCRIPTEN__
```

[↑ Back to docs](implementation_h_docs.md)


## E

### `EMSCRIPTEN_KEEPALIVE`

```
#include <emscripten.h>
#define ZSV_EXT_EXPORT EMSCRIPTEN_KEEPALIVE
#else
```

[↑ Back to docs](implementation_h_docs.md)

### `elif`

```
#define ZSV_EXT_EXPORT __declspec(dllexport)
#elif __EMSCRIPTEN__
#include <emscripten.h>
```

[↑ Back to docs](implementation_h_docs.md)

### `else`

```
#define ZSV_EXT_EXPORT EMSCRIPTEN_KEEPALIVE
#else
#define ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)

### `emscripten`

```
#elif __EMSCRIPTEN__
#include <emscripten.h>
#define ZSV_EXT_EXPORT EMSCRIPTEN_KEEPALIVE
```

[↑ Back to docs](implementation_h_docs.md)

### `endif`

```
#define ZSV_EXT 1
#endif

```

[↑ Back to docs](implementation_h_docs.md)

### `ext`

```

#include <zsv/ext.h>

```

[↑ Back to docs](implementation_h_docs.md)

### `extension`

```
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)


## F

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `flag`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `following`

```
 * To build a zsv extension:
 * - implement the following required functions:
 *   `zsv_ext_id`
```

[↑ Back to docs](implementation_h_docs.md)

### `function`

```
 * To build a zsv extension:
 * - implement the following required functions:
 *   `zsv_ext_id`
```

[↑ Back to docs](implementation_h_docs.md)

### `functions`

```
 * To build a zsv extension:
 * - implement the following required functions:
 *   `zsv_ext_id`
```

[↑ Back to docs](implementation_h_docs.md)


## H

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_h_docs.md)


## I

### `ifdef`

```

#ifdef _WIN32
#define ZSV_EXT_EXPORT __declspec(dllexport)
```

[↑ Back to docs](implementation_h_docs.md)

### `ifndef`

```

#ifndef ZSV_EXT_PRIVATE_H
#define ZSV_EXT_PRIVATE_H
```

[↑ Back to docs](implementation_h_docs.md)

### `implement`

```
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)

### `implementation`

```
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)

### `implementation_private`

```

#include "implementation_private.h"

```

[↑ Back to docs](implementation_h_docs.md)

### `include`

```

#include <zsv/ext.h>

```

[↑ Back to docs](implementation_h_docs.md)

### `indicates`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `ingroup`

```
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
 * @{
```

[↑ Back to docs](implementation_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_h_docs.md)


## O

### `Overridable`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_h_docs.md)

### `optionally`

```
 *
 * - optionally, implement the following recommended functions:
 *  `zsv_ext_help`
```

[↑ Back to docs](implementation_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_h_docs.md)


## P

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)


## R

### `recommended`

```
 *
 * - optionally, implement the following recommended functions:
 *  `zsv_ext_help`
```

[↑ Back to docs](implementation_h_docs.md)

### `required`

```
 * To build a zsv extension:
 * - implement the following required functions:
 *   `zsv_ext_id`
```

[↑ Back to docs](implementation_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_h_docs.md)


## S

### `specification`

```
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)

### `sure`

```
 *
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)

### `that`

```
/**
 * Overridable compiler flag ZSV_EXT=1 indicates that we are compiling a ZSV
 * extension
```

[↑ Back to docs](implementation_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_h_docs.md)


## W

### `Windows`

```
 *
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)

### `with`

```
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
 */
```

[↑ Back to docs](implementation_h_docs.md)


## Y

### `your`

```
 *
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
```

[↑ Back to docs](implementation_h_docs.md)


## Z

### `ZSV`

```

#ifndef ZSV_EXT_PRIVATE_H
#define ZSV_EXT_PRIVATE_H
```

[↑ Back to docs](implementation_h_docs.md)

### `ZSV_BEGIN_DECL`

```

ZSV_BEGIN_DECL

```

[↑ Back to docs](implementation_h_docs.md)

### `ZSV_END_DECL`

```
/** @} */
ZSV_END_DECL
#endif
```

[↑ Back to docs](implementation_h_docs.md)

### `ZSV_EXT`

```

#ifndef ZSV_EXT_PRIVATE_H
#define ZSV_EXT_PRIVATE_H
```

[↑ Back to docs](implementation_h_docs.md)

### `ZSV_EXT_EXPORT`

```
 * - on Windows, be sure to decorate your function definitions
 *   with ZSV_EXT_EXPORT
 */
```

[↑ Back to docs](implementation_h_docs.md)

### `ZSV_EXT_PRIVATE_H`

```

#ifndef ZSV_EXT_PRIVATE_H
#define ZSV_EXT_PRIVATE_H
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext`

```
/**
 * @file zsv_ext.h
 * @brief ZSV extension implementation specification
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_errstr`

```
 *  `zsv_ext_help`
 *  `zsv_ext_errstr`
 *  `zsv_ext_version`
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_help`

```
 * - optionally, implement the following recommended functions:
 *  `zsv_ext_help`
 *  `zsv_ext_errstr`
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_id`

```
 * - implement the following required functions:
 *   `zsv_ext_id`
 *   `zsv_ext_init`
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_init`

```
 *   `zsv_ext_id`
 *   `zsv_ext_init`
 *   `zsv_ext_main`
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_license`

```
 *  `zsv_ext_version`
 *  `zsv_ext_license`
 *
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_main`

```
 *   `zsv_ext_init`
 *   `zsv_ext_main`
 *
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_ext_version`

```
 *  `zsv_ext_errstr`
 *  `zsv_ext_version`
 *  `zsv_ext_license`
```

[↑ Back to docs](implementation_h_docs.md)

### `zsv_extension`

```
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
```

[↑ Back to docs](implementation_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
