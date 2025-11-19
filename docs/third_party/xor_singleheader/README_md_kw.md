# Keywords Index: README.md

**Source:** `third_party/xor_singleheader/README.md`
**Total Keywords:** 332

---


## A

### `AddAll`

```

    bool AddAll(uint64_t* data, const size_t start, const size_t end) {
        return binary_fuse8_populate(data + start, end - start, &filter);
```

[↑ Back to docs](README_md_docs.md)

### `Algorithmics`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `Allocation`

```
        if (!binary_fuse8_allocate(size, &filter)) {
            throw ::std::runtime_error("Allocation failed.");
        }
```

[↑ Back to docs](README_md_docs.md)

### `Apache`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `ArrayLength`

```
  uint32_t SegmentCountLength;
  uint32_t ArrayLength;
  uint8_t *Fingerprints; // points to ArrayLength bytes
```

[↑ Back to docs](README_md_docs.md)

### `about`

```

We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
```

[↑ Back to docs](README_md_docs.md)

### `abs`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `acceptable`

```
is not important to have a good hash function, but collisions should be unlikely
(~1/2^64). A few collisions are acceptable, but we expect that your i...
```

[↑ Back to docs](README_md_docs.md)

### `actions`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `add`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `almost`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `also`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `alternative`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `amount`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `and`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `appear`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `application`

```

For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword
```

[↑ Back to docs](README_md_docs.md)

### `are`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `art`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `arxiv`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `assuming`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `available`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)


## B

### `Big`

```
The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems ...
```

[↑ Back to docs](README_md_docs.md)

### `Binary`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `BinaryFuse`

```

class BinaryFuse {
public:
```

[↑ Back to docs](README_md_docs.md)

### `Bloom`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `badge`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `basic`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `bench`

```

## Running tests and benchmarks

```

[↑ Back to docs](README_md_docs.md)

### `benchmarks`

```

## Running tests and benchmarks

```

[↑ Back to docs](README_md_docs.md)

### `big_set`

```
```C
uint64_t *big_set = ...
binary_fuse8_t filter;
```

[↑ Back to docs](README_md_docs.md)

### `binary`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_allocate`

```
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions such as `binary_fuse16_allocate`, `binary_fuse16_populate`,
`binary_fus...
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_deserialize`

```
  binary_fuse16_free(&filter);
  binary_fuse16_deserialize(&filter, buffer);
  free(buffer);
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_free`

```
  binary_fuse16_serialize(&filter, buffer);
  binary_fuse16_free(&filter);
  binary_fuse16_deserialize(&filter, buffer);
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_populate`

```
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions such as `binary_fuse16_allocate`, `binary_fuse16_populate`,
`binary_fus...
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_serialization_bytes`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_serialize`

```
  char *buffer = (char*)malloc(buffer_size);
  binary_fuse16_serialize(&filter, buffer);
  binary_fuse16_free(&filter);
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse16_t`

```
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions suc...
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_allocate`

```
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
if(! is_ok ) {
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_contain`

```
}
binary_fuse8_contain(big_set[0], &filter); // will be true
binary_fuse8_contain(somerandomvalue, &filter); // will be false with high probability
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_free`

```

binary_fuse8_free(&filter);
```
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_populate`

```
}
is_ok = binary_fuse8_populate(big_set, size, &filter);
if(! is_ok ) {
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_s`

```
    inline size_t SizeInBytes() const {
        return binary_fuse8_size_in_bytes(&filter);
    }
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_size_in_bytes`

```
    inline size_t SizeInBytes() const {
        return binary_fuse8_size_in_bytes(&filter);
    }
```

[↑ Back to docs](README_md_docs.md)

### `binary_fuse8_t`

```
uint64_t *big_set = ...
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
```

[↑ Back to docs](README_md_docs.md)

### `binaryfusefilter`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `bit`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `bits`

```
 fpp 0.00392 (estimated)
 bits per entry 9.04
 bits per entry 7.99 (theoretical lower bound)
```

[↑ Back to docs](README_md_docs.md)

### `bnclabs`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)

### `bool`

```
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
if(! is_ok ) {
```

[↑ Back to docs](README_md_docs.md)

### `both`

```

This is a simple C header-only library. It implements both binary fuse and xor filters.

```

[↑ Back to docs](README_md_docs.md)

### `bound`

```
 bits per entry 9.04
 bits per entry 7.99 (theoretical lower bound)
 efficiency ratio 1.131
```

[↑ Back to docs](README_md_docs.md)

### `buffer`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)

### `buffer_size`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)

### `build`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `built`

```

For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword
```

[↑ Back to docs](README_md_docs.md)

### `business`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `but`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `bytes`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)


## C

### `C99`

```
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
* [Julia](https://github.com/JokingHero/FastFilter.jl)
```

[↑ Back to docs](README_md_docs.md)

### `Contain`

```
    }
    inline bool Contain(uint64_t &item) const {
        return binary_fuse8_contain(item, &filter);
```

[↑ Back to docs](README_md_docs.md)

### `Cuckoo`

```
* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experiment...
```

[↑ Back to docs](README_md_docs.md)

### `can`

```

If you want a C++ version, you can roll your own:

```

[↑ Back to docs](README_md_docs.md)

### `char`

```
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
  binary_fuse16_serialize(&filter, buf...
```

[↑ Back to docs](README_md_docs.md)

### `check`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `class`

```

class BinaryFuse {
public:
```

[↑ Back to docs](README_md_docs.md)

### `codri`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)

### `collisions`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `com`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `comparison`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `compressible`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `concise`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `const`

```
public:
    explicit BinaryFuse(const size_t size) {
        if (!binary_fuse8_allocate(size, &filter)) {
```

[↑ Back to docs](README_md_docs.md)

### `construct`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `construction`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `cuckoo`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)


## D

### `DOI`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `Daniel`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `data`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `databend`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `datafuselabs`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `delete`

```
private:
    BinaryFuse(const BinaryFuse & o) = delete;
};
```

[↑ Back to docs](README_md_docs.md)

### `deserialize`

```
  binary_fuse16_free(&filter);
  binary_fuse16_deserialize(&filter, buffer);
  free(buffer);
```

[↑ Back to docs](README_md_docs.md)

### `disk`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `does`

```

The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems...
```

[↑ Back to docs](README_md_docs.md)

### `duplicated`

```
(~1/2^64). A few collisions are acceptable, but we expect that your initial set
should have no duplicated entry.

```

[↑ Back to docs](README_md_docs.md)


## E

### `Erlang`

```
* [Go](https://github.com/FastFilter/xorfilter)
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [...
```

[↑ Back to docs](README_md_docs.md)

### `Experimental`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `easily`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `efficiency`

```
 bits per entry 7.99 (theoretical lower bound)
 efficiency ratio 1.131
....
```

[↑ Back to docs](README_md_docs.md)

### `element`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `end`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `endian`

```

The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems...
```

[↑ Back to docs](README_md_docs.md)

### `endianess`

```

The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems...
```

[↑ Back to docs](README_md_docs.md)

### `entry`

```
(~1/2^64). A few collisions are acceptable, but we expect that your initial set
should have no duplicated entry.

```

[↑ Back to docs](README_md_docs.md)

### `estimated`

```
testing binary fuse8
 fpp 0.00392 (estimated)
 bits per entry 9.04
```

[↑ Back to docs](README_md_docs.md)

### `etc`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `example`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `exor_filter`

```
* [Go](https://github.com/FastFilter/xorfilter)
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [...
```

[↑ Back to docs](README_md_docs.md)

### `expect`

```
is not important to have a good hash function, but collisions should be unlikely
(~1/2^64). A few collisions are acceptable, but we expect that your i...
```

[↑ Back to docs](README_md_docs.md)

### `expected`

```

The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems...
```

[↑ Back to docs](README_md_docs.md)

### `explicit`

```
public:
    explicit BinaryFuse(const size_t size) {
        if (!binary_fuse8_allocate(size, &filter)) {
```

[↑ Back to docs](README_md_docs.md)


## F

### `Fast`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `FastFilter`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `FastIndex`

```
* [Julia](https://github.com/JokingHero/FastFilter.jl)
* [C#](https://github.com/jonmat/FastIndex)

```

[↑ Back to docs](README_md_docs.md)

### `Faster`

```
* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experiment...
```

[↑ Back to docs](README_md_docs.md)

### `Filter`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `FilterPassword`

```
For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword

```

[↑ Back to docs](README_md_docs.md)

### `Filters`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `Fingerprints`

```
    BinaryFuse(BinaryFuse && o) : filter(o.filter)  {
        o.filter.Fingerprints = nullptr; // we take ownership for the data
    }
```

[↑ Back to docs](README_md_docs.md)

### `For`

```

For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword
```

[↑ Back to docs](README_md_docs.md)

### `Furthermore`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `Fuse`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `failed`

```
        if (!binary_fuse8_allocate(size, &filter)) {
            throw ::std::runtime_error("Allocation failed.");
        }
```

[↑ Back to docs](README_md_docs.md)

### `fair`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `false`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `far`

```
We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. Th...
```

[↑ Back to docs](README_md_docs.md)

### `fast`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `faster`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `fastfilter`

```
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](https://github.com/Polochon-street/rustxorfilter)
*...
```

[↑ Back to docs](README_md_docs.md)

### `fastfilter_cpp`

```
* [Zig](https://github.com/hexops/fastfilter)
* [C++](https://github.com/FastFilter/fastfilter_cpp)
* [Java](https://github.com/FastFilter/fastfilter_...
```

[↑ Back to docs](README_md_docs.md)

### `fastfilter_java`

```
* [C++](https://github.com/FastFilter/fastfilter_cpp)
* [Java](https://github.com/FastFilter/fastfilter_java)
* [Python](https://github.com/GreyDireWo...
```

[↑ Back to docs](README_md_docs.md)

### `few`

```
is not important to have a good hash function, but collisions should be unlikely
(~1/2^64). A few collisions are acceptable, but we expect that your i...
```

[↑ Back to docs](README_md_docs.md)

### `figures`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `file`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `filter`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `filters`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `first`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `follows`

```

You may serialize the data as follows:

```

[↑ Back to docs](README_md_docs.md)

### `for`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `fpp`

```
testing binary fuse8
 fpp 0.00392 (estimated)
 bits per entry 9.04
```

[↑ Back to docs](README_md_docs.md)

### `free`

```

binary_fuse8_free(&filter);
```
```

[↑ Back to docs](README_md_docs.md)

### `friendly`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `function`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `functions`

```
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions such as `binary_fuse16_allocate`, `binary_fuse16_populate`,
`binary_fus...
```

[↑ Back to docs](README_md_docs.md)

### `fuse`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `fuse8`

```
uint64_t *big_set = ...
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
```

[↑ Back to docs](README_md_docs.md)


## G

### `GCC`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `Graf`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `GreyDireWolf`

```
* [Java](https://github.com/FastFilter/fastfilter_java)
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
```

[↑ Back to docs](README_md_docs.md)

### `github`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `good`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `gzip`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)


## H

### `Header`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `handle`

```

The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems...
```

[↑ Back to docs](README_md_docs.md)

### `has`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `hash`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `have`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `header`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `hexops`

```
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](https://github.com/Polochon-street/rustxorfilter)
*...
```

[↑ Back to docs](README_md_docs.md)

### `high`

```
binary_fuse8_contain(big_set[0], &filter); // will be true
binary_fuse8_contain(somerandomvalue, &filter); // will be false with high probability

```

[↑ Back to docs](README_md_docs.md)

### `http`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `https`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)


## I

### `Implementations`

```

## Implementations of xor and binary fuse filters in other programmming languages

```

[↑ Back to docs](README_md_docs.md)

### `img`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `implements`

```

This is a simple C header-only library. It implements both binary fuse and xor filters.

```

[↑ Back to docs](README_md_docs.md)

### `important`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `include`

```
```C++
#include "binaryfusefilter.h"

```

[↑ Back to docs](README_md_docs.md)

### `index`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `initial`

```
is not important to have a good hash function, but collisions should be unlikely
(~1/2^64). A few collisions are acceptable, but we expect that your i...
```

[↑ Back to docs](README_md_docs.md)

### `inline`

```
    }
    inline bool Contain(uint64_t &item) const {
        return binary_fuse8_contain(item, &filter);
```

[↑ Back to docs](README_md_docs.md)

### `instance`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `integer`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `integers`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `is_ok`

```
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
if(! is_ok ) {
```

[↑ Back to docs](README_md_docs.md)

### `item`

```
    }
    inline bool Contain(uint64_t &item) const {
        return binary_fuse8_contain(item, &filter);
```

[↑ Back to docs](README_md_docs.md)


## J

### `Java`

```
* [C++](https://github.com/FastFilter/fastfilter_cpp)
* [Java](https://github.com/FastFilter/fastfilter_java)
* [Python](https://github.com/GreyDireWo...
```

[↑ Back to docs](README_md_docs.md)

### `JokingHero`

```
* [C99](https://github.com/skeeto/xf8)
* [Julia](https://github.com/JokingHero/FastFilter.jl)
* [C#](https://github.com/jonmat/FastIndex)
```

[↑ Back to docs](README_md_docs.md)

### `Journal`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `Julia`

```
* [C99](https://github.com/skeeto/xf8)
* [Julia](https://github.com/JokingHero/FastFilter.jl)
* [C#](https://github.com/jonmat/FastIndex)
```

[↑ Back to docs](README_md_docs.md)

### `jonmat`

```
* [Julia](https://github.com/JokingHero/FastFilter.jl)
* [C#](https://github.com/jonmat/FastIndex)

```

[↑ Back to docs](README_md_docs.md)


## L

### `Lemire`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `languages`

```

## Implementations of xor and binary fuse filters in other programmming languages

```

[↑ Back to docs](README_md_docs.md)

### `library`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `license`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `little`

```
The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems ...
```

[↑ Back to docs](README_md_docs.md)

### `lower`

```
We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. Th...
```

[↑ Back to docs](README_md_docs.md)


## M

### `MSYS2`

```
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/FastFilter/xor...
```

[↑ Back to docs](README_md_docs.md)

### `Memory`

```

## Memory requirement

```

[↑ Back to docs](README_md_docs.md)

### `Mueller`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `made`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `make`

```

To run tests: `make test`.

```

[↑ Back to docs](README_md_docs.md)

### `malloc`

```
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
  binary_fuse16_serialize(&filter, buf...
```

[↑ Back to docs](README_md_docs.md)

### `map`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `may`

```
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions suc...
```

[↑ Back to docs](README_md_docs.md)

### `memory`

```
if(! is_ok ) {
    // do something (you have run out of memory)
}
```

[↑ Back to docs](README_md_docs.md)

### `more`

```
Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternati...
```

[↑ Back to docs](README_md_docs.md)

### `mpope9`

```
* [Go](https://github.com/FastFilter/xorfilter)
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [...
```

[↑ Back to docs](README_md_docs.md)

### `msys2`

```
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/FastFilter/xor...
```

[↑ Back to docs](README_md_docs.md)


## N

### `naturally`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `need`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `needs`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `not`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `nullptr`

```
    BinaryFuse(BinaryFuse && o) : filter(o.filter)  {
        o.filter.Fingerprints = nullptr; // we take ownership for the data
    }
```

[↑ Back to docs](README_md_docs.md)


## O

### `only`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `org`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `other`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `out`

```
if(! is_ok ) {
    // do something (you have run out of memory)
}
```

[↑ Back to docs](README_md_docs.md)

### `over`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `own`

```

If you want a C++ version, you can roll your own:

```

[↑ Back to docs](README_md_docs.md)

### `ownership`

```
    BinaryFuse(BinaryFuse && o) : filter(o.filter)  {
        o.filter.Fingerprints = nullptr; // we take ownership for the data
    }
```

[↑ Back to docs](README_md_docs.md)


## P

### `Persistent`

```

## Persistent usage

```

[↑ Back to docs](README_md_docs.md)

### `Polochon`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)

### `Python`

```
* [Java](https://github.com/FastFilter/fastfilter_java)
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
```

[↑ Back to docs](README_md_docs.md)

### `part`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `per`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `plan`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `png`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `points`

```
  uint32_t ArrayLength;
  uint8_t *Fingerprints; // points to ArrayLength bytes
} binary_fuse8_t;
```

[↑ Back to docs](README_md_docs.md)

### `positive`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `possible`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `private`

```

private:
    BinaryFuse(const BinaryFuse & o) = delete;
```

[↑ Back to docs](README_md_docs.md)

### `probability`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `production`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `programmming`

```

## Implementations of xor and binary fuse filters in other programmming languages

```

[↑ Back to docs](README_md_docs.md)

### `project`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `public`

```
class BinaryFuse {
public:
    explicit BinaryFuse(const size_t size) {
```

[↑ Back to docs](README_md_docs.md)

### `pyxorfilter`

```
* [Java](https://github.com/FastFilter/fastfilter_java)
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
```

[↑ Back to docs](README_md_docs.md)


## Q

### `quickly`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `quite`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)


## R

### `Running`

```

## Running tests and benchmarks

```

[↑ Back to docs](README_md_docs.md)

### `Rust`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)

### `rare`

```
The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems ...
```

[↑ Back to docs](README_md_docs.md)

### `ratio`

```
 bits per entry 7.99 (theoretical lower bound)
 efficiency ratio 1.131
....
```

[↑ Back to docs](README_md_docs.md)

### `requirement`

```

## Memory requirement

```

[↑ Back to docs](README_md_docs.md)

### `return`

```
    bool AddAll(uint64_t* data, const size_t start, const size_t end) {
        return binary_fuse8_populate(data + start, end - start, &filter);
    ...
```

[↑ Back to docs](README_md_docs.md)

### `roll`

```

If you want a C++ version, you can roll your own:

```

[↑ Back to docs](README_md_docs.md)

### `run`

```
if(! is_ok ) {
    // do something (you have run out of memory)
}
```

[↑ Back to docs](README_md_docs.md)

### `runtime_error`

```
        if (!binary_fuse8_allocate(size, &filter)) {
            throw ::std::runtime_error("Allocation failed.");
        }
```

[↑ Back to docs](README_md_docs.md)

### `rustxorfilter`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)


## S

### `Seed`

```
typedef struct binary_fuse8_s {
  uint64_t Seed;
  uint32_t SegmentLength;
```

[↑ Back to docs](README_md_docs.md)

### `SegmentCount`

```
  uint32_t SegmentLengthMask;
  uint32_t SegmentCount;
  uint32_t SegmentCountLength;
```

[↑ Back to docs](README_md_docs.md)

### `SegmentCountLength`

```
  uint32_t SegmentCount;
  uint32_t SegmentCountLength;
  uint32_t ArrayLength;
```

[↑ Back to docs](README_md_docs.md)

### `SegmentLength`

```
  uint64_t Seed;
  uint32_t SegmentLength;
  uint32_t SegmentLengthMask;
```

[↑ Back to docs](README_md_docs.md)

### `SegmentLengthMask`

```
  uint32_t SegmentLength;
  uint32_t SegmentLengthMask;
  uint32_t SegmentCount;
```

[↑ Back to docs](README_md_docs.md)

### `SizeInBytes`

```
    }
    inline size_t SizeInBytes() const {
        return binary_fuse8_size_in_bytes(&filter);
```

[↑ Back to docs](README_md_docs.md)

### `Smaller`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `save`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `seconds`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `see`

```

For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword
```

[↑ Back to docs](README_md_docs.md)

### `serialization`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)

### `serialize`

```

You may serialize the data as follows:

```

[↑ Back to docs](README_md_docs.md)

### `set`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `should`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `simple`

```

This is a simple C header-only library. It implements both binary fuse and xor filters.

```

[↑ Back to docs](README_md_docs.md)

### `simply`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `size`

```
binary_fuse8_t filter;
bool is_ok = binary_fuse8_allocate(size, &filter);
if(! is_ok ) {
```

[↑ Back to docs](README_md_docs.md)

### `size_t`

```
```C
  size_t buffer_size = binary_fuse16_serialization_bytes(&filter);
  char *buffer = (char*)malloc(buffer_size);
```

[↑ Back to docs](README_md_docs.md)

### `skeeto`

```
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
* [Julia](https://github.com/JokingHero/FastFilter.jl)
```

[↑ Back to docs](README_md_docs.md)

### `slower`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `smaller`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `somerandomvalue`

```
binary_fuse8_contain(big_set[0], &filter); // will be true
binary_fuse8_contain(somerandomvalue, &filter); // will be false with high probability

```

[↑ Back to docs](README_md_docs.md)

### `something`

```
if(! is_ok ) {
    // do something (you have run out of memory)
}
```

[↑ Back to docs](README_md_docs.md)

### `somewhat`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `src`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `standard`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `start`

```

    bool AddAll(uint64_t* data, const size_t start, const size_t end) {
        return binary_fuse8_populate(data + start, end - start, &filter);
```

[↑ Back to docs](README_md_docs.md)

### `state`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `std`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `street`

```
* [Erlang](https://github.com/mpope9/exor_filter)
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](h...
```

[↑ Back to docs](README_md_docs.md)

### `strings`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `struct`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `structure`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `structures`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `such`

```
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions such as `binary_fuse16_allocate`, `binary_fuse16_populate`,
`binary_fus...
```

[↑ Back to docs](README_md_docs.md)

### `svg`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `systems`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)


## T

### `Than`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `The`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `They`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `This`

```

This is a simple C header-only library. It implements both binary fuse and xor filters.

```

[↑ Back to docs](README_md_docs.md)

### `Thomas`

```

* Thomas Mueller Graf, Daniel Lemire, [Binary Fuse Filters: Fast and Smaller Than Xor Filters](http://arxiv.org/abs/2201.01174), Journal of Experimen...
```

[↑ Back to docs](README_md_docs.md)

### `Thus`

```

The data structure of a `binary_fuse8_t` instance quite simple. Thus you can easily save it to disk or memory-map it. E.g., we have

```

[↑ Back to docs](README_md_docs.md)

### `take`

```
    BinaryFuse(BinaryFuse && o) : filter(o.filter)  {
        o.filter.Fingerprints = nullptr; // we take ownership for the data
    }
```

[↑ Back to docs](README_md_docs.md)

### `techniques`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `temporary`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `test`

```

## Running tests and benchmarks

```

[↑ Back to docs](README_md_docs.md)

### `testing`

```
./unit
testing binary fuse8
 fpp 0.00392 (estimated)
```

[↑ Back to docs](README_md_docs.md)

### `tests`

```

## Running tests and benchmarks

```

[↑ Back to docs](README_md_docs.md)

### `than`

```
Furthermore, unlike Bloom filters, xor and binary fuse filters are naturally compressible using standard techniques (gzip, zstd, etc.).
They are also ...
```

[↑ Back to docs](README_md_docs.md)

### `that`

```

We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-...
```

[↑ Back to docs](README_md_docs.md)

### `the`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `them`

```
We are assuming that your set is made of 64-bit integers. If you have a set of strings
or other data structures, you need to hash them first to a 64-b...
```

[↑ Back to docs](README_md_docs.md)

### `then`

```

The construction of a binary fuse filter is fast but it needs a fair amount of temporary memory: plan for about 24 bytes of memory per set entry. It ...
```

[↑ Back to docs](README_md_docs.md)

### `theoretical`

```
 bits per entry 9.04
 bits per entry 7.99 (theoretical lower bound)
 efficiency ratio 1.131
```

[↑ Back to docs](README_md_docs.md)

### `this`

```

For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword
```

[↑ Back to docs](README_md_docs.md)

### `throw`

```
        if (!binary_fuse8_allocate(size, &filter)) {
            throw ::std::runtime_error("Allocation failed.");
        }
```

[↑ Back to docs](README_md_docs.md)

### `times`

```
We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. Th...
```

[↑ Back to docs](README_md_docs.md)

### `took`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `true`

```
}
binary_fuse8_contain(big_set[0], &filter); // will be true
binary_fuse8_contain(somerandomvalue, &filter); // will be false with high probability
```

[↑ Back to docs](README_md_docs.md)

### `twice`

```

We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
```

[↑ Back to docs](README_md_docs.md)

### `type`

```
but has a far lower false-positive probability (256 times smaller):
about 0.0015%. The type is `binary_fuse16_t` and you may use it with
functions suc...
```

[↑ Back to docs](README_md_docs.md)

### `typedef`

```
```C
typedef struct binary_fuse8_s {
  uint64_t Seed;
```

[↑ Back to docs](README_md_docs.md)


## U

### `Ubuntu`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `ubuntu`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `uint32_t`

```
  uint64_t Seed;
  uint32_t SegmentLength;
  uint32_t SegmentLengthMask;
```

[↑ Back to docs](README_md_docs.md)

### `uint64_t`

```
```C
uint64_t *big_set = ...
binary_fuse8_t filter;
```

[↑ Back to docs](README_md_docs.md)

### `uint8_t`

```
  uint32_t ArrayLength;
  uint8_t *Fingerprints; // points to ArrayLength bytes
} binary_fuse8_t;
```

[↑ Back to docs](README_md_docs.md)

### `under`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `unit`

```
$ make test
$ ./unit
./unit
```

[↑ Back to docs](README_md_docs.md)

### `unlike`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)

### `unlikely`

```
or other data structures, you need to hash them first to a 64-bit integer. It
is not important to have a good hash function, but collisions should be ...
```

[↑ Back to docs](README_md_docs.md)

### `usage`

```

## Persistent usage

```

[↑ Back to docs](README_md_docs.md)

### `use`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `used`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `uses`

```

We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
```

[↑ Back to docs](README_md_docs.md)

### `using`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)


## V

### `values`

```
testing binary fuse8 size = 10000000
It took 0.358196 seconds to build an index over 10000000 values.
It took 0.355775 seconds to build an index over ...
```

[↑ Back to docs](README_md_docs.md)

### `vanishingly`

```
The serialization does not handle endianess: it is expected that you will serialize
and deserialize on the little endian systems. (Big endian systems ...
```

[↑ Back to docs](README_md_docs.md)

### `version`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)


## W

### `want`

```

If you want a C++ version, you can roll your own:

```

[↑ Back to docs](README_md_docs.md)

### `whether`

```

Bloom filters are used to quickly check whether an element is part of a set.
Xor filters and binary fuse filters are faster and more concise alternat...
```

[↑ Back to docs](README_md_docs.md)

### `which`

```

We also have a 16-bit version which uses about twice the memory,
but has a far lower false-positive probability (256 times smaller):
```

[↑ Back to docs](README_md_docs.md)

### `width`

```

<img src="figures/comparison.png" width="50%"/>

```

[↑ Back to docs](README_md_docs.md)

### `will`

```
}
binary_fuse8_contain(big_set[0], &filter); // will be true
binary_fuse8_contain(somerandomvalue, &filter); // will be false with high probability
```

[↑ Back to docs](README_md_docs.md)

### `with`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `word`

```
For a simple application built on this library, see
https://github.com/FastFilter/FilterPassword

```

[↑ Back to docs](README_md_docs.md)

### `workflows`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `works`

```

The basic version works with 8-bit word and has a false-positive probability of
1/256 (or 0.4%).
```

[↑ Back to docs](README_md_docs.md)

### `wrapper`

```

## C++ wrapper

```

[↑ Back to docs](README_md_docs.md)


## X

### `Xor`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `xf8`

```
* [Python](https://github.com/GreyDireWolf/pyxorfilter)
* [C99](https://github.com/skeeto/xf8)
* [Julia](https://github.com/JokingHero/FastFilter.jl)
```

[↑ Back to docs](README_md_docs.md)

### `xor`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `xor_singleheader`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `xorfilter`

```

* [Go](https://github.com/FastFilter/xorfilter)
* [Erlang](https://github.com/mpope9/exor_filter)
```

[↑ Back to docs](README_md_docs.md)


## Y

### `You`

```

You may serialize the data as follows:

```

[↑ Back to docs](README_md_docs.md)

### `yml`

```
## Header-only Xor and Binary Fuse Filter library
[![Ubuntu 22.04 CI (GCC 11)](https://github.com/FastFilter/xor_singleheader/actions/workflows/ubuntu...
```

[↑ Back to docs](README_md_docs.md)

### `you`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)

### `your`

```

To use the state-of-the-art binary fuse filters, simply add (for example) the `binaryfusefilter.h` file to your project.  It is made available under ...
```

[↑ Back to docs](README_md_docs.md)


## Z

### `Zig`

```
* Rust: [1](https://github.com/bnclabs/xorfilter), [2](https://github.com/codri/xorfilter-rs), [3](https://github.com/Polochon-street/rustxorfilter)
*...
```

[↑ Back to docs](README_md_docs.md)

### `zstd`

```
Xor filters and binary fuse filters are faster and more concise alternative to Bloom filters.
Furthermore, unlike Bloom filters, xor and binary fuse f...
```

[↑ Back to docs](README_md_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
