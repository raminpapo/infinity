# Keywords Index: rcu_multimap.cppm

**Source:** `src/storage/common/rcu_multimap.cppm`
**Total Keywords:** 500

---


## A

### `ABA`

```
//
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ABSOLUTE`

```
Value *RcuMap<Key, Value>::GetWithRcuTime(const Key &key) {
    // ABSOLUTE FASTEST PATH: Zero overhead reads for maximum performance
    // This shou...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ACCESS`

```
//
// DESIGN CONSIDERATIONS FOR CONCURRENT ACCESS:
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ALL`

```
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eliminate ALL overhead in the common case to match MapWithLock performance

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ALTERNATIVES`

```
 *
 * COMPARISON WITH ALTERNATIVES:
 * vs. std::map + shared_mutex:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ANALYSIS`

```
/*
 * OVERALL PERFORMANCE AND CORRECTNESS ANALYSIS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `AND`

```
/*
 * OVERALL PERFORMANCE AND CORRECTNESS ANALYSIS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ATOMIC`

```

    // ATOMIC SWAP: This is the critical RCU operation
    // From readers' perspective, this appears atomic
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Absolute`

```
Value *RcuMap<Key, Value>::GetReadOnly(const Key &key) {
    // BENCHMARK-OPTIMIZED READ: Absolute minimum overhead
    // This method is designed to ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Access`

```
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tracking is the main performance killer ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Add`

```

    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Adjust`

```
 * TUNING RECOMMENDATIONS:
 * 1. Adjust miss_time threshold based on workload
 * 2. Implement periodic GC to control memory growth
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `After`

```
    // From readers' perspective, this appears atomic
    // After this line, new readers see the updated map
    read_map_ = dirty_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `All`

```

    void GetAllValuesWithRef(std::vector<Value> &values);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Also`

```

    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Analysis`

```
//
// 4. Lock Overhead Analysis:
//    - Read path: NO locks for read_map_ access (major performance benefit)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Applications`

```
 * ✓ Scenarios where read latency is critical
 * ✓ Applications that can tolerate eventual consistency
 * ✓ Systems with periodic write bursts rather ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Args`

```

    template <typename... Args>
    void emplace(const Key &key, Args &&...args);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `absolutely`

```
                    miss_time_++;
                    // Very conservative swap threshold - only when absolutely necessary
                    if (mis...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `access`

```

    std::vector<Value> Get(const Key &key, bool update_access_time = true);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `access_counter`

```
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 access_counter = 0;
            if...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `accessed`

```
        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
     ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `accesses`

```
        if (update_access_time) {
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `accordingly`

```
 * 3. Consider write batching to reduce lock contention
 * 4. Monitor swap frequency and adjust thresholds accordingly
 * 5. Use memory pools to reduc...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `accumulate`

```
//    - Write contention: All writers compete for single mutex
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `accumulates`

```
    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
    auto it = dirty_map_->f...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `acquisition`

```
//    - Write path: Single mutex for all modifications (potential bottleneck)
//    - GC path: Brief mutex acquisition for cleanup operations
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `adapter`

```

    // Create a transform iterator adapter to extract values from MapValue
    auto transform_func = [](const typename InnerMultiMap::value_type &pai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `add`

```
        for (auto it = read_map_->begin(); it != read_map_->end(); ++it) {
            // Only add if key doesn't exist in dirty_map (avoid duplicates...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `added`

```
    value = new_value;
    return false; // added
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `adjust`

```
 * 3. Consider write batching to reduce lock contention
 * 4. Monitor swap frequency and adjust thresholds accordingly
 * 5. Use memory pools to reduc...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `after`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `alias`

```

    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `all`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `allocation`

```
    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `and`

```

    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `appears`

```
    // ATOMIC SWAP: This is the critical RCU operation
    // From readers' perspective, this appears atomic
    // After this line, new readers see t...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `are`

```
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grac...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `args`

```
    template <typename... Args>
    void emplace(const Key &key, Args &&...args);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `as`

```
export template <typename Key, typename Value>
class RcuMultiMap {
private:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `assign`

```

    keys_need_expired.assign(expired_keys.begin(), expired_keys.end());
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `atomic`

```
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides exce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `atomically`

```
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides exce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `auto`

```
    InnerMultiMap *current_read = read_map_;
    auto range = current_read->equal_range(key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `avoid`

```
    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `avoids`

```
    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## B

### `BENCHMARK`

```
Value *RcuMap<Key, Value>::GetReadOnly(const Key &key) {
    // BENCHMARK-OPTIMIZED READ: Absolute minimum overhead
    // This method is designed to ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Best`

```
 * Read Performance:
 * - Best case: O(log n) lock-free read from read_map (excellent)
 * - Worst case: O(log n) + mutex acquisition for dirty_map che...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Better`

```
 * vs. std::map + shared_mutex:
 *   + Better read performance (lock-free in common case)
 *   + No reader-writer blocking
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Blocks`

```
    // This is the main performance cost of RCU - O(n) copy operation
    // Blocks all writers during copy, but readers remain unaffected
    InnerMa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Brief`

```
//    - Write path: Single mutex for all modifications (potential bottleneck)
//    - GC path: Brief mutex acquisition for cleanup operations
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `based`

```
 * ✓ Memory safety: Garbage collection prevents use-after-free
 * ✓ ABA protection: Timestamp-based GC prevents pointer reuse issues
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `basic`

```
        // Access time tracking is the main performance killer for reads
        // Only update access time very rarely to maintain basic functionalit...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `batching`

```
 * 2. Implement periodic GC to control memory growth
 * 3. Consider write batching to reduce lock contention
 * 4. Monitor swap frequency and adjust t...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `become`

```
//    - No data races between readers and writers
//    - Eventual consistency: writes become visible after swap
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `becomes`

```
 * SUBOPTIMAL USE CASES:
 * ✗ Write-heavy workloads (single mutex becomes bottleneck)
 * ✗ Applications requiring immediate write visibility
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `begin`

```

    for (auto it = dirty_map_->begin(); it != dirty_map_->end(); ++it) {
        if (it->second.used_time_ <= min_access_time) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `behavior`

```
 * - Worst case: O(log n) + mutex acquisition for dirty_map check (good)
 * - Cache behavior: Good locality for read_map, potential misses for dirty_m...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `benchmarking`

```

    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `benefit`

```
// 4. Lock Overhead Analysis:
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not fo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `between`

```
//    - Writers are serialized but don't block readers
//    - No data races between readers and writers
//    - Eventual consistency: writes become v...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bidirectional_iterator_tag`

```
        // Iterator traits
        using iterator_category = std::bidirectional_iterator_tag;
        using value_type = std::pair<const Key, Value>;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `block`

```
// 6. Correctness Guarantees:
//    - Readers never block writers or other readers
//    - Writers are serialized but don't block readers
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `blocking`

```
 *   + Better read performance (lock-free in common case)
 *   + No reader-writer blocking
 *   - Higher memory usage
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bool`

```
        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
            if (value_ != other.valu...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bottleneck`

```
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
//    - Write path: Single mutex for all modifications (potential bottleneck)...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `break`

```
                deleted_entries_.insert(std::make_pair(key, map_value));
                break;
            }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `brief`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bulk`

```

    // Use bulk insert with transform iterator for dirty_map
    if (dirty_map_ && !dirty_map_->empty()) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bursts`

```
 * ✓ Applications that can tolerate eventual consistency
 * ✓ Systems with periodic write bursts rather than constant writes
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `but`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `bypasses`

```

    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## C

### `CASES`

```
 *
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CHARACTERISTICS`

```
 *
 * PERFORMANCE CHARACTERISTICS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `COMPARISON`

```
 *
 * COMPARISON WITH ALTERNATIVES:
 * vs. std::map + shared_mutex:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CONCURRENT`

```
//
// DESIGN CONSIDERATIONS FOR CONCURRENT ACCESS:
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CONSIDERATIONS`

```
//
// DESIGN CONSIDERATIONS FOR CONCURRENT ACCESS:
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CONSISTENCY`

```

        // CONSISTENCY MAINTENANCE: If key exists in read_map, mark for deletion
        // This ensures readers don't see stale values after next sw...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CORRECTNESS`

```
/*
 * OVERALL PERFORMANCE AND CORRECTNESS ANALYSIS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CRITICAL`

```
    if (it != current_read->end()) {
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Cache`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Cannot`

```
    // Schedule old read_map for garbage collection
    // Cannot delete immediately - readers may still be using it
    deleted_map_list_.push_back(d...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Characteristics`

```
//
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Check`

```

    void CheckGc(u64 min_delete_time);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CheckExpired`

```

    void CheckExpired(u64 min_access_time, std::vector<Key> &keys_need_expired);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CheckGc`

```

    void CheckGc(u64 min_delete_time);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CheckSwapInLock`

```
private:
    void CheckSwapInLock();
    MapValue CreateMapValue(const Value &value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Clear`

```

    // Clear the result map first
    result_map.clear();
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Comparison`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Consider`

```
 * 2. Implement periodic GC to control memory growth
 * 3. Consider write batching to reduce lock contention
 * 4. Monitor swap frequency and adjust t...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Consistency`

```
//
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Contention`

```
 * - All writes: O(log n) + mutex overhead (moderate)
 * - Contention: High under concurrent writes (single mutex bottleneck)
 * - Swap cost: O(n) cop...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Copy`

```
//
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Correctness`

```
//
// 6. Correctness Guarantees:
//    - Readers never block writers or other readers
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Create`

```
    void CheckSwapInLock();
    MapValue CreateMapValue(const Value &value);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `CreateMapValue`

```
    void CheckSwapInLock();
    MapValue CreateMapValue(const Value &value);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `cache`

```
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `caches`

```
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
 * ✓ Scenarios where read latency is critical
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `call`

```
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides exce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `called`

```
    // This method implements the "Update" phase of Read-Copy-Update
    // MUST be called with dirty_lock_ held

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `can`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `case`

```

    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `cases`

```

    // Try read_map first (should succeed in most cases for read-heavy workloads)
    InnerMap *current_read = read_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `cause`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `characteristics`

```
 *   + Simpler implementation and debugging
 *   + Predictable performance characteristics
 *   - Not truly lock-free (writers use mutex)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `check`

```
    // Add lowercase alias for compatibility
    void checkGc(u64 min_delete_time) { CheckGc(min_delete_time); }

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `chrono`

```
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_ep...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `class`

```
export template <typename Key, typename Value>
class RcuMultiMap {
private:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `cleanup`

```
//    - Write path: Single mutex for all modifications (potential bottleneck)
//    - GC path: Brief mutex acquisition for cleanup operations
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `clear`

```
    // Clear the result map first
    result_map.clear();

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `collection`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `common`

```
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eliminate ALL overhead in the common case to match MapWithLock performance

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `compatibility`

```

    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `compete`

```
// 7. Potential Issues:
//    - Write contention: All writers compete for single mutex
//    - Memory growth: Deleted entries accumulate until GC
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `compiler`

```
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `complex`

```
 *   - Higher memory usage
 *   - More complex implementation
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `concurrent`

```
    // CRITICAL SECTION: All writers compete for this single lock
    // Performance impact: High contention under concurrent writes
    // Design tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `conservative`

```
                    miss_time_++;
                    // Very conservative swap threshold - only when absolutely necessary
                    if (mis...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `consistency`

```
//    - No data races between readers and writers
//    - Eventual consistency: writes become visible after swap
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `consistent`

```
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure readers see consistent map state
//   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `const`

```
        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
            if (value_ != other.valu...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `constant`

```
 * ✓ Applications that can tolerate eventual consistency
 * ✓ Systems with periodic write bursts rather than constant writes
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `constrained`

```
 * ✗ Applications requiring immediate write visibility
 * ✗ Memory-constrained environments (2x storage overhead)
 * ✗ Scenarios with very large maps ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `contention`

```
// 7. Potential Issues:
//    - Write contention: All writers compete for single mutex
//    - Memory growth: Deleted entries accumulate until GC
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `context`

```
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalidation: UnsafeIterator only safe in single-threaded context
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `control`

```
 * 1. Adjust miss_time threshold based on workload
 * 2. Implement periodic GC to control memory growth
 * 3. Consider write batching to reduce lock c...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `copy`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `cost`

```
    // EXPENSIVE OPERATION: Copy entire dirty_map
    // This is the main performance cost of RCU - O(n) copy operation
    // Blocks all writers duri...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `count`

```
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_ep...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `counter`

```
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 access_counter = 0;
            if...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `create`

```

        // Use std::transform to create pairs and insert them in bulk
        std::transform(dirty_begin, dirty_end, std::inserter(result_map, result...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `critical`

```

    // ATOMIC SWAP: This is the critical RCU operation
    // From readers' perspective, this appears atomic
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `current`

```

    // Helper function to get current time in milliseconds
    u64 GetCurrentTimeMs() const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `current_read`

```

    InnerMultiMap *current_read = read_map_;
    auto range = current_read->equal_range(key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `current_time`

```
                // Even then, only update if the value is very old (>30 seconds)
                u64 current_time = GetCurrentTimeMs();
              ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## D

### `DESIGN`

```
//
// DESIGN CONSIDERATIONS FOR CONCURRENT ACCESS:
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Delete`

```

    struct DeletedMap {
        InnerMultiMap *map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Deleted`

```

    struct DeletedMap {
        InnerMultiMap *map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `DeletedMap`

```

    struct DeletedMap {
        InnerMultiMap *map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Design`

```
    // Performance impact: High contention under concurrent writes
    // Design tradeoff: Simplicity vs. write scalability

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Don`

```

    // Don't swap if dirty_map is small - not worth the overhead
    if (dirty_size < 100) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `data`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `debugging`

```
 * vs. lock-free data structures:
 *   + Simpler implementation and debugging
 *   + Predictable performance characteristics
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `delayed`

```

    // Prepare old read_map for delayed deletion
    DeletedMap deleted_map;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `delays`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `delete`

```
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `delete_key`

```
    // Add lowercase alias for compatibility
    void delete_key(const Key &key) { Delete(key); }

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `delete_time_`

```
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
    };
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deleted`

```
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deleted_entries_`

```
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deleted_map`

```
    std::list<MapValue> deleted_value_list_;
    std::list<DeletedMap> deleted_map_list_;
};
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deleted_map_list_`

```
    std::list<MapValue> deleted_value_list_;
    std::list<DeletedMap> deleted_map_list_;
};
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deleted_value_list_`

```

    std::list<MapValue> deleted_value_list_;
    std::list<DeletedMap> deleted_map_list_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `deletion`

```

    // Prepare old read_map for delayed deletion
    DeletedMap deleted_map;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `designed`

```
    // BENCHMARK-OPTIMIZED READ: Absolute minimum overhead
    // This method is designed to match MapWithLock performance exactly
    // by eliminati...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `difference_type`

```
        using value_type = std::pair<const Key, Value>;
        using difference_type = std::ptrdiff_t;
        using pointer = value_type *;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `different`

```

    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `differs`

```
    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
    auto it = dirty_map_->f...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_access_counter`

```
            if (update_access_time) {
                static thread_local u64 dirty_access_counter = 0;
                if (++dirty_access_counter == ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_begin`

```
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
        auto dirty_begin = dirty_map_->begin();
 ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_end`

```
        auto dirty_begin = dirty_map_->begin();
        auto dirty_end = dirty_map_->end();

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_it`

```
    auto read_it = read_begin;
    auto dirty_it = dirty_begin;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_lock_`

```

    mutable std::mutex dirty_lock_;
    InnerMultiMap *dirty_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_map`

```
    mutable std::mutex dirty_lock_;
    InnerMultiMap *dirty_map_;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_map_`

```
    mutable std::mutex dirty_lock_;
    InnerMultiMap *dirty_map_;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_range`

```
        std::lock_guard<std::mutex> lock(dirty_lock_);
        auto dirty_range = dirty_map_->equal_range(key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_size`

```
    // Only swap when there's a significant benefit to justify the expensive copy
    size_t dirty_size = dirty_map_->size();

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dirty_snapshot`

```

    InnerMultiMap *dirty_snapshot = nullptr;
    {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `doesn`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `don`

```
//    - Garbage collection only frees maps after grace period
//    - This ensures readers using old read_map_ don't access freed memory
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `dumping`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `duplicates`

```
        for (auto it = read_map_->begin(); it != read_map_->end(); ++it) {
            // Only add if key doesn't exist in dirty_map (avoid duplicates...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `duration_cast`

```
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_ep...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `during`

```
    // This is the main performance cost of RCU - O(n) copy operation
    // Blocks all writers during copy, but readers remain unaffected
    InnerMa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## E

### `EXPENSIVE`

```

    // EXPENSIVE OPERATION: Copy entire dirty_map
    // This is the main performance cost of RCU - O(n) copy operation
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Efficiently`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Eliminate`

```
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eliminate ALL overhead in the common case to match MapWithLock performance

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Even`

```
//    - No data races between readers and writers
//    - Eventual consistency: writes become visible after swap
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Eventual`

```
//    - No data races between readers and writers
//    - Eventual consistency: writes become visible after swap
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Every`

```
            static thread_local u64 access_counter = 0;
            if (++access_counter == 16384) { // Every 16384 accesses
                access_co...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Excellent`

```
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by si...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `either`

```

    return nullptr; // Key not found in either map
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `eliminating`

```
    // This method is designed to match MapWithLock performance exactly
    // by eliminating ALL RCU-specific overhead

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `else`

```
            }
        } else {
            ++it;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `emplace`

```
    template <typename... Args>
    void emplace(const Key &key, Args &&...args);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `emplace_back`

```
    for (auto it = dirty_map_->begin(); it != dirty_map_->end(); ++it) {
        pairs.emplace_back(it->first, it->second.value_);
    }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `empty`

```

    while (!deleted_value_list_.empty()) {
        deleted_value_list_.pop_front();
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `end`

```

    for (auto it = dirty_map_->begin(); it != dirty_map_->end(); ++it) {
        if (it->second.used_time_ <= min_access_time) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `enough`

```
    if (miss_time_ < dirty_size * 3) {
        return; // Not enough misses to justify expensive copy operation
    }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ensure`

```
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure readers see consistent map state
//   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ensures`

```
//    - Garbage collection only frees maps after grace period
//    - This ensures readers using old read_map_ don't access freed memory
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `entire`

```

    // EXPENSIVE OPERATION: Copy entire dirty_map
    // This is the main performance cost of RCU - O(n) copy operation
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `entries`

```
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `entry`

```
//    - Write performance limited by single dirty_map_ mutex
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `environments`

```
 * ✗ Applications requiring immediate write visibility
 * ✗ Memory-constrained environments (2x storage overhead)
 * ✗ Scenarios with very large maps ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `equal_range`

```
    InnerMultiMap *current_read = read_map_;
    auto range = current_read->equal_range(key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `erase`

```

        it = dirty_map_->erase(it);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `eventual`

```

    // NOTE: No immediate visibility to readers - eventual consistency model
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `every`

```
        if (update_access_time) {
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `exactly`

```
    // BENCHMARK-OPTIMIZED READ: Absolute minimum overhead
    // This method is designed to match MapWithLock performance exactly
    // by eliminati...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `excellent`

```
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides excellent read performance with minimal write overhead
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `exist`

```

    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `existing`

```

    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `existing_value_ptr`

```
    // First try to get existing value
    Value *existing_value_ptr = Get(key, true);
    if (existing_value_ptr != nullptr) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `exists`

```

    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `expensive`

```
            // CRITICAL: Minimize miss tracking to reduce swap frequency
            // Only track misses occasionally to avoid expensive swaps
      ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `expired_keys`

```
    std::lock_guard<std::mutex> lock(dirty_lock_);
    std::set<Key> expired_keys;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `explicit`

```
public:
    explicit RcuMultiMap();

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `export`

```

export module infinity_core:rcu_multimap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `extract`

```

    // Create a transform iterator adapter to extract values from MapValue
    auto transform_func = [](const typename InnerMultiMap::value_type &pai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `extremely`

```
        if (update_access_time) {
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## F

### `FAST`

```

    // PHASE 1: Lock-free read from read_map (ULTRA-FAST PATH)
    // This must be as fast as a simple std::map::find() call
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `FASTEST`

```
Value *RcuMap<Key, Value>::GetWithRcuTime(const Key &key) {
    // ABSOLUTE FASTEST PATH: Zero overhead reads for maximum performance
    // This shou...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `FOR`

```
//
// DESIGN CONSIDERATIONS FOR CONCURRENT ACCESS:
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `First`

```

    // First check if key exists in dirty_map
    auto dirty_it = dirty_map_->find(key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Fragmentation`

```
 * - GC overhead: Deleted entries until cleanup
 * - Fragmentation: Potential issue with frequent swaps
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `From`

```
    // ATOMIC SWAP: This is the critical RCU operation
    // From readers' perspective, this appears atomic
    // After this line, new readers see t...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `false`

```
std::vector<Value> RcuMultiMap<Key, Value>::GetWithRcuTime(const Key &key) {
    return Get(key, false);
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `fast`

```

    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `find`

```
    // PHASE 1: Lock-free read from read_map (ULTRA-FAST PATH)
    // This must be as fast as a simple std::map::find() call
    InnerMap *current_rea...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `first`

```

    for (auto it = range.first; it != range.second; ++it) {
        if (update_access_time) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `for`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `forward`

```
void RcuMultiMap<Key, Value>::emplace(const Key &key, Args &&...args) {
    Value value(std::forward<Args>(args)...);
    Insert(key, value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `found`

```
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `free`

```
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex p...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `freed`

```
//    - Garbage collection only frees maps after grace period
//    - This ensures readers using old read_map_ don't access freed memory
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `frees`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `frequency`

```

            // CRITICAL: Minimize miss tracking to reduce swap frequency
            // Only track misses occasionally to avoid expensive swaps
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `frequent`

```
 * - GC overhead: Deleted entries until cleanup
 * - Fragmentation: Potential issue with frequent swaps
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `from`

```

    // Get pairs from dirty_map
    for (auto it = dirty_map_->begin(); it != dirty_map_->end(); ++it) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `front`

```
    while (!deleted_value_list_.empty()) {
        deleted_value_list_.pop_front();
    }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `function`

```

    // Helper function to get current time in milliseconds
    u64 GetCurrentTimeMs() const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `functionality`

```
        // Access time tracking is the main performance killer for reads
        // Only update access time very rarely to maintain basic functionalit...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `future`

```

    // std::set up new dirty_map for future writes
    dirty_map_ = new_dirty_map;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## G

### `GUARANTEES`

```
 *
 * CORRECTNESS GUARANTEES:
 * ✓ std::thread-safe: No data races between readers and writers
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Garbage`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Get`

```

    std::vector<Value> Get(const Key &key, bool update_access_time = true);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetAllKeyValuePairs`

```

    void GetAllKeyValuePairs(std::vector<std::pair<Key, Value>> &pairs) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetAllValuesWithRef`

```

    void GetAllValuesWithRef(std::vector<Value> &values);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetCurrentTimeMs`

```
    // Helper function to get current time in milliseconds
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::m...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetMergedMultiMap`

```
    // This avoids the intermediate vector allocation in GetAllKeyValuePairs
    void GetMergedMultiMap(std::multimap<Key, Value> &result_map) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetOrAdd`

```
    bool Get(const Key &key, Value &value);
    bool GetOrAdd(const Key &key, Value &value, const Value &new_value);
    void Clear();
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetReadOnly`

```
    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetValue`

```
    // Get single value for key (returns std::optional)
    std::optional<Value> GetValue(const Key &key, bool update_access_time = true);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `GetWithRcuTime`

```

    std::vector<Value> GetWithRcuTime(const Key &key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Good`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Guarantees`

```
//
// 6. Correctness Guarantees:
//    - Readers never block writers or other readers
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `garbage`

```

    // Schedule old read_map for garbage collection
    // Cannot delete immediately - readers may still be using it
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `get`

```
    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acces...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `good`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `grace`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `growth`

```
//    - Write contention: All writers compete for single mutex
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## H

### `HEAVY`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Handle`

```
    if (it != dirty_map_->end()) {
        // Handle replacement: mark old value for garbage collection
        MapValue old_value = it->second;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Helper`

```

    // Helper function to get current time in milliseconds
    u64 GetCurrentTimeMs() const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `High`

```
    // CRITICAL SECTION: All writers compete for this single lock
    // Performance impact: High contention under concurrent writes
    // Design tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Higher`

```
 *   + No reader-writer blocking
 *   - Higher memory usage
 *   - More complex implementation
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `happening`

```
typename RcuMap<Key, Value>::UnsafeIterator RcuMap<Key, Value>::UnsafeBegin() {
    // WARNING: This is unsafe and should only be used when no concurr...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `has`

```

        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `have`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `heavy`

```
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by si...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `held`

```
    // This method implements the "Update" phase of Read-Copy-Update
    // MUST be called with dirty_lock_ held

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `heuristic`

```

    // OPTIMIZATION: More conservative swap heuristic for read-heavy workloads
    // Only swap when there's a significant benefit to justify the exp...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## I

### `Implement`

```
 * 1. Adjust miss_time threshold based on workload
 * 2. Implement periodic GC to control memory growth
 * 3. Consider write batching to reduce lock c...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Inline`

```

    // Inline dirty_map check to avoid function call overhead
    {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `InnerMap`

```

    typedef std::map<Key, MapValue> InnerMap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `InnerMultiMap`

```

    typedef std::multimap<Key, MapValue> InnerMultiMap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Insert`

```

    void Insert(const Key &key, const Value &value);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Issues`

```
//
// 7. Potential Issues:
//    - Write contention: All writers compete for single mutex
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Iterator`

```
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalidation: UnsafeIterator only safe in single-threaded context
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `IteratorProxy`

```
        // that can be accessed with -> operator
        struct IteratorProxy {
            Key first;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `immediate`

```
    // Schedule old read_map for garbage collection
    // Cannot delete immediately - readers may still be using it
    deleted_map_list_.push_back(d...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `immediately`

```
    // Schedule old read_map for garbage collection
    // Cannot delete immediately - readers may still be using it
    deleted_map_list_.push_back(d...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `impact`

```
    // CRITICAL SECTION: All writers compete for this single lock
    // Performance impact: High contention under concurrent writes
    // Design tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `implementation`

```

// RcuMap implementation using std::map (std::map) as inner map
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `implements`

```
    // CRITICAL SECTION: RCU Swap Operation
    // This method implements the "Update" phase of Read-Copy-Update
    // MUST be called with dirty_lock...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `index`

```
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by si...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `indexes`

```
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
 * ✓ Scenarios where read latency is critical
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `infinity`

```

export module infinity_core:rcu_multimap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:rcu_multimap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `inner`

```

// RcuMap implementation using std::map (std::map) as inner map
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `insert`

```
    // Add lowercase alias for compatibility
    void insert(const Key &key, const Value &value) { Insert(key, value); }

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `inserter`

```
        // Use std::transform to create pairs and insert them in bulk
        std::transform(dirty_begin, dirty_end, std::inserter(result_map, result_...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `insight`

```

        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `int`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `interface`

```
    // Unsafe iterator methods (for single-threaded access)
    // This iterator provides the same interface as std::map<Key, Value>::iterator
    cla...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `interfere`

```
 * - Cache behavior: Good locality for read_map, potential misses for dirty_map
 * - Scalability: Excellent - multiple readers don't interfere
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `intermediate`

```
    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `into`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `invalidation`

```
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalidation: UnsafeIterator only safe in single-threaded context
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `inverted`

```
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by si...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `issue`

```
 * ✓ Memory safety: Garbage collection prevents use-after-free
 * ✓ ABA protection: Timestamp-based GC prevents pointer reuse issues
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `issues`

```
 * ✓ Memory safety: Garbage collection prevents use-after-free
 * ✓ ABA protection: Timestamp-based GC prevents pointer reuse issues
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `it_`

```
    public:
        UnsafeIterator(typename InnerMap::iterator it) : it_(it) {}

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `items`

```
    void Clear();
    void Range(const Key &key_min, const Key &key_max, std::vector<std::pair<Key, Value>> &items);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `iterator`

```

    // Create a transform iterator adapter to extract values from MapValue
    auto transform_func = [](const typename InnerMultiMap::value_type &pai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `iterator_category`

```
        // Iterator traits
        using iterator_category = std::bidirectional_iterator_tag;
        using value_type = std::pair<const Key, Value>;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## J

### `justify`

```
    // OPTIMIZATION: More conservative swap heuristic for read-heavy workloads
    // Only swap when there's a significant benefit to justify the expe...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## K

### `Key`

```

export template <typename Key, typename Value>
class RcuMultiMap {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `kept`

```
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grac...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `key`

```

    std::vector<Value> Get(const Key &key, bool update_access_time = true);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `key_max`

```

    u32 range(const Key &key_min, const Key &key_max, std::vector<Value> &result) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `key_min`

```

    u32 range(const Key &key_min, const Key &key_max, std::vector<Value> &result) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `keys_need_expired`

```

    void CheckExpired(u64 min_access_time, std::vector<Key> &keys_need_expired);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `killer`

```
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tracking is the main performance killer ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## L

### `Large`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Limited`

```
 * - Swap cost: O(n) copy operation when miss_time threshold reached
 * - Scalability: Limited by single writer lock
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Lock`

```
private:
    void CheckSwapInLock();
    MapValue CreateMapValue(const Value &value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `large`

```
 * ✗ Memory-constrained environments (2x storage overhead)
 * ✗ Scenarios with very large maps (expensive copy operations)
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `latency`

```
//    - Memory growth: Deleted entries accumulate until GC
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalid...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `limitation`

```
    // WRITE OPERATION: All writes are serialized through dirty_lock_
    // This is the main scalability limitation for write-heavy workloads

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `limited`

```
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by single dirty_map_ mutex
//    - Memor...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `line`

```

    // Inline dirty_map check to avoid function call overhead
    {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `list`

```

    std::list<MapValue> deleted_value_list_;
    std::list<DeletedMap> deleted_map_list_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `local`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `locality`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `lock`

```
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_ep...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `lock_guard`

```
    if (results.empty()) {
        std::lock_guard<std::mutex> lock(dirty_lock_);
        auto dirty_range = dirty_map_->equal_range(key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `locks`

```
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex p...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `log`

```
 * Read Performance:
 * - Best case: O(log n) lock-free read from read_map (excellent)
 * - Worst case: O(log n) + mutex acquisition for dirty_map che...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `lookup`

```
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
 * ✓ Scenarios where read latency is critical
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `lower_bound`

```
    InnerMultiMap *current_read = read_map_;
    auto read_begin = current_read->lower_bound(key_min);
    auto read_end = current_read->upper_bound(k...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `lowercase`

```

    // Add lowercase alias for compatibility
    std::vector<Value> get(const Key &key, bool update_access_time = true) { return Get(key, update_acce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## M

### `MAINTENANCE`

```

        // CONSISTENCY MAINTENANCE: If key exists in read_map, mark for deletion
        // This ensures readers don't see stale values after next sw...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `MAP`

```

    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `MINIMIZED`

```

    // PHASE 2: Check dirty_map for recent writes (SLOW PATH - MINIMIZED)
    // This path should be rare in read-heavy workloads
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `MUST`

```
    // This method implements the "Update" phase of Read-Copy-Update
    // MUST be called with dirty_lock_ held

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `MapValue`

```
private:
    struct MapValue {
        Value value_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `MapWithLock`

```

    // MapWithLock compatibility methods
    bool Get(const Key &key, Value &value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Mark`

```
        if (read_it != read_map_->end()) {
            // Mark the entry from read_map for deletion
            MapValue map_value = read_it->second;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Memory`

```
//
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Merge`

```
    // This avoids the intermediate vector allocation in GetAllKeyValuePairs
    void GetMergedMultiMap(std::multimap<Key, Value> &result_map) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Minimal`

```
        if (dirty_it != dirty_map_->end()) {
            // Minimal access time updates in dirty_map too
            if (update_access_time) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Minimize`

```

            // CRITICAL: Minimize miss tracking to reduce swap frequency
            // Only track misses occasionally to avoid expensive swaps
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Monitor`

```
 * 3. Consider write batching to reduce lock contention
 * 4. Monitor swap frequency and adjust thresholds accordingly
 * 5. Use memory pools to reduc...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `More`

```

    // OPTIMIZATION: More conservative swap heuristic for read-heavy workloads
    // Only swap when there's a significant benefit to justify the exp...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Mutex`

```
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `main`

```
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tracking is the main performance killer ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `maintain`

```
        // Access time tracking is the main performance killer for reads
        // Only update access time very rarely to maintain basic functionalit...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `major`

```
// 4. Lock Overhead Analysis:
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not fo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `make_pair`

```
    std::lock_guard<std::mutex> lock(dirty_lock_);
    dirty_map_->insert(std::make_pair(key, new_value));
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `map`

```

export module infinity_core:rcu_multimap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `map_`

```
    struct DeletedMap {
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `map_need_delete`

```

    std::vector<DeletedMap> map_need_delete;
    {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `map_value`

```
typename RcuMultiMap<Key, Value>::MapValue RcuMultiMap<Key, Value>::CreateMapValue(const Value &value) {
    MapValue map_value;
    map_value.value_ ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `maps`

```
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grac...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `mark`

```
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `marked`

```
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `match`

```
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eliminate ALL overhead in the common case to match MapWithLock performance

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `maximum`

```
Value *RcuMap<Key, Value>::GetWithRcuTime(const Key &key) {
    // ABSOLUTE FASTEST PATH: Zero overhead reads for maximum performance
    // This shou...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `may`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `members`

```

        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `memory`

```
//    - Garbage collection only frees maps after grace period
//    - This ensures readers using old read_map_ don't access freed memory
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `merge`

```

    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `method`

```

    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `methods`

```

    // MapWithLock compatibility methods
    bool Get(const Key &key, Value &value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `milliseconds`

```

    // Helper function to get current time in milliseconds
    u64 GetCurrentTimeMs() const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `min_access_time`

```

    void CheckExpired(u64 min_access_time, std::vector<Key> &keys_need_expired);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `min_delete_time`

```

    void CheckGc(u64 min_delete_time);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `minimal`

```
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides excellent read performance with minimal write overhead
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `minimum`

```
Value *RcuMap<Key, Value>::GetReadOnly(const Key &key) {
    // BENCHMARK-OPTIMIZED READ: Absolute minimum overhead
    // This method is designed to ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `miss`

```
    InnerMultiMap *volatile read_map_;
    std::size_t miss_time_;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `miss_counter`

```
            if (read_map_ == current_read) {
                static thread_local u64 miss_counter = 0;
                if (++miss_counter == 100) { //...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `miss_time`

```
    InnerMultiMap *volatile read_map_;
    std::size_t miss_time_;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `miss_time_`

```
    InnerMultiMap *volatile read_map_;
    std::size_t miss_time_;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `misses`

```
//    - Memory overhead: 2x map storage + deleted entry tracking
//    - Cache locality: Good for readers, writers may cause cache misses
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `model`

```

    // NOTE: No immediate visibility to readers - eventual consistency model
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `moderate`

```
 * Write Performance:
 * - All writes: O(log n) + mutex overhead (moderate)
 * - Contention: High under concurrent writes (single mutex bottleneck)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `modifications`

```
//    - std::atomic pointer reads ensure readers see consistent map state
//    - Writers use mutex to serialize modifications to dirty_map_
//    - S...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `modify`

```
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping mo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `more`

```

    // More conservative threshold: require more misses relative to map size
    // This reduces unnecessary swaps in read-heavy scenarios
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `most`

```
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
//    - Write performance limited by si...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `moves`

```
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides exce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `multimap`

```

export module infinity_core:rcu_multimap;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `multiple`

```
 * - Cache behavior: Good locality for read_map, potential misses for dirty_map
 * - Scalability: Excellent - multiple readers don't interfere
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `must`

```
    // PHASE 1: Lock-free read from read_map (ULTRA-FAST PATH)
    // This must be as fast as a simple std::map::find() call
    InnerMap *current_rea...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `mutable`

```

    mutable std::mutex dirty_lock_;
    InnerMultiMap *dirty_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `mutex`

```

    mutable std::mutex dirty_lock_;
    InnerMultiMap *dirty_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## N

### `NOTE`

```

    // NOTE: No immediate visibility to readers - eventual consistency model
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Not`

```
    if (miss_time_ < dirty_size * 3) {
        return; // Not enough misses to justify expensive copy operation
    }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `necessary`

```
                    miss_time_++;
                    // Very conservative swap threshold - only when absolutely necessary
                    if (mis...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `need`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `needed`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `never`

```
// 6. Correctness Guarantees:
//    - Readers never block writers or other readers
//    - Writers are serialized but don't block readers
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `new`

```
RcuMultiMap<Key, Value>::RcuMultiMap() {
    read_map_ = new InnerMultiMap();
    miss_time_ = 0;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `new_dirty_map`

```

    InnerMultiMap *new_dirty_map = new InnerMultiMap(*dirty_map_);
    DeletedMap deleted_map;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `new_value`

```
void RcuMultiMap<Key, Value>::Insert(const Key &key, const Value &value) {
    MapValue new_value = CreateMapValue(value);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `next`

```
        // CONSISTENCY MAINTENANCE: If key exists in read_map, mark for deletion
        // This ensures readers don't see stale values after next swa...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `normal`

```
 * Memory Overhead:
 * - Storage: ~2x normal map (read_map + dirty_map)
 * - GC overhead: Deleted entries until cleanup
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `not`

```
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `now`

```
    u64 GetCurrentTimeMs() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now().time_since_ep...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `nullptr`

```
    // Also get pairs from read_map if it exists and is different from dirty_map
    if (read_map_ != nullptr && read_map_ != dirty_map_) {
        fo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## O

### `OPERATION`

```

    // EXPENSIVE OPERATION: Copy entire dirty_map
    // This is the main performance cost of RCU - O(n) copy operation
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `OPTIMAL`

```
 *
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `OPTIMIZATION`

```
    if (it != current_read->end()) {
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `OPTIMIZED`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `OVERALL`

```
/*
 * OVERALL PERFORMANCE AND CORRECTNESS ANALYSIS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Only`

```
    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Operation`

```
void RcuMap<Key, Value>::CheckSwapInLock() {
    // CRITICAL SECTION: RCU Swap Operation
    // This method implements the "Update" phase of Read-Copy...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Ordering`

```
//
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Overhead`

```
//
// 4. Lock Overhead Analysis:
//    - Read path: NO locks for read_map_ access (major performance benefit)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `object`

```

        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `occasionally`

```
            // CRITICAL: Minimize miss tracking to reduce swap frequency
            // Only track misses occasionally to avoid expensive swaps
      ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `old`

```
        while (!deleted_value_list_.empty()) {
            MapValue &oldest_value = deleted_value_list_.front();
            if (oldest_value.used_tim...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `old_value`

```
        // Handle replacement: mark old value for garbage collection
        MapValue old_value = it->second;
        old_value.used_time_ = GetCurren...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `oldest_value`

```
        while (!deleted_value_list_.empty()) {
            MapValue &oldest_value = deleted_value_list_.front();
            if (oldest_value.used_tim...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `only`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `operation`

```
//    - Writers use mutex to serialize modifications to dirty_map_
//    - Swap operation is atomic from reader's perspective
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `operations`

```
//    - Write path: Single mutex for all modifications (potential bottleneck)
//    - GC path: Brief mutex acquisition for cleanup operations
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `operator`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `operators`

```

        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `optimizations`

```
// 2. Memory Ordering and Consistency:
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `optional`

```

    // Get single value for key (returns std::optional)
    std::optional<Value> GetValue(const Key &key, bool update_access_time = true);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `other`

```
        // Comparison operators needed for std::set storage
        bool operator<(const MapValue &other) const {
            if (value_ != other.valu...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `over`

```
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides excellent read performance with minimal write overhead
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `overhead`

```
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides excellent read performance with minimal write overhead
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## P

### `PATH`

```

    // PHASE 1: Lock-free read from read_map (ULTRA-FAST PATH)
    // This must be as fast as a simple std::map::find() call
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `PATTERN`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `PERFORMANCE`

```
/*
 * OVERALL PERFORMANCE AND CORRECTNESS ANALYSIS:
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `PHASE`

```

    // PHASE 1: Lock-free read from read_map (ULTRA-FAST PATH)
    // This must be as fast as a simple std::map::find() call
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Pattern`

```
//
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Performance`

```
//
// 5. Performance Characteristics:
//    - Excellent for read-heavy workloads (most inverted index operations)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Periodic`

```
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides exce...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Potential`

```
//
// 7. Potential Issues:
//    - Write contention: All writers compete for single mutex
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Predictable`

```
 *   + Simpler implementation and debugging
 *   + Predictable performance characteristics
 *   - Not truly lock-free (writers use mutex)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Prepare`

```

    // Prepare old read_map for delayed deletion
    DeletedMap deleted_map;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Prevention`

```
//
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Problem`

```
//
// 3. ABA Problem Prevention:
//    - Deleted maps are kept in deleted_map_list_ with timestamps
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Progress`

```
 * ✓ Consistency: Readers see consistent snapshots of data
 * ✓ Progress: Writers never block readers, readers never block writers
 * ✓ Memory safety:...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pair`

```
        InnerMultiMap *map_;
        std::set<std::pair<Key, MapValue>> *deleted_entries_;
        u64 delete_time_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pairs`

```

    void GetAllKeyValuePairs(std::vector<std::pair<Key, Value>> &pairs) const;

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `path`

```
// 4. Lock Overhead Analysis:
//    - Read path: NO locks for read_map_ access (major performance benefit)
//    - Read path: Mutex only if key not fo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pattern`

```
        if (update_access_time) {
            // Use an extremely sparse update pattern - only every 16K accesses
            static thread_local u64 ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `performance`

```
//    - Periodic swapping moves dirty_map_ to read_map_ atomically
//    - This provides excellent read performance with minimal write overhead
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `period`

```
//    - Deleted maps are kept in deleted_map_list_ with timestamps
//    - Garbage collection only frees maps after grace period
//    - This ensures ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `periodic`

```
 * ✓ Applications that can tolerate eventual consistency
 * ✓ Systems with periodic write bursts rather than constant writes
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `perspective`

```
//    - Writers use mutex to serialize modifications to dirty_map_
//    - Swap operation is atomic from reader's perspective
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `phase`

```
    // CRITICAL SECTION: RCU Swap Operation
    // This method implements the "Update" phase of Read-Copy-Update
    // MUST be called with dirty_lock...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pointer`

```
//    - read_map_ is marked volatile to prevent compiler optimizations
//    - std::atomic pointer reads ensure readers see consistent map state
//   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pools`

```
 * 4. Monitor swap frequency and adjust thresholds accordingly
 * 5. Use memory pools to reduce allocation overhead
 */
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `pop_front`

```
    while (!deleted_value_list_.empty()) {
        deleted_value_list_.pop_front();
    }
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `possible`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## R

### `RCU`

```
//
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `READ`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `RECOMMENDATIONS`

```
 *
 * TUNING RECOMMENDATIONS:
 * 1. Adjust miss_time threshold based on workload
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Range`

```
    void Clear();
    void Range(const Key &key_min, const Key &key_max, std::vector<std::pair<Key, Value>> &items);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `RcuMap`

```

// RcuMap implementation using std::map (std::map) as inner map
//
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `RcuMultiMap`

```
export template <typename Key, typename Value>
class RcuMultiMap {
private:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Read`

```
//
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Readers`

```
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex p...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Replace`

```

    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Reserve`

```
    if (dirty_map_ && !dirty_map_->empty()) {
        // Reserve space if possible (std::multimap doesn't have reserve, but this is good practice)
   ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Reset`

```

    miss_time_ = 0; // Reset miss counter
}
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## S

### `SECTION`

```
void RcuMap<Key, Value>::CheckSwapInLock() {
    // CRITICAL SECTION: RCU Swap Operation
    // This method implements the "Update" phase of Read-Copy...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `SEMANTICS`

```

    // MAP SEMANTICS: Replace existing value if key exists
    // This differs from std::multimap which accumulates values
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `SLOW`

```

    // PHASE 2: Check dirty_map for recent writes (SLOW PATH - MINIMIZED)
    // This path should be rare in read-heavy workloads
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `SUBOPTIMAL`

```
 *
 * SUBOPTIMAL USE CASES:
 * ✗ Write-heavy workloads (single mutex becomes bottleneck)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `SWAP`

```

    // ATOMIC SWAP: This is the critical RCU operation
    // From readers' perspective, this appears atomic
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Scalability`

```
 * - Cache behavior: Good locality for read_map, potential misses for dirty_map
 * - Scalability: Excellent - multiple readers don't interfere
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Scenarios`

```
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
 * ✓ Scenarios where read latency is critical
 * ✓ Applications that can tolerate ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Schedule`

```

    // Schedule old read_map for garbage collection
    // Cannot delete immediately - readers may still be using it
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Simpler`

```
 * vs. lock-free data structures:
 *   + Simpler implementation and debugging
 *   + Predictable performance characteristics
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Simplicity`

```
    // Performance impact: High contention under concurrent writes
    // Design tradeoff: Simplicity vs. write scalability

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Single`

```
//    - Read path: Mutex only if key not found in read_map_ (cache miss)
//    - Write path: Single mutex for all modifications (potential bottleneck)...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Skip`

```
    if (it != current_read->end()) {
        // CRITICAL OPTIMIZATION: Skip ALL access time updates in read-heavy scenarios
        // Access time tra...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Storage`

```
 * Memory Overhead:
 * - Storage: ~2x normal map (read_map + dirty_map)
 * - GC overhead: Deleted entries until cleanup
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Swap`

```
private:
    void CheckSwapInLock();
    MapValue CreateMapValue(const Value &value);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Systems`

```
 * ✓ Applications that can tolerate eventual consistency
 * ✓ Systems with periodic write bursts rather than constant writes
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## T

### `TUNING`

```
 *
 * TUNING RECOMMENDATIONS:
 * 1. Adjust miss_time threshold based on workload
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `The`

```

        // The key insight: we need to provide a proxy object that has first and second members
        // that can be accessed with -> operator
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Then`

```

    // Then add values from read_map that are not in dirty_map
    while (read_it != read_end) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `This`

```
    // Efficiently merge all data into a std::multimap for dumping purposes
    // This avoids the intermediate vector allocation in GetAllKeyValuePai...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Timestamp`

```
 * ✓ Memory safety: Garbage collection prevents use-after-free
 * ✓ ABA protection: Timestamp-based GC prevents pointer reuse issues
 *
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Try`

```

    // Try read_map first (should succeed in most cases for read-heavy workloads)
    InnerMap *current_read = read_map_;
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## U

### `ULTRA`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `UPDATE`

```

    // ATOMIC UPDATE: Insert/replace in dirty_map
    // Readers won't see this until next swap operation
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `USE`

```
 *
 * OPTIMAL USE CASES:
 * ✓ Read-heavy workloads (inverted indexes, caches, lookup tables)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Ultra`

```

    // Ultra-fast read-only method for benchmarking - bypasses all RCU overhead
    Value *GetReadOnly(const Key &key);
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Unsafe`

```
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalidation: UnsafeIterator only safe in single-threaded context
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `UnsafeBegin`

```

    UnsafeIterator UnsafeBegin();
    UnsafeIterator UnsafeEnd();
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `UnsafeEnd`

```
    UnsafeIterator UnsafeBegin();
    UnsafeIterator UnsafeEnd();

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `UnsafeIterator`

```
//    - Swap latency: Large dirty_map_ copy can cause brief delays
//    - Iterator invalidation: UnsafeIterator only safe in single-threaded context
...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Update`

```
//
// 1. RCU (Read-Copy-Update) Pattern:
//    - Readers access read_map_ without locks (lock-free reads)
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Use`

```

    // Use bulk insert with transform iterator for dirty_map
    if (dirty_map_ && !dirty_map_->empty()) {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## V

### `Value`

```

export template <typename Key, typename Value>
class RcuMultiMap {
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `ValueOp`

```

    typedef void (*ValueOp)(const Value &value);

```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Very`

```
                    miss_time_++;
                    // Very conservative swap threshold - only when absolutely necessary
                    if (mis...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## W

### `WARNING`

```
typename RcuMap<Key, Value>::UnsafeIterator RcuMap<Key, Value>::UnsafeBegin() {
    // WARNING: This is unsafe and should only be used when no concurr...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `WITH`

```
 *
 * COMPARISON WITH ALTERNATIVES:
 * vs. std::map + shared_mutex:
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `WORKLOADS`

```
Value *RcuMap<Key, Value>::Get(const Key &key, bool update_access_time) {
    // ULTRA-OPTIMIZED RCU READ PATTERN FOR READ-HEAVY WORKLOADS:
    // Eli...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `WRITE`

```
void RcuMap<Key, Value>::Insert(const Key &key, const Value &value) {
    // WRITE OPERATION: All writes are serialized through dirty_lock_
    // Thi...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Worst`

```
 * - Best case: O(log n) lock-free read from read_map (excellent)
 * - Worst case: O(log n) + mutex acquisition for dirty_map check (good)
 * - Cache ...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Write`

```
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping mo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)

### `Writers`

```
//    - Readers access read_map_ without locks (lock-free reads)
//    - Writers modify dirty_map_ under mutex protection
//    - Periodic swapping mo...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


## Z

### `Zero`

```
Value *RcuMap<Key, Value>::GetWithRcuTime(const Key &key) {
    // ABSOLUTE FASTEST PATH: Zero overhead reads for maximum performance
    // This shou...
```

[↑ Back to docs](rcu_multimap_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
