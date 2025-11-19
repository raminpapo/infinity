# Keywords Index: curl_ntlm_core.c

**Source:** `third_party/curl/lib/curl_ntlm_core.c`
**Total Keywords:** 434

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Acquire`

```

  /* Acquire the crypto provider */
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Allocate`

```

  /* Allocate the response */
  ptr = calloc(1, len);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `activated`

```
   This ensures that:
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `address`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `allocated`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `array`

```
 /*
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ascii_to_unicode_le`

```

static void ascii_to_unicode_le(unsigned char *dest, const char *src,
                                size_t srclen)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ascii_uppercase_to_unicode_le`

```

static void ascii_uppercase_to_unicode_le(unsigned char *dest,
                                          const char *src, size_t srclen)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `avoid`

```
  CURLcode result;
  if(len > SIZE_T_MAX/2) /* avoid integer overflow */
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## B

### `BLOB`

```

#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `BLOBHEADER`

```
  struct {
    BLOBHEADER hdr;
    unsigned int len;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `BYTE`

```
  /* Import the key */
  if(!CryptImportKey(hprov, (BYTE *) &blob, sizeof(blob), 0, 0, &hkey)) {
    CryptReleaseContext(hprov, 0);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Bias`

```

  /* Bias seconds to Jan 1, 1601.
     134774 days = 11644473600 seconds = 0x2B6109100 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `backend`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `backends`

```
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
   - OpenSSL has high...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `being`

```
/*
* Turns a 56-bit key into being 64-bit wide.
*/
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `bit`

```
/*
* Turns a 56-bit key into being 64-bit wide.
*/
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `bits`

```

  /* Expand the 56-bit key to 64 bits */
  extend_key_56_to_64(key_56, (char *) &key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `blob`

```
    char key[8];
  } blob;
  DWORD len = 8;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `bool`

```

static bool encrypt_des(const unsigned char *in, unsigned char *out,
                        const unsigned char *key_56)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `branch`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `branches`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `byte`

```
 /*
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `bytes`

```
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are stored in the results array.
  */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## C

### `CALG_DES`

```
  blob.hdr.bVersion = 2;
  blob.hdr.aiKeyAlg = CALG_DES;
  blob.len = sizeof(blob.key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CCCrypt`

```
  size_t out_len;
  CCCryptorStatus err;

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CCCryptorStatus`

```
  size_t out_len;
  CCCryptorStatus err;

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CRYPT_SILENT`

```
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return FALSE;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return FALSE;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(len > SIZE_T_MAX/2) /* avoid integer overflow */
    return CURLE_OUT_OF_MEMORY;
  pw = len ? malloc(len * 2) : (unsigned char *)strdup("");
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURLMIN`

```
#endif
  size_t len = CURLMIN(strlen(password), 14);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURL_FORCETIME`

```
#ifdef DEBUGBUILD
  char *force_timestamp = getenv("CURL_FORCETIME");
  if(force_timestamp)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```

  if((userlen > CURL_MAX_INPUT_LENGTH) || (domlen > CURL_MAX_INPUT_LENGTH))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURL_NTLM_NOT_SUPPORTED`

```
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
#endif
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURL_OFF_T_C`

```
#if SIZEOF_TIME_T > 4
  t = (t + CURL_OFF_T_C(11644473600)) * 10000000;
  ft->dwLowDateTime = (unsigned int) (t & 0xFFFFFFFF);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Calculate`

```

  /* Calculate the timestamp */
#ifdef DEBUGBUILD
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Client`

```
                       tenths of a microsecond since January 1, 1601.
32    Client Nonce     8 bytes
40    Unknown          4 bytes
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CommonCrypto`

```

#  include <CommonCrypto/CommonCryptor.h>
#  include <CommonCrypto/CommonDigest.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CommonCryptor`

```

#  include <CommonCrypto/CommonCryptor.h>
#  include <CommonCrypto/CommonDigest.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CommonDigest`

```
#  include <CommonCrypto/CommonCryptor.h>
#  include <CommonCrypto/CommonDigest.h>

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Concatenate`

```

  /* Concatenate the Type 2 challenge with the BLOB and do HMAC MD5 */
  memcpy(ptr + 8, &ntlm->nonce[0], 8);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Convert`

```

/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Create`

```
  {
    /* Create LanManager hashed password. */

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Crypt`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CryptAcquireContext`

```
  /* Acquire the crypto provider */
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CryptDestroyKey`

```

  CryptDestroyKey(hkey);
  CryptReleaseContext(hprov, 0);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CryptEncrypt`

```
  /* Perform the encryption */
  CryptEncrypt(hkey, 0, FALSE, 0, out, &len, len);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CryptImportKey`

```
  /* Import the key */
  if(!CryptImportKey(hprov, (BYTE *) &blob, sizeof(blob), 0, 0, &hkey)) {
    CryptReleaseContext(hprov, 0);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `CryptReleaseContext`

```
  if(!CryptImportKey(hprov, (BYTE *) &blob, sizeof(blob), 0, 0, &hkey)) {
    CryptReleaseContext(hprov, 0);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Crypto_Key`

```
  /* Expand the 56-bit key to 64 bits */
  extend_key_56_to_64(key_56, ctl.Crypto_Key);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_HMAC_MD5`

```

  result = Curl_hmacit(Curl_HMAC_MD5, ntlmhash, 16, identity, identity_len,
                       ntlmv2hash);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_des_set_odd_parity`

```
  /* Set the key parity to odd */
  Curl_des_set_odd_parity((unsigned char *) key, sizeof(key));

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_hmacit`

```

  result = Curl_hmacit(Curl_HMAC_MD5, ntlmhash, 16, identity, identity_len,
                       ntlmv2hash);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_md4it`

```
  /* Create NT hashed password. */
  result = Curl_md4it(ntbuffer, pw, 2 * len);
  if(!result)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_lm_resp`

```
  */
void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_mk_lm_hash`

```
 */
CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_mk_lmv2_resp`

```
/*
 * Curl_ntlm_core_mk_lmv2_resp()
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_mk_nt_hash`

```
 */
CURLcode Curl_ntlm_core_mk_nt_hash(const char *password,
                                   unsigned char *ntbuffer /* 21 bytes */)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_hash`

```
 */
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_resp`

```
/*
 * Curl_ntlm_core_mk_ntlmv2_resp()
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_raw_toupper`

```
  for(i = 0; i < srclen; i++) {
    dest[2 * i] = (unsigned char)(Curl_raw_toupper(src[i]));
    dest[2 * i + 1] = '\0';
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Curl_strntoupper`

```

  Curl_strntoupper((char *)pw, password, len);
  memset(&pw[len], 0, 14 - len);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `calloc`

```
  /* Allocate the response */
  ptr = calloc(1, len);
  if(!ptr)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `cannot`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `challenge`

```
 * ntlmv2hash       [in] - The ntlmv2 hash (16 bytes)
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `challenge_client`

```
 * ntlmv2hash       [in] - The ntlmv2 hash (16 bytes)
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `challenge_server`

```
                                      unsigned char *challenge_client,
                                      unsigned char *challenge_server,
        ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `char`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `cipher`

```
#elif defined(USE_OS400CRYPTO)
#  include "cipher.mih"  /* mih/cipher */
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `client`

```
 * ntlmv2hash       [in] - The ntlmv2 hash (16 bytes)
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `compile`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `const`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `control`

```

  /* Setup the cipher control structure */
  ctl.Func_ID = ENCRYPT_ONLY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `creates`

```

/* This creates the NTLMv2 hash by using NTLM hash as the key and Unicode
 * (uppercase UserName + Domain) as the data
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `crypto`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ctl`

```
  char key[8];
  _CIPHER_Control_T ctl;

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ctx`

```
static void setup_des_key(const unsigned char *key_56,
                          struct des_ctx *des)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_des`

```
#include "curl_endian.h"
#include "curl_des.h"
#include "curl_md4.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_endian`

```
#include "warnless.h"
#include "curl_endian.h"
#include "curl_des.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_hmac`

```
#include "curl_md5.h"
#include "curl_hmac.h"
#include "warnless.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_md4`

```
#include "curl_des.h"
#include "curl_md4.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_md5`

```
#include "curl_ntlm_core.h"
#include "curl_md5.h"
#include "curl_hmac.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_ntlm_core`

```
#include "strcase.h"
#include "curl_ntlm_core.h"
#include "curl_md5.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## D

### `DEBUGBUILD`

```
  /* Calculate the timestamp */
#ifdef DEBUGBUILD
  char *force_timestamp = getenv("CURL_FORCETIME");
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_DES
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DESKEY`

```
#    define DES_ecb_encrypt des_ecb_encrypt
#    define DESKEY(x) x
#    define DESKEYARG(x) x
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DESKEYARG`

```
#    define DESKEY(x) x
#    define DESKEYARG(x) x
#  elif defined(OPENSSL_IS_AWSLC)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_ENCRYPT`

```
  DES_ecb_encrypt((DES_cblock*) plaintext, (DES_cblock*) results,
                  DESKEY(ks), DES_ENCRYPT);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_cblock`

```
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_ecb_encrypt`

```
#    define DES_set_key des_set_key
#    define DES_ecb_encrypt des_ecb_encrypt
#    define DESKEY(x) x
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_key_schedule`

```
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cbloc...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_set_key`

```
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
#    define DES_ecb_encrypt des_ecb_encrypt
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_set_key_unchecked`

```
#  elif defined(OPENSSL_IS_AWSLC)
#    define DES_set_key_unchecked (void)DES_set_key
#    define DESKEYARG(x) *x
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DES_set_odd_parity`

```
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DTYP`

```

/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `DWORD`

```
  } blob;
  DWORD len = 8;

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Data_Len`

```
  ctl.Func_ID = ENCRYPT_ONLY;
  ctl.Data_Len = sizeof(key);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Domain`

```
/* This creates the NTLMv2 hash by using NTLM hash as the key and Unicode
 * (uppercase UserName + Domain) as the data
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `data`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `davenport`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `days`

```
  /* Bias seconds to Jan 1, 1601.
     134774 days = 11644473600 seconds = 0x2B6109100 */
  r = ft->dwLowDateTime;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `define`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `defined`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_cblock`

```
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_ctx`

```
static void setup_des_key(const unsigned char *key_56,
                          struct des_ctx *des)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_ecb_encrypt`

```
#    define DES_set_key des_set_key
#    define DES_ecb_encrypt des_ecb_encrypt
#    define DESKEY(x) x
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_encrypt`

```
  setup_des_key(keys, &des);
  des_encrypt(&des, 8, results, plaintext);
  setup_des_key(keys + 7, &des);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_key_schedule`

```
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cbloc...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_set_key`

```
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
#    define DES_ecb_encrypt des_ecb_encrypt
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `des_set_odd_parity`

```
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `dest`

```

static void ascii_to_unicode_le(unsigned char *dest, const char *src,
                                size_t srclen)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `details`

```
/*
 * NTLM details:
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `domain`

```
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
   ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `domlen`

```
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
   ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `due`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## E

### `ENCRYPT_ONLY`

```
  /* Setup the cipher control structure */
  ctl.Func_ID = ENCRYPT_ONLY;
  ctl.Data_Len = sizeof(key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Expand`

```

  /* Expand the 56-bit key to 64 bits */
  extend_key_56_to_64(key_56, (char *) &key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Extend`

```
# ifndef HAVE_TIME_T_UNSIGNED
  /* Extend sign if needed. */
  if(ft->dwLowDateTime & 0x80000000)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `each`

```
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `elif`

```
#    define DESKEYARG(x) x
#  elif defined(OPENSSL_IS_AWSLC)
#    define DES_set_key_unchecked (void)DES_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `else`

```
#  include <openssl/rand.h>
#else
#  include <wolfssl/options.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `enabled`

```
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
   - OpenSSL has high...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `encrypt_des`

```

static bool encrypt_des(const unsigned char *in, unsigned char *out,
                        const unsigned char *key_56)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `encrypted`

```
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `encryption`

```

  /* Perform the encryption */
  mbedtls_des_init(&ctx);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `endif`

```
    #define USE_OPENSSL_DES
  #endif
#endif
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ensures`

```

   This ensures that:
   - the same SSL branch gets activated throughout this source
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `err`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `error`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `even`

```
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
   - OpenSSL has high...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `extend_key_56_to_64`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## F

### `FALSE`

```
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return FALSE;

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `FILETIME`

```

/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Func_ID`

```
  /* Setup the cipher control structure */
  ctl.Func_ID = ENCRYPT_ONLY;
  ctl.Data_Len = sizeof(key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `files`

```
#include "curl_md4.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `for`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `force_timestamp`

```
#ifdef DEBUGBUILD
  char *force_timestamp = getenv("CURL_FORCETIME");
  if(force_timestamp)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `free`

```

  free(pw);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `from`

```
40    Unknown          4 bytes
44    Target Info      N bytes (from the type-2 message)
44+N  Unknown          4 bytes
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## G

### `getenv`

```
#ifdef DEBUGBUILD
  char *force_timestamp = getenv("CURL_FORCETIME");
  if(force_timestamp)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `gets`

```
   This ensures that:
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## H

### `HAVE_TIME_T_UNSIGNED`

```

# ifndef HAVE_TIME_T_UNSIGNED
  /* Extend sign if needed. */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `HCRYPTKEY`

```
  HCRYPTPROV hprov;
  HCRYPTKEY hkey;
  struct {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `HCRYPTPROV`

```
{
  HCRYPTPROV hprov;
  HCRYPTKEY hkey;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `HMAC`

```

  result = Curl_hmacit(Curl_HMAC_MD5, ntlmhash, 16, identity, identity_len,
                       ntlmv2hash);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `HMAC_MD5_LENGTH`

```
  unsigned char *ptr = NULL;
  unsigned char hmac_output[HMAC_MD5_LENGTH];
  struct ms_filetime tw;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `has`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hash`

```
/*
 * Set up lanmanager hashed password
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hashed`

```
/*
 * Set up lanmanager hashed password
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hdr`

```
  struct {
    BLOBHEADER hdr;
    unsigned int len;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `higher`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hkey`

```
  HCRYPTPROV hprov;
  HCRYPTKEY hkey;
  struct {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hmac_output`

```
  unsigned char *ptr = NULL;
  unsigned char hmac_output[HMAC_MD5_LENGTH];
  struct ms_filetime tw;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `holding`

```
 * ntresp          [out] - The address where a pointer to newly allocated
 *                         memory holding the NTLMv2 response.
 * ntresp_len...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `hprov`

```
{
  HCRYPTPROV hprov;
  HCRYPTKEY hkey;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Import`

```

  /* Import the key */
  if(!CryptImportKey(hprov, (BYTE *) &blob, sizeof(blob), 0, 0, &hkey)) {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Info`

```
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                  ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `identity`

```
  /* Unicode representation */
  size_t identity_len;
  unsigned char *identity;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `identity_len`

```
  /* Unicode representation */
  size_t identity_len;
  unsigned char *identity;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ifdef`

```
  /* Calculate the timestamp */
#ifdef DEBUGBUILD
  char *force_timestamp = getenv("CURL_FORCETIME");
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ifndef`

```

# ifndef HAVE_TIME_T_UNSIGNED
  /* Extend sign if needed. */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `inbuflen`

```
  err = CCCrypt(kCCEncrypt, kCCAlgorithmDES, kCCOptionECBMode, key,
                kCCKeySizeDES, NULL, in, 8 /* inbuflen */, out,
                8 ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `innovation`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `integer`

```
  CURLcode result;
  if(len > SIZE_T_MAX/2) /* avoid integer overflow */
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `into`

```
/*
* Turns a 56-bit key into being 64-bit wide.
*/
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `issues`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## J

### `Jan`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `January`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `java`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## K

### `KGS`

```
  static const unsigned char magic[] = {
    0x4B, 0x47, 0x53, 0x21, 0x40, 0x23, 0x24, 0x25 /* i.e. KGS!@#$% */
  };
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `keep`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `key`

```
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cbloc...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `key_56`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `keys`

```
 /*
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## L

### `LMv2`

```

#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `LONGQUARTET`

```
            0, 0, 0, 0,
            LONGQUARTET(tw.dwLowDateTime), LONGQUARTET(tw.dwHighDateTime));

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `LanManager`

```
  {
    /* Create LanManager hashed password. */

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `lanmanager`

```
/*
 * Set up lanmanager hashed password
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `last`

```
#include "curl_md4.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `latter`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `len`

```
#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `length`

```
 *                         memory holding the NTLMv2 response.
 * ntresp_len      [out] - The length of the output message.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `library`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `lmbuffer`

```
CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `lmresp`

```
 * challenge_client  [in] - The server challenge (8 bytes)
 * lmresp           [out] - The LMv2 response (24 bytes)
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `long`

```
16    Signature        0x01010000
20    Reserved         long (0x00000000)
24    Timestamp        LE, 64-bit signed value representing the number of
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## M

### `MD5`

```

  result = Curl_hmacit(Curl_HMAC_MD5, ntlmhash, 16, identity, identity_len,
                       ntlmv2hash);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `magic`

```
#if !defined(CURL_NTLM_NOT_SUPPORTED)
  static const unsigned char magic[] = {
    0x4B, 0x47, 0x53, 0x21, 0x40, 0x23, 0x24, 0x25 /* i.e. KGS!@#$% */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `malloc`

```
    return CURLE_OUT_OF_MEMORY;
  pw = len ? malloc(len * 2) : (unsigned char *)strdup("");
  if(!pw)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls`

```

#  include <mbedtls/des.h>

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls_des_context`

```
{
  mbedtls_des_context ctx;
  char key[8];
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls_des_crypt_ecb`

```
  mbedtls_des_setkey_enc(&ctx, (unsigned char *) key);
  return mbedtls_des_crypt_ecb(&ctx, in, out) == 0;
}
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls_des_init`

```
  /* Perform the encryption */
  mbedtls_des_init(&ctx);
  mbedtls_des_setkey_enc(&ctx, (unsigned char *) key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls_des_key_set_parity`

```
  /* Set the key parity to odd */
  mbedtls_des_key_set_parity((unsigned char *) key);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mbedtls_des_setkey_enc`

```
  mbedtls_des_init(&ctx);
  mbedtls_des_setkey_enc(&ctx, (unsigned char *) key);
  return mbedtls_des_crypt_ecb(&ctx, in, out) == 0;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `md5`

```
#  include <openssl/des.h>
#  include <openssl/md5.h>
#  include <openssl/ssl.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `memcpy`

```

  memcpy(out, in, 8);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `memset`

```
  /* Setup the key blob structure */
  memset(&blob, 0, sizeof(blob));
  blob.hdr.bType = PLAINTEXTKEYBLOB;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `message`

```
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `messages`

```
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `microsecond`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `microseconds`

```

  /* Convert to tenths of microseconds. */
  ft->dwHighDateTime *= 10000000;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `mih`

```
#elif defined(USE_OS400CRYPTO)
#  include "cipher.mih"  /* mih/cipher */
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ms_filetime`

```
/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
  unsigned int dwLowDateTime;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `msnprintf`

```
  /* Create the BLOB structure */
  msnprintf((char *)ptr + HMAC_MD5_LENGTH, NTLMv2_BLOB_LEN,
            "%c%c%c%c"           /* NTLMv2_BLOB_SIGNATUR...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `multiple`

```
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
   - OpenSSL has high...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## N

### `NTLM`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `NTLM2Session`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `NTLMv2`

```

#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `NTLMv2_BLOB_LEN`

```
#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `NTLMv2_BLOB_SIGNATURE`

```

#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `NULL`

```
  err = CCCrypt(kCCEncrypt, kCCAlgorithmDES, kCCOptionECBMode, key,
                kCCKeySizeDES, NULL, in, 8 /* inbuflen */, out,
                8 ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Nonce`

```
                       tenths of a microsecond since January 1, 1601.
32    Client Nonce     8 bytes
40    Unknown          4 bytes
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `needed`

```
# ifndef HAVE_TIME_T_UNSIGNED
  /* Extend sign if needed. */
  if(ft->dwLowDateTime & 0x80000000)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `net`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `nettle`

```

#  include <nettle/des.h>

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `newly`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `nonce`

```
 * ntlmv2hash       [in] - The ntlmv2 hash (16 bytes)
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntbuffer`

```
CURLcode Curl_ntlm_core_mk_nt_hash(const char *password,
                                   unsigned char *ntbuffer /* 21 bytes */)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntlm`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntlmdata`

```
                                       unsigned char *challenge_client,
                                       struct ntlmdata *ntlm,
                ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntlmhash`

```
                                       const char *domain, size_t domlen,
                                       unsigned char *ntlmhash,
            ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntlmv2`

```
 */
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntlmv2hash`

```
                                       unsigned char *ntlmhash,
                                       unsigned char *ntlmv2hash)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntresp`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ntresp_len`

```
 *                         memory holding the NTLMv2 response.
 * ntresp_len      [out] - The length of the output message.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `number`

```
20    Reserved         long (0x00000000)
24    Timestamp        LE, 64-bit signed value representing the number of
                       tenths of a ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## O

### `OPENSSL_IS_AWSLC`

```
#    define DESKEYARG(x) x
#  elif defined(OPENSSL_IS_AWSLC)
#    define DES_set_key_unchecked (void)DES_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `OPENSSL_NO_DEPRECATED_3_0`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_DES
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `OPENSSL_NO_DES`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_DES
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `OPENSSL_VERSION_NUMBER`

```

#  if (defined(OPENSSL_VERSION_NUMBER) && \
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `OpenSSL`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `odd`

```
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `openssl`

```
#if defined(USE_OPENSSL)
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `opensslconf`

```
#if defined(USE_OPENSSL)
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `options`

```
#else
#  include <wolfssl/options.h>
#  include <wolfssl/openssl/des.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `order`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `out`

```
   This ensures that:
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `out_len`

```
  char key[8];
  size_t out_len;
  CCCryptorStatus err;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `outbuflen`

```
                kCCKeySizeDES, NULL, in, 8 /* inbuflen */, out,
                8 /* outbuflen */, &out_len);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `output`

```
 *                         memory holding the NTLMv2 response.
 * ntresp_len      [out] - The length of the output message.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `overflow`

```
  CURLcode result;
  if(len > SIZE_T_MAX/2) /* avoid integer overflow */
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## P

### `PLAINTEXTKEYBLOB`

```
  memset(&blob, 0, sizeof(blob));
  blob.hdr.bType = PLAINTEXTKEYBLOB;
  blob.hdr.bVersion = 2;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `PROV_RSA_FULL`

```
  /* Acquire the crypto provider */
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Perform`

```

  /* Perform the encryption */
  mbedtls_des_init(&ctx);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Please`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `parity`

```
#    define DES_cblock des_cblock
#    define DES_set_odd_parity des_set_odd_parity
#    define DES_set_key des_set_key
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `password`

```
/*
 * Set up lanmanager hashed password
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `passwords`

```
/*
 * Set up nt hashed passwords
 * @unittest: 1600
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `plaintext`

```
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `pointer`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `priority`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `provider`

```

  /* Acquire the crypto provider */
  if(!CryptAcquireContext(&hprov, NULL, NULL, PROV_RSA_FULL,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ptr`

```
  unsigned int len = 0;
  unsigned char *ptr = NULL;
  unsigned char hmac_output[HMAC_MD5_LENGTH];
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## R

### `Reserved`

```
16    Signature        0x01010000
20    Reserved         long (0x00000000)
24    Timestamp        LE, 64-bit signed value representing the number of
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Return`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `rand`

```
#  include <openssl/ssl.h>
#  include <openssl/rand.h>
#else
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `read`

```
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                  ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `representation`

```
{
  /* Unicode representation */
  size_t identity_len;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `representing`

```
20    Reserved         long (0x00000000)
24    Timestamp        LE, 64-bit signed value representing the number of
                       tenths of a ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `response`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `responses`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `result`

```
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `resulting`

```
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are s...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `results`

```
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are stored in the results array.
  */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `return`

```
  mbedtls_des_setkey_enc(&ctx, (unsigned char *) key);
  return mbedtls_des_crypt_ecb(&ctx, in, out) == 0;
}
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## S

### `SIZEOF_TIME_T`

```
{
#if SIZEOF_TIME_T > 4
  t = (t + CURL_OFF_T_C(11644473600)) * 10000000;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `SIZE_T_MAX`

```
  CURLcode result;
  if(len > SIZE_T_MAX/2) /* avoid integer overflow */
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `SSL`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Server`

```
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                           and Server challenge received in the type-2 m...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Set`

```

  /* Set the key parity to odd */
  DES_set_odd_parity(&key);
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Setup`

```

  /* Setup the cipher control structure */
  ctl.Func_ID = ENCRYPT_ONLY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Signature`

```
------BLOB--------------------------------------------------------------------
16    Signature        0x01010000
20    Reserved         long (0x000000...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Split`

```
    r = (s << i) & 0xFFFFFFFF;
    s >>= 1;   /* Split shift to avoid width overflow. */
    s >>= 31 - i;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `same`

```
   This ensures that:
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `schedule`

```
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
#    define DES_key_schedule des_key_schedule
#    define DES_cblock des_cbloc...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `seconds`

```

  /* Bias seconds to Jan 1, 1601.
     134774 days = 11644473600 seconds = 0x2B6109100 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `section`

```

/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `server`

```
 * challenge_client  [in] - The client nonce (8 bytes)
 * challenge_client  [in] - The server challenge (8 bytes)
 * lmresp           [out] - The LMv2...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `sets`

```
/*
 * Turns a 56-bit key into a 64-bit, odd parity key and sets the key. The
 * key schedule ks is also set.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `setup_des_key`

```
 */
static void setup_des_key(const unsigned char *key_56,
                          DES_key_schedule DESKEYARG(ks))
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `shift`

```
    r = (s << i) & 0xFFFFFFFF;
    s >>= 1;   /* Split shift to avoid width overflow. */
    s >>= 31 - i;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `sign`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `signed`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `since`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `size_t`

```
  char key[8];
  size_t out_len;
  CCCryptorStatus err;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `sizeof`

```
  /* Set the key parity to odd */
  Curl_des_set_odd_parity((unsigned char *) key, sizeof(key));

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `source`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `sourceforge`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `specific`

```

/* Please keep the SSL backend-specific #if branches in this order:

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `src`

```

static void ascii_to_unicode_le(unsigned char *dest, const char *src,
                                size_t srclen)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `srclen`

```
static void ascii_to_unicode_le(unsigned char *dest, const char *src,
                                size_t srclen)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `ssl`

```
#if defined(USE_OPENSSL)
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `static`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `stored`

```
  * 8 byte plaintext is encrypted with each key and the resulting 24
  * bytes are stored in the results array.
  */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `strcase`

```
#include "urldata.h"
#include "strcase.h"
#include "curl_ntlm_core.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `strdup`

```
    return CURLE_OUT_OF_MEMORY;
  pw = len ? malloc(len * 2) : (unsigned char *)strdup("");
  if(!pw)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `strlen`

```
#endif
  size_t len = CURLMIN(strlen(password), 14);

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `struct`

```
static void setup_des_key(const unsigned char *key_56,
                          struct des_ctx *des)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `structure`

```

  /* Setup the cipher control structure */
  ctl.Func_ID = ENCRYPT_ONLY;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `support`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `supporting`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## T

### `TRUE`

```

  return TRUE;
}
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Target`

```
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                  ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `TargetInfo`

```
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                  ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Timestamp`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Turns`

```
/*
* Turns a 56-bit key into being 64-bit wide.
*/
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Type`

```
  memset(&blob, 0, sizeof(blob));
  blob.hdr.bType = PLAINTEXTKEYBLOB;
  blob.hdr.bVersion = 2;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `takes`

```
 /*
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `target_info`

```
#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `target_info_len`

```
#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `tenths`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `than`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `that`

```

   This ensures that:
   - the same SSL branch gets activated throughout this source
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `throughout`

```
   This ensures that:
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `time`

```
   - the same SSL branch gets activated throughout this source
     file even if multiple backends are enabled at the same time.
   - OpenSSL has high...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `time2filetime`

```
/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `time_t`

```

/* Convert a time_t to an MS FILETIME (MS-DTYP section 2.3.3). */
static void time2filetime(struct ms_filetime *ft, time_t t)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `timestamp`

```

  /* Calculate the timestamp */
#ifdef DEBUGBUILD
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `treats`

```
 /*
  * takes a 21 byte array and treats it as 3 56-bit DES keys. The
  * 8 byte plaintext is encrypted with each key and the resulting 24
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `type`

```
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages.
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_GNUTLS`

```
   2. USE_WOLFSSL
   3. USE_GNUTLS
   4. -
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_MBEDTLS`

```
   4. -
   5. USE_MBEDTLS
   6. USE_SECTRANSP
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_OPENSSL`

```

   1. USE_OPENSSL
   2. USE_WOLFSSL
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_OPENSSL_DES`

```
  #if !defined(OPENSSL_NO_DES) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_DES
  #endif
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_OS400CRYPTO`

```
   6. USE_SECTRANSP
   7. USE_OS400CRYPTO
   8. USE_WIN32_CRYPTO
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_SECTRANSP`

```
   5. USE_MBEDTLS
   6. USE_SECTRANSP
   7. USE_OS400CRYPTO
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_WIN32_CRYPTO`

```
   7. USE_OS400CRYPTO
   8. USE_WIN32_CRYPTO

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `USE_WOLFSSL`

```
   1. USE_OPENSSL
   2. USE_WOLFSSL
   3. USE_GNUTLS
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `UTC`

```

/* Timestamp in tenths of a microsecond since January 1, 1601 00:00:00 UTC. */
struct ms_filetime {
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Unicode`

```

/* This creates the NTLMv2 hash by using NTLM hash as the key and Unicode
 * (uppercase UserName + Domain) as the data
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Unknown`

```
32    Client Nonce     8 bytes
40    Unknown          4 bytes
44    Target Info      N bytes (from the type-2 message)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `UserName`

```
/* This creates the NTLMv2 hash by using NTLM hash as the key and Unicode
 * (uppercase UserName + Domain) as the data
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `uint8_t`

```
  /* Set the key */
  des_set_key(des, (const uint8_t *) key);
}
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `unittest`

```
 * Set up nt hashed passwords
 * @unittest: 1600
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `unsigned`

```
*/
static void extend_key_56_to_64(const unsigned char *key_56, char *key)
{
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `uppercase`

```

static void ascii_uppercase_to_unicode_le(unsigned char *dest,
                                          const char *src, size_t srclen)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `used`

```
 * challenge_client [in] - The client nonce (8 bytes)
 * ntlm             [in] - The ntlm data struct being used to read TargetInfo
                  ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `user`

```
 */
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `userlen`

```
 */
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `using`

```

/* This creates the NTLMv2 hash by using NTLM hash as the key and Unicode
 * (uppercase UserName + Domain) as the data
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## V

### `value`

```
20    Reserved         long (0x00000000)
24    Timestamp        LE, 64-bit signed value representing the number of
                       tenths of a ...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `void`

```
#  elif defined(OPENSSL_IS_AWSLC)
#    define DES_set_key_unchecked (void)DES_set_key
#    define DESKEYARG(x) *x
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `Windows`

```
     file even if multiple backends are enabled at the same time.
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the lat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `warnless`

```
#include "curl_hmac.h"
#include "warnless.h"
#include "curl_endian.h"
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `where`

```
                           and Server challenge received in the type-2 message
 * ntresp          [out] - The address where a pointer to newly allocat...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `while`

```
    ft->dwHighDateTime += s;
  } while(i);
  ft->dwHighDateTime &= 0xFFFFFFFF;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `wide`

```
/*
* Turns a 56-bit key into being 64-bit wide.
*/
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `width`

```
    r = (s << i) & 0xFFFFFFFF;
    s >>= 1;   /* Split shift to avoid width overflow. */
    s >>= 31 - i;
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `wincrypt`

```
#elif defined(USE_WIN32_CRYPTO)
#  include <wincrypt.h>
#else
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `with`

```
   - OpenSSL has higher priority than Windows Crypt, due
     to issues with the latter supporting NTLM2Session responses
     in NTLM type-3 messages...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `without`

```
#else
#  error "cannot compile NTLM support without a crypto library with DES."
#  define CURL_NTLM_NOT_SUPPORTED
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `wolfssl`

```
#else
#  include <wolfssl/options.h>
#  include <wolfssl/openssl/des.h>
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `www`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## X

### `x00`

```
#  if (defined(OPENSSL_VERSION_NUMBER) && \
       (OPENSSL_VERSION_NUMBER < 0x00907001L)) && !defined(USE_WOLFSSL)
#    define DES_key_schedule des_k...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `x01`

```

#define NTLMv2_BLOB_SIGNATURE "\x01\x01\x00\x00"
#define NTLMv2_BLOB_LEN       (44 -16 + ntlm->target_info_len + 4)
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
