# Keywords Index: curl_gssapi.c

**Source:** `third_party/curl/lib/curl_gssapi.c`
**Total Keywords:** 178

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `API`

```

#ifdef HAVE_GSSAPI

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `actual_mech_type`

```
                              input_token,
                              NULL, /* actual_mech_type */
                              output_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `aligned`

```
#if defined(__GNUC__)
#define CURL_ALIGN8   __attribute__ ((aligned(8)))
#else
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `bool`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags)
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `buf`

```
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
    gss_buffer_t output_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `CURLGSSAPI_DELEGATION_FLAG`

```

  if(data->set.gssapi_delegation & CURLGSSAPI_DELEGATION_FLAG)
    req_flags |= GSS_C_DELEG_FLAG;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `CURLGSSAPI_DELEGATION_POLICY_FLAG`

```

  if(data->set.gssapi_delegation & CURLGSSAPI_DELEGATION_POLICY_FLAG) {
#ifdef GSS_C_DELEG_POLICY_FLAG
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `CURL_ALIGN8`

```
#if defined(__GNUC__)
#define CURL_ALIGN8   __attribute__ ((aligned(8)))
#else
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  infof(data, "%s%s", prefix, buf);
#ifdef CURL_DISABLE_VERBOSE_STRINGS
  (void)data;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Curl_easy`

```
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
    OM_uint32 *minor_status,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Curl_gss_init_sec_context`

```

OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Curl_gss_log_error`

```
/*
 * Curl_gss_log_error()
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Curl_krb5_mech_oid`

```
};
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Curl_spnego_mech_oid`

```

gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `char`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `code`

```
 * prefix  [in] - The prefix of the log message.
 * major   [in] - The major status code.
 * minor   [in] - The minor status code.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `compiled`

```
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
#endif
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `const`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags)
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `context`

```

OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `cred_handle`

```
  return gss_init_sec_context(minor_status,
                              GSS_C_NO_CREDENTIAL, /* cred_handle */
                              context...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `curl_gssapi`

```

#include "curl_gssapi.h"
#include "sendf.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_gssapi_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `data`

```
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
    OM_uint32 *minor_status,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `define`

```

#if defined(__GNUC__)
#define CURL_ALIGN8   __attribute__ ((aligned(8)))
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `defined`

```

#if defined(__GNUC__)
#define CURL_ALIGN8   __attribute__ ((aligned(8)))
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `display_gss_error`

```
#define GSS_LOG_BUFFER_LEN 1024
static size_t display_gss_error(OM_uint32 status, int type,
                                char *buf, size_t len) {
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `else`

```
#define CURL_ALIGN8   __attribute__ ((aligned(8)))
#else
#define CURL_ALIGN8
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `endif`

```
#define CURL_ALIGN8
#endif

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `error`

```
#define GSS_LOG_BUFFER_LEN 1024
static size_t display_gss_error(OM_uint32 status, int type,
                                char *buf, size_t len) {
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `for`

```
#else
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## G

### `GSS`

```

#ifdef HAVE_GSSAPI

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_DELEG_FLAG`

```
  if(data->set.gssapi_delegation & CURLGSSAPI_DELEGATION_FLAG)
    req_flags |= GSS_C_DELEG_FLAG;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_DELEG_POLICY_FLAG`

```
  if(data->set.gssapi_delegation & CURLGSSAPI_DELEGATION_POLICY_FLAG) {
#ifdef GSS_C_DELEG_POLICY_FLAG
    req_flags |= GSS_C_DELEG_POLICY_FLAG;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_EMPTY_BUFFER`

```
  OM_uint32 msg_ctx = 0;
  gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_GSS_CODE`

```
  if(major != GSS_S_FAILURE)
    len = display_gss_error(major, GSS_C_GSS_CODE, buf, len);

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_MECH_CODE`

```

  display_gss_error(minor, GSS_C_MECH_CODE, buf, len);

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_MUTUAL_FLAG`

```
  if(mutual_auth)
    req_flags |= GSS_C_MUTUAL_FLAG;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_NO_CREDENTIAL`

```
  return gss_init_sec_context(minor_status,
                              GSS_C_NO_CREDENTIAL, /* cred_handle */
                              context...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_NO_OID`

```
                                  type,
                                  GSS_C_NO_OID,
                                  &msg_ctx,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_C_REPLAY_FLAG`

```
{
  OM_uint32 req_flags = GSS_C_REPLAY_FLAG;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_ERROR`

```
    gss_release_buffer(&min_stat, &status_string);
  } while(!GSS_ERROR(maj_stat) && msg_ctx);

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_LOG_BUFFER_LEN`

```

#define GSS_LOG_BUFFER_LEN 1024
static size_t display_gss_error(OM_uint32 status, int type,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_S_COMPLETE`

```
                                  &status_string);
    if(maj_stat == GSS_S_COMPLETE && status_string.length > 0) {
      if(GSS_LOG_BUFFER_LEN > len ...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `GSS_S_FAILURE`

```

  if(major != GSS_S_FAILURE)
    len = display_gss_error(major, GSS_C_GSS_CODE, buf, len);
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_buffer_desc`

```
  OM_uint32 msg_ctx = 0;
  gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_buffer_t`

```
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
    gss_buffer_t output_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_channel_bindings_t`

```
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_ctx_id_t`

```
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
    gss_name_t target_name,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_display_status`

```
  do {
    maj_stat = gss_display_status(&min_stat,
                                  status,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_init_sec_context`

```

OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_name_t`

```
    gss_ctx_id_t *context,
    gss_name_t target_name,
    gss_OID mech_type,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gss_release_buffer`

```
    }
    gss_release_buffer(&min_stat, &status_string);
  } while(!GSS_ERROR(maj_stat) && msg_ctx);
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `gssapi_delegation`

```

  if(data->set.gssapi_delegation & CURLGSSAPI_DELEGATION_POLICY_FLAG) {
#ifdef GSS_C_DELEG_POLICY_FLAG
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## H

### `HAVE_GSSAPI`

```

#ifdef HAVE_GSSAPI

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `handle`

```
  return gss_init_sec_context(minor_status,
                              GSS_C_NO_CREDENTIAL, /* cred_handle */
                              context...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `ifdef`

```

#ifdef HAVE_GSSAPI

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `infof`

```
#else
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `input_chan_bindings`

```
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `input_token`

```
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
    gss_buffer_t output_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `len`

```
static size_t display_gss_error(OM_uint32 status, int type,
                                char *buf, size_t len) {
  OM_uint32 maj_stat;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `length`

```
                                  &status_string);
    if(maj_stat == GSS_S_COMPLETE && status_string.length > 0) {
      if(GSS_LOG_BUFFER_LEN > len ...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `log`

```
/*
 * Curl_gss_log_error()
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## M

### `maj_stat`

```
                                char *buf, size_t len) {
  OM_uint32 maj_stat;
  OM_uint32 min_stat;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `major`

```
 * prefix  [in] - The prefix of the log message.
 * major   [in] - The major status code.
 * minor   [in] - The minor status code.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `mech_type`

```
    gss_name_t target_name,
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `message`

```
 * data    [in] - The session handle.
 * prefix  [in] - The prefix of the log message.
 * major   [in] - The major status code.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `min_stat`

```
  OM_uint32 maj_stat;
  OM_uint32 min_stat;
  OM_uint32 msg_ctx = 0;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `minor`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `minor_status`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `msg_ctx`

```
  OM_uint32 min_stat;
  OM_uint32 msg_ctx = 0;
  gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `msnprintf`

```
      if(GSS_LOG_BUFFER_LEN > len + status_string.length + 3) {
        len += msnprintf(buf + len, GSS_LOG_BUFFER_LEN - len,
                        ...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `mutual_auth`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags)
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## N

### `NULL`

```
                              input_token,
                              NULL, /* actual_mech_type */
                              output_token,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `not`

```
#else
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## O

### `OM_uint32`

```

OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `output_token`

```
    gss_buffer_t input_token,
    gss_buffer_t output_token,
    const bool mutual_auth,
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `prefix`

```
 * data    [in] - The session handle.
 * prefix  [in] - The prefix of the log message.
 * major   [in] - The major status code.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `req_flags`

```
{
  OM_uint32 req_flags = GSS_C_REPLAY_FLAG;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `ret_flags`

```
    const bool mutual_auth,
    OM_uint32 *ret_flags)
{
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `return`

```

  return gss_init_sec_context(minor_status,
                              GSS_C_NO_CREDENTIAL, /* cred_handle */
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `sendf`

```
#include "curl_gssapi.h"
#include "sendf.h"

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `session`

```
 *
 * data    [in] - The session handle.
 * prefix  [in] - The prefix of the log message.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `size_t`

```
#define GSS_LOG_BUFFER_LEN 1024
static size_t display_gss_error(OM_uint32 status, int type,
                                char *buf, size_t len) {
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `static`

```
#define GSS_LOG_BUFFER_LEN 1024
static size_t display_gss_error(OM_uint32 status, int type,
                                char *buf, size_t len) {
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `status`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `status_string`

```
  OM_uint32 msg_ctx = 0;
  gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `struct`

```
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
    OM_uint32 *minor_status,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `support`

```
#else
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `target_name`

```
    gss_ctx_id_t *context,
    gss_name_t target_name,
    gss_OID mech_type,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `time_rec`

```
                              ret_flags,
                              NULL /* time_rec */);
}
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `time_req`

```
                              req_flags,
                              0, /* time_req */
                              input_chan_bindings,
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `type`

```
    gss_name_t target_name,
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `used`

```
 *
 * This is used to log a GSS-API error status.
 *
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## V

### `value`

```
                         "%.*s. ", (int)status_string.length,
                         (char *)status_string.value);
      }
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `void`

```
 */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major, OM_uint32 minor)
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## W

### `WARNING`

```
#else
    infof(data, "WARNING: support for CURLGSSAPI_DELEGATION_POLICY_FLAG not "
        "compiled in");
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `while`

```
    gss_release_buffer(&min_stat, &status_string);
  } while(!GSS_ERROR(maj_stat) && msg_ctx);

```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## X

### `x01`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x02`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x05`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x06`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x12`

```
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x2a`

```
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x2b`

```
gss_OID_desc Curl_spnego_mech_oid CURL_ALIGN8 = {
  6, (char *)"\x2b\x06\x01\x05\x05\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x48`

```
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `x86`

```
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `xf7`

```
gss_OID_desc Curl_krb5_mech_oid CURL_ALIGN8 = {
  9, (char *)"\x2a\x86\x48\x86\xf7\x12\x01\x02\x02"
};
```

[↑ Back to docs](curl_gssapi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
