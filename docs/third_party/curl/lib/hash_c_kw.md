# Keywords Index: hash.c

**Source:** `third_party/curl/lib/hash.c`
**Total Keywords:** 232

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_c_docs.md)

### `after`

```
{
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
```

[↑ Back to docs](hash_c_docs.md)

### `all`

```
{
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
```

[↑ Back to docs](hash_c_docs.md)

### `allocate`

```
{
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
```

[↑ Back to docs](hash_c_docs.md)

### `allocates`

```
/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table if...
```

[↑ Back to docs](hash_c_docs.md)

### `already`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `any`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `anymore`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `ask`

```
      lnext = le->next;
      /* ask the callback function if we shall remove this entry or not */
      if(!comp || comp(user, he->ptr)) {
```

[↑ Back to docs](hash_c_docs.md)

### `attributes`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_c_docs.md)

### `break`

```
      --h->size;
      break;
    }
```

[↑ Back to docs](hash_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `Cleans`

```

/* Cleans all entries that pass the comp function criteria. */
void
```

[↑ Back to docs](hash_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash`

```
{
  struct Curl_hash *h = (struct Curl_hash *) user;
  struct Curl_hash_element *e = (struct Curl_hash_element *) element;
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_add`

```

void *Curl_hash_add2(struct Curl_hash *h, void *key, size_t key_len, void *p,
                     Curl_hash_elem_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_add2`

```

void *Curl_hash_add2(struct Curl_hash *h, void *key, size_t key_len, void *p,
                     Curl_hash_elem_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_clean`

```
void
Curl_hash_clean(struct Curl_hash *h)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_clean_with_criterium`

```
{
  Curl_hash_clean_with_criterium(h, NULL, NULL);
}
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_delete`

```
 */
int Curl_hash_delete(struct Curl_hash *h, void *key, size_t key_len)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_destroy`

```
void
Curl_hash_destroy(struct Curl_hash *h)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_dtor`

```
               comp_function comparator,
               Curl_hash_dtor dtor)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_elem_dtor`

```
mk_hash_element(const void *key, size_t key_len, const void *p,
                Curl_hash_elem_dtor dtor)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_element`

```
  struct Curl_hash *h = (struct Curl_hash *) user;
  struct Curl_hash_element *e = (struct Curl_hash_element *) element;

```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_init`

```
void
Curl_hash_init(struct Curl_hash *h,
               size_t slots,
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_iterator`

```
void Curl_hash_start_iterate(struct Curl_hash *hash,
                             struct Curl_hash_iterator *iter)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_next_element`

```
struct Curl_hash_element *
Curl_hash_next_element(struct Curl_hash_iterator *iter)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_offt_get`

```

void *Curl_hash_offt_get(struct Curl_hash *h, curl_off_t id)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_offt_init`

```

void Curl_hash_offt_init(struct Curl_hash *h,
                         size_t slots,
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_offt_remove`

```

int Curl_hash_offt_remove(struct Curl_hash *h, curl_off_t id)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_offt_set`

```

void *Curl_hash_offt_set(struct Curl_hash *h, curl_off_t id, void *elem)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_pick`

```
void *
Curl_hash_pick(struct Curl_hash *h, void *key, size_t key_len)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_print`

```
#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
                     void (*func)(void *...
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_start_iterate`

```

void Curl_hash_start_iterate(struct Curl_hash *hash,
                             struct Curl_hash_iterator *iter)
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_hash_str`

```

size_t Curl_hash_str(void *key, size_t key_length, size_t slots_num)
{
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist`

```
  struct Curl_hash_element  *he;
  struct Curl_llist_element *le;
  struct Curl_llist *l;
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist_append`

```
  if(he) {
    Curl_llist_append(l, he, &he->list);
    ++h->size;
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist_destroy`

```
    for(i = 0; i < h->slots; ++i) {
      Curl_llist_destroy(&h->table[i], (void *) h);
    }
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist_element`

```
  struct Curl_hash_element  *he;
  struct Curl_llist_element *le;
  struct Curl_llist *l;
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist_init`

```
    for(i = 0; i < h->slots; ++i)
      Curl_llist_init(&h->table[i], hash_element_dtor);
  }
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_llist_remove`

```
    if(h->comp_func(he->key, he->key_len, key, key_len)) {
      Curl_llist_remove(l, le, (void *)h);
      --h->size;
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_safefree`

```
    }
    Curl_safefree(h->table);
  }
```

[↑ Back to docs](hash_c_docs.md)

### `Curl_str_key_compare`

```

size_t Curl_str_key_compare(void *k1, size_t key1_len,
                            void *k2, size_t key2_len)
```

[↑ Back to docs](hash_c_docs.md)

### `callback`

```
      lnext = le->next;
      /* ask the callback function if we shall remove this entry or not */
      if(!comp || comp(user, he->ptr)) {
```

[↑ Back to docs](hash_c_docs.md)

### `char`

```
{
  const char *key_str = (const char *) key;
  const char *end = key_str + key_length;
```

[↑ Back to docs](hash_c_docs.md)

### `comp`

```
               hash_function hfunc,
               comp_function comparator,
               Curl_hash_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `comp_func`

```
               hash_function hfunc,
               comp_function comparator,
               Curl_hash_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `comp_function`

```
               hash_function hfunc,
               comp_function comparator,
               Curl_hash_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `comparator`

```
               hash_function hfunc,
               comp_function comparator,
               Curl_hash_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `const`

```
static struct Curl_hash_element *
mk_hash_element(const void *key, size_t key_len, const void *p,
                Curl_hash_elem_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `contents`

```

#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
```

[↑ Back to docs](hash_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `criteria`

```

/* Cleans all entries that pass the comp function criteria. */
void
```

[↑ Back to docs](hash_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `curl_memory`

```
#include "llist.h"
#include "curl_memory.h"

```

[↑ Back to docs](hash_c_docs.md)

### `curl_off_t`

```

void *Curl_hash_offt_set(struct Curl_hash *h, curl_off_t id, void *elem)
{
```

[↑ Back to docs](hash_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hash_c_docs.md)

### `current`

```
  iter->slot_index = 0;
  iter->current_element = NULL;
}
```

[↑ Back to docs](hash_c_docs.md)

### `current_element`

```
  iter->slot_index = 0;
  iter->current_element = NULL;
}
```

[↑ Back to docs](hash_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(h);
  DEBUGASSERT(slots);
```

[↑ Back to docs](hash_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Destroys`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `data`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `deallocation`

```
/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `debugging`

```

#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
```

[↑ Back to docs](hash_c_docs.md)

### `define`

```

#define FETCH_LIST(x,y,z) &x->table[x->hash_func(y, z, x->slots)]

```

[↑ Back to docs](hash_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `done`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `dtor`

```
static void
hash_element_dtor(void *user, void *element)
{
```

[↑ Back to docs](hash_c_docs.md)

### `dump`

```

  fprintf(stderr, "=Hash dump=\n");

```

[↑ Back to docs](hash_c_docs.md)

### `dynamic`

```
/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
 *
```

[↑ Back to docs](hash_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `elem`

```
static void
hash_element_dtor(void *user, void *element)
{
```

[↑ Back to docs](hash_c_docs.md)

### `element`

```
static void
hash_element_dtor(void *user, void *element)
{
```

[↑ Back to docs](hash_c_docs.md)

### `else`

```
      e->dtor(e->key, e->key_len, e->ptr);
    else
      h->dtor(e->ptr);
```

[↑ Back to docs](hash_c_docs.md)

### `empty`

```
  if(!h->table)
    return NULL; /* empty hash, nothing to return */

```

[↑ Back to docs](hash_c_docs.md)

### `end`

```
  if(he) {
    Curl_llist_append(l, he, &he->list);
    ++h->size;
```

[↑ Back to docs](hash_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](hash_c_docs.md)

### `entries`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)

### `entry`

```
    ++h->size;
    return p; /* return the new entry */
  }
```

[↑ Back to docs](hash_c_docs.md)

### `error`

```
/* Initializes a hash structure.
 * Return 1 on error, 0 is fine.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_c_docs.md)


## F

### `FETCH_LIST`

```

#define FETCH_LIST(x,y,z) &x->table[x->hash_func(y, z, x->slots)]

```

[↑ Back to docs](hash_c_docs.md)

### `failure`

```

  return NULL; /* failure */
}
```

[↑ Back to docs](hash_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `find`

```

  /* If we have reached the end of the list, find the next one */
  if(!iter->current_element) {
```

[↑ Back to docs](hash_c_docs.md)

### `fine`

```
/* Initializes a hash structure.
 * Return 1 on error, 0 is fine.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `first`

```
    list = &h->table[i];
    le = list->head; /* get first list entry */
    while(le) {
```

[↑ Back to docs](hash_c_docs.md)

### `for`

```
      return NULL; /* OOM */
    for(i = 0; i < h->slots; ++i)
      Curl_llist_init(&h->table[i], hash_element_dtor);
```

[↑ Back to docs](hash_c_docs.md)

### `fprintf`

```

  fprintf(stderr, "=Hash dump=\n");

```

[↑ Back to docs](hash_c_docs.md)

### `free`

```

  free(e);
}
```

[↑ Back to docs](hash_c_docs.md)

### `func`

```
               size_t slots,
               hash_function hfunc,
               comp_function comparator,
```

[↑ Back to docs](hash_c_docs.md)

### `function`

```
               size_t slots,
               hash_function hfunc,
               comp_function comparator,
```

[↑ Back to docs](hash_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hash_c_docs.md)


## G

### `Get`

```

  /* Get the next element in the current list, if any */
  if(iter->current_element)
```

[↑ Back to docs](hash_c_docs.md)

### `get`

```
    list = &h->table[i];
    le = list->head; /* get first list entry */
    while(le) {
```

[↑ Back to docs](hash_c_docs.md)

### `given`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)


## H

### `Hash`

```

  fprintf(stderr, "=Hash dump=\n");

```

[↑ Back to docs](hash_c_docs.md)

### `hash`

```

#include "hash.h"
#include "llist.h"
```

[↑ Back to docs](hash_c_docs.md)

### `hash_element_dtor`

```
static void
hash_element_dtor(void *user, void *element)
{
```

[↑ Back to docs](hash_c_docs.md)

### `hash_func`

```
               size_t slots,
               hash_function hfunc,
               comp_function comparator,
```

[↑ Back to docs](hash_c_docs.md)

### `hash_function`

```
               size_t slots,
               hash_function hfunc,
               comp_function comparator,
```

[↑ Back to docs](hash_c_docs.md)

### `hashes`

```

#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
```

[↑ Back to docs](hash_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `head`

```

  for(le = l->head; le; le = le->next) {
    he = (struct Curl_hash_element *) le->ptr;
```

[↑ Back to docs](hash_c_docs.md)

### `hfunc`

```
               size_t slots,
               hash_function hfunc,
               comp_function comparator,
```

[↑ Back to docs](hash_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hash_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Initializes`

```

/* Initializes a hash structure.
 * Return 1 on error, 0 is fine.
```

[↑ Back to docs](hash_c_docs.md)

### `Insert`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `identified`

```

/* Remove the identified hash entry.
 * Returns non-zero on failure.
```

[↑ Back to docs](hash_c_docs.md)

### `if`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hash_c_docs.md)

### `index`

```
  iter->hash = hash;
  iter->slot_index = 0;
  iter->current_element = NULL;
```

[↑ Back to docs](hash_c_docs.md)

### `int`

```
 */
int Curl_hash_delete(struct Curl_hash *h, void *key, size_t key_len)
{
```

[↑ Back to docs](hash_c_docs.md)

### `iter`

```
{
  Curl_hash_clean_with_criterium(h, NULL, NULL);
}
```

[↑ Back to docs](hash_c_docs.md)

### `its`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `key`

```
    if(e->dtor)
      e->dtor(e->key, e->key_len, e->ptr);
    else
```

[↑ Back to docs](hash_c_docs.md)

### `key1_len`

```

size_t Curl_str_key_compare(void *k1, size_t key1_len,
                            void *k2, size_t key2_len)
```

[↑ Back to docs](hash_c_docs.md)

### `key2_len`

```
size_t Curl_str_key_compare(void *k1, size_t key1_len,
                            void *k2, size_t key2_len)
{
```

[↑ Back to docs](hash_c_docs.md)

### `key_len`

```
    if(e->dtor)
      e->dtor(e->key, e->key_len, e->ptr);
    else
```

[↑ Back to docs](hash_c_docs.md)

### `key_length`

```

size_t Curl_hash_str(void *key, size_t key_length, size_t slots_num)
{
```

[↑ Back to docs](hash_c_docs.md)

### `key_str`

```
{
  const char *key_str = (const char *) key;
  const char *end = key_str + key_length;
```

[↑ Back to docs](hash_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_c_docs.md)

### `last`

```

/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](hash_c_docs.md)

### `last_index`

```
  struct Curl_hash_element *he;
  size_t last_index = ~0;

```

[↑ Back to docs](hash_c_docs.md)

### `lazily`

```
/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table if...
```

[↑ Back to docs](hash_c_docs.md)

### `less`

```
        Curl_llist_remove(list, le, (void *) h);
        --h->size; /* one less entry in the hash now */
      }
```

[↑ Back to docs](hash_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `list`

```
#include "hash.h"
#include "llist.h"
#include "curl_memory.h"
```

[↑ Back to docs](hash_c_docs.md)

### `llist`

```
#include "hash.h"
#include "llist.h"
#include "curl_memory.h"
```

[↑ Back to docs](hash_c_docs.md)

### `lnext`

```
  struct Curl_llist_element *le;
  struct Curl_llist_element *lnext;
  struct Curl_llist *list;
```

[↑ Back to docs](hash_c_docs.md)


## M

### `malloc`

```
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
         ...
```

[↑ Back to docs](hash_c_docs.md)

### `match`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `memcmp`

```
{
  if((key1_len == key2_len) && !memcmp(k1, k2, key1_len))
    return 1;
```

[↑ Back to docs](hash_c_docs.md)

### `memcpy`

```
    /* copy the key */
    memcpy(he->key, key, key_len);
    he->key_len = key_len;
```

[↑ Back to docs](hash_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](hash_c_docs.md)

### `memory`

```
#include "llist.h"
#include "curl_memory.h"

```

[↑ Back to docs](hash_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `mk_hash_element`

```
static struct Curl_hash_element *
mk_hash_element(const void *key, size_t key_len, const void *p,
                Curl_hash_elem_dtor dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)


## N

### `NULL`

```
      h->dtor(e->ptr);
    e->ptr = NULL;
  }
```

[↑ Back to docs](hash_c_docs.md)

### `needed`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `new`

```
    ++h->size;
    return p; /* return the new entry */
  }
```

[↑ Back to docs](hash_c_docs.md)

### `next`

```

  for(le = l->head; le; le = le->next) {
    he = (struct Curl_hash_element *) le->ptr;
```

[↑ Back to docs](hash_c_docs.md)

### `non`

```
/* Remove the identified hash entry.
 * Returns non-zero on failure.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `not`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `nothing`

```
  if(!h->table)
    return NULL; /* empty hash, nothing to return */

```

[↑ Back to docs](hash_c_docs.md)

### `now`

```
        Curl_llist_remove(list, le, (void *) h);
        --h->size; /* one less entry in the hash now */
      }
```

[↑ Back to docs](hash_c_docs.md)


## O

### `OOM`

```
    if(!h->table)
      return NULL; /* OOM */
    for(i = 0; i < h->slots; ++i)
```

[↑ Back to docs](hash_c_docs.md)

### `one`

```
 * data is replaced. This function also "lazily" allocates the table if
 * needed, as it is not done in the _init function (anymore).
 *
```

[↑ Back to docs](hash_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hash_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `pass`

```

/* Cleans all entries that pass the comp function criteria. */
void
```

[↑ Back to docs](hash_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_c_docs.md)

### `plus`

```
{
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
```

[↑ Back to docs](hash_c_docs.md)

### `prepping`

```
/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `ptr`

```

  if(e->ptr) {
    if(e->dtor)
```

[↑ Back to docs](hash_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)


## R

### `Remove`

```

/* Remove the identified hash entry.
 * Returns non-zero on failure.
```

[↑ Back to docs](hash_c_docs.md)

### `Removes`

```

/* Removes all the entries in the given hash.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Retrieves`

```

/* Retrieves a hash element.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Return`

```
/* Initializes a hash structure.
 * Return 1 on error, 0 is fine.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Returns`

```
/* Remove the identified hash entry.
 * Returns non-zero on failure.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `reached`

```

  /* If we have reached the end of the list, find the next one */
  if(!iter->current_element) {
```

[↑ Back to docs](hash_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `remove`

```
    if(h->comp_func(he->key, he->key_len, key, key_len)) {
      Curl_llist_remove(l, le, (void *)h);
      --h->size;
```

[↑ Back to docs](hash_c_docs.md)

### `replaced`

```
/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table if...
```

[↑ Back to docs](hash_c_docs.md)

### `resets`

```

/* Destroys all the entries in the given hash and resets its attributes,
 * prepping the given hash for [static|dynamic] deallocation.
```

[↑ Back to docs](hash_c_docs.md)

### `return`

```
  }
  return he;
}
```

[↑ Back to docs](hash_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hash_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `shall`

```
      lnext = le->next;
      /* ask the callback function if we shall remove this entry or not */
      if(!comp || comp(user, he->ptr)) {
```

[↑ Back to docs](hash_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `size`

```
Curl_hash_init(struct Curl_hash *h,
               size_t slots,
               hash_function hfunc,
```

[↑ Back to docs](hash_c_docs.md)

### `size_t`

```
Curl_hash_init(struct Curl_hash *h,
               size_t slots,
               hash_function hfunc,
```

[↑ Back to docs](hash_c_docs.md)

### `sizeof`

```
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
         ...
```

[↑ Back to docs](hash_c_docs.md)

### `slot_index`

```
  iter->hash = hash;
  iter->slot_index = 0;
  iter->current_element = NULL;
```

[↑ Back to docs](hash_c_docs.md)

### `slots`

```
Curl_hash_init(struct Curl_hash *h,
               size_t slots,
               hash_function hfunc,
```

[↑ Back to docs](hash_c_docs.md)

### `slots_num`

```

size_t Curl_hash_str(void *key, size_t key_length, size_t slots_num)
{
```

[↑ Back to docs](hash_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `static`

```

static void
hash_element_dtor(void *user, void *element)
```

[↑ Back to docs](hash_c_docs.md)

### `stderr`

```

  fprintf(stderr, "=Hash dump=\n");

```

[↑ Back to docs](hash_c_docs.md)

### `store`

```
{
  /* allocate the struct plus memory after it to store the key */
  struct Curl_hash_element *he = malloc(sizeof(struct Curl_hash_element) +
```

[↑ Back to docs](hash_c_docs.md)

### `struct`

```
{
  struct Curl_hash *h = (struct Curl_hash *) user;
  struct Curl_hash_element *e = (struct Curl_hash_element *) element;
```

[↑ Back to docs](hash_c_docs.md)

### `structure`

```

/* Initializes a hash structure.
 * Return 1 on error, 0 is fine.
```

[↑ Back to docs](hash_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `table`

```

  h->table = NULL;
  h->hash_func = hfunc;
```

[↑ Back to docs](hash_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)

### `that`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `their`

```

#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
```

[↑ Back to docs](hash_c_docs.md)

### `there`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hash_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1602
 * @unittest: 1603
```

[↑ Back to docs](hash_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `useful`

```

#if 0 /* useful function for debugging hashes and their contents */
void Curl_hash_print(struct Curl_hash *h,
```

[↑ Back to docs](hash_c_docs.md)

### `user`

```
static void
hash_element_dtor(void *user, void *element)
{
```

[↑ Back to docs](hash_c_docs.md)


## V

### `void`

```

static void
hash_element_dtor(void *user, void *element)
```

[↑ Back to docs](hash_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hash_c_docs.md)

### `was`

```

/* Insert the data in the hash. If there already was a match in the hash, that
 * data is replaced. This function also "lazily" allocates the table i...
```

[↑ Back to docs](hash_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hash_c_docs.md)

### `while`

```
    le = list->head; /* get first list entry */
    while(le) {
      struct Curl_hash_element *he = le->ptr;
```

[↑ Back to docs](hash_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hash_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hash_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hash_c_docs.md)


## Z

### `zero`

```
/* Remove the identified hash entry.
 * Returns non-zero on failure.
 *
```

[↑ Back to docs](hash_c_docs.md)


## _

### `_init`

```
void
Curl_hash_init(struct Curl_hash *h,
               size_t slots,
```

[↑ Back to docs](hash_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
