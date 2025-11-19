# Keywords Index: cache.h

**Source:** `third_party/zsv/include/zsv/utils/cache.h`
**Total Keywords:** 56

---


## A

### `and`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)


## C

### `Cache`

```
/**
 * Cache path definitions
 */
```

[↑ Back to docs](cache_h_docs.md)

### `Caller`

```
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
 */
```

[↑ Back to docs](cache_h_docs.md)

### `cache`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `cache_filename`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `char`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `const`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)

### `constants`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)

### `create_dir`

```

unsigned char *zsv_cache_filepath(const unsigned char *data_filepath, enum zsv_cache_type type, char create_dir,
                                  ch...
```

[↑ Back to docs](cache_h_docs.md)

### `ctype`

```

int zsv_cache_print(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *default_value);

```

[↑ Back to docs](cache_h_docs.md)


## D

### `data`

```
#ifdef _WIN32
#define ZSV_CACHE_DIR "." ZSV_CACHE_PREFIX "\\data"
#else
```

[↑ Back to docs](cache_h_docs.md)

### `data_filepath`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `default_value`

```

int zsv_cache_print(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *default_value);

```

[↑ Back to docs](cache_h_docs.md)

### `define`

```
#ifndef ZSV_CACHE_H
#define ZSV_CACHE_H

```

[↑ Back to docs](cache_h_docs.md)

### `definitions`

```
/**
 * Cache path definitions
 */
```

[↑ Back to docs](cache_h_docs.md)


## E

### `else`

```
#define ZSV_CACHE_DIR "." ZSV_CACHE_PREFIX "\\data"
#else
#define ZSV_CACHE_DIR "." ZSV_CACHE_PREFIX "/data"
```

[↑ Back to docs](cache_h_docs.md)

### `endif`

```
#define ZSV_CACHE_PREFIX "zsv"
#endif

```

[↑ Back to docs](cache_h_docs.md)

### `enum`

```

enum zsv_cache_type {
  zsv_cache_type_property = 1,
```

[↑ Back to docs](cache_h_docs.md)


## F

### `file`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `filepath`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `filter`

```
int zsv_modify_cache_file(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *json_value1,
                          const ...
```

[↑ Back to docs](cache_h_docs.md)

### `folder`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `for`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `free`

```
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
 */
```

[↑ Back to docs](cache_h_docs.md)


## G

### `given`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)


## I

### `ifdef`

```
 */
#ifdef _WIN32
#define ZSV_CACHE_DIR "." ZSV_CACHE_PREFIX "\\data"
```

[↑ Back to docs](cache_h_docs.md)

### `ifndef`

```
#ifndef ZSV_CACHE_H
#define ZSV_CACHE_H
```

[↑ Back to docs](cache_h_docs.md)

### `int`

```

int zsv_cache_print(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *default_value);

```

[↑ Back to docs](cache_h_docs.md)


## J

### `json_value1`

```

int zsv_modify_cache_file(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *json_value1,
                          const...
```

[↑ Back to docs](cache_h_docs.md)

### `json_value2`

```
int zsv_modify_cache_file(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *json_value1,
                          const ...
```

[↑ Back to docs](cache_h_docs.md)


## M

### `must`

```
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
 */
```

[↑ Back to docs](cache_h_docs.md)


## O

### `Overridable`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)


## P

### `path`

```
/**
 * Cache path definitions
 */
```

[↑ Back to docs](cache_h_docs.md)

### `props`

```

#define ZSV_CACHE_PROPERTIES_NAME "props"

```

[↑ Back to docs](cache_h_docs.md)


## R

### `Return`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `result`

```
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
 */
```

[↑ Back to docs](cache_h_docs.md)

### `returned`

```
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
 */
```

[↑ Back to docs](cache_h_docs.md)


## T

### `temp_file`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `the`

```
/**
 * Return the folder or file path to the cache for a given data file
 * Caller must free the returned result
```

[↑ Back to docs](cache_h_docs.md)

### `type`

```

enum zsv_cache_type {
  zsv_cache_type_property = 1,
```

[↑ Back to docs](cache_h_docs.md)


## U

### `unsigned`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)


## Z

### `ZSV_CACHE_DIR`

```
#ifdef _WIN32
#define ZSV_CACHE_DIR "." ZSV_CACHE_PREFIX "\\data"
#else
```

[↑ Back to docs](cache_h_docs.md)

### `ZSV_CACHE_H`

```
#ifndef ZSV_CACHE_H
#define ZSV_CACHE_H
```

[↑ Back to docs](cache_h_docs.md)

### `ZSV_CACHE_PREFIX`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)

### `ZSV_CACHE_PROPERTIES_NAME`

```

#define ZSV_CACHE_PROPERTIES_NAME "props"

```

[↑ Back to docs](cache_h_docs.md)

### `ZSV_TEMPFILE_SUFFIX`

```
/**
 * Overridable constants: ZSV_CACHE_PREFIX and ZSV_TEMPFILE_SUFFIX
 */
```

[↑ Back to docs](cache_h_docs.md)

### `zsv`

```
#ifndef ZSV_CACHE_PREFIX
#define ZSV_CACHE_PREFIX "zsv"
#endif
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_filepath`

```

unsigned char *zsv_cache_filepath(const unsigned char *data_filepath, enum zsv_cache_type type, char create_dir,
                                  ch...
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_path`

```
 */
unsigned char *zsv_cache_path(const unsigned char *data_filepath, const unsigned char *cache_filename, char temp_file);

```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_print`

```

int zsv_cache_print(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *default_value);

```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_remove`

```

int zsv_cache_remove(const unsigned char *filepath, enum zsv_cache_type ctype);

```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_type`

```

enum zsv_cache_type {
  zsv_cache_type_property = 1,
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_type_overwrite`

```
  zsv_cache_type_tag,
  zsv_cache_type_overwrite
};
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_type_property`

```
enum zsv_cache_type {
  zsv_cache_type_property = 1,
  zsv_cache_type_tag,
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_cache_type_tag`

```
  zsv_cache_type_property = 1,
  zsv_cache_type_tag,
  zsv_cache_type_overwrite
```

[↑ Back to docs](cache_h_docs.md)

### `zsv_modify_cache_file`

```

int zsv_modify_cache_file(const unsigned char *filepath, enum zsv_cache_type ctype, const unsigned char *json_value1,
                          const...
```

[↑ Back to docs](cache_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
