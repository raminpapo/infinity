# Keywords Index: tool_vms.c

**Source:** `third_party/curl/src/tool_vms.c`
**Total Keywords:** 284

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `ARGV_PARSE_STYLE`

```
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_STYLE", 1 },
  /* Preserve case for filenames on ODS5 di...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Array`

```

/* Array of DECC$* feature names and their desired values. */
static const struct decc_feat_t decc_feat_array[] = {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `actual`

```
 *
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `after`

```

  /* The Posix exit mode is only available after VMS 7.0 */
#if __CRTL_VER >= 70000000
```

[↑ Back to docs](tool_vms_c_docs.md)

### `alignment`

```

/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `all`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `attributes`

```
/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `because`

```
 *
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `both`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `CURL_LAST`

```

  if(code > CURL_LAST) {   /* If CURL_LAST exceeded then */
    vms_code = CURL_LAST;  /* curlmsg.h is out of sync.  */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Collect`

```
    if(feat_index >= 0) {
      /* Valid item. Collect its properties. */
      feat_value = decc$feature_get_value(feat_index, 1);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Curl`

```
 *
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
```

[↑ Back to docs](tool_vms_c_docs.md)

### `called`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `can`

```
 *
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `case`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `char`

```
{
  char *shell;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `characters`

```
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `checked`

```

  /* Have we checked the shell yet? */
  if(vms_shell >= 0)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `code`

```
 *
 * When running under the DCL shell, then the VMS encoded codes and decc$exit()
 * is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `codes`

```
 *
 * When running under the DCL shell, then the VMS encoded codes and decc$exit()
 * is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `collection`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)

### `command`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `compile`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `compiler`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `const`

```
/* Array of DECC$* feature names and their desired values. */
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case wi...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `correctly`

```
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
 * th...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `corresponding`

```
 * RTL features without using the DECC$* logical name method, nor
 * requiring the user to define the corresponding logical names.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `curlmsg`

```

#include "curlmsg_vms.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_vms_c_docs.md)

### `curlmsg_vms`

```

#include "curlmsg_vms.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_vms_c_docs.md)

### `curlx`

```
#define ENABLE_CURLX_PRINTF
#include "curlx.h"

```

[↑ Back to docs](tool_vms_c_docs.md)


## D

### `DCL`

```

/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
```

[↑ Back to docs](tool_vms_c_docs.md)

### `DECC`

```

#if defined(__DECC) && !defined(__VAX) && \
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `decc`

```

void decc$__posix_exit(int __status);
void decc$exit(int __status);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `decc_feat_array`

```
/* Array of DECC$* feature names and their desired values. */
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case wi...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `decc_feat_t`

```
/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
  char *name;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `decc_init`

```
 *
 * decc_init()
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `decc_init_done`

```
/* Flag to sense if decc_init() was called. */
static int decc_init_done = -1;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `define`

```

#if defined(__DECC) && !defined(__VAX) && \
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `defined`

```

#if defined(__DECC) && !defined(__VAX) && \
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `depends`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `desired`

```

/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `did`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `disks`

```
  { "DECC$ARGV_PARSE_STYLE", 1 },
  /* Preserve case for filenames on ODS5 disks. */
  { "DECC$EFS_CASE_PRESERVE", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `dmy_lib`

```
#pragma extern_model strict_refdef
int dmy_lib$initialize = (int) LIB$INITIALIZE;
#pragma extern_model restore
```

[↑ Back to docs](tool_vms_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `dots`

```
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
```

[↑ Back to docs](tool_vms_c_docs.md)


## E

### `EFS_CASE_PRESERVE`

```
  /* Preserve case for filenames on ODS5 disks. */
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filename...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `EFS_CHARSET`

```
     while preserving VMS-ness of ";version". */
  { "DECC$EFS_CHARSET", 1 },
  /* List terminator. */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
#include "curlx.h"
```

[↑ Back to docs](tool_vms_c_docs.md)

### `EXTENDED`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Enable`

```
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Establish`

```

/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `else`

```
  }
  else {
    vms_code = vms_cond[code] | vms_show;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `encoded`

```
 *
 * When running under the DCL shell, then the VMS encoded codes and decc$exit()
 * is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `endif`

```
#include <unixlib.h>
#endif

```

[↑ Back to docs](tool_vms_c_docs.md)

### `ensure`

```

/* Fake reference to ensure loading the LIB$INITIALIZE PSECT. */
#pragma extern_model save
```

[↑ Back to docs](tool_vms_c_docs.md)

### `exceeded`

```

  if(code > CURL_LAST) {   /* If CURL_LAST exceeded then */
    vms_code = CURL_LAST;  /* curlmsg.h is out of sync.  */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `exit`

```

void decc$__posix_exit(int __status);
void decc$exit(int __status);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `extern_model`

```
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern_model save
#pragma extern_model strict_refdef "LIB$INITIALIZ" 2, ...
```

[↑ Back to docs](tool_vms_c_docs.md)


## F

### `FEATURE`

```
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
               feat_value,
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Fake`

```

/* Fake reference to ensure loading the LIB$INITIALIZE PSECT. */
#pragma extern_model save
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Flag`

```

/* Flag to sense if decc_init() was called. */
static int decc_init_done = -1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feat_index`

```
{
  int feat_index;
  int feat_value;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feat_value`

```
  int feat_index;
  int feat_value;
  int feat_value_max;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feat_value_max`

```
  int feat_value;
  int feat_value_max;
  int feat_value_min;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feat_value_min`

```
  int feat_value_max;
  int feat_value_min;
  int i;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feature`

```
 * routine called depends on both the compiler version, compile options, and
 * feature macro settings, and one of the exit routines is hidden at comp...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feature_get_index`

```
    /* Get the feature index. */
    feat_index = decc$feature_get_index(decc_feat_array[i].name);

```

[↑ Back to docs](tool_vms_c_docs.md)

### `feature_get_value`

```
      /* Valid item. Collect its properties. */
      feat_value = decc$feature_get_value(feat_index, 1);
      feat_value_min = decc$feature_get_valu...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `feature_set_value`

```
        if(feat_value != decc_feat_array[i].value) {
          sts = decc$feature_set_value(feat_index, 1,
                                       decc...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `features`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `filenames`

```
  { "DECC$ARGV_PARSE_STYLE", 1 },
  /* Preserve case for filenames on ODS5 disks. */
  { "DECC$EFS_CASE_PRESERVE", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `flag`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `for`

```
  { "DECC$ARGV_PARSE_STYLE", 1 },
  /* Preserve case for filenames on ODS5 disks. */
  { "DECC$EFS_CASE_PRESERVE", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `from`

```
 *
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `function`

```

/* LIB$INITIALIZE initialization function. */
static void decc_init(void)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)


## G

### `Get`

```

    /* Get the feature index. */
    feat_index = decc$feature_get_index(decc_feat_array[i].name);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `getenv`

```

  shell = getenv("SHELL");

```

[↑ Back to docs](tool_vms_c_docs.md)

### `global`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)


## H

### `Have`

```

  /* Have we checked the shell yet? */
  if(vms_shell >= 0)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `has`

```

/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
```

[↑ Back to docs](tool_vms_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `hidden`

```
 * routine called depends on both the compiler version, compile options, and
 * feature macro settings, and one of the exit routines is hidden at comp...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `hold`

```

/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)


## I

### `INITIALIZ`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)

### `INITIALIZE`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)

### `INVALID`

```
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
               feat_value,
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Invalid`

```
      else {
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
```

[↑ Back to docs](tool_vms_c_docs.md)

### `ifdef`

```

#ifdef __VMS

```

[↑ Back to docs](tool_vms_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_vms_c_docs.md)

### `index`

```
{
  int feat_index;
  int feat_value;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `indicate`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `initialization`

```

/* LIB$INITIALIZE initialization function. */
static void decc_init(void)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `initialize`

```
#pragma extern_model strict_refdef
int dmy_lib$initialize = (int) LIB$INITIALIZE;
#pragma extern_model restore
```

[↑ Back to docs](tool_vms_c_docs.md)

### `int`

```

void decc$__posix_exit(int __status);
void decc$exit(int __status);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `into`

```

/* Get "decc_init()" into a valid, loaded LIB$INITIALIZE PSECT. */

```

[↑ Back to docs](tool_vms_c_docs.md)

### `is_vms_shell`

```
 */
int is_vms_shell(void)
{
```

[↑ Back to docs](tool_vms_c_docs.md)

### `item`

```

  /* Loop through all items in the decc_feat_array[]. */
  for(i = 0; decc_feat_array[i].name != NULL; i++) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `items`

```

  /* Loop through all items in the decc_feat_array[]. */
  for(i = 0; decc_feat_array[i].name != NULL; i++) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `its`

```

/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
```

[↑ Back to docs](tool_vms_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_vms_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_vms_c_docs.md)

### `LIB`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `List`

```
  { "DECC$EFS_CHARSET", 1 },
  /* List terminator. */
  { (char *)NULL, 0 }
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Loop`

```

  /* Loop through all items in the decc_feat_array[]. */
  for(i = 0; decc_feat_array[i].name != NULL; i++) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `like`

```
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as possible.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `line`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `loaded`

```

/* Get "decc_init()" into a valid, loaded LIB$INITIALIZE PSECT. */

```

[↑ Back to docs](tool_vms_c_docs.md)

### `loading`

```

/* Fake reference to ensure loading the LIB$INITIALIZE PSECT. */
#pragma extern_model save
```

[↑ Back to docs](tool_vms_c_docs.md)

### `logical`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)


## M

### `macro`

```
 * routine called depends on both the compiler version, compile options, and
 * feature macro settings, and one of the exit routines is hidden at comp...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `main`

```
 *
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `make`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `means`

```

  /* No shell, means DCL */
  if(!shell) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_vms_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `method`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `mode`

```

  /* The Posix exit mode is only available after VMS 7.0 */
#if __CRTL_VER >= 70000000
```

[↑ Back to docs](tool_vms_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `most`

```
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `much`

```
/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as pos...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `multiple`

```
  { "DECC$EFS_CASE_PRESERVE", 1 },
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
```

[↑ Back to docs](tool_vms_c_docs.md)


## N

### `NULL`

```
  /* List terminator. */
  { (char *)NULL, 0 }
};
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Note`

```
/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `name`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `names`

```
 * RTL features without using the DECC$* logical name method, nor
 * requiring the user to define the corresponding logical names.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `necessary`

```
         (decc_feat_array[i].value <= feat_value_max)) {
        /* Valid value. Set it if necessary. */
        if(feat_value != decc_feat_array[i].v...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `ness`

```
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
  { "DECC$EFS_CHARSET", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `non`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)

### `nopic`

```
/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `nor`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `nostandard`

```

#pragma nostandard

```

[↑ Back to docs](tool_vms_c_docs.md)

### `not`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `nowrt`

```
#pragma extern_model save
#pragma extern_model strict_refdef "LIB$INITIALIZ" 2, nopic, nowrt
const int spare[8] = {0};
```

[↑ Back to docs](tool_vms_c_docs.md)


## O

### `ODS5`

```
  { "DECC$ARGV_PARSE_STYLE", 1 },
  /* Preserve case for filenames on ODS5 disks. */
  { "DECC$EFS_CASE_PRESERVE", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `one`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `only`

```

  /* The Posix exit mode is only available after VMS 7.0 */
#if __CRTL_VER >= 70000000
```

[↑ Back to docs](tool_vms_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `options`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `other`

```
/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `out`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)


## P

### `PARSE_STYLE`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `PROCESS`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `PSECT`

```

/* Get "decc_init()" into a valid, loaded LIB$INITIALIZE PSECT. */

```

[↑ Back to docs](tool_vms_c_docs.md)

### `PSECTs`

```

/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Posix`

```

  /* The Posix exit mode is only available after VMS 7.0 */
#if __CRTL_VER >= 70000000
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Preserve`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `ported`

```

/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
```

[↑ Back to docs](tool_vms_c_docs.md)

### `possible`

```
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as possible.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `pragma`

```

#pragma nostandard

```

[↑ Back to docs](tool_vms_c_docs.md)

### `preserving`

```
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
  { "DECC$EFS_CHARSET", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `printf`

```
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
               feat_value,
```

[↑ Back to docs](tool_vms_c_docs.md)

### `proper`

```
 *
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
```

[↑ Back to docs](tool_vms_c_docs.md)

### `properly`

```
 *
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
```

[↑ Back to docs](tool_vms_c_docs.md)

### `properties`

```
    if(feat_index >= 0) {
      /* Valid item. Collect its properties. */
      feat_value = decc$feature_get_value(feat_index, 1);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)


## R

### `RTL`

```
#if defined(__DECC) && !defined(__VAX) && \
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
#include <unixlib.h>
```

[↑ Back to docs](tool_vms_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `reference`

```

/* Fake reference to ensure loading the LIB$INITIALIZE PSECT. */
#pragma extern_model save
```

[↑ Back to docs](tool_vms_c_docs.md)

### `regardless`

```
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
 * th...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `requiring`

```
 * RTL features without using the DECC$* logical name method, nor
 * requiring the user to define the corresponding logical names.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `restore`

```
void (*const x_decc_init)() = decc_init;
#pragma extern_model restore

```

[↑ Back to docs](tool_vms_c_docs.md)

### `return`

```
  if(vms_shell >= 0)
    return vms_shell;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `routine`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `routines`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `running`

```
/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as pos...
```

[↑ Back to docs](tool_vms_c_docs.md)


## S

### `SET`

```
static const struct decc_feat_t decc_feat_array[] = {
  /* Preserve command-line case with SET PROCESS/PARSE_STYLE=EXTENDED */
  { "DECC$ARGV_PARSE_ST...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `SHELL`

```

  shell = getenv("SHELL");

```

[↑ Back to docs](tool_vms_c_docs.md)

### `SMS`

```
/*
 * 2004-09-19 SMS.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Set`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Since`

```
 *
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Structure`

```

/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `save`

```
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern_model save
#pragma extern_model strict_refdef "LIB$INITIALIZ" 2, ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `sense`

```

/* Flag to sense if decc_init() was called. */
static int decc_init_done = -1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_vms_c_docs.md)

### `settings`

```
 * routine called depends on both the compiler version, compile options, and
 * feature macro settings, and one of the exit routines is hidden at comp...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `shell`

```

static int vms_shell = -1;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `shells`

```

/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
```

[↑ Back to docs](tool_vms_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `significant`

```
/* Establish the LIB$INITIALIZE PSECTs, with proper alignment and
   other attributes. Note that "nopic" is significant only on VAX. */
#pragma extern...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `some`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `spare`

```
#pragma extern_model strict_refdef "LIB$INITIALIZ" 2, nopic, nowrt
const int spare[8] = {0};
#pragma extern_model strict_refdef "LIB$INITIALIZE" 2, no...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `standard`

```

#pragma nostandard

```

[↑ Back to docs](tool_vms_c_docs.md)

### `static`

```

static int vms_shell = -1;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `strcmp`

```
  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
    vms_shell = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `strict_refdef`

```
#pragma extern_model save
#pragma extern_model strict_refdef "LIB$INITIALIZ" 2, nopic, nowrt
const int spare[8] = {0};
```

[↑ Back to docs](tool_vms_c_docs.md)

### `struct`

```
/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
  char *name;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `sts`

```
  int i;
  int sts;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `style`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `sure`

```

  /* Have to make sure some one did not set shell to DCL */
  if(strcmp(shell, "DCL") == 0) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `sync`

```
  if(code > CURL_LAST) {   /* If CURL_LAST exceeded then */
    vms_code = CURL_LAST;  /* curlmsg.h is out of sync.  */
  }
```

[↑ Back to docs](tool_vms_c_docs.md)

### `systems`

```
 *
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
```

[↑ Back to docs](tool_vms_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `terminator`

```
  { "DECC$EFS_CHARSET", 1 },
  /* List terminator. */
  { (char *)NULL, 0 }
```

[↑ Back to docs](tool_vms_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `that`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `their`

```

/* Array of DECC$* feature names and their desired values. */
static const struct decc_feat_t decc_feat_array[] = {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `then`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `through`

```

  /* Loop through all items in the decc_feat_array[]. */
  for(i = 0; decc_feat_array[i].name != NULL; i++) {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `time`

```
 * feature macro settings, and one of the exit routines is hidden at compile
 * time.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_vms_c_docs.md)

### `tool_vms`

```
#include "curlmsg_vms.h"
#include "tool_vms.h"

```

[↑ Back to docs](tool_vms_c_docs.md)

### `two`

```
/*
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
```

[↑ Back to docs](tool_vms_c_docs.md)


## U

### `UNKNOWN`

```
      /* Invalid DECC feature name. */
      printf(" UNKNOWN DECC FEATURE: %s.\n", decc_feat_array[i].name);
    }
```

[↑ Back to docs](tool_vms_c_docs.md)

### `Unix`

```

/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
```

[↑ Back to docs](tool_vms_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `unixlib`

```
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
#include <unixlib.h>
#endif
```

[↑ Back to docs](tool_vms_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `used`

```
 * VMS has two exit() routines. When running under a Unix style shell, then
 * Unix style and the __posix_exit() routine is used.
 *
```

[↑ Back to docs](tool_vms_c_docs.md)

### `user`

```
 * RTL features without using the DECC$* logical name method, nor
 * requiring the user to define the corresponding logical names.
 */
```

[↑ Back to docs](tool_vms_c_docs.md)

### `using`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)


## V

### `VALUE`

```
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
               feat_value,
```

[↑ Back to docs](tool_vms_c_docs.md)

### `VAX`

```

#if defined(__DECC) && !defined(__VAX) && \
    defined(__CRTL_VER) && (__CRTL_VER >= 70301000)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `VMS`

```

#ifdef __VMS

```

[↑ Back to docs](tool_vms_c_docs.md)

### `Valid`

```
    if(feat_index >= 0) {
      /* Valid item. Collect its properties. */
      feat_value = decc$feature_get_value(feat_index, 1);
```

[↑ Back to docs](tool_vms_c_docs.md)

### `valid`

```
      else {
        /* Invalid DECC feature value. */
        printf(" INVALID DECC FEATURE VALUE, %d: %d <= %s <= %d.\n",
```

[↑ Back to docs](tool_vms_c_docs.md)

### `value`

```

/* Structure to hold a DECC$* feature name and its desired value. */
struct decc_feat_t {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `values`

```

/* Array of DECC$* feature names and their desired values. */
static const struct decc_feat_t decc_feat_array[] = {
```

[↑ Back to docs](tool_vms_c_docs.md)

### `version`

```
 * We can not use exit() or return a code from main() because the actual
 * routine called depends on both the compiler version, compile options, and
...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `vms_code`

```
{
  int vms_code;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `vms_cond`

```
  else {
    vms_code = vms_cond[code] | vms_show;
  }
```

[↑ Back to docs](tool_vms_c_docs.md)

### `vms_shell`

```

static int vms_shell = -1;

```

[↑ Back to docs](tool_vms_c_docs.md)

### `vms_show`

```

void vms_special_exit(int code, int vms_show)
{
```

[↑ Back to docs](tool_vms_c_docs.md)

### `vms_special_exit`

```

void vms_special_exit(int code, int vms_show)
{
```

[↑ Back to docs](tool_vms_c_docs.md)

### `void`

```

void decc$__posix_exit(int __status);
void decc$exit(int __status);
```

[↑ Back to docs](tool_vms_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_vms_c_docs.md)

### `When`

```
/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as pos...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `want`

```
/* VMS has a DCL shell and also has Unix shells ported to it.
 * When curl is running under a Unix shell, we want it to be as much
 * like Unix as pos...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `was`

```

/* Flag to sense if decc_init() was called. */
static int decc_init_done = -1;
```

[↑ Back to docs](tool_vms_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_vms_c_docs.md)

### `while`

```
  /* Enable multiple dots (and most characters) in ODS5 filenames,
     while preserving VMS-ness of ";version". */
  { "DECC$EFS_CHARSET", 1 },
```

[↑ Back to docs](tool_vms_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `with`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `without`

```
 * On non-VAX systems, use LIB$INITIALIZE to set a collection of C
 * RTL features without using the DECC$* logical name method, nor
 * requiring the ...
```

[↑ Back to docs](tool_vms_c_docs.md)

### `work`

```
 *
 * Since we want Curl to work properly under the VMS DCL shell and Unix
 * shells under VMS, this routine should compile correctly regardless of
```

[↑ Back to docs](tool_vms_c_docs.md)

### `worked`

```

  /* Set the global flag to indicate that LIB$INITIALIZE worked. */
  decc_init_done = 1;
```

[↑ Back to docs](tool_vms_c_docs.md)


## X

### `x_decc_init`

```
#pragma extern_model strict_refdef "LIB$INITIALIZE" 2, nopic, nowrt
void (*const x_decc_init)() = decc_init;
#pragma extern_model restore
```

[↑ Back to docs](tool_vms_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_vms_c_docs.md)

### `yet`

```

  /* Have we checked the shell yet? */
  if(vms_shell >= 0)
```

[↑ Back to docs](tool_vms_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_vms_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
