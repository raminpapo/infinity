# Keywords Index: skiplist_writer.cppm

**Source:** `src/storage/invertedindex/format/skiplist_writer.cppm`
**Total Keywords:** 46

---


## A

### `AddItem`

```

    void AddItem(u32 delta_value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## B

### `block_max_percentage`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `block_max_tf`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `bool`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## C

### `class`

```

export class SkipListWriter : public PostingByteSlice {
public:
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `const`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## D

### `Dump`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `default`

```
    SkipListWriter();
    virtual ~SkipListWriter() = default;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `delta_value1`

```

    void AddItem(u32 delta_value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## E

### `export`

```
export module infinity_core:skiplist_writer;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## F

### `FileReader`

```

    void Load(const std::shared_ptr<FileReader> &file);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `FileWriter`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `false`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `file`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `file_writer`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## I

### `INVALID_LAST_KEY`

```
private:
    static const u32 INVALID_LAST_KEY = (u32)-1;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `import`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `infinity`

```
export module infinity_core:skiplist_writer;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:skiplist_writer;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `item_size`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## K

### `key`

```

    void AddItem(u32 key, u32 value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## L

### `Load`

```

    void Load(const std::shared_ptr<FileReader> &file);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `last_doc_id`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `last_key_`

```

    u32 last_key_;
    u32 last_value1_;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `last_value1_`

```
    u32 last_key_;
    u32 last_value1_;
};
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## M

### `module`

```
export module infinity_core:skiplist_writer;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## P

### `PostingByteSlice`

```

export class SkipListWriter : public PostingByteSlice {
public:
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `posting_byte_slice`

```
import :file_reader;
import :posting_byte_slice;
import :short_list_optimize_util;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `private`

```

private:
    static const u32 INVALID_LAST_KEY = (u32)-1;
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `public`

```

export class SkipListWriter : public PostingByteSlice {
public:
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## S

### `SkipListWriter`

```

export class SkipListWriter : public PostingByteSlice {
public:
```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `shared_ptr`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `short_list_optimize_util`

```
import :posting_byte_slice;
import :short_list_optimize_util;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `skiplist_writer`

```
export module infinity_core:skiplist_writer;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `spill`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `static`

```
private:
    static const u32 INVALID_LAST_KEY = (u32)-1;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `std`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## T

### `total_tf`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## U

### `u16`

```

    void AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `u32`

```

    void AddItem(u32 delta_value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


## V

### `value1`

```

    void AddItem(u32 delta_value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `value2`

```

    void AddItem(u32 key, u32 value1, u32 value2);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `virtual`

```
    SkipListWriter();
    virtual ~SkipListWriter() = default;

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)

### `void`

```

    void AddItem(u32 delta_value1);

```

[↑ Back to docs](skiplist_writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
