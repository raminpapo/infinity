# Keywords Index: slist.c

**Source:** `third_party/curl/lib/slist.c`
**Total Keywords:** 154

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](slist_c_docs.md)

### `address`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `always`

```
 * copying the string in dynamic storage, it takes its ownership. The string
 * should have been malloc()ated. Curl_slist_append_nodup always returns
...
```

[↑ Back to docs](slist_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `append`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `appends`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `appropriately`

```
 * bothersome, then simply create a separate _init function and call it
 * appropriately from within the program.
 */
```

[↑ Back to docs](slist_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `argument`

```
 * initialization function as well as an append function.
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
```

[↑ Back to docs](slist_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `ated`

```
 * copying the string in dynamic storage, it takes its ownership. The string
 * should have been malloc()ated. Curl_slist_append_nodup always returns
...
```

[↑ Back to docs](slist_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](slist_c_docs.md)

### `been`

```
 * copying the string in dynamic storage, it takes its ownership. The string
 * should have been malloc()ated. Curl_slist_append_nodup always returns
...
```

[↑ Back to docs](slist_c_docs.md)

### `bothersome`

```
 * initialization function as well as an append function. If you find this
 * bothersome, then simply create a separate _init function and call it
 * ...
```

[↑ Back to docs](slist_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `Curl_safefree`

```
    next = item->next;
    Curl_safefree(item->data);
    free(item);
```

[↑ Back to docs](slist_c_docs.md)

### `Curl_slist_append_nodup`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `Curl_slist_duplicate`

```
/*
 * Curl_slist_duplicate() duplicates a linked list. It always returns the
 * address of the first record of the cloned list or NULL in case of an
```

[↑ Back to docs](slist_c_docs.md)

### `call`

```

  /* if caller passed us a NULL, return now */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)

### `caller`

```

  /* if caller passed us a NULL, return now */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)

### `can`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `case`

```
 * Curl_slist_duplicate() duplicates a linked list. It always returns the
 * address of the first record of the cloned list or NULL in case of an
 * e...
```

[↑ Back to docs](slist_c_docs.md)

### `char`

```
 */
struct curl_slist *Curl_slist_append_nodup(struct curl_slist *list, char *data)
{
```

[↑ Back to docs](slist_c_docs.md)

### `clean`

```

/* be nice and clean up resources */
void curl_slist_free_all(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `cloned`

```
 * Curl_slist_duplicate() duplicates a linked list. It always returns the
 * address of the first record of the cloned list or NULL in case of an
 * e...
```

[↑ Back to docs](slist_c_docs.md)

### `const`

```
struct curl_slist *curl_slist_append(struct curl_slist *list,
                                     const char *data)
{
```

[↑ Back to docs](slist_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](slist_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `copying`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `create`

```
 * initialization function as well as an append function. If you find this
 * bothersome, then simply create a separate _init function and call it
 * ...
```

[↑ Back to docs](slist_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](slist_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](slist_c_docs.md)

### `curl_slist`

```
/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
{
```

[↑ Back to docs](slist_c_docs.md)

### `curl_slist_append`

```
/*
 * curl_slist_append() appends a string to the linked list. It always returns
 * the address of the first record, so that you can use this function...
```

[↑ Back to docs](slist_c_docs.md)

### `curl_slist_free_all`

```
    if(!tmp) {
      curl_slist_free_all(outlist);
      return NULL;
```

[↑ Back to docs](slist_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);

```

[↑ Back to docs](slist_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `data`

```
 */
struct curl_slist *Curl_slist_append_nodup(struct curl_slist *list, char *data)
{
```

[↑ Back to docs](slist_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](slist_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `dupdata`

```
{
  char *dupdata = strdup(data);

```

[↑ Back to docs](slist_c_docs.md)

### `duplicates`

```
/*
 * Curl_slist_duplicate() duplicates a linked list. It always returns the
 * address of the first record of the cloned list or NULL in case of an
```

[↑ Back to docs](slist_c_docs.md)

### `dynamic`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `error`

```
 * initialization function as well as an append function.
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
```

[↑ Back to docs](slist_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](slist_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](slist_c_docs.md)

### `find`

```

  /* loop through to find the last item */
  item = list;
```

[↑ Back to docs](slist_c_docs.md)

### `first`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `free`

```
  if(!list)
    free(dupdata);

```

[↑ Back to docs](slist_c_docs.md)

### `from`

```
 * bothersome, then simply create a separate _init function and call it
 * appropriately from within the program.
 */
```

[↑ Back to docs](slist_c_docs.md)

### `function`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](slist_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](slist_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](slist_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](slist_c_docs.md)

### `initialization`

```
 * the address of the first record, so that you can use this function as an
 * initialization function as well as an append function.
 * If an error o...
```

[↑ Back to docs](slist_c_docs.md)

### `inlist`

```
 */
struct curl_slist *Curl_slist_duplicate(struct curl_slist *inlist)
{
```

[↑ Back to docs](slist_c_docs.md)

### `input`

```
 * address of the first record of the cloned list or NULL in case of an
 * error (or if the input list was NULL).
 */
```

[↑ Back to docs](slist_c_docs.md)

### `item`

```
{
  struct curl_slist     *item;

```

[↑ Back to docs](slist_c_docs.md)

### `its`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](slist_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](slist_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](slist_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `linked`

```

/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `list`

```

#include "slist.h"

```

[↑ Back to docs](slist_c_docs.md)

### `loop`

```

  /* loop through to find the last item */
  item = list;
```

[↑ Back to docs](slist_c_docs.md)


## M

### `malloc`

```
 * copying the string in dynamic storage, it takes its ownership. The string
 * should have been malloc()ated. Curl_slist_append_nodup always returns
...
```

[↑ Back to docs](slist_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](slist_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)


## N

### `NOT`

```
 * initialization function as well as an append function.
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
```

[↑ Back to docs](slist_c_docs.md)

### `NULL`

```

  /* if caller passed us a NULL, return now */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)

### `new_item`

```
  struct curl_slist     *last;
  struct curl_slist     *new_item;

```

[↑ Back to docs](slist_c_docs.md)

### `next`

```
  item = list;
  while(item->next) {
    item = item->next;
```

[↑ Back to docs](slist_c_docs.md)

### `nice`

```

/* be nice and clean up resources */
void curl_slist_free_all(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `node`

```

/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `now`

```

  /* if caller passed us a NULL, return now */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)


## O

### `occurs`

```
 * initialization function as well as an append function.
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
```

[↑ Back to docs](slist_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `outlist`

```
{
  struct curl_slist *outlist = NULL;
  struct curl_slist *tmp;
```

[↑ Back to docs](slist_c_docs.md)

### `ownership`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](slist_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `passed`

```

  /* if caller passed us a NULL, return now */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](slist_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](slist_c_docs.md)

### `program`

```
 * bothersome, then simply create a separate _init function and call it
 * appropriately from within the program.
 */
```

[↑ Back to docs](slist_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)


## R

### `Rather`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `record`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `released`

```
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
 */
```

[↑ Back to docs](slist_c_docs.md)

### `resources`

```

/* be nice and clean up resources */
void curl_slist_free_all(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `return`

```

/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)

### `returned`

```
 * initialization function as well as an append function.
 * If an error occurs, NULL is returned and the string argument is NOT
 * released.
```

[↑ Back to docs](slist_c_docs.md)

### `returns`

```

/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
```

[↑ Back to docs](slist_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](slist_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](slist_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `separate`

```
 * initialization function as well as an append function. If you find this
 * bothersome, then simply create a separate _init function and call it
 * ...
```

[↑ Back to docs](slist_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `simply`

```
 * initialization function as well as an append function. If you find this
 * bothersome, then simply create a separate _init function and call it
 * ...
```

[↑ Back to docs](slist_c_docs.md)

### `sizeof`

```

  new_item = malloc(sizeof(struct curl_slist));
  if(!new_item)
```

[↑ Back to docs](slist_c_docs.md)

### `slist`

```

#include "slist.h"

```

[↑ Back to docs](slist_c_docs.md)

### `slist_get_last`

```
/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
{
```

[↑ Back to docs](slist_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `static`

```
/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
{
```

[↑ Back to docs](slist_c_docs.md)

### `storage`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)

### `strdup`

```
{
  char *dupdata = strdup(data);

```

[↑ Back to docs](slist_c_docs.md)

### `string`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `struct`

```
/* returns last node in linked list */
static struct curl_slist *slist_get_last(struct curl_slist *list)
{
```

[↑ Back to docs](slist_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `takes`

```
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The st...
```

[↑ Back to docs](slist_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `than`

```
/*
 * Curl_slist_append_nodup() appends a string to the linked list. Rather than
 * copying the string in dynamic storage, it takes its ownership. The...
```

[↑ Back to docs](slist_c_docs.md)

### `that`

```
 * should have been malloc()ated. Curl_slist_append_nodup always returns
 * the address of the first record, so that you can use this function as an
 ...
```

[↑ Back to docs](slist_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `then`

```

  /* if this is the first item, then new_item *is* the list */
  if(!list)
```

[↑ Back to docs](slist_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)

### `through`

```

  /* loop through to find the last item */
  item = list;
```

[↑ Back to docs](slist_c_docs.md)

### `tmp`

```
  struct curl_slist *outlist = NULL;
  struct curl_slist *tmp;

```

[↑ Back to docs](slist_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](slist_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)


## V

### `void`

```
/* be nice and clean up resources */
void curl_slist_free_all(struct curl_slist *list)
{
```

[↑ Back to docs](slist_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](slist_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](slist_c_docs.md)

### `was`

```
 * address of the first record of the cloned list or NULL in case of an
 * error (or if the input list was NULL).
 */
```

[↑ Back to docs](slist_c_docs.md)

### `well`

```
 * the address of the first record, so that you can use this function as an
 * initialization function as well as an append function.
 * If an error o...
```

[↑ Back to docs](slist_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](slist_c_docs.md)

### `while`

```
  item = list;
  while(item->next) {
    item = item->next;
```

[↑ Back to docs](slist_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](slist_c_docs.md)

### `within`

```
 * bothersome, then simply create a separate _init function and call it
 * appropriately from within the program.
 */
```

[↑ Back to docs](slist_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](slist_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](slist_c_docs.md)


## _

### `_init`

```
 * initialization function as well as an append function. If you find this
 * bothersome, then simply create a separate _init function and call it
 * ...
```

[↑ Back to docs](slist_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
