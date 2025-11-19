# Keywords Index: zsv_scan_fixed.c

**Source:** `third_party/zsv/src/zsv_scan_fixed.c`
**Total Keywords:** 122

---


## A

### `abort`

```
  scanner->row.used = 0;
  return scanner->abort;
}
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `all`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `and`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `any`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `are`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `available`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## B

### `before`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `break`

```
      if (UNLIKELY(mask == 0))
        break;
    }
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `buff`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `buffer_end`

```

  scanner->buffer_end = bytes_read;
  for (size_t i = scanner->partial_row_length;; i++) {
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `bytes`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `bytes_chunk_end`

```
  unsigned char c;
  size_t bytes_chunk_end = bytes_read >= sizeof(zsv_uc_vector) ? bytes_read - sizeof(zsv_uc_vector) + 1 : 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `bytes_read`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## C

### `call`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cell`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
  siz...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cell_end`

```
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
    size_t cell_end = row_start + (scanner->fixed.offsets[i] > row_length ? row_length : scann...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cell_handler`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cell_length`

```
    size_t cell_end = row_start + (scanner->fixed.offsets[i] > row_length ? row_length : scanner->fixed.offsets[i]);
    size_t cell_length = cell_end...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cell_start`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
  siz...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cells`

```
    struct zsv_cell c = {s, cell_length, 1, 0};
    scanner->row.cells[scanner->row.used++] = c;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `char`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `clear_lowest_bit`

```
    i = mask_last_start + next_offset - 1;
    mask = clear_lowest_bit(mask);

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `count`

```
  size_t row_length = row_end - row_start;
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
    size_t cell_end = row_start + (scanner->fixed.o...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `cr_v`

```
  memset(&nl_v, '\n', sizeof(zsv_uc_vector));
  zsv_uc_vector cr_v;
  memset(&cr_v, '\r', sizeof(zsv_uc_vector));
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `ctx`

```
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s, cell_length);
    struct zsv_cell c = {s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## D

### `delim`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `dl_v`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `doing`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## E

### `else`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `end`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `entirety`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `enum`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `eof`

```
  unsigned char c;
  size_t bytes_chunk_end = bytes_read >= sizeof(zsv_uc_vector) ? bytes_read - sizeof(zsv_uc_vector) + 1 : 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## F

### `far`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `few`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `fixed`

```
  size_t row_length = row_end - row_start;
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
    size_t cell_end = row_start + (scanner->fixed.o...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `for`

```
  size_t row_length = row_end - row_start;
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
    size_t cell_end = row_start + (scanner->fixed.o...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `from`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## G

### `get`

```
      if (LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(buff +...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `going`

```
      if (LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(buff +...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## H

### `have`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `however`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## I

### `ignore`

```
    if (LIKELY(c == '\n')) {
      if (scanner_last == '\r') { // ignore; we are outside a cell and last char was rowend
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `inline`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `input`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `int`

```
  zsv_mask_t mask = 0;
  int mask_last_start = 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `intentionally`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## J

### `just`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## K

### `keep`

```
      if (LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(buff +...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## L

### `LIKELY`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `last`

```
  zsv_mask_t mask = 0;
  int mask_last_start = 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `leave`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `left`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## M

### `manually`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `mask`

```
  memset(&qt_v, 0, sizeof(zsv_uc_vector));
  size_t mask_total_offset = 0;
  zsv_mask_t mask = 0;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `mask_last_start`

```
  zsv_mask_t mask = 0;
  int mask_last_start = 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `mask_total_offset`

```
  memset(&qt_v, 0, sizeof(zsv_uc_vector));
  size_t mask_total_offset = 0;
  zsv_mask_t mask = 0;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `memset`

```
  zsv_uc_vector dl_v;
  memset(&dl_v, 0, sizeof(zsv_uc_vector));
  zsv_uc_vector nl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## N

### `NULL`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `need`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `next`

```

    size_t next_offset = __builtin_ffs(mask);
    i = mask_last_start + next_offset - 1;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `next_offset`

```

    size_t next_offset = __builtin_ffs(mask);
    i = mask_last_start + next_offset - 1;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `nl_v`

```
  memset(&dl_v, 0, sizeof(zsv_uc_vector));
  zsv_uc_vector nl_v;
  memset(&nl_v, '\n', sizeof(zsv_uc_vector));
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## O

### `offsets`

```
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
    size_t cell_end = row_start + (scanner->fixed.offsets[i] > row_length ? row_length : scann...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `old_bytes_read`

```
  // of all rows parsed thus far are still available until that next call
  scanner->old_bytes_read = bytes_read;
  return zsv_status_ok;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `only`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `opts`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `our`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `outside`

```
    if (LIKELY(c == '\n')) {
      if (scanner_last == '\r') { // ignore; we are outside a cell and last char was rowend
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## P

### `parse`

```
          i += mask_total_offset;
      } else { // we only have a few bytes left, so manually parse
        for (unsigned i2 = i; i2 < bytes_read; i2...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `parse_more`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `parsed`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `partial`

```
static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_leng...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `partial_row_length`

```
static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_leng...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## Q

### `qt_v`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## R

### `read`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `refrain`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `remaining`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `return`

```
  scanner->row.used = 0;
  return scanner->abort;
}
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `reuse`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row_end`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row_fx`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row_handler`

```
  }
  if (VERY_LIKELY(scanner->opts.row_handler != NULL))
    scanner->opts.row_handler(scanner->opts.ctx);
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row_length`

```
  size_t cell_start = row_start;
  size_t row_length = row_end - row_start;
  for (unsigned i = 0; i < scanner->fixed.count; i++) {
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `row_start`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `rowend`

```
    if (LIKELY(c == '\n')) {
      if (scanner_last == '\r') { // ignore; we are outside a cell and last char was rowend
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `rows`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## S

### `save`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `scanned_length`

```
        // this is a row end
        scanner->scanned_length = i;
        if (VERY_UNLIKELY(row_fx(scanner, buff, scanner->row_start, i)))
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `scanner`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `scanner_last`

```
    if (LIKELY(c == '\n')) {
      if (scanner_last == '\r') { // ignore; we are outside a cell and last char was rowend
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `shift`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `size_t`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `sizeof`

```
  unsigned char c;
  size_t bytes_chunk_end = bytes_read >= sizeof(zsv_uc_vector) ? bytes_read - sizeof(zsv_uc_vector) + 1 : 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `static`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `still`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `strchr`

```
        for (unsigned i2 = i; i2 < bytes_read; i2++)
          if (strchr("\n\r", buff[i2]))
            mask += 1 << (i2 - i);
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `struct`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## T

### `that`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `the`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `them`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `this`

```
      } else {
        // this is a row end
        scanner->scanned_length = i;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `thus`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## U

### `UNLIKELY`

```
    unsigned char *s = buff + cell_start;
    if (UNLIKELY(scanner->opts.cell_handler != NULL))
      scanner->opts.cell_handler(scanner->opts.ctx, s,...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `unsigned`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `until`

```
      if (LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(buff +...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `unused`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `used`

```
    struct zsv_cell c = {s, cell_length, 1, 0};
    scanner->row.cells[scanner->row.used++] = c;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## V

### `VERY_LIKELY`

```
  }
  if (VERY_LIKELY(scanner->opts.row_handler != NULL))
    scanner->opts.row_handler(scanner->opts.ctx);
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `VERY_UNLIKELY`

```
        scanner->scanned_length = i;
        if (VERY_UNLIKELY(row_fx(scanner, buff, scanner->row_start, i)))
          return zsv_status_cancelled; /...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `vec_delims`

```

  // dl_v and qt_v are unused, we just leave them to reuse vec_delims()
  zsv_uc_vector dl_v;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## W

### `was`

```
    if (LIKELY(c == '\n')) {
      if (scanner_last == '\r') { // ignore; we are outside a cell and last char was rowend
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `will`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


## Z

### `zsv_cell`

```
      scanner->opts.cell_handler(scanner->opts.ctx, s, cell_length);
    struct zsv_cell c = {s, cell_length, 1, 0};
    scanner->row.cells[scanner->r...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_mask_t`

```
  size_t mask_total_offset = 0;
  zsv_mask_t mask = 0;
  int mask_last_start = 0;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_scan_fixed`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_scanner`

```
static inline char row_fx(struct zsv_scanner *scanner, unsigned char *buff, size_t row_start, size_t row_end) {
  size_t cell_start = row_start;
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_status`

```

static enum zsv_status zsv_scan_fixed(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  bytes_read += scanner->partial_row_len...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_status_cancelled`

```
        if (VERY_UNLIKELY(row_fx(scanner, buff, scanner->row_start, i)))
          return zsv_status_cancelled; // abort
        scanner->row_start = ...
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_status_ok`

```
  scanner->old_bytes_read = bytes_read;
  return zsv_status_ok;
}
```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)

### `zsv_uc_vector`

```
  unsigned char c;
  size_t bytes_chunk_end = bytes_read >= sizeof(zsv_uc_vector) ? bytes_read - sizeof(zsv_uc_vector) + 1 : 0;

```

[↑ Back to docs](zsv_scan_fixed_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
