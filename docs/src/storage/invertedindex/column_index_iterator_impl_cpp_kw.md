# Keywords Index: column_index_iterator_impl.cpp

**Source:** `src/storage/invertedindex/column_index_iterator_impl.cpp`
**Total Keywords:** 108

---


## A

### `append`

```
    std::string dict_file = path.string();
    dict_file.append(DICT_SUFFIX);
    std::string posting_file = path.string();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## B

### `ByteSlice`

```

    doc_list_reader_ = std::make_shared<ByteSliceReader>();
    if (format_option.HasPositionList()) {
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `ByteSliceReader`

```

    doc_list_reader_ = std::make_shared<ByteSliceReader>();
    if (format_option.HasPositionList()) {
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `base_name`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `bool`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `byte_slice`

```
import :column_index_iterator;
import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## C

### `ColumnIndexIterator`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `CreateSlice`

```

    doc_list_slice_ = ByteSlice::CreateSlice(doc_list_len);

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `char`

```
    posting_file_->Seek(cursor);
    posting_file_->Read((char *)doc_list_slice_->data_, doc_list_slice_->size_);
    doc_list_reader_->Open(doc_list_...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `column_index_iterator`

```
module infinity_core:column_index_iterator.impl;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `config`

```

    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string dict...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `const`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `cursor`

```

    i64 cursor = posting_file_->GetFilePointer() + doc_skiplist_len;
    posting_file_->Seek(cursor);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## D

### `DICT_SUFFIX`

```
    std::string dict_file = path.string();
    dict_file.append(DICT_SUFFIX);
    std::string posting_file = path.string();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `DataDir`

```

    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string dict...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `DecodeDocList`

```
    u32 total_len = 0;
    DecodeDocList();
    DecodePosList();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `DecodePosList`

```
    DecodeDocList();
    DecodePosList();

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `DestroySlice`

```
    if (doc_list_slice_ != nullptr) {
        ByteSlice::DestroySlice(doc_list_slice_);
    }
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `DictionaryReader`

```

    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
    posting_file_ = std::make_shared<FileReader>(posting...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `data_`

```
    posting_file_->Seek(cursor);
    posting_file_->Read((char *)doc_list_slice_->data_, doc_list_slice_->size_);
    doc_list_reader_->Open(doc_list_...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `decoder`

```
import :file_reader;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `dict_file`

```
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string dict_...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `dict_file_path_`

```
        PersistResultHandler handler(pm);
        dict_file_path_ = dict_file;
        posting_file_path_ = posting_file;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `dict_reader`

```
import :term_meta;
import :dict_reader;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `dict_reader_`

```

    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
    posting_file_ = std::make_shared<FileReader>(posting...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `doc_list_len`

```
    u32 doc_skiplist_len = posting_file_->ReadVInt();
    u32 doc_list_len = posting_file_->ReadVInt();

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `doc_list_reader_`

```

    doc_list_reader_ = std::make_shared<ByteSliceReader>();
    if (format_option.HasPositionList()) {
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `doc_list_slice_`

```
ColumnIndexIterator::~ColumnIndexIterator() {
    if (doc_list_slice_ != nullptr) {
        ByteSlice::DestroySlice(doc_list_slice_);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `doc_skiplist_len`

```
void ColumnIndexIterator::DecodeDocList() {
    u32 doc_skiplist_len = posting_file_->ReadVInt();
    u32 doc_list_len = posting_file_->ReadVInt();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## F

### `FileReader`

```
    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
    posting_file_ = std::make_shared<FileReader>(posting_...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `false`

```
    if (!ret)
        return false;
    u32 total_len = 0;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `file_reader`

```
import :byte_slice_reader;
import :file_reader;
import :posting_decoder;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `filesystem`

```

    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string dict...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `flag`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `format_option`

```
ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption form...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## G

### `GetFilePointer`

```

    i64 cursor = posting_file_->GetFilePointer() + doc_skiplist_len;
    posting_file_->Seek(cursor);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `GetObjCache`

```
        posting_file_path_ = posting_file;
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.Ha...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `GetObjPath`

```
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file = pm->GetObjPath(obj_addr.obj_key_);
        PersistReadResult r...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `get`

```
    posting_decoder_->Init(&term_meta_, doc_list_reader_, pos_list_reader_, total_len);
    decoder = posting_decoder_.get();
    return true;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## H

### `HandleReadResult`

```
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file =...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `HandleWriteResult`

```
        PersistWriteResult res2 = pm->PutObjCache(posting_file_path_);
        handler.HandleWriteResult(res1);
        handler.HandleWriteResult(res2...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `HasPositionList`

```
    doc_list_reader_ = std::make_shared<ByteSliceReader>();
    if (format_option.HasPositionList()) {
        pos_list_reader_ = std::make_shared<Byt...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `handler`

```
import :persistence_manager;
import :persist_result_handler;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## I

### `InfinityContext`

```
    PostingFormatOption format_option(flag);
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `Init`

```

    posting_decoder_->Init(&term_meta_, doc_list_reader_, pos_list_reader_, total_len);
    decoder = posting_decoder_.get();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `i64`

```

    i64 cursor = posting_file_->GetFilePointer() + doc_skiplist_len;
    posting_file_->Seek(cursor);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `impl`

```
module infinity_core:column_index_iterator.impl;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `import`

```

import :column_index_iterator;
import :byte_slice;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `index_dir`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:column_index_iterator.impl;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :persistence_manager;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:column_index_iterator.impl;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `instance`

```
    PostingFormatOption format_option(flag);
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## K

### `key`

```
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file = pm->GetObjPath(obj_addr.obj_key_);
        PersistReadResult r...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## M

### `make_shared`

```

    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
    posting_file_ = std::make_shared<FileReader>(posting...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `module`

```
module infinity_core:column_index_iterator.impl;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool ColumnIndexIterator::Next(std::string &key, PostingDecoder *&decoder) {
    bool ret = dict_reader_->Next(key, term_meta_);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `nullptr`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## O

### `ObjAddr`

```
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file =...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `Open`

```
    posting_file_->Read((char *)doc_list_slice_->data_, doc_list_slice_->size_);
    doc_list_reader_->Open(doc_list_slice_);
}
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `obj_addr`

```
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file =...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `obj_addr2`

```
        PersistReadResult result2 = pm->GetObjCache(posting_file);
        const ObjAddr &obj_addr2 = handler.HandleReadResult(result2);
        posti...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `obj_key_`

```
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        dict_file = pm->GetObjPath(obj_addr.obj_key_);
        PersistReadResult r...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `optionflag_t`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```
    std::string posting_file = path.string();
    posting_file.append(POSTING_SUFFIX);

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PersistReadResult`

```
        posting_file_path_ = posting_file;
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.Ha...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PersistResultHandler`

```
    if (use_object_cache) {
        PersistResultHandler handler(pm);
        dict_file_path_ = dict_file;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_path_);
        PersistWriteResult res2 = pm->Pu...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PersistenceManager`

```
    PostingFormatOption format_option(flag);
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PostingDecoder`

```
    }
    posting_decoder_ = std::make_shared<PostingDecoder>(format_option);
}
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PostingFormatOption`

```
ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption form...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `PutObjCache`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_path_);
        PersistWriteResult res2 = pm->Pu...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `path`

```

    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string dict...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `persist_result_handler`

```
import :persistence_manager;
import :persist_result_handler;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `persistence_manager`

```
import :infinity_context;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `pos_list_len`

```
    u32 pos_skiplist_len = posting_file_->ReadVInt();
    u32 pos_list_len = posting_file_->ReadVInt();

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `pos_list_reader_`

```
    if (format_option.HasPositionList()) {
        pos_list_reader_ = std::make_shared<ByteSliceReader>();
    }
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `pos_list_slice_`

```
    }
    if (pos_list_slice_ != nullptr) {
        ByteSlice::DestroySlice(pos_list_slice_);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `pos_skiplist_len`

```
void ColumnIndexIterator::DecodePosList() {
    u32 pos_skiplist_len = posting_file_->ReadVInt();
    u32 pos_list_len = posting_file_->ReadVInt();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_decoder`

```
import :file_reader;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_decoder_`

```
    }
    posting_decoder_ = std::make_shared<PostingDecoder>(format_option);
}
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_file`

```
    dict_file.append(DICT_SUFFIX);
    std::string posting_file = path.string();
    posting_file.append(POSTING_SUFFIX);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_file_`

```
        dict_file_path_ = dict_file;
        posting_file_path_ = posting_file;
        PersistReadResult result = pm->GetObjCache(dict_file);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_file_path_`

```
        dict_file_path_ = dict_file;
        posting_file_path_ = posting_file;
        PersistReadResult result = pm->GetObjCache(dict_file);
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `posting_list_format`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## R

### `Read`

```
        posting_file_path_ = posting_file;
        PersistReadResult result = pm->GetObjCache(dict_file);
        const ObjAddr &obj_addr = handler.Ha...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `ReadVInt`

```
void ColumnIndexIterator::DecodeDocList() {
    u32 doc_skiplist_len = posting_file_->ReadVInt();
    u32 doc_list_len = posting_file_->ReadVInt();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `res1`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_path_);
        PersistWriteResult res2 = pm->Pu...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `res2`

```
        PersistWriteResult res1 = pm->PutObjCache(dict_file_path_);
        PersistWriteResult res2 = pm->PutObjCache(posting_file_path_);
        han...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `result`

```
import :persistence_manager;
import :persist_result_handler;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `result2`

```
        dict_file = pm->GetObjPath(obj_addr.obj_key_);
        PersistReadResult result2 = pm->GetObjCache(posting_file);
        const ObjAddr &obj_a...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `ret`

```
bool ColumnIndexIterator::Next(std::string &key, PostingDecoder *&decoder) {
    bool ret = dict_reader_->Next(key, term_meta_);
    if (!ret)
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `return`

```
    if (!ret)
        return false;
    u32 total_len = 0;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## S

### `Seek`

```
    i64 cursor = posting_file_->GetFilePointer() + doc_skiplist_len;
    posting_file_->Seek(cursor);
    posting_file_->Read((char *)doc_list_slice_-...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `size_`

```
    posting_file_->Seek(cursor);
    posting_file_->Read((char *)doc_list_slice_->data_, doc_list_slice_->size_);
    doc_list_reader_->Open(doc_list_...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `std`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `string`

```

ColumnIndexIterator::ColumnIndexIterator(const std::string &index_dir, const std::string &base_name, optionflag_t flag) {
    PostingFormatOption for...
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## T

### `term_meta`

```
import :index_defines;
import :term_meta;
import :dict_reader;
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `term_meta_`

```
bool ColumnIndexIterator::Next(std::string &key, PostingDecoder *&decoder) {
    bool ret = dict_reader_->Next(key, term_meta_);
    if (!ret)
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `total_len`

```
        return false;
    u32 total_len = 0;
    DecodeDocList();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `true`

```
    decoder = posting_decoder_.get();
    return true;
}
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## U

### `u32`

```
        return false;
    u32 total_len = 0;
    DecodeDocList();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)

### `use_object_cache`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;

```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


## V

### `void`

```

void ColumnIndexIterator::DecodeDocList() {
    u32 doc_skiplist_len = posting_file_->ReadVInt();
```

[↑ Back to docs](column_index_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
