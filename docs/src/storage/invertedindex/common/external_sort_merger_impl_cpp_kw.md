# Keywords Index: external_sort_merger_impl.cpp

**Source:** `src/storage/invertedindex/common/external_sort_merger_impl.cpp`
**Total Keywords:** 316

---


## A

### `ADDR`

```
        pre_heap_.pop();
        u64 addr = top.ADDR();
        u32 idx = top.IDX();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Add`

```

    merge_loser_tree_ = std::make_shared<LoserTree<KeyAddr, std::less<KeyAddr>>>(MAX_GROUP_SIZE_);
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `addr`

```
    size_run_ = new u32[MAX_GROUP_SIZE_];
    run_addr_ = new u64[MAX_GROUP_SIZE_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `auto`

```

        auto key = KeyAddr(micro_buf_[i], -1, i);
        merge_loser_tree_->InsertStart(&key, static_cast<LoserTree<u64>::Source>(i), false);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `BS_SIZE_`

```
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `bind`

```

    std::unique_ptr<std::thread> predict_thread = std::make_unique<std::thread>(std::bind(&self_t::Predict, this, io_stream));
    std::unique_ptr<st...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `blocking_queue`

```
import :logger;
import :blocking_queue;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `bool`

```
    out_buf_size_ = new u32[OUT_BUF_NUM_];
    out_buf_full_ = new bool[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `break`

```
                flag = true;
                break;
            }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `buffer`

```
    assert(CYCLE_BUF_THRESHOLD_ <= CYCLE_BUF_SIZE_);
    cycle_buffer_ = std::make_unique<CycleBuffer>(CYCLE_BUF_SIZE_, PRE_BUF_SIZE_);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `buffers`

```
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
    NewBuffer();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `CPU_SET`

```
    for (int i = 0; i < num_cores; ++i) {
        CPU_SET(i, &cpuset);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `CPU_ZERO`

```
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
    for (int i = 0; i < num_cores; ++i) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `CYCLE_BUF_SIZE_`

```

    CYCLE_BUF_SIZE_ = MAX_GROUP_SIZE_ + MAX_GROUP_SIZE_ / 2;
    CYCLE_BUF_THRESHOLD_ = MAX_GROUP_SIZE_;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `CYCLE_BUF_THRESHOLD_`

```
    CYCLE_BUF_SIZE_ = MAX_GROUP_SIZE_ + MAX_GROUP_SIZE_ / 2;
    CYCLE_BUF_THRESHOLD_ = MAX_GROUP_SIZE_;
    OUT_BATCH_SIZE_ = 10240;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `CycleBuffer`

```
    assert(CYCLE_BUF_THRESHOLD_ <= CYCLE_BUF_SIZE_);
    cycle_buffer_ = std::make_unique<CycleBuffer>(CYCLE_BUF_SIZE_, PRE_BUF_SIZE_);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `c_str`

```
void SortMerger<KeyType, LenType>::Run() {
    FILE *f = fopen(filenm_.c_str(), "r");

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `can`

```
        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
 ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `case`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `chanel`

```
            if (top.LEN() + sizeof(LenType) + out_buf_size_[out_buf_in_idx_] > OUT_BUF_SIZE_ / OUT_BUF_NUM_) {
                IASSERT(out_buf_size_[o...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `char`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `class`

```

template class SortMerger<u32, u8>;
template class SortMerger<TermTuple, u32>;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `compression`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `condition_variable`

```
    in_out_mtx_ = new std::mutex[OUT_BUF_NUM_];
    in_out_con_ = new std::condition_variable[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `const`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `continue`

```
        if (s == 0)
            continue;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `count_`

```
    run_buf_ = out_buf_ = nullptr;
    count_ = 0;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cpu_set_t`

```
    int num_cores = std::thread::hardware_concurrency();
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cpuset`

```
    int num_cores = std::thread::hardware_concurrency();
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cycle_buf_con_`

```
        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cycle_buf_mtx_`

```

        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `cycle_buffer_`

```
    assert(CYCLE_BUF_THRESHOLD_ <= CYCLE_BUF_SIZE_);
    cycle_buffer_ = std::make_unique<CycleBuffer>(CYCLE_BUF_SIZE_, PRE_BUF_SIZE_);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## D

### `DeleteTopInsert`

```
            if (read_finish_ && cycle_buffer_->IsEmpty()) {
                merge_loser_tree_->DeleteTopInsert(nullptr, true);
                continu...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `DirectIO`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `data`

```
void SortMerger<KeyType, LenType>::Predict(DirectIO &io_stream) {
    std::unique_ptr<char[]> data_buf = std::make_unique<char[]>(PRE_BUF_SIZE_);
    ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `data_buf`

```
void SortMerger<KeyType, LenType>::Predict(DirectIO &io_stream) {
    std::unique_ptr<char[]> data_buf = std::make_unique<char[]>(PRE_BUF_SIZE_);
    ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `data_ptr`

```
        io_stream.Read(data_buf.get(), s);
        auto data_ptr = data_buf.get();

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `define`

```

#define IASSERT(exp)                                                                                                                                 ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `defined`

```
void SortMerger<KeyType, LenType>::Unpin(std::vector<std::unique_ptr<std::thread>> &threads) {
#if defined(linux) || defined(__linux) || defined(__lin...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `delete`

```

    delete[] micro_run_idx_;
    delete[] micro_run_pos_;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `doc_id_`

```
            tuple_list = std::make_shared<TermTupleList>(out_key.term_);
            tuple_list->Add(out_key.doc_id_, out_key.term_pos_, out_key.doc_p...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `doc_payload_`

```
            tuple_list = std::make_shared<TermTupleList>(out_key.term_);
            tuple_list->Add(out_key.doc_id_, out_key.term_pos_, out_key.doc_p...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## E

### `Enqueue`

```
                {
                    this->term_tuple_list_queue_.Enqueue(std::move(tuple_list));
                }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `else`

```
                pos += sizeof(LenType) + len;
            } else {
                break;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `end`

```
        assert(idx < MAX_GROUP_SIZE_);
        // reach the end of a microrun
        if (micro_run_idx_[idx] == num_micro_run_[idx]) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `endif`

```
    }
#endif
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `every`

```

    // initialize predict heap and records number of every microrun
    for (u32 i = 0; i < group_size_; ++i) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `exists`

```

    if (std::filesystem::exists(filenm_)) {
        std::filesystem::remove(filenm_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `exp`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `external_sort_merger`

```

module infinity_core:external_sort_merger.impl;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## F

### `FILE`

```
    u32 num_run = 0;
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
        // get the size of ru...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `FILE_LEN_`

```
    u32 num_run = 0;
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
        // get the size of ru...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `false`

```
        if (!(exp)) {                                                                                                                                \...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `fclose`

```
    }
    fclose(f);
    fclose(out_f);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `fcntl`

```
#include <cassert>
#include <fcntl.h>
#include <pthread.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `file_writer`

```
import :external_sort_merger;
import :file_writer;
import :profiler;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `filenm`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `filenm_`

```
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `filesystem`

```

    if (std::filesystem::exists(filenm_)) {
        std::filesystem::remove(filenm_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `fit`

```
        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
 ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `flag`

```
        // if a record can fit in microrun buffer
        bool flag = false;
        while (*(LenType *)(micro_buf_[i]) + sizeof(LenType) > s) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `fopen`

```
void SortMerger<KeyType, LenType>::Run() {
    FILE *f = fopen(filenm_.c_str(), "r");

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `free`

```
    if (run_buf_) {
        free(run_buf_);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `ftell`

```

        run_addr_[i] = io_stream.Tell(); // ftell(f);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `full`

```
    out_buf_size_ = new u32[OUT_BUF_NUM_];
    out_buf_full_ = new bool[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `fwrite`

```
    IASSERT(out_f);
    IASSERT(fwrite(&count_, sizeof(u64), 1, out_f) == 1);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## G

### `GetTuple`

```
            assert(idx < MAX_GROUP_SIZE_);
            auto res = cycle_buffer_->GetTuple();
            auto pre_buf_size = std::get<1>(res);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `get`

```
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
        // get the size of run
        io_stream.R...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `group_size`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `group_size_`

```
    //
    group_size_ = 0;
    u64 next_run_pos = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## H

### `hardware_concurrency`

```
#if defined(linux) || defined(__linux) || defined(__linux__)
    int num_cores = std::thread::hardware_concurrency();
    cpu_set_t cpuset;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `heap`

```

    // initialize predict heap and records number of every microrun
    for (u32 i = 0; i < group_size_; ++i) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `hold`

```
        }
        assert(last_pos != (u32)-1); // buffer too small that can't hold one record
        assert(last_pos + sizeof(LenType) <= size_micro_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## I

### `IASSERT`

```

#define IASSERT(exp)                                                                                                                                 ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `IDX`

```
        u64 addr = top.ADDR();
        u32 idx = top.IDX();
        free(top.data);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `IOStream`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Init`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `InitRunFile`

```
    : Super(filenm, group_size, bs, output_num) {
    InitRunFile();
    io_stream_ = std::make_unique<DirectIO>(run_file_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `InsertStart`

```
        if (flag) {
            merge_loser_tree_->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
            continue;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `IsEmpty`

```

            cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsEmpty() || read_finish_; });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `IsFull`

```
        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `idx`

```

    micro_run_idx_ = new u32[MAX_GROUP_SIZE_];
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `import`

```

import :external_sort_merger;
import :file_writer;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `in_lock`

```
        assert(idx < OUT_BUF_NUM_);
        std::unique_lock in_lock(in_out_mtx_[idx]);
        while (!out_buf_full_[idx])
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `in_out_con_`

```
    in_out_mtx_ = new std::mutex[OUT_BUF_NUM_];
    in_out_con_ = new std::condition_variable[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `in_out_mtx_`

```

    in_out_mtx_ = new std::mutex[OUT_BUF_NUM_];
    in_out_con_ = new std::condition_variable[OUT_BUF_NUM_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:external_sort_merger.impl;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:external_sort_merger.impl;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `initialize`

```
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
    NewBuffer();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `initiate`

```

    // initiate output buffers
    out_buf_size_[0] = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `int`

```
#if defined(linux) || defined(__linux) || defined(__linux__)
    int num_cores = std::thread::hardware_concurrency();
    cpu_set_t cpuset;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `invalid_`

```
void SortMerger<KeyType, LenType>::Merge() {
    while (merge_loser_tree_->TopSource() != LoserTree<KeyAddr>::invalid_) {
        auto top = merge_los...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `io_stream`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `io_stream_`

```
    InitRunFile();
    io_stream_ = std::make_unique<DirectIO>(run_file_);
    this->FILE_LEN_ = io_stream_->Length();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `its`

```
    while (count_ > 0) {
        // wait its turn to output
        std::unique_lock out_lock(out_out_mtx_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## J

### `JoinThreads`

```
    requires std::same_as<KeyType, TermTuple>
void SortMergerTermTuple<KeyType, LenType>::JoinThreads(std::vector<std::unique_ptr<std::thread>> &threa...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `join`

```
    for (auto &thread : threads) {
        thread->join();
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## K

### `KEY`

```
        u32 idx = top.IDX();
        auto out_key = top.KEY();
        if (tuple_list == nullptr) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `KeyAddr`

```

    merge_loser_tree_ = std::make_shared<LoserTree<KeyAddr, std::less<KeyAddr>>>(MAX_GROUP_SIZE_);
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `KeyType`

```

template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `key`

```

        auto key = KeyAddr(micro_buf_[i], -1, i);
        merge_loser_tree_->InsertStart(&key, static_cast<LoserTree<u64>::Source>(i), false);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## L

### `LEN`

```
    u32 num_run = 0;
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
        // get the size of ru...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `LenType`

```

template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Length`

```
    DirectIO io_stream(f);
    FILE_LEN_ = io_stream.Length();

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `LoserTree`

```

    merge_loser_tree_ = std::make_shared<LoserTree<KeyAddr, std::less<KeyAddr>>>(MAX_GROUP_SIZE_);
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `last`

```
        u32 pos = 0;
        u32 last_pos = -1;
        assert(i < MAX_GROUP_SIZE_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `last_idx`

```
    std::shared_ptr<TermTupleList> tuple_list = nullptr;
    u32 last_idx = -1;
    while (this->merge_loser_tree_->TopSource() != LoserTree<KeyAddr>:...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `last_pos`

```
        u32 pos = 0;
        u32 last_pos = -1;
        assert(i < MAX_GROUP_SIZE_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `len`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `linux`

```
void SortMerger<KeyType, LenType>::Unpin(std::vector<std::unique_ptr<std::thread>> &threads) {
#if defined(linux) || defined(__linux) || defined(__lin...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `load`

```

        // loading size of a microrun
        u32 s = size_run_[i] > PRE_BUF_SIZE_ ? PRE_BUF_SIZE_ : size_run_[i];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `loading`

```

        // loading size of a microrun
        u32 s = size_run_[i] > PRE_BUF_SIZE_ ? PRE_BUF_SIZE_ : size_run_[i];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `lock`

```
import :logger;
import :blocking_queue;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `logger`

```
import :profiler;
import :logger;
import :blocking_queue;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## M

### `MAX_GROUP_SIZE_`

```
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Merge`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `MergeImpl`

```
    requires std::same_as<KeyType, TermTuple>
void SortMergerTermTuple<KeyType, LenType>::MergeImpl() {
    std::shared_ptr<TermTupleList> tuple_list ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `made`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `make_shared`

```

    merge_loser_tree_ = std::make_shared<LoserTree<KeyAddr, std::less<KeyAddr>>>(MAX_GROUP_SIZE_);
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `make_unique`

```
    assert(CYCLE_BUF_THRESHOLD_ <= CYCLE_BUF_SIZE_);
    cycle_buffer_ = std::make_unique<CycleBuffer>(CYCLE_BUF_SIZE_, PRE_BUF_SIZE_);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `malloc`

```
    if (!run_buf_) {
        run_buf_ = (char *)malloc(RUN_BUF_SIZE_);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `memcpy`

```
        char *tmp = (char *)malloc(len);
        memcpy(tmp, micro_buf_[i] + last_pos, len);
        pre_heap_.push(KeyAddr(tmp, run_addr_[i] + pos, i...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `merge_loser_tree_`

```

    merge_loser_tree_ = std::make_shared<LoserTree<KeyAddr, std::less<KeyAddr>>>(MAX_GROUP_SIZE_);
}
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `merge_thread`

```
    std::unique_ptr<std::thread> predict_thread = std::make_unique<std::thread>(std::bind(&self_t::Predict, this, io_stream));
    std::unique_ptr<std...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `micro_buf_`

```

    micro_buf_ = new char *[MAX_GROUP_SIZE_];
    sub_out_buf_ = new char *[OUT_BUF_NUM_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `micro_run_idx_`

```

    micro_run_idx_ = new u32[MAX_GROUP_SIZE_];
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `micro_run_pos_`

```
    micro_run_idx_ = new u32[MAX_GROUP_SIZE_];
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
    num_micro_run_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `microrun`

```

    // initiate the microrun buffer
    micro_buf_[0] = run_buf_;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `mman`

```
#include <sched.h>
#include <sys/mman.h>

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `move`

```
    std::vector<std::unique_ptr<std::thread>> threads;
    threads.push_back(std::move(predict_thread));
    threads.push_back(std::move(merge_thread)...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `mutex`

```

    in_out_mtx_ = new std::mutex[OUT_BUF_NUM_];
    in_out_con_ = new std::condition_variable[OUT_BUF_NUM_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## N

### `NewBuffer`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::NewBuffer() {
    if (!run_buf_) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `native_handle`

```
    for (auto &thread : threads) {
        pthread_setaffinity_np(thread->native_handle(), sizeof(cpu_set_t), &cpuset);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `needed`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `new`

```

    micro_run_idx_ = new u32[MAX_GROUP_SIZE_];
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `next_run_pos`

```
    group_size_ = 0;
    u64 next_run_pos = 0;
    u32 num_run = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `notify_all`

```
            out_buf_out_idx_ %= OUT_BUF_NUM_;
            out_out_con_.notify_all();
            break;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `notify_one`

```
        cycle_buffer_->PutReal(data_buf, pre_buf_size, pre_buf_num);
        cycle_buf_con_.notify_one();
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `nullptr`

```
      term_tuple_list_queue_("SortMerger") {
    run_buf_ = out_buf_ = nullptr;
    count_ = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `num_cores`

```
#if defined(linux) || defined(__linux) || defined(__linux__)
    int num_cores = std::thread::hardware_concurrency();
    cpu_set_t cpuset;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `num_micro_run_`

```
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
    num_micro_run_ = new u32[MAX_GROUP_SIZE_];
    size_micro_run_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `num_run`

```
    u64 next_run_pos = 0;
    u32 num_run = 0;
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `number`

```
        io_stream.Read((char *)(size_run_ + i), sizeof(u32));
        // get the records number of a run
        io_stream.Read((char *)(&num_run), si...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## O

### `OUT_BATCH_SIZE_`

```
    CYCLE_BUF_THRESHOLD_ = MAX_GROUP_SIZE_;
    OUT_BATCH_SIZE_ = 10240;
    assert(CYCLE_BUF_THRESHOLD_ <= CYCLE_BUF_SIZE_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `OUT_BUF_NUM_`

```
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size), BS_SIZE_(bs), PRE_BUF_SIZE_((u32)(1. * bs * 0.8 / (group_size + 1))),
      RUN_BUF_SIZE_(PRE_BUF_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `OUT_BUF_SIZE_`

```
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size), BS_SIZE_(bs), PRE_BUF_SIZE_((u32)(1. * bs * 0.8 / (group_size + 1))),
      RUN_BUF_SIZE_(PRE_BUF_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Output`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Output(FILE *f, u32 idx) {
    DirectIO io_stream(f, "w");
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `one`

```
        }
        assert(last_pos != (u32)-1); // buffer too small that can't hold one record
        assert(last_pos + sizeof(LenType) <= size_micro_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_buf_`

```
      term_tuple_list_queue_("SortMerger") {
    run_buf_ = out_buf_ = nullptr;
    count_ = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_buf_full_`

```
    out_buf_size_ = new u32[OUT_BUF_NUM_];
    out_buf_full_ = new bool[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_buf_in_idx_`

```
    }
    out_buf_in_idx_ = 0;
    out_buf_out_idx_ = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_buf_out_idx_`

```
    out_buf_in_idx_ = 0;
    out_buf_out_idx_ = 0;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_buf_size_`

```

    out_buf_size_ = new u32[OUT_BUF_NUM_];
    out_buf_full_ = new bool[OUT_BUF_NUM_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_f`

```
    std::unique_ptr<std::thread> merge_thread = std::make_unique<std::thread>(std::bind(&self_t::Merge, this));
    FILE *out_f = fopen((filenm_ + ".o...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_key`

```
        u32 idx = top.IDX();
        auto out_key = top.KEY();
        if (tuple_list == nullptr) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_lock`

```
        // wait its turn to output
        std::unique_lock out_lock(out_out_mtx_);
        while (out_buf_out_idx_ != idx) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_out_con_`

```
        while (out_buf_out_idx_ != idx) {
            out_out_con_.wait(out_lock);
        }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_out_mtx_`

```
        // wait its turn to output
        std::unique_lock out_lock(out_out_mtx_);
        while (out_buf_out_idx_ != idx) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `out_thread`

```
    for (u32 i = 0; i < OUT_BUF_NUM_; ++i) {
        std::unique_ptr<std::thread> out_thread = std::make_unique<std::thread>(std::bind(&self_t::Output...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `output`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `output_num`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## P

### `PRE_BUF_SIZE_`

```
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Predict`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Predict(DirectIO &io_stream) {
    std::unique_ptr<char[]> data_buf =...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `PredictImpl`

```
    requires std::same_as<KeyType, TermTuple>
void SortMergerTermTuple<KeyType, LenType>::PredictImpl(DirectIO &io_stream) {
    this->Predict(io_stre...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `PutReal`

```

        cycle_buffer_->PutReal(data_buf, pre_buf_size, pre_buf_num);
        cycle_buf_con_.notify_one();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pop`

```
        KeyAddr top = pre_heap_.top();
        pre_heap_.pop();
        u64 addr = top.ADDR();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pos`

```
    micro_run_idx_ = new u32[MAX_GROUP_SIZE_];
    micro_run_pos_ = new u32[MAX_GROUP_SIZE_];
    num_micro_run_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pre_buf_num`

```
        u32 last_pos = -1;
        u32 pre_buf_num = 0;
        u32 pre_buf_size = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pre_buf_size`

```
        u32 pre_buf_num = 0;
        u32 pre_buf_size = 0;
        while (1) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pre_heap_`

```
        memcpy(tmp, micro_buf_[i] + last_pos, len);
        pre_heap_.push(KeyAddr(tmp, run_addr_[i] + pos, i));
        size_micro_run_[i] = pos;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `predict`

```

    // initialize predict heap and records number of every microrun
    for (u32 i = 0; i < group_size_; ++i) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `predict_thread`

```

    std::unique_ptr<std::thread> predict_thread = std::make_unique<std::thread>(std::bind(&self_t::Predict, this, io_stream));
    std::unique_ptr<st...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `profiler`

```
import :file_writer;
import :profiler;
import :logger;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pthread`

```
#include <fcntl.h>
#include <pthread.h>
#include <sched.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `pthread_setaffinity_np`

```
    for (auto &thread : threads) {
        pthread_setaffinity_np(thread->native_handle(), sizeof(cpu_set_t), &cpuset);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `push`

```
        memcpy(tmp, micro_buf_[i] + last_pos, len);
        pre_heap_.push(KeyAddr(tmp, run_addr_[i] + pos, i));
        size_micro_run_[i] = pos;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `push_back`

```
    std::vector<std::unique_ptr<std::thread>> threads;
    threads.push_back(std::move(predict_thread));
    threads.push_back(std::move(merge_thread)...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## R

### `RUN_BUF_SIZE_`

```
    : filenm_(filenm), MAX_GROUP_SIZE_(group_size), BS_SIZE_(bs), PRE_BUF_SIZE_((u32)(1. * bs * 0.8 / (group_size + 1))),
      RUN_BUF_SIZE_(PRE_BUF_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Read`

```
        // get the size of run
        io_stream.Read((char *)(size_run_ + i), sizeof(u32));
        // get the records number of a run
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Run`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Run() {
    FILE *f = fopen(filenm_.c_str(), "r");
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `reach`

```
        assert(idx < MAX_GROUP_SIZE_);
        // reach the end of a microrun
        if (micro_run_idx_[idx] == num_micro_run_[idx]) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `read_finish_`

```
        std::unique_lock lock(cycle_buf_mtx_);
        read_finish_ = true;
        cycle_buf_con_.notify_one();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `record`

```
        io_stream.Read((char *)(size_run_ + i), sizeof(u32));
        // get the records number of a run
        io_stream.Read((char *)(&num_run), si...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `records`

```
        io_stream.Read((char *)(size_run_ + i), sizeof(u32));
        // get the records number of a run
        io_stream.Read((char *)(&num_run), si...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `remove`

```
    if (std::filesystem::exists(filenm_)) {
        std::filesystem::remove(filenm_);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `rename`

```
    if (std::filesystem::exists(filenm_ + ".out")) {
        std::filesystem::rename(filenm_ + ".out", filenm_);
    }
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `requires`

```
template <typename KeyType, typename LenType>
    requires std::same_as<KeyType, TermTuple>
SortMergerTermTuple<KeyType, LenType>::SortMergerTermTuple...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `ret`

```
        u32 s = size_run_[i] > PRE_BUF_SIZE_ ? PRE_BUF_SIZE_ : size_run_[i];
        size_t ret = io_stream.Read(micro_buf_[i], s);
        size_micro...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `return`

```
        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `run`

```
      term_tuple_list_queue_("SortMerger") {
    run_buf_ = out_buf_ = nullptr;
    count_ = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `run_addr_`

```
    size_run_ = new u32[MAX_GROUP_SIZE_];
    run_addr_ = new u64[MAX_GROUP_SIZE_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `run_buf_`

```
      term_tuple_list_queue_("SortMerger") {
    run_buf_ = out_buf_ = nullptr;
    count_ = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `run_file_`

```
    InitRunFile();
    io_stream_ = std::make_unique<DirectIO>(run_file_);
    this->FILE_LEN_ = io_stream_->Length();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## S

### `SEEK_CUR`

```

            io_stream.Seek(*(LenType *)(micro_buf_[i]) + sizeof(LenType) - s, SEEK_CUR);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Seek`

```

            io_stream.Seek(*(LenType *)(micro_buf_[i]) + sizeof(LenType) - s, SEEK_CUR);

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Size`

```

            if (cycle_buffer_->Size() < CYCLE_BUF_THRESHOLD_) {
                cycle_buf_con_.notify_one();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `SortMerger`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `SortMergerTermTuple`

```
    requires std::same_as<KeyType, TermTuple>
SortMergerTermTuple<KeyType, LenType>::SortMergerTermTuple(const char *filenm, u32 group_size, u32 bs, u...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Source`

```
        if (flag) {
            merge_loser_tree_->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
            continue;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Super`

```
SortMergerTermTuple<KeyType, LenType>::SortMergerTermTuple(const char *filenm, u32 group_size, u32 bs, u32 output_num)
    : Super(filenm, group_size,...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `same_as`

```
template <typename KeyType, typename LenType>
    requires std::same_as<KeyType, TermTuple>
SortMergerTermTuple<KeyType, LenType>::SortMergerTermTuple...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `sched`

```
#include <pthread.h>
#include <sched.h>
#include <sys/mman.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `self_t`

```

    std::unique_ptr<std::thread> predict_thread = std::make_unique<std::thread>(std::bind(&self_t::Predict, this, io_stream));
    std::unique_ptr<st...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `shared_ptr`

```
void SortMergerTermTuple<KeyType, LenType>::MergeImpl() {
    std::shared_ptr<TermTupleList> tuple_list = nullptr;
    u32 last_idx = -1;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `size`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `size_micro_run_`

```
    num_micro_run_ = new u32[MAX_GROUP_SIZE_];
    size_micro_run_ = new u32[MAX_GROUP_SIZE_];
    size_run_ = new u32[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `size_run_`

```
    size_micro_run_ = new u32[MAX_GROUP_SIZE_];
    size_run_ = new u32[MAX_GROUP_SIZE_];
    run_addr_ = new u64[MAX_GROUP_SIZE_];
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `size_t`

```
        u32 s = size_run_[i] > PRE_BUF_SIZE_ ? PRE_BUF_SIZE_ : size_run_[i];
        size_t ret = io_stream.Read(micro_buf_[i], s);
        size_micro...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `sizeof`

```
        // get the size of run
        io_stream.Read((char *)(size_run_ + i), sizeof(u32));
        // get the records number of a run
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `small`

```
        }
        assert(last_pos != (u32)-1); // buffer too small that can't hold one record
        assert(last_pos + sizeof(LenType) <= size_micro_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `smaller`

```
            if (top.LEN() + sizeof(LenType) + out_buf_size_[out_buf_in_idx_] > OUT_BUF_SIZE_ / OUT_BUF_NUM_) {
                IASSERT(out_buf_size_[o...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `static_cast`

```
        if (flag) {
            merge_loser_tree_->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
            continue;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `sub_out_buf_`

```
    micro_buf_ = new char *[MAX_GROUP_SIZE_];
    sub_out_buf_ = new char *[OUT_BUF_NUM_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `sys`

```
#include <sched.h>
#include <sys/mman.h>

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## T

### `Tell`

```
    u32 num_run = 0;
    for (u32 i = 0; i < MAX_GROUP_SIZE_ && (u64)io_stream.Tell() < FILE_LEN_; ++i, ++group_size_) {
        // get the size of ru...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `TermTuple`

```
template <typename KeyType, typename LenType>
    requires std::same_as<KeyType, TermTuple>
SortMergerTermTuple<KeyType, LenType>::SortMergerTermTuple...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `TermTupleList`

```
void SortMergerTermTuple<KeyType, LenType>::MergeImpl() {
    std::shared_ptr<TermTupleList> tuple_list = nullptr;
    u32 last_idx = -1;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `TopKey`

```
    while (merge_loser_tree_->TopSource() != LoserTree<KeyAddr>::invalid_) {
        auto top = merge_loser_tree_->TopKey();
        u32 idx = top.IDX...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `TopSource`

```
void SortMerger<KeyType, LenType>::Merge() {
    while (merge_loser_tree_->TopSource() != LoserTree<KeyAddr>::invalid_) {
        auto top = merge_los...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `template`

```

template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `term_`

```
      RUN_BUF_SIZE_(PRE_BUF_SIZE_ * group_size), OUT_BUF_SIZE_(bs - RUN_BUF_SIZE_ - PRE_BUF_SIZE_), OUT_BUF_NUM_(output_num),
      term_tuple_list_qu...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `term_pos_`

```
            tuple_list = std::make_shared<TermTupleList>(out_key.term_);
            tuple_list->Add(out_key.doc_id_, out_key.term_pos_, out_key.doc_p...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `term_tuple_list_queue_`

```
      RUN_BUF_SIZE_(PRE_BUF_SIZE_ * group_size), OUT_BUF_SIZE_(bs - RUN_BUF_SIZE_ - PRE_BUF_SIZE_), OUT_BUF_NUM_(output_num),
      term_tuple_list_qu...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `than`

```
            if (top.LEN() + sizeof(LenType) + out_buf_size_[out_buf_in_idx_] > OUT_BUF_SIZE_ / OUT_BUF_NUM_) {
                IASSERT(out_buf_size_[o...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `that`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `thread`

```
#include <fcntl.h>
#include <pthread.h>
#include <sched.h>
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `threads`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Unpin(std::vector<std::unique_ptr<std::thread>> &threads) {
#if defin...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `three`

```
void SortMerger<KeyType, LenType>::Init(DirectIO &io_stream) {
    // initialize three buffers
    NewBuffer();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `tmp`

```
        LenType len = (LenType)(pos - last_pos);
        char *tmp = (char *)malloc(len);
        memcpy(tmp, micro_buf_[i] + last_pos, len);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `too`

```
        }
        assert(last_pos != (u32)-1); // buffer too small that can't hold one record
        assert(last_pos + sizeof(LenType) <= size_micro_...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `top`

```
    while (pre_heap_.size() > 0) {
        KeyAddr top = pre_heap_.top();
        pre_heap_.pop();
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `true`

```
            if (io_stream.Tell() - run_addr_[i] >= (u64)size_run_[i]) {
                flag = true;
                break;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `tuple_list`

```
      RUN_BUF_SIZE_(PRE_BUF_SIZE_ * group_size), OUT_BUF_SIZE_(bs - RUN_BUF_SIZE_ - PRE_BUF_SIZE_), OUT_BUF_NUM_(output_num),
      term_tuple_list_qu...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `turn`

```
        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `typename`

```

template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## U

### `UnInitRunFile`

```
    requires std::same_as<KeyType, TermTuple>
void SortMergerTermTuple<KeyType, LenType>::UnInitRunFile() {
    fclose(run_file_);
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Unpin`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Unpin(std::vector<std::unique_ptr<std::thread>> &threads) {
#if defin...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `u32`

```
template <typename KeyType, typename LenType>
SortMerger<KeyType, LenType>::SortMerger(const char *filenm, u32 group_size, u32 bs, u32 output_num)
   ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `u64`

```
    size_run_ = new u32[MAX_GROUP_SIZE_];
    run_addr_ = new u64[MAX_GROUP_SIZE_];

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `unique_lock`

```

        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `unique_ptr`

```
void SortMerger<KeyType, LenType>::Predict(DirectIO &io_stream) {
    std::unique_ptr<char[]> data_buf = std::make_unique<char[]>(PRE_BUF_SIZE_);
    ...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `validation`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `vector`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::Unpin(std::vector<std::unique_ptr<std::thread>> &threads) {
#if defin...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `void`

```
template <typename KeyType, typename LenType>
void SortMerger<KeyType, LenType>::NewBuffer() {
    if (!run_buf_) {
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `Write`

```
        IASSERT(out_buf_size_[idx] <= OUT_BUF_SIZE_ / OUT_BUF_NUM_);
        io_stream.Write(sub_out_buf_[idx], out_buf_size_[idx]);
        out_buf_f...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `wait`

```
        std::unique_lock lock(cycle_buf_mtx_);
        cycle_buf_con_.wait(lock, [this]() { return !this->cycle_buffer_->IsFull(); });

```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `while`

```
        bool flag = false;
        while (*(LenType *)(micro_buf_[i]) + sizeof(LenType) > s) {
            size_micro_run_[i] = 0;
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `will`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `within`

```

        /// it is not needed for compression, validation will be made within IOStream in that case
        // if a record can fit in microrun buffer
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
