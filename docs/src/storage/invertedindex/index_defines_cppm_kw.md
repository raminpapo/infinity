# Keywords Index: index_defines.cppm

**Source:** `src/storage/invertedindex/index_defines.cppm`
**Total Keywords:** 96

---


## B

### `begins`

```

// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segme...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `block_id`

```

export u32 RowID2DocID(u32 segment_id, u32 block_id, u32 block_offset) {
    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + block_offset;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `block_offset`

```

export u32 RowID2DocID(u32 segment_id, u32 block_id, u32 block_offset) {
    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + block_offset;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `bm25`

```
    using ScoredIds = std::vector<ScoredId>;
    constexpr std::string_view DEFAULT_SCORER = "bm25";
    constexpr std::string_view DEFAULT_SCORER_ARG...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `bool`

```
    void FlagAddRealtime(optionflag_t &flag) { flag |= of_realtime; }
    bool FlagIsRealtime(const optionflag_t &flag) { return flag & of_realtime; }...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## C

### `char`

```

    constexpr const char *DICT_SUFFIX = ".dic";
    constexpr const char *POSTING_SUFFIX = ".pos";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `const`

```

    constexpr optionflag_t OPTION_FLAG_ALL = of_term_payload | of_doc_payload | of_position_list | of_term_frequency | of_block_max;
    constexpr op...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `constexpr`

```

    constexpr optionflag_t OPTION_FLAG_ALL = of_term_payload | of_doc_payload | of_position_list | of_term_frequency | of_block_max;
    constexpr op...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
export u32 RowID2DocID(u32 segment_id, u32 block_id, u32 block_offset) {
    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + block_offset;
  ...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `DEFAULT_SCORER`

```
    using ScoredIds = std::vector<ScoredId>;
    constexpr std::string_view DEFAULT_SCORER = "bm25";
    constexpr std::string_view DEFAULT_SCORER_ARG...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `DEFAULT_SCORER_ARG`

```
    constexpr std::string_view DEFAULT_SCORER = "bm25";
    constexpr std::string_view DEFAULT_SCORER_ARG = "";
    constexpr size_t DEFAULT_TOPN = 10...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `DEFAULT_TOPN`

```
    constexpr std::string_view DEFAULT_SCORER_ARG = "";
    constexpr size_t DEFAULT_TOPN = 100;
}
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `DICT_SUFFIX`

```

    constexpr const char *DICT_SUFFIX = ".dic";
    constexpr const char *POSTING_SUFFIX = ".pos";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `DocID2RowID`

```

export RowID DocID2RowID(u32 doc_id) { return RowID((doc_id - 1) >> SEGMENT_OFFSET_IN_DOCID, (doc_id - 1) & SEGMENT_MASK_IN_DOCID); }

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `default_values`

```

import :default_values;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `df_t`

```
    typedef u32 pos_t;
    typedef u32 df_t;
    typedef u32 tf_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `dic`

```

    constexpr const char *DICT_SUFFIX = ".dic";
    constexpr const char *POSTING_SUFFIX = ".pos";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `doc_id`

```

// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segme...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `docid_t`

```
    typedef u8 optionflag_t;
    typedef u32 docid_t;
    typedef u32 pos_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `docpayload_t`

```

    typedef u16 docpayload_t;
    typedef u32 termpayload_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)


## E

### `enum`

```

    enum OptionFlag {
        of_none = 0,
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `export`

```
export module infinity_core:index_defines;

```

[↑ Back to docs](index_defines_cppm_docs.md)


## F

### `FlagAddRealtime`

```

    void FlagAddRealtime(optionflag_t &flag) { flag |= of_realtime; }
    bool FlagIsRealtime(const optionflag_t &flag) { return flag & of_realtime; ...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `FlagIsRealtime`

```
    void FlagAddRealtime(optionflag_t &flag) { flag |= of_realtime; }
    bool FlagIsRealtime(const optionflag_t &flag) { return flag & of_realtime; }...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `flag`

```

    typedef u8 optionflag_t;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `float`

```

    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
```

[↑ Back to docs](index_defines_cppm_docs.md)


## I

### `INVALID_DOCID`

```

    constexpr docid_t INVALID_DOCID = u32(-1);
    constexpr RowID INVALID_ROWID = u64(-1);
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `INVALID_POSITION`

```
    constexpr RowID INVALID_ROWID = u64(-1);
    constexpr pos_t INVALID_POSITION = u32(-1);
    constexpr u32 MAX_DOC_PER_RECORD = 128;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `INVALID_ROWID`

```
    constexpr docid_t INVALID_DOCID = u32(-1);
    constexpr RowID INVALID_ROWID = u64(-1);
    constexpr pos_t INVALID_POSITION = u32(-1);
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `i64`

```
    typedef u32 tf_t;
    typedef i64 ttf_t;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `import`

```

import :default_values;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `index_defines`

```
export module infinity_core:index_defines;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `infinity`

```
export module infinity_core:index_defines;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:index_defines;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `iresearch`

```

// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segme...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## L

### `LENGTH_SUFFIX`

```
    constexpr const char *SPILL_SUFFIX = ".spill";
    constexpr const char *LENGTH_SUFFIX = ".len";

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `len`

```
    constexpr const char *SPILL_SUFFIX = ".spill";
    constexpr const char *LENGTH_SUFFIX = ".len";

```

[↑ Back to docs](index_defines_cppm_docs.md)


## M

### `MAX_DOC_PER_BITMAP_BLOCK`

```
    constexpr u32 MAX_DOC_PER_RECORD_BIT_NUM = 7;
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK = 256;
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK_BIT_NUM...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_DOC_PER_BITMAP_BLOCK_BIT_NUM`

```
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK = 256;
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK_BIT_NUM = 8;
    constexpr u32 MAX_POS_PER_RECORD = 128;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_DOC_PER_RECORD`

```
    constexpr pos_t INVALID_POSITION = u32(-1);
    constexpr u32 MAX_DOC_PER_RECORD = 128;
    constexpr u32 MAX_DOC_PER_RECORD_BIT_NUM = 7;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_DOC_PER_RECORD_BIT_NUM`

```
    constexpr u32 MAX_DOC_PER_RECORD = 128;
    constexpr u32 MAX_DOC_PER_RECORD_BIT_NUM = 7;
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK = 256;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_POS_PER_RECORD`

```
    constexpr u32 MAX_DOC_PER_BITMAP_BLOCK_BIT_NUM = 8;
    constexpr u32 MAX_POS_PER_RECORD = 128;
    constexpr u32 MAX_POS_PER_RECORD_BIT_NUM = 7;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_POS_PER_RECORD_BIT_NUM`

```
    constexpr u32 MAX_POS_PER_RECORD = 128;
    constexpr u32 MAX_POS_PER_RECORD_BIT_NUM = 7;
    constexpr u32 MAX_POS_PER_RECORD_MASK = MAX_POS_PER_...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_POS_PER_RECORD_MASK`

```
    constexpr u32 MAX_POS_PER_RECORD_BIT_NUM = 7;
    constexpr u32 MAX_POS_PER_RECORD_MASK = MAX_POS_PER_RECORD - 1;
    constexpr u32 MAX_UNCOMPRESS...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_UNCOMPRESSED_DOC_LIST_SIZE`

```
    constexpr u32 MAX_POS_PER_RECORD_MASK = MAX_POS_PER_RECORD - 1;
    constexpr u32 MAX_UNCOMPRESSED_DOC_LIST_SIZE = 5;
    constexpr u32 MAX_UNCOMP...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_UNCOMPRESSED_POS_LIST_SIZE`

```
    constexpr u32 MAX_UNCOMPRESSED_DOC_LIST_SIZE = 5;
    constexpr u32 MAX_UNCOMPRESSED_POS_LIST_SIZE = 5;
    constexpr u32 MAX_UNCOMPRESSED_SKIP_LI...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `MAX_UNCOMPRESSED_SKIP_LIST_SIZE`

```
    constexpr u32 MAX_UNCOMPRESSED_POS_LIST_SIZE = 5;
    constexpr u32 MAX_UNCOMPRESSED_SKIP_LIST_SIZE = 10;
    constexpr u8 SKIP_LIST_BUFFER_SIZE =...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `module`

```
export module infinity_core:index_defines;

```

[↑ Back to docs](index_defines_cppm_docs.md)


## N

### `NO_BLOCK_MAX`

```
    constexpr optionflag_t OPTION_FLAG_ALL = of_term_payload | of_doc_payload | of_position_list | of_term_frequency | of_block_max;
    constexpr opt...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `NO_TERM_FREQUENCY`

```
    constexpr optionflag_t NO_BLOCK_MAX = of_term_payload | of_doc_payload | of_position_list | of_term_frequency;
    constexpr optionflag_t NO_TERM_...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_defines_cppm_docs.md)


## O

### `OPTION_FLAG_ALL`

```

    constexpr optionflag_t OPTION_FLAG_ALL = of_term_payload | of_doc_payload | of_position_list | of_term_frequency | of_block_max;
    constexpr op...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `OPTION_FLAG_NONE`

```
    constexpr optionflag_t NO_TERM_FREQUENCY = of_term_payload | of_doc_payload;
    constexpr optionflag_t OPTION_FLAG_NONE = of_none;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `OptionFlag`

```

    enum OptionFlag {
        of_none = 0,
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_block_max`

```
        of_term_frequency = 8, // 1 << 3
        of_block_max = 16,     // 1 << 4
        of_realtime = 32,      // 1 << 5
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_doc_payload`

```
        of_term_payload = 1,   // 1 << 0
        of_doc_payload = 2,    // 1 << 1
        of_position_list = 4,  // 1 << 2
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_none`

```
    enum OptionFlag {
        of_none = 0,
        of_term_payload = 1,   // 1 << 0
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_position_list`

```
        of_doc_payload = 2,    // 1 << 1
        of_position_list = 4,  // 1 << 2
        of_term_frequency = 8, // 1 << 3
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_realtime`

```
        of_block_max = 16,     // 1 << 4
        of_realtime = 32,      // 1 << 5
    };
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_term_frequency`

```
        of_position_list = 4,  // 1 << 2
        of_term_frequency = 8, // 1 << 3
        of_block_max = 16,     // 1 << 4
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `of_term_payload`

```
        of_none = 0,
        of_term_payload = 1,   // 1 << 0
        of_doc_payload = 2,    // 1 << 1
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `optionflag_t`

```

    typedef u8 optionflag_t;

```

[↑ Back to docs](index_defines_cppm_docs.md)


## P

### `POSTING_SUFFIX`

```
    constexpr const char *DICT_SUFFIX = ".dic";
    constexpr const char *POSTING_SUFFIX = ".pos";
    constexpr const char *SPILL_SUFFIX = ".spill";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `pair`

```

    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `pos`

```
        of_doc_payload = 2,    // 1 << 1
        of_position_list = 4,  // 1 << 2
        of_term_frequency = 8, // 1 << 3
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `pos_t`

```
    typedef u32 docid_t;
    typedef u32 pos_t;
    typedef u32 df_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)


## R

### `RowID`

```
    constexpr docid_t INVALID_DOCID = u32(-1);
    constexpr RowID INVALID_ROWID = u64(-1);
    constexpr pos_t INVALID_POSITION = u32(-1);
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `RowID2DocID`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `return`

```
    void FlagAddRealtime(optionflag_t &flag) { flag |= of_realtime; }
    bool FlagIsRealtime(const optionflag_t &flag) { return flag & of_realtime; }...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `row_id`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## S

### `SEGMENT_MASK_IN_DOCID`

```

export RowID DocID2RowID(u32 doc_id) { return RowID((doc_id - 1) >> SEGMENT_OFFSET_IN_DOCID, (doc_id - 1) & SEGMENT_MASK_IN_DOCID); }

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `SEGMENT_OFFSET_IN_DOCID`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `SKIP_LIST_BUFFER_SIZE`

```
    constexpr u32 MAX_UNCOMPRESSED_SKIP_LIST_SIZE = 10;
    constexpr u8 SKIP_LIST_BUFFER_SIZE = 32;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `SPILL_SUFFIX`

```
    constexpr const char *POSTING_SUFFIX = ".pos";
    constexpr const char *SPILL_SUFFIX = ".spill";
    constexpr const char *LENGTH_SUFFIX = ".len"...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `ScoredId`

```

    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `ScoredIds`

```
    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
    constexpr std::string_view DEFAULT_SCORER = "bm25";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `segment_id`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `segment_id_`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `segment_offset`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `segment_offset_`

```
// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segmen...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `size_t`

```
    constexpr std::string_view DEFAULT_SCORER_ARG = "";
    constexpr size_t DEFAULT_TOPN = 100;
}
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `spill`

```
    constexpr const char *POSTING_SUFFIX = ".pos";
    constexpr const char *SPILL_SUFFIX = ".spill";
    constexpr const char *LENGTH_SUFFIX = ".len"...
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `std`

```

    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `string_view`

```
    using ScoredIds = std::vector<ScoredId>;
    constexpr std::string_view DEFAULT_SCORER = "bm25";
    constexpr std::string_view DEFAULT_SCORER_ARG...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## T

### `termpayload_t`

```
    typedef u16 docpayload_t;
    typedef u32 termpayload_t;
    typedef u8 optionflag_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `tf_t`

```
    typedef u32 df_t;
    typedef u32 tf_t;
    typedef i64 ttf_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `ttf_t`

```
    typedef u32 tf_t;
    typedef i64 ttf_t;

```

[↑ Back to docs](index_defines_cppm_docs.md)

### `typedef`

```

    typedef u8 optionflag_t;

```

[↑ Back to docs](index_defines_cppm_docs.md)


## U

### `u16`

```

    typedef u16 docpayload_t;
    typedef u32 termpayload_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `u32`

```
    typedef u16 docpayload_t;
    typedef u32 termpayload_t;
    typedef u8 optionflag_t;
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `u64`

```
    constexpr docid_t INVALID_DOCID = u32(-1);
    constexpr RowID INVALID_ROWID = u64(-1);
    constexpr pos_t INVALID_POSITION = u32(-1);
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `using`

```

    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
```

[↑ Back to docs](index_defines_cppm_docs.md)


## V

### `vector`

```
    using ScoredId = std::pair<float, u32>;
    using ScoredIds = std::vector<ScoredId>;
    constexpr std::string_view DEFAULT_SCORER = "bm25";
```

[↑ Back to docs](index_defines_cppm_docs.md)

### `void`

```

    void FlagAddRealtime(optionflag_t &flag) { flag |= of_realtime; }
    bool FlagIsRealtime(const optionflag_t &flag) { return flag & of_realtime; ...
```

[↑ Back to docs](index_defines_cppm_docs.md)


## W

### `with`

```

// iresearch doc_id begins with 1
export u32 RowID2DocID(const RowID &row_id) { return (row_id.segment_id_ << SEGMENT_OFFSET_IN_DOCID) + row_id.segme...
```

[↑ Back to docs](index_defines_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
