# Keywords Index: schannel_int.h

**Source:** `third_party/curl/lib/vtls/schannel_int.h`
**Total Keywords:** 241

---


## A

### `ALPN`

```
#define SCH_CRED_MAX_SUPPORTED_PARAMETERS 16
#define SCH_CRED_MAX_SUPPORTED_ALPN_IDS 16
#define SCH_CRED_MAX_SUPPORTED_CRYPTO_SETTINGS 16
```

[↑ Back to docs](schannel_int_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `adds`

```
     cannot be decrypted without another recv() (that is, status is
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `after`

```
     cannot be decrypted without another recv() (that is, status is
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `another`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)


## B

### `BIT`

```
#endif
  BIT(sent_shutdown);
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `back`

```

struct schannel_ssl_backend_data {
  struct Curl_schannel_cred *cred;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `blob`

```
struct schannel_cert_share {
  unsigned char *CAinfo_blob_digest; /* CA info blob digest */
  size_t CAinfo_blob_size;           /* CA info blob size ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `bool`

```
     more bytes into encdata then set this back to false. */
  bool encdata_is_incomplete;
  unsigned long req_flags, ret_flags;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `bytes`

```
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more bytes into encdata then set this back to false. */
  bool encdata_is...
```

[↑ Back to docs](schannel_int_h_docs.md)


## C

### `CAfile`

```
  size_t CAinfo_blob_size;           /* CA info blob size */
  char *CAfile;                      /* CAfile path used to generate
                    ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CAinfo_blob_digest`

```
struct schannel_cert_share {
  unsigned char *CAinfo_blob_digest; /* CA info blob digest */
  size_t CAinfo_blob_size;           /* CA info blob size ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CAinfo_blob_size`

```
  unsigned char *CAinfo_blob_digest; /* CA info blob digest */
  size_t CAinfo_blob_size;           /* CA info blob size */
  char *CAfile;           ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_ALT_NAME_DNS_NAME`

```

#ifndef CERT_ALT_NAME_DNS_NAME
#define CERT_ALT_NAME_DNS_NAME 3
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_ALT_NAME_IP_ADDRESS`

```

#ifndef CERT_ALT_NAME_IP_ADDRESS
#define CERT_ALT_NAME_IP_ADDRESS 8
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_CHAIN_REVOCATION_CHECK_CHAIN`

```

#if (defined(__MINGW32__) || defined(CERT_CHAIN_REVOCATION_CHECK_CHAIN)) \
  && !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_STORE_PROV_MEMORY`

```
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
#undef CERT_STORE_PROV_SYSTEM_A
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_STORE_PROV_SYSTEM_A`

```
#undef CERT_STORE_PROV_MEMORY
#undef CERT_STORE_PROV_SYSTEM_A
#undef CERT_STORE_PROV_SYSTEM_W
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CERT_STORE_PROV_SYSTEM_W`

```
#undef CERT_STORE_PROV_SYSTEM_A
#undef CERT_STORE_PROV_SYSTEM_W
#define CERT_STORE_PROV_MEMORY    ((LPCSTR)(size_t)2)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CRYPTO_SETTINGS`

```

typedef struct _CRYPTO_SETTINGS
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CRYPT_DECODE_ALLOC_FLAG`

```

#ifndef CRYPT_DECODE_ALLOC_FLAG
#define CRYPT_DECODE_ALLOC_FLAG 0x8000
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CRYPT_DECODE_NOCOPY_FLAG`

```

#ifndef CRYPT_DECODE_NOCOPY_FLAG
#define CRYPT_DECODE_NOCOPY_FLAG 0x1
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CRYPT_STRING_HEX`

```

#if defined(CryptStringToBinary) && defined(CRYPT_STRING_HEX)   \
  && !defined(DISABLE_SCHANNEL_CLIENT_CERT)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CURL_WINDOWS_APP`

```
#if (defined(__MINGW32__) || defined(CERT_CHAIN_REVOCATION_CHECK_CHAIN)) \
  && !defined(CURL_WINDOWS_APP)
#define HAS_MANUAL_VERIFY_API
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CURLcode`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CredHandle`

```
struct Curl_schannel_cred {
  CredHandle cred_handle;
  TimeStamp time_stamp;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CryptStringToBinary`

```

#if defined(CryptStringToBinary) && defined(CRYPT_STRING_HEX)   \
  && !defined(DISABLE_SCHANNEL_CLIENT_CERT)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `CtxtHandle`

```
struct Curl_schannel_ctxt {
  CtxtHandle ctxt_handle;
  TimeStamp time_stamp;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_cfilter`

```

HCERTSTORE Curl_schannel_get_cached_cert_store(struct Curl_cfilter *cf,
                                               const struct Curl_easy *data);
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_easy`

```
HCERTSTORE Curl_schannel_get_cached_cert_store(struct Curl_cfilter *cf,
                                               const struct Curl_easy *data);

```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_schannel_cred`

```

struct Curl_schannel_cred {
  CredHandle cred_handle;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_schannel_ctxt`

```

struct Curl_schannel_ctxt {
  CtxtHandle ctxt_handle;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_schannel_get_cached_cert_store`

```

HCERTSTORE Curl_schannel_get_cached_cert_store(struct Curl_cfilter *cf,
                                               const struct Curl_easy *data);
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Curl_schannel_set_cached_cert_store`

```

bool Curl_schannel_set_cached_cert_store(struct Curl_cfilter *cf,
                                         const struct Curl_easy *data,
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cached`

```
                                        certificate store */
  HCERTSTORE cert_store;             /* cached certificate store or
                     ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cannot`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cast`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cert`

```
#ifdef HAS_CLIENT_CERT_PATH
  HCERTSTORE client_cert_store;
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cert_store`

```
#ifdef HAS_CLIENT_CERT_PATH
  HCERTSTORE client_cert_store;
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `certificate`

```
  char *CAfile;                      /* CAfile path used to generate
                                        certificate store */
  HCERTSTORE cert_st...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `char`

```
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a part...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `client_cert_store`

```
#ifdef HAS_CLIENT_CERT_PATH
  HCERTSTORE client_cert_store;
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `close_notify`

```
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /* true if connection closed by close_n...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `closed`

```
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /* true if connection closed by close_n...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `connection`

```
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /* true if connection closed by close_n...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `const`

```
HCERTSTORE Curl_schannel_get_cached_cert_store(struct Curl_cfilter *cf,
                                               const struct Curl_easy *data);

```

[↑ Back to docs](schannel_int_h_docs.md)

### `contains`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `conversion`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `created`

```
                                        NULL if none */
  struct curltime time;              /* when the cached store was created */
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cred`

```

struct Curl_schannel_cred {
  CredHandle cred_handle;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `cred_handle`

```
struct Curl_schannel_cred {
  CredHandle cred_handle;
  TimeStamp time_stamp;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `ctxt`

```

struct Curl_schannel_ctxt {
  CtxtHandle ctxt_handle;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `ctxt_handle`

```
struct Curl_schannel_ctxt {
  CtxtHandle ctxt_handle;
  TimeStamp time_stamp;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `curltime`

```
                                        NULL if none */
  struct curltime time;              /* when the cached store was created */
};
```

[↑ Back to docs](schannel_int_h_docs.md)


## D

### `DISABLE_SCHANNEL_CLIENT_CERT`

```
#if defined(CryptStringToBinary) && defined(CRYPT_STRING_HEX)   \
  && !defined(DISABLE_SCHANNEL_CLIENT_CERT)
#define HAS_CLIENT_CERT_PATH
```

[↑ Back to docs](schannel_int_h_docs.md)

### `DWORD`

```
    UNICODE_STRING      strCngAlgId;
    DWORD               cChainingModes;
    PUNICODE_STRING     rgstrChainingModes;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Daniel`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `daniel`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `data`

```

struct schannel_ssl_backend_data {
  struct Curl_schannel_cred *cred;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `decdata_buffer`

```
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a part...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `decdata_length`

```
  SecPkgContext_StreamSizes stream_sizes;
  size_t encdata_length, decdata_length;
  size_t encdata_offset, decdata_offset;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `decdata_offset`

```
  size_t encdata_length, decdata_length;
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `decrypted`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SCHANNEL_INT_H
#define HEADER_CURL_SCHANNEL_INT_H
/***************************************************************************
```

[↑ Back to docs](schannel_int_h_docs.md)

### `defined`

```

#if (defined(__MINGW32__) || defined(CERT_CHAIN_REVOCATION_CHECK_CHAIN)) \
  && !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `digest`

```
struct schannel_cert_share {
  unsigned char *CAinfo_blob_digest; /* CA info blob digest */
  size_t CAinfo_blob_size;           /* CA info blob size ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `doing`

```
  bool recv_connection_closed; /* true if connection closed, regardless how */
  bool recv_renegotiating;     /* true if recv is doing renegotiation *...
```

[↑ Back to docs](schannel_int_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `encdata`

```
  SecPkgContext_StreamSizes stream_sizes;
  size_t encdata_length, decdata_length;
  size_t encdata_offset, decdata_offset;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `encdata_buffer`

```
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a part...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `encdata_is_incomplete`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `encdata_length`

```
  SecPkgContext_StreamSizes stream_sizes;
  size_t encdata_length, decdata_length;
  size_t encdata_offset, decdata_offset;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `encdata_offset`

```
  size_t encdata_length, decdata_length;
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `endif`

```
#define HAS_MANUAL_VERIFY_API
#endif

```

[↑ Back to docs](schannel_int_h_docs.md)

### `enum`

```

typedef enum _eTlsAlgorithmUsage
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `err`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)


## F

### `false`

```
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more bytes into encdata then set this back to false. */
  bool encdata_is...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `for`

```
#if defined(_MSC_VER) && (_MSC_VER <= 1600)
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
```

[↑ Back to docs](schannel_int_h_docs.md)

### `from`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)


## G

### `generate`

```
  size_t CAinfo_blob_size;           /* CA info blob size */
  char *CAfile;                      /* CAfile path used to generate
                    ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `greater`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)


## H

### `HAS_CLIENT_CERT_PATH`

```
  && !defined(DISABLE_SCHANNEL_CLIENT_CERT)
#define HAS_CLIENT_CERT_PATH
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `HAS_MANUAL_VERIFY_API`

```
  && !defined(CURL_WINDOWS_APP)
#define HAS_MANUAL_VERIFY_API
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `HCERTSTORE`

```
    PCCERT_CONTEXT* paCred;
    HCERTSTORE          hRootStore;

```

[↑ Back to docs](schannel_int_h_docs.md)

### `HEADER_CURL_SCHANNEL_INT_H`

```
#ifndef HEADER_CURL_SCHANNEL_INT_H
#define HEADER_CURL_SCHANNEL_INT_H
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `had`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `haxx`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `how`

```
  bool recv_sspi_close_notify; /* true if connection closed by close_notify */
  bool recv_connection_closed; /* true if connection closed, regardless...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `ifdef`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_int_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SCHANNEL_INT_H
#define HEADER_CURL_SCHANNEL_INT_H
```

[↑ Back to docs](schannel_int_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `info`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `int`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `into`

```
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more bytes into encdata then set this back to false. */
  bool encdata_is...
```

[↑ Back to docs](schannel_int_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `key`

```

/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"
```

[↑ Back to docs](schannel_int_h_docs.md)


## L

### `LPCSTR`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `long`

```
  bool encdata_is_incomplete;
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
```

[↑ Back to docs](schannel_int_h_docs.md)


## M

### `MPROTO_SCHANNEL_CERT_SHARE_KEY`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `Marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `manual`

```
#ifdef HAS_MANUAL_VERIFY_API
  bool use_manual_cred_validation; /* true if manual cred validation is used */
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `more`

```
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more bytes into encdata then set this back to false. */
  bool encdata_is...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `multi`

```

/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"
```

[↑ Back to docs](schannel_int_h_docs.md)


## N

### `NULL`

```
  HCERTSTORE cert_store;             /* cached certificate store or
                                        NULL if none */
  struct curltime time;   ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `none`

```
  HCERTSTORE cert_store;             /* cached certificate store or
                                        NULL if none */
  struct curltime time;   ...
```

[↑ Back to docs](schannel_int_h_docs.md)


## O

### `only`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)


## P

### `PCCERT_CONTEXT`

```
    DWORD               cCreds;
    PCCERT_CONTEXT* paCred;
    HCERTSTORE          hRootStore;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `PCRYPTO_SETTINGS`

```
    DWORD               dwMaxBitLength;
} CRYPTO_SETTINGS, * PCRYPTO_SETTINGS;

```

[↑ Back to docs](schannel_int_h_docs.md)

### `PSCH_CREDENTIALS`

```
    PTLS_PARAMETERS     pTlsParameters;
} SCH_CREDENTIALS, * PSCH_CREDENTIALS;

```

[↑ Back to docs](schannel_int_h_docs.md)

### `PTLS_PARAMETERS`

```
    DWORD               dwFlags;
} TLS_PARAMETERS, * PTLS_PARAMETERS;

```

[↑ Back to docs](schannel_int_h_docs.md)

### `PUNICODE_STRING`

```
    DWORD               cChainingModes;
    PUNICODE_STRING     rgstrChainingModes;
    DWORD               dwMinBitLength;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `partial`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `path`

```
  size_t CAinfo_blob_size;           /* CA info blob size */
  char *CAfile;                      /* CAfile path used to generate
                    ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `proto_hash`

```

/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"
```

[↑ Back to docs](schannel_int_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `record`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `recv`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `recv_connection_closed`

```
  bool recv_sspi_close_notify; /* true if connection closed by close_notify */
  bool recv_connection_closed; /* true if connection closed, regardless...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `recv_renegotiating`

```
  bool recv_connection_closed; /* true if connection closed, regardless how */
  bool recv_renegotiating;     /* true if recv is doing renegotiation *...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `recv_sspi_close_notify`

```
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /* true if connection closed by close_n...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `recv_unrecoverable_err`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `refcount`

```
#endif
  int refcount;
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `regardless`

```
  bool recv_sspi_close_notify; /* true if connection closed by close_notify */
  bool recv_connection_closed; /* true if connection closed, regardless...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `renegotiation`

```
  bool recv_connection_closed; /* true if connection closed, regardless how */
  bool recv_renegotiating;     /* true if recv is doing renegotiation *...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `req_flags`

```
  bool encdata_is_incomplete;
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
```

[↑ Back to docs](schannel_int_h_docs.md)

### `ret_flags`

```
  bool encdata_is_incomplete;
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
```

[↑ Back to docs](schannel_int_h_docs.md)


## S

### `SCH_CREDENTIALS`

```

#ifndef SCH_CREDENTIALS_VERSION

```

[↑ Back to docs](schannel_int_h_docs.md)

### `SCH_CREDENTIALS_VERSION`

```

#ifndef SCH_CREDENTIALS_VERSION

```

[↑ Back to docs](schannel_int_h_docs.md)

### `SCH_CRED_MAX_SUPPORTED_ALPN_IDS`

```
#define SCH_CRED_MAX_SUPPORTED_PARAMETERS 16
#define SCH_CRED_MAX_SUPPORTED_ALPN_IDS 16
#define SCH_CRED_MAX_SUPPORTED_CRYPTO_SETTINGS 16
```

[↑ Back to docs](schannel_int_h_docs.md)

### `SCH_CRED_MAX_SUPPORTED_CHAINING_MODES`

```
#define SCH_CRED_MAX_SUPPORTED_CRYPTO_SETTINGS 16
#define SCH_CRED_MAX_SUPPORTED_CHAINING_MODES 16

```

[↑ Back to docs](schannel_int_h_docs.md)

### `SCH_CRED_MAX_SUPPORTED_CRYPTO_SETTINGS`

```
#define SCH_CRED_MAX_SUPPORTED_ALPN_IDS 16
#define SCH_CRED_MAX_SUPPORTED_CRYPTO_SETTINGS 16
#define SCH_CRED_MAX_SUPPORTED_CHAINING_MODES 16
```

[↑ Back to docs](schannel_int_h_docs.md)

### `SCH_CRED_MAX_SUPPORTED_PARAMETERS`

```

#define SCH_CRED_MAX_SUPPORTED_PARAMETERS 16
#define SCH_CRED_MAX_SUPPORTED_ALPN_IDS 16
```

[↑ Back to docs](schannel_int_h_docs.md)

### `SEC_E_INCOMPLETE_MESSAGE`

```
     cannot be decrypted without another recv() (that is, status is
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `SecPkgContext_StreamSizes`

```
  struct Curl_schannel_ctxt *ctxt;
  SecPkgContext_StreamSizes stream_sizes;
  size_t encdata_length, decdata_length;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Stenberg`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `schannel`

```

struct Curl_schannel_cred {
  CredHandle cred_handle;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `schannel_cert_share`

```

struct schannel_cert_share {
  unsigned char *CAinfo_blob_digest; /* CA info blob digest */
```

[↑ Back to docs](schannel_int_h_docs.md)

### `schannel_recv`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `schannel_ssl_backend_data`

```

struct schannel_ssl_backend_data {
  struct Curl_schannel_cred *cred;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `sent_shutdown`

```
#endif
  BIT(sent_shutdown);
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `share`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `size`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `size_t`

```
#undef CERT_STORE_PROV_SYSTEM_W
#define CERT_STORE_PROV_MEMORY    ((LPCSTR)(size_t)2)
#define CERT_STORE_PROV_SYSTEM_A  ((LPCSTR)(size_t)9)
```

[↑ Back to docs](schannel_int_h_docs.md)

### `sni_hostname`

```
  TimeStamp time_stamp;
  TCHAR *sni_hostname;
#ifdef HAS_CLIENT_CERT_PATH
```

[↑ Back to docs](schannel_int_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `status`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `store`

```
#ifdef HAS_CLIENT_CERT_PATH
  HCERTSTORE client_cert_store;
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `stream_sizes`

```
  struct Curl_schannel_ctxt *ctxt;
  SecPkgContext_StreamSizes stream_sizes;
  size_t encdata_length, decdata_length;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `struct`

```

typedef struct _CRYPTO_SETTINGS
{
```

[↑ Back to docs](schannel_int_h_docs.md)


## T

### `TCHAR`

```
  TimeStamp time_stamp;
  TCHAR *sni_hostname;
#ifdef HAS_CLIENT_CERT_PATH
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TLS_PARAMETERS`

```

typedef struct _TLS_PARAMETERS
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TimeStamp`

```
  CredHandle cred_handle;
  TimeStamp time_stamp;
  TCHAR *sni_hostname;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TlsParametersCngAlgUsageCertSig`

```
    TlsParametersCngAlgUsageDigest,
    TlsParametersCngAlgUsageCertSig
} eTlsAlgorithmUsage;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TlsParametersCngAlgUsageCipher`

```
    TlsParametersCngAlgUsageSignature,
    TlsParametersCngAlgUsageCipher,
    TlsParametersCngAlgUsageDigest,
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TlsParametersCngAlgUsageDigest`

```
    TlsParametersCngAlgUsageCipher,
    TlsParametersCngAlgUsageDigest,
    TlsParametersCngAlgUsageCertSig
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TlsParametersCngAlgUsageKeyExchange`

```
{
    TlsParametersCngAlgUsageKeyExchange,
    TlsParametersCngAlgUsageSignature,
```

[↑ Back to docs](schannel_int_h_docs.md)

### `TlsParametersCngAlgUsageSignature`

```
    TlsParametersCngAlgUsageKeyExchange,
    TlsParametersCngAlgUsageSignature,
    TlsParametersCngAlgUsageCipher,
```

[↑ Back to docs](schannel_int_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `that`

```
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `then`

```
     cannot be decrypted without another recv() (that is, status is
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `time`

```
  CredHandle cred_handle;
  TimeStamp time_stamp;
  TCHAR *sni_hostname;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `time_stamp`

```
  CredHandle cred_handle;
  TimeStamp time_stamp;
  TCHAR *sni_hostname;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `tls`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_SCHANNEL_CERT_SHARE_KEY   "tls:schannel:cert:share"

```

[↑ Back to docs](schannel_int_h_docs.md)

### `true`

```
     cannot be decrypted without another recv() (that is, status is
     SEC_E_INCOMPLETE_MESSAGE) then set this true. after an recv() adds
     more ...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `type`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
```

[↑ Back to docs](schannel_int_h_docs.md)

### `typedef`

```

typedef enum _eTlsAlgorithmUsage
{
```

[↑ Back to docs](schannel_int_h_docs.md)


## U

### `UNICODE_STRING`

```
    eTlsAlgorithmUsage  eAlgorithmUsage;
    UNICODE_STRING      strCngAlgId;
    DWORD               cChainingModes;
```

[↑ Back to docs](schannel_int_h_docs.md)

### `USE_SCHANNEL`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_int_h_docs.md)

### `undef`

```
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
#undef CERT_STORE_PROV_MEMORY
#undef CERT_STORE_PROV_SYSTEM_A
```

[↑ Back to docs](schannel_int_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_int_h_docs.md)

### `unrecoverable`

```
  unsigned long req_flags, ret_flags;
  CURLcode recv_unrecoverable_err; /* schannel_recv had an unrecoverable err */
  bool recv_sspi_close_notify; /...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `unsigned`

```
  size_t encdata_offset, decdata_offset;
  unsigned char *encdata_buffer, *decdata_buffer;
  /* encdata_is_incomplete: if encdata contains only a part...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `use_alpn`

```
  bool recv_renegotiating;     /* true if recv is doing renegotiation */
  bool use_alpn; /* true if ALPN is used for this connection */
#ifdef HAS_MA...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `use_manual_cred_validation`

```
#ifdef HAS_MANUAL_VERIFY_API
  bool use_manual_cred_validation; /* true if manual cred validation is used */
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)

### `used`

```
  bool recv_renegotiating;     /* true if recv is doing renegotiation */
  bool use_alpn; /* true if ALPN is used for this connection */
#ifdef HAS_MA...
```

[↑ Back to docs](schannel_int_h_docs.md)


## V

### `validation`

```
#ifdef HAS_MANUAL_VERIFY_API
  bool use_manual_cred_validation; /* true if manual cred validation is used */
#endif
```

[↑ Back to docs](schannel_int_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_int_h_docs.md)

### `Workaround`

```
#if defined(_MSC_VER) && (_MSC_VER <= 1600)
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
```

[↑ Back to docs](schannel_int_h_docs.md)

### `warning`

```
#if defined(_MSC_VER) && (_MSC_VER <= 1600)
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'LPCSTR' of greater size */
```

[↑ Back to docs](schannel_int_h_docs.md)

### `was`

```
                                        NULL if none */
  struct curltime time;              /* when the cached store was created */
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `when`

```
                                        NULL if none */
  struct curltime time;              /* when the cached store was created */
};
```

[↑ Back to docs](schannel_int_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_int_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_int_h_docs.md)

### `without`

```
  /* encdata_is_incomplete: if encdata contains only a partial record that
     cannot be decrypted without another recv() (that is, status is
     SE...
```

[↑ Back to docs](schannel_int_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_int_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_int_h_docs.md)


## _

### `_CRYPTO_SETTINGS`

```

typedef struct _CRYPTO_SETTINGS
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `_HMAPPER`

```
    DWORD               cMappers;
    struct _HMAPPER **aphMappers;

```

[↑ Back to docs](schannel_int_h_docs.md)

### `_SCH_CREDENTIALS`

```

typedef struct _SCH_CREDENTIALS
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `_TLS_PARAMETERS`

```

typedef struct _TLS_PARAMETERS
{
```

[↑ Back to docs](schannel_int_h_docs.md)

### `_eTlsAlgorithmUsage`

```

typedef enum _eTlsAlgorithmUsage
{
```

[↑ Back to docs](schannel_int_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
