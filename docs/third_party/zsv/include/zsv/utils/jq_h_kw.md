# Keywords Index: jq.h

**Source:** `third_party/zsv/include/zsv/utils/jq.h`
**Total Keywords:** 69

---


## B

### `buff`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)


## C

### `char`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)

### `char_result`

```

void jv_to_bool(jv value, void *char_result);

```

[↑ Back to docs](jq_h_docs.md)

### `const`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `csv`

```

void jv_to_csv(jv value, void *file);

```

[↑ Back to docs](jq_h_docs.md)

### `ctx`

```

struct jv_to_json_ctx {
  size_t (*write1)(void *restrict ctx, const void *restrict buff, size_t len); // e.g. zsv_jq_fwrite1
```

[↑ Back to docs](jq_h_docs.md)

### `ctype`

```

#include <ctype.h>
#include <jq.h>
```

[↑ Back to docs](jq_h_docs.md)


## D

### `define`

```
#ifndef LQJQ_INTERNAL_H
#define LQJQ_INTERNAL_H

```

[↑ Back to docs](jq_h_docs.md)

### `different`

```

// jv_to_csv_multi: write csv rows to different files
void jv_to_csv_multi(jv value, void *jv_to_csv_multi_ctx);
```

[↑ Back to docs](jq_h_docs.md)


## E

### `endif`

```

#endif

```

[↑ Back to docs](jq_h_docs.md)

### `enum`

```

enum zsv_jq_status {
  zsv_jq_status_ok = 0,
```

[↑ Back to docs](jq_h_docs.md)


## F

### `FILE`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `FILE_ptr`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `file`

```

enum zsv_jq_status zsv_jq_parse_file(zsv_jq_handle h, FILE *f);

```

[↑ Back to docs](jq_h_docs.md)

### `files`

```

// jv_to_csv_multi: write csv rows to different files
void jv_to_csv_multi(jv value, void *jv_to_csv_multi_ctx);
```

[↑ Back to docs](jq_h_docs.md)

### `filter`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)

### `flags`

```
  void *ctx;                                                                   // e.g. FILE *
  int flags;                                            ...
```

[↑ Back to docs](jq_h_docs.md)

### `for`

```

// for streaming parsing
zsv_jq_handle zsv_jq_new_stream(const unsigned char *filter, void (*func)(jv, void *), void *ctx,
```

[↑ Back to docs](jq_h_docs.md)

### `func`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)

### `functions`

```

// helper functions
void jv_to_lqjq(jv value, void *zsv_jq_handle);
```

[↑ Back to docs](jq_h_docs.md)


## G

### `get_file`

```
struct jv_to_csv_multi_ctx {
  FILE *(*get_file)(void *ctx);
  void *ctx;
```

[↑ Back to docs](jq_h_docs.md)


## H

### `helper`

```

// helper functions
void jv_to_lqjq(jv value, void *zsv_jq_handle);
```

[↑ Back to docs](jq_h_docs.md)


## I

### `ifndef`

```
#ifndef LQJQ_INTERNAL_H
#define LQJQ_INTERNAL_H
```

[↑ Back to docs](jq_h_docs.md)

### `include`

```

#include <ctype.h>
#include <jq.h>
```

[↑ Back to docs](jq_h_docs.md)

### `int`

```
  void *ctx;                                                                   // e.g. FILE *
  int flags;                                            ...
```

[↑ Back to docs](jq_h_docs.md)


## J

### `jv_dump_string`

```
  void *ctx;                                                                   // e.g. FILE *
  int flags;                                            ...
```

[↑ Back to docs](jq_h_docs.md)

### `jv_dumpf`

```
  void *ctx;                                                                   // e.g. FILE *
  int flags;                                            ...
```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_bool`

```

void jv_to_bool(jv value, void *char_result);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_csv`

```

void jv_to_csv(jv value, void *file);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_csv_multi`

```

struct jv_to_csv_multi_ctx {
  FILE *(*get_file)(void *ctx);
```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_csv_multi_ctx`

```

struct jv_to_csv_multi_ctx {
  FILE *(*get_file)(void *ctx);
```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_json_ctx`

```

struct jv_to_json_ctx {
  size_t (*write1)(void *restrict ctx, const void *restrict buff, size_t len); // e.g. zsv_jq_fwrite1
```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_json_func`

```

void jv_to_json_func(jv value, void *jv_to_json_func_dat);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_json_func_dat`

```

void jv_to_json_func(jv value, void *jv_to_json_func_dat);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_json_w_ctx`

```

void jv_to_json_w_ctx(jv value, void *jv_to_json_ctx);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_lqjq`

```
// helper functions
void jv_to_lqjq(jv value, void *zsv_jq_handle);

```

[↑ Back to docs](jq_h_docs.md)

### `jv_to_txt`

```

void jv_to_txt(jv value, void *file);

```

[↑ Back to docs](jq_h_docs.md)


## L

### `LQJQ_INTERNAL_H`

```
#ifndef LQJQ_INTERNAL_H
#define LQJQ_INTERNAL_H
```

[↑ Back to docs](jq_h_docs.md)

### `len`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)


## P

### `parsing`

```

// for streaming parsing
zsv_jq_handle zsv_jq_new_stream(const unsigned char *filter, void (*func)(jv, void *), void *ctx,
```

[↑ Back to docs](jq_h_docs.md)

### `passed`

```
  void *ctx;                                                                   // e.g. FILE *
  int flags;                                            ...
```

[↑ Back to docs](jq_h_docs.md)


## R

### `restrict`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `rows`

```

// jv_to_csv_multi: write csv rows to different files
void jv_to_csv_multi(jv value, void *jv_to_csv_multi_ctx);
```

[↑ Back to docs](jq_h_docs.md)


## S

### `size_t`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `statusp`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)

### `streaming`

```

// for streaming parsing
zsv_jq_handle zsv_jq_new_stream(const unsigned char *filter, void (*func)(jv, void *), void *ctx,
```

[↑ Back to docs](jq_h_docs.md)

### `struct`

```

struct jv_to_json_ctx {
  size_t (*write1)(void *restrict ctx, const void *restrict buff, size_t len); // e.g. zsv_jq_fwrite1
```

[↑ Back to docs](jq_h_docs.md)


## T

### `typedef`

```

typedef struct zsv_jq_data *zsv_jq_handle;

```

[↑ Back to docs](jq_h_docs.md)


## U

### `unsigned`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)


## V

### `value`

```

void jv_to_json_w_ctx(jv value, void *jv_to_json_ctx);

```

[↑ Back to docs](jq_h_docs.md)

### `void`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)


## W

### `write`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `write1`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)


## Z

### `zsv_jq_data`

```

typedef struct zsv_jq_data *zsv_jq_handle;

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_delete`

```

void zsv_jq_delete(zsv_jq_handle h);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_finish`

```

enum zsv_jq_status zsv_jq_finish(zsv_jq_handle h);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_fwrite1`

```

size_t zsv_jq_fwrite1(void *restrict FILE_ptr, const void *restrict buff, size_t len);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_handle`

```

typedef struct zsv_jq_data *zsv_jq_handle;

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_new`

```

zsv_jq_handle zsv_jq_new(const unsigned char *filter, void (*func)(jv, void *), void *ctx, enum zsv_jq_status *statusp);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_new_stream`

```
// for streaming parsing
zsv_jq_handle zsv_jq_new_stream(const unsigned char *filter, void (*func)(jv, void *), void *ctx,
                           ...
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_parse`

```

enum zsv_jq_status zsv_jq_parse_file(zsv_jq_handle h, FILE *f);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_parse_file`

```

enum zsv_jq_status zsv_jq_parse_file(zsv_jq_handle h, FILE *f);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_status`

```

enum zsv_jq_status {
  zsv_jq_status_ok = 0,
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_status_compile`

```
  zsv_jq_status_ok = 0,
  zsv_jq_status_compile,
  zsv_jq_status_memory,
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_status_error`

```
  zsv_jq_status_memory,
  zsv_jq_status_error
};
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_status_memory`

```
  zsv_jq_status_compile,
  zsv_jq_status_memory,
  zsv_jq_status_error
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_status_ok`

```
enum zsv_jq_status {
  zsv_jq_status_ok = 0,
  zsv_jq_status_compile,
```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_trace`

```

void zsv_jq_trace(zsv_jq_handle h, FILE *);

```

[↑ Back to docs](jq_h_docs.md)

### `zsv_jq_write`

```

size_t zsv_jq_write(const char *s, size_t n, size_t m, zsv_jq_handle h);

```

[↑ Back to docs](jq_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
