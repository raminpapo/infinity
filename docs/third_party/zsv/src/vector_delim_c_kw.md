# Keywords Index: vector_delim.c

**Source:** `third_party/zsv/src/vector_delim.c`
**Total Keywords:** 92

---


## A

### `All`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](vector_delim_c_docs.md)

### `always_inline`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)


## B

### `bitfield`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `buffer`

```
  }
  return total_bytes; // nothing found in entire buffer
}
```

[↑ Back to docs](vector_delim_c_docs.md)

### `bytes`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)


## C

### `Chi`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `char`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `char_match1`

```
__attribute__((always_inline)) static inline int vec_delims(const unsigned char *s, size_t n,
                                                        ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `char_match2`

```
__attribute__((always_inline)) static inline int vec_delims(const unsigned char *s, size_t n,
                                                        ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `char_match3`

```
                                                            zsv_uc_vector *char_match1, zsv_uc_vector *char_match2,
                                  ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `char_match4`

```
                                                            zsv_uc_vector *char_match1, zsv_uc_vector *char_match2,
                                  ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `chars`

```

    if (LIKELY(mask != 0)) { // check if we found one of the 4 chars
      *maskp = mask;
```

[↑ Back to docs](vector_delim_c_docs.md)

### `check`

```

    if (LIKELY(mask != 0)) { // check if we found one of the 4 chars
      *maskp = mask;
```

[↑ Back to docs](vector_delim_c_docs.md)

### `chunk`

```
    } else {
      // not found, moving to next chunk
      total_bytes += sizeof(*pSrc1);
```

[↑ Back to docs](vector_delim_c_docs.md)

### `clear_lowest_bit`

```
#if defined(HAVE__BLSR_U64)
#define clear_lowest_bit(n) _blsr_u64(n)
#else
```

[↑ Back to docs](vector_delim_c_docs.md)

### `const`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `contain`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)


## D

### `dba`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)


## E

### `Eastwood`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `elif`

```
#endif
#elif VECTOR_BYTES == 32 && (defined(HAVE__BLSR_U32) || defined(HAVE___BLSR_U32))
#if defined(HAVE__BLSR_U32)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `else`

```
#define clear_lowest_bit(n) _blsr_u64(n)
#else
#define clear_lowest_bit(n) __blsr_u64(n)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `endif`

```
#define clear_lowest_bit(n) __blsr_u64(n)
#endif
#elif VECTOR_BYTES == 32 && (defined(HAVE__BLSR_U32) || defined(HAVE___BLSR_U32))
```

[↑ Back to docs](vector_delim_c_docs.md)

### `entire`

```
  }
  return total_bytes; // nothing found in entire buffer
}
```

[↑ Back to docs](vector_delim_c_docs.md)


## F

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `for`

```

  for (unsigned i = 0; i < j; i++) {
    memcpy(&str_simd, s + i * sizeof(str_simd), sizeof(str_simd));
```

[↑ Back to docs](vector_delim_c_docs.md)

### `found`

```

    if (LIKELY(mask != 0)) { // check if we found one of the 4 chars
      *maskp = mask;
```

[↑ Back to docs](vector_delim_c_docs.md)


## G

### `Guarnerix`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)


## H

### `HAVE__BLSR_U32`

```
#endif
#elif VECTOR_BYTES == 32 && (defined(HAVE__BLSR_U32) || defined(HAVE___BLSR_U32))
#if defined(HAVE__BLSR_U32)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `HAVE__BLSR_U64`

```

#if VECTOR_BYTES == 64 && (defined(HAVE__BLSR_U64) || defined(HAVE___BLSR_U64))
#if defined(HAVE__BLSR_U64)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `HAVE___BLSR_U32`

```
#endif
#elif VECTOR_BYTES == 32 && (defined(HAVE__BLSR_U32) || defined(HAVE___BLSR_U32))
#if defined(HAVE__BLSR_U32)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `HAVE___BLSR_U64`

```

#if VECTOR_BYTES == 64 && (defined(HAVE__BLSR_U64) || defined(HAVE___BLSR_U64))
#if defined(HAVE__BLSR_U64)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](vector_delim_c_docs.md)


## I

### `Inc`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `include`

```

#include <stdio.h>
#include <time.h>
```

[↑ Back to docs](vector_delim_c_docs.md)

### `inline`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `int`

```
#include <time.h>
#include <stdint.h>
#include <stdbool.h>
```

[↑ Back to docs](vector_delim_c_docs.md)


## L

### `LIKELY`

```

    if (LIKELY(mask != 0)) { // check if we found one of the 4 chars
      *maskp = mask;
```

[↑ Back to docs](vector_delim_c_docs.md)

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `least`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](vector_delim_c_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](vector_delim_c_docs.md)

### `Matt`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `Minh`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `mask`

```
                                                            zsv_uc_vector *char_match3, zsv_uc_vector *char_match4,
                                  ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `maskp`

```
                                                            zsv_uc_vector *char_match3, zsv_uc_vector *char_match4,
                                  ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `memcpy`

```
  for (unsigned i = 0; i < j; i++) {
    memcpy(&str_simd, s + i * sizeof(str_simd), sizeof(str_simd));
    zsv_uc_vector vtmp = str_simd == *char_mat...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `movemask_pseudo`

```
    vtmp += (str_simd == *char_match4);
    mask = movemask_pseudo(vtmp);

```

[↑ Back to docs](vector_delim_c_docs.md)

### `moving`

```
    } else {
      // not found, moving to next chunk
      total_bytes += sizeof(*pSrc1);
```

[↑ Back to docs](vector_delim_c_docs.md)


## N

### `next`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `not`

```
    } else {
      // not found, moving to next chunk
      total_bytes += sizeof(*pSrc1);
```

[↑ Back to docs](vector_delim_c_docs.md)

### `nothing`

```
  }
  return total_bytes; // nothing found in entire buffer
}
```

[↑ Back to docs](vector_delim_c_docs.md)


## O

### `one`

```

    if (LIKELY(mask != 0)) { // check if we found one of the 4 chars
      *maskp = mask;
```

[↑ Back to docs](vector_delim_c_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](vector_delim_c_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](vector_delim_c_docs.md)


## P

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)


## R

### `Ralph`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](vector_delim_c_docs.md)

### `return`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `rights`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](vector_delim_c_docs.md)


## S

### `self`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `size_t`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `sizeof`

```

  unsigned j = n / sizeof(str_simd); // VECTOR_BYTES;
  zsv_mask_t mask = 0;
```

[↑ Back to docs](vector_delim_c_docs.md)

### `static`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `stdbool`

```
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
```

[↑ Back to docs](vector_delim_c_docs.md)

### `stdint`

```
#include <time.h>
#include <stdint.h>
#include <stdbool.h>
```

[↑ Back to docs](vector_delim_c_docs.md)

### `stdio`

```

#include <stdio.h>
#include <time.h>
```

[↑ Back to docs](vector_delim_c_docs.md)

### `str_simd`

```
  zsv_uc_vector *pSrc1 = (zsv_uc_vector *)s;
  zsv_uc_vector str_simd;

```

[↑ Back to docs](vector_delim_c_docs.md)

### `string`

```
#include <stdbool.h>
#include <string.h>

```

[↑ Back to docs](vector_delim_c_docs.md)


## T

### `Tai`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `that`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `the`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `time`

```
#include <stdio.h>
#include <time.h>
#include <stdint.h>
```

[↑ Back to docs](vector_delim_c_docs.md)

### `token`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `total_bytes`

```
  zsv_mask_t mask = 0;
  unsigned total_bytes = 0;

```

[↑ Back to docs](vector_delim_c_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `unsigned`

```
// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsign...
```

[↑ Back to docs](vector_delim_c_docs.md)


## V

### `VECTOR_BYTES`

```

#if VECTOR_BYTES == 64 && (defined(HAVE__BLSR_U64) || defined(HAVE___BLSR_U64))
#if defined(HAVE__BLSR_U64)
```

[↑ Back to docs](vector_delim_c_docs.md)

### `vec_delims`

```

// vec_delims: return bitfield of next 32 bytes that contain at least 1 token
__attribute__((always_inline)) static inline int vec_delims(const unsig...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `vtmp`

```
    memcpy(&str_simd, s + i * sizeof(str_simd), sizeof(str_simd));
    zsv_uc_vector vtmp = str_simd == *char_match1;
    vtmp += (str_simd == *char_m...
```

[↑ Back to docs](vector_delim_c_docs.md)


## W

### `Wong`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](vector_delim_c_docs.md)


## Z

### `zsv`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](vector_delim_c_docs.md)

### `zsv_mask_t`

```
                                                            zsv_uc_vector *char_match3, zsv_uc_vector *char_match4,
                                  ...
```

[↑ Back to docs](vector_delim_c_docs.md)

### `zsv_uc_vector`

```
__attribute__((always_inline)) static inline int vec_delims(const unsigned char *s, size_t n,
                                                        ...
```

[↑ Back to docs](vector_delim_c_docs.md)


## _

### `_blsr_u32`

```
#if defined(HAVE__BLSR_U32)
#define clear_lowest_bit(n) _blsr_u32(n)
#else
```

[↑ Back to docs](vector_delim_c_docs.md)

### `_blsr_u64`

```
#if defined(HAVE__BLSR_U64)
#define clear_lowest_bit(n) _blsr_u64(n)
#else
```

[↑ Back to docs](vector_delim_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
