# Keywords Index: api.h

**Source:** `third_party/zsv/include/zsv/api.h`
**Total Keywords:** 400

---


## A

### `API`

```

#ifndef ZSV_API_H
#define ZSV_API_H
```

[↑ Back to docs](api_h_docs.md)

### `Abort`

```
/**
 * Abort parsing. After this function is called, no further
 * `row_handler()` or `cell_handler()` calls will be made, and parse functions
```

[↑ Back to docs](api_h_docs.md)

### `After`

```
/**
 * Abort parsing. After this function is called, no further
 * `row_handler()` or `cell_handler()` calls will be made, and parse functions
```

[↑ Back to docs](api_h_docs.md)

### `All`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](api_h_docs.md)

### `access`

```
 *   each of these functions should be used (usually, exactly once)
 * - minimal access functions. these functions are generally necessary to use
 *  ...
```

[↑ Back to docs](api_h_docs.md)

### `across`

```
/**
 * @return cumulative number of bytes scanned across all requests by this parser
 */
```

[↑ Back to docs](api_h_docs.md)

### `after`

```
 * a `row_handler()` callback. Many, but not all, options can be subsequently
 * set or modified after calling `zsv_new()`
 *
```

[↑ Back to docs](api_h_docs.md)

### `all`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `allocate`

```
 * Required functions:
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
```

[↑ Back to docs](api_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `any`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `applicable`

```
 * Check the quoted status of the last cell that was read. This function is only
 * applicable when called from within a cell_handler() callback. Furt...
```

[↑ Back to docs](api_h_docs.md)

### `are`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `argument`

```
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_filter_write` passed as the filter argument, and the target FILE *
 * passed ...
```

[↑ Back to docs](api_h_docs.md)

### `array`

```
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the length of the first cell
 */
```

[↑ Back to docs](api_h_docs.md)

### `assembly`

```
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid this f...
```

[↑ Back to docs](api_h_docs.md)

### `avoid`

```
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid this f...
```

[↑ Back to docs](api_h_docs.md)


## B

### `back`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `based`

```
 * @param parser
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
```

[↑ Back to docs](api_h_docs.md)

### `been`

```
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or...
```

[↑ Back to docs](api_h_docs.md)

### `before`

```
/**
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of...
```

[↑ Back to docs](api_h_docs.md)

### `beginning`

```
/**
 * @return number of raw bytes scanned from the beginning to the end of this row
 */
```

[↑ Back to docs](api_h_docs.md)

### `blank`

```
/**
 * Check if the row we just parsed consisted entirely of blank data
 *
```

[↑ Back to docs](api_h_docs.md)

### `buff`

```
 *               input stream, before the chunk is parsed. The callback may
 *               modify the contents of the buffer so long as its return v...
```

[↑ Back to docs](api_h_docs.md)

### `buffer`

```
 *               input stream, before the chunk is parsed. The callback may
 *               modify the contents of the buffer so long as its return v...
```

[↑ Back to docs](api_h_docs.md)

### `bufflen`

```
 *               modify the contents of the buffer so long as its return value
 *               does not exceed the bufflen it was passed
 */
```

[↑ Back to docs](api_h_docs.md)

### `buffsize`

```
                                         void *ctx, zsv_generic_read read, void *stream, unsigned char *buff,
                                        ...
```

[↑ Back to docs](api_h_docs.md)

### `but`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `bytes`

```
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
 *
```

[↑ Back to docs](api_h_docs.md)


## C

### `CSV`

```
 * Set parsing mode to fixed-width. Once set to fixed mode, a parser may not be
 *   set back to CSV mode
 * @return status code
```

[↑ Back to docs](api_h_docs.md)

### `Caller`

```
 * @param parser
 * @param ix     0-based index of the cell to copy. Caller must ensure validity
 * @return pointer to the cell contents, or NULL if c...
```

[↑ Back to docs](api_h_docs.md)

### `Change`

```
/**
 * Change a parser's row handler. This function may be called at any time
 * during the parsing process to change the row handler that is called e...
```

[↑ Back to docs](api_h_docs.md)

### `Check`

```
/**
 * Check if the row we just parsed consisted entirely of blank data
 *
```

[↑ Back to docs](api_h_docs.md)

### `Chi`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `Create`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `call`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `callback`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `callbacks`

```
/**
 * Set the context pointer that is passed to our callbacks
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `called`

```
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()` callback, if any, is called
 * - Immediately after a ...
```

[↑ Back to docs](api_h_docs.md)

### `calling`

```
 * a `row_handler()` callback. Many, but not all, options can be subsequently
 * set or modified after calling `zsv_new()`
 *
```

[↑ Back to docs](api_h_docs.md)

### `calls`

```
 * Abort parsing. After this function is called, no further
 * `row_handler()` or `cell_handler()` calls will be made, and parse functions
 * will ret...
```

[↑ Back to docs](api_h_docs.md)

### `can`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `cancellation`

```
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or other zsv status code in the event of error or cancellation
...
```

[↑ Back to docs](api_h_docs.md)

### `cannot`

```
 *
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid thi...
```

[↑ Back to docs](api_h_docs.md)

### `cases`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `cell`

```
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()...
```

[↑ Back to docs](api_h_docs.md)

### `cell_count`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)

### `cell_handler`

```
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()` callback, if any, is called
 * - Immediately after a ...
```

[↑ Back to docs](api_h_docs.md)

### `cells`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)

### `change`

```
 * Change a parser's row handler. This function may be called at any time
 * during the parsing process to change the row handler that is called each
...
```

[↑ Back to docs](api_h_docs.md)

### `char`

```
 *     struct zsv_cell c = zsv_get_cell(parser, i);
 *     printf("%.*s", c.len, (const char *)c.str);
 *   }
```

[↑ Back to docs](api_h_docs.md)

### `character`

```
 * @param  n        length (in bytes) of input
 * @param  replace  the character to replace any malformed UTF8 bytes with, or 0
 *                  to...
```

[↑ Back to docs](api_h_docs.md)

### `chunk`

```
/**
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
```

[↑ Back to docs](api_h_docs.md)

### `code`

```
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or other zsv status code in the event of error or cancellation
...
```

[↑ Back to docs](api_h_docs.md)

### `column`

```
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()...
```

[↑ Back to docs](api_h_docs.md)

### `combined`

```
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single combin...
```

[↑ Back to docs](api_h_docs.md)

### `common`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `configured`

```
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()...
```

[↑ Back to docs](api_h_docs.md)

### `conform`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `conforming`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `consisted`

```
/**
 * Check if the row we just parsed consisted entirely of blank data
 *
```

[↑ Back to docs](api_h_docs.md)

### `const`

```
 *     struct zsv_cell c = zsv_get_cell(parser, i);
 *     printf("%.*s", c.len, (const char *)c.str);
 *   }
```

[↑ Back to docs](api_h_docs.md)

### `contain`

```
 * is typically called from within your `row_handler()` callback. In the event
 * that the last row did not contain a single cell delimiter, returns 1...
```

[↑ Back to docs](api_h_docs.md)

### `contents`

```
/**
 * Get the contents of a cell in the row that was just parsed. See `struct zsv_cell`
 * in common.h for further details
```

[↑ Back to docs](api_h_docs.md)

### `context`

```
/**
 * Set the context pointer that is passed to our callbacks
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `copy`

```
 * @param  parser
 * @param  ix     0-based index of the cell to copy
 * @return length of cell contents (0 if cell is empty)
```

[↑ Back to docs](api_h_docs.md)

### `corresponds`

```
 *
 * Each argument to `zsv_opts_new()` corresponds to the same-named `struct zsv_opts` element
 * See common.h for details
```

[↑ Back to docs](api_h_docs.md)

### `could`

```
 * bytes read from the input stream. For example, to save a copy of the raw
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_f...
```

[↑ Back to docs](api_h_docs.md)

### `count`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)

### `create`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `created`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `ctx`

```
 */
ZSV_EXPORT void zsv_set_row_handler(zsv_parser, void (*row_handler)(void *ctx));

```

[↑ Back to docs](api_h_docs.md)

### `cumulative`

```
/**
 * @return cumulative number of bytes scanned across all requests by this parser
 */
```

[↑ Back to docs](api_h_docs.md)


## D

### `Destroy`

```
/**
 * Destroy an option structure that was created by zsv_opts_new()
 */
```

[↑ Back to docs](api_h_docs.md)

### `Dispose`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `data`

```
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
```

[↑ Back to docs](api_h_docs.md)

### `dba`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `defaults`

```
 * Set the read function that is invoked by `zsv_parse_more()` to fetch more data.
 * If not explicitly set, defaults to fread
 *
```

[↑ Back to docs](api_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `delimiter`

```
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()...
```

[↑ Back to docs](api_h_docs.md)

### `described`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `description`

```
/**
 * Get a text description of a status code
 */
```

[↑ Back to docs](api_h_docs.md)

### `details`

```
 * Get the contents of a cell in the row that was just parsed. See `struct zsv_cell`
 * in common.h for further details
 *
```

[↑ Back to docs](api_h_docs.md)

### `did`

```
 * is typically called from within your `row_handler()` callback. In the event
 * that the last row did not contain a single cell delimiter, returns 1...
```

[↑ Back to docs](api_h_docs.md)

### `directly`

```
 *
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid thi...
```

[↑ Back to docs](api_h_docs.md)

### `dispose`

```
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
 **************************************************************************...
```

[↑ Back to docs](api_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `document`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `does`

```
 *               modify the contents of the buffer so long as its return value
 *               does not exceed the bufflen it was passed
 */
```

[↑ Back to docs](api_h_docs.md)

### `during`

```
 * Change a parser's row handler. This function may be called at any time
 * during the parsing process to change the row handler that is called each
...
```

[↑ Back to docs](api_h_docs.md)


## E

### `EOF`

```
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or...
```

[↑ Back to docs](api_h_docs.md)

### `Each`

```
 *
 * Each argument to `zsv_opts_new()` corresponds to the same-named `struct zsv_opts` element
 * See common.h for details
```

[↑ Back to docs](api_h_docs.md)

### `Eastwood`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `each`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `element`

```
 * @param parser parser handle
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the len...
```

[↑ Back to docs](api_h_docs.md)

### `elements`

```
 * @param parser parser handle
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the len...
```

[↑ Back to docs](api_h_docs.md)

### `empty`

```
 * @param  ix     0-based index of the cell to copy
 * @return length of cell contents (0 if cell is empty)
 */
```

[↑ Back to docs](api_h_docs.md)

### `encoding`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `end`

```
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
```

[↑ Back to docs](api_h_docs.md)

### `endif`

```
                                         size_t max_rows
#endif
);
```

[↑ Back to docs](api_h_docs.md)

### `ends`

```
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
```

[↑ Back to docs](api_h_docs.md)

### `ensure`

```
 * @param parser
 * @param ix     0-based index of the cell to copy. Caller must ensure validity
 * @return pointer to the cell contents, or NULL if c...
```

[↑ Back to docs](api_h_docs.md)

### `entirely`

```
/**
 * Check if the row we just parsed consisted entirely of blank data
 *
```

[↑ Back to docs](api_h_docs.md)

### `enum`

```
 */
ZSV_EXPORT enum zsv_status zsv_parse_more(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `environments`

```
 *
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid thi...
```

[↑ Back to docs](api_h_docs.md)

### `error`

```
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or other zsv status code in the event of error or cancellation
...
```

[↑ Back to docs](api_h_docs.md)

### `event`

```
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or other zsv status code in the event of error or cancellation
...
```

[↑ Back to docs](api_h_docs.md)

### `exactly`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `example`

```
 *
 * An example of a `row_handler()` loop to print each cell in a row might be:
 * ```
```

[↑ Back to docs](api_h_docs.md)

### `exceed`

```
 *               modify the contents of the buffer so long as its return value
 *               does not exceed the bufflen it was passed
 */
```

[↑ Back to docs](api_h_docs.md)

### `explicitly`

```
 * Set the read function that is invoked by `zsv_parse_more()` to fetch more data.
 * If not explicitly set, defaults to fread
 *
```

[↑ Back to docs](api_h_docs.md)

### `explicity`

```
/**
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single co...
```

[↑ Back to docs](api_h_docs.md)


## F

### `FILE`

```
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_filter_write` passed as the filter argument, and the target FILE *
 * passed ...
```

[↑ Back to docs](api_h_docs.md)

### `Finish`

```
/**
 * Finish any remaining processing, after all input has been read
 */
```

[↑ Back to docs](api_h_docs.md)

### `For`

```
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of the...
```

[↑ Back to docs](api_h_docs.md)

### `Force`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `Functions`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `Furthermore`

```
 * Check the quoted status of the last cell that was read. This function is only
 * applicable when called from within a cell_handler() callback. Furt...
```

[↑ Back to docs](api_h_docs.md)

### `fetch`

```
 * @param parser
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
```

[↑ Back to docs](api_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `filter`

```
/**
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of...
```

[↑ Back to docs](api_h_docs.md)

### `first`

```
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the length of the first cell
 */
```

[↑ Back to docs](api_h_docs.md)

### `fixed`

```
/**
 * Set parsing mode to fixed-width. Once set to fixed mode, a parser may not be
 *   set back to CSV mode
```

[↑ Back to docs](api_h_docs.md)

### `for`

```
 * - minimal access functions. these functions are generally necessary to use
 *   libzsv for any non-trivial task
 * - other functions
```

[↑ Back to docs](api_h_docs.md)

### `format`

```
 * function is generally only useful when the cell value will subsequent be
 * output in CSV format
 *
```

[↑ Back to docs](api_h_docs.md)

### `fread`

```
 * Set the read function that is invoked by `zsv_parse_more()` to fetch more data.
 * If not explicitly set, defaults to fread
 *
```

[↑ Back to docs](api_h_docs.md)

### `from`

```
/**
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
```

[↑ Back to docs](api_h_docs.md)

### `function`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `functions`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `further`

```
 * Get the contents of a cell in the row that was just parsed. See `struct zsv_cell`
 * in common.h for further details
 *
```

[↑ Back to docs](api_h_docs.md)


## G

### `Get`

```
/**
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the...
```

[↑ Back to docs](api_h_docs.md)

### `Guarnerix`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `generally`

```
 *   each of these functions should be used (usually, exactly once)
 * - minimal access functions. these functions are generally necessary to use
 *  ...
```

[↑ Back to docs](api_h_docs.md)

### `get`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)


## H

### `handle`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `handler`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `handler_ctx`

```
                     int (*malformed_handler)(void *, const unsigned char *s, size_t n, size_t offset),
                     void *handler_ctx);

```

[↑ Back to docs](api_h_docs.md)

### `handlers`

```
/**
 * To use pull parsing, do not use row or cell handlers, handler context
 * or zsv_parse_more(). Instead, call zsv_next_row() until a non-ok resul...
```

[↑ Back to docs](api_h_docs.md)

### `has`

```
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or...
```

[↑ Back to docs](api_h_docs.md)

### `have`

```
/******************************************************************************
 * Miscellaneous functions used by the parser that may have standalone...
```

[↑ Back to docs](api_h_docs.md)

### `herein`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)


## I

### `Immediately`

```
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
 *   `cell_handler()...
```

[↑ Back to docs](api_h_docs.md)

### `Insert`

```
/**
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of...
```

[↑ Back to docs](api_h_docs.md)

### `Instead`

```
 * To use pull parsing, do not use row or cell handlers, handler context
 * or zsv_parse_more(). Instead, call zsv_next_row() until a non-ok result
 *...
```

[↑ Back to docs](api_h_docs.md)

### `ifdef`

```
                                         char no_quotes
#ifdef ZSV_EXTRAS
                                         ,
```

[↑ Back to docs](api_h_docs.md)

### `ifndef`

```

#ifndef ZSV_API_H
#define ZSV_API_H
```

[↑ Back to docs](api_h_docs.md)

### `include`

```

#include "zsv_export.h"
/*****************************************************************************
```

[↑ Back to docs](api_h_docs.md)

### `index`

```
 * @param parser
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
```

[↑ Back to docs](api_h_docs.md)

### `input`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `inputs`

```
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single combin...
```

[↑ Back to docs](api_h_docs.md)

### `instantiated`

```
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid this f...
```

[↑ Back to docs](api_h_docs.md)

### `instead`

```
 * Parse a buffer of bytes. This function is usually not needed, but
 * can be used to parse in a push instead of pull manner
 *
```

[↑ Back to docs](api_h_docs.md)

### `int`

```
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
 * - required functions. any time li...
```

[↑ Back to docs](api_h_docs.md)

### `into`

```
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
 * - required functions. any time li...
```

[↑ Back to docs](api_h_docs.md)

### `invalid`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](api_h_docs.md)

### `invocation`

```
/**
 * @return number of bytes scanned from the last zsv_parse_more() invocation
 */
```

[↑ Back to docs](api_h_docs.md)

### `invoked`

```
/**
 * Set the read function that is invoked by `zsv_parse_more()` to fetch more data.
 * If not explicitly set, defaults to fread
```

[↑ Back to docs](api_h_docs.md)

### `is`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `its`

```
 *               input stream, before the chunk is parsed. The callback may
 *               modify the contents of the buffer so long as its return v...
```

[↑ Back to docs](api_h_docs.md)


## J

### `Javascript`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)

### `just`

```
/**
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the...
```

[↑ Back to docs](api_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `last`

```
 * is typically called from within your `row_handler()` callback. In the event
 * that the last row did not contain a single cell delimiter, returns 1...
```

[↑ Back to docs](api_h_docs.md)

### `least`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `len`

```
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
 *
```

[↑ Back to docs](api_h_docs.md)

### `length`

```
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
 *
```

[↑ Back to docs](api_h_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `library`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `libzsv`

```
/*****************************************************************************
 * libzsv API
 *
```

[↑ Back to docs](api_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)

### `long`

```
 *               input stream, before the chunk is parsed. The callback may
 *               modify the contents of the buffer so long as its return v...
```

[↑ Back to docs](api_h_docs.md)

### `loop`

```
 *
 * An example of a `row_handler()` loop to print each cell in a row might be:
 * ```
```

[↑ Back to docs](api_h_docs.md)

### `loose`

```
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
```

[↑ Back to docs](api_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)

### `Many`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `Matt`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `Minh`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `Miscellaneous`

```
/******************************************************************************
 * Miscellaneous functions used by the parser that may have standalone...
```

[↑ Back to docs](api_h_docs.md)

### `made`

```
 * Abort parsing. After this function is called, no further
 * `row_handler()` or `cell_handler()` calls will be made, and parse functions
 * will ret...
```

[↑ Back to docs](api_h_docs.md)

### `malformed`

```
 * @param  n        length (in bytes) of input
 * @param  replace  the character to replace any malformed UTF8 bytes with, or 0
 *                  to...
```

[↑ Back to docs](api_h_docs.md)

### `malformed_handler`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](api_h_docs.md)

### `manner`

```
 * Parse a buffer of bytes. This function is usually not needed, but
 * can be used to parse in a push instead of pull manner
 *
```

[↑ Back to docs](api_h_docs.md)

### `max_columns`

```
                                         void *ctx, zsv_generic_read read, void *stream, unsigned char *buff,
                                        ...
```

[↑ Back to docs](api_h_docs.md)

### `max_row_size`

```
                                         void *ctx, zsv_generic_read read, void *stream, unsigned char *buff,
                                        ...
```

[↑ Back to docs](api_h_docs.md)

### `max_rows`

```
                                         ,
                                         size_t max_rows
#endif
```

[↑ Back to docs](api_h_docs.md)

### `may`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `might`

```
 *
 * An example of a `row_handler()` loop to print each cell in a row might be:
 * ```
```

[↑ Back to docs](api_h_docs.md)

### `minimal`

```
 *   each of these functions should be used (usually, exactly once)
 * - minimal access functions. these functions are generally necessary to use
 *  ...
```

[↑ Back to docs](api_h_docs.md)

### `mode`

```
/**
 * Set parsing mode to fixed-width. Once set to fixed mode, a parser may not be
 *   set back to CSV mode
```

[↑ Back to docs](api_h_docs.md)

### `modified`

```
 * a `row_handler()` callback. Many, but not all, options can be subsequently
 * set or modified after calling `zsv_new()`
 *
```

[↑ Back to docs](api_h_docs.md)

### `modify`

```
/**
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of...
```

[↑ Back to docs](api_h_docs.md)

### `more`

```
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
```

[↑ Back to docs](api_h_docs.md)

### `most`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `multiple`

```
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single combin...
```

[↑ Back to docs](api_h_docs.md)

### `must`

```
 * @param parser
 * @param ix     0-based index of the cell to copy. Caller must ensure validity
 * @return pointer to the cell contents, or NULL if c...
```

[↑ Back to docs](api_h_docs.md)


## N

### `NULL`

```
/**
 * get a pointer to the cell contents (not NULL-terminated)
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `named`

```
 *
 * Each argument to `zsv_opts_new()` corresponds to the same-named `struct zsv_opts` element
 * See common.h for details
```

[↑ Back to docs](api_h_docs.md)

### `necessary`

```
 *   each of these functions should be used (usually, exactly once)
 * - minimal access functions. these functions are generally necessary to use
 *  ...
```

[↑ Back to docs](api_h_docs.md)

### `need`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `needed`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `new`

```
 * Required functions:
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
```

[↑ Back to docs](api_h_docs.md)

### `next`

```
/**
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
```

[↑ Back to docs](api_h_docs.md)

### `no_quotes`

```
                                         size_t buffsize, unsigned max_columns, unsigned max_row_size, char delimiter,
                               ...
```

[↑ Back to docs](api_h_docs.md)

### `non`

```
 * - minimal access functions. these functions are generally necessary to use
 *   libzsv for any non-trivial task
 * - other functions
```

[↑ Back to docs](api_h_docs.md)

### `not`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `number`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)


## O

### `Once`

```
/**
 * Set parsing mode to fixed-width. Once set to fixed mode, a parser may not be
 *   set back to CSV mode
```

[↑ Back to docs](api_h_docs.md)

### `Otherwise`

```
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid this f...
```

[↑ Back to docs](api_h_docs.md)

### `offset`

```
 * @param parser parser handle
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the len...
```

[↑ Back to docs](api_h_docs.md)

### `offsets`

```
 * @param parser parser handle
 * @param count number of elements in offsets
 * @param offsets array of cell-end offsets. offsets[0] should be the len...
```

[↑ Back to docs](api_h_docs.md)

### `once`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `only`

```
/**
 * Check the quoted status of the last cell that was read. This function is only
 * applicable when called from within a cell_handler() callback. ...
```

[↑ Back to docs](api_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)

### `option`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `optional`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](api_h_docs.md)

### `options`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `opts`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)

### `organized`

```
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
 * - required functions. any time li...
```

[↑ Back to docs](api_h_docs.md)

### `other`

```
 *   libzsv for any non-trivial task
 * - other functions
 ******************************************************************************/
```

[↑ Back to docs](api_h_docs.md)

### `our`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](api_h_docs.md)

### `output`

```
 * function is generally only useful when the cell value will subsequent be
 * output in CSV format
 *
```

[↑ Back to docs](api_h_docs.md)

### `overlap`

```
 * @param parser
 * @param buff   the input buffer to parse. This buffer may not overlap with
 *               the parser buffer!
```

[↑ Back to docs](api_h_docs.md)

### `overwritten`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](api_h_docs.md)


## P

### `Parse`

```
/**
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
```

[↑ Back to docs](api_h_docs.md)

### `Pull`

```
/******************************************************************************
 * Pull parsing functions
 *******************************************...
```

[↑ Back to docs](api_h_docs.md)

### `param`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `parse`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `parsed`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `parser`

```
 * Required functions:
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
```

[↑ Back to docs](api_h_docs.md)

### `parsing`

```
 * Change a parser's row handler. This function may be called at any time
 * during the parsing process to change the row handler that is called each
...
```

[↑ Back to docs](api_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `passed`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `pointer`

```
/**
 * get a pointer to the cell contents (not NULL-terminated)
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `print`

```
 *
 * An example of a `row_handler()` loop to print each cell in a row might be:
 * ```
```

[↑ Back to docs](api_h_docs.md)

### `printf`

```
 *     struct zsv_cell c = zsv_get_cell(parser, i);
 *     printf("%.*s", c.len, (const char *)c.str);
 *   }
```

[↑ Back to docs](api_h_docs.md)

### `process`

```
/**
 * Finish any remaining processing, after all input has been read
 */
```

[↑ Back to docs](api_h_docs.md)

### `processing`

```
/**
 * Finish any remaining processing, after all input has been read
 */
```

[↑ Back to docs](api_h_docs.md)

### `provided`

```
 *
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
```

[↑ Back to docs](api_h_docs.md)

### `pull`

```
 * Parse a buffer of bytes. This function is usually not needed, but
 * can be used to parse in a push instead of pull manner
 *
```

[↑ Back to docs](api_h_docs.md)

### `push`

```
 * Parse a buffer of bytes. This function is usually not needed, but
 * can be used to parse in a push instead of pull manner
 *
```

[↑ Back to docs](api_h_docs.md)


## Q

### `quoted`

```
/**
 * Check the quoted status of the last cell that was read. This function is only
 * applicable when called from within a cell_handler() callback. ...
```

[↑ Back to docs](api_h_docs.md)


## R

### `Ralph`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `Replaces`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `Required`

```
/******************************************************************************
 * Required functions:
 * - zsv_new(): allocate a parser
```

[↑ Back to docs](api_h_docs.md)

### `raw`

```
/**
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of...
```

[↑ Back to docs](api_h_docs.md)

### `reached`

```
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or...
```

[↑ Back to docs](api_h_docs.md)

### `read`

```
/**
 * Finish any remaining processing, after all input has been read
 */
```

[↑ Back to docs](api_h_docs.md)

### `read_func`

```
 * @param parser
 * @param read_function
 * @param stream        value that is passed to read_function when it is called
```

[↑ Back to docs](api_h_docs.md)

### `read_function`

```
 * @param parser
 * @param read_function
 * @param stream        value that is passed to read_function when it is called
```

[↑ Back to docs](api_h_docs.md)

### `reads`

```
/**
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single co...
```

[↑ Back to docs](api_h_docs.md)

### `remaining`

```
/**
 * Finish any remaining processing, after all input has been read
 */
```

[↑ Back to docs](api_h_docs.md)

### `remains`

```
 * @param parser
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reache...
```

[↑ Back to docs](api_h_docs.md)

### `remove`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](api_h_docs.md)

### `removes`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](api_h_docs.md)

### `replace`

```
 * with the specified char, or removes from the string (and shortens the string)
 * if replace = 0
 * @param  s        input string. invalid UTF8 byte...
```

[↑ Back to docs](api_h_docs.md)

### `requests`

```
/**
 * @return cumulative number of bytes scanned across all requests by this parser
 */
```

[↑ Back to docs](api_h_docs.md)

### `required`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](api_h_docs.md)

### `restrict`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)

### `restrictive`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)

### `result`

```
 * To use pull parsing, do not use row or cell handlers, handler context
 * or zsv_parse_more(). Instead, call zsv_next_row() until a non-ok result
 *...
```

[↑ Back to docs](api_h_docs.md)

### `retrieve`

```
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
 ************************************************...
```

[↑ Back to docs](api_h_docs.md)

### `return`

```
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
 */
```

[↑ Back to docs](api_h_docs.md)

### `returns`

```
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
 */
```

[↑ Back to docs](api_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](api_h_docs.md)

### `row`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `row_handler`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)


## S

### `See`

```
/**
 * Get the contents of a cell in the row that was just parsed. See `struct zsv_cell`
 * in common.h for further details
```

[↑ Back to docs](api_h_docs.md)

### `Set`

```
/**
 * Set the context pointer that is passed to our callbacks
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `same`

```
 *
 * Each argument to `zsv_opts_new()` corresponds to the same-named `struct zsv_opts` element
 * See common.h for details
```

[↑ Back to docs](api_h_docs.md)

### `save`

```
 * Insert a filter to process or modify, before parsing, the next chunk of raw
 * bytes read from the input stream. For example, to save a copy of the...
```

[↑ Back to docs](api_h_docs.md)

### `scanned`

```
/**
 * @return number of bytes scanned from the last zsv_parse_more() invocation
 */
```

[↑ Back to docs](api_h_docs.md)

### `scanning`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](api_h_docs.md)

### `sections`

```
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
 * - required functions. any time li...
```

[↑ Back to docs](api_h_docs.md)

### `see`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `set`

```
 * a `row_handler()` callback. Many, but not all, options can be subsequently
 * set or modified after calling `zsv_new()`
 *
```

[↑ Back to docs](api_h_docs.md)

### `shorten`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](api_h_docs.md)

### `shortens`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](api_h_docs.md)

### `should`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `single`

```
 * is typically called from within your `row_handler()` callback. In the event
 * that the last row did not contain a single cell delimiter, returns 1...
```

[↑ Back to docs](api_h_docs.md)

### `size`

```
ZSV_EXPORT
size_t zsv_cell_count(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `size_t`

```
ZSV_EXPORT
size_t zsv_cell_count(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `some`

```
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
```

[↑ Back to docs](api_h_docs.md)

### `specified`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](api_h_docs.md)

### `stack`

```
 * instantiated such as web assembly. Otherwise, you should avoid this function
 * and just create a `struct zsv_opts` on the stack
 *
```

[↑ Back to docs](api_h_docs.md)

### `standalone`

```
/******************************************************************************
 * Miscellaneous functions used by the parser that may have standalone...
```

[↑ Back to docs](api_h_docs.md)

### `status`

```
 * @param parser
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reache...
```

[↑ Back to docs](api_h_docs.md)

### `stdin`

```
 * Set the input stream our parser reads from. If not explicity set, defaults to
 * stdin. This can be used to read multiple inputs as a single combin...
```

[↑ Back to docs](api_h_docs.md)

### `str`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `stream`

```
/**
 * Parse the next chunk of data from the input stream:
 * - Immediately after a cell (column) delimiter is parsed, the configured
```

[↑ Back to docs](api_h_docs.md)

### `string`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `struct`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `structure`

```
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
 *
```

[↑ Back to docs](api_h_docs.md)

### `structures`

```
 *
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid thi...
```

[↑ Back to docs](api_h_docs.md)

### `subsequent`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `subsequently`

```
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequentl...
```

[↑ Back to docs](api_h_docs.md)

### `success`

```
 * @param  parser parser handle
 * @return zsv_status_ok on success, other status code on error
 */
```

[↑ Back to docs](api_h_docs.md)

### `such`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)


## T

### `Tai`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `The`

```
 * @param filter callback that is called on each chunk that is read from the
 *               input stream, before the chunk is parsed. The callback m...
```

[↑ Back to docs](api_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `Typically`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `target`

```
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_filter_write` passed as the filter argument, and the target FILE *
 * passed ...
```

[↑ Back to docs](api_h_docs.md)

### `task`

```
 * - minimal access functions. these functions are generally necessary to use
 *   libzsv for any non-trivial task
 * - other functions
```

[↑ Back to docs](api_h_docs.md)

### `terminated`

```
/**
 * get a pointer to the cell contents (not NULL-terminated)
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `text`

```
/**
 * Set the context pointer that is passed to our callbacks
 * @param parser
```

[↑ Back to docs](api_h_docs.md)

### `that`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `the`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `these`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `this`

```
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
 *
```

[↑ Back to docs](api_h_docs.md)

### `three`

```
 * Functions provided by the zsv library are described herein. This document is
 * organized into three sections:
 * - required functions. any time li...
```

[↑ Back to docs](api_h_docs.md)

### `tie`

```
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
```

[↑ Back to docs](api_h_docs.md)

### `time`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `trivial`

```
 * - minimal access functions. these functions are generally necessary to use
 *   libzsv for any non-trivial task
 * - other functions
```

[↑ Back to docs](api_h_docs.md)

### `typically`

```
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the eve...
```

[↑ Back to docs](api_h_docs.md)


## U

### `UTF8`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](api_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `unsigned`

```
ZSV_EXPORT
unsigned char *zsv_get_cell_str(zsv_parser parser, size_t ix);

```

[↑ Back to docs](api_h_docs.md)

### `until`

```
 * To use pull parsing, do not use row or cell handlers, handler context
 * or zsv_parse_more(). Instead, call zsv_next_row() until a non-ok result
 *...
```

[↑ Back to docs](api_h_docs.md)

### `upon`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](api_h_docs.md)

### `use`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `used`

```
 * organized into three sections:
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should...
```

[↑ Back to docs](api_h_docs.md)

### `useful`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `usually`

```
 * - required functions. any time libzsv is used and any input at all is parsed,
 *   each of these functions should be used (usually, exactly once)
 ...
```

[↑ Back to docs](api_h_docs.md)

### `utf8`

```
ZSV_EXPORT struct zsv_opts *zsv_opts_new(void (*row_handler)(void *ctx),
                                         void (*cell_handler)(void *ctx, unsi...
```

[↑ Back to docs](api_h_docs.md)

### `utf8_value`

```
ZSV_EXPORT struct zsv_opts *zsv_opts_new(void (*row_handler)(void *ctx),
                                         void (*cell_handler)(void *ctx, unsi...
```

[↑ Back to docs](api_h_docs.md)

### `utility`

```
/******************************************************************************
 * Miscellaneous functions used by the parser that may have standalone...
```

[↑ Back to docs](api_h_docs.md)


## V

### `valid`

```
 * @param parser
 * @param ix     0-based index of the cell to copy. Caller must ensure validity
 * @return pointer to the cell contents, or NULL if c...
```

[↑ Back to docs](api_h_docs.md)

### `validity`

```
 * @param parser
 * @param ix     0-based index of the cell to copy. Caller must ensure validity
 * @return pointer to the cell contents, or NULL if c...
```

[↑ Back to docs](api_h_docs.md)

### `value`

```
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
 ************************************************...
```

[↑ Back to docs](api_h_docs.md)

### `version`

```
/**
 * Get the library version
 */
```

[↑ Back to docs](api_h_docs.md)

### `void`

```
ZSV_EXPORT
const char *zsv_lib_version(void);

```

[↑ Back to docs](api_h_docs.md)


## W

### `Wong`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](api_h_docs.md)

### `was`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `wasm`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)

### `web`

```
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid this f...
```

[↑ Back to docs](api_h_docs.md)

### `when`

```
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
 *
```

[↑ Back to docs](api_h_docs.md)

### `where`

```
 *
 * This is only necessary in environments where structures cannot be directly
 * instantiated such as web assembly. Otherwise, you should avoid thi...
```

[↑ Back to docs](api_h_docs.md)

### `width`

```
/**
 * Set parsing mode to fixed-width. Once set to fixed mode, a parser may not be
 *   set back to CSV mode
```

[↑ Back to docs](api_h_docs.md)

### `will`

```
/**
 * Create a zsv parser. Typically, passed options will at least include a
 * a `row_handler()` callback. Many, but not all, options can be subsequ...
```

[↑ Back to docs](api_h_docs.md)

### `with`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `within`

```
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the eve...
```

[↑ Back to docs](api_h_docs.md)


## Y

### `you`

```
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the eve...
```

[↑ Back to docs](api_h_docs.md)

### `your`

```
 * Get the number of cells in the row that was just parsed. This function
 * is typically called from within your `row_handler()` callback. In the eve...
```

[↑ Back to docs](api_h_docs.md)


## Z

### `ZSV_API_H`

```

#ifndef ZSV_API_H
#define ZSV_API_H
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_DEFAULT_SCANNER_BUFFSIZE`

```
#define ZSV_MIN_SCANNER_BUFFSIZE 4096
#define ZSV_DEFAULT_SCANNER_BUFFSIZE (1 << 18) // 256k

```

[↑ Back to docs](api_h_docs.md)

### `ZSV_EXPORT`

```

ZSV_EXPORT
int zsv_peek(zsv_parser);
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_EXTRAS`

```
                                         char no_quotes
#ifdef ZSV_EXTRAS
                                         ,
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_MAX_COLS_DEFAULT`

```

#define ZSV_MAX_COLS_DEFAULT 1024

```

[↑ Back to docs](api_h_docs.md)

### `ZSV_MIN_SCANNER_BUFFSIZE`

```

#define ZSV_MIN_SCANNER_BUFFSIZE 4096
#define ZSV_DEFAULT_SCANNER_BUFFSIZE (1 << 18) // 256k
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_ROW_MAX_SIZE_DEFAULT`

```

#define ZSV_ROW_MAX_SIZE_DEFAULT 65536
#define ZSV_ROW_MAX_SIZE_DEFAULT_S "64k"
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_ROW_MAX_SIZE_DEFAULT_S`

```
#define ZSV_ROW_MAX_SIZE_DEFAULT 65536
#define ZSV_ROW_MAX_SIZE_DEFAULT_S "64k"

```

[↑ Back to docs](api_h_docs.md)

### `ZSV_ROW_MAX_SIZE_MIN`

```

#define ZSV_ROW_MAX_SIZE_MIN 1024
#define ZSV_ROW_MAX_SIZE_MIN_S "1024"
```

[↑ Back to docs](api_h_docs.md)

### `ZSV_ROW_MAX_SIZE_MIN_S`

```
#define ZSV_ROW_MAX_SIZE_MIN 1024
#define ZSV_ROW_MAX_SIZE_MIN_S "1024"

```

[↑ Back to docs](api_h_docs.md)

### `zero`

```
 * @param parser
 * @param index zero-based index of the cell to fetch
 * @return `zsv_cell` structure with the bytes and length of this cell value
```

[↑ Back to docs](api_h_docs.md)

### `zsv`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](api_h_docs.md)

### `zsv_abort`

```
ZSV_EXPORT
void zsv_abort(zsv_parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_cell`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)

### `zsv_cell_count`

```
 * minimal access functions:
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
```

[↑ Back to docs](api_h_docs.md)

### `zsv_cum_scanned_length`

```
 */
ZSV_EXPORT size_t zsv_cum_scanned_length(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_delete`

```
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
 **************************************************************************...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_export`

```

#include "zsv_export.h"
/*****************************************************************************
```

[↑ Back to docs](api_h_docs.md)

### `zsv_filter_write`

```
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_filter_write` passed as the filter argument, and the target FILE *
 * passed ...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_finish`

```
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
 * - zsv_delete(): dispose the parser
```

[↑ Back to docs](api_h_docs.md)

### `zsv_generic_read`

```
                                         void (*cell_handler)(void *ctx, unsigned char *utf8_value, size_t len),
                                     ...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_get_cell`

```
 * - zsv_cell_count(): get the number of cells in the row
 * - zsv_get_cell(): retrieve a cell value
 ************************************************...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_get_cell_len`

```
/**
 * `zsv_get_cell_len()` is not needed in most cases, but may be useful in
 * restrictive cases such as when calling from Javascript into wasm
```

[↑ Back to docs](api_h_docs.md)

### `zsv_get_cell_str`

```
ZSV_EXPORT
unsigned char *zsv_get_cell_str(zsv_parser parser, size_t ix);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_lib_version`

```
ZSV_EXPORT
const char *zsv_lib_version(void);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_new`

```
 * Required functions:
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
```

[↑ Back to docs](api_h_docs.md)

### `zsv_new_with_properties`

```
/**
 * Dispose of a parser that was created with `zsv_new()` or `zsv_new_with_properties()`
 */
```

[↑ Back to docs](api_h_docs.md)

### `zsv_next_row`

```
 * To use pull parsing, do not use row or cell handlers, handler context
 * or zsv_parse_more(). Instead, call zsv_next_row() until a non-ok result
 *...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_opts`

```
 *
 * @param options see `struct zsv_opts` in common.h
 * @returns zsv parser handle
```

[↑ Back to docs](api_h_docs.md)

### `zsv_opts_delete`

```
 */
ZSV_EXPORT void zsv_opts_delete(struct zsv_opts *);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_opts_new`

```
 *
 * Each argument to `zsv_opts_new()` corresponds to the same-named `struct zsv_opts` element
 * See common.h for details
```

[↑ Back to docs](api_h_docs.md)

### `zsv_parse_bytes`

```
 */
ZSV_EXPORT enum zsv_status zsv_parse_bytes(zsv_parser parser, const unsigned char * __restrict__ buff, size_t len);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_parse_more`

```
 * - zsv_new(): allocate a parser
 * - zsv_parse_more(): parse some data
 * - zsv_finish(): tie up loose ends
```

[↑ Back to docs](api_h_docs.md)

### `zsv_parse_status_desc`

```
ZSV_EXPORT
const unsigned char *zsv_parse_status_desc(enum zsv_status status);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_parser`

```
ZSV_EXPORT
int zsv_peek(zsv_parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_peek`

```
ZSV_EXPORT
int zsv_peek(zsv_parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_quoted`

```
ZSV_EXPORT
char zsv_quoted(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_row_is_blank`

```
ZSV_EXPORT
char zsv_row_is_blank(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_row_length_raw_bytes`

```
 */
ZSV_EXPORT size_t zsv_row_length_raw_bytes(zsv_parser parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_scanned_length`

```
 */
ZSV_EXPORT size_t zsv_scanned_length(zsv_parser);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_context`

```
ZSV_EXPORT
void zsv_set_context(zsv_parser parser, void *ctx);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_fixed_offsets`

```
 */
ZSV_EXPORT enum zsv_status zsv_set_fixed_offsets(zsv_parser parser, size_t count, size_t *offsets);

```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_input`

```
 * stdin. This can be used to read multiple inputs as a single combined input
 * by calling `zsv_set_input()` after `zsv_parse_more()` returns
 * `zsv...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_read`

```
ZSV_EXPORT
void zsv_set_read(zsv_parser parser, size_t (*read_func)(void *restrict, size_t n, size_t size, void * __restrict__));

```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_row_handler`

```
 */
ZSV_EXPORT void zsv_set_row_handler(zsv_parser, void (*row_handler)(void *ctx));

```

[↑ Back to docs](api_h_docs.md)

### `zsv_set_scan_filter`

```
 * bytes read from the input stream. For example, to save a copy of the raw
 * input to a file, `zsv_set_scan_filter()` could be called with
 * `zsv_f...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_status`

```
 * @param parser
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reache...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_status_cancelled`

```
 * `row_handler()` or `cell_handler()` calls will be made, and parse functions
 * will return zsv_status_cancelled
 */
```

[↑ Back to docs](api_h_docs.md)

### `zsv_status_no_more_input`

```
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reached,
 *          or...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_status_ok`

```
 * @param parser
 * @returns zsv_status_ok if more data remains to be parsed,
 *          zsv_status_no_more_input if the stream's EOF has been reache...
```

[↑ Back to docs](api_h_docs.md)

### `zsv_strencode`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](api_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
