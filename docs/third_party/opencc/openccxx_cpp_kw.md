# Keywords Index: openccxx.cpp

**Source:** `third_party/opencc/openccxx.cpp`
**Total Keywords:** 59

---


## A

### `and`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)


## C

### `c_str`

```
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
    open(config_file, home_dir.c_str());
}
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `can`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `char`

```

int OpenCC::open(const char *config_file, const char *home_dir) {
    if (od != (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `config_file`

```
OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
    open(config_file, ...
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `const`

```

OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `convert`

```

long OpenCC::convert(const std::string &in, std::string &out, long length) {
    if (od == (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `count`

```
    const ucs4_t *inbuf = (const ucs4_t *)in.c_str();
    long count = 0;

```

[↑ Back to docs](openccxx_cpp_docs.md)


## E

### `encoded`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)


## F

### `free`

```
        opencc_close(od);
    free(config_file);
}
```

[↑ Back to docs](openccxx_cpp_docs.md)


## H

### `home_dir`

```

OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
```

[↑ Back to docs](openccxx_cpp_docs.md)


## I

### `inbuf`

```

    size_t inbuf_left = in.length();
    if (length >= 0 && length < (long)inbuf_left)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `inbuf_left`

```

    size_t inbuf_left = in.length();
    if (length >= 0 && length < (long)inbuf_left)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `include`

```
#include "openccxx.h"
#include "opencc.h"
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `int`

```

int OpenCC::open(const char *config_file, const char *home_dir) {
    if (od != (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `iostream`

```

#include <iostream>
#include <string>
```

[↑ Back to docs](openccxx_cpp_docs.md)


## L

### `length`

```

long OpenCC::convert(const std::string &in, std::string &out, long length) {
    if (od == (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `long`

```

long OpenCC::convert(const std::string &in, std::string &out, long length) {
    if (od == (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)


## M

### `method`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `mstrcpy`

```
OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
    open(config_file, ...
```

[↑ Back to docs](openccxx_cpp_docs.md)


## O

### `OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP`

```
OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
    open(config_file, ...
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `OpenCC`

```

OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `occupy`

```

        /* occupy space */
        outbuf_left = inbuf_left + 64;
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `only`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `open`

```
#include "openccxx.h"
#include "opencc.h"
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc`

```
#include "openccxx.h"
#include "opencc.h"
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc_close`

```
    if (od != (opencc_t)-1)
        opencc_close(od);
    free(config_file);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc_convert`

```

    char *outbuf = opencc_convert_utf8(od, in.c_str(), length);

```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc_convert_utf8`

```

    char *outbuf = opencc_convert_utf8(od, in.c_str(), length);

```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc_open`

```
        opencc_close(od);
    od = opencc_open(config_file, home_dir);
    return (od == (opencc_t)-1) ? (-1) : (0);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `opencc_t`

```

OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `openccxx`

```
#include "openccxx.h"
#include "opencc.h"
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `out`

```

long OpenCC::convert(const std::string &in, std::string &out, long length) {
    if (od == (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `outbuf`

```

    char *outbuf = opencc_convert_utf8(od, in.c_str(), length);

```

[↑ Back to docs](openccxx_cpp_docs.md)

### `outbuf_left`

```
        size_t retval;
        size_t outbuf_left;
        ucs4_t *outbuf;
```

[↑ Back to docs](openccxx_cpp_docs.md)


## P

### `platform`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)


## R

### `resize`

```
        outbuf_left = inbuf_left + 64;
        out.resize(count + outbuf_left);
        outbuf = (ucs4_t *)out.c_str() + count;
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `return`

```
    od = opencc_open(config_file, home_dir);
    return (od == (opencc_t)-1) ? (-1) : (0);
}
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `retval`

```
    while (inbuf_left != 0) {
        size_t retval;
        size_t outbuf_left;
```

[↑ Back to docs](openccxx_cpp_docs.md)


## S

### `set`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `shrink`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `size`

```

    size_t inbuf_left = in.length();
    if (length >= 0 && length < (long)inbuf_left)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `size_t`

```

    size_t inbuf_left = in.length();
    if (length >= 0 && length < (long)inbuf_left)
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `space`

```

        /* occupy space */
        outbuf_left = inbuf_left + 64;
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `std`

```

OpenCC::OpenCC(const std::string &home_dir) : od((opencc_t)-1) {
    config_file = mstrcpy(OPENCC_DEFAULT_CONFIG_TRAD_TO_SIMP);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `string`

```
#include <iostream>
#include <string>

```

[↑ Back to docs](openccxx_cpp_docs.md)


## T

### `This`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `termination`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `the`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)


## U

### `UCS4`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `ucs4_t`

```

    const ucs4_t *inbuf = (const ucs4_t *)in.c_str();
    long count = 0;
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `used`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `utils`

```
#include "opencc.h"
#include "utils.h"

```

[↑ Back to docs](openccxx_cpp_docs.md)


## W

### `Warning`

```
/**
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `wchar_t`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `while`

```

    while (inbuf_left != 0) {
        size_t retval;
```

[↑ Back to docs](openccxx_cpp_docs.md)

### `wstring`

```
 */
long OpenCC::convert(const std::wstring &in, std::wstring &out, long length) {
    if (od == (opencc_t)-1)
```

[↑ Back to docs](openccxx_cpp_docs.md)


## Y

### `your`

```
 * Warning:
 * This method can be used only if wchar_t is encoded in UCS4 on your platform.
 */
```

[↑ Back to docs](openccxx_cpp_docs.md)


## Z

### `zero`

```

    /* set the zero termination and shrink the size */
    out.resize(count + 1);
```

[↑ Back to docs](openccxx_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
