# Keywords Index: sheet.h

**Source:** `third_party/zsv/include/zsv/ext/sheet.h`
**Total Keywords:** 142

---


## A

### `after`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `and`

```

/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;
```

[↑ Back to docs](sheet_h_docs.md)

### `are`

```
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `available`

```
  /**
   * This is called each time a row is parsed and available.
   *
```

[↑ Back to docs](sheet_h_docs.md)


## B

### `background`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `been`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `best`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)

### `block`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `blocked`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)


## C

### `Called`

```
  /**
   * Called when the parser has no more data or was cancelled.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `Caller`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `calculation`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `called`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `can`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `cancelled`

```
  /**
   * Called when the parser has no more data or was cancelled.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `col`

```

struct zsvsheet_rowcol {
  size_t row;
```

[↑ Back to docs](sheet_h_docs.md)

### `complete`

```
   *
   * This can be used to free resources, complete a calculation or to write out one
   * or more final rows.
```

[↑ Back to docs](sheet_h_docs.md)

### `context`

```

typedef struct zsvsheet_proc_context *zsvsheet_proc_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `contribute`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `could`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)

### `custom`

```

/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;
```

[↑ Back to docs](sheet_h_docs.md)


## D

### `data`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `define`

```
#ifndef ZSVSHEET_H
#define ZSVSHEET_H

```

[↑ Back to docs](sheet_h_docs.md)

### `display`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `does`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `doing`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `done`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)


## E

### `each`

```
  /**
   * This is called each time a row is parsed and available.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `end`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](sheet_h_docs.md)

### `enum`

```

typedef enum zsvsheet_status {
  zsvsheet_status_ok = 0,
```

[↑ Back to docs](sheet_h_docs.md)

### `even`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)

### `executed`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `execution`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `ext_sheet_transformation_parser`

```
   *
   * The parser can be retrieved with ext_sheet_transformation_parser(trn),
   * the output file writer can be retrieved with ext_sheet_transform...
```

[↑ Back to docs](sheet_h_docs.md)

### `ext_sheet_transformation_user_context`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `ext_sheet_transformation_writer`

```
   * The parser can be retrieved with ext_sheet_transformation_parser(trn),
   * the output file writer can be retrieved with ext_sheet_transformation...
```

[↑ Back to docs](sheet_h_docs.md)


## F

### `For`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `file`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `files`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `final`

```
   * This can be used to free resources, complete a calculation or to write out one
   * or more final rows.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `flush`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)

### `for`

```

typedef struct zsvsheet_transformation *zsvsheet_transformation;
/**
```

[↑ Back to docs](sheet_h_docs.md)

### `free`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)


## H

### `handler`

```

/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;
```

[↑ Back to docs](sheet_h_docs.md)

### `has`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `header`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)


## I

### `ifndef`

```
#ifndef ZSVSHEET_H
#define ZSVSHEET_H
```

[↑ Back to docs](sheet_h_docs.md)

### `immediately`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `input`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `inputs`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)

### `inside`

```
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operation do...
```

[↑ Back to docs](sheet_h_docs.md)

### `int`

```
/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;

```

[↑ Back to docs](sheet_h_docs.md)


## L

### `larger`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `library`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `long`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)


## M

### `main`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `may`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `more`

```
  /**
   * Called when the parser has no more data or was cancelled.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `moved`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)


## N

### `NULL`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `Note`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `new`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `not`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)


## O

### `Once`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `Otherwise`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)

### `on_done`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `one`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `ones`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `operation`

```
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operation do...
```

[↑ Back to docs](sheet_h_docs.md)

### `options`

```
/**
 * Transformation options passed to zsvsheet_push_transformation
 */
```

[↑ Back to docs](sheet_h_docs.md)

### `out`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `output`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)


## P

### `parsed`

```
  /**
   * This is called each time a row is parsed and available.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `parser`

```
   *
   * The parser can be retrieved with ext_sheet_transformation_parser(trn),
   * the output file writer can be retrieved with ext_sheet_transform...
```

[↑ Back to docs](sheet_h_docs.md)

### `partial`

```
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `passed`

```
/**
 * Transformation options passed to zsvsheet_push_transformation
 */
```

[↑ Back to docs](sheet_h_docs.md)

### `produce`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)


## R

### `reduction`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `resources`

```
   *
   * This can be used to free resources, complete a calculation or to write out one
   * or more final rows.
```

[↑ Back to docs](sheet_h_docs.md)

### `results`

```
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `retrieved`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `row`

```
  /**
   * This is called each time a row is parsed and available.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `row_handler`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)

### `rows`

```
   * This can be used to free resources, complete a calculation or to write out one
   * or more final rows.
   *
```

[↑ Back to docs](sheet_h_docs.md)


## S

### `sheet`

```

/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;
```

[↑ Back to docs](sheet_h_docs.md)

### `size_t`

```
struct zsvsheet_rowcol {
  size_t row;
  size_t col;
```

[↑ Back to docs](sheet_h_docs.md)

### `small`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `some`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `something`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `stored`

```
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `struct`

```

typedef struct zsvsheet_proc_context *zsvsheet_proc_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `supplied`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)


## T

### `The`

```
   *
   * The parser can be retrieved with ext_sheet_transformation_parser(trn),
   * the output file writer can be retrieved with ext_sheet_transform...
```

[↑ Back to docs](sheet_h_docs.md)

### `This`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `Transformation`

```
/**
 * Transformation options passed to zsvsheet_push_transformation
 */
```

[↑ Back to docs](sheet_h_docs.md)

### `take`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)

### `that`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `the`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `then`

```
   * it will be done in a background thread. So if an operation done inside this handler
   * can take a long time even on small inputs then it could ...
```

[↑ Back to docs](sheet_h_docs.md)

### `this`

```
   *
   * For small input files this may be executed in the main thread, for larger ones
   * it will be done in a background thread. So if an operati...
```

[↑ Back to docs](sheet_h_docs.md)

### `thread`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `time`

```
  /**
   * This is called each time a row is parsed and available.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `trn`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `typedef`

```
/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;

```

[↑ Back to docs](sheet_h_docs.md)


## U

### `unless`

```
   *
   * This is free'd by the library after on_done is called unless it is NULL.
   */
```

[↑ Back to docs](sheet_h_docs.md)

### `until`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `used`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `user_context`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)


## V

### `void`

```

typedef void *zsvsheet_buffer_t;
// int zsvsheet_ext_keypress(zsvsheet_proc_context_t);
```

[↑ Back to docs](sheet_h_docs.md)


## W

### `waiting`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `was`

```
  /**
   * Called when the parser has no more data or was cancelled.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `when`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `where`

```
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `which`

```
   *
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler a...
```

[↑ Back to docs](sheet_h_docs.md)

### `will`

```
   * it is best to write out a header row in the row_handler and flush the writer. Otherwise the
   * main thread will be blocked waiting for somethin...
```

[↑ Back to docs](sheet_h_docs.md)

### `with`

```
  /**
   * Caller supplied context; can be retrieved with ext_sheet_transformation_user_context(trn).
   *
```

[↑ Back to docs](sheet_h_docs.md)

### `write`

```
   *
   * It can be used to write out a new row immediately or contribute to a calculation
   * where the partial results are stored in the context.
```

[↑ Back to docs](sheet_h_docs.md)

### `writer`

```
   * Note that when doing a reduction which does not produce output until the end;
   * it is best to write out a header row in the row_handler and fl...
```

[↑ Back to docs](sheet_h_docs.md)

### `written`

```
   *
   * Once some data has been written to the output file execution is moved to a background thread.
   *
```

[↑ Back to docs](sheet_h_docs.md)


## Z

### `ZSVSHEET_H`

```
#ifndef ZSVSHEET_H
#define ZSVSHEET_H
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_buffer_t`

```

typedef void *zsvsheet_buffer_t;
// int zsvsheet_ext_keypress(zsvsheet_proc_context_t);
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_buffer_transformation_opts`

```
 */
struct zsvsheet_buffer_transformation_opts {
  /**
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_context`

```

typedef struct zsvsheet_context *zsvsheet_context_t;
typedef struct zsvsheet_subcommand_context *zsvsheet_subcommand_context_t;
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_context_t`

```

typedef struct zsvsheet_context *zsvsheet_context_t;
typedef struct zsvsheet_subcommand_context *zsvsheet_subcommand_context_t;
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_ext_keypress`

```
typedef void *zsvsheet_buffer_t;
// int zsvsheet_ext_keypress(zsvsheet_proc_context_t);

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_proc_context`

```

typedef struct zsvsheet_proc_context *zsvsheet_proc_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_proc_context_t`

```

typedef struct zsvsheet_proc_context *zsvsheet_proc_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_proc_id_t`

```
/* custom sheet handler id */
typedef int zsvsheet_proc_id_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_push_transformation`

```
/**
 * Transformation options passed to zsvsheet_push_transformation
 */
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_rowcol`

```

struct zsvsheet_rowcol {
  size_t row;
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status`

```

typedef enum zsvsheet_status {
  zsvsheet_status_ok = 0,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_busy`

```
  zsvsheet_status_exit,
  zsvsheet_status_busy,
} zsvsheet_status;
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_duplicate`

```
  zsvsheet_status_ignore,
  zsvsheet_status_duplicate,
  zsvsheet_status_memory,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_error`

```
  zsvsheet_status_ok = 0,
  zsvsheet_status_error,
  zsvsheet_status_ignore,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_exit`

```
  zsvsheet_status_memory,
  zsvsheet_status_exit,
  zsvsheet_status_busy,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_ignore`

```
  zsvsheet_status_error,
  zsvsheet_status_ignore,
  zsvsheet_status_duplicate,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_memory`

```
  zsvsheet_status_duplicate,
  zsvsheet_status_memory,
  zsvsheet_status_exit,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_status_ok`

```
typedef enum zsvsheet_status {
  zsvsheet_status_ok = 0,
  zsvsheet_status_error,
```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_subcommand_context`

```
typedef struct zsvsheet_context *zsvsheet_context_t;
typedef struct zsvsheet_subcommand_context *zsvsheet_subcommand_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_subcommand_context_t`

```
typedef struct zsvsheet_context *zsvsheet_context_t;
typedef struct zsvsheet_subcommand_context *zsvsheet_subcommand_context_t;

```

[↑ Back to docs](sheet_h_docs.md)

### `zsvsheet_transformation`

```

typedef struct zsvsheet_transformation *zsvsheet_transformation;
/**
```

[↑ Back to docs](sheet_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
