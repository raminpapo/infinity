# Keywords Index: utilities.cpp

**Source:** `src/common/analyzer/stemmer/utilities.cpp`
**Total Keywords:** 210

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `Also`

```
   Returns 0 on success, -1 on error.
   Also, frees z->p (and sets it to NULL) on error.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `actually`

```
            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
               the opti...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `adjptr`

```
*/
extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjptr) {
    int adjustment;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `adjustment`

```
extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjptr) {
    int adjustment;
    int len;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `among`

```

extern int find_among(struct SN_env *z, const struct among *v, int v_size) {

```

[↑ Back to docs](utilities_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `apply`

```

/* find_among_b is for backwards processing. Same comments apply */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `approach`

```
               v->s inspected. This looks messy, but is actually
               the optimal approach.  */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `assign_to`

```

extern symbol *assign_to(struct SN_env *z, symbol *p) {
    int len = z->l;
```

[↑ Back to docs](utilities_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `backwards`

```
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p is ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `been`

```
            if (i > 0)
                break; /* v->s has been inspected */
            if (j == i)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `between`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `bra`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `break`

```
                    if (b >= 0xC0 || b < 0x80)
                        break;
                    /* break unless b is 10------ */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `buffer`

```

/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utilities_cpp_docs.md)


## C

### `CAPACITY`

```
    p = (symbol *)(HEAD + (char *)mem);
    CAPACITY(p) = CREATE_SIZE;
    SET_SIZE(p, CREATE_SIZE);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `CREATE_SIZE`

```

#define CREATE_SIZE 1

```

[↑ Back to docs](utilities_cpp_docs.md)

### `Code`

```

/* Code for character groupings: utf8 cases */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `c_bra`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `c_ket`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `case`

```

   -- used to implement hop and next in the utf8 case.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `cases`

```

/* Code for character groupings: utf8 cases */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `char`

```
        return NULL;
    p = (symbol *)(HEAD + (char *)mem);
    CAPACITY(p) = CREATE_SIZE;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `character`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `characters`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `comments`

```

/* find_among_b is for backwards processing. Same comments apply */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `common`

```

    int common_i = 0;
    int common_j = 0;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `common_i`

```

    int common_i = 0;
    int common_j = 0;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `common_j`

```
    int common_i = 0;
    int common_j = 0;

```

[↑ Back to docs](utilities_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `const`

```

extern int skip_utf8(const symbol *p, int c, int lb, int l, int n) {
    int b;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `could`

```

    if (z->bra < 0 || z->bra > z->ket || z->ket > z->l || z->p == NULL || z->l > SIZE(z->p)) /* this line could be removed */
    {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `create_s`

```

extern symbol *create_s(void) {
    symbol *p;
```

[↑ Back to docs](utilities_cpp_docs.md)


## D

### `debug`

```
        fprintf(stderr, "faulty slice operation:\n");
        debug(z, -1, 0);
#endif
```

[↑ Back to docs](utilities_cpp_docs.md)

### `define`

```

#define unless(C) if (!(C))

```

[↑ Back to docs](utilities_cpp_docs.md)

### `diff`

```
        int k = i + ((j - i) >> 1);
        int diff = 0;
        int common = common_i < common_j ? common_i : common_j; /* smaller */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utilities_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `else`

```
        }
    } else {
        for (; n < 0; n++) {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `endif`

```
        debug(z, -1, 0);
#endif
        return -1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `eq_s`

```

extern int eq_s(struct SN_env *z, int s_size, const symbol *s) {
    if (z->l - z->c < s_size || memcmp(z->p + z->c, s, s_size * sizeof(symbol)) != 0...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `eq_s_b`

```

extern int eq_s_b(struct SN_env *z, int s_size, const symbol *s) {
    if (z->c - z->lb < s_size || memcmp(z->p + z->c - s_size, s, s_size * sizeof(s...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `eq_v`

```

extern int eq_v(struct SN_env *z, const symbol *p) { return eq_s(z, SIZE(p), p); }

```

[↑ Back to docs](utilities_cpp_docs.md)

### `eq_v_b`

```

extern int eq_v_b(struct SN_env *z, const symbol *p) { return eq_s_b(z, SIZE(p), p); }

```

[↑ Back to docs](utilities_cpp_docs.md)

### `error`

```
   s_size symbols at s.
   Returns 0 on success, -1 on error.
   Also, frees z->p (and sets it to NULL) on error.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `extern`

```

extern symbol *create_s(void) {
    symbol *p;
```

[↑ Back to docs](utilities_cpp_docs.md)


## F

### `failure`

```
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p is the new
   position, or 0 on failure.

```

[↑ Back to docs](utilities_cpp_docs.md)

### `faulty`

```
#if 0
        fprintf(stderr, "faulty slice operation:\n");
        debug(z, -1, 0);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `find_among`

```

extern int find_among(struct SN_env *z, const struct among *v, int v_size) {

```

[↑ Back to docs](utilities_cpp_docs.md)

### `find_among_b`

```

/* find_among_b is for backwards processing. Same comments apply */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `first_key_inspected`

```

    int first_key_inspected = 0;

```

[↑ Back to docs](utilities_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `forwards`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `fprintf`

```
#if 0
        fprintf(stderr, "faulty slice operation:\n");
        debug(z, -1, 0);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `free`

```
        return;
    free((char *)p - HEAD);
}
```

[↑ Back to docs](utilities_cpp_docs.md)

### `frees`

```
/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
 */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `from`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `function`

```
            z->c = c + w->s_size;
            if (w->function == 0)
                return w->result;
```

[↑ Back to docs](utilities_cpp_docs.md)


## G

### `get`

```

static int get_utf8(const symbol *p, int c, int l, int *slot) {
    int b0, b1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `get_b_utf8`

```

static int get_b_utf8(const symbol *p, int c, int lb, int *slot) {
    int b0, b1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `get_utf8`

```

static int get_utf8(const symbol *p, int c, int l, int *slot) {
    int b0, b1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `groupings`

```

/* Code for character groupings: utf8 cases */

```

[↑ Back to docs](utilities_cpp_docs.md)


## H

### `HEAD`

```
    symbol *p;
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `has`

```
            if (i > 0)
                break; /* v->s has been inspected */
            if (j == i)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `header`

```

#include "header.h"
#include <stdio.h>
```

[↑ Back to docs](utilities_cpp_docs.md)

### `hop`

```

   -- used to implement hop and next in the utf8 case.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `Increase`

```

/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `implement`

```

   -- used to implement hop and next in the utf8 case.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `in_grouping`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `in_grouping_b`

```

extern int in_grouping_b_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `include`

```

#include "header.h"
#include <stdio.h>
```

[↑ Back to docs](utilities_cpp_docs.md)

### `increase_size`

```
 */
static symbol *increase_size(symbol *p, int n) {
    symbol *q;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `insert_s`

```

extern int insert_s(struct SN_env *z, int bra, int ket, int s_size, const symbol *s) {
    int adjustment;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `insert_v`

```

extern int insert_v(struct SN_env *z, int bra, int ket, const symbol *p) {
    int adjustment;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `inspected`

```

    int first_key_inspected = 0;

```

[↑ Back to docs](utilities_cpp_docs.md)

### `insufficient`

```
/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
 */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `int`

```

extern int skip_utf8(const symbol *p, int c, int lb, int l, int n) {
    int b;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `item`

```
            if (j == i)
                break; /* only one item in v */

```

[↑ Back to docs](utilities_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `ket`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `least`

```

/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `len`

```
    int adjustment;
    int len;
    if (z->p == NULL) {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](utilities_cpp_docs.md)

### `line`

```

    if (z->bra < 0 || z->bra > z->ket || z->ket > z->l || z->p == NULL || z->l > SIZE(z->p)) /* this line could be removed */
    {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `looks`

```
            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
               the opti...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `lose_s`

```

extern void lose_s(symbol *p) {
    if (p == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)


## M

### `malloc`

```
    symbol *p;
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `max`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `mem`

```
    symbol *p;
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `memcmp`

```
extern int eq_s(struct SN_env *z, int s_size, const symbol *s) {
    if (z->l - z->c < s_size || memcmp(z->p + z->c, s, s_size * sizeof(symbol)) != 0)...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `memmove`

```
        }
        memmove(z->p + c_ket + adjustment, z->p + c_ket, (len - c_ket) * sizeof(symbol));
        SET_SIZE(z->p, adjustment + len);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `memory`

```
/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
 */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `messy`

```
            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
               the opti...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `min`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `more`

```

            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
```

[↑ Back to docs](utilities_cpp_docs.md)


## N

### `NULL`

```
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
        return NULL;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `need`

```

            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
```

[↑ Back to docs](utilities_cpp_docs.md)

### `new`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `new_p`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `new_size`

```
    symbol *q;
    int new_size = n + 20;
    void *mem = realloc((char *)p - HEAD, HEAD + (new_size + 1) * sizeof(symbol));
```

[↑ Back to docs](utilities_cpp_docs.md)

### `next`

```

   -- used to implement hop and next in the utf8 case.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `non`

```

/* Code for character groupings: non-utf8 cases */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `now`

```

            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
```

[↑ Back to docs](utilities_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `old`

```
/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
 */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `once`

```

            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
```

[↑ Back to docs](utilities_cpp_docs.md)

### `one`

```
            if (j == i)
                break; /* only one item in v */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `only`

```
            if (j == i)
                break; /* only one item in v */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `operation`

```
#if 0
        fprintf(stderr, "faulty slice operation:\n");
        debug(z, -1, 0);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `optimal`

```
               v->s inspected. This looks messy, but is actually
               the optimal approach.  */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `out_grouping`

```

extern int out_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `out_grouping_b`

```

extern int out_grouping_b_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `pointed`

```

/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `position`

```
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p is the new
   position, or 0 on failure.

```

[↑ Back to docs](utilities_cpp_docs.md)

### `processing`

```

/* find_among_b is for backwards processing. Same comments apply */

```

[↑ Back to docs](utilities_cpp_docs.md)


## R

### `Returns`

```
   s_size symbols at s.
   Returns 0 on success, -1 on error.
   Also, frees z->p (and sets it to NULL) on error.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `realloc`

```
    int new_size = n + 20;
    void *mem = realloc((char *)p - HEAD, HEAD + (new_size + 1) * sizeof(symbol));
    if (mem == NULL) {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `removed`

```

    if (z->bra < 0 || z->bra > z->ket || z->ket > z->l || z->p == NULL || z->l > SIZE(z->p)) /* this line could be removed */
    {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `repeat`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `replace`

```

/* to replace symbols between c_bra and c_ket in z->p by the
   s_size symbols at s.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `replace_s`

```
*/
extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjptr) {
    int adjustment;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `result`

```
            if (w->function == 0)
                return w->result;
            {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `return`

```
    if (mem == NULL)
        return NULL;
    p = (symbol *)(HEAD + (char *)mem);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `returns`

```
/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
 */
```

[↑ Back to docs](utilities_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `round`

```

            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
```

[↑ Back to docs](utilities_cpp_docs.md)


## S

### `SET_SIZE`

```
    CAPACITY(p) = CREATE_SIZE;
    SET_SIZE(p, CREATE_SIZE);
    return p;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `SIZE`

```

#define CREATE_SIZE 1

```

[↑ Back to docs](utilities_cpp_docs.md)

### `SN_env`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `Same`

```

/* find_among_b is for backwards processing. Same comments apply */

```

[↑ Back to docs](utilities_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `s_size`

```

extern int eq_s(struct SN_env *z, int s_size, const symbol *s) {
    if (z->l - z->c < s_size || memcmp(z->p + z->c, s, s_size * sizeof(symbol)) != 0...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `sets`

```
   Returns 0 on success, -1 on error.
   Also, frees z->p (and sets it to NULL) on error.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `size`

```
    symbol *p;
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `sizeof`

```
    symbol *p;
    void *mem = malloc(HEAD + (CREATE_SIZE + 1) * sizeof(symbol));
    if (mem == NULL)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `skip_utf8`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `skips`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice`

```

static int slice_check(struct SN_env *z) {

```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice_check`

```

static int slice_check(struct SN_env *z) {

```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice_del`

```

extern int slice_del(struct SN_env *z) { return slice_from_s(z, 0, 0); }

```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice_from_s`

```

extern int slice_from_s(struct SN_env *z, int s_size, const symbol *s) {
    if (slice_check(z))
```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice_from_v`

```

extern int slice_from_v(struct SN_env *z, const symbol *p) { return slice_from_s(z, SIZE(p), p); }

```

[↑ Back to docs](utilities_cpp_docs.md)

### `slice_to`

```

extern symbol *slice_to(struct SN_env *z, symbol *p) {
    if (slice_check(z)) {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `slot`

```

static int get_utf8(const symbol *p, int c, int l, int *slot) {
    int b0, b1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `smaller`

```
        int diff = 0;
        int common = common_i < common_j ? common_i : common_j; /* smaller */
        w = v + k;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `static`

```

static int get_utf8(const symbol *p, int c, int l, int *slot) {
    int b0, b1;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `stderr`

```
#if 0
        fprintf(stderr, "faulty slice operation:\n");
        debug(z, -1, 0);
```

[↑ Back to docs](utilities_cpp_docs.md)

### `stdio`

```
#include "header.h"
#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](utilities_cpp_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](utilities_cpp_docs.md)

### `string`

```
#include <stdlib.h>
#include <string.h>

```

[↑ Back to docs](utilities_cpp_docs.md)

### `struct`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `substring_i`

```
        }
        i = w->substring_i;
        if (i < 0)
```

[↑ Back to docs](utilities_cpp_docs.md)

### `success`

```
   s_size symbols at s.
   Returns 0 on success, -1 on error.
   Also, frees z->p (and sets it to NULL) on error.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `symbol`

```

extern symbol *create_s(void) {
    symbol *p;
```

[↑ Back to docs](utilities_cpp_docs.md)

### `symbols`

```

/* Increase the size of the buffer pointed to by p to at least n symbols.
 * If insufficient memory, returns NULL and frees the old buffer.
```

[↑ Back to docs](utilities_cpp_docs.md)


## T

### `This`

```
            /* - but now we need to go round once more to get
               v->s inspected. This looks messy, but is actually
               the opti...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `unless`

```

#define unless(C) if (!(C))

```

[↑ Back to docs](utilities_cpp_docs.md)

### `unsigned`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat) {
    do {
```

[↑ Back to docs](utilities_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `used`

```

   -- used to implement hop and next in the utf8 case.
*/
```

[↑ Back to docs](utilities_cpp_docs.md)

### `utf8`

```
/*
   new_p = skip_utf8(p, c, lb, l, n); skips n characters forwards from p + c
   if n +ve, or n characters backwards from p + c - 1 if n -ve. new_p ...
```

[↑ Back to docs](utilities_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utilities_cpp_docs.md)

### `v_size`

```

extern int find_among(struct SN_env *z, const struct among *v, int v_size) {

```

[↑ Back to docs](utilities_cpp_docs.md)

### `void`

```

extern symbol *create_s(void) {
    symbol *p;
```

[↑ Back to docs](utilities_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `while`

```
            if (b >= 0xC0) { /* 1100 0000 */
                while (c < l) {
                    b = p[c];
```

[↑ Back to docs](utilities_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utilities_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utilities_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utilities_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utilities_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
