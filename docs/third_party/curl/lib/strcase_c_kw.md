# Keywords Index: strcase.c

**Source:** `third_party/curl/lib/strcase.c`
**Total Keywords:** 205

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strcase_c_docs.md)

### `ASCII`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `altered`

```
/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
char Curl_raw_toupper(char in)
```

[↑ Back to docs](strcase_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `any`

```
 * strings may overlap. No more than n characters of the string are copied
 * (including any NUL) and the destination string will NOT be
 * NUL-termin...
```

[↑ Back to docs](strcase_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `arguments`

```
/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strcase_c_docs.md)

### `because`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)

### `behavior`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)

### `blog`

```
 * to be locale independent and only compare strings we know are safe for
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ f...
```

[↑ Back to docs](strcase_c_docs.md)

### `bool`

```
 */
bool Curl_safecmp(char *a, char *b)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `both`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `break`

```
      if(!a[i] || !b[i])
        break;
      i++;
```

[↑ Back to docs](strcase_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `Compare`

```

/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
```

[↑ Back to docs](strcase_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_raw_tolower`

```
   altered by the current locale. */
char Curl_raw_tolower(char in)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_raw_toupper`

```
   altered by the current locale. */
char Curl_raw_toupper(char in)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_safecmp`

```
 */
bool Curl_safecmp(char *a, char *b)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_strntolower`

```
 */
void Curl_strntolower(char *dest, const char *src, size_t n)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_strntoupper`

```
 */
void Curl_strntoupper(char *dest, const char *src, size_t n)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `Curl_timestrcmp`

```
/*
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the ...
```

[↑ Back to docs](strcase_c_docs.md)

### `can`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)

### `care`

```

/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
```

[↑ Back to docs](strcase_c_docs.md)

### `case`

```

#include "strcase.h"

```

[↑ Back to docs](strcase_c_docs.md)

### `casecompare`

```

static int casecompare(const char *first, const char *second)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `char`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `character`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)

### `characters`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `compare`

```
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe fo...
```

[↑ Back to docs](strcase_c_docs.md)

### `consistent`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)

### `const`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `contents`

```
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the con...
```

[↑ Back to docs](strcase_c_docs.md)

### `copied`

```
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
 * (inclu...
```

[↑ Back to docs](strcase_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strcase_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](strcase_c_docs.md)

### `curl_strequal`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `curl_strnequal`

```
/* --- public function --- */
int curl_strnequal(const char *first, const char *second, size_t max)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `current`

```
/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
char Curl_raw_toupper(char in)
```

[↑ Back to docs](strcase_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `dest`

```
}
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
```

[↑ Back to docs](strcase_c_docs.md)

### `destination`

```
 * strings may overlap. No more than n characters of the string are copied
 * (including any NUL) and the destination string will NOT be
 * NUL-termin...
```

[↑ Back to docs](strcase_c_docs.md)

### `different`

```
  }
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for o...
```

[↑ Back to docs](strcase_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strcase_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `doing`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `else`

```
  }
  else
    return a || b;
```

[↑ Back to docs](strcase_c_docs.md)

### `equal`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `even`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `exactly`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `explanations`

```
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ for
 * further explanations as to why this function is necessary.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strcase_c_docs.md)


## F

### `far`

```
  if(0 == max)
    return 1; /* they are equal this far */

```

[↑ Back to docs](strcase_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `first`

```

static int casecompare(const char *first, const char *second)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `for`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `from`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `function`

```
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ for
 * further explanations as to why this function is necessary.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `further`

```
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ for
 * further explanations as to why this function is necessary.
 */
```

[↑ Back to docs](strcase_c_docs.md)


## G

### `get`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `here`

```
  }
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for o...
```

[↑ Back to docs](strcase_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strcase_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `identical`

```
/*
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the ...
```

[↑ Back to docs](strcase_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](strcase_c_docs.md)

### `including`

```
 * strings may overlap. No more than n characters of the string are copied
 * (including any NUL) and the destination string will NOT be
 * NUL-termin...
```

[↑ Back to docs](strcase_c_docs.md)

### `independent`

```
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe fo...
```

[↑ Back to docs](strcase_c_docs.md)

### `insensitive`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `int`

```

static int casecompare(const char *first, const char *second)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `its`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)


## J

### `just`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `know`

```
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe fo...
```

[↑ Back to docs](strcase_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `length`

```
  }
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for o...
```

[↑ Back to docs](strcase_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `limit`

```
 * (including any NUL) and the destination string will NOT be
 * NUL-terminated if that limit is reached.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `locale`

```
/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
char Curl_raw_toupper(char in)
```

[↑ Back to docs](strcase_c_docs.md)

### `loop`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)

### `lower`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `lowercase`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)


## M

### `Mapping`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `match`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)

### `max`

```

static int ncasecompare(const char *first, const char *second, size_t max)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `meant`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `more`

```
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
 * (inclu...
```

[↑ Back to docs](strcase_c_docs.md)


## N

### `NOT`

```
 * strings may overlap. No more than n characters of the string are copied
 * (including any NUL) and the destination string will NOT be
 * NUL-termin...
```

[↑ Back to docs](strcase_c_docs.md)

### `NUL`

```

  /* if both pointers are NULL then treat them as equal */
  return (NULL == first && NULL == second);
```

[↑ Back to docs](strcase_c_docs.md)

### `NULL`

```

  /* if both pointers are NULL then treat them as equal */
  return (NULL == first && NULL == second);
```

[↑ Back to docs](strcase_c_docs.md)

### `Note`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `ncasecompare`

```

static int ncasecompare(const char *first, const char *second, size_t max)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `necessary`

```
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ for
 * further explanations as to why this function is necessary.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `ness`

```
     for the other. Note that the characters may not be exactly the same even
     if they match, we only want to compare zero-ness. */
  return !*fir...
```

[↑ Back to docs](strcase_c_docs.md)

### `non`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)

### `not`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)

### `null`

```
/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
 */
```

[↑ Back to docs](strcase_c_docs.md)


## O

### `of`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `one`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)

### `only`

```
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe fo...
```

[↑ Back to docs](strcase_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `other`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `out`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)

### `overlap`

```
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
 * (inclu...
```

[↑ Back to docs](strcase_c_docs.md)


## P

### `Portable`

```

/* Portable, consistent toupper. Do not use toupper() because its behavior is
   altered by the current locale. */
```

[↑ Back to docs](strcase_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](strcase_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strcase_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strcase_c_docs.md)

### `plain`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `point`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `pointers`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `possible`

```

/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
```

[↑ Back to docs](strcase_c_docs.md)

### `public`

```

/* --- public function --- */
int curl_strequal(const char *first, const char *second)
```

[↑ Back to docs](strcase_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)


## R

### `Return`

```
/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `raw`

```
   altered by the current locale. */
char Curl_raw_toupper(char in)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `reached`

```
 * (including any NUL) and the destination string will NOT be
 * NUL-terminated if that limit is reached.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `return`

```
{
  return (char)touppermap[(unsigned char) in];
}
```

[↑ Back to docs](strcase_c_docs.md)

### `returns`

```
/*
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the ...
```

[↑ Back to docs](strcase_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `See`

```
 * to be locale independent and only compare strings we know are safe for
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ f...
```

[↑ Back to docs](strcase_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strcase_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `safe`

```
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe fo...
```

[↑ Back to docs](strcase_c_docs.md)

### `same`

```
  }
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for o...
```

[↑ Back to docs](strcase_c_docs.md)

### `second`

```

static int casecompare(const char *first, const char *second)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `sensitive`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `shortest`

```
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the con...
```

[↑ Back to docs](strcase_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `size_t`

```

static int ncasecompare(const char *first, const char *second, size_t max)
{
```

[↑ Back to docs](strcase_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `something`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `soon`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)

### `spends`

```
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the con...
```

[↑ Back to docs](strcase_c_docs.md)

### `src`

```
}
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
```

[↑ Back to docs](strcase_c_docs.md)

### `static`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](strcase_c_docs.md)

### `strcasecmp`

```
 * to be locale independent and only compare strings we know are safe for
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ f...
```

[↑ Back to docs](strcase_c_docs.md)

### `strcmp`

```
  if(a && b)
    return !strcmp(a, b);
  return !a && !b;
```

[↑ Back to docs](strcase_c_docs.md)

### `string`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)

### `strings`

```
/*
 * curl_strequal() is for doing "raw" case insensitive strings. This is meant
 * to be locale independent and only compare strings we know are safe...
```

[↑ Back to docs](strcase_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `table`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `taking`

```

/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
```

[↑ Back to docs](strcase_c_docs.md)

### `terminated`

```
 * (including any NUL) and the destination string will NOT be
 * NUL-terminated if that limit is reached.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `test`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)

### `than`

```
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
 * (inclu...
```

[↑ Back to docs](strcase_c_docs.md)

### `that`

```
     We can just test if the "current" character is non-zero for one and zero
     for the other. Note that the characters may not be exactly the same...
```

[↑ Back to docs](strcase_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `them`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `then`

```
  if(first && second)
    /* both pointers point to something then compare them */
    return casecompare(first, second);
```

[↑ Back to docs](strcase_c_docs.md)

### `they`

```
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
      /* get out of the loop as soon as they do not match */
      return 0;
```

[↑ Back to docs](strcase_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)

### `time`

```
/*
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the ...
```

[↑ Back to docs](strcase_c_docs.md)

### `tolower`

```
/* Mapping table to go from uppercase to lowercase for plain ASCII.*/
static const unsigned char tolowermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `tolowermap`

```
/* Mapping table to go from uppercase to lowercase for plain ASCII.*/
static const unsigned char tolowermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `toupper`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `touppermap`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `treat`

```

  /* if both pointers are NULL then treat them as equal */
  return (NULL == first && NULL == second);
```

[↑ Back to docs](strcase_c_docs.md)

### `true`

```
/* Compare case-sensitive NUL-terminated strings, taking care of possible
 * null pointers. Return true if arguments match.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `turkish`

```
 * to be locale independent and only compare strings we know are safe for
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ f...
```

[↑ Back to docs](strcase_c_docs.md)

### `two`

```
/*
 * Curl_timestrcmp() returns 0 if the two strings are identical. The time this
 * function spends is a function of the shortest string, not of the ...
```

[↑ Back to docs](strcase_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strcase_c_docs.md)

### `unsigned`

```
/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...
```

[↑ Back to docs](strcase_c_docs.md)

### `upper`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `uppercase`

```

/* Mapping table to go from lowercase to uppercase for plain ASCII.*/
static const unsigned char touppermap[256] = {
```

[↑ Back to docs](strcase_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)


## V

### `version`

```
}
/* Copy an upper case version of the string from src to dest. The
 * strings may overlap. No more than n characters of the string are copied
```

[↑ Back to docs](strcase_c_docs.md)

### `void`

```
 */
void Curl_strntoupper(char *dest, const char *src, size_t n)
{
```

[↑ Back to docs](strcase_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strcase_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strcase_c_docs.md)

### `want`

```
     for the other. Note that the characters may not be exactly the same even
     if they match, we only want to compare zero-ness. */
  return !*fir...
```

[↑ Back to docs](strcase_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strcase_c_docs.md)

### `while`

```
{
  while(*first && *second) {
    if(Curl_raw_toupper(*first) != Curl_raw_toupper(*second))
```

[↑ Back to docs](strcase_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strcase_c_docs.md)

### `why`

```
 * this. See https://daniel.haxx.se/blog/2008/10/15/strcasecmp-in-turkish/ for
 * further explanations as to why this function is necessary.
 */
```

[↑ Back to docs](strcase_c_docs.md)

### `will`

```
 * strings may overlap. No more than n characters of the string are copied
 * (including any NUL) and the destination string will NOT be
 * NUL-termin...
```

[↑ Back to docs](strcase_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strcase_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strcase_c_docs.md)


## Z

### `zero`

```
  /* If we are here either the strings are the same or the length is different.
     We can just test if the "current" character is non-zero for one a...
```

[↑ Back to docs](strcase_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
