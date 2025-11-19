# Keywords Index: splay.c

**Source:** `third_party/curl/lib/splay.c`
**Total Keywords:** 228

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_c_docs.md)

### `actually`

```
     to remove, as otherwise we might be trying to remove a node that
     is not actually in the tree.

```

[↑ Back to docs](splay_c_docs.md)

### `add`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `already`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `always`

```

      return t; /* the root node always stays the same */
    }
```

[↑ Back to docs](splay_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `appear`

```
    ~0, -1
  }; /* will *NEVER* appear */

```

[↑ Back to docs](splay_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `assemble`

```

  l->larger = t->smaller;                                /* assemble */
  r->smaller = t->larger;
```

[↑ Back to docs](splay_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)


## B

### `Build`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_c_docs.md)

### `best`

```

/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger...
```

[↑ Back to docs](splay_c_docs.md)

### `big`

```
  if(compare(i, t->key) < 0) {
    /* even the smallest is too big */
    *removed = NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `break`

```
      if(!t->smaller)
        break;
      if(compare(i, t->smaller->key) < 0) {
```

[↑ Back to docs](splay_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `Check`

```

  /* FIRST! Check if there is a list with identical keys */
  x = t->samen;
```

[↑ Back to docs](splay_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Curl_splay`

```
 */
#define compare(i,j) Curl_splaycomparekeys((i),(j))

```

[↑ Back to docs](splay_c_docs.md)

### `Curl_splaycomparekeys`

```
 */
#define compare(i,j) Curl_splaycomparekeys((i),(j))

```

[↑ Back to docs](splay_c_docs.md)

### `Curl_splaygetbest`

```
   the key */
struct Curl_tree *Curl_splaygetbest(struct curltime i,
                                    struct Curl_tree *t,
```

[↑ Back to docs](splay_c_docs.md)

### `Curl_splayinsert`

```
 */
struct Curl_tree *Curl_splayinsert(struct curltime i,
                                   struct Curl_tree *t,
```

[↑ Back to docs](splay_c_docs.md)

### `Curl_splayremove`

```
 */
int Curl_splayremove(struct Curl_tree *t,
                     struct Curl_tree *removenode,
```

[↑ Back to docs](splay_c_docs.md)

### `Curl_tree`

```
 */
struct Curl_tree *Curl_splay(struct curltime i,
                             struct Curl_tree *t)
```

[↑ Back to docs](splay_c_docs.md)

### `can`

```
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can unlink it easily. */
    if(removenode->samen == re...
```

[↑ Back to docs](splay_c_docs.md)

### `cannot`

```

     We cannot just compare the keys here as a double remove in quick
     succession of a node with key != KEY_NOTUSED && same != NULL
```

[↑ Back to docs](splay_c_docs.md)

### `caught`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)

### `circular`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `comp`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `compare`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `compares`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `const`

```
{
  static const struct curltime KEY_NOTUSED = {
    ~0, -1
```

[↑ Back to docs](splay_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `could`

```
     succession of a node with key != KEY_NOTUSED && same != NULL
     could return the same key but a different node. */
  if(t != removenode)
```

[↑ Back to docs](splay_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](splay_c_docs.md)

### `curltime`

```
 */
struct Curl_tree *Curl_splay(struct curltime i,
                             struct Curl_tree *t)
```

[↑ Back to docs](splay_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Deletes`

```

/* Deletes the very node we point out from the tree if it is there. Stores a
 * pointer to the new resulting tree in 'newroot'.
```

[↑ Back to docs](splay_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `define`

```
 */
#define compare(i,j) Curl_splaycomparekeys((i),(j))

```

[↑ Back to docs](splay_c_docs.md)

### `deletes`

```

/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger...
```

[↑ Back to docs](splay_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `different`

```
     succession of a node with key != KEY_NOTUSED && same != NULL
     could return the same key but a different node. */
  if(t != removenode)
```

[↑ Back to docs](splay_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `does`

```
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `double`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)

### `doubly`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)


## E

### `Ensures`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)

### `easily`

```
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can unlink it easily. */
    if(removenode->samen == re...
```

[↑ Back to docs](splay_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `element`

```

  /* we splayed the tree to the smallest element, there is no smaller */
  x = t->larger;
```

[↑ Back to docs](splay_c_docs.md)

### `else`

```
    }
    else if(comp > 0) {
      if(!t->larger)
```

[↑ Back to docs](splay_c_docs.md)

### `end`

```
         a doubly-linked circular list of nodes. We add the new 'node' struct
         to the end of this list. */

```

[↑ Back to docs](splay_c_docs.md)

### `equal`

```
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
 *  positive when : when i is larger  than j
```

[↑ Back to docs](splay_c_docs.md)

### `error`

```
 *
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
```

[↑ Back to docs](splay_c_docs.md)

### `errors`

```
 *
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
```

[↑ Back to docs](splay_c_docs.md)

### `even`

```
  if(compare(i, t->key) < 0) {
    /* even the smallest is too big */
    *removed = NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `exists`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_c_docs.md)


## F

### `FIRST`

```

  /* FIRST! Check if there is a list with identical keys */
  x = t->samen;
```

[↑ Back to docs](splay_c_docs.md)

### `Finds`

```

/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger...
```

[↑ Back to docs](splay_c_docs.md)

### `First`

```

  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
```

[↑ Back to docs](splay_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `find`

```

  /* find smallest */
  t = Curl_splay(tv_zero, t);
```

[↑ Back to docs](splay_c_docs.md)

### `fit`

```

/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger...
```

[↑ Back to docs](splay_c_docs.md)

### `for`

```

  for(;;) {
    long comp = compare(i, t->key);
```

[↑ Back to docs](splay_c_docs.md)

### `from`

```

/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger...
```

[↑ Back to docs](splay_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](splay_c_docs.md)


## G

### `gets`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)

### `got`

```

  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
```

[↑ Back to docs](splay_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `here`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Insert`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `identical`

```

  /* no identical nodes (yet), we are the only one in the list of nodes */
  node->samen = node;
```

[↑ Back to docs](splay_c_docs.md)

### `identify`

```
      node->key = KEY_NOTUSED; /* we set the key in the sub node to NOTUSED
                                  to quickly identify this node as a subno...
```

[↑ Back to docs](splay_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](splay_c_docs.md)

### `int`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `into`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)


## J

### `just`

```

     We cannot just compare the keys here as a double remove in quick
     succession of a node with key != KEY_NOTUSED && same != NULL
```

[↑ Back to docs](splay_c_docs.md)


## K

### `KEY_NOTUSED`

```
{
  static const struct curltime KEY_NOTUSED = {
    ~0, -1
```

[↑ Back to docs](splay_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Key`

```
  if(compare(KEY_NOTUSED, removenode->key) == 0) {
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can ...
```

[↑ Back to docs](splay_c_docs.md)

### `key`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `keys`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_c_docs.md)

### `larger`

```
 *  zero          : when i is equal   to   j
 *  positive when : when i is larger  than j
 */
```

[↑ Back to docs](splay_c_docs.md)

### `last`

```
 *
 * NOTE: when the last node of the tree is removed, there is no tree left so
 * 'newroot' will be made to point to NULL.
```

[↑ Back to docs](splay_c_docs.md)

### `left`

```
 *
 * NOTE: when the last node of the tree is removed, there is no tree left so
 * 'newroot' will be made to point to NULL.
```

[↑ Back to docs](splay_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `link`

```
      }
      r->smaller = t;                               /* link smaller */
      r = t;
```

[↑ Back to docs](splay_c_docs.md)

### `linked`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `links`

```
    /* 'x' is the new root node, we just make it use the root node's
       smaller/larger links */

```

[↑ Back to docs](splay_c_docs.md)

### `list`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `long`

```
  for(;;) {
    long comp = compare(i, t->key);
    if(comp < 0) {
```

[↑ Back to docs](splay_c_docs.md)


## M

### `macro`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `made`

```
 * NOTE: when the last node of the tree is removed, there is no tree left so
 * 'newroot' will be made to point to NULL.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `make`

```

  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
```

[↑ Back to docs](splay_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `means`

```
/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger ...
```

[↑ Back to docs](splay_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `might`

```
  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
     is n...
```

[↑ Back to docs](splay_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)


## N

### `NEVER`

```
    ~0, -1
  }; /* will *NEVER* appear */

```

[↑ Back to docs](splay_c_docs.md)

### `NOTE`

```
 *
 * NOTE: when the last node of the tree is removed, there is no tree left so
 * 'newroot' will be made to point to NULL.
```

[↑ Back to docs](splay_c_docs.md)

### `NOTUSED`

```
{
  static const struct curltime KEY_NOTUSED = {
    ~0, -1
```

[↑ Back to docs](splay_c_docs.md)

### `NULL`

```
    return t;
  N.smaller = N.larger = NULL;
  l = r = &N;
```

[↑ Back to docs](splay_c_docs.md)

### `negative`

```
 *
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
```

[↑ Back to docs](splay_c_docs.md)

### `never`

```
    if(removenode->samen == removenode)
      /* A non-subnode should never be set to KEY_NOTUSED */
      return 3;
```

[↑ Back to docs](splay_c_docs.md)

### `new`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `newroot`

```
/* Deletes the very node we point out from the tree if it is there. Stores a
 * pointer to the new resulting tree in 'newroot'.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `node`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `nodes`

```
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular list of nodes. We add the new 'node' ...
```

[↑ Back to docs](splay_c_docs.md)

### `non`

```
  if(!t) {
    *removed = NULL; /* none removed since there was no root */
    return NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `none`

```
  if(!t) {
    *removed = NULL; /* none removed since there was no root */
    return NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `not`

```
/*
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
```

[↑ Back to docs](splay_c_docs.md)


## O

### `one`

```

  /* no identical nodes (yet), we are the only one in the list of nodes */
  node->samen = node;
```

[↑ Back to docs](splay_c_docs.md)

### `only`

```

  /* no identical nodes (yet), we are the only one in the list of nodes */
  node->samen = node;
```

[↑ Back to docs](splay_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `otherwise`

```
  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
     is n...
```

[↑ Back to docs](splay_c_docs.md)

### `out`

```

/* Deletes the very node we point out from the tree if it is there. Stores a
 * pointer to the new resulting tree in 'newroot'.
```

[↑ Back to docs](splay_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](splay_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_c_docs.md)

### `pick`

```
  if(x != t) {
    /* there is, pick one from the list */

```

[↑ Back to docs](splay_c_docs.md)

### `point`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `pointer`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `positive`

```
 *  zero          : when i is equal   to   j
 *  positive when : when i is larger  than j
 */
```

[↑ Back to docs](splay_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)


## Q

### `quick`

```
      node->key = KEY_NOTUSED; /* we set the key in the sub node to NOTUSED
                                  to quickly identify this node as a subno...
```

[↑ Back to docs](splay_c_docs.md)

### `quickly`

```
      node->key = KEY_NOTUSED; /* we set the key in the sub node to NOTUSED
                                  to quickly identify this node as a subno...
```

[↑ Back to docs](splay_c_docs.md)


## R

### `Remove`

```
  else {
    /* Remove the root node */
    if(!t->smaller)
```

[↑ Back to docs](splay_c_docs.md)

### `Return`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `Returns`

```
 *
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
```

[↑ Back to docs](splay_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `remove`

```
                                    struct Curl_tree *t,
                                    struct Curl_tree **removed)
{
```

[↑ Back to docs](splay_c_docs.md)

### `removed`

```
                                    struct Curl_tree *t,
                                    struct Curl_tree **removed)
{
```

[↑ Back to docs](splay_c_docs.md)

### `removenode`

```
int Curl_splayremove(struct Curl_tree *t,
                     struct Curl_tree *removenode,
                     struct Curl_tree **newroot)
```

[↑ Back to docs](splay_c_docs.md)

### `resulting`

```

/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
```

[↑ Back to docs](splay_c_docs.md)

### `return`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `returning`

```
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `returns`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)

### `root`

```
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
 */
```

[↑ Back to docs](splay_c_docs.md)

### `rotate`

```
      if(compare(i, t->smaller->key) < 0) {
        y = t->smaller;                           /* rotate smaller */
        t->smaller = y->larger;
```

[↑ Back to docs](splay_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_c_docs.md)

### `Splay`

```
/*
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
```

[↑ Back to docs](splay_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `Stores`

```

/* Deletes the very node we point out from the tree if it is there. Stores a
 * pointer to the new resulting tree in 'newroot'.
```

[↑ Back to docs](splay_c_docs.md)

### `same`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `samen`

```
                                  to quickly identify this node as a subnode */
      node->samen = t;
      node->samep = t->samep;
```

[↑ Back to docs](splay_c_docs.md)

### `samep`

```
      node->samen = t;
      node->samep = t->samep;
      t->samep->samen = node;
```

[↑ Back to docs](splay_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](splay_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `since`

```
  if(!t) {
    *removed = NULL; /* none removed since there was no root */
    return NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `sizes`

```

  /* Check if there is a list with identical sizes, as then we are trying to
     remove the root node of a list of nodes with identical keys. */
```

[↑ Back to docs](splay_c_docs.md)

### `smaller`

```
 *
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
```

[↑ Back to docs](splay_c_docs.md)

### `smallest`

```
/* Finds and deletes the best-fit node from the tree. Return a pointer to the
   resulting tree. best-fit means the smallest node if it is not larger ...
```

[↑ Back to docs](splay_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `something`

```
/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `splay`

```

#include "splay.h"

```

[↑ Back to docs](splay_c_docs.md)

### `splayed`

```

  /* we splayed the tree to the smallest element, there is no smaller */
  x = t->larger;
```

[↑ Back to docs](splay_c_docs.md)

### `starting`

```
/*
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
```

[↑ Back to docs](splay_c_docs.md)

### `static`

```
{
  static const struct curltime KEY_NOTUSED = {
    ~0, -1
```

[↑ Back to docs](splay_c_docs.md)

### `stays`

```

      return t; /* the root node always stays the same */
    }
```

[↑ Back to docs](splay_c_docs.md)

### `store`

```

  *newroot = x; /* store new root pointer */

```

[↑ Back to docs](splay_c_docs.md)

### `struct`

```
 */
struct Curl_tree *Curl_splay(struct curltime i,
                             struct Curl_tree *t)
```

[↑ Back to docs](splay_c_docs.md)

### `sub`

```

      node->key = KEY_NOTUSED; /* we set the key in the sub node to NOTUSED
                                  to quickly identify this node as a subn...
```

[↑ Back to docs](splay_c_docs.md)

### `subnode`

```
      node->key = KEY_NOTUSED; /* we set the key in the sub node to NOTUSED
                                  to quickly identify this node as a subno...
```

[↑ Back to docs](splay_c_docs.md)

### `success`

```
 *
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
```

[↑ Back to docs](splay_c_docs.md)

### `succession`

```
     We cannot just compare the keys here as a double remove in quick
     succession of a node with key != KEY_NOTUSED && same != NULL
     could ret...
```

[↑ Back to docs](splay_c_docs.md)

### `sure`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `There`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `than`

```
 *
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
```

[↑ Back to docs](splay_c_docs.md)

### `that`

```

    /* Ensures that double-remove gets caught. */
    removenode->samen = removenode;
```

[↑ Back to docs](splay_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `then`

```

  /* Check if there is a list with identical sizes, as then we are trying to
     remove the root node of a list of nodes with identical keys. */
```

[↑ Back to docs](splay_c_docs.md)

### `there`

```
  if(!t) {
    *removed = NULL; /* none removed since there was no root */
    return NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)

### `thus`

```
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can unlink it easily. */
    if(removenode->samen == re...
```

[↑ Back to docs](splay_c_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `too`

```
  if(compare(i, t->key) < 0) {
    /* even the smallest is too big */
    *removed = NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `touch`

```
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `tree`

```
/*
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
```

[↑ Back to docs](splay_c_docs.md)

### `trying`

```
  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
     is n...
```

[↑ Back to docs](splay_c_docs.md)

### `tv_zero`

```
{
  static const struct curltime tv_zero = {0, 0};
  struct Curl_tree *x;
```

[↑ Back to docs](splay_c_docs.md)

### `two`

```
/*
 * This macro compares two node keys i and j and returns:
 *
```

[↑ Back to docs](splay_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1309
 */
```

[↑ Back to docs](splay_c_docs.md)

### `unlink`

```
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can unlink it easily. */
    if(removenode->samen == re...
```

[↑ Back to docs](splay_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `using`

```
/*
 * Splay using the key i (which may or may not be in the tree.) The starting
 * root is t.
```

[↑ Back to docs](splay_c_docs.md)


## V

### `value`

```
 *
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
```

[↑ Back to docs](splay_c_docs.md)

### `very`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_c_docs.md)

### `When`

```
 * Returns zero on success and non-zero on errors!
 * When returning error, it does not touch the 'newroot' pointer.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `want`

```

  /* First make sure that we got the same root node as the one we want
     to remove, as otherwise we might be trying to remove a node that
```

[↑ Back to docs](splay_c_docs.md)

### `was`

```
  if(!t) {
    *removed = NULL; /* none removed since there was no root */
    return NULL;
```

[↑ Back to docs](splay_c_docs.md)

### `went`

```
/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
 *
```

[↑ Back to docs](splay_c_docs.md)

### `when`

```
 *
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
```

[↑ Back to docs](splay_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_c_docs.md)

### `will`

```
    ~0, -1
  }; /* will *NEVER* appear */

```

[↑ Back to docs](splay_c_docs.md)

### `with`

```
    if(compare(i, t->key) == 0) {
      /* There already exists a node in the tree with the very same key. Build
         a doubly-linked circular lis...
```

[↑ Back to docs](splay_c_docs.md)

### `within`

```
  if(compare(KEY_NOTUSED, removenode->key) == 0) {
    /* Key set to NOTUSED means it is a subnode within a 'same' linked list
       and thus we can ...
```

[↑ Back to docs](splay_c_docs.md)

### `wrong`

```
/* Insert key i into the tree t. Return a pointer to the resulting tree or
 * NULL if something went wrong.
 *
```

[↑ Back to docs](splay_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_c_docs.md)

### `yet`

```

  /* no identical nodes (yet), we are the only one in the list of nodes */
  node->samen = node;
```

[↑ Back to docs](splay_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_c_docs.md)


## Z

### `zero`

```
 *  negative value: when i is smaller than j
 *  zero          : when i is equal   to   j
 *  positive when : when i is larger  than j
```

[↑ Back to docs](splay_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
