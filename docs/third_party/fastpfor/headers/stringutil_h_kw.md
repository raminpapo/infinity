# Keywords Index: stringutil.h

**Source:** `third_party/fastpfor/headers/stringutil.h`
**Total Keywords:** 42

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)


## C

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](stringutil_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](stringutil_h_docs.md)

### `const`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](stringutil_h_docs.md)

### `define`

```
#ifndef STRINGUTIL_H_
#define STRINGUTIL_H_

```

[↑ Back to docs](stringutil_h_docs.md)

### `del`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)


## E

### `endif`

```

#endif /* STRINGUTIL_H_ */

```

[↑ Back to docs](stringutil_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](stringutil_h_docs.md)

### `find_first_not_of`

```
  std::vector<std::string> tokens;
  size_t lastPos = str.find_first_not_of(del, 0);
  size_t pos = str.find_first_of(del, lastPos);
```

[↑ Back to docs](stringutil_h_docs.md)

### `find_first_of`

```
  size_t lastPos = str.find_first_not_of(del, 0);
  size_t pos = str.find_first_of(del, lastPos);
  while (std::string::npos != pos || std::string::np...
```

[↑ Back to docs](stringutil_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)


## I

### `ifndef`

```

#ifndef STRINGUTIL_H_
#define STRINGUTIL_H_
```

[↑ Back to docs](stringutil_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](stringutil_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](stringutil_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](stringutil_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](stringutil_h_docs.md)

### `npos`

```
  size_t pos = str.find_first_of(del, lastPos);
  while (std::string::npos != pos || std::string::npos != lastPos) {
    tokens.push_back(str.substr(l...
```

[↑ Back to docs](stringutil_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)


## P

### `pos`

```
  size_t lastPos = str.find_first_not_of(del, 0);
  size_t pos = str.find_first_of(del, lastPos);
  while (std::string::npos != pos || std::string::np...
```

[↑ Back to docs](stringutil_h_docs.md)

### `push_back`

```
  while (std::string::npos != pos || std::string::npos != lastPos) {
    tokens.push_back(str.substr(lastPos, pos - lastPos));
    lastPos = str.find_...
```

[↑ Back to docs](stringutil_h_docs.md)


## R

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](stringutil_h_docs.md)

### `return`

```
  }
  return tokens;
}
```

[↑ Back to docs](stringutil_h_docs.md)


## S

### `STRINGUTIL_H_`

```

#ifndef STRINGUTIL_H_
#define STRINGUTIL_H_
```

[↑ Back to docs](stringutil_h_docs.md)

### `size_t`

```
  std::vector<std::string> tokens;
  size_t lastPos = str.find_first_not_of(del, 0);
  size_t pos = str.find_first_of(del, lastPos);
```

[↑ Back to docs](stringutil_h_docs.md)

### `split`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)

### `std`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)

### `str`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)

### `string`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)

### `substr`

```
  while (std::string::npos != pos || std::string::npos != lastPos) {
    tokens.push_back(str.substr(lastPos, pos - lastPos));
    lastPos = str.find_...
```

[↑ Back to docs](stringutil_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](stringutil_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](stringutil_h_docs.md)

### `tokens`

```
std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
  size_t lastPos = str.find_first_...
```

[↑ Back to docs](stringutil_h_docs.md)


## U

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](stringutil_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"

```

[↑ Back to docs](stringutil_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)

### `vector`

```

std::vector<std::string> split(const std::string &str, const std::string &del) {
  std::vector<std::string> tokens;
```

[↑ Back to docs](stringutil_h_docs.md)


## W

### `while`

```
  size_t pos = str.find_first_of(del, lastPos);
  while (std::string::npos != pos || std::string::npos != lastPos) {
    tokens.push_back(str.substr(l...
```

[↑ Back to docs](stringutil_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](stringutil_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
