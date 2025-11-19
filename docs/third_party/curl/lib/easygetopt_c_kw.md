# Keywords Index: easygetopt.c

**Source:** `third_party/curl/lib/easygetopt.c`
**Total Keywords:** 105

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easygetopt_c_docs.md)

### `alias`

```
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
          /* do not match alias options */
          return o;
```

[↑ Back to docs](easygetopt_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `argument`

```
{
  /* when name is used, the id argument is ignored */
  return lookup(name, CURLOPT_LASTENTRY);
```

[↑ Back to docs](easygetopt_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easygetopt_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `CURLOPT_LASTENTRY`

```
  /* when name is used, the id argument is ignored */
  return lookup(name, CURLOPT_LASTENTRY);
}
```

[↑ Back to docs](easygetopt_c_docs.md)

### `CURLOT_FLAG_ALIAS`

```
      else {
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
          /* do not match alias options */
```

[↑ Back to docs](easygetopt_c_docs.md)

### `CURL_DISABLE_GETOPTIONS`

```

#ifndef CURL_DISABLE_GETOPTIONS

```

[↑ Back to docs](easygetopt_c_docs.md)

### `CURLoption`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Curl_easyopts`

```
  DEBUGASSERT(name || id);
  DEBUGASSERT(!Curl_easyopts_check());
  if(name || id) {
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Curl_easyopts_check`

```
  DEBUGASSERT(name || id);
  DEBUGASSERT(!Curl_easyopts_check());
  if(name || id) {
```

[↑ Back to docs](easygetopt_c_docs.md)

### `char`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `const`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl_easy_option_by_id`

```

const struct curl_easyoption *curl_easy_option_by_id(CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl_easy_option_by_name`

```

const struct curl_easyoption *curl_easy_option_by_name(const char *name)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl_easy_option_next`

```
const struct curl_easyoption *
curl_easy_option_next(const struct curl_easyoption *prev)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl_easyoption`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "strcase.h"
```

[↑ Back to docs](easygetopt_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(name || id);
  DEBUGASSERT(!Curl_easyopts_check());
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easygetopt_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## E

### `easy`

```
#include "strcase.h"
#include "easyoptions.h"

```

[↑ Back to docs](easygetopt_c_docs.md)

### `easyoptions`

```
#include "strcase.h"
#include "easyoptions.h"

```

[↑ Back to docs](easygetopt_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `else`

```
      }
      else {
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
```

[↑ Back to docs](easygetopt_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](easygetopt_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `flags`

```
      else {
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
          /* do not match alias options */
```

[↑ Back to docs](easygetopt_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Iterates`

```

/* Iterates over available options */
const struct curl_easyoption *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_GETOPTIONS

```

[↑ Back to docs](easygetopt_c_docs.md)

### `ignored`

```
{
  /* when name is used, the id argument is ignored */
  return lookup(name, CURLOPT_LASTENTRY);
```

[↑ Back to docs](easygetopt_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "strcase.h"
```

[↑ Back to docs](easygetopt_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Lookups`

```

/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
```

[↑ Back to docs](easygetopt_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `lookup`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)


## M

### `match`

```
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
          /* do not match alias options */
          return o;
```

[↑ Back to docs](easygetopt_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)


## N

### `NULL`

```
  }
  return NULL;
}
```

[↑ Back to docs](easygetopt_c_docs.md)

### `name`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `not`

```
        if((o->id == id) && !(o->flags & CURLOT_FLAG_ALIAS))
          /* do not match alias options */
          return o;
```

[↑ Back to docs](easygetopt_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `options`

```
#include "strcase.h"
#include "easyoptions.h"

```

[↑ Back to docs](easygetopt_c_docs.md)

### `over`

```

/* Iterates over available options */
const struct curl_easyoption *
```

[↑ Back to docs](easygetopt_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ | |
 *                             / __| | | | |_) | |
```

[↑ Back to docs](easygetopt_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `prev`

```
const struct curl_easyoption *
curl_easy_option_next(const struct curl_easyoption *prev)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `return`

```
        if(strcasecompare(o->name, name))
          return o;
      }
```

[↑ Back to docs](easygetopt_c_docs.md)

### `runtime`

```

/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
```

[↑ Back to docs](easygetopt_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `static`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)

### `strcase`

```
#include "curl_setup.h"
#include "strcase.h"
#include "easyoptions.h"
```

[↑ Back to docs](easygetopt_c_docs.md)

### `strcasecompare`

```
      if(name) {
        if(strcasecompare(o->name, name))
          return o;
```

[↑ Back to docs](easygetopt_c_docs.md)

### `struct`

```
/* Lookups easy options at runtime */
static struct curl_easyoption *lookup(const char *name, CURLoption id)
{
```

[↑ Back to docs](easygetopt_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easygetopt_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `used`

```
{
  /* when name is used, the id argument is ignored */
  return lookup(name, CURLOPT_LASTENTRY);
```

[↑ Back to docs](easygetopt_c_docs.md)


## V

### `void`

```
{
  (void)name;
  return NULL;
```

[↑ Back to docs](easygetopt_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easygetopt_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easygetopt_c_docs.md)

### `when`

```
{
  /* when name is used, the id argument is ignored */
  return lookup(name, CURLOPT_LASTENTRY);
```

[↑ Back to docs](easygetopt_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easygetopt_c_docs.md)

### `while`

```
      o++;
    } while(o->name);
  }
```

[↑ Back to docs](easygetopt_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easygetopt_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easygetopt_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easygetopt_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
