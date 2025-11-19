# Keywords Index: splay.h

**Source:** `third_party/curl/lib/splay.h`
**Total Keywords:** 104

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_h_docs.md)

### `about`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_splay`

```

struct Curl_tree *Curl_splay(struct curltime i,
                             struct Curl_tree *t);
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_splaycomparekeys`

```

#define Curl_splaycomparekeys(i,j) ( ((i.tv_sec)  < (j.tv_sec)) ? -1 : \
                                   ( ((i.tv_sec)  > (j.tv_sec)) ?  1 : \
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_splaygetbest`

```

struct Curl_tree *Curl_splaygetbest(struct curltime key,
                                    struct Curl_tree *t,
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_splayinsert`

```

struct Curl_tree *Curl_splayinsert(struct curltime key,
                                   struct Curl_tree *t,
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_splayremove`

```

int Curl_splayremove(struct Curl_tree *t,
                     struct Curl_tree *removenode,
```

[↑ Back to docs](splay_h_docs.md)

### `Curl_tree`

```

struct Curl_tree {
  struct Curl_tree *smaller; /* smaller node */
```

[↑ Back to docs](splay_h_docs.md)

### `care`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `code`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"
#include "timeval.h"
```

[↑ Back to docs](splay_h_docs.md)

### `curltime`

```
  struct Curl_tree *samep;   /* points to the prev node with identical key */
  struct curltime key;        /* this node's "sort" key */
  void *paylo...
```

[↑ Back to docs](splay_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `data`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SPLAY_H
#define HEADER_CURL_SPLAY_H
/***************************************************************************
```

[↑ Back to docs](splay_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `does`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_SPLAY_H */

```

[↑ Back to docs](splay_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](splay_h_docs.md)


## H

### `HEADER_CURL_SPLAY_H`

```
#ifndef HEADER_CURL_SPLAY_H
#define HEADER_CURL_SPLAY_H
```

[↑ Back to docs](splay_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](splay_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_h_docs.md)

### `identical`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SPLAY_H
#define HEADER_CURL_SPLAY_H
```

[↑ Back to docs](splay_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"
#include "timeval.h"
```

[↑ Back to docs](splay_h_docs.md)

### `int`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `key`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_h_docs.md)

### `larger`

```
  struct Curl_tree *smaller; /* smaller node */
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node...
```

[↑ Back to docs](splay_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)


## N

### `newnode`

```
                                   struct Curl_tree *t,
                                   struct Curl_tree *newnode);

```

[↑ Back to docs](splay_h_docs.md)

### `newroot`

```
                     struct Curl_tree *removenode,
                     struct Curl_tree **newroot);

```

[↑ Back to docs](splay_h_docs.md)

### `next`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)

### `node`

```
struct Curl_tree {
  struct Curl_tree *smaller; /* smaller node */
  struct Curl_tree *larger;  /* larger node */
```

[↑ Back to docs](splay_h_docs.md)

### `not`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](splay_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `payload`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_h_docs.md)

### `points`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)

### `prev`

```
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep;   /* points to the prev node with identical k...
```

[↑ Back to docs](splay_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `removed`

```
                                    struct Curl_tree *t,
                                    struct Curl_tree **removed);

```

[↑ Back to docs](splay_h_docs.md)

### `removenode`

```
int Curl_splayremove(struct Curl_tree *t,
                     struct Curl_tree *removenode,
                     struct Curl_tree **newroot);
```

[↑ Back to docs](splay_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](splay_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `samen`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)

### `samep`

```
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep;   /* points to the prev node with identical k...
```

[↑ Back to docs](splay_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `smaller`

```
struct Curl_tree {
  struct Curl_tree *smaller; /* smaller node */
  struct Curl_tree *larger;  /* larger node */
```

[↑ Back to docs](splay_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `sort`

```
  struct Curl_tree *samep;   /* points to the prev node with identical key */
  struct curltime key;        /* this node's "sort" key */
  void *paylo...
```

[↑ Back to docs](splay_h_docs.md)

### `splay`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)

### `struct`

```

struct Curl_tree {
  struct Curl_tree *smaller; /* smaller node */
```

[↑ Back to docs](splay_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)

### `timeval`

```
#include "curl_setup.h"
#include "timeval.h"

```

[↑ Back to docs](splay_h_docs.md)

### `tv_sec`

```

#define Curl_splaycomparekeys(i,j) ( ((i.tv_sec)  < (j.tv_sec)) ? -1 : \
                                   ( ((i.tv_sec)  > (j.tv_sec)) ?  1 : \
```

[↑ Back to docs](splay_h_docs.md)

### `tv_usec`

```
                                   ( ((i.tv_sec)  > (j.tv_sec)) ?  1 : \
                                   ( ((i.tv_usec) < (j.tv_usec)) ? -1 : \
   ...
```

[↑ Back to docs](splay_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](splay_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)


## V

### `void`

```
  struct curltime key;        /* this node's "sort" key */
  void *payload;             /* data the splay code does not care about */
};
```

[↑ Back to docs](splay_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](splay_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](splay_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](splay_h_docs.md)

### `with`

```
  struct Curl_tree *larger;  /* larger node */
  struct Curl_tree *samen;   /* points to the next node with identical key */
  struct Curl_tree *samep...
```

[↑ Back to docs](splay_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](splay_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](splay_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
