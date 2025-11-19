# Keywords Index: ring.cppm

**Source:** `src/storage/invertedindex/ring.cppm`
**Total Keywords:** 94

---


## A

### `allowed`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](ring_cppm_docs.md)


## B

### `batch`

```

    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
```

[↑ Back to docs](ring_cppm_docs.md)

### `begin`

```
        }
        // printf("%p Ring::Iterate begin off_ground_ %lu, off_filled_ %lu, off_ceiling_ %lu\n", this, off_ground_, off_filled_, off_ceiling...
```

[↑ Back to docs](ring_cppm_docs.md)

### `bool`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)


## C

### `cap_mask_`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `cap_shift`

```
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground_+2^cap_mask_)
    u64 ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `cap_shift_`

```
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground_+2^cap_mask_)
    u64 ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](ring_cppm_docs.md)

### `chrono`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `class`

```
export template <typename T>
class Ring {
private:
```

[↑ Back to docs](ring_cppm_docs.md)

### `clear`

```
    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `condition_variable`

```
private:
    std::condition_variable cv_full_;
    std::condition_variable cv_empty_;
```

[↑ Back to docs](ring_cppm_docs.md)

### `consecutive`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `cv_empty_`

```
    std::condition_variable cv_full_;
    std::condition_variable cv_empty_;
    std::mutex mutex_;
```

[↑ Back to docs](ring_cppm_docs.md)

### `cv_full_`

```
private:
    std::condition_variable cv_full_;
    std::condition_variable cv_empty_;
```

[↑ Back to docs](ring_cppm_docs.md)


## E

### `elem`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `element`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `elements`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `end`

```
        off_ground_ = off_filled_;
        // printf("%p Ring::Iterate end off_ground_ %lu, off_filled_ %lu, off_ceiling_ %lu\n", this, off_ground_, o...
```

[↑ Back to docs](ring_cppm_docs.md)

### `export`

```

export module infinity_core:ring;

```

[↑ Back to docs](ring_cppm_docs.md)


## F

### `for`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `func`

```

    void Iterate(std::function<void(T &)> func, bool wait_if_empty = true) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `function`

```

    void Iterate(std::function<void(T &)> func, bool wait_if_empty = true) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)


## G

### `Get`

```

    u64 Get(T &elem) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `GetBatch`

```

    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
```

[↑ Back to docs](ring_cppm_docs.md)

### `get`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)


## I

### `Iterate`

```

    void Iterate(std::function<void(T &)> func, bool wait_if_empty = true) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](ring_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](ring_cppm_docs.md)

### `infinity`

```

export module infinity_core:ring;

```

[↑ Back to docs](ring_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ring;

```

[↑ Back to docs](ring_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](ring_cppm_docs.md)

### `insert`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `inside`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `into`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `its`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)


## L

### `lock`

```
    void Put(u64 off, T elem) {
        std::unique_lock<std::mutex> lock(mutex_);
        assert(off_ground_ <= off_filled_ && off_filled_ <= off_cei...
```

[↑ Back to docs](ring_cppm_docs.md)


## M

### `max`

```
    u64 off_ground_;  // min element offset inside the ring
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // e...
```

[↑ Back to docs](ring_cppm_docs.md)

### `milliseconds`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `min`

```
    u64 cap_mask_;
    u64 off_ground_;  // min element offset inside the ring
    u64 off_ceiling_; // 1 + max element offset inside the ring
```

[↑ Back to docs](ring_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](ring_cppm_docs.md)

### `mutex`

```
    std::condition_variable cv_empty_;
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its of...
```

[↑ Back to docs](ring_cppm_docs.md)

### `mutex_`

```
    std::condition_variable cv_empty_;
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its of...
```

[↑ Back to docs](ring_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ring_cppm_docs.md)

### `next`

```
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) is a consecutive slice of ring, which should be
                ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `notify_all`

```
        if (off == off_ground_)
            cv_empty_.notify_all();
        // printf("%p Ring::Put off %lu, off_ground_ %lu, off_filled_ %lu, off_cei...
```

[↑ Back to docs](ring_cppm_docs.md)

### `number`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)


## O

### `obj`

```
        }
        T &obj = ring_buf_[off_ground_ & cap_mask_];
        elem = obj;
```

[↑ Back to docs](ring_cppm_docs.md)

### `off`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `off_ceiling_`

```
    u64 off_ground_;  // min element offset inside the ring
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // e...
```

[↑ Back to docs](ring_cppm_docs.md)

### `off_filled_`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `off_ground_`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `offset`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `operation`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)


## P

### `Put`

```

    void Put(u64 off, T elem) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `pred`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `printf`

```
            cv_empty_.notify_all();
        // printf("%p Ring::Put off %lu, off_ground_ %lu, off_filled_ %lu, off_ceiling_ %lu\n", this, off, off_gro...
```

[↑ Back to docs](ring_cppm_docs.md)

### `private`

```
class Ring {
private:
    std::condition_variable cv_full_;
```

[↑ Back to docs](ring_cppm_docs.md)

### `public`

```

public:
    Ring(u64 cap_shift) : cap_shift_(cap_shift), cap_mask_((1 << cap_shift) - 1), off_ground_(0), off_ceiling_(0), off_filled_(0), seq_get_(0...
```

[↑ Back to docs](ring_cppm_docs.md)

### `push_back`

```
            T &obj = ring_buf_[off & cap_mask_];
            batch.push_back(obj);
            obj = zero_;
```

[↑ Back to docs](ring_cppm_docs.md)


## R

### `Ring`

```
export template <typename T>
class Ring {
private:
```

[↑ Back to docs](ring_cppm_docs.md)

### `range`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `ready`

```
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) is a consecutive slice of ring, which should be
                ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `resize`

```
    Ring(u64 cap_shift) : cap_shift_(cap_shift), cap_mask_((1 << cap_shift) - 1), off_ground_(0), off_ceiling_(0), off_filled_(0), seq_get_(0) {
     ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `return`

```
        if (off < off_filled_)
            return;
        if (off >= off_ground_ + (1 << cap_shift_))
```

[↑ Back to docs](ring_cppm_docs.md)

### `ring`

```

export module infinity_core:ring;

```

[↑ Back to docs](ring_cppm_docs.md)

### `ring_buf_`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)


## S

### `Size`

```

    u64 Size() {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `seq`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)

### `seq_get_`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)

### `sequence`

```
                      // ready to next stage
    u64 seq_get_;     // sequence number of get operation
    T zero_{};
```

[↑ Back to docs](ring_cppm_docs.md)

### `should`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `size_t`

```

    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
```

[↑ Back to docs](ring_cppm_docs.md)

### `slice`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `stage`

```
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) is a consecutive slice of ring, which should be
                ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](ring_cppm_docs.md)


## T

### `template`

```

export template <typename T>
class Ring {
```

[↑ Back to docs](ring_cppm_docs.md)

### `the`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `this`

```
        if (off >= off_ground_ + (1 << cap_shift_))
            cv_full_.wait(lock, [this, off] { return off < off_ground_ + (1 << cap_shift_); });
  ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `true`

```

    void Iterate(std::function<void(T &)> func, bool wait_if_empty = true) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)

### `typename`

```

export template <typename T>
class Ring {
```

[↑ Back to docs](ring_cppm_docs.md)


## U

### `u64`

```
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground_+2^cap_mask_)
    u64 ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `unique_lock`

```
    void Put(u64 off, T elem) {
        std::unique_lock<std::mutex> lock(mutex_);
        assert(off_ground_ <= off_filled_ && off_filled_ <= off_cei...
```

[↑ Back to docs](ring_cppm_docs.md)


## V

### `vector`

```
    std::mutex mutex_;
    std::vector<T> ring_buf_; // An element is allowed to insert into the ring if its offset in inside [off_ground_, off_ground...
```

[↑ Back to docs](ring_cppm_docs.md)

### `void`

```

    void Put(u64 off, T elem) {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](ring_cppm_docs.md)


## W

### `wait`

```
        if (off >= off_ground_ + (1 << cap_shift_))
            cv_full_.wait(lock, [this, off] { return off < off_ground_ + (1 << cap_shift_); });
  ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `wait_for`

```
                return 0;
            bool pred = cv_empty_.wait_for(lock, std::chrono::milliseconds(wait_if_empty_ms), [this] { return off_ground_ < ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `wait_if_empty`

```

    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
```

[↑ Back to docs](ring_cppm_docs.md)

### `wait_if_empty_ms`

```

    u64 GetBatch(std::vector<T> &batch, size_t wait_if_empty_ms = 0) {
        batch.clear();
```

[↑ Back to docs](ring_cppm_docs.md)

### `which`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)

### `while`

```
            off_filled_++;
            while (off_filled_ < off_ceiling_ && ring_buf_[off_filled_ & cap_mask_] != zero_) {
                off_filled_...
```

[↑ Back to docs](ring_cppm_docs.md)

### `with`

```
    u64 off_ceiling_; // 1 + max element offset inside the ring
    u64 off_filled_;  // elements with offset inside range [off_ground_, off_filled_) ...
```

[↑ Back to docs](ring_cppm_docs.md)


## Z

### `zero_`

```
    u64 seq_get_;     // sequence number of get operation
    T zero_{};

```

[↑ Back to docs](ring_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
