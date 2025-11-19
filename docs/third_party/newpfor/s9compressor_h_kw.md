# Keywords Index: s9compressor.h

**Source:** `third_party/newpfor/s9compressor.h`
**Total Keywords:** 106

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `Alibaba`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `apache`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `assert`

```
            }
            assert(k < 8);
        }
```

[↑ Back to docs](s9compressor_h_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `BIT_LENGTH`

```
{
    const static uint32_t BIT_LENGTH[] = {1, 2, 3, 4, 5, 7, 9, 14, 28};
    const static uint32_t CODE_NUM[] = {28, 14, 9, 7, 5, 4, 3, 2, 1};
```

[↑ Back to docs](s9compressor_h_docs.md)

### `bit`

```

    static size_t CalculateBytes(uint32_t* bits, uint32_t len);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `bits`

```

    static size_t CalculateBytes(uint32_t* bits, uint32_t len);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `bitwidth`

```
            break;
        case 1: // code num : 14, bitwidth : 2
        {
```

[↑ Back to docs](s9compressor_h_docs.md)

### `break`

```
                curPos = curPos + i;
                break;
            }
```

[↑ Back to docs](s9compressor_h_docs.md)


## C

### `CODE_NUM`

```
    const static uint32_t BIT_LENGTH[] = {1, 2, 3, 4, 5, 7, 9, 14, 28};
    const static uint32_t CODE_NUM[] = {28, 14, 9, 7, 5, 4, 3, 2, 1};
    uint...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `CalculateBytes`

```

    static size_t CalculateBytes(uint32_t* bits, uint32_t len);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `Copyright`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `c_str`

```
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                throw std::runtime_error(errMsg.str().c_str())...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `case`

```
        switch (header) {
        case 0:
            *destCursor++ = ((val << 4) >> 31);
```

[↑ Back to docs](s9compressor_h_docs.md)

### `class`

```

class S9Compressor
{
```

[↑ Back to docs](s9compressor_h_docs.md)

### `code`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `const`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `continue`

```
            if (len <= curPos + curSize - 1)
                continue;
            uint32_t b = BIT_LENGTH[k];
```

[↑ Back to docs](s9compressor_h_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](s9compressor_h_docs.md)


## D

### `Decode`

```
    template <typename T>
    static size_t Decode(T* dest, const uint32_t* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `default`

```
        }
        default:
            assert(0);
```

[↑ Back to docs](s9compressor_h_docs.md)

### `dest`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](s9compressor_h_docs.md)


## E

### `Encode`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `Encoding`

```
                std::stringstream errMsg;
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                thro...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `exceeds`

```
                std::stringstream errMsg;
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                thro...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)


## F

### `failed`

```
                std::stringstream errMsg;
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                thro...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `functions`

```
/////////////////////////////////////////////////////////////////
// inline functions

```

[↑ Back to docs](s9compressor_h_docs.md)


## G

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)


## H

### `header`

```
        uint32_t val = src[i];
        uint32_t header = (val >> 28);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `http`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)


## I

### `Inc`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `include`

```
#pragma once
#include <memory>
#include <string>
```

[↑ Back to docs](s9compressor_h_docs.md)

### `indexlib`

```

namespace indexlib {

```

[↑ Back to docs](s9compressor_h_docs.md)

### `inline`

```
/////////////////////////////////////////////////////////////////
// inline functions

```

[↑ Back to docs](s9compressor_h_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)


## L

### `LICENSE`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `len`

```

    static size_t CalculateBytes(uint32_t* bits, uint32_t len);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `licenses`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](s9compressor_h_docs.md)


## M

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `memory`

```
#pragma once
#include <memory>
#include <string>
```

[↑ Back to docs](s9compressor_h_docs.md)


## N

### `namespace`

```

namespace indexlib {

```

[↑ Back to docs](s9compressor_h_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `num`

```
            break;
        case 1: // code num : 14, bitwidth : 2
        {
```

[↑ Back to docs](s9compressor_h_docs.md)


## O

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `once`

```
 */
#pragma once
#include <memory>
```

[↑ Back to docs](s9compressor_h_docs.md)

### `org`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `pragma`

```
 */
#pragma once
#include <memory>
```

[↑ Back to docs](s9compressor_h_docs.md)

### `present`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `public`

```
{
public:
    S9Compressor(){}
```

[↑ Back to docs](s9compressor_h_docs.md)


## R

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `res`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `return`

```

    return resNum * 4;
}
```

[↑ Back to docs](s9compressor_h_docs.md)

### `runtime_error`

```
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                throw std::runtime_error(errMsg.str().c_str())...
```

[↑ Back to docs](s9compressor_h_docs.md)


## S

### `S9Compressor`

```

class S9Compressor
{
```

[↑ Back to docs](s9compressor_h_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `size_t`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `src`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `static`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `std`

```
#include <string>
#include <stdexcept>

```

[↑ Back to docs](s9compressor_h_docs.md)

### `stdexcept`

```
#include <string>
#include <stdexcept>

```

[↑ Back to docs](s9compressor_h_docs.md)

### `str`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `string`

```
#include <memory>
#include <string>
#include <stdexcept>
```

[↑ Back to docs](s9compressor_h_docs.md)

### `stringstream`

```
            if (k >= 8) {
                std::stringstream errMsg;
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 ...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `switch`

```

        switch (header) {
        case 0:
```

[↑ Back to docs](s9compressor_h_docs.md)


## T

### `T`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `template`

```
public:
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);
```

[↑ Back to docs](s9compressor_h_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `throw`

```
                errMsg << "Encoding failed "<<(uint32_t)src[curPos]<<" exceeds 28 bit";
                throw std::runtime_error(errMsg.str().c_str())...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `typename`

```
public:
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);
```

[↑ Back to docs](s9compressor_h_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `uint32_t`

```
    template <typename T>
    static size_t Encode(uint32_t* dest, size_t destLen, const T* src, size_t srcLen);

```

[↑ Back to docs](s9compressor_h_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](s9compressor_h_docs.md)

### `val`

```
    for (size_t i = 0; i < srcLen; ++i) {
        uint32_t val = src[i];
        uint32_t header = (val >> 28);
```

[↑ Back to docs](s9compressor_h_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `while`

```
    uint32_t curPos = 0;
    while (curPos < len) {
        for (uint32_t k = 0; k < 9; k++) {
```

[↑ Back to docs](s9compressor_h_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](s9compressor_h_docs.md)

### `www`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](s9compressor_h_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](s9compressor_h_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](s9compressor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
