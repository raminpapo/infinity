# Keywords Index: roaring_bitmap.cppm

**Source:** `src/storage/common/roaring_bitmap.cppm`
**Total Keywords:** 250

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Additional`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `access`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `add`

```
        }
        roaring_.add(row_index);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `all`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `all_true`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `all_true_flag`

```
        if constexpr (init_all_true) {
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_tru...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `all_true_flag_`

```
        if constexpr (init_all_true) {
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_tru...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `also`

```
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more space effici...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `array`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `auto`

```

    [[nodiscard]] inline auto count() const { return count_; }

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Begin`

```

    RoaringForwardIterator Begin() const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Bitmap`

```
template <bool init_all_true>
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Bitmask`

```

export using Bitmask = RoaringBitmap<true>;
export using Bitmap = RoaringBitmap<false>;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `begin`

```
        }
        return roaring_.begin();
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bitmap`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bitmaps`

```
        }
        // now two bitmaps have the same count of true values, and it is less than count_
        return roaring_ == other.roaring_;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bitmask`

```
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_true bitmask.");
            }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bool`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bound`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `break`

```
                    if (!func(i)) {
                        break;
                    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `buffer`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `bytes`

```

    // Estimated serialized size in bytes
    [[nodiscard]] i32 GetSizeInBytes() {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Convert`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `CountFalse`

```

    [[nodiscard]] inline u32 CountFalse() const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `CountTrue`

```

    [[nodiscard]] inline u32 CountTrue() const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `call`

```
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_true bitmask.");
            }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `called`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `calling`

```
     * Returns true if the result has at least one run container.  Additional
     * savings might be possible by calling shrinkToFit().
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `can`

```
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second parameter...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `cardinality`

```
        }
        return roaring_.cardinality() == count_;
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `char`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `const`

```

    explicit RoaringBitmap(const u32 count) : count_(count) {}

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `constexpr`

```
    RoaringForwardIterator Begin() const {
        if constexpr (init_all_true) {
            if (all_true_flag_.value) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `container`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `containers`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `contains`

```
        }
        return roaring_.contains(row_index);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `continue`

```
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false means th...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `convert`

```
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more space effici...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `count`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `count_`

```

    explicit RoaringBitmap(const u32 count) : count_(count) {}

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `croaring`

```

import :croaring;
import :infinity_exception;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## D

### `decltype`

```
        auto roaring_iterator = [](u32 value, void *func_ptr) -> bool {
            auto &f = *static_cast<std::remove_reference_t<decltype(func)> *>(...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `default`

```

    RoaringBitmap() = default;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `different`

```
        if (count_ != other.count_) {
            UnrecoverableError("RoaringBitmap::MergeAnd: RoaringBitmaps have different sizes");
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## E

### `End`

```

    RoaringForwardIterator &End() const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Estimated`

```

    // Estimated serialized size in bytes
    [[nodiscard]] i32 GetSizeInBytes() {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `each`

```
     * for all the values with ptr (can be NULL) as the second parameter of
     * each call.
     *
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `efficient`

```
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more space effici...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `elements`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `else`

```
            roaring_ = roaring::Roaring();
        } else {
            roaring_.addRange(0, count_);
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `end`

```
        }
        return roaring_.end();
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `explicit`

```

    explicit RoaringBitmap(const u32 count) : count_(count) {}

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `export`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## F

### `false`

```
template <>
struct OptionalAllTrueFlag<false> {};

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `fmt`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `format`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `friend`

```

    friend void swap(RoaringBitmap &left, RoaringBitmap &right) {
        using std::swap;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `from`

```
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more space effici...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `func`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `func_ptr`

```
        }
        auto roaring_iterator = [](u32 value, void *func_ptr) -> bool {
            auto &f = *static_cast<std::remove_reference_t<decltype(...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `function`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## G

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes
    [[nodiscard]] i32 GetSizeInBytes() {
        // try to optimize the bitmap
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## H

### `has`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `have`

```
        if (count_ != other.count_) {
            UnrecoverableError("RoaringBitmap::MergeAnd: RoaringBitmaps have different sizes");
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `IsAllTrue`

```

    [[nodiscard]] inline bool IsAllTrue() const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `IsTrue`

```

    [[nodiscard]] inline bool IsTrue(const u32 row_index) const {
        if (row_index >= count_) [[unlikely]] {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Iterate`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `i32`

```
    // Estimated serialized size in bytes
    [[nodiscard]] i32 GetSizeInBytes() {
        // try to optimize the bitmap
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `import`

```

import :croaring;
import :infinity_exception;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `infinity`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `infinity_exception`

```
import :croaring;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `init_all_true`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline auto count() const { return count_; }

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `inputs`

```
     * (true means that the iteration should continue while false means that it
     * should stop), and takes (uint32_t,void*) as inputs.
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `invocable`

```
     */
    void RoaringBitmapApplyFunc(std::invocable<u32> auto &&func) const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `iterate`

```
        };
        roaring_.iterate(roaring_iterator, &func);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `iteration`

```
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false means th...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `iterator`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `LOG_WARN`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `least`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `left`

```

    friend void swap(RoaringBitmap &left, RoaringBitmap &right) {
        using std::swap;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## M

### `MakeSharedAllFalse`

```

    static std::shared_ptr<RoaringBitmap> MakeSharedAllFalse(u32 count)
        requires(!init_all_true)
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `MakeSharedAllTrue`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `MergeAnd`

```

    void MergeAnd(const RoaringBitmap &other) {
        if (count_ != other.count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `MergeOr`

```

    void MergeOr(const RoaringBitmap &other) {
        if (count_ != other.count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `make_shared`

```
    {
        return std::make_shared<RoaringBitmap>(count);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `maxbytes`

```
    // Read from a serialized version
    static std::shared_ptr<RoaringBitmap> ReadAdv(const char *&ptr, i32 maxbytes) {
        if (maxbytes < 0) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `means`

```
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false means th...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `might`

```
     * Returns true if the result has at least one run container.  Additional
     * savings might be possible by calling shrinkToFit().
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `module`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `more`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## N

### `NULL`

```
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second parameter...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `need`

```
            if (all_true_flag_.value) {
                // no need to optimize
                return;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline auto count() const { return count_; }

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `now`

```
        }
        // now two bitmaps have the same count of true values, and it is less than count_
        return roaring_ == other.roaring_;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## O

### `OptionalAllTrueFlag`

```
template <bool init_all_true>
struct OptionalAllTrueFlag;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `once`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `one`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `operator`

```

    bool operator==(const RoaringBitmap &other) const {
        if (count_ != other.count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `optimize`

```
            if (all_true_flag_.value) {
                // no need to optimize
                return;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `other`

```

    void MergeAnd(const RoaringBitmap &other) {
        if (count_ != other.count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `other_count_true`

```
        const auto this_count_true = CountTrue();
        const auto other_count_true = other.CountTrue();
        if (this_count_true != other_count_...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `out`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## P

### `parameter`

```
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second parameter...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `pointer`

```
     *
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false m...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `possible`

```
     * Returns true if the result has at least one run container.  Additional
     * savings might be possible by calling shrinkToFit().
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `private`

```

private:
    void TryRemoveAllTrueFlag()
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `ptr`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## R

### `Read`

```

    // Read from a serialized version
    static std::shared_ptr<RoaringBitmap> ReadAdv(const char *&ptr, i32 maxbytes) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<RoaringBitmap> ReadAdv(const char *&ptr, i32 maxbytes) {
        if (maxbytes < 0) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `ReadBufAdv`

```
        }
        const u32 count = ReadBufAdv<u32>(ptr);
        maxbytes -= sizeof(u32);
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Returns`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Roaring`

```

export using RoaringForwardIterator = roaring::RoaringSetBitForwardIterator;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RoaringBitmap`

```
template <bool init_all_true>
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RoaringBitmapApplyFunc`

```
     */
    void RoaringBitmapApplyFunc(std::invocable<u32> auto &&func) const {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RoaringBitmaps`

```
        if (count_ != other.count_) {
            UnrecoverableError("RoaringBitmap::MergeAnd: RoaringBitmaps have different sizes");
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RoaringForwardIterator`

```

export using RoaringForwardIterator = roaring::RoaringSetBitForwardIterator;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RoaringSetBitForwardIterator`

```

export using RoaringForwardIterator = roaring::RoaringSetBitForwardIterator;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `RunOptimize`

```
     */
    inline void RunOptimize() {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `range`

```
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("RoaringBitmap::IsTrue: access row_index out of bound, row_index: {},...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `read`

```
        }
        bitmap->roaring_.read(ptr);
        ptr += size;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `reduce`

```
        ptr += size;
        // no need to reduce maxbytes
        return bitmap;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `remove`

```
        }
        roaring_.remove(row_index);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `remove_reference_t`

```
        auto roaring_iterator = [](u32 value, void *func_ptr) -> bool {
            auto &f = *static_cast<std::remove_reference_t<decltype(func)> *>(...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `requires`

```
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
    {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `result`

```
     * efficient; also convert from run containers when more space efficient.
     * Returns true if the result has at least one run container.  Addit...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `result_size`

```
        RunOptimize();
        i32 result_size = sizeof(count_);
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `return`

```
    {
        return std::make_shared<RoaringBitmap>(count);
    }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `returns`

```
     *
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false m...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `roaring`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `roaring_`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `roaring_bitmap`

```

export module infinity_core:roaring_bitmap;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `roaring_iterator`

```
     *
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false m...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `row_index`

```

    [[nodiscard]] inline bool IsTrue(const u32 row_index) const {
        if (row_index >= count_) [[unlikely]] {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `run`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Set`

```

export using RoaringForwardIterator = roaring::RoaringSetBitForwardIterator;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetAllFalse`

```

    inline void SetAllFalse() {
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetAllTrue`

```
            if (roaring_.cardinality() == count_) {
                SetAllTrue();
            }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetFalse`

```

    inline void SetFalse(const u32 row_index) {
        if (row_index >= count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetFalseRange`

```

    inline void SetFalseRange(const u32 start, const u32 end) {
        if (start >= end || end > count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetTrue`

```

    inline void SetTrue(const u32 row_index) {
        if (row_index >= count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `SetTrueRange`

```

    inline void SetTrueRange(const u32 start, const u32 end) {
        if (start >= end || end > count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Should`

```
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_true bitmask.");
            }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `same`

```
        }
        // now two bitmaps have the same count of true values, and it is less than count_
        return roaring_ == other.roaring_;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `savings`

```
     * Returns true if the result has at least one run container.  Additional
     * savings might be possible by calling shrinkToFit().
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `second`

```
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second parameter...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `serialized`

```

    // Estimated serialized size in bytes
    [[nodiscard]] i32 GetSizeInBytes() {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `shared_ptr`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `should`

```
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false means th...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `simply`

```
     *
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false m...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `size`

```
        if (count_ != other.count_) {
            UnrecoverableError("RoaringBitmap::MergeAnd: RoaringBitmaps have different sizes");
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `sizeof`

```
        RunOptimize();
        i32 result_size = sizeof(count_);
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `sizes`

```
        if (count_ != other.count_) {
            UnrecoverableError("RoaringBitmap::MergeAnd: RoaringBitmaps have different sizes");
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `start`

```

    inline void SetTrueRange(const u32 start, const u32 end) {
        if (start >= end || end > count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `static`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `static_cast`

```
        auto roaring_iterator = [](u32 value, void *func_ptr) -> bool {
            auto &f = *static_cast<std::remove_reference_t<decltype(func)> *>(...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `std`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `stop`

```
     * (true means that the iteration should continue while false means that it
     * should stop), and takes (uint32_t,void*) as inputs.
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `struct`

```
template <bool init_all_true>
struct OptionalAllTrueFlag;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `swap`

```

    friend void swap(RoaringBitmap &left, RoaringBitmap &right) {
        using std::swap;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## T

### `The`

```
    /**
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second p...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `TryRemoveAllTrueFlag`

```
        if constexpr (init_all_true) {
            TryRemoveAllTrueFlag();
        }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `takes`

```
     * (true means that the iteration should continue while false means that it
     * should stop), and takes (uint32_t,void*) as inputs.
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `template`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `than`

```
        }
        // now two bitmaps have the same count of true values, and it is less than count_
        return roaring_ == other.roaring_;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `that`

```
     *
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false m...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `this_count_true`

```
        }
        const auto this_count_true = CountTrue();
        const auto other_count_true = other.CountTrue();
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `true`

```

template <bool init_all_true>
struct OptionalAllTrueFlag;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `try`

```
    [[nodiscard]] i32 GetSizeInBytes() {
        // try to optimize the bitmap
        RunOptimize();
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `two`

```
        }
        // now two bitmaps have the same count of true values, and it is less than count_
        return roaring_ == other.roaring_;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `UnrecoverableError`

```
            if (all_true_flag_.value) {
                UnrecoverableError("Should not call Begin() for all_true bitmask.");
            }
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `u32`

```
struct RoaringBitmap {
    static std::shared_ptr<RoaringBitmap> MakeSharedAllTrue(u32 count)
        requires init_all_true
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `uint32_t`

```
     * (true means that the iteration should continue while false means that it
     * should stop), and takes (uint32_t,void*) as inputs.
     */
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `unlikely`

```
    [[nodiscard]] inline bool IsTrue(const u32 row_index) const {
        if (row_index >= count_) [[unlikely]] {
            LOG_WARN(fmt::format("Ro...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `using`

```

export using RoaringForwardIterator = roaring::RoaringSetBitForwardIterator;

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `valid`

```

    inline void Set(const u32 row_index, const bool valid) { valid ? SetTrue(row_index) : SetFalse(row_index); }

```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `value`

```
struct OptionalAllTrueFlag<true> {
    bool value = true;
};
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `values`

```
     * Iterate over the bitmap elements. The function iterator is called once
     * for all the values with ptr (can be NULL) as the second parameter...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `version`

```

    // Read from a serialized version
    static std::shared_ptr<RoaringBitmap> ReadAdv(const char *&ptr, i32 maxbytes) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `void`

```

    inline void SetTrue(const u32 row_index) {
        if (row_index >= count_) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `Write`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const {
        WriteBufAdv(ptr, count_);
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `WriteBufAdv`

```
    void WriteAdv(char *&ptr) const {
        WriteBufAdv(ptr, count_);
        if constexpr (init_all_true) {
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `when`

```
    /**
     * Convert array and bitmap containers to run containers when it is more
     * efficient; also convert from run containers when more spac...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `while`

```
     * roaring_iterator is simply a pointer to a function that returns bool
     * (true means that the iteration should continue while false means th...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `write`

```
        WriteBufAdv(ptr, size);
        roaring_.write(ptr);
        ptr += size;
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](roaring_bitmap_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
