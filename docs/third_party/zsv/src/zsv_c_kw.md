# Keywords Index: zsv.c

**Source:** `third_party/zsv/src/zsv.c`
**Total Keywords:** 355

---


## A

### `All`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_c_docs.md)

### `abort`

```
ZSV_EXPORT
void zsv_abort(zsv_parser parser) {
  parser->abort = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `after`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `all`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `already`

```
    }
  } else // already checked bom. read as usual
    bytes_read = scanner->read(scanner->buff.buff + scanner->partial_row_length, 1, capacity, sca...
```

[↑ Back to docs](zsv_c_docs.md)

### `always`

```
 */
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
```

[↑ Back to docs](zsv_c_docs.md)

### `always_inline`

```
 */
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
```

[↑ Back to docs](zsv_c_docs.md)

### `and`

```
 * row at the end of our buffer that must be moved. The reason we do this at the beginning
 * of a parse and not at the end of the prior parse is so t...
```

[↑ Back to docs](zsv_c_docs.md)

### `apply`

```
/**
 * apply --header-row option
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `are`

```
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `arg`

```
#ifdef ZSV_EXTRAS
#include <zsv/utils/arg.h>
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `available`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `away`

```

    // throw away the next row end
    scanner->buffer_exceeded = 1;
```

[↑ Back to docs](zsv_c_docs.md)


## B

### `BOM`

```
#endif
    size_t bom_len = strlen(ZSV_BOM);
    scanner->checked_bom = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `been`

```
  case zsv_status_max_rows_read:
    return (unsigned char *)"Maximum specified rows have been parsed";
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `beginning`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `begun`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `below`

```
static enum zsv_status zsv_insert_string(struct zsv_scanner *scanner) {
  // to do: replace below with
  // return parse_bytes(scanner, bytes, len);
```

[↑ Back to docs](zsv_c_docs.md)

### `benchmark`

```

// to do: benchmark returning zsv_cell struct vs just a zsv_cell pointer
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `between`

```
 * row at the end of our buffer that must be moved. The reason we do this at the beginning
 * of a parse and not at the end of the prior parse is so t...
```

[↑ Back to docs](zsv_c_docs.md)

### `block`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `bom`

```
  size_t bytes_read;
  if (VERY_UNLIKELY(scanner->checked_bom == 0)) {
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)

### `bom_len`

```
#endif
    size_t bom_len = strlen(ZSV_BOM);
    scanner->checked_bom = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `buff`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `buffer`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `buffer_exceeded`

```
    // throw away the next row end
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
```

[↑ Back to docs](zsv_c_docs.md)

### `but`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `bytes`

```
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
```

[↑ Back to docs](zsv_c_docs.md)

### `bytes_read`

```
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
```

[↑ Back to docs](zsv_c_docs.md)


## C

### `Chi`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `Create`

```
/**
 * Create a zsv parser
 * @param opts
```

[↑ Back to docs](zsv_c_docs.md)

### `call`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `callback`

```

  set_callbacks(parser);

```

[↑ Back to docs](zsv_c_docs.md)

### `calling`

```
/**
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
```

[↑ Back to docs](zsv_c_docs.md)

### `calloc`

```
      return zsv_status_error; // error: already started a push parser
    if (!(parser->pull.regs = calloc(1, sizeof(*parser->pull.regs))))
      ret...
```

[↑ Back to docs](zsv_c_docs.md)

### `cancelled`

```
      if (VERY_UNLIKELY(row_fx(scanner, scanner->buff.buff, 0, scanner->buff.size)))
        return zsv_status_cancelled;
    } else if (VERY_UNLIKELY...
```

[↑ Back to docs](zsv_c_docs.md)

### `cannot`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `capacity`

```

  size_t capacity = scanner->buff.size - scanner->partial_row_length;
  if (VERY_UNLIKELY(capacity == 0)) {
```

[↑ Back to docs](zsv_c_docs.md)

### `case`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `cases`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `cell`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `cell_dl`

```
      if (scanner->scanned_length > 0 && scanner->scanned_length >= scanner->cell_start)
        cell_dl(scanner, scanner->buff.buff + scanner->cell_s...
```

[↑ Back to docs](zsv_c_docs.md)

### `cell_start`

```
    } else {
      scanner->cell_start = 0;
      scanner->row_start = 0;
```

[↑ Back to docs](zsv_c_docs.md)

### `cells`

```
    for (size_t i2 = 0; i2 < scanner->row.used; i2++)
      scanner->row.cells[i2].str -= scanner->row_start;
    scanner->row_start = 0;
```

[↑ Back to docs](zsv_c_docs.md)

### `changed`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `char`

```
ZSV_EXPORT
const char *zsv_lib_version(void) {
  return ZSV_VERSION;
```

[↑ Back to docs](zsv_c_docs.md)

### `checked`

```
  size_t bytes_read;
  if (VERY_UNLIKELY(scanner->checked_bom == 0)) {
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)

### `checked_bom`

```
  size_t bytes_read;
  if (VERY_UNLIKELY(scanner->checked_bom == 0)) {
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)

### `chunk`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `chunks`

```
 * row at the end of our buffer that must be moved. The reason we do this at the beginning
 * of a parse and not at the end of the prior parse is so t...
```

[↑ Back to docs](zsv_c_docs.md)

### `close`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `col_ix`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)

### `collate_header`

```
    free(parser->fixed.offsets);
    collate_header_destroy(&parser->collate_header);
    free(parser->pull.regs);
```

[↑ Back to docs](zsv_c_docs.md)

### `collate_header_destroy`

```
    free(parser->fixed.offsets);
    collate_header_destroy(&parser->collate_header);
    free(parser->pull.regs);
```

[↑ Back to docs](zsv_c_docs.md)

### `compiler`

```
#include "zsv.h"
#include <zsv/utils/compiler.h>
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)

### `completed`

```
#ifdef ZSV_EXTRAS
    if (scanner->opts.completed.callback)
      scanner->opts.completed.callback(scanner->opts.completed.ctx, stat);
```

[↑ Back to docs](zsv_c_docs.md)

### `const`

```
ZSV_EXPORT
const char *zsv_lib_version(void) {
  return ZSV_VERSION;
```

[↑ Back to docs](zsv_c_docs.md)

### `contiguous`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `count`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)

### `ctx`

```
    scanner->opts.row_handler = zsv_throwaway_row;
    scanner->opts.ctx = scanner;

```

[↑ Back to docs](zsv_c_docs.md)

### `cum_scanned_length`

```

  scanner->cum_scanned_length += scanner->scanned_length - scanner->partial_row_length;

```

[↑ Back to docs](zsv_c_docs.md)

### `cursor`

```
  enum zsv_status stat = zsv_status_ok;
  const unsigned char *cursor = bytes;
  while (len && stat == zsv_status_ok) {
```

[↑ Back to docs](zsv_c_docs.md)

### `custom`

```
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
 */
```

[↑ Back to docs](zsv_c_docs.md)


## D

### `data`

```
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n"...
```

[↑ Back to docs](zsv_c_docs.md)

### `data_row_count`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)

### `dba`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `delimiter`

```
    opts->max_columns = ZSV_MAX_COLS_DEFAULT;
  if (opts->delimiter == '\n' || opts->delimiter == '\r' || opts->delimiter == '"') {
    fprintf(stderr...
```

[↑ Back to docs](zsv_c_docs.md)

### `disregard`

```
        !memcmp(scanner->buff.buff, ZSV_BOM, bom_len)) {
      // have bom. disregard what we just read
      bytes_read = scanner->read(scanner->buff...
```

[↑ Back to docs](zsv_c_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)


## E

### `Eastwood`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `each`

```
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `else`

```
      scanner->partial_row_length = len;
    } else {
      scanner->cell_start = 0;
```

[↑ Back to docs](zsv_c_docs.md)

### `empty`

```
    } else if (offsets[i - 1] == offsets[i])
      fprintf(stderr, "Warning: offset %zu repeated, will always yield empty cell\n", offsets[i - 1]);
  ...
```

[↑ Back to docs](zsv_c_docs.md)

### `end`

```
#define ZSV_MIN_SCANNER_BUFFSIZE 4096
#endif

```

[↑ Back to docs](zsv_c_docs.md)

### `endif`

```
#define ZSV_MIN_SCANNER_BUFFSIZE 4096
#endif

```

[↑ Back to docs](zsv_c_docs.md)

### `enum`

```
 */
static enum zsv_status zsv_insert_string(struct zsv_scanner *scanner) {
  // to do: replace below with
```

[↑ Back to docs](zsv_c_docs.md)

### `error`

```
  if (len > scanner->buff.size - scanner->partial_row_length)
    len = scanner->buff.size - 1; // to do: throw an error instead
  memcpy(scanner->buf...
```

[↑ Back to docs](zsv_c_docs.md)

### `exceed`

```
    // throw away the next row end
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
```

[↑ Back to docs](zsv_c_docs.md)

### `exceeds`

```
  if (offsets[count - 1] > parser->buff.size) {
    fprintf(stderr, "Offset %zu exceeds total buffer size %zu\n", offsets[count - 1], parser->buff.siz...
```

[↑ Back to docs](zsv_c_docs.md)


## F

### `Fixed`

```
  if (!count) {
    fprintf(stderr, "Fixed offset count must be greater than zero\n");
    return zsv_status_invalid_option;
```

[↑ Back to docs](zsv_c_docs.md)

### `For`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `fast`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `filter`

```
  scanner->started = 1;
  if (VERY_UNLIKELY(scanner->filter != NULL))
    bytes_read = scanner->filter(scanner->filter_ctx, scanner->buff.buff + scann...
```

[↑ Back to docs](zsv_c_docs.md)

### `filter_ctx`

```
  if (VERY_UNLIKELY(scanner->filter != NULL))
    bytes_read = scanner->filter(scanner->filter_ctx, scanner->buff.buff + scanner->partial_row_length, ...
```

[↑ Back to docs](zsv_c_docs.md)

### `finished`

```

  if (!scanner->finished) {
    scanner->finished = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `first`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `fit`

```
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n"...
```

[↑ Back to docs](zsv_c_docs.md)

### `fixed`

```

ZSV_EXPORT enum zsv_status zsv_set_fixed_offsets(zsv_parser parser, size_t count, size_t *offsets) {
  if (!count) {
```

[↑ Back to docs](zsv_c_docs.md)

### `for`

```
    scanner->cell_start -= scanner->row_start;
    for (size_t i2 = 0; i2 < scanner->row.used; i2++)
      scanner->row.cells[i2].str -= scanner->row_...
```

[↑ Back to docs](zsv_c_docs.md)

### `fprintf`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)

### `free`

```

  free(parser->fixed.offsets);
  parser->fixed.offsets = calloc(count, sizeof(*parser->fixed.offsets));
```

[↑ Back to docs](zsv_c_docs.md)

### `free_buff`

```
  if (parser) {
    if (parser->free_buff && parser->buff.buff)
      free(parser->buff.buff);
```

[↑ Back to docs](zsv_c_docs.md)

### `from`

```
/**
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
```

[↑ Back to docs](zsv_c_docs.md)


## G

### `Guarnerix`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `get_cell`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `greater`

```
  if (!count) {
    fprintf(stderr, "Fixed offset count must be greater than zero\n");
    return zsv_status_invalid_option;
```

[↑ Back to docs](zsv_c_docs.md)


## H

### `had_bom`

```
      bytes_read = scanner->read(scanner->buff.buff, 1, capacity, scanner->in);
      scanner->had_bom = 1;
    } else { // no BOM. keep the bytes we ...
```

[↑ Back to docs](zsv_c_docs.md)

### `handle`

```
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
    scanner->opts.ctx = scanner;
```

[↑ Back to docs](zsv_c_docs.md)

### `handlers`

```
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `has`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `have`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `have_cell`

```
        cell_dl(scanner, scanner->buff.buff + scanner->cell_start, scanner->scanned_length - scanner->cell_start);
      if (scanner->have_cell) {
   ...
```

[↑ Back to docs](zsv_c_docs.md)

### `header`

```
/**
 * apply --header-row option
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)


## I

### `Inc`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `Invalid`

```
    if (offsets[i - 1] > offsets[i]) {
      fprintf(stderr, "Invalid offset %zu may not exceed prior offset %zu\n", offsets[i], offsets[i - 1]);
    ...
```

[↑ Back to docs](zsv_c_docs.md)

### `ifdef`

```
#include <zsv/utils/compiler.h>
#ifdef ZSV_EXTRAS
#include <zsv/utils/arg.h>
```

[↑ Back to docs](zsv_c_docs.md)

### `ifndef`

```

#ifndef ZSV_MIN_SCANNER_BUFFSIZE
#define ZSV_MIN_SCANNER_BUFFSIZE 4096
```

[↑ Back to docs](zsv_c_docs.md)

### `include`

```

#include "zsv.h"
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_c_docs.md)

### `initialize`

```
#ifdef ZSV_EXTRAS
    // initialize progress timer
    if (scanner->opts.progress.seconds_interval)
```

[↑ Back to docs](zsv_c_docs.md)

### `inline`

```
 */
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
```

[↑ Back to docs](zsv_c_docs.md)

### `input`

```
 * row at the end of our buffer that must be moved. The reason we do this at the beginning
 * of a parse and not at the end of the prior parse is so t...
```

[↑ Back to docs](zsv_c_docs.md)

### `insert_string`

```
 */
static enum zsv_status zsv_insert_string(struct zsv_scanner *scanner) {
  // to do: replace below with
```

[↑ Back to docs](zsv_c_docs.md)

### `instead`

```
  if (len > scanner->buff.size - scanner->partial_row_length)
    len = scanner->buff.size - 1; // to do: throw an error instead
  memcpy(scanner->buf...
```

[↑ Back to docs](zsv_c_docs.md)

### `int`

```
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#include "zsv_internal.c"

```

[↑ Back to docs](zsv_c_docs.md)

### `into`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)


## J

### `Javascript`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `just`

```
        !memcmp(scanner->buff.buff, ZSV_BOM, bom_len)) {
      // have bom. disregard what we just read
      bytes_read = scanner->read(scanner->buff...
```

[↑ Back to docs](zsv_c_docs.md)


## K

### `keep`

```
      scanner->had_bom = 1;
    } else { // no BOM. keep the bytes we just read
      // bytes_read = bom_len + scanner->read(scanner->buff.buff + bom...
```

[↑ Back to docs](zsv_c_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `last`

```
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
```

[↑ Back to docs](zsv_c_docs.md)

### `last_time`

```
    if (scanner->opts.progress.seconds_interval)
      scanner->progress.last_time = time(NULL);
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `len`

```
    if (scanner->row_start < scanner->old_bytes_read) {
      size_t len = scanner->old_bytes_read - scanner->row_start;
      memmove(scanner->buff.b...
```

[↑ Back to docs](zsv_c_docs.md)

### `length`

```
      memmove(scanner->buff.buff, scanner->buff.buff + scanner->row_start, len);
      scanner->partial_row_length = len;
    } else {
```

[↑ Back to docs](zsv_c_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `Matt`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `Maximum`

```
  case zsv_status_max_rows_read:
    return (unsigned char *)"Maximum specified rows have been parsed";
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `Minh`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `max_columns`

```
    opts->max_row_size = ZSV_ROW_MAX_SIZE_DEFAULT;
  if (!opts->max_columns)
    opts->max_columns = ZSV_MAX_COLS_DEFAULT;
```

[↑ Back to docs](zsv_c_docs.md)

### `max_row_size`

```

  if (!opts->max_row_size)
    opts->max_row_size = ZSV_ROW_MAX_SIZE_DEFAULT;
```

[↑ Back to docs](zsv_c_docs.md)

### `may`

```
      // bytes_read = bom_len + scanner->read(scanner->buff.buff + bom_len, 1, capacity - bom_len, scanner->in);
      if (bytes_read == bom_len) // m...
```

[↑ Back to docs](zsv_c_docs.md)

### `maybe`

```
      // bytes_read = bom_len + scanner->read(scanner->buff.buff + bom_len, 1, capacity - bom_len, scanner->in);
      if (bytes_read == bom_len) // m...
```

[↑ Back to docs](zsv_c_docs.md)

### `memchr`

```
    if (scanner->mode == ZSV_MODE_FIXED) {
      if (scanner->partial_row_length && memchr("\n\r", scanner->buff.buff[scanner->partial_row_length - 1]...
```

[↑ Back to docs](zsv_c_docs.md)

### `memcmp`

```
    if ((bytes_read = scanner->read(scanner->buff.buff, 1, bom_len, scanner->in)) == bom_len &&
        !memcmp(scanner->buff.buff, ZSV_BOM, bom_len))...
```

[↑ Back to docs](zsv_c_docs.md)

### `memcpy`

```
    len = scanner->buff.size - 1; // to do: throw an error instead
  memcpy(scanner->buff.buff + scanner->partial_row_length, scanner->insert_string, ...
```

[↑ Back to docs](zsv_c_docs.md)

### `memmove`

```
      size_t len = scanner->old_bytes_read - scanner->row_start;
      memmove(scanner->buff.buff, scanner->buff.buff + scanner->row_start, len);
    ...
```

[↑ Back to docs](zsv_c_docs.md)

### `memory`

```
    if (!(parser->pull.regs = calloc(1, sizeof(*parser->pull.regs))))
      return zsv_status_memory;
    parser->mode = ZSV_MODE_DELIM_PULL;
```

[↑ Back to docs](zsv_c_docs.md)

### `memset`

```
    opts = &tmp;
    memset(opts, 0, sizeof(*opts));
  }
```

[↑ Back to docs](zsv_c_docs.md)

### `might`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `mode`

```
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (scanner->mode == ZSV_MODE_FIXED) {
      if (VERY_UNLIKELY(row_f...
```

[↑ Back to docs](zsv_c_docs.md)

### `more`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `most`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `moved`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `must`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)


## N

### `NULL`

```
  enum zsv_status stat = zsv_scan(scanner, scanner->buff.buff, len + 1);
  scanner->insert_string = NULL;
  return stat;
```

[↑ Back to docs](zsv_c_docs.md)

### `Not`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `Note`

```
 * @param parser parser handle
 * @param buff   the input buffer. Note: this buffer may not overlap with
 *               the parser buffer!
```

[↑ Back to docs](zsv_c_docs.md)

### `needed`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `next`

```

    // throw away the next row end
    scanner->buffer_exceeded = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `no_quotes`

```
char zsv_quoted(zsv_parser parser) {
  return parser->quoted || parser->opts.no_quotes;
}
```

[↑ Back to docs](zsv_c_docs.md)

### `not`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `now`

```
#ifndef ZSV_VERSION
#define ZSV_VERSION "unknown"
#endif
```

[↑ Back to docs](zsv_c_docs.md)


## O

### `Offset`

```
  if (offsets[count - 1] > parser->buff.size) {
    fprintf(stderr, "Offset %zu exceeds total buffer size %zu\n", offsets[count - 1], parser->buff.siz...
```

[↑ Back to docs](zsv_c_docs.md)

### `Out`

```
  if (parser->fixed.offsets == NULL) {
    fprintf(stderr, "Out of memory!\n");
    return zsv_status_memory;
```

[↑ Back to docs](zsv_c_docs.md)

### `offset`

```

ZSV_EXPORT enum zsv_status zsv_set_fixed_offsets(zsv_parser parser, size_t count, size_t *offsets) {
  if (!count) {
```

[↑ Back to docs](zsv_c_docs.md)

### `offsets`

```

ZSV_EXPORT enum zsv_status zsv_set_fixed_offsets(zsv_parser parser, size_t count, size_t *offsets) {
  if (!count) {
```

[↑ Back to docs](zsv_c_docs.md)

### `old_bytes_read`

```
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
```

[↑ Back to docs](zsv_c_docs.md)

### `one`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `only`

```
      // bytes_read = bom_len + scanner->read(scanner->buff.buff + bom_len, 1, capacity - bom_len, scanner->in);
      if (bytes_read == bom_len) // m...
```

[↑ Back to docs](zsv_c_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `option`

```
/**
 * apply --header-row option
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `opts`

```
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
    scanner->opts.ctx = scanner;
```

[↑ Back to docs](zsv_c_docs.md)

### `opts_orig`

```
void zsv_set_row_handler(zsv_parser parser, void (*row_handler)(void *ctx)) {
  if (parser->opts.row_handler == parser->opts_orig.row_handler)
    par...
```

[↑ Back to docs](zsv_c_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `other`

```

// to do: rename to zsv_column_count(). rename all other zsv_hand to just zsv_
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `our`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `overlap`

```
 * @param parser parser handle
 * @param buff   the input buffer. Note: this buffer may not overlap with
 *               the parser buffer!
```

[↑ Back to docs](zsv_c_docs.md)

### `overwrite`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)


## P

### `param`

```
 * Create a zsv parser
 * @param opts
 * @returns parser handle
```

[↑ Back to docs](zsv_c_docs.md)

### `parse`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `parse_bytes`

```
  // to do: replace below with
  // return parse_bytes(scanner, bytes, len);
  size_t len = strlen(scanner->insert_string);
```

[↑ Back to docs](zsv_c_docs.md)

### `parsed`

```
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `parser`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `parsing`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `partial`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `partial_row_length`

```
      memmove(scanner->buff.buff, scanner->buff.buff + scanner->row_start, len);
      scanner->partial_row_length = len;
    } else {
```

[↑ Back to docs](zsv_c_docs.md)

### `pointer`

```

// to do: benchmark returning zsv_cell struct vs just a zsv_cell pointer
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `pretty`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `prior`

```
 * row at the end of our buffer that must be moved. The reason we do this at the beginning
 * of a parse and not at the end of the prior parse is so t...
```

[↑ Back to docs](zsv_c_docs.md)

### `progress`

```
#ifdef ZSV_EXTRAS
    // initialize progress timer
    if (scanner->opts.progress.seconds_interval)
```

[↑ Back to docs](zsv_c_docs.md)

### `pull`

```

static void zsv_pull_row(void *ctx) {
  zsv_parser parser = ctx;
```

[↑ Back to docs](zsv_c_docs.md)

### `pulled`

```
  case zsv_status_row:
    return (unsigned char *)"Row successfully pulled";
  case zsv_status_error:
```

[↑ Back to docs](zsv_c_docs.md)

### `push`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)


## Q

### `quite`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `quote`

```
ZSV_EXPORT
char zsv_quoted(zsv_parser parser) {
  return parser->quoted || parser->opts.no_quotes;
```

[↑ Back to docs](zsv_c_docs.md)

### `quote_close_position`

```
      if (scanner->last == quote)
        scanner->quote_close_position = scanner->partial_row_length - scanner->cell_start;
      else {
```

[↑ Back to docs](zsv_c_docs.md)

### `quoted`

```
ZSV_EXPORT
char zsv_quoted(zsv_parser parser) {
  return parser->quoted || parser->opts.no_quotes;
```

[↑ Back to docs](zsv_c_docs.md)


## R

### `Ralph`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `Read`

```
/**
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
```

[↑ Back to docs](zsv_c_docs.md)

### `Row`

```
  case zsv_status_row:
    return (unsigned char *)"Row successfully pulled";
  case zsv_status_error:
```

[↑ Back to docs](zsv_c_docs.md)

### `read`

```
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
```

[↑ Back to docs](zsv_c_docs.md)

### `read_func`

```
ZSV_EXPORT
void zsv_set_read(zsv_parser parser, size_t (*read_func)(void *restrict, size_t n, size_t size, void *restrict)) {
  parser->read = read_fu...
```

[↑ Back to docs](zsv_c_docs.md)

### `reason`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `regs`

```
enum zsv_status zsv_next_row(zsv_parser parser) {
  if (VERY_UNLIKELY(!parser->pull.regs)) {
    if (parser->started)
```

[↑ Back to docs](zsv_c_docs.md)

### `remains`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)

### `rename`

```

// to do: rename to zsv_column_count(). rename all other zsv_hand to just zsv_
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `repeated`

```
    } else if (offsets[i - 1] == offsets[i])
      fprintf(stderr, "Warning: offset %zu repeated, will always yield empty cell\n", offsets[i - 1]);
  ...
```

[↑ Back to docs](zsv_c_docs.md)

### `replace`

```
static enum zsv_status zsv_insert_string(struct zsv_scanner *scanner) {
  // to do: replace below with
  // return parse_bytes(scanner, bytes, len);
```

[↑ Back to docs](zsv_c_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_c_docs.md)

### `restrict`

```
ZSV_EXPORT
void zsv_set_read(zsv_parser parser, size_t (*read_func)(void *restrict, size_t n, size_t size, void *restrict)) {
  parser->read = read_fu...
```

[↑ Back to docs](zsv_c_docs.md)

### `restrictive`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `return`

```
const char *zsv_lib_version(void) {
  return ZSV_VERSION;
}
```

[↑ Back to docs](zsv_c_docs.md)

### `returning`

```

// to do: benchmark returning zsv_cell struct vs just a zsv_cell pointer
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `returns`

```
 * @param opts
 * @returns parser handle
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `rights`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_c_docs.md)

### `row`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `row_dl`

```
        return zsv_status_cancelled;
    } else if (VERY_UNLIKELY(row_dl(scanner)))
      return zsv_status_cancelled;
```

[↑ Back to docs](zsv_c_docs.md)

### `row_fx`

```
    if (scanner->mode == ZSV_MODE_FIXED) {
      if (VERY_UNLIKELY(row_fx(scanner, scanner->buff.buff, 0, scanner->buff.size)))
        return zsv_sta...
```

[↑ Back to docs](zsv_c_docs.md)

### `row_handler`

```
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
    scanner->opts.ctx = scanner;
```

[↑ Back to docs](zsv_c_docs.md)

### `row_start`

```
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
    if (scanner->row_start < scanner->old_bytes_read) {
      size_t len = scanne...
```

[↑ Back to docs](zsv_c_docs.md)

### `row_used`

```
  parser->pull.now = 1;
  parser->pull.row_used = parser->row.used;
}
```

[↑ Back to docs](zsv_c_docs.md)

### `rows`

```
 * of a parse and not at the end of the prior parse is so that between chunks, the input
 * chunk remains available in a contiguous block of one or mo...
```

[↑ Back to docs](zsv_c_docs.md)


## S

### `Scanner`

```
  if (parser->cum_scanned_length) {
    fprintf(stderr, "Scanner mode cannot be changed after parsing has begun\n");
    return zsv_status_invalid_opt...
```

[↑ Back to docs](zsv_c_docs.md)

### `scanned_length`

```

  scanner->cum_scanned_length += scanner->scanned_length - scanner->partial_row_length;

```

[↑ Back to docs](zsv_c_docs.md)

### `scanner`

```
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
  scanner->last = '\0';
```

[↑ Back to docs](zsv_c_docs.md)

### `scanner_pre_parse`

```
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
  scanner->last = '\0';
```

[↑ Back to docs](zsv_c_docs.md)

### `seconds_interval`

```
    // initialize progress timer
    if (scanner->opts.progress.seconds_interval)
      scanner->progress.last_time = time(NULL);
```

[↑ Back to docs](zsv_c_docs.md)

### `self`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `set_callbacks`

```

  set_callbacks(parser);

```

[↑ Back to docs](zsv_c_docs.md)

### `should`

```
    do {
      parser->pull.stat = zsv_parse_more(parser); // should return zsv_status_row or zsv_status_no_more_input
    } while (parser->pull.stat ...
```

[↑ Back to docs](zsv_c_docs.md)

### `single`

```
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n"...
```

[↑ Back to docs](zsv_c_docs.md)

### `size`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `size_t`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `sizeof`

```
      return zsv_status_error; // error: already started a push parser
    if (!(parser->pull.regs = calloc(1, sizeof(*parser->pull.regs))))
      ret...
```

[↑ Back to docs](zsv_c_docs.md)

### `small`

```
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n"...
```

[↑ Back to docs](zsv_c_docs.md)

### `specified`

```
  case zsv_status_max_rows_read:
    return (unsigned char *)"Maximum specified rows have been parsed";
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `started`

```
    bytes_read = scanner->read(scanner->buff.buff + scanner->partial_row_length, 1, capacity, scanner->in);
  scanner->started = 1;
  if (VERY_UNLIKEL...
```

[↑ Back to docs](zsv_c_docs.md)

### `stat`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)

### `static`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)

### `status`

```
      if (VERY_UNLIKELY(row_fx(scanner, scanner->buff.buff, 0, scanner->buff.size)))
        return zsv_status_cancelled;
    } else if (VERY_UNLIKELY...
```

[↑ Back to docs](zsv_c_docs.md)

### `stderr`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)

### `str`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `stream`

```
/**
 * Read the next chunk of data from our input stream and parse it, calling our
 * custom handlers as each cell and row are parsed
```

[↑ Back to docs](zsv_c_docs.md)

### `strlen`

```
  // return parse_bytes(scanner, bytes, len);
  size_t len = strlen(scanner->insert_string);
  if (len > scanner->buff.size - scanner->partial_row_len...
```

[↑ Back to docs](zsv_c_docs.md)

### `struct`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `success`

```
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `successfully`

```
  case zsv_status_row:
    return (unsigned char *)"Row successfully pulled";
  case zsv_status_error:
```

[↑ Back to docs](zsv_c_docs.md)

### `such`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `switch`

```
const unsigned char *zsv_parse_status_desc(enum zsv_status status) {
  switch (status) {
  case zsv_status_ok:
```

[↑ Back to docs](zsv_c_docs.md)


## T

### `Tai`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `The`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `than`

```
  if (!count) {
    fprintf(stderr, "Fixed offset count must be greater than zero\n");
    return zsv_status_invalid_option;
```

[↑ Back to docs](zsv_c_docs.md)

### `that`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `the`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `this`

```
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reason w...
```

[↑ Back to docs](zsv_c_docs.md)

### `this_chunk_size`

```
    size_t capacity = scanner_pre_parse(scanner);
    size_t this_chunk_size = len > capacity ? capacity : len;
    memcpy(scanner->buff.buff + scanne...
```

[↑ Back to docs](zsv_c_docs.md)

### `throw`

```

    // throw away the next row end
    scanner->buffer_exceeded = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `time`

```
#ifdef ZSV_EXTRAS
    // initialize progress timer
    if (scanner->opts.progress.seconds_interval)
```

[↑ Back to docs](zsv_c_docs.md)

### `timer`

```
#ifdef ZSV_EXTRAS
    // initialize progress timer
    if (scanner->opts.progress.seconds_interval)
```

[↑ Back to docs](zsv_c_docs.md)

### `tmp`

```
zsv_parser zsv_new(struct zsv_opts *opts) {
  struct zsv_opts tmp;
  if (!opts) {
```

[↑ Back to docs](zsv_c_docs.md)

### `too`

```
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n"...
```

[↑ Back to docs](zsv_c_docs.md)

### `total`

```
  if (offsets[count - 1] > parser->buff.size) {
    fprintf(stderr, "Offset %zu exceeds total buffer size %zu\n", offsets[count - 1], parser->buff.siz...
```

[↑ Back to docs](zsv_c_docs.md)

### `truncated`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)


## U

### `Unexpected`

```
  case zsv_status_error:
    return (unsigned char *)"Unexpected error";
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)

### `Unknown`

```
  }
  return (unsigned char *)"Unknown";
}
```

[↑ Back to docs](zsv_c_docs.md)

### `User`

```
  case zsv_status_cancelled:
    return (unsigned char *)"User cancelled";
  case zsv_status_no_more_input:
```

[↑ Back to docs](zsv_c_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `unknown`

```
#ifndef ZSV_VERSION
#define ZSV_VERSION "unknown"
#endif
```

[↑ Back to docs](zsv_c_docs.md)

### `unsigned`

```
ZSV_EXPORT
unsigned char *zsv_get_cell_str(zsv_parser parser, size_t ix) {
  struct zsv_cell c = zsv_get_cell_1(parser, ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `use`

```
    scanner->cell_start -= scanner->row_start;
    for (size_t i2 = 0; i2 < scanner->row.used; i2++)
      scanner->row.cells[i2].str -= scanner->row_...
```

[↑ Back to docs](zsv_c_docs.md)

### `used`

```
    scanner->cell_start -= scanner->row_start;
    for (size_t i2 = 0; i2 < scanner->row.used; i2++)
      scanner->row.cells[i2].str -= scanner->row_...
```

[↑ Back to docs](zsv_c_docs.md)

### `useful`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `usual`

```
    }
  } else // already checked bom. read as usual
    bytes_read = scanner->read(scanner->buff.buff + scanner->partial_row_length, 1, capacity, sca...
```

[↑ Back to docs](zsv_c_docs.md)

### `utils`

```
#include "zsv.h"
#include <zsv/utils/compiler.h>
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_c_docs.md)


## V

### `VERY_LIKELY`

```
  scanner->last = '\0';
  if (VERY_LIKELY(scanner->old_bytes_read)) {
    scanner->last = scanner->buff.buff[scanner->old_bytes_read - 1];
```

[↑ Back to docs](zsv_c_docs.md)

### `VERY_UNLIKELY`

```
  size_t capacity = scanner->buff.size - scanner->partial_row_length;
  if (VERY_UNLIKELY(capacity == 0)) {
    // our row size was too small to fit a...
```

[↑ Back to docs](zsv_c_docs.md)

### `void`

```
ZSV_EXPORT
const char *zsv_lib_version(void) {
  return ZSV_VERSION;
```

[↑ Back to docs](zsv_c_docs.md)

### `vs`

```

// to do: benchmark returning zsv_cell struct vs just a zsv_cell pointer
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)


## W

### `Warning`

```
    // our row size was too small to fit a single row of data
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (sc...
```

[↑ Back to docs](zsv_c_docs.md)

### `When`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `Wong`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_c_docs.md)

### `was`

```
/**
 * When we parse a chunk, if it was not the first parse call, we might have a partial
 * row at the end of our buffer that must be moved. The reas...
```

[↑ Back to docs](zsv_c_docs.md)

### `wasm`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `what`

```
        !memcmp(scanner->buff.buff, ZSV_BOM, bom_len)) {
      // have bom. disregard what we just read
      bytes_read = scanner->read(scanner->buff...
```

[↑ Back to docs](zsv_c_docs.md)

### `when`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `while`

```
      parser->pull.stat = zsv_parse_more(parser); // should return zsv_status_row or zsv_status_no_more_input
    } while (parser->pull.stat == zsv_st...
```

[↑ Back to docs](zsv_c_docs.md)

### `width`

```
  if (offsets[0] == 0)
    fprintf(stderr, "Warning: first cell width is zero\n");
  for (size_t i = 1; i < count; i++) {
```

[↑ Back to docs](zsv_c_docs.md)

### `will`

```
    } else if (offsets[i - 1] == offsets[i])
      fprintf(stderr, "Warning: offset %zu repeated, will always yield empty cell\n", offsets[i - 1]);
  ...
```

[↑ Back to docs](zsv_c_docs.md)

### `with`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)


## Y

### `yield`

```
    } else if (offsets[i - 1] == offsets[i])
      fprintf(stderr, "Warning: offset %zu repeated, will always yield empty cell\n", offsets[i - 1]);
  ...
```

[↑ Back to docs](zsv_c_docs.md)


## Z

### `ZSV_BOM`

```
#endif
    size_t bom_len = strlen(ZSV_BOM);
    scanner->checked_bom = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_EXPORT`

```

ZSV_EXPORT
const char *zsv_lib_version(void) {
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_EXTRAS`

```
#include <zsv/utils/compiler.h>
#ifdef ZSV_EXTRAS
#include <zsv/utils/arg.h>
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_MAX_COLS_DEFAULT`

```
  if (!opts->max_columns)
    opts->max_columns = ZSV_MAX_COLS_DEFAULT;
  if (opts->delimiter == '\n' || opts->delimiter == '\r' || opts->delimiter ==...
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_MIN_SCANNER_BUFFSIZE`

```

#ifndef ZSV_MIN_SCANNER_BUFFSIZE
#define ZSV_MIN_SCANNER_BUFFSIZE 4096
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_MODE_DELIM_PULL`

```
      return zsv_status_memory;
    parser->mode = ZSV_MODE_DELIM_PULL;
    zsv_set_row_handler(parser, zsv_pull_row);
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_MODE_FIXED`

```
    fprintf(stderr, "Warning: row %zu truncated\n", scanner->data_row_count);
    if (scanner->mode == ZSV_MODE_FIXED) {
      if (VERY_UNLIKELY(row_f...
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_PARSER_QUOTE_CLOSED`

```
      int quote = '"';
      scanner->quoted |= ZSV_PARSER_QUOTE_CLOSED;
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_PARSER_QUOTE_UNCLOSED`

```

    if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) && scanner->partial_row_length > scanner->cell_start) {
      int quote = '"';
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_ROW_MAX_SIZE_DEFAULT`

```
  if (!opts->max_row_size)
    opts->max_row_size = ZSV_ROW_MAX_SIZE_DEFAULT;
  if (!opts->max_columns)
```

[↑ Back to docs](zsv_c_docs.md)

### `ZSV_VERSION`

```

#ifndef ZSV_VERSION
#define ZSV_VERSION "unknown"
```

[↑ Back to docs](zsv_c_docs.md)

### `zero`

```
  if (!count) {
    fprintf(stderr, "Fixed offset count must be greater than zero\n");
    return zsv_status_invalid_option;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_abort`

```
ZSV_EXPORT
void zsv_abort(zsv_parser parser) {
  parser->abort = 1;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_cell`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_cell_count`

```
ZSV_EXPORT
size_t zsv_cell_count(zsv_parser parser) {
  return parser->row.used;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_clear_cell`

```
      scanner->row_start = 0;
      zsv_clear_cell(scanner);
    }
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_column_count`

```

// to do: rename to zsv_column_count(). rename all other zsv_hand to just zsv_
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_cum_scanned_length`

```
ZSV_EXPORT
size_t zsv_cum_scanned_length(zsv_parser parser) {
  return parser->cum_scanned_length + (parser->finished ? 0 : parser->scanned_length) +
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_delete`

```
    if (zsv_scanner_init(scanner, opts)) {
      zsv_delete(scanner);
      scanner = NULL;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_finish`

```
    parser->pull.now = 0;
    zsv_finish(parser);

```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_get_cell`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_get_cell_1`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_get_cell_len`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_get_cell_str`

```
ZSV_EXPORT
unsigned char *zsv_get_cell_str(zsv_parser parser, size_t ix) {
  struct zsv_cell c = zsv_get_cell_1(parser, ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_get_cell_with_overwrite`

```
struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#i...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_hand`

```

// to do: rename to zsv_column_count(). rename all other zsv_hand to just zsv_
ZSV_EXPORT
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_insert_string`

```
 */
static enum zsv_status zsv_insert_string(struct zsv_scanner *scanner) {
  // to do: replace below with
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_internal`

```
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
#include "zsv_internal.c"

```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_internal_row_is_blank`

```
char zsv_row_is_blank(zsv_parser parser) {
  return zsv_internal_row_is_blank(parser);
}
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_lib_version`

```
ZSV_EXPORT
const char *zsv_lib_version(void) {
  return ZSV_VERSION;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_new`

```
ZSV_EXPORT
zsv_parser zsv_new(struct zsv_opts *opts) {
  struct zsv_opts tmp;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_next_row`

```
/**
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_opts`

```
ZSV_EXPORT
zsv_parser zsv_new(struct zsv_opts *opts) {
  struct zsv_opts tmp;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_parse_bytes`

```
 */
enum zsv_status zsv_parse_bytes(struct zsv_scanner *scanner, const unsigned char *bytes, size_t len) {
  enum zsv_status stat = zsv_status_ok;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_parse_more`

```
ZSV_EXPORT
enum zsv_status zsv_parse_more(struct zsv_scanner *scanner) {
  if (VERY_UNLIKELY(scanner->insert_string != NULL))
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_parse_status_desc`

```
ZSV_EXPORT
const unsigned char *zsv_parse_status_desc(enum zsv_status status) {
  switch (status) {
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_parser`

```

struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);
static struct zsv_cell zsv_get_cell_with_overwrite(zsv_parser parser, size_t col_ix);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_peek`

```
ZSV_EXPORT
int zsv_peek(zsv_parser z) {
  if (z->scanned_length + 1 < z->buff.size)
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_pull_row`

```

static void zsv_pull_row(void *ctx) {
  zsv_parser parser = ctx;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_quoted`

```
ZSV_EXPORT
char zsv_quoted(zsv_parser parser) {
  return parser->quoted || parser->opts.no_quotes;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_row_is_blank`

```
ZSV_EXPORT
char zsv_row_is_blank(zsv_parser parser) {
  return zsv_internal_row_is_blank(parser);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_row_length_raw_bytes`

```
ZSV_EXPORT
size_t zsv_row_length_raw_bytes(zsv_parser parser) {
  return parser->scanned_length - parser->row_start;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_scan`

```
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
  scanner->last = '\0';
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_scan_delim_pull`

```
  if (VERY_LIKELY(parser->pull.stat == zsv_status_row))
    parser->pull.stat = zsv_scan_delim_pull(parser, parser->pull.buff, parser->pull.bytes_read...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_scanned_length`

```
ZSV_EXPORT
size_t zsv_scanned_length(zsv_parser parser) {
  return parser->scanned_length;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_scanner`

```
// __attribute__((always_inline))
inline static size_t scanner_pre_parse(struct zsv_scanner *scanner) {
  scanner->last = '\0';
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_scanner_init`

```
  if (scanner) {
    if (zsv_scanner_init(scanner, opts)) {
      zsv_delete(scanner);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_set_context`

```
    zsv_set_row_handler(parser, zsv_pull_row);
    zsv_set_context(parser, parser);
    if (parser->insert_string != NULL)
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_set_fixed_offsets`

```

ZSV_EXPORT enum zsv_status zsv_set_fixed_offsets(zsv_parser parser, size_t count, size_t *offsets) {
  if (!count) {
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_set_input`

```
ZSV_EXPORT
void zsv_set_input(zsv_parser parser, void *in) {
  parser->in = in;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_set_read`

```
ZSV_EXPORT
void zsv_set_read(zsv_parser parser, size_t (*read_func)(void *restrict, size_t n, size_t size, void *restrict)) {
  parser->read = read_fu...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_set_row_handler`

```
    parser->mode = ZSV_MODE_DELIM_PULL;
    zsv_set_row_handler(parser, zsv_pull_row);
    zsv_set_context(parser, parser);
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status`

```
      if (VERY_UNLIKELY(row_fx(scanner, scanner->buff.buff, 0, scanner->buff.size)))
        return zsv_status_cancelled;
    } else if (VERY_UNLIKELY...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_cancelled`

```
      if (VERY_UNLIKELY(row_fx(scanner, scanner->buff.buff, 0, scanner->buff.size)))
        return zsv_status_cancelled;
    } else if (VERY_UNLIKELY...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_done`

```

    parser->pull.stat = zsv_status_done;
    if (parser->pull.now) {
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_error`

```
    if (parser->started)
      return zsv_status_error; // error: already started a push parser
    if (!(parser->pull.regs = calloc(1, sizeof(*parser...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_invalid_option`

```
    fprintf(stderr, "Fixed offset count must be greater than zero\n");
    return zsv_status_invalid_option;
  }
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_max_rows_read`

```
#ifdef ZSV_EXTRAS
  case zsv_status_max_rows_read:
    return (unsigned char *)"Maximum specified rows have been parsed";
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_memory`

```
    if (!(parser->pull.regs = calloc(1, sizeof(*parser->pull.regs))))
      return zsv_status_memory;
    parser->mode = ZSV_MODE_DELIM_PULL;
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_no_more_input`

```
  scanner->scanned_length = scanner->partial_row_length;
  return zsv_status_no_more_input;
}
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_ok`

```
    parser->pull.stat = zsv_scan_delim_pull(parser, parser->pull.buff, parser->pull.bytes_read);
  if (VERY_UNLIKELY(parser->pull.stat == zsv_status_o...
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_status_row`

```
 * For pull parsing, use zsv_next_row(). Not quite as fast as push parsing, but pretty close
 * @return zsv_status_row on success
 */
```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_strencode`

```

#include "zsv_strencode.c"

```

[↑ Back to docs](zsv_c_docs.md)

### `zsv_throwaway_row`

```
    scanner->buffer_exceeded = 1;
    scanner->opts.row_handler = zsv_throwaway_row;
    scanner->opts.ctx = scanner;
```

[↑ Back to docs](zsv_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
