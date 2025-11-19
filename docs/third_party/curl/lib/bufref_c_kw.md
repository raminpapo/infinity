# Keywords Index: bufref.c

**Source:** `third_party/curl/lib/bufref.c`
**Total Keywords:** 127

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufref_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `assignment`

```
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufref_c_docs.md)

### `before`

```
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `buffer`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `bufref`

```
#include "urldata.h"
#include "bufref.h"
#include "strdup.h"
```

[↑ Back to docs](bufref_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `CURLE_OK`

```
  Curl_bufref_set(br, cpy, len, curl_free);
  return CURLE_OK;
}
```

[↑ Back to docs](bufref_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!cpy)
      return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](bufref_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
  DEBUGASSERT(ptr || !len);
  DEBUGASSERT(len <= CURL_MAX_INPUT_LENGTH);

```

[↑ Back to docs](bufref_c_docs.md)

### `CURLcode`

```

CURLcode Curl_bufref_memdup(struct bufref *br, const void *ptr, size_t len)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_free`

```

void Curl_bufref_free(struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_init`

```
 */
void Curl_bufref_init(struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_len`

```
 */
size_t Curl_bufref_len(const struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_memdup`

```

CURLcode Curl_bufref_memdup(struct bufref *br, const void *ptr, size_t len)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_ptr`

```
 */
const unsigned char *Curl_bufref_ptr(const struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_bufref_set`

```
 */
void Curl_bufref_set(struct bufref *br, const void *ptr, size_t len,
                     void (*dtor)(void *))
```

[↑ Back to docs](bufref_c_docs.md)

### `Curl_memdup0`

```
  if(ptr) {
    cpy = Curl_memdup0(ptr, len);
    if(!cpy)
```

[↑ Back to docs](bufref_c_docs.md)

### `can`

```
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `char`

```
  Curl_bufref_free(br);
  br->ptr = (const unsigned char *) ptr;
  br->len = len;
```

[↑ Back to docs](bufref_c_docs.md)

### `const`

```
 */
void Curl_bufref_set(struct bufref *br, const void *ptr, size_t len,
                     void (*dtor)(void *))
```

[↑ Back to docs](bufref_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufref_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `cpy`

```
{
  unsigned char *cpy = NULL;

```

[↑ Back to docs](bufref_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `curl_free`

```

  Curl_bufref_set(br, cpy, len, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](bufref_c_docs.md)

### `curl_memory`

```

#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](bufref_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](bufref_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(br);
  br->dtor = NULL;
```

[↑ Back to docs](bufref_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  br->signature = SIGNATURE;
```

[↑ Back to docs](bufref_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `data`

```
#include "curl_setup.h"
#include "urldata.h"
#include "bufref.h"
```

[↑ Back to docs](bufref_c_docs.md)

### `define`

```

#define SIGNATURE 0x5c48e9b2    /* Random pattern. */

```

[↑ Back to docs](bufref_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufref_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `does`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `dtor`

```
  DEBUGASSERT(br);
  br->dtor = NULL;
  br->ptr = NULL;
```

[↑ Back to docs](bufref_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `endif`

```
  br->signature = SIGNATURE;
#endif
}
```

[↑ Back to docs](bufref_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufref_c_docs.md)


## F

### `Free`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `field`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `fields`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufref_c_docs.md)


## G

### `Get`

```
/*
 * Get a pointer to the referenced buffer.
 */
```

[↑ Back to docs](bufref_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufref_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `Init`

```
/*
 * Init a bufref struct.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `ifdef`

```

#ifdef DEBUGBUILD
  br->signature = SIGNATURE;
```

[↑ Back to docs](bufref_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](bufref_c_docs.md)

### `init`

```
 */
void Curl_bufref_init(struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufref_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `len`

```
  br->ptr = NULL;
  br->len = 0;

```

[↑ Back to docs](bufref_c_docs.md)

### `length`

```
/*
 * Get the length of the referenced buffer data.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](bufref_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)


## N

### `NULL`

```
  DEBUGASSERT(br);
  br->dtor = NULL;
  br->ptr = NULL;
```

[↑ Back to docs](bufref_c_docs.md)

### `necessary`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)

### `new`

```
/*
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
```

[↑ Back to docs](bufref_c_docs.md)

### `not`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](bufref_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `pattern`

```

#define SIGNATURE 0x5c48e9b2    /* Random pattern. */

```

[↑ Back to docs](bufref_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufref_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufref_c_docs.md)

### `pointer`

```
/*
 * Get a pointer to the referenced buffer.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `previously`

```
/*
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
```

[↑ Back to docs](bufref_c_docs.md)

### `ptr`

```
  br->dtor = NULL;
  br->ptr = NULL;
  br->len = 0;
```

[↑ Back to docs](bufref_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)


## R

### `Random`

```

#define SIGNATURE 0x5c48e9b2    /* Random pattern. */

```

[↑ Back to docs](bufref_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `reference`

```
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `referenced`

```
/*
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
```

[↑ Back to docs](bufref_c_docs.md)

### `released`

```
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `return`

```

  return br->ptr;
}
```

[↑ Back to docs](bufref_c_docs.md)

### `reused`

```
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
 */
```

[↑ Back to docs](bufref_c_docs.md)


## S

### `SIGNATURE`

```

#define SIGNATURE 0x5c48e9b2    /* Random pattern. */

```

[↑ Back to docs](bufref_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `Set`

```
/*
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
```

[↑ Back to docs](bufref_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufref_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `signature`

```
#ifdef DEBUGBUILD
  br->signature = SIGNATURE;
#endif
```

[↑ Back to docs](bufref_c_docs.md)

### `size_t`

```
 */
void Curl_bufref_set(struct bufref *br, const void *ptr, size_t len,
                     void (*dtor)(void *))
```

[↑ Back to docs](bufref_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `strdup`

```
#include "bufref.h"
#include "strdup.h"

```

[↑ Back to docs](bufref_c_docs.md)

### `struct`

```
/*
 * Init a bufref struct.
 */
```

[↑ Back to docs](bufref_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)

### `thus`

```
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
 */
```

[↑ Back to docs](bufref_c_docs.md)

### `touch`

```
/*
 * Free the buffer and re-init the necessary fields. It does not touch the
 * 'signature' field and thus this buffer reference can be reused.
```

[↑ Back to docs](bufref_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufref_c_docs.md)

### `unsigned`

```
  Curl_bufref_free(br);
  br->ptr = (const unsigned char *) ptr;
  br->len = len;
```

[↑ Back to docs](bufref_c_docs.md)

### `urldata`

```
#include "curl_setup.h"
#include "urldata.h"
#include "bufref.h"
```

[↑ Back to docs](bufref_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)


## V

### `values`

```
/*
 * Set the buffer reference to new values. The previously referenced buffer
 * is released before assignment.
```

[↑ Back to docs](bufref_c_docs.md)

### `void`

```
 */
void Curl_bufref_init(struct bufref *br)
{
```

[↑ Back to docs](bufref_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufref_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufref_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufref_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufref_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufref_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufref_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
