# Keywords Index: column_index_merger.cppm

**Source:** `src/storage/invertedindex/column_index_merger.cppm`
**Total Keywords:** 55

---


## B

### `base_names`

```

    void Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `base_rowids`

```

    void Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## C

### `ColumnIndexMerger`

```
namespace infinity {
export class ColumnIndexMerger {
public:
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `CreatePostingMerger`

```
private:
    std::shared_ptr<PostingMerger> CreatePostingMerger();

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `class`

```
namespace infinity {
export class ColumnIndexMerger {
public:
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `column`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `column_index_iterator`

```
import :index_full_text;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `column_index_merger`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `column_lengths_`

```
    // for column length info
    VectorWithLock<u32> column_lengths_;
};
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `const`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## D

### `dst_base_name`

```

    void Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## E

### `export`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## F

### `FileWriter`

```
    optionflag_t flag_;
    std::shared_ptr<FileWriter> posting_file_writer_;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `file_writer`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `flag`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `flag_`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `for`

```
import :posting_merger;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## I

### `import`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `index_dir`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `index_dir_`

```

    std::string index_dir_;
    optionflag_t flag_;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `index_full_text`

```
import :term_meta;
import :index_full_text;
import :column_index_iterator;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `infinity`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `info`

```

    // for column length info
    VectorWithLock<u32> column_lengths_;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## L

### `length`

```

    // for column length info
    VectorWithLock<u32> column_lengths_;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## M

### `Merge`

```
namespace infinity {
export class ColumnIndexMerger {
public:
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `MergeTerm`

```

    void MergeTerm(const std::string &term,
                   TermMeta &term_meta,
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `merge_base_rowid`

```
                   const std::vector<SegmentTermPosting *> &merging_term_postings,
                   const RowID &merge_base_rowid);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `merging_term_postings`

```
                   TermMeta &term_meta,
                   const std::vector<SegmentTermPosting *> &merging_term_postings,
                   const Ro...
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `module`

```
export module infinity_core:column_index_merger;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class ColumnIndexMerger {
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## O

### `optionflag_t`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## P

### `PostingMerger`

```
private:
    std::shared_ptr<PostingMerger> CreatePostingMerger();

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `posting_decoder`

```
import :file_writer;
import :posting_decoder;
import :posting_merger;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `posting_file_writer_`

```
    optionflag_t flag_;
    std::shared_ptr<FileWriter> posting_file_writer_;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `posting_list_format`

```
import :posting_merger;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `posting_merger`

```
import :posting_decoder;
import :posting_merger;
import :posting_list_format;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<PostingMerger> CreatePostingMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `public`

```
export class ColumnIndexMerger {
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## R

### `RowID`

```

    void Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## S

### `SegmentTermPosting`

```
                   TermMeta &term_meta,
                   const std::vector<SegmentTermPosting *> &merging_term_postings,
                   const Ro...
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `segment_term_posting`

```
import :column_index_iterator;
import :segment_term_posting;
import :vector_with_lock;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `shared_ptr`

```
private:
    std::shared_ptr<PostingMerger> CreatePostingMerger();

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `std`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `string`

```
public:
    ColumnIndexMerger(const std::string &index_dir, optionflag_t flag);
    ~ColumnIndexMerger();
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## T

### `TermMeta`

```
    void MergeTerm(const std::string &term,
                   TermMeta &term_meta,
                   const std::vector<SegmentTermPosting *> &mergin...
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `term`

```
import :index_defines;
import :term_meta;
import :index_full_text;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :index_full_text;
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## U

### `u32`

```
    // for column length info
    VectorWithLock<u32> column_lengths_;
};
```

[↑ Back to docs](column_index_merger_cppm_docs.md)


## V

### `VectorWithLock`

```
    // for column length info
    VectorWithLock<u32> column_lengths_;
};
```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `vector`

```
import :segment_term_posting;
import :vector_with_lock;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `vector_with_lock`

```
import :segment_term_posting;
import :vector_with_lock;

```

[↑ Back to docs](column_index_merger_cppm_docs.md)

### `void`

```

    void Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name);

```

[↑ Back to docs](column_index_merger_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
