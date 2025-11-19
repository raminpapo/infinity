# Keywords Index: loser_tree_ut.cpp

**Source:** `src/unit_test/storage/common/loser_tree_ut.cpp`
**Total Keywords:** 75

---


## A

### `auto`

```
    for (size_t i = 0; i < num_size; ++i) {
        auto val = GetRandom(max_val);
        numbers.emplace_back(val);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## B

### `BaseTest`

```

class LoserTreeTest : public BaseTest {
public:
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `BasicMerge1`

```

TEST_F(LoserTreeTest, BasicMerge1) {
    const size_t num_size = 10;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `BasicMerge2`

```

TEST_F(LoserTreeTest, BasicMerge2) {
    const size_t num_size = 10;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `BasicMerge3`

```

TEST_F(LoserTreeTest, BasicMerge3) {
    const size_t num_size = 1000;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `BasicMerge4`

```

TEST_F(LoserTreeTest, BasicMerge4) {
    const size_t num_size = 1000;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :random;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `begin`

```
    for (size_t i = 0; i < loser_num; ++i) {
        std::sort(loser[i].begin(), loser[i].end());
    }
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## C

### `class`

```

class LoserTreeTest : public BaseTest {
public:
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `clear`

```
    void SetUp() override {
        numbers.clear();
        loser.clear();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `const`

```
TEST_F(LoserTreeTest, BasicMerge1) {
    const size_t num_size = 10;
    const size_t loser_num = 3;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## D

### `DeleteTopInsert`

```
        if (min_seq < loser[min_source].size()) {
            loser_tree->DeleteTopInsert(&(loser[min_source][min_seq]), false);
        } else {
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `default`

```
public:
    LoserTreeTest() = default;
    ~LoserTreeTest() = default;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    sort(numbers.begin(), numbers.end());
    EXPECT_EQ(numbers.size(), merge_res.size());
    for (size_t i = 0; i < merge_res.size(); ++i) {
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `else`

```
            ++num_idx[i];
        } else {
            loser_tree->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `emplace_back`

```
        auto val = GetRandom(max_val);
        numbers.emplace_back(val);
        loser[GetRandom(loser_num)].emplace_back(val);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `empty`

```
    for (size_t i = 0; i < loser_num; ++i) {
        if (!loser[i].empty()) {
            loser_tree->InsertStart(&loser[i][num_idx[i]], static_cast<L...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `end`

```
    for (size_t i = 0; i < loser_num; ++i) {
        std::sort(loser[i].begin(), loser[i].end());
    }
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## F

### `false`

```
        if (!loser[i].empty()) {
            loser_tree->InsertStart(&loser[i][num_idx[i]], static_cast<LoserTree<u64>::Source>(i), false);
          ...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `for`

```

    for (size_t i = 0; i < num_size; ++i) {
        auto val = GetRandom(max_val);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## G

### `GenerateData`

```

    void GenerateData(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `GetRandom`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## I

### `Init`

```
    }
    loser_tree->Init();
    std::vector<u64> merge_res;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `InsertStart`

```
        if (!loser[i].empty()) {
            loser_tree->InsertStart(&loser[i][num_idx[i]], static_cast<LoserTree<u64>::Source>(i), false);
          ...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :random;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.loser_tree;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.loser_tree;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `invalid_`

```
    std::vector<u64> merge_res;
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
        auto min_value = loser_tree->TopKey();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## L

### `LoserTree`

```

class LoserTreeTest : public BaseTest {
public:
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `LoserTreeTest`

```

class LoserTreeTest : public BaseTest {
public:
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `less`

```
void LoserTreeTest::MultiWayMerge(size_t num_size, size_t loser_num, u64 max_val) {
    auto loser_tree = std::make_shared<LoserTree<u64, std::less<u6...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `loser`

```

module infinity_core:ut.loser_tree;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `loser_num`

```

    void GenerateData(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `loser_tree`

```

module infinity_core:ut.loser_tree;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## M

### `MultiWayMerge`

```

    void MultiWayMerge(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `make_shared`

```
void LoserTreeTest::MultiWayMerge(size_t num_size, size_t loser_num, u64 max_val) {
    auto loser_tree = std::make_shared<LoserTree<u64, std::less<u6...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `max_val`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `merge_res`

```
    loser_tree->Init();
    std::vector<u64> merge_res;
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `min_seq`

```
        merge_res.push_back(min_value);
        auto &min_seq = num_idx[min_source];

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `min_source`

```
        auto min_value = loser_tree->TopKey();
        auto min_source = loser_tree->TopSource();
        merge_res.push_back(min_value);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `min_value`

```
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
        auto min_value = loser_tree->TopKey();
        auto min_source = loser_tree-...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `nullptr`

```
        } else {
            loser_tree->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
            ++num_idx[i];
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `num_idx`

```
    std::vector<u64> numbers;
    std::vector<u64> num_idx;
    std::vector<std::vector<u64>> loser;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `num_size`

```

    void GenerateData(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `numbers`

```
    void SetUp() override {
        numbers.clear();
        loser.clear();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## O

### `override`

```

    void SetUp() override {
        numbers.clear();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## P

### `protected`

```

protected:
    std::vector<u64> numbers;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `public`

```

class LoserTreeTest : public BaseTest {
public:
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `push_back`

```
        auto min_source = loser_tree->TopSource();
        merge_res.push_back(min_value);
        auto &min_seq = num_idx[min_source];
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## R

### `random`

```
import :ut.base_test;
import :random;
import :loser_tree;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `resize`

```

    loser.resize(loser_num);
    num_idx.resize(loser_num, 0);
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `return`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## S

### `SetUp`

```

    void SetUp() override {
        numbers.clear();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `Source`

```
        if (!loser[i].empty()) {
            loser_tree->InsertStart(&loser[i][num_idx[i]], static_cast<LoserTree<u64>::Source>(i), false);
          ...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `size`

```

    void GenerateData(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `size_t`

```

    void GenerateData(size_t num_size, size_t loser_num, u64 max_val);

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `sort`

```
    for (size_t i = 0; i < loser_num; ++i) {
        std::sort(loser[i].begin(), loser[i].end());
    }
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `static_cast`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `std`

```
protected:
    std::vector<u64> numbers;
    std::vector<u64> num_idx;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(LoserTreeTest, BasicMerge1) {
    const size_t num_size = 10;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `TopKey`

```
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
        auto min_value = loser_tree->TopKey();
        auto min_source = loser_tree-...
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `TopSource`

```
    std::vector<u64> merge_res;
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
        auto min_value = loser_tree->TopKey();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `true`

```
        } else {
            loser_tree->InsertStart(nullptr, static_cast<LoserTree<u64>::Source>(i), true);
            ++num_idx[i];
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## U

### `u64`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## V

### `val`

```
    }
    u64 GetRandom(u64 max_val) { return static_cast<u64>(random() % max_val) * random() % max_val; }

```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `vector`

```
protected:
    std::vector<u64> numbers;
    std::vector<u64> num_idx;
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        numbers.clear();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


## W

### `while`

```
    std::vector<u64> merge_res;
    while (loser_tree->TopSource() != LoserTree<u64>::invalid_) {
        auto min_value = loser_tree->TopKey();
```

[↑ Back to docs](loser_tree_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
