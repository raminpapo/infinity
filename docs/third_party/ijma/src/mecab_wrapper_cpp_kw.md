# Keywords Index: mecab_wrapper.cpp

**Source:** `third_party/ijma/src/mecab_wrapper.cpp`
**Total Keywords:** 53

---


## A

### `assert`

```
void MeCab::Next() {
    // assert(node_);
    node_ = node_->next;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `assign`

```
    buf_[node_->length] = '\0';
    out.assign(buf_);
}
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## B

### `bool`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `break`

```
            out.push_back(p);
            break;
        }
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `buf_`

```
    out = node_->surface;
    strcpy(buf_, node_->surface);
    buf_[node_->length] = '\0';
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## C

### `c_str`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `char`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `const`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `continue`

```
            p++;
            continue;
        }
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `cstring`

```
#include "mecab.h"
#include <cstring>

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## D

### `delete`

```

MeCab::~MeCab() { delete tagger_; }

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## F

### `false`

```
    if (p == 0)
        return false;
    while (*p) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `feature`

```
bool MeCab::IsAlpha() const {
    const char *p = node_->feature;
    if (node_->length < 2)
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## G

### `GetFeature`

```

std::string MeCab::GetFeature() { return node_->feature; }

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `GetToken`

```

void MeCab::GetToken(std::string &out) {
    out = node_->surface;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## I

### `IsAlpha`

```

bool MeCab::IsAlpha() const {
    const char *p = node_->feature;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `IsEnd`

```

bool MeCab::IsEnd() const {
    if (node_ == nullptr)
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `IsSpecial`

```

bool MeCab::IsSpecial() const {
    const char *p = node_->feature;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `include`

```
#include "mecab_wrapper.h"
#include "mecab.h"
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## J

### `jma`

```

namespace jma {

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## L

### `length`

```
    const char *p = node_->feature;
    if (node_->length < 2)
        return false;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## M

### `MECAB_EOS_NODE`

```
        return true;
    return node_->stat == MECAB_EOS_NODE;
}
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `MeCab`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `mecab`

```
#include "mecab_wrapper.h"
#include "mecab.h"
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `mecab_wrapper`

```
#include "mecab_wrapper.h"
#include "mecab.h"
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## N

### `Next`

```

void MeCab::Next() {
    // assert(node_);
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `namespace`

```

namespace jma {

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `next`

```
    // assert(node_);
    node_ = node_->next;
}
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `node_`

```

void MeCab::SetSentence(const std::string &str) { node_ = tagger_->parseToNode(str.c_str(), str.size()); }

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `nullptr`

```
bool MeCab::IsEnd() const {
    if (node_ == nullptr)
        return true;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## O

### `option`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `out`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## P

### `Parse`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `parse`

```
    }
    const char *p = tagger_->parse(str, str_len);
    if (p == 0)
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `push_back`

```
        if (q == 0) {
            out.push_back(p);
            break;
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## R

### `return`

```
    if (p == 0)
        return false;
    while (*p) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## S

### `SetSentence`

```

void MeCab::SetSentence(const std::string &str) { node_ = tagger_->parseToNode(str.c_str(), str.size()); }

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `size`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `size_t`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `stat`

```
        return true;
    return node_->stat == MECAB_EOS_NODE;
}
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `std`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `str`

```
#include "mecab.h"
#include <cstring>

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `str_len`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `strchr`

```
        }
        const char *q = strchr(p, ' ');
        if (q == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `strcpy`

```
    out = node_->surface;
    strcpy(buf_, node_->surface);
    buf_[node_->length] = '\0';
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `string`

```
#include "mecab.h"
#include <cstring>

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `strlen`

```
    if (str_len == 0) {
        str_len = strlen(str);
    }
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `surface`

```
void MeCab::GetToken(std::string &out) {
    out = node_->surface;
    strcpy(buf_, node_->surface);
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## T

### `tagger_`

```

MeCab::MeCab(const std::string &option) : tagger_(::MeCab::createTagger(option.c_str())) {}

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## V

### `vector`

```

bool MeCab::Parse(std::vector<std::string> &out, const char *str, size_t str_len) {
    if (str_len == 0) {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)

### `void`

```

void MeCab::SetSentence(const std::string &str) { node_ = tagger_->parseToNode(str.c_str(), str.size()); }

```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


## W

### `while`

```
        return false;
    while (*p) {
        if (*p == ' ' || *p == '\n' || *p == '\r' || *p == '\t') {
```

[↑ Back to docs](mecab_wrapper_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
