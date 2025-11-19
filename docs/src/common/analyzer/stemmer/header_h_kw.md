# Keywords Index: header.h

**Source:** `src/common/analyzer/stemmer/header.h`
**Total Keywords:** 69

---


## A

### `adjustment`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)

### `among`

```

struct among {
    int s_size;      /* number of chars in string */
```

[↑ Back to docs](header_h_docs.md)

### `api`

```

#include "api.h"

```

[↑ Back to docs](header_h_docs.md)

### `assign_to`

```
extern symbol *slice_to(struct SN_env *z, symbol *p);
extern symbol *assign_to(struct SN_env *z, symbol *p);

```

[↑ Back to docs](header_h_docs.md)


## B

### `bra`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)


## C

### `CAPACITY`

```
#define SET_SIZE(p, n) ((int *)(p))[-1] = n
#define CAPACITY(p) ((int *)(p))[-2]

```

[↑ Back to docs](header_h_docs.md)

### `c_bra`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)

### `c_ket`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)

### `char`

```
struct among {
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
```

[↑ Back to docs](header_h_docs.md)

### `chars`

```
struct among {
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
```

[↑ Back to docs](header_h_docs.md)

### `const`

```
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substr...
```

[↑ Back to docs](header_h_docs.md)

### `create_s`

```

extern symbol *create_s(void);
extern void lose_s(symbol *p);
```

[↑ Back to docs](header_h_docs.md)


## D

### `debug`

```

extern void debug(struct SN_env *z, int number, int line_count);

```

[↑ Back to docs](header_h_docs.md)

### `define`

```

#define MAXINT INT_MAX
#define MININT INT_MIN
```

[↑ Back to docs](header_h_docs.md)


## E

### `eq_s`

```

extern int eq_s(struct SN_env *z, int s_size, const symbol *s);
extern int eq_s_b(struct SN_env *z, int s_size, const symbol *s);
```

[↑ Back to docs](header_h_docs.md)

### `eq_s_b`

```
extern int eq_s(struct SN_env *z, int s_size, const symbol *s);
extern int eq_s_b(struct SN_env *z, int s_size, const symbol *s);
extern int eq_v(stru...
```

[↑ Back to docs](header_h_docs.md)

### `eq_v`

```
extern int eq_s_b(struct SN_env *z, int s_size, const symbol *s);
extern int eq_v(struct SN_env *z, const symbol *p);
extern int eq_v_b(struct SN_env ...
```

[↑ Back to docs](header_h_docs.md)

### `eq_v_b`

```
extern int eq_v(struct SN_env *z, const symbol *p);
extern int eq_v_b(struct SN_env *z, const symbol *p);

```

[↑ Back to docs](header_h_docs.md)

### `extern`

```

extern symbol *create_s(void);
extern void lose_s(symbol *p);
```

[↑ Back to docs](header_h_docs.md)


## F

### `find_among`

```

extern int find_among(struct SN_env *z, const struct among *v, int v_size);
extern int find_among_b(struct SN_env *z, const struct among *v, int v_si...
```

[↑ Back to docs](header_h_docs.md)

### `find_among_b`

```
extern int find_among(struct SN_env *z, const struct among *v, int v_size);
extern int find_among_b(struct SN_env *z, const struct among *v, int v_siz...
```

[↑ Back to docs](header_h_docs.md)

### `function`

```
    int result;      /* result of the lookup */
    int (*function)(struct SN_env *);
};
```

[↑ Back to docs](header_h_docs.md)


## H

### `HEAD`

```

#define HEAD 2 * sizeof(int)

```

[↑ Back to docs](header_h_docs.md)


## I

### `INT_MAX`

```

#define MAXINT INT_MAX
#define MININT INT_MIN
```

[↑ Back to docs](header_h_docs.md)

### `INT_MIN`

```
#define MAXINT INT_MAX
#define MININT INT_MIN

```

[↑ Back to docs](header_h_docs.md)

### `in_grouping`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)

### `in_grouping_b`

```
extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const u...
```

[↑ Back to docs](header_h_docs.md)

### `include`

```

#include <limits.h>

```

[↑ Back to docs](header_h_docs.md)

### `index`

```
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup *...
```

[↑ Back to docs](header_h_docs.md)

### `insert_s`

```

extern int insert_s(struct SN_env *z, int bra, int ket, int s_size, const symbol *s);
extern int insert_v(struct SN_env *z, int bra, int ket, const s...
```

[↑ Back to docs](header_h_docs.md)

### `insert_v`

```
extern int insert_s(struct SN_env *z, int bra, int ket, int s_size, const symbol *s);
extern int insert_v(struct SN_env *z, int bra, int ket, const sy...
```

[↑ Back to docs](header_h_docs.md)

### `int`

```

#define HEAD 2 * sizeof(int)

```

[↑ Back to docs](header_h_docs.md)


## K

### `ket`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)


## L

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](header_h_docs.md)

### `line_count`

```

extern void debug(struct SN_env *z, int number, int line_count);

```

[↑ Back to docs](header_h_docs.md)

### `longest`

```
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup *...
```

[↑ Back to docs](header_h_docs.md)

### `lookup`

```
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup */
    int (*function)(struct SN_env *);
```

[↑ Back to docs](header_h_docs.md)

### `lose_s`

```
extern symbol *create_s(void);
extern void lose_s(symbol *p);

```

[↑ Back to docs](header_h_docs.md)


## M

### `MAXINT`

```

#define MAXINT INT_MAX
#define MININT INT_MIN
```

[↑ Back to docs](header_h_docs.md)

### `MININT`

```
#define MAXINT INT_MAX
#define MININT INT_MIN

```

[↑ Back to docs](header_h_docs.md)

### `matching`

```
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup *...
```

[↑ Back to docs](header_h_docs.md)

### `max`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)

### `min`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)


## N

### `number`

```
struct among {
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
```

[↑ Back to docs](header_h_docs.md)


## O

### `out_grouping`

```
extern int in_grouping_b_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int out_grouping_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)

### `out_grouping_b`

```
extern int out_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int out_grouping_b_U(struct SN_env *z, const...
```

[↑ Back to docs](header_h_docs.md)


## R

### `repeat`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)

### `replace_s`

```

extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z,...
```

[↑ Back to docs](header_h_docs.md)

### `result`

```
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup */
    int (*function)(struct SN_env *);
```

[↑ Back to docs](header_h_docs.md)


## S

### `SET_SIZE`

```
#define SIZE(p) ((int *)(p))[-1]
#define SET_SIZE(p, n) ((int *)(p))[-1] = n
#define CAPACITY(p) ((int *)(p))[-2]
```

[↑ Back to docs](header_h_docs.md)

### `SIZE`

```

#define SIZE(p) ((int *)(p))[-1]
#define SET_SIZE(p, n) ((int *)(p))[-1] = n
```

[↑ Back to docs](header_h_docs.md)

### `SN_env`

```
    int result;      /* result of the lookup */
    int (*function)(struct SN_env *);
};
```

[↑ Back to docs](header_h_docs.md)

### `s_size`

```
struct among {
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
```

[↑ Back to docs](header_h_docs.md)

### `search`

```
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substr...
```

[↑ Back to docs](header_h_docs.md)

### `sizeof`

```

#define HEAD 2 * sizeof(int)

```

[↑ Back to docs](header_h_docs.md)

### `skip_utf8`

```

extern int skip_utf8(const symbol *p, int c, int lb, int l, int n);

```

[↑ Back to docs](header_h_docs.md)

### `slice_del`

```
extern int slice_from_v(struct SN_env *z, const symbol *p);
extern int slice_del(struct SN_env *z);

```

[↑ Back to docs](header_h_docs.md)

### `slice_from_s`

```
extern int replace_s(struct SN_env *z, int c_bra, int c_ket, int s_size, const symbol *s, int *adjustment);
extern int slice_from_s(struct SN_env *z, ...
```

[↑ Back to docs](header_h_docs.md)

### `slice_from_v`

```
extern int slice_from_s(struct SN_env *z, int s_size, const symbol *s);
extern int slice_from_v(struct SN_env *z, const symbol *p);
extern int slice_d...
```

[↑ Back to docs](header_h_docs.md)

### `slice_to`

```

extern symbol *slice_to(struct SN_env *z, symbol *p);
extern symbol *assign_to(struct SN_env *z, symbol *p);
```

[↑ Back to docs](header_h_docs.md)

### `string`

```
struct among {
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
```

[↑ Back to docs](header_h_docs.md)

### `struct`

```

struct among {
    int s_size;      /* number of chars in string */
```

[↑ Back to docs](header_h_docs.md)

### `substring`

```
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup *...
```

[↑ Back to docs](header_h_docs.md)

### `substring_i`

```
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup *...
```

[↑ Back to docs](header_h_docs.md)

### `symbol`

```
    int s_size;      /* number of chars in string */
    const symbol *s; /* search string */
    int substring_i; /* index to longest matching substr...
```

[↑ Back to docs](header_h_docs.md)


## T

### `the`

```
    int substring_i; /* index to longest matching substring */
    int result;      /* result of the lookup */
    int (*function)(struct SN_env *);
```

[↑ Back to docs](header_h_docs.md)


## U

### `unsigned`

```

extern int in_grouping_U(struct SN_env *z, const unsigned char *s, int min, int max, int repeat);
extern int in_grouping_b_U(struct SN_env *z, const ...
```

[↑ Back to docs](header_h_docs.md)


## V

### `v_size`

```

extern int find_among(struct SN_env *z, const struct among *v, int v_size);
extern int find_among_b(struct SN_env *z, const struct among *v, int v_si...
```

[↑ Back to docs](header_h_docs.md)

### `void`

```

extern symbol *create_s(void);
extern void lose_s(symbol *p);
```

[↑ Back to docs](header_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
