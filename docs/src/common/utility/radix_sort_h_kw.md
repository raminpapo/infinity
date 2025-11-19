# Keywords Index: radix_sort.h

**Source:** `src/common/utility/radix_sort.h`
**Total Keywords:** 186

---


## A

### `Accumulate`

```

        // Accumulate cnt positions
        all_in_one_bucket = false;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `ahead`

```
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting as GE.
 * @param GE the functor used for testing ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `algorithm`

```
#include "builtin.h"
#include <algorithm>
#include <cstdint>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `all`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)

### `all_in_one_bucket`

```
    int shift_width = radix_bits - 8;
    for (bool all_in_one_bucket(true); all_in_one_bucket;) {
        while (radix_bits == 0) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `already`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `another`

```
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
 *            ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `are`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `area`

```
 * @param n number of data elements to sort
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `array`

```
 *                   becomes too high.
 * @param a Pointer to the start of the array to sort
 * @param n number of data elements to sort
```

[↑ Back to docs](radix_sort_h_docs.md)


## B

### `Base`

```
template <typename GR, typename T, int SHIFT>
class ShiftBasedRadixSorterBase {
protected:
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Builtin`

```
    if (used_bits != 0) {
        int msb = Builtin::msb(used_bits);
        return (msb + 8) & ~0x7;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `back`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `becomes`

```
 *                   lots of stack we try another algorithm if this
 *                   becomes too high.
 * @param a Pointer to the start of the arr...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `being`

```
/**
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorti...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `bits`

```
    size_t i = 0;
    uint32_t used_bits = 0;
    if (n > 3) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `bool`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `buffer`

```
        while (radix_bits == 0) {
            // no data left in scratch buffer; fill up with upto 32 new bits
            radix_bits = RadixFetch(a, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `builtin`

```

#include "builtin.h"
#include <algorithm>
```

[↑ Back to docs](radix_sort_h_docs.md)


## C

### `class`

```
    while (remain > 0) {
        // Find first uncompleted class
        while (ptr[i] == last[i + 1]) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `cnt`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `completed`

```
    while (remain > 0) {
        // Find first uncompleted class
        while (ptr[i] == last[i + 1]) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `const`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `contains`

```
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @par...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `continue`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `continue_after_radix_ends`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `correct`

```

        // Swap into correct class until cycle completed
        if (i != k) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `cstdint`

```
#include <algorithm>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `cstring`

```
#include <cstdint>
#include <cstring>
#include <functional>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `cycle`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)

### `cycles`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)


## D

### `data`

```
 * @param a Pointer to the start of the array to sort
 * @param n number of data elements to sort
 * @param radix_scratch scratch area for upto 32bits...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `done`

```
                    // everything has reached end-of-string terminating zero,
                    // so we are done sorting.
                    retur...
```

[↑ Back to docs](radix_sort_h_docs.md)


## E

### `element`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `elements`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `else`

```
                RadixSort(R, E, EE, stack_depth + 1, &a[l], c, &radix_scratch[l], radix_bits, insert_sort_level, topn - sum);
            } else {
   ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `end`

```
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached end-of-string terminating zero,
    ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `enure`

```
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting a...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `equal`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `everything`

```
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached end-of-string terminating zero,
    ...
```

[↑ Back to docs](radix_sort_h_docs.md)


## F

### `Find`

```
    while (remain > 0) {
        // Find first uncompleted class
        while (ptr[i] == last[i + 1]) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `fall`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `false`

```
        // Accumulate cnt positions
        all_in_one_bucket = false;
        last[0] = 0;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `fetch`

```
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting a...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `few`

```
    if (((stack_depth > 20) && (radix_bits == 0)) || (n < insert_sort_level)) {
        // switch to simpler sort if few elements
        if (n > 1) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `fill`

```
        while (radix_bits == 0) {
            // no data left in scratch buffer; fill up with upto 32 new bits
            radix_bits = RadixFetch(a, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `first`

```
    while (remain > 0) {
        // Find first uncompleted class
        while (ptr[i] == last[i + 1]) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `for`

```
    if (n > 3) {
        for (; i < n - 3; i += 4) {
            radix_scratch[i + 0] = R(a[i + 0]);
```

[↑ Back to docs](radix_sort_h_docs.md)

### `found`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `functional`

```
#include <cstring>
#include <functional>
#include <limits>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `functor`

```
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting a...
```

[↑ Back to docs](radix_sort_h_docs.md)


## G

### `GRE`

```
 **/
template <typename T, typename GR, typename GE, typename GRE>
void RadixSort(GR R,
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Grab`

```

        // Grab first element to move
        j = ptr[i];
```

[↑ Back to docs](radix_sort_h_docs.md)


## H

### `has`

```
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached end-of-string terminating zero,
    ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `have`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `high`

```
 *                   lots of stack we try another algorithm if this
 *                   becomes too high.
 * @param a Pointer to the start of the arr...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `how`

```
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @par...
```

[↑ Back to docs](radix_sort_h_docs.md)


## I

### `IDX`

```

template <typename GR, typename T, int IDX>
void RadixFetch2(GR R, size_t cnt[256], const T *a, size_t n) __attribute__((noinline));
```

[↑ Back to docs](radix_sort_h_docs.md)

### `implementation`

```
/**
 * radix sort implementation.
 *
```

[↑ Back to docs](radix_sort_h_docs.md)

### `include`

```

#include "builtin.h"
#include <algorithm>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `indicates`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](radix_sort_h_docs.md)

### `insert_sort_level`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `insertion`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `int`

```
#include <algorithm>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `into`

```

        // Swap into correct class until cycle completed
        if (i != k) {
```

[↑ Back to docs](radix_sort_h_docs.md)


## K

### `key`

```

    // Sort on next 8 bits of key
    for (size_t i(0), sum(0); (i < 256) && (sum < topn); i++) {
```

[↑ Back to docs](radix_sort_h_docs.md)


## L

### `LEN`

```

template <typename T, typename GR, typename GE, int LEN, int POS>
void RadixSortInternal(GR R, GE E, T *a, size_t n, unsigned int insert_sort_level, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `last`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `left`

```
        while (radix_bits == 0) {
            // no data left in scratch buffer; fill up with upto 32 new bits
            radix_bits = RadixFetch(a, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `level`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `limits`

```
#include <functional>
#include <limits>

```

[↑ Back to docs](radix_sort_h_docs.md)

### `lots`

```
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
 *            ...
```

[↑ Back to docs](radix_sort_h_docs.md)


## M

### `Must`

```
 * @param GE the functor used for testing if one object is orderers ahead of another.
 * @param SHIFT is the number of significant bits in the radix -...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `many`

```
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @par...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `max`

```
               unsigned insert_sort_level = 10,
               size_t topn = std::numeric_limits<size_t>::max()) {
    if (((stack_depth > 20) && (rad...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `memcpy`

```
    size_t i, j, k;
    memcpy(ptr, last, sizeof(ptr));
    i = 0;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `memset`

```
        shift_width = radix_bits - 8;
        memset(cnt, 0, sizeof(cnt));
        size_t i = 0;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `move`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `moved`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `msb`

```
    if (used_bits != 0) {
        int msb = Builtin::msb(used_bits);
        return (msb + 8) & ~0x7;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `multiple`

```
 * @param GE the functor used for testing if one object is orderers ahead of another.
 * @param SHIFT is the number of significant bits in the radix -...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `must`

```
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting a...
```

[↑ Back to docs](radix_sort_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](radix_sort_h_docs.md)

### `new`

```
        while (radix_bits == 0) {
            // no data left in scratch buffer; fill up with upto 32 new bits
            radix_bits = RadixFetch(a, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `next`

```

    // Sort on next 8 bits of key
    for (size_t i(0), sum(0); (i < 256) && (sum < topn); i++) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `noinline`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `number`

```
 * @param a Pointer to the start of the array to sort
 * @param n number of data elements to sort
 * @param radix_scratch scratch area for upto 32bits...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `numeric_limits`

```
               unsigned insert_sort_level = 10,
               size_t topn = std::numeric_limits<size_t>::max()) {
    if (((stack_depth > 20) && (rad...
```

[↑ Back to docs](radix_sort_h_docs.md)


## O

### `object`

```
/**
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorti...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `objects`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `once`

```
#pragma once

```

[↑ Back to docs](radix_sort_h_docs.md)

### `one`

```
    int shift_width = radix_bits - 8;
    for (bool all_in_one_bucket(true); all_in_one_bucket;) {
        while (radix_bits == 0) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `only`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `order`

```
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting as GE.
 * @param GE the functor used for testing ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `orderers`

```
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting as GE.
 * @param GE the functor used for testing ...
```

[↑ Back to docs](radix_sort_h_docs.md)


## P

### `POS`

```

template <typename T, typename GR, typename GE, int LEN, int POS>
void RadixSortInternal(GR R, GE E, T *a, size_t n, unsigned int insert_sort_level, ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Place`

```
            } while (i != k);
            // Place last element in cycle
            a[j] = swap;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Pointer`

```
 *                   becomes too high.
 * @param a Pointer to the start of the array to sort
 * @param n number of data elements to sort
```

[↑ Back to docs](radix_sort_h_docs.md)

### `param`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `permutation`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)

### `place`

```
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
    size_t ptr[256];
```

[↑ Back to docs](radix_sort_h_docs.md)

### `positions`

```

        // Accumulate cnt positions
        all_in_one_bucket = false;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](radix_sort_h_docs.md)

### `prefix`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `private`

```
template <typename T, typename GR, typename GE, int SHIFT, bool continue_after_radix_ends = false>
class ShiftBasedRadixSorter : private ShiftBasedRad...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `protected`

```
class ShiftBasedRadixSorterBase {
protected:
    static void RadixFetch(GR R, size_t cnt[256], const T *a, size_t n) __attribute__((noinline));
```

[↑ Back to docs](radix_sort_h_docs.md)

### `ptr`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `public`

```
class ShiftBasedRadixSorter : private ShiftBasedRadixSorterBase<GR, T, SHIFT> {
public:
    static size_t RadixSort(GR R, GE E, T *a, size_t n, unsign...
```

[↑ Back to docs](radix_sort_h_docs.md)


## R

### `RadixFetch`

```
template <typename T, typename GR>
unsigned int RadixFetch(T *a, size_t n, uint32_t *radix_scratch, GR R) __attribute__((noinline));

```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixFetch2`

```
template <typename GR, typename T, int IDX>
void RadixFetch2(GR R, size_t cnt[256], const T *a, size_t n) __attribute__((noinline));

```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixPrepare`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixSort`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixSortCore`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixSortInternal`

```
    static size_t RadixSort(GR R, GE E, T *a, size_t n, unsigned int insert_sort_level = 10, size_t topn = std::numeric_limits<size_t>::max());
    st...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixStableCore`

```
template <typename T, typename GR, int SHIFT>
void RadixStableCore(GR R, size_t ptr[256], const T *a, T *b, size_t n) __attribute__((noinline));

```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixStableSort`

```
template <typename T, typename GR, typename GE, int SHIFT>
T *RadixStableSortInternal(GR R, GE E, T *a, T *b, size_t n, unsigned int insert_sort_level...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `RadixStableSortInternal`

```
template <typename T, typename GR, typename GE, int SHIFT>
T *RadixStableSortInternal(GR R, GE E, T *a, T *b, size_t n, unsigned int insert_sort_level...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `radix`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `radix_bits`

```
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @par...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `radix_eof`

```
            if (radix_bits == 0) {
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached e...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `radix_scratch`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `reached`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `recursion`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `remain`

```
    i = 0;
    size_t remain = n;

```

[↑ Back to docs](radix_sort_h_docs.md)

### `representation`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `represents`

```
 * @param SHIFT is the number of significant bits in the radix - 8. Must a multiple of 8.
 * @param continue_after_radix_ends indicates if the radix o...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `return`

```
        int msb = Builtin::msb(used_bits);
        return (msb + 8) & ~0x7;
    }
```

[↑ Back to docs](radix_sort_h_docs.md)


## S

### `SHIFT`

```

template <typename GR, typename T, int SHIFT>
class ShiftBasedRadixSorterBase {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `ShiftBasedRadixSorter`

```
template <typename GR, typename T, int SHIFT>
class ShiftBasedRadixSorterBase {
protected:
```

[↑ Back to docs](radix_sort_h_docs.md)

### `ShiftBasedRadixSorterBase`

```
template <typename GR, typename T, int SHIFT>
class ShiftBasedRadixSorterBase {
protected:
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Sort`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `Swap`

```

        // Swap into correct class until cycle completed
        if (i != k) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `same`

```
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting a...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `scratch`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `shift_width`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `significant`

```
 * @param GE the functor used for testing if one object is orderers ahead of another.
 * @param SHIFT is the number of significant bits in the radix -...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `simple`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `simpler`

```
    if (((stack_depth > 20) && (radix_bits == 0)) || (n < insert_sort_level)) {
        // switch to simpler sort if few elements
        if (n > 1) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `since`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `size_t`

```

bool RadixPrepare(size_t n, size_t last[257], size_t ptr[256], size_t cnt[256]);

```

[↑ Back to docs](radix_sort_h_docs.md)

### `sizeof`

```
    size_t i, j, k;
    memcpy(ptr, last, sizeof(ptr));
    i = 0;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `sort`

```
/**
 * radix sort implementation.
 *
```

[↑ Back to docs](radix_sort_h_docs.md)

### `sorted`

```
/**
 * @param T the type of the object being sorted
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorti...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `sorting`

```
 * @param n number of data elements to sort
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `stable_sort`

```
                if (c > 1) {
                    std::stable_sort(b + l, b + l + c, E);
                }
```

[↑ Back to docs](radix_sort_h_docs.md)

### `stack`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `stack_depth`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `start`

```
 *                   becomes too high.
 * @param a Pointer to the start of the array to sort
 * @param n number of data elements to sort
```

[↑ Back to docs](radix_sort_h_docs.md)

### `static`

```
protected:
    static void RadixFetch(GR R, size_t cnt[256], const T *a, size_t n) __attribute__((noinline));
    static void RadixSortCore(GR R, size...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `std`

```
#include <algorithm>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `string`

```
#include <cstdint>
#include <cstring>
#include <functional>
```

[↑ Back to docs](radix_sort_h_docs.md)

### `sum`

```
    // Sort on next 8 bits of key
    for (size_t i(0), sum(0); (i < 256) && (sum < topn); i++) {
        const size_t l(last[i]);
```

[↑ Back to docs](radix_sort_h_docs.md)

### `swap`

```
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) {
    T temp, swap;
    // Go through all pe...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `switch`

```
    if (((stack_depth > 20) && (radix_bits == 0)) || (n < insert_sort_level)) {
        // switch to simpler sort if few elements
        if (n > 1) {
```

[↑ Back to docs](radix_sort_h_docs.md)


## T

### `T`

```

template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinli...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `temp`

```

template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinli...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `temp_k`

```
                temp = a[t];
                uint32_t temp_k(radix_scratch[t]);
                radix_scratch[t] = swapK;
```

[↑ Back to docs](radix_sort_h_docs.md)

### `template`

```

template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinli...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `terminating`

```
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached end-of-string terminating zero,
    ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `testing`

```
 * @param GR the functor used to fetch the number used for radix sorting. It must enure same sorting as GE.
 * @param GE the functor used for testing ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `that`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `the`

```
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
 *            ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `this`

```
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
 *            ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `through`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)

### `too`

```
 *                   lots of stack we try another algorithm if this
 *                   becomes too high.
 * @param a Pointer to the start of the arr...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `topn`

```
               unsigned insert_sort_level = 10,
               size_t topn = std::numeric_limits<size_t>::max()) {
    if (((stack_depth > 20) && (rad...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `true`

```
    int shift_width = radix_bits - 8;
    for (bool all_in_one_bucket(true); all_in_one_bucket;) {
        while (radix_bits == 0) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `try`

```
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
 *            ...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `type`

```

template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinli...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `typename`

```

template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinli...
```

[↑ Back to docs](radix_sort_h_docs.md)


## U

### `uint32_t`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `uncompleted`

```
    while (remain > 0) {
        // Find first uncompleted class
        while (ptr[i] == last[i + 1]) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `unsigned`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `until`

```
    T temp, swap;
    // Go through all permutation cycles until all
    // elements are moved or found to be already in place
```

[↑ Back to docs](radix_sort_h_docs.md)

### `upto`

```
 * @param n number of data elements to sort
 * @param radix_scratch scratch area for upto 32bits of sorting data
 * @param radix_bits how many bits of...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `used`

```
    size_t i = 0;
    uint32_t used_bits = 0;
    if (n > 3) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `used_bits`

```
    size_t i = 0;
    uint32_t used_bits = 0;
    if (n > 3) {
```

[↑ Back to docs](radix_sort_h_docs.md)

### `uses`

```
 *
 * @param stack_depth recursion level reached; since RadixSort uses
 *                   lots of stack we try another algorithm if this
```

[↑ Back to docs](radix_sort_h_docs.md)

### `using`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)


## V

### `void`

```
template <typename T>
void RadixSortCore(const size_t *last, T *a, size_t n, uint32_t *radix_scratch, unsigned int shift_width) __attribute__((noinlin...
```

[↑ Back to docs](radix_sort_h_docs.md)


## W

### `when`

```
 * @param radix_bits how many bits of sorting data radix_scratch contains
 * @param insert_sort_level when to fall back to simple insertion sort
 **/
```

[↑ Back to docs](radix_sort_h_docs.md)

### `while`

```

    while (remain > 0) {
        // Find first uncompleted class
```

[↑ Back to docs](radix_sort_h_docs.md)

### `will`

```
 * @param continue_after_radix_ends indicates if the radix only represents a prefix of the objects. If it is true we
 *        will continue using std...
```

[↑ Back to docs](radix_sort_h_docs.md)

### `with`

```
        while (radix_bits == 0) {
            // no data left in scratch buffer; fill up with upto 32 new bits
            radix_bits = RadixFetch(a, ...
```

[↑ Back to docs](radix_sort_h_docs.md)


## Z

### `zero`

```
                if (EE.alwaysEofOnCheck() || radix_eof(a, n, EE)) {
                    // everything has reached end-of-string terminating zero,
    ...
```

[↑ Back to docs](radix_sort_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
