# Keywords Index: inmem_posting_decoder.cppm

**Source:** `src/storage/invertedindex/format/inmem_posting_decoder.cppm`
**Total Keywords:** 28

---


## C

### `class`

```

export class InMemPostingDecoder {
public:
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `const`

```

    InMemDocListDecoder *GetInMemDocListDecoder() const { return doc_list_decoder_; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## D

### `default`

```
    InMemPostingDecoder() : doc_list_decoder_(nullptr), position_list_decoder_(nullptr) {}
    ~InMemPostingDecoder() = default;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `doc_list_decoder`

```

import :inmem_doc_list_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `doc_list_decoder_`

```
public:
    InMemPostingDecoder() : doc_list_decoder_(nullptr), position_list_decoder_(nullptr) {}
    ~InMemPostingDecoder() = default;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## E

### `export`

```

export module infinity_core:inmem_posting_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## G

### `GetInMemDocListDecoder`

```

    InMemDocListDecoder *GetInMemDocListDecoder() const { return doc_list_decoder_; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `GetInMemPositionListDecoder`

```

    InMemPositionListDecoder *GetInMemPositionListDecoder() const { return position_list_decoder_; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## I

### `InMemDocListDecoder`

```

    void SetDocListDecoder(InMemDocListDecoder *doc_list_decoder) { doc_list_decoder_ = doc_list_decoder; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `InMemPositionListDecoder`

```

    void SetPositionListDecoder(InMemPositionListDecoder *position_list_decoder) { position_list_decoder_ = position_list_decoder; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `InMemPostingDecoder`

```

export class InMemPostingDecoder {
public:
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `import`

```

import :inmem_doc_list_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `infinity`

```

export module infinity_core:inmem_posting_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:inmem_posting_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `inmem_doc_list_decoder`

```

import :inmem_doc_list_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_doc_list_decoder;
import :inmem_position_list_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `inmem_posting_decoder`

```

export module infinity_core:inmem_posting_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `nullptr`

```
public:
    InMemPostingDecoder() : doc_list_decoder_(nullptr), position_list_decoder_(nullptr) {}
    ~InMemPostingDecoder() = default;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## P

### `position_list_decoder`

```
import :inmem_doc_list_decoder;
import :inmem_position_list_decoder;

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `position_list_decoder_`

```
public:
    InMemPostingDecoder() : doc_list_decoder_(nullptr), position_list_decoder_(nullptr) {}
    ~InMemPostingDecoder() = default;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `private`

```

private:
    InMemDocListDecoder *doc_list_decoder_;
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `public`

```
export class InMemPostingDecoder {
public:
    InMemPostingDecoder() : doc_list_decoder_(nullptr), position_list_decoder_(nullptr) {}
```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## R

### `return`

```

    InMemDocListDecoder *GetInMemDocListDecoder() const { return doc_list_decoder_; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## S

### `SetDocListDecoder`

```

    void SetDocListDecoder(InMemDocListDecoder *doc_list_decoder) { doc_list_decoder_ = doc_list_decoder; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)

### `SetPositionListDecoder`

```

    void SetPositionListDecoder(InMemPositionListDecoder *position_list_decoder) { position_list_decoder_ = position_list_decoder; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


## V

### `void`

```

    void SetDocListDecoder(InMemDocListDecoder *doc_list_decoder) { doc_list_decoder_ = doc_list_decoder; }

```

[↑ Back to docs](inmem_posting_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
