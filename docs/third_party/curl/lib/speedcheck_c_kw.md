# Keywords Index: speedcheck.c

**Source:** `third_party/curl/lib/speedcheck.c`
**Total Keywords:** 136

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](speedcheck_c_docs.md)

### `again`

```
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in a second */
    Curl_expire(dat...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](speedcheck_c_docs.md)

### `been`

```
      else {
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);
```

[↑ Back to docs](speedcheck_c_docs.md)

### `bytes`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `CURLE_OK`

```
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;

```

[↑ Back to docs](speedcheck_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
                data->set.low_speed_time);
          return CURLE_OPERATION_TIMEDOUT;
        }
```

[↑ Back to docs](speedcheck_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_speedcheck(struct Curl_easy *data,
                         struct curltime now)
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Curl_easy`

```

void Curl_speedinit(struct Curl_easy *data)
{
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Curl_expire`

```
       connection's speed get checked again in a second */
    Curl_expire(data, 1000, EXPIRE_SPEEDCHECK);

```

[↑ Back to docs](speedcheck_c_docs.md)

### `Curl_speedcheck`

```
 */
CURLcode Curl_speedcheck(struct Curl_easy *data,
                         struct curltime now)
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Curl_speedinit`

```

void Curl_speedinit(struct Curl_easy *data)
{
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Curl_timediff`

```
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);

```

[↑ Back to docs](speedcheck_c_docs.md)

### `checked`

```
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in a second */
    Curl_expire(dat...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `checks`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `connection`

```
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in a second */
    Curl_expire(dat...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](speedcheck_c_docs.md)

### `curltime`

```
{
  memset(&data->state.keeps_speed, 0, sizeof(struct curltime));
}
```

[↑ Back to docs](speedcheck_c_docs.md)

### `current_speed`

```

  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
```

[↑ Back to docs](speedcheck_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](speedcheck_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](speedcheck_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## E

### `EXPIRE_SPEEDCHECK`

```
       connection's speed get checked again in a second */
    Curl_expire(data, 1000, EXPIRE_SPEEDCHECK);

```

[↑ Back to docs](speedcheck_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `else`

```
        data->state.keeps_speed = now;
      else {
        /* how long has it been under the limit */
```

[↑ Back to docs](speedcheck_c_docs.md)

### `enabled`

```
  if(data->set.low_speed_limit)
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `expire`

```
  if(data->set.low_speed_limit)
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## F

### `failf`

```
          /* too long */
          failf(data,
                "Operation too slow. "
```

[↑ Back to docs](speedcheck_c_docs.md)

### `faster`

```
    else
      /* faster right now */
      data->state.keeps_speed.tv_sec = 0;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `for`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## G

### `get`

```
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in a second */
    Curl_expire(dat...
```

[↑ Back to docs](speedcheck_c_docs.md)


## H

### `has`

```
      else {
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);
```

[↑ Back to docs](speedcheck_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `how`

```
      else {
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);
```

[↑ Back to docs](speedcheck_c_docs.md)

### `howlong`

```
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);

```

[↑ Back to docs](speedcheck_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](speedcheck_c_docs.md)


## K

### `KEEP_RECV_PAUSE`

```
{
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
```

[↑ Back to docs](speedcheck_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `keepon`

```
{
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
```

[↑ Back to docs](speedcheck_c_docs.md)

### `keeps_speed`

```
{
  memset(&data->state.keeps_speed, 0, sizeof(struct curltime));
}
```

[↑ Back to docs](speedcheck_c_docs.md)


## L

### `Less`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `last`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `limit`

```
  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
      if(!d...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `long`

```
      else {
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);
```

[↑ Back to docs](speedcheck_c_docs.md)

### `low`

```

  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
```

[↑ Back to docs](speedcheck_c_docs.md)

### `low_speed_limit`

```
  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
      if(!d...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `low_speed_time`

```

  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
```

[↑ Back to docs](speedcheck_c_docs.md)


## M

### `make`

```
  if(data->set.low_speed_limit)
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `memset`

```
{
  memset(&data->state.keeps_speed, 0, sizeof(struct curltime));
}
```

[↑ Back to docs](speedcheck_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `moment`

```
      if(!data->state.keeps_speed.tv_sec)
        /* under the limit at this very moment */
        data->state.keeps_speed = now;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `multiif`

```
#include "sendf.h"
#include "multiif.h"
#include "speedcheck.h"
```

[↑ Back to docs](speedcheck_c_docs.md)


## N

### `not`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `now`

```
CURLcode Curl_speedcheck(struct Curl_easy *data,
                         struct curltime now)
{
```

[↑ Back to docs](speedcheck_c_docs.md)


## O

### `Operation`

```
          failf(data,
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
```

[↑ Back to docs](speedcheck_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `paused`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `progress`

```

  if((data->progress.current_speed >= 0) && data->set.low_speed_time) {
    if(data->progress.current_speed < data->set.low_speed_limit) {
```

[↑ Back to docs](speedcheck_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)


## Q

### `qualified`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `req`

```
{
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
```

[↑ Back to docs](speedcheck_c_docs.md)

### `return`

```
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;

```

[↑ Back to docs](speedcheck_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `sec`

```
    if(data->progress.current_speed < data->set.low_speed_limit) {
      if(!data->state.keeps_speed.tv_sec)
        /* under the limit at this very m...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `second`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `seconds`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](speedcheck_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](speedcheck_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `sizeof`

```
{
  memset(&data->state.keeps_speed, 0, sizeof(struct curltime));
}
```

[↑ Back to docs](speedcheck_c_docs.md)

### `slow`

```
          failf(data,
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
```

[↑ Back to docs](speedcheck_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `speed`

```
#include "multiif.h"
#include "speedcheck.h"

```

[↑ Back to docs](speedcheck_c_docs.md)

### `speedcheck`

```
#include "multiif.h"
#include "speedcheck.h"

```

[↑ Back to docs](speedcheck_c_docs.md)

### `state`

```
{
  memset(&data->state.keeps_speed, 0, sizeof(struct curltime));
}
```

[↑ Back to docs](speedcheck_c_docs.md)

### `struct`

```

void Curl_speedinit(struct Curl_easy *data)
{
```

[↑ Back to docs](speedcheck_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `than`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `timediff_t`

```
        /* how long has it been under the limit */
        timediff_t howlong = Curl_timediff(now, data->state.keeps_speed);

```

[↑ Back to docs](speedcheck_c_docs.md)

### `timer`

```
  if(data->set.low_speed_limit)
    /* if low speed limit is enabled, set the expire timer to make this
       connection's speed get checked again in...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `too`

```
        if(howlong >= data->set.low_speed_time * 1000) {
          /* too long */
          failf(data,
```

[↑ Back to docs](speedcheck_c_docs.md)

### `transfer`

```
  if(data->req.keepon & KEEP_RECV_PAUSE)
    /* A paused transfer is not qualified for speed checks */
    return CURLE_OK;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `transferred`

```
                "Operation too slow. "
                "Less than %ld bytes/sec transferred the last %ld seconds",
                data->set.low_speed...
```

[↑ Back to docs](speedcheck_c_docs.md)

### `tv_sec`

```
    if(data->progress.current_speed < data->set.low_speed_limit) {
      if(!data->state.keeps_speed.tv_sec)
        /* under the limit at this very m...
```

[↑ Back to docs](speedcheck_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](speedcheck_c_docs.md)

### `unittest`

```
/*
 * @unittest: 1606
 */
```

[↑ Back to docs](speedcheck_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](speedcheck_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)


## V

### `very`

```
      if(!data->state.keeps_speed.tv_sec)
        /* under the limit at this very moment */
        data->state.keeps_speed = now;
```

[↑ Back to docs](speedcheck_c_docs.md)

### `void`

```

void Curl_speedinit(struct Curl_easy *data)
{
```

[↑ Back to docs](speedcheck_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](speedcheck_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](speedcheck_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](speedcheck_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](speedcheck_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](speedcheck_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](speedcheck_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
