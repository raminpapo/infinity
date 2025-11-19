# Keywords Index: test_rcu_multimap_ut.cpp

**Source:** `src/unit_test/storage/common/test_rcu_multimap_ut.cpp`
**Total Keywords:** 500

---


## A

### `AND`

```

    std::cout << "\n=== MEMORY AND GC PERFORMANCE BENCHMARK (100K operations) ===" << std::endl;
    std::cout << "Operations: " << num_operations <<...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ASSERT_NE`

```
    auto value1_ptr = map.Get("key1");
    ASSERT_NE(value1_ptr, nullptr);
    EXPECT_EQ(*value1_ptr, 30); // Should be the replaced value
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Access`

```

    // Access key1 to update its access time
    map.Get("key1", true);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Allow`

```
    // RcuMap should be faster for read-heavy workloads
    EXPECT_LT(rcu_time, lock_time * 1.2); // Allow 20% margin for variance
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `able`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `absolute`

```
                    if (op_dist(gen) < read_ratio) {
                        // Read operation - use GetReadOnly for absolute maximum performance
    ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `access`

```

    // Verify remaining data is still accessible
    auto values = map.Get("key2");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `accessed`

```
    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `accessible`

```

    // Verify remaining data is still accessible
    auto values = map.Get("key2");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `accumulate`

```

    // Insert multiple values for the same key (should replace, not accumulate)
    map.Insert(42, 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `accumulates`

```

    // Test that Map replaces values while MultiMap accumulates them
    map.Insert("test_key", 10);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `actual_values`

```
        EXPECT_EQ(values.size(), expected.size());
        std::vector<i32> actual_values = values;
        std::sort(actual_values.begin(), actual_va...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `additional`

```
                        auto rapid_values = map.Get(rapid_key, true);
                        total_gets.fetch_add(1); // Count these additional gets
...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `after`

```

    // Verify map is still functional after delete operations
    auto final_values = map.Get("test_key");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `alias`

```

    // Test lowercase insert alias
    map.insert("test_key", 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `all`

```

    std::vector<i32> all_values;
    map.GetAllValuesWithRef(all_values);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `all_values`

```

    std::vector<i32> all_values;
    map.GetAllValuesWithRef(all_values);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `allow`

```

                // Occasionally yield to allow other threads to run
                // Previous frequency (slower): every 100 operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `always`

```

    // The key insight is that Get always works regardless of RCU state
    auto final_values = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `applications`

```
    std::cout << "- RcuMap has higher memory overhead but better read scalability" << std::endl;
    std::cout << "- Choose RcuMap for inverted indexe...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `atomic`

```

    std::atomic<i32> total_insertions{0};
    std::atomic<i32> total_reads{0};
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `auto`

```
    // Test Get
    auto values1 = map.Get("key1");
    EXPECT_EQ(values1.size(), 2);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `BENCHMARK`

```

    std::cout << "\n=== READ-HEAVY WORKLOAD BENCHMARK (90% reads, 10% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Op...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Balanced`

```
    std::vector<std::tuple<std::string, double, i32, i32>> scenarios = {{"Read-Heavy (95% reads)", 0.95, 8, 5000},
                                   ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `BaseTest`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Basic`

```

TEST_F(RcuMultiMapTest, TestBasicInsertAndGet) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Benchmark`

```

class RcuMapBenchmarkTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `BenchmarkResult`

```

    struct BenchmarkResult {
        std::string scenario;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Both`

```

    // Both should find the same number of keys in range, but Map guarantees unique keys
    EXPECT_EQ(map_count, map_range_result.size());
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `base`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `basic`

```

    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `begin`

```
        std::vector<i32> actual_values = values;
        std::sort(actual_values.begin(), actual_values.end());
        std::vector<i32> sorted_expect...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `behave`

```

    // Test GetWithRcuTime (should behave similarly to Get but with RCU semantics)
    auto values1 = map.GetWithRcuTime("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `behavior`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `benchmark`

```

    // Quick benchmark for different scenarios with increased data
    std::vector<std::tuple<std::string, double, i32, i32>> scenarios = {{"Read-Hea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `better`

```

    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `bit`

```

            // Wait a bit to let some data be inserted
            // Previous delay (slower): 10ms
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `bool`

```
    std::atomic<i32> total_reads{0};
    std::atomic<bool> start_flag{false};

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `both`

```

    // Data should be accessible via Get (searches both dirty and read maps)
    auto values1 = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `briefly`

```

    // Sleep briefly to create time difference
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## C

### `COMPREHENSIVE`

```
TEST_F(RcuMapBenchmarkTest, ComprehensiveBenchmarkSummary) {
    std::cout << "\n=== COMPREHENSIVE BENCHMARK SUMMARY ===" << std::endl;
    std::cout ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CONCLUSIONS`

```
    std::cout << std::endl;
    std::cout << "CONCLUSIONS:" << std::endl;
    std::cout << "- RcuMap excels in read-heavy workloads due to lock-free r...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CONTENTION`

```

    std::cout << "\n=== HIGH CONTENTION WORKLOAD BENCHMARK (80% reads, 20% writes, moderate key space) ===" << std::endl;
    std::cout << "Threads: ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Can`

```
    EXPECT_GT(final_accessible_keys, 0);
    EXPECT_LE(final_accessible_keys, key_range); // Can't exceed key range for Map
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Check`

```
    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CheckExpired`

```
    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CheckGc`

```
        u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_epoch()).count();
       ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `CheckSwapInLock`

```

                // Force frequent access to trigger CheckSwapInLock
                if (i % 10 == 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Choose`

```
    std::cout << "- RcuMap has higher memory overhead but better read scalability" << std::endl;
    std::cout << "- Choose RcuMap for inverted indexe...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ComprehensiveBenchmarkSummary`

```

TEST_F(RcuMapBenchmarkTest, ComprehensiveBenchmarkSummary) {
    std::cout << "\n=== COMPREHENSIVE BENCHMARK SUMMARY ===" << std::endl;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Contention`

```

TEST_F(RcuMapBenchmarkTest, HighContentionWorkload) {
    const i32 num_threads = 16;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Count`

```
                        auto rapid_values = map.Get(rapid_key, true);
                        total_gets.fetch_add(1); // Count these additional gets
...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Create`

```

    // Create writer threads
    for (i32 t = 0; t < num_threads / 2; ++t) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `cache`

```

    // Create threads that will trigger RCU swaps through cache misses
    for (i32 t = 0; t < num_threads; ++t) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `can`

```

    // Insert values only for keys 0-4 (so we can test deletion more reliably)
    for (i32 i = 0; i < num_operations; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `characteristics`

```
    std::cout << "\n=== COMPREHENSIVE BENCHMARK SUMMARY ===" << std::endl;
    std::cout << "This test provides a summary of RcuMap vs MapWithLock per...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `check`

```

    // Test checkGc alias
    map.checkGc(current_time - 1000); // GC entries older than 1 second
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `checks`

```

    // Basic sanity checks
    for (const auto &result : results) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `chrono`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `class`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `cleanup`

```

                // No cleanup needed for POD types

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `collection`

```

    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_cl...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `comparable`

```

    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `complete`

```

    // Wait for all threads to complete
    for (auto &thread : threads) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `completed`

```

    // Verify that all operations completed
    EXPECT_EQ(total_insertions.load(), (num_threads / 2) * operations_per_thread);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `complex`

```

    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `consistency`

```

    // Verify final state consistency
    i32 final_unique_keys = 0;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `consistent`

```

    // Sort pairs by key for consistent testing
    std::sort(pairs.begin(), pairs.end(), [](const auto &a, const auto &b) { return a.first < b.first...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `const`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `contention`

```
    const i32 operations_per_thread = 2000; // Increased operations
    const i32 key_range = 1000;             // Moderate key space for contention
 ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `count`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `counting`

```
                // No verification needed for POD types
                // Values are now stored directly, no reference counting

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `counts`

```

    // Verify operation counts
    EXPECT_EQ(total_insertions.load(), (num_threads / 3) * operations_per_thread);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `cout`

```
    // Pre-populate both maps with substantial data (50K records)
    std::cout << "Pre-populating maps with " << (key_range / 2) << " records..." << ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `crash`

```

    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_cl...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `create`

```

    // Sleep briefly to create time difference
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `current_time`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## D

### `Data`

```

    // Data should be accessible via Get (searches both dirty and read maps)
    auto values1 = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Delete`

```

TEST_F(RcuMultiMapTest, TestDelete) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `data`

```

    // Delete specific value (this should work since data is in dirty_map)
    map.Delete("key1", 10);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `datasets`

```

        // Progress indicator for large datasets
        if (i % 10000 == 0 && i > 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `default`

```
public:
    RcuMultiMapTest() = default;
    ~RcuMultiMapTest() = default;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `delay`

```
            // Wait a bit to let some data be inserted
            // Previous delay (slower): 10ms
            // Faster delay:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `delete`

```

    // Test lowercase delete alias
    map.delete_key("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `delete_key`

```
    // Test lowercase delete alias
    map.delete_key("key1");
    auto values3 = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `deletion`

```

    // Insert values only for keys 0-4 (so we can test deletion more reliably)
    for (i32 i = 0; i < num_operations; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `depends`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `details`

```
    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `difference`

```

    // Sleep briefly to create time difference
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `differences`

```

    // Test range behavior differences
    map.Insert("key1", 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `different`

```

    // Quick benchmark for different scenarios with increased data
    std::vector<std::tuple<std::string, double, i32, i32>> scenarios = {{"Read-Hea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `directly`

```
                // No verification needed for POD types
                // Values are now stored directly, no reference counting

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `dirty`

```

    // Delete specific value (this should work since data is in dirty_map)
    map.Delete("key1", 10);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `dirty_map`

```

    // Delete specific value (this should work since data is in dirty_map)
    map.Delete("key1", 10);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `doesn`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `don`

```

    // Test that delete operations don't crash and maintain map integrity
    map.Insert("test_key", 42);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `done`

```

    // Verify that significant work was done
    EXPECT_GT(total_operations.load(), num_threads * 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `double`

```
    template <typename Func>
    double MeasureTime(Func &&func) {
        auto start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `due`

```

    // Test delete operations (may or may not be immediately visible due to RCU)
    map.Delete("test_key", 42);    // Delete specific value
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `duration`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `duration_cast`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `during`

```

                // Verify data integrity during RCU operations
                for (auto val : values) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EXPECT_EQ(values.size(), expected.size());
        s...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    auto opt_value3 = map.GetValue("key3");
    EXPECT_FALSE(opt_value3.has_value());

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_GE`

```
    // This test mainly ensures the method doesn't crash
    EXPECT_GE(expired_keys.size(), 0);
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_GT`

```
    // Test size
    EXPECT_GT(map.size(), 0);
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_LE`

```
    EXPECT_GT(final_total_values, 0);
    EXPECT_LE(final_total_values, total_insertions.load());
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_LT`

```
    // RcuMap should be faster for read-heavy workloads
    EXPECT_LT(rcu_time, lock_time * 1.2); // Allow 20% margin for variance
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    auto opt_value1 = map.GetValue("key1");
    EXPECT_TRUE(opt_value1.has_value());
    EXPECT_EQ(opt_value1.value(), 30);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `each`

```

    // Insert values (each key gets one value due to Map semantics)
    for (i32 i = 0; i < num_operations; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `else`

```
                    // No cleanup needed for POD types
                } else { // 30% inserts
                    i64 value = t * operations_per_thre...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `emplace`

```
    for (i32 t = 0; t < num_threads / 2; ++t) {
        threads.emplace_back([&, t]() {
            // Wait for start signal
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `emplace_back`

```
    for (i32 t = 0; t < num_threads / 2; ++t) {
        threads.emplace_back([&, t]() {
            // Wait for start signal
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `empty`

```

    // Test operations on empty map
    auto values = map.Get("nonexistent");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `end`

```
        std::vector<i32> actual_values = values;
        std::sort(actual_values.begin(), actual_values.end());
        std::vector<i32> sorted_expect...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `endl`

```
    // Pre-populate both maps with substantial data (50K records)
    std::cout << "Pre-populating maps with " << (key_range / 2) << " records..." << ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `enforce`

```
    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ensure`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ensures`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `entire`

```

    // Delete entire key (this should work since data is in dirty_map)
    map.Delete("key2");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `entries`

```

    // Delete some entries
    map.Delete("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `entry`

```

    EXPECT_EQ(map.size(), 1); // Should only have one entry
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `every`

```
                // Occasionally yield to allow other threads to run
                // Previous frequency (slower): every 100 operations
             ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `exact`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `exceed`

```
    EXPECT_GT(final_accessible_keys, 0);
    EXPECT_LE(final_accessible_keys, key_range); // Can't exceed key range for Map
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `excels`

```
    std::cout << "CONCLUSIONS:" << std::endl;
    std::cout << "- RcuMap excels in read-heavy workloads due to lock-free reads" << std::endl;
    std:...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `execution`

```

    const i32 num_operations = 50; // Moderate number for fast execution

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `exist`

```

    // Test non-existent key
    auto values3 = map.Get("key3");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `existent`

```

    // Test non-existent key
    auto values3 = map.Get("key3");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `expectation`

```
    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `expected`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `expected_values`

```

    std::vector<i32> expected_values;
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `expired`

```

    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `expired_keys`

```

    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## F

### `Faster`

```

    // Faster parameters:
    const i32 num_threads = 4;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Final`

```
    // Test final sizes (MapWithLock doesn't have size() method)
    std::cout << "Final map sizes - RcuMap: " << rcu_map.size() << std::endl;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `First`

```

            // First, insert some data
            // Previous count (slower): 50
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `For`

```

                // Force frequent access to trigger CheckSwapInLock
                if (i % 10 == 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Force`

```

                // Force frequent access to trigger CheckSwapInLock
                if (i % 10 == 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Func`

```

TEST_F(RcuMultiMapTest, TestDeleteFunctionality) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `false`

```
    std::atomic<i32> total_reads{0};
    std::atomic<bool> start_flag{false};

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `fast`

```

    const i32 num_operations = 50; // Moderate number for fast execution

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `faster`

```

    // RcuMap should be faster for read-heavy workloads
    EXPECT_LT(rcu_time, lock_time * 1.2); // Allow 20% margin for variance
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `fetch_add`

```
                map.Insert(key, value);
                total_insertions.fetch_add(1);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final`

```
    // Verify map is still functional after delete operations
    auto final_values = map.Get("test_key");
    auto other_values = map.Get("other_key"...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final_accessible_keys`

```
    // Verify that we can still read data after all threads complete
    i32 final_accessible_keys = 0;
    for (i32 key = 0; key < key_range; ++key) ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final_total_values`

```
    // Verify that we can still read data after all threads complete
    i32 final_total_values = 0;
    for (i32 key = 0; key < key_range; ++key) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final_unique_keys`

```
    // Verify final state consistency
    i32 final_unique_keys = 0;
    i32 final_total_values = 0;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final_value_ptr`

```
    // The key insight is that Get always works regardless of RCU state
    auto final_value_ptr = map.Get("key1");
    ASSERT_NE(final_value_ptr, nul...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `final_values`

```
    // Verify map is still functional after delete operations
    auto final_values = map.Get("test_key");
    auto other_values = map.Get("other_key"...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `find`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `first`

```
    // Sort pairs by key for consistent testing
    std::sort(pairs.begin(), pairs.end(), [](const auto &a, const auto &b) { return a.first < b.first;...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `fixed`

```
    for (const auto &result : results) {
        std::cout << "| " << std::left << std::setw(20) << result.scenario << " | " << std::right << std::set...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `force`

```
    const i32 operations_per_thread = 200;
    const i32 key_range = 10; // Small key range to force frequent access

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `found`

```
                        i32 value;
                        bool found = lock_map.Get(key, value);
                        (void)found; // Suppress unu...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `free`

```
    std::cout << "CONCLUSIONS:" << std::endl;
    std::cout << "- RcuMap excels in read-heavy workloads due to lock-free reads" << std::endl;
    std:...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `frequency`

```
                // Occasionally yield to allow other threads to run
                // Previous frequency (slower): every 100 operations
             ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `frequent`

```
    const i32 operations_per_thread = 200;
    const i32 key_range = 10; // Small key range to force frequent access

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `full`

```
                    std::mt19937 gen(rd() + t);
                    std::uniform_int_distribution<i32> key_dist(0, 99999); // Use full 100K range
    ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `func`

```
protected:
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `function`

```
protected:
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `functional`

```

    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `functionality`

```

    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `further`

```
    } else {
        std::cout << "⚠️  RcuMap still slower, may need further optimization" << std::endl;
    }
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## G

### `GenerateKeys`

```
    // Helper to generate random keys
    std::vector<std::string> GenerateKeys(i32 count, i32 key_range) {
        std::vector<std::string> keys;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Get`

```

TEST_F(RcuMultiMapTest, TestBasicInsertAndGet) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetAllKeyValuePairs`

```

TEST_F(RcuMapTest, TestGetAllKeyValuePairs) {
    RcuMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetAllValuesWithRef`

```

TEST_F(RcuMultiMapTest, TestGetAllValuesWithRef) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetOrAdd`

```
        i32 temp_value;
        lock_map.GetOrAdd(key, temp_value, i * 10);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetReadOnly`

```
    std::cout << "Threads: " << num_threads << ", Operations per thread: " << operations_per_thread << std::endl;
    std::cout << "Note: Using GetRea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetValue`

```

    // Test GetValue (returns Optional)
    auto opt_value1 = map.GetValue("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `GetWithRcuTime`

```

TEST_F(RcuMultiMapTest, TestGetWithRcuTime) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `garbage`

```

    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_cl...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `gc_time`

```
    // Test GC performance
    auto gc_time = MeasureTime([&]() {
        u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `gen`

```
            std::random_device rd;
            std::mt19937 gen(rd() + t);
            std::uniform_int_distribution<i32> key_dist(0, key_range - 1);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `generate`

```

    // Helper to generate random keys
    std::vector<std::string> GenerateKeys(i32 count, i32 key_range) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `get`

```

    // Test lowercase get alias
    auto values = map.get("test_key");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `gets`

```

    std::atomic<i32> total_gets{0};
    std::atomic<bool> start_flag{false};
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `goes`

```

    // Insert data (goes to dirty_map)
    map.Insert("key1", 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `guarantees`

```

    // Both should find the same number of keys in range, but Map guarantees unique keys
    EXPECT_EQ(map_count, map_range_result.size());
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## H

### `HEAVY`

```

    std::cout << "\n=== READ-HEAVY WORKLOAD BENCHMARK (90% reads, 10% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Op...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `HIGH`

```

    std::cout << "\n=== HIGH CONTENTION WORKLOAD BENCHMARK (80% reads, 20% writes, moderate key space) ===" << std::endl;
    std::cout << "Threads: ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Heavy`

```

TEST_F(RcuMapBenchmarkTest, ReadHeavyWorkload) {
    const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Helper`

```
protected:
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `High`

```

TEST_F(RcuMultiMapTest, TestHighVolumeMultiThreading) {
    RcuMultiMap<i64, i64> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `HighContentionWorkload`

```

TEST_F(RcuMapBenchmarkTest, HighContentionWorkload) {
    const i32 num_threads = 16;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `has`

```

    // Insert some values (Map has unique keys)
    map.Insert("key1", 10);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `has_value`

```
    auto opt_value1 = map.GetValue("key1");
    EXPECT_TRUE(opt_value1.has_value());
    EXPECT_EQ(opt_value1.value(), 30);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `have`

```

    // Test GetWithRcuTime (should behave similarly to Get but with RCU semantics)
    auto values1 = map.GetWithRcuTime("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `heavy`

```

    // RcuMap should be faster for read-heavy workloads
    EXPECT_LT(rcu_time, lock_time * 1.2); // Allow 20% margin for variance
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `here`

```
    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `high_resolution_clock`

```
    double MeasureTime(Func &&func) {
        auto start = std::chrono::high_resolution_clock::now();
        func();
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `higher`

```
    std::cout << "- MapWithLock may perform better in write-heavy scenarios" << std::endl;
    std::cout << "- RcuMap has higher memory overhead but b...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Increased`

```
    const i32 num_threads = 8;
    const i32 operations_per_thread = 5000; // Increased for more data
    const i32 key_range = 100000;           // 1...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Insert`

```

TEST_F(RcuMultiMapTest, TestBasicInsertAndGet) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `i32`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `i64`

```
TEST_F(RcuMultiMapTest, TestHighVolumeMultiThreading) {
    RcuMultiMap<i64, i64> map;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `immediately`

```

    // Test delete operations (may or may not be immediately visible due to RCU)
    map.Delete("test_key", 42);    // Delete specific value
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `implementation`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `increase`

```
                if (i % 10 == 0) {
                    // Access multiple keys rapidly to increase miss_time
                    for (i32 j = 0; j < 5...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `increased`

```

    // Quick benchmark for different scenarios with increased data
    std::vector<std::tuple<std::string, double, i32, i32>> scenarios = {{"Read-Hea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `indexes`

```
    std::cout << "- RcuMap has higher memory overhead but better read scalability" << std::endl;
    std::cout << "- Choose RcuMap for inverted indexe...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `indicator`

```

        // Progress indicator for large datasets
        if (i % 10000 == 0 && i > 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_rcu_multimap;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_rcu_multimap;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `initial`

```

    // Verify initial state
    auto initial_values = map.Get("test_key");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `initial_values`

```
    // Verify initial state
    auto initial_values = map.Get("test_key");
    EXPECT_GE(initial_values.size(), 1);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `insert`

```

    // Test lowercase insert alias
    map.insert("test_key", 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `inserted`

```
    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
    i32 t...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `insertion`

```

    std::atomic<i32> total_insertions{0};
    std::atomic<i32> total_reads{0};
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `inserts`

```
                    // No cleanup needed for POD types
                } else { // 30% inserts
                    i64 value = t * operations_per_thre...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `insight`

```

    // The key insight is that Get always works regardless of RCU state
    auto final_values = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `int`

```

    // Test that delete operations don't crash and maintain map integrity
    map.Insert("test_key", 42);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `int_map`

```
    // Test with pointer to int
    RcuMultiMap<std::string, i32> int_map;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `integer`

```

    // Insert values with integer keys
    map.Insert(1, 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `integrity`

```

    // Test that delete operations don't crash and maintain map integrity
    map.Insert("test_key", 42);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `interleaving`

```

                // Occasional yield to promote thread interleaving
                // Previous frequency (slower): every 100 operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `inverted`

```
    std::cout << "- RcuMap has higher memory overhead but better read scalability" << std::endl;
    std::cout << "- Choose RcuMap for inverted indexe...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `its`

```

    // Access key1 to update its access time
    map.Get("key1", true);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## J

### `Just`

```
    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
    i32 t...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Key`

```

TEST_F(RcuMultiMapTest, TestMultipleValuesPerKey) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key`

```
    // Insert some values
    map.Insert("key1", 10);
    map.Insert("key2", 20);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key1`

```
    // Insert some values
    map.Insert("key1", 10);
    map.Insert("key2", 20);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key2`

```
    map.Insert("key1", 10);
    map.Insert("key2", 20);
    map.Insert("key1", 30); // Multiple values for same key
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key3`

```
    // Test non-existent key
    auto values3 = map.Get("key3");
    EXPECT_EQ(values3.size(), 0);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key_`

```
    map.Insert("new_key", 200);
    auto new_key_values = map.Get("new_key");
    EXPECT_GE(new_key_values.size(), 1);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key_dist`

```
            std::mt19937 gen(rd() + t);
            std::uniform_int_distribution<i32> key_dist(0, key_range - 1);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `key_range`

```
    // const i32 operations_per_thread = 1000;
    // const i32 key_range = 100;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `keys`

```

    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Let`

```

    // Let threads run for a specific duration
    // Previous duration (slower): std::chrono::seconds(2)
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `large`

```

        // Progress indicator for large datasets
        if (i % 10000 == 0 && i > 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `last`

```
    std::vector<std::string> expired_keys;
    map.CheckExpired(current_time + 1000, expired_keys); // Check for entries not accessed in last second

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `least`

```
    // Verify that significant work was done
    // Should be at least the base operations, possibly more due to rapid access
    EXPECT_GE(total_gets...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `left`

```
    for (const auto &result : results) {
        std::cout << "| " << std::left << std::setw(20) << result.scenario << " | " << std::right << std::set...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `let`

```

TEST_F(RcuMultiMapTest, TestDelete) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `load`

```
            // Wait for start signal
            while (!start_flag.load()) {
                std::this_thread::yield();
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `local_operations`

```

            i32 local_operations = 0;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `lock`

```
import :rcu_multimap;
import :map_with_lock;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `lock_insert_time`

```
    std::cout << "Testing MapWithLock insertion performance..." << std::endl;
    auto lock_insert_time = MeasureTime([&]() {
        std::random_devi...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `lock_map`

```
    RcuMap<std::string, i32> rcu_map;
    MapWithLock<std::string, i32> lock_map;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `lock_time`

```
    // Benchmark MapWithLock
    auto lock_time = MeasureTime([&]() {
        std::atomic<bool> start_flag{false};
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `lowercase`

```

    // Test lowercase insert alias
    map.insert("test_key", 100);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## M

### `MEMORY`

```

    std::cout << "\n=== MEMORY AND GC PERFORMANCE BENCHMARK (100K operations) ===" << std::endl;
    std::cout << "Operations: " << num_operations <<...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Map`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `MapWithLock`

```
    RcuMap<std::string, i32> rcu_map;
    MapWithLock<std::string, i32> lock_map;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `MeasureTime`

```
    template <typename Func>
    double MeasureTime(Func &&func) {
        auto start = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `MemoryAndGcPerformance`

```

TEST_F(RcuMapBenchmarkTest, MemoryAndGcPerformance) {
    const i32 num_operations = 100000; // 100K operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Moderate`

```

    const i32 num_operations = 50; // Moderate number for fast execution

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `MultiMap`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Multiple`

```
    map.Insert("key2", 20);
    map.Insert("key1", 30); // Multiple values for same key

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `mainly`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `maintain`

```

    // Test that delete operations don't crash and maintain map integrity
    map.Insert("test_key", 42);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `many`

```

            // Then perform many reads to trigger cache misses and swaps
            for (i32 i = 0; i < operations_per_thread; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `map`

```

module infinity_core:ut.test_rcu_multimap;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `map_count`

```

    u32 map_count = map.range("key1", "key3", map_range_result);
    u32 multimap_count = multimap.range("key1", "key3", multimap_range_result);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `map_range_result`

```

    std::vector<i32> map_range_result;
    std::vector<i32> multimap_range_result;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `map_value_ptr`

```
    // Map should have only the last value
    auto map_value_ptr = map.Get("test_key");
    ASSERT_NE(map_value_ptr, nullptr);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `map_with_lock`

```
import :rcu_multimap;
import :map_with_lock;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `maps`

```

    // Data should be accessible via Get (searches both dirty and read maps)
    auto values1 = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `margin`

```
    // RcuMap should be faster for read-heavy workloads
    EXPECT_LT(rcu_time, lock_time * 1.2); // Allow 20% margin for variance
}
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `maximize`

```
    std::cout << "Threads: " << num_threads << ", Operations per thread: " << operations_per_thread << std::endl;
    std::cout << "Note: Using GetRea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `maximum`

```
                    if (op_dist(gen) < read_ratio) {
                        // Read operation - use GetReadOnly for absolute maximum performance
    ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `measure`

```
protected:
    // Helper function to measure execution time
    template <typename Func>
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `memory`

```
    std::cout << "- MapWithLock may perform better in write-heavy scenarios" << std::endl;
    std::cout << "- RcuMap has higher memory overhead but b...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `method`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `microseconds`

```
        auto end = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - star...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `might`

```

    // For write-heavy workloads, performance should be comparable or MapWithLock might be better
    // We don't enforce a specific expectation here...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `milliseconds`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `min`

```
    i64 final_total_values = 0;
    for (i64 key = 0; key < std::min(key_range, 100); ++key) {
        auto values = map.Get(key);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `miss_time`

```
                if (i % 10 == 0) {
                    // Access multiple keys rapidly to increase miss_time
                    for (i32 j = 0; j < 5...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `misses`

```

    // Create threads that will trigger RCU swaps through cache misses
    for (i32 t = 0; t < num_threads; ++t) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `mixed`

```

    // Create mixed workload threads (insert + read)
    for (i32 t = 0; t < num_threads; ++t) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `moderate`

```

    std::cout << "\n=== HIGH CONTENTION WORKLOAD BENCHMARK (80% reads, 20% writes, moderate key space) ===" << std::endl;
    std::cout << "Threads: ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `more`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `mt19937`

```
            std::random_device rd;
            std::mt19937 gen(rd() + t);
            std::uniform_int_distribution<i32> key_dist(0, key_range - 1);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `multimap`

```

module infinity_core:ut.test_rcu_multimap;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `multimap_count`

```
    u32 map_count = map.range("key1", "key3", map_range_result);
    u32 multimap_count = multimap.range("key1", "key3", multimap_range_result);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `multimap_range_result`

```
    std::vector<i32> map_range_result;
    std::vector<i32> multimap_range_result;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `multimap_values`

```
    // MultiMap should have all values
    auto multimap_values = multimap.Get("test_key");
    EXPECT_EQ(multimap_values.size(), 3);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `multiple`

```

    // Insert multiple values for the same key
    for (i32 i = 0; i < 10; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## N

### `Note`

```
    std::cout << "Threads: " << num_threads << ", Operations per thread: " << operations_per_thread << std::endl;
    std::cout << "Note: Using GetRea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `need`

```

                // No cleanup needed for POD types

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `needed`

```

                // No cleanup needed for POD types

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `new_key`

```
    // Test that we can still insert after delete
    map.Insert("new_key", 200);
    auto new_key_values = map.Get("new_key");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `new_key_values`

```
    map.Insert("new_key", 200);
    auto new_key_values = map.Get("new_key");
    EXPECT_GE(new_key_values.size(), 1);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `non`

```

    // Test non-existent key
    auto values3 = map.Get("key3");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `nonexistent`

```
    // Test operations on empty map
    auto values = map.Get("nonexistent");
    EXPECT_EQ(values.size(), 0);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `nonexistent_key`

```
    map.Delete("test_key", 42);    // Delete specific value
    map.Delete("nonexistent_key"); // Delete non-existent key (should not crash)

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `now`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `nullptr`

```
    auto value1_ptr = map.Get("key1");
    ASSERT_NE(value1_ptr, nullptr);
    EXPECT_EQ(*value1_ptr, 30); // Should be the replaced value
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `num_operations`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `num_threads`

```
    // Previous parameters (slower):
    // const i32 num_threads = 8;
    // const i32 operations_per_thread = 1000;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `number`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## O

### `ONLY`

```

    std::cout << "\n=== READ-ONLY WORKLOAD BENCHMARK (100% reads) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Operations per...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `OPTIMIZATION`

```
    if (speedup > 1.0) {
        std::cout << "✅ OPTIMIZATION SUCCESS: RcuMap is faster!" << std::endl;
    } else {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Occasional`

```

                // Occasionally yield to allow other threads to run
                // Previous frequency (slower): every 100 operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Occasionally`

```

                // Occasionally yield to allow other threads to run
                // Previous frequency (slower): every 100 operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Operations`

```
    // The key tests are:
    // 1. Operations don't crash
    // 2. Map remains functional
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Optional`

```

    // Test GetValue (returns Optional)
    auto opt_value1 = map.GetValue("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Other`

```
    // 2. Map remains functional
    // 3. Other keys are unaffected
    EXPECT_GE(other_values.size(), 1); // Other key should still have its value
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `older`

```
    // Test checkGc alias
    map.checkGc(current_time - 1000); // GC entries older than 1 second

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `one`

```
    // Test operations on empty map
    auto values = map.Get("nonexistent");
    EXPECT_EQ(values.size(), 0);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `only`

```

    // Insert values only for keys 0-4 (so we can test deletion more reliably)
    for (i32 i = 0; i < num_operations; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `op_dist`

```
            std::uniform_int_distribution<i64> key_dist(0, key_range - 1);
            std::uniform_int_distribution<i32> op_dist(0, 99);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `op_type`

```
                i64 key = key_dist(gen);
                i32 op_type = op_dist(gen);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `operation`

```

    // Test operations on empty map
    auto values = map.Get("nonexistent");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `operations`

```

    // Test operations on empty map
    auto values = map.Get("nonexistent");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `operations_per_thread`

```
    // const i32 num_threads = 8;
    // const i32 operations_per_thread = 1000;
    // const i32 key_range = 100;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ops`

```

    for (auto &[name, read_ratio, threads, ops] : scenarios) {
        RcuMap<std::string, i32> rcu_map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `opt_value`

```
    // Test GetValue (returns Optional)
    auto opt_value1 = map.GetValue("key1");
    EXPECT_TRUE(opt_value1.has_value());
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `opt_value1`

```
    // Test GetValue (returns Optional)
    auto opt_value1 = map.GetValue("key1");
    EXPECT_TRUE(opt_value1.has_value());
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `opt_value3`

```

    auto opt_value3 = map.GetValue("key3");
    EXPECT_FALSE(opt_value3.has_value());
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `optimization`

```

    // With optimizations, RcuMap should perform better for read-heavy workloads
    if (speedup > 1.0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `optimizations`

```

    // With optimizations, RcuMap should perform better for read-heavy workloads
    if (speedup > 1.0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `other`

```
    map.Insert("test_key", 84);
    map.Insert("other_key", 100);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `other_key`

```
    map.Insert("test_key", 84);
    map.Insert("other_key", 100);

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `other_values`

```
    auto final_values = map.Get("test_key");
    auto other_values = map.Get("other_key");

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `outperform`

```

    // RcuMap should significantly outperform MapWithLock for read-only workloads
    // EXPECT_LT(rcu_time, lock_time * 0.8); // RcuMap should be at...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `overhead`

```
    std::cout << "- MapWithLock may perform better in write-heavy scenarios" << std::endl;
    std::cout << "- RcuMap has higher memory overhead but b...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `override`

```

    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## P

### `PERFORMANCE`

```

    std::cout << "\n=== MEMORY AND GC PERFORMANCE BENCHMARK (100K operations) ===" << std::endl;
    std::cout << "Operations: " << num_operations <<...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `POD`

```

                // No cleanup needed for POD types

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Performance`

```
    std::cout << "MapWithLock time: " << lock_time << " ms" << std::endl;
    std::cout << "Performance ratio (RcuMap/MapWithLock): " << (rcu_time / l...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Populated`

```
        if (i % 10000 == 0 && i > 0) {
            std::cout << "  Populated " << i << " records..." << std::endl;
        }
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Pre`

```

    // Previous parameters (slower):
    // const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Previous`

```

    // Previous parameters (slower):
    // const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Print`

```

    // Print summary table
    std::cout << std::endl;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Progress`

```

        // Progress indicator for large datasets
        if (i % 10000 == 0 && i > 0) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `pair`

```

    std::vector<std::pair<std::string, i32>> pairs;
    map.GetAllKeyValuePairs(pairs);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `pairs`

```

    std::vector<std::pair<std::string, i32>> pairs;
    map.GetAllKeyValuePairs(pairs);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `parameters`

```

    // Previous parameters (slower):
    // const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `perform`

```

            // Then perform many reads to trigger cache misses and swaps
            for (i32 i = 0; i < operations_per_thread; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `performance`

```
    std::cout << "Threads: " << num_threads << ", Operations per thread: " << operations_per_thread << std::endl;
    std::cout << "Note: Using GetRea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `pointer`

```
TEST_F(RcuMultiMapTest, TestDifferentValueTypes) {
    // Test with pointer to int
    RcuMultiMap<std::string, i32> int_map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `populate`

```

    // Pre-populate both maps with substantial data (50K records)
    std::cout << "Pre-populating maps with " << (key_range / 2) << " records..." <<...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `populating`

```
    // Pre-populate both maps with substantial data (50K records)
    std::cout << "Pre-populating maps with " << (key_range / 2) << " records..." << ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `population`

```
    }
    std::cout << "Pre-population complete." << std::endl;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `possibly`

```
    // Verify that significant work was done
    // Should be at least the base operations, possibly more due to rapid access
    EXPECT_GE(total_gets...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `predictable`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `prepopulate_count`

```
        // Pre-populate with substantial data (50K records)
        const i32 prepopulate_count = 50000;
        for (i32 i = 0; i < prepopulate_count...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `previous`

```
    map.Insert("key2", 20);
    map.Insert("key1", 30); // Should replace the previous value

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `promote`

```

                // Occasional yield to promote thread interleaving
                // Previous frequency (slower): every 100 operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `protected`

```

protected:
    // Helper function to verify values in vector
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `provides`

```
    std::cout << "\n=== COMPREHENSIVE BENCHMARK SUMMARY ===" << std::endl;
    std::cout << "This test provides a summary of RcuMap vs MapWithLock per...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `public`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `push_back`

```
    for (i32 i = 0; i < 10; ++i) {
        expected_values.push_back(i * 10);
    }
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## Q

### `QUICK`

```

    std::cout << "\n=== QUICK PERFORMANCE VERIFICATION ===" << std::endl;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Quick`

```

    // Quick benchmark for different scenarios with increased data
    std::vector<std::tuple<std::string, double, i32, i32>> scenarios = {{"Read-Hea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `QuickPerformanceVerification`

```

TEST_F(RcuMapBenchmarkTest, QuickPerformanceVerification) {
    const i32 num_threads = 4;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `query`

```

    // Test range query
    std::vector<i32> result;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## R

### `RCU`

```

    // Test GetWithRcuTime (should behave similarly to Get but with RCU semantics)
    auto values1 = map.GetWithRcuTime("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `READ`

```

    std::cout << "\n=== READ-HEAVY WORKLOAD BENCHMARK (90% reads, 10% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Op...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `RcuMap`

```

class RcuMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `RcuMapBenchmarkTest`

```

class RcuMapBenchmarkTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `RcuMapTest`

```

class RcuMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `RcuMultiMap`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `RcuMultiMapTest`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Read`

```

TEST_F(RcuMultiMapTest, TestConcurrentInsertAndRead) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ReadHeavyWorkload`

```

TEST_F(RcuMapBenchmarkTest, ReadHeavyWorkload) {
    const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ReadOnlyWorkload`

```

TEST_F(RcuMapBenchmarkTest, ReadOnlyWorkload) {
    const i32 num_threads = 12;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Return`

```
        auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);
        return duration.count() / 1000.0; // Return millis...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `random`

```

            std::random_device rd;
            std::mt19937 gen(rd() + t);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `random_device`

```

            std::random_device rd;
            std::mt19937 gen(rd() + t);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `range`

```
    // const i32 operations_per_thread = 1000;
    // const i32 key_range = 100;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rapid`

```
                if (i % 10 == 0) {
                    // Access multiple keys rapidly to increase miss_time
                    for (i32 j = 0; j < 5...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rapid_key`

```
                    for (i32 j = 0; j < 5; ++j) {
                        std::string rapid_key = "swap_key_" + std::to_string(j % key_range);
       ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rapid_values`

```
                        std::string rapid_key = "swap_key_" + std::to_string(j % key_range);
                        auto rapid_values = map.Get(rapid...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rapidly`

```
                if (i % 10 == 0) {
                    // Access multiple keys rapidly to increase miss_time
                    for (i32 j = 0; j < 5...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ratio`

```
    // Test garbage collection (should not crash)
    u64 current_time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clo...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rcu_insert_time`

```
    std::cout << "Testing RcuMap insertion performance..." << std::endl;
    auto rcu_insert_time = MeasureTime([&]() {
        std::random_device rd;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rcu_map`

```

    RcuMap<std::string, i32> rcu_map;
    MapWithLock<std::string, i32> lock_map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rcu_multimap`

```

module infinity_core:ut.test_rcu_multimap;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `rcu_time`

```
    // Benchmark RcuMap
    auto rcu_time = MeasureTime([&]() {
        std::atomic<bool> start_flag{false};
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `read`

```
    // Sleep briefly to create time difference
    std::this_thread::sleep_for(std::chrono::milliseconds(10));

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `read_ratio`

```
    const i32 key_range = 100000;           // 100K records
    const double read_ratio = 0.9;          // 90% reads

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `reader`

```

    // Create reader threads
    for (i32 t = num_threads / 2; t < num_threads; ++t) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `reads`

```
    // Previous parameters (slower):
    // const i32 num_threads = 8;
    // const i32 operations_per_thread = 1000;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `reasonable`

```

    // Test that map size is reasonable
    EXPECT_GT(map.size(), 0);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `records`

```
    const i32 operations_per_thread = 5000; // Increased for more data
    const i32 key_range = 100000;           // 100K records
    const double re...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `reference`

```
                // No verification needed for POD types
                // Values are now stored directly, no reference counting

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `regardless`

```

    // The key insight is that Get always works regardless of RCU state
    auto final_values = map.Get("key1");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `reliably`

```

    // Insert values only for keys 0-4 (so we can test deletion more reliably)
    for (i32 i = 0; i < num_operations; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `relying`

```

    // Test basic functionality without relying on complex deletion behavior
    // Just verify that we can retrieve all the inserted values
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `remaining`

```

    // Verify remaining data is still accessible
    auto values = map.Get("key2");
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `remains`

```
    // 1. Operations don't crash
    // 2. Map remains functional
    // 3. Other keys are unaffected
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `replace`

```
    map.Insert("key2", 20);
    map.Insert("key1", 30); // Should replace the previous value

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `replaced`

```
    ASSERT_NE(value1_ptr, nullptr);
    EXPECT_EQ(*value1_ptr, 30); // Should be the replaced value

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## S

### `SCALABILITY`

```

    std::cout << "\n=== SCALABILITY BENCHMARK (85% reads, varying thread counts) ===" << std::endl;
    std::cout << "Operations per thread: " << ope...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `SUCCESS`

```
    if (speedup > 1.0) {
        std::cout << "✅ OPTIMIZATION SUCCESS: RcuMap is faster!" << std::endl;
    } else {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `SUMMARY`

```
TEST_F(RcuMapBenchmarkTest, ComprehensiveBenchmarkSummary) {
    std::cout << "\n=== COMPREHENSIVE BENCHMARK SUMMARY ===" << std::endl;
    std::cout ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `ScalabilityTest`

```

TEST_F(RcuMapBenchmarkTest, ScalabilityTest) {
    const i32 operations_per_thread = 5000; // Increased operations
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Scenario`

```
    std::cout << std::endl;
    std::cout << "| Scenario              | RcuMap (ms) | MapWithLock (ms) | Speedup |" << std::endl;
    std::cout << "|-...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Should`

```

    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Sleep`

```

    // Sleep briefly to create time difference
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Small`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Smaller`

```

    const i32 num_operations = 20; // Smaller number for more predictable behavior

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Sort`

```

    // Sort pairs by key for consistent testing
    std::sort(pairs.begin(), pairs.end(), [](const auto &a, const auto &b) { return a.first < b.first...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Speedup`

```
                  << ", MapWithLock: " << lock_time << " ms"
                  << ", Speedup: " << speedup << "x" << std::endl;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Start`

```

    // Start all threads
    start_flag.store(true);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Suppress`

```
                        auto value_ptr = rcu_map.GetReadOnly(key);
                        (void)value_ptr; // Suppress unused variable warning
      ...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(RcuMultiMapTest, TestBasicInsertAndGet) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { BaseTest::TearDown(); }

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Test`

```

class RcuMultiMapTest : public BaseTest {
public:
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestBasicInsertAndGet`

```

TEST_F(RcuMultiMapTest, TestBasicInsertAndGet) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestConcurrentInsertAndRead`

```

TEST_F(RcuMultiMapTest, TestConcurrentInsertAndRead) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestConcurrentInsertDeleteRead`

```

TEST_F(RcuMultiMapTest, TestConcurrentInsertDeleteRead) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestDelete`

```

TEST_F(RcuMultiMapTest, TestDelete) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestDeleteFunctionality`

```

TEST_F(RcuMultiMapTest, TestDeleteFunctionality) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestDifferentValueTypes`

```

TEST_F(RcuMultiMapTest, TestDifferentValueTypes) {
    // Test with pointer to int
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestEmplace`

```

TEST_F(RcuMapTest, TestEmplace) {
    RcuMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestEmptyMap`

```

TEST_F(RcuMultiMapTest, TestEmptyMap) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestExpiredEntries`

```

TEST_F(RcuMultiMapTest, TestExpiredEntries) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestGarbageCollection`

```

TEST_F(RcuMultiMapTest, TestGarbageCollection) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestGetAllKeyValuePairs`

```

TEST_F(RcuMapTest, TestGetAllKeyValuePairs) {
    RcuMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestGetAllValuesWithRef`

```

TEST_F(RcuMultiMapTest, TestGetAllValuesWithRef) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestGetWithRcuTime`

```

TEST_F(RcuMultiMapTest, TestGetWithRcuTime) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestHighVolumeMultiThreading`

```

TEST_F(RcuMultiMapTest, TestHighVolumeMultiThreading) {
    RcuMultiMap<i64, i64> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestIntegerKeys`

```

TEST_F(RcuMultiMapTest, TestIntegerKeys) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestLowercaseAliases`

```

TEST_F(RcuMultiMapTest, TestLowercaseAliases) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestMapVsMultiMapBehavior`

```

TEST_F(RcuMapTest, TestMapVsMultiMapBehavior) {
    RcuMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestMultipleValuesPerKey`

```

TEST_F(RcuMultiMapTest, TestMultipleValuesPerKey) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestRange`

```

TEST_F(RcuMapTest, TestRange) {
    RcuMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestRcuBehavior`

```

TEST_F(RcuMultiMapTest, TestRcuBehavior) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestRcuSwapUnderLoad`

```

TEST_F(RcuMultiMapTest, TestRcuSwapUnderLoad) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestStressInsertAndRetrieve`

```

TEST_F(RcuMultiMapTest, TestStressInsertAndRetrieve) {
    RcuMultiMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `TestUniqueKeys`

```

TEST_F(RcuMapTest, TestUniqueKeys) {
    RcuMap<i32, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Testing`

```
    // Test insertion performance
    std::cout << "Testing RcuMap insertion performance..." << std::endl;
    auto rcu_insert_time = MeasureTime([&](...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `The`

```

    // The key tests are:
    // 1. Operations don't crash
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Then`

```

            // Then perform many reads to trigger cache misses and swaps
            for (i32 i = 0; i < operations_per_thread; ++i) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `This`

```
    // Should find some expired keys (exact behavior depends on implementation)
    // This test mainly ensures the method doesn't crash
    EXPECT_GE...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Threads`

```
    std::cout << "\n=== READ-HEAVY WORKLOAD BENCHMARK (90% reads, 10% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Ope...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Update`

```
                std::string key = "swap_key_" + std::to_string(key_dist(gen));
                auto values = map.Get(key, true); // Update access time...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Use`

```
    for (i32 i = 0; i < num_operations; ++i) {
        map.Insert(i % 5, i); // Use only 5 keys (0-4)
    }
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Using`

```
    std::cout << "Threads: " << num_threads << ", Operations per thread: " << operations_per_thread << std::endl;
    std::cout << "Note: Using GetRea...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## V

### `VERIFICATION`

```

    std::cout << "\n=== QUICK PERFORMANCE VERIFICATION ===" << std::endl;

```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Values`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Verify`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `VerifyValues`

```
    // Helper function to verify values in vector
    void VerifyValues(const std::vector<i32> &values, const std::vector<i32> &expected) {
        EX...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `WORKLOAD`

```

    std::cout << "\n=== READ-HEAVY WORKLOAD BENCHMARK (90% reads, 10% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", Op...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `WRITE`

```

    std::cout << "\n=== WRITE-HEAVY WORKLOAD BENCHMARK (30% reads, 70% writes) ===" << std::endl;
    std::cout << "Threads: " << num_threads << ", O...
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Wait`

```
        threads.emplace_back([&, t]() {
            // Wait for start signal
            while (!start_flag.load()) {
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `With`

```

TEST_F(RcuMultiMapTest, TestGetAllValuesWithRef) {
    RcuMultiMap<std::string, i32> map;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `Write`

```
                    } else {
                        // Write operation
                        rcu_map.Insert(key, t * operations_per_thread + i);
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)

### `WriteHeavyWorkload`

```

TEST_F(RcuMapBenchmarkTest, WriteHeavyWorkload) {
    const i32 num_threads = 8;
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rcu_multimap_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
