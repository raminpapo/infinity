# Keywords Index: dictionary_set.c

**Source:** `third_party/opencc/dictionary_set.c`
**Total Keywords:** 86

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `count`

```
struct _dictionary_set {
    size_t count;
    dictionary_group_t groups[DICTIONARY_GROUP_MAX_COUNT];
```

[↑ Back to docs](dictionary_set_c_docs.md)


## D

### `DICTIONARY_GROUP_MAX_COUNT`

```

#define DICTIONARY_GROUP_MAX_COUNT 128

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `define`

```

#define DICTIONARY_GROUP_MAX_COUNT 128

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_group_close`

```
    for (i = 0; i < dictionary_set->count; i++)
        dictionary_group_close(dictionary_set->groups[i]);

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_group_open`

```

    dictionary_group_t group = dictionary_group_open();
    dictionary_set->groups[dictionary_set->count++] = group;
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_group_t`

```
    size_t count;
    dictionary_group_t groups[DICTIONARY_GROUP_MAX_COUNT];
};
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set`

```

#include "dictionary_set.h"

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_close`

```

void dictionary_set_close(dictionary_set_t t_dictionary) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_count_group`

```

size_t dictionary_set_count_group(dictionary_set_t t_dictionary) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_desc`

```
};
typedef struct _dictionary_set dictionary_set_desc;

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_get_group`

```

dictionary_group_t dictionary_set_get_group(dictionary_set_t t_dictionary, size_t index) {
    dictionary_set_desc *dictionary_set = (dictionary_set_...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_new_group`

```

dictionary_group_t dictionary_set_new_group(dictionary_set_t t_dictionary) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)t_dicti...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_open`

```

dictionary_set_t dictionary_set_open(void) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)malloc(sizeof(dictionary_set_desc));
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `dictionary_set_t`

```

dictionary_set_t dictionary_set_open(void) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)malloc(sizeof(dictionary_set_desc));
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## F

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `free`

```

    free(dictionary_set);
}
```

[↑ Back to docs](dictionary_set_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `group`

```
    size_t count;
    dictionary_group_t groups[DICTIONARY_GROUP_MAX_COUNT];
};
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `groups`

```
    size_t count;
    dictionary_group_t groups[DICTIONARY_GROUP_MAX_COUNT];
};
```

[↑ Back to docs](dictionary_set_c_docs.md)


## H

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## I

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `include`

```

#include "dictionary_set.h"

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `index`

```

dictionary_group_t dictionary_set_get_group(dictionary_set_t t_dictionary, size_t index) {
    dictionary_set_desc *dictionary_set = (dictionary_set_...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](dictionary_set_c_docs.md)


## M

### `malloc`

```
dictionary_set_t dictionary_set_open(void) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)malloc(sizeof(dictionary_set_desc));

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## N

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## O

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## R

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `return`

```

    return dictionary_set;
}
```

[↑ Back to docs](dictionary_set_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `size_t`

```
struct _dictionary_set {
    size_t count;
    dictionary_group_t groups[DICTIONARY_GROUP_MAX_COUNT];
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `sizeof`

```
dictionary_set_t dictionary_set_open(void) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)malloc(sizeof(dictionary_set_desc));

```

[↑ Back to docs](dictionary_set_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `struct`

```

struct _dictionary_set {
    size_t count;
```

[↑ Back to docs](dictionary_set_c_docs.md)


## T

### `t_dictionary`

```

void dictionary_set_close(dictionary_set_t t_dictionary) {
    dictionary_set_desc *dictionary_set = (dictionary_set_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `typedef`

```
};
typedef struct _dictionary_set dictionary_set_desc;

```

[↑ Back to docs](dictionary_set_c_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_set_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_set_c_docs.md)


## _

### `_dictionary_set`

```

struct _dictionary_set {
    size_t count;
```

[↑ Back to docs](dictionary_set_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
