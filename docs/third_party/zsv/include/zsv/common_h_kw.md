# Keywords Index: common.h

**Source:** `third_party/zsv/include/zsv/common.h`
**Total Keywords:** 431

---


## A

### `API`

```
  /**
   * Optional cell-level values that overwrite data returned to the caller by the API
   * Use when not using overwrite_auto together with zsv_n...
```

[↑ Back to docs](common_h_docs.md)

### `All`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](common_h_docs.md)

### `actual`

```
  /**
   * if the actual data does not have a header row with column names, the caller
   * should provide one (in CSV format) which will be treated a...
```

[↑ Back to docs](common_h_docs.md)

### `adding`

```
   *
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `ove...
```

[↑ Back to docs](common_h_docs.md)

### `additional`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `address`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `after`

```
  /**
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
```

[↑ Back to docs](common_h_docs.md)

### `allocated`

```
  /**
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
```

[↑ Back to docs](common_h_docs.md)

### `alternative`

```
   * decided to keep it simple with a single callback. But we may reconsider
   * if there is demand for that (or another) alternative approach
   */
```

[↑ Back to docs](common_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `another`

```
   * decided to keep it simple with a single callback. But we may reconsider
   * if there is demand for that (or another) alternative approach
   */
```

[↑ Back to docs](common_h_docs.md)

### `anticipated`

```
   * `row_handler()` call, in the event that a subsequent `overflow_row_handler()`
   * call was anticipated. Because this scenario occurs so infreque...
```

[↑ Back to docs](common_h_docs.md)

### `any`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `application`

```
  enum zsv_status (*close)(void *ctx);
  char cancel; // explicitly cancel application of overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `apply`

```
  /**
   * If non-zero, automatically apply overwrites located in
   * /path/to/.zsv/data/my-data.csv/overwrite.sqlite3 for a given
```

[↑ Back to docs](common_h_docs.md)

### `approach`

```
   * decided to keep it simple with a single callback. But we may reconsider
   * if there is demand for that (or another) alternative approach
   */
```

[↑ Back to docs](common_h_docs.md)

### `appropriate`

```
   * Otherwise, this can be specified as the size of the internal buffer that
   * will be created, subject to increase if/as appropriate if max_row_s...
```

[↑ Back to docs](common_h_docs.md)

### `arguments`

```
   * For example, if a file has a saved header row span of 2, but the
   * command-line arguments explicitly included `--header-row-span 3`,
   * then...
```

[↑ Back to docs](common_h_docs.md)

### `assumed`

```
  /**
   * number of rows that the header row spans. If 0 or 1, header is assumed to span 1 row
   * otherwise, set to number > 1 to span multiple row...
```

[↑ Back to docs](common_h_docs.md)

### `author`

```
  struct zsv_cell val;
  struct zsv_cell author;
  struct zsv_cell old_value;
```

[↑ Back to docs](common_h_docs.md)

### `automatically`

```
  /**
   * If non-zero, automatically apply overwrites located in
   * /path/to/.zsv/data/my-data.csv/overwrite.sqlite3 for a given
```

[↑ Back to docs](common_h_docs.md)


## B

### `Because`

```
   * `row_handler()` call, in the event that a subsequent `overflow_row_handler()`
   * call was anticipated. Because this scenario occurs so infreque...
```

[↑ Back to docs](common_h_docs.md)

### `But`

```
   * The most common usage pattern is to omit the cell handler, and just loop
   * through each cell in the `row_handler`. But if you prefer, you can ...
```

[↑ Back to docs](common_h_docs.md)

### `based`

```
struct zsv_overwrite_data {
  size_t row_ix; // 0-based
  size_t col_ix; // 0-based
```

[↑ Back to docs](common_h_docs.md)

### `before`

```
   * `overflow_row_handler()` called twice, after parsing `X,YY` and `YYY`,
   * before the subsequent row is parsed
   *
```

[↑ Back to docs](common_h_docs.md)

### `behavior`

```
   * can be fetched via `zsv_get_empty_header_rows()`). To disable this
   * behavior, set `keep_empty_header_rows` to 1
   */
```

[↑ Back to docs](common_h_docs.md)

### `between`

```
   * by default, zsv ignores malformed UTF8; set malformed_utf8_replace to
   * a value between 1 and 127 to replace malformed UTF8 with that single
 ...
```

[↑ Back to docs](common_h_docs.md)

### `bitfield`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `both`

```
   * through each cell in the `row_handler`. But if you prefer, you can use
   * only a cell handler, or both a cell handler and a row handler.
   */
```

[↑ Back to docs](common_h_docs.md)

### `buff`

```
  /**
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an inter...
```

[↑ Back to docs](common_h_docs.md)

### `buffer`

```
  /**
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an inter...
```

[↑ Back to docs](common_h_docs.md)

### `buffsize`

```
   */
  size_t buffsize;

```

[↑ Back to docs](common_h_docs.md)

### `but`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)


## C

### `CSV`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `Callback`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `Caller`

```
  /**
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
```

[↑ Back to docs](common_h_docs.md)

### `Chi`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `Context`

```
    /**
     * Context passed to the callback, when the callback is invoked
     */
```

[↑ Back to docs](common_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `call`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `callback`

```
/**
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
```

[↑ Back to docs](common_h_docs.md)

### `callbacks`

```
/**
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
```

[↑ Back to docs](common_h_docs.md)

### `called`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `caller`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `calling`

```
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
 * via the `zsv_overw...
```

[↑ Back to docs](common_h_docs.md)

### `calls`

```
    /**
     * min number of rows between progress callback calls
     */
```

[↑ Back to docs](common_h_docs.md)

### `can`

```
  zsv_status_ok = 0,
  zsv_status_cancelled,
  zsv_status_no_more_input,
```

[↑ Back to docs](common_h_docs.md)

### `cancel`

```
  zsv_status_ok = 0,
  zsv_status_cancelled,
  zsv_status_no_more_input,
```

[↑ Back to docs](common_h_docs.md)

### `cases`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `cell`

```
  zsv_status_ok = 0,
  zsv_status_cancelled,
  zsv_status_no_more_input,
```

[↑ Back to docs](common_h_docs.md)

### `cell_handler`

```
   */
  void (*cell_handler)(void *ctx, unsigned char *utf8_value, size_t len);

```

[↑ Back to docs](common_h_docs.md)

### `char`

```
   */
  unsigned char *str;

```

[↑ Back to docs](common_h_docs.md)

### `character`

```
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
   * defaults to 0
```

[↑ Back to docs](common_h_docs.md)

### `check`

```
   * require special handling. For example, if the caller will output the cell value as
   * CSV and quoted == 0, the caller need not scan the cell co...
```

[↑ Back to docs](common_h_docs.md)

### `cli`

```
   *
   * cli option: -B,--buff-size
   */
```

[↑ Back to docs](common_h_docs.md)

### `close`

```
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
  char cancel; // explicitly cancel app...
```

[↑ Back to docs](common_h_docs.md)

### `code`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param exit code
 */
```

[↑ Back to docs](common_h_docs.md)

### `col_ix`

```
  size_t row_ix; // 0-based
  size_t col_ix; // 0-based
  size_t timestamp;
```

[↑ Back to docs](common_h_docs.md)

### `column`

```
  /**
   * Maximum number of columns to parse. defaults to 1024
   *
```

[↑ Back to docs](common_h_docs.md)

### `columns`

```
  /**
   * Maximum number of columns to parse. defaults to 1024
   *
```

[↑ Back to docs](common_h_docs.md)

### `comma`

```
  /**
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
```

[↑ Back to docs](common_h_docs.md)

### `command`

```
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensure
   ...
```

[↑ Back to docs](common_h_docs.md)

### `common`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)

### `completed`

```
/**
 * completed callback function signature
 * @param context pointer set in parser opts.progress.ctx
```

[↑ Back to docs](common_h_docs.md)

### `considered`

```
   *
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `ove...
```

[↑ Back to docs](common_h_docs.md)

### `consists`

```
   * if `overflow_row_handler` is set, it will be called after the remaining
   * portion of the row is parsed. For example, if a row consists of
   *...
```

[↑ Back to docs](common_h_docs.md)

### `console`

```
  /**
   * flag to print more verbose messages to the console
   * cli option: -v,--verbose
```

[↑ Back to docs](common_h_docs.md)

### `const`

```

typedef size_t (*zsv_generic_write)(const void *restrict, size_t, size_t, void *);
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_...
```

[↑ Back to docs](common_h_docs.md)

### `contains`

```
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV...
```

[↑ Back to docs](common_h_docs.md)

### `content`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `contents`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `context`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `continue`

```
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue processing, non-zero to cancel parse
 */
```

[↑ Back to docs](common_h_docs.md)

### `count`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue ...
```

[↑ Back to docs](common_h_docs.md)

### `created`

```
   * Otherwise, this can be specified as the size of the internal buffer that
   * will be created, subject to increase if/as appropriate if max_row_s...
```

[↑ Back to docs](common_h_docs.md)

### `csv`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `ctx`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `cumulative_row_count`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue ...
```

[↑ Back to docs](common_h_docs.md)

### `custom`

```
/**
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
```

[↑ Back to docs](common_h_docs.md)


## D

### `Data`

```
/**
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
```

[↑ Back to docs](common_h_docs.md)

### `Defaults`

```
   * will be created, subject to increase if/as appropriate if max_row_size
   * is specified. Defaults to 256k
   *
```

[↑ Back to docs](common_h_docs.md)

### `data`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `dba`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `dbl`

```
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV...
```

[↑ Back to docs](common_h_docs.md)

### `decided`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `default`

```
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
   */
```

[↑ Back to docs](common_h_docs.md)

### `defaults`

```
  /**
   * Maximum number of columns to parse. defaults to 1024
   *
```

[↑ Back to docs](common_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `delim`

```
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV...
```

[↑ Back to docs](common_h_docs.md)

### `delimiter`

```
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV...
```

[↑ Back to docs](common_h_docs.md)

### `demand`

```
   * decided to keep it simple with a single callback. But we may reconsider
   * if there is demand for that (or another) alternative approach
   */
```

[↑ Back to docs](common_h_docs.md)

### `disable`

```
   * by default, zsv ignores empty header rows; the number of ignored rows
   * can be fetched via `zsv_get_empty_header_rows()`). To disable this
   ...
```

[↑ Back to docs](common_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `does`

```
   */
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by pars...
```

[↑ Back to docs](common_h_docs.md)

### `double`

```
  /**
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
```

[↑ Back to docs](common_h_docs.md)


## E

### `Eastwood`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `each`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `efficiency`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `else`

```
#define ZSV_END_DECL }
#else
#define ZSV_BEGIN_DECL
```

[↑ Back to docs](common_h_docs.md)

### `empty`

```
#define ZSV_BEGIN_DECL
#define ZSV_END_DECL /* empty */
#endif
```

[↑ Back to docs](common_h_docs.md)

### `enable`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `endif`

```
#define ZSV_END_DECL /* empty */
#endif

```

[↑ Back to docs](common_h_docs.md)

### `enough`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `ensure`

```
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensure
   ...
```

[↑ Back to docs](common_h_docs.md)

### `ensures`

```
   * then setting header_span to 3 and setting overrides.header_row_span
   * ensures that the value of 3 is used
   */
```

[↑ Back to docs](common_h_docs.md)

### `enum`

```

enum zsv_status {
  zsv_status_ok = 0,
```

[↑ Back to docs](common_h_docs.md)

### `escaping`

```
   * CSV and quoted == 0, the caller need not scan the cell contents to check if
   * quoting or escaping will be required
   */
```

[↑ Back to docs](common_h_docs.md)

### `etc`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `event`

```
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `overflow...
```

[↑ Back to docs](common_h_docs.md)

### `example`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `exit`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param exit code
 */
```

[↑ Back to docs](common_h_docs.md)

### `explicitly`

```
  enum zsv_status (*close)(void *ctx);
  char cancel; // explicitly cancel application of overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `extern`

```
#ifdef __cplusplus
#define ZSV_BEGIN_DECL extern "C" {
#define ZSV_END_DECL }
```

[↑ Back to docs](common_h_docs.md)


## F

### `For`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `far`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue ...
```

[↑ Back to docs](common_h_docs.md)

### `feed`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `fetched`

```
   * by default, zsv ignores empty header rows; the number of ignored rows
   * can be fetched via `zsv_get_empty_header_rows()`). To disable this
   ...
```

[↑ Back to docs](common_h_docs.md)

### `fetching`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `filename`

```
   * default values, or values saved in related property values such as
   * .zsv/data/<filename>/props.json
   *
```

[↑ Back to docs](common_h_docs.md)

### `first`

```
   * should provide one (in CSV format) which will be treated as if it was the
   * first row of data
   *
```

[↑ Back to docs](common_h_docs.md)

### `fit`

```
  /**
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
```

[↑ Back to docs](common_h_docs.md)

### `flag`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `flags`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `fly`

```
/**
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
```

[↑ Back to docs](common_h_docs.md)

### `for`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `form`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `format`

```
   * if the actual data does not have a header row with column names, the caller
   * should provide one (in CSV format) which will be treated as if i...
```

[↑ Back to docs](common_h_docs.md)

### `fread`

```
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
   */
```

[↑ Back to docs](common_h_docs.md)

### `from`

```
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
 * via the `zsv_overw...
```

[↑ Back to docs](common_h_docs.md)

### `fseek`

```
   * Caller can specify its own seek function for setting the file position
   * with zsv_index_seek. If not specified, the default value is `fseek()`...
```

[↑ Back to docs](common_h_docs.md)

### `function`

```
/**
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
```

[↑ Back to docs](common_h_docs.md)


## G

### `Guarnerix`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `given`

```
   * If non-zero, automatically apply overwrites located in
   * /path/to/.zsv/data/my-data.csv/overwrite.sqlite3 for a given
   * input /path/to/my-d...
```

[↑ Back to docs](common_h_docs.md)


## H

### `handle`

```
/**
 * `zsv_parser` is the type of a zsv parser handle
 */
```

[↑ Back to docs](common_h_docs.md)

### `handler`

```
   */
  void (*row_handler)(void *ctx);

```

[↑ Back to docs](common_h_docs.md)

### `handlers`

```
  /**
   * The context that is passed to each of our handlers
   */
```

[↑ Back to docs](common_h_docs.md)

### `handling`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `has`

```
   *
   * For example, if a file has a saved header row span of 2, but the
   * command-line arguments explicitly included `--header-row-span 3`,
```

[↑ Back to docs](common_h_docs.md)

### `have`

```
  struct zsv_cell old_value;
  char have; // 1 = we have unprocessed overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `header`

```
  /**
   * if the actual data does not have a header row with column names, the caller
   * should provide one (in CSV format) which will be treated a...
```

[↑ Back to docs](common_h_docs.md)

### `header_row_span`

```
   * command-line arguments explicitly included `--header-row-span 3`,
   * then setting header_span to 3 and setting overrides.header_row_span
   * e...
```

[↑ Back to docs](common_h_docs.md)

### `header_span`

```
   */
  unsigned int header_span;

```

[↑ Back to docs](common_h_docs.md)

### `hold`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)


## I

### `ifdef`

```

#ifdef __cplusplus
#define ZSV_BEGIN_DECL extern "C" {
```

[↑ Back to docs](common_h_docs.md)

### `ifndef`

```

#ifndef ZSV_COMMON_H
#define ZSV_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `ignore`

```
  /**
   * number of rows to ignore before the initial row is processed
   */
```

[↑ Back to docs](common_h_docs.md)

### `ignored`

```
  /**
   * by default, zsv ignores empty header rows; the number of ignored rows
   * can be fetched via `zsv_get_empty_header_rows()`). To disable th...
```

[↑ Back to docs](common_h_docs.md)

### `ignores`

```
  /**
   * by default, zsv ignores empty header rows; the number of ignored rows
   * can be fetched via `zsv_get_empty_header_rows()`). To disable th...
```

[↑ Back to docs](common_h_docs.md)

### `immediately`

```
  /**
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
```

[↑ Back to docs](common_h_docs.md)

### `included`

```
   * For example, if a file has a saved header row span of 2, but the
   * command-line arguments explicitly included `--header-row-span 3`,
   * then...
```

[↑ Back to docs](common_h_docs.md)

### `including`

```
  /**
   * maximum number of rows to parse (including any header rows)
   */
```

[↑ Back to docs](common_h_docs.md)

### `increase`

```
   * Otherwise, this can be specified as the size of the internal buffer that
   * will be created, subject to increase if/as appropriate if max_row_s...
```

[↑ Back to docs](common_h_docs.md)

### `indicates`

```
  /**
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
```

[↑ Back to docs](common_h_docs.md)

### `indicating`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `infrequently`

```
   * `row_handler()` call, in the event that a subsequent `overflow_row_handler()`
   * call was anticipated. Because this scenario occurs so infreque...
```

[↑ Back to docs](common_h_docs.md)

### `initial`

```
   *
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `ove...
```

[↑ Back to docs](common_h_docs.md)

### `input`

```
  zsv_status_cancelled,
  zsv_status_no_more_input,
  zsv_status_invalid_option,
```

[↑ Back to docs](common_h_docs.md)

### `insert_header_row`

```
   */
  const char *insert_header_row;

```

[↑ Back to docs](common_h_docs.md)

### `instead`

```
   * This flag is only used by zsv_new_with_properties()
   * if using zsv_new(), this flag is ignored (use the `overwrite` structure instead)
   */
```

[↑ Back to docs](common_h_docs.md)

### `int`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `internal`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `internally`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `invocation`

```
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensure
   ...
```

[↑ Back to docs](common_h_docs.md)

### `invoked`

```
    /**
     * Context passed to the callback, when the callback is invoked
     */
```

[↑ Back to docs](common_h_docs.md)

### `its`

```
  /**
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
```

[↑ Back to docs](common_h_docs.md)


## J

### `json`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `just`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)


## K

### `keep`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `keep_empty_header_rows`

```
   * can be fetched via `zsv_get_empty_header_rows()`). To disable this
   * behavior, set `keep_empty_header_rows` to 1
   */
```

[↑ Back to docs](common_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `large`

```
   * maximum row size can be used as an alternative way to specify the
   * internal buffer size, which will be at least as large as max_row_size * 2
...
```

[↑ Back to docs](common_h_docs.md)

### `least`

```
  /**
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an inter...
```

[↑ Back to docs](common_h_docs.md)

### `leave`

```
   * char, to ZSV_MALFORMED_UTF8_REMOVE to remove
   * or ZSV_MALFORMED_UTF8_DO_NOT_REPLACE to explicitly leave untouched
   */
```

[↑ Back to docs](common_h_docs.md)

### `len`

```
  /**
   * length of cell contents
   */
```

[↑ Back to docs](common_h_docs.md)

### `length`

```
  /**
   * length of cell contents
   */
```

[↑ Back to docs](common_h_docs.md)

### `level`

```
  /**
   * Optional cell-level values that overwrite data returned to the caller by the API
   * Use when not using overwrite_auto together with zsv_n...
```

[↑ Back to docs](common_h_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `library`

```
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
 * via the `zsv_overw...
```

[↑ Back to docs](common_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `like`

```
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
   * defaults to 0
```

[↑ Back to docs](common_h_docs.md)

### `line`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `located`

```
  /**
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
```

[↑ Back to docs](common_h_docs.md)

### `logic`

```
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
   */
```

[↑ Back to docs](common_h_docs.md)

### `long`

```
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_t size, void * __restrict__);
typedef int (*zsv_generic_seek)(void *, long, int);

```

[↑ Back to docs](common_h_docs.md)

### `loop`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `Matt`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `Maximum`

```
  /**
   * Maximum number of columns to parse. defaults to 1024
   *
```

[↑ Back to docs](common_h_docs.md)

### `Minh`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `malformed`

```
  /**
   * by default, zsv ignores malformed UTF8; set malformed_utf8_replace to
   * a value between 1 and 127 to replace malformed UTF8 with that si...
```

[↑ Back to docs](common_h_docs.md)

### `malformed_utf8_replace`

```
  /**
   * by default, zsv ignores malformed UTF8; set malformed_utf8_replace to
   * a value between 1 and 127 to replace malformed UTF8 with that si...
```

[↑ Back to docs](common_h_docs.md)

### `malformed_utf8_replacement`

```
    unsigned char max_column_count : 1;
    unsigned char malformed_utf8_replacement : 1;
    unsigned char _ : 4;
```

[↑ Back to docs](common_h_docs.md)

### `max`

```
    ,
  zsv_status_max_rows_read = 999
#endif
```

[↑ Back to docs](common_h_docs.md)

### `max_column_count`

```
    unsigned char skip_head : 1;
    unsigned char max_column_count : 1;
    unsigned char malformed_utf8_replacement : 1;
```

[↑ Back to docs](common_h_docs.md)

### `max_columns`

```
   */
  unsigned max_columns;

```

[↑ Back to docs](common_h_docs.md)

### `max_row_size`

```
   * Otherwise, this can be specified as the size of the internal buffer that
   * will be created, subject to increase if/as appropriate if max_row_s...
```

[↑ Back to docs](common_h_docs.md)

### `max_rows`

```
    ,
  zsv_status_max_rows_read = 999
#endif
```

[↑ Back to docs](common_h_docs.md)

### `maximum`

```
  /**
   * maximum row size can be used as an alternative way to specify the
   * internal buffer size, which will be at least as large as max_row_siz...
```

[↑ Back to docs](common_h_docs.md)

### `may`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `memory`

```
  zsv_status_invalid_option,
  zsv_status_memory,
  zsv_status_error,
```

[↑ Back to docs](common_h_docs.md)

### `messages`

```
  /**
   * flag to print more verbose messages to the console
   * cli option: -v,--verbose
```

[↑ Back to docs](common_h_docs.md)

### `min`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `more`

```
  zsv_status_cancelled,
  zsv_status_no_more_input,
  zsv_status_invalid_option,
```

[↑ Back to docs](common_h_docs.md)

### `most`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `multiple`

```
   * number of rows that the header row spans. If 0 or 1, header is assumed to span 1 row
   * otherwise, set to number > 1 to span multiple rows
   *...
```

[↑ Back to docs](common_h_docs.md)


## N

### `Note`

```
   *
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `ove...
```

[↑ Back to docs](common_h_docs.md)

### `names`

```
  /**
   * if the actual data does not have a header row with column names, the caller
   * should provide one (in CSV format) which will be treated a...
```

[↑ Back to docs](common_h_docs.md)

### `need`

```
   */
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by pars...
```

[↑ Back to docs](common_h_docs.md)

### `newline`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `next`

```
  enum zsv_status (*open)(void *ctx);
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](common_h_docs.md)

### `no_quotes`

```
  /**
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
```

[↑ Back to docs](common_h_docs.md)

### `non`

```
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue processing, non-zero to cancel parse
 */
```

[↑ Back to docs](common_h_docs.md)

### `not`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `null`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `number`

```
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue ...
```

[↑ Back to docs](common_h_docs.md)


## O

### `Optional`

```
    /**
     * Optional callback. If set, it is called by zsv_finish()
     */
```

[↑ Back to docs](common_h_docs.md)

### `Otherwise`

```
   * If caller specifies its own buffer, this should be its size
   * Otherwise, this can be specified as the size of the internal buffer that
   * wi...
```

[↑ Back to docs](common_h_docs.md)

### `occurs`

```
   * `row_handler()` call, in the event that a subsequent `overflow_row_handler()`
   * call was anticipated. Because this scenario occurs so infreque...
```

[↑ Back to docs](common_h_docs.md)

### `odata`

```
  enum zsv_status (*open)(void *ctx);
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  enum zsv_status (*close)(void *ctx);
```

[↑ Back to docs](common_h_docs.md)

### `old_value`

```
  struct zsv_cell author;
  struct zsv_cell old_value;
  char have; // 1 = we have unprocessed overwrites
```

[↑ Back to docs](common_h_docs.md)

### `omit`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)

### `one`

```
  zsv_status_row,
  zsv_status_done = 100
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](common_h_docs.md)

### `only`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `open`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `option`

```
  zsv_status_no_more_input,
  zsv_status_invalid_option,
  zsv_status_memory,
```

[↑ Back to docs](common_h_docs.md)

### `option_overrides`

```
    unsigned char _ : 4;
  } option_overrides;

```

[↑ Back to docs](common_h_docs.md)

### `options`

```
  /**
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensu...
```

[↑ Back to docs](common_h_docs.md)

### `opts`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `ordinary`

```
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
   * defaults to 0
```

[↑ Back to docs](common_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `other`

```
   * decided to keep it simple with a single callback. But we may reconsider
   * if there is demand for that (or another) alternative approach
   */
```

[↑ Back to docs](common_h_docs.md)

### `otherwise`

```
   * number of rows that the header row spans. If 0 or 1, header is assumed to span 1 row
   * otherwise, set to number > 1 to span multiple rows
   *...
```

[↑ Back to docs](common_h_docs.md)

### `our`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](common_h_docs.md)

### `output`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `over`

```
  char quoted;
  unsigned char overwritten : 1;
};
```

[↑ Back to docs](common_h_docs.md)

### `overflow_row_handler`

```
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
   * port...
```

[↑ Back to docs](common_h_docs.md)

### `overrides`

```
  /**
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensu...
```

[↑ Back to docs](common_h_docs.md)

### `overwrite`

```
 * data from the calling code is passed to the zsv library
 * via the `zsv_overwrite_data` structure
 */
```

[↑ Back to docs](common_h_docs.md)

### `overwrite_auto`

```
   */
  char overwrite_auto;

```

[↑ Back to docs](common_h_docs.md)

### `overwrites`

```
  struct zsv_cell old_value;
  char have; // 1 = we have unprocessed overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `overwritten`

```
  char quoted;
  unsigned char overwritten : 1;
};
```

[↑ Back to docs](common_h_docs.md)

### `own`

```
  /**
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
```

[↑ Back to docs](common_h_docs.md)


## P

### `Progress`

```
    /**
     * Progress callback, called periodically to provide progress updates
     */
```

[↑ Back to docs](common_h_docs.md)

### `param`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `parse`

```
/**
 * `zsv_parser` is the type of a zsv parser handle
 */
```

[↑ Back to docs](common_h_docs.md)

### `parsed`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `parser`

```
/**
 * `zsv_parser` is the type of a zsv parser handle
 */
```

[↑ Back to docs](common_h_docs.md)

### `parsing`

```
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_handler()` will be called after parsing `XXXX,` and
   * `overflow_row_ha...
```

[↑ Back to docs](common_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `particular`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `passed`

```
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
 * via the `zsv_overw...
```

[↑ Back to docs](common_h_docs.md)

### `path`

```
   * If non-zero, automatically apply overwrites located in
   * /path/to/.zsv/data/my-data.csv/overwrite.sqlite3 for a given
   * input /path/to/my-d...
```

[↑ Back to docs](common_h_docs.md)

### `pattern`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)

### `periodically`

```
    /**
     * Progress callback, called periodically to provide progress updates
     */
```

[↑ Back to docs](common_h_docs.md)

### `pointer`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `portion`

```
   * if `overflow_row_handler` is set, it will be called after the remaining
   * portion of the row is parsed. For example, if a row consists of
   *...
```

[↑ Back to docs](common_h_docs.md)

### `position`

```
  /**
   * Caller can specify its own seek function for setting the file position
   * with zsv_index_seek. If not specified, the default value is `fs...
```

[↑ Back to docs](common_h_docs.md)

### `prefer`

```
   * The most common usage pattern is to omit the cell handler, and just loop
   * through each cell in the `row_handler`. But if you prefer, you can ...
```

[↑ Back to docs](common_h_docs.md)

### `print`

```
  /**
   * flag to print more verbose messages to the console
   * cli option: -v,--verbose
```

[↑ Back to docs](common_h_docs.md)

### `priority`

```
   * specifically set in the command invocation and is used to ensure
   * that option values set in the command invocation take priority over
   * de...
```

[↑ Back to docs](common_h_docs.md)

### `processed`

```
  struct zsv_cell old_value;
  char have; // 1 = we have unprocessed overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `processing`

```
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue processing, non-zero to cancel parse
 */
```

[↑ Back to docs](common_h_docs.md)

### `progress`

```
/**
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
```

[↑ Back to docs](common_h_docs.md)

### `property`

```
   * that option values set in the command invocation take priority over
   * default values, or values saved in related property values such as
   * ...
```

[↑ Back to docs](common_h_docs.md)

### `props`

```
   * default values, or values saved in related property values such as
   * .zsv/data/<filename>/props.json
   *
```

[↑ Back to docs](common_h_docs.md)

### `provide`

```
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an internal
  ...
```

[↑ Back to docs](common_h_docs.md)

### `provided`

```
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an internal
  ...
```

[↑ Back to docs](common_h_docs.md)

### `providing`

```
/**
 * Data can be "overwritten" on-the-fly by providing custom callbacks
 * data from the calling code is passed to the zsv library
```

[↑ Back to docs](common_h_docs.md)


## Q

### `quote`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `quoted`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `quotes`

```
  /**
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
```

[↑ Back to docs](common_h_docs.md)

### `quoting`

```
   * CSV and quoted == 0, the caller need not scan the cell contents to check if
   * quoting or escaping will be required
   */
```

[↑ Back to docs](common_h_docs.md)


## R

### `Ralph`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `read`

```
    ,
  zsv_status_max_rows_read = 999
#endif
```

[↑ Back to docs](common_h_docs.md)

### `reconsider`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `related`

```
   * that option values set in the command invocation take priority over
   * default values, or values saved in related property values such as
   * ...
```

[↑ Back to docs](common_h_docs.md)

### `remaining`

```
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
   * port...
```

[↑ Back to docs](common_h_docs.md)

### `remove`

```
   * a value between 1 and 127 to replace malformed UTF8 with that single
   * char, to ZSV_MALFORMED_UTF8_REMOVE to remove
   * or ZSV_MALFORMED_UTF8...
```

[↑ Back to docs](common_h_docs.md)

### `replace`

```
  /**
   * by default, zsv ignores malformed UTF8; set malformed_utf8_replace to
   * a value between 1 and 127 to replace malformed UTF8 with that si...
```

[↑ Back to docs](common_h_docs.md)

### `require`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `required`

```
   * CSV and quoted == 0, the caller need not scan the cell contents to check if
   * quoting or escaping will be required
   */
```

[↑ Back to docs](common_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](common_h_docs.md)

### `resides`

```
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
   */
```

[↑ Back to docs](common_h_docs.md)

### `restrict`

```

typedef size_t (*zsv_generic_write)(const void *restrict, size_t, size_t, void *);
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_...
```

[↑ Back to docs](common_h_docs.md)

### `return`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `returned`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
 *
```

[↑ Back to docs](common_h_docs.md)

### `row`

```
  zsv_status_error,
  zsv_status_row,
  zsv_status_done = 100
```

[↑ Back to docs](common_h_docs.md)

### `row_handler`

```
   */
  void (*row_handler)(void *ctx);

```

[↑ Back to docs](common_h_docs.md)

### `row_ix`

```
struct zsv_overwrite_data {
  size_t row_ix; // 0-based
  size_t col_ix; // 0-based
```

[↑ Back to docs](common_h_docs.md)

### `rows`

```
    ,
  zsv_status_max_rows_read = 999
#endif
```

[↑ Back to docs](common_h_docs.md)

### `rows_interval`

```
     */
    size_t rows_interval;

```

[↑ Back to docs](common_h_docs.md)

### `rows_to_ignore`

```
   */
  unsigned int rows_to_ignore;

```

[↑ Back to docs](common_h_docs.md)


## S

### `Structure`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `saved`

```
   * that option values set in the command invocation take priority over
   * default values, or values saved in related property values such as
   * ...
```

[↑ Back to docs](common_h_docs.md)

### `scan`

```
 */
typedef struct zsv_scanner *zsv_parser;

```

[↑ Back to docs](common_h_docs.md)

### `scenario`

```
   * `row_handler()` call, in the event that a subsequent `overflow_row_handler()`
   * call was anticipated. Because this scenario occurs so infreque...
```

[↑ Back to docs](common_h_docs.md)

### `seconds`

```
    /**
     * min number of seconds b/w callback calls
     */
```

[↑ Back to docs](common_h_docs.md)

### `seconds_interval`

```
     */
    unsigned int seconds_interval;

```

[↑ Back to docs](common_h_docs.md)

### `seek`

```
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_t size, void * __restrict__);
typedef int (*zsv_generic_seek)(void *, long, int);

```

[↑ Back to docs](common_h_docs.md)

### `set`

```
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
 * @param cumulative_row_count number of input rows ...
```

[↑ Back to docs](common_h_docs.md)

### `setting`

```
  /**
   * Caller can specify its own seek function for setting the file position
   * with zsv_index_seek. If not specified, the default value is `fs...
```

[↑ Back to docs](common_h_docs.md)

### `should`

```
  /**
   * If caller specifies its own buffer, this should be its size
   * Otherwise, this can be specified as the size of the internal buffer that
```

[↑ Back to docs](common_h_docs.md)

### `signature`

```
/**
 * progress callback function signature
 * @param context pointer set in parser opts.progress.ctx
```

[↑ Back to docs](common_h_docs.md)

### `simple`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `single`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `size`

```
   */
  size_t len;

```

[↑ Back to docs](common_h_docs.md)

### `size_t`

```
   */
  size_t len;

```

[↑ Back to docs](common_h_docs.md)

### `skip_head`

```
    unsigned char header_row_span : 1;
    unsigned char skip_head : 1;
    unsigned char max_column_count : 1;
```

[↑ Back to docs](common_h_docs.md)

### `span`

```
  /**
   * number of rows that the header row spans. If 0 or 1, header is assumed to span 1 row
   * otherwise, set to number > 1 to span multiple row...
```

[↑ Back to docs](common_h_docs.md)

### `spans`

```
  /**
   * number of rows that the header row spans. If 0 or 1, header is assumed to span 1 row
   * otherwise, set to number > 1 to span multiple row...
```

[↑ Back to docs](common_h_docs.md)

### `special`

```
   * be output as text (csv, json etc), by indicating whether the cell contents may
   * require special handling. For example, if the caller will out...
```

[↑ Back to docs](common_h_docs.md)

### `specifically`

```
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensure
   ...
```

[↑ Back to docs](common_h_docs.md)

### `specified`

```
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
   */
```

[↑ Back to docs](common_h_docs.md)

### `specifies`

```
  /**
   * If caller specifies its own buffer, this should be its size
   * Otherwise, this can be specified as the size of the internal buffer that
```

[↑ Back to docs](common_h_docs.md)

### `specify`

```
  /**
   * Caller can specify its own read function for fetching data to be parsed
   * If not specified, the default value is `fread()`
```

[↑ Back to docs](common_h_docs.md)

### `sqlite3`

```
   * If non-zero, automatically apply overwrites located in
   * /path/to/.zsv/data/my-data.csv/overwrite.sqlite3 for a given
   * input /path/to/my-d...
```

[↑ Back to docs](common_h_docs.md)

### `stdin`

```
   * Caller can specify its own stream that is passed to the read function
   * If not specified, the default value is stdin
   */
```

[↑ Back to docs](common_h_docs.md)

### `str`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `stream`

```
  /**
   * Caller can specify its own stream that is passed to the read function
   * If not specified, the default value is stdin
```

[↑ Back to docs](common_h_docs.md)

### `struct`

```
 */
typedef struct zsv_scanner *zsv_parser;

```

[↑ Back to docs](common_h_docs.md)

### `structure`

```
 * data from the calling code is passed to the zsv library
 * via the `zsv_overwrite_data` structure
 */
```

[↑ Back to docs](common_h_docs.md)

### `subject`

```
   * Otherwise, this can be specified as the size of the internal buffer that
   * will be created, subject to increase if/as appropriate if max_row_s...
```

[↑ Back to docs](common_h_docs.md)

### `subsequent`

```
   * `overflow_row_handler()` called twice, after parsing `X,YY` and `YYY`,
   * before the subsequent row is parsed
   *
```

[↑ Back to docs](common_h_docs.md)

### `such`

```
   * that option values set in the command invocation take priority over
   * default values, or values saved in related property values such as
   * ...
```

[↑ Back to docs](common_h_docs.md)


## T

### `Tai`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `The`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `tab`

```
  /**
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
```

[↑ Back to docs](common_h_docs.md)

### `take`

```
   * specifically set in the command invocation and is used to ensure
   * that option values set in the command invocation take priority over
   * de...
```

[↑ Back to docs](common_h_docs.md)

### `terminated`

```
  /**
   * address of cell contents (not null-terminated)
   */
```

[↑ Back to docs](common_h_docs.md)

### `text`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `than`

```
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
   * defaults to comma
```

[↑ Back to docs](common_h_docs.md)

### `that`

```
  /**
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
```

[↑ Back to docs](common_h_docs.md)

### `the`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `then`

```
  /**
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
```

[↑ Back to docs](common_h_docs.md)

### `there`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `this`

```
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
   */
```

[↑ Back to docs](common_h_docs.md)

### `through`

```
   * The most common usage pattern is to omit the cell handler, and just loop
   * through each cell in the `row_handler`. But if you prefer, you can ...
```

[↑ Back to docs](common_h_docs.md)

### `timestamp`

```
  size_t col_ix; // 0-based
  size_t timestamp;
  struct zsv_cell val;
```

[↑ Back to docs](common_h_docs.md)

### `together`

```
   * Optional cell-level values that overwrite data returned to the caller by the API
   * Use when not using overwrite_auto together with zsv_new_wit...
```

[↑ Back to docs](common_h_docs.md)

### `too`

```
  /**
   * If a row was too long to fit in the allocated memory, then
   * if `overflow_row_handler` is set, it will be called after the remaining
```

[↑ Back to docs](common_h_docs.md)

### `treat`

```
  /**
   * no_quotes: if > 0, this flag indicates that the parser should treat double-quotes
   * just like any ordinary character
```

[↑ Back to docs](common_h_docs.md)

### `treated`

```
   * if the actual data does not have a header row with column names, the caller
   * should provide one (in CSV format) which will be treated as if i...
```

[↑ Back to docs](common_h_docs.md)

### `twice`

```
   * then `row_handler()` will be called after parsing `XXXX,` and
   * `overflow_row_handler()` called twice, after parsing `X,YY` and `YYY`,
   * be...
```

[↑ Back to docs](common_h_docs.md)

### `type`

```
/**
 * `zsv_parser` is the type of a zsv parser handle
 */
```

[↑ Back to docs](common_h_docs.md)

### `typedef`

```
 */
typedef struct zsv_scanner *zsv_parser;

```

[↑ Back to docs](common_h_docs.md)

### `typically`

```
  /**
   * delimiter: typically a comma or tab
   * can be any char other than newline, form feed or quote
```

[↑ Back to docs](common_h_docs.md)


## U

### `UTF8`

```
  /**
   * by default, zsv ignores malformed UTF8; set malformed_utf8_replace to
   * a value between 1 and 127 to replace malformed UTF8 with that si...
```

[↑ Back to docs](common_h_docs.md)

### `Use`

```
   * Optional cell-level values that overwrite data returned to the caller by the API
   * Use when not using overwrite_auto together with zsv_new_wit...
```

[↑ Back to docs](common_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `unprocessed`

```
  struct zsv_cell old_value;
  char have; // 1 = we have unprocessed overwrites
};
```

[↑ Back to docs](common_h_docs.md)

### `unsigned`

```
   */
  unsigned char *str;

```

[↑ Back to docs](common_h_docs.md)

### `untouched`

```
   * char, to ZSV_MALFORMED_UTF8_REMOVE to remove
   * or ZSV_MALFORMED_UTF8_DO_NOT_REPLACE to explicitly leave untouched
   */
```

[↑ Back to docs](common_h_docs.md)

### `updates`

```
    /**
     * Progress callback, called periodically to provide progress updates
     */
```

[↑ Back to docs](common_h_docs.md)

### `usage`

```
   * Callback that is called immediately after a cell is parsed.
   * The most common usage pattern is to omit the cell handler, and just loop
   * th...
```

[↑ Back to docs](common_h_docs.md)

### `use`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `used`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `using`

```
   * This flag is only used by zsv_new_with_properties()
   * if using zsv_new(), this flag is ignored (use the `overwrite` structure instead)
   */
```

[↑ Back to docs](common_h_docs.md)

### `utf8_value`

```
   */
  void (*cell_handler)(void *ctx, unsigned char *utf8_value, size_t len);

```

[↑ Back to docs](common_h_docs.md)


## V

### `val`

```
  zsv_status_no_more_input,
  zsv_status_invalid_option,
  zsv_status_memory,
```

[↑ Back to docs](common_h_docs.md)

### `value`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `values`

```
  /**
   * bitfield values for `quoted` flags
   */
```

[↑ Back to docs](common_h_docs.md)

### `verbose`

```
  /**
   * flag to print more verbose messages to the console
   * cli option: -v,--verbose
```

[↑ Back to docs](common_h_docs.md)

### `via`

```
 * data from the calling code is passed to the zsv library
 * via the `zsv_overwrite_data` structure
 */
```

[↑ Back to docs](common_h_docs.md)

### `void`

```

typedef size_t (*zsv_generic_write)(const void *restrict, size_t, size_t, void *);
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_...
```

[↑ Back to docs](common_h_docs.md)


## W

### `Wong`

```
/*
 * Copyright (C) 2021 Tai Chi Minh Ralph Eastwood, Matt Wong and Guarnerix dba Liquidaty
 * All rights reserved
```

[↑ Back to docs](common_h_docs.md)

### `was`

```
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER...
```

[↑ Back to docs](common_h_docs.md)

### `way`

```
  /**
   * maximum row size can be used as an alternative way to specify the
   * internal buffer size, which will be at least as large as max_row_siz...
```

[↑ Back to docs](common_h_docs.md)

### `were`

```
  /**
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensu...
```

[↑ Back to docs](common_h_docs.md)

### `what`

```
  /**
   * `overrides` is a bitfield that indicates what ZSV options, if any, were
   * specifically set in the command invocation and is used to ensu...
```

[↑ Back to docs](common_h_docs.md)

### `when`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `where`

```
   * Callback that is called for each row that is parsed. In most use cases,
   * this is where most of the code logic resides
   */
```

[↑ Back to docs](common_h_docs.md)

### `whether`

```
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether the c...
```

[↑ Back to docs](common_h_docs.md)

### `which`

```
   * maximum row size can be used as an alternative way to specify the
   * internal buffer size, which will be at least as large as max_row_size * 2
...
```

[↑ Back to docs](common_h_docs.md)

### `will`

```
  /**
   * quoted flags enable additional efficiency, in particular when input data will
   * be output as text (csv, json etc), by indicating whether...
```

[↑ Back to docs](common_h_docs.md)

### `with`

```
   * call was anticipated. Because this scenario occurs so infrequently, we
   * decided to keep it simple with a single callback. But we may reconsid...
```

[↑ Back to docs](common_h_docs.md)

### `would`

```
   *
   * Note: we considered adding a callback that would be called before the initial
   * `row_handler()` call, in the event that a subsequent `ove...
```

[↑ Back to docs](common_h_docs.md)


## X

### `XXXX`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `XXXXX`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)


## Y

### `YYY`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `YYYYY`

```
   * portion of the row is parsed. For example, if a row consists of
   * XXXXX,YYYYY and there is only enough memory to hold XXXX
   * then `row_hand...
```

[↑ Back to docs](common_h_docs.md)

### `you`

```
   * The most common usage pattern is to omit the cell handler, and just loop
   * through each cell in the `row_handler`. But if you prefer, you can ...
```

[↑ Back to docs](common_h_docs.md)


## Z

### `ZSV`

```

#ifndef ZSV_COMMON_H
#define ZSV_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_BEGIN_DECL`

```
#ifdef __cplusplus
#define ZSV_BEGIN_DECL extern "C" {
#define ZSV_END_DECL }
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_COMMON_H`

```

#ifndef ZSV_COMMON_H
#define ZSV_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_END_DECL`

```
#define ZSV_BEGIN_DECL extern "C" {
#define ZSV_END_DECL }
#else
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_EXTRAS`

```
  zsv_status_done = 100
#ifdef ZSV_EXTRAS
    ,
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_MALFORMED_UTF8_DO_NOT_REPLACE`

```
   * char, to ZSV_MALFORMED_UTF8_REMOVE to remove
   * or ZSV_MALFORMED_UTF8_DO_NOT_REPLACE to explicitly leave untouched
   */
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_MALFORMED_UTF8_REMOVE`

```
   * a value between 1 and 127 to replace malformed UTF8 with that single
   * char, to ZSV_MALFORMED_UTF8_REMOVE to remove
   * or ZSV_MALFORMED_UTF8...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_MIN_SCANNER_BUFFSIZE`

```
   * Caller can specify its own buffer for the parser to use of at least
   * ZSV_MIN_SCANNER_BUFFSIZE (4096) in size. If not provided, an internal
  ...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_CLOSED`

```
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_EMBEDDED`

```
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV_PARSER_QUOTE_EMBEDDED 8 /* value contains dbl-quote */
#de...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_NEEDED`

```
#define ZSV_PARSER_QUOTE_CLOSED 2   /* value was quoted */
#define ZSV_PARSER_QUOTE_NEEDED 4   /* value contains delimiter or dbl-quote */
#define ZSV...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_NONE`

```
   */
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by pars...
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_PENDING`

```
#define ZSV_PARSER_QUOTE_EMBEDDED 8 /* value contains dbl-quote */
#define ZSV_PARSER_QUOTE_PENDING 16 /* only used internally by parser */
  /**
```

[↑ Back to docs](common_h_docs.md)

### `ZSV_PARSER_QUOTE_UNCLOSED`

```
#define ZSV_PARSER_QUOTE_NONE 0     /* content does not need to be quoted */
#define ZSV_PARSER_QUOTE_UNCLOSED 1 /* only used internally by parser */
...
```

[↑ Back to docs](common_h_docs.md)

### `zero`

```
 * @param cumulative_row_count number of input rows read so far
 * @return zero to continue processing, non-zero to cancel parse
 */
```

[↑ Back to docs](common_h_docs.md)

### `zsv`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](common_h_docs.md)

### `zsv_cell`

```
 */
struct zsv_cell {
  /**
```

[↑ Back to docs](common_h_docs.md)

### `zsv_completed_callback`

```
 */
typedef void (*zsv_completed_callback)(void *ctx, int code);

```

[↑ Back to docs](common_h_docs.md)

### `zsv_finish`

```
    /**
     * Optional callback. If set, it is called by zsv_finish()
     */
```

[↑ Back to docs](common_h_docs.md)

### `zsv_generic_read`

```
typedef size_t (*zsv_generic_write)(const void *restrict, size_t, size_t, void *);
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_t...
```

[↑ Back to docs](common_h_docs.md)

### `zsv_generic_seek`

```
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_t size, void * __restrict__);
typedef int (*zsv_generic_seek)(void *, long, int);

```

[↑ Back to docs](common_h_docs.md)

### `zsv_generic_write`

```

typedef size_t (*zsv_generic_write)(const void *restrict, size_t, size_t, void *);
typedef size_t (*zsv_generic_read)(void *restrict, size_t n, size_...
```

[↑ Back to docs](common_h_docs.md)

### `zsv_get_cell`

```
/**
 * Structure returned by `zsv_get_cell()` for fetching a parsed CSV cell value
 */
```

[↑ Back to docs](common_h_docs.md)

### `zsv_get_empty_header_rows`

```
   * by default, zsv ignores empty header rows; the number of ignored rows
   * can be fetched via `zsv_get_empty_header_rows()`). To disable this
   ...
```

[↑ Back to docs](common_h_docs.md)

### `zsv_index_seek`

```
   * Caller can specify its own seek function for setting the file position
   * with zsv_index_seek. If not specified, the default value is `fseek()`...
```

[↑ Back to docs](common_h_docs.md)

### `zsv_new`

```
   *
   * This flag is only used by zsv_new_with_properties()
   * if using zsv_new(), this flag is ignored (use the `overwrite` structure instead)
```

[↑ Back to docs](common_h_docs.md)

### `zsv_new_with_properties`

```
   *
   * This flag is only used by zsv_new_with_properties()
   * if using zsv_new(), this flag is ignored (use the `overwrite` structure instead)
```

[↑ Back to docs](common_h_docs.md)

### `zsv_opt_overwrite`

```

struct zsv_opt_overwrite {
  void *ctx;
```

[↑ Back to docs](common_h_docs.md)

### `zsv_opts`

```

struct zsv_opts {
  /**
```

[↑ Back to docs](common_h_docs.md)

### `zsv_overwrite_data`

```
 * data from the calling code is passed to the zsv library
 * via the `zsv_overwrite_data` structure
 */
```

[↑ Back to docs](common_h_docs.md)

### `zsv_parser`

```
/**
 * `zsv_parser` is the type of a zsv parser handle
 */
```

[↑ Back to docs](common_h_docs.md)

### `zsv_progress_callback`

```
 */
typedef int (*zsv_progress_callback)(void *ctx, size_t cumulative_row_count);

```

[↑ Back to docs](common_h_docs.md)

### `zsv_scanner`

```
 */
typedef struct zsv_scanner *zsv_parser;

```

[↑ Back to docs](common_h_docs.md)

### `zsv_status`

```

enum zsv_status {
  zsv_status_ok = 0,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_cancelled`

```
  zsv_status_ok = 0,
  zsv_status_cancelled,
  zsv_status_no_more_input,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_done`

```
  zsv_status_row,
  zsv_status_done = 100
#ifdef ZSV_EXTRAS
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_error`

```
  zsv_status_memory,
  zsv_status_error,
  zsv_status_row,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_invalid_option`

```
  zsv_status_no_more_input,
  zsv_status_invalid_option,
  zsv_status_memory,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_max_rows_read`

```
    ,
  zsv_status_max_rows_read = 999
#endif
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_memory`

```
  zsv_status_invalid_option,
  zsv_status_memory,
  zsv_status_error,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_no_more_input`

```
  zsv_status_cancelled,
  zsv_status_no_more_input,
  zsv_status_invalid_option,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_ok`

```
enum zsv_status {
  zsv_status_ok = 0,
  zsv_status_cancelled,
```

[↑ Back to docs](common_h_docs.md)

### `zsv_status_row`

```
  zsv_status_error,
  zsv_status_row,
  zsv_status_done = 100
```

[↑ Back to docs](common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
