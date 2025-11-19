# Keywords Index: binary_fuse_filter.cppm

**Source:** `src/storage/fast_rough_filter/binary_fuse_filter.cppm`
**Total Keywords:** 170

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Already`

```
            if (build_time_ != UNCOMMIT_TS) {
                UnrecoverableError("Already have data, cannot allocate.");
            }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `ArrayLength`

```
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
                                 s...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `alloc_ret`

```
        }
        bool alloc_ret = binary_fuse8_allocate(size, &filter);
        if (!alloc_ret) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `allocate`

```
            if (build_time_ != UNCOMMIT_TS) {
                UnrecoverableError("Already have data, cannot allocate.");
            }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `atomic_flag`

```

    // in query, use atomic_flag to check if filter is ready
    std::atomic_flag finished_build_filter_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `BinaryFuse`

```
// 2. finished_build_filter_ is false, skip filter check
export class BinaryFuse {
private:
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Build`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `begin_ts`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse8_allocate`

```
        }
        bool alloc_ret = binary_fuse8_allocate(size, &filter);
        if (!alloc_ret) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse8_contain`

```
        if (query_ts > build_time_) [[likely]] {
            return binary_fuse8_contain(item, &filter);
        } else {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse8_free`

```

    ~BinaryFuse() { binary_fuse8_free(&filter); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse8_populate`

```
        }
        bool populate_ret = binary_fuse8_populate(data, size, &filter);
        if (!populate_ret) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse8_t`

```
    // zero-initialize the filter
    binary_fuse8_t filter = {};

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binary_fuse_filter`

```

export module infinity_core:binary_fuse_filter;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `binaryfusefilter`

```

#include "binaryfusefilter.h"

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `bool`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `build`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `build_time`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `build_time_`

```
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `built`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Contain`

```

    inline bool Contain(TxnTimeStamp query_ts, uint64_t &item) const {
        if (!HaveFilter()) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `cannot`

```
            if (build_time_ != UNCOMMIT_TS) {
                UnrecoverableError("Already have data, cannot allocate.");
            }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `char`

```
        u8 finished_build_filter = HaveFilter() ? 1 : 0;
        os.write(reinterpret_cast<const char *>(&finished_build_filter), sizeof(finished_buil...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `check`

```
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ is false, skip filter check
expor...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `class`

```
// 2. finished_build_filter_ is false, skip filter check
export class BinaryFuse {
private:
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `const`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## D

### `data`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `default`

```

import :default_values;
import :infinity_exception;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `default_values`

```

import :default_values;
import :infinity_exception;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `delete`

```

    BinaryFuse(const BinaryFuse &o) = delete;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `else`

```
            return binary_fuse8_contain(item, &filter);
        } else {
            return true;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `ensure`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `export`

```

export module infinity_core:binary_fuse_filter;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## F

### `Failed`

```
        if (!populate_ret) {
            UnrecoverableError("Failed to populate data.");
        }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Fingerprints`

```
        // check old data
        if (filter.Fingerprints) {
            UnrecoverableError("Already have data, cannot allocate.");
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `false`

```
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ is false, skip filter check
expor...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `filter`

```

#include "binaryfusefilter.h"

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `filter_size`

```
        if (HaveFilter()) {
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
      ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `finished_build_filter`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `finished_build_filter_`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `first`

```
        if (!filter.Fingerprints) {
            UnrecoverableError("Need to allocate first.");
        }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## H

### `HaveFilter`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `have`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `header_size`

```
    [[nodiscard]] size_t SaveBytes() const {
        size_t header_size = sizeof(u8); // if finished_build_filter_ is true
        if (HaveFilter()) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `import`

```

import :default_values;
import :infinity_exception;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `include`

```

#include "binaryfusefilter.h"

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:binary_fuse_filter;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:binary_fuse_filter;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `initialize`

```
    std::atomic_flag finished_build_filter_;
    // zero-initialize the filter
    binary_fuse8_t filter = {};
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `inline`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `istringstream`

```

    bool LoadFromIStringStream(std::istringstream &is) {
        u8 finished_build_filter = 0;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `item`

```

    inline bool Contain(TxnTimeStamp query_ts, uint64_t &item) const {
        if (!HaveFilter()) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `LoadFromIStringStream`

```

    bool LoadFromIStringStream(std::istringstream &is) {
        u8 finished_build_filter = 0;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `likely`

```
        }
        if (query_ts > build_time_) [[likely]] {
            return binary_fuse8_contain(item, &filter);
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `lock`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `lock_guard`

```
        {
            std::lock_guard<std::mutex> lock(mutex_check_task_start_);
            if (build_time_ != UNCOMMIT_TS) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## M

### `malloc`

```
        is.read(reinterpret_cast<char *>(&filter.ArrayLength), sizeof(filter.ArrayLength));
        filter.Fingerprints = (uint8_t *)malloc(filter.Arr...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `memory`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `memory_order_acquire`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `memory_order_release`

```
        // set finished_build_filter_ to true
        finished_build_filter_.test_and_set(std::memory_order_release);
    }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `mutable`

```
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
    TxnTimeSta...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `mutex`

```
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
    TxnTimeSta...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `mutex_check_task_start_`

```
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
    TxnTimeSta...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## N

### `Need`

```
        if (!filter.Fingerprints) {
            UnrecoverableError("Need to allocate first.");
        }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] size_t SaveBytes() const {
        size_t header_size = sizeof(u8); // if finished_build_filter_ is true
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## O

### `Out`

```
        if (!alloc_ret) {
            UnrecoverableError("Out of memory.");
        }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `old`

```
        }
        // check old data
        if (filter.Fingerprints) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `once`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `only`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `ostringstream`

```

    void SaveToOStringStream(std::ostringstream &os) const {
        u8 finished_build_filter = HaveFilter() ? 1 : 0;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `populate`

```
        }
        bool populate_ret = binary_fuse8_populate(data, size, &filter);
        if (!populate_ret) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `populate_ret`

```
        }
        bool populate_ret = binary_fuse8_populate(data, size, &filter);
        if (!populate_ret) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `private`

```
export class BinaryFuse {
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `public`

```

public:
    BinaryFuse() = default;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## Q

### `query`

```

// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `query_ts`

```

    inline bool Contain(TxnTimeStamp query_ts, uint64_t &item) const {
        if (!HaveFilter()) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## R

### `read`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `ready`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `reinterpret_cast`

```
        u8 finished_build_filter = HaveFilter() ? 1 : 0;
        os.write(reinterpret_cast<const char *>(&finished_build_filter), sizeof(finished_buil...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `return`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## S

### `SaveBytes`

```

    [[nodiscard]] size_t SaveBytes() const {
        size_t header_size = sizeof(u8); // if finished_build_filter_ is true
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `SaveToOStringStream`

```

    void SaveToOStringStream(std::ostringstream &os) const {
        u8 finished_build_filter = HaveFilter() ? 1 : 0;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Seed`

```
        if (HaveFilter()) {
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
      ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `SegmentCount`

```
        if (HaveFilter()) {
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
      ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `SegmentCountLength`

```
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
                                 s...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `SegmentLength`

```
        if (HaveFilter()) {
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
      ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `SegmentLengthMask`

```
        is.read(reinterpret_cast<char *>(&filter.SegmentLength), sizeof(filter.SegmentLength));
        filter.SegmentLengthMask = filter.SegmentLengt...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `set`

```
        }
        // set finished_build_filter_ to true
        finished_build_filter_.test_and_set(std::memory_order_release);
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `size`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `size_t`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `sizeof`

```
    [[nodiscard]] size_t SaveBytes() const {
        size_t header_size = sizeof(u8); // if finished_build_filter_ is true
        if (HaveFilter()) {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `skip`

```
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ is false, skip filter check
expor...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `states`

```

// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `std`

```
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
    TxnTimeSta...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## T

### `TxnTimeStamp`

```
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `test`

```
private:
    inline bool HaveFilter() const { return finished_build_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `test_and_set`

```
        // set finished_build_filter_ to true
        finished_build_filter_.test_and_set(std::memory_order_release);
    }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `that`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `timestamp`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `true`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `two`

```

// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};

```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `UnrecoverableError`

```
            if (build_time_ != UNCOMMIT_TS) {
                UnrecoverableError("Already have data, cannot allocate.");
            }
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `uint64_t`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `uint8_t`

```
            size_t filter_size = sizeof(filter.Seed) + sizeof(filter.SegmentLength) + sizeof(filter.SegmentCount) +
                                 s...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `valid`

```
// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
// 2. finished_build_filter_ ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `visible`

```

// two visible states for query:
// 1. finished_build_filter_ is true, filter is ready, have valid build_time and filter
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `void`

```

    void Build(TxnTimeStamp begin_ts, uint64_t *data, const size_t size) {
        {
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `will`

```
private:
    // in build, lock and check timestamp to ensure that filter will only be built once
    mutable std::mutex mutex_check_task_start_;
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `write`

```
        u8 finished_build_filter = HaveFilter() ? 1 : 0;
        os.write(reinterpret_cast<const char *>(&finished_build_filter), sizeof(finished_buil...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


## Z

### `zero`

```
    std::atomic_flag finished_build_filter_;
    // zero-initialize the filter
    binary_fuse8_t filter = {};
```

[↑ Back to docs](binary_fuse_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
