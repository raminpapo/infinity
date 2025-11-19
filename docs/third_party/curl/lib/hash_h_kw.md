# Keywords Index: hash.h

**Source:** `third_party/curl/lib/hash.h`
**Total Keywords:** 143

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_h_docs.md)

### `allocated`

```
  size_t key_len;
  char   key[1]; /* allocated memory following the struct */
};
```

[↑ Back to docs](hash_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `Comparator`

```
/*
   Comparator function prototype. Compares two keys.
*/
```

[↑ Back to docs](hash_h_docs.md)

### `Compares`

```
/*
   Comparator function prototype. Compares two keys.
*/
```

[↑ Back to docs](hash_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash`

```

typedef void (*Curl_hash_dtor)(void *);

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_add`

```

void *Curl_hash_add(struct Curl_hash *h, void *key, size_t key_len, void *p);
void *Curl_hash_add2(struct Curl_hash *h, void *key, size_t key_len, vo...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_add2`

```
void *Curl_hash_add(struct Curl_hash *h, void *key, size_t key_len, void *p);
void *Curl_hash_add2(struct Curl_hash *h, void *key, size_t key_len, voi...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_clean`

```
void Curl_hash_destroy(struct Curl_hash *h);
void Curl_hash_clean(struct Curl_hash *h);
void Curl_hash_clean_with_criterium(struct Curl_hash *h, void ...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_clean_with_criterium`

```
void Curl_hash_clean(struct Curl_hash *h);
void Curl_hash_clean_with_criterium(struct Curl_hash *h, void *user,
                                    in...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_count`

```
void *Curl_hash_pick(struct Curl_hash *, void *key, size_t key_len);
#define Curl_hash_count(h) ((h)->size)
void Curl_hash_destroy(struct Curl_hash *h...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_delete`

```
                     Curl_hash_elem_dtor dtor);
int Curl_hash_delete(struct Curl_hash *h, void *key, size_t key_len);
void *Curl_hash_pick(struct Curl...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_destroy`

```
#define Curl_hash_count(h) ((h)->size)
void Curl_hash_destroy(struct Curl_hash *h);
void Curl_hash_clean(struct Curl_hash *h);
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_dtor`

```

typedef void (*Curl_hash_dtor)(void *);

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_elem_dtor`

```

typedef void (*Curl_hash_elem_dtor)(void *key, size_t key_len, void *p);

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_element`

```

struct Curl_hash_element {
  struct Curl_llist_element list;
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_init`

```

void Curl_hash_init(struct Curl_hash *h,
                    size_t slots,
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_iterator`

```

struct Curl_hash_iterator {
  struct Curl_hash *hash;
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_next_element`

```
struct Curl_hash_element *
Curl_hash_next_element(struct Curl_hash_iterator *iter);

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_offt_get`

```
int Curl_hash_offt_remove(struct Curl_hash *h, curl_off_t id);
void *Curl_hash_offt_get(struct Curl_hash *h, curl_off_t id);

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_offt_init`

```
/* Hash for `curl_off_t` as key */
void Curl_hash_offt_init(struct Curl_hash *h, size_t slots,
                         Curl_hash_dtor dtor);
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_offt_remove`

```
void *Curl_hash_offt_set(struct Curl_hash *h, curl_off_t id, void *elem);
int Curl_hash_offt_remove(struct Curl_hash *h, curl_off_t id);
void *Curl_ha...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_offt_set`

```

void *Curl_hash_offt_set(struct Curl_hash *h, curl_off_t id, void *elem);
int Curl_hash_offt_remove(struct Curl_hash *h, curl_off_t id);
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_pick`

```
int Curl_hash_delete(struct Curl_hash *h, void *key, size_t key_len);
void *Curl_hash_pick(struct Curl_hash *, void *key, size_t key_len);
#define Cur...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_print`

```

void Curl_hash_print(struct Curl_hash *h,
                     void (*func)(void *));
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_start_iterate`

```
                            size_t key2_len);
void Curl_hash_start_iterate(struct Curl_hash *hash,
                             struct Curl_hash_itera...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_hash_str`

```
                                    int (*comp)(void *, void *));
size_t Curl_hash_str(void *key, size_t key_length, size_t slots_num);
size_t Curl_st...
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_llist`

```
struct Curl_hash {
  struct Curl_llist *table;

```

[↑ Back to docs](hash_h_docs.md)

### `Curl_llist_element`

```
struct Curl_hash_element {
  struct Curl_llist_element list;
  void   *ptr;
```

[↑ Back to docs](hash_h_docs.md)

### `Curl_str_key_compare`

```
size_t Curl_hash_str(void *key, size_t key_length, size_t slots_num);
size_t Curl_str_key_compare(void *k1, size_t key1_len, void *k2,
               ...
```

[↑ Back to docs](hash_h_docs.md)

### `char`

```
  size_t key_len;
  char   key[1]; /* allocated memory following the struct */
};
```

[↑ Back to docs](hash_h_docs.md)

### `comp`

```
*/
typedef size_t (*comp_function) (void *key1,
                                 size_t key1_len,
```

[↑ Back to docs](hash_h_docs.md)

### `comp_func`

```
*/
typedef size_t (*comp_function) (void *key1,
                                 size_t key1_len,
```

[↑ Back to docs](hash_h_docs.md)

### `comp_function`

```
*/
typedef size_t (*comp_function) (void *key1,
                                 size_t key1_len,
```

[↑ Back to docs](hash_h_docs.md)

### `comparator`

```
                    hash_function hfunc,
                    comp_function comparator,
                    Curl_hash_dtor dtor);
```

[↑ Back to docs](hash_h_docs.md)

### `compare`

```

  /* Comparator function to compare keys */
  comp_function comp_func;
```

[↑ Back to docs](hash_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `curl_off_t`

```

/* Hash for `curl_off_t` as key */
void Curl_hash_offt_init(struct Curl_hash *h, size_t slots,
```

[↑ Back to docs](hash_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hash_h_docs.md)

### `current_element`

```
  size_t slot_index;
  struct Curl_llist_element *current_element;
};
```

[↑ Back to docs](hash_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HASH_H
#define HEADER_CURL_HASH_H
/***************************************************************************
```

[↑ Back to docs](hash_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `dtor`

```

typedef void (*Curl_hash_dtor)(void *);

```

[↑ Back to docs](hash_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `elem`

```

typedef void (*Curl_hash_elem_dtor)(void *key, size_t key_len, void *p);

```

[↑ Back to docs](hash_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_HASH_H */

```

[↑ Back to docs](hash_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `following`

```
  size_t key_len;
  char   key[1]; /* allocated memory following the struct */
};
```

[↑ Back to docs](hash_h_docs.md)

### `for`

```

  /* Hash function to be used for this hash table */
  hash_function hash_func;
```

[↑ Back to docs](hash_h_docs.md)

### `func`

```

/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
```

[↑ Back to docs](hash_h_docs.md)

### `function`

```

/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
```

[↑ Back to docs](hash_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hash_h_docs.md)


## H

### `HEADER_CURL_HASH_H`

```
#ifndef HEADER_CURL_HASH_H
#define HEADER_CURL_HASH_H
```

[↑ Back to docs](hash_h_docs.md)

### `Hash`

```

/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
```

[↑ Back to docs](hash_h_docs.md)

### `hash`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `hash_func`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `hash_function`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `hfunc`

```
                    size_t slots,
                    hash_function hfunc,
                    comp_function comparator,
```

[↑ Back to docs](hash_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HASH_H
#define HEADER_CURL_HASH_H
```

[↑ Back to docs](hash_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hash_h_docs.md)

### `int`

```
                     Curl_hash_elem_dtor dtor);
int Curl_hash_delete(struct Curl_hash *h, void *key, size_t key_len);
void *Curl_hash_pick(struct Curl...
```

[↑ Back to docs](hash_h_docs.md)

### `iter`

```

struct Curl_hash_iterator {
  struct Curl_hash *hash;
```

[↑ Back to docs](hash_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `key`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `key1`

```
*/
typedef size_t (*comp_function) (void *key1,
                                 size_t key1_len,
```

[↑ Back to docs](hash_h_docs.md)

### `key1_len`

```
typedef size_t (*comp_function) (void *key1,
                                 size_t key1_len,
                                 void *key2,
```

[↑ Back to docs](hash_h_docs.md)

### `key2`

```
                                 size_t key1_len,
                                 void *key2,
                                 size_t key2_len);
```

[↑ Back to docs](hash_h_docs.md)

### `key2_len`

```
                                 void *key2,
                                 size_t key2_len);

```

[↑ Back to docs](hash_h_docs.md)

### `key_len`

```
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
                                 size_t slots_num);
```

[↑ Back to docs](hash_h_docs.md)

### `key_length`

```
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
                                 size_t slots_num);
```

[↑ Back to docs](hash_h_docs.md)

### `keys`

```
/*
   Comparator function prototype. Compares two keys.
*/
```

[↑ Back to docs](hash_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `list`

```

#include "llist.h"

```

[↑ Back to docs](hash_h_docs.md)

### `llist`

```

#include "llist.h"

```

[↑ Back to docs](hash_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `memory`

```
  size_t key_len;
  char   key[1]; /* allocated memory following the struct */
};
```

[↑ Back to docs](hash_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hash_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_h_docs.md)

### `prototype`

```

/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
```

[↑ Back to docs](hash_h_docs.md)

### `ptr`

```
  struct Curl_llist_element list;
  void   *ptr;
  Curl_hash_elem_dtor dtor;
```

[↑ Back to docs](hash_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `size`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `size_t`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)

### `slot_index`

```
  struct Curl_hash *hash;
  size_t slot_index;
  struct Curl_llist_element *current_element;
```

[↑ Back to docs](hash_h_docs.md)

### `slots`

```
                                 size_t key_length,
                                 size_t slots_num);

```

[↑ Back to docs](hash_h_docs.md)

### `slots_num`

```
                                 size_t key_length,
                                 size_t slots_num);

```

[↑ Back to docs](hash_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `stddef`

```

#include <stddef.h>

```

[↑ Back to docs](hash_h_docs.md)

### `struct`

```

struct Curl_hash {
  struct Curl_llist *table;
```

[↑ Back to docs](hash_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `table`

```
struct Curl_hash {
  struct Curl_llist *table;

```

[↑ Back to docs](hash_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `two`

```
/*
   Comparator function prototype. Compares two keys.
*/
```

[↑ Back to docs](hash_h_docs.md)

### `typedef`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hash_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `used`

```

  /* Hash function to be used for this hash table */
  hash_function hash_func;
```

[↑ Back to docs](hash_h_docs.md)

### `user`

```
void Curl_hash_clean(struct Curl_hash *h);
void Curl_hash_clean_with_criterium(struct Curl_hash *h, void *user,
                                    in...
```

[↑ Back to docs](hash_h_docs.md)


## V

### `void`

```
/* Hash function prototype */
typedef size_t (*hash_function) (void *key,
                                 size_t key_length,
```

[↑ Back to docs](hash_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
