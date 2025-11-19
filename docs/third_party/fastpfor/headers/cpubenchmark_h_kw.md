# Keywords Index: cpubenchmark.h

**Source:** `third_party/fastpfor/headers/cpubenchmark.h`
**Total Keywords:** 164

---


## A

### `AMD`

```
}
#elif (defined(_MSC_VER) && (defined(_M_IX86) || defined(_M_AMD64)))

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `ARM`

```
static inline unsigned long long stopRDTSCP(void) { return __rdtsc(); }
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implement...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Architectures`

```
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Architectures
// September 2010
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `abi`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `able`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `and`

```
#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `architecture`

```
#else
#error Unknown architecture
#endif
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `are`

```
#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `arm`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `arm64`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `asm`

```
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
               "RDTSC\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `aspx`

```
// September 2010
// http://edc.intel.com/Link.aspx?id=3954

```

[↑ Back to docs](cpubenchmark_h_docs.md)


## B

### `Benchmark`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `based`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `blob`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `build`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `but`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## C

### `CPUBENCHMARK_H_`

```

#ifndef CPUBENCHMARK_H_
#define CPUBENCHMARK_H_
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `CPUBenchmark`

```

class CPUBenchmark {
public:
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `CPUID`

```
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
               "RDTSC\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Can`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Code`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `call`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `class`

```

class CPUBenchmark {
public:
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `clobbers`

```
               : "a"(0)             /* inputs */
               : "%ebx", "%ecx");   /* clobbers*/
  return (static_cast<unsigned long long>(lo)) |
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `clock`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cntvct_el0`

```
        uint64_t cycles;
        asm volatile("mrs %0, cntvct_el0"
                : "=r"(cycles)); /* output */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `com`

```

#include "common.h"

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `common`

```

#include "common.h"

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `const`

```
  inline unsigned long long rdtsc() {
    const int64_t pmccntr_el0 = (((3 & 1) << 14) |  // op0
                                 ((3 & 7) << 11) |  /...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `conventions`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `core`

```

#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `could`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `count`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cpp`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cpu`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cpuid`

```
  unsigned int lo, hi;
  asm volatile("cpuid \n" /* serializing */
               "rdtsc"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `crm`

```
                                 ((9 & 15) << 7) |  // crn
                                 ((13 & 15) << 3) | // crm
                                ...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `crn`

```
                                 ((3 & 7) << 11) |  // op1
                                 ((9 & 15) << 7) |  // crn
                                ...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cycle`

```
static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cycles`

```
static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cycles_high`

```
static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `cycles_low`

```
static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `define`

```
#ifndef CPUBENCHMARK_H_
#define CPUBENCHMARK_H_

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `defined`

```

#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `documentation`

```
#elif  (defined(_MSC_VER) && (defined(_M_ARM64)))
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-o...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## E

### `Execution`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `eax`

```
               "mov %%edx, %0\n\t"
               "mov %%eax, %1\n\t"
               : "=r"(cycles_high), "=r"(cycles_low)::"%rax", "%rbx", "%rcx",
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `ebx`

```
               : "a"(0)             /* inputs */
               : "%ebx", "%ecx");   /* clobbers*/
  return (static_cast<unsigned long long>(lo)) |
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `ecx`

```
               : "a"(0)             /* inputs */
               : "%ebx", "%ecx");   /* clobbers*/
  return (static_cast<unsigned long long>(lo)) |
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `edc`

```
// September 2010
// http://edc.intel.com/Link.aspx?id=3954

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `edx`

```
               "RDTSC\n\t"
               "mov %%edx, %0\n\t"
               "mov %%eax, %1\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `elif`

```
}
#elif (defined(_MSC_VER) && (defined(_M_IX86) || defined(_M_AMD64)))

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `else`

```
static __inline__ uint64_t stopRDTSCP(void) { return 0; }
#else
#error Unknown architecture
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `endif`

```
#error Unknown architecture
#endif

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `equivalent`

```
// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `error`

```
#else
#error Unknown architecture
#endif
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `fails`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `find`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `fine`

```
#ifndef CPUBENCHMARK_H_
#define CPUBENCHMARK_H_

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `for`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `from`

```
#elif  (defined(_MSC_VER) && (defined(_M_ARM64)))
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-o...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## G

### `Gabriele`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `github`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `give`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## H

### `How`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `https`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## I

### `Instruction`

```
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Architectures
// September 2010
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Intel`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `ifndef`

```

#ifndef CPUBENCHMARK_H_
#define CPUBENCHMARK_H_
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `implementation`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `include`

```

#include "common.h"

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `inline`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `inputs`

```
               : "=a"(lo), "=d"(hi) /* outputs */
               : "a"(0)             /* inputs */
               : "%ebx", "%ecx");   /* clobbers*/
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `instead`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `int`

```
// September 2010
// http://edc.intel.com/Link.aspx?id=3954

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `int64_t`

```
  inline unsigned long long rdtsc() {
    const int64_t pmccntr_el0 = (((3 & 1) << 14) |  // op0
                                 ((3 & 7) << 11) |  /...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `intel`

```
// September 2010
// http://edc.intel.com/Link.aspx?id=3954

```

[↑ Back to docs](cpubenchmark_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Link`

```
// September 2010
// http://edc.intel.com/Link.aspx?id=3954

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `learn`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `libzmq`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `linux`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `long`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## M

### `machines`

```
  unsigned cycles_low, cycles_high;
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call inste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `master`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `microsoft`

```
#elif  (defined(_MSC_VER) && (defined(_M_ARM64)))
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-o...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `most`

```
  unsigned cycles_low, cycles_high;
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call inste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `mov`

```
               "RDTSC\n\t"
               "mov %%edx, %0\n\t"
               "mov %%eax, %1\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `mrs`

```
        uint64_t cycles;
        asm volatile("mrs %0, cntvct_el0"
                : "=r"(cycles)); /* output */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `msc`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `msvc`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `multi`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `nonsensical`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `not`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## O

### `op0`

```
  inline unsigned long long rdtsc() {
    const int64_t pmccntr_el0 = (((3 & 1) << 14) |  // op0
                                 ((3 & 7) << 11) |  /...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `op1`

```
    const int64_t pmccntr_el0 = (((3 & 1) << 14) |  // op0
                                 ((3 & 7) << 11) |  // op1
                                ...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `op2`

```
                                 ((13 & 15) << 3) | // crm
                                 ((0 & 7) << 0));   // op2

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `oriented`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `output`

```
               "rdtsc"
               : "=a"(lo), "=d"(hi) /* outputs */
               : "a"(0)             /* inputs */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `outputs`

```
               "rdtsc"
               : "=a"(lo), "=d"(hi) /* outputs */
               : "a"(0)             /* inputs */
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `overview`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)


## P

### `PPC`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Paoloni`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `pmccntr_el0`

```
  inline unsigned long long rdtsc() {
    const int64_t pmccntr_el0 = (((3 & 1) << 14) |  // op0
                                 ((3 & 7) << 11) |  /...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `processors`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `profiling`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `public`

```
class CPUBenchmark {
public:
  CPUBenchmark() : ticktime(0) { start(); }
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## Q

### `questions`

```
// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsen...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## R

### `RDTSC`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `RDTSCP`

```

static __inline__ unsigned long long stopRDTSCP(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `rax`

```
               "mov %%eax, %1\n\t"
               : "=r"(cycles_high), "=r"(cycles_low)::"%rax", "%rbx", "%rcx",
                 "%rdx");
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `rbx`

```
               "mov %%eax, %1\n\t"
               : "=r"(cycles_high), "=r"(cycles_low)::"%rax", "%rbx", "%rcx",
                 "%rdx");
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `rcx`

```
               "mov %%eax, %1\n\t"
               : "=r"(cycles_high), "=r"(cycles_low)::"%rax", "%rbx", "%rcx",
                 "%rdx");
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `rdtsc`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `rdx`

```
               : "=r"(cycles_high), "=r"(cycles_low)::"%rax", "%rbx", "%rcx",
                 "%rdx");
  return (static_cast<unsigned long long>(cycl...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `recommended`

```
#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `results`

```
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
// Can give nonsensical results on multi-core AMD p...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `return`

```
                 "%rdx");
  return (static_cast<unsigned long long>(cycles_high) << 32) | cycles_low;
}
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## S

### `September`

```
// IA-64 Instruction Set Architectures
// September 2010
// http://edc.intel.com/Link.aspx?id=3954
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Set`

```
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Architectures
// September 2010
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `see`

```
#elif  (defined(_MSC_VER) && (defined(_M_ARM64)))
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-o...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `serializing`

```
  unsigned int lo, hi;
  asm volatile("cpuid \n" /* serializing */
               "rdtsc"
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `should`

```
  unsigned cycles_low, cycles_high;
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call inste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `src`

```
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/master/src/clock.cpp
  inline unsigned long long r...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `stackoverflow`

```

// Taken from stackoverflow (see
// http://stackoverflow.com/questions/3830883/cpu-cycle-count-based-profiling-in-c-c-linux-x86-64)
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `start`

```
#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `static`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `static_cast`

```
                 "%rdx");
  return (static_cast<unsigned long long>(cycles_high) << 32) | cycles_low;
}
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `stop`

```
#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## T

### `Taken`

```
#elif  (defined(_MSC_VER) && (defined(_M_ARM64)))
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-o...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `Times`

```
// start and stop are as recommended by
// Gabriele Paoloni, How to Benchmark Code Execution Times on Intel� IA-32 and
// IA-64 Instruction Set Archit...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `tbl`

```

// for PPC we should be able to use tbl, but I could not find
// an equivalent to rdtsc for ARM.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `thing`

```
  unsigned cycles_low, cycles_high;
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call inste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `ticktime`

```
public:
  CPUBenchmark() : ticktime(0) { start(); }

```

[↑ Back to docs](cpubenchmark_h_docs.md)


## U

### `Unknown`

```
#else
#error Unknown architecture
#endif
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `uint64_t`

```
#elif (defined(__GNUC__) && (defined(__aarch64__)))
    inline uint64_t rdtsc() {
        uint64_t cycles;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `unsigned`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `untested`

```

#if defined(__corei7__) // __amd64__ is untested
// start and stop are as recommended by
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `use`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `view`

```
// Taken from microsoft documentation (see
// https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170

```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `void`

```

static __inline__ unsigned long long startRDTSC(void) {
  unsigned cycles_low, cycles_high;
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `volatile`

```
  unsigned cycles_low, cycles_high;
  asm volatile("CPUID\n\t"
               "RDTSC\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## W

### `work`

```
  unsigned cycles_low, cycles_high;
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call inste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## X

### `x86`

```

#elif defined(__i386__) || defined(__x86_64__)

```

[↑ Back to docs](cpubenchmark_h_docs.md)


## Y

### `you`

```
  /// This should work fine on most machines, if the RDTSCP thing
  /// fails for you, use the  rdtsc() call instead.
  asm volatile("RDTSCP\n\t"
```

[↑ Back to docs](cpubenchmark_h_docs.md)


## Z

### `zeromq`

```
#elif defined(_MSC_VER) && defined(_M_ARM64)
  // oriented by zeromq implementation for msc arm/arm64
  // https://github.com/zeromq/libzmq/blob/maste...
```

[↑ Back to docs](cpubenchmark_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
