# Keywords Index: bp_reordering.cppm

**Source:** `src/storage/knn_index/sparse/bp_reordering.cppm`
**Total Keywords:** 184

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `AddDoc`

```

    void AddDoc(const std::vector<IdxType> *terms) { fwd_.push_back(terms); }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `atomic`

```

    std::vector<std::atomic<float>> term_gains_toright_;
    std::vector<std::atomic<float>> term_gains_toleft_;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `atomic_uint8_t`

```
    std::vector<std::atomic<float>> term_gains_toleft_;
    std::vector<std::atomic_uint8_t> term_gains_toright_valid_;
    std::vector<std::atomic_ui...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `auto`

```
        if (depth < log_thread_n_) {
            auto t = std::thread([&] { Work(start, mid, depth + 1, permutation); });
            Work(mid, end, d...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `BPReorderContext`

```

struct BPReorderContext {
public:
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `BPReordering`

```
export template <typename IdxType, typename DocID>
class BPReordering {
public:
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Bisection`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `begin`

```
        std::vector<DocID> permutation(data_n);
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `bool`

```
        for (i32 iter_i = 0; iter_i < iter_n_; ++iter_i) {
            bool swap = false;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `bp_reordering`

```

export module infinity_core:bp_reordering;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `break`

```
                if (ctx.gains_[li] + ctx.gains_[ri] <= 0) {
                    break;
                }
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Compressing`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ComputeGain`

```

            ComputeGains(start, mid, end, ctx, permutation, depth);
            std::iota(ctx.gains_permu_.begin() + start, ctx.gains_permu_.begin() ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ComputeGains`

```

            ComputeGains(start, mid, end, ctx, permutation, depth);
            std::iota(ctx.gains_permu_.begin() + start, ctx.gains_permu_.begin() ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ComputeTermCost`

```
    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Comput...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ComputeTermGain`

```
            if (!term_gains_valid[term_id].load(std::memory_order_relaxed)) {
                term_gains[term_id].store(ComputeTermGain(from_degs[term...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `class`

```
export template <typename IdxType, typename DocID>
class BPReordering {
public:
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `const`

```

    void AddDoc(const std::vector<IdxType> *terms) { fwd_.push_back(terms); }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `cost`

```

    // cost = deg * log2(n / (deg + 1)) = deg * log2(n) - deg * log2(deg + 1)
    static float ComputeTermCost(i32 deg1, float log_n1, i32 deg2, floa...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ctx`

```
        }
        thread_local BPReorderContext ctx(query_n_, fwd_.size());

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## D

### `DocID`

```

export template <typename IdxType, typename DocID>
class BPReordering {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `data_i`

```
        for (i32 i = start; i < end; ++i) {
            DocID data_i = permutation[i];
            for (auto query_i : *fwd_[data_i]) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `data_n`

```
    std::vector<DocID> operator()() {
        size_t data_n = fwd_.size();
        std::vector<DocID> permutation(data_n);
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `deg`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `deg1`

```

    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Compu...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `deg2`

```

    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Compu...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `depth`

```
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start*/, data_n, 0 /*depth*/, permutation); }).join()...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `doc_id`

```

    float ComputeGain(DocID doc_id,
                      float from_log_n,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `doc_num`

```
public:
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_to...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `else`

```
            t.join();
        } else {
            Work(start, mid, depth + 1, permutation);
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `emplace_back`

```
                size_t i2 = i == thread_n - 1 ? end : start + (i + 1) * step;
                threads.emplace_back(work, i1, i2);
            }
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `end`

```
        std::vector<DocID> permutation(data_n);
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `engine`

```

// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `export`

```

export module infinity_core:bp_reordering;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## F

### `false`

```
        std::fill(ctx.rdegs.begin(), ctx.rdegs.end(), 0);
        std::fill(ctx.term_gains_toright_valid_.begin(), ctx.term_gains_toright_valid_.end()...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `fill`

```
    void Bisection(i32 start, i32 mid, i32 end, BPReorderContext &ctx, std::vector<DocID> &permutation, size_t depth) {
        std::fill(ctx.ldegs.be...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `float`

```

    std::vector<std::atomic<float>> term_gains_toright_;
    std::vector<std::atomic<float>> term_gains_toleft_;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `from_degs`

```
                      float to_log_n,
                      const std::vector<i32> &from_degs,
                      const std::vector<i32> &to_degs,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `from_log_n`

```
    float ComputeGain(DocID doc_id,
                      float from_log_n,
                      float to_log_n,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `fwd_`

```

    void AddDoc(const std::vector<IdxType> *terms) { fwd_.push_back(terms); }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## G

### `Graph`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Graphs`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `gain`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `gains_`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `gains_permu_`

```
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(term_num), term_gains_toright_valid_(term_num),
        ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `github`

```

// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## I

### `IdxType`

```

export template <typename IdxType, typename DocID>
class BPReordering {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Indexes`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Inverted`

```
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes with Recursive Graph Bisection: A Reproduci...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `i32`

```
public:
    std::vector<i32> ldegs;
    std::vector<i32> rdegs;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `infinity`

```

export module infinity_core:bp_reordering;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bp_reordering;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `iota`

```
        std::vector<DocID> permutation(data_n);
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `iter_i`

```

        for (i32 iter_i = 0; iter_i < iter_n_; ++iter_i) {
            bool swap = false;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `iter_n`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `iter_n_`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## J

### `join`

```
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start*/, data_n, 0 /*depth*/, permutation); }).join()...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ldegs`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `left_log_n`

```
    void ComputeGains(size_t start, size_t mid, size_t end, BPReorderContext &ctx, const std::vector<DocID> &permutation, size_t depth) const {
      ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `load`

```
        for (const auto &term_id : *fwd_[doc_id]) {
            if (!term_gains_valid[term_id].load(std::memory_order_relaxed)) {
                term...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `log2`

```
    void ComputeGains(size_t start, size_t mid, size_t end, BPReorderContext &ctx, const std::vector<DocID> &permutation, size_t depth) const {
      ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `log_n1`

```

    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Compu...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `log_n2`

```

    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Compu...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `log_thread_n`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `log_thread_n_`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `memory_order_relaxed`

```
        for (const auto &term_id : *fwd_[doc_id]) {
            if (!term_gains_valid[term_id].load(std::memory_order_relaxed)) {
                term...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `mid`

```

        i32 mid = (start + end) / 2;
        Bisection(start, mid, end, ctx, permutation, depth);
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `module`

```

export module infinity_core:bp_reordering;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `operator`

```

    std::vector<DocID> operator()() {
        size_t data_n = fwd_.size();
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `permutation`

```
        size_t data_n = fwd_.size();
        std::vector<DocID> permutation(data_n);
        std::iota(permutation.begin(), permutation.end(), 0);
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `pisa`

```

// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `private`

```

private:
    void Work(i32 start, i32 end, size_t depth, std::vector<DocID> &permutation) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `public`

```
struct BPReorderContext {
public:
    BPReorderContext(size_t term_num, size_t doc_num)
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `push_back`

```

    void AddDoc(const std::vector<IdxType> *terms) { fwd_.push_back(terms); }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## Q

### `query_i`

```
            DocID data_i = permutation[i];
            for (auto query_i : *fwd_[data_i]) {
                if (i < mid) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `query_n`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `query_n_`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## R

### `Recursive`

```
// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Reproducibility`

```
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes with Recursive Graph Bisection: A Reproduci...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `rdegs`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `ref`

```

// ref: https://github.com/pisa-engine/pisa
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `return`

```
        std::thread([&] { Work(0 /*start*/, data_n, 0 /*depth*/, permutation); }).join();
        return permutation;
    }
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `right_log_n`

```
        float left_log_n = std::log2(mid - start);
        float right_log_n = std::log2(end - mid);
        auto work = [&](size_t i1, size_t i2) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Study`

```
// ref: Compressing Graphs and Indexes with Recursive Graph Bisection
// ref: Compressing Inverted Indexes with Recursive Graph Bisection: A Reproduci...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `set_iter_n`

```
    void set_terminate_length(i32 terminate_length) { terminate_length_ = terminate_length; }
    void set_iter_n(i32 iter_n) { iter_n_ = iter_n; }
  ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `set_log_thread_n`

```
    void set_iter_n(i32 iter_n) { iter_n_ = iter_n; }
    void set_log_thread_n(i32 log_thread_n) { log_thread_n_ = log_thread_n; }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `set_terminate_length`

```

    void set_terminate_length(i32 terminate_length) { terminate_length_ = terminate_length; }
    void set_iter_n(i32 iter_n) { iter_n_ = iter_n; }
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `size`

```
public:
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_to...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `size_t`

```
public:
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_to...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `sort`

```
    void Work(i32 start, i32 end, size_t depth, std::vector<DocID> &permutation) {
        std::sort(permutation.begin() + start, permutation.begin() ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `start`

```
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start*/, data_n, 0 /*depth*/, permutation); }).join()...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `static`

```

    static float ComputeTermGain(i32 deg1, float log_n1, i32 deg2, float log_n2) {
        return ComputeTermCost(deg1, log_n1, deg2, log_n2) - Compu...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `step`

```
            size_t thread_n = 1 << (log_thread_n_ - depth);
            size_t step = (end - start) / thread_n;
            for (size_t i = 0; i < thr...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `store`

```
            if (!term_gains_valid[term_id].load(std::memory_order_relaxed)) {
                term_gains[term_id].store(ComputeTermGain(from_degs[term...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `struct`

```

struct BPReorderContext {
public:
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `swap`

```
        for (i32 iter_i = 0; iter_i < iter_n_; ++iter_i) {
            bool swap = false;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## T

### `template`

```

export template <typename IdxType, typename DocID>
class BPReordering {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term`

```
public:
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_to...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains_toleft_`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains_toleft_valid_`

```
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(term_num), term_gains_toright_valid_(term_num),
        ...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains_toright_`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains_toright_valid_`

```
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_toleft_(te...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_gains_valid`

```
                      std::vector<std::atomic<float>> &term_gains,
                      std::vector<std::atomic<uint8_t>> &term_gains_valid) const {
...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_id`

```
        float gain = 0;
        for (const auto &term_id : *fwd_[doc_id]) {
            if (!term_gains_valid[term_id].load(std::memory_order_relaxed)...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `term_num`

```
public:
    BPReorderContext(size_t term_num, size_t doc_num)
        : ldegs(term_num), rdegs(term_num), term_gains_toright_(term_num), term_gains_to...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `terminate_length`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `terminate_length_`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `terms`

```

    void AddDoc(const std::vector<IdxType> *terms) { fwd_.push_back(terms); }

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `thread`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `thread_local`

```
        }
        thread_local BPReorderContext ctx(query_n_, fwd_.size());

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `thread_n`

```
public:
    BPReordering(i32 query_n) : query_n_(query_n), terminate_length_(32), iter_n_(20), log_thread_n_(4) {}

```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `threads`

```
        if (depth < log_thread_n_) {
            std::vector<std::thread> threads;
            size_t thread_n = 1 << (log_thread_n_ - depth);
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `to_degs`

```
                      const std::vector<i32> &from_degs,
                      const std::vector<i32> &to_degs,
                      std::vector<std:...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `to_log_n`

```
                      float from_log_n,
                      float to_log_n,
                      const std::vector<i32> &from_degs,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `true`

```
                }
                swap = true;
                for (const auto &term : *fwd_[permutation[li]]) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `typename`

```

export template <typename IdxType, typename DocID>
class BPReordering {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `uint8_t`

```
    std::vector<std::atomic<float>> term_gains_toleft_;
    std::vector<std::atomic_uint8_t> term_gains_toright_valid_;
    std::vector<std::atomic_ui...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `vector`

```
public:
    std::vector<i32> ldegs;
    std::vector<i32> rdegs;
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `void`

```

    void set_terminate_length(i32 terminate_length) { terminate_length_ = terminate_length; }
    void set_iter_n(i32 iter_n) { iter_n_ = iter_n; }
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `Work`

```
        std::iota(permutation.begin(), permutation.end(), 0);
        std::thread([&] { Work(0 /*start*/, data_n, 0 /*depth*/, permutation); }).join()...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `work`

```
        float right_log_n = std::log2(end - mid);
        auto work = [&](size_t i1, size_t i2) {
            for (size_t i = i1; i < i2; ++i) {
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bp_reordering_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bp_reordering_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
