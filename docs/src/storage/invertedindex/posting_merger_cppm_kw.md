# Keywords Index: posting_merger.cppm

**Source:** `src/storage/invertedindex/posting_merger.cppm`
**Total Keywords:** 53

---


## C

### `class`

```

class PostingDumper;
export class PostingMerger {
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `column`

```
import :term_meta;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `column_index_iterator`

```
import :term_meta;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `column_length_array`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `column_lengths_`

```
    // for column length info
    VectorWithLock<u32> &column_lengths_;
};
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `const`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## D

### `Dump`

```

class PostingDumper;
export class PostingMerger {
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `df_`

```
    std::shared_ptr<PostingDumper> posting_dumper_;
    df_t df_;
    ttf_t ttf_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `df_t`

```
    std::shared_ptr<PostingDumper> posting_dumper_;
    df_t df_;
    ttf_t ttf_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)


## E

### `export`

```
export module infinity_core:posting_merger;

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## F

### `FileWriter`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `file_writer`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `flag`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `for`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_merger_cppm_docs.md)


## G

### `GetDF`

```

    u32 GetDF();

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `GetTotalTF`

```

    u32 GetTotalTF();

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## I

### `import`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_merger;

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_merger;

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `info`

```
    ttf_t ttf_;
    // for column length info
    VectorWithLock<u32> &column_lengths_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## L

### `length`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## M

### `Merge`

```
class PostingDumper;
export class PostingMerger {
public:
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `merge_base_rowid`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `module`

```
export module infinity_core:posting_merger;

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## O

### `optionflag_t`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## P

### `PostingDumper`

```

class PostingDumper;
export class PostingMerger {
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `PostingFormat`

```
private:
    PostingFormat posting_format_;
    std::shared_ptr<PostingDumper> posting_dumper_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `PostingMerger`

```
class PostingDumper;
export class PostingMerger {
public:
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `posting_decoder`

```
import :file_writer;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `posting_dumper_`

```
    PostingFormat posting_format_;
    std::shared_ptr<PostingDumper> posting_dumper_;
    df_t df_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `posting_format_`

```
private:
    PostingFormat posting_format_;
    std::shared_ptr<PostingDumper> posting_dumper_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `posting_list_format`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `posting_merger`

```
export module infinity_core:posting_merger;

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `private`

```

private:
    PostingFormat posting_format_;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `public`

```
export class PostingMerger {
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);
```

[↑ Back to docs](posting_merger_cppm_docs.md)


## R

### `RowID`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## S

### `SegmentTermPosting`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `segment_term_posting`

```
import :column_index_iterator;
import :segment_term_posting;
import :vector_with_lock;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `segment_term_postings`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `shared_ptr`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `std`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## T

### `TermMeta`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :column_index_iterator;
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `ttf_`

```
    df_t df_;
    ttf_t ttf_;
    // for column length info
```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `ttf_t`

```
    df_t df_;
    ttf_t ttf_;
    // for column length info
```

[↑ Back to docs](posting_merger_cppm_docs.md)


## U

### `u32`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


## V

### `VectorWithLock`

```
public:
    PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array);

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `vector`

```
import :segment_term_posting;
import :vector_with_lock;

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `vector_with_lock`

```
import :segment_term_posting;
import :vector_with_lock;

```

[↑ Back to docs](posting_merger_cppm_docs.md)

### `void`

```

    void Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid);

```

[↑ Back to docs](posting_merger_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
