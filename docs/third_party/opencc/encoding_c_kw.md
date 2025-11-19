# Keywords Index: encoding.c

**Source:** `third_party/opencc/encoding.c`
**Total Keywords:** 104

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](encoding_c_docs.md)

### `BITMASK`

```
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)

```

[↑ Back to docs](encoding_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `byte`

```
#define INITIAL_BUFF_SIZE 1024
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)
```

[↑ Back to docs](encoding_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `char`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)

### `const`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](encoding_c_docs.md)


## D

### `define`

```

#define INITIAL_BUFF_SIZE 1024
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
```

[↑ Back to docs](encoding_c_docs.md)

### `delta`

```

        size_t delta = 0;

```

[↑ Back to docs](encoding_c_docs.md)

### `dest`

```

void ucs4cpy(ucs4_t *dest, const ucs4_t *src) {
    while (*src)
```

[↑ Back to docs](encoding_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](encoding_c_docs.md)

### `dst`

```

int ucs4cmp(const ucs4_t *src, const ucs4_t *dst) {
    register int ret = 0;
```

[↑ Back to docs](encoding_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `else`

```
            byte[0] = utf8[i] & BITMASK(7);
        } else if (GET_BIT(utf8[i], 5) == 0) {
            /* U-00000080 - U-000007FF */
```

[↑ Back to docs](encoding_c_docs.md)

### `encoding`

```

#include "encoding.h"
#include "opencc.h"
```

[↑ Back to docs](encoding_c_docs.md)

### `err`

```
            if (i + 1 >= length)
                goto err;

```

[↑ Back to docs](encoding_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)


## F

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `free`

```

    size_t freesize = INITIAL_BUFF_SIZE;
    ucs4_t *ucs4 = (ucs4_t *)malloc(sizeof(ucs4_t) * freesize);
```

[↑ Back to docs](encoding_c_docs.md)

### `freesize`

```

    size_t freesize = INITIAL_BUFF_SIZE;
    ucs4_t *ucs4 = (ucs4_t *)malloc(sizeof(ucs4_t) * freesize);
```

[↑ Back to docs](encoding_c_docs.md)


## G

### `GET_BIT`

```
#define INITIAL_BUFF_SIZE 1024
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)
```

[↑ Back to docs](encoding_c_docs.md)

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `goto`

```
            if (i + 1 >= length)
                goto err;

```

[↑ Back to docs](encoding_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)


## H

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)


## I

### `INITIAL_BUFF_SIZE`

```

#define INITIAL_BUFF_SIZE 1024
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
```

[↑ Back to docs](encoding_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `include`

```

#include "encoding.h"
#include "opencc.h"
```

[↑ Back to docs](encoding_c_docs.md)

### `int`

```

int ucs4cmp(const ucs4_t *src, const ucs4_t *dst) {
    register int ret = 0;
```

[↑ Back to docs](encoding_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `len`

```
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)

```

[↑ Back to docs](encoding_c_docs.md)

### `length`

```
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)

```

[↑ Back to docs](encoding_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](encoding_c_docs.md)


## M

### `malloc`

```
    size_t freesize = INITIAL_BUFF_SIZE;
    ucs4_t *ucs4 = (ucs4_t *)malloc(sizeof(ucs4_t) * freesize);
    ucs4_t *pucs4 = ucs4;
```

[↑ Back to docs](encoding_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)


## N

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)


## O

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `opencc`

```
#include "encoding.h"
#include "opencc.h"

```

[↑ Back to docs](encoding_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `pos`

```
#define INITIAL_BUFF_SIZE 1024
#define GET_BIT(byte, pos) (((byte) >> (pos)) & 1)
#define BITMASK(length) ((1 << length) - 1)
```

[↑ Back to docs](encoding_c_docs.md)

### `pstr`

```
size_t ucs4len(const ucs4_t *str) {
    const register ucs4_t *pstr = str;
    while (*pstr)
```

[↑ Back to docs](encoding_c_docs.md)

### `pucs4`

```
    ucs4_t *ucs4 = (ucs4_t *)malloc(sizeof(ucs4_t) * freesize);
    ucs4_t *pucs4 = ucs4;

```

[↑ Back to docs](encoding_c_docs.md)

### `putf8`

```
    char *utf8 = (char *)malloc(sizeof(char) * freesize);
    char *putf8 = utf8;

```

[↑ Back to docs](encoding_c_docs.md)


## R

### `realloc`

```
            freesize = pucs4 - ucs4;
            ucs4 = (ucs4_t *)realloc(ucs4, sizeof(ucs4_t) * (freesize + freesize));
            pucs4 = ucs4 + fr...
```

[↑ Back to docs](encoding_c_docs.md)

### `register`

```
size_t ucs4len(const ucs4_t *str) {
    const register ucs4_t *pstr = str;
    while (*pstr)
```

[↑ Back to docs](encoding_c_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `ret`

```
    ucs4[length - 1] = 0;
    return ucs4;

```

[↑ Back to docs](encoding_c_docs.md)

### `return`

```
    ucs4[length - 1] = 0;
    return ucs4;

```

[↑ Back to docs](encoding_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `size_t`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `sizeof`

```
    size_t freesize = INITIAL_BUFF_SIZE;
    ucs4_t *ucs4 = (ucs4_t *)malloc(sizeof(ucs4_t) * freesize);
    ucs4_t *pucs4 = ucs4;
```

[↑ Back to docs](encoding_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](encoding_c_docs.md)

### `src`

```

int ucs4cmp(const ucs4_t *src, const ucs4_t *dst) {
    register int ret = 0;
```

[↑ Back to docs](encoding_c_docs.md)

### `ssize_t`

```
    for (i = 0; i < length; i++) {
        if ((ssize_t)freesize - 6 <= 0) {
            freesize = putf8 - utf8;
```

[↑ Back to docs](encoding_c_docs.md)

### `str`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](encoding_c_docs.md)


## T

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4_t`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4_to_utf8`

```

char *ucs4_to_utf8(const ucs4_t *ucs4, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4cmp`

```

int ucs4cmp(const ucs4_t *src, const ucs4_t *dst) {
    register int ret = 0;
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4cpy`

```

void ucs4cpy(ucs4_t *dest, const ucs4_t *src) {
    while (*src)
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4len`

```

size_t ucs4len(const ucs4_t *str) {
    const register ucs4_t *pstr = str;
```

[↑ Back to docs](encoding_c_docs.md)

### `ucs4ncpy`

```

void ucs4ncpy(ucs4_t *dest, const ucs4_t *src, size_t len) {
    while (*src && len-- > 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)

### `utf8`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)

### `utf8_to_ucs4`

```

ucs4_t *utf8_to_ucs4(const char *utf8, size_t length) {
    if (length == 0)
```

[↑ Back to docs](encoding_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](encoding_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](encoding_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](encoding_c_docs.md)

### `while`

```
    const register ucs4_t *pstr = str;
    while (*pstr)
        ++pstr;
```

[↑ Back to docs](encoding_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](encoding_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](encoding_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](encoding_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](encoding_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
