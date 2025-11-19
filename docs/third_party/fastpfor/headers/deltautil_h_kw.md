# Keywords Index: deltautil.h

**Source:** `third_party/fastpfor/headers/deltautil.h`
**Total Keywords:** 303

---


## A

### `Aborting`

```
                        << std::endl;
              std::cerr << "Aborting!" << std::endl;
              return;
```

[↑ Back to docs](deltautil_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `Are`

```
        std::cout << "#\n#\n# you are providing sorted arrays, but you are not "
                     "requesting delta coding. Are you sure?\n#\n#\n"...
```

[↑ Back to docs](deltautil_h_docs.md)

### `actual`

```
            std::cout << "  expected: " << datas[k][i] << std::endl;
            std::cout << "    actual: " << recov[i] << std::endl;
            thr...
```

[↑ Back to docs](deltautil_h_docs.md)

### `algo`

```
 */
struct algostats {

```

[↑ Back to docs](deltautil_h_docs.md)

### `algostats`

```
 */
struct algostats {

```

[↑ Back to docs](deltautil_h_docs.md)

### `and`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `applied`

```
        std::cout
            << "# compressing the arrays themselves, no delta coding applied."
            << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `are`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `arrays`

```
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
      for (auto x : datas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `assert`

```
          end = datas[i].size();
        assert(datas[i].begin() + end <= datas[i].end());
        datas.push_back(T(datas[i].begin() + begin, datas[i...
```

[↑ Back to docs](deltautil_h_docs.md)

### `assign`

```
          nvalue = orignvalue;
          backupdata.assign(datas[k].begin(),
                            datas[k].end()); // making a copy to be safe
```

[↑ Back to docs](deltautil_h_docs.md)

### `auto`

```
    std::cout << "#" << std::endl;
    for (auto i = v.begin(); i != v.end(); ++i) {
      double deltaspeed_k =
```

[↑ Back to docs](deltautil_h_docs.md)

### `avoid`

```
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
 * misses.
```

[↑ Back to docs](deltautil_h_docs.md)


## B

### `BitWidthHistoGram`

```
    if (pp.displayhistogram) {
      BitWidthHistoGram hist;
      for (auto i = datas.begin(); i != datas.end(); ++i)
```

[↑ Back to docs](deltautil_h_docs.md)

### `Boytsov`

```

  // by Leonid Boytsov, revised by D. Lemire
  template <class T> static void deltaSIMD(T *pData, const size_t TotalQty) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `backupdata`

```
    container recovereds(maxlength + 2048 + 64);
    container backupdata;
    backupdata.reserve(maxlength + 2048 + 64);
```

[↑ Back to docs](deltautil_h_docs.md)

### `been`

```
            << std::endl;
      // we check whether it could have been applied...
      bool sorted = true;
```

[↑ Back to docs](deltautil_h_docs.md)

### `begin`

```
    std::cout << "#" << std::endl;
    for (auto i = v.begin(); i != v.end(); ++i) {
      double deltaspeed_k =
```

[↑ Back to docs](deltautil_h_docs.md)

### `bits`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `bitsperint`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `bitsperint_k`

```
          (k < i->inversedeltaspeed.size() ? i->inversedeltaspeed[k] : -1.0);
      double bitsperint_k =
          (k < i->bitsperint.size() ? i->bit...
```

[↑ Back to docs](deltautil_h_docs.md)

### `bogus`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `bool`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `break`

```
              sorted = false;
              break;
            }
```

[↑ Back to docs](deltautil_h_docs.md)

### `bug`

```
                    << recoveredsize << std::endl;
          throw std::logic_error("arrays don't have same size: bug.");
        }
```

[↑ Back to docs](deltautil_h_docs.md)

### `building`

```
    return;
  std::cout << "# building summary " << std::endl;
  size_t N = v[0].bitsperint.size();
```

[↑ Back to docs](deltautil_h_docs.md)

### `but`

```
            if (x[k] < x[k - 1]) {
              std::cerr << "Delta coding requested, but data is not sorted!"
                        << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)


## C

### `cache`

```
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
 * misses.
```

[↑ Back to docs](deltautil_h_docs.md)

### `catch`

```
      }
    } catch(...) {}
    }
```

[↑ Back to docs](deltautil_h_docs.md)

### `cerr`

```
            if (x[k] < x[k - 1]) {
              std::cerr << "Delta coding requested, but data is not sorted!"
                        << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `char`

```
    std::string n = name();
    char space = ' ';
    n.resize(k, space);
```

[↑ Back to docs](deltautil_h_docs.md)

### `check`

```
  }
  // for safety, we check the result:
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `checking`

```
      if (verbose)
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
```

[↑ Back to docs](deltautil_h_docs.md)

### `class`

```
 */
template <class T>
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `clock`

```
      std::cout << "#test " << (k + 1) << " of " << N << std::endl;
    std::cout << "#wall clock (delta mis, comp mis, decomp mis, idelta mis, "
    ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `codec`

```
#include "common.h"
#include "codecs.h"
#include "memutil.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "memutil.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `coding`

```
 * This class encodes and decode data using
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
```

[↑ Back to docs](deltautil_h_docs.md)

### `common`

```
#include <iomanip>
#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `comp`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `compentropy`

```

  processparameters(bool ndelta, bool fdisplay, bool dhisto, bool compentropy,
                    bool cumul, bool separate = false)
```

[↑ Back to docs](deltautil_h_docs.md)

### `compressing`

```
        std::cout
            << "# compressing the arrays themselves, no delta coding applied."
            << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `compression`

```
      std::cout
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
```

[↑ Back to docs](deltautil_h_docs.md)

### `compspeed`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `compspeed_k`

```
          (k < i->deltaspeed.size() ? i->deltaspeed[k] : -1.0);
      double compspeed_k = (k < i->compspeed.size() ? i->compspeed[k] : -1.0);
      d...
```

[↑ Back to docs](deltautil_h_docs.md)

### `comptime`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `computeentropy`

```
  bool displayhistogram;
  bool computeentropy;
  bool cumulative;
```

[↑ Back to docs](deltautil_h_docs.md)

### `const`

```
    if (datas[i].size() > MAXSIZE) {
      const size_t howmany = (datas[i].size() + MAXSIZE - 1) / MAXSIZE - 1;
      datas.reserve(datas.size() + ho...
```

[↑ Back to docs](deltautil_h_docs.md)

### `container`

```
  // a convenience function
  template <class container>
  static void process(std::vector<algostats> &myalgos,
```

[↑ Back to docs](deltautil_h_docs.md)

### `continue`

```
        if (datas[k].empty())
          continue;
        uint32_t *outp = &outs[k][0];
```

[↑ Back to docs](deltautil_h_docs.md)

### `convenience`

```

  // a convenience function
  template <class container>
```

[↑ Back to docs](deltautil_h_docs.md)

### `convenient`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `copy`

```
          backupdata.assign(datas[k].begin(),
                            datas[k].end()); // making a copy to be safe

```

[↑ Back to docs](deltautil_h_docs.md)

### `could`

```
            << std::endl;
      // we check whether it could have been applied...
      bool sorted = true;
```

[↑ Back to docs](deltautil_h_docs.md)

### `cout`

```
    return;
  std::cout << "# building summary " << std::endl;
  size_t N = v[0].bitsperint.size();
```

[↑ Back to docs](deltautil_h_docs.md)

### `cumul`

```
  bool computeentropy;
  bool cumulative;
  bool separatetimes;
```

[↑ Back to docs](deltautil_h_docs.md)

### `cumulative`

```
  bool computeentropy;
  bool cumulative;
  bool separatetimes;
```

[↑ Back to docs](deltautil_h_docs.md)


## D

### `DELTAUTIL_H_`

```

#ifndef DELTAUTIL_H_
#define DELTAUTIL_H_
```

[↑ Back to docs](deltautil_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `Delta`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `data`

```
template <class T>
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
  // possibly inefficient
```

[↑ Back to docs](deltautil_h_docs.md)

### `databits`

```
    if (pp.fulldisplay && pp.computeentropy)
      std::cout << " entropy  databits(entropy) ";

```

[↑ Back to docs](deltautil_h_docs.md)

### `datas`

```
template <class T>
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
  // possibly inefficient
```

[↑ Back to docs](deltautil_h_docs.md)

### `dec`

```
#include "common.h"
#include "codecs.h"
#include "memutil.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `decode`

```
/**
 * This class encodes and decode data using
 * an existing IntegerCODEC and delta coding.
```

[↑ Back to docs](deltautil_h_docs.md)

### `decomp`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `decompression`

```
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
          << std:...
```

[↑ Back to docs](deltautil_h_docs.md)

### `decompspeed`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `decompspeed_k`

```
      double compspeed_k = (k < i->compspeed.size() ? i->compspeed[k] : -1.0);
      double decompspeed_k =
          (k < i->decompspeed.size() ? i->...
```

[↑ Back to docs](deltautil_h_docs.md)

### `decomptime`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `define`

```
#ifndef DELTAUTIL_H_
#define DELTAUTIL_H_
#include <vector>
```

[↑ Back to docs](deltautil_h_docs.md)

### `defined`

```
      bool sorted = true;
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored                  ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `delta`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `deltaspeed`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `deltaspeed_k`

```
    for (auto i = v.begin(); i != v.end(); ++i) {
      double deltaspeed_k =
          (k < i->deltaspeed.size() ? i->deltaspeed[k] : -1.0);
```

[↑ Back to docs](deltautil_h_docs.md)

### `deltatime`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `designed`

```

  //  Original designed by Vasily Volkov, improved by D. Lemire
  template <class T> static void fastinverseDelta(T *data, const size_t size) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `dhisto`

```

  processparameters(bool ndelta, bool fdisplay, bool dhisto, bool compentropy,
                    bool cumul, bool separate = false)
```

[↑ Back to docs](deltautil_h_docs.md)

### `diagnostic`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored                                            ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `difference`

```
          if (datas[k][i] != recov[i]) {
            std::cout << "difference at index " << i << ":" << std::endl;
            std::cout << "  expecte...
```

[↑ Back to docs](deltautil_h_docs.md)

### `display`

```
  bool needtodelta;
  bool fulldisplay;
  bool displayhistogram;
```

[↑ Back to docs](deltautil_h_docs.md)

### `displayhistogram`

```
  bool fulldisplay;
  bool displayhistogram;
  bool computeentropy;
```

[↑ Back to docs](deltautil_h_docs.md)

### `don`

```
                    << recoveredsize << std::endl;
          throw std::logic_error("arrays don't have same size: bug.");
        }
```

[↑ Back to docs](deltautil_h_docs.md)

### `double`

```

  std::vector<double> deltaspeed;
  std::vector<double> compspeed;
```

[↑ Back to docs](deltautil_h_docs.md)


## E

### `EntropyRecorder`

```
          << std::endl;
    EntropyRecorder er;
    if (pp.computeentropy) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `each`

```
      std::cout
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
```

[↑ Back to docs](deltautil_h_docs.md)

### `eat`

```
      for (auto i = datas.begin(); i != datas.end(); ++i)
        hist.eatIntegers(*i);
      hist.display("#");
```

[↑ Back to docs](deltautil_h_docs.md)

### `else`

```
                  << std::endl;
      } else {
        std::cout << std::setw(7) << input / a.comptime << " " << std::setw(7)
```

[↑ Back to docs](deltautil_h_docs.md)

### `empty`

```
inline void summarize(std::vector<algostats> &v, std::string prefix = "#") {
  if (v.empty())
    return;
```

[↑ Back to docs](deltautil_h_docs.md)

### `enc`

```
  }
  std::cout << " codec:                                  enc/mis dec/mis "
               "bits/i enc(ms) dec(ms)"
```

[↑ Back to docs](deltautil_h_docs.md)

### `encodes`

```
/**
 * This class encodes and decode data using
 * an existing IntegerCODEC and delta coding.
```

[↑ Back to docs](deltautil_h_docs.md)

### `end`

```
  std::string name() {
    // if SIMDDeltas is "true", we prepend @
    if (SIMDDeltas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `endif`

```
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#endif
      for (auto &x : datas)
```

[↑ Back to docs](deltautil_h_docs.md)

### `endl`

```
    return;
  std::cout << "# building summary " << std::endl;
  size_t N = v[0].bitsperint.size();
```

[↑ Back to docs](deltautil_h_docs.md)

### `entropy`

```
#include "memutil.h"
#include "entropy.h"
#include "ztimer.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `enum`

```
    // pp.needtodelta = false;
    enum { verbose = false };
    if (datas.empty() || myalgos.empty())
```

[↑ Back to docs](deltautil_h_docs.md)

### `equal`

```
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `every`

```
/**
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
```

[↑ Back to docs](deltautil_h_docs.md)

### `exception`

```
#include <vector>
#include <exception>
#include <iostream>
```

[↑ Back to docs](deltautil_h_docs.md)

### `existing`

```
 * This class encodes and decode data using
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
```

[↑ Back to docs](deltautil_h_docs.md)

### `expected`

```
        if (recoveredsize != datas[k].size()) {
          std::cerr << " expected size of " << datas[k].size() << " got "
                    << recov...
```

[↑ Back to docs](deltautil_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](deltautil_h_docs.md)

### `false`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `fdisplay`

```

  processparameters(bool ndelta, bool fdisplay, bool dhisto, bool compentropy,
                    bool cumul, bool separate = false)
```

[↑ Back to docs](deltautil_h_docs.md)

### `file`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `fixed`

```
    if (totTime > 0 && a.input > 0) {
      std::cout << " " << std::setprecision(1) << std::fixed << a.name(40);
      double input = static_cast<dou...
```

[↑ Back to docs](deltautil_h_docs.md)

### `for`

```
  size_t N = v[0].bitsperint.size();
  for (size_t k = 0; k < N; ++k) {
    std::cout << "###################" << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `fulldisplay`

```
  bool needtodelta;
  bool fulldisplay;
  bool displayhistogram;
```

[↑ Back to docs](deltautil_h_docs.md)

### `function`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `functions`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)


## G

### `GCC`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored                                            ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `Good`

```
      if (verbose)
        std::cout << " arrays are indeed sorted. Good." << std::endl;
    } else {
```

[↑ Back to docs](deltautil_h_docs.md)

### `generated`

```
      if (pp.fulldisplay)
        std::cout << "# generated " << er.totallength << " integers"
                  << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `get`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `give`

```
      std::cout
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
```

[↑ Back to docs](deltautil_h_docs.md)

### `got`

```
        if (recoveredsize != datas[k].size()) {
          std::cerr << " expected size of " << datas[k].size() << " got "
                    << recov...
```

[↑ Back to docs](deltautil_h_docs.md)


## H

### `has`

```
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
```

[↑ Back to docs](deltautil_h_docs.md)

### `have`

```
      if (verbose)
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
```

[↑ Back to docs](deltautil_h_docs.md)

### `having`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `hist`

```
  bool fulldisplay;
  bool displayhistogram;
  bool computeentropy;
```

[↑ Back to docs](deltautil_h_docs.md)

### `howmany`

```
    if (datas[i].size() > MAXSIZE) {
      const size_t howmany = (datas[i].size() + MAXSIZE - 1) / MAXSIZE - 1;
      datas.reserve(datas.size() + ho...
```

[↑ Back to docs](deltautil_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)


## I

### `IntegerCODEC`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `idelta`

```
      std::cout << "#test " << (k + 1) << " of " << N << std::endl;
    std::cout << "#wall clock (delta mis, comp mis, decomp mis, idelta mis, "
    ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `ifndef`

```

#ifndef DELTAUTIL_H_
#define DELTAUTIL_H_
```

[↑ Back to docs](deltautil_h_docs.md)

### `ignored`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored                                            ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `impossible`

```
    if (size == 0)
      throw std::runtime_error("delta coding impossible with no value!");
    for (size_t i = size - 1; i > 0; --i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `improved`

```

  //  Original designed by Vasily Volkov, improved by D. Lemire
  template <class T> static void fastinverseDelta(T *data, const size_t size) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `include`

```
#define DELTAUTIL_H_
#include <vector>
#include <exception>
```

[↑ Back to docs](deltautil_h_docs.md)

### `indeed`

```
      if (verbose)
        std::cout << " arrays are indeed sorted. Good." << std::endl;
    } else {
```

[↑ Back to docs](deltautil_h_docs.md)

### `index`

```
          if (datas[k][i] != recov[i]) {
            std::cout << "difference at index " << i << ":" << std::endl;
            std::cout << "  expecte...
```

[↑ Back to docs](deltautil_h_docs.md)

### `inefficient`

```
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
  // possibly inefficient
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `inline`

```

inline void summarize(std::vector<algostats> &v, std::string prefix = "#") {
  if (v.empty())
```

[↑ Back to docs](deltautil_h_docs.md)

### `input`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `int`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `integer`

```
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
          << std:...
```

[↑ Back to docs](deltautil_h_docs.md)

### `integers`

```
      if (pp.fulldisplay)
        std::cout << "# generated " << er.totallength << " integers"
                  << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `inversedeltaspeed`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `inversedeltaspeed_k`

```
          (k < i->decompspeed.size() ? i->decompspeed[k] : -1.0);
      double inversedeltaspeed_k =
          (k < i->inversedeltaspeed.size() ? i->i...
```

[↑ Back to docs](deltautil_h_docs.md)

### `inversedeltatime`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `iomanip`

```
#include <iostream>
#include <iomanip>
#include "common.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `iostream`

```
#include <exception>
#include <iostream>
#include <iomanip>
```

[↑ Back to docs](deltautil_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `Leonid`

```

  // by Leonid Boytsov, revised by D. Lemire
  template <class T> static void deltaSIMD(T *pData, const size_t TotalQty) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `last`

```

    __m128i last = _mm_setzero_si128();
    while (pCurr < pEnd) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `less`

```
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
```

[↑ Back to docs](deltautil_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `logic_error`

```
                    << recoveredsize << std::endl;
          throw std::logic_error("arrays don't have same size: bug.");
        }
```

[↑ Back to docs](deltautil_h_docs.md)

### `loop`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)


## M

### `MAXSIZE`

```
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
```

[↑ Back to docs](deltautil_h_docs.md)

### `made`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `making`

```
          backupdata.assign(datas[k].begin(),
                            datas[k].end()); // making a copy to be safe

```

[↑ Back to docs](deltautil_h_docs.md)

### `max`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `maxlength`

```
    size_t totallength = 0;
    size_t maxlength = 0;
    std::vector<container> outs(datas.size());
```

[↑ Back to docs](deltautil_h_docs.md)

### `memutil`

```
#include "codecs.h"
#include "memutil.h"
#include "entropy.h"
```

[↑ Back to docs](deltautil_h_docs.md)

### `million`

```
      std::cout
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
```

[↑ Back to docs](deltautil_h_docs.md)

### `mis`

```
      std::cout << "#test " << (k + 1) << " of " << N << std::endl;
    std::cout << "#wall clock (delta mis, comp mis, decomp mis, idelta mis, "
    ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `misses`

```
 * It organizes the data by pages to avoid cache
 * misses.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `modified`

```

  // by Leonid Boytsov, modified by D. Lemire
  template <class T>
```

[↑ Back to docs](deltautil_h_docs.md)

### `myalgos`

```
  template <class container>
  static void process(std::vector<algostats> &myalgos,
                      const std::vector<container> &datas,
```

[↑ Back to docs](deltautil_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](deltautil_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](deltautil_h_docs.md)

### `ndelta`

```

  processparameters(bool ndelta, bool fdisplay, bool dhisto, bool compentropy,
                    bool cumul, bool separate = false)
```

[↑ Back to docs](deltautil_h_docs.md)

### `necessarily`

```
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `need`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `needed`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `needtodelta`

```
struct processparameters {
  bool needtodelta;
  bool fulldisplay;
```

[↑ Back to docs](deltautil_h_docs.md)

### `not`

```
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `nvalue`

```
    }
    std::vector<size_t> nvalues(datas.size());
    container recovereds(maxlength + 2048 + 64);
```

[↑ Back to docs](deltautil_h_docs.md)

### `nvalues`

```
    }
    std::vector<size_t> nvalues(datas.size());
    container recovereds(maxlength + 2048 + 64);
```

[↑ Back to docs](deltautil_h_docs.md)


## O

### `Original`

```

  //  Original designed by Vasily Volkov, improved by D. Lemire
  template <class T> static void fastinverseDelta(T *data, const size_t size) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `optimizations`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `organizes`

```
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
 * misses.
```

[↑ Back to docs](deltautil_h_docs.md)

### `orignvalue`

```
        nvalue = outs[k].size();
        const size_t orignvalue = nvalue;
        {
```

[↑ Back to docs](deltautil_h_docs.md)

### `otherwise`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `outp`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `output`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `outs`

```
    size_t maxlength = 0;
    std::vector<container> outs(datas.size());
    for (size_t k = 0; k < datas.size(); ++k) {
```

[↑ Back to docs](deltautil_h_docs.md)


## P

### `pages`

```
 * an existing IntegerCODEC and delta coding.
 * It organizes the data by pages to avoid cache
 * misses.
```

[↑ Back to docs](deltautil_h_docs.md)

### `per`

```
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
      ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `pop`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic pop
#endif
```

[↑ Back to docs](deltautil_h_docs.md)

### `possibly`

```
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
  // possibly inefficient
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `pragma`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored                                            ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `prefix`

```

inline void summarize(std::vector<algostats> &v, std::string prefix = "#") {
  if (v.empty())
```

[↑ Back to docs](deltautil_h_docs.md)

### `prepend`

```
  std::string name() {
    // if SIMDDeltas is "true", we prepend @
    if (SIMDDeltas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `process`

```

struct processparameters {
  bool needtodelta;
```

[↑ Back to docs](deltautil_h_docs.md)

### `processparameters`

```

struct processparameters {
  bool needtodelta;
```

[↑ Back to docs](deltautil_h_docs.md)

### `providing`

```
      if (sorted) {
        std::cout << "#\n#\n# you are providing sorted arrays, but you are not "
                     "requesting delta coding. Ar...
```

[↑ Back to docs](deltautil_h_docs.md)

### `public`

```
class Delta {
public:
  //  by D. Lemire
```

[↑ Back to docs](deltautil_h_docs.md)

### `push_back`

```
        assert(datas[i].begin() + end <= datas[i].end());
        datas.push_back(T(datas[i].begin() + begin, datas[i].begin() + end));
      }
```

[↑ Back to docs](deltautil_h_docs.md)


## Q

### `Qty4`

```

    const size_t Qty4 = TotalQty / 4;
    __m128i *pCurr = reinterpret_cast<__m128i *>(pData);
```

[↑ Back to docs](deltautil_h_docs.md)


## R

### `recov`

```
    std::vector<size_t> nvalues(datas.size());
    container recovereds(maxlength + 2048 + 64);
    container backupdata;
```

[↑ Back to docs](deltautil_h_docs.md)

### `recovereds`

```
    std::vector<size_t> nvalues(datas.size());
    container recovereds(maxlength + 2048 + 64);
    container backupdata;
```

[↑ Back to docs](deltautil_h_docs.md)

### `recoveredsize`

```
        nvalue = nvalues[k];
        size_t recoveredsize = datas[k].size();
        assert(recoveredsize > 0);
```

[↑ Back to docs](deltautil_h_docs.md)

### `reinterpret_cast`

```
    const size_t Qty4 = TotalQty / 4;
    __m128i *pCurr = reinterpret_cast<__m128i *>(pData);
    const __m128i *pEnd = pCurr + Qty4;
```

[↑ Back to docs](deltautil_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `remains`

```
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `replaces`

```
/**
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
```

[↑ Back to docs](deltautil_h_docs.md)

### `requested`

```
      if (verbose)
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
```

[↑ Back to docs](deltautil_h_docs.md)

### `requesting`

```
        std::cout << "#\n#\n# you are providing sorted arrays, but you are not "
                     "requesting delta coding. Are you sure?\n#\n#\n"...
```

[↑ Back to docs](deltautil_h_docs.md)

### `reserve`

```
      const size_t howmany = (datas[i].size() + MAXSIZE - 1) / MAXSIZE - 1;
      datas.reserve(datas.size() + howmany);
      for (size_t j = 0; j < ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `reset`

```
          if (pp.needtodelta) {
            z.reset();
            if (SIMDDeltas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `resize`

```
    char space = ' ';
    n.resize(k, space);
    return n;
```

[↑ Back to docs](deltautil_h_docs.md)

### `result`

```
  }
  // for safety, we check the result:
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `return`

```
    if (SIMDDeltas) {
      return "@" + algo->name();
    }
```

[↑ Back to docs](deltautil_h_docs.md)

### `reusable`

```
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `revised`

```

  // by Leonid Boytsov, revised by D. Lemire
  template <class T> static void deltaSIMD(T *pData, const size_t TotalQty) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `runtime_error`

```
    if (size == 0)
      throw std::runtime_error("delta coding impossible with no value!");
    for (size_t i = size - 1; i > 0; --i) {
```

[↑ Back to docs](deltautil_h_docs.md)


## S

### `SIMD`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `SIMDDeltas`

```
        bitsperint(), deltatime(0), comptime(0), decomptime(0),
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name...
```

[↑ Back to docs](deltautil_h_docs.md)

### `safe`

```
  }
  // for safety, we check the result:
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `safety`

```
  }
  // for safety, we check the result:
  for (size_t i = 0; i < datas.size(); ++i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `same`

```
                    << recoveredsize << std::endl;
          throw std::logic_error("arrays don't have same size: bug.");
        }
```

[↑ Back to docs](deltautil_h_docs.md)

### `scheme`

```
      std::cout
          << "# for each scheme we give compression speed (million int./s)"
             " decompression speed and bits per integer"
```

[↑ Back to docs](deltautil_h_docs.md)

### `separate`

```
  bool cumulative;
  bool separatetimes;

```

[↑ Back to docs](deltautil_h_docs.md)

### `separatetimes`

```
  bool cumulative;
  bool separatetimes;

```

[↑ Back to docs](deltautil_h_docs.md)

### `series`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `setprecision`

```
          (k < i->bitsperint.size() ? i->bitsperint[k] : -1.0);
      std::cout << prefix << std::setprecision(4) << i->name(40) << " \t "
           ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `setw`

```
      } else {
        std::cout << std::setw(7) << input / a.comptime << " " << std::setw(7)
                  << input / a.decomptime << " " << std:...
```

[↑ Back to docs](deltautil_h_docs.md)

### `shared_ptr`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `simd`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `simple`

```
        if (verbose)
          std::cout << "# I verified that the arrays are not sorted so simple "
                       "delta coding is unapplica...
```

[↑ Back to docs](deltautil_h_docs.md)

### `size`

```
  }
  std::string name(size_t k) {
    std::string n = name();
```

[↑ Back to docs](deltautil_h_docs.md)

### `size_t`

```
  }
  std::string name(size_t k) {
    std::string n = name();
```

[↑ Back to docs](deltautil_h_docs.md)

### `sorted`

```
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
      for (auto x : datas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `space`

```

namespace FastPForLib {

```

[↑ Back to docs](deltautil_h_docs.md)

### `speed`

```
  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
     ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `split`

```
template <class T>
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
  // possibly inefficient
```

[↑ Back to docs](deltautil_h_docs.md)

### `static`

```
      std::cout << " " << std::setprecision(1) << std::fixed << a.name(40);
      double input = static_cast<double>(a.input);
      if (deltaTime > 0...
```

[↑ Back to docs](deltautil_h_docs.md)

### `static_cast`

```
      std::cout << " " << std::setprecision(1) << std::fixed << a.name(40);
      double input = static_cast<double>(a.input);
      if (deltaTime > 0...
```

[↑ Back to docs](deltautil_h_docs.md)

### `std`

```

  algostats(std::shared_ptr<IntegerCODEC> &a, bool simd = false)
      : algo(a), deltaspeed(), compspeed(), decompspeed(), inversedeltaspeed(),
```

[↑ Back to docs](deltautil_h_docs.md)

### `string`

```
        inversedeltatime(0), output(), input(), SIMDDeltas(simd) {}
  std::string name() {
    // if SIMDDeltas is "true", we prepend @
```

[↑ Back to docs](deltautil_h_docs.md)

### `struct`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `structures`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `summarize`

```

inline void summarize(std::vector<algostats> &v, std::string prefix = "#") {
  if (v.empty())
```

[↑ Back to docs](deltautil_h_docs.md)

### `summary`

```
    return;
  std::cout << "# building summary " << std::endl;
  size_t N = v[0].bitsperint.size();
```

[↑ Back to docs](deltautil_h_docs.md)

### `sure`

```
        std::cout << "#\n#\n# you are providing sorted arrays, but you are not "
                     "requesting delta coding. Are you sure?\n#\n#\n"...
```

[↑ Back to docs](deltautil_h_docs.md)

### `sz0`

```
    const size_t UnrollQty = 4;
    const size_t sz0 =
        (size / UnrollQty) * UnrollQty; // equal to 0, if size < UnrollQty
```

[↑ Back to docs](deltautil_h_docs.md)


## T

### `T`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `TotalQty`

```

  template <class T> static void fastDelta(T *pData, const size_t TotalQty) {
    if (TotalQty < 5) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `TotalTimes`

```
                  << static_cast<double>(a.output) * 32.0 / input << " \t\t"
                  << "TotalTimes (ms):  "
                  << static_cas...
```

[↑ Back to docs](deltautil_h_docs.md)

### `takes`

```
/**
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
```

[↑ Back to docs](deltautil_h_docs.md)

### `template`

```
 */
template <class T>
void splitLongArrays(std::vector<T> &datas, size_t MAXSIZE = 65536) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `test`

```
    if (N > 1)
      std::cout << "#test " << (k + 1) << " of " << N << std::endl;
    std::cout << "#wall clock (delta mis, comp mis, decomp mis, ide...
```

[↑ Back to docs](deltautil_h_docs.md)

### `than`

```
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
```

[↑ Back to docs](deltautil_h_docs.md)

### `that`

```
        if (verbose)
          std::cout << "# I verified that the arrays are not sorted so simple "
                       "delta coding is unapplica...
```

[↑ Back to docs](deltautil_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `themselves`

```
        std::cout
            << "# compressing the arrays themselves, no delta coding applied."
            << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `though`

```
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `throw`

```
    if (size == 0)
      throw std::runtime_error("delta coding impossible with no value!");
    for (size_t i = size - 1; i > 0; --i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `timemscomp`

```
      double timemsdecomp = 0;
      double timemscomp = 0;
      double timemsdelta = 0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `timemsdecomp`

```
      size_t totalcompressed = 0;
      double timemsdecomp = 0;
      double timemscomp = 0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `timemsdelta`

```
      double timemscomp = 0;
      double timemsdelta = 0;
      double timemsinversedelta = 0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `timemsinversedelta`

```
      double timemsdelta = 0;
      double timemsinversedelta = 0;
      for (size_t k = 0; k < datas.size(); ++k) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `totalcompressed`

```
      size_t nvalue;
      size_t totalcompressed = 0;
      double timemsdecomp = 0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `totallength`

```
      if (pp.fulldisplay)
        std::cout << "# generated " << er.totallength << " integers"
                  << std::endl;
```

[↑ Back to docs](deltautil_h_docs.md)

### `true`

```
  std::string name() {
    // if SIMDDeltas is "true", we prepend @
    if (SIMDDeltas) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `try`

```
    for (auto i = myalgos.begin(); i != myalgos.end(); ++i) {
      try {
      IntegerCODEC &c = *(i->algo);
```

[↑ Back to docs](deltautil_h_docs.md)


## U

### `UnrollQty`

```
      return;
    const size_t UnrollQty = 4;
    const size_t sz0 =
```

[↑ Back to docs](deltautil_h_docs.md)

### `uint32_t`

```
    if (Qty4 * 4 < TotalQty) {
      uint32_t lastVal = _mm_cvtsi128_si32(_mm_srli_si128(last, 12));
      for (size_t i = Qty4 * 4; i < TotalQty; ++i...
```

[↑ Back to docs](deltautil_h_docs.md)

### `uint64_t`

```
  double inversedeltatime;
  uint64_t output;
  uint64_t input;
```

[↑ Back to docs](deltautil_h_docs.md)

### `unapplicable`

```
          std::cout << "# I verified that the arrays are not sorted so simple "
                       "delta coding is unapplicable."
               ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `unchanged`

```
 * size MAXSIZE. If a std::vector has size less than
 * or equal to MAXSIZE, it remains unchanged.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](deltautil_h_docs.md)

### `using`

```
/**
 * This class encodes and decode data using
 * an existing IntegerCODEC and delta coding.
```

[↑ Back to docs](deltautil_h_docs.md)


## V

### `Vasily`

```

  //  Original designed by Vasily Volkov, improved by D. Lemire
  template <class T> static void fastinverseDelta(T *data, const size_t size) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)

### `Volkov`

```

  //  Original designed by Vasily Volkov, improved by D. Lemire
  template <class T> static void fastinverseDelta(T *data, const size_t size) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `value`

```
    if (size == 0)
      throw std::runtime_error("delta coding impossible with no value!");
    for (size_t i = size - 1; i > 0; --i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `various`

```
/**
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
```

[↑ Back to docs](deltautil_h_docs.md)

### `vector`

```
#define DELTAUTIL_H_
#include <vector>
#include <exception>
```

[↑ Back to docs](deltautil_h_docs.md)

### `vectors`

```
 * This takes every std::vector and replaces it, if
 * needed by a series of std::vectors having max
 * size MAXSIZE. If a std::vector has size less t...
```

[↑ Back to docs](deltautil_h_docs.md)

### `verbose`

```
    // pp.needtodelta = false;
    enum { verbose = false };
    if (datas.empty() || myalgos.empty())
```

[↑ Back to docs](deltautil_h_docs.md)

### `verified`

```
        if (verbose)
          std::cout << "# I verified that the arrays are not sorted so simple "
                       "delta coding is unapplica...
```

[↑ Back to docs](deltautil_h_docs.md)

### `very`

```
 * This file is made of various convenient functions and structures.
 * It is not necessarily very reusable though.
 */
```

[↑ Back to docs](deltautil_h_docs.md)

### `void`

```

inline void summarize(std::vector<algostats> &v, std::string prefix = "#") {
  if (v.empty())
```

[↑ Back to docs](deltautil_h_docs.md)


## W

### `WallClockTimer`

```
      std::cout << std::setprecision(4) << er.computeDataBits() << "\t";
    WallClockTimer z;
    size_t totallength = 0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `Wunsafe`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `wall`

```
      std::cout << "#test " << (k + 1) << " of " << N << std::endl;
    std::cout << "#wall clock (delta mis, comp mis, decomp mis, idelta mis, "
    ...
```

[↑ Back to docs](deltautil_h_docs.md)

### `warning`

```
#pragma GCC diagnostic ignored                                                 \
    "-Wunsafe-loop-optimizations" // otherwise I get bogus warning
#e...
```

[↑ Back to docs](deltautil_h_docs.md)

### `whether`

```
      if (verbose)
        std::cout << "# delta coding requested... checking whether we have "
                     "sorted arrays...";
```

[↑ Back to docs](deltautil_h_docs.md)

### `while`

```
    __m128i last = _mm_setzero_si128();
    while (pCurr < pEnd) {
      __m128i a0 = _mm_loadu_si128(pCurr);
```

[↑ Back to docs](deltautil_h_docs.md)

### `with`

```
    if (size == 0)
      throw std::runtime_error("delta coding impossible with no value!");
    for (size_t i = size - 1; i > 0; --i) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](deltautil_h_docs.md)


## Y

### `you`

```
      if (sorted) {
        std::cout << "#\n#\n# you are providing sorted arrays, but you are not "
                     "requesting delta coding. Ar...
```

[↑ Back to docs](deltautil_h_docs.md)


## Z

### `ztimer`

```
#include "entropy.h"
#include "ztimer.h"

```

[↑ Back to docs](deltautil_h_docs.md)


## _

### `__m128i`

```
    const size_t Qty4 = TotalQty / 4;
    __m128i *pCurr = reinterpret_cast<__m128i *>(pData);
    const __m128i *pEnd = pCurr + Qty4;
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_add_epi32`

```
      __m128i b = _mm_loadu_si128(pCurr);
      a = _mm_add_epi32(a, b);
      _mm_storeu_si128(pCurr++, a);
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_cvtsi128_si32`

```
    if (Qty4 * 4 < TotalQty) {
      uint32_t lastVal = _mm_cvtsi128_si32(_mm_srli_si128(last, 12));
      for (size_t i = Qty4 * 4; i < TotalQty; ++i...
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_loadu_si128`

```
    while (pCurr < pEnd) {
      __m128i a0 = _mm_loadu_si128(pCurr);
      __m128i a1 = _mm_sub_epi32(a0, _mm_srli_si128(last, 12));
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_setzero_si128`

```

    __m128i last = _mm_setzero_si128();
    while (pCurr < pEnd) {
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_shuffle_epi32`

```
      a0 = _mm_add_epi32(a2, runningCount);
      runningCount = _mm_shuffle_epi32(a0, 0xFF);
      _mm_storeu_si128(pCurr++, a0);
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_slli_si128`

```
      __m128i a1 = _mm_sub_epi32(a0, _mm_srli_si128(last, 12));
      a1 = _mm_sub_epi32(a1, _mm_slli_si128(a0, 4));
      last = a0;
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_srli_si128`

```
      __m128i a0 = _mm_loadu_si128(pCurr);
      __m128i a1 = _mm_sub_epi32(a0, _mm_srli_si128(last, 12));
      a1 = _mm_sub_epi32(a1, _mm_slli_si128...
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_storeu_si128`

```

      _mm_storeu_si128(pCurr++, a1);
    }
```

[↑ Back to docs](deltautil_h_docs.md)

### `_mm_sub_epi32`

```
      __m128i a0 = _mm_loadu_si128(pCurr);
      __m128i a1 = _mm_sub_epi32(a0, _mm_srli_si128(last, 12));
      a1 = _mm_sub_epi32(a1, _mm_slli_si128...
```

[↑ Back to docs](deltautil_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
