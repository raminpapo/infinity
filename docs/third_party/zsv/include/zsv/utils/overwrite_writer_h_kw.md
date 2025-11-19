# Keywords Index: overwrite_writer.h

**Source:** `third_party/zsv/include/zsv/utils/overwrite_writer.h`
**Total Keywords:** 49

---


## A

### `all`

```
  unsigned char a1 : 1;
  unsigned char all : 1;
  unsigned char *bulk_file;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `args`

```

struct zsv_overwrite_args {
  char *filepath;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `author_ix`

```
  size_t timestamp_ix;
  size_t author_ix;
};
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## B

### `bulk`

```
  zsvsheet_mode_list,
  zsvsheet_mode_bulk,
};
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `bulk_file`

```
  unsigned char all : 1;
  unsigned char *bulk_file;
  // bulk indexes
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## C

### `char`

```
  enum zsvsheet_mode mode;
  unsigned char force : 1;
  unsigned char a1 : 1;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `col_ix`

```
  size_t row_ix;
  size_t col_ix;
  size_t val_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `commands`

```
  struct zsv_overwrite_data *overwrite;
  // commands
  enum zsvsheet_mode mode;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `ctx`

```
struct zsv_overwrite {
  struct zsv_overwrite_ctx *ctx;
  struct zsv_overwrite_data *overwrite;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `ctx_opts`

```

struct zsv_overwrite *zsv_overwrite_writer_new(struct zsv_overwrite_args *args, struct zsv_overwrite_opts *ctx_opts);

```

[↑ Back to docs](overwrite_writer_h_docs.md)


## D

### `data`

```
  struct zsv_overwrite_ctx *ctx;
  struct zsv_overwrite_data *overwrite;
  zsv_csv_writer writer;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## E

### `enum`

```

enum zsvsheet_mode {
  zsvsheet_mode_add,
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## F

### `filepath`

```
struct zsv_overwrite_args {
  char *filepath;
  enum zsv_status (*next)(struct zsv_overwrite *data);
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `force`

```
  enum zsvsheet_mode mode;
  unsigned char force : 1;
  unsigned char a1 : 1;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## I

### `include`

```
#include <zsv.h>

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `indexes`

```
  unsigned char *bulk_file;
  // bulk indexes
  size_t row_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## M

### `mode`

```

enum zsvsheet_mode {
  zsvsheet_mode_add,
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## N

### `next`

```
  zsv_csv_writer writer;
  enum zsv_status (*next)(struct zsv_overwrite *data);
  enum zsvsheet_mode mode;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## O

### `old_value_ix`

```
  size_t val_ix;
  size_t old_value_ix;
  size_t timestamp_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `options`

```
  enum zsv_status (*next)(struct zsv_overwrite *data);
  // options
  unsigned char force : 1;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `overwrite`

```

struct zsv_overwrite {
  struct zsv_overwrite_ctx *ctx;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## R

### `row_ix`

```
  // bulk indexes
  size_t row_ix;
  size_t col_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## S

### `size_t`

```
  // bulk indexes
  size_t row_ix;
  size_t col_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `struct`

```

struct zsv_overwrite {
  struct zsv_overwrite_ctx *ctx;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## T

### `timestamp_ix`

```
  size_t old_value_ix;
  size_t timestamp_ix;
  size_t author_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## U

### `unsigned`

```
  enum zsvsheet_mode mode;
  unsigned char force : 1;
  unsigned char a1 : 1;
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## V

### `val_ix`

```
  size_t col_ix;
  size_t val_ix;
  size_t old_value_ix;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `void`

```

void zsv_overwrite_writer_delete();

```

[↑ Back to docs](overwrite_writer_h_docs.md)


## W

### `writer`

```
  struct zsv_overwrite_data *overwrite;
  zsv_csv_writer writer;
  enum zsv_status (*next)(struct zsv_overwrite *data);
```

[↑ Back to docs](overwrite_writer_h_docs.md)


## Z

### `zsv`

```
#include <zsv.h>

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_csv_writer`

```
  struct zsv_overwrite_data *overwrite;
  zsv_csv_writer writer;
  enum zsv_status (*next)(struct zsv_overwrite *data);
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite`

```

struct zsv_overwrite {
  struct zsv_overwrite_ctx *ctx;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_args`

```

struct zsv_overwrite_args {
  char *filepath;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_ctx`

```
struct zsv_overwrite {
  struct zsv_overwrite_ctx *ctx;
  struct zsv_overwrite_data *overwrite;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_data`

```
  struct zsv_overwrite_ctx *ctx;
  struct zsv_overwrite_data *overwrite;
  zsv_csv_writer writer;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_opts`

```

struct zsv_overwrite *zsv_overwrite_writer_new(struct zsv_overwrite_args *args, struct zsv_overwrite_opts *ctx_opts);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_add`

```

enum zsv_status zsv_overwrite_writer_add(struct zsv_overwrite *data);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_bulk`

```

enum zsv_status zsv_overwrite_writer_bulk(struct zsv_overwrite *data);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_clear`

```

enum zsv_status zsv_overwrite_writer_clear(struct zsv_overwrite *data);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_delete`

```

void zsv_overwrite_writer_delete();

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_new`

```

struct zsv_overwrite *zsv_overwrite_writer_new(struct zsv_overwrite_args *args, struct zsv_overwrite_opts *ctx_opts);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_overwrite_writer_remove`

```

enum zsv_status zsv_overwrite_writer_remove(struct zsv_overwrite *data);

```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsv_status`

```
  zsv_csv_writer writer;
  enum zsv_status (*next)(struct zsv_overwrite *data);
  enum zsvsheet_mode mode;
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode`

```

enum zsvsheet_mode {
  zsvsheet_mode_add,
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode_add`

```
enum zsvsheet_mode {
  zsvsheet_mode_add,
  zsvsheet_mode_remove,
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode_bulk`

```
  zsvsheet_mode_list,
  zsvsheet_mode_bulk,
};
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode_clear`

```
  zsvsheet_mode_remove,
  zsvsheet_mode_clear,
  zsvsheet_mode_list,
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode_list`

```
  zsvsheet_mode_clear,
  zsvsheet_mode_list,
  zsvsheet_mode_bulk,
```

[↑ Back to docs](overwrite_writer_h_docs.md)

### `zsvsheet_mode_remove`

```
  zsvsheet_mode_add,
  zsvsheet_mode_remove,
  zsvsheet_mode_clear,
```

[↑ Back to docs](overwrite_writer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
