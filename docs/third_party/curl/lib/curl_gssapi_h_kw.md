# Keywords Index: curl_gssapi.h

**Source:** `third_party/curl/lib/curl_gssapi.h`
**Total Keywords:** 128

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `API`

```
#ifndef HEADER_CURL_GSSAPI_H
#define HEADER_CURL_GSSAPI_H
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `bool`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags);
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Common`

```

/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Curl_easy`

```
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
    OM_uint32 *minor_status,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Curl_gss_init_sec_context`

```
/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Curl_gss_log_error`

```
/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Curl_krb5_mech_oid`

```
extern gss_OID_desc Curl_spnego_mech_oid;
extern gss_OID_desc Curl_krb5_mech_oid;

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Curl_spnego_mech_oid`

```
#ifdef HAVE_GSSAPI
extern gss_OID_desc Curl_spnego_mech_oid;
extern gss_OID_desc Curl_krb5_mech_oid;
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `char`

```
/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `const`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags);
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `context`

```
/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Define`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `data`

```
#include "curl_setup.h"
#include "urldata.h"

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_GSSAPI_H
#define HEADER_CURL_GSSAPI_H
/***************************************************************************
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `definitions`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `endif`

```
#define NCOMPAT 1
#endif

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `error`

```

/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `extern`

```
#ifdef HAVE_GSSAPI
extern gss_OID_desc Curl_spnego_mech_oid;
extern gss_OID_desc Curl_krb5_mech_oid;
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `for`

```

/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## G

### `GSS`

```
#ifndef HEADER_CURL_GSSAPI_H
#define HEADER_CURL_GSSAPI_H
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `GSSAUTH_P_INTEGRITY`

```
#define GSSAUTH_P_NONE      1
#define GSSAUTH_P_INTEGRITY 2
#define GSSAUTH_P_PRIVACY   4
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `GSSAUTH_P_NONE`

```
/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
#define GSSAUTH_P_INTEGRITY 2
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `GSSAUTH_P_PRIVACY`

```
#define GSSAUTH_P_INTEGRITY 2
#define GSSAUTH_P_PRIVACY   4

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```
#ifdef HAVE_OLD_GSSMIT
#define GSS_C_NT_HOSTBASED_SERVICE gss_nt_service_name
#define NCOMPAT 1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `gss_buffer_t`

```
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
    gss_buffer_t output_token,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `gss_channel_bindings_t`

```
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `gss_ctx_id_t`

```
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
    gss_name_t target_name,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `gss_name_t`

```
    gss_ctx_id_t *context,
    gss_name_t target_name,
    gss_OID mech_type,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `gss_nt_service_name`

```
#ifdef HAVE_OLD_GSSMIT
#define GSS_C_NT_HOSTBASED_SERVICE gss_nt_service_name
#define NCOMPAT 1
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## H

### `HAVE_GSSAPI`

```

#ifdef HAVE_GSSAPI
extern gss_OID_desc Curl_spnego_mech_oid;
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `HAVE_OLD_GSSMIT`

```
/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
#define GSS_C_NT_HOSTBASED_SERVICE gss_nt_service_name
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `HEADER_CURL_GSSAPI_H`

```
#ifndef HEADER_CURL_GSSAPI_H
#define HEADER_CURL_GSSAPI_H
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Helper`

```

/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `headers`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `ifdef`

```

#ifdef HAVE_GSSAPI
extern gss_OID_desc Curl_spnego_mech_oid;
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_GSSAPI_H
#define HEADER_CURL_GSSAPI_H
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `input_chan_bindings`

```
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `input_token`

```
    gss_channel_bindings_t input_chan_bindings,
    gss_buffer_t input_token,
    gss_buffer_t output_token,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `integrity`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `log`

```

/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## M

### `major`

```
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major, OM_uint32 minor);

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `mech_type`

```
    gss_name_t target_name,
    gss_OID mech_type,
    gss_channel_bindings_t input_chan_bindings,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `method`

```

/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `minor`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `minor_status`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `missing`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `mutual_auth`

```
    gss_buffer_t output_token,
    const bool mutual_auth,
    OM_uint32 *ret_flags);
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## N

### `NCOMPAT`

```
#define GSS_C_NT_HOSTBASED_SERVICE gss_nt_service_name
#define NCOMPAT 1
#endif
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## O

### `OM_uint32`

```
/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `old`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `our`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `output_token`

```
    gss_buffer_t input_token,
    gss_buffer_t output_token,
    const bool mutual_auth,
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Provide`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `prefix`

```
/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `privacy`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `protection`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `ret_flags`

```
    const bool mutual_auth,
    OM_uint32 *ret_flags);

```

[↑ Back to docs](curl_gssapi_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `some`

```

/* Provide some definitions missing in old headers */
#ifdef HAVE_OLD_GSSMIT
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `status`

```
    struct Curl_easy *data,
    OM_uint32 *minor_status,
    gss_ctx_id_t *context,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `struct`

```
OM_uint32 Curl_gss_init_sec_context(
    struct Curl_easy *data,
    OM_uint32 *minor_status,
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `target_name`

```
    gss_ctx_id_t *context,
    gss_name_t target_name,
    gss_OID mech_type,
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `urldata`

```
#include "curl_setup.h"
#include "urldata.h"

```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `using`

```

/* Common method for using GSS-API */
OM_uint32 Curl_gss_init_sec_context(
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## V

### `values`

```

/* Define our privacy and integrity protection values */
#define GSSAUTH_P_NONE      1
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `void`

```
/* Helper to log a GSS-API error status */
void Curl_gss_log_error(struct Curl_easy *data, const char *prefix,
                        OM_uint32 major...
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_gssapi_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_gssapi_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_gssapi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
