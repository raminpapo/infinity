# Keywords Index: obj_stat_accessor_ut.cpp

**Source:** `src/unit_test/storage/persistence/obj_stat_accessor_ut.cpp`
**Total Keywords:** 53

---


## B

### `BaseTest`

```
//
// class ObjectStatMapTest : public BaseTest {};
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## C

### `cached_`

```
//     EXPECT_NE(stat2, std::nullopt);
//     EXPECT_EQ(stat2->cached_, ObjCached::kNotCached);
//     std::optional<ObjStat> stat2_opt = obj_map.Inva...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `class`

```
//
// class ObjectStatMapTest : public BaseTest {};
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `clear`

```
//     EXPECT_EQ(drop_keys[0], "key2");
//     drop_keys.clear();
//     EXPECT_EQ(obj_map.disk_used(), 8);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## D

### `disk_capacity_limit`

```
// TEST_F(ObjectStatMapTest, test1) {
//     size_t disk_capacity_limit = 10;
//     ObjectStatAccessor_ObjectStorage obj_map(disk_capacity_limit);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `disk_used`

```
//     drop_keys.clear();
//     EXPECT_EQ(obj_map.disk_used(), 8);
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `drop_keys`

```
//
//     std::vector<std::string> drop_keys;
//     obj_map.PutNew("key1", ObjStat(4, 1, 0), drop_keys);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `EXPECT_NE`

```
//     std::optional<ObjStat> stat2 = obj_map.GetNoCount("key2");
//     EXPECT_NE(stat2, std::nullopt);
//     EXPECT_EQ(stat2->cached_, ObjCached::k...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
//     std::optional<ObjStat> stat2_opt = obj_map.Invalidate("key2");
//     EXPECT_TRUE(stat2_opt.has_value());
//     stat2 = obj_map.GetNoCount("ke...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## G

### `Get`

```
//
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `GetNoCount`

```
//
//     std::optional<ObjStat> stat2 = obj_map.GetNoCount("key2");
//     EXPECT_NE(stat2, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## H

### `has_value`

```
//     std::optional<ObjStat> stat2_opt = obj_map.Invalidate("key2");
//     EXPECT_TRUE(stat2_opt.has_value());
//     stat2 = obj_map.GetNoCount("ke...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## I

### `Invalidate`

```
//     EXPECT_EQ(stat2->cached_, ObjCached::kNotCached);
//     std::optional<ObjStat> stat2_opt = obj_map.Invalidate("key2");
//     EXPECT_TRUE(stat...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## K

### `key1`

```
//
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `key2`

```
//
//     obj_map.PutNew("key2", ObjStat(4, 1, 0), drop_keys);
//     EXPECT_EQ(drop_keys.size(), 0);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `key3`

```
//
//     obj_map.PutNew("key3", ObjStat(4, 1, 0), drop_keys);
//     EXPECT_EQ(drop_keys.size(), 1);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## N

### `namespace`

```
//
// using namespace infinity;
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `nullopt`

```
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## O

### `ObjCached`

```
//     EXPECT_NE(stat2, std::nullopt);
//     EXPECT_EQ(stat2->cached_, ObjCached::kNotCached);
//     std::optional<ObjStat> stat2_opt = obj_map.Inva...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `ObjStat`

```
//
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `ObjectStatAccessor_ObjectStorage`

```
//     size_t disk_capacity_limit = 10;
//     ObjectStatAccessor_ObjectStorage obj_map(disk_capacity_limit);
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `ObjectStatMapTest`

```
//
// class ObjectStatMapTest : public BaseTest {};
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `obj_map`

```
//     size_t disk_capacity_limit = 10;
//     ObjectStatAccessor_ObjectStorage obj_map(disk_capacity_limit);
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `obj_size_`

```
//     std::optional<ObjStat> stat1 = obj_map.Get("key1");
//     EXPECT_EQ(stat1->obj_size_, 4);
//     EXPECT_EQ(stat1->ref_count_, 1);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `obj_stat`

```

module infinity_core:ut.obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `obj_stat_accessor`

```

module infinity_core:ut.obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `obj_status`

```
import :object_stats;
import :obj_status;
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `object_stats`

```

import :object_stats;
import :obj_status;
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `optional`

```
//
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## P

### `PutNew`

```
//     std::vector<std::string> drop_keys;
//     obj_map.PutNew("key1", ObjStat(4, 1, 0), drop_keys);
//     EXPECT_EQ(drop_keys.size(), 0);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `public`

```
//
// class ObjectStatMapTest : public BaseTest {};
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## R

### `Release`

```
//     EXPECT_EQ(stat1->ref_count_, 1);
//     stat1 = obj_map.Release("key1", drop_keys);
//     EXPECT_EQ(stat1->ref_count_, 0);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `ref_count_`

```
//     EXPECT_EQ(stat1->obj_size_, 4);
//     EXPECT_EQ(stat1->ref_count_, 1);
//     stat1 = obj_map.Release("key1", drop_keys);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## S

### `size`

```
// TEST_F(ObjectStatMapTest, test1) {
//     size_t disk_capacity_limit = 10;
//     ObjectStatAccessor_ObjectStorage obj_map(disk_capacity_limit);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `size_t`

```
// TEST_F(ObjectStatMapTest, test1) {
//     size_t disk_capacity_limit = 10;
//     ObjectStatAccessor_ObjectStorage obj_map(disk_capacity_limit);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `stat1`

```
//
//     std::optional<ObjStat> stat1 = obj_map.Get("key1");
//     EXPECT_EQ(stat1->obj_size_, 4);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `stat2`

```
//
//     std::optional<ObjStat> stat2 = obj_map.GetNoCount("key2");
//     EXPECT_NE(stat2, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `stat2_opt`

```
//     EXPECT_EQ(stat2->cached_, ObjCached::kNotCached);
//     std::optional<ObjStat> stat2_opt = obj_map.Invalidate("key2");
//     EXPECT_TRUE(stat...
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `std`

```
//
//     std::optional<ObjStat> obj_stat = obj_map.Get("key1");
//     EXPECT_EQ(obj_stat, std::nullopt);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `string`

```
//
//     std::vector<std::string> drop_keys;
//     obj_map.PutNew("key1", ObjStat(4, 1, 0), drop_keys);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## T

### `TEST_F`

```
//
// TEST_F(ObjectStatMapTest, test1) {
//     size_t disk_capacity_limit = 10;
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `test1`

```
//
// TEST_F(ObjectStatMapTest, test1) {
//     size_t disk_capacity_limit = 10;
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## U

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)

### `using`

```
//
// using namespace infinity;
//
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


## V

### `vector`

```
//
//     std::vector<std::string> drop_keys;
//     obj_map.PutNew("key1", ObjStat(4, 1, 0), drop_keys);
```

[↑ Back to docs](obj_stat_accessor_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
