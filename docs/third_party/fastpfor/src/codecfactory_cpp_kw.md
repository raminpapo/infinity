# Keywords Index: codecfactory.cpp

**Source:** `third_party/fastpfor/src/codecfactory.cpp`
**Total Keywords:** 119

---


## A

### `ans`

```
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.be...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `auto`

```
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## B

### `BP32`

```
      new CompositeCodec<FastBinaryPacking<32>, VariableByte>);
  map["BP32"] =
      std::shared_ptr<IntegerCODEC>(new CompositeCodec<BP32, VariableB...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `begin`

```
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `blockpacking`

```
#include "compositecodec.h"
#include "blockpacking.h"
#include "pfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## C

### `CODEC`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `CODECFactory`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `CodecMap`

```

static CodecMap initializefactory() {
  CodecMap map;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `CompositeCodec`

```
  map["fastbinarypacking8"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<FastBinaryPacking<8>, VariableByte>);
  map["fastbinarypacking16...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `c_str`

```
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n", name.c_str());
    for (auto i = scodecmap.begin...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `choices`

```
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n", name.c_str());
    for (auto i = scodecmap.begin...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `codecfactory`

```
#include "codecfactory.h"
#include "common.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "vsencoding.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `common`

```
#include "codecfactory.h"
#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `compositecodec`

```
#include "variablebyte.h"
#include "compositecodec.h"
#include "blockpacking.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `copy`

```
    }
    fprintf(stderr, "for now, I'm going to just return 'copy'\n");
    return scodecmap["copy"];
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## D

### `does`

```
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n",...
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## E

### `end`

```
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `endif`

```
  map["varintg8iu"] = std::shared_ptr<IntegerCODEC>(new VarIntG8IU());
#endif
#ifdef USESNAPPY
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## F

### `FastBinaryPacking`

```
  map["fastbinarypacking8"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<FastBinaryPacking<8>, VariableByte>);
  map["fastbinarypacking16...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `FastPFor`

```

namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `FastPForLib`

```

namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `false`

```
  map["simdnewpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDNewPFor<4, Simple16<false>>, VariableByte>());
  map["newpfor"] = s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastbinarypacking16`

```
      new CompositeCodec<FastBinaryPacking<8>, VariableByte>);
  map["fastbinarypacking16"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastbinarypacking32`

```
      new CompositeCodec<FastBinaryPacking<16>, VariableByte>);
  map["fastbinarypacking32"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastbinarypacking8`

```
  CodecMap map;
  map["fastbinarypacking8"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<FastBinaryPacking<8>, VariableByte>);
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastpfor`

```
#include "simdoptpfor.h"
#include "fastpfor.h"
#include "simdfastpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastpfor128`

```
      std::shared_ptr<IntegerCODEC>(new vsencoding::VSEncodingBlocks(1U << 16));
  map["fastpfor128"] = std::shared_ptr<IntegerCODEC>(
      new Compo...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fastpfor256`

```
      new CompositeCodec<FastPFor<4>, VariableByte>());
  map["fastpfor256"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<FastPFor<8>, Va...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `find`

```
std::shared_ptr<IntegerCODEC> &CODECFactory::getFromName(std::string name) {
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "nam...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `first`

```
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->first);
  }
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `for`

```
#include "simple8b_rle.h"
#include "newpfor.h"
#include "simdnewpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `fprintf`

```
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n",...
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## G

### `going`

```
    }
    fprintf(stderr, "for now, I'm going to just return 'copy'\n");
    return scodecmap["copy"];
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## I

### `IntegerCODEC`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `ifdef`

```
  map["simple8b_rle"] = std::shared_ptr<IntegerCODEC>(new Simple8b_RLE<true>());
#ifdef VARINTG8IU_H__
  map["varintg8iu"] = std::shared_ptr<IntegerCO...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `include`

```
#include "codecfactory.h"
#include "common.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `initializefactory`

```

static CodecMap initializefactory() {
  CodecMap map;
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## J

### `JustCopy`

```
      new CompositeCodec<SIMDGroupSimple<true, true>, VariableByte>());
  map["copy"] = std::shared_ptr<IntegerCODEC>(new JustCopy());
  return map;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `JustSnappy`

```
#ifdef USESNAPPY
  map["snappy"] = std::shared_ptr<IntegerCODEC>(new JustSnappy());
#endif
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `just`

```
    }
    fprintf(stderr, "for now, I'm going to just return 'copy'\n");
    return scodecmap["copy"];
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## M

### `MaskedVByte`

```
  map["vbyte"] = std::shared_ptr<IntegerCODEC>(new VByte());
  map["maskedvbyte"] = std::shared_ptr<IntegerCODEC>(new MaskedVByte());
  map["streamvby...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `map`

```
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `maskedvbyte`

```
  map["vbyte"] = std::shared_ptr<IntegerCODEC>(new VByte());
  map["maskedvbyte"] = std::shared_ptr<IntegerCODEC>(new MaskedVByte());
  map["streamvby...
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## N

### `NewPFor`

```
  map["simdnewpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDNewPFor<4, Simple16<false>>, VariableByte>());
  map["newpfor"] = s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `name`

```

namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `namespace`

```

namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `new`

```
#include "simple8b_rle.h"
#include "newpfor.h"
#include "simdnewpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `newpfor`

```
#include "simple8b_rle.h"
#include "newpfor.h"
#include "simdnewpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `not`

```
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n",...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `now`

```
    }
    fprintf(stderr, "for now, I'm going to just return 'copy'\n");
    return scodecmap["copy"];
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## O

### `OPTPFor`

```
  map["optpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<OPTPFor<4, Simple16<false>>, VariableByte>());
  map["simdoptpfor"] = std::...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `optpfor`

```
#include "simdnewpfor.h"
#include "optpfor.h"
#include "simdoptpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## P

### `PFor`

```

namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `PFor2008`

```
  map["pfor2008"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<PFor2008, VariableByte>());
  map["simdnewpfor"] = std::shared_ptr<Integer...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `pfor`

```
#include "simple8b_rle.h"
#include "newpfor.h"
#include "simdnewpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `pfor2008`

```
#include "simdpfor.h"
#include "pfor2008.h"
#include "VarIntG8IU.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `possible`

```
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n", name.c_str());
    for (auto i = scodecmap.begin...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `push_back`

```
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
  }
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## R

### `refer`

```
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n",...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `return`

```
  }
  return ans;
}
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## S

### `SIMDBinaryPacking`

```
  map["simdbinarypacking"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDBinaryPacking, VariableByte>());
  map["simdgroupsimple"] = s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDFastPFor`

```
  map["simdfastpfor128"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDFastPFor<4>, VariableByte>());
  map["simdfastpfor256"] = std::...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDGroupSimple`

```
  map["simdgroupsimple"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDGroupSimple<false, false>, VariableByte>());
  map["simdgroupsi...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDNewPFor`

```
  map["simdnewpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDNewPFor<4, Simple16<false>>, VariableByte>());
  map["newpfor"] = s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDOPTPFor`

```
  map["simdoptpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDOPTPFor<4, Simple16<false>>, VariableByte>());
  map["varint"] = st...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDPFor`

```
  map["simdpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDPFor, VariableByte>());
  map["pfor2008"] = std::shared_ptr<IntegerCOD...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SIMDSimplePFor`

```
  map["simdsimplepfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDSimplePFor<>, VariableByte>());
  map["pfor"] =
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `Simple16`

```
  map["simdnewpfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDNewPFor<4, Simple16<false>>, VariableByte>());
  map["newpfor"] = s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `Simple8b`

```
  map["simple9_rle"] = std::shared_ptr<IntegerCODEC>(new Simple9_RLE<true>());
  map["simple8b"] = std::shared_ptr<IntegerCODEC>(new Simple8b<true>())...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `Simple8b_RLE`

```
  map["simple8b"] = std::shared_ptr<IntegerCODEC>(new Simple8b<true>());
  map["simple8b_rle"] = std::shared_ptr<IntegerCODEC>(new Simple8b_RLE<true>(...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `Simple9`

```
  map["simple16"] = std::shared_ptr<IntegerCODEC>(new Simple16<true>());
  map["simple9"] = std::shared_ptr<IntegerCODEC>(new Simple9<true>());
  map[...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `Simple9_RLE`

```
  map["simple9"] = std::shared_ptr<IntegerCODEC>(new Simple9<true>());
  map["simple9_rle"] = std::shared_ptr<IntegerCODEC>(new Simple9_RLE<true>());
...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `SimplePFor`

```
  map["simplepfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SimplePFor<>, VariableByte>());
  map["simdsimplepfor"] = std::shared_pt...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `StreamVByte`

```
  map["maskedvbyte"] = std::shared_ptr<IntegerCODEC>(new MaskedVByte());
  map["streamvbyte"] = std::shared_ptr<IntegerCODEC>(new StreamVByte());
  ma...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `scodecmap`

```
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `second`

```
  for (auto i = scodecmap.begin(); i != scodecmap.end(); ++i) {
    ans.push_back(i->second);
  }
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `shared_ptr`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdbinarypacking`

```
#include "VarIntG8IU.h"
#include "simdbinarypacking.h"
#include "snappydelta.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdfastpfor`

```
#include "fastpfor.h"
#include "simdfastpfor.h"
#include "variablebyte.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdfastpfor128`

```
      new CompositeCodec<FastPFor<8>, VariableByte>());
  map["simdfastpfor128"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDFastPFo...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdfastpfor256`

```
      new CompositeCodec<SIMDFastPFor<4>, VariableByte>());
  map["simdfastpfor256"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDFas...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdgroupsimple`

```
#include "streamvariablebyte.h"
#include "simdgroupsimple.h"

```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdgroupsimple_ringbuf`

```
      new CompositeCodec<SIMDGroupSimple<false, false>, VariableByte>());
  map["simdgroupsimple_ringbuf"] = std::shared_ptr<IntegerCODEC>(
      new ...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdnewpfor`

```
#include "newpfor.h"
#include "simdnewpfor.h"
#include "optpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdoptpfor`

```
#include "optpfor.h"
#include "simdoptpfor.h"
#include "fastpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdpfor`

```
#include "pfor.h"
#include "simdpfor.h"
#include "pfor2008.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdsimplepfor`

```
      new CompositeCodec<SimplePFor<>, VariableByte>());
  map["simdsimplepfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SIMDSimpleP...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simdvariablebyte`

```
#include "varintgb.h"
#include "simdvariablebyte.h"
#include "streamvariablebyte.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simple16`

```
#include "util.h"
#include "simple16.h"
#include "simple9.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simple8b`

```
#include "simple9_rle.h"
#include "simple8b.h"
#include "simple8b_rle.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simple8b_rle`

```
#include "simple8b.h"
#include "simple8b_rle.h"
#include "newpfor.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simple9`

```
#include "simple16.h"
#include "simple9.h"
#include "simple9_rle.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simple9_rle`

```
#include "simple9.h"
#include "simple9_rle.h"
#include "simple8b.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `simplepfor`

```
      new CompositeCodec<SIMDFastPFor<8>, VariableByte>());
  map["simplepfor"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<SimplePFor<>...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `snappy`

```
#include "simdbinarypacking.h"
#include "snappydelta.h"
#include "varintgb.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `snappydelta`

```
#include "simdbinarypacking.h"
#include "snappydelta.h"
#include "varintgb.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `static`

```

static CodecMap initializefactory() {
  CodecMap map;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `std`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `stderr`

```
  if (scodecmap.find(name) == scodecmap.end()) {
    fprintf(stderr, "name %s does not refer to a CODEC.\n"
                    "possible choices:\n",...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `streamvariablebyte`

```
#include "simdvariablebyte.h"
#include "streamvariablebyte.h"
#include "simdgroupsimple.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `streamvbyte`

```
  map["maskedvbyte"] = std::shared_ptr<IntegerCODEC>(new MaskedVByte());
  map["streamvbyte"] = std::shared_ptr<IntegerCODEC>(new StreamVByte());
  ma...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `string`

```

std::vector<std::string> CODECFactory::allNames() {
  std::vector<std::string> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## T

### `true`

```
  map["varintgb"] = std::shared_ptr<IntegerCODEC>(new VarIntGB<>());
  map["simple16"] = std::shared_ptr<IntegerCODEC>(new Simple16<true>());
  map["s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## U

### `USESNAPPY`

```
#endif
#ifdef USESNAPPY
  map["snappy"] = std::shared_ptr<IntegerCODEC>(new JustSnappy());
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `util`

```
#include "vsencoding.h"
#include "util.h"
#include "simple16.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)


## V

### `VARINTG8IU_H__`

```
  map["simple8b_rle"] = std::shared_ptr<IntegerCODEC>(new Simple8b_RLE<true>());
#ifdef VARINTG8IU_H__
  map["varintg8iu"] = std::shared_ptr<IntegerCO...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `VByte`

```
  map["varint"] = std::shared_ptr<IntegerCODEC>(new VariableByte());
  map["vbyte"] = std::shared_ptr<IntegerCODEC>(new VByte());
  map["maskedvbyte"]...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `VSEncodingBlocks`

```
  map["vsencoding"] =
      std::shared_ptr<IntegerCODEC>(new vsencoding::VSEncodingBlocks(1U << 16));
  map["fastpfor128"] = std::shared_ptr<IntegerC...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `VarIntG8IU`

```
#include "pfor2008.h"
#include "VarIntG8IU.h"
#include "simdbinarypacking.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `VarIntGB`

```
  map["streamvbyte"] = std::shared_ptr<IntegerCODEC>(new StreamVByte());
  map["varintgb"] = std::shared_ptr<IntegerCODEC>(new VarIntGB<>());
  map["s...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `VariableByte`

```
  map["fastbinarypacking8"] = std::shared_ptr<IntegerCODEC>(
      new CompositeCodec<FastBinaryPacking<8>, VariableByte>);
  map["fastbinarypacking16...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `variablebyte`

```
#include "simdfastpfor.h"
#include "variablebyte.h"
#include "compositecodec.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `varint`

```
#include "snappydelta.h"
#include "varintgb.h"
#include "simdvariablebyte.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `varintg8iu`

```
#ifdef VARINTG8IU_H__
  map["varintg8iu"] = std::shared_ptr<IntegerCODEC>(new VarIntG8IU());
#endif
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `varintgb`

```
#include "snappydelta.h"
#include "varintgb.h"
#include "simdvariablebyte.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `vbyte`

```
  map["varint"] = std::shared_ptr<IntegerCODEC>(new VariableByte());
  map["vbyte"] = std::shared_ptr<IntegerCODEC>(new VByte());
  map["maskedvbyte"]...
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `vector`

```
namespace FastPForLib {
std::vector<std::shared_ptr<IntegerCODEC>> CODECFactory::allSchemes() {
  std::vector<std::shared_ptr<IntegerCODEC>> ans;
```

[↑ Back to docs](codecfactory_cpp_docs.md)

### `vsencoding`

```
#include "codecs.h"
#include "vsencoding.h"
#include "util.h"
```

[↑ Back to docs](codecfactory_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
