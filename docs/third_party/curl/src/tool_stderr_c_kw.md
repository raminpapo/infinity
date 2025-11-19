# Keywords Index: tool_stderr.c

**Source:** `third_party/curl/src/tool_stderr.c`
**Total Keywords:** 112

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `accessible`

```

  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `actual`

```

  /* freopen the actual stderr (stdio.h stderr) instead of tool_stderr since
     the latter may be set to stdout. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `been`

```
  if(!fp) {
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_stderr_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `chance`

```

  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `char`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `checksrc`

```
{
  /* !checksrc! disable STDERR 1 */
  tool_stderr = stderr;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `closed`

```
  if(!fp) {
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)


## D

### `DEBUGASSERT`

```
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
    return;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `disable`

```
{
  /* !checksrc! disable STDERR 1 */
  tool_stderr = stderr;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `done`

```
  if(!fp) {
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_stderr_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)


## F

### `FILE`

```

FILE *tool_stderr;

```

[↑ Back to docs](tool_stderr_c_docs.md)

### `FOPEN_WRITETEXT`

```
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
  if(!fp) {
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Failed`

```
  if(!fp) {
    warnf(global, "Warning: Failed to open %s", filename);
    return;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `fail`

```
  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `fclose`

```
  }
  fclose(fp);

```

[↑ Back to docs](tool_stderr_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `filename`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `fopen`

```
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
  if(!fp) {
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `freopen`

```
  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)


## G

### `GlobalConfig`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `global`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `include`

```

#include "tool_setup.h"
#include "tool_stderr.h"
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `instead`

```

  /* freopen the actual stderr (stdio.h stderr) instead of tool_stderr since
     the latter may be set to stdout. */
```

[↑ Back to docs](tool_stderr_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_stderr_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_stderr_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `latter`

```
  /* freopen the actual stderr (stdio.h stderr) instead of tool_stderr since
     the latter may be set to stdout. */
  /* !checksrc! disable STDERR 1...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `lessen`

```

  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_stderr_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)


## N

### `nothing`

```
  if(!fp) {
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_stderr_c_docs.md)


## O

### `open`

```
  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `precheck`

```

  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `return`

```
  if(!filename)
    return;

```

[↑ Back to docs](tool_stderr_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `STDERR`

```
{
  /* !checksrc! disable STDERR 1 */
  tool_stderr = stderr;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `set`

```

#include "tool_setup.h"
#include "tool_stderr.h"
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `since`

```

  /* freopen the actual stderr (stdio.h stderr) instead of tool_stderr since
     the latter may be set to stdout. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `stderr`

```
#include "tool_setup.h"
#include "tool_stderr.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `stdio`

```

  /* freopen the actual stderr (stdio.h stderr) instead of tool_stderr since
     the latter may be set to stdout. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `stdout`

```
  if(!strcmp(filename, "-")) {
    tool_stderr = stdout;
    return;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `strcmp`

```

  if(!strcmp(filename, "-")) {
    tool_stderr = stdout;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `struct`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `subsequent`

```
  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_stderr_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `that`

```

  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `there`

```
  if(!fp) {
    /* stderr may have been closed by freopen. there is nothing to be done. */
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `tool_init_stderr`

```

void tool_init_stderr(void)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `tool_msgs`

```
#include "tool_stderr.h"
#include "tool_msgs.h"

```

[↑ Back to docs](tool_stderr_c_docs.md)

### `tool_set_stderr_file`

```

void tool_set_stderr_file(struct GlobalConfig *global, char *filename)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `tool_setup`

```

#include "tool_setup.h"
#include "tool_stderr.h"
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `tool_stderr`

```
#include "tool_setup.h"
#include "tool_stderr.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_stderr_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)


## V

### `void`

```

void tool_init_stderr(void)
{
```

[↑ Back to docs](tool_stderr_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `Warning`

```
  if(!fp) {
    warnf(global, "Warning: Failed to open %s", filename);
    return;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `warnf`

```
  if(!fp) {
    warnf(global, "Warning: Failed to open %s", filename);
    return;
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `will`

```
  /* precheck that filename is accessible to lessen the chance that the
     subsequent freopen will fail. */
  fp = fopen(filename, FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_stderr_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_stderr_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_stderr_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
