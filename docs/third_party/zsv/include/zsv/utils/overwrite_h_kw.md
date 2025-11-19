# Keywords Index: overwrite.h

**Source:** `third_party/zsv/include/zsv/utils/overwrite.h`
**Total Keywords:** 116

---


## A

### `already`

```
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and column",
   */
```

[↑ Back to docs](overwrite_h_docs.md)

### `alternative`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)

### `and`

```
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and column",
   */
```

[↑ Back to docs](overwrite_h_docs.md)

### `app`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `apply`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `approach`

```
 *
 * This approach is used by app/echo.c
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `are`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)

### `assume`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)

### `author_ix`

```
  char *src;
  size_t author_ix;
  size_t timestamp_ix;
```

[↑ Back to docs](overwrite_h_docs.md)


## C

### `CSV`

```
 * source from which to fetch overwrite data.
 * The specified source can be a sqlite3 file or a CSV file
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `can`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)

### `char`

```
struct zsv_overwrite_ctx {
  char *src;
  size_t author_ix;
```

[↑ Back to docs](overwrite_h_docs.md)

### `cli`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `code`

```
 * - zsv_status_no_more_input if no overwrite file was found
 * - a different status code on error
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `col`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `column`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `columns`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)

### `const`

```
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
  } sqlite3;
```

[↑ Back to docs](overwrite_h_docs.md)

### `csv`

```
    zsv_parser parser;
  } csv;
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `csv_filename`

```
 */
enum zsv_status zsv_overwrite_auto(struct zsv_opts *opts, const char *csv_filename);

```

[↑ Back to docs](overwrite_h_docs.md)

### `ctx`

```

struct zsv_overwrite_ctx {
  char *src;
```

[↑ Back to docs](overwrite_h_docs.md)


## D

### `data`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `define`

```
#ifndef ZSV_OVERWRITE_H
#define ZSV_OVERWRITE_H

```

[↑ Back to docs](overwrite_h_docs.md)

### `different`

```
 * - zsv_status_no_more_input if no overwrite file was found
 * - a different status code on error
 *
```

[↑ Back to docs](overwrite_h_docs.md)


## E

### `easiest`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `echo`

```
 *
 * This approach is used by app/echo.c
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `either`

```
struct zsv_overwrite_opts {
  /* src may be either:
   *
```

[↑ Back to docs](overwrite_h_docs.md)

### `enable`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](overwrite_h_docs.md)

### `enum`

```
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](overwrite_h_docs.md)

### `error`

```
 * - zsv_status_no_more_input if no overwrite file was found
 * - a different status code on error
 *
```

[↑ Back to docs](overwrite_h_docs.md)


## F

### `FILE`

```
  struct {
    FILE *f;
    zsv_parser parser;
```

[↑ Back to docs](overwrite_h_docs.md)

### `fetch`

```
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
 * The specified source can be a ...
```

[↑ Back to docs](overwrite_h_docs.md)

### `file`

```
  struct {
    char *filename;
    sqlite3 *db;
```

[↑ Back to docs](overwrite_h_docs.md)

### `filename`

```
  struct {
    char *filename;
    sqlite3 *db;
```

[↑ Back to docs](overwrite_h_docs.md)

### `found`

```
 * zsv_overwrite_auto() returns:
 * - zsv_status_done if a valid overwrite file was found
 * - zsv_status_no_more_input if no overwrite file was found
```

[↑ Back to docs](overwrite_h_docs.md)

### `from`

```
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
 * The specified source can be a ...
```

[↑ Back to docs](overwrite_h_docs.md)

### `function`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)


## G

### `given`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)


## H

### `header`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)


## I

### `ifndef`

```
#ifndef ZSV_OVERWRITE_H
#define ZSV_OVERWRITE_H
```

[↑ Back to docs](overwrite_h_docs.md)

### `include`

```

#include <sqlite3.h>

```

[↑ Back to docs](overwrite_h_docs.md)

### `input`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)

### `is`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)


## L

### `located`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)


## M

### `may`

```
struct zsv_overwrite_opts {
  /* src may be either:
   *
```

[↑ Back to docs](overwrite_h_docs.md)


## N

### `named`

```
 * located at /path/to/.zsv/data/my-data.csv/overwrite.sqlite3
 * in a table named 'overwrites'
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `next`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)


## O

### `odata`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `old_value_ix`

```
  size_t timestamp_ix;
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
```

[↑ Back to docs](overwrite_h_docs.md)

### `option`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `opts`

```
 */
enum zsv_status zsv_overwrite_auto(struct zsv_opts *opts, const char *csv_filename);

```

[↑ Back to docs](overwrite_h_docs.md)

### `order`

```
   *
   * e.g. sqlite3:///path/to/my-overwritedb.sqlite3?sql=select row, column, value from overwrites order by row, column",
   *
```

[↑ Back to docs](overwrite_h_docs.md)

### `overwrite`

```

struct zsv_overwrite_ctx {
  char *src;
```

[↑ Back to docs](overwrite_h_docs.md)

### `overwritedb`

```
   *
   * e.g. sqlite3:///path/to/my-overwritedb.sqlite3?sql=select row, column, value from overwrites order by row, column",
   *
```

[↑ Back to docs](overwrite_h_docs.md)

### `overwrites`

```
 * located at /path/to/.zsv/data/my-data.csv/overwrite.sqlite3
 * in a table named 'overwrites'
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `own`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)


## P

### `parser`

```
    FILE *f;
    zsv_parser parser;
  } csv;
```

[↑ Back to docs](overwrite_h_docs.md)

### `path`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)


## Q

### `query`

```
   * 1. sqlite3 file source:
   *    sqlite3://<filename>[?sql=<query>]",
   *
```

[↑ Back to docs](overwrite_h_docs.md)


## R

### `returns`

```
 *
 * zsv_overwrite_auto() returns:
 * - zsv_status_done if a valid overwrite file was found
```

[↑ Back to docs](overwrite_h_docs.md)

### `row`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `row_ix`

```
  } sqlite3;
  size_t row_ix;
};
```

[↑ Back to docs](overwrite_h_docs.md)

### `rows`

```
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and column",
   */
```

[↑ Back to docs](overwrite_h_docs.md)


## S

### `select`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `size_t`

```
  char *src;
  size_t author_ix;
  size_t timestamp_ix;
```

[↑ Back to docs](overwrite_h_docs.md)

### `sorted`

```
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and column",
   */
```

[↑ Back to docs](overwrite_h_docs.md)

### `source`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)

### `specified`

```
 * source from which to fetch overwrite data.
 * The specified source can be a sqlite3 file or a CSV file
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `specify`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)

### `sql`

```

#include <sqlite3.h>

```

[↑ Back to docs](overwrite_h_docs.md)

### `sqlite3`

```

#include <sqlite3.h>

```

[↑ Back to docs](overwrite_h_docs.md)

### `sqlite3_stmt`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `src`

```
struct zsv_overwrite_ctx {
  char *src;
  size_t author_ix;
```

[↑ Back to docs](overwrite_h_docs.md)

### `status`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `stmt`

```
    sqlite3 *db;
    sqlite3_stmt *stmt; // select row, column, overwrite
    const char *sql;
```

[↑ Back to docs](overwrite_h_docs.md)

### `struct`

```

struct zsv_overwrite_ctx {
  char *src;
```

[↑ Back to docs](overwrite_h_docs.md)

### `support`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)


## T

### `The`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `This`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `table`

```
 * located at /path/to/.zsv/data/my-data.csv/overwrite.sqlite3
 * in a table named 'overwrites'
 *
```

[↑ Back to docs](overwrite_h_docs.md)

### `that`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)

### `the`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `timestamp_ix`

```
  size_t author_ix;
  size_t timestamp_ix;
  size_t old_value_ix;
```

[↑ Back to docs](overwrite_h_docs.md)

### `type`

```
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](overwrite_h_docs.md)


## U

### `use`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `used`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)


## V

### `val`

```
  size_t timestamp_ix;
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
```

[↑ Back to docs](overwrite_h_docs.md)

### `valid`

```
 * zsv_overwrite_auto() returns:
 * - zsv_status_done if a valid overwrite file was found
 * - zsv_status_no_more_input if no overwrite file was found
```

[↑ Back to docs](overwrite_h_docs.md)

### `value`

```
  size_t timestamp_ix;
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
```

[↑ Back to docs](overwrite_h_docs.md)

### `via`

```
 *
 * This function is used in app/cli.c via the --apply-overwrites option
 */
```

[↑ Back to docs](overwrite_h_docs.md)

### `void`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)


## W

### `was`

```
 * zsv_overwrite_auto() returns:
 * - zsv_status_done if a valid overwrite file was found
 * - zsv_status_no_more_input if no overwrite file was found
```

[↑ Back to docs](overwrite_h_docs.md)

### `way`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `where`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)

### `which`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)

### `will`

```
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assume an...
```

[↑ Back to docs](overwrite_h_docs.md)

### `with`

```
   *   /path/to/file.csv",
   * where the CSV columns are row,col,val (in that order, with a header row),
   * and rows already-sorted by row and colu...
```

[↑ Back to docs](overwrite_h_docs.md)


## Y

### `you`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)

### `your`

```
/**
 * As an alternative to zsv_overwrite_auto(), you can specify your own
 * source from which to fetch overwrite data.
```

[↑ Back to docs](overwrite_h_docs.md)


## Z

### `ZSV_OVERWRITE_H`

```
#ifndef ZSV_OVERWRITE_H
#define ZSV_OVERWRITE_H
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv`

```

struct zsv_overwrite_ctx {
  char *src;
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_opts`

```
 */
enum zsv_status zsv_overwrite_auto(struct zsv_opts *opts, const char *csv_filename);

```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_auto`

```
/**
 * The easiest way to enable overwrite support is to use zsv_overwrite_auto()
 * which, given an input located at /path/to/my-data.csv, will assum...
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_context_delete`

```
enum zsv_status zsv_overwrite_open(void *h);
enum zsv_status zsv_overwrite_context_delete(void *h);

```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_context_new`

```

void *zsv_overwrite_context_new(struct zsv_overwrite_opts *);
enum zsv_status zsv_overwrite_next(void *h, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_ctx`

```

struct zsv_overwrite_ctx {
  char *src;
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_data`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_next`

```
void *zsv_overwrite_context_new(struct zsv_overwrite_opts *);
enum zsv_status zsv_overwrite_next(void *h, struct zsv_overwrite_data *odata);
enum zsv_...
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_open`

```
enum zsv_status zsv_overwrite_next(void *h, struct zsv_overwrite_data *odata);
enum zsv_status zsv_overwrite_open(void *h);
enum zsv_status zsv_overwr...
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_opts`

```
 */
struct zsv_overwrite_opts {
  /* src may be either:
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_overwrite_type`

```
  size_t old_value_ix;
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_parser`

```
    FILE *f;
    zsv_parser parser;
  } csv;
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_status`

```
  // enum zsv_overwrite_type type;
  enum zsv_status (*next)(void *ctx, struct zsv_overwrite_data *odata);
  struct {
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_status_done`

```
 * zsv_overwrite_auto() returns:
 * - zsv_status_done if a valid overwrite file was found
 * - zsv_status_no_more_input if no overwrite file was found
```

[↑ Back to docs](overwrite_h_docs.md)

### `zsv_status_no_more_input`

```
 * - zsv_status_done if a valid overwrite file was found
 * - zsv_status_no_more_input if no overwrite file was found
 * - a different status code on ...
```

[↑ Back to docs](overwrite_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
