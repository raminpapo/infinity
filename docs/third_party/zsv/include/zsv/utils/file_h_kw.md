# Keywords Index: file.h

**Source:** `third_party/zsv/include/zsv/utils/file.h`
**Total Keywords:** 131

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](file_h_docs.md)

### `allocated`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `any`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `argument`

```
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
 *
```

[↑ Back to docs](file_h_docs.md)


## B

### `base`

```
/**
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
```

[↑ Back to docs](file_h_docs.md)

### `basename`

```
 */
size_t zsv_dir_len_basename(const char *filepath, const char **basename);

```

[↑ Back to docs](file_h_docs.md)

### `been`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `buff`

```
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
 * @param byt...
```

[↑ Back to docs](file_h_docs.md)

### `buffer`

```
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
 * @param byt...
```

[↑ Back to docs](file_h_docs.md)

### `but`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `bytes`

```
 * @param buff       pointer to the buffer of data to write
 * @param bytes_read number of bytes in the buffer to write
 */
```

[↑ Back to docs](file_h_docs.md)

### `bytes_read`

```
 * @param buff       pointer to the buffer of data to write
 * @param bytes_read number of bytes in the buffer to write
 */
```

[↑ Back to docs](file_h_docs.md)


## C

### `Check`

```
/**
 * Check if a file exists and is readable (with fopen + "rb")
 *
```

[↑ Back to docs](file_h_docs.md)

### `Copy`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `Create`

```
/**
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
```

[↑ Back to docs](file_h_docs.md)

### `callback`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)

### `caller`

```
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
 *
```

[↑ Back to docs](file_h_docs.md)

### `can`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)

### `cast`

```
 *
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
```

[↑ Back to docs](file_h_docs.md)

### `char`

```
 */
char *zsv_get_temp_filename(const char *prefix);

```

[↑ Back to docs](file_h_docs.md)

### `code`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `const`

```
 */
char *zsv_get_temp_filename(const char *prefix);

```

[↑ Back to docs](file_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)


## D

### `data`

```
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
 * @param byt...
```

[↑ Back to docs](file_h_docs.md)

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `dest`

```
 */
int zsv_copy_file(const char *src, const char *dest);

```

[↑ Back to docs](file_h_docs.md)

### `destination`

```
/**
 * Copy a file, given source and destination FILE pointers
 * Return error number per errno.h
```

[↑ Back to docs](file_h_docs.md)

### `directories`

```
/**
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
```

[↑ Back to docs](file_h_docs.md)

### `directory`

```
/**
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
```

[↑ Back to docs](file_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)


## E

### `else`

```
#define LINEEND "\r\n"
#else
#define LINEEND "\n"
```

[↑ Back to docs](file_h_docs.md)

### `endif`

```
#define LINEEND "\n"
#endif
#endif // LINEEND
```

[↑ Back to docs](file_h_docs.md)

### `err`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `errno`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `error`

```
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
 */
```

[↑ Back to docs](file_h_docs.md)

### `exists`

```
/**
 * Check if a file exists and is readable (with fopen + "rb")
 *
```

[↑ Back to docs](file_h_docs.md)


## F

### `FILE`

```

#ifndef ZSV_FILE_H
#define ZSV_FILE_H
```

[↑ Back to docs](file_h_docs.md)

### `FILEp`

```
 *
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
```

[↑ Back to docs](file_h_docs.md)

### `Function`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)

### `f_out`

```
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success, set to the opened ...
```

[↑ Back to docs](file_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `filename`

```
 */
char *zsv_get_temp_filename(const char *prefix);

```

[↑ Back to docs](file_h_docs.md)

### `filepath`

```
 */
size_t zsv_dir_len_basename(const char *filepath, const char **basename);

```

[↑ Back to docs](file_h_docs.md)

### `fopen`

```
/**
 * Check if a file exists and is readable (with fopen + "rb")
 *
```

[↑ Back to docs](file_h_docs.md)

### `free`

```
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
 *
```

[↑ Back to docs](file_h_docs.md)

### `fwrite`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)


## G

### `Get`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `given`

```
/**
 * Copy a file, given source and destination FILE pointers
 * Return error number per errno.h
```

[↑ Back to docs](file_h_docs.md)


## H

### `have`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `heap`

```
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
 *
```

[↑ Back to docs](file_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)


## I

### `ifndef`

```

#ifndef ZSV_FILE_H
#define ZSV_FILE_H
```

[↑ Back to docs](file_h_docs.md)

### `include`

```

#include <stdio.h>

```

[↑ Back to docs](file_h_docs.md)

### `int`

```
 */
int zsv_file_exists(const char *filename);

```

[↑ Back to docs](file_h_docs.md)


## L

### `LINEEND`

```

#ifndef LINEEND
#if defined(WIN32) || defined(_WIN64) || defined(_WIN32)
```

[↑ Back to docs](file_h_docs.md)

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `length`

```
/**
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
```

[↑ Back to docs](file_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)

### `message`

```
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
 */
```

[↑ Back to docs](file_h_docs.md)


## N

### `name`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `needed`

```
/**
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
```

[↑ Back to docs](file_h_docs.md)

### `non`

```
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
 */
```

[↑ Back to docs](file_h_docs.md)

### `not`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `number`

```
 * @param buff       pointer to the buffer of data to write
 * @param bytes_read number of bytes in the buffer to write
 */
```

[↑ Back to docs](file_h_docs.md)


## O

### `object`

```
 *
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
```

[↑ Back to docs](file_h_docs.md)

### `opened`

```
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success, set to the opened ...
```

[↑ Back to docs](file_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)


## P

### `param`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `path`

```
/**
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
```

[↑ Back to docs](file_h_docs.md)

### `per`

```
 * Copy a file, given source and destination FILE pointers
 * Return error number per errno.h
 */
```

[↑ Back to docs](file_h_docs.md)

### `pointer`

```
 *
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
```

[↑ Back to docs](file_h_docs.md)

### `pointers`

```
/**
 * Copy a file, given source and destination FILE pointers
 * Return error number per errno.h
```

[↑ Back to docs](file_h_docs.md)

### `portion`

```
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
 * and the base name portion of the pat...
```

[↑ Back to docs](file_h_docs.md)

### `prefix`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `prefixed`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `prints`

```
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
 */
```

[↑ Back to docs](file_h_docs.md)

### `provided`

```
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success, set to the opened ...
```

[↑ Back to docs](file_h_docs.md)

### `ptr`

```
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success, set to the opened ...
```

[↑ Back to docs](file_h_docs.md)


## R

### `Return`

```
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
 * and the base name portion of the pat...
```

[↑ Back to docs](file_h_docs.md)

### `Returns`

```
 * Get a file path's directory length and base name
 * Returns the length of the directory portion of the path
 * and the base name portion of the pat...
```

[↑ Back to docs](file_h_docs.md)

### `readable`

```
/**
 * Check if a file exists and is readable (with fopen + "rb")
 *
```

[↑ Back to docs](file_h_docs.md)

### `readbale`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](file_h_docs.md)

### `resulting`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `returned`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `returns`

```
 * @param filename
 * @returns: true  (1) if file exists
 */
```

[↑ Back to docs](file_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](file_h_docs.md)


## S

### `same`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)

### `set`

```
 * @param filename
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success,...
```

[↑ Back to docs](file_h_docs.md)

### `should`

```
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
 *
```

[↑ Back to docs](file_h_docs.md)

### `size_t`

```
 */
size_t zsv_filter_write(void *FILEp, unsigned char *buff, size_t bytes_read);

```

[↑ Back to docs](file_h_docs.md)

### `source`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](file_h_docs.md)

### `src`

```
 */
int zsv_copy_file(const char *src, const char *dest);

```

[↑ Back to docs](file_h_docs.md)

### `stdio`

```

#include <stdio.h>

```

[↑ Back to docs](file_h_docs.md)

### `string`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `success`

```
 * @param err      if file is not readbale, *err is set to a code as defined in errno.h
 * @param f_out:   if provided, on success, set to the opened ...
```

[↑ Back to docs](file_h_docs.md)


## T

### `The`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `temp`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `that`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `true`

```
 * @param filename
 * @returns: true  (1) if file exists
 */
```

[↑ Back to docs](file_h_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](file_h_docs.md)

### `unsigned`

```
 */
size_t zsv_filter_write(void *FILEp, unsigned char *buff, size_t bytes_read);

```

[↑ Back to docs](file_h_docs.md)

### `used`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)


## V

### `value`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `void`

```
 *
 * @param FILEp      pointer to a FILE object, cast as a void *, to write to
 * @param buff       pointer to the buffer of data to write
```

[↑ Back to docs](file_h_docs.md)


## W

### `WIN32`

```
#ifndef LINEEND
#if defined(WIN32) || defined(_WIN64) || defined(_WIN32)
#define LINEEND "\r\n"
```

[↑ Back to docs](file_h_docs.md)

### `which`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `will`

```
/**
 * Get a temp file name. The returned value, if any, will have been allocated
 * on the heap, and the caller should `free()`
```

[↑ Back to docs](file_h_docs.md)

### `with`

```
 *
 * @param prefix string with which the resulting file name will be prefixed
 */
```

[↑ Back to docs](file_h_docs.md)

### `write`

```
/**
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
```

[↑ Back to docs](file_h_docs.md)


## Z

### `ZSV_FILE_H`

```

#ifndef ZSV_FILE_H
#define ZSV_FILE_H
```

[↑ Back to docs](file_h_docs.md)

### `zero`

```
 * Copy a file. Create any needed directories
 * On error, prints error message and returns non-zero
 */
```

[↑ Back to docs](file_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](file_h_docs.md)

### `zsv_copy_file`

```
 */
int zsv_copy_file(const char *src, const char *dest);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_copy_file_ptr`

```
 */
int zsv_copy_file_ptr(FILE *src, FILE *dest);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_dir_len_basename`

```
 */
size_t zsv_dir_len_basename(const char *filepath, const char **basename);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_file_exists`

```
 */
int zsv_file_exists(const char *filename);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_file_readable`

```
 */
int zsv_file_readable(const char *filename, int *err, FILE **f_out);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_filter_write`

```
 */
size_t zsv_filter_write(void *FILEp, unsigned char *buff, size_t bytes_read);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_get_temp_filename`

```
 */
char *zsv_get_temp_filename(const char *prefix);

```

[↑ Back to docs](file_h_docs.md)

### `zsv_set_scan_filter`

```
 * Function that is the same as `fwrite()`, but can be used as a callback
 * argument to `zsv_set_scan_filter()`
 *
```

[↑ Back to docs](file_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
