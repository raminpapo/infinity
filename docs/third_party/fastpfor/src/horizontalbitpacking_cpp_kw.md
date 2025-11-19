# Keywords Index: horizontalbitpacking.cpp

**Source:** `third_party/fastpfor/src/horizontalbitpacking.cpp`
**Total Keywords:** 288

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Aug`

```
 * units.
 * Proceedings of the VLDB Endowment Aug 2009; 2(1):385-394.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `allones`

```
(1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0);
    const static __m128i allones = _mm_set1_epi8 (1);
    const static __m128i finalshufmask1 = _mm_set_epi8
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `altba`

```
        ca =  _mm_and_si128(ca,shufoneoutoftwo);
       const __m128i altba = _mm_shuffle_epi8(ba,shuf8);
       __m128i altca = _mm_srli_epi16(altba,...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `altca`

```
       const __m128i altba = _mm_shuffle_epi8(ba,shuf8);
       __m128i altca = _mm_srli_epi16(altba,4);
       altca = _mm_shuffle_epi8(altca,shuf8);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `andmask`

```
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i andmask = _mm_set_epi8
(-128,1<<6,1<<5,1<<4,1<<3,1<<2,1<<1,1<<0,-128,1<...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## B

### `Boshmaf`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `bit`

```

#include "horizontalbitpacking.h"

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `bits`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `break`

```
  default:
    break;
  }
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## C

### `case`

```
  switch (bit) {
  case 0:
    SIMD_nullunpacker32(in, out);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `chip`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `const`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `core`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Did`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `default`

```

  default:
    break;
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## E

### `Endowment`

```
 * units.
 * Proceedings of the VLDB Endowment Aug 2009; 2(1):385-394.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `enum`

```
static void simdhunpack1(const uint8_t *in, uint32_t *out) {
  enum { b = 1 };
  __m128i *pCurr = reinterpret_cast<__m128i *>(out);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `fast`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `finalshufmask1`

```
    const static __m128i allones = _mm_set1_epi8 (1);
    const static __m128i finalshufmask1 = _mm_set_epi8
(-128,-128,-128,3,-128,-128,-128,2,-128,-...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `finalshufmask2`

```
(-128,-128,-128,3,-128,-128,-128,2,-128,-128,-128,1,-128,-128,-128,0);
    const static __m128i finalshufmask2 = _mm_set_epi8
(-128,-128,-128,7,-128,-...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `finalshufmask3`

```
(-128,-128,-128,7,-128,-128,-128,6,-128,-128,-128,5,-128,-128,-128,4);
    const static __m128i finalshufmask3 = _mm_set_epi8
(-128,-128,-128,11,-128,...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `finalshufmask4`

```
(-128,-128,-128,11,-128,-128,-128,10,-128,-128,-128,9,-128,-128,-128,8);
    const static __m128i finalshufmask4 = _mm_set_epi8
(-128,-128,-128,15,-12...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `for`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## G

### `get`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `good`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## H

### `horizontalbitpacking`

```

#include "horizontalbitpacking.h"

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## I

### `Implementation`

```
/**
 * Implementation of
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Intel`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `include`

```

#include "horizontalbitpacking.h"

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `logic_error`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## M

### `mask`

```
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i andmask = _mm_set_epi8
(-128,1<<6,1<<5,1<<4,1<<3,1<<2,1<<1,1<<0,-128,1<...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_1`

```
const static __m128i multi2_1 = {17179869192, 4294967298};
const static __m128i mask_1 = {4294967297, 4294967297};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_10`

```
const static __m128i multi2_10 = {68719476800, 4294967300};
const static __m128i mask_10 = {4393751544831, 4393751544831};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_11`

```
const static __m128i multi2_11 = {4294967304, 17179869216};
const static __m128i mask_11 = {8791798056959, 8791798056959};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_12`

```
const static __m128i multi2_12 = {4294967312, 4294967312};
const static __m128i mask_12 = {17587891081215, 17587891081215};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_13`

```
const static __m128i multi2_13 = {137438953476, 34359738369};
const static __m128i mask_13 = {35180077129727, 35180077129727};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_14`

```
const static __m128i multi2_14 = {4294967360, 68719476740};
const static __m128i mask_14 = {70364449226751, 70364449226751};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_15`

```
const static __m128i multi2_15 = {8589934593, 34359738372};
const static __m128i mask_15 = {140733193420799, 140733193420799};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_17`

```
const static __m128i multi2_17 = {17179869192, 4294967298};
const static __m128i mask_17 = {562945658585087, 562945658585087};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_18`

```
const static __m128i multi2_18 = {68719476800, 4294967300};
const static __m128i mask_18 = {1125895612137471, 1125895612137471};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_19`

```
const static __m128i multi2_19 = {4294967304, 17179869216};
const static __m128i mask_19 = {2251795519242239, 2251795519242239};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_2`

```
const static __m128i multi2_2 = {68719476800, 4294967300};
const static __m128i mask_2 = {12884901891, 12884901891};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_20`

```
const static __m128i multi2_20 = {4294967312, 4294967312};
const static __m128i mask_20 = {4503595333451775, 4503595333451775};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_21`

```
const static __m128i multi2_21 = {137438953476, 34359738369};
const static __m128i mask_21 = {9007194961870847, 9007194961870847};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_22`

```
const static __m128i multi2_22 = {4294967360, 68719476740};
const static __m128i mask_22 = {18014394218708991, 18014394218708991};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_23`

```
const static __m128i multi2_23 = {8589934593, 34359738372};
const static __m128i mask_23 = {36028792732385279, 36028792732385279};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_25`

```
const static __m128i multi2_25 = {17179869192, 4294967298};
const static __m128i mask_25 = {144115183814443007, 144115183814443007};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_26`

```
const static __m128i multi2_26 = {68719476800, 4294967300};
const static __m128i mask_26 = {288230371923853311, 288230371923853311};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_27`

```
const static __m128i multi2_27 = {137438953474, 4294967304};
const static __m128i mask_27 = {576460748142673919, 576460748142673919};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_28`

```
const static __m128i multi2_28 = {4294967312, 4294967312};
const static __m128i mask_28 = {1152921500580315135, 1152921500580315135};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_29`

```
const static __m128i multi2_29 = {17179869192, 4294967298};
const static __m128i mask_29 = {2305843005455597567, 2305843005455597567};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_3`

```
const static __m128i multi2_3 = {4294967304, 17179869216};
const static __m128i mask_3 = {30064771079, 30064771079};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_30`

```
const static __m128i multi2_30 = {4294967300, 4294967300};
const static __m128i mask_30 = {4611686015206162431, 4611686015206162431};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_4`

```
const static __m128i multi2_4 = {4294967312, 4294967312};
const static __m128i mask_4 = {64424509455, 64424509455};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_5`

```
const static __m128i multi2_5 = {137438953476, 34359738369};
const static __m128i mask_5 = {133143986207, 133143986207};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_6`

```
const static __m128i multi2_6 = {4294967360, 68719476740};
const static __m128i mask_6 = {270582939711, 270582939711};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_7`

```
const static __m128i multi2_7 = {8589934593, 34359738372};
const static __m128i mask_7 = {545460846719, 545460846719};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `mask_9`

```
const static __m128i multi2_9 = {17179869192, 4294967298};
const static __m128i mask_9 = {2194728288767, 2194728288767};

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `memory`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `memset`

```
static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_1`

```
const static __m128i shufkey2_1 = {-9187202500191551488, -9187202500191551488};
const static __m128i multi1_1 = {17179869192, 4294967298};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_10`

```
const static __m128i shufkey2_10 = {-9187341034361716480, -9187338826748525822};
const static __m128i multi1_10 = {68719476800, 4294967300};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_11`

```
const static __m128i shufkey2_11 = {-9222525406450548480, -9187337722941930493};
const static __m128i multi1_11 = {34359738432, 137438953473};
const s...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_12`

```
const static __m128i shufkey2_12 = {-9187341034361716480, -9187337722941930493};
const static __m128i multi1_12 = {4294967312, 4294967312};
const stat...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_13`

```
const static __m128i shufkey2_13 = {-9187339930563378944, -9187336619143396349};
const static __m128i multi1_13 = {17179869312, 4294967328};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_14`

```
const static __m128i shufkey2_14 = {-9222525406450548480, -9187336619143396349};
const static __m128i multi1_14 = {4294967360, 68719476740};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_15`

```
const static __m128i shufkey2_15 = {-9222242827675500288, -9187335515336735484};
const static __m128i multi1_15 = {4294967424, 17179869186};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_17`

```
const static __m128i shufkey2_17 = {-9222242827675500288, -9221112512542014204};
const static __m128i multi1_17 = {17179869192, 4294967298};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_18`

```
const static __m128i shufkey2_18 = {-9222242827675500288, -9221112512542014204};
const static __m128i multi1_18 = {68719476800, 4294967300};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_19`

```
const static __m128i shufkey2_19 = {361417179368915200, -9220829933758642683};
const static __m128i multi1_19 = {34359738432, 137438953473};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_2`

```
const static __m128i shufkey2_2 = {-9187202500191551488, -9187202500191551488};
const static __m128i multi1_2 = {68719476800, 4294967300};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_20`

```
const static __m128i shufkey2_20 = {-9222242827675500288, -9220829933758642683};
const static __m128i multi1_20 = {4294967312, 4294967312};
const stat...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_21`

```
const static __m128i shufkey2_21 = {-9221960250989346560, -9220547356988602875};
const static __m128i multi1_21 = {17179869312, 4294967328};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_22`

```
const static __m128i shufkey2_22 = {361417179368915200, -9220547356988602875};
const static __m128i multi1_22 = {4294967360, 68719476740};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_23`

```
const static __m128i shufkey2_23 = {433757350092996864, -9220264778188454138};
const static __m128i multi1_23 = {4294967424, 17179869186};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_25`

```
const static __m128i shufkey2_25 = {433757350092996864, 867798387121456902};
const static __m128i multi1_25 = {17179869192, 4294967298};
const static ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_26`

```
const static __m128i shufkey2_26 = {433757350092996864, 867798387121456902};
const static __m128i multi1_26 = {68719476800, 4294967300};
const static ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_27`

```
const static __m128i shufkey2_27 = {506097522914230528, 940138559959533575};
const static __m128i multi1_27 = {4294967304, 17179869192};
const static ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_28`

```
const static __m128i shufkey2_28 = {433757350092996864, 940138559959533575};
const static __m128i multi1_28 = {4294967312, 4294967312};
const static _...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_29`

```
const static __m128i shufkey2_29 = {506097522914230528, 1012478732780767239};
const static __m128i multi1_29 = {17179869188, 4294967297};
const static...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_3`

```
const static __m128i shufkey2_3 = {-9187342138168279040, -9187202495896584191};
const static __m128i multi1_3 = {34359738432, 137438953473};
const sta...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_30`

```
const static __m128i shufkey2_30 = {433757350092996864, 1012478732780767239};
const static __m128i multi1_30 = {4294967300, 4294967300};
const static ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_4`

```
const static __m128i shufkey2_4 = {-9187202500191551488, -9187202495896584191};
const static __m128i multi1_4 = {4294967312, 4294967312};
const static...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_5`

```
const static __m128i shufkey2_5 = {-9187202495896616704, -9187202491601649151};
const static __m128i multi1_5 = {17179869312, 4294967328};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_6`

```
const static __m128i shufkey2_6 = {-9187342138168279040, -9187202491601649151};
const static __m128i multi1_6 = {4294967360, 68719476740};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_7`

```
const static __m128i shufkey2_7 = {-9187341034361716480, -9187202487306681598};
const static __m128i multi1_7 = {4294967424, 17179869186};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi1_9`

```
const static __m128i shufkey2_9 = {-9187341034361716480, -9187338826748525822};
const static __m128i multi1_9 = {17179869192, 4294967298};
const stati...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_1`

```
const static __m128i multi1_1 = {17179869192, 4294967298};
const static __m128i multi2_1 = {17179869192, 4294967298};
const static __m128i mask_1 = {4...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_10`

```
const static __m128i multi1_10 = {68719476800, 4294967300};
const static __m128i multi2_10 = {68719476800, 4294967300};
const static __m128i mask_10 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_11`

```
const static __m128i multi1_11 = {34359738432, 137438953473};
const static __m128i multi2_11 = {4294967304, 17179869216};
const static __m128i mask_11...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_12`

```
const static __m128i multi1_12 = {4294967312, 4294967312};
const static __m128i multi2_12 = {4294967312, 4294967312};
const static __m128i mask_12 = {...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_13`

```
const static __m128i multi1_13 = {17179869312, 4294967328};
const static __m128i multi2_13 = {137438953476, 34359738369};
const static __m128i mask_13...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_14`

```
const static __m128i multi1_14 = {4294967360, 68719476740};
const static __m128i multi2_14 = {4294967360, 68719476740};
const static __m128i mask_14 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_15`

```
const static __m128i multi1_15 = {4294967424, 17179869186};
const static __m128i multi2_15 = {8589934593, 34359738372};
const static __m128i mask_15 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_17`

```
const static __m128i multi1_17 = {17179869192, 4294967298};
const static __m128i multi2_17 = {17179869192, 4294967298};
const static __m128i mask_17 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_18`

```
const static __m128i multi1_18 = {68719476800, 4294967300};
const static __m128i multi2_18 = {68719476800, 4294967300};
const static __m128i mask_18 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_19`

```
const static __m128i multi1_19 = {34359738432, 137438953473};
const static __m128i multi2_19 = {4294967304, 17179869216};
const static __m128i mask_19...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_2`

```
const static __m128i multi1_2 = {68719476800, 4294967300};
const static __m128i multi2_2 = {68719476800, 4294967300};
const static __m128i mask_2 = {1...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_20`

```
const static __m128i multi1_20 = {4294967312, 4294967312};
const static __m128i multi2_20 = {4294967312, 4294967312};
const static __m128i mask_20 = {...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_21`

```
const static __m128i multi1_21 = {17179869312, 4294967328};
const static __m128i multi2_21 = {137438953476, 34359738369};
const static __m128i mask_21...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_22`

```
const static __m128i multi1_22 = {4294967360, 68719476740};
const static __m128i multi2_22 = {4294967360, 68719476740};
const static __m128i mask_22 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_23`

```
const static __m128i multi1_23 = {4294967424, 17179869186};
const static __m128i multi2_23 = {8589934593, 34359738372};
const static __m128i mask_23 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_25`

```
const static __m128i multi1_25 = {17179869192, 4294967298};
const static __m128i multi2_25 = {17179869192, 4294967298};
const static __m128i mask_25 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_26`

```
const static __m128i multi1_26 = {68719476800, 4294967300};
const static __m128i multi2_26 = {68719476800, 4294967300};
const static __m128i mask_26 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_27`

```
const static __m128i multi1_27 = {4294967304, 17179869192};
const static __m128i multi2_27 = {137438953474, 4294967304};
const static __m128i mask_27 ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_28`

```
const static __m128i multi1_28 = {4294967312, 4294967312};
const static __m128i multi2_28 = {4294967312, 4294967312};
const static __m128i mask_28 = {...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_29`

```
const static __m128i multi1_29 = {17179869188, 4294967297};
const static __m128i multi2_29 = {17179869192, 4294967298};
const static __m128i mask_29 =...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_3`

```
const static __m128i multi1_3 = {34359738432, 137438953473};
const static __m128i multi2_3 = {4294967304, 17179869216};
const static __m128i mask_3 = ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_30`

```
const static __m128i multi1_30 = {4294967300, 4294967300};
const static __m128i multi2_30 = {4294967300, 4294967300};
const static __m128i mask_30 = {...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_4`

```
const static __m128i multi1_4 = {4294967312, 4294967312};
const static __m128i multi2_4 = {4294967312, 4294967312};
const static __m128i mask_4 = {644...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_5`

```
const static __m128i multi1_5 = {17179869312, 4294967328};
const static __m128i multi2_5 = {137438953476, 34359738369};
const static __m128i mask_5 = ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_6`

```
const static __m128i multi1_6 = {4294967360, 68719476740};
const static __m128i multi2_6 = {4294967360, 68719476740};
const static __m128i mask_6 = {2...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_7`

```
const static __m128i multi1_7 = {4294967424, 17179869186};
const static __m128i multi2_7 = {8589934593, 34359738372};
const static __m128i mask_7 = {5...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `multi2_9`

```
const static __m128i multi1_9 = {17179869192, 4294967298};
const static __m128i multi2_9 = {17179869192, 4294967298};
const static __m128i mask_9 = {2...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `not`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `number`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## O

### `Oct`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Optimized`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `out`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## P

### `Plattner`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Popovici`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Proceedings`

```
 * units.
 * Proceedings of the VLDB Endowment Aug 2009; 2(1):385-394.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `processing`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `processor`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## R

### `recent`

```
 *
 * Optimized for a recent Intel core i7 processor by D. Lemire on Oct. 2012.
 */
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `reinterpret_cast`

```
static void simdhunpack1(const uint8_t *  in,uint32_t *  out) {
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i andmask...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `results`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `return`

```
    SIMD_nullunpacker32(in, out);
    return;

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## S

### `SIMD`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `SIMD_nullunpacker32`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Schaffner`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `scan`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shift1`

```
  __m128i *pCurr = reinterpret_cast<__m128i *>(out);
  enum { shift1 = 3 };
  enum { shift2 = 7 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shift2`

```
  enum { shift1 = 3 };
  enum { shift2 = 7 };
  for (uint32_t j = 0; j < 16; ++j) {
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shuf8`

```
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i shuf8 =  _mm_set_epi8 (13,12, 15,14, 9,8, 11,10, 5,4,
7,6, 1,0, 3,2);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_1`

```
 */
const static __m128i shufkey1_1 = {-9187202500191551488, -9187202500191551488};
const static __m128i shufkey2_1 = {-9187202500191551488, -91872025...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_10`

```
}
const static __m128i shufkey1_10 = {-9187341034361716480, -9187338826748525822};
const static __m128i shufkey2_10 = {-9187341034361716480, -91873388...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_11`

```
}
const static __m128i shufkey1_11 = {-9187341034361716480, -9187337722950057214};
const static __m128i shufkey2_11 = {-9222525406450548480, -91873377...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_12`

```
}
const static __m128i shufkey1_12 = {-9187341034361716480, -9187337722941930493};
const static __m128i shufkey2_12 = {-9187341034361716480, -91873377...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_13`

```
}
const static __m128i shufkey1_13 = {-9222525406450548480, -9221677670100630525};
const static __m128i shufkey2_13 = {-9187339930563378944, -91873366...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_14`

```
}
const static __m128i shufkey1_14 = {-9222525406450548480, -9187336619143396349};
const static __m128i shufkey2_14 = {-9222525406450548480, -91873366...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_15`

```
}
const static __m128i shufkey1_15 = {-9222525406450548480, -9221395091325385725};
const static __m128i shufkey2_15 = {-9222242827675500288, -91873355...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_16`

```
}
const static __m128i shufkey1_16 = {-9187339930555121408, -9187335515328740092};
const static __m128i shufkey2_16 = {-9187339930555121408, -91873355...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_17`

```
}
const static __m128i shufkey1_17 = {-9222242827675500288, -9221112512542014204};
const static __m128i shufkey2_17 = {-9222242827675500288, -92211125...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_18`

```
}
const static __m128i shufkey1_18 = {-9222242827675500288, -9221112512542014204};
const static __m128i shufkey2_18 = {-9222242827675500288, -92211125...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_19`

```
}
const static __m128i shufkey1_19 = {-9222242827675500288, -9220829935788751612};
const static __m128i shufkey2_19 = {361417179368915200, -9220829933...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_2`

```
}
const static __m128i shufkey1_2 = {-9187202500191551488, -9187202500191551488};
const static __m128i shufkey2_2 = {-9187202500191551488, -9187202500...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_20`

```
}
const static __m128i shufkey1_20 = {-9222242827675500288, -9220829933758642683};
const static __m128i shufkey2_20 = {-9222242827675500288, -92208299...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_21`

```
}
const static __m128i shufkey1_21 = {361417179368915200, 723118043475412485};
const static __m128i shufkey2_21 = {-9221960250989346560, -922054735698...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_22`

```
}
const static __m128i shufkey1_22 = {361417179368915200, -9220547356988602875};
const static __m128i shufkey2_22 = {361417179368915200, -922054735698...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_23`

```
}
const static __m128i shufkey1_23 = {361417179368915200, 795458214283380229};
const static __m128i shufkey2_23 = {433757350092996864, -92202647781884...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_24`

```
}
const static __m128i shufkey1_24 = {-9221960248892194560, -9220264776191965434};
const static __m128i shufkey2_24 = {-9221960248892194560, -92202647...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_25`

```
}
const static __m128i shufkey1_25 = {433757350092996864, 867798387121456902};
const static __m128i shufkey2_25 = {433757350092996864, 867798387121456...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_26`

```
}
const static __m128i shufkey1_26 = {433757350092996864, 867798387121456902};
const static __m128i shufkey2_26 = {433757350092996864, 867798387121456...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_27`

```
}
const static __m128i shufkey1_27 = {433757350092996864, 940138559942690566};
const static __m128i shufkey2_27 = {506097522914230528, 940138559959533...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_28`

```
}
const static __m128i shufkey1_28 = {433757350092996864, 940138559959533575};
const static __m128i shufkey2_28 = {433757350092996864, 940138559959533...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_3`

```
}
const static __m128i shufkey1_3 = {-9187202500191551488, -9187202495896616704};
const static __m128i shufkey2_3 = {-9187342138168279040, -9187202495...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_30`

```
}
const static __m128i shufkey1_30 = {433757350092996864, 1012478732780767239};
const static __m128i shufkey2_30 = {433757350092996864, 10124787327807...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_32`

```

const static __m128i shufkey1_32 = {506097522914230528, 1084818905618843912};
const static __m128i shufkey2_32 = {506097522914230528, 108481890561884...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_4`

```
 */
const static __m128i shufkey1_4 = {-9187202500191551488, -9187202495896584191};
const static __m128i shufkey2_4 = {-9187202500191551488, -91872024...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_5`

```
}
const static __m128i shufkey1_5 = {-9187342138168279040, -9187341034361683967};
const static __m128i shufkey2_5 = {-9187202495896616704, -9187202491...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_6`

```
}
const static __m128i shufkey1_6 = {-9187342138168279040, -9187202491601649151};
const static __m128i shufkey2_6 = {-9187342138168279040, -9187202491...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_7`

```
}
const static __m128i shufkey1_7 = {-9187342138168279040, -9187339930555121151};
const static __m128i shufkey2_7 = {-9187341034361716480, -9187202487...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_8`

```
}
const static __m128i shufkey1_8 = {-9187202495896584192, -9187202487306649598};
const static __m128i shufkey2_8 = {-9187202495896584192, -9187202487...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey1_9`

```
}
const static __m128i shufkey1_9 = {-9187341034361716480, -9187338826748525822};
const static __m128i shufkey2_9 = {-9187341034361716480, -9187338826...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_1`

```
const static __m128i shufkey1_1 = {-9187202500191551488, -9187202500191551488};
const static __m128i shufkey2_1 = {-9187202500191551488, -918720250019...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_10`

```
const static __m128i shufkey1_10 = {-9187341034361716480, -9187338826748525822};
const static __m128i shufkey2_10 = {-9187341034361716480, -9187338826...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_11`

```
const static __m128i shufkey1_11 = {-9187341034361716480, -9187337722950057214};
const static __m128i shufkey2_11 = {-9222525406450548480, -9187337722...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_12`

```
const static __m128i shufkey1_12 = {-9187341034361716480, -9187337722941930493};
const static __m128i shufkey2_12 = {-9187341034361716480, -9187337722...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_13`

```
const static __m128i shufkey1_13 = {-9222525406450548480, -9221677670100630525};
const static __m128i shufkey2_13 = {-9187339930563378944, -9187336619...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_14`

```
const static __m128i shufkey1_14 = {-9222525406450548480, -9187336619143396349};
const static __m128i shufkey2_14 = {-9222525406450548480, -9187336619...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_15`

```
const static __m128i shufkey1_15 = {-9222525406450548480, -9221395091325385725};
const static __m128i shufkey2_15 = {-9222242827675500288, -9187335515...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_16`

```
const static __m128i shufkey1_16 = {-9187339930555121408, -9187335515328740092};
const static __m128i shufkey2_16 = {-9187339930555121408, -9187335515...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_17`

```
const static __m128i shufkey1_17 = {-9222242827675500288, -9221112512542014204};
const static __m128i shufkey2_17 = {-9222242827675500288, -9221112512...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_18`

```
const static __m128i shufkey1_18 = {-9222242827675500288, -9221112512542014204};
const static __m128i shufkey2_18 = {-9222242827675500288, -9221112512...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_19`

```
const static __m128i shufkey1_19 = {-9222242827675500288, -9220829935788751612};
const static __m128i shufkey2_19 = {361417179368915200, -922082993375...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_2`

```
const static __m128i shufkey1_2 = {-9187202500191551488, -9187202500191551488};
const static __m128i shufkey2_2 = {-9187202500191551488, -918720250019...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_20`

```
const static __m128i shufkey1_20 = {-9222242827675500288, -9220829933758642683};
const static __m128i shufkey2_20 = {-9222242827675500288, -9220829933...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_21`

```
const static __m128i shufkey1_21 = {361417179368915200, 723118043475412485};
const static __m128i shufkey2_21 = {-9221960250989346560, -92205473569886...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_22`

```
const static __m128i shufkey1_22 = {361417179368915200, -9220547356988602875};
const static __m128i shufkey2_22 = {361417179368915200, -92205473569886...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_23`

```
const static __m128i shufkey1_23 = {361417179368915200, 795458214283380229};
const static __m128i shufkey2_23 = {433757350092996864, -9220264778188454...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_24`

```
const static __m128i shufkey1_24 = {-9221960248892194560, -9220264776191965434};
const static __m128i shufkey2_24 = {-9221960248892194560, -9220264776...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_25`

```
const static __m128i shufkey1_25 = {433757350092996864, 867798387121456902};
const static __m128i shufkey2_25 = {433757350092996864, 86779838712145690...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_26`

```
const static __m128i shufkey1_26 = {433757350092996864, 867798387121456902};
const static __m128i shufkey2_26 = {433757350092996864, 86779838712145690...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_27`

```
const static __m128i shufkey1_27 = {433757350092996864, 940138559942690566};
const static __m128i shufkey2_27 = {506097522914230528, 94013855995953357...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_28`

```
const static __m128i shufkey1_28 = {433757350092996864, 940138559959533575};
const static __m128i shufkey2_28 = {433757350092996864, 94013855995953357...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_29`

```
}
const static __m128i shufkey2_29 = {506097522914230528, 1012478732780767239};
const static __m128i multi1_29 = {17179869188, 4294967297};
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_3`

```
const static __m128i shufkey1_3 = {-9187202500191551488, -9187202495896616704};
const static __m128i shufkey2_3 = {-9187342138168279040, -918720249589...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_30`

```
const static __m128i shufkey1_30 = {433757350092996864, 1012478732780767239};
const static __m128i shufkey2_30 = {433757350092996864, 1012478732780767...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_32`

```
const static __m128i shufkey1_32 = {506097522914230528, 1084818905618843912};
const static __m128i shufkey2_32 = {506097522914230528, 1084818905618843...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_4`

```
const static __m128i shufkey1_4 = {-9187202500191551488, -9187202495896584191};
const static __m128i shufkey2_4 = {-9187202500191551488, -918720249589...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_5`

```
const static __m128i shufkey1_5 = {-9187342138168279040, -9187341034361683967};
const static __m128i shufkey2_5 = {-9187202495896616704, -918720249160...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_6`

```
const static __m128i shufkey1_6 = {-9187342138168279040, -9187202491601649151};
const static __m128i shufkey2_6 = {-9187342138168279040, -918720249160...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_7`

```
const static __m128i shufkey1_7 = {-9187342138168279040, -9187339930555121151};
const static __m128i shufkey2_7 = {-9187341034361716480, -918720248730...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_8`

```
const static __m128i shufkey1_8 = {-9187202495896584192, -9187202487306649598};
const static __m128i shufkey2_8 = {-9187202495896584192, -918720248730...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufkey2_9`

```
const static __m128i shufkey1_9 = {-9187341034361716480, -9187338826748525822};
const static __m128i shufkey2_9 = {-9187341034361716480, -918733882674...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufmask`

```
(-128,1<<6,1<<5,1<<4,1<<3,1<<2,1<<1,1<<0,-128,1<<6,1<<5,1<<4,1<<3,1<<2,1<<1,1<<0);
    const static __m128i shufmask = _mm_set_epi8
(1,1,1,1,1,1,1,1,0...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufmid8_1`

```
    const static __m128i shufoneoutoftwo =  _mm_set1_epi32 (252645135);
    const static __m128i shufmid8_1 =  _mm_set_epi8 (-128, -128, -128, 3, -128...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufmid8_2`

```
-128, -128, 1, -128, -128, -128, 2, -128, -128, -128, 0);
    const static __m128i shufmid8_2 =  _mm_set_epi8 (-128, -128, -128, 7, -128,
-128, -128, ...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufmid8_3`

```
-128, -128, 5, -128, -128, -128, 6, -128, -128, -128, 4);
    const static __m128i shufmid8_3 =  _mm_set_epi8 (-128, -128, -128, 11, -128,
-128, -128,...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufmid8_4`

```
-128, -128, 9, -128, -128, -128, 10, -128, -128, -128, 8);
    const static __m128i shufmid8_4 =  _mm_set_epi8 (-128, -128, -128, 15, -128,
-128, -128...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `shufoneoutoftwo`

```
7,6, 1,0, 3,2);
    const static __m128i shufoneoutoftwo =  _mm_set1_epi32 (252645135);
    const static __m128i shufmid8_1 =  _mm_set_epi8 (-128, -12...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack`

```

static void simdhunpack1(const uint8_t *  in,uint32_t *  out) {
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack1`

```

static void simdhunpack1(const uint8_t *  in,uint32_t *  out) {
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack10`

```

static void simdhunpack10(const uint8_t *in, uint32_t *out) {
  enum { b = 10 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack11`

```

static void simdhunpack11(const uint8_t *in, uint32_t *out) {
  enum { b = 11 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack12`

```

static void simdhunpack12(const uint8_t *in, uint32_t *out) {
  enum { b = 12 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack13`

```

static void simdhunpack13(const uint8_t *in, uint32_t *out) {
  enum { b = 13 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack14`

```

static void simdhunpack14(const uint8_t *in, uint32_t *out) {
  enum { b = 14 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack15`

```

static void simdhunpack15(const uint8_t *in, uint32_t *out) {
  enum { b = 15 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack16`

```

static void simdhunpack16(const uint8_t *in, uint32_t *out) {
  enum { b = 16 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack17`

```

static void simdhunpack17(const uint8_t *in, uint32_t *out) {
  enum { b = 17 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack18`

```

static void simdhunpack18(const uint8_t *in, uint32_t *out) {
  enum { b = 18 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack19`

```

static void simdhunpack19(const uint8_t *in, uint32_t *out) {
  enum { b = 19 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack2`

```

static void simdhunpack2(const uint8_t *in, uint32_t *out) {
  enum { b = 2 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack20`

```

static void simdhunpack20(const uint8_t *in, uint32_t *out) {
  enum { b = 20 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack21`

```

static void simdhunpack21(const uint8_t *in, uint32_t *out) {
  enum { b = 21 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack22`

```

static void simdhunpack22(const uint8_t *in, uint32_t *out) {
  enum { b = 22 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack23`

```

static void simdhunpack23(const uint8_t *in, uint32_t *out) {
  enum { b = 23 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack24`

```

static void simdhunpack24(const uint8_t *in, uint32_t *out) {
  enum { b = 24 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack25`

```

static void simdhunpack25(const uint8_t *in, uint32_t *out) {
  enum { b = 25 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack26`

```

static void simdhunpack26(const uint8_t *in, uint32_t *out) {
  enum { b = 26 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack27`

```

static void simdhunpack27(const uint8_t *in, uint32_t *out) {
  enum { b = 27 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack28`

```

static void simdhunpack28(const uint8_t *in, uint32_t *out) {
  enum { b = 28 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack29`

```

static void simdhunpack29(const uint8_t *in, uint32_t *out) {
  enum { b = 29 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack3`

```

static void simdhunpack3(const uint8_t *in, uint32_t *out) {
  enum { b = 3 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack30`

```

static void simdhunpack30(const uint8_t *in, uint32_t *out) {
  enum { b = 30 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack31`

```

static void simdhunpack31(const uint8_t *in, uint32_t *out) {
  enum { b = 31 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack32`

```

static void simdhunpack32(const uint8_t *in, uint32_t *out) {
  enum { b = 32 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack4`

```

static  void simdhunpack4(const uint8_t *  in,uint32_t *  out) {

```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack5`

```

static void simdhunpack5(const uint8_t *in, uint32_t *out) {
  enum { b = 5 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack6`

```

static void simdhunpack6(const uint8_t *in, uint32_t *out) {
  enum { b = 6 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack7`

```

static void simdhunpack7(const uint8_t *in, uint32_t *out) {
  enum { b = 7 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack8`

```

static void simdhunpack8(const uint8_t *in, uint32_t *out) {
  enum { b = 8 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `simdhunpack9`

```

static void simdhunpack9(const uint8_t *in, uint32_t *out) {
  enum { b = 9 };
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `static`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `std`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `switch`

```
void simdhunpack(const uint8_t *in, uint32_t *out, uint32_t bit) {
  switch (bit) {
  case 0:
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `table`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `this`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `throw`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `tmp`

```
  for (uint32_t j = 0; j < 16; ++j) {
    __m128i tmp =
        _mm_loadu_si128(reinterpret_cast<const __m128i *>(in + b * j));
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## U

### `uint32_t`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `uint8_t`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `ultra`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `units`

```
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
 * units.
 * Proceedings of the VLDB Endowment Aug 2009; 2(1):385-394.
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `unsupported`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `using`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## V

### `VLDB`

```
 * units.
 * Proceedings of the VLDB Endowment Aug 2009; 2(1):385-394.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `vector`

```
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processing
...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `void`

```

static void SIMD_nullunpacker32(const uint8_t *, uint32_t *out) {
  memset(out, 0, 32 * 4 * 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## W

### `Willhalm`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `with`

```

// Did not get good results with this:
/*
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## Z

### `Zeier`

```
 *
 * Willhalm T, Popovici N, Boshmaf Y, Plattner H, Zeier A, Schaffner J.
 * SIMD-scan: ultra fast in-memory table scan using on-chip vector processi...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


## _

### `__m128i`

```
static void simdhunpack1(const uint8_t *  in,uint32_t *  out) {
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i andmask...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_and_si128`

```
        __m128i ca = _mm_shuffle_epi8(ba, shufmask);
        ca=_mm_and_si128(ca,andmask);
        ca = _mm_cmpeq_epi8(ca,andmask);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_blend_epi16`

```
        ca = _mm_shuffle_epi8(ca,shuf8);
        ca = _mm_blend_epi16 (ba, ca,170);
        ca =  _mm_and_si128(ca,shufoneoutoftwo);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_cmpeq_epi8`

```
        ca=_mm_and_si128(ca,andmask);
        ca = _mm_cmpeq_epi8(ca,andmask);
        ca = _mm_and_si128(ca,allones);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_loadu_si128`

```
    for (uint32_t j = 0; j<8;++j) {
        __m128i ba = _mm_loadu_si128(reinterpret_cast<const __m128i*>(in + 2 *
j));
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_mullo_epi32`

```
    ca = _mm_shuffle_epi8(ca, shufkey1_1);
    ca = _mm_mullo_epi32(ca, multi1_1);
    ca = _mm_srli_epi32(ca, shift1);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_set1_epi32`

```
7,6, 1,0, 3,2);
    const static __m128i shufoneoutoftwo =  _mm_set1_epi32 (252645135);
    const static __m128i shufmid8_1 =  _mm_set_epi8 (-128, -12...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_set1_epi8`

```
(1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0);
    const static __m128i allones = _mm_set1_epi8 (1);
    const static __m128i finalshufmask1 = _mm_set_epi8
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_set_epi8`

```
    __m128i* pCurr = reinterpret_cast<__m128i*>(out);
    const static __m128i andmask = _mm_set_epi8
(-128,1<<6,1<<5,1<<4,1<<3,1<<2,1<<1,1<<0,-128,1<...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_shuffle_epi8`

```
j));
        __m128i ca = _mm_shuffle_epi8(ba, shufmask);
        ca=_mm_and_si128(ca,andmask);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_slli_epi64`

```
    ca = _mm_shuffle_epi8(ca, shufkey2_27);
    ca = _mm_blend_epi16(ca, _mm_slli_epi64(ca, 1), 12);
    ca = _mm_mullo_epi32(ca, multi2_27);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_slli_si128`

```
    __m128i ca = _mm_blend_epi16(tmp, _mm_slli_epi64(tmp, 1), 12);
    ca = _mm_blend_epi16(ca, _mm_srli_epi64(_mm_slli_si128(tmp, 1), 6), 48);
    ca...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_srli_epi16`

```
16 * j));
        __m128i ca = _mm_srli_epi16(ba,4);
        ca = _mm_shuffle_epi8(ca,shuf8);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_srli_epi32`

```
    ca = _mm_mullo_epi32(ca, multi1_1);
    ca = _mm_srli_epi32(ca, shift1);
    ca = _mm_and_si128(ca, mask_1);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_srli_epi64`

```
    ca = _mm_shuffle_epi8(ca, shufkey1_27);
    ca = _mm_blend_epi16(ca, _mm_srli_epi64(ca, 6), 48);
    ca = _mm_mullo_epi32(ca, multi1_27);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_srli_si128`

```
        _mm_storeu_si128(pCurr++ , _mm_shuffle_epi8(ca,finalshufmask1));
        //ca=_mm_srli_si128 (ca, 4);
        //_mm_storeu_si128(pCurr++ , _mm...
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)

### `_mm_storeu_si128`

```
        ca = _mm_and_si128(ca,allones);
        _mm_storeu_si128(pCurr++ , _mm_shuffle_epi8(ca,finalshufmask1));
        //ca=_mm_srli_si128 (ca, 4);
```

[↑ Back to docs](horizontalbitpacking_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
