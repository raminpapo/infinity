# Keywords Index: zsv_scan_delim.c

**Source:** `third_party/zsv/src/zsv_scan_delim.c`
**Total Keywords:** 194

---


## A

### `all`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `also`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `and`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `another`

```
    // a quoted cell, and we are waiting to find out whether it is followed by
    // another dbl-quote e.g. if the end of the last chunk is |, we had...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `any`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `are`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ascii`

```
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';  // ascii code 34
  memset(&v.dl, delimiter, s...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `available`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `away`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## B

### `before`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `break`

```
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly our buffer end
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `buff`

```
    scanner->pull.regs->delim.location = loc;                                                                          \
    scanner->pull.buff = buff...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `buffer`

```
  mask = 0;
  scanner->buffer_end = bytes_read;
  for (; i < bytes_read; i++) {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `buffer_end`

```
  mask = 0;
  scanner->buffer_end = bytes_read;
  for (; i < bytes_read; i++) {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `buffer_exceeded`

```
    } else if (LIKELY(c == quote)) {
      if (i == scanner->cell_start && !scanner->buffer_exceeded) {
        scanner->quoted = ZSV_PARSER_QUOTE_UNC...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `but`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `bytes_chunk_end`

```
    zsv_internal_save_reg(i);                                                                                          \
    zsv_internal_save_reg(byt...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `bytes_read`

```
    scanner->pull.buff = buff;                                                                                         \
    scanner->pull.bytes_read ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## C

### `call`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `case`

```
    c = buff[i];
    if (LIKELY(c == delimiter)) { // case ',':
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cell`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cell_and_row_dl`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cell_dl`

```
        scanner->scanned_length = i;
        cell_dl(scanner, buff + scanner->cell_start, i - scanner->cell_start);
        scanner->cell_start = i + ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cell_length`

```
      } else {
        // cell_length > 0 and cell did not start w quote, so
        // we have a quote in middle of an unquoted cell
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cell_start`

```
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
      scanner->quote_close_position = i - scanner->cell_start - 1;
    } else {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `char`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `chunk`

```
    zsv_internal_save_reg(i);                                                                                          \
    zsv_internal_save_reg(byt...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `clear_lowest_bit`

```
      i = mask_last_start + next_offset - 1;
      mask = clear_lowest_bit(mask);
      if (VERY_UNLIKELY(skip_next_delim)) {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `closed`

```
      } else if (scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) {
        // the cell started with a quote that is not yet closed
        if (VERY_LIKEL...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `closing`

```
          if (LIKELY(buff[i + 1] != quote)) {
            // buff[i] is the closing quote (not an escaped quote)
            scanner->quoted |= ZSV_PA...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `code`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `consolidate`

```

    // to do: consolidate csv and tsv/scanner->delimiter parsers
    c = buff[i];
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `content`

```
        c = 0;
        continue; // this char is not part of the cell content
      } else
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `continue`

```
        skip_next_delim = 0;
        continue;
      }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `csv`

```

    // to do: consolidate csv and tsv/scanner->delimiter parsers
    c = buff[i];
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `cursor`

```
            // e.g. cell content is: "this "" is a dbl quote"
            //           cursor is here => ^
            // include in cell content and ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## D

### `data_row_count`

```
        scanner->row_start = i + 1;
        scanner->data_row_count++;
        continue; // this char is not part of the cell content
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `dbl`

```
    // a quoted cell, and we are waiting to find out whether it is followed by
    // another dbl-quote e.g. if the end of the last chunk is |, we had...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `define`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `delim`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `delimiter`

```
    zsv_internal_save_reg(bytes_read);                                                                                 \
    zsv_internal_save_reg(del...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `did`

```
            // where content follows the closing quote e.g. cell content is:
            //  "this-cell"-did-not-need-quotes
            if (LIKELY(sc...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `doing`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `don`

```
            //           cursor is here => ^
            // include in cell content and don't further process
            scanner->quoted |= ZSV_PARSE...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## E

### `edge`

```

            // keep track of closing quote position to handle the edge case
            // where content follows the closing quote e.g. cell content ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `else`

```
      scanner->quote_close_position = i - scanner->cell_start - 1;
    } else {
      scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `end`

```
    zsv_internal_save_reg(i);                                                                                          \
    zsv_internal_save_reg(byt...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ended`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `endif`

```
  } while (0)
#endif

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `entirety`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `enum`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `eof`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `escape`

```
      } else
        // we are inside an open quote, which is needed to escape this char
        scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `escaped`

```
          if (LIKELY(buff[i + 1] != quote)) {
            // buff[i] is the closing quote (not an escaped quote)
            scanner->quoted |= ZSV_PA...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `exactly`

```
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly our buffer end
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `execution`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## F

### `far`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `find`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `followed`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `follows`

```
            // keep track of closing quote position to handle the edge case
            // where content follows the closing quote e.g. cell content i...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `for`

```
  scanner->buffer_end = bytes_read;
  for (; i < bytes_read; i++) {
    if (UNLIKELY(mask == 0)) {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `from`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `function`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `further`

```
            //           cursor is here => ^
            // include in cell content and don't further process
            scanner->quoted |= ZSV_PARSE...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## G

### `get`

```
      if (VERY_LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(b...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `going`

```
      if (VERY_LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(b...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `goto`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## H

### `had`

```
    // a quoted cell, and we are waiting to find out whether it is followed by
    // another dbl-quote e.g. if the end of the last chunk is |, we had...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `handle`

```

            // keep track of closing quote position to handle the edge case
            // where content follows the closing quote e.g. cell content ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `have`

```
        // cell_length > 0 and cell did not start w quote, so
        // we have a quote in middle of an unquoted cell
        // process as a normal ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `hel`

```
    // another dbl-quote e.g. if the end of the last chunk is |, we had:
    //   ...,"hel"|"o"
    //   ...,"hel"|,...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `here`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `however`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## I

### `ifdef`

```
#ifdef ZSV_SUPPORT_PULL_PARSER

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ignore`

```
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
        if (scanner_last == '\r') { // ignore; we are outside a cell and last char was...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `include`

```
            //           cursor is here => ^
            // include in cell content and don't further process
            scanner->quoted |= ZSV_PARSE...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `input`

```
          }
        } else // we are at the end of this input chunk
          scanner->quoted |= ZSV_PARSER_QUOTE_PENDING;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `inside`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `int`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `intentionally`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `into`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## K

### `keep`

```
      if (VERY_LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(b...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## L

### `LIKELY`

```
  for (; i < bytes_read; i++) {
    if (UNLIKELY(mask == 0)) {
      mask_last_start = i;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `last`

```
    zsv_internal_save_reg(mask);                                                                                       \
    zsv_internal_save_reg(mas...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `loc`

```
#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                  ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `locate`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `location`

```
  do {                                                                                                                 \
    scanner->pull.regs->delim...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `lone`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## M

### `mask`

```
    zsv_internal_save_reg(quote);                                                                                      \
    zsv_internal_save_reg(mas...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `mask_last_start`

```
    zsv_internal_save_reg(mask);                                                                                       \
    zsv_internal_save_reg(mas...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `mask_total_offset`

```
    zsv_internal_save_reg(quote);                                                                                      \
    zsv_internal_save_reg(mas...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `memset`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `middle`

```
        // cell_length > 0 and cell did not start w quote, so
        // we have a quote in middle of an unquoted cell
        // process as a normal ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `move`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## N

### `NEXT_BIT`

```
    if (VERY_LIKELY(mask)) {
      size_t next_offset = NEXT_BIT(mask);
      i = mask_last_start + next_offset - 1;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `need`

```
      } else
        // we are inside an open quote, which is needed to escape this char
        scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `needed`

```
      } else
        // we are inside an open quote, which is needed to escape this char
        scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `next`

```
    zsv_internal_save_reg(c);                                                                                          \
    zsv_internal_save_reg(ski...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `next_offset`

```
    if (VERY_LIKELY(mask)) {
      size_t next_offset = NEXT_BIT(mask);
      i = mask_last_start + next_offset - 1;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `no_quotes`

```
    memset(&v.cr, '\r', sizeof(zsv_uc_vector));                                                                        \
    memset(&v.qt, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `normal`

```
        // we have a quote in middle of an unquoted cell
        // process as a normal char
        scanner->quoted |= ZSV_PARSER_QUOTE_EMBEDDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `not`

```
    // a quoted cell, and we are waiting to find out whether it is followed by
    // another dbl-quote e.g. if the end of the last chunk is |, we had...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `now`

```
#ifdef ZSV_SUPPORT_PULL_PARSER
        if (scanner->pull.now) {
          scanner->pull.now = 0;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## O

### `old_bytes_read`

```
  // of all rows parsed thus far are still available until that next call
  scanner->old_bytes_read = bytes_read;

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `one`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `open`

```
      } else
        // we are inside an open quote, which is needed to escape this char
        scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `opts`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `our`

```
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly our buffer end
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `out`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `outside`

```
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
        if (scanner_last == '\r') { // ignore; we are outside a cell and last char was...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## P

### `parse_more`

```
  // before we read next from our input. however, we intentionally refrain
  // from doing this until the next parse_more() call, so that the entirety...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `parsed`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `parsers`

```

    // to do: consolidate csv and tsv/scanner->delimiter parsers
    c = buff[i];
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `part`

```
#endif
  bytes_read += scanner->partial_row_length;
  i = scanner->partial_row_length;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `partial`

```
#endif
  bytes_read += scanner->partial_row_length;
  i = scanner->partial_row_length;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `partial_row_length`

```
#endif
  bytes_read += scanner->partial_row_length;
  i = scanner->partial_row_length;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `position`

```
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
      scanner->quote_close_position = i - scanner->cell_start - 1;
    } else {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `process`

```
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly our buffer end
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `processing`

```
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly our buffer end
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `pull`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## Q

### `quote`

```
    zsv_internal_save_reg(skip_next_delim);                                                                            \
    zsv_internal_save_reg(quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `quote_close_position`

```
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
      scanner->quote_close_position = i - scanner->cell_start - 1;
    } else {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `quoted`

```

  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `quotes`

```
    memset(&v.cr, '\r', sizeof(zsv_uc_vector));                                                                        \
    memset(&v.qt, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## R

### `read`

```
    scanner->pull.buff = buff;                                                                                         \
    scanner->pull.bytes_read ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `refrain`

```
  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
  //...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `regs`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `remaining`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `return`

```
        if (VERY_UNLIKELY(stat))
          return stat;
#ifdef ZSV_SUPPORT_PULL_PARSER
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `row`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `row_start`

```
        scanner->cell_start = i + 1;
        scanner->row_start = i + 1;
        scanner->data_row_count++;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `row_used`

```
          scanner->pull.now = 0;
          scanner->row.used = scanner->pull.row_used;
          zsv_internal_save_regs(1);
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `rowend`

```
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
        if (scanner_last == '\r') { // ignore; we are outside a cell and last char was...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `rows`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## S

### `save`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `scanned_length`

```
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
        scanner->scanned_length = i;
        cell_dl(scanner, buff + scanner->cell_sta...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `scanner`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `scanner_last`

```

#define scanner_last (i ? buff[i - 1] : scanner->last)

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `shift`

```

  // save bytes_read-- we will need to shift any remaining partial row
  // before we read next from our input. however, we intentionally refrain
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `size_t`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `sizeof`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `skip_next_delim`

```
    zsv_internal_save_reg(c);                                                                                          \
    zsv_internal_save_reg(ski...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `stack`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `start`

```
    zsv_internal_save_reg(mask);                                                                                       \
    zsv_internal_save_reg(mas...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `started`

```
      } else if (scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) {
        // the cell started with a quote that is not yet closed
        if (VERY_LIKEL...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `stat`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `static`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `still`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `struct`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## T

### `that`

```
      } else if (scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) {
        // the cell started with a quote that is not yet closed
        if (VERY_LIKEL...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `the`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `then`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `this`

```
        c = 0;
        continue; // this char is not part of the cell content
      } else
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `thus`

```
  // from doing this until the next parse_more() call, so that the entirety
  // of all rows parsed thus far are still available until that next call
...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `time`

```

  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `track`

```

            // keep track of closing quote position to handle the edge case
            // where content follows the closing quote e.g. cell content ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `tsv`

```

    // to do: consolidate csv and tsv/scanner->delimiter parsers
    c = buff[i];
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## U

### `UNLIKELY`

```
  for (; i < bytes_read; i++) {
    if (UNLIKELY(mask == 0)) {
      mask_last_start = i;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `unquoted`

```
        // cell_length > 0 and cell did not start w quote, so
        // we have a quote in middle of an unquoted cell
        // process as a normal ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `unsigned`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `until`

```
      if (VERY_LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(b...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `used`

```
          scanner->pull.now = 0;
          scanner->row.used = scanner->pull.row_used;
          zsv_internal_save_regs(1);
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## V

### `VERY_LIKELY`

```
      mask_last_start = i;
      if (VERY_LIKELY(i < bytes_chunk_end)) {
        // keep going until we get a delim or we are at the eof
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `VERY_UNLIKELY`

```
          i += mask_total_offset;
          if (VERY_UNLIKELY(mask == 0 && i == bytes_read))
            break; // vector processing ended on exactly ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `vec_delims`

```
        // keep going until we get a delim or we are at the eof
        mask_total_offset = vec_delims(buff + i, bytes_read - i, &v.dl, &v.nl, &v.cr, ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `vector`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## W

### `waiting`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `was`

```
      if ((scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) == 0) {
        if (scanner_last == '\r') { // ignore; we are outside a cell and last char was...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `where`

```
            // keep track of closing quote position to handle the edge case
            // where content follows the closing quote e.g. cell content i...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `whether`

```
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quoted cell, and we are waiting to find out whether it ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `which`

```
      } else
        // we are inside an open quote, which is needed to escape this char
        scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `while`

```
    zsv_internal_save_reg(mask_last_start);                                                                            \
  } while (0)

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `will`

```
  // to do: move into one-time execution code?
  // (but, will also locate away from function stack)
  quote = scanner->opts.no_quotes > 0 ? -1 : '"';...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `with`

```
  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
    // a quo...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## Y

### `yet`

```
      } else if (scanner->quoted & ZSV_PARSER_QUOTE_UNCLOSED) {
        // the cell started with a quote that is not yet closed
        if (VERY_LIKEL...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


## Z

### `ZSV_PARSER_QUOTE_CLOSED`

```
    if (buff[i] != quote) {
      scanner->quoted |= ZSV_PARSER_QUOTE_CLOSED;
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_PARSER_QUOTE_EMBEDDED`

```
      scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
      scanner->quoted |= ZSV_PARSER_QUOTE_EMBEDDED;
      i++;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_PARSER_QUOTE_NEEDED`

```
    } else {
      scanner->quoted |= ZSV_PARSER_QUOTE_NEEDED;
      scanner->quoted |= ZSV_PARSER_QUOTE_EMBEDDED;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_PARSER_QUOTE_PENDING`

```

  if (scanner->quoted & ZSV_PARSER_QUOTE_PENDING) {
    // if we're here, then the last chunk we read ended with a lone quote char inside
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_PARSER_QUOTE_UNCLOSED`

```
      scanner->quoted |= ZSV_PARSER_QUOTE_CLOSED;
      scanner->quoted -= ZSV_PARSER_QUOTE_UNCLOSED;
      scanner->quote_close_position = i - scanne...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_SCAN_DELIM`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `ZSV_SUPPORT_PULL_PARSER`

```
#ifdef ZSV_SUPPORT_PULL_PARSER

```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_cell_and_row_dl_1`

```
    if (scanner->pull.regs->delim.location == 1)
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_cell_and_row_dl_2`

```
      goto zsv_cell_and_row_dl_1;
    goto zsv_cell_and_row_dl_2;
  }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_internal_restore_reg`

```

#define zsv_internal_restore_reg(x) x = scanner->pull.regs->delim.x
#define zsv_internal_restore_regs()                                              ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_internal_restore_regs`

```
#define zsv_internal_restore_reg(x) x = scanner->pull.regs->delim.x
#define zsv_internal_restore_regs()                                               ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_internal_save_reg`

```

#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                 ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_internal_save_regs`

```
#define zsv_internal_save_reg(x) scanner->pull.regs->delim.x = x
#define zsv_internal_save_regs(loc)                                                  ...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_mask_t`

```
  size_t mask_total_offset;
  zsv_mask_t mask;
  int mask_last_start;
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_scanner`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_status`

```

static enum zsv_status ZSV_SCAN_DELIM(struct zsv_scanner *scanner, unsigned char *buff, size_t bytes_read) {
  struct {
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_status_ok`

```

  return zsv_status_ok;
}
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_status_row`

```
          zsv_internal_save_regs(1);
          return zsv_status_row;
        }
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)

### `zsv_uc_vector`

```
    zsv_internal_restore_reg(mask_last_start);                                                                         \
    memset(&v.dl, scanner->op...
```

[↑ Back to docs](zsv_scan_delim_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
