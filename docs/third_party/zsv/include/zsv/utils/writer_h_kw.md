# Keywords Index: writer.h

**Source:** `third_party/zsv/include/zsv/utils/writer.h`
**Total Keywords:** 146

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](writer_h_docs.md)

### `allocated`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)


## B

### `been`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `blank`

```

// write a blank cell
enum zsv_writer_status zsv_writer_cell_blank(zsv_csv_writer w, char new_row);
```

[↑ Back to docs](writer_h_docs.md)

### `buff`

```

void zsv_writer_set_temp_buff(zsv_csv_writer w, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)

### `buffer`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `buffsize`

```

void zsv_writer_set_temp_buff(zsv_csv_writer w, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)

### `bytes`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)


## C

### `CSV`

```
/**
 * Get a new CSV writer
 *
```

[↑ Back to docs](writer_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `caller`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `can`

```
 * @param w  handle to the writer
 * @param s  text value to write (can be NULL)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `case`

```
 *
 * @returns handle, or NULL on error, in which case errno will be set
 */
```

[↑ Back to docs](writer_h_docs.md)

### `cell`

```

enum zsv_writer_status zsv_writer_cell(zsv_csv_writer,
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_...
```

[↑ Back to docs](writer_h_docs.md)

### `char`

```
struct zsv_csv_writer_options {
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
```

[↑ Back to docs](writer_h_docs.md)

### `check_if_needs_quoting`

```
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_ROW
                                       const unsigne...
```

[↑ Back to docs](writer_h_docs.md)

### `closed`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `const`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `convenience`

```

// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char...
```

[↑ Back to docs](writer_h_docs.md)

### `created`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `csv`

```
/**
 * csv writer options
 *
```

[↑ Back to docs](writer_h_docs.md)


## D

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `disk`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `double`

```
                                          const char *fmt_spec, // provide X in %XLf e.g. ".2" or ""
                                          long do...
```

[↑ Back to docs](writer_h_docs.md)


## E

### `endif`

```

#endif

```

[↑ Back to docs](writer_h_docs.md)

### `enough`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `enum`

```

enum zsv_writer_status {
  zsv_writer_status_ok = 0,
```

[↑ Back to docs](writer_h_docs.md)

### `errno`

```
 *
 * @returns handle, or NULL on error, in which case errno will be set
 */
```

[↑ Back to docs](writer_h_docs.md)

### `error`

```
  zsv_writer_status_ok = 0,
  zsv_writer_status_error,
  zsv_writer_status_missing_handle,
```

[↑ Back to docs](writer_h_docs.md)


## F

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `fmt_spec`

```
enum zsv_writer_status zsv_writer_cell_Lf(zsv_csv_writer w, char new_row,
                                          const char *fmt_spec, // provide X...
```

[↑ Back to docs](writer_h_docs.md)

### `free`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `funcs`

```

// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char...
```

[↑ Back to docs](writer_h_docs.md)

### `fwrite`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)


## G

### `Get`

```
/**
 * Get a new CSV writer
 *
```

[↑ Back to docs](writer_h_docs.md)


## H

### `handle`

```
  zsv_writer_status_error,
  zsv_writer_status_missing_handle,
  zsv_writer_status_unknown = 999
```

[↑ Back to docs](writer_h_docs.md)

### `have`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](writer_h_docs.md)


## I

### `ifndef`

```

#ifndef ZSV_WRITER_H
#define ZSV_WRITER_H
```

[↑ Back to docs](writer_h_docs.md)

### `include`

```

#include <stdio.h>
#include <stdint.h> // uint64_t
```

[↑ Back to docs](writer_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `large`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `ldbl`

```
                                          const char *fmt_spec, // provide X in %XLf e.g. ".2" or ""
                                          long do...
```

[↑ Back to docs](writer_h_docs.md)

### `len`

```
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_ROW
                                       const unsigne...
```

[↑ Back to docs](writer_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](writer_h_docs.md)

### `long`

```
                                          const char *fmt_spec, // provide X in %XLf e.g. ".2" or ""
                                          long do...
```

[↑ Back to docs](writer_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](writer_h_docs.md)

### `memory`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `must`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)


## N

### `NULL`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)

### `needed`

```
/*
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
```

[↑ Back to docs](writer_h_docs.md)

### `new`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `new_row`

```
enum zsv_writer_status zsv_writer_cell(zsv_csv_writer,
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_R...
```

[↑ Back to docs](writer_h_docs.md)

### `newly`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)

### `next`

```
/**
 * set a value to be prepended to the next cell value that is written
 *
```

[↑ Back to docs](writer_h_docs.md)

### `nitems`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)

### `non`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)

### `not`

```
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff not large enough (caller must fre...
```

[↑ Back to docs](writer_h_docs.md)


## O

### `on_delete`

```

  void (*on_delete)(void *);
  void *on_delete_ctx;
```

[↑ Back to docs](writer_h_docs.md)

### `on_delete_ctx`

```
  void (*on_delete)(void *);
  void *on_delete_ctx;
};
```

[↑ Back to docs](writer_h_docs.md)

### `on_row`

```
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_row)(void *);
  void *on_...
```

[↑ Back to docs](writer_h_docs.md)

### `on_row_ctx`

```
  void (*on_row)(void *);
  void *on_row_ctx;

```

[↑ Back to docs](writer_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](writer_h_docs.md)

### `options`

```
/**
 * csv writer options
 *
```

[↑ Back to docs](writer_h_docs.md)

### `opts`

```

void zsv_writer_set_default_opts(struct zsv_csv_writer_options opts);
struct zsv_csv_writer_options zsv_writer_get_default_opts(void);
```

[↑ Back to docs](writer_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](writer_h_docs.md)

### `output_path`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)


## P

### `param`

```
 *
 * @param w  handle to the writer
 * @param s  text value to write (can be NULL)
```

[↑ Back to docs](writer_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `prepended`

```
/**
 * set a value to be prepended to the next cell value that is written
 *
```

[↑ Back to docs](writer_h_docs.md)

### `printf`

```

// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char...
```

[↑ Back to docs](writer_h_docs.md)

### `provide`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `provided`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)


## Q

### `quote`

```
/*
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
```

[↑ Back to docs](writer_h_docs.md)

### `quoted`

```
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff ...
```

[↑ Back to docs](writer_h_docs.md)

### `quoting`

```
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_ROW
                                       const unsigne...
```

[↑ Back to docs](writer_h_docs.md)


## R

### `required`

```
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff ...
```

[↑ Back to docs](writer_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](writer_h_docs.md)

### `restrict`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)

### `return`

```
 *
 * @returns handle, or NULL on error, in which case errno will be set
 */
```

[↑ Back to docs](writer_h_docs.md)

### `returns`

```
 *
 * @returns handle, or NULL on error, in which case errno will be set
 */
```

[↑ Back to docs](writer_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](writer_h_docs.md)


## S

### `set`

```

void zsv_writer_set_default_opts(struct zsv_csv_writer_options opts);
struct zsv_csv_writer_options zsv_writer_get_default_opts(void);
```

[↑ Back to docs](writer_h_docs.md)

### `size`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)

### `size_t`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)

### `specifier`

```

// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char...
```

[↑ Back to docs](writer_h_docs.md)

### `stdint`

```
#include <stdio.h>
#include <stdint.h> // uint64_t

```

[↑ Back to docs](writer_h_docs.md)

### `stdio`

```

#include <stdio.h>
#include <stdint.h> // uint64_t
```

[↑ Back to docs](writer_h_docs.md)

### `stdout`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)

### `stream`

```
 *
 * If `output_path` is non-NULL, `stream` must be NULL or stdout and `write` must be NULL or fwrite
 ***/
```

[↑ Back to docs](writer_h_docs.md)

### `string`

```
/*
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
```

[↑ Back to docs](writer_h_docs.md)

### `struct`

```
 ***/
struct zsv_csv_writer_options {
  char with_bom;
```

[↑ Back to docs](writer_h_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `table_init`

```
  void *stream;
  void (*table_init)(void *);
  void *table_init_ctx;
```

[↑ Back to docs](writer_h_docs.md)

### `table_init_ctx`

```
  void (*table_init)(void *);
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv...
```

[↑ Back to docs](writer_h_docs.md)

### `text`

```
 * @param w  handle to the writer
 * @param s  text value to write (can be NULL)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `that`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `total`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)

### `typedef`

```
struct zsv_writer_data;
typedef struct zsv_writer_data *zsv_csv_writer;

```

[↑ Back to docs](writer_h_docs.md)


## U

### `uint64_t`

```
#include <stdio.h>
#include <stdint.h> // uint64_t

```

[↑ Back to docs](writer_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](writer_h_docs.md)

### `unsigned`

```

void zsv_writer_set_temp_buff(zsv_csv_writer w, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)

### `utf8_value`

```
 */
unsigned char *zsv_csv_quote(const unsigned char *utf8_value, size_t len, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)


## V

### `value`

```
 * quote a CSV string, if needed
 * @return NULL if no quoting required, `buff` if quoted value written to buff,
 * or newly-allocated memory if buff ...
```

[↑ Back to docs](writer_h_docs.md)

### `void`

```
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
  void *stream;
```

[↑ Back to docs](writer_h_docs.md)


## W

### `where`

```

// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char...
```

[↑ Back to docs](writer_h_docs.md)

### `which`

```
 *
 * @returns handle, or NULL on error, in which case errno will be set
 */
```

[↑ Back to docs](writer_h_docs.md)

### `will`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `with_bom`

```
struct zsv_csv_writer_options {
  char with_bom;
  size_t (*write)(const void *restrict, size_t size, size_t nitems, void *restrict stream);
```

[↑ Back to docs](writer_h_docs.md)

### `write`

```
/**
 * csv writer options
 *
```

[↑ Back to docs](writer_h_docs.md)

### `writer`

```
/**
 * csv writer options
 *
```

[↑ Back to docs](writer_h_docs.md)

### `written`

```
/*
 * Get total bytes that have been written (to disk and buffer)
 */
```

[↑ Back to docs](writer_h_docs.md)


## X

### `XLf`

```
enum zsv_writer_status zsv_writer_cell_Lf(zsv_csv_writer w, char new_row,
                                          const char *fmt_spec, // provide X...
```

[↑ Back to docs](writer_h_docs.md)


## Z

### `ZSV_WRITER_H`

```

#ifndef ZSV_WRITER_H
#define ZSV_WRITER_H
```

[↑ Back to docs](writer_h_docs.md)

### `ZSV_WRITER_NEW_ROW`

```

#define ZSV_WRITER_NEW_ROW 1
#define ZSV_WRITER_SAME_ROW 0
```

[↑ Back to docs](writer_h_docs.md)

### `ZSV_WRITER_SAME_ROW`

```
#define ZSV_WRITER_NEW_ROW 1
#define ZSV_WRITER_SAME_ROW 0

```

[↑ Back to docs](writer_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_csv_quote`

```
 */
unsigned char *zsv_csv_quote(const unsigned char *utf8_value, size_t len, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_csv_writer`

```
 ***/
struct zsv_csv_writer_options {
  char with_bom;
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_csv_writer_options`

```
 ***/
struct zsv_csv_writer_options {
  char with_bom;
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cell`

```

enum zsv_writer_status zsv_writer_cell(zsv_csv_writer,
                                       char new_row, // ZSV_WRITER_NEW_ROW or ZSV_WRITER_SAME_...
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cell_blank`

```
// write a blank cell
enum zsv_writer_status zsv_writer_cell_blank(zsv_csv_writer w, char new_row);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cell_prepend`

```
 */
void zsv_writer_cell_prepend(zsv_csv_writer w, const unsigned char *s);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cell_s`

```

enum zsv_writer_status zsv_writer_cell_s(zsv_csv_writer w, char new_row, const unsigned char *s,
                                         char check_...
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cell_zu`

```
// zsv_writer_cell convenience funcs: zsv_writer_cell_XX where XX = printf specifier
enum zsv_writer_status zsv_writer_cell_zu(zsv_csv_writer w, char ...
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_cum_bytes_written`

```
 */
uint64_t zsv_writer_cum_bytes_written(zsv_csv_writer);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_data`

```

struct zsv_writer_data;
typedef struct zsv_writer_data *zsv_csv_writer;
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_delete`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_flush`

```

enum zsv_writer_status zsv_writer_flush(zsv_csv_writer w);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_get_default_opts`

```
void zsv_writer_set_default_opts(struct zsv_csv_writer_options opts);
struct zsv_csv_writer_options zsv_writer_get_default_opts(void);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_new`

```
  void *table_init_ctx;
  const char *output_path; // if provided, will be created by zsv_writer_new() and closed by zsv_writer_delete()
  void (*on_r...
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_set_default_opts`

```

void zsv_writer_set_default_opts(struct zsv_csv_writer_options opts);
struct zsv_csv_writer_options zsv_writer_get_default_opts(void);
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_set_temp_buff`

```

void zsv_writer_set_temp_buff(zsv_csv_writer w, unsigned char *buff, size_t buffsize);

```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_status`

```

enum zsv_writer_status {
  zsv_writer_status_ok = 0,
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_status_error`

```
  zsv_writer_status_ok = 0,
  zsv_writer_status_error,
  zsv_writer_status_missing_handle,
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_status_missing_handle`

```
  zsv_writer_status_error,
  zsv_writer_status_missing_handle,
  zsv_writer_status_unknown = 999
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_status_ok`

```
enum zsv_writer_status {
  zsv_writer_status_ok = 0,
  zsv_writer_status_error,
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_status_unknown`

```
  zsv_writer_status_missing_handle,
  zsv_writer_status_unknown = 999
};
```

[↑ Back to docs](writer_h_docs.md)

### `zsv_writer_str_to_csv`

```

unsigned char *zsv_writer_str_to_csv(const unsigned char *s, size_t len);

```

[↑ Back to docs](writer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
