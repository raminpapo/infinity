# Keywords Index: test_build_diskann_ut_nimpl.cpp

**Source:** `src/unit_test/storage/knnindex/knn_diskann/test_build_diskann_ut_nimpl.cpp`
**Total Keywords:** 175

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Append`

```
            }
            data_file_handle->Append(data.get(), sizeof(f32) * dim * num_points);
            {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `auto`

```
        }
        auto data = std::make_unique<f32[]>(dim * num_points);
        std::mt19937 rng;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `BFS`

```
            pq_flash_index->Load(index_prefix);
            // 2. cache node by BFS order
            std::vector<size_t> cache_node_list;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `BaseTest`

```

class DiskAnnTest : public BaseTest {
public:
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Build`

```

        // Build index
        {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `BuildIndex`

```

                disk_data->BuildIndex(dim,
                                      num_points,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `beam_width`

```
            std::vector<u32> hit_labels;
            u64 beam_width = 2;
            std::unique_ptr<u64[]> indices = std::make_unique<u64[]>(1);
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `bin`

```
        {
            std::string data_file_path = save_dir_ + "/data.bin";
            std::string mem_index_path = save_dir_ + "/mem_index.bin";
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `CacheBfsLevels`

```
            std::vector<size_t> cache_node_list;
            pq_flash_index->CacheBfsLevels(num_nodes_to_cache, cache_node_list);
            // 3. lo...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `CachedBeamSearch`

```
            for (u32 i = 0; i < num_queries; i++) {
                pq_flash_index->CachedBeamSearch(data.get() + i * dim, 1, 100, indices.get(), dist...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `cache`

```
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
            auto pq_flash_index = PqFlas...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `cache_node_list`

```
            // 2. cache node by BFS order
            std::vector<size_t> cache_node_list;
            pq_flash_index->CacheBfsLevels(num_nodes_to_cac...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `cached`

```
            pq_flash_index->CacheBfsLevels(num_nodes_to_cache, cache_node_list);
            // 3. load cached nodes from cache_node_list
            ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `class`

```

class DiskAnnTest : public BaseTest {
public:
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `const`

```
public:
    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `coompute`

```
            pq_flash_index->LoadCacheList(cache_node_list);
            // 4. search and coompute recall
            u64 hits = 0;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## D

### `DiskAnnIndexData`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `DiskAnnIndexDataType`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `DiskAnnMetricType`

```
        {
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `DiskAnnTest`

```

class DiskAnnTest : public BaseTest {
public:
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `data`

```
import :local_file_handle;
import :diskann_index_data;
import :pq_flash_index;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `data_file_handle`

```
            std::string sample_data_path = save_dir_;
            auto [data_file_handle, status] = VirtualStore::Open(data_file_path, FileAccessMode:...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `data_file_path`

```
        {
            std::string data_file_path = save_dir_ + "/data.bin";
            std::string mem_index_path = save_dir_ + "/mem_index.bin";
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `dim`

```
    void TestCreateIndex() {
        u32 dim = 100;
        u32 num_points = 10000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `disk_data`

```
            {
                auto disk_data = DiskAnnIndexDataType::Make(dim, num_points, R, L, num_pq_chunks, num_parts, num_centers);

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `diskann`

```
#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `diskann_dist_func`

```
import :pq_flash_index;
import :diskann_dist_func;
import :knn_diskann;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `diskann_index_data`

```
import :local_file_handle;
import :diskann_index_data;
import :pq_flash_index;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `distances`

```
            std::unique_ptr<u64[]> indices = std::make_unique<u64[]>(1);
            std::unique_ptr<f32[]> distances = std::make_unique<f32[]>(1);
  ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `distrib_real`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        for (u32 i = 0; i < dim * num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_GT`

```
            float recall = (float)hits / num_queries;
            EXPECT_GT(recall, 0.95);
        }
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## F

### `FileAccessMode`

```
            std::string sample_data_path = save_dir_;
            auto [data_file_handle, status] = VirtualStore::Open(data_file_path, FileAccessMode:...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `f32`

```
        }
        auto data = std::make_unique<f32[]>(dim * num_points);
        std::mt19937 rng;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `float`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        for (u32 i = 0; i < dim * num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `from`

```
            pq_flash_index->CacheBfsLevels(num_nodes_to_cache, cache_node_list);
            // 3. load cached nodes from cache_node_list
            ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## G

### `GetFullTmpDir`

```
public:
    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `get`

```
            }
            data_file_handle->Append(data.get(), sizeof(f32) * dim * num_points);
            {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## H

### `hit_labels`

```
            u32 num_queries = 10000;
            std::vector<u32> hit_labels;
            u64 beam_width = 2;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `hits`

```
            // 4. search and coompute recall
            u64 hits = 0;
            u32 num_queries = 10000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `implemented`

```

// TODO: diskann is not implemented
#if 0
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `index`

```
import :virtual_store;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `index_base`

```
import :virtual_store;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `index_file_path`

```
            std::string mem_index_path = save_dir_ + "/mem_index.bin";
            std::string index_file_path = save_dir_ + "/index.bin";
           ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `index_prefix`

```

            std::string index_prefix = save_dir_;
            // 1. load index
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `indices`

```
            u64 beam_width = 2;
            std::unique_ptr<u64[]> indices = std::make_unique<u64[]>(1);
            std::unique_ptr<f32[]> distances ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `infinity`

```
#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `infinity_core`

```
#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `knn_diskann`

```
import :diskann_dist_func;
import :knn_diskann;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Load`

```
            // 1. load index
            pq_flash_index->Load(index_prefix);
            // 2. cache node by BFS order
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `LoadCacheList`

```
            // 3. load cached nodes from cache_node_list
            pq_flash_index->LoadCacheList(cache_node_list);
            // 4. search and coom...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `labels`

```

        Vector<size_t> labels(num_points);
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `load`

```
            std::string index_prefix = save_dir_;
            // 1. load index
            pq_flash_index->Load(index_prefix);
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `local_file_handle`

```
import :index_base;
import :local_file_handle;
import :diskann_index_data;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## M

### `Make`

```
            {
                auto disk_data = DiskAnnIndexDataType::Make(dim, num_points, R, L, num_pq_chunks, num_parts, num_centers);

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `MetricType`

```
        {
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `make_unique`

```
        }
        auto data = std::make_unique<f32[]>(dim * num_points);
        std::mt19937 rng;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `mem_index`

```
            std::string data_file_path = save_dir_ + "/data.bin";
            std::string mem_index_path = save_dir_ + "/mem_index.bin";
            s...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `mem_index_path`

```
            std::string data_file_path = save_dir_ + "/data.bin";
            std::string mem_index_path = save_dir_ + "/mem_index.bin";
            s...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `metric_type`

```
        {
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `mt19937`

```
        auto data = std::make_unique<f32[]>(dim * num_points);
        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `node`

```
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
            auto pq_flash_index = PqFlas...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `nodes`

```
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
            auto pq_flash_index = PqFlas...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_centers`

```
        u32 num_parts = 1;
        u32 num_centers = 256;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_nodes_to_cache`

```
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
            auto pq_flash_index = PqFlas...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_parts`

```
        u32 num_pq_chunks = 4;
        u32 num_parts = 1;
        u32 num_centers = 256;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_points`

```
        u32 dim = 100;
        u32 num_points = 10000;
        u32 R = 32;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_pq_chunks`

```
        u32 L = 100;
        u32 num_pq_chunks = 4;
        u32 num_parts = 1;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `num_queries`

```
            u64 hits = 0;
            u32 num_queries = 10000;
            std::vector<u32> hit_labels;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## O

### `Open`

```
            std::string sample_data_path = save_dir_;
            auto [data_file_handle, status] = VirtualStore::Open(data_file_path, FileAccessMode:...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `order`

```
            pq_flash_index->Load(index_prefix);
            // 2. cache node by BFS order
            std::vector<size_t> cache_node_list;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## P

### `Path`

```
                                      labels,
                                      Path(data_file_path),
                                      Path(m...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `PqFlashIndex`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `PqFlashIndexType`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `pq_flash_index`

```
import :diskann_index_data;
import :pq_flash_index;
import :diskann_dist_func;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `pq_pivot`

```
            std::string pqCompressed_data_path = save_dir_ + "/pqCompressed_data.bin";
            std::string pq_pivot_data_path = save_dir_ + "/pq_p...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `pq_pivot_data_path`

```
            std::string pqCompressed_data_path = save_dir_ + "/pqCompressed_data.bin";
            std::string pq_pivot_data_path = save_dir_ + "/pq_p...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `public`

```

class DiskAnnTest : public BaseTest {
public:
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `push_back`

```
                    hits++;
                    hit_labels.push_back(i);
                }
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## R

### `recall`

```
            pq_flash_index->LoadCacheList(cache_node_list);
            // 4. search and coompute recall
            u64 hits = 0;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `rng`

```
        auto data = std::make_unique<f32[]>(dim * num_points);
        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `sample_data_path`

```
            std::string pq_pivot_data_path = save_dir_ + "/pq_pivot.bin";
            std::string sample_data_path = save_dir_;
            auto [data...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `save_dir_`

```
public:
    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `search`

```

        // Test search index
        {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `seed`

```
        std::mt19937 rng;
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `size_t`

```

        Vector<size_t> labels(num_points);
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `sizeof`

```
            }
            data_file_handle->Append(data.get(), sizeof(f32) * dim * num_points);
            {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `status`

```
            std::string sample_data_path = save_dir_;
            auto [data_file_handle, status] = VirtualStore::Open(data_file_path, FileAccessMode:...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `std`

```
public:
    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `string`

```
public:
    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DiskAnnTest, test1) {
    using DiskAnnIndexData = DiskAnnIndexData<f32, size_t, MetricType::kMetricL2>;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `TODO`

```

// TODO: diskann is not implemented
#if 0
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Test`

```

class DiskAnnTest : public BaseTest {
public:
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `TestCreateIndex`

```
    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
        u32 dim = 100;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `template`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `test1`

```

TEST_F(DiskAnnTest, test1) {
    using DiskAnnIndexData = DiskAnnIndexData<f32, size_t, MetricType::kMetricL2>;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `test_build_diskann`

```
#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `typename`

```

    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## U

### `UnitTest`

```
                                      Path(pq_pivot_data_path));
                // disk_data->UnitTest();
            }
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `u32`

```
    void TestCreateIndex() {
        u32 dim = 100;
        u32 num_points = 10000;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `u64`

```
            DiskAnnMetricType metric_type = DiskAnnMetricType::L2;
            u64 num_nodes_to_cache = 1000;
            auto pq_flash_index = PqFlas...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `uniform_real_distribution`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        for (u32 i = 0; i < dim * num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `unique_ptr`

```
            u64 beam_width = 2;
            std::unique_ptr<u64[]> indices = std::make_unique<u64[]>(1);
            std::unique_ptr<f32[]> distances ...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
module infinity_core:ut.test_build_diskann;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## V

### `Vector`

```

        Vector<size_t> labels(num_points);
        for (u32 i = 0; i < num_points; i++) {
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `VirtualStore`

```
            std::string sample_data_path = save_dir_;
            auto [data_file_handle, status] = VirtualStore::Open(data_file_path, FileAccessMode:...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `vector`

```
            // 2. cache node by BFS order
            std::vector<size_t> cache_node_list;
            pq_flash_index->CacheBfsLevels(num_nodes_to_cac...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :index_base;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `void`

```
    template <typename DiskAnnIndexDataType, typename PqFlashIndexType>
    void TestCreateIndex() {
        u32 dim = 100;
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_build_diskann_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
