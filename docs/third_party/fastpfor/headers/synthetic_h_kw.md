# Keywords Index: synthetic.h

**Source:** `third_party/fastpfor/headers/synthetic.h`
**Total Keywords:** 125

---


## A

### `Alistair`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `Anh`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)

### `and`

```
  for (size_t k = 0; k < N; ++k)
    ans[k] = rand() & mask;
  return ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `ans`

```
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
  std::vector<uint32_t, cacheallocator> ans(N);
  for (size_t k = 0; k < N; ++k)
```

[↑ Back to docs](synthetic_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)

### `assert`

```
    ans.reserve(N);
    assert(Max >= 1);

```

[↑ Back to docs](synthetic_h_docs.md)

### `assign`

```
        s.insert(rand.getValue(Max - 1));
      ans.assign(s.begin(), s.end());
      assert(N == ans.size());
```

[↑ Back to docs](synthetic_h_docs.md)


## B

### `begin`

```
        s.insert(rand.getValue(Max - 1));
      ans.assign(s.begin(), s.end());
      assert(N == ans.size());
```

[↑ Back to docs](synthetic_h_docs.md)

### `bit`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)


## C

### `ClusteredDataGenerator`

```
*/
class ClusteredDataGenerator {
public:
```

[↑ Back to docs](synthetic_h_docs.md)

### `cacheallocator`

```

std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `can`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `class`

```

class UniformDataGenerator {
public:
```

[↑ Back to docs](synthetic_h_docs.md)

### `clear`

```
      zetan = 1 / zeta(n, theta);
      proba.clear();
      proba.resize(n, 0);
```

[↑ Back to docs](synthetic_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](synthetic_h_docs.md)

### `common`

```
#include <set>
#include "common.h"
#include "util.h"
```

[↑ Back to docs](synthetic_h_docs.md)

### `compression`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `const`

```
std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
  std::vector<uint32_t, cacheallocator> ans(N);
```

[↑ Back to docs](synthetic_h_docs.md)

### `cut`

```
    }
    const uint32_t cut = N / 2 + unidg.rand.getValue(range - N);
    assert(cut >= N / 2);
```

[↑ Back to docs](synthetic_h_docs.md)


## D

### `define`

```
#ifndef SYNTHETICDATA_H_
#define SYNTHETICDATA_H_

```

[↑ Back to docs](synthetic_h_docs.md)

### `distinct`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `double`

```
    assert(Max - Min - cut >= N - N / 2);
    const double p = unidg.rand.getDouble();
    assert(p <= 1);
```

[↑ Back to docs](synthetic_h_docs.md)


## E

### `Exper`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)

### `elements`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `else`

```
      assert(c == ans.size());
    } else {
      std::set<uint32_t> s;
```

[↑ Back to docs](synthetic_h_docs.md)

### `end`

```
        s.insert(rand.getValue(Max - 1));
      ans.assign(s.begin(), s.end());
      assert(N == ans.size());
```

[↑ Back to docs](synthetic_h_docs.md)

### `endif`

```

#endif /* SYNTHETICDATA_H_ */

```

[↑ Back to docs](synthetic_h_docs.md)

### `enough`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `exception`

```
   * including Max
   * if it is not possible, an exception is thrown
   */
```

[↑ Back to docs](synthetic_h_docs.md)

### `excluded`

```

  // Max value is excluded from range
  template <class iterator>
```

[↑ Back to docs](synthetic_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](synthetic_h_docs.md)

### `February`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)

### `fill`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `for`

```
  std::vector<uint32_t, cacheallocator> ans(N);
  for (size_t k = 0; k < N; ++k)
    ans[k] = rand() & mask;
```

[↑ Back to docs](synthetic_h_docs.md)

### `from`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)


## G

### `generate`

```
std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
  std::vector<uint32_t, cacheallocator> ans(N);
```

[↑ Back to docs](synthetic_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)


## I

### `Index`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `ifndef`

```

#ifndef SYNTHETICDATA_H_
#define SYNTHETICDATA_H_
```

[↑ Back to docs](synthetic_h_docs.md)

### `impossible`

```
  // Max value is excluded from range
  // throws exception if impossible
  template <class iterator>
```

[↑ Back to docs](synthetic_h_docs.md)

### `include`

```

#include <vector>
#include <set>
```

[↑ Back to docs](synthetic_h_docs.md)

### `including`

```
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
   * if it is not possible, an exception is thrown
```

[↑ Back to docs](synthetic_h_docs.md)

### `init`

```

  void init(int _items, double _zipfianconstant = 1.0) {
    n = _items;
```

[↑ Back to docs](synthetic_h_docs.md)

### `insert`

```
      while (s.size() < Max - N)
        s.insert(rand.getValue(Max - 1));
      s.insert(Max);
```

[↑ Back to docs](synthetic_h_docs.md)

### `int`

```

std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `interval`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `items`

```

  void init(int _items, double _zipfianconstant = 1.0) {
    n = _items;
```

[↑ Back to docs](synthetic_h_docs.md)

### `iterator`

```
  // Max value is excluded from range
  template <class iterator>
  void fillUniform(iterator begin, iterator end, uint32_t Min, uint32_t Max) {
```

[↑ Back to docs](synthetic_h_docs.md)


## L

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)

### `long`

```
    double sum = 0;
    for (long i = 0; i < n; i++) {
      sum += 1.0 / (pow(static_cast<double>(i + 1), theta));
```

[↑ Back to docs](synthetic_h_docs.md)

### `lower_bound`

```
    const double u = rand.getDouble();
    return static_cast<int>(lower_bound(proba.begin(), proba.end(), u) -
                            proba.begi...
```

[↑ Back to docs](synthetic_h_docs.md)


## M

### `MAXVALUE`

```
  ZipfianGenerator zipf;
  const uint32_t MAXVALUE = 1U << 22;
  zipf.init(mask > MAXVALUE - 1 ? MAXVALUE : mask + 1, power);
```

[↑ Back to docs](synthetic_h_docs.md)

### `Map`

```
  int nextInt() {
    // Map z to the value
    const double u = rand.getDouble();
```

[↑ Back to docs](synthetic_h_docs.md)

### `Max`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `Min`

```
  template <class iterator>
  void fillUniform(iterator begin, iterator end, uint32_t Min, uint32_t Max) {
    std::vector<uint32_t, cacheallocator> v...
```

[↑ Back to docs](synthetic_h_docs.md)

### `Moffat`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `many`

```
    if (range < N)
      throw std::runtime_error("can't generate that many in small interval.");
    assert(range >= N);
```

[↑ Back to docs](synthetic_h_docs.md)

### `mask`

```
std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
  std::vector<uint32_t, cacheallocator> ans(N);
```

[↑ Back to docs](synthetic_h_docs.md)

### `memutil`

```
#include "mersenne.h"
#include "memutil.h"

```

[↑ Back to docs](synthetic_h_docs.md)

### `mersenne`

```
#include "util.h"
#include "mersenne.h"
#include "memutil.h"
```

[↑ Back to docs](synthetic_h_docs.md)


## N

### `NULL`

```
public:
  UniformDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
      : rand(seed) {}
```

[↑ Back to docs](synthetic_h_docs.md)

### `Ngoc`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](synthetic_h_docs.md)

### `not`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `nothing`

```
    if (N == 0)
      return ans; // nothing to do
    ans.reserve(N);
```

[↑ Back to docs](synthetic_h_docs.md)

### `numbers`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)


## P

### `Pract`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)

### `picked`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `possible`

```
   * including Max
   * if it is not possible, an exception is thrown
   */
```

[↑ Back to docs](synthetic_h_docs.md)

### `pow`

```
      for (uint32_t i = 1; i < n; ++i)
        proba[i] = proba[i - 1] + zetan / pow(i + 1, theta);
    } else {
```

[↑ Back to docs](synthetic_h_docs.md)

### `power`

```
std::vector<uint32_t, cacheallocator>
generateZipfianArray32(uint32_t N, double power,
                       const uint32_t mask = 0xFFFFFFFFU) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `proba`

```
  double zetan, theta;
  std::vector<double> proba;

```

[↑ Back to docs](synthetic_h_docs.md)

### `public`

```
class UniformDataGenerator {
public:
  UniformDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
```

[↑ Back to docs](synthetic_h_docs.md)


## R

### `Reference`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `rand`

```
  for (size_t k = 0; k < N; ++k)
    ans[k] = rand() & mask;
  return ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `range`

```

  // Max value is excluded from range
  template <class iterator>
```

[↑ Back to docs](synthetic_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](synthetic_h_docs.md)

### `reserve`

```
      return ans; // nothing to do
    ans.reserve(N);
    assert(Max >= 1);
```

[↑ Back to docs](synthetic_h_docs.md)

### `resize`

```
      s.insert(Max);
      ans.resize(N);
      uint32_t i = 0;
```

[↑ Back to docs](synthetic_h_docs.md)

### `return`

```
    ans[k] = rand() & mask;
  return ans;
}
```

[↑ Back to docs](synthetic_h_docs.md)

### `runtime_error`

```
    if (Max < N)
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
```

[↑ Back to docs](synthetic_h_docs.md)


## S

### `SYNTHETICDATA_H_`

```

#ifndef SYNTHETICDATA_H_
#define SYNTHETICDATA_H_
```

[↑ Back to docs](synthetic_h_docs.md)

### `Softw`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)

### `seed`

```
public:
  UniformDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
      : rand(seed) {}
```

[↑ Back to docs](synthetic_h_docs.md)

### `set`

```
#include <vector>
#include <set>
#include "common.h"
```

[↑ Back to docs](synthetic_h_docs.md)

### `size`

```
  std::vector<uint32_t, cacheallocator> ans(N);
  for (size_t k = 0; k < N; ++k)
    ans[k] = rand() & mask;
```

[↑ Back to docs](synthetic_h_docs.md)

### `size_t`

```
  std::vector<uint32_t, cacheallocator> ans(N);
  for (size_t k = 0; k < N; ++k)
    ans[k] = rand() & mask;
```

[↑ Back to docs](synthetic_h_docs.md)

### `small`

```
      throw std::runtime_error(
          "can't generate enough distinct elements in small interval");
    std::vector<uint32_t, cacheallocator> ans;
```

[↑ Back to docs](synthetic_h_docs.md)

### `static_cast`

```
public:
  UniformDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
      : rand(seed) {}
```

[↑ Back to docs](synthetic_h_docs.md)

### `std`

```

std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `sum`

```
  double zeta(int n, double theta) {
    double sum = 0;
    for (long i = 0; i < n; i++) {
```

[↑ Back to docs](synthetic_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](synthetic_h_docs.md)

### `template`

```
  // Max value is excluded from range
  template <class iterator>
  void fillUniform(iterator begin, iterator end, uint32_t Min, uint32_t Max) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `that`

```
    if (range < N)
      throw std::runtime_error("can't generate that many in small interval.");
    assert(range >= N);
```

[↑ Back to docs](synthetic_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](synthetic_h_docs.md)

### `theta`

```
  uint32_t n;
  double zetan, theta;
  std::vector<double> proba;
```

[↑ Back to docs](synthetic_h_docs.md)

### `throw`

```
   * including Max
   * if it is not possible, an exception is thrown
   */
```

[↑ Back to docs](synthetic_h_docs.md)

### `thrown`

```
   * including Max
   * if it is not possible, an exception is thrown
   */
```

[↑ Back to docs](synthetic_h_docs.md)

### `throws`

```
  // Max value is excluded from range
  // throws exception if impossible
  template <class iterator>
```

[↑ Back to docs](synthetic_h_docs.md)

### `time`

```
public:
  UniformDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
      : rand(seed) {}
```

[↑ Back to docs](synthetic_h_docs.md)


## U

### `UniformDataGenerator`

```

class UniformDataGenerator {
public:
```

[↑ Back to docs](synthetic_h_docs.md)

### `uint32_t`

```

std::vector<uint32_t, cacheallocator>
generateArray(uint32_t N, const uint32_t mask = 0xFFFFFFFFU) {
```

[↑ Back to docs](synthetic_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](synthetic_h_docs.md)

### `unidg`

```
public:
  UniformDataGenerator unidg;
  ClusteredDataGenerator(uint32_t seed = static_cast<uint32_t>(time(NULL)))
```

[↑ Back to docs](synthetic_h_docs.md)

### `uniformly`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `using`

```
/*
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
```

[↑ Back to docs](synthetic_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"
#include "mersenne.h"
```

[↑ Back to docs](synthetic_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)

### `value`

```

  // Max value is excluded from range
  template <class iterator>
```

[↑ Back to docs](synthetic_h_docs.md)

### `vector`

```

#include <vector>
#include <set>
```

[↑ Back to docs](synthetic_h_docs.md)

### `void`

```
  template <class iterator>
  void fillUniform(iterator begin, iterator end, uint32_t Min, uint32_t Max) {
    std::vector<uint32_t, cacheallocator> v...
```

[↑ Back to docs](synthetic_h_docs.md)


## W

### `while`

```
      std::set<uint32_t> s;
      while (s.size() < Max - N)
        s.insert(rand.getValue(Max - 1));
```

[↑ Back to docs](synthetic_h_docs.md)

### `with`

```
  /**
   * fill the vector with N numbers uniformly picked from  from 0 to Max, not
   * including Max
```

[↑ Back to docs](synthetic_h_docs.md)

### `words`

```
* Reference: Vo Ngoc Anh and Alistair Moffat. 2010. Index compression using
* 64-bit words. Softw. Pract. Exper.40, 2 (February 2010), 131-147.
*/
```

[↑ Back to docs](synthetic_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](synthetic_h_docs.md)


## Z

### `ZRandom`

```
  }
  ZRandom rand;
};
```

[↑ Back to docs](synthetic_h_docs.md)

### `ZipfianGenerator`

```

class ZipfianGenerator {
public:
```

[↑ Back to docs](synthetic_h_docs.md)

### `zeta`

```
  uint32_t n;
  double zetan, theta;
  std::vector<double> proba;
```

[↑ Back to docs](synthetic_h_docs.md)

### `zetan`

```
  uint32_t n;
  double zetan, theta;
  std::vector<double> proba;
```

[↑ Back to docs](synthetic_h_docs.md)

### `zipf`

```

  void init(int _items, double _zipfianconstant = 1.0) {
    n = _items;
```

[↑ Back to docs](synthetic_h_docs.md)


## _

### `_items`

```

  void init(int _items, double _zipfianconstant = 1.0) {
    n = _items;
```

[↑ Back to docs](synthetic_h_docs.md)

### `_zipfianconstant`

```

  void init(int _items, double _zipfianconstant = 1.0) {
    n = _items;
```

[↑ Back to docs](synthetic_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
