# Keywords Index: memutil.h

**Source:** `third_party/fastpfor/headers/memutil.h`
**Total Keywords:** 147

---


## A

### `AlignedSTLAllocator`

```
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllocator {
public:
```

[↑ Back to docs](memutil_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `actual`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `address`

```

  pointer address(reference value) const { return &value; }
  const_pointer address(const_reference value) const { return &value; }
```

[↑ Back to docs](memutil_h_docs.md)

### `aligned`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)

### `alignment`

```

template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
```

[↑ Back to docs](memutil_h_docs.md)

### `allocate`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `allocated`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `allocator`

```

  // rebind allocator to type U
  template <class U> struct rebind {
```

[↑ Back to docs](memutil_h_docs.md)

### `allocators`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)

### `alternative`

```
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
     * s...
```

[↑ Back to docs](memutil_h_docs.md)

### `and`

```

  /* constructors and destructor
   * - nothing to do because the allocator has no state
```

[↑ Back to docs](memutil_h_docs.md)

### `answer`

```
        ::operator new(sizeof(uintptr_t) + (num + alignment) * sizeof(T)));
    size_t *answer = moveToBoundary<size_t, alignment>(buffer + 1);
    *(...
```

[↑ Back to docs](memutil_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `assize_t`

```
  void deallocate(pointer p, size_type /*num*/) {
    const size_t *assize_t = reinterpret_cast<size_t *>(p);
    const size_t offset = assize_t[-1];
```

[↑ Back to docs](memutil_h_docs.md)


## B

### `because`

```
  /* constructors and destructor
   * - nothing to do because the allocator has no state
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `between`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)

### `bool`

```
template <class T1, size_t t, class T2>
bool operator==(const AlignedSTLAllocator<T1, t> &, const T2 &) throw() {
  return true;
```

[↑ Back to docs](memutil_h_docs.md)

### `buffer`

```
     */
    size_t *buffer = reinterpret_cast<size_t *>(
        ::operator new(sizeof(uintptr_t) + (num + alignment) * sizeof(T)));
```

[↑ Back to docs](memutil_h_docs.md)

### `but`

```
  /*
   *  allocate but don't initialize num elements of type T
   *
```

[↑ Back to docs](memutil_h_docs.md)


## C

### `cache`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)

### `cacheallocator`

```
// typical cache line
typedef AlignedSTLAllocator<uint32_t, 64> cacheallocator;

```

[↑ Back to docs](memutil_h_docs.md)

### `calling`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `can`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `class`

```

template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
```

[↑ Back to docs](memutil_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `common`

```

#include "common.h"

```

[↑ Back to docs](memutil_h_docs.md)

### `compilers`

```
   *
   *  This implementation is potentially unsafe on some compilers.
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `const`

```
  typedef T *pointer;
  typedef const T *const_pointer;
  typedef T &reference;
```

[↑ Back to docs](memutil_h_docs.md)

### `const_pointer`

```
  typedef T *pointer;
  typedef const T *const_pointer;
  typedef T &reference;
```

[↑ Back to docs](memutil_h_docs.md)

### `const_reference`

```
  typedef T &reference;
  typedef const T &const_reference;
  typedef std::size_t size_type;
```

[↑ Back to docs](memutil_h_docs.md)

### `construct`

```

  /* constructors and destructor
   * - nothing to do because the allocator has no state
```

[↑ Back to docs](memutil_h_docs.md)

### `constructors`

```

  /* constructors and destructor
   * - nothing to do because the allocator has no state
```

[↑ Back to docs](memutil_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](memutil_h_docs.md)

### `data`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `deallocate`

```

  // deallocate storage p of deleted elements
  void deallocate(pointer p, size_type /*num*/) {
```

[↑ Back to docs](memutil_h_docs.md)

### `define`

```
#ifndef MEMUTIL_H_
#define MEMUTIL_H_

```

[↑ Back to docs](memutil_h_docs.md)

### `definitions`

```
public:
  // type definitions
  typedef T value_type;
```

[↑ Back to docs](memutil_h_docs.md)

### `delete`

```

  // deallocate storage p of deleted elements
  void deallocate(pointer p, size_type /*num*/) {
```

[↑ Back to docs](memutil_h_docs.md)

### `deleted`

```

  // deallocate storage p of deleted elements
  void deallocate(pointer p, size_type /*num*/) {
```

[↑ Back to docs](memutil_h_docs.md)

### `destroy`

```

  // destroy elements of initialized storage p
  void destroy(pointer p) { p->~T(); }
```

[↑ Back to docs](memutil_h_docs.md)

### `destructor`

```

  /* constructors and destructor
   * - nothing to do because the allocator has no state
```

[↑ Back to docs](memutil_h_docs.md)

### `difference_type`

```
  typedef std::size_t size_type;
  typedef std::ptrdiff_t difference_type;

```

[↑ Back to docs](memutil_h_docs.md)

### `distinguish`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)

### `don`

```
  /*
   *  allocate but don't initialize num elements of type T
   *
```

[↑ Back to docs](memutil_h_docs.md)


## E

### `elements`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `endif`

```

#endif /* MEMUTIL_H_ */

```

[↑ Back to docs](memutil_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](memutil_h_docs.md)

### `false`

```
bool operator!=(const AlignedSTLAllocator<T1, t> &, const T2 &) throw() {
  return false;
}
```

[↑ Back to docs](memutil_h_docs.md)

### `for`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)


## H

### `has`

```
  /* constructors and destructor
   * - nothing to do because the allocator has no state
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `hash`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `here`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)


## I

### `ifndef`

```

#ifndef MEMUTIL_H_
#define MEMUTIL_H_
```

[↑ Back to docs](memutil_h_docs.md)

### `implementation`

```
   *
   *  This implementation is potentially unsafe on some compilers.
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `inbyte`

```

template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
```

[↑ Back to docs](memutil_h_docs.md)

### `include`

```

#include "common.h"

```

[↑ Back to docs](memutil_h_docs.md)

### `initialize`

```
  /*
   *  allocate but don't initialize num elements of type T
   *
```

[↑ Back to docs](memutil_h_docs.md)

### `initialized`

```

  // destroy elements of initialized storage p
  void destroy(pointer p) { p->~T(); }
```

[↑ Back to docs](memutil_h_docs.md)


## K

### `kind`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](memutil_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](memutil_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `like`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `line`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)

### `lines`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)


## M

### `MEMUTIL_H_`

```

#ifndef MEMUTIL_H_
#define MEMUTIL_H_
```

[↑ Back to docs](memutil_h_docs.md)

### `make`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `max`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `max_size`

```
  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
    return (std::numeric_limits<std::size_t>::max)...
```

[↑ Back to docs](memutil_h_docs.md)

### `maximum`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `memory`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)

### `might`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](memutil_h_docs.md)

### `nasty`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `new`

```
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
     * s...
```

[↑ Back to docs](memutil_h_docs.md)

### `newly`

```
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
     * s...
```

[↑ Back to docs](memutil_h_docs.md)

### `nothing`

```
  /* constructors and destructor
   * - nothing to do because the allocator has no state
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `num`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `number`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `numeric_limits`

```
  size_type max_size() const throw() {
    return (std::numeric_limits<std::size_t>::max)() / sizeof(T);
  }
```

[↑ Back to docs](memutil_h_docs.md)


## O

### `object`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `offset`

```
    const size_t *assize_t = reinterpret_cast<size_t *>(p);
    const size_t offset = assize_t[-1];
    ::operator delete(
```

[↑ Back to docs](memutil_h_docs.md)

### `operator`

```
    size_t *buffer = reinterpret_cast<size_t *>(
        ::operator new(sizeof(uintptr_t) + (num + alignment) * sizeof(T)));
    size_t *answer = move...
```

[↑ Back to docs](memutil_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `other`

```
  template <class U> struct rebind {
    typedef AlignedSTLAllocator<U, alignment> other;
  };
```

[↑ Back to docs](memutil_h_docs.md)

### `our`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)


## P

### `placement`

```
  void construct(pointer p, const T &value) {
    // initialize memory with placement new
    new (p) T(value);
```

[↑ Back to docs](memutil_h_docs.md)

### `pointer`

```
  typedef T value_type;
  typedef T *pointer;
  typedef const T *const_pointer;
```

[↑ Back to docs](memutil_h_docs.md)

### `position`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `potentially`

```
   *
   *  This implementation is potentially unsafe on some compilers.
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `ptrdiff_t`

```
  typedef std::size_t size_type;
  typedef std::ptrdiff_t difference_type;

```

[↑ Back to docs](memutil_h_docs.md)

### `public`

```
template <class T, size_t alignment> class AlignedSTLAllocator {
public:
  // type definitions
```

[↑ Back to docs](memutil_h_docs.md)

### `purposes`

```

// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
```

[↑ Back to docs](memutil_h_docs.md)


## R

### `rebind`

```

  // rebind allocator to type U
  template <class U> struct rebind {
```

[↑ Back to docs](memutil_h_docs.md)

### `reference`

```
  typedef const T *const_pointer;
  typedef T &reference;
  typedef const T &const_reference;
```

[↑ Back to docs](memutil_h_docs.md)

### `reinterpret_cast`

```
template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
      (reinterpret_cast<uintptr_t>(inbyte) + (alig...
```

[↑ Back to docs](memutil_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `return`

```
template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
      (reinterpret_cast<uintptr_t>(inbyte) + (alig...
```

[↑ Back to docs](memutil_h_docs.md)


## S

### `STL`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `size_t`

```

template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
```

[↑ Back to docs](memutil_h_docs.md)

### `size_type`

```
  typedef const T &const_reference;
  typedef std::size_t size_type;
  typedef std::ptrdiff_t difference_type;
```

[↑ Back to docs](memutil_h_docs.md)

### `sizeof`

```
  size_type max_size() const throw() {
    return (std::numeric_limits<std::size_t>::max)() / sizeof(T);
  }
```

[↑ Back to docs](memutil_h_docs.md)

### `slow`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `some`

```
   *
   *  This implementation is potentially unsafe on some compilers.
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `state`

```
  /* constructors and destructor
   * - nothing to do because the allocator has no state
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `std`

```
  typedef const T &const_reference;
  typedef std::size_t size_type;
  typedef std::ptrdiff_t difference_type;
```

[↑ Back to docs](memutil_h_docs.md)

### `storage`

```

  // destroy elements of initialized storage p
  void destroy(pointer p) { p->~T(); }
```

[↑ Back to docs](memutil_h_docs.md)

### `struct`

```
  // rebind allocator to type U
  template <class U> struct rebind {
    typedef AlignedSTLAllocator<U, alignment> other;
```

[↑ Back to docs](memutil_h_docs.md)

### `structure`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)


## T

### `T`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `T1`

```
// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
bool operator==(const AlignedSTLAllocato...
```

[↑ Back to docs](memutil_h_docs.md)

### `T2`

```
// for our purposes, we don't want to distinguish between allocators.
template <class T1, size_t t, class T2>
bool operator==(const AlignedSTLAllocato...
```

[↑ Back to docs](memutil_h_docs.md)

### `The`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `table`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `template`

```

template <class T, size_t alignment> T *moveToBoundary(T *inbyte) {
  return reinterpret_cast<T *>(
```

[↑ Back to docs](memutil_h_docs.md)

### `that`

```

  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
```

[↑ Back to docs](memutil_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `their`

```
// use this when calling STL object if you want
// their memory to be aligned on cache lines
template <class T, size_t alignment> class AlignedSTLAllo...
```

[↑ Back to docs](memutil_h_docs.md)

### `this`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `throw`

```
  // return maximum number of elements that can be allocated
  size_type max_size() const throw() {
    return (std::numeric_limits<std::size_t>::max)...
```

[↑ Back to docs](memutil_h_docs.md)

### `trick`

```
    /**
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
```

[↑ Back to docs](memutil_h_docs.md)

### `true`

```
bool operator==(const AlignedSTLAllocator<T1, t> &, const T2 &) throw() {
  return true;
}
```

[↑ Back to docs](memutil_h_docs.md)

### `type`

```
public:
  // type definitions
  typedef T value_type;
```

[↑ Back to docs](memutil_h_docs.md)

### `typedef`

```
  // type definitions
  typedef T value_type;
  typedef T *pointer;
```

[↑ Back to docs](memutil_h_docs.md)

### `typename`

```
  AlignedSTLAllocator(const AlignedSTLAllocator &) {}
  template <typename U>
  AlignedSTLAllocator(const AlignedSTLAllocator<U, alignment> &) {}
```

[↑ Back to docs](memutil_h_docs.md)

### `typical`

```
}
// typical cache line
typedef AlignedSTLAllocator<uint32_t, 64> cacheallocator;
```

[↑ Back to docs](memutil_h_docs.md)


## U

### `U`

```

#ifndef MEMUTIL_H_
#define MEMUTIL_H_
```

[↑ Back to docs](memutil_h_docs.md)

### `uint32_t`

```
// typical cache line
typedef AlignedSTLAllocator<uint32_t, 64> cacheallocator;

```

[↑ Back to docs](memutil_h_docs.md)

### `uintptr_t`

```
  return reinterpret_cast<T *>(
      (reinterpret_cast<uintptr_t>(inbyte) + (alignment - 1)) &
      ~(alignment - 1));
```

[↑ Back to docs](memutil_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](memutil_h_docs.md)

### `unsafe`

```
   *
   *  This implementation is potentially unsafe on some compilers.
   */
```

[↑ Back to docs](memutil_h_docs.md)

### `use`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)

### `value`

```
  // type definitions
  typedef T value_type;
  typedef T *pointer;
```

[↑ Back to docs](memutil_h_docs.md)

### `value_type`

```
  // type definitions
  typedef T value_type;
  typedef T *pointer;
```

[↑ Back to docs](memutil_h_docs.md)

### `void`

```
   */
  pointer allocate(size_type num, const void * = 0) {
    /**
```

[↑ Back to docs](memutil_h_docs.md)


## W

### `want`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `when`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)

### `which`

```
     * within the newly allocated memory. The alternative is to use
     * some kind of data structure like a hash table, which might be slow.
     */
```

[↑ Back to docs](memutil_h_docs.md)

### `with`

```
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
     * s...
```

[↑ Back to docs](memutil_h_docs.md)

### `within`

```
     * The nasty trick here is to make the position of the actual pointer
     * within the newly allocated memory. The alternative is to use
     * s...
```

[↑ Back to docs](memutil_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](memutil_h_docs.md)


## Y

### `you`

```

// use this when calling STL object if you want
// their memory to be aligned on cache lines
```

[↑ Back to docs](memutil_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
