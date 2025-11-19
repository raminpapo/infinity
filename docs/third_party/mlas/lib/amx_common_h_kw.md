# Keywords Index: amx_common.h

**Source:** `third_party/mlas/lib/amx_common.h`
**Total Keywords:** 65

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](amx_common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)

### `amx`

```

    amx_common.h

```

[↑ Back to docs](amx_common_h_docs.md)

### `amx_common`

```

    amx_common.h

```

[↑ Back to docs](amx_common_h_docs.md)

### `and`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)


## B

### `base`

```

#define tile_loadd(dst, base, stride) _tile_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)

### `byte`

```
	".set ModRMByte, ModRMByte + ("#src1")\n\t"     \
	".byte 0xC4, 0xE2, Payload1, 0x5E, ModRMByte\n\t")

```

[↑ Back to docs](amx_common_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)

### `config`

```

#define tile_loadconfig(config)						\
 _tile_loadconfig(config)
```

[↑ Back to docs](amx_common_h_docs.md)

### `const`

```
	".byte 0xC4, 0xE2, 0x7B, 0x4B, ModRMByte, 0x18\n\t" \
   :: "a" ((const void*) (base)), "b" ((long) (stride)))

```

[↑ Back to docs](amx_common_h_docs.md)


## D

### `define`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `dst`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)


## E

### `else`

```

#else

```

[↑ Back to docs](amx_common_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](amx_common_h_docs.md)


## F

### `for`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)

### `functions`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)


## I

### `Intrinsic`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)

### `ifdef`

```

#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)
```

[↑ Back to docs](amx_common_h_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](amx_common_h_docs.md)

### `inline`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](amx_common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](amx_common_h_docs.md)

### `long`

```
	".byte 0xC4, 0xE2, 0x7B, 0x4B, ModRMByte, 0x18\n\t" \
   :: "a" ((const void*) (base)), "b" ((long) (stride)))

```

[↑ Back to docs](amx_common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](amx_common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)

### `ModRMByte`

```
	".set Payload1, Payload1 + (("#src2" & 15) ^ 15) << 3\n\t"  \
	".set ModRMByte, 0xC0\n\t" 		\
	".set ModRMByte, ModRMByte + ("#dst" << 3)\n\t"     \
```

[↑ Back to docs](amx_common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](amx_common_h_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](amx_common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](amx_common_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](amx_common_h_docs.md)


## P

### `Payload1`

```
#define tile_dpbusd_internal(dst,src1,src2)  \
__asm__ volatile (".set Payload1, 0x01\n\t"    \
	".set Payload1, Payload1 + (("#src2" & 15) ^ 15) << 3...
```

[↑ Back to docs](amx_common_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](amx_common_h_docs.md)

### `processing`

```

    Intrinsic and inline functions for amx processing.

```

[↑ Back to docs](amx_common_h_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](amx_common_h_docs.md)


## S

### `set`

```
#define tile_dpbusd_internal(dst,src1,src2)  \
__asm__ volatile (".set Payload1, 0x01\n\t"    \
	".set Payload1, Payload1 + (("#src2" & 15) ^ 15) << 3...
```

[↑ Back to docs](amx_common_h_docs.md)

### `src1`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `src2`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `stride`

```

#define tile_loadd(dst, base, stride) _tile_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)


## T

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_dpbssd`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_dpbsud`

```

#define tile_dpbsud(dst, src1, src2) _tile_dpbsud(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_dpbusd`

```

#define tile_dpbusd(dst, src1, src2) _tile_dpbusd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_dpbusd_internal`

```

#define tile_dpbusd_internal(dst,src1,src2)  \
__asm__ volatile (".set Payload1, 0x01\n\t"    \
```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_dpbuud`

```

#define tile_dpbuud(dst, src1, src2) _tile_dpbuud(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_loadconfig`

```

#define tile_loadconfig(config)						\
 _tile_loadconfig(config)
```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_loadd`

```

#define tile_loadd(dst, base, stride) _tile_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_loadd_internal1`

```

#define tile_loadd_internal1(dst,base,stride)				\
  __asm__ volatile (".set ModRMByte, 0x04\n\t" 		\
```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_storeconfig`

```

#define tile_storeconfig(config) _tile_storeconfig(config)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_stored`

```

#define tile_stored(dst, base, stride) _tile_stored(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_stored_internal1`

```

#define tile_stored_internal1(dst,base,stride)				\
  __asm__ volatile (".set ModRMByte, 0x04\n\t" 		\
```

[↑ Back to docs](amx_common_h_docs.md)

### `tile_stream_loadd`

```

#define tile_stream_loadd(dst, base, stride) _tile_stream_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](amx_common_h_docs.md)


## V

### `void`

```
	".byte 0xC4, 0xE2, 0x7B, 0x4B, ModRMByte, 0x18\n\t" \
   :: "a" ((const void*) (base)), "b" ((long) (stride)))

```

[↑ Back to docs](amx_common_h_docs.md)

### `volatile`

```
#define tile_dpbusd_internal(dst,src1,src2)  \
__asm__ volatile (".set Payload1, 0x01\n\t"    \
	".set Payload1, Payload1 + (("#src2" & 15) ^ 15) << 3...
```

[↑ Back to docs](amx_common_h_docs.md)


## _

### `_tile_dpbssd`

```
#ifdef _WIN32
#define tile_dpbssd(dst, src1, src2) _tile_dpbssd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_dpbsud`

```

#define tile_dpbsud(dst, src1, src2) _tile_dpbsud(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_dpbusd`

```

#define tile_dpbusd(dst, src1, src2) _tile_dpbusd(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_dpbuud`

```

#define tile_dpbuud(dst, src1, src2) _tile_dpbuud(dst, src1, src2)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_loadconfig`

```
#define tile_loadconfig(config)						\
 _tile_loadconfig(config)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_loadd`

```

#define tile_loadd(dst, base, stride) _tile_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_storeconfig`

```

#define tile_storeconfig(config) _tile_storeconfig(config)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_stored`

```

#define tile_stored(dst, base, stride) _tile_stored(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)

### `_tile_stream_loadd`

```

#define tile_stream_loadd(dst, base, stride) _tile_stream_loadd(dst, base, stride)

```

[↑ Back to docs](amx_common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
