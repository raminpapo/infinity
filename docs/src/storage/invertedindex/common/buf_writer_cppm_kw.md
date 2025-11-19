# Keywords Index: buf_writer.cppm

**Source:** `src/storage/invertedindex/common/buf_writer.cppm`
**Total Keywords:** 53

---


## A

### `and`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## B

### `BufWriter`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `buf_writer`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `buffer`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## C

### `ColumnInverter`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `char`

```
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        spill_buffer_ = std::make_...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `const`

```

    void Write(const char *data, size_t data_size) {
        if (spill_buf_idx_ + data_size > spill_buf_size_) {
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## D

### `data`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `data_size`

```

    void Write(const char *data, size_t data_size) {
        if (spill_buf_idx_ + data_size > spill_buf_size_) {
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## E

### `export`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)


## F

### `FILE`

```
export struct BufWriter {
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        ...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `Flush`

```
        if (spill_buf_idx_ + data_size > spill_buf_size_) {
            Flush();
        }
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `file`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `for`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `ftell`

```

    size_t Tell() { return ftell(spill_file_); }

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `fwrite`

```
        if (spill_buf_idx_) {
            fwrite(spill_buffer_.get(), spill_buf_idx_, 1, spill_file_);
            spill_buf_idx_ = 0;
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## G

### `get`

```
        }
        memcpy(spill_buffer_.get() + spill_buf_idx_, data, data_size);
        spill_buf_idx_ += data_size;
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## I

### `import`

```

import std.compat;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `infinity`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)


## M

### `make_unique`

```
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        spill_buffer_ = std::make_...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `memcpy`

```
        }
        memcpy(spill_buffer_.get() + spill_buf_idx_, data, data_size);
        spill_buf_idx_ += data_size;
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `module`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)


## N

### `Now`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `namespace`

```

namespace infinity {
// A simple buffer writer that writes data to a file.
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `nullptr`

```

    FILE *spill_file_{nullptr};
    size_t spill_buf_idx_{0};
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## O

### `only`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## P

### `pointer`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## R

### `randomly`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `return`

```

    size_t Tell() { return ftell(spill_file_); }

```

[↑ Back to docs](buf_writer_cppm_docs.md)


## S

### `sequentially`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `simple`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `size_t`

```
export struct BufWriter {
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        ...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_buf_idx_`

```
    void Write(const char *data, size_t data_size) {
        if (spill_buf_idx_ + data_size > spill_buf_size_) {
            Flush();
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_buf_size`

```
export struct BufWriter {
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        ...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_buf_size_`

```
export struct BufWriter {
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        ...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_buffer_`

```
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        spill_buffer_ = std::make_...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_file`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `spill_file_`

```
export struct BufWriter {
    BufWriter(FILE *spill_file, size_t spill_buf_size) : spill_file_(spill_file), spill_buf_size_(spill_buf_size) {
        ...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `struct`

```
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export struct BufWriter {
    BufWriter(FI...
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## T

### `Tell`

```

    size_t Tell() { return ftell(spill_file_); }

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `that`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## U

### `unique_ptr`

```
    size_t spill_buf_idx_{0};
    std::unique_ptr<char[]> spill_buffer_{};
    size_t spill_buf_size_{0};
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `use`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `used`

```
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data...
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## V

### `void`

```

    void Write(const char *data, size_t data_size) {
        if (spill_buf_idx_ + data_size > spill_buf_size_) {
```

[↑ Back to docs](buf_writer_cppm_docs.md)


## W

### `Write`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `will`

```
// Now only used for ColumnInverter
// ColumnInverter will use BufWriter sequentially write data and use spill_file pointer randomly write data
export...
```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `write`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `writer`

```
export module infinity_core:buf_writer;

```

[↑ Back to docs](buf_writer_cppm_docs.md)

### `writes`

```
namespace infinity {
// A simple buffer writer that writes data to a file.
// Now only used for ColumnInverter
```

[↑ Back to docs](buf_writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
