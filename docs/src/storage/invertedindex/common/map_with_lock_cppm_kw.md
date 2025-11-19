# Keywords Index: map_with_lock.cppm

**Source:** `src/storage/invertedindex/common/map_with_lock.cppm`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `access`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `add`

```

    // Get or add a value to the map.
    // Returns true if found.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `added`

```
        if (result.second) {
            // added
            value = new_value;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `auto`

```
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it = map_.find(key);
        if (it == map_.end()) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `begin`

```
    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `bool`

```

    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Caller`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Clear`

```

    void Clear() {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `class`

```
export template <typename KeyType, typename ValueType>
class MapWithLock {
private:
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `clear`

```
        std::unique_lock<std::shared_mutex> lock(mutex_);
        map_.clear();
    }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `concurrent`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `const`

```

    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## D

### `default`

```
public:
    MapWithLock() = default;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `else`

```
            return false;
        } else {
            // found
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `emplace`

```
        std::unique_lock<std::shared_mutex> lock(mutex_);
        auto result = map_.emplace(key, new_value);
        if (result.second) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `end`

```
        auto it = map_.find(key);
        if (it == map_.end()) {
            return false;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `ensure`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `export`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## F

### `false`

```
        if (it == map_.end()) {
            return false;
        }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `find`

```
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it = map_.find(key);
        if (it == map_.end()) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `first`

```
            // found
            value = result.first->second;
            return true;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `found`

```
    // Get or add a value to the map.
    // Returns true if found.
    // Returns false if not found, and add the key-value pair into the map.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## G

### `Get`

```

    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `GetOrAdd`

```
    // Returns false if not found, and add the key-value pair into the map.
    bool GetOrAdd(const KeyType &key, ValueType &value, const ValueType &n...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `import`

```

import std;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `infinity`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `into`

```
    // Returns true if found.
    // Returns false if not found, and add the key-value pair into the map.
    bool GetOrAdd(const KeyType &key, ValueT...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `it1`

```
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it1 = map_.lower_bound(key_min);
        auto it2 = map_.upper_bound(key_max);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `it2`

```
        auto it1 = map_.lower_bound(key_min);
        auto it2 = map_.upper_bound(key_max);
        while (it1 != it2) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `items`

```

    void Range(const KeyType &key_min, const KeyType &key_max, std::vector<std::pair<KeyType, ValueType>> &items) {
        items.clear();
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `iterator`

```
    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }

```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `KeyType`

```

export template <typename KeyType, typename ValueType>
class MapWithLock {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `key`

```

    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `key_max`

```

    void Range(const KeyType &key_min, const KeyType &key_max, std::vector<std::pair<KeyType, ValueType>> &items) {
        items.clear();
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `key_min`

```

    void Range(const KeyType &key_min, const KeyType &key_max, std::vector<std::pair<KeyType, ValueType>> &items) {
        items.clear();
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `lock`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `lower_bound`

```
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it1 = map_.lower_bound(key_min);
        auto it2 = map_.upper_bound(key_max);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## M

### `MakePair`

```
        while (it1 != it2) {
            items.push_back(MakePair(it1->first, it1->second));
            ++it1;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `MapWithLock`

```
export template <typename KeyType, typename ValueType>
class MapWithLock {
private:
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `map`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `map_`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `map_with_lock`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `module`

```

export module infinity_core:map_with_lock;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `mutex_`

```
private:
    std::shared_mutex mutex_;
    std::map<KeyType, ValueType> map_;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `new_value`

```
    // Returns false if not found, and add the key-value pair into the map.
    bool GetOrAdd(const KeyType &key, ValueType &value, const ValueType &n...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## P

### `pair`

```
    // Returns true if found.
    // Returns false if not found, and add the key-value pair into the map.
    bool GetOrAdd(const KeyType &key, ValueT...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `private`

```
class MapWithLock {
private:
    std::shared_mutex mutex_;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `public`

```

public:
    MapWithLock() = default;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `push_back`

```
        while (it1 != it2) {
            items.push_back(MakePair(it1->first, it1->second));
            ++it1;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## R

### `Range`

```

    void Range(const KeyType &key_min, const KeyType &key_max, std::vector<std::pair<KeyType, ValueType>> &items) {
        items.clear();
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Returns`

```
    // Get or add a value to the map.
    // Returns true if found.
    // Returns false if not found, and add the key-value pair into the map.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `result`

```
        std::unique_lock<std::shared_mutex> lock(mutex_);
        auto result = map_.emplace(key, new_value);
        if (result.second) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `return`

```
        if (it == map_.end()) {
            return false;
        }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `second`

```
        }
        value = it->second;
        return true;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `shall`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `shared_lock`

```
    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it = map_.find(key);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `shared_mutex`

```
private:
    std::shared_mutex mutex_;
    std::map<KeyType, ValueType> map_;
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## T

### `template`

```

export template <typename KeyType, typename ValueType>
class MapWithLock {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `there`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `true`

```
        value = it->second;
        return true;
    }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `typename`

```

export template <typename KeyType, typename ValueType>
class MapWithLock {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `UnsafeBegin`

```
    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }

```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `UnsafeEnd`

```
    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeEnd() { return map_.end(); }
};
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `unique_lock`

```
    bool GetOrAdd(const KeyType &key, ValueType &value, const ValueType &new_value) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
      ...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `upper_bound`

```
        auto it1 = map_.lower_bound(key_min);
        auto it2 = map_.upper_bound(key_max);
        while (it1 != it2) {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## V

### `ValueType`

```

export template <typename KeyType, typename ValueType>
class MapWithLock {
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `value`

```

    bool Get(const KeyType &key, ValueType &value) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `vector`

```

    void Range(const KeyType &key_min, const KeyType &key_max, std::vector<std::pair<KeyType, ValueType>> &items) {
        items.clear();
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `void`

```

    void Clear() {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## W

### `WARN`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `while`

```
        auto it2 = map_.upper_bound(key_max);
        while (it1 != it2) {
            items.push_back(MakePair(it1->first, it1->second));
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `write`

```

    // WARN: Caller shall ensure there's no concurrent write access
    std::map<KeyType, ValueType>::iterator UnsafeBegin() { return map_.begin(); }
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](map_with_lock_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](map_with_lock_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
