# Keywords Index: posting_list_format.cppm

**Source:** `src/storage/invertedindex/format/posting_list_format.cppm`
**Total Keywords:** 56

---


## B

### `bool`

```

    bool HasTfList() const { return doc_list_format_option_.HasTfList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## C

### `class`

```

export class PostingFormatOption {
public:
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `const`

```

    bool HasTfList() const { return doc_list_format_option_.HasTfList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## D

### `DocListFormat`

```

    const DocListFormatOption &GetDocListFormatOption() const { return doc_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `DocListFormatOption`

```

    const DocListFormatOption &GetDocListFormatOption() const { return doc_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `delete`

```
        if (doc_list_format_) {
            delete doc_list_format_;
            doc_list_format_ = nullptr;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `doc_list_format_`

```

import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `doc_list_format_option`

```

import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `doc_list_format_option_`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## E

### `explicit`

```
public:
    explicit PostingFormat(const PostingFormatOption &option) : option_(option), doc_list_format_(nullptr), pos_list_format_(nullptr) {
      ...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `export`

```
export module infinity_core:posting_list_format;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## F

### `flag`

```
public:
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_optio...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## G

### `GetDocListFormat`

```

    const DocListFormatOption &GetDocListFormatOption() const { return doc_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `GetDocListFormatOption`

```

    const DocListFormatOption &GetDocListFormatOption() const { return doc_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `GetOption`

```
    PositionListFormat *GetPositionListFormat() const { return pos_list_format_; }
    const PostingFormatOption GetOption() const { return option_; }...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `GetPosListFormatOption`

```

    const PositionListFormatOption &GetPosListFormatOption() const { return pos_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `GetPositionListFormat`

```
    DocListFormat *GetDocListFormat() const { return doc_list_format_; }
    PositionListFormat *GetPositionListFormat() const { return pos_list_forma...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## H

### `HasDocPayload`

```

    bool HasDocPayload() const { return doc_list_format_option_.HasDocPayload(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `HasPositionList`

```

    bool HasPositionList() const { return pos_list_format_option_.HasPositionList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `HasTF`

```

    bool HasTermFrequency() const { return doc_list_format_option_.HasTF(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `HasTermFrequency`

```

    bool HasTermFrequency() const { return doc_list_format_option_.HasTF(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `HasTermPayload`

```

    bool HasTermPayload() const { return has_term_payload_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `HasTfList`

```

    bool HasTfList() const { return doc_list_format_option_.HasTfList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `has_term_payload_`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## I

### `IsOnlyTermPayLoad`

```

    bool IsOnlyTermPayLoad() const { return HasTermPayload() && !HasPositionList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `IsShortListVbyteCompress`

```

    bool IsShortListVbyteCompress() const { return doc_list_format_option_.IsShortListVbyteCompress(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `import`

```

import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `index_defines`

```
import :posting_field;
import :index_defines;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_list_format;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_list_format;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `inline`

```
public:
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_optio...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## M

### `module`

```
export module infinity_core:posting_list_format;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `new`

```
    explicit PostingFormat(const PostingFormatOption &option) : option_(option), doc_list_format_(nullptr), pos_list_format_(nullptr) {
        doc_li...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `nullptr`

```
public:
    explicit PostingFormat(const PostingFormatOption &option) : option_(option), doc_list_format_(nullptr), pos_list_format_(nullptr) {
      ...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## O

### `OPTION_FLAG_ALL`

```
public:
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_optio...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `of_term_payload`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `operator`

```

    bool operator==(const PostingFormatOption &right) const;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `option`

```

import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `option_`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `optionflag_t`

```
public:
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_optio...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## P

### `PositionListFormat`

```

    const PositionListFormatOption &GetPosListFormatOption() const { return pos_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `PositionListFormatOption`

```

    const PositionListFormatOption &GetPosListFormatOption() const { return pos_list_format_option_; }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `PostingFormat`

```

export class PostingFormatOption {
public:
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `PostingFormatOption`

```

export class PostingFormatOption {
public:
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `pos_list_format_`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `pos_list_format_option_`

```
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
        : has_term_payload_(flag & of_term_payload), doc_list_format_option_(flag)...
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `position_list_format_option`

```
import :doc_list_format_option;
import :position_list_format_option;
import :posting_field;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `posting_field`

```
import :position_list_format_option;
import :posting_field;
import :index_defines;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `posting_list_format`

```
export module infinity_core:posting_list_format;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `private`

```

private:
    bool has_term_payload_;
```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `public`

```
export class PostingFormatOption {
public:
    inline PostingFormatOption(optionflag_t flag = OPTION_FLAG_ALL)
```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## R

### `return`

```

    bool HasTfList() const { return doc_list_format_option_.HasTfList(); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)

### `right`

```

    bool operator==(const PostingFormatOption &right) const;

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## S

### `SetShortListVbyteCompress`

```

    void SetShortListVbyteCompress(bool flag) { doc_list_format_option_.SetShortListVbyteCompress(flag); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


## V

### `void`

```

    void SetShortListVbyteCompress(bool flag) { doc_list_format_option_.SetShortListVbyteCompress(flag); }

```

[↑ Back to docs](posting_list_format_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
