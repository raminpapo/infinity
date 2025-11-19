# Keywords Index: in_doc_state_keeper.cppm

**Source:** `src/storage/invertedindex/in_doc_state_keeper.cppm`
**Total Keywords:** 44

---


## B

### `ByteSlice`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `ByteSliceList`

```

    void MoveToSegment(ByteSliceList *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :in_doc_pos_state;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## C

### `class`

```
namespace infinity {
export class InDocStateKeeper {
public:
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `const`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `current_ttf`

```
public:
    void MoveToDoc(ttf_t current_ttf);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## E

### `export`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## I

### `InDocPositionState`

```
public:
    InDocStateKeeper(InDocPositionState *state);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `InDocStateKeeper`

```
namespace infinity {
export class InDocStateKeeper {
public:
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `InMemPositionListDecoder`

```

    void MoveToSegment(InMemPositionListDecoder *pos_decoder);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `import`

```

import :byte_slice;
import :in_doc_pos_state;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `in_doc_pos_state`

```
import :byte_slice;
import :in_doc_pos_state;
import :position_list_decoder;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `in_doc_state_keeper`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `infinity`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :posting_list_format;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `inmem_posting_decoder`

```
import :posting_decoder;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## M

### `MoveToDoc`

```
public:
    void MoveToDoc(ttf_t current_ttf);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `MoveToSegment`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `module`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class InDocStateKeeper {
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `nullptr`

```
private:
    InDocPositionState *state_ = nullptr;
    std::vector<PositionListDecoder *> pos_decoders_;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## O

### `option`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## P

### `PositionListDecoder`

```

    void MoveToSegment(InMemPositionListDecoder *pos_decoder);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `PostingFormatOption`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `pos_decoder`

```

    void MoveToSegment(InMemPositionListDecoder *pos_decoder);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `pos_decoders_`

```
    InDocPositionState *state_ = nullptr;
    std::vector<PositionListDecoder *> pos_decoders_;
};
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `pos_list`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `pos_list_begin`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `position_list_decoder`

```
import :in_doc_pos_state;
import :position_list_decoder;
import :posting_decoder;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `posting_decoder`

```
import :position_list_decoder;
import :posting_decoder;
import :inmem_posting_decoder;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `posting_list_format`

```
import :inmem_position_list_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `private`

```

private:
    InDocPositionState *state_ = nullptr;
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `public`

```
export class InDocStateKeeper {
public:
    InDocStateKeeper(InDocPositionState *state);
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## S

### `state`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `state_`

```
export module infinity_core:in_doc_state_keeper;

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `std`

```
    InDocPositionState *state_ = nullptr;
    std::vector<PositionListDecoder *> pos_decoders_;
};
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## T

### `tf_t`

```
public:
    void MoveToDoc(ttf_t current_ttf);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `total_tf`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `ttf_t`

```
public:
    void MoveToDoc(ttf_t current_ttf);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## U

### `u32`

```

    void MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


## V

### `vector`

```
    InDocPositionState *state_ = nullptr;
    std::vector<PositionListDecoder *> pos_decoders_;
};
```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)

### `void`

```
public:
    void MoveToDoc(ttf_t current_ttf);

```

[↑ Back to docs](in_doc_state_keeper_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
