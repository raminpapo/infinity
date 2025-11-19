# Keywords Index: dictionary_group.h

**Source:** `third_party/opencc/dictionary_group.h`
**Total Keywords:** 100

---


## A

### `ANY`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `Apache`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `abstract`

```
#include "utils.h"
#include "dictionary/abstract.h"

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `agreed`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `and`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `apache`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `applicable`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)


## B

### `BASIS`

```
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WA...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `BYVoid`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `byvoid`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## C

### `CONDITIONS`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `Chinese`

```
/*
* Open Chinese Convert
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `Convert`

```
/*
* Open Chinese Convert
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `Copyright`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `char`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `com`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `compliance`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `const`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `copy`

```
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## D

### `DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE`

```
    DICTIONARY_ERROR_NODICT,
    DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE,
    DICTIONARY_ERROR_INVALID_DICT,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `DICTIONARY_ERROR_INVALID_DICT`

```
    DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE,
    DICTIONARY_ERROR_INVALID_DICT,
    DICTIONARY_ERROR_INVALID_INDEX,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `DICTIONARY_ERROR_INVALID_INDEX`

```
    DICTIONARY_ERROR_INVALID_DICT,
    DICTIONARY_ERROR_INVALID_INDEX,
} dictionary_error;
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `DICTIONARY_ERROR_NODICT`

```
    DICTIONARY_ERROR_VOID,
    DICTIONARY_ERROR_NODICT,
    DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `DICTIONARY_ERROR_VOID`

```
{
    DICTIONARY_ERROR_VOID,
    DICTIONARY_ERROR_NODICT,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `define`

```
#ifndef __DICTIONARY_GROUP_H_
#define __DICTIONARY_GROUP_H_

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary`

```
#include "utils.h"
#include "dictionary/abstract.h"

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_errno`

```

dictionary_error dictionary_errno(void);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_error`

```
    DICTIONARY_ERROR_INVALID_INDEX,
} dictionary_error;

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_close`

```

void dictionary_group_close(dictionary_group_t t_dictionary);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_count`

```

size_t dictionary_group_count(dictionary_group_t t_dictionary);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_get_all_match_lengths`

```

size_t dictionary_group_get_all_match_lengths(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t * match_length);
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_get_dictionary`

```

dictionary_t dictionary_group_get_dictionary(dictionary_group_t t_dictionary, size_t index);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_load`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_match_longest`

```

const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_len...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_open`

```

dictionary_group_t dictionary_group_open(void);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_group_t`

```

typedef void * dictionary_group_t;

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_perror`

```

void dictionary_perror(const char * spec);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `dictionary_t`

```
int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_ty...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `distributed`

```
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WA...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## E

### `either`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `endif`

```

#endif /* __DICTIONARY_GROUP_H_ */

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `enum`

```

typedef enum
{
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `except`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `express`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## F

### `file`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `filename`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `for`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## G

### `gmail`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `governing`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## H

### `home_dir`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `http`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## I

### `ifndef`

```

#ifndef __DICTIONARY_GROUP_H_
#define __DICTIONARY_GROUP_H_
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `implied`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `include`

```

#include "utils.h"
#include "dictionary/abstract.h"
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `index`

```

dictionary_t dictionary_group_get_dictionary(dictionary_group_t t_dictionary, size_t index);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `int`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_t...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## K

### `KIND`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `kcp`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## L

### `LICENSE`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `License`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `Licensed`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `language`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `law`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `licenses`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `limitations`

```
* See the License for the specific language governing permissions and
* limitations under the License.
*/
```

[↑ Back to docs](dictionary_group_h_docs.md)


## M

### `match_length`

```
const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_leng...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `maxlen`

```
const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_leng...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `may`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## N

### `not`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## O

### `Open`

```
/*
* Open Chinese Convert
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `obtain`

```
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `opencc_dictionary_type`

```
int dictionary_group_load(dictionary_group_t t_dictionary, const char * filename, const char* home_dir,
                          opencc_dictionary_ty...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `org`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## P

### `permissions`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## R

### `required`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)


## S

### `See`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `size_t`

```
const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_leng...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `software`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `spec`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `specific`

```
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* lim...
```

[↑ Back to docs](dictionary_group_h_docs.md)


## T

### `t_dictionary`

```

void dictionary_group_close(dictionary_group_t t_dictionary);

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `the`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `this`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `type`

```

typedef void * dictionary_group_t;

```

[↑ Back to docs](dictionary_group_h_docs.md)

### `typedef`

```

typedef void * dictionary_group_t;

```

[↑ Back to docs](dictionary_group_h_docs.md)


## U

### `Unless`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `ucs4_t`

```

const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_len...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `under`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `use`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `utils`

```

#include "utils.h"
#include "dictionary/abstract.h"
```

[↑ Back to docs](dictionary_group_h_docs.md)


## V

### `Version`

```
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `void`

```
*
* Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## W

### `WARRANTIES`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `WITHOUT`

```
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See t...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `with`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `word`

```

const ucs4_t * const * dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t * word,
        size_t maxlen, size_t * match_len...
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `writing`

```
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `www`

```
*
*      http://www.apache.org/licenses/LICENSE-2.0
*
```

[↑ Back to docs](dictionary_group_h_docs.md)


## Y

### `You`

```
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
```

[↑ Back to docs](dictionary_group_h_docs.md)

### `you`

```
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain ...
```

[↑ Back to docs](dictionary_group_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
