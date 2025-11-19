# Keywords Index: dirs.h

**Source:** `third_party/zsv/include/zsv/utils/dirs.h`
**Total Keywords:** 232

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `all`

```
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `already`

```

#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that w...
```

[↑ Back to docs](dirs_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `any`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)

### `are`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)


## B

### `backslashes`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)

### `begin`

```
 *
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
```

[↑ Back to docs](dirs_h_docs.md)

### `being`

```
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir name of current entry being processed...
```

[↑ Back to docs](dirs_h_docs.md)

### `below`

```
 * @param        : file path to output to, or NULL to output to stdout
 * @flags        : ZSV_DIR_FLAG_xxx values as defined below
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `buff`

```
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, or 0 if failed
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `buffer`

```
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `bufflen`

```
 * returns 0 if no home dir could be found
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
```

[↑ Back to docs](dirs_h_docs.md)

### `buffsize`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)


## C

### `Check`

```
/**
 * Check if a directory exists
 * return true (non-zero) or false (zero)
```

[↑ Back to docs](dirs_h_docs.md)

### `Convert`

```
/**
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
```

[↑ Back to docs](dirs_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `caller`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)

### `char`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)

### `children`

```
 *
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
```

[↑ Back to docs](dirs_h_docs.md)

### `compile`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)

### `configuration`

```
/**
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
```

[↑ Back to docs](dirs_h_docs.md)

### `const`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)

### `content`

```
/**
 * Recursively remove a directory and all of its contents
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `contents`

```
/**
 * Recursively remove a directory and all of its contents
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `context`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `could`

```
 *   ex: zsv_get_home_dir(char[MAX_PATH], MAX_PATH)
 * returns 0 if no home dir could be found
 * returns > 0 and < bufflen on success
```

[↑ Back to docs](dirs_h_docs.md)

### `create`

```
 *
 * @param target_dir : directory to create / import into
 * @param        : file path to output to, or NULL to output to stdout
```

[↑ Back to docs](dirs_h_docs.md)

### `created`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)

### `ctx`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)

### `current`

```
/**
 * Get the path of the current executable
 */
```

[↑ Back to docs](dirs_h_docs.md)


## D

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `depth`

```

typedef int (*zsv_foreach_dirent_handler)(struct zsv_foreach_dirent_handle *h, size_t depth);

```

[↑ Back to docs](dirs_h_docs.md)

### `determined`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)

### `determining`

```
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter     : filter determining which files to export
 ...
```

[↑ Back to docs](dirs_h_docs.md)

### `dictionary`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)

### `dir`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)

### `dir_path`

```
 *
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
```

[↑ Back to docs](dirs_h_docs.md)

### `directory`

```
/**
 * Check if a directory exists
 * return true (non-zero) or false (zero)
```

[↑ Back to docs](dirs_h_docs.md)

### `dirs`

```
/**
 * Make a directory, as well as any intermediate dirs
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `dry`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)


## E

### `else`

```
#define FILESLASH '\\'
#else
#define FILESLASH '/'
```

[↑ Back to docs](dirs_h_docs.md)

### `endif`

```
#define FILENAME_MAX MAX_PATH
#endif

```

[↑ Back to docs](dirs_h_docs.md)

### `entirely`

```
  zsv_foreach_dirent_handler
    filter;         /* filter function; return 1 to process this node. if node is dir, return 0 to skip entirely */
  siz...
```

[↑ Back to docs](dirs_h_docs.md)

### `entries`

```
/**
 * Recursively process entries (files and folders) in a directory
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `entry`

```
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir name of current entry being processed...
```

[↑ Back to docs](dirs_h_docs.md)

### `error`

```
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `executable`

```
/**
 * Get the path of the current executable
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `exist`

```
/**
 * Check if a directory exists
 * return true (non-zero) or false (zero)
```

[↑ Back to docs](dirs_h_docs.md)

### `exists`

```
/**
 * Check if a directory exists
 * return true (non-zero) or false (zero)
```

[↑ Back to docs](dirs_h_docs.md)

### `export`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `exported`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)


## F

### `FILE`

```
/* Maximum length of file name */
#if !defined(FILENAME_MAX)
#define FILENAME_MAX MAX_PATH
```

[↑ Back to docs](dirs_h_docs.md)

### `FILENAME_MAX`

```
/* Maximum length of file name */
#if !defined(FILENAME_MAX)
#define FILENAME_MAX MAX_PATH
```

[↑ Back to docs](dirs_h_docs.md)

### `FILESLASH`

```
/* file slash */
#if !defined(FILESLASH)
#ifdef _WIN32
```

[↑ Back to docs](dirs_h_docs.md)

### `Files`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `fail`

```
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, or 0 if failed
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `failed`

```
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, or 0 if failed
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `false`

```
 * Check if a directory exists
 * return true (non-zero) or false (zero)
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `file_filter`

```
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter     : filter determining which files to export
 ...
```

[↑ Back to docs](dirs_h_docs.md)

### `files`

```
/**
 * Recursively process entries (files and folders) in a directory
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `filter`

```

struct zsv_dir_filter {
  zsv_foreach_dirent_handler
```

[↑ Back to docs](dirs_h_docs.md)

### `flags`

```
 * @param        : file path to output to, or NULL to output to stdout
 * @flags        : ZSV_DIR_FLAG_xxx values as defined below
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `folders`

```
/**
 * Recursively process entries (files and folders) in a directory
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `for`

```

struct zsv_foreach_dirent_handle {
  const char *parent;           /* name of the parent directory */
```

[↑ Back to docs](dirs_h_docs.md)

### `found`

```
 *   ex: zsv_get_home_dir(char[MAX_PATH], MAX_PATH)
 * returns 0 if no home dir could be found
 * returns > 0 and < bufflen on success
```

[↑ Back to docs](dirs_h_docs.md)

### `fsrc`

```

int zsv_dir_from_json(const unsigned char *target_dir, FILE *fsrc,
                      unsigned int flags, // ZSV_DIR_FLAG_XX
```

[↑ Back to docs](dirs_h_docs.md)

### `function`

```
  zsv_foreach_dirent_handler
    filter;         /* filter function; return 1 to process this node. if node is dir, return 0 to skip entirely */
  siz...
```

[↑ Back to docs](dirs_h_docs.md)

### `fwd`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)


## G

### `Get`

```
/**
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
```

[↑ Back to docs](dirs_h_docs.md)


## H

### `handler`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)

### `handling`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `home`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](dirs_h_docs.md)


## I

### `ifdef`

```
#if !defined(FILESLASH)
#ifdef _WIN32
#define FILESLASH '\\'
```

[↑ Back to docs](dirs_h_docs.md)

### `ifndef`

```

#ifndef ZSV_DIRS_H
#define ZSV_DIRS_H
```

[↑ Back to docs](dirs_h_docs.md)

### `import`

```
 *
 * @param target_dir : directory to create / import into
 * @param        : file path to output to, or NULL to output to stdout
```

[↑ Back to docs](dirs_h_docs.md)

### `include`

```

#include <stdio.h>

```

[↑ Back to docs](dirs_h_docs.md)

### `independent`

```
/**
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
```

[↑ Back to docs](dirs_h_docs.md)

### `instead`

```
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `int`

```
 */
int zsv_get_home_dir(char *buff, size_t bufflen);

```

[↑ Back to docs](dirs_h_docs.md)

### `intermediate`

```
/**
 * Make a directory, as well as any intermediate dirs
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `into`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `inverse`

```
 * Convert a JSON stream into file and directory contents
 * This function is the inverse of zsv_dir_to_json()
 * Output schema is a dictionary where ...
```

[↑ Back to docs](dirs_h_docs.md)

### `is`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `is_dir`

```
  unsigned char verbose : 1;
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 w...
```

[↑ Back to docs](dirs_h_docs.md)

### `its`

```
/**
 * Recursively remove a directory and all of its contents
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)


## J

### `JSON`

```
/**
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
```

[↑ Back to docs](dirs_h_docs.md)

### `json`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)


## K

### `key`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `large`

```
 * Files named with .json suffix will be exported as JSON (content must be valid JSON)
 * Files named with any other suffix will be exported as a sing...
```

[↑ Back to docs](dirs_h_docs.md)

### `length`

```

/* Maximum length of file name */
#if !defined(FILENAME_MAX)
```

[↑ Back to docs](dirs_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `local`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)


## M

### `MAX_PATH`

```
#if !defined(FILENAME_MAX)
#define FILENAME_MAX MAX_PATH
#endif
```

[↑ Back to docs](dirs_h_docs.md)

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `Make`

```
/**
 * Make a directory, as well as any intermediate dirs
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `Maximum`

```

/* Maximum length of file name */
#if !defined(FILENAME_MAX)
```

[↑ Back to docs](dirs_h_docs.md)

### `max`

```
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
 * @pa...
```

[↑ Back to docs](dirs_h_docs.md)

### `max_depth`

```
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
 * @pa...
```

[↑ Back to docs](dirs_h_docs.md)

### `maximum`

```
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
 * @pa...
```

[↑ Back to docs](dirs_h_docs.md)

### `mkdir`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `must`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)


## N

### `NULL`

```
 * @param parent_dir      : directory to export
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter ...
```

[↑ Back to docs](dirs_h_docs.md)

### `name`

```

/* Maximum length of file name */
#if !defined(FILENAME_MAX)
```

[↑ Back to docs](dirs_h_docs.md)

### `named`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `names`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)

### `no_recurse`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `node`

```
  zsv_foreach_dirent_handler
    filter;         /* filter function; return 1 to process this node. if node is dir, return 0 to skip entirely */
  siz...
```

[↑ Back to docs](dirs_h_docs.md)

### `non`

```
 * Check if a directory exists
 * return true (non-zero) or false (zero)
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `not`

```
 * Files named with .json suffix will be exported as JSON (content must be valid JSON)
 * Files named with any other suffix will be exported as a sing...
```

[↑ Back to docs](dirs_h_docs.md)


## O

### `Output`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `other`

```
 * Files named with .json suffix will be exported as JSON (content must be valid JSON)
 * Files named with any other suffix will be exported as a sing...
```

[↑ Back to docs](dirs_h_docs.md)

### `output`

```
 * @param ctx         : pointer passed to the handler
 * @param verbose     : non-zero for verbose output
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `output_filename`

```
 * @param parent_dir      : directory to export
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter ...
```

[↑ Back to docs](dirs_h_docs.md)

### `overwrite`

```

#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that w...
```

[↑ Back to docs](dirs_h_docs.md)

### `overwritten`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)


## P

### `param`

```
 *
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
```

[↑ Back to docs](dirs_h_docs.md)

### `parent`

```
struct zsv_foreach_dirent_handle {
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir na...
```

[↑ Back to docs](dirs_h_docs.md)

### `parent_and_entry`

```
  const char *entry;            /* file / dir name of current entry being processed */
  const char *parent_and_entry; /* parent + entry separated by ...
```

[↑ Back to docs](dirs_h_docs.md)

### `parent_dir`

```
 *
 * @param parent_dir      : directory to export
 * @param output_filename : file path to output to, or NULL to output to stdout
```

[↑ Back to docs](dirs_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `pass`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)

### `passed`

```
 * @param handler     : caller-provided entry handler. return 0 on success, non-zero on error
 * @param ctx         : pointer passed to the handler
 *...
```

[↑ Back to docs](dirs_h_docs.md)

### `path`

```
/**
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
```

[↑ Back to docs](dirs_h_docs.md)

### `path_is_filename`

```
 */
int zsv_mkdirs(const char *path, char path_is_filename);

```

[↑ Back to docs](dirs_h_docs.md)

### `paths`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `perror`

```
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `pointer`

```
 * @param handler     : caller-provided entry handler. return 0 on success, non-zero on error
 * @param ctx         : pointer passed to the handler
 *...
```

[↑ Back to docs](dirs_h_docs.md)

### `prefix`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)

### `prevent`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `process`

```
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir name of current entry being processed...
```

[↑ Back to docs](dirs_h_docs.md)

### `processed`

```
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir name of current entry being processed...
```

[↑ Back to docs](dirs_h_docs.md)

### `processing`

```
 *
 * @param dir_path    : path of directory to begin processing children of
 * @param max_depth   : maximum depth to recurse, or 0 for no maximum
```

[↑ Back to docs](dirs_h_docs.md)

### `provided`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)


## R

### `Recursively`

```
/**
 * Recursively remove a directory and all of its contents
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `Returns`

```
 *
 * Returns 0 on success, non-zero on error
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `recurse`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `recursing`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `remove`

```
/**
 * Recursively remove a directory and all of its contents
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `replaced`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `return`

```
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, or 0 if failed
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `returns`

```
 *   ex: zsv_get_home_dir(char[MAX_PATH], MAX_PATH)
 * returns 0 if no home dir could be found
 * returns > 0 and < bufflen on success
```

[↑ Back to docs](dirs_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `run`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)


## S

### `schema`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)

### `separated`

```
  const char *entry;            /* file / dir name of current entry being processed */
  const char *parent_and_entry; /* parent + entry separated by ...
```

[↑ Back to docs](dirs_h_docs.md)

### `separator`

```
  const char *entry;            /* file / dir name of current entry being processed */
  const char *parent_and_entry; /* parent + entry separated by ...
```

[↑ Back to docs](dirs_h_docs.md)

### `set`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `should`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)

### `single`

```
/**
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
```

[↑ Back to docs](dirs_h_docs.md)

### `size_t`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)

### `skip`

```
  zsv_foreach_dirent_handler
    filter;         /* filter function; return 1 to process this node. if node is dir, return 0 to skip entirely */
  siz...
```

[↑ Back to docs](dirs_h_docs.md)

### `slash`

```

/* file slash */
#if !defined(FILESLASH)
```

[↑ Back to docs](dirs_h_docs.md)

### `small`

```
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `stat`

```

#include <sys/stat.h>

```

[↑ Back to docs](dirs_h_docs.md)

### `stdio`

```

#include <stdio.h>

```

[↑ Back to docs](dirs_h_docs.md)

### `stdout`

```
 * @param parent_dir      : directory to export
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter ...
```

[↑ Back to docs](dirs_h_docs.md)

### `stream`

```
/**
 * Convert a JSON stream into file and directory contents
 * This function is the inverse of zsv_dir_to_json()
```

[↑ Back to docs](dirs_h_docs.md)

### `string`

```
 * Files named with .json suffix will be exported as JSON (content must be valid JSON)
 * Files named with any other suffix will be exported as a sing...
```

[↑ Back to docs](dirs_h_docs.md)

### `struct`

```

struct zsv_foreach_dirent_handle {
  const char *parent;           /* name of the parent directory */
```

[↑ Back to docs](dirs_h_docs.md)

### `success`

```
 * returns 0 if no home dir could be found
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
```

[↑ Back to docs](dirs_h_docs.md)

### `suffix`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `sys`

```

#include <sys/stat.h>

```

[↑ Back to docs](dirs_h_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `target`

```
 *
 * @param target_dir : directory to create / import into
 * @param        : file path to output to, or NULL to output to stdout
```

[↑ Back to docs](dirs_h_docs.md)

### `target_dir`

```
 *
 * @param target_dir : directory to create / import into
 * @param        : file path to output to, or NULL to output to stdout
```

[↑ Back to docs](dirs_h_docs.md)

### `that`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `they`

```

#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that w...
```

[↑ Back to docs](dirs_h_docs.md)

### `this`

```
  unsigned char verbose : 1;
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 w...
```

[↑ Back to docs](dirs_h_docs.md)

### `time`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)

### `too`

```
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `trailing`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `true`

```
 * Check if a directory exists
 * return true (non-zero) or false (zero)
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `try`

```
  const char *parent;           /* name of the parent directory */
  const char *entry;            /* file / dir name of current entry being processed...
```

[↑ Back to docs](dirs_h_docs.md)

### `typedef`

```

typedef int (*zsv_foreach_dirent_handler)(struct zsv_foreach_dirent_handle *h, size_t depth);

```

[↑ Back to docs](dirs_h_docs.md)


## U

### `UNC`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](dirs_h_docs.md)

### `unsigned`

```
 */
int zsv_remove_dir_recursive(const unsigned char *path);

```

[↑ Back to docs](dirs_h_docs.md)

### `use`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `user`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `usr`

```
 * Get os-independent configuration file path
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, ...
```

[↑ Back to docs](dirs_h_docs.md)


## V

### `valid`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `value`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)

### `values`

```
 * @param        : file path to output to, or NULL to output to stdout
 * @flags        : ZSV_DIR_FLAG_xxx values as defined below
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `verbose`

```

  unsigned char verbose : 1;
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
```

[↑ Back to docs](dirs_h_docs.md)

### `void`

```

  void *ctx; /* caller-provided context to pass to handler */

```

[↑ Back to docs](dirs_h_docs.md)


## W

### `Win`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `was`

```
 * returns > 0 and < bufflen on success
 * returns > 0 and >= bufflen if buffer was too small
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `well`

```
/**
 * Make a directory, as well as any intermediate dirs
 * return zero on success
```

[↑ Back to docs](dirs_h_docs.md)

### `when`

```
  unsigned char is_dir : 1;     /* non-zero if this entry is a directory */
  unsigned char no_recurse : 1; /* set to 1 when handling a dir to prevent...
```

[↑ Back to docs](dirs_h_docs.md)

### `where`

```
 * Convert directory contents into a single JSON file
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json...
```

[↑ Back to docs](dirs_h_docs.md)

### `which`

```
 * @param output_filename : file path to output to, or NULL to output to stdout
 * @param file_filter     : filter determining which files to export
 ...
```

[↑ Back to docs](dirs_h_docs.md)

### `will`

```
 * Output schema is a dictionary where key = path and value = contents
 * Files named with .json suffix will be exported as JSON (content must be vali...
```

[↑ Back to docs](dirs_h_docs.md)

### `win`

```
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH]...
```

[↑ Back to docs](dirs_h_docs.md)

### `with`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `without`

```
/**
 * Get current user's home dir, without trailing slash
 * On win, any backslashes are replaced with fwd slash
```

[↑ Back to docs](dirs_h_docs.md)

### `works`

```
/**
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
```

[↑ Back to docs](dirs_h_docs.md)

### `would`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)

### `written`

```
 * prefix should be determined at compile time e.g. /usr/local or ""
 * @return length written to buff, or 0 if failed
 */
```

[↑ Back to docs](dirs_h_docs.md)


## Z

### `ZSV_DIRS_H`

```

#ifndef ZSV_DIRS_H
#define ZSV_DIRS_H
```

[↑ Back to docs](dirs_h_docs.md)

### `ZSV_DIR_FLAG_DRY`

```
#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that wo...
```

[↑ Back to docs](dirs_h_docs.md)

### `ZSV_DIR_FLAG_FORCE`

```

#define ZSV_DIR_FLAG_FORCE 1 /* overwrite target files if they already exist */
#define ZSV_DIR_FLAG_DRY 2   /* dry run, output names of files that w...
```

[↑ Back to docs](dirs_h_docs.md)

### `ZSV_DIR_FLAG_XX`

```
int zsv_dir_from_json(const unsigned char *target_dir, FILE *fsrc,
                      unsigned int flags, // ZSV_DIR_FLAG_XX
                      ...
```

[↑ Back to docs](dirs_h_docs.md)

### `ZSV_DIR_FLAG_xxx`

```
 * @param        : file path to output to, or NULL to output to stdout
 * @flags        : ZSV_DIR_FLAG_xxx values as defined below
 *
```

[↑ Back to docs](dirs_h_docs.md)

### `zero`

```
 * Check if a directory exists
 * return true (non-zero) or false (zero)
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_dir_exists`

```
 */
int zsv_dir_exists(const char *path);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_dir_filter`

```

struct zsv_dir_filter {
  zsv_foreach_dirent_handler
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_dir_from_json`

```

int zsv_dir_from_json(const unsigned char *target_dir, FILE *fsrc,
                      unsigned int flags, // ZSV_DIR_FLAG_XX
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_dir_to_json`

```
 */
int zsv_dir_to_json(const unsigned char *parent_dir, const unsigned char *output_filename,
                    struct zsv_dir_filter *file_filter,...
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_foreach_dirent`

```

struct zsv_foreach_dirent_handle {
  const char *parent;           /* name of the parent directory */
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_foreach_dirent_handle`

```

struct zsv_foreach_dirent_handle {
  const char *parent;           /* name of the parent directory */
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_foreach_dirent_handler`

```

typedef int (*zsv_foreach_dirent_handler)(struct zsv_foreach_dirent_handle *h, size_t depth);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_get_config_dir`

```
 */
size_t zsv_get_config_dir(char *buff, size_t buffsize, const char *prefix);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_get_executable_path`

```
 */
size_t zsv_get_executable_path(char *buff, size_t buffsize);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_get_home_dir`

```
 * On win, any backslashes are replaced with fwd slash
 *   ex: zsv_get_home_dir(char[MAX_PATH], MAX_PATH)
 * returns 0 if no home dir could be found
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_mkdir`

```
 */
int zsv_mkdir(const char *path);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_mkdirs`

```
 */
int zsv_mkdirs(const char *path, char path_is_filename);

```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_perror`

```
 * mkdir that works with UNC paths on Win
 * if fail, use zsv_perror() instead of perror()
 */
```

[↑ Back to docs](dirs_h_docs.md)

### `zsv_remove_dir_recursive`

```
 */
int zsv_remove_dir_recursive(const unsigned char *path);

```

[↑ Back to docs](dirs_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
