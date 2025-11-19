# Keywords Index: ext.h

**Source:** `third_party/zsv/include/zsv/ext.h`
**Total Keywords:** 392

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](ext_h_docs.md)

### `abort`

```
  enum zsv_status (*parse_more)(struct zsv_scanner *scanner);
  void (*abort)(struct zsv_scanner *scanner);
  size_t (*cell_count)(zsv_parser parser);
```

[↑ Back to docs](ext_h_docs.md)

### `about`

```
  /**
   * Get info about a buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `act`

```
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that can cancel or allow other handlers to...
```

[↑ Back to docs](ext_h_docs.md)

### `add`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `additional`

```
 * extensions, and which are passed from ZSV to the extension via the
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * exten...
```

[↑ Back to docs](ext_h_docs.md)

### `address`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `addresses`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `allocates`

```
  /**
   * convenience function that calls ext_args_to_opts, allocates parser,
   * sets custom ctx, runs parser, and de-allocates parser
```

[↑ Back to docs](ext_h_docs.md)

### `allow`

```
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that ...
```

[↑ Back to docs](ext_h_docs.md)

### `already`

```
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further error mess...
```

[↑ Back to docs](ext_h_docs.md)

### `alternative`

```
  /**
   * As an alternative to `ext_parse_all()`, for more granular control:
   * ```
```

[↑ Back to docs](ext_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `any`

```
 * @file ext.h
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
```

[↑ Back to docs](ext_h_docs.md)

### `api`

```
 * @file ext.h
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
```

[↑ Back to docs](ext_h_docs.md)

### `are`

```
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
 * cus...
```

[↑ Back to docs](ext_h_docs.md)

### `argc`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `argv`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `as`

```
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * and any non-null result displayed as an error message
 */
```

[↑ Back to docs](ext_h_docs.md)

### `associated`

```
  /**
   * Get the filename associated with a buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `attempting`

```
  /**
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
```

[↑ Back to docs](ext_h_docs.md)

### `attributes`

```
  /**
   * Set custom cell attributes
   */
```

[↑ Back to docs](ext_h_docs.md)

### `attrs`

```
   */
  zsvsheet_cell_attr_t (*ext_sheet_cell_profile_attrs)(enum zsvsheet_cell_profile_t);

```

[↑ Back to docs](ext_h_docs.md)


## B

### `Bind`

```
  /**
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
```

[↑ Back to docs](ext_h_docs.md)

### `been`

```
   * Get the data file associated with a buffer. This might not be the same as the filename,
   * such as when the data has been filtered
   */
```

[↑ Back to docs](ext_h_docs.md)

### `below`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `between`

```
  /**
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
```

[↑ Back to docs](ext_h_docs.md)

### `binding`

```
  /**
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
```

[↑ Back to docs](ext_h_docs.md)

### `brief`

```
 * @file ext.h
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
```

[↑ Back to docs](ext_h_docs.md)

### `buff`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)

### `buffer`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)

### `buffers`

```

  /****** Managing buffers ******/
  /**
```

[↑ Back to docs](ext_h_docs.md)

### `bufsz`

```
   */
  zsvsheet_status (*ext_sheet_prompt)(zsvsheet_proc_context_t ctx, char *buffer, size_t bufsz, const char *fmt, ...);

```

[↑ Back to docs](ext_h_docs.md)

### `bytes`

```
   * Set the prompt for entering a subcommand
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
   * returns zsvsheet...
```

[↑ Back to docs](ext_h_docs.md)


## C

### `Contains`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `Create`

```
  /**
   * Create a new buffer from the current one using a transformation
   * and make the new buffer the current one
```

[↑ Back to docs](ext_h_docs.md)

### `Custom`

```

  /*** Custom command prompt ***/
  /**
```

[↑ Back to docs](ext_h_docs.md)

### `call`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `callback`

```
/**
 * ZSV callbacks structure
 *
```

[↑ Back to docs](ext_h_docs.md)

### `callbacks`

```
/**
 * ZSV callbacks structure
 *
```

[↑ Back to docs](ext_h_docs.md)

### `called`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `calling`

```
   * if a zsv_ext function returns zsv_ext_status_error, an error message
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_e...
```

[↑ Back to docs](ext_h_docs.md)

### `calls`

```
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
   */
```

[↑ Back to docs](ext_h_docs.md)

### `can`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `cancel`

```
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that can cancel or allow other handlers to...
```

[↑ Back to docs](ext_h_docs.md)

### `case`

```
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that ...
```

[↑ Back to docs](ext_h_docs.md)

### `cell`

```

typedef uint32_t zsvsheet_cell_attr_t;
enum zsvsheet_cell_profile_t {
```

[↑ Back to docs](ext_h_docs.md)

### `cell_count`

```
  void (*abort)(struct zsv_scanner *scanner);
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
```

[↑ Back to docs](ext_h_docs.md)

### `char`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `closed`

```
   * Set custom context
   * @param on_close optional callback to invoke when the buffer is closed
   *
```

[↑ Back to docs](ext_h_docs.md)

### `code`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `codes`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `cols`

```
                                                                                size_t start_row, size_t row_count,
                                  ...
```

[↑ Back to docs](ext_h_docs.md)

### `column`

```
   *     -B,--buff-size <N>
   *     -c,--max-column-count <N>
   *     -r,--max-row-size <N>
```

[↑ Back to docs](ext_h_docs.md)

### `command`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `common`

```
#include <stdint.h>
#include "common.h"
#include "ext/sheet.h"
```

[↑ Back to docs](ext_h_docs.md)

### `const`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `context`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `control`

```
  /**
   * As an alternative to `ext_parse_all()`, for more granular control:
   * ```
```

[↑ Back to docs](ext_h_docs.md)

### `convenience`

```
  /**
   * convenience function that calls ext_args_to_opts, allocates parser,
   * sets custom ctx, runs parser, and de-allocates parser
```

[↑ Back to docs](ext_h_docs.md)

### `corresponding`

```
 *
 * For a description of each callback, see the corresponding zsv_-prefixed
 * function in zsv.h
```

[↑ Back to docs](ext_h_docs.md)

### `count`

```
  void (*abort)(struct zsv_scanner *scanner);
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
```

[↑ Back to docs](ext_h_docs.md)

### `csv_filename`

```
   */
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zs...
```

[↑ Back to docs](ext_h_docs.md)

### `ctx`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `ctx_out`

```
   * Get custom context previously set via zsvsheet_buffer_set_ctx()
   * @param ctx_out result will be written to this address
   *
```

[↑ Back to docs](ext_h_docs.md)

### `current`

```
  /**
   * Get the current buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `currently`

```
  /**
   * Get the currently-selected cell
   */
```

[↑ Back to docs](ext_h_docs.md)

### `custom`

```
 *
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
```

[↑ Back to docs](ext_h_docs.md)

### `custom_prop_handler`

```
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zsv_prop...
```

[↑ Back to docs](ext_h_docs.md)


## D

### `data`

```
 */
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
```

[↑ Back to docs](ext_h_docs.md)

### `dbopts`

```
  void (*ext_sqlite3_db_delete)(zsv_sqlite3_db_t);
  zsv_sqlite3_db_t (*ext_sqlite3_db_new)(struct zsv_sqlite3_dbopts *dbopts);

```

[↑ Back to docs](ext_h_docs.md)

### `defgroup`

```
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
 * @ingroup ZSV
```

[↑ Back to docs](ext_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `delete`

```
  enum zsv_status (*finish)(zsv_parser);
  enum zsv_status (*delete)(zsv_parser);

```

[↑ Back to docs](ext_h_docs.md)

### `delim`

```
   *     -r,--max-row-size <N>
   *     -t,--tab-delim
   *     -O,--other-delim <C>
```

[↑ Back to docs](ext_h_docs.md)

### `description`

```
 *
 * For a description of each callback, see the corresponding zsv_-prefixed
 * function in zsv.h
```

[↑ Back to docs](ext_h_docs.md)

### `different`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)

### `displayed`

```
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * and any non-null result displayed as an error message
 */
```

[↑ Back to docs](ext_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)


## E

### `Enter`

```
  /**
   * Set custom handler on Enter key press
   *
```

[↑ Back to docs](ext_h_docs.md)

### `each`

```
/**
 * Signature of the function called for each implemented sub-command
 */
```

[↑ Back to docs](ext_h_docs.md)

### `else`

```
   *   stat = zsv_ext_status_memory;
   * else {
   *   opts.row = YOUR_COMMAND_rowhandler;
```

[↑ Back to docs](ext_h_docs.md)

### `endif`

```
ZSV_END_DECL
#endif

```

[↑ Back to docs](ext_h_docs.md)

### `entering`

```
  /**
   * Set the prompt for entering a subcommand
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
```

[↑ Back to docs](ext_h_docs.md)

### `enum`

```
 */
enum zsv_ext_status {
  zsv_ext_status_ok = 0,
```

[↑ Back to docs](ext_h_docs.md)

### `error`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `example`

```
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * extension specifications, or examples/extension.c for an example
 * impleme...
```

[↑ Back to docs](ext_h_docs.md)

### `examples`

```
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * extension specifications, or examples/extension.c for an example
 * impleme...
```

[↑ Back to docs](ext_h_docs.md)

### `executed`

```
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that can cancel or allow other handlers to...
```

[↑ Back to docs](ext_h_docs.md)

### `execution`

```
 */
typedef void *zsv_execution_context;

```

[↑ Back to docs](ext_h_docs.md)

### `exists`

```
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that ...
```

[↑ Back to docs](ext_h_docs.md)

### `exit`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `ext`

```
#include "common.h"
#include "ext/sheet.h"
#include "utils/sql.h"
```

[↑ Back to docs](ext_h_docs.md)

### `ext_add_command`

```
  /**
   * To add an extension command, invoke `ext_add_command`, passing it your command's
   * handler function as a callback with a `zsv_ext_main` ...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_args_to_opts`

```
  /**
   * convenience function that calls ext_args_to_opts, allocates parser,
   * sets custom ctx, runs parser, and de-allocates parser
```

[↑ Back to docs](ext_h_docs.md)

### `ext_get_context`

```
  void (*ext_set_context)(zsv_execution_context ctx, void *private_context);
  void *(*ext_get_context)(zsv_execution_context ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_get_parser`

```

  zsv_parser (*ext_get_parser)(zsv_execution_context ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_parse_all`

```
   */
  enum zsv_ext_status (*ext_parse_all)(zsv_execution_context ctx, void *user_context, void (*row_handler)(void *ctx),
                          ...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_parser_opts`

```
   */
  struct zsv_opts (*ext_parser_opts)(zsv_execution_context ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_set_context`

```
   */
  void (*ext_set_context)(zsv_execution_context ctx, void *private_context);
  void *(*ext_get_context)(zsv_execution_context ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `ext_set_help`

```
                                         zsv_ext_main main);
  void (*ext_set_help)(zsv_execution_context ctx, const char *help);
  void (*ext_set_lic...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_set_license`

```
  void (*ext_set_help)(zsv_execution_context ctx, const char *help);
  void (*ext_set_license)(zsv_execution_context ctx, const char *license);
  void...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_set_thirdparty`

```
  void (*ext_set_license)(zsv_execution_context ctx, const char *license);
  void (*ext_set_thirdparty)(zsv_execution_context ctx, const char *thirdpa...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_current`

```
   */
  zsvsheet_buffer_t (*ext_sheet_buffer_current)(zsvsheet_proc_context_t ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_data_filename`

```
   */
  const char *(*ext_sheet_buffer_data_filename)(zsvsheet_buffer_t);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_filename`

```
   */
  const char *(*ext_sheet_buffer_filename)(zsvsheet_buffer_t);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_get_ctx`

```
   */
  enum zsv_ext_status (*ext_sheet_buffer_get_ctx)(zsvsheet_buffer_t h, void **ctx_out);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_get_selected_cell`

```
   */
  zsvsheet_status (*ext_sheet_buffer_get_selected_cell)(zsvsheet_buffer_t, struct zsvsheet_rowcol *);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_get_zsv_opts`

```
   */
  struct zsv_opts (*ext_sheet_buffer_get_zsv_opts)(zsvsheet_buffer_t h);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_info`

```
   */
  struct zsvsheet_buffer_data (*ext_sheet_buffer_info)(zsvsheet_buffer_t);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_on_newline`

```
   */
  enum zsv_ext_status (*ext_sheet_buffer_on_newline)(zsvsheet_buffer_t h,
                                                     zsvsheet_status (...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_prior`

```
   */
  zsvsheet_buffer_t (*ext_sheet_buffer_prior)(zsvsheet_buffer_t b);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_set_cell_attrs`

```
   */
  void (*ext_sheet_buffer_set_cell_attrs)(zsvsheet_buffer_t h,
                                          enum zsv_ext_status (*get_cell_attrs)(v...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_buffer_set_ctx`

```
   */
  enum zsv_ext_status (*ext_sheet_buffer_set_ctx)(zsvsheet_buffer_t h, void *ctx, void (*on_close)(void *));

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_cell_profile_attrs`

```
   */
  zsvsheet_cell_attr_t (*ext_sheet_cell_profile_attrs)(enum zsvsheet_cell_profile_t);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_keypress`

```
   */
  int (*ext_sheet_keypress)(zsvsheet_proc_context_t ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_open_file`

```
   */
  zsvsheet_status (*ext_sheet_open_file)(zsvsheet_proc_context_t, const char *filepath, struct zsv_opts *zopts);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_prompt`

```
   */
  zsvsheet_status (*ext_sheet_prompt)(zsvsheet_proc_context_t ctx, char *buffer, size_t bufsz, const char *fmt, ...);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_push_transformation`

```
   */
  zsvsheet_status (*ext_sheet_push_transformation)(zsvsheet_proc_context_t ctx,
                                                   struct zsvshe...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_register_proc`

```
   ****************************************/
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
              ...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_register_proc_key_binding`

```
   */
  int (*ext_sheet_register_proc_key_binding)(char ch, zsvsheet_proc_id_t proc_id);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_set_status`

```
   */
  zsvsheet_status (*ext_sheet_set_status)(zsvsheet_proc_context_t ctx, const char *fmt, ...);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_transformation_filename`

```
   */
  const char *(*ext_sheet_transformation_filename)(zsvsheet_transformation trn);
};
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_transformation_parser`

```
   */
  zsv_parser (*ext_sheet_transformation_parser)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_transformation_user_context`

```
   */
  void *(*ext_sheet_transformation_user_context)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sheet_transformation_writer`

```
   */
  zsv_csv_writer (*ext_sheet_transformation_writer)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)

### `ext_sqlite3_add_csv`

```
   */
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zs...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sqlite3_db_delete`

```
                             struct zsv_prop_handler *custom_prop_handler);
  void (*ext_sqlite3_db_delete)(zsv_sqlite3_db_t);
  zsv_sqlite3_db_t (*ex...
```

[↑ Back to docs](ext_h_docs.md)

### `ext_sqlite3_db_new`

```
  void (*ext_sqlite3_db_delete)(zsv_sqlite3_db_t);
  zsv_sqlite3_db_t (*ext_sqlite3_db_new)(struct zsv_sqlite3_dbopts *dbopts);

```

[↑ Back to docs](ext_h_docs.md)

### `extension`

```
 * @file ext.h
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
```

[↑ Back to docs](ext_h_docs.md)

### `extensions`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)


## F

### `For`

```
 *
 * For a description of each callback, see the corresponding zsv_-prefixed
 * function in zsv.h
```

[↑ Back to docs](ext_h_docs.md)

### `fetch`

```
  /**
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the u...
```

[↑ Back to docs](ext_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `filename`

```
  /**
   * Get the filename associated with a buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `filepath`

```
   */
  zsvsheet_status (*ext_sheet_open_file)(zsvsheet_proc_context_t, const char *filepath, struct zsv_opts *zopts);

```

[↑ Back to docs](ext_h_docs.md)

### `filtered`

```
   * Get the data file associated with a buffer. This might not be the same as the filename,
   * such as when the data has been filtered
   */
```

[↑ Back to docs](ext_h_docs.md)

### `final`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `finish`

```
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
  enum zsv_status (*finish)(zsv_parser);
  enum zsv_status (*delete)(zsv_parser);
```

[↑ Back to docs](ext_h_docs.md)

### `fmt`

```
   */
  zsvsheet_status (*ext_sheet_prompt)(zsvsheet_proc_context_t ctx, char *buffer, size_t bufsz, const char *fmt, ...);

```

[↑ Back to docs](ext_h_docs.md)

### `for`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `from`

```
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_errstr()`
   * functions. Otherwise an error string is generated from the z...
```

[↑ Back to docs](ext_h_docs.md)

### `function`

```
  /**
   * if a zsv_ext function returns zsv_ext_status_error, an error message
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv...
```

[↑ Back to docs](ext_h_docs.md)

### `functions`

```
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_errstr()`
   * functions. Otherwise an error string is generated from the z...
```

[↑ Back to docs](ext_h_docs.md)

### `further`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)

### `furthermore`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)


## G

### `Get`

```
  /**
   * Get the key press that triggered this subcommand handler
   */
```

[↑ Back to docs](ext_h_docs.md)

### `generated`

```
   * if a zsv_ext function returns zsv_ext_status_error, an error message
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_e...
```

[↑ Back to docs](ext_h_docs.md)

### `get`

```
 *   `set_ext_context()`
 *   `get_ext_context()`
 */
```

[↑ Back to docs](ext_h_docs.md)

### `get_cell`

```
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
  enum zsv_status (*finish)(zsv_parser);
```

[↑ Back to docs](ext_h_docs.md)

### `get_cell_attrs`

```
  void (*ext_sheet_buffer_set_cell_attrs)(zsvsheet_buffer_t h,
                                          enum zsv_ext_status (*get_cell_attrs)(void *p...
```

[↑ Back to docs](ext_h_docs.md)

### `get_ext_context`

```
 *   `set_ext_context()`
 *   `get_ext_context()`
 */
```

[↑ Back to docs](ext_h_docs.md)

### `granular`

```
  /**
   * As an alternative to `ext_parse_all()`, for more granular control:
   * ```
```

[↑ Back to docs](ext_h_docs.md)


## H

### `handle`

```
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further error mess...
```

[↑ Back to docs](ext_h_docs.md)

### `handled`

```
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further error mess...
```

[↑ Back to docs](ext_h_docs.md)

### `handler`

```
struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `handlers`

```
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that can cancel or allow other handlers to...
```

[↑ Back to docs](ext_h_docs.md)

### `handling`

```

  /*** Custom command handling ***/
  /**
```

[↑ Back to docs](ext_h_docs.md)

### `has`

```
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
  unsigned char _ : 7;
```

[↑ Back to docs](ext_h_docs.md)

### `has_row_num`

```
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
  unsigned char _ : 7;
```

[↑ Back to docs](ext_h_docs.md)

### `have`

```
  /**
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further erro...
```

[↑ Back to docs](ext_h_docs.md)

### `help`

```
   */
  enum zsv_ext_status (*ext_add_command)(zsv_execution_context ctx, const char *id, const char *help,
                                         z...
```

[↑ Back to docs](ext_h_docs.md)

### `helpers`

```
  /**
   * SQLITE3 helpers
   */
```

[↑ Back to docs](ext_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)


## I

### `ifndef`

```

#ifndef ZSV_EXT_H
#define ZSV_EXT_H
```

[↑ Back to docs](ext_h_docs.md)

### `implementation`

```
 * extensions, and which are passed from ZSV to the extension via the
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * exten...
```

[↑ Back to docs](ext_h_docs.md)

### `implemented`

```
/**
 * Signature of the function called for each implemented sub-command
 */
```

[↑ Back to docs](ext_h_docs.md)

### `in`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `include`

```

#include <stdio.h>
#include <stdint.h>
```

[↑ Back to docs](ext_h_docs.md)

### `including`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `info`

```
  /**
   * Get info about a buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `ingroup`

```
 * @defgroup zsv_extension api
 * @ingroup ZSV
 * @{
```

[↑ Back to docs](ext_h_docs.md)

### `initiated`

```
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
   */
```

[↑ Back to docs](ext_h_docs.md)

### `int`

```
#include <stdio.h>
#include <stdint.h>
#include "common.h"
```

[↑ Back to docs](ext_h_docs.md)

### `invoke`

```
  /**
   * To add an extension command, invoke `ext_add_command`, passing it your command's
   * handler function as a callback with a `zsv_ext_main` ...
```

[↑ Back to docs](ext_h_docs.md)

### `invoked`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `its`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `itself`

```
   *
   * The transformation itself is passed as the context variable to the row handler
   */
```

[↑ Back to docs](ext_h_docs.md)


## J

### `just`

```
  /**
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the u...
```

[↑ Back to docs](ext_h_docs.md)


## K

### `key`

```
  /**
   * Bind a command to a key binding
   * TO DO: allow binding of key that already exists; in which case
```

[↑ Back to docs](ext_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `length`

```
   * Set the prompt for entering a subcommand
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
   * returns zsvsheet...
```

[↑ Back to docs](ext_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)

### `Managing`

```

  /****** Managing buffers ******/
  /**
```

[↑ Back to docs](ext_h_docs.md)

### `made`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `main`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `make`

```
   * Create a new buffer from the current one using a transformation
   * and make the new buffer the current one
   *
```

[↑ Back to docs](ext_h_docs.md)

### `max`

```
   *     -B,--buff-size <N>
   *     -c,--max-column-count <N>
   *     -r,--max-row-size <N>
```

[↑ Back to docs](ext_h_docs.md)

### `message`

```
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * and any non-null result displayed as an error message
 */
```

[↑ Back to docs](ext_h_docs.md)

### `middleware`

```
   * TO DO: allow binding of key that already exists; in which case
   * allow handler to act as middleware that can cancel or allow other handlers to...
```

[↑ Back to docs](ext_h_docs.md)

### `might`

```
  /**
   * Get the data file associated with a buffer. This might not be the same as the filename,
   * such as when the data has been filtered
```

[↑ Back to docs](ext_h_docs.md)

### `modify`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)

### `module`

```
   * if a zsv_ext function returns zsv_ext_status_error, an error message
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_e...
```

[↑ Back to docs](ext_h_docs.md)

### `more`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)

### `must`

```
   * Set the prompt for entering a subcommand
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
   * returns zsvsheet...
```

[↑ Back to docs](ext_h_docs.md)


## N

### `Note`

```
   *
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
```

[↑ Back to docs](ext_h_docs.md)

### `name`

```
   ****************************************/
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
              ...
```

[↑ Back to docs](ext_h_docs.md)

### `new`

```
   * struct zsv_opts opts = custom ? *custom : zsv_get_default_opts();
   * zsv_parser parser = zsv_new(&opts);
   * if(!parser)
```

[↑ Back to docs](ext_h_docs.md)

### `new_with_context`

```
   *   // ... set other options ...
   *   zsv_parser p = new_with_context(ctx, &opts);
   *   while((stat = zsv_parse_more(parser)) == zsv_status_ok)...
```

[↑ Back to docs](ext_h_docs.md)

### `non`

```
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * and any non-null result displayed as an error message
 */
```

[↑ Back to docs](ext_h_docs.md)

### `not`

```
  /**
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
```

[↑ Back to docs](ext_h_docs.md)

### `null`

```
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * and any non-null result displayed as an error message
 */
```

[↑ Back to docs](ext_h_docs.md)


## O

### `Open`

```
  /**
   * Open a tabular file as a new buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `Otherwise`

```
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_errstr()`
   * functions. Otherwise an error string is generated from the z...
```

[↑ Back to docs](ext_h_docs.md)

### `on_close`

```
   * Set custom context
   * @param on_close optional callback to invoke when the buffer is closed
   *
```

[↑ Back to docs](ext_h_docs.md)

### `on_newline`

```
   */
  enum zsv_ext_status (*ext_sheet_buffer_on_newline)(zsvsheet_buffer_t h,
                                                     zsvsheet_status (...
```

[↑ Back to docs](ext_h_docs.md)

### `one`

```
enum zsvsheet_cell_profile_t {
  zsvsheet_cell_attr_profile_none = 0,
  zsvsheet_cell_attr_profile_link,
```

[↑ Back to docs](ext_h_docs.md)

### `open`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)

### `operation`

```
  /**
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
```

[↑ Back to docs](ext_h_docs.md)

### `option`

```
  /**
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the u...
```

[↑ Back to docs](ext_h_docs.md)

### `optional`

```
   * Set custom context
   * @param on_close optional callback to invoke when the buffer is closed
   *
```

[↑ Back to docs](ext_h_docs.md)

### `options`

```
  /**
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the u...
```

[↑ Back to docs](ext_h_docs.md)

### `opts`

```
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            struc...
```

[↑ Back to docs](ext_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](ext_h_docs.md)

### `other`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `outputs`

```
  /**
   * Get the filename that the transformation writer outputs to from the context provided to a transformation row
   * handler.
```

[↑ Back to docs](ext_h_docs.md)

### `owned`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)


## P

### `param`

```
   *
   * @param ctx execution context
   * @return option values
```

[↑ Back to docs](ext_h_docs.md)

### `parse_more`

```
  void (*set_context)(zsv_parser handle, void *ctx);
  enum zsv_status (*parse_more)(struct zsv_scanner *scanner);
  void (*abort)(struct zsv_scanner ...
```

[↑ Back to docs](ext_h_docs.md)

### `parser`

```
struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `passed`

```
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
 * cus...
```

[↑ Back to docs](ext_h_docs.md)

### `passing`

```
  /**
   * To add an extension command, invoke `ext_add_command`, passing it your command's
   * handler function as a callback with a `zsv_ext_main` ...
```

[↑ Back to docs](ext_h_docs.md)

### `pdh`

```
  void (*ext_sheet_buffer_set_cell_attrs)(zsvsheet_buffer_t h,
                                          enum zsv_ext_status (*get_cell_attrs)(void *p...
```

[↑ Back to docs](ext_h_docs.md)

### `performed`

```
   *
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
```

[↑ Back to docs](ext_h_docs.md)

### `permitted`

```
  /**
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
```

[↑ Back to docs](ext_h_docs.md)

### `persist`

```
  /**
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
```

[↑ Back to docs](ext_h_docs.md)

### `prefixed`

```
 *
 * For a description of each callback, see the corresponding zsv_-prefixed
 * function in zsv.h
```

[↑ Back to docs](ext_h_docs.md)

### `press`

```
  /**
   * Get the key press that triggered this subcommand handler
   */
```

[↑ Back to docs](ext_h_docs.md)

### `previously`

```
  /**
   * Get custom context previously set via zsvsheet_buffer_set_ctx()
   * @param ctx_out result will be written to this address
```

[↑ Back to docs](ext_h_docs.md)

### `prior`

```
  /**
   * Get the prior buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `private`

```
  /**
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
```

[↑ Back to docs](ext_h_docs.md)

### `private_context`

```
   */
  void (*ext_set_context)(zsv_execution_context ctx, void *private_context);
  void *(*ext_get_context)(zsv_execution_context ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `proc_id`

```
   ****************************************/
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
              ...
```

[↑ Back to docs](ext_h_docs.md)

### `program`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `prompt`

```

  /*** Custom command prompt ***/
  /**
```

[↑ Back to docs](ext_h_docs.md)

### `prop`

```
#include "utils/sql.h"
#include "utils/prop.h"
#include "utils/writer.h"
```

[↑ Back to docs](ext_h_docs.md)

### `provided`

```
  /**
   * Get the user provided context from the context provided to a transformation row handler
   */
```

[↑ Back to docs](ext_h_docs.md)


## Q

### `quote`

```
   *     -O,--other-delim <C>
   *     -q,--no-quote
   *     -v,--verbose
```

[↑ Back to docs](ext_h_docs.md)


## R

### `Registering`

```
  /****************************************
   * Registering a custom `sheet` command *
   ****************************************/
```

[↑ Back to docs](ext_h_docs.md)

### `related`

```
  /**
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the u...
```

[↑ Back to docs](ext_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](ext_h_docs.md)

### `result`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `return`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `returns`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](ext_h_docs.md)

### `row`

```
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
  unsigned char _ : 7;
```

[↑ Back to docs](ext_h_docs.md)

### `row_count`

```
                                          enum zsv_ext_status (*get_cell_attrs)(void *pdh, zsvsheet_cell_attr_t *attrs,
                              ...
```

[↑ Back to docs](ext_h_docs.md)

### `row_handler`

```
struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `runs`

```
   * convenience function that calls ext_args_to_opts, allocates parser,
   * sets custom ctx, runs parser, and de-allocates parser
   */
```

[↑ Back to docs](ext_h_docs.md)


## S

### `SQLITE3`

```
  /**
   * SQLITE3 helpers
   */
```

[↑ Back to docs](ext_h_docs.md)

### `See`

```
 * extensions, and which are passed from ZSV to the extension via the
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * exten...
```

[↑ Back to docs](ext_h_docs.md)

### `Set`

```
  /**
   * Set or get custom context (e.g. to persist private data between
   * ZSV-initiated calls to your extension)
```

[↑ Back to docs](ext_h_docs.md)

### `Signature`

```
/**
 * Signature of the function called for each implemented sub-command
 */
```

[↑ Back to docs](ext_h_docs.md)

### `Status`

```
/**
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()...
```

[↑ Back to docs](ext_h_docs.md)

### `same`

```
  /**
   * Get the data file associated with a buffer. This might not be the same as the filename,
   * such as when the data has been filtered
```

[↑ Back to docs](ext_h_docs.md)

### `scanner`

```
  void (*set_context)(zsv_parser handle, void *ctx);
  enum zsv_status (*parse_more)(struct zsv_scanner *scanner);
  void (*abort)(struct zsv_scanner ...
```

[↑ Back to docs](ext_h_docs.md)

### `see`

```
 *
 * For a description of each callback, see the corresponding zsv_-prefixed
 * function in zsv.h
```

[↑ Back to docs](ext_h_docs.md)

### `selected`

```
  /**
   * Get the currently-selected cell
   */
```

[↑ Back to docs](ext_h_docs.md)

### `seperate`

```
   *
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
```

[↑ Back to docs](ext_h_docs.md)

### `set`

```
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
 *   `get_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `set_context`

```
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
  enum zsv_status (*parse_m...
```

[↑ Back to docs](ext_h_docs.md)

### `set_ext_context`

```
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
 *   `get_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `set_row_handler`

```
struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `sets`

```
   * convenience function that calls ext_args_to_opts, allocates parser,
   * sets custom ctx, runs parser, and de-allocates parser
   */
```

[↑ Back to docs](ext_h_docs.md)

### `sheet`

```
#include "common.h"
#include "ext/sheet.h"
#include "utils/sql.h"
```

[↑ Back to docs](ext_h_docs.md)

### `signature`

```
   * To add an extension command, invoke `ext_add_command`, passing it your command's
   * handler function as a callback with a `zsv_ext_main` signat...
```

[↑ Back to docs](ext_h_docs.md)

### `silent`

```
  /**
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further erro...
```

[↑ Back to docs](ext_h_docs.md)

### `size`

```
  void (*abort)(struct zsv_scanner *scanner);
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
```

[↑ Back to docs](ext_h_docs.md)

### `size_t`

```
  void (*abort)(struct zsv_scanner *scanner);
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
```

[↑ Back to docs](ext_h_docs.md)

### `specifications`

```
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * extension specifications, or examples/extension.c for an example
 * impleme...
```

[↑ Back to docs](ext_h_docs.md)

### `specified`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `sql`

```
#include "ext/sheet.h"
#include "utils/sql.h"
#include "utils/prop.h"
```

[↑ Back to docs](ext_h_docs.md)

### `stack`

```
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
   *
```

[↑ Back to docs](ext_h_docs.md)

### `start_row`

```
                                          enum zsv_ext_status (*get_cell_attrs)(void *pdh, zsvsheet_cell_attr_t *attrs,
                              ...
```

[↑ Back to docs](ext_h_docs.md)

### `stat`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `status`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `stdint`

```
#include <stdio.h>
#include <stdint.h>
#include "common.h"
```

[↑ Back to docs](ext_h_docs.md)

### `stdio`

```

#include <stdio.h>
#include <stdint.h>
```

[↑ Back to docs](ext_h_docs.md)

### `string`

```
   * is generated by calling the module's `zsv_ext_errcode()` and `zsv_ext_errstr()`
   * functions. Otherwise an error string is generated from the z...
```

[↑ Back to docs](ext_h_docs.md)

### `struct`

```
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            struc...
```

[↑ Back to docs](ext_h_docs.md)

### `structure`

```
/**
 * ZSV callbacks structure
 *
```

[↑ Back to docs](ext_h_docs.md)

### `sub`

```
/**
 * Signature of the function called for each implemented sub-command
 */
```

[↑ Back to docs](ext_h_docs.md)

### `subcommand`

```
  /**
   * Set the prompt for entering a subcommand
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
```

[↑ Back to docs](ext_h_docs.md)

### `success`

```
   *
   * @return 0 on success, else error
   */
```

[↑ Back to docs](ext_h_docs.md)

### `such`

```
  /**
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
```

[↑ Back to docs](ext_h_docs.md)


## T

### `The`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `tab`

```
   *     -r,--max-row-size <N>
   *     -t,--tab-delim
   *     -O,--other-delim <C>
```

[↑ Back to docs](ext_h_docs.md)

### `tabular`

```
  /**
   * Open a tabular file as a new buffer
   */
```

[↑ Back to docs](ext_h_docs.md)

### `text`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `than`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `that`

```
   * operation not permitted, such as an extension attempting
   * to modify a buffer that is owned by a different extension
   */
```

[↑ Back to docs](ext_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `then`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)

### `thirdparty`

```
  void (*ext_set_license)(zsv_execution_context ctx, const char *license);
  void (*ext_set_thirdparty)(zsv_execution_context ctx, const char *thirdpa...
```

[↑ Back to docs](ext_h_docs.md)

### `this`

```
  /**
   * Get the key press that triggered this subcommand handler
   */
```

[↑ Back to docs](ext_h_docs.md)

### `thread`

```
   *
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
```

[↑ Back to docs](ext_h_docs.md)

### `transformation`

```
  /**
   * Create a new buffer from the current one using a transformation
   * and make the new buffer the current one
```

[↑ Back to docs](ext_h_docs.md)

### `treated`

```
  /**
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further erro...
```

[↑ Back to docs](ext_h_docs.md)

### `triggered`

```
  /**
   * Get the key press that triggered this subcommand handler
   */
```

[↑ Back to docs](ext_h_docs.md)

### `trn`

```
   */
  zsv_csv_writer (*ext_sheet_transformation_writer)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)

### `typedef`

```
 */
typedef void *zsv_execution_context;

```

[↑ Back to docs](ext_h_docs.md)


## U

### `uint32_t`

```

typedef uint32_t zsvsheet_cell_attr_t;
enum zsvsheet_cell_profile_t {
```

[↑ Back to docs](ext_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](ext_h_docs.md)

### `unsigned`

```
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
  unsigned char _ : 7;
```

[↑ Back to docs](ext_h_docs.md)

### `used`

```
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` will be
 * called and its result used for the final exit code. If it returns
 * ...
```

[↑ Back to docs](ext_h_docs.md)

### `user`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `user_context`

```
   */
  enum zsv_ext_status (*ext_parse_all)(zsv_execution_context ctx, void *user_context, void (*row_handler)(void *ctx),
                          ...
```

[↑ Back to docs](ext_h_docs.md)

### `using`

```
  /**
   * Create a new buffer from the current one using a transformation
   * and make the new buffer the current one
```

[↑ Back to docs](ext_h_docs.md)

### `utils`

```
#include "ext/sheet.h"
#include "utils/sql.h"
#include "utils/prop.h"
```

[↑ Back to docs](ext_h_docs.md)


## V

### `values`

```
   * @param ctx execution context
   * @return option values
   */
```

[↑ Back to docs](ext_h_docs.md)

### `variable`

```
   * Note that the transformation is performed in a seperate thread so the user_context
   * must not be a stack variable
   *
```

[↑ Back to docs](ext_h_docs.md)

### `verbose`

```
   *     -q,--no-quote
   *     -v,--verbose
   *
```

[↑ Back to docs](ext_h_docs.md)

### `via`

```
 * Contains the addresses of the ZSV functions that can be used by custom
 * extensions, and which are passed from ZSV to the extension via the
 * cus...
```

[↑ Back to docs](ext_h_docs.md)

### `void`

```
 */
typedef void *zsv_execution_context;

```

[↑ Back to docs](ext_h_docs.md)


## W

### `want`

```
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further error mess...
```

[↑ Back to docs](ext_h_docs.md)

### `was`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `when`

```
   * fetch options from execution context. used to fetch just the ctx-related parser
   * opts, including any of the below if specified by the user wh...
```

[↑ Back to docs](ext_h_docs.md)

### `which`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `while`

```
   *   zsv_parser p = new_with_context(ctx, &opts);
   *   while((stat = zsv_parse_more(parser)) == zsv_status_ok) ;
   *   if(stat == zsv_status_no_m...
```

[↑ Back to docs](ext_h_docs.md)

### `will`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `with`

```
/**
 * The context in which any call to your extension is made, used with:
 *   `set_ext_context()`
```

[↑ Back to docs](ext_h_docs.md)

### `writer`

```
#include "utils/prop.h"
#include "utils/writer.h"

```

[↑ Back to docs](ext_h_docs.md)

### `written`

```
   * Get custom context previously set via zsvsheet_buffer_set_ctx()
   * @param ctx_out result will be written to this address
   *
```

[↑ Back to docs](ext_h_docs.md)


## Y

### `YOUR_COMMAND_rowhandler`

```
   * else {
   *   opts.row = YOUR_COMMAND_rowhandler;
   *   // ... set other options ...
```

[↑ Back to docs](ext_h_docs.md)

### `you`

```
  /**
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further erro...
```

[↑ Back to docs](ext_h_docs.md)

### `your`

```
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further error mess...
```

[↑ Back to docs](ext_h_docs.md)


## Z

### `ZSV`

```

#ifndef ZSV_EXT_H
#define ZSV_EXT_H
```

[↑ Back to docs](ext_h_docs.md)

### `ZSV_BEGIN_DECL`

```
 */
ZSV_BEGIN_DECL

```

[↑ Back to docs](ext_h_docs.md)

### `ZSV_END_DECL`

```
/** @} */
ZSV_END_DECL
#endif
```

[↑ Back to docs](ext_h_docs.md)

### `ZSV_EXTENSION_ID_MAX_LEN`

```
#define ZSV_EXTENSION_ID_MIN_LEN 2
#define ZSV_EXTENSION_ID_MAX_LEN 8

```

[↑ Back to docs](ext_h_docs.md)

### `ZSV_EXTENSION_ID_MIN_LEN`

```

#define ZSV_EXTENSION_ID_MIN_LEN 2
#define ZSV_EXTENSION_ID_MAX_LEN 8
```

[↑ Back to docs](ext_h_docs.md)

### `ZSV_EXT_H`

```

#ifndef ZSV_EXT_H
#define ZSV_EXT_H
```

[↑ Back to docs](ext_h_docs.md)

### `zdb`

```
   */
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zs...
```

[↑ Back to docs](ext_h_docs.md)

### `zopts`

```
   */
  zsvsheet_status (*ext_sheet_open_file)(zsvsheet_proc_context_t, const char *filepath, struct zsv_opts *zopts);

```

[↑ Back to docs](ext_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_`

```
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
 * @ingroup ZSV
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_cell`

```
  size_t (*cell_count)(zsv_parser parser);
  struct zsv_cell (*get_cell)(zsv_parser parser, size_t ix);
  enum zsv_status (*finish)(zsv_parser);
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_csv_writer`

```
   */
  zsv_csv_writer (*ext_sheet_transformation_writer)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)

### `zsv_delete`

```
   *     stat = zsv_finish(p);
   *   zsv_delete(p);
   * }
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_execution_context`

```
 */
typedef void *zsv_execution_context;

```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext`

```
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
 * @ingroup ZSV
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_callbacks`

```

struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_errcode`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_errstr`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_init`

```
 * extensions, and which are passed from ZSV to the extension via the
 * custom `zsv_ext_init()` implementation. See zsv_ext.h for additional
 * exten...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_main`

```
 */
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            s...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_error`

```
 * called and its result used for the final exit code. If it returns
 * zsv_ext_status_error, then furthermore, `zsv_ext_errstr()` will be called
 * a...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_memory`

```
  zsv_ext_status_ok = 0,
  zsv_ext_status_memory,
  zsv_ext_status_unrecognized_cmd,
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_not_permitted`

```
   */
  zsv_ext_status_not_permitted,

```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_ok`

```
 * Status and error codes for zsv extensions. If a command's `main()` program
 * returns a status other than zsv_ext_status_ok, `zsv_ext_errcode()` wi...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_other`

```
  /**
   * zsv_ext_status_other is treated as a silent error by ZSV, e.g. if you have
   * already handled your error and do not want any further erro...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_ext_status_unrecognized_cmd`

```
  zsv_ext_status_memory,
  zsv_ext_status_unrecognized_cmd,

```

[↑ Back to docs](ext_h_docs.md)

### `zsv_extension`

```
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
 * @ingroup ZSV
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_finish`

```
   *   if(stat == zsv_status_no_more_input)
   *     stat = zsv_finish(p);
   *   zsv_delete(p);
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_get_default_opts`

```
   * ```
   * struct zsv_opts opts = custom ? *custom : zsv_get_default_opts();
   * zsv_parser parser = zsv_new(&opts);
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_new`

```
   * struct zsv_opts opts = custom ? *custom : zsv_get_default_opts();
   * zsv_parser parser = zsv_new(&opts);
   * if(!parser)
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_opts`

```
typedef enum zsv_ext_status (*zsv_ext_main)(zsv_execution_context ctx, int argc, const char *argv[],
                                            struc...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_parse_more`

```
   *   zsv_parser p = new_with_context(ctx, &opts);
   *   while((stat = zsv_parse_more(parser)) == zsv_status_ok) ;
   *   if(stat == zsv_status_no_m...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_parser`

```
struct zsv_ext_callbacks {
  void (*set_row_handler)(zsv_parser handle, void (*row)(void *ctx));
  void (*set_context)(zsv_parser handle, void *ctx);
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_prop_handler`

```
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zsv_prop...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_scanner`

```
  void (*set_context)(zsv_parser handle, void *ctx);
  enum zsv_status (*parse_more)(struct zsv_scanner *scanner);
  void (*abort)(struct zsv_scanner ...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_sqlite3_db`

```
   */
  int (*ext_sqlite3_add_csv)(struct zsv_sqlite3_db *zdb, const char *csv_filename, struct zsv_opts *opts,
                             struct zs...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_sqlite3_db_t`

```
                             struct zsv_prop_handler *custom_prop_handler);
  void (*ext_sqlite3_db_delete)(zsv_sqlite3_db_t);
  zsv_sqlite3_db_t (*ex...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_sqlite3_dbopts`

```
  void (*ext_sqlite3_db_delete)(zsv_sqlite3_db_t);
  zsv_sqlite3_db_t (*ext_sqlite3_db_new)(struct zsv_sqlite3_dbopts *dbopts);

```

[↑ Back to docs](ext_h_docs.md)

### `zsv_status`

```
  void (*set_context)(zsv_parser handle, void *ctx);
  enum zsv_status (*parse_more)(struct zsv_scanner *scanner);
  void (*abort)(struct zsv_scanner ...
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_status_no_more_input`

```
   *   while((stat = zsv_parse_more(parser)) == zsv_status_ok) ;
   *   if(stat == zsv_status_no_more_input)
   *     stat = zsv_finish(p);
```

[↑ Back to docs](ext_h_docs.md)

### `zsv_status_ok`

```
   *   zsv_parser p = new_with_context(ctx, &opts);
   *   while((stat = zsv_parse_more(parser)) == zsv_status_ok) ;
   *   if(stat == zsv_status_no_m...
```

[↑ Back to docs](ext_h_docs.md)

### `zsvlib`

```
 * @file ext.h
 * @brief ZSV extension api, common to zsvlib and any zsv extension
 * @defgroup zsv_extension api
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_buffer_data`

```
 */
struct zsvsheet_buffer_data {
  unsigned char has_row_num : 1;
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_buffer_set_ctx`

```
  /**
   * Get custom context previously set via zsvsheet_buffer_set_ctx()
   * @param ctx_out result will be written to this address
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_buffer_t`

```
   */
  zsvsheet_buffer_t (*ext_sheet_buffer_current)(zsvsheet_proc_context_t ctx);

```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_buffer_transformation_opts`

```
   *
   * See struct zsvsheet_buffer_transformation_opts in zsv/ext/sheet.h
   */
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_cell_attr_profile_link`

```
  zsvsheet_cell_attr_profile_none = 0,
  zsvsheet_cell_attr_profile_link,
};
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_cell_attr_profile_none`

```
enum zsvsheet_cell_profile_t {
  zsvsheet_cell_attr_profile_none = 0,
  zsvsheet_cell_attr_profile_link,
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_cell_attr_t`

```

typedef uint32_t zsvsheet_cell_attr_t;
enum zsvsheet_cell_profile_t {
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_cell_profile_t`

```
typedef uint32_t zsvsheet_cell_attr_t;
enum zsvsheet_cell_profile_t {
  zsvsheet_cell_attr_profile_none = 0,
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_proc_context_t`

```
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
                                                zsvsheet_st...
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_proc_id_t`

```
   ****************************************/
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
              ...
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_rowcol`

```
   */
  zsvsheet_status (*ext_sheet_buffer_get_selected_cell)(zsvsheet_buffer_t, struct zsvsheet_rowcol *);

```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_status`

```
  zsvsheet_proc_id_t (*ext_sheet_register_proc)(const char *name, const char *description,
                                                zsvsheet_st...
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_status_ok`

```
   * @param  s text to set the subcommand prompt to. must be < 256 bytes in length
   * returns zsvsheet_status_ok on success
   */
```

[↑ Back to docs](ext_h_docs.md)

### `zsvsheet_transformation`

```
   */
  zsv_csv_writer (*ext_sheet_transformation_writer)(zsvsheet_transformation trn);

```

[↑ Back to docs](ext_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
