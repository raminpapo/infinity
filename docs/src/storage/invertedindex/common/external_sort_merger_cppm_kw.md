# Keywords Index: external_sort_merger.cppm

**Source:** `src/storage/invertedindex/common/external_sort_merger.cppm`
**Total Keywords:** 330

---


## A

### `ADDR`

```
    LenType LEN() const { return *(LenType *)data; }
    u64 &ADDR() { return addr; }
    u64 ADDR() const { return addr; }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Add`

```

    void Add(u32 doc_id, u32 term_pos, u16 doc_payload) { doc_pos_list_.emplace_back(doc_id, term_pos, doc_payload); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `access`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `accessed`

```

    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `addr`

```
    char *data{nullptr};
    u64 addr;
    u32 idx;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `address`

```
    u32 *size_run_{nullptr};       //!< size of each entire runs
    u64 *run_addr_{nullptr};       //!< start file address of each runs

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `addresses`

```
    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffer...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `all`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `auto`

```
        buffer_real_num_.resize(total_buffers);
        for (auto &buf : buffer_array_) {
            buf = std::make_unique<char[]>(buffer_size);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `available`

```

    u32 out_buf_in_idx_;          //!< used by merge to get the current available output buffer
    u32 out_buf_out_idx_;         //!< used by output...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `BS_SIZE_`

```
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;        ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `BlockingQueue`

```
    size_t OUT_BATCH_SIZE_;
    BlockingQueue<std::shared_ptr<TermTupleList>> term_tuple_list_queue_;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Buffer`

```

class CycleBuffer {
public:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `blocking_queue`

```
import :infinity_exception;
import :blocking_queue;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `bool`

```

    bool operator==(const TermTuple &other) const { return Compare(other) == 0; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `both`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buf`

```
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer`

```
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer_array_`

```
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full_(false) {
        buffer_array_.resize(total_buffers);
  ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer_real_num_`

```
        buffer_real_size_.resize(total_buffers);
        buffer_real_num_.resize(total_buffers);
        for (auto &buf : buffer_array_) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer_real_size_`

```
        buffer_array_.resize(total_buffers);
        buffer_real_size_.resize(total_buffers);
        buffer_real_num_.resize(total_buffers);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer_size`

```
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffer_size_`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `buffers`

```
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `CYCLE_BUF_SIZE_`

```
    bool read_finish_{false};
    u32 CYCLE_BUF_SIZE_;
    u32 CYCLE_BUF_THRESHOLD_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `CYCLE_BUF_THRESHOLD_`

```
    u32 CYCLE_BUF_SIZE_;
    u32 CYCLE_BUF_THRESHOLD_;
    u64 count_;      //!< records number
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Compare`

```
    u16 doc_payload_;
    int Compare(const TermTuple &rhs) const {
        int ret = term_.compare(rhs.term_);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Count`

```

    u64 &Count() { return this->count_; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `CycleBuffer`

```

class CycleBuffer {
public:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `can`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `capacity`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `channel`

```

    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffe...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `char`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `class`

```

class CycleBuffer {
public:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `compare`

```
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
            fseek(fd_, 0, SEEK_END...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `condition`

```

    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `condition_variable`

```
    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `const`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `constexpr`

```
    typedef KeyAddress<KeyType, LenType> KeyAddr;
    static constexpr size_t MAX_TUPLE_LENGTH = 1024;
    std::string filenm_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `count_`

```
    u32 CYCLE_BUF_THRESHOLD_;
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `cstdio`

```

#include <cstdio>

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `current`

```

        // Copy data into the current buffer
        std::memcpy(buffer_array_[head_].get(), data, length);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `cycle_buf_con_`

```
    std::mutex cycle_buf_mtx_;
    std::condition_variable cycle_buf_con_;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `cycle_buf_mtx_`

```
    std::unique_ptr<CycleBuffer> cycle_buffer_;
    std::mutex cycle_buf_mtx_;
    std::condition_variable cycle_buf_con_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `cycle_buffer_`

```

    std::unique_ptr<CycleBuffer> cycle_buffer_;
    std::mutex cycle_buf_mtx_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## D

### `Data`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `DirectIO`

```

export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `data`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `data_buf`

```

    void PutReal(std::unique_ptr<char[]> &data_buf, const u32 &real_size, const u32 &real_num) {
        buffer_real_size_[head_] = real_size;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `defined`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `doc_id`

```
    std::string_view term_;
    u32 doc_id_;
    u32 term_pos_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `doc_id_`

```
    std::string_view term_;
    u32 doc_id_;
    u32 term_pos_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `doc_payload`

```
    u32 term_pos_;
    u16 doc_payload_;
    int Compare(const TermTuple &rhs) const {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `doc_payload_`

```
    u32 term_pos_;
    u16 doc_payload_;
    int Compare(const TermTuple &rhs) const {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `doc_pos_list_`

```
    TermTupleList(std::string_view term, u32 list_size = 2 * 1024 * 1024) : term_(term) {
        doc_pos_list_.reserve(list_size);
        max_tuple_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## E

### `each`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `else`

```
                    return -1;
                else
                    return 1;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `emplace_back`

```

    void Add(u32 doc_id, u32 term_pos, u16 doc_payload) { doc_pos_list_.emplace_back(doc_id, term_pos, doc_payload); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `empty`

```
        if (IsEmpty()) {
            throw std::runtime_error("Buffer is empty");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `enable_if`

```
template <typename KeyType, typename LenType>
struct KeyAddress<KeyType, LenType, typename std::enable_if<std::is_scalar<KeyType>::value>::type> {
   ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `ensure`

```

    std::mutex out_out_mtx_; //!< mutex and condition to ensure the seqence of file writing of all the output threads
    std::condition_variable out...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `entire`

```
    u32 *num_micro_run_{nullptr};  //!< the records number of each microruns
    u32 *size_micro_run_{nullptr}; //!< the size of entire microrun
    u...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `equals`

```
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;        ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `every`

```

    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffe...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `exceeds`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `export`

```

export module infinity_core:external_sort_merger;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `external_sort_merger`

```

export module infinity_core:external_sort_merger;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## F

### `FILE`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `FILE_LEN_`

```

    u64 FILE_LEN_;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `fact`

```
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;        ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `false`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `fd_`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `filenm`

```
    static constexpr size_t MAX_TUPLE_LENGTH = 1024;
    std::string filenm_;
    const u32 MAX_GROUP_SIZE_; //!< max group size
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `filenm_`

```
    static constexpr size_t MAX_TUPLE_LENGTH = 1024;
    std::string filenm_;
    const u32 MAX_GROUP_SIZE_; //!< max group size
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `flag`

```
    u32 *out_buf_size_{nullptr};  //!< data size of each output buffer
    bool *out_buf_full_{nullptr}; //!< a flag to ensure if the output buffer is...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `fread`

```

    size_t Read(char *data, size_t length) { return fread(data, 1, length, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `from`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `fseek`

```
        if (mode.compare("r") == 0) {
            fseek(fd_, 0, SEEK_END);
            fseek(fd_, 0, SEEK_END);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `ftell`

```
            fseek(fd_, 0, SEEK_END);
            length_ = ftell(fd_);
            fseek(fd_, 0, SEEK_SET);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `full`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `full_`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `fwrite`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## G

### `Get`

```

    std::tuple<const char *, u32, u32> GetTuple() {
        if (IsEmpty()) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `GetTuple`

```

    std::tuple<const char *, u32, u32> GetTuple() {
        if (IsEmpty()) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `get`

```
        // Copy data into the current buffer
        std::memcpy(buffer_array_[head_].get(), data, length);
        head_ = (head_ + 1) % total_buffer...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `greater`

```
    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAdd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `group`

```
    std::string filenm_;
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `group_size`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `group_size_`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## H

### `head_`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `heaps`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## I

### `IDX`

```
    u64 ADDR() const { return addr; }
    u32 IDX() const { return idx; }
    u32 &IDX() { return idx; }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Init`

```

    void Init(DirectIO &io_stream);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `InitRunFile`

```

    void InitRunFile();

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `IsEmpty`

```
    std::tuple<const char *, u32, u32> GetTuple() {
        if (IsEmpty()) {
            throw std::runtime_error("Buffer is empty");
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `IsFull`

```

    bool IsFull() { return doc_pos_list_.size() >= max_tuple_num_; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `idx`

```
    u64 addr;
    u32 idx;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `import`

```

import :loser_tree;
import :infinity_exception;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `in_out_con_`

```
    std::mutex *in_out_mtx_{nullptr};              //!< mutex and condition for output buffers accessed by output threads and merge threads
    std::c...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `in_out_mtx_`

```

    std::mutex *in_out_mtx_{nullptr};              //!< mutex and condition for output buffers accessed by output threads and merge threads
    std::...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `include`

```

#include <cstdio>

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `index`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `infinity`

```

export module infinity_core:external_sort_merger;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:external_sort_merger;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `infinity_exception`

```
import :loser_tree;
import :infinity_exception;
import :blocking_queue;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `input`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `int`

```

    void Seek(size_t pos, int origin = SEEK_SET) { fseek(fd_, pos, origin); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `into`

```

        // Copy data into the current buffer
        std::memcpy(buffer_array_[head_].get(), data, length);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `io_stream`

```

    void Init(DirectIO &io_stream);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `io_stream_`

```
    FILE *run_file_{nullptr};
    std::unique_ptr<DirectIO> io_stream_;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `is_scalar`

```
template <typename KeyType, typename LenType>
struct KeyAddress<KeyType, LenType, typename std::enable_if<std::is_scalar<KeyType>::value>::type> {
   ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## J

### `JoinThreads`

```

    void JoinThreads(std::vector<std::unique_ptr<std::thread>> &threads);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## K

### `KEY`

```

    KeyType KEY() { return KeyType(data + sizeof(LenType), LEN()); }
    KeyType KEY() const { return KeyType(data + sizeof(LenType), LEN()); }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `KeyAddr`

```
template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
    char *data{nullptr};
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `KeyAddress`

```
template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
    char *data{nullptr};
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `KeyType`

```

template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## L

### `LEN`

```

    KeyType KEY() { return KeyType(data + sizeof(LenType), LEN()); }
    KeyType KEY() const { return KeyType(data + sizeof(LenType), LEN()); }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `LenType`

```

template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Length`

```

    size_t Length() { return length_; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `LoserTree`

```
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAddr>> pre_heap_;
    std::shared_ptr<LoserTree<KeyAddr, std::less<KeyAddr>>> m...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `len`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `length`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `length_`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `list_size`

```
export struct TermTupleList {
    TermTupleList(std::string_view term, u32 list_size = 2 * 1024 * 1024) : term_(term) {
        doc_pos_list_.reserve(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `loser_tree`

```

import :loser_tree;
import :infinity_exception;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## M

### `MAX_GROUP_SIZE_`

```
    std::string filenm_;
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `MAX_TUPLE_LENGTH`

```
    typedef KeyAddress<KeyType, LenType> KeyAddr;
    static constexpr size_t MAX_TUPLE_LENGTH = 1024;
    std::string filenm_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Merge`

```
export template <typename KeyType, typename LenType>
class SortMerger {
protected:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `MergeImpl`

```

    void MergeImpl();

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `make_tuple`

```

        return std::make_tuple(result_data, result_real_size, result_real_num);
    }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `make_unique`

```
        for (auto &buf : buffer_array_) {
            buf = std::make_unique<char[]>(buffer_size);
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `max`

```
        doc_pos_list_.reserve(list_size);
        max_tuple_num_ = list_size / (sizeof(u32) * 2 + sizeof(u16));
    }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `max_tuple_num_`

```
        doc_pos_list_.reserve(list_size);
        max_tuple_num_ = list_size / (sizeof(u32) * 2 + sizeof(u16));
    }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `memcpy`

```
        // Copy data into the current buffer
        std::memcpy(buffer_array_[head_].get(), data, length);
        head_ = (head_ + 1) % total_buffer...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `memory`

```
    const u32 MAX_GROUP_SIZE_; //!< max group size
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;        ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `merge`

```

export module infinity_core:external_sort_merger;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `merge_loser_tree_`

```
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAddr>> pre_heap_;
    std::shared_ptr<LoserTree<KeyAddr, std::less<KeyAddr>>> m...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `merge_losser_tree`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `micro_buf_`

```

    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffe...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `micro_run_idx_`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `micro_run_pos_`

```
    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mic...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `microrun`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `microruns`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `mode`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `mutex`

```

    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## N

### `NewBuffer`

```

    void NewBuffer();

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `nullptr`

```
struct KeyAddress {
    char *data{nullptr};
    u64 addr;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `num_micro_run_`

```
    u32 *micro_run_pos_{nullptr};  //!< the access position within each microruns
    u32 *num_micro_run_{nullptr};  //!< the records number of each m...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `number`

```
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    //!< output threads number

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## O

### `OUT_BATCH_SIZE_`

```

    size_t OUT_BATCH_SIZE_;
    BlockingQueue<std::shared_ptr<TermTupleList>> term_tuple_list_queue_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `OUT_BUF_NUM_`

```
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    //!< output threads number

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `OUT_BUF_SIZE_`

```
    u32 RUN_BUF_SIZE_;         //!< max run buffer size
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    /...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Output`

```

    void Output(FILE *f, u32 idx);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `operator`

```

    bool operator==(const TermTuple &other) const { return Compare(other) == 0; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `origin`

```

    void Seek(size_t pos, int origin = SEEK_SET) { fseek(fd_, pos, origin); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `other`

```

    bool operator==(const TermTuple &other) const { return Compare(other) == 0; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_buf_`

```
    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffer...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_buf_full_`

```
    u32 *out_buf_size_{nullptr};  //!< data size of each output buffer
    bool *out_buf_full_{nullptr}; //!< a flag to ensure if the output buffer is...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_buf_in_idx_`

```

    u32 out_buf_in_idx_;          //!< used by merge to get the current available output buffer
    u32 out_buf_out_idx_;         //!< used by output...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_buf_out_idx_`

```
    u32 out_buf_in_idx_;          //!< used by merge to get the current available output buffer
    u32 out_buf_out_idx_;         //!< used by output ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_buf_size_`

```
    u32 out_buf_out_idx_;         //!< used by output threads to get the index of the turn of outputting
    u32 *out_buf_size_{nullptr};  //!< data s...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_out_con_`

```
    std::mutex out_out_mtx_; //!< mutex and condition to ensure the seqence of file writing of all the output threads
    std::condition_variable out_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `out_out_mtx_`

```

    std::mutex out_out_mtx_; //!< mutex and condition to ensure the seqence of file writing of all the output threads
    std::condition_variable out...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `output`

```
    u32 RUN_BUF_SIZE_;         //!< max run buffer size
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    /...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `output_num`

```
public:
    SortMerger(const char *filenm, u32 group_size = 4, u32 bs = 100000000, u32 output_num = 2);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `outputting`

```
    u32 out_buf_in_idx_;          //!< used by merge to get the current available output buffer
    u32 out_buf_out_idx_;         //!< used by output ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## P

### `PRE_BUF_SIZE_`

```
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;         //!< max predict buffer size
    u32 RUN_BUF_SIZE_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Predict`

```

    void Predict(DirectIO &io_stream);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `PredictImpl`

```

    void PredictImpl(DirectIO &io_stream);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Put`

```

    void Put(const char *data, size_t length) {
        if (length > buffer_size_) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `PutReal`

```

    void PutReal(std::unique_ptr<char[]> &data_buf, const u32 &real_size, const u32 &real_num) {
        buffer_real_size_[head_] = real_size;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `pos`

```

    void Seek(size_t pos, int origin = SEEK_SET) { fseek(fd_, pos, origin); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `position`

```
    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mic...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `pre_buf_con_`

```
    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `pre_buf_mtx_`

```

    std::mutex pre_buf_mtx_; //!< mutex and condition for predict buffer accessed by merge and predict thread
    std::condition_variable pre_buf_con...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `pre_heap_`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `predict`

```
    const u32 BS_SIZE_;        //!< in fact it equals to memory size
    u32 PRE_BUF_SIZE_;         //!< max predict buffer size
    u32 RUN_BUF_SIZE_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `priority_queue`

```
    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAdd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `private`

```

private:
    std::vector<std::unique_ptr<char[]>> buffer_array_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `protected`

```
class SortMerger {
protected:
    typedef SortMerger<KeyType, LenType> self_t;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `public`

```
class CycleBuffer {
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## R

### `RUN_BUF_SIZE_`

```
    u32 PRE_BUF_SIZE_;         //!< max predict buffer size
    u32 RUN_BUF_SIZE_;         //!< max run buffer size
    u32 OUT_BUF_SIZE_;         //!...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Read`

```

    size_t Read(char *data, size_t length) { return fread(data, 1, length, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Reset`

```

    void Reset() {
        head_ = tail_ = 0;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Run`

```

    void Run();
};
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `read_finish_`

```

    bool read_finish_{false};
    u32 CYCLE_BUF_SIZE_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `real`

```
        buffer_array_.resize(total_buffers);
        buffer_real_size_.resize(total_buffers);
        buffer_real_num_.resize(total_buffers);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `real_num`

```
        buffer_real_size_.resize(total_buffers);
        buffer_real_num_.resize(total_buffers);
        for (auto &buf : buffer_array_) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `real_size`

```
        buffer_array_.resize(total_buffers);
        buffer_real_size_.resize(total_buffers);
        buffer_real_num_.resize(total_buffers);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `records`

```
    u32 *micro_run_pos_{nullptr};  //!< the access position within each microruns
    u32 *num_micro_run_{nullptr};  //!< the records number of each m...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `requires`

```
export template <typename KeyType, typename LenType>
    requires std::same_as<KeyType, TermTuple>
class SortMergerTermTuple : public SortMerger<KeyTy...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `resize`

```
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full_(false) {
        buffer_array_.resize(total_buffers);
  ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `result_data`

```

        const char *result_data = buffer_array_[tail_].get();
        auto result_real_size = buffer_real_size_[tail_];
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `result_real_num`

```
        auto result_real_size = buffer_real_size_[tail_];
        auto result_real_num = buffer_real_num_[tail_];
        tail_ = (tail_ + 1) % total_...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `result_real_size`

```
        const char *result_data = buffer_array_[tail_].get();
        auto result_real_size = buffer_real_size_[tail_];
        auto result_real_num =...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `ret`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `return`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `rhs`

```
    u16 doc_payload_;
    int Compare(const TermTuple &rhs) const {
        int ret = term_.compare(rhs.term_);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `root`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `run`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `run_addr_`

```
    u32 *size_run_{nullptr};       //!< size of each entire runs
    u64 *run_addr_{nullptr};       //!< start file address of each runs

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `run_buf_`

```

    char *run_buf_{nullptr}; //!< entire run buffer
    char *out_buf_{nullptr}; //!< the entire output buffer
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `run_file_`

```
    using typename Super::KeyAddr;
    FILE *run_file_{nullptr};
    std::unique_ptr<DirectIO> io_stream_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `runs`

```

    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mi...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `runtime_error`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## S

### `SEEK_END`

```
        if (mode.compare("r") == 0) {
            fseek(fd_, 0, SEEK_END);
            fseek(fd_, 0, SEEK_END);
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `SEEK_SET`

```
            length_ = ftell(fd_);
            fseek(fd_, 0, SEEK_SET);
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Seek`

```

    void Seek(size_t pos, int origin = SEEK_SET) { fseek(fd_, pos, origin); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Size`

```

    size_t Size() const { return doc_pos_list_.size(); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `SortMerger`

```
export template <typename KeyType, typename LenType>
class SortMerger {
protected:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `SortMergerTermTuple`

```
    requires std::same_as<KeyType, TermTuple>
class SortMergerTermTuple : public SortMerger<KeyType, LenType> {
protected:
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Super`

```
    typedef SortMergerTermTuple<KeyType, LenType> self_t;
    using Super = SortMerger<KeyType, LenType>;
    using typename Super::KeyAddr;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `same_as`

```
export template <typename KeyType, typename LenType>
    requires std::same_as<KeyType, TermTuple>
class SortMergerTermTuple : public SortMerger<KeyTy...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `self_t`

```
protected:
    typedef SortMerger<KeyType, LenType> self_t;
    typedef KeyAddress<KeyType, LenType> KeyAddr;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `seqence`

```

    std::mutex out_out_mtx_; //!< mutex and condition to ensure the seqence of file writing of all the output threads
    std::condition_variable out...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `shared_ptr`

```
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAddr>> pre_heap_;
    std::shared_ptr<LoserTree<KeyAddr, std::less<KeyAddr>>> m...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `size`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `size_micro_run_`

```
    u32 *num_micro_run_{nullptr};  //!< the records number of each microruns
    u32 *size_micro_run_{nullptr}; //!< the size of entire microrun
    u...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `size_run_`

```
    u32 *size_micro_run_{nullptr}; //!< the size of entire microrun
    u32 *size_run_{nullptr};       //!< size of each entire runs
    u64 *run_addr...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `size_t`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `sizeof`

```

    TermTuple(char *p, u32 len) : term_(p, len - sizeof(doc_id_) - sizeof(term_pos_) - sizeof(doc_payload_) - 1) {
        doc_id_ = *((u32 *)(p + te...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `small`

```

    // both pre_heap_ and merge_losser_tree are defined as small root heaps
    std::priority_queue<KeyAddr, std::vector<KeyAddr>, std::greater<KeyAd...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `start`

```
    u32 *size_run_{nullptr};       //!< size of each entire runs
    u64 *run_addr_{nullptr};       //!< start file address of each runs

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `static`

```
    typedef KeyAddress<KeyType, LenType> KeyAddr;
    static constexpr size_t MAX_TUPLE_LENGTH = 1024;
    std::string filenm_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `std`

```

#include <cstdio>

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `string`

```
export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
        if (mode.compare("r") == 0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `string_view`

```
export struct TermTuple {
    std::string_view term_;
    u32 doc_id_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `struct`

```

export struct DirectIO {
    DirectIO(FILE *fd, const std::string &mode = "r") : fd_(fd), length_(0) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `sub_out_buf_`

```
    char **micro_buf_{nullptr};   //!< address of every microrun channel buffer
    char **sub_out_buf_{nullptr}; //!< addresses of each output buffer...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `swap`

```
        buffer_real_num_[head_] = real_num;
        std::swap(data_buf, buffer_array_[head_]);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## T

### `Tell`

```

    size_t Tell() { return ftell(fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `TermTuple`

```

export struct TermTuple {
    std::string_view term_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `TermTupleList`

```

export struct TermTupleList {
    TermTupleList(std::string_view term, u32 list_size = 2 * 1024 * 1024) : term_(term) {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `TermTupleListQueue`

```

    BlockingQueue<std::shared_ptr<TermTupleList>> &TermTupleListQueue() { return this->term_tuple_list_queue_; }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `tail_`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `template`

```

template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `term`

```
export struct TermTuple {
    std::string_view term_;
    u32 doc_id_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `term_`

```
export struct TermTuple {
    std::string_view term_;
    u32 doc_id_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `term_pos`

```
    u32 doc_id_;
    u32 term_pos_;
    u16 doc_payload_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `term_pos_`

```
    u32 doc_id_;
    u32 term_pos_;
    u16 doc_payload_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `term_tuple_list_queue_`

```
    size_t OUT_BATCH_SIZE_;
    BlockingQueue<std::shared_ptr<TermTupleList>> term_tuple_list_queue_;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `that`

```
    u64 count_;      //!< records number
    u32 group_size_; //!< the real run number that can get from the input file.

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `thread`

```
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    //!< output threads number

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `threads`

```
    u32 OUT_BUF_SIZE_;         //!< max size of output buffer
    const u32 OUT_BUF_NUM_;    //!< output threads number

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `throw`

```
        if (length > buffer_size_) {
            throw std::runtime_error("Data length exceeds buffer capacity");
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `total_buffers`

```
public:
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `total_buffers_`

```
    CycleBuffer(size_t total_buffers, size_t buffer_size)
        : total_buffers_(total_buffers), buffer_size_(buffer_size), head_(0), tail_(0), full...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `true`

```
        if (head_ == tail_) {
            full_ = true;
        }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `tuple`

```
        doc_pos_list_.reserve(list_size);
        max_tuple_num_ = list_size / (sizeof(u32) * 2 + sizeof(u16));
    }
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `turn`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `type`

```

template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `typedef`

```
protected:
    typedef SortMerger<KeyType, LenType> self_t;
    typedef KeyAddress<KeyType, LenType> KeyAddr;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `typename`

```

template <typename KeyType, typename LenType, typename = void>
struct KeyAddress {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## U

### `UnInitRunFile`

```

    void UnInitRunFile();
};
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Unpin`

```

    void Unpin(std::vector<std::unique_ptr<std::thread>> &threads);

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `u16`

```
    u32 term_pos_;
    u16 doc_payload_;
    int Compare(const TermTuple &rhs) const {
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `u32`

```
    std::string_view term_;
    u32 doc_id_;
    u32 term_pos_;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `u64`

```
    char *data{nullptr};
    u64 addr;
    u32 idx;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `unique_ptr`

```

    void PutReal(std::unique_ptr<char[]> &data_buf, const u32 &real_size, const u32 &real_num) {
        buffer_real_size_[head_] = real_size;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `used`

```

    u32 out_buf_in_idx_;          //!< used by merge to get the current available output buffer
    u32 out_buf_out_idx_;         //!< used by output...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `using`

```
    typedef SortMergerTermTuple<KeyType, LenType> self_t;
    using Super = SortMerger<KeyType, LenType>;
    using typename Super::KeyAddr;
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `value`

```
template <typename KeyType, typename LenType>
struct KeyAddress<KeyType, LenType, typename std::enable_if<std::is_scalar<KeyType>::value>::type> {
   ...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `vector`

```
    // <doc_id, term_pos, doc_payload>
    std::vector<std::tuple<u32, u32, u16>> doc_pos_list_;
    u32 max_tuple_num_{0};
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `virtual`

```

    virtual ~SortMerger();

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `void`

```

    void Seek(size_t pos, int origin = SEEK_SET) { fseek(fd_, pos, origin); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `Write`

```

    size_t Write(char *const data, size_t length) { return fwrite(data, length, 1, fd_); }

```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `within`

```
    u32 *micro_run_idx_{nullptr};  //!< the access index of each microruns
    u32 *micro_run_pos_{nullptr};  //!< the access position within each mic...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_merger_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
