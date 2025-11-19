# Keywords Index: llist.c

**Source:** `third_party/curl/lib/llist.c`
**Total Keywords:** 125

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](llist_c_docs.md)

### `Adds`

```
 *
 * Adds a new list element to the end of the list.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `actually`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)

### `after`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `already`

```
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will be
 ...
```

[↑ Back to docs](llist_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `argument`

```
 *
 * The 'ne' argument should be a pointer into the object to store.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](llist_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist`

```
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
{
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_append`

```
/*
 * Curl_llist_append()
 *
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_count`

```
size_t
Curl_llist_count(struct Curl_llist *list)
{
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_destroy`

```
void
Curl_llist_destroy(struct Curl_llist *list, void *user)
{
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_dtor`

```
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
{
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_element`

```
void
Curl_llist_insert_next(struct Curl_llist *list, struct Curl_llist_element *e,
                       const void *p,
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_init`

```
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
{
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_insert_next`

```
/*
 * Curl_llist_insert_next()
 *
```

[↑ Back to docs](llist_c_docs.md)

### `Curl_llist_remove`

```
void
Curl_llist_remove(struct Curl_llist *list, struct Curl_llist_element *e,
                  void *user)
```

[↑ Back to docs](llist_c_docs.md)

### `call`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)

### `const`

```
Curl_llist_insert_next(struct Curl_llist *list, struct Curl_llist_element *e,
                       const void *p,
                       struct Curl...
```

[↑ Back to docs](llist_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](llist_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `curl_memory`

```
#include "llist.h"
#include "curl_memory.h"

```

[↑ Back to docs](llist_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](llist_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](llist_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `dtor`

```
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
{
```

[↑ Back to docs](llist_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `element`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `elements`

```
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will be
 ...
```

[↑ Back to docs](llist_c_docs.md)

### `else`

```
  }
  else {
    /* if 'e' is NULL here, we insert the new element first in the list */
```

[↑ Back to docs](llist_c_docs.md)

### `end`

```
/*
 * Curl_llist_append()
 *
```

[↑ Back to docs](llist_c_docs.md)

### `entry`

```
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will be
 ...
```

[↑ Back to docs](llist_c_docs.md)

### `existing`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](llist_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `first`

```
 * entry is NULL and the list already has elements, the new one will be
 * inserted first in the list.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `for`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)

### `frees`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](llist_c_docs.md)


## G

### `given`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)


## H

### `has`

```
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will be
 ...
```

[↑ Back to docs](llist_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `head`

```
  l->dtor = dtor;
  l->head = NULL;
  l->tail = NULL;
```

[↑ Back to docs](llist_c_docs.md)

### `here`

```
  else {
    /* if 'e' is NULL here, we insert the new element first in the list */
    ne->next = e?e->next:list->head;
```

[↑ Back to docs](llist_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](llist_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](llist_c_docs.md)

### `Inserts`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](llist_c_docs.md)

### `insert`

```
/*
 * Curl_llist_insert_next()
 *
```

[↑ Back to docs](llist_c_docs.md)

### `inserted`

```
 * entry is NULL and the list already has elements, the new one will be
 * inserted first in the list.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `into`

```
 *
 * The 'ne' argument should be a pointer into the object to store.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `itself`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](llist_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](llist_c_docs.md)

### `last`

```

/* this must be the last include file */
#include "memdebug.h"
```

[↑ Back to docs](llist_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `list`

```

#include "llist.h"
#include "curl_memory.h"
```

[↑ Back to docs](llist_c_docs.md)

### `llist`

```

#include "llist.h"
#include "curl_memory.h"
```

[↑ Back to docs](llist_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `memdebug`

```
/* this must be the last include file */
#include "memdebug.h"

```

[↑ Back to docs](llist_c_docs.md)

### `memory`

```
#include "llist.h"
#include "curl_memory.h"

```

[↑ Back to docs](llist_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `must`

```

/* this must be the last include file */
#include "memdebug.h"
```

[↑ Back to docs](llist_c_docs.md)


## N

### `NULL`

```
  l->dtor = dtor;
  l->head = NULL;
  l->tail = NULL;
```

[↑ Back to docs](llist_c_docs.md)

### `new`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `next`

```
/*
 * Curl_llist_insert_next()
 *
```

[↑ Back to docs](llist_c_docs.md)


## O

### `object`

```
 *
 * The 'ne' argument should be a pointer into the object to store.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `one`

```
 *
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will b...
```

[↑ Back to docs](llist_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](llist_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](llist_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](llist_c_docs.md)

### `pointer`

```
 *
 * The 'ne' argument should be a pointer into the object to store.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `prev`

```
    list->head = ne;
    list->head->prev = NULL;
    list->head->next = NULL;
```

[↑ Back to docs](llist_c_docs.md)

### `ptr`

```
{
  ne->ptr = (void *) p;
  if(list->size == 0) {
```

[↑ Back to docs](llist_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `return`

```
  if(!e || list->size == 0)
    return;

```

[↑ Back to docs](llist_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](llist_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](llist_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `size`

```
{
  l->size = 0;
  l->dtor = dtor;
```

[↑ Back to docs](llist_c_docs.md)

### `size_t`

```

size_t
Curl_llist_count(struct Curl_llist *list)
```

[↑ Back to docs](llist_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `store`

```
 *
 * The 'ne' argument should be a pointer into the object to store.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `struct`

```
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
{
```

[↑ Back to docs](llist_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `tail`

```
  l->head = NULL;
  l->tail = NULL;
}
```

[↑ Back to docs](llist_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](llist_c_docs.md)

### `unittest`

```
/*
 * @unittest: 1300
 */
```

[↑ Back to docs](llist_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `user`

```
Curl_llist_remove(struct Curl_llist *list, struct Curl_llist_element *e,
                  void *user)
{
```

[↑ Back to docs](llist_c_docs.md)


## V

### `void`

```
 */
void
Curl_llist_init(struct Curl_llist *l, Curl_llist_dtor dtor)
```

[↑ Back to docs](llist_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](llist_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](llist_c_docs.md)

### `when`

```

  /* call the dtor() last for when it actually frees the 'e' memory itself */
  if(list->dtor)
```

[↑ Back to docs](llist_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](llist_c_docs.md)

### `while`

```
  if(list) {
    while(list->size > 0)
      Curl_llist_remove(list, list->tail, user);
```

[↑ Back to docs](llist_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](llist_c_docs.md)

### `will`

```
 * Inserts a new list element after the given one 'e'. If the given existing
 * entry is NULL and the list already has elements, the new one will be
 ...
```

[↑ Back to docs](llist_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](llist_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](llist_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
