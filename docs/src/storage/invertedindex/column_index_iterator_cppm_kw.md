# Keywords Index: column_index_iterator.cppm

**Source:** `src/storage/invertedindex/column_index_iterator.cppm`
**Total Keywords:** 51

---


## B

### `ByteSlice`

```
    std::shared_ptr<FileReader> posting_file_;
    ByteSlice *doc_list_slice_{nullptr};
    ByteSlice *pos_list_slice_{nullptr};
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `ByteSliceReader`

```

    std::shared_ptr<ByteSliceReader> doc_list_reader_;
    std::shared_ptr<ByteSliceReader> pos_list_reader_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `base_name`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `bool`

```

    bool Next(std::string &term, PostingDecoder *&decoder);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## C

### `ColumnIndexIterator`

```

export class ColumnIndexIterator {
public:
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `class`

```

export class ColumnIndexIterator {
public:
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `column_index_iterator`

```
export module infinity_core:column_index_iterator;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `const`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## D

### `DecodeDocList`

```
private:
    void DecodeDocList();

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `DecodePosList`

```

    void DecodePosList();

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `DictionaryReader`

```
    std::string posting_file_path_;
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::shared_ptr<FileReader> posting_file_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `decoder`

```
import :file_reader;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `dict_file_path_`

```

    std::string dict_file_path_;
    std::string posting_file_path_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `dict_reader`

```
import :term_meta;
import :dict_reader;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `dict_reader_`

```
    std::string posting_file_path_;
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::shared_ptr<FileReader> posting_file_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `doc_list_reader_`

```

    std::shared_ptr<ByteSliceReader> doc_list_reader_;
    std::shared_ptr<ByteSliceReader> pos_list_reader_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `doc_list_slice_`

```
    std::shared_ptr<FileReader> posting_file_;
    ByteSlice *doc_list_slice_{nullptr};
    ByteSlice *pos_list_slice_{nullptr};
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## E

### `export`

```
export module infinity_core:column_index_iterator;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## F

### `FileReader`

```
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::shared_ptr<FileReader> posting_file_;
    ByteSlice *doc_list_slice_{nullptr};
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `file_reader`

```
import :byte_slice_reader;
import :file_reader;
import :posting_decoder;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `flag`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## I

### `import`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `index_dir`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `infinity`

```
export module infinity_core:column_index_iterator;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:column_index_iterator;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## M

### `module`

```
export module infinity_core:column_index_iterator;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## N

### `Next`

```

    bool Next(std::string &term, PostingDecoder *&decoder);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `nullptr`

```
    std::shared_ptr<FileReader> posting_file_;
    ByteSlice *doc_list_slice_{nullptr};
    ByteSlice *pos_list_slice_{nullptr};
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## O

### `optionflag_t`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## P

### `PostingDecoder`

```

    bool Next(std::string &term, PostingDecoder *&decoder);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `pos_list_reader_`

```
    std::shared_ptr<ByteSliceReader> doc_list_reader_;
    std::shared_ptr<ByteSliceReader> pos_list_reader_;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `pos_list_slice_`

```
    ByteSlice *doc_list_slice_{nullptr};
    ByteSlice *pos_list_slice_{nullptr};

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `posting_decoder`

```
import :file_reader;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `posting_decoder_`

```

    std::shared_ptr<PostingDecoder> posting_decoder_;
};
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `posting_file_`

```
    std::string dict_file_path_;
    std::string posting_file_path_;
    std::shared_ptr<DictionaryReader> dict_reader_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `posting_file_path_`

```
    std::string dict_file_path_;
    std::string posting_file_path_;
    std::shared_ptr<DictionaryReader> dict_reader_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `posting_list_format`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `private`

```

private:
    void DecodeDocList();
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `public`

```
export class ColumnIndexIterator {
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## S

### `shared_ptr`

```
    std::string posting_file_path_;
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::shared_ptr<FileReader> posting_file_;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `std`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `string`

```
public:
    ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag);

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## T

### `TermMeta`

```

    TermMeta term_meta_;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `term`

```
import :index_defines;
import :term_meta;
import :dict_reader;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :dict_reader;
```

[↑ Back to docs](column_index_iterator_cppm_docs.md)

### `term_meta_`

```

    TermMeta term_meta_;

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


## V

### `void`

```
private:
    void DecodeDocList();

```

[↑ Back to docs](column_index_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
