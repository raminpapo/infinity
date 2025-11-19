# Keywords Index: mprintf.c

**Source:** `third_party/curl/lib/mprintf.c`
**Total Keywords:** 500

---


## A

### `ANSI`

```
        case 'I':
          /* Non-ANSI integer extensions I32 I64 */
          if((fmt[0] == '3') && (fmt[1] == '2')) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mprintf_c_docs.md)

### `All`

```
 *
 * All output is sent to the 'stream()' callback, one byte at a time.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `Answer`

```
    case FORMAT_INTPTR:
      /* Answer the count of characters written.  */
#ifdef HAVE_LONG_LONG_TYPE
```

[↑ Back to docs](mprintf_c_docs.md)

### `absolute`

```
        if(is_neg) {
          /* signed_num might fail to hold absolute negative minimum by 1 */
          signed_num = iptr->val.nums + (mp_intmax_t...
```

[↑ Back to docs](mprintf_c_docs.md)

### `addbyter`

```
/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `alike`

```

/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
```

[↑ Back to docs](mprintf_c_docs.md)

### `all`

```
 *
 * It calls parsefmt() to parse the format string. It populates two arrays;
 * one that describes the input arguments and one that describes a numb...
```

[↑ Back to docs](mprintf_c_docs.md)

### `alloc_addbyter`

```
/* fputc() look-alike */
static int alloc_addbyter(unsigned char outc, void *f)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `already`

```
        else {
          /* if this identifies a parameter already used, this
             is illegal */
```

[↑ Back to docs](mprintf_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `any`

```
#define PFMT_DOLLARPREC  3 /* bad dollar use for precision */
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `ap_save`

```
  const char *format,    /* %-formatted string */
  va_list ap_save) /* list of parameters */
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `appends`

```

/* appends the formatted string, returns MERR error code */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save)
```

[↑ Back to docs](mprintf_c_docs.md)

### `appropriate`

```
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `arg`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `arglist`

```

/* Data type to read from the arglist */
typedef enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `argument`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `arguments`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `around`

```
          len = sizeof(nilstr) - 1;
          /* Disable quotes around (nil) */
          flags &= ~(unsigned int)FLAGS_ALT;
```

[↑ Back to docs](mprintf_c_docs.md)

### `array`

```
  unsigned int flags;
  unsigned int input; /* input argument array index */
  char *start;      /* format string start to output */
```

[↑ Back to docs](mprintf_c_docs.md)

### `arrays`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `asprintf`

```

struct asprintf {
  struct dynbuf *b;
```

[↑ Back to docs](mprintf_c_docs.md)

### `attempted`

```
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same arg twice, for width */
#define PFMT_PRECARG    ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `avoid`

```
  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
     ot...
```

[↑ Back to docs](mprintf_c_docs.md)


## B

### `BUFFSIZE`

```

#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
```

[↑ Back to docs](mprintf_c_docs.md)

### `Base`

```
  static const char nilstr[] = "(nil)";
  const char *digits = lower_digits;   /* Base-36 digits for numbers.  */
  int done = 0;   /* number of chara...
```

[↑ Back to docs](mprintf_c_docs.md)

### `bad`

```
#define PFMT_OK          0
#define PFMT_DOLLAR      1 /* bad dollar for main param */
#define PFMT_DOLLARWIDTH 2 /* bad dollar use for width */
```

[↑ Back to docs](mprintf_c_docs.md)

### `base`

```

/* the provided input number is 1-based but this returns the number 0-based.

```

[↑ Back to docs](mprintf_c_docs.md)

### `based`

```

/* the provided input number is 1-based but this returns the number 0-based.

```

[↑ Back to docs](mprintf_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mprintf_c_docs.md)

### `been`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `below`

```
        case 'z':
          /* the code below generates a warning if -Wunreachable-code is
             used */
```

[↑ Back to docs](mprintf_c_docs.md)

### `bit`

```

  /* clear, set a bit for each used input */
  memset(usedinput, 0, sizeof(usedinput));
```

[↑ Back to docs](mprintf_c_docs.md)

### `bool`

```
      struct va_input *iptr;
      bool loopit = TRUE;
      fmt++;
```

[↑ Back to docs](mprintf_c_docs.md)

### `both`

```
             (FLAGS_PREC | FLAGS_PRECPARAM))
            /* it is not permitted to use both kinds of precision for the same
               argument */
```

[↑ Back to docs](mprintf_c_docs.md)

### `break`

```
          flags |= FLAGS_SPACE;
          break;
        case '+':
```

[↑ Back to docs](mprintf_c_docs.md)

### `buffer`

```

#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
```

[↑ Back to docs](mprintf_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `byte`

```
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes from the format string to output */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `bytes`

```
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes from the format string to output */
};
```

[↑ Back to docs](mprintf_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `CURLE_TOO_LARGE`

```
  if(result) {
    infop->merr = result == CURLE_TOO_LARGE ? MERR_TOO_LARGE : MERR_MEM;
    return 1 ; /* fail */
```

[↑ Back to docs](mprintf_c_docs.md)

### `CURLcode`

```
  struct asprintf *infop = f;
  CURLcode result = Curl_dyn_addn(infop->b, &outc, 1);
  if(result) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Character`

```
      if(flags & FLAGS_CHAR) {
        /* Character.  */
        if(!(flags & FLAGS_LEFT))
```

[↑ Back to docs](mprintf_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Coverity`

```
  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
     ot...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Create`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_addn`

```
  struct asprintf *infop = f;
  CURLcode result = Curl_dyn_addn(infop->b, &outc, 1);
  if(result) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_free`

```
  if(info.merr) {
    Curl_dyn_free(info.b);
    return info.merr;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_init`

```
  info.b = &dyn;
  Curl_dyn_init(info.b, DYN_APRINTF);
  info.merr = MERR_OK;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_len`

```
  }
  if(Curl_dyn_len(info.b))
    return Curl_dyn_ptr(info.b);
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_ptr`

```
  if(Curl_dyn_len(info.b))
    return Curl_dyn_ptr(info.b);
  return strdup("");
```

[↑ Back to docs](mprintf_c_docs.md)

### `Curl_dyn_vprintf`

```
/* appends the formatted string, returns MERR error code */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `calcs`

```

#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
```

[↑ Back to docs](mprintf_c_docs.md)

### `callback`

```
 *
 * All output is sent to the 'stream()' callback, one byte at a time.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `called`

```
                  the second argument */
  /* function pointer called for each output character */
  int (*stream)(unsigned char, void *),
```

[↑ Back to docs](mprintf_c_docs.md)

### `calls`

```
 *
 * It calls parsefmt() to parse the format string. It populates two arrays;
 * one that describes the input arguments and one that describes a numb...
```

[↑ Back to docs](mprintf_c_docs.md)

### `can`

```
      if(prec >= 0) {
        /* for each digit in the integer part, we can have one less
           precision */
```

[↑ Back to docs](mprintf_c_docs.md)

### `capable`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `case`

```

/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](mprintf_c_docs.md)

### `char`

```
/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";

```

[↑ Back to docs](mprintf_c_docs.md)

### `character`

```
                  the second argument */
  /* function pointer called for each output character */
  int (*stream)(unsigned char, void *),
```

[↑ Back to docs](mprintf_c_docs.md)

### `characters`

```
  const char *digits = lower_digits;   /* Base-36 digits for numbers.  */
  int done = 0;   /* number of characters written  */
  int i;
```

[↑ Back to docs](mprintf_c_docs.md)

### `clang`

```

#ifdef __clang__
#pragma clang diagnostic push
```

[↑ Back to docs](mprintf_c_docs.md)

### `clear`

```

  /* clear, set a bit for each used input */
  memset(usedinput, 0, sizeof(usedinput));
```

[↑ Back to docs](mprintf_c_docs.md)

### `code`

```
        case 'z':
          /* the code below generates a warning if -Wunreachable-code is
             used */
```

[↑ Back to docs](mprintf_c_docs.md)

### `combo`

```
          if(use_dollar == DOLLAR_USE)
            /* illegal combo */
            return PFMT_DOLLAR;
```

[↑ Back to docs](mprintf_c_docs.md)

### `const`

```
/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";

```

[↑ Back to docs](mprintf_c_docs.md)

### `continue`

```
        fmt++;
        continue; /* while */
      }
```

[↑ Back to docs](mprintf_c_docs.md)

### `conversion`

```

/* conversion and display flags */
enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `convert`

```
    mp_uintmax_t num;       /* Integral values to be written.  */
    mp_intmax_t signed_num; /* Used to convert negative in positive.  */
    char *w...
```

[↑ Back to docs](mprintf_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mprintf_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `correct`

```

    /* based on the type, read the correct argument */
    switch(iptr->type) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `count`

```
  int i;
  int ocount = 0;
  unsigned char usedinput[MAX_PARAMETERS/8];
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_maprintf`

```

char *curl_maprintf(const char *format, ...)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_memory`

```

#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mfprintf`

```

int curl_mfprintf(FILE *whereto, const char *format, ...)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mprintf`

```

int curl_mprintf(const char *format, ...)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_msnprintf`

```
        /* RECURSIVE USAGE */
        dlen = (size_t)curl_msnprintf(fptr, left, "%d", width);
        fptr += dlen;
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_msprintf`

```

int curl_msprintf(char *buffer, const char *format, ...)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mvaprintf`

```

char *curl_mvaprintf(const char *format, va_list ap_save)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mvfprintf`

```

int curl_mvfprintf(FILE *whereto, const char *format, va_list ap_save)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mvprintf`

```

int curl_mvprintf(const char *format, va_list ap_save)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mvsnprintf`

```

int curl_mvsnprintf(char *buffer, size_t maxlength, const char *format,
                    va_list ap_save)
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_mvsprintf`

```

int curl_mvsprintf(char *buffer, const char *format, va_list ap_save)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_printf`

```
#include "dynbuf.h"
#include "curl_printf.h"
#include <curl/mprintf.h>
```

[↑ Back to docs](mprintf_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](mprintf_c_docs.md)


## D

### `DBL_MAX`

```
#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
#define MA...
```

[↑ Back to docs](mprintf_c_docs.md)

### `DEBUGASSERT`

```
    default:
      DEBUGASSERT(NULL); /* unexpected */
      break;
```

[↑ Back to docs](mprintf_c_docs.md)

### `DOLLAR_NOPE`

```
  DOLLAR_UNKNOWN,
  DOLLAR_NOPE,
  DOLLAR_USE
```

[↑ Back to docs](mprintf_c_docs.md)

### `DOLLAR_UNKNOWN`

```
enum {
  DOLLAR_UNKNOWN,
  DOLLAR_NOPE,
```

[↑ Back to docs](mprintf_c_docs.md)

### `DOLLAR_USE`

```
  DOLLAR_NOPE,
  DOLLAR_USE
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `DYN_APRINTF`

```
  info.b = &dyn;
  Curl_dyn_init(info.b, DYN_APRINTF);
  info.merr = MERR_OK;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Data`

```

/* Data type to read from the arglist */
typedef enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Decimal`

```
    int prec;               /* Precision of a field.  */
    bool is_neg;            /* Decimal integer is negative.  */
    unsigned long base;     /...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Describes`

```
/*
 * Describes an input va_arg type and hold its value.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `Disable`

```
          len = sizeof(nilstr) - 1;
          /* Disable quotes around (nil) */
          flags &= ~(unsigned int)FLAGS_ALT;
```

[↑ Back to docs](mprintf_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `data`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `default`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `define`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `defined`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `describes`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `diagnostic`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](mprintf_c_docs.md)

### `digit`

```

/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](mprintf_c_docs.md)

### `digits`

```

/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](mprintf_c_docs.md)

### `display`

```

/* conversion and display flags */
enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `disregard`

```
      default:
        /* invalid instruction, disregard and continue */
        continue;
```

[↑ Back to docs](mprintf_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mprintf_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `dlen`

```
      if(width >= 0) {
        size_t dlen;
        if(width >= (int)sizeof(work))
```

[↑ Back to docs](mprintf_c_docs.md)

### `dnum`

```
    mp_uintmax_t numu; /* unsigned */
    double dnum;
  } val;
```

[↑ Back to docs](mprintf_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `dollar`

```
*/
static int dollarstring(char *input, char **end)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `dollarstring`

```
*/
static int dollarstring(char *input, char **end)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `done`

```
    if(!stream((unsigned char)x, userp))                \
      done++;                                           \
    else                          ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `double`

```
    mp_uintmax_t numu; /* unsigned */
    double dnum;
  } val;
```

[↑ Back to docs](mprintf_c_docs.md)

### `dyn`

```
#include "curl_setup.h"
#include "dynbuf.h"
#include "curl_printf.h"
```

[↑ Back to docs](mprintf_c_docs.md)

### `dynbuf`

```
#include "curl_setup.h"
#include "dynbuf.h"
#include "curl_printf.h"
```

[↑ Back to docs](mprintf_c_docs.md)


## E

### `EOF`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `each`

```

  /* clear, set a bit for each used input */
  memset(usedinput, 0, sizeof(usedinput));
```

[↑ Back to docs](mprintf_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `else`

```
#  define HAVE_LONG_LONG_TYPE
#else
#  if defined(_MSC_VER) && (_MSC_VER >= 900) && (_INTEGRAL_MAX_BITS >= 64)
```

[↑ Back to docs](mprintf_c_docs.md)

### `end`

```
#    undef HAVE_LONG_LONG_TYPE
#  endif
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `endif`

```
#    undef HAVE_LONG_LONG_TYPE
#  endif
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `enum`

```
/* Data type to read from the arglist */
typedef enum {
  FORMAT_STRING,
```

[↑ Back to docs](mprintf_c_docs.md)

### `error`

```

/* appends the formatted string, returns MERR error code */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save)
```

[↑ Back to docs](mprintf_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `extensions`

```
        case 'I':
          /* Non-ANSI integer extensions I32 I64 */
          if((fmt[0] == '3') && (fmt[1] == '2')) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `extra`

```

  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
```

[↑ Back to docs](mprintf_c_docs.md)


## F

### `FALLTHROUGH`

```
            flags |= FLAGS_PAD_NIL;
          FALLTHROUGH();
        case '1': case '2': case '3': case '4':
```

[↑ Back to docs](mprintf_c_docs.md)

### `FALSE`

```
          else {
            bool is_neg = FALSE;
            flags |= FLAGS_PREC;
```

[↑ Back to docs](mprintf_c_docs.md)

### `FILE`

```
  int out = outc;
  FILE *s = f;
  int rc = fputc(out, s);
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_ALT`

```
  FLAGS_LEFT       = 1<<2,
  FLAGS_ALT        = 1<<3,
  FLAGS_SHORT      = 1<<4,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_CHAR`

```
  FLAGS_PRECPARAM  = 1<<16, /* precision PARAMETER was specified */
  FLAGS_CHAR       = 1<<17, /* %c story */
  FLAGS_FLOATE     = 1<<18, /* %e or %E...
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_FLOATE`

```
  FLAGS_CHAR       = 1<<17, /* %c story */
  FLAGS_FLOATE     = 1<<18, /* %e or %E */
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_FLOATG`

```
  FLAGS_FLOATE     = 1<<18, /* %e or %E */
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
  FLAGS_SUBSTR     = 1<<20  /* no input, only substring */
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_HEX`

```
  FLAGS_OCTAL      = 1<<10,
  FLAGS_HEX        = 1<<11,
  FLAGS_UPPER      = 1<<12,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_LEFT`

```
  FLAGS_SHOWSIGN   = 1<<1,
  FLAGS_LEFT       = 1<<2,
  FLAGS_ALT        = 1<<3,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_LONG`

```
  FLAGS_SHORT      = 1<<4,
  FLAGS_LONG       = 1<<5,
  FLAGS_LONGLONG   = 1<<6,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_LONGDOUBLE`

```
  FLAGS_LONGLONG   = 1<<6,
  FLAGS_LONGDOUBLE = 1<<7,
  FLAGS_PAD_NIL    = 1<<8,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_LONGLONG`

```
  FLAGS_LONG       = 1<<5,
  FLAGS_LONGLONG   = 1<<6,
  FLAGS_LONGDOUBLE = 1<<7,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_OCTAL`

```
  FLAGS_UNSIGNED   = 1<<9,
  FLAGS_OCTAL      = 1<<10,
  FLAGS_HEX        = 1<<11,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_PAD_NIL`

```
  FLAGS_LONGDOUBLE = 1<<7,
  FLAGS_PAD_NIL    = 1<<8,
  FLAGS_UNSIGNED   = 1<<9,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_PREC`

```
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /* precision was specified */
  FLAGS_PRECPARAM  = 1<<16, ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_PRECPARAM`

```
  FLAGS_PREC       = 1<<15, /* precision was specified */
  FLAGS_PRECPARAM  = 1<<16, /* precision PARAMETER was specified */
  FLAGS_CHAR       = 1<<...
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_SHORT`

```
  FLAGS_ALT        = 1<<3,
  FLAGS_SHORT      = 1<<4,
  FLAGS_LONG       = 1<<5,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_SHOWSIGN`

```
  FLAGS_SPACE      = 1<<0,
  FLAGS_SHOWSIGN   = 1<<1,
  FLAGS_LEFT       = 1<<2,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_SPACE`

```
enum {
  FLAGS_SPACE      = 1<<0,
  FLAGS_SHOWSIGN   = 1<<1,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_SUBSTR`

```
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
  FLAGS_SUBSTR     = 1<<20  /* no input, only substring */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_UNSIGNED`

```
  FLAGS_PAD_NIL    = 1<<8,
  FLAGS_UNSIGNED   = 1<<9,
  FLAGS_OCTAL      = 1<<10,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_UPPER`

```
  FLAGS_HEX        = 1<<11,
  FLAGS_UPPER      = 1<<12,
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_WIDTH`

```
  FLAGS_UPPER      = 1<<12,
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
```

[↑ Back to docs](mprintf_c_docs.md)

### `FLAGS_WIDTHPARAM`

```
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_DOUBLE`

```
  FORMAT_LONGLONGU,
  FORMAT_DOUBLE,
  FORMAT_LONGDOUBLE,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_INT`

```
#ifdef __AMIGA__
# undef FORMAT_INT
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_INTPTR`

```
  FORMAT_PTR,
  FORMAT_INTPTR,
  FORMAT_INT,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_INTU`

```
  FORMAT_LONGLONG,
  FORMAT_INTU,
  FORMAT_LONGU,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_LONG`

```
  FORMAT_INT,
  FORMAT_LONG,
  FORMAT_LONGLONG,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_LONGDOUBLE`

```
  FORMAT_DOUBLE,
  FORMAT_LONGDOUBLE,
  FORMAT_WIDTH,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_LONGLONG`

```
  FORMAT_LONG,
  FORMAT_LONGLONG,
  FORMAT_INTU,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_LONGLONGU`

```
  FORMAT_LONGU,
  FORMAT_LONGLONGU,
  FORMAT_DOUBLE,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_LONGU`

```
  FORMAT_INTU,
  FORMAT_LONGU,
  FORMAT_LONGLONGU,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_PRECISION`

```
  FORMAT_WIDTH,
  FORMAT_PRECISION
} FormatType;
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_PTR`

```
  FORMAT_STRING,
  FORMAT_PTR,
  FORMAT_INTPTR,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_STRING`

```
typedef enum {
  FORMAT_STRING,
  FORMAT_PTR,
```

[↑ Back to docs](mprintf_c_docs.md)

### `FORMAT_WIDTH`

```
  FORMAT_LONGDOUBLE,
  FORMAT_WIDTH,
  FORMAT_PRECISION
```

[↑ Back to docs](mprintf_c_docs.md)

### `Format`

```
  FORMAT_PRECISION
} FormatType;

```

[↑ Back to docs](mprintf_c_docs.md)

### `FormatType`

```
  FORMAT_PRECISION
} FormatType;

```

[↑ Back to docs](mprintf_c_docs.md)

### `fail`

```
    else                                                \
      return done; /* return on failure */              \
  } while(0)
```

[↑ Back to docs](mprintf_c_docs.md)

### `failure`

```
    else                                                \
      return done; /* return on failure */              \
  } while(0)
```

[↑ Back to docs](mprintf_c_docs.md)

### `false`

```
  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
     ot...
```

[↑ Back to docs](mprintf_c_docs.md)

### `field`

```
    bool is_alt;            /* Format spec modifiers.  */
    int width;              /* Width of a field.  */
    int prec;               /* Precisio...
```

[↑ Back to docs](mprintf_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `final`

```

  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
```

[↑ Back to docs](mprintf_c_docs.md)

### `fit`

```
#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
#define MA...
```

[↑ Back to docs](mprintf_c_docs.md)

### `flag`

```

/* conversion and display flags */
enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `flags`

```

/* conversion and display flags */
enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `float`

```

#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
```

[↑ Back to docs](mprintf_c_docs.md)

### `fmt`

```

static int parsefmt(const char *format,
                    struct outsegment *out,
```

[↑ Back to docs](mprintf_c_docs.md)

### `followed`

```
      if(width < 0) {
        /* "A negative field width is taken as a '-' flag followed by a
           positive field width." */
```

[↑ Back to docs](mprintf_c_docs.md)

### `for`

```

#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
```

[↑ Back to docs](mprintf_c_docs.md)

### `format`

```
  unsigned int input; /* input argument array index */
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes...
```

[↑ Back to docs](mprintf_c_docs.md)

### `formatbuf`

```
    case FORMAT_DOUBLE: {
      char formatbuf[32]="%";
      char *fptr = &formatbuf[1];
```

[↑ Back to docs](mprintf_c_docs.md)

### `formatf`

```
/*
 * formatf() - the general printf function.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `formatted`

```
  int (*stream)(unsigned char, void *),
  const char *format,    /* %-formatted string */
  va_list ap_save) /* list of parameters */
```

[↑ Back to docs](mprintf_c_docs.md)

### `fptr`

```
      char formatbuf[32]="%";
      char *fptr = &formatbuf[1];
      size_t left = sizeof(formatbuf)-strlen(formatbuf);
```

[↑ Back to docs](mprintf_c_docs.md)

### `fputc`

```

/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
```

[↑ Back to docs](mprintf_c_docs.md)

### `fputc_wrapper`

```

static int fputc_wrapper(unsigned char outc, void *f)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `from`

```

/* Data type to read from the arglist */
typedef enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `function`

```
/*
 * formatf() - the general printf function.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mprintf_c_docs.md)


## G

### `Generic`

```
    case FORMAT_PTR:
      /* Generic pointer.  */
      if(iptr->val.ptr) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `gap`

```
#define PFMT_WIDTH       7 /* width overflow */
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `general`

```
/*
 * formatf() - the general printf function.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `generates`

```
        case 'z':
          /* the code below generates a warning if -Wunreachable-code is
             used */
```

[↑ Back to docs](mprintf_c_docs.md)

### `get`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `given`

```
number:
      /* Supply a default precision if none was given.  */
      if(prec == -1)
```

[↑ Back to docs](mprintf_c_docs.md)

### `gives`

```
  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
     ot...
```

[↑ Back to docs](mprintf_c_docs.md)

### `got`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `goto`

```
        is_neg = FALSE;
        goto number;
      }
```

[↑ Back to docs](mprintf_c_docs.md)


## H

### `HAVE_LONGLONG`

```

#ifdef HAVE_LONGLONG
#  define LONG_LONG_TYPE long long
```

[↑ Back to docs](mprintf_c_docs.md)

### `HAVE_LONG_LONG_TYPE`

```
#  define LONG_LONG_TYPE long long
#  define HAVE_LONG_LONG_TYPE
#else
```

[↑ Back to docs](mprintf_c_docs.md)

### `HAVE_SNPRINTF`

```
         output characters */
#ifdef HAVE_SNPRINTF
      (snprintf)(work, sizeof(work), formatbuf, iptr->val.dnum);
```

[↑ Back to docs](mprintf_c_docs.md)

### `Handle`

```

      /* Handle the flags */
      while(loopit) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Hexadecimal`

```
      else if(flags & FLAGS_HEX) {
        /* Hexadecimal unsigned integer */
        digits = (flags & FLAGS_UPPER)? upper_digits : lower_digits;
```

[↑ Back to docs](mprintf_c_docs.md)

### `has`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `hold`

```
/*
 * Describes an input va_arg type and hold its value.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mprintf_c_docs.md)


## I

### `I32`

```
        case 'I':
          /* Non-ANSI integer extensions I32 I64 */
          if((fmt[0] == '3') && (fmt[1] == '2')) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `I64`

```
        case 'I':
          /* Non-ANSI integer extensions I32 I64 */
          if((fmt[0] == '3') && (fmt[1] == '2')) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `INT_MAX`

```
            while(ISDIGIT(*fmt)) {
              if(precision > INT_MAX/10)
                return PFMT_PREC;
```

[↑ Back to docs](mprintf_c_docs.md)

### `INT_MIN`

```
           positive field width." */
        if(width == INT_MIN)
          width = INT_MAX;
```

[↑ Back to docs](mprintf_c_docs.md)

### `ISDIGIT`

```
{
  if(ISDIGIT(*input)) {
    int number = 0;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Integral`

```
    unsigned long base;     /* Base of a number to be written.  */
    mp_uintmax_t num;       /* Integral values to be written.  */
    mp_intmax_t s...
```

[↑ Back to docs](mprintf_c_docs.md)

### `icount`

```
  int ocount = 0; /* number of output segments */
  int icount = 0; /* number of input arguments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `identifies`

```
        else {
          /* if this identifies a parameter already used, this
             is illegal */
```

[↑ Back to docs](mprintf_c_docs.md)

### `ifdef`

```

#ifdef HAVE_LONGLONG
#  define LONG_LONG_TYPE long long
```

[↑ Back to docs](mprintf_c_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `illegal`

```
          if(use_dollar == DOLLAR_USE)
            /* illegal combo */
            return PFMT_DOLLAR;
```

[↑ Back to docs](mprintf_c_docs.md)

### `implementations`

```
#endif
      /* NOTE NOTE NOTE!! Not all sprintf implementations return number of
         output characters */
```

[↑ Back to docs](mprintf_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](mprintf_c_docs.md)

### `index`

```
  unsigned int flags;
  unsigned int input; /* input argument array index */
  char *start;      /* format string start to output */
```

[↑ Back to docs](mprintf_c_docs.md)

### `info`

```
{
  struct nsprintf *infop = f;
  if(infop->length < infop->max) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `infop`

```
{
  struct nsprintf *infop = f;
  if(infop->length < infop->max) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `input`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `inputs`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `instruction`

```
      default:
        /* invalid instruction, disregard and continue */
        continue;
```

[↑ Back to docs](mprintf_c_docs.md)

### `int`

```
#include "dynbuf.h"
#include "curl_printf.h"
#include <curl/mprintf.h>
```

[↑ Back to docs](mprintf_c_docs.md)

### `integer`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `into`

```

  /* Read the arg list parameters into our data list */
  for(i = 0; i < max_param + 1; i++) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `invalid`

```
      default:
        /* invalid instruction, disregard and continue */
        continue;
```

[↑ Back to docs](mprintf_c_docs.md)

### `ipieces`

```
                    int *opieces,
                    int *ipieces, va_list arglist)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `iptr`

```
    if(*fmt == '%') {
      struct va_input *iptr;
      bool loopit = TRUE;
```

[↑ Back to docs](mprintf_c_docs.md)

### `is_alt`

```
    struct va_input *iptr;
    bool is_alt;            /* Format spec modifiers.  */
    int width;              /* Width of a field.  */
```

[↑ Back to docs](mprintf_c_docs.md)

### `is_neg`

```
          else {
            bool is_neg = FALSE;
            flags |= FLAGS_PREC;
```

[↑ Back to docs](mprintf_c_docs.md)

### `iterates`

```
 *
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
```

[↑ Back to docs](mprintf_c_docs.md)

### `its`

```

/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](mprintf_c_docs.md)


## J

### `just`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `kinds`

```
             (FLAGS_PREC | FLAGS_PRECPARAM))
            /* it is not permitted to use both kinds of precision for the same
               argument */
```

[↑ Back to docs](mprintf_c_docs.md)


## L

### `LONG_LONG_TYPE`

```
#ifdef HAVE_LONGLONG
#  define LONG_LONG_TYPE long long
#  define HAVE_LONG_LONG_TYPE
```

[↑ Back to docs](mprintf_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Lower`

```

/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](mprintf_c_docs.md)

### `larger`

```
    *infop->buffer++ = (char)outc; /* store */
    infop->length++; /* we are now one byte larger */
    return 0;     /* fputc() returns like this on...
```

[↑ Back to docs](mprintf_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](mprintf_c_docs.md)

### `left`

```
      char *fptr = &formatbuf[1];
      size_t left = sizeof(formatbuf)-strlen(formatbuf);
      int len;
```

[↑ Back to docs](mprintf_c_docs.md)

### `len`

```
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes from the format string to output */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `length`

```
  char *buffer;
  size_t length;
  size_t max;
```

[↑ Back to docs](mprintf_c_docs.md)

### `less`

```
      if(prec >= 0) {
        /* for each digit in the integer part, we can have one less
           precision */
```

[↑ Back to docs](mprintf_c_docs.md)

### `letter`

```
#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
#define MA...
```

[↑ Back to docs](mprintf_c_docs.md)

### `letters`

```
#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
#define MA...
```

[↑ Back to docs](mprintf_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `like`

```

/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
```

[↑ Back to docs](mprintf_c_docs.md)

### `list`

```

/* Data type to read from the arglist */
typedef enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `long`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `look`

```

/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
```

[↑ Back to docs](mprintf_c_docs.md)

### `loopit`

```
      struct va_input *iptr;
      bool loopit = TRUE;
      fmt++;
```

[↑ Back to docs](mprintf_c_docs.md)

### `lower_digits`

```
/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";

```

[↑ Back to docs](mprintf_c_docs.md)


## M

### `MAX_PARAMETERS`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `MAX_SEGMENTS`

```
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /* number of output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `MERR`

```
  if(result) {
    infop->merr = result == CURLE_TOO_LARGE ? MERR_TOO_LARGE : MERR_MEM;
    return 1 ; /* fail */
```

[↑ Back to docs](mprintf_c_docs.md)

### `MERR_MEM`

```
  if(result) {
    infop->merr = result == CURLE_TOO_LARGE ? MERR_TOO_LARGE : MERR_MEM;
    return 1 ; /* fail */
```

[↑ Back to docs](mprintf_c_docs.md)

### `MERR_OK`

```
  info.b = dyn;
  info.merr = MERR_OK;

```

[↑ Back to docs](mprintf_c_docs.md)

### `MERR_TOO_LARGE`

```
  if(result) {
    infop->merr = result == CURLE_TOO_LARGE ? MERR_TOO_LARGE : MERR_MEM;
    return 1 ; /* fail */
```

[↑ Back to docs](mprintf_c_docs.md)

### `Max`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `main`

```
#define PFMT_OK          0
#define PFMT_DOLLAR      1 /* bad dollar for main param */
#define PFMT_DOLLARWIDTH 2 /* bad dollar use for width */
```

[↑ Back to docs](mprintf_c_docs.md)

### `many`

```
#define PFMT_DOLLARPREC  3 /* bad dollar use for precision */
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `margin`

```
  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
     ot...
```

[↑ Back to docs](mprintf_c_docs.md)

### `mark`

```
        in[width].type = FORMAT_WIDTH;
        /* mark as used */
        usedinput[width/8] |= (unsigned char)(1 << (width&7));
```

[↑ Back to docs](mprintf_c_docs.md)

### `max`

```
#ifdef HAVE_LONG_LONG_TYPE
#  define mp_intmax_t LONG_LONG_TYPE
#  define mp_uintmax_t unsigned LONG_LONG_TYPE
```

[↑ Back to docs](mprintf_c_docs.md)

### `max_param`

```
  FormatType type;
  int max_param = -1;
  int i;
```

[↑ Back to docs](mprintf_c_docs.md)

### `maxed`

```
#define PFMT_PRECARG    10 /* attempted to use same arg twice, for prec */
#define PFMT_MANYSEGS   11 /* maxed out output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `maximum`

```
    if(info.max == info.length) {
      /* we are at maximum, scrap the last letter */
      info.buffer[-1] = 0;
```

[↑ Back to docs](mprintf_c_docs.md)

### `maxlength`

```

int curl_mvsnprintf(char *buffer, size_t maxlength, const char *format,
                    va_list ap_save)
```

[↑ Back to docs](mprintf_c_docs.md)

### `maxprec`

```
           precision */
        size_t maxprec = sizeof(work) - 2;
        double val = iptr->val.dnum;
```

[↑ Back to docs](mprintf_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `means`

```
      if(*fmt == '%') {
        /* this means a %% that should be output only as %. Create an output
           segment. */
```

[↑ Back to docs](mprintf_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](mprintf_c_docs.md)

### `memset`

```
  /* clear, set a bit for each used input */
  memset(usedinput, 0, sizeof(usedinput));

```

[↑ Back to docs](mprintf_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `merr`

```
  struct dynbuf *b;
  char merr;
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `might`

```
        if(is_neg) {
          /* signed_num might fail to hold absolute negative minimum by 1 */
          signed_num = iptr->val.nums + (mp_intmax_t...
```

[↑ Back to docs](mprintf_c_docs.md)

### `minimum`

```
        if(is_neg) {
          /* signed_num might fail to hold absolute negative minimum by 1 */
          signed_num = iptr->val.nums + (mp_intmax_t...
```

[↑ Back to docs](mprintf_c_docs.md)

### `mix`

```
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad mix of precision specifiers */
#define PFMT_WIDTH       7 /* wid...
```

[↑ Back to docs](mprintf_c_docs.md)

### `modifiers`

```
    struct va_input *iptr;
    bool is_alt;            /* Format spec modifiers.  */
    int width;              /* Width of a field.  */
```

[↑ Back to docs](mprintf_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `mp_intmax_t`

```
#ifdef HAVE_LONG_LONG_TYPE
#  define mp_intmax_t LONG_LONG_TYPE
#  define mp_uintmax_t unsigned LONG_LONG_TYPE
```

[↑ Back to docs](mprintf_c_docs.md)

### `mp_uintmax_t`

```
#  define mp_intmax_t LONG_LONG_TYPE
#  define mp_uintmax_t unsigned LONG_LONG_TYPE
#else
```

[↑ Back to docs](mprintf_c_docs.md)

### `mprintf`

```
#include "curl_printf.h"
#include <curl/mprintf.h>

```

[↑ Back to docs](mprintf_c_docs.md)


## N

### `NOTE`

```
#endif
      /* NOTE NOTE NOTE!! Not all sprintf implementations return number of
         output characters */
```

[↑ Back to docs](mprintf_c_docs.md)

### `NULL`

```
    default:
      DEBUGASSERT(NULL); /* unexpected */
      break;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Non`

```
        case 'I':
          /* Non-ANSI integer extensions I32 I64 */
          if((fmt[0] == '3') && (fmt[1] == '2')) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Not`

```
#endif
      /* NOTE NOTE NOTE!! Not all sprintf implementations return number of
         output characters */
```

[↑ Back to docs](mprintf_c_docs.md)

### `negative`

```
#define BUFFSIZE 326 /* buffer for long-to-str and float-to-str calcs, should
                        fit negative DBL_MAX (317 letters) */
#define MA...
```

[↑ Back to docs](mprintf_c_docs.md)

### `next`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `nil`

```
{
  static const char nilstr[] = "(nil)";
  const char *digits = lower_digits;   /* Base-36 digits for numbers.  */
```

[↑ Back to docs](mprintf_c_docs.md)

### `nilstr`

```
{
  static const char nilstr[] = "(nil)";
  const char *digits = lower_digits;   /* Base-36 digits for numbers.  */
```

[↑ Back to docs](mprintf_c_docs.md)

### `none`

```
number:
      /* Supply a default precision if none was given.  */
      if(prec == -1)
```

[↑ Back to docs](mprintf_c_docs.md)

### `nonliteral`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `not`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `now`

```
    *infop->buffer++ = (char)outc; /* store */
    infop->length++; /* we are now one byte larger */
    return 0;     /* fputc() returns like this on...
```

[↑ Back to docs](mprintf_c_docs.md)

### `nsprintf`

```

struct nsprintf {
  char *buffer;
```

[↑ Back to docs](mprintf_c_docs.md)

### `nul`

```
      if(!str) {
        /* Write null string if there is space.  */
        if(prec == -1 || prec >= (int) sizeof(nilstr) - 1) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `null`

```
      if(!str) {
        /* Write null string if there is space.  */
        if(prec == -1 || prec >= (int) sizeof(nilstr) - 1) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `num`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `number`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `numbers`

```
  static const char nilstr[] = "(nil)";
  const char *digits = lower_digits;   /* Base-36 digits for numbers.  */
  int done = 0;   /* number of chara...
```

[↑ Back to docs](mprintf_c_docs.md)

### `nums`

```
    void *ptr;
    mp_intmax_t nums; /* signed */
    mp_uintmax_t numu; /* unsigned */
```

[↑ Back to docs](mprintf_c_docs.md)

### `numu`

```
    mp_intmax_t nums; /* signed */
    mp_uintmax_t numu; /* unsigned */
    double dnum;
```

[↑ Back to docs](mprintf_c_docs.md)


## O

### `OUTCHAR`

```

#define OUTCHAR(x)                                      \
  do {                                                  \
```

[↑ Back to docs](mprintf_c_docs.md)

### `Octal`

```
      if(flags & FLAGS_OCTAL) {
        /* Octal unsigned integer */
        base = 8;
```

[↑ Back to docs](mprintf_c_docs.md)

### `One`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `ocount`

```
  int i;
  int ocount = 0;
  unsigned char usedinput[MAX_PARAMETERS/8];
```

[↑ Back to docs](mprintf_c_docs.md)

### `omitted`

```
        /* "A negative precision is taken as if the precision were
           omitted." */
        prec = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `one`

```
    if(!stream((unsigned char)x, userp))                \
      done++;                                           \
    else                          ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `only`

```
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
  FLAGS_SUBSTR     = 1<<20  /* no input, only substring */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `opieces`

```
                    struct va_input *in,
                    int *opieces,
                    int *ipieces, va_list arglist)
```

[↑ Back to docs](mprintf_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `optr`

```
  size_t outlen = 0;
  struct outsegment *optr;
  int use_dollar = DOLLAR_UNKNOWN;
```

[↑ Back to docs](mprintf_c_docs.md)

### `otherwise`

```
     byte as margin to avoid the (false?) warning Coverity gives us
     otherwise */
  char *workend = &work[sizeof(work) - 2];
```

[↑ Back to docs](mprintf_c_docs.md)

### `our`

```

  /* Read the arg list parameters into our data list */
  for(i = 0; i < max_param + 1; i++) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `out`

```
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /* number of output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `outc`

```
/* fputc() look-alike */
static int addbyter(unsigned char outc, void *f)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `outlen`

```
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes from the format string to output */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `output`

```
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /* number of output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `outputs`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `outsegment`

```
 */
struct outsegment {
  int width;     /* width OR width parameter number */
```

[↑ Back to docs](mprintf_c_docs.md)

### `over`

```
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad m...
```

[↑ Back to docs](mprintf_c_docs.md)

### `overflow`

```
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad m...
```

[↑ Back to docs](mprintf_c_docs.md)


## P

### `PARAMETER`

```
                        fit negative DBL_MAX (317 letters) */
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_DOLLAR`

```
#define PFMT_OK          0
#define PFMT_DOLLAR      1 /* bad dollar for main param */
#define PFMT_DOLLARWIDTH 2 /* bad dollar use for width */
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_DOLLARPREC`

```
#define PFMT_DOLLARWIDTH 2 /* bad dollar use for width */
#define PFMT_DOLLARPREC  3 /* bad dollar use for precision */
#define PFMT_MANYARGS    4 /* ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_DOLLARWIDTH`

```
#define PFMT_DOLLAR      1 /* bad dollar for main param */
#define PFMT_DOLLARWIDTH 2 /* bad dollar use for width */
#define PFMT_DOLLARPREC  3 /* bad...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_INPUTGAP`

```
#define PFMT_WIDTH       7 /* width overflow */
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_MANYARGS`

```
#define PFMT_DOLLARPREC  3 /* bad dollar use for precision */
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_MANYSEGS`

```
#define PFMT_PRECARG    10 /* attempted to use same arg twice, for prec */
#define PFMT_MANYSEGS   11 /* maxed out output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_OK`

```

#define PFMT_OK          0
#define PFMT_DOLLAR      1 /* bad dollar for main param */
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_PREC`

```
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad m...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_PRECARG`

```
#define PFMT_WIDTHARG    9 /* attempted to use same arg twice, for width */
#define PFMT_PRECARG    10 /* attempted to use same arg twice, for prec */...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_PRECMIX`

```
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad mix of precision specifiers */
#define PFMT_WIDTH       7 /* wid...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_WIDTH`

```
#define PFMT_PRECMIX     6 /* bad mix of precision specifiers */
#define PFMT_WIDTH       7 /* width overflow */
#define PFMT_INPUTGAP    8 /* gap in ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `PFMT_WIDTHARG`

```
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same arg twice, for width */
#define PFMT_PRECARG    ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Parse`

```
/*
 * Parse the format string.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Precision`

```
    int width;              /* Width of a field.  */
    int prec;               /* Precision of a field.  */
    bool is_neg;            /* Decimal i...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Put`

```

      /* Put the number in WORK.  */
      w = workend;
```

[↑ Back to docs](mprintf_c_docs.md)

### `param`

```
struct outsegment {
  int width;     /* width OR width parameter number */
  int precision; /* precision OR precision parameter number */
```

[↑ Back to docs](mprintf_c_docs.md)

### `param_num`

```
  char *fmt = (char *)format;
  int param_num = 0;
  int param;
```

[↑ Back to docs](mprintf_c_docs.md)

### `parameter`

```
struct outsegment {
  int width;     /* width OR width parameter number */
  int precision; /* precision OR precision parameter number */
```

[↑ Back to docs](mprintf_c_docs.md)

### `parameters`

```

  /* Read the arg list parameters into our data list */
  for(i = 0; i < max_param + 1; i++) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `parse`

```

static int parsefmt(const char *format,
                    struct outsegment *out,
```

[↑ Back to docs](mprintf_c_docs.md)

### `parsefmt`

```

static int parsefmt(const char *format,
                    struct outsegment *out,
```

[↑ Back to docs](mprintf_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mprintf_c_docs.md)

### `permitted`

```
             (FLAGS_PREC | FLAGS_PRECPARAM))
            /* it is not permitted to use both kinds of precision for the same
               argument */
```

[↑ Back to docs](mprintf_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mprintf_c_docs.md)

### `pick`

```
          if('*' == *fmt) {
            /* The precision is picked from a specified parameter */
            flags |= FLAGS_PRECPARAM;
```

[↑ Back to docs](mprintf_c_docs.md)

### `picked`

```
          if('*' == *fmt) {
            /* The precision is picked from a specified parameter */
            flags |= FLAGS_PRECPARAM;
```

[↑ Back to docs](mprintf_c_docs.md)

### `piece`

```
                    struct va_input *in,
                    int *opieces,
                    int *ipieces, va_list arglist)
```

[↑ Back to docs](mprintf_c_docs.md)

### `point`

```
                  the second argument */
  /* function pointer called for each output character */
  int (*stream)(unsigned char, void *),
```

[↑ Back to docs](mprintf_c_docs.md)

### `pointer`

```
                  the second argument */
  /* function pointer called for each output character */
  int (*stream)(unsigned char, void *),
```

[↑ Back to docs](mprintf_c_docs.md)

### `points`

```

  /* 'workend' points to the final buffer byte position, but with an extra
     byte as margin to avoid the (false?) warning Coverity gives us
```

[↑ Back to docs](mprintf_c_docs.md)

### `pop`

```
 *
 * It calls parsefmt() to parse the format string. It populates two arrays;
 * one that describes the input arguments and one that describes a numb...
```

[↑ Back to docs](mprintf_c_docs.md)

### `populates`

```
 *
 * It calls parsefmt() to parse the format string. It populates two arrays;
 * one that describes the input arguments and one that describes a numb...
```

[↑ Back to docs](mprintf_c_docs.md)

### `position`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `positional`

```

          /* we got no positional, just get the next arg */
          param = -1;
```

[↑ Back to docs](mprintf_c_docs.md)

### `positive`

```
    mp_uintmax_t num;       /* Integral values to be written.  */
    mp_intmax_t signed_num; /* Used to convert negative in positive.  */
    char *w...
```

[↑ Back to docs](mprintf_c_docs.md)

### `pragma`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](mprintf_c_docs.md)

### `prec`

```
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /* precision was specified */
  FLAGS_PRECPARAM  = 1<<16, ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `precision`

```
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /* precision was specified */
  FLAGS_PRECPARAM  = 1<<16, ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `printf`

```
#include "dynbuf.h"
#include "curl_printf.h"
#include <curl/mprintf.h>
```

[↑ Back to docs](mprintf_c_docs.md)

### `provided`

```

/* the provided input number is 1-based but this returns the number 0-based.

```

[↑ Back to docs](mprintf_c_docs.md)

### `ptr`

```
    char *str;
    void *ptr;
    mp_intmax_t nums; /* signed */
```

[↑ Back to docs](mprintf_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `push`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](mprintf_c_docs.md)


## Q

### `quotes`

```
          len = sizeof(nilstr) - 1;
          /* Disable quotes around (nil) */
          flags &= ~(unsigned int)FLAGS_ALT;
```

[↑ Back to docs](mprintf_c_docs.md)


## R

### `RECURSIVE`

```
          width = sizeof(work)-1;
        /* RECURSIVE USAGE */
        dlen = (size_t)curl_msnprintf(fptr, left, "%d", width);
```

[↑ Back to docs](mprintf_c_docs.md)

### `Read`

```

  /* Read the arg list parameters into our data list */
  for(i = 0; i < max_param + 1; i++) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Returns`

```
 *
 * Returns zero on success.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `reached`

```
  if(infop->length < infop->max) {
    /* only do this if we have not reached max length yet */
    *infop->buffer++ = (char)outc; /* store */
```

[↑ Back to docs](mprintf_c_docs.md)

### `read`

```

/* Data type to read from the arglist */
typedef enum {
```

[↑ Back to docs](mprintf_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `result`

```
  struct asprintf *infop = f;
  CURLcode result = Curl_dyn_addn(infop->b, &outc, 1);
  if(result) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `retcode`

```
{
  int retcode;
  struct nsprintf info;
```

[↑ Back to docs](mprintf_c_docs.md)

### `return`

```
    else                                                \
      return done; /* return on failure */              \
  } while(0)
```

[↑ Back to docs](mprintf_c_docs.md)

### `returns`

```

/* the provided input number is 1-based but this returns the number 0-based.

```

[↑ Back to docs](mprintf_c_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```
          else {
#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
            flags |= FLAGS_LONGLONG;
```

[↑ Back to docs](mprintf_c_docs.md)

### `SIZEOF_LONG`

```
          else {
#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
            flags |= FLAGS_LONGLONG;
```

[↑ Back to docs](mprintf_c_docs.md)

### `SIZEOF_SIZE_T`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `Supply`

```
number:
      /* Supply a default precision if none was given.  */
      if(prec == -1)
```

[↑ Back to docs](mprintf_c_docs.md)

### `same`

```
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same arg twice, for width */
#define PFMT_PRECARG    ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `scrap`

```
    if(info.max == info.length) {
      /* we are at maximum, scrap the last letter */
      info.buffer[-1] = 0;
```

[↑ Back to docs](mprintf_c_docs.md)

### `second`

```
  void *userp, /* untouched by format(), just sent to the stream() function in
                  the second argument */
  /* function pointer called f...
```

[↑ Back to docs](mprintf_c_docs.md)

### `segment`

```
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /* number of output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `segments`

```
#define MAX_PARAMETERS 128 /* number of input arguments */
#define MAX_SEGMENTS   128 /* number of output segments */

```

[↑ Back to docs](mprintf_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `sent`

```
 *
 * All output is sent to the 'stream()' callback, one byte at a time.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](mprintf_c_docs.md)

### `short`

```
      else
        *(short *) iptr->val.ptr = (short)done;
      break;
```

[↑ Back to docs](mprintf_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `signed`

```
#  define mp_intmax_t LONG_LONG_TYPE
#  define mp_uintmax_t unsigned LONG_LONG_TYPE
#else
```

[↑ Back to docs](mprintf_c_docs.md)

### `signed_num`

```
    mp_uintmax_t num;       /* Integral values to be written.  */
    mp_intmax_t signed_num; /* Used to convert negative in positive.  */
    char *w...
```

[↑ Back to docs](mprintf_c_docs.md)

### `size`

```
/*
 * If SIZEOF_SIZE_T has not been defined, default to the size of long.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `size_t`

```
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes from the format string to output */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `sizeof`

```
  /* clear, set a bit for each used input */
  memset(usedinput, 0, sizeof(usedinput));

```

[↑ Back to docs](mprintf_c_docs.md)

### `snprintf`

```
        /* RECURSIVE USAGE */
        dlen = (size_t)curl_msnprintf(fptr, left, "%d", width);
        fptr += dlen;
```

[↑ Back to docs](mprintf_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `space`

```
      if(!str) {
        /* Write null string if there is space.  */
        if(prec == -1 || prec >= (int) sizeof(nilstr) - 1) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `spec`

```
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `specified`

```
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
  FLAGS_PREC       = 1<<15, /*...
```

[↑ Back to docs](mprintf_c_docs.md)

### `specifier`

```
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad mix of precision specifiers */
#define PFMT_WIDTH       7 /* wid...
```

[↑ Back to docs](mprintf_c_docs.md)

### `specifiers`

```
#define PFMT_PREC        5 /* precision overflow */
#define PFMT_PRECMIX     6 /* bad mix of precision specifiers */
#define PFMT_WIDTH       7 /* wid...
```

[↑ Back to docs](mprintf_c_docs.md)

### `sprintf`

```

struct nsprintf {
  char *buffer;
```

[↑ Back to docs](mprintf_c_docs.md)

### `start`

```
  unsigned int input; /* input argument array index */
  char *start;      /* format string start to output */
  size_t outlen;     /* number of bytes...
```

[↑ Back to docs](mprintf_c_docs.md)

### `static`

```
/* Lower-case digits.  */
static const char lower_digits[] = "0123456789abcdefghijklmnopqrstuvwxyz";

```

[↑ Back to docs](mprintf_c_docs.md)

### `stdout`

```

  retcode = formatf(stdout, fputc_wrapper, format, ap_save);
  va_end(ap_save);
```

[↑ Back to docs](mprintf_c_docs.md)

### `store`

```
    /* only do this if we have not reached max length yet */
    *infop->buffer++ = (char)outc; /* store */
    infop->length++; /* we are now one byt...
```

[↑ Back to docs](mprintf_c_docs.md)

### `storebuffer`

```

static int storebuffer(unsigned char outc, void *f)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `story`

```
  FLAGS_PRECPARAM  = 1<<16, /* precision PARAMETER was specified */
  FLAGS_CHAR       = 1<<17, /* %c story */
  FLAGS_FLOATE     = 1<<18, /* %e or %E...
```

[↑ Back to docs](mprintf_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `strdup`

```
    return Curl_dyn_ptr(info.b);
  return strdup("");
}
```

[↑ Back to docs](mprintf_c_docs.md)

### `stream`

```
  do {                                                  \
    if(!stream((unsigned char)x, userp))                \
      done++;                     ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `string`

```
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
  FLAGS_SUBSTR     = 1<<20  /* no input, only substring */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `strlen`

```
      else
        len = strlen(str);

```

[↑ Back to docs](mprintf_c_docs.md)

### `struct`

```
 */
struct va_input {
  FormatType type; /* FormatType */
```

[↑ Back to docs](mprintf_c_docs.md)

### `substring`

```
  FLAGS_FLOATG     = 1<<19, /* %g or %G */
  FLAGS_SUBSTR     = 1<<20  /* no input, only substring */
};
```

[↑ Back to docs](mprintf_c_docs.md)

### `success`

```
 *
 * Returns zero on success.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `switch`

```
      while(loopit) {
        switch(*fmt++) {
        case ' ':
```

[↑ Back to docs](mprintf_c_docs.md)


## T

### `TRUE`

```
      struct va_input *iptr;
      bool loopit = TRUE;
      fmt++;
```

[↑ Back to docs](mprintf_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `taken`

```
      if(width < 0) {
        /* "A negative field width is taken as a '-' flag followed by a
           positive field width." */
```

[↑ Back to docs](mprintf_c_docs.md)

### `terminate`

```
  if(info.max) {
    /* we terminate this with a zero byte */
    if(info.max == info.length) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `termination`

```

      *fptr = 0; /* and a final null-termination */

```

[↑ Back to docs](mprintf_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `that`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mprintf_c_docs.md)

### `their`

```
 *
 * On success, the input array describes the type of all arguments and their
 * values.
```

[↑ Back to docs](mprintf_c_docs.md)

### `them`

```
 *
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
```

[↑ Back to docs](mprintf_c_docs.md)

### `then`

```
 *
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
```

[↑ Back to docs](mprintf_c_docs.md)

### `there`

```

  /* is there a trailing piece */
  outlen = (size_t)(fmt - start);
```

[↑ Back to docs](mprintf_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mprintf_c_docs.md)

### `time`

```
 *
 * All output is sent to the 'stream()' callback, one byte at a time.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `too`

```
#define PFMT_DOLLARPREC  3 /* bad dollar use for precision */
#define PFMT_MANYARGS    4 /* too many input arguments used */
#define PFMT_PREC        ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `trailing`

```

  /* is there a trailing piece */
  outlen = (size_t)(fmt - start);
```

[↑ Back to docs](mprintf_c_docs.md)

### `twice`

```
#define PFMT_INPUTGAP    8 /* gap in arguments */
#define PFMT_WIDTHARG    9 /* attempted to use same arg twice, for width */
#define PFMT_PRECARG    ...
```

[↑ Back to docs](mprintf_c_docs.md)

### `two`

```
 *
 * Create two arrays. One describes the inputs, one describes the outputs.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `type`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `typedef`

```
/* Data type to read from the arglist */
typedef enum {
  FORMAT_STRING,
```

[↑ Back to docs](mprintf_c_docs.md)

### `types`

```
/*
 * Max integer data types that mprintf.c is capable
 */
```

[↑ Back to docs](mprintf_c_docs.md)


## U

### `USAGE`

```
          width = sizeof(work)-1;
        /* RECURSIVE USAGE */
        dlen = (size_t)curl_msnprintf(fptr, left, "%d", width);
```

[↑ Back to docs](mprintf_c_docs.md)

### `Upper`

```

/* Upper-case digits.  */
static const char upper_digits[] = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";
```

[↑ Back to docs](mprintf_c_docs.md)

### `Used`

```
    mp_uintmax_t num;       /* Integral values to be written.  */
    mp_intmax_t signed_num; /* Used to convert negative in positive.  */
    char *w...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Using`

```
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `undef`

```
#  else
#    undef LONG_LONG_TYPE
#    undef HAVE_LONG_LONG_TYPE
```

[↑ Back to docs](mprintf_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `unexpected`

```
    default:
      DEBUGASSERT(NULL); /* unexpected */
      break;
```

[↑ Back to docs](mprintf_c_docs.md)

### `union`

```
  FormatType type; /* FormatType */
  union {
    char *str;
```

[↑ Back to docs](mprintf_c_docs.md)

### `unsigned`

```
#  define mp_intmax_t LONG_LONG_TYPE
#  define mp_uintmax_t unsigned LONG_LONG_TYPE
#else
```

[↑ Back to docs](mprintf_c_docs.md)

### `until`

```
 * The function then iterates over the output segments and outputs them one
 * by one until done. Using the appropriate input arguments (if any).
 *
```

[↑ Back to docs](mprintf_c_docs.md)

### `untouched`

```
static int formatf(
  void *userp, /* untouched by format(), just sent to the stream() function in
                  the second argument */
```

[↑ Back to docs](mprintf_c_docs.md)

### `upper_digits`

```
/* Upper-case digits.  */
static const char upper_digits[] = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";

```

[↑ Back to docs](mprintf_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)

### `use_dollar`

```
  struct outsegment *optr;
  int use_dollar = DOLLAR_UNKNOWN;
  char *start = fmt;
```

[↑ Back to docs](mprintf_c_docs.md)

### `used`

```
  FLAGS_UPPER      = 1<<12,
  FLAGS_WIDTH      = 1<<13, /* '*' or '*<num>$' used */
  FLAGS_WIDTHPARAM = 1<<14, /* width PARAMETER was specified */
```

[↑ Back to docs](mprintf_c_docs.md)

### `usedinput`

```
  int ocount = 0;
  unsigned char usedinput[MAX_PARAMETERS/8];
  size_t outlen = 0;
```

[↑ Back to docs](mprintf_c_docs.md)

### `userp`

```
  do {                                                  \
    if(!stream((unsigned char)x, userp))                \
      done++;                     ...
```

[↑ Back to docs](mprintf_c_docs.md)


## V

### `va_arg`

```
/*
 * Describes an input va_arg type and hold its value.
 */
```

[↑ Back to docs](mprintf_c_docs.md)

### `va_end`

```
  retcode = curl_mvsnprintf(buffer, maxlength, format, ap_save);
  va_end(ap_save);
  return retcode;
```

[↑ Back to docs](mprintf_c_docs.md)

### `va_input`

```
 */
struct va_input {
  FormatType type; /* FormatType */
```

[↑ Back to docs](mprintf_c_docs.md)

### `va_list`

```
                    int *opieces,
                    int *ipieces, va_list arglist)
{
```

[↑ Back to docs](mprintf_c_docs.md)

### `va_start`

```
  va_list ap_save; /* argument pointer */
  va_start(ap_save, format);
  retcode = curl_mvsnprintf(buffer, maxlength, format, ap_save);
```

[↑ Back to docs](mprintf_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mprintf_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mprintf_c_docs.md)

### `WORK`

```

      /* Put the number in WORK.  */
      w = workend;
```

[↑ Back to docs](mprintf_c_docs.md)

### `Wformat`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](mprintf_c_docs.md)

### `Width`

```
    bool is_alt;            /* Format spec modifiers.  */
    int width;              /* Width of a field.  */
    int prec;               /* Precisio...
```

[↑ Back to docs](mprintf_c_docs.md)

### `Write`

```

      /* Write the number.  */
      while(++w <= workend) {
```

[↑ Back to docs](mprintf_c_docs.md)

### `Wunreachable`

```
        case 'z':
          /* the code below generates a warning if -Wunreachable-code is
             used */
```

[↑ Back to docs](mprintf_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mprintf_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
