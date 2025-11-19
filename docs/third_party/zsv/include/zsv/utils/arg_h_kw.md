# Keywords Index: arg.h

**Source:** `third_party/zsv/include/zsv/utils/arg.h`
**Total Keywords:** 171

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](arg_h_docs.md)

### `accessed`

```
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
 * @param cb callback to call
```

[↑ Back to docs](arg_h_docs.md)

### `against`

```
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
 *
```

[↑ Back to docs](arg_h_docs.md)

### `allocated`

```
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   ...
```

[↑ Back to docs](arg_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `any`

```
 *                   with size of at least argc * sizeof(*argv)
 * @param  opts_out  options, updated to reflect any processed args
 * @return        ...
```

[↑ Back to docs](arg_h_docs.md)

### `apply`

```
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply header depth (rowspan) ...
```

[↑ Back to docs](arg_h_docs.md)

### `arg`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `arg_i`

```
 * Example:
 *   const char *value = zsv_next_arg(++arg_i, argc, argv, &err);
 *
```

[↑ Back to docs](arg_h_docs.md)

### `argc`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `argc_i`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `argc_out`

```
 * @param  argv      args to process
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allo...
```

[↑ Back to docs](arg_h_docs.md)

### `args`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `argument`

```
/**
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
```

[↑ Back to docs](arg_h_docs.md)

### `arguments`

```
/**
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
```

[↑ Back to docs](arg_h_docs.md)

### `argv`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `argv_out`

```
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   ...
```

[↑ Back to docs](arg_h_docs.md)

### `array`

```
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   ...
```

[↑ Back to docs](arg_h_docs.md)


## B

### `behavior`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `below`

```
 * Initializes opts_out with `zsv_get_default_opts()`, then with
 * the below common options if present:
 *     -B,--buff-size <N>
```

[↑ Back to docs](arg_h_docs.md)

### `between`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)

### `blank`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `buff`

```
 * the below common options if present:
 *     -B,--buff-size <N>
 *     -c,--max-column-count <N>
```

[↑ Back to docs](arg_h_docs.md)


## C

### `Convert`

```
/**
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
```

[↑ Back to docs](arg_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `call`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)

### `callback`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)

### `caller`

```
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   ...
```

[↑ Back to docs](arg_h_docs.md)

### `calls`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)

### `cannot`

```
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
 * @param cb callback to call
```

[↑ Back to docs](arg_h_docs.md)

### `case`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `char`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `checked`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `column`

```
 *     -B,--buff-size <N>
 *     -c,--max-column-count <N>
 *     -r,--max-row-size <N>
```

[↑ Back to docs](arg_h_docs.md)

### `command`

```
/**
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
```

[↑ Back to docs](arg_h_docs.md)

### `common`

```

#include <zsv/common.h>

```

[↑ Back to docs](arg_h_docs.md)

### `completed`

```
/**
 * set the default option completed callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)

### `const`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `count`

```
 *     -B,--buff-size <N>
 *     -c,--max-column-count <N>
 *     -r,--max-row-size <N>
```

[↑ Back to docs](arg_h_docs.md)

### `ctx`

```
 * @param cb callback to call
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
```

[↑ Back to docs](arg_h_docs.md)


## D

### `default`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `delim`

```
 *     -r,--max-row-size <N>
 *     -t,--tab-delim
 *     -O,--other-delim <C>
```

[↑ Back to docs](arg_h_docs.md)

### `depth`

```
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply header depth (rowspan) ...
```

[↑ Back to docs](arg_h_docs.md)

### `disable`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `does`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)


## E

### `Example`

```
 *
 * Example:
 *   const char *value = zsv_next_arg(++arg_i, argc, argv, &err);
```

[↑ Back to docs](arg_h_docs.md)

### `else`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](arg_h_docs.md)

### `enum`

```
 */
enum zsv_status zsv_args_to_opts(int argc, const char *argv[], int *argc_out, const char **argv_out,
                                 struct zsv_o...
```

[↑ Back to docs](arg_h_docs.md)

### `err`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)

### `error`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)

### `exists`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)


## F

### `Fetch`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `form1`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `form2`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `frequency`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)

### `from`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)


## G

### `get`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)


## H

### `havearg`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `header`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `headers`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](arg_h_docs.md)


## I

### `Initializes`

```
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv_get_default_opts()`, then with
 * the below common o...
```

[↑ Back to docs](arg_h_docs.md)

### `ifdef`

```

#ifdef ZSV_EXTRAS

```

[↑ Back to docs](arg_h_docs.md)

### `ifndef`

```

#ifndef ZSV_ARG_H
#define ZSV_ARG_H
```

[↑ Back to docs](arg_h_docs.md)

### `ignoring`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `include`

```

#include <zsv/common.h>

```

[↑ Back to docs](arg_h_docs.md)

### `independently`

```
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
 * @param cb callback to call
```

[↑ Back to docs](arg_h_docs.md)

### `index`

```
 *
 * @param  argc_i index of next arg to test
 * @param  argc   total arg count
```

[↑ Back to docs](arg_h_docs.md)

### `insensitive`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `int`

```
 * @param cb callback to call
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
```

[↑ Back to docs](arg_h_docs.md)


## K

### `keep`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `leading`

```
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply he...
```

[↑ Back to docs](arg_h_docs.md)

### `least`

```
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   with size of at least argc * sizeof(*argv)
 * @...
```

[↑ Back to docs](arg_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](arg_h_docs.md)

### `line`

```
/**
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
```

[↑ Back to docs](arg_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](arg_h_docs.md)

### `Must`

```
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   ...
```

[↑ Back to docs](arg_h_docs.md)

### `matching`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `max`

```
 *     -B,--buff-size <N>
 *     -c,--max-column-count <N>
 *     -r,--max-row-size <N>
```

[↑ Back to docs](arg_h_docs.md)

### `message`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)

### `min_len1`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `min_len2`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)


## N

### `NULL`

```
 * @param  err    return non-zero in the case of error
 * @return        next argument, if it exists, else NULL
 */
```

[↑ Back to docs](arg_h_docs.md)

### `need`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `new`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `next`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)

### `non`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)

### `not`

```
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
 * @param cb callback to call
```

[↑ Back to docs](arg_h_docs.md)

### `number`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)


## O

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](arg_h_docs.md)

### `option`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `options`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `opts_out`

```
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv_get_default_opts()`, then with
 * the below common o...
```

[↑ Back to docs](arg_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](arg_h_docs.md)

### `other`

```
 *     -t,--tab-delim
 *     -O,--other-delim <C>
 *     -q,--no-quote
```

[↑ Back to docs](arg_h_docs.md)

### `out`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)


## P

### `param`

```
 * cannot be independently accessed)
 * @param cb callback to call
 * @param ctx pointer passed to callback
```

[↑ Back to docs](arg_h_docs.md)

### `parse`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `parser`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `partial`

```

/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t mi...
```

[↑ Back to docs](arg_h_docs.md)

### `passed`

```
 * @param cb callback to call
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
```

[↑ Back to docs](arg_h_docs.md)

### `pointer`

```
 * @param cb callback to call
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
```

[↑ Back to docs](arg_h_docs.md)

### `present`

```
 * Initializes opts_out with `zsv_get_default_opts()`, then with
 * the below common options if present:
 *     -B,--buff-size <N>
```

[↑ Back to docs](arg_h_docs.md)

### `print`

```
/**
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
```

[↑ Back to docs](arg_h_docs.md)

### `process`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `processed`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `progress`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)


## Q

### `quote`

```
 *     -O,--other-delim <C>
 *     -q,--no-quote
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
```

[↑ Back to docs](arg_h_docs.md)


## R

### `Return`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `reflect`

```
 *                   with size of at least argc * sizeof(*argv)
 * @param  opts_out  options, updated to reflect any processed args
 * @return        ...
```

[↑ Back to docs](arg_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](arg_h_docs.md)

### `return`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](arg_h_docs.md)

### `row`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)

### `rows`

```
 * @param ctx pointer passed to callback
 * @param frequency number of rows to parse between progress calls
 */
```

[↑ Back to docs](arg_h_docs.md)

### `rows_interval`

```
 */
void zsv_set_default_progress_callback(zsv_progress_callback cb, void *ctx, size_t rows_interval,
                                       unsigned ...
```

[↑ Back to docs](arg_h_docs.md)

### `rowspan`

```
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply header depth (rowspan) ...
```

[↑ Back to docs](arg_h_docs.md)


## S

### `seconds_interval`

```
void zsv_set_default_progress_callback(zsv_progress_callback cb, void *ctx, size_t rows_interval,
                                       unsigned int ...
```

[↑ Back to docs](arg_h_docs.md)

### `set`

```
/**
 * set or get default parser options
 */
```

[↑ Back to docs](arg_h_docs.md)

### `size`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `size_t`

```
/* havearg(): case-insensitive partial arg matching */
char havearg(const char *arg, const char *form1, size_t min_len1, const char *form2, size_t min...
```

[↑ Back to docs](arg_h_docs.md)

### `sizeof`

```
 * @param  argv_out  array of unprocessed arg values. Must be allocated by caller
 *                   with size of at least argc * sizeof(*argv)
 * @...
```

[↑ Back to docs](arg_h_docs.md)

### `span`

```
 *     -S,--keep-blank-headers: disable default behavior of ignoring leading blank rows
 *     -d,--header-row-span <n>: apply header depth (rowspan) ...
```

[↑ Back to docs](arg_h_docs.md)

### `stripped`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `struct`

```
 */
void zsv_set_default_opts(struct zsv_opts);

```

[↑ Back to docs](arg_h_docs.md)

### `success`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)


## T

### `The`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `tab`

```
 *     -r,--max-row-size <N>
 *     -t,--tab-delim
 *     -O,--other-delim <C>
```

[↑ Back to docs](arg_h_docs.md)

### `test`

```
 *
 * @param  argc_i index of next arg to test
 * @param  argc   total arg count
```

[↑ Back to docs](arg_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `then`

```
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv_get_default_opts()`, then with
 * the below common o...
```

[↑ Back to docs](arg_h_docs.md)

### `total`

```
 * @param  argc_i index of next arg to test
 * @param  argc   total arg count
 * @param  argv   args to process
```

[↑ Back to docs](arg_h_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](arg_h_docs.md)

### `unprocessed`

```
 * @param  argv      args to process
 * @param  argc_out  count of unprocessed args
 * @param  argv_out  array of unprocessed arg values. Must be allo...
```

[↑ Back to docs](arg_h_docs.md)

### `unsigned`

```
void zsv_set_default_progress_callback(zsv_progress_callback cb, void *ctx, size_t rows_interval,
                                       unsigned int ...
```

[↑ Back to docs](arg_h_docs.md)

### `updated`

```
 *                   with size of at least argc * sizeof(*argv)
 * @param  opts_out  options, updated to reflect any processed args
 * @return        ...
```

[↑ Back to docs](arg_h_docs.md)


## V

### `valid`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `value`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `values`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)

### `verbose`

```
 *     -d,--header-row-span <n>: apply header depth (rowspan) of n
 *     -v,--verbose
 *
```

[↑ Back to docs](arg_h_docs.md)

### `void`

```
 */
void zsv_set_default_opts(struct zsv_opts);

```

[↑ Back to docs](arg_h_docs.md)


## W

### `wasm`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)

### `where`

```
/**
 * set the default option progress callback (e.g. from wasm where `struct zsv_opts`
 * cannot be independently accessed)
```

[↑ Back to docs](arg_h_docs.md)

### `will`

```
 * Fetch the next arg, if it exists, else print an error message
 * The argc_i argument does not need to be valid; it will be checked
 * against argc.
```

[↑ Back to docs](arg_h_docs.md)

### `with`

```
 * Convert common command-line arguments to zsv_opts
 * Return new argc/argv values with processed args stripped out
 * Initializes opts_out with `zsv...
```

[↑ Back to docs](arg_h_docs.md)


## Z

### `ZSV_ARG_H`

```

#ifndef ZSV_ARG_H
#define ZSV_ARG_H
```

[↑ Back to docs](arg_h_docs.md)

### `ZSV_EXTRAS`

```

#ifdef ZSV_EXTRAS

```

[↑ Back to docs](arg_h_docs.md)

### `zero`

```
 * @param  opts_out  options, updated to reflect any processed args
 * @return           zero on success, non-zero on error
 */
```

[↑ Back to docs](arg_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](arg_h_docs.md)

### `zsv_args_to_opts`

```
 */
enum zsv_status zsv_args_to_opts(int argc, const char *argv[], int *argc_out, const char **argv_out,
                                 struct zsv_o...
```

[↑ Back to docs](arg_h_docs.md)

### `zsv_clear_default_opts`

```

void zsv_clear_default_opts(void);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_completed_callback`

```
 */
void zsv_set_default_completed_callback(zsv_completed_callback cb, void *ctx);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_get_default_opts`

```

struct zsv_opts zsv_get_default_opts(void);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_next_arg`

```
 * Example:
 *   const char *value = zsv_next_arg(++arg_i, argc, argv, &err);
 *
```

[↑ Back to docs](arg_h_docs.md)

### `zsv_opts`

```
 */
void zsv_set_default_opts(struct zsv_opts);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_progress_callback`

```
 */
void zsv_set_default_progress_callback(zsv_progress_callback cb, void *ctx, size_t rows_interval,
                                       unsigned ...
```

[↑ Back to docs](arg_h_docs.md)

### `zsv_set_default_completed_callback`

```
 */
void zsv_set_default_completed_callback(zsv_completed_callback cb, void *ctx);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_set_default_opts`

```
 */
void zsv_set_default_opts(struct zsv_opts);

```

[↑ Back to docs](arg_h_docs.md)

### `zsv_set_default_progress_callback`

```
 */
void zsv_set_default_progress_callback(zsv_progress_callback cb, void *ctx, size_t rows_interval,
                                       unsigned ...
```

[↑ Back to docs](arg_h_docs.md)

### `zsv_status`

```
 */
enum zsv_status zsv_args_to_opts(int argc, const char *argv[], int *argc_out, const char **argv_out,
                                 struct zsv_o...
```

[↑ Back to docs](arg_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
