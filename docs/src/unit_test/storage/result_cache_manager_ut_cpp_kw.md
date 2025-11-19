# Keywords Index: result_cache_manager_ut.cpp

**Source:** `src/unit_test/storage/result_cache_manager_ut.cpp`
**Total Keywords:** 105

---


## A

### `AddCache`

```
    auto cached_node11 = std::make_unique<MockCachedNode>(key1, output_names1);
    bool success = cache_manager.AddCache(std::move(cached_node1), std...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `auto`

```
        }
        const auto &other = static_cast<const MockCachedNode &>(other_base);
        return key_ == other.key_;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## B

### `block1`

```
        std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kInteger), std::make_unique<DataType>(LogicalType::kFloat)};
  ...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `block2`

```
    auto output_types2 = std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kFloat)};
    auto block2 = std::make_unique<D...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `block3`

```
                                                                std::make_unique<DataType>(LogicalType::kFloat)};
    auto block3 = std::make_unique<D...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `blocks1`

```
    block1->Finalize();
    std::vector<std::unique_ptr<DataBlock>> blocks1;
    blocks1.push_back(std::move(block1));
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `blocks2`

```
    block2->Finalize();
    std::vector<std::unique_ptr<DataBlock>> blocks2;
    blocks2.push_back(std::move(block2));
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `blocks3`

```
    block3->Finalize();
    std::vector<std::unique_ptr<DataBlock>> blocks3;
    blocks3.push_back(std::move(block3));
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `bool`

```

    bool Eq(const CachedNodeBase &other_base) const override {
        if (type() != other_base.type()) {
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## C

### `CachedNodeBase`

```

class MockCachedNode : public CachedNodeBase {
public:
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cache_manager`

```

module infinity_core:ut.result_cache_manager;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node1`

```
    blocks1.push_back(std::move(block1));
    auto cached_node1 = std::make_unique<MockCachedNode>(key1, output_names1);

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node11`

```

    auto cached_node11 = std::make_unique<MockCachedNode>(key1, output_names1);
    bool success = cache_manager.AddCache(std::move(cached_node1), st...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node2`

```
    blocks2.push_back(std::move(block2));
    auto cached_node2 = std::make_unique<MockCachedNode>(key2, output_names2);

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node21`

```

    auto cached_node21 = std::make_unique<MockCachedNode>(key2, output_names2);
    bool success2 = cache_manager.AddCache(std::move(cached_node2), {...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node3`

```
    blocks3.push_back(std::move(block3));
    auto cached_node3 = std::make_unique<MockCachedNode>(key3, output_names3);

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node4`

```
    auto output_names4 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col3"});
    auto cached_node4 = std::make_unique<MockCa...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `cached_node_base`

```
import :physical_operator;
import :cached_node_base;
import :column_binding;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `class`

```

class MockCachedNode : public CachedNodeBase {
public:
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `col1`

```
    std::string key1 = "key1";
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
    auto...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `col2`

```
    std::string key1 = "key1";
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
    auto...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `col3`

```
    std::string key3 = key1;
    auto output_names3 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2", "col3"});
  ...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `column_binding`

```
import :cached_node_base;
import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `column_map_`

```
    EXPECT_TRUE(res11.has_value());
    EXPECT_EQ(res11->column_map_.size(), 2);
    EXPECT_EQ(res11->column_map_[0], 0);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `const`

```

    u64 Hash() const override {
        u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## D

### `DataBlock`

```
        std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kInteger), std::make_unique<DataType>(LogicalType::kFloat)};
  ...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `DataType`

```
    auto output_types1 =
        std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kInteger), std::make_unique<DataType>(...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    EXPECT_TRUE(res11.has_value());
    EXPECT_EQ(res11->column_map_.size(), 2);
    EXPECT_EQ(res11->column_map_[0], 0);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    auto res1 = cache_manager.GetCache(*cached_node1);
    EXPECT_FALSE(res1.has_value());

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    bool success = cache_manager.AddCache(std::move(cached_node1), std::move(blocks1));
    EXPECT_TRUE(success);
    auto res11 = cache_manager.GetCa...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## F

### `Finalize`

```
    block1->Init(output_types1, 1);
    block1->Finalize();
    std::vector<std::unique_ptr<DataBlock>> blocks1;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `false`

```
        if (type() != other_base.type()) {
            return false;
        }
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## G

### `GetCache`

```

    auto res1 = cache_manager.GetCache(*cached_node1);
    EXPECT_FALSE(res1.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## H

### `Hash`

```

    u64 Hash() const override {
        u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `has_value`

```
    auto res1 = cache_manager.GetCache(*cached_node1);
    EXPECT_FALSE(res1.has_value());

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `hash`

```
        u64 h = CachedNodeBase::Hash();
        h ^= std::hash<std::string>{}(key_);
        return h;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## I

### `Init`

```
    auto block1 = std::make_unique<DataBlock>();
    block1->Init(output_types1, 1);
    block1->Finalize();
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `import`

```

import :result_cache_manager;
import :logical_node;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.result_cache_manager;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.result_cache_manager;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## K

### `key`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `key1`

```

    std::string key1 = "key1";
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `key2`

```

    std::string key2 = key1;
    auto output_names2 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col2"});
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `key3`

```

    std::string key3 = key1;
    auto output_names3 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2", "col3"});
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `key4`

```

    std::string key4 = key1;
    auto output_names4 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col3"});
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `key_`

```
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, output_na...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## L

### `LogicalNodeType`

```
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, output_na...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `LogicalType`

```
    auto output_types1 =
        std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kInteger), std::make_unique<DataType>(...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `logical_node`

```
import :result_cache_manager;
import :logical_node;
import :physical_operator;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :physical_operator_type;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## M

### `MockCachedNode`

```

class MockCachedNode : public CachedNodeBase {
public:
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `make_shared`

```
    std::string key1 = "key1";
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
    auto...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `make_unique`

```
    auto output_types1 =
        std::vector<std::shared_ptr<DataType>>{std::make_unique<DataType>(LogicalType::kInteger), std::make_unique<DataType>(...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `move`

```
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, output_na...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## O

### `operator_state`

```
import :query_context;
import :operator_state;
import :data_block;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `other`

```

    bool Eq(const CachedNodeBase &other_base) const override {
        if (type() != other_base.type()) {
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `other_base`

```

    bool Eq(const CachedNodeBase &other_base) const override {
        if (type() != other_base.type()) {
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_names`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_names1`

```
    std::string key1 = "key1";
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
    auto...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_names2`

```
    std::string key2 = key1;
    auto output_names2 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col2"});
    auto output_ty...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_names3`

```
    std::string key3 = key1;
    auto output_names3 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2", "col3"});
  ...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_names4`

```
    std::string key4 = key1;
    auto output_names4 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col3"});
    auto cached_no...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_types1`

```
    auto output_names1 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2"});
    auto output_types1 =
        std::v...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_types2`

```
    auto output_names2 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col2"});
    auto output_types2 = std::vector<std::share...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `output_types3`

```
    auto output_names3 = std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col1", "col2", "col3"});
    auto output_types3 = std::v...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `override`

```

    u64 Hash() const override {
        u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## P

### `physical_operator`

```
import :logical_node;
import :physical_operator;
import :cached_node_base;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `physical_operator_type`

```
import :logical_node_type;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `private`

```

private:
    std::string key_;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `public`

```

class MockCachedNode : public CachedNodeBase {
public:
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `push_back`

```
    std::vector<std::unique_ptr<DataBlock>> blocks1;
    blocks1.push_back(std::move(block1));
    auto cached_node1 = std::make_unique<MockCachedNode...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## Q

### `query_context`

```
import :physical_operator_type;
import :query_context;
import :operator_state;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## R

### `ResultCacheManager`

```

TEST(ResultCacheManagerTest, test1) {
    ResultCacheManager cache_manager(100);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `ResultCacheManagerTest`

```

TEST(ResultCacheManagerTest, test1) {
    ResultCacheManager cache_manager(100);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `res1`

```

    auto res1 = cache_manager.GetCache(*cached_node1);
    EXPECT_FALSE(res1.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `res11`

```
    EXPECT_TRUE(success);
    auto res11 = cache_manager.GetCache(*cached_node11);
    EXPECT_TRUE(res11.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `res2`

```

    auto res2 = cache_manager.GetCache(*cached_node2);
    EXPECT_TRUE(res2.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `res3`

```

    auto res3 = cache_manager.GetCache(*cached_node3);
    EXPECT_FALSE(res3.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `res4`

```
    EXPECT_FALSE(success3);
    auto res4 = cache_manager.GetCache(*cached_node4);
    EXPECT_TRUE(res4.has_value());
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `result_cache_manager`

```

module infinity_core:ut.result_cache_manager;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `return`

```
        h ^= std::hash<std::string>{}(key_);
        return h;
    }
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## S

### `shared_ptr`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `size`

```
    EXPECT_TRUE(res11.has_value());
    EXPECT_EQ(res11->column_map_.size(), 2);
    EXPECT_EQ(res11->column_map_[0], 0);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `static_cast`

```
        }
        const auto &other = static_cast<const MockCachedNode &>(other_base);
        return key_ == other.key_;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `std`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `string`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `success`

```
    auto cached_node11 = std::make_unique<MockCachedNode>(key1, output_names1);
    bool success = cache_manager.AddCache(std::move(cached_node1), std...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `success2`

```
    auto cached_node21 = std::make_unique<MockCachedNode>(key2, output_names2);
    bool success2 = cache_manager.AddCache(std::move(cached_node2), {}...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `success3`

```
    EXPECT_FALSE(res3.has_value());
    bool success3 = cache_manager.AddCache(std::move(cached_node3), std::move(blocks3));
    EXPECT_FALSE(success3...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## T

### `TEST`

```

TEST(ResultCacheManagerTest, test1) {
    ResultCacheManager cache_manager(100);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `test1`

```

TEST(ResultCacheManagerTest, test1) {
    ResultCacheManager cache_manager(100);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `test2`

```

TEST(ResultCacheManagerTest, test2) {
    ResultCacheManager cache_manager(2);
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `type`

```
import :column_binding;
import :logical_node_type;
import :physical_operator_type;
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## U

### `u64`

```

    u64 Hash() const override {
        u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `unique_ptr`

```
    block1->Finalize();
    std::vector<std::unique_ptr<DataBlock>> blocks1;
    blocks1.push_back(std::move(block1));
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


## V

### `vector`

```
public:
    MockCachedNode(std::string key, std::shared_ptr<std::vector<std::string>> output_names)
        : CachedNodeBase(LogicalNodeType::kMock, o...
```

[↑ Back to docs](result_cache_manager_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
