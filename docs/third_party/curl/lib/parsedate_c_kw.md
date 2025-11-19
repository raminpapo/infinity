# Keywords Index: parsedate.c

**Source:** `third_party/curl/lib/parsedate.c`
**Total Keywords:** 500

---


## A

### `ADT`

```
  {"AST", 240},            /* Atlantic Standard */
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
  {"EST", 300},            /* Eastern Standard *...
```

[↑ Back to docs](parsedate_c_docs.md)

### `AHST`

```
  {"CAT", 600},            /* Central Alaska */
  {"AHST", 600},           /* Alaska-Hawaii Standard */
  {"NT",  660},            /* Nome */
```

[↑ Back to docs](parsedate_c_docs.md)

### `ANSI`

```
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
  Sun Nov  6 08:49:37 1994       ; ANSI C's asctime() format

```

[↑ Back to docs](parsedate_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](parsedate_c_docs.md)

### `AST`

```
  {"WAT", 60},             /* West Africa */
  {"AST", 240},            /* Atlantic Standard */
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Add`

```

  /* Add the time zone diff between local time zone and GMT. */
  if(tzoff == -1)
```

[↑ Back to docs](parsedate_c_docs.md)

### `Africa`

```
  {"BST", 0 tDAYZONE},     /* British Summer */
  {"WAT", 60},             /* West Africa */
  {"AST", 240},            /* Atlantic Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Alaska`

```
  {"HDT", 600 tDAYZONE},   /* Hawaii Daylight */
  {"CAT", 600},            /* Central Alaska */
  {"AHST", 600},           /* Alaska-Hawaii Standard ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Alpha`

```
   */
  {"A",  1 * 60},         /* Alpha */
  {"B",  2 * 60},         /* Bravo */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Apr`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Atlantic`

```
  {"WAT", 60},             /* West Africa */
  {"AST", 240},            /* Atlantic Standard */
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Aug`

```
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
#endif
```

[↑ Back to docs](parsedate_c_docs.md)

### `Australian`

```
  {"EET", -120},           /* Eastern Europe, USSR Zone 1 */
  {"WAST", -420},          /* West Australian Standard */
  {"WADT", -420 tDAYZONE}, /* W...
```

[↑ Back to docs](parsedate_c_docs.md)

### `about`

```

/* Wednesday is the longest name this parser knows about */
#define NAME_LEN 12
```

[↑ Back to docs](parsedate_c_docs.md)

### `accept`

```

/* HH:MM:SS or HH:MM and accept single-digits too */
static bool match_time(const char *date,
```

[↑ Back to docs](parsedate_c_docs.md)

### `account`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `actual`

```
     RFC 1123) had their signs wrong. Here we use the correct signs to match
     actual military usage.
   */
```

[↑ Back to docs](parsedate_c_docs.md)

### `after`

```
/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `all`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `allowed`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `any`

```
  const struct tzinfo *what = tz;
  if(len > 4) /* longer than any valid timezone */
    return -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `anyone`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `anywhere`

```
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `architectures`

```
  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `argument`

```
  int rc = parsedate(p, &parsed);
  (void)now; /* legacy argument from the past that we ignore */

```

[↑ Back to docs](parsedate_c_docs.md)

### `asctime`

```
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
  Sun Nov  6 08:49:37 1994       ; ANSI C's asctime() format

```

[↑ Back to docs](parsedate_c_docs.md)

### `assume`

```

enum assume {
  DATE_MDAY,
```

[↑ Back to docs](parsedate_c_docs.md)

### `authoritative`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `avoid`

```
    if(parsed == -1)
      /* avoid returning -1 for a working scenario */
      parsed++;
```

[↑ Back to docs](parsedate_c_docs.md)


## B

### `BANNEDFUNC`

```
#else
  /* !checksrc! disable BANNEDFUNC 1 */
  tm = gmtime(&intime);
```

[↑ Back to docs](parsedate_c_docs.md)

### `BST`

```
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summer */
  {"WAT", 60},             /* West Africa */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Bravo`

```
  {"A",  1 * 60},         /* Alpha */
  {"B",  2 * 60},         /* Bravo */
  {"C",  3 * 60},         /* Charlie */
```

[↑ Back to docs](parsedate_c_docs.md)

### `British`

```
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summer */
  {"WAT", 60},             /* West Africa */
```

[↑ Back to docs](parsedate_c_docs.md)

### `bad`

```
      if(!found)
        return PARSEDATE_FAIL; /* bad string */

```

[↑ Back to docs](parsedate_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](parsedate_c_docs.md)

### `beginning`

```
#else
  /* a signed 32-bit time_t can only hold dates to the beginning of 2038 */
  if(yearnum > 2037) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `between`

```

/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */
```

[↑ Back to docs](parsedate_c_docs.md)

### `big`

```
/* Curl_getdate_capped() differs from curl_getdate() in that this will return
   TIME_T_MAX in case the parsed time value was too big, instead of an
 ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `bit`

```
#ifdef HAVE_TIME_T_UNSIGNED
  /* an unsigned 32-bit time_t can only hold dates to 2106 */
  if(yearnum > 2105) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `bits`

```

  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `bool`

```
/* HH:MM:SS or HH:MM and accept single-digits too */
static bool match_time(const char *date,
                       int *h, int *m, int *s, char **en...
```

[↑ Back to docs](parsedate_c_docs.md)

### `brief`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `bunch`

```

/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
```

[↑ Back to docs](parsedate_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)


## C

### `CAT`

```
  {"HDT", 600 tDAYZONE},   /* Hawaii Daylight */
  {"CAT", 600},            /* Central Alaska */
  {"AHST", 600},           /* Alaska-Hawaii Standard ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `CCT`

```
  {"WADT", -420 tDAYZONE}, /* West Australian Daylight */
  {"CCT", -480},           /* China Coast, USSR Zone 7 */
  {"JST", -540},           /* Japa...
```

[↑ Back to docs](parsedate_c_docs.md)

### `CDT`

```
  {"CST", 360},            /* Central Standard */
  {"CDT", 360 tDAYZONE},   /* Central Daylight */
  {"MST", 420},            /* Mountain Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `CEST`

```
  {"MEST", -60 tDAYZONE},  /* Middle European Summer */
  {"CEST", -60 tDAYZONE},  /* Central European Summer */
  {"MESZ", -60 tDAYZONE},  /* Middle ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `CET`

```

  Sun, 06 Nov 1994 08:49:37 CET
  06 Nov 1994 08:49:37 EST
```

[↑ Back to docs](parsedate_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `CST`

```
  {"EDT", 300 tDAYZONE},   /* Eastern Daylight */
  {"CST", 360},            /* Central Standard */
  {"CDT", 360 tDAYZONE},   /* Central Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(!tm)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return CURLE_OK;
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURLE_OK`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return CURLE_OK;
}
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURL_DISABLE_FILE`

```
#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
/* These names are also used by FTP and FILE cod...
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURL_DISABLE_FTP`

```

#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURL_DISABLE_PARSEDATE`

```

#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](parsedate_c_docs.md)

### `CURLcode`

```

CURLcode Curl_gmtime(time_t intime, struct tm *store)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `Central`

```
  {"EDT", 300 tDAYZONE},   /* Eastern Daylight */
  {"CST", 360},            /* Central Standard */
  {"CDT", 360 tDAYZONE},   /* Central Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Charlie`

```
  {"B",  2 * 60},         /* Bravo */
  {"C",  3 * 60},         /* Charlie */
  {"D",  4 * 60},         /* Delta */
```

[↑ Back to docs](parsedate_c_docs.md)

### `China`

```
  {"WADT", -420 tDAYZONE}, /* West Australian Daylight */
  {"CCT", -480},           /* China Coast, USSR Zone 7 */
  {"JST", -540},           /* Japa...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Coast`

```
  {"WADT", -420 tDAYZONE}, /* West Australian Daylight */
  {"CCT", -480},           /* China Coast, USSR Zone 7 */
  {"JST", -540},           /* Japa...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Coordinated`

```
  {"UT",  0},              /* Universal Time */
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western Europea...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Curl_getdate_capped`

```

/* Curl_getdate_capped() differs from curl_getdate() in that this will return
   TIME_T_MAX in case the parsed time value was too big, instead of an
```

[↑ Back to docs](parsedate_c_docs.md)

### `Curl_gmtime`

```
/*
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
```

[↑ Back to docs](parsedate_c_docs.md)

### `Curl_month`

```
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
```

[↑ Back to docs](parsedate_c_docs.md)

### `Curl_wkday`

```
/* These names are also used by FTP and FILE code */
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
```

[↑ Back to docs](parsedate_c_docs.md)

### `c0xtimezone`

```
             an edge number in the document "ISO C 200X Proposal: Timezone
             Functions" at http://david.tribble.com/text/c0xtimezone.html I...
```

[↑ Back to docs](parsedate_c_docs.md)

### `calendar`

```
#else
  /* The Gregorian calendar was introduced 1582 */
  if(yearnum < 1583)
```

[↑ Back to docs](parsedate_c_docs.md)

### `can`

```
  if(yearnum < 1970) {
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
```

[↑ Back to docs](parsedate_c_docs.md)

### `cannot`

```
  if(yearnum < 1970) {
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
```

[↑ Back to docs](parsedate_c_docs.md)

### `case`

```
#include <curl/curl.h>
#include "strcase.h"
#include "warnless.h"
```

[↑ Back to docs](parsedate_c_docs.md)

### `char`

```

static int parsedate(const char *date, time_t *output);

```

[↑ Back to docs](parsedate_c_docs.md)

### `check`

```

static int checkday(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `checkday`

```

static int checkday(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `checkmonth`

```

static int checkmonth(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `checksrc`

```
#else
  /* !checksrc! disable BANNEDFUNC 1 */
  tm = gmtime(&intime);
```

[↑ Back to docs](parsedate_c_docs.md)

### `checktz`

```

static int checktz(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `clearly`

```
     (hournum > 23) || (minnum > 59) || (secnum > 60))
    return PARSEDATE_FAIL; /* clearly an illegal date */

```

[↑ Back to docs](parsedate_c_docs.md)

### `code`

```
  !defined(CURL_DISABLE_FILE)
/* These names are also used by FTP and FILE code */
const char * const Curl_wkday[] =
```

[↑ Back to docs](parsedate_c_docs.md)

### `com`

```

  commonly used time zone names:

```

[↑ Back to docs](parsedate_c_docs.md)

### `coming`

```
    if(ISALPHA(*date)) {
      /* a name coming up */
      size_t len = 0;
```

[↑ Back to docs](parsedate_c_docs.md)

### `commonly`

```

  commonly used time zone names:

```

[↑ Back to docs](parsedate_c_docs.md)

### `compact`

```

  compact numerical date strings:

```

[↑ Back to docs](parsedate_c_docs.md)

### `compared`

```

          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
```

[↑ Back to docs](parsedate_c_docs.md)

### `const`

```

static int parsedate(const char *date, time_t *output);

```

[↑ Back to docs](parsedate_c_docs.md)

### `conversion`

```
 *
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
```

[↑ Back to docs](parsedate_c_docs.md)

### `convert`

```
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
```

[↑ Back to docs](parsedate_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](parsedate_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `correct`

```
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1123) had their signs wrong. Here we use the correct signs to m...
```

[↑ Back to docs](parsedate_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `curl_getdate`

```

time_t curl_getdate(const char *p, const time_t *now)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](parsedate_c_docs.md)

### `curlx_sltosi`

```

        val = curlx_sltosi(lval);

```

[↑ Back to docs](parsedate_c_docs.md)


## D

### `DATE_MDAY`

```
enum assume {
  DATE_MDAY,
  DATE_YEAR,
```

[↑ Back to docs](parsedate_c_docs.md)

### `DATE_TIME`

```
  DATE_YEAR,
  DATE_TIME
};
```

[↑ Back to docs](parsedate_c_docs.md)

### `DATE_YEAR`

```
  DATE_MDAY,
  DATE_YEAR,
  DATE_TIME
```

[↑ Back to docs](parsedate_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Date`

```
  {"NT",  660},            /* Nome */
  {"IDLW", 720},           /* International Date Line West */
  {"CET", -60},            /* Central European */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Daylight`

```
  {"AST", 240},            /* Atlantic Standard */
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
  {"EST", 300},            /* Eastern Standard *...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Dec`

```
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
#endif
```

[↑ Back to docs](parsedate_c_docs.md)

### `Delta`

```
  {"C",  3 * 60},         /* Charlie */
  {"D",  4 * 60},         /* Delta */
  {"E",  5 * 60},         /* Echo */
```

[↑ Back to docs](parsedate_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `data`

```
     architectures that feature a 64 bits 'long' but ultimately time_t is the
     correct data type to use.
  */
```

[↑ Back to docs](parsedate_c_docs.md)

### `date`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `dates`

```

  we support dates without week day name:

```

[↑ Back to docs](parsedate_c_docs.md)

### `david`

```
             an edge number in the document "ISO C 200X Proposal: Timezone
             Functions" at http://david.tribble.com/text/c0xtimezone.html I...
```

[↑ Back to docs](parsedate_c_docs.md)

### `day`

```
  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
  Sun Nov  6 08:49:3...
```

[↑ Back to docs](parsedate_c_docs.md)

### `daylight`

```
   by the old getdate parser. */
#define tDAYZONE -60       /* offset for daylight savings time */
static const struct tzinfo tz[]= {
```

[↑ Back to docs](parsedate_c_docs.md)

### `decimal`

```

/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `default`

```
    return parsed;
  default:
    return -1; /* everything else is fail */
```

[↑ Back to docs](parsedate_c_docs.md)

### `define`

```

#define PARSEDATE_OK     0
#define PARSEDATE_FAIL   -1
```

[↑ Back to docs](parsedate_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](parsedate_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `diff`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `differs`

```

/* Curl_getdate_capped() differs from curl_getdate() in that this will return
   TIME_T_MAX in case the parsed time value was too big, instead of an
```

[↑ Back to docs](parsedate_c_docs.md)

### `diffs`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `digit`

```
{
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
```

[↑ Back to docs](parsedate_c_docs.md)

### `digits`

```
{
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
```

[↑ Back to docs](parsedate_c_docs.md)

### `dignext`

```
  int tzoff = -1;
  enum assume dignext = DATE_MDAY;
  const char *indate = date; /* save the original pointer */
```

[↑ Back to docs](parsedate_c_docs.md)

### `disable`

```
#else
/* disabled */
static int parsedate(const char *date, time_t *output)
```

[↑ Back to docs](parsedate_c_docs.md)

### `disabled`

```
#else
/* disabled */
static int parsedate(const char *date, time_t *output)
```

[↑ Back to docs](parsedate_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](parsedate_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `document`

```
             picked since +1300 is frequently used and +1400 is mentioned as
             an edge number in the document "ISO C 200X Proposal: Timezon...
```

[↑ Back to docs](parsedate_c_docs.md)


## E

### `EADT`

```
  {"EAST", -600},          /* Eastern Australian Standard */
  {"EADT", -600 tDAYZONE}, /* Eastern Australian Daylight */
  {"GST", -600},           /...
```

[↑ Back to docs](parsedate_c_docs.md)

### `EAST`

```
  {"JST", -540},           /* Japan Standard, USSR Zone 8 */
  {"EAST", -600},          /* Eastern Australian Standard */
  {"EADT", -600 tDAYZONE}, /...
```

[↑ Back to docs](parsedate_c_docs.md)

### `EDT`

```
  {"EST", 300},            /* Eastern Standard */
  {"EDT", 300 tDAYZONE},   /* Eastern Daylight */
  {"CST", 360},            /* Central Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `EET`

```
  {"FST", -60 tDAYZONE},   /* French Summer */
  {"EET", -120},           /* Eastern Europe, USSR Zone 1 */
  {"WAST", -420},          /* West Austral...
```

[↑ Back to docs](parsedate_c_docs.md)

### `EST`

```
  Sun, 06 Nov 1994 08:49:37 CET
  06 Nov 1994 08:49:37 EST

```

[↑ Back to docs](parsedate_c_docs.md)

### `East`

```
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
  {"EST", 300},            /* Eastern Standard */
  {"EDT", 300 tDAYZONE},   /* Eastern Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Eastern`

```
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
  {"EST", 300},            /* Eastern Standard */
  {"EDT", 300 tDAYZONE},   /* Eastern Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Echo`

```
  {"D",  4 * 60},         /* Delta */
  {"E",  5 * 60},         /* Echo */
  {"F",  6 * 60},         /* Foxtrot */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Europe`

```
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summe...
```

[↑ Back to docs](parsedate_c_docs.md)

### `European`

```
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summe...
```

[↑ Back to docs](parsedate_c_docs.md)

### `earlier`

```
  if(yearnum < 1970) {
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
```

[↑ Back to docs](parsedate_c_docs.md)

### `edge`

```
             picked since +1300 is frequently used and +1400 is mentioned as
             an edge number in the document "ISO C 200X Proposal: Timezon...
```

[↑ Back to docs](parsedate_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `else`

```
    what = &weekday[0];
  else if(len == 3)
    what = &Curl_wkday[0];
```

[↑ Back to docs](parsedate_c_docs.md)

### `end`

```
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low e...
```

[↑ Back to docs](parsedate_c_docs.md)

### `endif`

```
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
#endif

```

[↑ Back to docs](parsedate_c_docs.md)

### `endp`

```
   digit. */
static int oneortwodigit(const char *date, const char **endp)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `enum`

```

enum assume {
  DATE_MDAY,
```

[↑ Back to docs](parsedate_c_docs.md)

### `epoch`

```
/*
 * time2epoch: time stamp to seconds since epoch in GMT time zone. Similar to
 * mktime but for GMT only.
```

[↑ Back to docs](parsedate_c_docs.md)

### `equal`

```
           ((date[-1] == '+' || date[-1] == '-'))) {
          /* four digits and a value less than or equal to 1400 (to take into
             accoun...
```

[↑ Back to docs](parsedate_c_docs.md)

### `errno`

```
        int error;
        int old_errno;

```

[↑ Back to docs](parsedate_c_docs.md)

### `error`

```
        long lval;
        int error;
        int old_errno;
```

[↑ Back to docs](parsedate_c_docs.md)

### `even`

```

  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `everything`

```
{
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
```

[↑ Back to docs](parsedate_c_docs.md)

### `exact`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](parsedate_c_docs.md)


## F

### `FALSE`

```
  }
  return FALSE; /* not a time string */
match:
```

[↑ Back to docs](parsedate_c_docs.md)

### `FILE`

```
#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
/* These names are also used by FTP and FILE cod...
```

[↑ Back to docs](parsedate_c_docs.md)

### `FST`

```
  {"FWT", -60},            /* French Winter */
  {"FST", -60 tDAYZONE},   /* French Summer */
  {"EET", -120},           /* Eastern Europe, USSR Zone ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `FTP`

```

#if !defined(CURL_DISABLE_PARSEDATE) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](parsedate_c_docs.md)

### `FWT`

```
  {"MESZ", -60 tDAYZONE},  /* Middle European Summer */
  {"FWT", -60},            /* French Winter */
  {"FST", -60 tDAYZONE},   /* French Summer */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Feb`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Foxtrot`

```
  {"E",  5 * 60},         /* Echo */
  {"F",  6 * 60},         /* Foxtrot */
  {"G",  7 * 60},         /* Golf */
```

[↑ Back to docs](parsedate_c_docs.md)

### `French`

```
  {"MESZ", -60 tDAYZONE},  /* Middle European Summer */
  {"FWT", -60},            /* French Winter */
  {"FST", -60 tDAYZONE},   /* French Summer */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Fri`

```
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
```

[↑ Back to docs](parsedate_c_docs.md)

### `Friday`

```
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };

```

[↑ Back to docs](parsedate_c_docs.md)

### `Functions`

```
             an edge number in the document "ISO C 200X Proposal: Timezone
             Functions" at http://david.tribble.com/text/c0xtimezone.html I...
```

[↑ Back to docs](parsedate_c_docs.md)

### `fail`

```

  1994 Nov 6 08:49:37  (GNU date fails)
  GMT 08:49:37 06-Nov-94 Sunday
```

[↑ Back to docs](parsedate_c_docs.md)

### `failed`

```
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
```

[↑ Back to docs](parsedate_c_docs.md)

### `fails`

```

  1994 Nov 6 08:49:37  (GNU date fails)
  GMT 08:49:37 06-Nov-94 Sunday
```

[↑ Back to docs](parsedate_c_docs.md)

### `far`

```
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low e...
```

[↑ Back to docs](parsedate_c_docs.md)

### `feature`

```
  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `fine`

```
 *
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
```

[↑ Back to docs](parsedate_c_docs.md)

### `for`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `format`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `formats`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `found`

```
/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */

```

[↑ Back to docs](parsedate_c_docs.md)

### `four`

```
           ((date[-1] == '+' || date[-1] == '-'))) {
          /* four digits and a value less than or equal to 1400 (to take into
             accoun...
```

[↑ Back to docs](parsedate_c_docs.md)

### `frequently`

```

/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
```

[↑ Back to docs](parsedate_c_docs.md)

### `from`

```
  int rc = parsedate(p, &parsed);
  (void)now; /* legacy argument from the past that we ignore */

```

[↑ Back to docs](parsedate_c_docs.md)

### `functions`

```
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `funny`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](parsedate_c_docs.md)


## G

### `GMT`

```

  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
```

[↑ Back to docs](parsedate_c_docs.md)

### `GNU`

```

  1994 Nov 6 08:49:37  (GNU date fails)
  GMT 08:49:37 06-Nov-94 Sunday
```

[↑ Back to docs](parsedate_c_docs.md)

### `GST`

```
  {"EADT", -600 tDAYZONE}, /* Eastern Australian Daylight */
  {"GST", -600},           /* Guam Standard, USSR Zone 9 */
  {"NZT", -720},           /*...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Golf`

```
  {"F",  6 * 60},         /* Foxtrot */
  {"G",  7 * 60},         /* Golf */
  {"H",  8 * 60},         /* Hotel */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Greenwich`

```
static const struct tzinfo tz[]= {
  {"GMT", 0},              /* Greenwich Mean */
  {"UT",  0},              /* Universal Time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Gregorian`

```
#else
  /* The Gregorian calendar was introduced 1582 */
  if(yearnum < 1583)
```

[↑ Back to docs](parsedate_c_docs.md)

### `Guam`

```
  {"EADT", -600 tDAYZONE}, /* Eastern Australian Daylight */
  {"GST", -600},           /* Guam Standard, USSR Zone 9 */
  {"NZT", -720},           /*...
```

[↑ Back to docs](parsedate_c_docs.md)

### `get`

```
/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
#define tDAYZONE -60       /* offset for d...
```

[↑ Back to docs](parsedate_c_docs.md)

### `getdate`

```
/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
#define tDAYZONE -60       /* offset for d...
```

[↑ Back to docs](parsedate_c_docs.md)

### `gmtime`

```
/*
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
```

[↑ Back to docs](parsedate_c_docs.md)

### `gmtime_r`

```
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `goto`

```
          /* valid HH:MM:SS */
          goto match;
        }
```

[↑ Back to docs](parsedate_c_docs.md)

### `groks`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)


## H

### `HAVE_GMTIME_R`

```
  const struct tm *tm;
#ifdef HAVE_GMTIME_R
  /* thread-safe version */
```

[↑ Back to docs](parsedate_c_docs.md)

### `HAVE_TIME_T_UNSIGNED`

```

#ifdef HAVE_TIME_T_UNSIGNED
  if(yearnum < 1970) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `HDT`

```
  {"HST", 600},            /* Hawaii Standard */
  {"HDT", 600 tDAYZONE},   /* Hawaii Daylight */
  {"CAT", 600},            /* Central Alaska */
```

[↑ Back to docs](parsedate_c_docs.md)

### `HST`

```
  {"YDT", 540 tDAYZONE},   /* Yukon Daylight */
  {"HST", 600},            /* Hawaii Standard */
  {"HDT", 600 tDAYZONE},   /* Hawaii Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Hawaii`

```
  {"YDT", 540 tDAYZONE},   /* Yukon Daylight */
  {"HST", 600},            /* Hawaii Standard */
  {"HDT", 600 tDAYZONE},   /* Hawaii Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Here`

```

/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Hotel`

```
  {"G",  7 * 60},         /* Golf */
  {"H",  8 * 60},         /* Hotel */
  {"I",  9 * 60},         /* India */
```

[↑ Back to docs](parsedate_c_docs.md)

### `had`

```
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1123) had their signs wrong. Here we use the correct signs to m...
```

[↑ Back to docs](parsedate_c_docs.md)

### `has`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `here`

```
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `hold`

```
#ifdef HAVE_TIME_T_UNSIGNED
  /* an unsigned 32-bit time_t can only hold dates to 2106 */
  if(yearnum > 2105) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `hour`

```
 */
static time_t time2epoch(int sec, int min, int hour,
                         int mday, int mon, int year)
```

[↑ Back to docs](parsedate_c_docs.md)

### `hournum`

```
  int mdaynum = -1; /* day of month, 1 - 31 */
  int hournum = -1;
  int minnum = -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](parsedate_c_docs.md)


## I

### `IDLE`

```
  {"NZDT", -720 tDAYZONE}, /* New Zealand Daylight */
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone na...
```

[↑ Back to docs](parsedate_c_docs.md)

### `IDLW`

```
  {"NT",  660},            /* Nome */
  {"IDLW", 720},           /* International Date Line West */
  {"CET", -60},            /* Central European */
```

[↑ Back to docs](parsedate_c_docs.md)

### `INT_MAX`

```

#if LONG_MAX != INT_MAX
        if((lval > (long)INT_MAX) || (lval < (long)INT_MIN))
```

[↑ Back to docs](parsedate_c_docs.md)

### `INT_MIN`

```
#if LONG_MAX != INT_MAX
        if((lval > (long)INT_MAX) || (lval < (long)INT_MIN))
          return PARSEDATE_FAIL;
```

[↑ Back to docs](parsedate_c_docs.md)

### `ISALNUM`

```
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
    (*date)++;
```

[↑ Back to docs](parsedate_c_docs.md)

### `ISALPHA`

```

    if(ISALPHA(*date)) {
      /* a name coming up */
```

[↑ Back to docs](parsedate_c_docs.md)

### `ISDIGIT`

```
  int num = date[0] - '0';
  if(ISDIGIT(date[1])) {
    *endp = &date[2];
```

[↑ Back to docs](parsedate_c_docs.md)

### `ISO`

```
             picked since +1300 is frequently used and +1400 is mentioned as
             an edge number in the document "ISO C 200X Proposal: Timezon...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `India`

```
  {"H",  8 * 60},         /* Hotel */
  {"I",  9 * 60},         /* India */
  /* "J", Juliet is not used as a timezone, to indicate the observer's loc...
```

[↑ Back to docs](parsedate_c_docs.md)

### `International`

```
  {"NT",  660},            /* Nome */
  {"IDLW", 720},           /* International Date Line West */
  {"CET", -60},            /* Central European */
```

[↑ Back to docs](parsedate_c_docs.md)

### `ifdef`

```

#ifdef HAVE_TIME_T_UNSIGNED
  if(yearnum < 1970) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_PARSEDATE
static const char * const weekday[] =
```

[↑ Back to docs](parsedate_c_docs.md)

### `ignore`

```
  int rc = parsedate(p, &parsed);
  (void)now; /* legacy argument from the past that we ignore */

```

[↑ Back to docs](parsedate_c_docs.md)

### `ilen`

```
  for(i = 0; i<7; i++) {
    size_t ilen = strlen(what[0]);
    if((ilen == len) &&
```

[↑ Back to docs](parsedate_c_docs.md)

### `illegal`

```
     (hournum > 23) || (minnum > 59) || (secnum > 60))
    return PARSEDATE_FAIL; /* clearly an illegal date */

```

[↑ Back to docs](parsedate_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](parsedate_c_docs.md)

### `indate`

```
  enum assume dignext = DATE_MDAY;
  const char *indate = date; /* save the original pointer */
  int part = 0; /* max 6 parts */
```

[↑ Back to docs](parsedate_c_docs.md)

### `indicate`

```
  {"I",  9 * 60},         /* India */
  /* "J", Juliet is not used as a timezone, to indicate the observer's local
     time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `indicates`

```

          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
```

[↑ Back to docs](parsedate_c_docs.md)

### `indication`

```
             account all sorts of funny time zone diffs) and it is preceded
             with a plus or minus. This is a time zone indication. 1400 is...
```

[↑ Back to docs](parsedate_c_docs.md)

### `info`

```

struct tzinfo {
  char name[5];
```

[↑ Back to docs](parsedate_c_docs.md)

### `input`

```

/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */
```

[↑ Back to docs](parsedate_c_docs.md)

### `instead`

```
/* Curl_getdate_capped() differs from curl_getdate() in that this will return
   TIME_T_MAX in case the parsed time value was too big, instead of an
 ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `int`

```

static int parsedate(const char *date, time_t *output);

```

[↑ Back to docs](parsedate_c_docs.md)

### `intime`

```

CURLcode Curl_gmtime(time_t intime, struct tm *store)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `into`

```
           ((date[-1] == '+' || date[-1] == '-'))) {
          /* four digits and a value less than or equal to 1400 (to take into
             accoun...
```

[↑ Back to docs](parsedate_c_docs.md)

### `introduced`

```
#else
  /* The Gregorian calendar was introduced 1582 */
  if(yearnum < 1583)
```

[↑ Back to docs](parsedate_c_docs.md)


## J

### `JST`

```
  {"CCT", -480},           /* China Coast, USSR Zone 7 */
  {"JST", -540},           /* Japan Standard, USSR Zone 8 */
  {"EAST", -600},          /* E...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Jan`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Japan`

```
  {"CCT", -480},           /* China Coast, USSR Zone 7 */
  {"JST", -540},           /* Japan Standard, USSR Zone 8 */
  {"EAST", -600},          /* E...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Jul`

```
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
#endif
```

[↑ Back to docs](parsedate_c_docs.md)

### `Juliet`

```
  {"I",  9 * 60},         /* India */
  /* "J", Juliet is not used as a timezone, to indicate the observer's local
     time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Jun`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `just`

```
        if(!found && (tzoff == -1)) {
          /* this just must be a time zone string */
          tzoff = checktz(date, len);
```

[↑ Back to docs](parsedate_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Kilo`

```
     time */
  {"K", 10 * 60},         /* Kilo */
  {"L", 11 * 60},         /* Lima */
```

[↑ Back to docs](parsedate_c_docs.md)

### `known`

```
/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `knows`

```

/* Wednesday is the longest name this parser knows about */
#define NAME_LEN 12
```

[↑ Back to docs](parsedate_c_docs.md)


## L

### `LONG_MAX`

```

#if LONG_MAX != INT_MAX
        if((lval > (long)INT_MAX) || (lval < (long)INT_MIN))
```

[↑ Back to docs](parsedate_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Lima`

```
  {"K", 10 * 60},         /* Kilo */
  {"L", 11 * 60},         /* Lima */
  {"M", 12 * 60},         /* Mike */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Line`

```
  {"NT",  660},            /* Nome */
  {"IDLW", 720},           /* International Date Line West */
  {"CET", -60},            /* Central European */
```

[↑ Back to docs](parsedate_c_docs.md)

### `lacks`

```
     (-1 == yearnum))
    /* lacks vital info, fail */
    return PARSEDATE_FAIL;
```

[↑ Back to docs](parsedate_c_docs.md)

### `leap_days`

```
    { 0, 31, 59, 90, 120, 151, 181, 212, 243, 273, 304, 334 };
  int leap_days = year - (mon <= 1);
  leap_days = ((leap_days / 4) - (leap_days / 100)...
```

[↑ Back to docs](parsedate_c_docs.md)

### `left`

```

  time left out:

```

[↑ Back to docs](parsedate_c_docs.md)

### `legacy`

```
  int rc = parsedate(p, &parsed);
  (void)now; /* legacy argument from the past that we ignore */

```

[↑ Back to docs](parsedate_c_docs.md)

### `legal`

```
/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */

```

[↑ Back to docs](parsedate_c_docs.md)

### `len`

```

static int checkday(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `less`

```
#include "strcase.h"
#include "warnless.h"
#include "parsedate.h"
```

[↑ Back to docs](parsedate_c_docs.md)

### `letters`

```
{
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
```

[↑ Back to docs](parsedate_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `lie`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](parsedate_c_docs.md)

### `local`

```
  {"I",  9 * 60},         /* India */
  /* "J", Juliet is not used as a timezone, to indicate the observer's local
     time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `long`

```
  const struct tzinfo *what = tz;
  if(len > 4) /* longer than any valid timezone */
    return -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `longer`

```
  const struct tzinfo *what = tz;
  if(len > 4) /* longer than any valid timezone */
    return -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `longest`

```

/* Wednesday is the longest name this parser knows about */
#define NAME_LEN 12
```

[↑ Back to docs](parsedate_c_docs.md)

### `low`

```
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low e...
```

[↑ Back to docs](parsedate_c_docs.md)

### `lval`

```
      else {
        long lval;
        int error;
```

[↑ Back to docs](parsedate_c_docs.md)


## M

### `MDT`

```
  {"MST", 420},            /* Mountain Standard */
  {"MDT", 420 tDAYZONE},   /* Mountain Daylight */
  {"PST", 480},            /* Pacific Standard *...
```

[↑ Back to docs](parsedate_c_docs.md)

### `MEST`

```
  {"MEWT", -60},           /* Middle European Winter */
  {"MEST", -60 tDAYZONE},  /* Middle European Summer */
  {"CEST", -60 tDAYZONE},  /* Central ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `MESZ`

```
  {"CEST", -60 tDAYZONE},  /* Central European Summer */
  {"MESZ", -60 tDAYZONE},  /* Middle European Summer */
  {"FWT", -60},            /* French ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `MET`

```
  {"CET", -60},            /* Central European */
  {"MET", -60},            /* Middle European */
  {"MEWT", -60},           /* Middle European Winte...
```

[↑ Back to docs](parsedate_c_docs.md)

### `MEWT`

```
  {"MET", -60},            /* Middle European */
  {"MEWT", -60},           /* Middle European Winter */
  {"MEST", -60 tDAYZONE},  /* Middle European...
```

[↑ Back to docs](parsedate_c_docs.md)

### `MST`

```
  {"CDT", 360 tDAYZONE},   /* Central Daylight */
  {"MST", 420},            /* Mountain Standard */
  {"MDT", 420 tDAYZONE},   /* Mountain Daylight *...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Mar`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `May`

```
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Mean`

```
static const struct tzinfo tz[]= {
  {"GMT", 0},              /* Greenwich Mean */
  {"UT",  0},              /* Universal Time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Middle`

```
  {"CET", -60},            /* Central European */
  {"MET", -60},            /* Middle European */
  {"MEWT", -60},           /* Middle European Winte...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Mike`

```
  {"L", 11 * 60},         /* Lima */
  {"M", 12 * 60},         /* Mike */
  {"N",  -1 * 60},         /* November */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Military`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Mon`

```
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
```

[↑ Back to docs](parsedate_c_docs.md)

### `Monday`

```
static const char * const weekday[] =
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Mountain`

```
  {"CDT", 360 tDAYZONE},   /* Central Daylight */
  {"MST", 420},            /* Mountain Standard */
  {"MDT", 420 tDAYZONE},   /* Mountain Daylight *...
```

[↑ Back to docs](parsedate_c_docs.md)

### `make`

```
  if(-1 == secnum)
    secnum = minnum = hournum = 0; /* no time, make it zero */

```

[↑ Back to docs](parsedate_c_docs.md)

### `match`

```
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1123) had their signs wrong. Here we use the correct signs to m...
```

[↑ Back to docs](parsedate_c_docs.md)

### `match_time`

```
/* HH:MM:SS or HH:MM and accept single-digits too */
static bool match_time(const char *date,
                       int *h, int *m, int *s, char **en...
```

[↑ Back to docs](parsedate_c_docs.md)

### `math`

```
          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
       ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `max`

```
  const char *indate = date; /* save the original pointer */
  int part = 0; /* max 6 parts */

```

[↑ Back to docs](parsedate_c_docs.md)

### `maximum`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `mday`

```
static time_t time2epoch(int sec, int min, int hour,
                         int mday, int mon, int year)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `mdaynum`

```
  int monnum = -1;   /* month of the year number, 0-11 */
  int mdaynum = -1; /* day of month, 1 - 31 */
  int hournum = -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `mentioned`

```
             with a plus or minus. This is a time zone indication. 1400 is
             picked since +1300 is frequently used and +1400 is mentioned a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `meridian`

```
  {"Y", -12 * 60},         /* Yankee */
  {"Z", 0},                /* Zulu, zero meridian, a.k.a. UTC */
};
```

[↑ Back to docs](parsedate_c_docs.md)

### `military`

```
     RFC 1123) had their signs wrong. Here we use the correct signs to match
     actual military usage.
   */
```

[↑ Back to docs](parsedate_c_docs.md)

### `min`

```
  char name[5];
  int offset; /* +/- in minutes */
};
```

[↑ Back to docs](parsedate_c_docs.md)

### `minnum`

```
  int hournum = -1;
  int minnum = -1;
  int secnum = -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `minus`

```
             account all sorts of funny time zone diffs) and it is preceded
             with a plus or minus. This is a time zone indication. 1400 is...
```

[↑ Back to docs](parsedate_c_docs.md)

### `minutes`

```
  char name[5];
  int offset; /* +/- in minutes */
};
```

[↑ Back to docs](parsedate_c_docs.md)

### `mktime`

```
 * time2epoch: time stamp to seconds since epoch in GMT time zone. Similar to
 * mktime but for GMT only.
 */
```

[↑ Back to docs](parsedate_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `mon`

```

  commonly used time zone names:

```

[↑ Back to docs](parsedate_c_docs.md)

### `monday`

```
   -1 no day
   0 monday - 6 sunday
*/
```

[↑ Back to docs](parsedate_c_docs.md)

### `monnum`

```
  int wdaynum = -1;  /* day of the week number, 0-6 (mon-sun) */
  int monnum = -1;   /* month of the year number, 0-11 */
  int mdaynum = -1; /* day ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `month`

```
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
```

[↑ Back to docs](parsedate_c_docs.md)

### `month_days_cumulative`

```
{
  static const int month_days_cumulative [12] =
    { 0, 31, 59, 90, 120, 151, 181, 212, 243, 273, 304, 334 };
```

[↑ Back to docs](parsedate_c_docs.md)

### `more`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `must`

```
        if(!found && (tzoff == -1)) {
          /* this just must be a time zone string */
          tzoff = checktz(date, len);
```

[↑ Back to docs](parsedate_c_docs.md)


## N

### `NAME_LEN`

```
/* Wednesday is the longest name this parser knows about */
#define NAME_LEN 12

```

[↑ Back to docs](parsedate_c_docs.md)

### `NZDT`

```
  {"NZST", -720},          /* New Zealand Standard */
  {"NZDT", -720 tDAYZONE}, /* New Zealand Daylight */
  {"IDLE", -720},          /* Internationa...
```

[↑ Back to docs](parsedate_c_docs.md)

### `NZST`

```
  {"NZT", -720},           /* New Zealand */
  {"NZST", -720},          /* New Zealand Standard */
  {"NZDT", -720 tDAYZONE}, /* New Zealand Daylight ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `NZT`

```
  {"GST", -600},           /* Guam Standard, USSR Zone 9 */
  {"NZT", -720},           /* New Zealand */
  {"NZST", -720},          /* New Zealand Sta...
```

[↑ Back to docs](parsedate_c_docs.md)

### `New`

```
  {"GST", -600},           /* Guam Standard, USSR Zone 9 */
  {"NZT", -720},           /* New Zealand */
  {"NZST", -720},          /* New Zealand Sta...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Next`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Nome`

```
  {"AHST", 600},           /* Alaska-Hawaii Standard */
  {"NT",  660},            /* Nome */
  {"IDLW", 720},           /* International Date Line We...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Nov`

```

  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
```

[↑ Back to docs](parsedate_c_docs.md)

### `November`

```
  {"M", 12 * 60},         /* Mike */
  {"N",  -1 * 60},         /* November */
  {"O",  -2 * 60},         /* Oscar */
```

[↑ Back to docs](parsedate_c_docs.md)

### `name`

```

  we support dates without week day name:

```

[↑ Back to docs](parsedate_c_docs.md)

### `names`

```

  commonly used time zone names:

```

[↑ Back to docs](parsedate_c_docs.md)

### `need`

```
          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
       ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `not`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `noted`

```
  {"IDLE", -720},          /* International Date Line East */
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1...
```

[↑ Back to docs](parsedate_c_docs.md)

### `now`

```
/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `num`

```

  compact numerical date strings:

```

[↑ Back to docs](parsedate_c_docs.md)

### `number`

```

/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */
```

[↑ Back to docs](parsedate_c_docs.md)

### `numbers`

```
  if(yearnum < 1970) {
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
```

[↑ Back to docs](parsedate_c_docs.md)

### `numerical`

```

  compact numerical date strings:

```

[↑ Back to docs](parsedate_c_docs.md)


## O

### `Oct`

```
{ "Jan", "Feb", "Mar", "Apr", "May", "Jun",
  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" };
#endif
```

[↑ Back to docs](parsedate_c_docs.md)

### `Oscar`

```
  {"N",  -1 * 60},         /* November */
  {"O",  -2 * 60},         /* Oscar */
  {"P",  -3 * 60},         /* Papa */
```

[↑ Back to docs](parsedate_c_docs.md)

### `observer`

```
  {"I",  9 * 60},         /* India */
  /* "J", Juliet is not used as a timezone, to indicate the observer's local
     time */
```

[↑ Back to docs](parsedate_c_docs.md)

### `obsoleted`

```
  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
  Sun Nov  6 08:49:3...
```

[↑ Back to docs](parsedate_c_docs.md)

### `offset`

```
  char name[5];
  int offset; /* +/- in minutes */
};
```

[↑ Back to docs](parsedate_c_docs.md)

### `offsets`

```
             anyone has a more authoritative source for the exact maximum time
             zone offsets, please speak up! */
          found = TRUE;
```

[↑ Back to docs](parsedate_c_docs.md)

### `often`

```

  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `old`

```
/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
#define tDAYZONE -60       /* offset for d...
```

[↑ Back to docs](parsedate_c_docs.md)

### `old_errno`

```
        int error;
        int old_errno;

```

[↑ Back to docs](parsedate_c_docs.md)

### `one`

```

  without the time zone:

```

[↑ Back to docs](parsedate_c_docs.md)

### `oneortwodigit`

```
   digit. */
static int oneortwodigit(const char *date, const char **endp)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `only`

```

  commonly used time zone names:

```

[↑ Back to docs](parsedate_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `order`

```

  weird order:

```

[↑ Back to docs](parsedate_c_docs.md)

### `original`

```
  enum assume dignext = DATE_MDAY;
  const char *indate = date; /* save the original pointer */
  int part = 0; /* max 6 parts */
```

[↑ Back to docs](parsedate_c_docs.md)

### `out`

```

  we support dates without week day name:

```

[↑ Back to docs](parsedate_c_docs.md)

### `output`

```

static int parsedate(const char *date, time_t *output);

```

[↑ Back to docs](parsedate_c_docs.md)

### `overflow`

```
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low e...
```

[↑ Back to docs](parsedate_c_docs.md)


## P

### `PARSEDATE_FAIL`

```
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
```

[↑ Back to docs](parsedate_c_docs.md)

### `PARSEDATE_LATER`

```
 * PARSEDATE_FAIL   - failed to convert
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low e...
```

[↑ Back to docs](parsedate_c_docs.md)

### `PARSEDATE_OK`

```
 *
 * PARSEDATE_OK     - a fine conversion
 * PARSEDATE_FAIL   - failed to convert
```

[↑ Back to docs](parsedate_c_docs.md)

### `PARSEDATE_SOONER`

```
 * PARSEDATE_LATER  - time overflow at the far end of time_t
 * PARSEDATE_SOONER - time underflow at the low end of time_t
 */
```

[↑ Back to docs](parsedate_c_docs.md)

### `PDT`

```
  {"PST", 480},            /* Pacific Standard */
  {"PDT", 480 tDAYZONE},   /* Pacific Daylight */
  {"YST", 540},            /* Yukon Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `PST`

```
  {"MDT", 420 tDAYZONE},   /* Mountain Daylight */
  {"PST", 480},            /* Pacific Standard */
  {"PDT", 480 tDAYZONE},   /* Pacific Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Pacific`

```
  {"MDT", 420 tDAYZONE},   /* Mountain Daylight */
  {"PST", 480},            /* Pacific Standard */
  {"PDT", 480 tDAYZONE},   /* Pacific Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Papa`

```
  {"O",  -2 * 60},         /* Oscar */
  {"P",  -3 * 60},         /* Papa */
  {"Q",  -4 * 60},         /* Quebec */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Proposal`

```
             picked since +1300 is frequently used and +1400 is mentioned as
             an edge number in the document "ISO C 200X Proposal: Timezon...
```

[↑ Back to docs](parsedate_c_docs.md)

### `parsed`

```
#include "warnless.h"
#include "parsedate.h"

```

[↑ Back to docs](parsedate_c_docs.md)

### `parsedate`

```
#include "warnless.h"
#include "parsedate.h"

```

[↑ Back to docs](parsedate_c_docs.md)

### `parser`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `parts`

```
  const char *indate = date; /* save the original pointer */
  int part = 0; /* max 6 parts */

```

[↑ Back to docs](parsedate_c_docs.md)

### `past`

```
  int rc = parsedate(p, &parsed);
  (void)now; /* legacy argument from the past that we ignore */

```

[↑ Back to docs](parsedate_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](parsedate_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](parsedate_c_docs.md)

### `picked`

```
             with a plus or minus. This is a time zone indication. 1400 is
             picked since +1300 is frequently used and +1400 is mentioned a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `please`

```
             anyone has a more authoritative source for the exact maximum time
             zone offsets, please speak up! */
          found = TRUE;
```

[↑ Back to docs](parsedate_c_docs.md)

### `plus`

```
             account all sorts of funny time zone diffs) and it is preceded
             with a plus or minus. This is a time zone indication. 1400 is...
```

[↑ Back to docs](parsedate_c_docs.md)

### `point`

```
/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `pointed`

```
  if(tm)
    *store = *tm; /* copy the pointed struct to the local copy */
#endif
```

[↑ Back to docs](parsedate_c_docs.md)

### `pointer`

```
/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `portability`

```
/*
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
```

[↑ Back to docs](parsedate_c_docs.md)

### `positive`

```
  if(yearnum < 1970) {
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
```

[↑ Back to docs](parsedate_c_docs.md)

### `preceded`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `prefix`

```

          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
```

[↑ Back to docs](parsedate_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)


## Q

### `Quebec`

```
  {"P",  -3 * 60},         /* Papa */
  {"Q",  -4 * 60},         /* Quebec */
  {"R",  -5 * 60},         /* Romeo */
```

[↑ Back to docs](parsedate_c_docs.md)


## R

### `RFC`

```

  RFC 2616 3.3.1

```

[↑ Back to docs](parsedate_c_docs.md)

### `RFC822`

```

  time zones specified using RFC822 style:

```

[↑ Back to docs](parsedate_c_docs.md)

### `Returns`

```
 *
 * Returns:
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Romeo`

```
  {"Q",  -4 * 60},         /* Quebec */
  {"R",  -5 * 60},         /* Romeo */
  {"S",  -6 * 60},         /* Sierra */
```

[↑ Back to docs](parsedate_c_docs.md)

### `ray`

```
  {"W", -10 * 60},         /* Whiskey */
  {"X", -11 * 60},         /* X-ray */
  {"Y", -12 * 60},         /* Yankee */
```

[↑ Back to docs](parsedate_c_docs.md)

### `real`

```
  }
  return -1; /* return the offset or -1, no real offset is -1 */
}
```

[↑ Back to docs](parsedate_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `replacement`

```
/*
 * Curl_gmtime() is a gmtime() replacement for portability. Do not use the
 * gmtime_r() or gmtime() functions anywhere else but here.
```

[↑ Back to docs](parsedate_c_docs.md)

### `return`

```

/* returns:
   -1 no day
```

[↑ Back to docs](parsedate_c_docs.md)

### `returning`

```
    if(parsed == -1)
      /* avoid returning -1 for a working scenario */
      parsed++;
```

[↑ Back to docs](parsedate_c_docs.md)

### `returns`

```

/* returns:
   -1 no day
```

[↑ Back to docs](parsedate_c_docs.md)

### `reversed`

```
          /* the + and - prefix indicates the local time compared to GMT,
             this we need their reversed math to get what we want */
       ...
```

[↑ Back to docs](parsedate_c_docs.md)


## S

### `SIZEOF_TIME_T`

```

#if (SIZEOF_TIME_T < 5)

```

[↑ Back to docs](parsedate_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Sat`

```
  Sun, 12 Sep 2004 15:05:58 -0700
  Sat, 11 Sep 2004 21:32:11 +0200

```

[↑ Back to docs](parsedate_c_docs.md)

### `Saturday`

```
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };

```

[↑ Back to docs](parsedate_c_docs.md)

### `Sep`

```

  Sun, 12 Sep 2004 15:05:58 -0700
  Sat, 11 Sep 2004 21:32:11 +0200
```

[↑ Back to docs](parsedate_c_docs.md)

### `Sierra`

```
  {"R",  -5 * 60},         /* Romeo */
  {"S",  -6 * 60},         /* Sierra */
  {"T",  -7 * 60},         /* Tango */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Similar`

```
/*
 * time2epoch: time stamp to seconds since epoch in GMT time zone. Similar to
 * mktime but for GMT only.
```

[↑ Back to docs](parsedate_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Standard`

```
  {"WAT", 60},             /* West Africa */
  {"AST", 240},            /* Atlantic Standard */
  {"ADT", 240 tDAYZONE},   /* Atlantic Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](parsedate_c_docs.md)

### `Summer`

```
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summer */
  {"WAT", 60},             /* West Africa */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Sun`

```

  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
```

[↑ Back to docs](parsedate_c_docs.md)

### `Sunday`

```
  Sun, 06 Nov 1994 08:49:37 GMT  ; RFC 822, updated by RFC 1123
  Sunday, 06-Nov-94 08:49:37 GMT ; RFC 850, obsoleted by RFC 1036
  Sun Nov  6 08:49:3...
```

[↑ Back to docs](parsedate_c_docs.md)

### `safe`

```
#ifdef HAVE_GMTIME_R
  /* thread-safe version */
  tm = (struct tm *)gmtime_r(&intime, store);
```

[↑ Back to docs](parsedate_c_docs.md)

### `save`

```
  enum assume dignext = DATE_MDAY;
  const char *indate = date; /* save the original pointer */
  int part = 0; /* max 6 parts */
```

[↑ Back to docs](parsedate_c_docs.md)

### `savings`

```
   by the old getdate parser. */
#define tDAYZONE -60       /* offset for daylight savings time */
static const struct tzinfo tz[]= {
```

[↑ Back to docs](parsedate_c_docs.md)

### `scenario`

```
    if(parsed == -1)
      /* avoid returning -1 for a working scenario */
      parsed++;
```

[↑ Back to docs](parsedate_c_docs.md)

### `sec`

```
    if((ilen == len) &&
       strncasecompare(check, what[0], len))
      return i;
```

[↑ Back to docs](parsedate_c_docs.md)

### `secnum`

```
  int minnum = -1;
  int secnum = -1;
  int yearnum = -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `seconds`

```
/* return the time zone offset between GMT and the input one, in number
   of seconds or -1 if the timezone was not found/legal */

```

[↑ Back to docs](parsedate_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `separators`

```

  unusual separators:

```

[↑ Back to docs](parsedate_c_docs.md)

### `short`

```
  else
    return -1; /* too short */
  for(i = 0; i<7; i++) {
```

[↑ Back to docs](parsedate_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `signed`

```
{
  unsigned int i;
  const struct tzinfo *what = tz;
```

[↑ Back to docs](parsedate_c_docs.md)

### `signs`

```
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1123) had their signs wrong. Here we use the correct signs to m...
```

[↑ Back to docs](parsedate_c_docs.md)

### `since`

```
/*
 * time2epoch: time stamp to seconds since epoch in GMT time zone. Similar to
 * mktime but for GMT only.
```

[↑ Back to docs](parsedate_c_docs.md)

### `single`

```

/* Returns the value of a single-digit or two-digit decimal number, return
   then pointer to after the number. The 'date' pointer is known to point ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `size_t`

```

static int checkday(const char *check, size_t len)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `sizeof`

```

  for(i = 0; i< sizeof(tz)/sizeof(tz[0]); i++) {
    size_t ilen = strlen(what->name);
```

[↑ Back to docs](parsedate_c_docs.md)

### `skip`

```

static void skip(const char **date)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `sometimes`

```

  /* time2epoch() returns a time_t. time_t is often 32 bits, sometimes even on
     architectures that feature a 64 bits 'long' but ultimately time_t...
```

[↑ Back to docs](parsedate_c_docs.md)

### `sorts`

```
          /* four digits and a value less than or equal to 1400 (to take into
             account all sorts of funny time zone diffs) and it is prece...
```

[↑ Back to docs](parsedate_c_docs.md)

### `source`

```
             Functions" at http://david.tribble.com/text/c0xtimezone.html If
             anyone has a more authoritative source for the exact maximum...
```

[↑ Back to docs](parsedate_c_docs.md)

### `speak`

```
             anyone has a more authoritative source for the exact maximum time
             zone offsets, please speak up! */
          found = TRUE;
```

[↑ Back to docs](parsedate_c_docs.md)

### `specified`

```

  time zones specified using RFC822 style:

```

[↑ Back to docs](parsedate_c_docs.md)

### `stamp`

```
/*
 * time2epoch: time stamp to seconds since epoch in GMT time zone. Similar to
 * mktime but for GMT only.
```

[↑ Back to docs](parsedate_c_docs.md)

### `static`

```

static int parsedate(const char *date, time_t *output);

```

[↑ Back to docs](parsedate_c_docs.md)

### `store`

```

CURLcode Curl_gmtime(time_t intime, struct tm *store)
{
```

[↑ Back to docs](parsedate_c_docs.md)

### `strcase`

```
#include <curl/curl.h>
#include "strcase.h"
#include "warnless.h"
```

[↑ Back to docs](parsedate_c_docs.md)

### `string`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `strings`

```

  compact numerical date strings:

```

[↑ Back to docs](parsedate_c_docs.md)

### `strlen`

```
  for(i = 0; i<7; i++) {
    size_t ilen = strlen(what[0]);
    if((ilen == len) &&
```

[↑ Back to docs](parsedate_c_docs.md)

### `strncasecompare`

```
    if((ilen == len) &&
       strncasecompare(check, what[0], len))
      return i;
```

[↑ Back to docs](parsedate_c_docs.md)

### `strtol`

```
        errno = 0;
        lval = strtol(date, &end, 10);
        error = errno;
```

[↑ Back to docs](parsedate_c_docs.md)

### `struct`

```

struct tzinfo {
  char name[5];
```

[↑ Back to docs](parsedate_c_docs.md)

### `style`

```

  time zones specified using RFC822 style:

```

[↑ Back to docs](parsedate_c_docs.md)

### `summary`

```
/*
  A brief summary of the date string formats this parser groks:

```

[↑ Back to docs](parsedate_c_docs.md)

### `sun`

```
   -1 no day
   0 monday - 6 sunday
*/
```

[↑ Back to docs](parsedate_c_docs.md)

### `sunday`

```
   -1 no day
   0 monday - 6 sunday
*/
```

[↑ Back to docs](parsedate_c_docs.md)

### `support`

```

  we support dates without week day name:

```

[↑ Back to docs](parsedate_c_docs.md)

### `supported`

```

/* Here's a bunch of frequently used time zone names. These were supported
   by the old getdate parser. */
```

[↑ Back to docs](parsedate_c_docs.md)

### `switch`

```

  switch(rc) {
  case PARSEDATE_OK:
```

[↑ Back to docs](parsedate_c_docs.md)


## T

### `TIME_T_MAX`

```
  if(yearnum > 2105) {
    *output = TIME_T_MAX;
    return PARSEDATE_LATER;
```

[↑ Back to docs](parsedate_c_docs.md)

### `TIME_T_MIN`

```
    /* only positive numbers cannot return earlier */
    *output = TIME_T_MIN;
    return PARSEDATE_SOONER;
```

[↑ Back to docs](parsedate_c_docs.md)

### `TRUE`

```
  *endp = (char *)p;
  return TRUE;
}
```

[↑ Back to docs](parsedate_c_docs.md)

### `Tango`

```
  {"S",  -6 * 60},         /* Sierra */
  {"T",  -7 * 60},         /* Tango */
  {"U",  -8 * 60},         /* Uniform */
```

[↑ Back to docs](parsedate_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `These`

```
  !defined(CURL_DISABLE_FILE)
/* These names are also used by FTP and FILE code */
const char * const Curl_wkday[] =
```

[↑ Back to docs](parsedate_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `Thu`

```
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
```

[↑ Back to docs](parsedate_c_docs.md)

### `Thursday`

```
static const char * const weekday[] =
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `Time`

```
  {"GMT", 0},              /* Greenwich Mean */
  {"UT",  0},              /* Universal Time */
  {"UTC", 0},              /* Universal (Coordinated) ...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Timezone`

```
             picked since +1300 is frequently used and +1400 is mentioned as
             an edge number in the document "ISO C 200X Proposal: Timezon...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Tue`

```
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
```

[↑ Back to docs](parsedate_c_docs.md)

### `Tuesday`

```
static const char * const weekday[] =
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `take`

```
           ((date[-1] == '+' || date[-1] == '-'))) {
          /* four digits and a value less than or equal to 1400 (to take into
             accoun...
```

[↑ Back to docs](parsedate_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](parsedate_c_docs.md)

### `text`

```
             an edge number in the document "ISO C 200X Proposal: Timezone
             Functions" at http://david.tribble.com/text/c0xtimezone.html I...
```

[↑ Back to docs](parsedate_c_docs.md)

### `than`

```
  const struct tzinfo *what = tz;
  if(len > 4) /* longer than any valid timezone */
    return -1;
```

[↑ Back to docs](parsedate_c_docs.md)

### `that`

```
{
  /* skip everything that are not letters or digits */
  while(**date && !ISALNUM(**date))
```

[↑ Back to docs](parsedate_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](parsedate_c_docs.md)

### `their`

```
  /* Next up: Military timezone names. RFC822 allowed these, but (as noted in
     RFC 1123) had their signs wrong. Here we use the correct signs to m...
```

[↑ Back to docs](parsedate_c_docs.md)


## U

### `UNREACHABLE`

```
  }
  /* UNREACHABLE */
}
```

[↑ Back to docs](parsedate_c_docs.md)

### `USSR`

```
  {"FST", -60 tDAYZONE},   /* French Summer */
  {"EET", -120},           /* Eastern Europe, USSR Zone 1 */
  {"WAST", -420},          /* West Austral...
```

[↑ Back to docs](parsedate_c_docs.md)

### `UTC`

```
  {"UT",  0},              /* Universal Time */
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western Europea...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Uniform`

```
  {"T",  -7 * 60},         /* Tango */
  {"U",  -8 * 60},         /* Uniform */
  {"V",  -9 * 60},         /* Victor */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Universal`

```
  {"GMT", 0},              /* Greenwich Mean */
  {"UT",  0},              /* Universal Time */
  {"UTC", 0},              /* Universal (Coordinated) ...
```

[↑ Back to docs](parsedate_c_docs.md)


## V

### `Victor`

```
  {"U",  -8 * 60},         /* Uniform */
  {"V",  -9 * 60},         /* Victor */
  {"W", -10 * 60},         /* Whiskey */
```

[↑ Back to docs](parsedate_c_docs.md)


## W

### `WADT`

```
  {"WAST", -420},          /* West Australian Standard */
  {"WADT", -420 tDAYZONE}, /* West Australian Daylight */
  {"CCT", -480},           /* Chin...
```

[↑ Back to docs](parsedate_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](parsedate_c_docs.md)

### `WAST`

```
  {"EET", -120},           /* Eastern Europe, USSR Zone 1 */
  {"WAST", -420},          /* West Australian Standard */
  {"WADT", -420 tDAYZONE}, /* W...
```

[↑ Back to docs](parsedate_c_docs.md)

### `WAT`

```
  {"BST", 0 tDAYZONE},     /* British Summer */
  {"WAT", 60},             /* West Africa */
  {"AST", 240},            /* Atlantic Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `WET`

```
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summe...
```

[↑ Back to docs](parsedate_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](parsedate_c_docs.md)

### `Wed`

```
const char * const Curl_wkday[] =
{"Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"};
const char * const Curl_month[]=
```

[↑ Back to docs](parsedate_c_docs.md)

### `Wednesday`

```
static const char * const weekday[] =
{ "Monday", "Tuesday", "Wednesday", "Thursday",
  "Friday", "Saturday", "Sunday" };
```

[↑ Back to docs](parsedate_c_docs.md)

### `West`

```
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summe...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Western`

```
  {"UTC", 0},              /* Universal (Coordinated) */
  {"WET", 0},              /* Western European */
  {"BST", 0 tDAYZONE},     /* British Summe...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Whiskey`

```
  {"V",  -9 * 60},         /* Victor */
  {"W", -10 * 60},         /* Whiskey */
  {"X", -11 * 60},         /* X-ray */
```

[↑ Back to docs](parsedate_c_docs.md)

### `Winter`

```
  {"MET", -60},            /* Middle European */
  {"MEWT", -60},           /* Middle European Winter */
  {"MEST", -60 tDAYZONE},  /* Middle European...
```

[↑ Back to docs](parsedate_c_docs.md)


## Y

### `YDT`

```
  {"YST", 540},            /* Yukon Standard */
  {"YDT", 540 tDAYZONE},   /* Yukon Daylight */
  {"HST", 600},            /* Hawaii Standard */
```

[↑ Back to docs](parsedate_c_docs.md)

### `YST`

```
  {"PDT", 480 tDAYZONE},   /* Pacific Daylight */
  {"YST", 540},            /* Yukon Standard */
  {"YDT", 540 tDAYZONE},   /* Yukon Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)

### `YYYYMMDD`

```
           (mdaynum == -1)) {
          /* 8 digits, no year, month or day yet. This is YYYYMMDD */
          found = TRUE;
```

[↑ Back to docs](parsedate_c_docs.md)

### `Yankee`

```
  {"X", -11 * 60},         /* X-ray */
  {"Y", -12 * 60},         /* Yankee */
  {"Z", 0},                /* Zulu, zero meridian, a.k.a. UTC */
```

[↑ Back to docs](parsedate_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](parsedate_c_docs.md)

### `Yukon`

```
  {"PDT", 480 tDAYZONE},   /* Pacific Daylight */
  {"YST", 540},            /* Yukon Standard */
  {"YDT", 540 tDAYZONE},   /* Yukon Daylight */
```

[↑ Back to docs](parsedate_c_docs.md)


## Z

### `Zealand`

```
  {"GST", -600},           /* Guam Standard, USSR Zone 9 */
  {"NZT", -720},           /* New Zealand */
  {"NZST", -720},          /* New Zealand Sta...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Zone`

```
  {"FST", -60 tDAYZONE},   /* French Summer */
  {"EET", -120},           /* Eastern Europe, USSR Zone 1 */
  {"WAST", -420},          /* West Austral...
```

[↑ Back to docs](parsedate_c_docs.md)

### `Zulu`

```
  {"Y", -12 * 60},         /* Yankee */
  {"Z", 0},                /* Zulu, zero meridian, a.k.a. UTC */
};
```

[↑ Back to docs](parsedate_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
