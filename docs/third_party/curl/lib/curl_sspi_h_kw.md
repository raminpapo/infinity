# Keywords Index: curl_sspi.h

**Source:** `third_party/curl/lib/curl_sspi.h`
**Total Keywords:** 161

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `avoid`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `below`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CRYPT_E_NOT_IN_REVOCATION_DATABASE`

```

#ifndef CRYPT_E_NOT_IN_REVOCATION_DATABASE
# define CRYPT_E_NOT_IN_REVOCATION_DATABASE   ((HRESULT)0x80092014L)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CRYPT_E_NO_REVOCATION_CHECK`

```

#ifndef CRYPT_E_NO_REVOCATION_CHECK
# define CRYPT_E_NO_REVOCATION_CHECK          ((HRESULT)0x80092012L)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CRYPT_E_NO_REVOCATION_DLL`

```

#ifndef CRYPT_E_NO_REVOCATION_DLL
# define CRYPT_E_NO_REVOCATION_DLL            ((HRESULT)0x80092011L)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CRYPT_E_REVOCATION_OFFLINE`

```

#ifndef CRYPT_E_REVOCATION_OFFLINE
# define CRYPT_E_REVOCATION_OFFLINE           ((HRESULT)0x80092013L)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CRYPT_E_REVOKED`

```

#ifndef CRYPT_E_REVOKED
# define CRYPT_E_REVOKED                      ((HRESULT)0x80092010L)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `CURLcode`

```

CURLcode Curl_sspi_global_init(void);
void Curl_sspi_global_cleanup(void);
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Curl_create_sspi_identity`

```
/* This is used to generate an SSPI identity structure */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                 ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Curl_override_sspi_http_realm`

```
/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
                      ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Curl_sspi_free_identity`

```
/* This is used to free an SSPI identity structure */
void Curl_sspi_free_identity(SEC_WINNT_AUTH_IDENTITY *identity);

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Curl_sspi_global_cleanup`

```
CURLcode Curl_sspi_global_init(void);
void Curl_sspi_global_cleanup(void);

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Curl_sspi_global_init`

```

CURLcode Curl_sspi_global_init(void);
void Curl_sspi_global_cleanup(void);
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `char`

```
/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
                      ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `chlg`

```
/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
                      ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `code`

```
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling the ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `compiling`

```
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling the ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `conflict`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `const`

```
/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
                      ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `curl_sspi`

```

/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
```

[↑ Back to docs](curl_sspi_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Definitions`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `declaration`

```

/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SSPI_H
#define HEADER_CURL_SSPI_H
/***************************************************************************
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `defined`

```

/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `definitions`

```

/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `directly`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `domain`

```

/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `due`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `else`

```
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_UNICODE
#else
#  define SECFLAG_WINNT_AUTH_IDENTITY \
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `endif`

```
#define ISC_REQ_USE_HTTP_STYLE                0x01000000
#endif

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `extern`

```
/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
extern PSecurityFunctionTable s_pSecFn;
```

[↑ Back to docs](curl_sspi_h_docs.md)


## F

### `Forward`

```

/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `following`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `free`

```

/* This is used to free an SSPI identity structure */
void Curl_sspi_free_identity(SEC_WINNT_AUTH_IDENTITY *identity);
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `from`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)


## G

### `generate`

```

/* This is used to generate an SSPI identity structure */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `global`

```

CURLcode Curl_sspi_global_init(void);
void Curl_sspi_global_cleanup(void);
```

[↑ Back to docs](curl_sspi_h_docs.md)


## H

### `HEADER_CURL_SSPI_H`

```
#ifndef HEADER_CURL_SSPI_H
#define HEADER_CURL_SSPI_H
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `HMODULE`

```
/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
extern PSecurityFunctionTable s_pSecFn;
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `HRESULT`

```
#ifndef SEC_E_INVALID_PARAMETER
# define SEC_E_INVALID_PARAMETER              ((HRESULT)0x8009035DL)
#endif
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `headers`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)


## I

### `ISC_REQ_USE_HTTP_STYLE`

```

#ifndef ISC_REQ_USE_HTTP_STYLE
#define ISC_REQ_USE_HTTP_STYLE                0x01000000
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `identity`

```

/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `ifdef`

```

#ifdef USE_WINDOWS_SSPI

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SSPI_H
#define HEADER_CURL_SSPI_H
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `including`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `indicating`

```
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling the ...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## K

### `KERB_WRAP_NO_ENCRYPT`

```
 */
#define KERB_WRAP_NO_ENCRYPT 0x80000001

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Kerberos`

```
#define SP_NAME_NEGOTIATE           "Negotiate"
#define SP_NAME_KERBEROS            "Kerberos"

```

[↑ Back to docs](curl_sspi_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `long`

```
#  define SECFLAG_WINNT_AUTH_IDENTITY \
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_UNICODE
#else
```

[↑ Back to docs](curl_sspi_h_docs.md)


## M

### `mandatory`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `missing`

```

/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)


## N

### `NTLM`

```
#define SP_NAME_DIGEST              "WDigest"
#define SP_NAME_NTLM                "NTLM"
#define SP_NAME_NEGOTIATE           "Negotiate"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Negotiate`

```
#define SP_NAME_NTLM                "NTLM"
#define SP_NAME_NEGOTIATE           "Negotiate"
#define SP_NAME_KERBEROS            "Kerberos"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `ntsecapi`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## O

### `OpenSSL`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `old`

```

/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)


## P

### `PSecurityFunctionTable`

```
extern HMODULE s_hSecDll;
extern PSecurityFunctionTable s_pSecFn;

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Provide`

```

/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `passwdp`

```
/* This is used to generate an SSPI identity structure */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                 ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `point`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `populate`

```

/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `provided`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `required`

```
/*
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's sa...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `rpc`

```
#include <sspi.h>
#include <rpc.h>

```

[↑ Back to docs](curl_sspi_h_docs.md)


## S

### `SECFLAG_WINNT_AUTH_IDENTITY`

```
#ifdef UNICODE
#  define SECFLAG_WINNT_AUTH_IDENTITY \
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_UNICODE
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SECURITY_KERNEL`

```
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling the ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SECURITY_WIN32`

```
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling the ...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_E_DELEGATION_POLICY`

```
#endif
#ifndef SEC_E_DELEGATION_POLICY
# define SEC_E_DELEGATION_POLICY              ((HRESULT)0x8009035EL)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_E_INVALID_PARAMETER`

```

#ifndef SEC_E_INVALID_PARAMETER
# define SEC_E_INVALID_PARAMETER              ((HRESULT)0x8009035DL)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_E_POLICY_NLTM_ONLY`

```
#endif
#ifndef SEC_E_POLICY_NLTM_ONLY
# define SEC_E_POLICY_NLTM_ONLY               ((HRESULT)0x8009035FL)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_I_SIGNATURE_NEEDED`

```

#ifndef SEC_I_SIGNATURE_NEEDED
# define SEC_I_SIGNATURE_NEEDED               ((HRESULT)0x0009035CL)
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_WINNT_AUTH_IDENTITY`

```
CURLcode Curl_override_sspi_http_realm(const char *chlg,
                                       SEC_WINNT_AUTH_IDENTITY *identity);

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_WINNT_AUTH_IDENTITY_ANSI`

```
#  define SECFLAG_WINNT_AUTH_IDENTITY \
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_ANSI
#endif
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SEC_WINNT_AUTH_IDENTITY_UNICODE`

```
#  define SECFLAG_WINNT_AUTH_IDENTITY \
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_UNICODE
#else
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SP_NAME_DIGEST`

```
/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
#define SP_NAME_NTLM                "NTLM"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SP_NAME_KERBEROS`

```
#define SP_NAME_NEGOTIATE           "Negotiate"
#define SP_NAME_KERBEROS            "Kerberos"

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SP_NAME_NEGOTIATE`

```
#define SP_NAME_NTLM                "NTLM"
#define SP_NAME_NEGOTIATE           "Negotiate"
#define SP_NAME_KERBEROS            "Kerberos"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SP_NAME_NTLM`

```
#define SP_NAME_DIGEST              "WDigest"
#define SP_NAME_NTLM                "NTLM"
#define SP_NAME_NEGOTIATE           "Negotiate"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `SSPI`

```
#ifndef HEADER_CURL_SSPI_H
#define HEADER_CURL_SSPI_H
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `safestack`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `security`

```
#define SECURITY_WIN32 1
#include <security.h>
#include <sspi.h>
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `some`

```

/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `sspi`

```
#include <security.h>
#include <sspi.h>
#include <rpc.h>
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `structure`

```

/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
```

[↑ Back to docs](curl_sspi_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `three`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## U

### `UNICODE`

```

#ifdef UNICODE
#  define SECFLAG_WINNT_AUTH_IDENTITY \
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `USE_WINDOWS_SSPI`

```

#ifdef USE_WINDOWS_SSPI

```

[↑ Back to docs](curl_sspi_h_docs.md)

### `undef`

```

#undef SECURITY_WIN32
#undef SECURITY_KERNEL
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `unsigned`

```
#  define SECFLAG_WINNT_AUTH_IDENTITY \
     (unsigned long)SEC_WINNT_AUTH_IDENTITY_UNICODE
#else
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `used`

```

/* This is used to populate the domain in a SSPI identity structure */
CURLcode Curl_override_sspi_http_realm(const char *chlg,
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `userp`

```
/* This is used to generate an SSPI identity structure */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                 ...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## V

### `variables`

```

/* Forward-declaration of global variables defined in curl_sspi.c */
extern HMODULE s_hSecDll;
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `void`

```

CURLcode Curl_sspi_global_init(void);
void Curl_sspi_global_cleanup(void);
```

[↑ Back to docs](curl_sspi_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `WDigest`

```
/* Provide some definitions missing in old headers */
#define SP_NAME_DIGEST              "WDigest"
#define SP_NAME_NTLM                "NTLM"
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `When`

```
/*
 * When including the following three headers, it is mandatory to define either
 * SECURITY_WIN32 or SECURITY_KERNEL, indicating who is compiling t...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `who`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `with`

```
 * Definitions required from ntsecapi.h are directly provided below this point
 * to avoid including ntsecapi.h due to a conflict with OpenSSL's safes...
```

[↑ Back to docs](curl_sspi_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
