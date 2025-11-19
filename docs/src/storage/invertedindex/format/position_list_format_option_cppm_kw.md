# Keywords Index: position_list_format_option.cppm

**Source:** `src/storage/invertedindex/format/position_list_format_option.cppm`
**Total Keywords:** 57

---


## B

### `bool`

```

    bool HasPositionList() const { return has_position_list_ == 1; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## C

### `class`

```

export class PositionListFormatOption {
public:
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `const`

```

    bool HasPositionList() const { return has_position_list_ == 1; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## D

### `default`

```
public:
    PositionSkipListFormat() = default;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `delete`

```
        if (skiplist_format_) {
            delete skiplist_format_;
            skiplist_format_ = nullptr;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## E

### `encoder_`

```
            total_pos_field->offset_ = offset;
            total_pos_field->encoder_ = GetPosListEncoder();
            values_.push_back(total_pos_fi...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `explicit`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `export`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## G

### `GetOption`

```
    const PositionSkipListFormat *GetPositionSkipListFormat() const { return skiplist_format_; }
    const PositionListFormatOption GetOption() const ...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `GetPosListEncoder`

```
            total_pos_field->offset_ = offset;
            total_pos_field->encoder_ = GetPosListEncoder();
            values_.push_back(total_pos_fi...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `GetPositionSkipListFormat`

```

    const PositionSkipListFormat *GetPositionSkipListFormat() const { return skiplist_format_; }
    const PositionListFormatOption GetOption() const...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `GetSize`

```

    bool HasTfList() const { return GetSize() > 1; }
};
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## H

### `HasPositionList`

```

    bool HasPositionList() const { return has_position_list_ == 1; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `HasTfList`

```

    bool HasTfList() const { return GetSize() > 1; }
};
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `has_position_list_`

```
    inline void Init(optionflag_t option_flag) {
        has_position_list_ = option_flag & of_position_list ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## I

### `Init`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `import`

```

import :posting_field;
import :index_defines;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `index_defines`

```
import :posting_field;
import :index_defines;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `infinity`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `inline`

```

    inline void Init(optionflag_t option_flag) {
        has_position_list_ = option_flag & of_position_list ? 1 : 0;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## L

### `location_`

```
            TypedPostingField<u32> *total_pos_field = new TypedPostingField<u32>;
            total_pos_field->location_ = row_count++;
            to...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## M

### `module`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `new`

```
        {
            TypedPostingField<u32> *total_pos_field = new TypedPostingField<u32>;
            total_pos_field->location_ = row_count++;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `nullptr`

```
public:
    explicit PositionListFormat(const PositionListFormatOption &option) : option_(option), skiplist_format_(nullptr) { Init(option); }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## O

### `OPTION_FLAG_ALL`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `of_position_list`

```
    inline void Init(optionflag_t option_flag) {
        has_position_list_ = option_flag & of_position_list ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `offset`

```
        u8 row_count = 0;
        u32 offset = 0;
        {
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `offset_`

```
            total_pos_field->location_ = row_count++;
            total_pos_field->offset_ = offset;
            total_pos_field->encoder_ = GetPosLis...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `offset_field`

```
        {
            TypedPostingField<u32> *offset_field = new TypedPostingField<u32>;
            offset_field->location_ = row_count++;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `operator`

```

    bool operator==(const PositionListFormatOption &right) const { return has_position_list_ == right.has_position_list_; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `option`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `option_`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `option_flag`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `optionflag_t`

```
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
    ~PositionListFormatOption() {}
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## P

### `PositionListFormat`

```

export class PositionListFormatOption {
public:
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `PositionListFormatOption`

```

export class PositionListFormatOption {
public:
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `PositionSkipListFormat`

```

export class PositionSkipListFormat : public PostingFields {
public:
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `PostingFields`

```

export class PositionSkipListFormat : public PostingFields {
public:
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `pos_field`

```
        {
            TypedPostingField<u32> *total_pos_field = new TypedPostingField<u32>;
            total_pos_field->location_ = row_count++;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `position_list_format_option`

```
export module infinity_core:position_list_format_option;

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `posting_field`

```

import :posting_field;
import :index_defines;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `private`

```

private:
    u8 has_position_list_ : 1;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `public`

```
export class PositionListFormatOption {
public:
    explicit PositionListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag);...
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `push_back`

```
            total_pos_field->encoder_ = GetPosListEncoder();
            values_.push_back(total_pos_field);
            offset += sizeof(u32);
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## R

### `return`

```

    bool HasPositionList() const { return has_position_list_ == 1; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `right`

```

    bool operator==(const PositionListFormatOption &right) const { return has_position_list_ == right.has_position_list_; }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `row_count`

```
    void Init(const PositionListFormatOption &option) {
        u8 row_count = 0;
        u32 offset = 0;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## S

### `sizeof`

```
            values_.push_back(total_pos_field);
            offset += sizeof(u32);
        }
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `skiplist_format_`

```
public:
    explicit PositionListFormat(const PositionListFormatOption &option) : option_(option), skiplist_format_(nullptr) { Init(option); }

```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## T

### `TypedPostingField`

```
        {
            TypedPostingField<u32> *total_pos_field = new TypedPostingField<u32>;
            total_pos_field->location_ = row_count++;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `total_pos_field`

```
        {
            TypedPostingField<u32> *total_pos_field = new TypedPostingField<u32>;
            total_pos_field->location_ = row_count++;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## U

### `u32`

```
        u8 row_count = 0;
        u32 offset = 0;
        {
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `unused_`

```
        has_position_list_ = option_flag & of_position_list ? 1 : 0;
        unused_ = 0;
    }
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


## V

### `values_`

```
            total_pos_field->encoder_ = GetPosListEncoder();
            values_.push_back(total_pos_field);
            offset += sizeof(u32);
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)

### `void`

```

    inline void Init(optionflag_t option_flag) {
        has_position_list_ = option_flag & of_position_list ? 1 : 0;
```

[↑ Back to docs](position_list_format_option_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
