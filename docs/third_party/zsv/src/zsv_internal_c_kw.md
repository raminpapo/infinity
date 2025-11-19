# Keywords Index: zsv_internal.c

**Source:** `third_party/zsv/src/zsv_internal.c`
**Total Keywords:** 484

---


## A

### `AFTER`

```
    scanner->opts.row_handler(scanner->opts.ctx);
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to ac...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `AVX512`

```
#endif
#elif defined(HAVE_AVX512)
#ifndef __AVX512BW__
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `All`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `abort`

```
  unsigned char had_bom : 1;
  unsigned char abort : 1;
  unsigned char have_cell : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `aborted`

```
    if (scanner->abort)
      fprintf(stderr, "ZSV parsing aborted at %zu\n", scanner->progress.cum_row_count);
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `accommmodate`

```
      else
        fprintf(stderr, "Increasing --buff-size to %zu to accommmodate max-row-size of %u\n", need_buff_size,
                opts->max_row...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `accommodate`

```
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to accommodate pull parsing, in which case incrementing...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `adding`

```
        n--;
        // remove dbl-quotes. TO DO: consider adding option to skip this
        for (size_t i = 0; i + 1 < n; i++) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `after`

```
      if (scanner->quote_close_position) {
        // the first char was a quote, and we have content after the closing quote
        // the solution ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `aligned`

```
  // see https://stackoverflow.com/questions/11870910/
  static const uint8_t __attribute__((aligned(16)))
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 12...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `all`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `allocated`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `always_inline`

```

__attribute__((always_inline)) static inline void zsv_clear_cell(struct zsv_scanner *scanner) {
  scanner->quoted = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `and`

```
__attribute__((always_inline)) static inline void cell_dl(struct zsv_scanner *scanner, unsigned char *s, size_t n) {
  // handle quoting
  if (UNLIKEL...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `any`

```
// function should return the number of bytes to process. this may be smaller
// but may not be larger than the original number of bytes, and any data...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `apply_callbacks`

```

static void apply_callbacks(struct zsv_scanner *scanner) {
  if (UNLIKELY(scanner->opts.cell_handler != NULL)) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `arm_neon`

```
#elif defined(__ARM_NEON) || defined(__ARM_NEON__)
#include <arm_neon.h>
static inline zsv_mask_t movemask_pseudo(zsv_uc_vector v) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `avoid`

```
        // for the easy and usual case, but by handling separately
        // we avoid the memmove in the easy / usual case
        memmove(s + 1, s, ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `avx2`

```

#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `avx512`

```
#endif
#elif defined(__AVX2__) // have avx2, not avx512
#include <immintrin.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)


## B

### `based`

```
  struct {
    unsigned *offsets; // 0-based position of each cell end. offset[0] = end of first cell
    unsigned count;    // number of offsets
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `before`

```

// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smalle...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `below`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `benchmarking`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `better`

```
    else {
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `bit`

```
  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `bitfield`

```
  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `buff`

```
  struct {
    unsigned char *buff;
    size_t used;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `buffer_end`

```

  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `buffer_exceeded`

```
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `buffsize`

```
    opts->malformed_utf8_replace = 0;
  if (opts->buffsize < opts->max_row_size * 2)
    need_buff_size = opts->max_row_size * 2;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `but`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `bytes`

```
  size_t i;
  size_t bytes_chunk_end;
  size_t bytes_read;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `bytes_chunk_end`

```
  size_t i;
  size_t bytes_chunk_end;
  size_t bytes_read;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `bytes_read`

```
  size_t bytes_chunk_end;
  size_t bytes_read;
  char delimiter;
```

[↑ Back to docs](zsv_internal_c_docs.md)


## C

### `Chi`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Compiling`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `call`

```
  struct {
    unsigned char *buff; // provided by caller
    size_t size;         // provided by caller
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `callback`

```
    }
    if (ok && scanner->opts.progress.callback)
      scanner->abort = scanner->opts.progress.callback(scanner->opts.progress.ctx, scanner->progr...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `caller`

```
  struct {
    unsigned char *buff; // provided by caller
    size_t size;         // provided by caller
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `calloc`

```
  if (!*chp) {
    if ((*chp = calloc(1, sizeof(struct collate_header))))
      (*chp)->lengths = calloc(scanner->row.allocated, sizeof(*(*chp)->lengt...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cancel`

```
  if (VERY_UNLIKELY(scanner->abort))
    return zsv_status_cancelled;
  scanner->have_cell = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `case`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cell`

```
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cell_and_row_dl`

```

__attribute__((always_inline)) static inline enum zsv_status cell_and_row_dl(struct zsv_scanner *scanner,
                                           ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cell_dl`

```
// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sca...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cell_handler`

```

  if (UNLIKELY(scanner->opts.cell_handler != NULL))
    scanner->opts.cell_handler(scanner->opts.ctx, s, n);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cell_start`

```

  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cells`

```
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `char`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `check`

```
  unsigned char waiting_for_end : 1;
  unsigned char checked_bom : 1;
  unsigned char free_buff : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `checked_bom`

```
  unsigned char waiting_for_end : 1;
  unsigned char checked_bom : 1;
  unsigned char free_buff : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `chp`

```

void collate_header_destroy(struct collate_header **chp) {
  if (*chp) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `clang`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `close`

```
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `closing`

```
      if (scanner->quote_close_position) {
        // the first char was a quote, and we have content after the closing quote
        // the solution ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `col_ix`

```

static int zsv_have_overwrite(zsv_parser parser, size_t row_ix, size_t col_ix) {
  struct zsv_overwrite *overwrite = &parser->overwrite;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `collate_header`

```

struct collate_header {
  struct {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `collate_header_append`

```

/* collate_header_append(): return err */
static int collate_header_append(struct zsv_scanner *scanner, struct collate_header **chp) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `collate_header_destroy`

```

void collate_header_destroy(struct collate_header **chp) {
  if (*chp) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `collate_header_row`

```

static void collate_header_row(void *ctx) {
  struct zsv_scanner *scanner = ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `column_count`

```
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `columns`

```
  if (VERY_UNLIKELY(scanner->row.overflow)) {
    fprintf(stderr, "Warning: number of columns (%zu) exceeds row max (%zu)\n",
            scanner->row...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `com`

```
#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
#include <zsv/utils/string.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `combine`

```
  if (!scanner->opts.header_span) {
    // finished with header; combine all rows into a single row
    set_callbacks(scanner);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `compile`

```
#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
#include <zsv/utils/string.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `compiler`

```
#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
#include <zsv/utils/string.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `compute`

```

  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `consider`

```
        n--;
        // remove dbl-quotes. TO DO: consider adding option to skip this
        for (size_t i = 0; i + 1 < n; i++) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `const`

```

  const char *insert_string;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `content`

```
        // this is the easy and usual case: no embedded double-quotes
        // just remove surrounding quotes from content
        s++;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `copy`

```
    struct zsv_cell c = zsv_get_cell_1(scanner, i - 1);
    // copy new row's cell value to end
    if (c.len) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `corresponding`

```
/*
  provide our own pseudo-movemask, which sets the 1 bit for each corresponding
  non-zero value in the vector (as opposed to real movemask which se...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `count`

```
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ctx`

```
  struct zsv_overwrite_data odata;
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ctype`

```
#include <string.h>
#include <ctype.h>
#include <stdint.h> // uint32_t
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cum_row_count`

```
  struct {
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `cum_scanned_length`

```
  size_t scanned_length;
  size_t cum_scanned_length;
  size_t partial_row_length;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `currently`

```
    else {
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
```

[↑ Back to docs](zsv_internal_c_docs.md)


## D

### `data`

```
struct zsv_overwrite {
  struct zsv_overwrite_data odata;
  void *ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `data_row_count`

```
  struct collate_header *collate_header;
  size_t data_row_count; /* 0 = in header row; 1 = first data row */
  struct zsv_cell (*get_cell)(zsv_parser...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `dba`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `dbl`

```
        n -= 2;
      } else { // embedded dbl-quotes to remove
        s++;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `default`

```
    return zsv_scan_delim_pull(scanner, buff, bytes_read);
  default:
    return zsv_scan_delim(scanner, buff, bytes_read);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `delim`

```

struct zsv_scan_delim_regs {
  size_t i;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `delimiter`

```
  size_t bytes_read;
  char delimiter;
  unsigned char c;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `disallow`

```
  }
  if (VERY_LIKELY(scanner->opts.row_handler != NULL)) // TO DO: disallow row_handler to be null; if null, set to dummy
    scanner->opts.row_handl...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `done`

```
// but may not be larger than the original number of bytes, and any data modification
// must be done in-place to *buff
enum zsv_status zsv_set_scan_f...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `double`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `dummy`

```
  }
  if (VERY_LIKELY(scanner->opts.row_handler != NULL)) // TO DO: disallow row_handler to be null; if null, set to dummy
    scanner->opts.row_handl...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## E

### `Eastwood`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `each`

```
  } buff;
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `early`

```
    //       in order to accommodate pull parsing, in which case incrementing here
    //       would be too early
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `easy`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `elif`

```
#endif
#elif defined(HAVE_AVX512)
#ifndef __AVX512BW__
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `else`

```
#error AVX512 requested, but __AVX512BW__ macro not defined
#else
#include <immintrin.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `embedded`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `emmintrin`

```
#if defined(__AVX__)
#include <emmintrin.h>
#define zsv_mask_t uint16_t
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `empty`

```

  size_t empty_header_rows;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `empty_header_rows`

```

  size_t empty_header_rows;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `emscripten`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `emsdk`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `end`

```
#include <time.h>
#endif

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `endif`

```
#include <time.h>
#endif

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `entire`

```
    apply_callbacks(scanner);
  } else // entire row was empty
    scanner->empty_header_rows++;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `enum`

```
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `err`

```
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
#else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `error`

```
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
#else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `exceeds`

```
  if (VERY_UNLIKELY(scanner->row.overflow)) {
    fprintf(stderr, "Warning: number of columns (%zu) exceeds row max (%zu)\n",
            scanner->row...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `experimental`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `extern`

```

extern struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);

```

[↑ Back to docs](zsv_internal_c_docs.md)


## F

### `fallback`

```
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
      time_t now =...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `filter`

```

  size_t (*filter)(void *ctx, unsigned char *buff, size_t bytes_read);
  void *filter_ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `filter_ctx`

```
  size_t (*filter)(void *ctx, unsigned char *buff, size_t bytes_read);
  void *filter_ctx;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `finished`

```
  unsigned char free_buff : 1;
  unsigned char finished : 1;
  unsigned char had_bom : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `first`

```
  struct {
    unsigned *offsets; // 0-based position of each cell end. offset[0] = end of first cell
    unsigned count;    // number of offsets
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `fixed`

```

struct zsv_scan_fixed_regs {
  char xx; // to do
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `flag`

```

#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `flags`

```
  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `for`

```

  unsigned char waiting_for_end : 1;
  unsigned char checked_bom : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `fprintf`

```
      free(*chp);
      fprintf(stderr, "Out of memory!\n");
      return -1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `fread`

```
  if (!opts->read) {
    scanner->read = (zsv_generic_read)fread;
    if (!opts->stream)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `free`

```
  unsigned char checked_bom : 1;
  unsigned char free_buff : 1;
  unsigned char finished : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `free_buff`

```
  unsigned char checked_bom : 1;
  unsigned char free_buff : 1;
  unsigned char finished : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `from`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `function`

```

// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smalle...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## G

### `Get`

```

  // Get the resulting bytes
  uint16_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Guarnerix`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `generalized`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `get_cell`

```
  size_t data_row_count; /* 0 = in header row; 1 = first data row */
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);

```

[↑ Back to docs](zsv_internal_c_docs.md)


## H

### `HAVE_AVX512`

```
#endif
#elif defined(HAVE_AVX512)
#ifndef __AVX512BW__
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `had_bom`

```
  unsigned char finished : 1;
  unsigned char had_bom : 1;
  unsigned char abort : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `handle`

```
__attribute__((always_inline)) static inline void cell_dl(struct zsv_scanner *scanner, unsigned char *s, size_t n) {
  // handle quoting
  if (UNLIKEL...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `handling`

```
        // the solution below is a generalized on that will work
        // for the easy and usual case, but by handling separately
        // we avoi...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `has`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `have`

```
#endif
#elif defined(__AVX2__) // have avx2, not avx512
#include <immintrin.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `have_cell`

```
  unsigned char abort : 1;
  unsigned char have_cell : 1;
  unsigned char started : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `head`

```

struct collate_header {
  struct {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `header`

```

struct collate_header {
  struct {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `header_span`

```
  struct zsv_scanner *scanner = ctx;
  if (scanner->opts.header_span) {
    --scanner->opts.header_span;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `here`

```
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to accommodate pull parsing, in which case incrementing...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `highest`

```
  non-zero value in the vector (as opposed to real movemask which sets the bit
  only for each corresponding non-zero highest-bit value in the vector)...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)


## I

### `Inc`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Increasing`

```
      if (need_buff_size == ZSV_MIN_SCANNER_BUFFSIZE)
        fprintf(stderr, "Increasing --buff-size to minimum %zu\n", need_buff_size);
      else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ifdef`

```

#ifdef ZSV_EXTRAS
#include <time.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ifndef`

```
#elif defined(HAVE_AVX512)
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ignore_header_rows`

```

static void ignore_header_rows(void *ctx) {
  struct zsv_scanner *scanner = ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ignoring`

```
  if (opts->delimiter == '\n' || opts->delimiter == '\r' || opts->delimiter == '"') {
    fprintf(stderr, "warning: ignoring illegal delimiter\n");
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `illegal`

```
  if (opts->delimiter == '\n' || opts->delimiter == '\r' || opts->delimiter == '"') {
    fprintf(stderr, "warning: ignoring illegal delimiter\n");
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `imask`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `immintrin`

```
#else
#include <immintrin.h>
#define VECTOR_BYTES 64
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `impact`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `include`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `includes`

```
    // move prior cell value
    size_t old_cell_len = ch->lengths[i - 1]; // old_cell_len includes delim
    if (old_cell_len) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `including`

```
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t max_rows;      /* max rows to read, including header row(s) ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `incremented`

```
    scanner->opts.row_handler(scanner->opts.ctx);
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to ac...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `incrementing`

```
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to accommodate pull parsing, in which case incrementing...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `initialize`

```
#ifdef ZSV_EXTRAS
      // initialize overwrites
      if (scanner->opts.overwrite.open && !scanner->opts.overwrite.cancel) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `inline`

```

__attribute__((always_inline)) static inline void zsv_clear_cell(struct zsv_scanner *scanner) {
  scanner->quoted = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `input`

```

  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `insert_header_row`

```

  if (opts->insert_header_row)
    scanner->insert_string = opts->insert_header_row;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `insert_string`

```

  const char *insert_string;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `int`

```
#include <ctype.h>
#include <stdint.h> // uint32_t

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `into`

```

  // now: splice the new row into the old row, starting with the last cell
  // e.g. prior row = A1.B1.C1.
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `inttypes`

```
#ifdef ZSV_EXTRAS
#include <inttypes.h>
#include <sqlite3.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)


## J

### `just`

```
        // this is the easy and usual case: no embedded double-quotes
        // just remove surrounding quotes from content
        s++;
```

[↑ Back to docs](zsv_internal_c_docs.md)


## K

### `keep_empty_header_rows`

```
  if (LIKELY(zsv_internal_row_is_blank(scanner) == 0)) {
    scanner->opts.keep_empty_header_rows = 1;
    if (scanner->empty_header_rows) {
```

[↑ Back to docs](zsv_internal_c_docs.md)


## L

### `LIKELY`

```
  // handle quoting
  if (UNLIKELY(scanner->quoted > 0)) {
    if (LIKELY(scanner->quote_close_position + 1 == n)) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `larger`

```
// function should return the number of bytes to process. this may be smaller
// but may not be larger than the original number of bytes, and any data...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `largest`

```

    // first, make sure this row has at least as many cells as the largest prior row
    if (scanner->collate_header) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `last`

```
  zsv_mask_t mask;
  int mask_last_start;
  unsigned char location;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `last_time`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `least`

```

    // first, make sure this row has at least as many cells as the largest prior row
    if (scanner->collate_header) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `len`

```
  } buff;
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `len_plus1`

```
      for (size_t i = 0; i < scanner->collate_header->column_count; i++) {
        size_t len_plus1 = scanner->collate_header->lengths[i];
        sca...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `length`

```
  } buff;
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `lengths`

```
  } buff;
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `load`

```
          scanner->overwrite.ctx = scanner->opts.overwrite.ctx;
          // load the first overwrite
          scanner->overwrite.next(scanner->overw...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `location`

```
  int mask_last_start;
  unsigned char location;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Matt`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Minh`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `macro`

```
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
#else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `make`

```

    // first, make sure this row has at least as many cells as the largest prior row
    if (scanner->collate_header) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `malformed_utf8_replace`

```

  if (scanner->opts.malformed_utf8_replace) {
    if (scanner->opts.malformed_utf8_replace < 0)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `malloc`

```
  if (opts->buffsize && !opts->buff) {
    scanner->buff.buff = malloc(opts->buffsize);
    scanner->free_buff = 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `many`

```

    // first, make sure this row has at least as many cells as the largest prior row
    if (scanner->collate_header) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mask`

```
#define ZSV_NO_AVX
#define zsv_mask_t uint16_t
#define VECTOR_BYTES 16
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mask_last_start`

```
  zsv_mask_t mask;
  int mask_last_start;
  unsigned char location;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mask_total_offset`

```
  int quote;
  size_t mask_total_offset;
  zsv_mask_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mavx2`

```

#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `max`

```
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t max_rows;      /* max rows to read, including header row(s) ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `max_columns`

```
    scanner->opts_orig = *opts;
    if (!scanner->opts.max_columns)
      scanner->opts.max_columns = 1024;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `max_row_size`

```
    opts->malformed_utf8_replace = 0;
  if (opts->buffsize < opts->max_row_size * 2)
    need_buff_size = opts->max_row_size * 2;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `max_rows`

```
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t max_rows;      /* max rows to read, including header row(s) ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `may`

```
// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smaller...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `memchr`

```
  } else if (UNLIKELY(scanner->opts.delimiter != ',')) {
    if (memchr(s, ',', n))
      scanner->quoted = ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `memcpy`

```
    if (c.len) {
      memcpy(new_row + new_row_end - c.len - 1, c.str, c.len);
      new_row[new_row_end - 1] = ' ';
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `memmove`

```
    if (old_cell_len) {
      // need memmove, not memcpy
      memmove(new_row + new_row_end - old_cell_len, new_row + old_row_end - old_cell_len, ol...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `memory`

```
      free(*chp);
      fprintf(stderr, "Out of memory!\n");
      return -1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `memset`

```
           i++)
        memset(&scanner->row.cells[i], 0, sizeof(scanner->row.cells[i]));
      scanner->row.used = scanner->collate_header->column_co...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `minimum`

```
      if (need_buff_size == ZSV_MIN_SCANNER_BUFFSIZE)
        fprintf(stderr, "Increasing --buff-size to minimum %zu\n", need_buff_size);
      else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mm_powers`

```
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 128, 1, 2, 4, 8, 16, 32, 64, 128};
  uint8x16_t mm_powers = vld1q_u8(_powers);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `mode`

```
#define ZSV_MODE_DELIM_PULL 2
  unsigned char mode;
  struct {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `modification`

```
// function should return the number of bytes to process. this may be smaller
// but may not be larger than the original number of bytes, and any data...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `move`

```
#define NEXT_BIT __builtin_ffs
#define movemask_pseudo(x) _mm_movemask_epi8((__m128i)x)
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `movemask`

```
#define NEXT_BIT __builtin_ffs
#define movemask_pseudo(x) _mm_movemask_epi8((__m128i)x)
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `movemask_pseudo`

```
#define NEXT_BIT __builtin_ffs
#define movemask_pseudo(x) _mm_movemask_epi8((__m128i)x)
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `msimd128`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `msse2`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `must`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)


## N

### `NDEBUG`

```
      scanner->abort = scanner->opts.progress.callback(scanner->opts.progress.ctx, scanner->progress.cum_row_count);
#ifndef NDEBUG
    if (scanner->a...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `NEXT_BIT`

```
#define VECTOR_BYTES 16
#define NEXT_BIT __builtin_ffs
#if defined(__AVX__)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `NULL`

```
    free(ch);
    *chp = NULL;
  }
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Note`

```
    scanner->opts.row_handler(scanner->opts.ctx);
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to ac...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ndef`

```
#elif defined(HAVE_AVX512)
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `need`

```
    if (old_cell_len) {
      // need memmove, not memcpy
      memmove(new_row + new_row_end - old_cell_len, new_row + old_row_end - old_cell_len, ol...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `need_buff_size`

```
static int zsv_scanner_init(struct zsv_scanner *scanner, struct zsv_opts *opts) {
  size_t need_buff_size = 0;
  if (opts->malformed_utf8_replace == Z...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `new`

```
  }
  size_t new_row_size = ch->buff.used + this_row_size;
  unsigned char *new_row = realloc(ch->buff.buff, new_row_size);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `new_row`

```
  }
  size_t new_row_size = ch->buff.used + this_row_size;
  unsigned char *new_row = realloc(ch->buff.buff, new_row_size);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `new_row_end`

```

  size_t new_row_end = ch->buff.used + this_row_size;
  size_t old_row_end = ch->buff.used;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `new_row_size`

```
  }
  size_t new_row_size = ch->buff.used + this_row_size;
  unsigned char *new_row = realloc(ch->buff.buff, new_row_size);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `next`

```
  unsigned char c;
  char skip_next_delim;
  int quote;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `no_quotes`

```
    struct zsv_row *row = &scanner->row;
    struct zsv_cell c = {s, n, scanner->opts.no_quotes ? 1 : scanner->quoted, 0};
    row->cells[row->used++]...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `non`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `not`

```

#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `noticeable`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `now`

```
    size_t row_used;
    unsigned char now;
  } pull;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `null`

```
    if (c.len)
      this_row_size += c.len + 1; // +1: terminating null or delim
  }
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `number`

```
    unsigned *offsets; // 0-based position of each cell end. offset[0] = end of first cell
    unsigned count;    // number of offsets
  } fixed;
```

[↑ Back to docs](zsv_internal_c_docs.md)


## O

### `Out`

```
      free(*chp);
      fprintf(stderr, "Out of memory!\n");
      return -1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `odata`

```
struct zsv_overwrite {
  struct zsv_overwrite_data odata;
  void *ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `offset`

```
  int quote;
  size_t mask_total_offset;
  zsv_mask_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `offsets`

```
  struct {
    unsigned *offsets; // 0-based position of each cell end. offset[0] = end of first cell
    unsigned count;    // number of offsets
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `old`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `old_bytes_read`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `old_cell_len`

```
    // move prior cell value
    size_t old_cell_len = ch->lengths[i - 1]; // old_cell_len includes delim
    if (old_cell_len) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `old_row_end`

```
  size_t new_row_end = ch->buff.used + this_row_size;
  size_t old_row_end = ch->buff.used;
  ch->buff.used += this_row_size;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `only`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `open`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `opposed`

```
  provide our own pseudo-movemask, which sets the 1 bit for each corresponding
  non-zero value in the vector (as opposed to real movemask which sets ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `option`

```
        n--;
        // remove dbl-quotes. TO DO: consider adding option to skip this
        for (size_t i = 0; i + 1 < n; i++) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `optional`

```

// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smalle...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `opts`

```
  size_t quote_close_position;
  struct zsv_opts opts;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `opts_orig`

```

  struct zsv_opts opts_orig;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `order`

```
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to accommodate pull parsing, in which case incrementing...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `original`

```
// function should return the number of bytes to process. this may be smaller
// but may not be larger than the original number of bytes, and any data...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `our`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `overflow`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `overflow_row_handler`

```
  struct zsv_scanner *scanner = ctx;
  if (scanner->opts.overflow_row_handler != NULL) {
    if (zsv_cell_count(scanner) > 1 || zsv_get_cell_1(scanner...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `overwrite`

```

struct zsv_overwrite {
  struct zsv_overwrite_data odata;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `overwrites`

```
#ifdef ZSV_EXTRAS
      // initialize overwrites
      if (scanner->opts.overwrite.open && !scanner->opts.overwrite.cancel) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `overwritten`

```
    struct zsv_cell c = parser->overwrite.odata.val;
    c.overwritten = 1;
    return c;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `own`

```
/*
  provide our own pseudo-movemask, which sets the 1 bit for each corresponding
  non-zero value in the vector (as opposed to real movemask which se...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## P

### `PLUS`

```
  } buff;
  size_t *lengths; // length PLUS 1 of each cell
  size_t column_count;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `parse_more`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `parser`

```
  size_t data_row_count; /* 0 = in header row; 1 = first data row */
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `parsing`

```
    // Note: scanner->data_row_count will be incremented AFTER this call
    //       in order to accommodate pull parsing, in which case incrementing...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `partial_row_length`

```
  size_t cum_scanned_length;
  size_t partial_row_length;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `path`

```

// slow path
#if defined(__EMSCRIPTEN__)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `place`

```

  if (scanner->opts.malformed_utf8_replace) {
    if (scanner->opts.malformed_utf8_replace < 0)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `platforms`

```
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
      time_t now =...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `poll`

```
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
      time_t now =...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `position`

```

  size_t quote_close_position;
  struct zsv_opts opts;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `present`

```

#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `prior`

```
  // now: splice the new row into the old row, starting with the last cell
  // e.g. prior row = A1.B1.C1.
  //      this row =  A2.B2.C2.
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `process`

```

// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smalle...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `processed`

```

// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smalle...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `progress`

```
    size_t max_rows;      /* max rows to read, including header row(s) */
  } progress;
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `provide`

```
  struct {
    unsigned char *buff; // provided by caller
    size_t size;         // provided by caller
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `provided`

```
  struct {
    unsigned char *buff; // provided by caller
    size_t size;         // provided by caller
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `pseudo`

```
#define NEXT_BIT __builtin_ffs
#define movemask_pseudo(x) _mm_movemask_epi8((__m128i)x)
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `pull`

```
    unsigned char now;
  } pull;

```

[↑ Back to docs](zsv_internal_c_docs.md)


## Q

### `questions`

```
static inline zsv_mask_t movemask_pseudo(zsv_uc_vector v) {
  // see https://stackoverflow.com/questions/11870910/
  static const uint8_t __attribute_...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `quote`

```
  char skip_next_delim;
  int quote;
  size_t mask_total_offset;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `quote_close_position`

```

  size_t quote_close_position;
  struct zsv_opts opts;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `quoted`

```
  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `quotes`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `quoting`

```
__attribute__((always_inline)) static inline void cell_dl(struct zsv_scanner *scanner, unsigned char *s, size_t n) {
  // handle quoting
  if (UNLIKEL...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## R

### `Ralph`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `read`

```
  size_t bytes_chunk_end;
  size_t bytes_read;
  char delimiter;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `real`

```
  size_t new_row_size = ch->buff.used + this_row_size;
  unsigned char *new_row = realloc(ch->buff.buff, new_row_size);
  if (!new_row) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `realloc`

```
  size_t new_row_size = ch->buff.used + this_row_size;
  unsigned char *new_row = realloc(ch->buff.buff, new_row_size);
  if (!new_row) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `regs`

```

struct zsv_scan_delim_regs {
  size_t i;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `remove`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `requested`

```
#ifndef __AVX512BW__
#error AVX512 requested, but __AVX512BW__ macro not defined
#else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `resulting`

```

  // Get the resulting bytes
  uint16_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `return`

```

/* collate_header_append(): return err */
static int collate_header_append(struct zsv_scanner *scanner, struct collate_header **chp) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `rights`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
 *
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row`

```

struct zsv_row {
  size_t used, allocated, overflow;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row_dl`

```

__attribute__((always_inline)) static inline enum zsv_status row_dl(struct zsv_scanner *scanner) {
  if (VERY_UNLIKELY(scanner->row.overflow)) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row_handler`

```
  }
  if (VERY_LIKELY(scanner->opts.row_handler != NULL)) // TO DO: disallow row_handler to be null; if null, set to dummy
    scanner->opts.row_handl...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row_ix`

```

static int zsv_have_overwrite(zsv_parser parser, size_t row_ix, size_t col_ix) {
  struct zsv_overwrite *overwrite = &parser->overwrite;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row_start`

```

  size_t row_start;
  struct zsv_row row;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `row_used`

```
    size_t bytes_read;
    size_t row_used;
    unsigned char now;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `rows`

```

  size_t empty_header_rows;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `rows_interval`

```
  scanner->progress.cum_row_count++;
  if (VERY_UNLIKELY(scanner->opts.progress.rows_interval &&
                    scanner->progress.cum_row_count %...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `rows_to_ignore`

```
      fprintf(stderr, "Warning: skipped %zu empty header rows; suggest using:\n  --skip-head %zu\n",
              scanner->empty_header_rows, scanner...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## S

### `SIMD`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `save`

```
    // call the user-provided cell() callback on each cell
    unsigned char saved_quoted = scanner->quoted;
    for (size_t i = 0, j = zsv_cell_count...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `saved_quoted`

```
    // call the user-provided cell() callback on each cell
    unsigned char saved_quoted = scanner->quoted;
    for (size_t i = 0, j = zsv_cell_count...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `scanned_length`

```

  size_t scanned_length;
  size_t cum_scanned_length;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `scanner`

```

struct zsv_scanner {
  char last;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `scanner_last`

```
#undef ZSV_SCAN_DELIM
#undef scanner_last

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `seconds_interval`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `see`

```
static inline zsv_mask_t movemask_pseudo(zsv_uc_vector v) {
  // see https://stackoverflow.com/questions/11870910/
  static const uint8_t __attribute_...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `self`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `separately`

```
        // the solution below is a generalized on that will work
        // for the easy and usual case, but by handling separately
        // we avoi...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `set`

```
  int quote;
  size_t mask_total_offset;
  zsv_mask_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `set_callbacks`

```

static void set_callbacks(struct zsv_scanner *scanner);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `sets`

```
  struct {
    unsigned *offsets; // 0-based position of each cell end. offset[0] = end of first cell
    unsigned count;    // number of offsets
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `shift`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `should`

```
// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smaller...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `simd`

```
#if defined(__EMSCRIPTEN__) && defined(__SSE2__)
#include <wasm_simd128.h>
#define movemask_pseudo(x) wasm_i8x16_bitmask(x)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `single`

```
  if (!scanner->opts.header_span) {
    // finished with header; combine all rows into a single row
    set_callbacks(scanner);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `size`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `size_t`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `sizeof`

```
  if (!*chp) {
    if ((*chp = calloc(1, sizeof(struct collate_header))))
      (*chp)->lengths = calloc(scanner->row.allocated, sizeof(*(*chp)->lengt...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `skip`

```
  unsigned char c;
  char skip_next_delim;
  int quote;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `skip_next_delim`

```
  unsigned char c;
  char skip_next_delim;
  int quote;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `skip_to_first_row_w_data`

```

static void skip_to_first_row_w_data(void *ctx) {
  struct zsv_scanner *scanner = ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `skipped`

```
    if (scanner->empty_header_rows) {
      fprintf(stderr, "Warning: skipped %zu empty header rows; suggest using:\n  --skip-head %zu\n",
           ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `slow`

```

// slow path
#if defined(__EMSCRIPTEN__)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `smaller`

```
// optional: set a filter function to filter data before it is processed
// function should return the number of bytes to process. this may be smaller...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `solution`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `splice`

```

  // now: splice the new row into the old row, starting with the last cell
  // e.g. prior row = A1.B1.C1.
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `sqlite3`

```
#include <inttypes.h>
#include <sqlite3.h>

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stackoverflow`

```
static inline zsv_mask_t movemask_pseudo(zsv_uc_vector v) {
  // see https://stackoverflow.com/questions/11870910/
  static const uint8_t __attribute_...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `started`

```
  unsigned char have_cell : 1;
  unsigned char started : 1;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `starting`

```

  // now: splice the new row into the old row, starting with the last cell
  // e.g. prior row = A1.B1.C1.
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stat`

```
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `static`

```
/* collate_header_append(): return err */
static int collate_header_append(struct zsv_scanner *scanner, struct collate_header **chp) {
  if (!*chp) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `status`

```
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stderr`

```
      free(*chp);
      fprintf(stderr, "Out of memory!\n");
      return -1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stdin`

```
#include <ctype.h>
#include <stdint.h> // uint32_t

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stdint`

```
#include <ctype.h>
#include <stdint.h> // uint32_t

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stdio`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `str`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `stream`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `string`

```
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `struct`

```

struct zsv_row {
  size_t used, allocated, overflow;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `suggest`

```
    if (scanner->empty_header_rows) {
      fprintf(stderr, "Warning: skipped %zu empty header rows; suggest using:\n  --skip-head %zu\n",
           ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `supported`

```
    else {
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `sure`

```

    // first, make sure this row has at least as many cells as the largest prior row
    if (scanner->collate_header) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `surrounding`

```
        // this is the easy and usual case: no embedded double-quotes
        // just remove surrounding quotes from content
        s++;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `switch`

```
static enum zsv_status zsv_scan(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  switch (scanner->mode) {
  case ZSV_MODE_FIXE...
```

[↑ Back to docs](zsv_internal_c_docs.md)


## T

### `Tai`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `terminating`

```
    if (c.len)
      this_row_size += c.len + 1; // +1: terminating null or delim
  }
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `than`

```
// function should return the number of bytes to process. this may be smaller
// but may not be larger than the original number of bytes, and any data...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `that`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `the`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `then`

```
  //      new_row =   A1.B1.C1..........
  // starting with last cell in this row, move the old data, then splice new:
  //      new_row =   A1.B1.C1....
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `this`

```
  struct collate_header *ch = *chp;
  size_t this_row_size = 0;
  size_t column_count = zsv_cell_count(scanner);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `this_row_size`

```
  struct collate_header *ch = *chp;
  size_t this_row_size = 0;
  size_t column_count = zsv_cell_count(scanner);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `time`

```
#ifdef ZSV_EXTRAS
#include <time.h>
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `time_t`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `timer_create`

```
    else {
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `tmp`

```
static inline zsv_mask_t movemask_pseudo(zsv_uc_vector v) {
  zsv_mask_t mask = 0, tmp = 1;
  for (size_t i = 0; i < sizeof(zsv_uc_vector); i++) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `to`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `too`

```
    //       in order to accommodate pull parsing, in which case incrementing here
    //       would be too early
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `total`

```
  int quote;
  size_t mask_total_offset;
  zsv_mask_t mask;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `typedef`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)


## U

### `UNLIKELY`

```
  // handle quoting
  if (UNLIKELY(scanner->quoted > 0)) {
    if (LIKELY(scanner->quote_close_position + 1 == n)) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint16_t`

```
#define ZSV_NO_AVX
#define zsv_mask_t uint16_t
#define VECTOR_BYTES 16
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint32_t`

```
#include <ctype.h>
#include <stdint.h> // uint32_t

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint64_t`

```
#define VECTOR_BYTES 64
#define zsv_mask_t uint64_t
#define movemask_pseudo(x) _mm512_movepi8_mask((__m512i)x)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint64x2_t`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint8_t`

```
  // see https://stackoverflow.com/questions/11870910/
  static const uint8_t __attribute__((aligned(16)))
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 12...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `uint8x16_t`

```
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 128, 1, 2, 4, 8, 16, 32, 64, 128};
  uint8x16_t mm_powers = vld1q_u8(_powers);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `undef`

```
#ifdef ZSV_SUPPORT_PULL_PARSER
#undef ZSV_SUPPORT_PULL_PARSER
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `union`

```
  struct {
    union {
      struct zsv_scan_delim_regs delim;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `unsigned`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `upon`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `upstream`

```
#warning                                                                                                               \
  "Compiling with emscripten,...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `use`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `used`

```
struct zsv_row {
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `user`

```
  if (UNLIKELY(scanner->opts.cell_handler != NULL)) {
    // call the user-provided cell() callback on each cell
    unsigned char saved_quoted = scan...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `using`

```
    else {
      // using timer_create() would be better, but is not currently supported on
      // all platforms, so the fallback is to poll
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `usual`

```
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is the easy and usual case: no embedded double-quotes
        ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `utf8`

```

#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `utils`

```

#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)


## V

### `VECTOR_BYTES`

```
#define zsv_mask_t uint16_t
#define VECTOR_BYTES 16
#define NEXT_BIT __builtin_ffs
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `VERY_LIKELY`

```
    scanner->opts.cell_handler(scanner->opts.ctx, s, n);
  if (VERY_LIKELY(scanner->row.used < scanner->row.allocated)) {
    struct zsv_row *row = &s...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `VERY_UNLIKELY`

```
__attribute__((always_inline)) static inline enum zsv_status row_dl(struct zsv_scanner *scanner) {
  if (VERY_UNLIKELY(scanner->row.overflow)) {
    f...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `val`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `value`

```
    struct zsv_cell c = zsv_get_cell_1(scanner, i - 1);
    // copy new row's cell value to end
    if (c.len) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vandq_u8`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vector`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vector_delim`

```

#include "vector_delim.c"

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vector_size`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vld1q_u8`

```
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 128, 1, 2, 4, 8, 16, 32, 64, 128};
  uint8x16_t mm_powers = vld1q_u8(_powers);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `void`

```
  struct zsv_overwrite_data odata;
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vpaddlq_u16`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vpaddlq_u32`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vpaddlq_u8`

```
  // compute the mask from the input
  uint64x2_t imask = vpaddlq_u32(vpaddlq_u16(vpaddlq_u8(vandq_u8(v, mm_powers))));

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `vst1q_lane_u8`

```
  uint16_t mask;
  vst1q_lane_u8((uint8_t *)&mask + 0, (uint8x16_t)imask, 0);
  vst1q_lane_u8((uint8_t *)&mask + 1, (uint8x16_t)imask, 8);
```

[↑ Back to docs](zsv_internal_c_docs.md)


## W

### `Warning`

```
  if (VERY_UNLIKELY(scanner->row.overflow)) {
    fprintf(stderr, "Warning: number of columns (%zu) exceeds row max (%zu)\n",
            scanner->row...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `Wong`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood (self), Matt Wong (Guarnerix Inc dba Liquidaty)
 * All rights reserved
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `waiting_for_end`

```

  unsigned char waiting_for_end : 1;
  unsigned char checked_bom : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `warning`

```
#if defined(__EMSCRIPTEN__)
#warning                                                                                                               \
 ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `was`

```
      if (scanner->quote_close_position) {
        // the first char was a quote, and we have content after the closing quote
        // the solution ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `wasm`

```
#if defined(__EMSCRIPTEN__) && defined(__SSE2__)
#include <wasm_simd128.h>
#define movemask_pseudo(x) wasm_i8x16_bitmask(x)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `wasm_i8x16_bitmask`

```
#include <wasm_simd128.h>
#define movemask_pseudo(x) wasm_i8x16_bitmask(x)

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `wasm_simd128`

```
#if defined(__EMSCRIPTEN__) && defined(__SSE2__)
#include <wasm_simd128.h>
#define movemask_pseudo(x) wasm_i8x16_bitmask(x)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `which`

```
    size_t cum_row_count; /* total number of rows read */
    time_t last_time;     /* last time from which to check seconds_interval */
    size_t ma...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `while`

```
  struct zsv_overwrite *overwrite = &parser->overwrite;
  while (overwrite->odata.have && overwrite->odata.row_ix < row_ix)
    overwrite->next(overwr...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `will`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `with`

```

  // now: splice the new row into the old row, starting with the last cell
  // e.g. prior row = A1.B1.C1.
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `without`

```

// always_inline has a noticeable impact. do not remove without benchmarking!
__attribute__((always_inline)) static inline void cell_dl(struct zsv_sc...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `work`

```
        // the first char was a quote, and we have content after the closing quote
        // the solution below is a generalized on that will work
  ...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `would`

```
    //       in order to accommodate pull parsing, in which case incrementing here
    //       would be too early
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](zsv_internal_c_docs.md)


## X

### `xbb`

```

#define ZSV_BOM "\xef\xbb\xbf"

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `xbf`

```

#define ZSV_BOM "\xef\xbb\xbf"

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `xef`

```

#define ZSV_BOM "\xef\xbb\xbf"

```

[↑ Back to docs](zsv_internal_c_docs.md)


## Z

### `ZSV`

```

#ifdef ZSV_EXTRAS
#include <time.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_BOM`

```

#define ZSV_BOM "\xef\xbb\xbf"

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_DEFAULT_SCANNER_BUFFSIZE`

```
  if (opts->buffsize == 0)
    opts->buffsize = ZSV_DEFAULT_SCANNER_BUFFSIZE;
  else if (opts->buffsize < ZSV_MIN_SCANNER_BUFFSIZE)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_EXTRAS`

```

#ifdef ZSV_EXTRAS
#include <time.h>
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_MALFORMED_UTF8_DO_NOT_REPLACE`

```
  size_t need_buff_size = 0;
  if (opts->malformed_utf8_replace == ZSV_MALFORMED_UTF8_DO_NOT_REPLACE)
    opts->malformed_utf8_replace = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_MIN_SCANNER_BUFFSIZE`

```

  if (need_buff_size < ZSV_MIN_SCANNER_BUFFSIZE)
    need_buff_size = ZSV_MIN_SCANNER_BUFFSIZE;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_MODE_DELIM`

```

#define ZSV_MODE_DELIM 0
#define ZSV_MODE_FIXED 1
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_MODE_DELIM_PULL`

```
#define ZSV_MODE_FIXED 1
#define ZSV_MODE_DELIM_PULL 2
  unsigned char mode;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_MODE_FIXED`

```
#define ZSV_MODE_DELIM 0
#define ZSV_MODE_FIXED 1
#define ZSV_MODE_DELIM_PULL 2
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_NO_AVX`

```
#if !defined(__AVX2__) // -mavx2 compiler flag not present
#define ZSV_NO_AVX
#define zsv_mask_t uint16_t
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_PARSER_QUOTE_EMBEDDED`

```
    if (LIKELY(scanner->quote_close_position + 1 == n)) {
      if (LIKELY((scanner->quoted & ZSV_PARSER_QUOTE_EMBEDDED) == 0)) {
        // this is t...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_PARSER_QUOTE_NEEDED`

```
    if (memchr(s, ',', n))
      scanner->quoted = ZSV_PARSER_QUOTE_NEEDED;
  }
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_PARSER_QUOTE_XXX`

```
  size_t cell_start;
  unsigned char quoted : 7; // bitfield of ZSV_PARSER_QUOTE_XXX flags
  unsigned char buffer_exceeded : 1;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_SCAN_DELIM`

```
#endif
#define ZSV_SCAN_DELIM zsv_scan_delim
#include "zsv_scan_delim.c"
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `ZSV_SUPPORT_PULL_PARSER`

```

#ifdef ZSV_SUPPORT_PULL_PARSER
#undef ZSV_SUPPORT_PULL_PARSER
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zero`

```
  size_t buffer_end;
  size_t old_bytes_read; // only non-zero if we must shift upon next parse_more()

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_c_vector`

```

typedef char zsv_c_vector __attribute__((vector_size(VECTOR_BYTES)));
#define movemask_pseudo(x) __builtin_ia32_pmovmskb128((zsv_c_vector)x)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_cell`

```
  size_t used, allocated, overflow;
  struct zsv_cell *cells;
};
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_cell_count`

```
  size_t this_row_size = 0;
  size_t column_count = zsv_cell_count(scanner);
  for (size_t i = 0, j = column_count; i < j; i++) {
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_clear_cell`

```

__attribute__((always_inline)) static inline void zsv_clear_cell(struct zsv_scanner *scanner) {
  scanner->quoted = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_generic_read`

```
  if (!opts->read) {
    scanner->read = (zsv_generic_read)fread;
    if (!opts->stream)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_get_cell_1`

```

extern struct zsv_cell zsv_get_cell_1(zsv_parser parser, size_t ix);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_get_cell_with_overwrite`

```
    if (scanner->overwrite.odata.have)
      scanner->get_cell = zsv_get_cell_with_overwrite;
    else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_have_overwrite`

```

static int zsv_have_overwrite(zsv_parser parser, size_t row_ix, size_t col_ix) {
  struct zsv_overwrite *overwrite = &parser->overwrite;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_internal_row_is_blank`

```

static char zsv_internal_row_is_blank(zsv_parser parser) {
  for (unsigned int i = 0; i < parser->row.used; i++)
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_mask_t`

```
#define ZSV_NO_AVX
#define zsv_mask_t uint16_t
#define VECTOR_BYTES 16
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_opts`

```
  size_t quote_close_position;
  struct zsv_opts opts;

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_overwrite`

```

struct zsv_overwrite {
  struct zsv_overwrite_data odata;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_overwrite_data`

```
struct zsv_overwrite {
  struct zsv_overwrite_data odata;
  void *ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_parser`

```
  size_t data_row_count; /* 0 = in header row; 1 = first data row */
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);

```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_row`

```

struct zsv_row {
  size_t used, allocated, overflow;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan`

```

struct zsv_scan_delim_regs {
  size_t i;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan_delim`

```

struct zsv_scan_delim_regs {
  size_t i;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan_delim_pull`

```
#define ZSV_SUPPORT_PULL_PARSER 1
#define ZSV_SCAN_DELIM zsv_scan_delim_pull
#include "zsv_scan_delim.c"
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan_delim_regs`

```

struct zsv_scan_delim_regs {
  size_t i;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan_fixed`

```

struct zsv_scan_fixed_regs {
  char xx; // to do
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scan_fixed_regs`

```

struct zsv_scan_fixed_regs {
  char xx; // to do
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scanner`

```

struct zsv_scanner {
  char last;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_scanner_init`

```

static int zsv_scanner_init(struct zsv_scanner *scanner, struct zsv_opts *opts) {
  size_t need_buff_size = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_set_scan_filter`

```
// must be done in-place to *buff
enum zsv_status zsv_set_scan_filter(struct zsv_scanner *scanner,
                                    size_t (*filter...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_status`

```
  void *ctx;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_status_cancelled`

```
  if (VERY_UNLIKELY(scanner->abort))
    return zsv_status_cancelled;
  scanner->have_cell = 0;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_status_max_rows_read`

```
      scanner->row.used = 0;
      return zsv_status_max_rows_read;
    }
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_status_ok`

```
  scanner->row.used = 0;
  return zsv_status_ok;
}
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_status_row`

```
  case ZSV_MODE_DELIM_PULL:
    // return zsv_status_row or zsv_status_ok (next call to parse_more)
    return zsv_scan_delim_pull(scanner, buff, byte...
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_strencode`

```
    if (scanner->opts.malformed_utf8_replace < 0)
      n = zsv_strencode(s, n, 0, NULL, NULL);
    else
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_throwaway_row`

```

static void zsv_throwaway_row(void *ctx) {
  struct zsv_scanner *scanner = ctx;
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `zsv_uc_vector`

```

typedef unsigned char zsv_uc_vector __attribute__((vector_size(VECTOR_BYTES)));

```

[↑ Back to docs](zsv_internal_c_docs.md)


## _

### `_mm256_movemask_epi8`

```
#define zsv_mask_t uint32_t
#define movemask_pseudo(x) _mm256_movemask_epi8((__m256i)x)
#define NEXT_BIT __builtin_ffs
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `_mm512_movepi8_mask`

```
#define zsv_mask_t uint64_t
#define movemask_pseudo(x) _mm512_movepi8_mask((__m512i)x)
#define NEXT_BIT __builtin_ffsl
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `_mm_movemask_epi8`

```
#define NEXT_BIT __builtin_ffs
#define movemask_pseudo(x) _mm_movemask_epi8((__m128i)x)
#endif
```

[↑ Back to docs](zsv_internal_c_docs.md)

### `_powers`

```
  static const uint8_t __attribute__((aligned(16)))
  _powers[16] = {1, 2, 4, 8, 16, 32, 64, 128, 1, 2, 4, 8, 16, 32, 64, 128};
  uint8x16_t mm_powers...
```

[↑ Back to docs](zsv_internal_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
