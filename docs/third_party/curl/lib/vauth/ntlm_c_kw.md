# Keywords Index: ntlm.c

**Source:** `third_party/curl/lib/vauth/ntlm.c`
**Total Keywords:** 478

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_c_docs.md)

### `API`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `ASCII`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `Although`

```
    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `allocated`

```
    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
    3....
```

[↑ Back to docs](ntlm_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded NTLM type-3 message ready for
 * sending to the recipient using the appropriate compile time crypto ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `alternative`

```

    /* A safer but less compatible alternative is:
     *   Curl_ntlm_core_lm_resp(ntbuffer, &ntlm->nonce[0], lmresp);
```

[↑ Back to docs](ntlm_c_docs.md)

### `always`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `any`

```

      free(ntlm->target_info); /* replace any previous data */
      ntlm->target_info = Curl_memdup(&type2[target_info_offset],
```

[↑ Back to docs](ntlm_c_docs.md)

### `append`

```

  /* We append the binary hashes */
  if(size < (NTLM_BUFSIZE - 0x18)) {
```

[↑ Back to docs](ntlm_c_docs.md)

### `appropriate`

```
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type-3
...
```

[↑ Back to docs](ntlm_c_docs.md)

### `aprintf`

```

  ntlmbuf = aprintf(NTLMSSP_SIGNATURE "%c"
                    "\x01%c%c%c" /* 32-bit type = 1 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)


## B

### `BUILDING_CURL_NTLM_MSGS_C`

```

#define BUILDING_CURL_NTLM_MSGS_C
#include "vauth/vauth.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `bad`

```
         target_info_offset < 48) {
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set i...
```

[↑ Back to docs](ntlm_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_c_docs.md)

### `before`

```
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type-3
...
```

[↑ Back to docs](ntlm_c_docs.md)

### `beginning`

```
    3. A 'long' containing the offset to the start of the buffer in bytes,
       from the beginning of the NTLM message.
*/
```

[↑ Back to docs](ntlm_c_docs.md)

### `being`

```
 * type2ref  [in]     - The type-2 message.
 * ntlm      [in/out] - The NTLM data struct being used and modified.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `big`

```

  /* Create the big type-3 message binary blob */
  size = msnprintf((char *)ntlmbuf, NTLM_BUFSIZE,
```

[↑ Back to docs](ntlm_c_docs.md)

### `binary`

```

  /* Create the big type-3 message binary blob */
  size = msnprintf((char *)ntlmbuf, NTLM_BUFSIZE,
```

[↑ Back to docs](ntlm_c_docs.md)

### `bit`

```

  A 'short' is a 'network short', a little-endian 16-bit unsigned value.

```

[↑ Back to docs](ntlm_c_docs.md)

### `bits`

```
                   0,                /* null-termination */
                   0, 0, 0,          /* type-3 long, the 24 upper bits */

```

[↑ Back to docs](ntlm_c_docs.md)

### `blob`

```

  /* Create the big type-3 message binary blob */
  size = msnprintf((char *)ntlmbuf, NTLM_BUFSIZE,
```

[↑ Back to docs](ntlm_c_docs.md)

### `block`

```
          (48)   OS Version Structure   8 bytes (*)
  32 (48) (56)   Start of data block    (*)
                                        (*) -> Optiona...
```

[↑ Back to docs](ntlm_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_ntlm_supported(void)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `buf`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `buffer`

```

  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:
```

[↑ Back to docs](ntlm_c_docs.md)

### `bufref`

```
static CURLcode ntlm_decode_type2_target(struct Curl_easy *data,
                                         const struct bufref *type2ref,
             ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `byte`

```
#include "curl_gethostname.h"
#include "curl_multibyte.h"
#include "curl_md5.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `bytes`

```

    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
```

[↑ Back to docs](ntlm_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
              "Target Info Offset Len is set incorrect by the peer");
        return CURLE_BAD_CONTENT_ENCODING;
      }
```

[↑ Back to docs](ntlm_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      if(!ntlm->target_info)
        return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](ntlm_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void) data;
```

[↑ Back to docs](ntlm_c_docs.md)

### `CURLcode`

```
 */
static CURLcode ntlm_decode_type2_target(struct Curl_easy *data,
                                         const struct bufref *type2ref,
```

[↑ Back to docs](ntlm_c_docs.md)

### `Challenge`

```
           20    Flags                  long
           24    Challenge              8 bytes
          (32)   Context                8 bytes (two cons...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Clean`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_c_docs.md)

### `Content`

```

          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
```

[↑ Back to docs](ntlm_c_docs.md)

### `Context`

```
           24    Challenge              8 bytes
          (32)   Context                8 bytes (two consecutive longs) (*)
          (40)   Target In...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Create`

```

  /* Create the big type-3 message binary blob */
  size = msnprintf((char *)ntlmbuf, NTLM_BUFSIZE,
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_auth_cleanup_ntlm`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);

```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_auth_create_ntlm_type1_message`

```
/*
 * Curl_auth_create_ntlm_type1_message()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_auth_create_ntlm_type3_message`

```
/*
 * Curl_auth_create_ntlm_type3_message()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_auth_decode_ntlm_type2_message`

```
/*
 * Curl_auth_decode_ntlm_type2_message()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_auth_is_ntlm_supported`

```
/*
 * Curl_auth_is_ntlm_supported()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_bufref_len`

```
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
  size_t type2len = Curl_bufref_len(type2ref);

```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_bufref_memdup`

```
  /* Return the binary blob. */
  result = Curl_bufref_memdup(out, ntlmbuf, size);

```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_bufref_ptr`

```
  unsigned int target_info_offset = 0;
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
  size_t type2len = Curl_bufref_len(type2ref);
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_bufref_set`

```

  Curl_bufref_set(out, ntlmbuf, size, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_easy`

```
 */
static CURLcode ntlm_decode_type2_target(struct Curl_easy *data,
                                         const struct bufref *type2ref,
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_gethostname`

```
     qualified domain name */
  if(Curl_gethostname(host, sizeof(host))) {
    infof(data, "gethostname() failed, continuing without");
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_memdup`

```
      free(ntlm->target_info); /* replace any previous data */
      ntlm->target_info = Curl_memdup(&type2[target_info_offset],
                     ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_nop_stmt`

```
#else
# define DEBUG_OUT(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_lm_resp`

```

    Curl_ntlm_core_lm_resp(ntbuffer, &ntlm->nonce[0], ntresp);

```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_mk_lm_hash`

```

    result = Curl_ntlm_core_mk_lm_hash(passwdp, lmbuffer);
    if(result)
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_mk_lmv2_resp`

```
    /* LMv2 response */
    result = Curl_ntlm_core_mk_lmv2_resp(ntlmv2hash, entropy,
                                         &ntlm->nonce[0], lmresp...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_mk_nt_hash`

```

    result = Curl_ntlm_core_mk_nt_hash(passwdp, ntbuffer);
    if(result)
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_hash`

```

    result = Curl_ntlm_core_mk_ntlmv2_hash(user, userlen, domain, domlen,
                                           ntbuffer, ntlmv2hash);
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_resp`

```
    /* NTLMv2 response */
    result = Curl_ntlm_core_mk_ntlmv2_resp(ntlmv2hash, entropy,
                                           ntlm, &ntlmv2resp...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_rand`

```
       NTLMv2. */
    result = Curl_rand(data, entropy, 8);
    if(result)
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_read16_le`

```
  if(type2len >= 48) {
    target_info_len = Curl_read16_le(&type2[40]);
    target_info_offset = Curl_read32_le(&type2[44]);
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_read32_le`

```
    target_info_len = Curl_read16_le(&type2[40]);
    target_info_offset = Curl_read32_le(&type2[44]);
    if(target_info_len > 0) {
```

[↑ Back to docs](ntlm_c_docs.md)

### `Curl_safefree`

```
  /* Free the target info */
  Curl_safefree(ntlm->target_info);

```

[↑ Back to docs](ntlm_c_docs.md)

### `cannot`

```
    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `char`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `checked`

```
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type-3
...
```

[↑ Back to docs](ntlm_c_docs.md)

### `clean`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);

```

[↑ Back to docs](ntlm_c_docs.md)

### `cleaned`

```
 *
 * ntlm    [in/out] - The NTLM data struct being cleaned up.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `compatible`

```

    /* A safer but less compatible alternative is:
     *   Curl_ntlm_core_lm_resp(ntbuffer, &ntlm->nonce[0], lmresp);
```

[↑ Back to docs](ntlm_c_docs.md)

### `compile`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `consecutive`

```
           24    Challenge              8 bytes
          (32)   Context                8 bytes (two consecutive longs) (*)
          (40)   Target In...
```

[↑ Back to docs](ntlm_c_docs.md)

### `consisting`

```
  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:

```

[↑ Back to docs](ntlm_c_docs.md)

### `const`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `containing`

```

    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
```

[↑ Back to docs](ntlm_c_docs.md)

### `content`

```

    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
```

[↑ Back to docs](ntlm_c_docs.md)

### `continuing`

```
  if(Curl_gethostname(host, sizeof(host))) {
    infof(data, "gethostname() failed, continuing without");
    hostlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `creating`

```
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type-3
...
```

[↑ Back to docs](ntlm_c_docs.md)

### `crypto`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_endian`

```
#include "vauth/ntlm.h"
#include "curl_endian.h"
#include "curl_printf.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_free`

```

  Curl_bufref_set(out, ntlmbuf, size, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_gethostname`

```
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_md5`

```
#include "curl_multibyte.h"
#include "curl_md5.h"
#include "warnless.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_multibyte`

```
#include "curl_gethostname.h"
#include "curl_multibyte.h"
#include "curl_md5.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_ntlm_core`

```
#include "sendf.h"
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_printf`

```
#include "curl_endian.h"
#include "curl_printf.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(size == 64);
  DEBUGASSERT(size == (size_t)lmrespoff);
```

[↑ Back to docs](ntlm_c_docs.md)

### `DEBUG_ME`

```

#define DEBUG_ME 0

```

[↑ Back to docs](ntlm_c_docs.md)

### `DEBUG_OUT`

```
#if DEBUG_ME
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
```

[↑ Back to docs](ntlm_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Description`

```

          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
```

[↑ Back to docs](ntlm_c_docs.md)

### `Domain`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `davenport`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `decode`

```
/*
 * ntlm_decode_type2_target()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `defaults`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_c_docs.md)

### `define`

```

#if defined(USE_NTLM) && !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](ntlm_c_docs.md)

### `defined`

```

#if defined(USE_NTLM) && !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](ntlm_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `dest`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)

### `destination`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)

### `details`

```
/*
 * NTLM details:
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `does`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)

### `domain`

```
  const char *host = "";              /* empty */
  const char *domain = "";            /* empty */
  size_t hostlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `domlen`

```
  size_t hostlen = 0;
  size_t domlen = 0;
  size_t hostoff = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `domoff`

```
  size_t hostoff = 0;
  size_t domoff = hostoff + hostlen;  /* This is 0: remember that host and
                                         domain are e...
```

[↑ Back to docs](ntlm_c_docs.md)

### `dynamic`

```

  free(ntlmv2resp);/* Free the dynamic buffer allocated for NTLMv2 */

```

[↑ Back to docs](ntlm_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `else`

```
}
#else
# define DEBUG_OUT(x) Curl_nop_stmt
```

[↑ Back to docs](ntlm_c_docs.md)

### `empty`

```
  char *ntlmbuf;
  const char *host = "";              /* empty */
  const char *domain = "";            /* empty */
```

[↑ Back to docs](ntlm_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded NTLM type-3 message ready for
 * sending to the recipient using the appropriate compile time crypto ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `endian`

```
#include "vauth/ntlm.h"
#include "curl_endian.h"
#include "curl_printf.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `endif`

```
# define DEBUG_OUT(x) Curl_nop_stmt
#endif

```

[↑ Back to docs](ntlm_c_docs.md)

### `enough`

```
     (memcmp(type2 + 8, type2_marker, sizeof(type2_marker)) != 0)) {
    /* This was not a good enough type-2 message */
    infof(data, "NTLM handsha...
```

[↑ Back to docs](ntlm_c_docs.md)

### `entropy`

```
    unsigned char ntbuffer[0x18];
    unsigned char entropy[8];
    unsigned char ntlmv2hash[0x18];
```

[↑ Back to docs](ntlm_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if NTLM is supported.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `every`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `extended`

```
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are likely supporting also
    ...
```

[↑ Back to docs](ntlm_c_docs.md)


## F

### `FALSE`

```
  unsigned char *ntlmv2resp = NULL;
  bool unicode = (ntlm->flags & NTLMFLAG_NEGOTIATE_UNICODE) ? TRUE : FALSE;
  char host[HOSTNAME_MAX + 1] = "";
```

[↑ Back to docs](ntlm_c_docs.md)

### `FILE`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `Firefox`

```
/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
#define NTLM_HOSTNAME "WORKSTATI...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Flags`

```
           12    Target Name            security buffer
           20    Flags                  long
           24    Challenge              8 bytes
```

[↑ Back to docs](ntlm_c_docs.md)

### `Free`

```

  free(ntlmv2resp);/* Free the dynamic buffer allocated for NTLMv2 */

```

[↑ Back to docs](ntlm_c_docs.md)

### `Full`

```

    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
```

[↑ Back to docs](ntlm_c_docs.md)

### `failed`

```
  if(Curl_gethostname(host, sizeof(host))) {
    infof(data, "gethostname() failed, continuing without");
    hostlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `failf`

```
  if(ntresplen + size > sizeof(ntlmbuf)) {
    failf(data, "incoming NTLM message too big");
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](ntlm_c_docs.md)

### `failure`

```
         target_info_offset < 48) {
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set i...
```

[↑ Back to docs](ntlm_c_docs.md)

### `featuring`

```
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are likely supporting also
    ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `field`

```
                    "\x01%c%c%c" /* 32-bit type = 1 */
                    "%c%c%c%c"   /* 32-bit NTLM flag field */
                    "%c%c"       ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `fill`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)

### `fit`

```

  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `fixed`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `flag`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `flags`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `for`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `format`

```
          (32)   Context                8 bytes (two consecutive longs) (*)
          (40)   Target Information     security buffer (*)
          (48)...
```

[↑ Back to docs](ntlm_c_docs.md)

### `former`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_c_docs.md)

### `fprintf`

```
  if(flags & NTLMFLAG_NEGOTIATE_UNICODE)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_UNICODE ");
  if(flags & NTLMFLAG_NEGOTIATE_OEM)
```

[↑ Back to docs](ntlm_c_docs.md)

### `free`

```

      free(ntlm->target_info); /* replace any previous data */
      ntlm->target_info = Curl_memdup(&type2[target_info_offset],
```

[↑ Back to docs](ntlm_c_docs.md)

### `from`

```
    3. A 'long' containing the offset to the start of the buffer in bytes,
       from the beginning of the NTLM message.
*/
```

[↑ Back to docs](ntlm_c_docs.md)

### `fully`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_c_docs.md)


## G

### `Get`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)

### `generate`

```
 *
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
```

[↑ Back to docs](ntlm_c_docs.md)

### `gethostname`

```
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `given`

```
 * checked * for validity before the appropriate data for creating a type-3
 * message is * written to the given NTLM data structure.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `good`

```
     (memcmp(type2 + 8, type2_marker, sizeof(type2_marker)) != 0)) {
    /* This was not a good enough type-2 message */
    infof(data, "NTLM handsha...
```

[↑ Back to docs](ntlm_c_docs.md)


## H

### `HOSTNAME_MAX`

```
  bool unicode = (ntlm->flags & NTLMFLAG_NEGOTIATE_UNICODE) ? TRUE : FALSE;
  char host[HOSTNAME_MAX + 1] = "";
  const char *user;
```

[↑ Back to docs](ntlm_c_docs.md)

### `Header`

```
    fprintf(stderr, "\n****\n");
    fprintf(stderr, "**** Header %s\n ", header);
  });
```

[↑ Back to docs](ntlm_c_docs.md)

### `handle`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `handled`

```
 *
 * Returns TRUE as NTLM as handled by libcurl.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `handshake`

```
         target_info_offset < 48) {
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set i...
```

[↑ Back to docs](ntlm_c_docs.md)

### `hashes`

```

  /* We append the binary hashes */
  if(size < (NTLM_BUFSIZE - 0x18)) {
```

[↑ Back to docs](ntlm_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `header`

```
  DEBUG_OUT({
    fprintf(stderr, "**** TYPE2 header flags=0x%08.8lx ", ntlm->flags);
    ntlm_print_flags(stderr, ntlm->flags);
```

[↑ Back to docs](ntlm_c_docs.md)

### `here`

```
    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `host`

```
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `hostlen`

```
  const char *domain = "";            /* empty */
  size_t hostlen = 0;
  size_t domlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `hostname`

```
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `hostoff`

```
  size_t domlen = 0;
  size_t hostoff = 0;
  size_t domoff = hostoff + hostlen;  /* This is 0: remember that host and
```

[↑ Back to docs](ntlm_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Index`

```

          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
```

[↑ Back to docs](ntlm_c_docs.md)

### `Info`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Information`

```
          (32)   Context                8 bytes (two consecutive longs) (*)
          (40)   Target Information     security buffer (*)
          (48)...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Initial`

```

  /* Initial packet length */
  size = 32 + hostlen + domlen;
```

[↑ Back to docs](ntlm_c_docs.md)

### `ifndef`

```

#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
```

[↑ Back to docs](ntlm_c_docs.md)

### `imap`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `incoming`

```
  if(ntresplen + size > sizeof(ntlmbuf)) {
    failf(data, "incoming NTLM message too big");
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](ntlm_c_docs.md)

### `incorrect`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `info`

```
 *
 * This is used to decode the "target info" in the NTLM type-2 message
 * received.
```

[↑ Back to docs](ntlm_c_docs.md)

### `infof`

```
         target_info_offset < 48) {
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set i...
```

[↑ Back to docs](ntlm_c_docs.md)

### `initialise`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_c_docs.md)

### `innovation`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `int`

```
#include "curl_endian.h"
#include "curl_printf.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `integer`

```

  /* ntresplen + size should not be risking an integer overflow here */
  if(ntresplen + size > sizeof(ntlmbuf)) {
```

[↑ Back to docs](ntlm_c_docs.md)


## J

### `java`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](ntlm_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Key`

```
           44    Workstation Name       security buffer
          (52)   Session Key            security buffer (*)
          (60)   Flags            ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `key`

```

                   "%c%c"  /* session key length (unknown purpose) */
                   "%c%c"  /* session key allocated space (unknown purpose) */
```

[↑ Back to docs](ntlm_c_docs.md)


## L

### `LMv2`

```
            8    NTLM Message Type      long (0x03000000)
           12    LM/LMv2 Response       security buffer
           20    NTLM/NTLMv2 Respons...
```

[↑ Back to docs](ntlm_c_docs.md)

### `LONGQUARTET`

```

                    LONGQUARTET(NTLMFLAG_NEGOTIATE_OEM |
                                NTLMFLAG_REQUEST_TARGET |
```

[↑ Back to docs](ntlm_c_docs.md)

### `LanManager`

```

                   "%c%c"  /* LanManager length */
                   "%c%c"  /* LanManager allocated space */
```

[↑ Back to docs](ntlm_c_docs.md)

### `Len`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `leak`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `leftovers`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_c_docs.md)

### `len`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `length`

```

    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
```

[↑ Back to docs](ntlm_c_docs.md)

### `less`

```
#include "curl_md5.h"
#include "warnless.h"
#include "rand.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `libcurl`

```
 *
 * Returns TRUE as NTLM as handled by libcurl.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `like`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)

### `likely`

```
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are likely supporting also
    ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `little`

```

  A 'short' is a 'network short', a little-endian 16-bit unsigned value.

```

[↑ Back to docs](ntlm_c_docs.md)

### `lmbuffer`

```
    unsigned char ntbuffer[0x18];
    unsigned char lmbuffer[0x18];

```

[↑ Back to docs](ntlm_c_docs.md)

### `lmresp`

```
  unsigned char ntlmbuf[NTLM_BUFSIZE];
  unsigned int lmrespoff;
  unsigned char lmresp[24]; /* fixed-size */
```

[↑ Back to docs](ntlm_c_docs.md)

### `lmrespoff`

```
  unsigned char ntlmbuf[NTLM_BUFSIZE];
  unsigned int lmrespoff;
  unsigned char lmresp[24]; /* fixed-size */
```

[↑ Back to docs](ntlm_c_docs.md)

### `local`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `long`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `longs`

```
           24    Challenge              8 bytes
          (32)   Context                8 bytes (two consecutive longs) (*)
          (40)   Target In...
```

[↑ Back to docs](ntlm_c_docs.md)


## M

### `Make`

```

  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `Message`

```
                                        (0x4e544c4d53535000)
            8    NTLM Message Type      long (0x02000000)
           12    Target Name   ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `machine`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `memcmp`

```
  if((type2len < 32) ||
     (memcmp(type2, NTLMSSP_SIGNATURE, 8) != 0) ||
     (memcmp(type2 + 8, type2_marker, sizeof(type2_marker)) != 0)) {
```

[↑ Back to docs](ntlm_c_docs.md)

### `memcpy`

```
  ntlm->flags = Curl_read32_le(&type2[20]);
  memcpy(ntlm->nonce, &type2[24], 8);

```

[↑ Back to docs](ntlm_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `memset`

```

  memset(lmresp, 0, sizeof(lmresp));
  memset(ntresp, 0, sizeof(ntresp));
```

[↑ Back to docs](ntlm_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `message`

```
 *
 * This is used to decode the "target info" in the NTLM type-2 message
 * received.
```

[↑ Back to docs](ntlm_c_docs.md)

### `modified`

```
 * type2ref  [in]     - The type-2 message.
 * ntlm      [in/out] - The NTLM data struct being used and modified.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `msnprintf`

```
#else
  (void)msnprintf(host, sizeof(host), "%s", NTLM_HOSTNAME);
  hostlen = sizeof(NTLM_HOSTNAME)-1;
```

[↑ Back to docs](ntlm_c_docs.md)


## N

### `NTLM`

```

#if defined(USE_NTLM) && !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_128`

```
    fprintf(handle, "NTLMFLAG_UNKNOWN_28 ");
  if(flags & NTLMFLAG_NEGOTIATE_128)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_128 ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_56`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_KEY_EXCHANGE ");
  if(flags & NTLMFLAG_NEGOTIATE_56)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_56 ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_ALWAYS_SIGN`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_LOCAL_CALL ");
  if(flags & NTLMFLAG_NEGOTIATE_ALWAYS_SIGN)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_ALWAYS_SIG...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_ANONYMOUS`

```
    fprintf(handle, "NTLMFLAG_UNKNOWN_10 ");
  if(flags & NTLMFLAG_NEGOTIATE_ANONYMOUS)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_ANONYMOUS ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_SEAL ");
  if(flags & NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_DATAGRAM_STYL...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_ANONYMOUS ");
  if(flags & NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_DOMAIN_...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_KEY_EXCHANGE`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_128 ");
  if(flags & NTLMFLAG_NEGOTIATE_KEY_EXCHANGE)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_KEY_EXCHANGE ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_LM_KEY`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE ");
  if(flags & NTLMFLAG_NEGOTIATE_LM_KEY)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_LM_KEY ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_LOCAL_CALL`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_WORKSTATION_SUPPLIED ");
  if(flags & NTLMFLAG_NEGOTIATE_LOCAL_CALL)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_L...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_NTLM2_KEY`

```
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_SHARE ");
  if(flags & NTLMFLAG_NEGOTIATE_NTLM2_KEY)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_NTLM2_KEY ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_NTLM_KEY`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_LM_KEY ");
  if(flags & NTLMFLAG_NEGOTIATE_NTLM_KEY)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_NTLM_KEY ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_OEM`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_UNICODE ");
  if(flags & NTLMFLAG_NEGOTIATE_OEM)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_OEM ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_SEAL`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_SIGN ");
  if(flags & NTLMFLAG_NEGOTIATE_SEAL)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_SEAL ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_SIGN`

```
    fprintf(handle, "NTLMFLAG_UNKNOWN_3 ");
  if(flags & NTLMFLAG_NEGOTIATE_SIGN)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_SIGN ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_TARGET_INFO`

```
    fprintf(handle, "NTLMFLAG_REQUEST_NONNT_SESSION_KEY ");
  if(flags & NTLMFLAG_NEGOTIATE_TARGET_INFO)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_TARGE...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_UNICODE`

```
{
  if(flags & NTLMFLAG_NEGOTIATE_UNICODE)
    fprintf(handle, "NTLMFLAG_NEGOTIATE_UNICODE ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_NEGOTIATE_WORKSTATION_SUPPLIED`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED ");
  if(flags & NTLMFLAG_NEGOTIATE_WORKSTATION_SUPPLIED)
    fprintf(handle, "NTLMFLAG_NEGOTI...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_REQUEST_ACCEPT_RESPONSE`

```
    fprintf(handle, "NTLMFLAG_REQUEST_INIT_RESPONSE ");
  if(flags & NTLMFLAG_REQUEST_ACCEPT_RESPONSE)
    fprintf(handle, "NTLMFLAG_REQUEST_ACCEPT_RE...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_REQUEST_INIT_RESPONSE`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_NTLM2_KEY ");
  if(flags & NTLMFLAG_REQUEST_INIT_RESPONSE)
    fprintf(handle, "NTLMFLAG_REQUEST_INIT_RESPONSE...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_REQUEST_NONNT_SESSION_KEY`

```
    fprintf(handle, "NTLMFLAG_REQUEST_ACCEPT_RESPONSE ");
  if(flags & NTLMFLAG_REQUEST_NONNT_SESSION_KEY)
    fprintf(handle, "NTLMFLAG_REQUEST_NONNT...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_REQUEST_TARGET`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_OEM ");
  if(flags & NTLMFLAG_REQUEST_TARGET)
    fprintf(handle, "NTLMFLAG_REQUEST_TARGET ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_TARGET_TYPE_DOMAIN`

```
    fprintf(handle, "NTLMFLAG_NEGOTIATE_ALWAYS_SIGN ");
  if(flags & NTLMFLAG_TARGET_TYPE_DOMAIN)
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_DOMAIN ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_TARGET_TYPE_SERVER`

```
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_DOMAIN ");
  if(flags & NTLMFLAG_TARGET_TYPE_SERVER)
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_SERVER ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_TARGET_TYPE_SHARE`

```
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_SERVER ");
  if(flags & NTLMFLAG_TARGET_TYPE_SHARE)
    fprintf(handle, "NTLMFLAG_TARGET_TYPE_SHARE ");
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_10`

```
  if(flags & (1<<10))
    fprintf(handle, "NTLMFLAG_UNKNOWN_10 ");
  if(flags & NTLMFLAG_NEGOTIATE_ANONYMOUS)
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_24`

```
  if(flags & (1<<24))
    fprintf(handle, "NTLMFLAG_UNKNOWN_24 ");
  if(flags & (1<<25))
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_25`

```
  if(flags & (1<<25))
    fprintf(handle, "NTLMFLAG_UNKNOWN_25 ");
  if(flags & (1<<26))
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_26`

```
  if(flags & (1<<26))
    fprintf(handle, "NTLMFLAG_UNKNOWN_26 ");
  if(flags & (1<<27))
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_27`

```
  if(flags & (1<<27))
    fprintf(handle, "NTLMFLAG_UNKNOWN_27 ");
  if(flags & (1<<28))
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_28`

```
  if(flags & (1<<28))
    fprintf(handle, "NTLMFLAG_UNKNOWN_28 ");
  if(flags & NTLMFLAG_NEGOTIATE_128)
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMFLAG_UNKNOWN_3`

```
  if(flags & (1<<3))
    fprintf(handle, "NTLMFLAG_UNKNOWN_3 ");
  if(flags & NTLMFLAG_NEGOTIATE_SIGN)
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMSSP`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMSSP_SIGNATURE`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLM_BUFSIZE`

```
  size_t size;
  unsigned char ntlmbuf[NTLM_BUFSIZE];
  unsigned int lmrespoff;
```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLM_HOSTNAME`

```
   name. Copy the name used by Firefox. */
#define NTLM_HOSTNAME "WORKSTATION"

```

[↑ Back to docs](ntlm_c_docs.md)

### `NTLMv2`

```
           12    LM/LMv2 Response       security buffer
           20    NTLM/NTLMv2 Response   security buffer
           28    Target Name          ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `NULL`

```
  unsigned char *ptr_ntresp = &ntresp[0];
  unsigned char *ntlmv2resp = NULL;
  bool unicode = (ntlm->flags & NTLMFLAG_NEGOTIATE_UNICODE) ? TRUE : FAL...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Name`

```
            8    NTLM Message Type      long (0x02000000)
           12    Target Name            security buffer
           20    Flags              ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Null`

```
          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
                              ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `name`

```
#include "curl_ntlm_core.h"
#include "curl_gethostname.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `negotiated`

```
    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `net`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `network`

```

  A 'short' is a 'network short', a little-endian 16-bit unsigned value.

```

[↑ Back to docs](ntlm_c_docs.md)

### `nonce`

```
  ntlm->flags = Curl_read32_le(&type2[20]);
  memcpy(ntlm->nonce, &type2[24], 8);

```

[↑ Back to docs](ntlm_c_docs.md)

### `not`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `notes`

```
/*
  NTLM message structure notes:

```

[↑ Back to docs](ntlm_c_docs.md)

### `ntbuffer`

```
  if(ntlm->flags & NTLMFLAG_NEGOTIATE_NTLM2_KEY) {
    unsigned char ntbuffer[0x18];
    unsigned char entropy[8];
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlm`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlm_decode_type2_target`

```
/*
 * ntlm_decode_type2_target()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlm_print_flags`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlm_print_hex`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlmbuf`

```

  char *ntlmbuf;
  const char *host = "";              /* empty */
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlmdata`

```
                                         const struct bufref *type2ref,
                                         struct ntlmdata *ntlm)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlmv2hash`

```
    unsigned char entropy[8];
    unsigned char ntlmv2hash[0x18];

```

[↑ Back to docs](ntlm_c_docs.md)

### `ntlmv2resp`

```
  unsigned char *ptr_ntresp = &ntresp[0];
  unsigned char *ntlmv2resp = NULL;
  bool unicode = (ntlm->flags & NTLMFLAG_NEGOTIATE_UNICODE) ? TRUE : FAL...
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntresp`

```
  unsigned char lmresp[24]; /* fixed-size */
  unsigned int ntrespoff;
  unsigned int ntresplen = 24;
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntresplen`

```
  unsigned int ntrespoff;
  unsigned int ntresplen = 24;
  unsigned char ntresp[24]; /* fixed-size */
```

[↑ Back to docs](ntlm_c_docs.md)

### `ntrespoff`

```
  unsigned char lmresp[24]; /* fixed-size */
  unsigned int ntrespoff;
  unsigned int ntresplen = 24;
```

[↑ Back to docs](ntlm_c_docs.md)

### `null`

```

                   0,                /* null-termination */
                   0, 0, 0,          /* type-3 long, the 24 upper bits */
```

[↑ Back to docs](ntlm_c_docs.md)


## O

### `Offset`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Optional`

```
  32 (48) (56)   Start of data block    (*)
                                        (*) -> Optional
  */
```

[↑ Back to docs](ntlm_c_docs.md)

### `offset`

```
  unsigned short target_info_len = 0;
  unsigned int target_info_offset = 0;
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
```

[↑ Back to docs](ntlm_c_docs.md)

### `one`

```
  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:

```

[↑ Back to docs](ntlm_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `order`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `other`

```
/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
static void unicodecpy(unsigned char *dest, const char...
```

[↑ Back to docs](ntlm_c_docs.md)

### `our`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `out`

```
 * type2ref  [in]     - The type-2 message.
 * ntlm      [in/out] - The NTLM data struct being used and modified.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `overflow`

```

  /* ntresplen + size should not be risking an integer overflow here */
  if(ntresplen + size > sizeof(ntlmbuf)) {
```

[↑ Back to docs](ntlm_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `packet`

```

  /* Initial packet length */
  size = 32 + hostlen + domlen;
```

[↑ Back to docs](ntlm_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `passwdp`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `password`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `peer`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_c_docs.md)

### `platform`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `point`

```

  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:
```

[↑ Back to docs](ntlm_c_docs.md)

### `pop`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_c_docs.md)

### `previous`

```

      free(ntlm->target_info); /* replace any previous data */
      ntlm->target_info = Curl_memdup(&type2[target_info_offset],
```

[↑ Back to docs](ntlm_c_docs.md)

### `provide`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `ptr_ntresp`

```
  unsigned char ntresp[24]; /* fixed-size */
  unsigned char *ptr_ntresp = &ntresp[0];
  unsigned char *ntlmv2resp = NULL;
```

[↑ Back to docs](ntlm_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `purpose`

```

                   "%c%c"  /* session key length (unknown purpose) */
                   "%c%c"  /* session key allocated space (unknown purpose) */
```

[↑ Back to docs](ntlm_c_docs.md)


## Q

### `qualified`

```
#ifndef NTLM_HOSTNAME
  /* Get the machine's un-qualified hostname as NTLM does not like the fully
     qualified domain name */
```

[↑ Back to docs](ntlm_c_docs.md)


## R

### `Reset`

```

  /* Reset any variables */
  ntlm->target_info_len = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `Response`

```
            8    NTLM Message Type      long (0x03000000)
           12    LM/LMv2 Response       security buffer
           20    NTLM/NTLMv2 Respons...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Return`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `rand`

```
#include "warnless.h"
#include "rand.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `raw`

```
 *
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type...
```

[↑ Back to docs](ntlm_c_docs.md)

### `ready`

```
 *
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
```

[↑ Back to docs](ntlm_c_docs.md)

### `real`

```

/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `recipient`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `regardless`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `remember`

```
  size_t hostoff = 0;
  size_t domoff = hostoff + hostlen;  /* This is 0: remember that host and
                                         domain are e...
```

[↑ Back to docs](ntlm_c_docs.md)

### `replace`

```

      free(ntlm->target_info); /* replace any previous data */
      ntlm->target_info = Curl_memdup(&type2[target_info_offset],
```

[↑ Back to docs](ntlm_c_docs.md)

### `represents`

```

  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:
```

[↑ Back to docs](ntlm_c_docs.md)

### `response`

```

    /* LMv2 response */
    result = Curl_ntlm_core_mk_lmv2_resp(ntlmv2hash, entropy,
```

[↑ Back to docs](ntlm_c_docs.md)

### `result`

```

  CURLcode result = CURLE_OK;
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
```

[↑ Back to docs](ntlm_c_docs.md)

### `return`

```
              "Target Info Offset Len is set incorrect by the peer");
        return CURLE_BAD_CONTENT_ENCODING;
      }
```

[↑ Back to docs](ntlm_c_docs.md)

### `risking`

```

  /* ntresplen + size should not be risking an integer overflow here */
  if(ntresplen + size > sizeof(ntlmbuf)) {
```

[↑ Back to docs](ntlm_c_docs.md)


## S

### `SHORTPAIR`

```
                                NTLMFLAG_NEGOTIATE_ALWAYS_SIGN),
                    SHORTPAIR(domlen),
                    SHORTPAIR(domlen),
```

[↑ Back to docs](ntlm_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `See`

```
     *   Curl_ntlm_core_lm_resp(ntbuffer, &ntlm->nonce[0], lmresp);
     * See https://davenport.sourceforge.net/ntlm.html#ntlmVersion2 */
  }
```

[↑ Back to docs](ntlm_c_docs.md)

### `Session`

```
           44    Workstation Name       security buffer
          (52)   Session Key            security buffer (*)
          (60)   Flags            ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Signature`

```
          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
                              ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Start`

```
          (48)   OS Version Structure   8 bytes (*)
  32 (48) (56)   Start of data block    (*)
                                        (*) -> Optiona...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `Structure`

```
          (40)   Target Information     security buffer (*)
          (48)   OS Version Structure   8 bytes (*)
  32 (48) (56)   Start of data block  ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `Supplied`

```
        12    Flags                  long
       (16)   Supplied Domain        security buffer (*)
       (24)   Supplied Workstation   security buffe...
```

[↑ Back to docs](ntlm_c_docs.md)

### `safer`

```

    /* A safer but less compatible alternative is:
     *   Curl_ntlm_core_lm_resp(ntbuffer, &ntlm->nonce[0], lmresp);
```

[↑ Back to docs](ntlm_c_docs.md)

### `security`

```

  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:
```

[↑ Back to docs](ntlm_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "curl_ntlm_core.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `sending`

```
 *
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
```

[↑ Back to docs](ntlm_c_docs.md)

### `servers`

```
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are likely supporting also
    ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `service`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_c_docs.md)

### `session`

```
 *
 * data      [in]     - The session handle.
 * type2ref  [in]     - The type-2 message.
```

[↑ Back to docs](ntlm_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `short`

```
{
  unsigned short target_info_len = 0;
  unsigned int target_info_offset = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `shorts`

```
  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:

```

[↑ Back to docs](ntlm_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `signature`

```

/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"
```

[↑ Back to docs](ntlm_c_docs.md)

### `size`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `size_t`

```

static void ntlm_print_hex(FILE *handle, const char *buf, size_t len)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `sizeof`

```
     (memcmp(type2, NTLMSSP_SIGNATURE, 8) != 0) ||
     (memcmp(type2 + 8, type2_marker, sizeof(type2_marker)) != 0)) {
    /* This was not a good eno...
```

[↑ Back to docs](ntlm_c_docs.md)

### `smtp`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `source`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `sourceforge`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](ntlm_c_docs.md)

### `space`

```
    1. A 'short' containing the length of the buffer content in bytes.
    2. A 'short' containing the allocated space for the buffer in bytes.
    3....
```

[↑ Back to docs](ntlm_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the NTLM specific data.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `src`

```
   other destination byte! */
static void unicodecpy(unsigned char *dest, const char *src, size_t length)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `start`

```
    2. A 'short' containing the allocated space for the buffer in bytes.
    3. A 'long' containing the offset to the start of the buffer in bytes,
  ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `static`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `stderr`

```

  fprintf(stderr, "0x");
  while(len-- > 0)
```

[↑ Back to docs](ntlm_c_docs.md)

### `storage`

```
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `strchr`

```
  memset(ntresp, 0, sizeof(ntresp));
  user = strchr(userp, '\\');
  if(!user)
```

[↑ Back to docs](ntlm_c_docs.md)

### `strdup`

```
#include "vtls/vtls.h"
#include "strdup.h"

```

[↑ Back to docs](ntlm_c_docs.md)

### `string`

```
                    "%s"         /* hostname */
                    "%s",        /* domain string */
                    0,           /* trailing zero...
```

[↑ Back to docs](ntlm_c_docs.md)

### `strings`

```

  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
```

[↑ Back to docs](ntlm_c_docs.md)

### `strlen`

```

  userlen = strlen(user);

```

[↑ Back to docs](ntlm_c_docs.md)

### `struct`

```
 * type2ref  [in]     - The type-2 message.
 * ntlm      [in/out] - The NTLM data struct being used and modified.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `structure`

```
/*
  NTLM message structure notes:

```

[↑ Back to docs](ntlm_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `such`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_ntlm_supported()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `supporting`

```
       Although this cannot be negotiated, it is used here if available, as
       servers featuring extended security are likely supporting also
    ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `sure`

```

  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
```

[↑ Back to docs](ntlm_c_docs.md)


## T

### `TRUE`

```
 *
 * Returns TRUE as NTLM as handled by libcurl.
 */
```

[↑ Back to docs](ntlm_c_docs.md)

### `TYPE1`

```
  DEBUG_OUT({
    fprintf(stderr, "* TYPE1 header flags=0x%02.2x%02.2x%02.2x%02.2x "
            "0x%08.8x ",
```

[↑ Back to docs](ntlm_c_docs.md)

### `TYPE2`

```
  DEBUG_OUT({
    fprintf(stderr, "**** TYPE2 header flags=0x%08.8lx ", ntlm->flags);
    ntlm_print_flags(stderr, ntlm->flags);
```

[↑ Back to docs](ntlm_c_docs.md)

### `TYPE3`

```
  DEBUG_OUT({
    fprintf(stderr, "**** TYPE3 header lmresp=");
    ntlm_print_hex(stderr, (char *)&ntlmbuf[lmrespoff], 0x18);
```

[↑ Back to docs](ntlm_c_docs.md)

### `Target`

```
        infof(data, "NTLM handshake failure (bad type-2 message). "
              "Target Info Offset Len is set incorrect by the peer");
        retu...
```

[↑ Back to docs](ntlm_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `Type`

```
                                        (0x4e544c4d53535000)
            8    NTLM Message Type      long (0x02000000)
           12    Target Name   ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `target`

```
/*
 * ntlm_decode_type2_target()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `target_info`

```
{
  unsigned short target_info_len = 0;
  unsigned int target_info_offset = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `target_info_len`

```
{
  unsigned short target_info_len = 0;
  unsigned int target_info_offset = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `target_info_offset`

```
  unsigned short target_info_len = 0;
  unsigned int target_info_offset = 0;
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
```

[↑ Back to docs](ntlm_c_docs.md)

### `terminated`

```
          Index  Description            Content
            0    NTLMSSP Signature      Null-terminated ASCII "NTLMSSP"
                              ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `termination`

```

                   0,                /* null-termination */
                   0, 0, 0,          /* type-3 long, the 24 upper bits */
```

[↑ Back to docs](ntlm_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `that`

```
  size_t hostoff = 0;
  size_t domoff = hostoff + hostlen;  /* This is 0: remember that host and
                                         domain are e...
```

[↑ Back to docs](ntlm_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `them`

```
  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
  if(size + userlen + domlen + hostlen >= N...
```

[↑ Back to docs](ntlm_c_docs.md)

### `there`

```
  /* Make sure that the domain, user and host strings fit in the
     buffer before we copy them there. */
  if(size + userlen + domlen + hostlen >= N...
```

[↑ Back to docs](ntlm_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)

### `time`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `too`

```
  if(ntresplen + size > sizeof(ntlmbuf)) {
    failf(data, "incoming NTLM message too big");
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](ntlm_c_docs.md)

### `trailing`

```
                    "%s",        /* domain string */
                    0,           /* trailing zero */
                    0, 0, 0,     /* part of ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `triplet`

```

  A 'security buffer' represents a triplet used to point to a buffer,
  consisting of two shorts and one long:
```

[↑ Back to docs](ntlm_c_docs.md)

### `twice`

```

                   SHORTPAIR(0x18),  /* LanManager response length, twice */
                   SHORTPAIR(0x18),
```

[↑ Back to docs](ntlm_c_docs.md)

### `two`

```

  A 'short' is a 'network short', a little-endian 16-bit unsigned value.

```

[↑ Back to docs](ntlm_c_docs.md)

### `type`

```
/*
 * ntlm_decode_type2_target()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `type2`

```
/*
 * ntlm_decode_type2_target()
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `type2_marker`

```
{
  static const char type2_marker[] = { 0x02, 0x00, 0x00, 0x00 };

```

[↑ Back to docs](ntlm_c_docs.md)

### `type2len`

```
  const unsigned char *type2 = Curl_bufref_ptr(type2ref);
  size_t type2len = Curl_bufref_len(type2ref);

```

[↑ Back to docs](ntlm_c_docs.md)

### `type2ref`

```
 * data      [in]     - The session handle.
 * type2ref  [in]     - The type-2 message.
 * ntlm      [in/out] - The NTLM data struct being used and mo...
```

[↑ Back to docs](ntlm_c_docs.md)


## U

### `USE_NTLM`

```

#if defined(USE_NTLM) && !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](ntlm_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_NTLM) && !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](ntlm_c_docs.md)

### `User`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `unicode`

```
   other destination byte! */
static void unicodecpy(unsigned char *dest, const char *src, size_t length)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `unicodecpy`

```
   other destination byte! */
static void unicodecpy(unsigned char *dest, const char *src, size_t length)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `unknown`

```

                   "%c%c"  /* session key length (unknown purpose) */
                   "%c%c"  /* session key allocated space (unknown purpose) */
```

[↑ Back to docs](ntlm_c_docs.md)

### `unsigned`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `upper`

```
                   0,                /* null-termination */
                   0, 0, 0,          /* type-3 long, the 24 upper bits */

```

[↑ Back to docs](ntlm_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `used`

```
/* The fixed hostname we provide, in order to not leak our real local host
   name. Copy the name used by Firefox. */
#define NTLM_HOSTNAME "WORKSTATI...
```

[↑ Back to docs](ntlm_c_docs.md)

### `user`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_c_docs.md)

### `userlen`

```
  size_t hostlen = 0;
  size_t userlen = 0;
  size_t domlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `username`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_c_docs.md)

### `useroff`

```
  size_t hostoff = 0;
  size_t useroff = 0;
  size_t domoff = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `userp`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_c_docs.md)

### `using`

```
 * This is used to generate an NTLM type-1 message ready for sending to the
 * recipient using the appropriate compile time crypto API.
 *
```

[↑ Back to docs](ntlm_c_docs.md)


## V

### `Version`

```
          (40)   Target Information     security buffer (*)
          (48)   OS Version Structure   8 bytes (*)
  32 (48) (56)   Start of data block  ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `validity`

```
 * This is used to decode an NTLM type-2 message. The raw NTLM message is
 * checked * for validity before the appropriate data for creating a type-3
...
```

[↑ Back to docs](ntlm_c_docs.md)

### `value`

```

  A 'short' is a 'network short', a little-endian 16-bit unsigned value.

```

[↑ Back to docs](ntlm_c_docs.md)

### `variables`

```

  /* Reset any variables */
  ntlm->target_info_len = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `vauth`

```
#define BUILDING_CURL_NTLM_MSGS_C
#include "vauth/vauth.h"
#include "vauth/ntlm.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `version`

```

    /* Full NTLM version 2
       Although this cannot be negotiated, it is used here if available, as
```

[↑ Back to docs](ntlm_c_docs.md)

### `void`

```
# define DEBUG_OUT(x) x
static void ntlm_print_flags(FILE *handle, unsigned long flags)
{
```

[↑ Back to docs](ntlm_c_docs.md)

### `vtls`

```
#include "rand.h"
#include "vtls/vtls.h"
#include "strdup.h"
```

[↑ Back to docs](ntlm_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_c_docs.md)

### `WORKSTATION`

```
   name. Copy the name used by Firefox. */
#define NTLM_HOSTNAME "WORKSTATION"

```

[↑ Back to docs](ntlm_c_docs.md)

### `Workstation`

```
       (16)   Supplied Domain        security buffer (*)
       (24)   Supplied Workstation   security buffer (*)
       (32)   OS Version Structure  ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `warnless`

```
#include "curl_md5.h"
#include "warnless.h"
#include "rand.h"
```

[↑ Back to docs](ntlm_c_docs.md)

### `was`

```
     (memcmp(type2 + 8, type2_marker, sizeof(type2_marker)) != 0)) {
    /* This was not a good enough type-2 message */
    infof(data, "NTLM handsha...
```

[↑ Back to docs](ntlm_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_c_docs.md)

### `while`

```
  fprintf(stderr, "0x");
  while(len-- > 0)
    fprintf(stderr, "%02.2x", (unsigned int)*p++);
```

[↑ Back to docs](ntlm_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_c_docs.md)

### `without`

```
  if(Curl_gethostname(host, sizeof(host))) {
    infof(data, "gethostname() failed, continuing without");
    hostlen = 0;
```

[↑ Back to docs](ntlm_c_docs.md)

### `written`

```
 * checked * for validity before the appropriate data for creating a type-3
 * message is * written to the given NTLM data structure.
 *
```

[↑ Back to docs](ntlm_c_docs.md)

### `www`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](ntlm_c_docs.md)


## X

### `x01`

```
                                     (0x4e544c4d53535000)
         8    NTLM Message Type      long (0x01000000)
        12    Flags                  ...
```

[↑ Back to docs](ntlm_c_docs.md)

### `x03`

```
                                        (0x4e544c4d53535000)
            8    NTLM Message Type      long (0x03000000)
           12    LM/LMv2 Respon...
```

[↑ Back to docs](ntlm_c_docs.md)

### `x4c`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `x4d`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `x4e`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `x50`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `x53`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)

### `x54`

```
/* "NTLMSSP" signature is always in ASCII regardless of the platform */
#define NTLMSSP_SIGNATURE "\x4e\x54\x4c\x4d\x53\x53\x50"

```

[↑ Back to docs](ntlm_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_c_docs.md)


## Z

### `zero`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)

### `zeroes`

```

/* copy the source to the destination and fill in zeroes in every
   other destination byte! */
```

[↑ Back to docs](ntlm_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
