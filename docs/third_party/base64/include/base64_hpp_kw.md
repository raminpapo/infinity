# Keywords Index: base64.hpp

**Source:** `third_party/base64/include/base64.hpp`
**Total Keywords:** 78

---


## A

### `ABCDEFGHIJKLMNOPQRSTUVWXYZ`

```
inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    "abcdefghijklmnopqrstuvwxyz"
```

[↑ Back to docs](base64_hpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    "abcdefghijklmnopqrstuvwxyz"
    "0123456789+/"};
```

[↑ Back to docs](base64_hpp_docs.md)

### `algorithm`

```
#include <cstdint>
#include <algorithm>
#include <stdexcept>
```

[↑ Back to docs](base64_hpp_docs.md)

### `auto`

```
  while (begin != end) {
    auto const num_val = static_cast<unsigned char>(*begin);
    offset = 16 - counter % 3 * 8;
```

[↑ Back to docs](base64_hpp_docs.md)


## B

### `BASE64_HPP_`

```
#ifndef BASE64_HPP_
#define BASE64_HPP_
```

[↑ Back to docs](base64_hpp_docs.md)

### `base64`

```

namespace base64 {

```

[↑ Back to docs](base64_hpp_docs.md)

### `base64_chars`

```

inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

[↑ Back to docs](base64_hpp_docs.md)

### `begin`

```
template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_s...
```

[↑ Back to docs](base64_hpp_docs.md)

### `bit_stream`

```
  size_t counter = 0;
  uint32_t bit_stream = 0;
  size_t offset = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `byte`

```
                std::is_same_v<std::decay_t<decltype(*begin)>, unsigned char> ||
                std::is_same_v<std::decay_t<decltype(*begin)>, std::b...
```

[↑ Back to docs](base64_hpp_docs.md)


## C

### `char`

```

inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

[↑ Back to docs](base64_hpp_docs.md)

### `character`

```
      throw std::runtime_error{
          "Invalid base64 encoded data - Found invalid character"};
    }
```

[↑ Back to docs](base64_hpp_docs.md)

### `class`

```

template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `const`

```

inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

[↑ Back to docs](base64_hpp_docs.md)

### `constexpr`

```

inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

[↑ Back to docs](base64_hpp_docs.md)

### `count`

```

  size_t counter = 0;
  uint32_t bit_stream = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `counter`

```

  size_t counter = 0;
  uint32_t bit_stream = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `cstdint`

```

#include <cstdint>
#include <algorithm>
```

[↑ Back to docs](base64_hpp_docs.md)


## D

### `data`

```

inline std::string to_base64(std::string_view data) {
  return encode_into<std::string>(std::begin(data), std::end(data));
```

[↑ Back to docs](base64_hpp_docs.md)

### `decay_t`

```
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_same_v<std::decay_t<decltype(*begin)>, char> ||
    ...
```

[↑ Back to docs](base64_hpp_docs.md)

### `decltype`

```
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_same_v<std::decay_t<decltype(*begin)>, char> ||
    ...
```

[↑ Back to docs](base64_hpp_docs.md)

### `decode_into`

```
template <class OutputBuffer>
inline OutputBuffer decode_into(std::string_view data) {
  using value_type = typename OutputBuffer::value_type;
```

[↑ Back to docs](base64_hpp_docs.md)

### `decoded`

```
  uint32_t bit_stream = 0;
  OutputBuffer decoded;
  const size_t encoded_size = std::size(data);
```

[↑ Back to docs](base64_hpp_docs.md)

### `define`

```
#ifndef BASE64_HPP_
#define BASE64_HPP_

```

[↑ Back to docs](base64_hpp_docs.md)

### `distance`

```
  encoded.reserve(static_cast<size_t>(
      1.5 * static_cast<double>(std::distance(begin, end))));
  while (begin != end) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `divisible`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `double`

```
  encoded.reserve(static_cast<size_t>(
      1.5 * static_cast<double>(std::distance(begin, end))));
  while (begin != end) {
```

[↑ Back to docs](base64_hpp_docs.md)


## E

### `else`

```
      }
    } else if (c != '=') {
      throw std::runtime_error{
```

[↑ Back to docs](base64_hpp_docs.md)

### `encode_into`

```
template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_s...
```

[↑ Back to docs](base64_hpp_docs.md)

### `encoded`

```
  size_t offset = 0;
  OutputBuffer encoded;
  encoded.reserve(static_cast<size_t>(
```

[↑ Back to docs](base64_hpp_docs.md)

### `encoded_size`

```
  OutputBuffer decoded;
  const size_t encoded_size = std::size(data);
  if ((encoded_size % 4) != 0) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `end`

```
template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_s...
```

[↑ Back to docs](base64_hpp_docs.md)

### `endif`

```

#endif  // BASE64_HPP_

```

[↑ Back to docs](base64_hpp_docs.md)


## F

### `Found`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Found more than 2 padding signs"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `find`

```
  for (std::string_view::value_type c : data) {
    auto const num_val = base64_chars.find(c);
    if (num_val != std::string::npos) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `for`

```
  decoded.reserve(encoded_size);
  for (std::string_view::value_type c : data) {
    auto const num_val = base64_chars.find(c);
```

[↑ Back to docs](base64_hpp_docs.md)

### `from_base64`

```

inline std::string from_base64(std::string_view data) {
  return decode_into<std::string>(data);
```

[↑ Back to docs](base64_hpp_docs.md)


## I

### `InputIterator`

```

template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `Invalid`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `ifndef`

```
#ifndef BASE64_HPP_
#define BASE64_HPP_
```

[↑ Back to docs](base64_hpp_docs.md)

### `include`

```

#include <cstdint>
#include <algorithm>
```

[↑ Back to docs](base64_hpp_docs.md)

### `inline`

```

inline constexpr std::string_view base64_chars{
    "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

[↑ Back to docs](base64_hpp_docs.md)

### `invalid`

```
      throw std::runtime_error{
          "Invalid base64 encoded data - Found invalid character"};
    }
```

[↑ Back to docs](base64_hpp_docs.md)

### `is_same_v`

```
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_same_v<std::decay_t<decltype(*begin)>, char> ||
    ...
```

[↑ Back to docs](base64_hpp_docs.md)


## M

### `more`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Found more than 2 padding signs"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)


## N

### `namespace`

```

namespace base64 {

```

[↑ Back to docs](base64_hpp_docs.md)

### `not`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `npos`

```
    auto const num_val = base64_chars.find(c);
    if (num_val != std::string::npos) {
      auto const offset = 18 - counter % 4 * 6;
```

[↑ Back to docs](base64_hpp_docs.md)

### `num_val`

```
  while (begin != end) {
    auto const num_val = static_cast<unsigned char>(*begin);
    offset = 16 - counter % 3 * 8;
```

[↑ Back to docs](base64_hpp_docs.md)

### `numlasteqs`

```
  }
  const size_t numlasteqs = std::count(data.rbegin(), data.rbegin() + 4, '=');
  if (numlasteqs > 2) {
```

[↑ Back to docs](base64_hpp_docs.md)


## O

### `OutputBuffer`

```

template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `offset`

```
  uint32_t bit_stream = 0;
  size_t offset = 0;
  OutputBuffer encoded;
```

[↑ Back to docs](base64_hpp_docs.md)


## P

### `padding`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Found more than 2 padding signs"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `push_back`

```
    if (offset == 16) {
      encoded.push_back(base64_chars[bit_stream >> 18 & 0x3f]);
    }
```

[↑ Back to docs](base64_hpp_docs.md)


## R

### `rbegin`

```
  }
  const size_t numlasteqs = std::count(data.rbegin(), data.rbegin() + 4, '=');
  if (numlasteqs > 2) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `reserve`

```
  OutputBuffer encoded;
  encoded.reserve(static_cast<size_t>(
      1.5 * static_cast<double>(std::distance(begin, end))));
```

[↑ Back to docs](base64_hpp_docs.md)

### `return`

```
  }
  return encoded;
}
```

[↑ Back to docs](base64_hpp_docs.md)

### `runtime_error`

```
  if ((encoded_size % 4) != 0) {
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
```

[↑ Back to docs](base64_hpp_docs.md)


## S

### `Size`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `signs`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Found more than 2 padding signs"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `size`

```

  size_t counter = 0;
  uint32_t bit_stream = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `size_t`

```

  size_t counter = 0;
  uint32_t bit_stream = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `static_assert`

```
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
  static_assert(std::is_same_v<std::decay_t<decltype(*begin)>, char> ||
    ...
```

[↑ Back to docs](base64_hpp_docs.md)

### `static_cast`

```
  OutputBuffer encoded;
  encoded.reserve(static_cast<size_t>(
      1.5 * static_cast<double>(std::distance(begin, end))));
```

[↑ Back to docs](base64_hpp_docs.md)

### `std`

```

#include <cstdint>
#include <algorithm>
```

[↑ Back to docs](base64_hpp_docs.md)

### `stdexcept`

```
#include <algorithm>
#include <stdexcept>
#include <string>
```

[↑ Back to docs](base64_hpp_docs.md)

### `string`

```
#include <stdexcept>
#include <string>
#include <string_view>
```

[↑ Back to docs](base64_hpp_docs.md)

### `string_view`

```
#include <string>
#include <string_view>

```

[↑ Back to docs](base64_hpp_docs.md)


## T

### `template`

```

template <class OutputBuffer, class InputIterator>
inline OutputBuffer encode_into(InputIterator begin, InputIterator end) {
```

[↑ Back to docs](base64_hpp_docs.md)

### `than`

```
    throw std::runtime_error{
        "Invalid base64 encoded data - Found more than 2 padding signs"};
  }
```

[↑ Back to docs](base64_hpp_docs.md)

### `throw`

```
  if ((encoded_size % 4) != 0) {
    throw std::runtime_error{
        "Invalid base64 encoded data - Size not divisible by 4"};
```

[↑ Back to docs](base64_hpp_docs.md)

### `to_base64`

```

inline std::string to_base64(std::string_view data) {
  return encode_into<std::string>(std::begin(data), std::end(data));
```

[↑ Back to docs](base64_hpp_docs.md)

### `typename`

```
inline OutputBuffer decode_into(std::string_view data) {
  using value_type = typename OutputBuffer::value_type;
  static_assert(std::is_same_v<value_...
```

[↑ Back to docs](base64_hpp_docs.md)


## U

### `uint32_t`

```
  size_t counter = 0;
  uint32_t bit_stream = 0;
  size_t offset = 0;
```

[↑ Back to docs](base64_hpp_docs.md)

### `unsigned`

```
  static_assert(std::is_same_v<std::decay_t<decltype(*begin)>, char> ||
                std::is_same_v<std::decay_t<decltype(*begin)>, unsigned char> ...
```

[↑ Back to docs](base64_hpp_docs.md)

### `using`

```
inline OutputBuffer decode_into(std::string_view data) {
  using value_type = typename OutputBuffer::value_type;
  static_assert(std::is_same_v<value_...
```

[↑ Back to docs](base64_hpp_docs.md)


## V

### `value_type`

```
inline OutputBuffer decode_into(std::string_view data) {
  using value_type = typename OutputBuffer::value_type;
  static_assert(std::is_same_v<value_...
```

[↑ Back to docs](base64_hpp_docs.md)


## W

### `while`

```
      1.5 * static_cast<double>(std::distance(begin, end))));
  while (begin != end) {
    auto const num_val = static_cast<unsigned char>(*begin);
```

[↑ Back to docs](base64_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
