# Keywords Index: schannel.c

**Source:** `third_party/curl/lib/vtls/schannel.c`
**Total Keywords:** 500

---


## A

### `AES`

```

#ifndef BCRYPT_AES_ALGORITHM
#define BCRYPT_AES_ALGORITHM L"AES"
```

[↑ Back to docs](schannel_c_docs.md)

### `AES_CCM`

```
      /*
        Disallow AES_CCM algorithm.
      */
```

[↑ Back to docs](schannel_c_docs.md)

### `AES_GCM`

```
      /*
        Disallow AES_GCM algorithm
      */
```

[↑ Back to docs](schannel_c_docs.md)

### `ALG_ID`

```
/* longest is 26, buffer is slightly bigger */
#define LONGEST_ALG_ID 32
#define CIPHEROPTION(x) {#x, x}
```

[↑ Back to docs](schannel_c_docs.md)

### `ALPN`

```

/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:
```

[↑ Back to docs](schannel_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_c_docs.md)

### `API`

```

  /* setup Schannel API options */
  DWORD flags = 0;
```

[↑ Back to docs](schannel_c_docs.md)

### `ARRAYSIZE`

```
      crypto_settings[crypto_settings_idx].cChainingModes =
        ARRAYSIZE(blocked_ccm_modes);
      crypto_settings[crypto_settings_idx].strCngAlg...
```

[↑ Back to docs](schannel_c_docs.md)

### `AcquireCredentialsHandle`

```
    sspi_status =
      s_pSecFn->AcquireCredentialsHandle(NULL, (TCHAR*)UNISP_NAME,
                                         SECPKG_CRED_OUTBOUND, NU...
```

[↑ Back to docs](schannel_c_docs.md)

### `Adder_args`

```

struct Adder_args
{
```

[↑ Back to docs](schannel_c_docs.md)

### `Additionally`

```

     Additionally, Windows 2000 (v5.0) is a special case since it seems it
     does not return close_notify. In that case if the connection was clos...
```

[↑ Back to docs](schannel_c_docs.md)

### `All`

```
       && disable_aes_ccm_sha256) {
      failf(data, "schannel: All available TLS 1.3 ciphers were disabled");
      return CURLE_SSL_CIPHER;
```

[↑ Back to docs](schannel_c_docs.md)

### `Also`

```
  /* ALPN is only supported on Windows 8.1 / Server 2012 R2 and above.
     Also it does not seem to be supported for Wine, see curl bug #983. */
  ba...
```

[↑ Back to docs](schannel_c_docs.md)

### `Although`

```
  else {
    /* Pre-Windows 10 1809 or the user set a legacy algorithm list. Although MS
       does not document it, currently Schannel will not nego...
```

[↑ Back to docs](schannel_c_docs.md)

### `Any`

```

  /* Any error other than CURLE_AGAIN is an unrecoverable error. */
  if(*err && *err != CURLE_AGAIN)
```

[↑ Back to docs](schannel_c_docs.md)

### `ApplyControlToken`

```

    sspi_status = s_pSecFn->ApplyControlToken(&backend->ctxt->ctxt_handle,
                                              &BuffDesc);
```

[↑ Back to docs](schannel_c_docs.md)

### `Available`

```
     * binding to pass the IIS extended protection checks.
     * Available on Windows 7 or later.
     */
```

[↑ Back to docs](schannel_c_docs.md)

### `aa375348`

```

    /* https://msdn.microsoft.com/en-us/library/windows/desktop/aa375348.aspx
     */
```

[↑ Back to docs](schannel_c_docs.md)

### `aa375390`

```

  /* https://msdn.microsoft.com/en-us/library/windows/desktop/aa375390.aspx */
  sspi_status = s_pSecFn->EncryptMessage(&backend->ctxt->ctxt_handle, ...
```

[↑ Back to docs](schannel_c_docs.md)

### `aa375924`

```
  /* Schannel InitializeSecurityContext:
     https://msdn.microsoft.com/en-us/library/windows/desktop/aa375924.aspx

```

[↑ Back to docs](schannel_c_docs.md)

### `aa380138`

```
{
  /* See https://msdn.microsoft.com/en-us/library/windows/desktop/aa380138.aspx
   * Shutting Down an Schannel Connection
```

[↑ Back to docs](schannel_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `abort`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](schannel_c_docs.md)

### `above`

```

#define NUM_CIPHERS 47 /* There are 47 options listed above */

```

[↑ Back to docs](schannel_c_docs.md)

### `abruptly`

```
      *err = CURLE_RECV_ERROR;
      infof(data, "schannel: server closed abruptly (missing close_notify)");
    }
```

[↑ Back to docs](schannel_c_docs.md)

### `accordingly`

```
      return result;
    /* schannel_acquire_credential_handle() sets backend->cred accordingly or
       it returns error otherwise. */
```

[↑ Back to docs](schannel_c_docs.md)

### `actual`

```
       sspi_status == SEC_I_CONTEXT_EXPIRED) {
      /* check for successfully decrypted data, even before actual
         renegotiation or shutdown o...
```

[↑ Back to docs](schannel_c_docs.md)

### `add_cert_to_certinfo`

```
static bool
add_cert_to_certinfo(const CERT_CONTEXT *ccert_context, bool reverse_order,
                     void *raw_arg)
```

[↑ Back to docs](schannel_c_docs.md)

### `added`

```

        DEBUGF(infof(data, "schannel: decrypted data added: %zu", size));
        DEBUGF(infof(data,
```

[↑ Back to docs](schannel_c_docs.md)

### `additional`

```

    /* check if there was additional remaining encrypted data */
    if(inbuf[1].BufferType == SECBUFFER_EXTRA && inbuf[1].cbBuffer > 0) {
```

[↑ Back to docs](schannel_c_docs.md)

### `addr`

```
#include "select.h" /* for the socket readiness */
#include "inet_pton.h" /* for IP addr SNI check */
#include "curl_multibyte.h"
```

[↑ Back to docs](schannel_c_docs.md)

### `address`

```

  /* Warn if SNI is disabled due to use of an IP address */
  if(connssl->peer.type != CURL_SSL_PEER_DNS) {
```

[↑ Back to docs](schannel_c_docs.md)

### `adjust_pollset`

```
  schannel_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,           /* adjust_pollset */
  schannel_get_internals,    ...
```

[↑ Back to docs](schannel_c_docs.md)

### `after`

```
      /* check if the remaining data is less than the total amount
         and therefore begins after the already processed data */
      if(backend-...
```

[↑ Back to docs](schannel_c_docs.md)

### `again`

```
     * this connection is part of a multi handle and this loop would
     * execute again. This permits the owner of a multi handle to
     * abort a ...
```

[↑ Back to docs](schannel_c_docs.md)

### `aka`

```
/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:

```

[↑ Back to docs](schannel_c_docs.md)

### `alert`

```
    else if(nread == 0) {
      /* We got the close notify alert and are done. */
      backend->recv_connection_closed = TRUE;
```

[↑ Back to docs](schannel_c_docs.md)

### `alg`

```

struct algo {
  const char *name;
```

[↑ Back to docs](schannel_c_docs.md)

### `algo`

```

struct algo {
  const char *name;
```

[↑ Back to docs](schannel_c_docs.md)

### `algorithm`

```
  /* We support TLS 1.3 starting in Windows 10 version 1809 (OS build 17763) as
     long as the user did not set a legacy algorithm list
     (CURLOP...
```

[↑ Back to docs](schannel_c_docs.md)

### `algorithms`

```
    /* Schannel in Windows XP (OS version 5.1) uses legacy handshakes and
       algorithms that may not be supported by all servers. */
    infof(dat...
```

[↑ Back to docs](schannel_c_docs.md)

### `algs`

```

static const struct algo algs[]= {
  CIPHEROPTION(CALG_MD2),
```

[↑ Back to docs](schannel_c_docs.md)

### `all`

```
/*
 * Source file for all Schannel-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](schannel_c_docs.md)

### `allocate`

```

/* Function allocates memory for store_path only if CURLE_OK is returned */
static CURLcode
```

[↑ Back to docs](schannel_c_docs.md)

### `allocates`

```

/* Function allocates memory for store_path only if CURLE_OK is returned */
static CURLcode
```

[↑ Back to docs](schannel_c_docs.md)

### `allocation`

```
    if(!(backend->ret_flags & ISC_RET_ALLOCATED_MEMORY))
      failf(data, "schannel: failed to setup memory allocation");
    if(!(backend->ret_flags...
```

[↑ Back to docs](schannel_c_docs.md)

### `allow`

```
      /*
        Disallow AES_CCM algorithm.
      */
```

[↑ Back to docs](schannel_c_docs.md)

### `allowed`

```
  if(ssl_connect_1 == connssl->connecting_state) {
    /* check out how much more time we are allowed */
    timeout_ms = Curl_timeleft(data, NULL, TR...
```

[↑ Back to docs](schannel_c_docs.md)

### `alpn`

```
#ifdef HAS_ALPN
  unsigned char alpn_buffer[128];
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `alpn_buffer`

```
#ifdef HAS_ALPN
  unsigned char alpn_buffer[128];
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `alpn_proto_buf`

```
    unsigned short* list_len = NULL;
    struct alpn_proto_buf proto;

```

[↑ Back to docs](schannel_c_docs.md)

### `alpn_result`

```
#ifdef HAS_ALPN
  SecPkgContext_ApplicationProtocol alpn_result;
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `already`

```
        There are two cases where we could be getting extra data here:
        1) If we are renegotiating a connection and the handshake is already
  ...
```

[↑ Back to docs](schannel_c_docs.md)


## B

### `BCRYPT_AES_ALGORITHM`

```

#ifndef BCRYPT_AES_ALGORITHM
#define BCRYPT_AES_ALGORITHM L"AES"
```

[↑ Back to docs](schannel_c_docs.md)

### `BCRYPT_CHACHA20_POLY1305_ALGORITHM`

```

#ifndef BCRYPT_CHACHA20_POLY1305_ALGORITHM
#define BCRYPT_CHACHA20_POLY1305_ALGORITHM L"CHACHA20_POLY1305"
```

[↑ Back to docs](schannel_c_docs.md)

### `BCRYPT_CHAIN_MODE_CCM`

```

#ifndef BCRYPT_CHAIN_MODE_CCM
#define BCRYPT_CHAIN_MODE_CCM L"ChainingModeCCM"
```

[↑ Back to docs](schannel_c_docs.md)

### `BCRYPT_CHAIN_MODE_GCM`

```

#ifndef BCRYPT_CHAIN_MODE_GCM
#define BCRYPT_CHAIN_MODE_GCM L"ChainingModeGCM"
```

[↑ Back to docs](schannel_c_docs.md)

### `BCRYPT_SHA256_ALGORITHM`

```

#ifndef BCRYPT_SHA256_ALGORITHM
#define BCRYPT_SHA256_ALGORITHM L"SHA256"
```

[↑ Back to docs](schannel_c_docs.md)

### `BCRYPT_SHA384_ALGORITHM`

```

#ifndef BCRYPT_SHA384_ALGORITHM
#define BCRYPT_SHA384_ALGORITHM L"SHA384"
```

[↑ Back to docs](schannel_c_docs.md)

### `BYTE`

```
    CRYPT_HASH_BLOB cert_thumbprint;
    BYTE cert_thumbprint_data[CERT_THUMBPRINT_DATA_LEN];
    HCERTSTORE cert_store = NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `Both`

```

/* Both schannel buffer sizes must be > 0 */
#define CURL_SCHANNEL_BUFFER_INIT_SIZE   4096
```

[↑ Back to docs](schannel_c_docs.md)

### `BufArr`

```

static void InitSecBufferDesc(SecBufferDesc *desc, SecBuffer *BufArr,
                              unsigned long NumArrElem)
```

[↑ Back to docs](schannel_c_docs.md)

### `BufByteSize`

```
static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
{
```

[↑ Back to docs](schannel_c_docs.md)

### `BufDataPtr`

```
static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
{
```

[↑ Back to docs](schannel_c_docs.md)

### `BufType`

```

static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
```

[↑ Back to docs](schannel_c_docs.md)

### `BuffDesc`

```
  if(backend->cred && backend->ctxt && !backend->sent_shutdown) {
    SecBufferDesc BuffDesc;
    SecBuffer Buffer;
```

[↑ Back to docs](schannel_c_docs.md)

### `Buffer`

```

static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
```

[↑ Back to docs](schannel_c_docs.md)

### `BufferType`

```
  buffer->cbBuffer = BufByteSize;
  buffer->BufferType = BufType;
  buffer->pvBuffer = BufDataPtr;
```

[↑ Back to docs](schannel_c_docs.md)

### `Build`

```
          current_context)) != NULL) {
    /* Windows 11 22H2 OS Build 22621.674 or higher enumerates certificates in
       leaf-to-root order while ...
```

[↑ Back to docs](schannel_c_docs.md)


## C

### `CALG_3DES`

```
  CIPHEROPTION(CALG_DES),
#ifdef CALG_3DES_112
  CIPHEROPTION(CALG_3DES_112),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_3DES_112`

```
  CIPHEROPTION(CALG_DES),
#ifdef CALG_3DES_112
  CIPHEROPTION(CALG_3DES_112),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_AES`

```
#endif
#ifdef CALG_AES_128
  CIPHEROPTION(CALG_AES_128),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_AES_128`

```
#endif
#ifdef CALG_AES_128
  CIPHEROPTION(CALG_AES_128),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_AES_192`

```
#endif
#ifdef CALG_AES_192
  CIPHEROPTION(CALG_AES_192),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_AES_256`

```
#endif
#ifdef CALG_AES_256
  CIPHEROPTION(CALG_AES_256),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_AGREEDKEY_ANY`

```
  CIPHEROPTION(CALG_DH_EPHEM),
#ifdef CALG_AGREEDKEY_ANY
  CIPHEROPTION(CALG_AGREEDKEY_ANY),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_CYLINK_MEK`

```
#endif
  CIPHEROPTION(CALG_CYLINK_MEK),
  CIPHEROPTION(CALG_SSL3_SHAMD5),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_DES`

```
  CIPHEROPTION(CALG_RSA_KEYX),
  CIPHEROPTION(CALG_DES),
#ifdef CALG_3DES_112
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_DESX`

```
  CIPHEROPTION(CALG_3DES),
  CIPHEROPTION(CALG_DESX),
  CIPHEROPTION(CALG_RC2),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_DH_EPHEM`

```
#endif
  CIPHEROPTION(CALG_DH_EPHEM),
#ifdef CALG_AGREEDKEY_ANY
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_DH_SF`

```
  CIPHEROPTION(CALG_SEAL),
#ifdef CALG_DH_SF
  CIPHEROPTION(CALG_DH_SF),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_DSS_SIGN`

```
  CIPHEROPTION(CALG_RSA_SIGN),
  CIPHEROPTION(CALG_DSS_SIGN),
/* ifdefs for the options that are defined conditionally in wincrypt.h */
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_ECDH`

```
#endif
#ifdef CALG_ECDH
  CIPHEROPTION(CALG_ECDH),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_ECDH_EPHEM`

```
#endif
#ifdef CALG_ECDH_EPHEM
  CIPHEROPTION(CALG_ECDH_EPHEM),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_ECDSA`

```
#endif
#ifdef CALG_ECDSA
  CIPHEROPTION(CALG_ECDSA),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_ECMQV`

```
#endif
#ifdef CALG_ECMQV
  CIPHEROPTION(CALG_ECMQV),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_HASH_REPLACE_OWF`

```
#endif
#ifdef CALG_HASH_REPLACE_OWF
  CIPHEROPTION(CALG_HASH_REPLACE_OWF),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_HMAC`

```
#endif
#ifdef CALG_HMAC
  CIPHEROPTION(CALG_HMAC),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_HUGHES_MD5`

```
#endif
#ifdef CALG_HUGHES_MD5
  CIPHEROPTION(CALG_HUGHES_MD5),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_MAC`

```
  CIPHEROPTION(CALG_SHA1),
  CIPHEROPTION(CALG_MAC),
  CIPHEROPTION(CALG_RSA_SIGN),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_MD2`

```
static const struct algo algs[]= {
  CIPHEROPTION(CALG_MD2),
  CIPHEROPTION(CALG_MD4),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_MD4`

```
  CIPHEROPTION(CALG_MD2),
  CIPHEROPTION(CALG_MD4),
  CIPHEROPTION(CALG_MD5),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_MD5`

```
  CIPHEROPTION(CALG_MD4),
  CIPHEROPTION(CALG_MD5),
  CIPHEROPTION(CALG_SHA),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_NO_SIGN`

```
/* ifdefs for the options that are defined conditionally in wincrypt.h */
#ifdef CALG_NO_SIGN
  CIPHEROPTION(CALG_NO_SIGN),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_PCT1_MASTER`

```
#endif
#ifdef CALG_PCT1_MASTER
  CIPHEROPTION(CALG_PCT1_MASTER),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_RC2`

```
  CIPHEROPTION(CALG_DESX),
  CIPHEROPTION(CALG_RC2),
  CIPHEROPTION(CALG_RC4),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_RC4`

```
  CIPHEROPTION(CALG_RC2),
  CIPHEROPTION(CALG_RC4),
  CIPHEROPTION(CALG_SEAL),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_RC5`

```
#endif
#ifdef CALG_RC5
  CIPHEROPTION(CALG_RC5),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_RSA_KEYX`

```
#endif
  CIPHEROPTION(CALG_RSA_KEYX),
  CIPHEROPTION(CALG_DES),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_RSA_SIGN`

```
  CIPHEROPTION(CALG_MAC),
  CIPHEROPTION(CALG_RSA_SIGN),
  CIPHEROPTION(CALG_DSS_SIGN),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SCHANNEL_ENC_KEY`

```
#endif
#ifdef CALG_SCHANNEL_ENC_KEY
  CIPHEROPTION(CALG_SCHANNEL_ENC_KEY),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SCHANNEL_MAC_KEY`

```
#endif
#ifdef CALG_SCHANNEL_MAC_KEY
  CIPHEROPTION(CALG_SCHANNEL_MAC_KEY),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SCHANNEL_MASTER_HASH`

```
#endif
#ifdef CALG_SCHANNEL_MASTER_HASH
  CIPHEROPTION(CALG_SCHANNEL_MASTER_HASH),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SEAL`

```
  CIPHEROPTION(CALG_RC4),
  CIPHEROPTION(CALG_SEAL),
#ifdef CALG_DH_SF
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SHA`

```

#ifndef CALG_SHA_256
#  define CALG_SHA_256 0x0000800c
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SHA1`

```
  CIPHEROPTION(CALG_SHA),
  CIPHEROPTION(CALG_SHA1),
  CIPHEROPTION(CALG_MAC),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SHA_256`

```

#ifndef CALG_SHA_256
#  define CALG_SHA_256 0x0000800c
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SHA_384`

```
#endif
#ifdef CALG_SHA_384
  CIPHEROPTION(CALG_SHA_384),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SHA_512`

```
#endif
#ifdef CALG_SHA_512
  CIPHEROPTION(CALG_SHA_512),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SKIPJACK`

```
#endif
  CIPHEROPTION(CALG_SKIPJACK),
#ifdef CALG_TEK
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SSL2_MASTER`

```
#endif
#ifdef CALG_SSL2_MASTER
  CIPHEROPTION(CALG_SSL2_MASTER),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SSL3_MASTER`

```
  CIPHEROPTION(CALG_SSL3_SHAMD5),
#ifdef CALG_SSL3_MASTER
  CIPHEROPTION(CALG_SSL3_MASTER),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_SSL3_SHAMD5`

```
  CIPHEROPTION(CALG_CYLINK_MEK),
  CIPHEROPTION(CALG_SSL3_SHAMD5),
#ifdef CALG_SSL3_MASTER
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_TEK`

```
  CIPHEROPTION(CALG_SKIPJACK),
#ifdef CALG_TEK
  CIPHEROPTION(CALG_TEK),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_TLS1PRF`

```
#endif
#ifdef CALG_TLS1PRF
  CIPHEROPTION(CALG_TLS1PRF),
```

[↑ Back to docs](schannel_c_docs.md)

### `CALG_TLS1_MASTER`

```
#endif
#ifdef CALG_TLS1_MASTER
  CIPHEROPTION(CALG_TLS1_MASTER),
```

[↑ Back to docs](schannel_c_docs.md)

### `CAfile`

```
#ifdef HAS_MANUAL_VERIFY_API
  if(conn_config->CAfile || conn_config->ca_info_blob) {
    if(curlx_verify_windows_version(6, 1, 0, PLATFORM_WINNT,
```

[↑ Back to docs](schannel_c_docs.md)

### `CAinfo_blob_digest`

```
  if(ca_info_blob) {
    if(!share->CAinfo_blob_digest) {
      return NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `CAinfo_blob_size`

```
    }
    if(share->CAinfo_blob_size != ca_info_blob->len) {
      return NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `CCM`

```

#ifndef BCRYPT_CHAIN_MODE_CCM
#define BCRYPT_CHAIN_MODE_CCM L"ChainingModeCCM"
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_CONTEXT`

```
#ifdef HAS_CLIENT_CERT_PATH
  PCCERT_CONTEXT client_certs[1] = { NULL };
  HCERTSTORE client_cert_store = NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_FIND_ANY`

```
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
        CERT_FIND_ANY, NULL, NULL);

```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_FIND_HASH`

```
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
        CERT_FIND_HASH, &cert_thumbprint, NULL);

```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_STORE_OPEN_EXISTING_FLAG`

```
                      (HCRYPTPROV)NULL,
                      CERT_STORE_OPEN_EXISTING_FLAG | cert_store_name,
                      cert_store_path);
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_STORE_PROV_SYSTEM_A`

```
#else
#define CURL_CERT_STORE_PROV_SYSTEM CERT_STORE_PROV_SYSTEM_A
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_STORE_PROV_SYSTEM_W`

```
#ifdef UNICODE
#define CURL_CERT_STORE_PROV_SYSTEM CERT_STORE_PROV_SYSTEM_W
#else
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_CURRENT_SERVICE`

```
  else if(_tcsncmp(path, TEXT("CurrentService"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_CURRENT_SERVICE;
  else if(_tcsncmp(path, T...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_CURRENT_USER`

```
  if(_tcsncmp(path, TEXT("CurrentUser"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER;
  else if(_tcsncmp(path, TEXT("LocalM...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_CURRENT_USER_GROUP_POLICY`

```
                   store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER_GROUP_POLICY;
  else if(_tcsncmp(path, TEXT("LocalMachineGro...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_LOCAL_MACHINE`

```
  else if(_tcsncmp(path, TEXT("LocalMachine"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_LOCAL_MACHINE;
  else if(_tcsncmp(path, TEXT(...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_LOCAL_MACHINE_ENTERPRISE`

```
                   store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_LOCAL_MACHINE_ENTERPRISE;
  else
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_LOCAL_MACHINE_GROUP_POLICY`

```
                   store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_LOCAL_MACHINE_GROUP_POLICY;
  else if(_tcsncmp(path, TEXT("LocalMachineEn...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_SERVICES`

```
  else if(_tcsncmp(path, TEXT("Services"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_SERVICES;
  else if(_tcsncmp(path, TEXT("Users"),...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_SYSTEM_STORE_USERS`

```
  else if(_tcsncmp(path, TEXT("Users"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_USERS;
  else if(_tcsncmp(path, TEXT("CurrentUserGro...
```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_THUMBPRINT_DATA_LEN`

```
#define CERT_THUMBPRINT_STR_LEN 40
#define CERT_THUMBPRINT_DATA_LEN 20

```

[↑ Back to docs](schannel_c_docs.md)

### `CERT_THUMBPRINT_STR_LEN`

```

#define CERT_THUMBPRINT_STR_LEN 40
#define CERT_THUMBPRINT_DATA_LEN 20
```

[↑ Back to docs](schannel_c_docs.md)

### `CHACHA20_POLY1305`

```

#ifndef BCRYPT_CHACHA20_POLY1305_ALGORITHM
#define BCRYPT_CHACHA20_POLY1305_ALGORITHM L"CHACHA20_POLY1305"
```

[↑ Back to docs](schannel_c_docs.md)

### `CIPHEROPTION`

```
#define LONGEST_ALG_ID 32
#define CIPHEROPTION(x) {#x, x}

```

[↑ Back to docs](schannel_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_c_docs.md)

### `CP_UTF8`

```
        if(pwd_len > 0)
          str_w_len = MultiByteToWideChar(CP_UTF8,
                                          MB_ERR_INVALID_CHARS,
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPTO_SETTINGS`

```
    TLS_PARAMETERS tls_parameters = { 0 };
    CRYPTO_SETTINGS crypto_settings[4] = { { 0 } };
    UNICODE_STRING blocked_ccm_modes[1] = { { 0 } };
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_DATA_BLOB`

```
      */
      CRYPT_DATA_BLOB datablob;
      WCHAR* pszPassword;
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_E_NOT_FOUND`

```
      if(!client_certs[0]) {
        /* CRYPT_E_NOT_FOUND / E_INVALIDARG */
        CertCloseStore(cert_store, 0);
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_HASH_BLOB`

```
    TCHAR *cert_thumbprint_str = NULL;
    CRYPT_HASH_BLOB cert_thumbprint;
    BYTE cert_thumbprint_data[CERT_THUMBPRINT_DATA_LEN];
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_SILENT`

```
  if(!CryptAcquireContext(&hProv, NULL, NULL, provType,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return; /* failed */
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_STRING_HEX`

```
                              CERT_THUMBPRINT_STR_LEN,
                              CRYPT_STRING_HEX,
                              cert_thumbprint_d...
```

[↑ Back to docs](schannel_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
  if(!CryptAcquireContext(&hProv, NULL, NULL, provType,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return; /* failed */
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_AGAIN`

```
                               &result);
      if(result == CURLE_AGAIN) {
        connssl->io_need = CURL_SSL_IO_NEED_RECV;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    failf(data, "SSL versions not supported");
    return CURLE_NOT_BUILT_IN;
  default:
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL/TLS connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!*store_path)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
            Curl_sspi_strerror(sspi_status, buffer, sizeof(buffer)));
      return CURLE_PEER_FAILED_VERIFICATION;
      /*
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_RECV_ERROR`

```
                     "schannel: recv returned CURLE_AGAIN"));
      else if(*err == CURLE_RECV_ERROR)
        infof(data, "schannel: recv returned CUR...
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SEND_ERROR`

```
    if(sspi_status != SEC_E_OK) {
      *err = CURLE_SEND_ERROR;
      return -1;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
            "certificate verification via CA bundle file.");
      return CURLE_SSL_CACERT_BADFILE;
    }
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
  if(!sep)
    return CURLE_SSL_CERTPROBLEM;

```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SSL_CIPHER`

```
    else
      return CURLE_SSL_CIPHER;
    startCur = strchr(startCur, ':');
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
        failf(data, "schannel: TLS 1.3 not supported on Windows prior to 11");
        return CURLE_SSL_CONNECT_ERROR;
      }
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;

```

[↑ Back to docs](schannel_c_docs.md)

### `CURLINFO`

```
static void *schannel_get_internals(struct ssl_connect_data *connssl,
                                    CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLOPT_SSLVERSION`

```
  default:
    failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLOPT_SSL_CIPHER_LIST`

```
     long as the user did not set a legacy algorithm list
     (CURLOPT_SSL_CIPHER_LIST). */
  if(!conn_config->cipher_list &&
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLSSLBACKEND_SCHANNEL`

```
const struct Curl_ssl Curl_ssl_schannel = {
  { CURLSSLBACKEND_SCHANNEL, "schannel" }, /* info */

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_CERT_STORE_PROV_SYSTEM`

```
#ifdef UNICODE
#define CURL_CERT_STORE_PROV_SYSTEM CERT_STORE_PROV_SYSTEM_W
#else
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  pubkey_ptr = Curl_ssl_cf_is_proxy(cf)?
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
    else {
#ifndef CURL_DISABLE_VERBOSE_STRINGS
      char buffer[STRERROR_LEN];
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
        if(prev_alpn != cf->conn->alpn &&
           prev_alpn != CURL_HTTP_VERSION_NONE) {
          /* Renegotiation selected a different protocol n...
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SCHANNEL_BUFFER_FREE_SIZE`

```
#define CURL_SCHANNEL_BUFFER_INIT_SIZE   4096
#define CURL_SCHANNEL_BUFFER_FREE_SIZE   1024

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SCHANNEL_BUFFER_INIT_SIZE`

```
/* Both schannel buffer sizes must be > 0 */
#define CURL_SCHANNEL_BUFFER_INIT_SIZE   4096
#define CURL_SCHANNEL_BUFFER_FREE_SIZE   1024
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SHA256_DIGEST_LENGTH`

```
  struct curltime now;
  unsigned char info_blob_digest[CURL_SHA256_DIGEST_LENGTH];

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd : CURL_SOCKET_BAD;
      curl_socket_t ...
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
  switch(conn_config->version) {
  case CURL_SSLVERSION_DEFAULT:
  case CURL_SSLVERSION_TLSv1:
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  case CURL_SSLVERSION_MAX_NONE:
  case CURL_SSLVERSION_MAX_DEFAULT:

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
  switch(ssl_version_max) {
  case CURL_SSLVERSION_MAX_NONE:
  case CURL_SSLVERSION_MAX_DEFAULT:
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
    else /* Windows 10 and older */
      ssl_version_max = CURL_SSLVERSION_MAX_TLSv1_2;

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
                                    VERSION_GREATER_THAN_EQUAL)) {
      ssl_version_max = CURL_SSLVERSION_MAX_TLSv1_3;
    }
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
  case CURL_SSLVERSION_SSLv3:
  case CURL_SSLVERSION_SSLv2:
    failf(data, "SSL versions not supported");
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
  }
  case CURL_SSLVERSION_SSLv3:
  case CURL_SSLVERSION_SSLv2:
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
    switch(i) {
    case CURL_SSLVERSION_TLSv1_0:
      (*enabled_protocols) |= SP_PROT_TLS1_0_CLIENT;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
    switch(i) {
    case CURL_SSLVERSION_TLSv1_0:
      (*enabled_protocols) |= SP_PROT_TLS1_0_CLIENT;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
      break;
    case CURL_SSLVERSION_TLSv1_1:
      (*enabled_protocols) |= SP_PROT_TLS1_1_CLIENT;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
      break;
    case CURL_SSLVERSION_TLSv1_2:
      (*enabled_protocols) |= SP_PROT_TLS1_2_CLIENT;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
      break;
    case CURL_SSLVERSION_TLSv1_3:

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```
  doread = (connssl->io_need & CURL_SSL_IO_NEED_SEND)? FALSE : TRUE;
  connssl->io_need = CURL_SSL_IO_NEED_NONE;

```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
      if(result == CURLE_AGAIN) {
        connssl->io_need = CURL_SSL_IO_NEED_RECV;
        DEBUGF(infof(data, "schannel: failed to receive handshake,...
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```

  doread = (connssl->io_need & CURL_SSL_IO_NEED_SEND)? FALSE : TRUE;
  connssl->io_need = CURL_SSL_IO_NEED_NONE;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_SSL_PEER_DNS`

```
  /* Warn if SNI is disabled due to use of an IP address */
  if(connssl->peer.type != CURL_SSL_PEER_DNS) {
    infof(data, "schannel: using IP addres...
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_TRC_CF`

```
    else {
      CURL_TRC_CF(data, cf, "SSL shutdown, error %d", result);
      result = CURLE_RECV_ERROR;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURL_WINDOWS_APP`

```
{
#ifdef CURL_WINDOWS_APP
  (void)input;
```

[↑ Back to docs](schannel_c_docs.md)

### `CURLcode`

```

static CURLcode schannel_pkp_pin_peer_pubkey(struct Curl_cfilter *cf,
                                             struct Curl_easy *data,
```

[↑ Back to docs](schannel_c_docs.md)

### `CertCloseStore`

```
              cert_showfilename_error, GetLastError());
        CertCloseStore(cert_store, 0);
        return CURLE_SSL_CERTPROBLEM;
```

[↑ Back to docs](schannel_c_docs.md)

### `CertEnumCertificatesInStore`

```
  while(should_continue &&
        (current_context = CertEnumCertificatesInStore(
          context->hCertStore,
```

[↑ Back to docs](schannel_c_docs.md)

### `CertFindCertificateInStore`

```

      client_certs[0] = CertFindCertificateInStore(
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
```

[↑ Back to docs](schannel_c_docs.md)

### `CertFreeCertificateContext`

```
    if(client_certs[0])
      CertFreeCertificateContext(client_certs[0]);
    if(client_cert_store)
```

[↑ Back to docs](schannel_c_docs.md)

### `CertOpenStore`

```
      cert_store =
        CertOpenStore(CURL_CERT_STORE_PROV_SYSTEM, 0,
                      (HCRYPTPROV)NULL,
```

[↑ Back to docs](schannel_c_docs.md)

### `Certificate`

```

      client_certs[0] = CertFindCertificateInStore(
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
```

[↑ Back to docs](schannel_c_docs.md)

### `ChaCha20`

```
    /*
      Disable ChaCha20-Poly1305.
    */
```

[↑ Back to docs](schannel_c_docs.md)

### `ChainingModeCCM`

```
#ifndef BCRYPT_CHAIN_MODE_CCM
#define BCRYPT_CHAIN_MODE_CCM L"ChainingModeCCM"
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `ChainingModeGCM`

```
#ifndef BCRYPT_CHAIN_MODE_GCM
#define BCRYPT_CHAIN_MODE_GCM L"ChainingModeGCM"
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `Connection`

```
  /* See https://msdn.microsoft.com/en-us/library/windows/desktop/aa380138.aspx
   * Shutting Down an Schannel Connection
   */
```

[↑ Back to docs](schannel_c_docs.md)

### `Convert`

```

      /* Convert key-pair data to the in-memory certificate store */
      datablob.pbData = (BYTE*)certdata;
```

[↑ Back to docs](schannel_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptAcquireContext`

```

  if(!CryptAcquireContext(&hProv, NULL, NULL, provType,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptCreateHash`

```
  do {
    if(!CryptCreateHash(hProv, algId, 0, 0, &hHash))
      break; /* failed */
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptDestroyHash`

```
  if(hHash)
    CryptDestroyHash(hHash);

```

[↑ Back to docs](schannel_c_docs.md)

### `CryptGetHashParam`

```
    /* get hash size */
    if(!CryptGetHashParam(hHash, HP_HASHSIZE, (BYTE *)&cbHashSize,
                          &dwHashSizeLen, 0))
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptHashData`

```

    if(!CryptHashData(hHash, input, (DWORD)inputlen, 0))
      break; /* failed */
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptReleaseContext`

```
  if(hProv)
    CryptReleaseContext(hProv, 0);
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `CryptStringToBinary`

```

      if(!CryptStringToBinary(cert_thumbprint_str,
                              CERT_THUMBPRINT_STR_LEN,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_X509certificate`

```
    DWORD x509_der_len;
    struct Curl_X509certificate x509_parsed;
    struct Curl_asn1Element *pubkey;
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_alpn_set_negotiated`

```

      Curl_alpn_set_negotiated(cf, data, alpn_result.ProtocolId,
                               alpn_result.ProtocolIdSize);
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_alpn_to_proto_buf`

```

    result = Curl_alpn_to_proto_buf(&proto, connssl->alpn);
    if(result) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_alpn_to_proto_str`

```

    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_asn1Element`

```
    struct Curl_X509certificate x509_parsed;
    struct Curl_asn1Element *pubkey;

```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_cfilter`

```

static CURLcode schannel_pkp_pin_peer_pubkey(struct Curl_cfilter *cf,
                                             struct Curl_easy *data,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  timediff_t timeout_ms;
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_conn_cf_recv`

```
      /* read encrypted handshake data from socket */
      nread = Curl_conn_cf_recv(cf->next, data,
                               (char *) (backend...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_conn_cf_send`

```
  /* send initial handshake data which is now stored in output buffer */
  written = Curl_conn_cf_send(cf->next, data,
                              o...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_easy`

```
static CURLcode schannel_pkp_pin_peer_pubkey(struct Curl_cfilter *cf,
                                             struct Curl_easy *data,
           ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_extract_certinfo`

```
                       args->idx;
    args->result = Curl_extract_certinfo(args->data, insert_index,
                                         beg, end...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_hash_add2`

```
    }
    if(!Curl_hash_add2(&multi->proto_hash,
                       (void *)MPROTO_SCHANNEL_CERT_SHARE_KEY,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_hash_pick`

```

  share = Curl_hash_pick(&multi->proto_hash,
                         (void *)MPROTO_SCHANNEL_CERT_SHARE_KEY,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_multi`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct Curl_multi *multi = data->multi;
  const struct curl_blob *ca_...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_cert_status_request`

```
  schannel_random,                   /* random */
  Curl_none_cert_status_request,     /* cert_status_request */
  schannel_connect,                  ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_check_cxn`

```
  schannel_version,                  /* version */
  Curl_none_check_cxn,               /* check_cxn */
  schannel_shutdown,                 /* shutdo...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_close_all`

```
  schannel_close,                    /* close_one */
  Curl_none_close_all,               /* close_all */
  Curl_none_set_engine,              /* set_...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,      /* set_engine_default */
  Curl_none_engines_list,            /* engines_list */
  Curl_none_false_start,        ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,            /* engines_list */
  Curl_none_false_start,             /* false_start */
  schannel_sha256sum,                /*...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,               /* close_all */
  Curl_none_set_engine,              /* set_engine */
  Curl_none_set_engine_default,      /* set...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,              /* set_engine */
  Curl_none_set_engine_default,      /* set_engine_default */
  Curl_none_engines_list,         ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_now`

```
  if(timeout_ms >= 0) {
    now = Curl_now();
    elapsed_ms = Curl_timediff(now, share->time);
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_parseX509`

```
    memset(&x509_parsed, 0, sizeof(x509_parsed));
    if(Curl_parseX509(&x509_parsed, x509_der, x509_der + x509_der_len))
      break;
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_pin_peer_pubkey`

```

    result = Curl_pin_peer_pubkey(data,
                                  pinnedpubkey,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_safefree`

```
          Curl_sspi_strerror(sspi_status, buffer, sizeof(buffer)));
    Curl_safefree(backend->cred);
    switch(sspi_status) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_schannel_cred`

```
  /* allocate memory for the reusable credential handle */
  backend->cred = (struct Curl_schannel_cred *)
    calloc(1, sizeof(struct Curl_schannel_c...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_schannel_ctxt`

```
  /* allocate memory for the security context handle */
  backend->ctxt = (struct Curl_schannel_ctxt *)
    calloc(1, sizeof(struct Curl_schannel_ctxt...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_schannel_get_cached_cert_store`

```

HCERTSTORE Curl_schannel_get_cached_cert_store(struct Curl_cfilter *cf,
                                               const struct Curl_easy *data)
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_schannel_set_cached_cert_store`

```

bool Curl_schannel_set_cached_cert_store(struct Curl_cfilter *cf,
                                         const struct Curl_easy *data,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               nonblocking ? 0 : timeout_ms);
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  long ssl_version = conn_config->version;
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  schannel_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,           /* adjust_pollset */
  schannel_get_internals,    ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  long ssl_version = conn_config->version;
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
#ifndef CURL_DISABLE_PROXY
  pubkey_ptr = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
                              (void **)&old_cred, NULL)) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_init_certinfo`

```

    result = Curl_ssl_init_certinfo(data, certs_count);
    if(!result) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_schannel`

```

const struct Curl_ssl Curl_ssl_schannel = {
  { CURLSSLBACKEND_SCHANNEL, "schannel" }, /* info */
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_sessionid_lock`

```
  if(ssl_config->primary.cache_session) {
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
    }
    Curl_ssl_sessionid_unlock(data);
  }
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_ssl_set_sessionid`

```
    backend->cred->refcount++;
    result = Curl_ssl_set_sessionid(cf, data, &connssl->peer, backend->cred,
                                    sizeof...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_sspi_global_cleanup`

```
{
  Curl_sspi_global_cleanup();
}
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_sspi_global_init`

```
{
  return (Curl_sspi_global_init() == CURLE_OK ? 1 : 0);
}
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_sspi_strerror`

```
    failf(data, "schannel: AcquireCredentialsHandle failed: %s",
          Curl_sspi_strerror(sspi_status, buffer, sizeof(buffer)));
    Curl_safefree...
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_timediff`

```
    now = Curl_now();
    elapsed_ms = Curl_timediff(now, share->time);
    if(elapsed_ms >= timeout_ms) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_timeleft`

```
    /* check out how much more time we are allowed */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_verify_certificate`

```
    /* Certificate verification also verifies the hostname if verifyhost */
    return Curl_verify_certificate(cf, data);
  }
```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_verify_host`

```
  if(!conn_config->verifypeer && conn_config->verifyhost)
    return Curl_verify_host(cf, data);

```

[↑ Back to docs](schannel_c_docs.md)

### `Curl_win32_random`

```

  return Curl_win32_random(entropy, length);
}
```

[↑ Back to docs](schannel_c_docs.md)

### `CurrentService`

```
    *store_name = CERT_SYSTEM_STORE_LOCAL_MACHINE;
  else if(_tcsncmp(path, TEXT("CurrentService"), store_name_len) == 0)
    *store_name = CERT_SYSTE...
```

[↑ Back to docs](schannel_c_docs.md)

### `CurrentUser`

```

  if(_tcsncmp(path, TEXT("CurrentUser"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER;
```

[↑ Back to docs](schannel_c_docs.md)

### `CurrentUserGroupPolicy`

```
    *store_name = CERT_SYSTEM_STORE_USERS;
  else if(_tcsncmp(path, TEXT("CurrentUserGroupPolicy"),
                   store_name_len) == 0)
```

[↑ Back to docs](schannel_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(backend);

```

[↑ Back to docs](schannel_c_docs.md)

### `DEBUGF`

```

      DEBUGF(infof(data, "schannel: disabled server certificate revocation "
                   "checks"));
```

[↑ Back to docs](schannel_c_docs.md)

### `DWORD`

```
static CURLcode
schannel_set_ssl_version_min_max(DWORD *enabled_protocols,
                                 struct Curl_cfilter *cf,
```

[↑ Back to docs](schannel_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
```

[↑ Back to docs](schannel_c_docs.md)

### `DecryptMessage`

```
         backend->recv_connection_closed)) {
    /* prepare data buffer for DecryptMessage call */
    InitSecBuffer(&inbuf[0], SECBUFFER_DATA, backen...
```

[↑ Back to docs](schannel_c_docs.md)

### `DeleteSecurityContext`

```
    DEBUGF(infof(data, "schannel: clear security context handle"));
    s_pSecFn->DeleteSecurityContext(&backend->ctxt->ctxt_handle);
    Curl_safefre...
```

[↑ Back to docs](schannel_c_docs.md)

### `Determine`

```
       leaf-to-root order while all previous versions of Windows enumerate
       certificates in root-to-leaf order. Determine the order of enumerati...
```

[↑ Back to docs](schannel_c_docs.md)

### `Disable`

```

    /* Disable TLS_AES_128_CCM_8_SHA256 and/or TLS_AES_128_CCM_SHA256 */
    if(disable_aes_ccm_8_sha256 || disable_aes_ccm_sha256) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Disallow`

```
      /*
        Disallow AES_CCM algorithm.
      */
```

[↑ Back to docs](schannel_c_docs.md)

### `Down`

```
  /* See https://msdn.microsoft.com/en-us/library/windows/desktop/aa380138.aspx
   * Shutting Down an Schannel Connection
   */
```

[↑ Back to docs](schannel_c_docs.md)


## E

### `ERROR_INVALID_PASSWORD`

```
        DWORD errorcode = GetLastError();
        if(errorcode == ERROR_INVALID_PASSWORD)
          failf(data, "schannel: Failed to import cert file ...
```

[↑ Back to docs](schannel_c_docs.md)

### `E_INVALIDARG`

```
      if(!client_certs[0]) {
        /* CRYPT_E_NOT_FOUND / E_INVALIDARG */
        CertCloseStore(cert_store, 0);
```

[↑ Back to docs](schannel_c_docs.md)

### `EncryptMessage`

```
  /* https://msdn.microsoft.com/en-us/library/windows/desktop/aa375390.aspx */
  sspi_status = s_pSecFn->EncryptMessage(&backend->ctxt->ctxt_handle, 0...
```

[↑ Back to docs](schannel_c_docs.md)

### `Encrypted`

```
  if(len == (size_t)written)
    /* Encrypted message including header, data and trailer entirely sent.
       The return value is the number of unenc...
```

[↑ Back to docs](schannel_c_docs.md)

### `Error`

```
      if(!cert_store) {
        DWORD errorcode = GetLastError();
        if(errorcode == ERROR_INVALID_PASSWORD)
```

[↑ Back to docs](schannel_c_docs.md)


## F

### `FALSE`

```
        if(cert_tell < 0)
          continue_reading = FALSE;
        else
```

[↑ Back to docs](schannel_c_docs.md)

### `FILE`

```
    HCERTSTORE cert_store = NULL;
    FILE *fInCert = NULL;
    void *certdata = NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `Failed`

```
      if(result && !fInCert) {
        failf(data, "schannel: Failed to get certificate location"
              " or file for %s",
```

[↑ Back to docs](schannel_c_docs.md)

### `Forums`

```
      /* Reading a .P12 or .pfx file, like the example at bottom of
         https://social.msdn.microsoft.com/Forums/windowsdesktop/
         en-US/3...
```

[↑ Back to docs](schannel_c_docs.md)

### `FreeContextBuffer`

```
                              &result);
  s_pSecFn->FreeContextBuffer(outbuf.pvBuffer);
  if((result != CURLE_OK) || (outbuf.cbBuffer != (size_t) writ...
```

[↑ Back to docs](schannel_c_docs.md)

### `FreeCredentialsHandle`

```
    if(cred->refcount == 0) {
      s_pSecFn->FreeCredentialsHandle(&cred->cred_handle);
      curlx_unicodefree(cred->sni_hostname);
```

[↑ Back to docs](schannel_c_docs.md)

### `Function`

```

/* Function allocates memory for store_path only if CURLE_OK is returned */
static CURLcode
```

[↑ Back to docs](schannel_c_docs.md)


## G

### `GetLastError`

```
      if(!cert_store) {
        DWORD errorcode = GetLastError();
        if(errorcode == ERROR_INVALID_PASSWORD)
```

[↑ Back to docs](schannel_c_docs.md)

### `GetModuleHandle`

```
  backend->use_alpn = connssl->alpn &&
    !GetProcAddress(GetModuleHandle(TEXT("ntdll")),
                    "wine_get_version") &&
```

[↑ Back to docs](schannel_c_docs.md)

### `GetProcAddress`

```
  backend->use_alpn = connssl->alpn &&
    !GetProcAddress(GetModuleHandle(TEXT("ntdll")),
                    "wine_get_version") &&
```

[↑ Back to docs](schannel_c_docs.md)


## H

### `HAS_ALPN`

```
#if defined(_MSC_VER) && (_MSC_VER >= 1800) && !defined(_USING_V110_SDK71_)
#  define HAS_ALPN 1
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `HAS_CLIENT_CERT_PATH`

```

#ifdef HAS_CLIENT_CERT_PATH
#ifdef UNICODE
```

[↑ Back to docs](schannel_c_docs.md)

### `HAS_MANUAL_VERIFY_API`

```
  if(conn_config->verifypeer) {
#ifdef HAS_MANUAL_VERIFY_API
    if(backend->use_manual_cred_validation)
```

[↑ Back to docs](schannel_c_docs.md)

### `HCERTSTORE`

```
  PCCERT_CONTEXT client_certs[1] = { NULL };
  HCERTSTORE client_cert_store = NULL;
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `HCRYPTHASH`

```
  HCRYPTPROV hProv = 0;
  HCRYPTHASH hHash = 0;
  DWORD cbHashSize = 0;
```

[↑ Back to docs](schannel_c_docs.md)

### `HCRYPTPROV`

```
        CertOpenStore(CURL_CERT_STORE_PROV_SYSTEM, 0,
                      (HCRYPTPROV)NULL,
                      CERT_STORE_OPEN_EXISTING_FLAG | ce...
```

[↑ Back to docs](schannel_c_docs.md)

### `HP_HASHSIZE`

```
    /* get hash size */
    if(!CryptGetHashParam(hHash, HP_HASHSIZE, (BYTE *)&cbHashSize,
                          &dwHashSizeLen, 0))
```

[↑ Back to docs](schannel_c_docs.md)

### `HP_HASHVAL`

```

    if(CryptGetHashParam(hHash, HP_HASHVAL, checksum, &dwChecksumLen, 0))
      break; /* failed */
```

[↑ Back to docs](schannel_c_docs.md)

### `Here`

```
      send on the next invocation.
      Here's the catch with this - if we tell the client that all the
      bytes have been sent, will the client c...
```

[↑ Back to docs](schannel_c_docs.md)

### `Hoersken`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <m...
```

[↑ Back to docs](schannel_c_docs.md)


## I

### `IIS`

```
     * we need the Schannel context to create the Schannel
     * binding to pass the IIS extended protection checks.
     * Available on Windows 7 or...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_ALLOCATE_MEMORY`

```
  backend->req_flags = ISC_REQ_SEQUENCE_DETECT | ISC_REQ_REPLAY_DETECT |
    ISC_REQ_CONFIDENTIALITY | ISC_REQ_ALLOCATE_MEMORY |
    ISC_REQ_STREAM;
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_CONFIDENTIALITY`

```
  backend->req_flags = ISC_REQ_SEQUENCE_DETECT | ISC_REQ_REPLAY_DETECT |
    ISC_REQ_CONFIDENTIALITY | ISC_REQ_ALLOCATE_MEMORY |
    ISC_REQ_STREAM;
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_REPLAY_DETECT`

```
  /* security request flags */
  backend->req_flags = ISC_REQ_SEQUENCE_DETECT | ISC_REQ_REPLAY_DETECT |
    ISC_REQ_CONFIDENTIALITY | ISC_REQ_ALLOCATE...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_SEQUENCE_DETECT`

```
  /* security request flags */
  backend->req_flags = ISC_REQ_SEQUENCE_DETECT | ISC_REQ_REPLAY_DETECT |
    ISC_REQ_CONFIDENTIALITY | ISC_REQ_ALLOCATE...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_STREAM`

```
    ISC_REQ_CONFIDENTIALITY | ISC_REQ_ALLOCATE_MEMORY |
    ISC_REQ_STREAM;

```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_REQ_USE_SUPPLIED_CREDS`

```
  if(!ssl_config->auto_client_cert) {
    backend->req_flags |= ISC_REQ_USE_SUPPLIED_CREDS;
  }
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_RET_ALLOCATED_MEMORY`

```
      failf(data, "schannel: failed to setup confidentiality");
    if(!(backend->ret_flags & ISC_RET_ALLOCATED_MEMORY))
      failf(data, "schannel: ...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_RET_CONFIDENTIALITY`

```
      failf(data, "schannel: failed to setup replay detection");
    if(!(backend->ret_flags & ISC_RET_CONFIDENTIALITY))
      failf(data, "schannel: ...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_RET_REPLAY_DETECT`

```
      failf(data, "schannel: failed to setup sequence detection");
    if(!(backend->ret_flags & ISC_RET_REPLAY_DETECT))
      failf(data, "schannel: ...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_RET_SEQUENCE_DETECT`

```
  if(backend->ret_flags != backend->req_flags) {
    if(!(backend->ret_flags & ISC_RET_SEQUENCE_DETECT))
      failf(data, "schannel: failed to setup ...
```

[↑ Back to docs](schannel_c_docs.md)

### `ISC_RET_STREAM`

```
      failf(data, "schannel: failed to setup memory allocation");
    if(!(backend->ret_flags & ISC_RET_STREAM))
      failf(data, "schannel: failed t...
```

[↑ Back to docs](schannel_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `InitSecBuffer`

```

static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
```

[↑ Back to docs](schannel_c_docs.md)

### `InitSecBufferDesc`

```

static void InitSecBufferDesc(SecBufferDesc *desc, SecBuffer *BufArr,
                              unsigned long NumArrElem)
```

[↑ Back to docs](schannel_c_docs.md)

### `InitializeSecurityContext`

```
    /* A hostname associated with the credential is needed by
       InitializeSecurityContext for SNI and other reasons. */
    snihost = connssl->pe...
```

[↑ Back to docs](schannel_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_c_docs.md)


## L

### `LONGEST_ALG_ID`

```
/* longest is 26, buffer is slightly bigger */
#define LONGEST_ALG_ID 32
#define CIPHEROPTION(x) {#x, x}
```

[↑ Back to docs](schannel_c_docs.md)

### `Length`

```
      */
      blocked_ccm_modes[0].Length = sizeof(BCRYPT_CHAIN_MODE_CCM);
      blocked_ccm_modes[0].MaximumLength = sizeof(BCRYPT_CHAIN_MODE_CCM);
```

[↑ Back to docs](schannel_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `LocalMachine`

```
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER;
  else if(_tcsncmp(path, TEXT("LocalMachine"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_S...
```

[↑ Back to docs](schannel_c_docs.md)

### `LocalMachineEnterprise`

```
    *store_name = CERT_SYSTEM_STORE_LOCAL_MACHINE_GROUP_POLICY;
  else if(_tcsncmp(path, TEXT("LocalMachineEnterprise"),
                   store_name...
```

[↑ Back to docs](schannel_c_docs.md)

### `LocalMachineGroupPolicy`

```
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER_GROUP_POLICY;
  else if(_tcsncmp(path, TEXT("LocalMachineGroupPolicy"),
                   store_name...
```

[↑ Back to docs](schannel_c_docs.md)

### `Looking`

```
      bytes have been sent, will the client call this method again to
      send the buffered data?  Looking at who calls this function, it
      seem...
```

[↑ Back to docs](schannel_c_docs.md)

### `Looks`

```
        }
        /* Looks like server already closed the connection.
         * An error to send our close notify is not a failure. */
```

[↑ Back to docs](schannel_c_docs.md)


## M

### `MB_ERR_INVALID_CHARS`

```
          str_w_len = MultiByteToWideChar(CP_UTF8,
                                          MB_ERR_INVALID_CHARS,
                                   ...
```

[↑ Back to docs](schannel_c_docs.md)

### `MPROTO_SCHANNEL_CERT_SHARE_KEY`

```
  share = Curl_hash_pick(&multi->proto_hash,
                         (void *)MPROTO_SCHANNEL_CERT_SHARE_KEY,
                         sizeof(MPROTO_S...
```

[↑ Back to docs](schannel_c_docs.md)

### `Marc`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <m...
```

[↑ Back to docs](schannel_c_docs.md)

### `Mark`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `MaximumLength`

```
      blocked_ccm_modes[0].Length = sizeof(BCRYPT_CHAIN_MODE_CCM);
      blocked_ccm_modes[0].MaximumLength = sizeof(BCRYPT_CHAIN_MODE_CCM);
      blo...
```

[↑ Back to docs](schannel_c_docs.md)

### `MultiByteToWideChar`

```
        if(pwd_len > 0)
          str_w_len = MultiByteToWideChar(CP_UTF8,
                                          MB_ERR_INVALID_CHARS,
```

[↑ Back to docs](schannel_c_docs.md)


## N

### `NPN`

```
    /* The next four bytes are an indicator that this buffer will contain
       ALPN data, as opposed to NPN, for example. */
    *(unsigned int *)(v...
```

[↑ Back to docs](schannel_c_docs.md)

### `NULL`

```
#endif
  {NULL, 0},
};
```

[↑ Back to docs](schannel_c_docs.md)

### `NUM_CIPHERS`

```

#define NUM_CIPHERS 47 /* There are 47 options listed above */

```

[↑ Back to docs](schannel_c_docs.md)

### `Not`

```

  /* Not supported in schannel */
  (void)send_shutdown;
```

[↑ Back to docs](schannel_c_docs.md)

### `NumArrElem`

```
static void InitSecBufferDesc(SecBufferDesc *desc, SecBuffer *BufArr,
                              unsigned long NumArrElem)
{
```

[↑ Back to docs](schannel_c_docs.md)


## O

### `Our`

```
   *
   * Our priority is to always return as much decrypted data to the caller as
   * possible, even if an error occurs. The state of the decrypted ...
```

[↑ Back to docs](schannel_c_docs.md)


## P

### `P12`

```
    if((fInCert || blob) && (data->set.ssl.cert_type) &&
       (!strcasecompare(data->set.ssl.cert_type, "P12"))) {
      failf(data, "schannel: cert...
```

[↑ Back to docs](schannel_c_docs.md)

### `PCCERT_CONTEXT`

```
#ifdef HAS_CLIENT_CERT_PATH
  PCCERT_CONTEXT client_certs[1] = { NULL };
  HCERTSTORE client_cert_store = NULL;
```

[↑ Back to docs](schannel_c_docs.md)

### `PFXImportCertStore`

```
                                        VERSION_GREATER_THAN_EQUAL))
          cert_store = PFXImportCertStore(&datablob, pszPassword,
               ...
```

[↑ Back to docs](schannel_c_docs.md)

### `PKCS12_NO_PERSIST_KEY`

```

#ifndef PKCS12_NO_PERSIST_KEY
#define PKCS12_NO_PERSIST_KEY 0x00008000
```

[↑ Back to docs](schannel_c_docs.md)

### `PKCS_7_ASN_ENCODING`

```
      client_certs[0] = CertFindCertificateInStore(
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
        CERT_FIND_ANY, NULL, NULL)...
```

[↑ Back to docs](schannel_c_docs.md)

### `PLATFORM_WINNT`

```
    */
    if(curlx_verify_windows_version(10, 0, 20348, PLATFORM_WINNT,
                                    VERSION_GREATER_THAN_EQUAL)) {
```

[↑ Back to docs](schannel_c_docs.md)

### `PROV_RSA_AES`

```
  schannel_checksum(input, inputlen, sha256sum, sha256len,
                    PROV_RSA_AES, CALG_SHA_256);
  return CURLE_OK;
```

[↑ Back to docs](schannel_c_docs.md)

### `PWSTR`

```
      blocked_ccm_modes[0].MaximumLength = sizeof(BCRYPT_CHAIN_MODE_CCM);
      blocked_ccm_modes[0].Buffer = (PWSTR)BCRYPT_CHAIN_MODE_CCM;

```

[↑ Back to docs](schannel_c_docs.md)

### `Poly1305`

```
    /*
      Disable ChaCha20-Poly1305.
    */
```

[↑ Back to docs](schannel_c_docs.md)

### `Pre`

```
    /* Windows Server 2022 and newer (including Windows 11) support TLS 1.3
       built-in. Previous builds of Windows 10 had broken TLS 1.3
       i...
```

[↑ Back to docs](schannel_c_docs.md)

### `Previous`

```
    /* Windows Server 2022 and newer (including Windows 11) support TLS 1.3
       built-in. Previous builds of Windows 10 had broken TLS 1.3
       i...
```

[↑ Back to docs](schannel_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](schannel_c_docs.md)

### `ProtoNegoStatus`

```

    if(alpn_result.ProtoNegoStatus ==
       SecApplicationProtocolNegotiationStatus_Success) {
```

[↑ Back to docs](schannel_c_docs.md)

### `ProtocolId`

```

      Curl_alpn_set_negotiated(cf, data, alpn_result.ProtocolId,
                               alpn_result.ProtocolIdSize);
```

[↑ Back to docs](schannel_c_docs.md)

### `ProtocolIdSize`

```
      Curl_alpn_set_negotiated(cf, data, alpn_result.ProtocolId,
                               alpn_result.ProtocolIdSize);
      if(backend->recv_re...
```

[↑ Back to docs](schannel_c_docs.md)


## Q

### `QueryContextAttributes`

```
    sspi_status =
      s_pSecFn->QueryContextAttributes(&backend->ctxt->ctxt_handle,
                                       SECPKG_ATTR_APPLICATION_P...
```

[↑ Back to docs](schannel_c_docs.md)


## R

### `Read_crt_func`

```

typedef bool(*Read_crt_func)(const CERT_CONTEXT *ccert_context,
                             bool reverse_order, void *arg);
```

[↑ Back to docs](schannel_c_docs.md)

### `Reading`

```
    if(fInCert || blob) {
      /* Reading a .P12 or .pfx file, like the example at bottom of
         https://social.msdn.microsoft.com/Forums/window...
```

[↑ Back to docs](schannel_c_docs.md)

### `Regardless`

```
  }
  /* it is debatable what to return when !len. Regardless we cannot return
     immediately because there may be data to decrypt (in the case we w...
```

[↑ Back to docs](schannel_c_docs.md)

### `Renegotiation`

```
           prev_alpn != CURL_HTTP_VERSION_NONE) {
          /* Renegotiation selected a different protocol now, we cannot
           * deal with this ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Result`

```

  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
```

[↑ Back to docs](schannel_c_docs.md)

### `Run`

```

    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
```

[↑ Back to docs](schannel_c_docs.md)


## S

### `SCHANNEL`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_c_docs.md)

### `SCHANNEL_CRED`

```
static CURLcode
set_ssl_ciphers(SCHANNEL_CRED *schannel_cred, char *ciphers,
                ALG_ID *algIds)
```

[↑ Back to docs](schannel_c_docs.md)

### `SCHANNEL_CRED_VERSION`

```
    SCHANNEL_CRED schannel_cred = { 0 };
    schannel_cred.dwVersion = SCHANNEL_CRED_VERSION;
    schannel_cred.dwFlags = flags;
```

[↑ Back to docs](schannel_c_docs.md)

### `SCHANNEL_SHUTDOWN`

```
    SecBufferDesc outbuf_desc;
    DWORD dwshut = SCHANNEL_SHUTDOWN;

```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CREDENTIALS`

```

    SCH_CREDENTIALS credentials = { 0 };
    TLS_PARAMETERS tls_parameters = { 0 };
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CREDENTIALS_VERSION`

```

    credentials.dwVersion = SCH_CREDENTIALS_VERSION;
    credentials.dwFlags = flags | SCH_USE_STRONG_CRYPTO;
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_AUTO_CRED_VALIDATION`

```
#endif
      flags = SCH_CRED_AUTO_CRED_VALIDATION;

```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_IGNORE_NO_REVOCATION_CHECK`

```
    if(ssl_config->no_revoke) {
      flags |= SCH_CRED_IGNORE_NO_REVOCATION_CHECK |
        SCH_CRED_IGNORE_REVOCATION_OFFLINE;
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_IGNORE_REVOCATION_OFFLINE`

```
      flags |= SCH_CRED_IGNORE_NO_REVOCATION_CHECK |
        SCH_CRED_IGNORE_REVOCATION_OFFLINE;

```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_MANUAL_CRED_VALIDATION`

```
    if(backend->use_manual_cred_validation)
      flags = SCH_CRED_MANUAL_CRED_VALIDATION;
    else
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_NO_DEFAULT_CREDS`

```
    flags &= ~(DWORD)SCH_CRED_USE_DEFAULT_CREDS;
    flags |= SCH_CRED_NO_DEFAULT_CREDS;
    infof(data, "schannel: disabled automatic use of client c...
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_NO_SERVERNAME_CHECK`

```
  if(!conn_config->verifyhost) {
    flags |= SCH_CRED_NO_SERVERNAME_CHECK;
    DEBUGF(infof(data, "schannel: verifyhost setting prevents Schannel fro...
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_REVOCATION_CHECK_CHAIN`

```
      flags |= SCH_CRED_IGNORE_NO_REVOCATION_CHECK |
        SCH_CRED_IGNORE_REVOCATION_OFFLINE | SCH_CRED_REVOCATION_CHECK_CHAIN;

```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_CRED_USE_DEFAULT_CREDS`

```
  if(!ssl_config->auto_client_cert) {
    flags &= ~(DWORD)SCH_CRED_USE_DEFAULT_CREDS;
    flags |= SCH_CRED_NO_DEFAULT_CREDS;
```

[↑ Back to docs](schannel_c_docs.md)

### `SCH_USE_STRONG_CRYPTO`

```

#ifndef SCH_USE_STRONG_CRYPTO
#define SCH_USE_STRONG_CRYPTO           0x00400000
```

[↑ Back to docs](schannel_c_docs.md)

### `SDK`

```

/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_ALERT`

```

#ifndef SECBUFFER_ALERT
#define SECBUFFER_ALERT                 17
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_APPLICATION_PROTOCOLS`

```

    InitSecBuffer(&inbuf, SECBUFFER_APPLICATION_PROTOCOLS, alpn_buffer, cur);
    InitSecBufferDesc(&inbuf_desc, &inbuf, 1);
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_DATA`

```
                ptr, backend->stream_sizes.cbHeader);
  InitSecBuffer(&outbuf[1], SECBUFFER_DATA,
                ptr + backend->stream_sizes.cbHeader...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_EMPTY`

```
  else {
    InitSecBuffer(&inbuf, SECBUFFER_EMPTY, NULL, 0);
    InitSecBufferDesc(&inbuf_desc, &inbuf, 1);
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_EXTRA`

```
    /* check if there was additional remaining encrypted data */
    if(inbuf[1].BufferType == SECBUFFER_EXTRA && inbuf[1].cbBuffer > 0) {
      DEBUG...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_STREAM_HEADER`

```
  /* setup output buffers (header, data, trailer, empty) */
  InitSecBuffer(&outbuf[0], SECBUFFER_STREAM_HEADER,
                ptr, backend->stream_...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_STREAM_TRAILER`

```
                ptr + backend->stream_sizes.cbHeader, curlx_uztoul(len));
  InitSecBuffer(&outbuf[2], SECBUFFER_STREAM_TRAILER,
                ptr + ...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_TOKEN`

```
    /* setup input buffers */
    InitSecBuffer(&inbuf[0], SECBUFFER_TOKEN, malloc(backend->encdata_offset),
                  curlx_uztoul(backend->e...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECBUFFER_VERSION`

```
{
  desc->ulVersion = SECBUFFER_VERSION;
  desc->pBuffers = BufArr;
```

[↑ Back to docs](schannel_c_docs.md)

### `SECPKG_ATTR_APPLICATION_PROTOCOL`

```
      s_pSecFn->QueryContextAttributes(&backend->ctxt->ctxt_handle,
                                       SECPKG_ATTR_APPLICATION_PROTOCOL,
         ...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```

#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* When SSPI is used in combination with Schannel
```

[↑ Back to docs](schannel_c_docs.md)

### `SECPKG_ATTR_REMOTE_CERT_CONTEXT`

```
       certificates in root-to-leaf order. Determine the order of enumeration
       by comparing SECPKG_ATTR_REMOTE_CERT_CONTEXT's pbCertContext with...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECPKG_ATTR_STREAM_SIZES`

```
      &backend->ctxt->ctxt_handle,
      SECPKG_ATTR_STREAM_SIZES,
      &backend->stream_sizes);
```

[↑ Back to docs](schannel_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
      s_pSecFn->AcquireCredentialsHandle(NULL, (TCHAR*)UNISP_NAME,
                                         SECPKG_CRED_OUTBOUND, NULL,
              ...
```

[↑ Back to docs](schannel_c_docs.md)

### `SECURITY_STATUS`

```
#endif
  SECURITY_STATUS sspi_status = SEC_E_OK;
  CURLcode result;
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_APPLICATION_PROTOCOL_MISMATCH`

```
        case SEC_E_UNSUPPORTED_FUNCTION:
        case SEC_E_APPLICATION_PROTOCOL_MISMATCH:
      */
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_INCOMPLETE_MESSAGE`

```
    /* check if the handshake was incomplete */
    if(sspi_status == SEC_E_INCOMPLETE_MESSAGE) {
      backend->encdata_is_incomplete = true;
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```
    switch(sspi_status) {
    case SEC_E_INSUFFICIENT_MEMORY:
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_INTERNAL_ERROR`

```
    case SEC_E_UNKNOWN_CREDENTIALS:
    case SEC_E_INTERNAL_ERROR:
    default:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_INVALID_HANDLE`

```
      /*
        case SEC_E_INVALID_HANDLE:
        case SEC_E_INVALID_TOKEN:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_INVALID_TOKEN`

```
        case SEC_E_INVALID_HANDLE:
        case SEC_E_INVALID_TOKEN:
        case SEC_E_LOGON_DENIED:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_LOGON_DENIED`

```
        case SEC_E_INVALID_TOKEN:
        case SEC_E_LOGON_DENIED:
        case SEC_E_TARGET_UNKNOWN:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_NOT_OWNER`

```
    case SEC_E_SECPKG_NOT_FOUND:
    case SEC_E_NOT_OWNER:
    case SEC_E_UNKNOWN_CREDENTIALS:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_NO_AUTHENTICATING_AUTHORITY`

```
        case SEC_E_TARGET_UNKNOWN:
        case SEC_E_NO_AUTHENTICATING_AUTHORITY:
        case SEC_E_INTERNAL_ERROR:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_NO_CREDENTIALS`

```
      return CURLE_OUT_OF_MEMORY;
    case SEC_E_NO_CREDENTIALS:
    case SEC_E_SECPKG_NOT_FOUND:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_OK`

```
#endif
  SECURITY_STATUS sspi_status = SEC_E_OK;
  CURLcode result;
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_SECPKG_NOT_FOUND`

```
    case SEC_E_NO_CREDENTIALS:
    case SEC_E_SECPKG_NOT_FOUND:
    case SEC_E_NOT_OWNER:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_TARGET_UNKNOWN`

```
        case SEC_E_LOGON_DENIED:
        case SEC_E_TARGET_UNKNOWN:
        case SEC_E_NO_AUTHENTICATING_AUTHORITY:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_UNKNOWN_CREDENTIALS`

```
    case SEC_E_NOT_OWNER:
    case SEC_E_UNKNOWN_CREDENTIALS:
    case SEC_E_INTERNAL_ERROR:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_UNSUPPORTED_FUNCTION`

```
        case SEC_E_NO_CREDENTIALS:
        case SEC_E_UNSUPPORTED_FUNCTION:
        case SEC_E_APPLICATION_PROTOCOL_MISMATCH:
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_UNTRUSTED_ROOT`

```
        return CURLE_PEER_FAILED_VERIFICATION;
      case SEC_E_UNTRUSTED_ROOT:
        failf(data, "schannel: %s",
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_E_WRONG_PRINCIPAL`

```
      return CURLE_OUT_OF_MEMORY;
    case SEC_E_WRONG_PRINCIPAL:
      failf(data, "schannel: SNI or certificate check failed: %s",
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_I_CONTEXT_EXPIRED`

```
    if(sspi_status == SEC_E_OK || sspi_status == SEC_I_RENEGOTIATE ||
       sspi_status == SEC_I_CONTEXT_EXPIRED) {
      /* check for successfully d...
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```

  if(sspi_status != SEC_I_CONTINUE_NEEDED) {
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_I_INCOMPLETE_CREDENTIALS`

```
       request a client certificate but do not require it. */
    if(sspi_status == SEC_I_INCOMPLETE_CREDENTIALS &&
       !(backend->req_flags & ISC_...
```

[↑ Back to docs](schannel_c_docs.md)

### `SEC_I_RENEGOTIATE`

```
       or shutdown the connection context) */
    if(sspi_status == SEC_E_OK || sspi_status == SEC_I_RENEGOTIATE ||
       sspi_status == SEC_I_CONTEX...
```

[↑ Back to docs](schannel_c_docs.md)

### `SEEK_END`

```
        long cert_tell = 0;
        bool continue_reading = fseek(fInCert, 0, SEEK_END) == 0;
        if(continue_reading)
```

[↑ Back to docs](schannel_c_docs.md)

### `SEEK_SET`

```
        if(continue_reading)
          continue_reading = fseek(fInCert, 0, SEEK_SET) == 0;
        if(continue_reading)
```

[↑ Back to docs](schannel_c_docs.md)

### `SHA256`

```

#ifndef BCRYPT_SHA256_ALGORITHM
#define BCRYPT_SHA256_ALGORITHM L"SHA256"
```

[↑ Back to docs](schannel_c_docs.md)

### `SHA384`

```

#ifndef BCRYPT_SHA384_ALGORITHM
#define BCRYPT_SHA384_ALGORITHM L"SHA384"
```

[↑ Back to docs](schannel_c_docs.md)

### `SNI`

```
#include "select.h" /* for the socket readiness */
#include "inet_pton.h" /* for IP addr SNI check */
#include "curl_multibyte.h"
```

[↑ Back to docs](schannel_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL/TLS socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](schannel_c_docs.md)

### `SOCKET_WRITABLE`

```
        timeout_ms = TIMEDIFF_T_MAX;
      what = SOCKET_WRITABLE(Curl_conn_cf_get_socket(cf, data), timeout_ms);
      if(what < 0) {
```

[↑ Back to docs](schannel_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `SP_PROT_TLS1_0_CLIENT`

```

#ifndef SP_PROT_TLS1_0_CLIENT
#define SP_PROT_TLS1_0_CLIENT           SP_PROT_TLS1_CLIENT
```

[↑ Back to docs](schannel_c_docs.md)

### `SP_PROT_TLS1_1_CLIENT`

```

#ifndef SP_PROT_TLS1_1_CLIENT
#define SP_PROT_TLS1_1_CLIENT           0x00000200
```

[↑ Back to docs](schannel_c_docs.md)

### `SP_PROT_TLS1_2_CLIENT`

```

#ifndef SP_PROT_TLS1_2_CLIENT
#define SP_PROT_TLS1_2_CLIENT           0x00000800
```

[↑ Back to docs](schannel_c_docs.md)

### `SP_PROT_TLS1_3_CLIENT`

```

#ifndef SP_PROT_TLS1_3_CLIENT
#define SP_PROT_TLS1_3_CLIENT           0x00002000
```

[↑ Back to docs](schannel_c_docs.md)

### `SP_PROT_TLS1_CLIENT`

```
#ifndef SP_PROT_TLS1_0_CLIENT
#define SP_PROT_TLS1_0_CLIENT           SP_PROT_TLS1_CLIENT
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `SSL`

```
/*
 * Source file for all Schannel-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
#ifdef HAS_MANUAL_VERIFY_API
  SSLSUPP_CAINFO_BLOB |
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_CA_CACHE`

```
  SSLSUPP_TLS13_CIPHERSUITES |
  SSLSUPP_CA_CACHE |
  SSLSUPP_HTTPS_PROXY,
```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_CERTINFO`

```

  SSLSUPP_CERTINFO |
#ifdef HAS_MANUAL_VERIFY_API
```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  SSLSUPP_CA_CACHE |
  SSLSUPP_HTTPS_PROXY,

```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
#ifndef CURL_WINDOWS_APP
  SSLSUPP_PINNEDPUBKEY |
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `SSLSUPP_TLS13_CIPHERSUITES`

```
#endif
  SSLSUPP_TLS13_CIPHERSUITES |
  SSLSUPP_CA_CACHE |
```

[↑ Back to docs](schannel_c_docs.md)

### `SSPI`

```

#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
```

[↑ Back to docs](schannel_c_docs.md)

### `STRERROR_LEN`

```
  if(sspi_status != SEC_E_OK) {
    char buffer[STRERROR_LEN];
    failf(data, "schannel: AcquireCredentialsHandle failed: %s",
```

[↑ Back to docs](schannel_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
  pubkey_ptr = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
```

[↑ Back to docs](schannel_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY_PROXY`

```
  pubkey_ptr = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
```

[↑ Back to docs](schannel_c_docs.md)

### `Salisbury`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 *
```

[↑ Back to docs](schannel_c_docs.md)

### `Schannel`

```
/*
 * Source file for all Schannel-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](schannel_c_docs.md)

### `SecApplicationProtocolNegotiationExt_ALPN`

```
    *(unsigned int *)(void *)&alpn_buffer[cur] =
      SecApplicationProtocolNegotiationExt_ALPN;
    cur += (int)sizeof(unsigned int);
```

[↑ Back to docs](schannel_c_docs.md)

### `SecApplicationProtocolNegotiationStatus_Success`

```
    if(alpn_result.ProtoNegoStatus ==
       SecApplicationProtocolNegotiationStatus_Success) {
      unsigned char prev_alpn = cf->conn->alpn;
```

[↑ Back to docs](schannel_c_docs.md)

### `SecBuffer`

```

static void InitSecBuffer(SecBuffer *buffer, unsigned long BufType,
                          void *BufDataPtr, unsigned long BufByteSize)
```

[↑ Back to docs](schannel_c_docs.md)

### `SecBufferDesc`

```

static void InitSecBufferDesc(SecBufferDesc *desc, SecBuffer *BufArr,
                              unsigned long NumArrElem)
```

[↑ Back to docs](schannel_c_docs.md)

### `SecPkgContext_ApplicationProtocol`

```
#ifdef HAS_ALPN
  SecPkgContext_ApplicationProtocol alpn_result;
#endif
```

[↑ Back to docs](schannel_c_docs.md)

### `See`

```
{
  /* See https://msdn.microsoft.com/en-us/library/windows/desktop/aa380138.aspx
   * Shutting Down an Schannel Connection
```

[↑ Back to docs](schannel_c_docs.md)

### `Server`

```

    /* Windows Server 2022 and newer (including Windows 11) support TLS 1.3
       built-in. Previous builds of Windows 10 had broken TLS 1.3
```

[↑ Back to docs](schannel_c_docs.md)

### `Services`

```
    *store_name = CERT_SYSTEM_STORE_CURRENT_SERVICE;
  else if(_tcsncmp(path, TEXT("Services"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_ST...
```

[↑ Back to docs](schannel_c_docs.md)

### `Shutting`

```
  /* See https://msdn.microsoft.com/en-us/library/windows/desktop/aa380138.aspx
   * Shutting Down an Schannel Connection
   */
```

[↑ Back to docs](schannel_c_docs.md)

### `Since`

```
#ifdef HAS_CLIENT_CERT_PATH
  /* Since we did not persist the key, we need to extend the store's
   * lifetime until the end of the connection
```

[↑ Back to docs](schannel_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_c_docs.md)

### `Source`

```
/*
 * Source file for all Schannel-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](schannel_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
```

[↑ Back to docs](schannel_c_docs.md)

### `Studio`

```
/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:

```

[↑ Back to docs](schannel_c_docs.md)


## T

### `TCHAR`

```
static CURLcode
get_cert_location(TCHAR *path, DWORD *store_name, TCHAR **store_path,
                  TCHAR **thumbprint)
```

[↑ Back to docs](schannel_c_docs.md)

### `TEXT`

```

  sep = _tcschr(path, TEXT('\\'));
  if(!sep)
```

[↑ Back to docs](schannel_c_docs.md)

### `TIMEDIFF_T_MAX`

```
      else if(!timeout_ms)
        timeout_ms = TIMEDIFF_T_MAX;
      what = SOCKET_WRITABLE(Curl_conn_cf_get_socket(cf, data), timeout_ms);
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS`

```
/*
 * Source file for all Schannel-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_AES_128_CCM_8_SHA256`

```
        else if(disable_aes_ccm_8_sha256
                && algo("TLS_AES_128_CCM_8_SHA256", namep, n)) {
          disable_aes_ccm_8_sha256 = FALSE;
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_AES_128_CCM_SHA256`

```
        else if(disable_aes_ccm_sha256
                && algo("TLS_AES_128_CCM_SHA256", namep, n)) {
          disable_aes_ccm_sha256 = FALSE;
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_AES_128_GCM_SHA256`

```
        else if(disable_aes_gcm_sha256
                && algo("TLS_AES_128_GCM_SHA256", namep, n)) {
          disable_aes_gcm_sha256 = FALSE;
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_AES_256_GCM_SHA384`

```
        if(disable_aes_gcm_sha384 &&
           algo("TLS_AES_256_GCM_SHA384", namep, n)) {
          disable_aes_gcm_sha384 = FALSE;
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_CHACHA20_POLY1305_SHA256`

```
        else if(disable_chacha_poly
                && algo("TLS_CHACHA20_POLY1305_SHA256", namep, n)) {
          disable_chacha_poly = FALSE;
```

[↑ Back to docs](schannel_c_docs.md)

### `TLS_PARAMETERS`

```
    SCH_CREDENTIALS credentials = { 0 };
    TLS_PARAMETERS tls_parameters = { 0 };
    CRYPTO_SETTINGS crypto_settings[4] = { { 0 } };
```

[↑ Back to docs](schannel_c_docs.md)

### `TODO`

```
        if(written < (ssize_t)outbuf.cbBuffer) {
          /* TODO: handle partial sends */
          infof(data, "schannel: failed to send close msg:...
```

[↑ Back to docs](schannel_c_docs.md)

### `TRUE`

```

      disable_aes_gcm_sha384 = TRUE;
      disable_aes_gcm_sha256 = TRUE;
```

[↑ Back to docs](schannel_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_c_docs.md)

### `There`

```

#define NUM_CIPHERS 47 /* There are 47 options listed above */

```

[↑ Back to docs](schannel_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_c_docs.md)

### `TlsParametersCngAlgUsageCipher`

```
      crypto_settings[crypto_settings_idx].eAlgorithmUsage =
        TlsParametersCngAlgUsageCipher;
      crypto_settings[crypto_settings_idx].rgstrC...
```

[↑ Back to docs](schannel_c_docs.md)

### `TlsParametersCngAlgUsageDigest`

```
        crypto_settings[crypto_settings_idx].eAlgorithmUsage =
          TlsParametersCngAlgUsageDigest;
        crypto_settings[crypto_settings_idx]....
```

[↑ Back to docs](schannel_c_docs.md)

### `Transfer`

```
   * possible, even if an error occurs. The state of the decrypted buffer must
   * always be valid. Transfer of decrypted data to the caller's buffer...
```

[↑ Back to docs](schannel_c_docs.md)


## U

### `UNICODE`

```
#ifdef HAS_CLIENT_CERT_PATH
#ifdef UNICODE
#define CURL_CERT_STORE_PROV_SYSTEM CERT_STORE_PROV_SYSTEM_W
```

[↑ Back to docs](schannel_c_docs.md)

### `UNICODE_STRING`

```
    CRYPTO_SETTINGS crypto_settings[4] = { { 0 } };
    UNICODE_STRING blocked_ccm_modes[1] = { { 0 } };
    UNICODE_STRING blocked_gcm_modes[1] = { {...
```

[↑ Back to docs](schannel_c_docs.md)

### `UNISP_NAME`

```
    sspi_status =
      s_pSecFn->AcquireCredentialsHandle(NULL, (TCHAR*)UNISP_NAME,
                                         SECPKG_CRED_OUTBOUND, NU...
```

[↑ Back to docs](schannel_c_docs.md)

### `UNUSED_PARAM`

```

static CURLcode schannel_random(struct Curl_easy *data UNUSED_PARAM,
                                unsigned char *entropy, size_t length)
```

[↑ Back to docs](schannel_c_docs.md)

### `USE_SCHANNEL`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_c_docs.md)

### `USE_STRONG_CRYPTO`

```

#ifndef SCH_USE_STRONG_CRYPTO
#define SCH_USE_STRONG_CRYPTO           0x00400000
```

[↑ Back to docs](schannel_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
```

[↑ Back to docs](schannel_c_docs.md)

### `Uncomment`

```

/* Uncomment to force verbose output
 * #define infof(x, y, ...) printf(y, __VA_ARGS__)
```

[↑ Back to docs](schannel_c_docs.md)

### `Unknown`

```
        else {
          failf(data, "schannel: Unknown TLS 1.3 cipher: %.*s", (int)n, namep);
          return CURLE_SSL_CIPHER;
```

[↑ Back to docs](schannel_c_docs.md)

### `Unrecognized`

```
  default:
    failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](schannel_c_docs.md)

### `Until`

```
      it is important to send the full message which includes the header,
      encrypted payload, and trailer. Until the client receives all the
    ...
```

[↑ Back to docs](schannel_c_docs.md)

### `Users`

```
    *store_name = CERT_SYSTEM_STORE_SERVICES;
  else if(_tcsncmp(path, TEXT("Users"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_USERS;
```

[↑ Back to docs](schannel_c_docs.md)


## V

### `VERSION_EQUAL`

```
    bool isWin2k = curlx_verify_windows_version(5, 0, 0, PLATFORM_WINNT,
                                                VERSION_EQUAL);

```

[↑ Back to docs](schannel_c_docs.md)

### `VERSION_GREATER_THAN_EQUAL`

```
    if(curlx_verify_windows_version(10, 0, 20348, PLATFORM_WINNT,
                                    VERSION_GREATER_THAN_EQUAL)) {
      ssl_version...
```

[↑ Back to docs](schannel_c_docs.md)

### `VERSION_LESS_THAN_EQUAL`

```
  if(curlx_verify_windows_version(5, 1, 0, PLATFORM_WINNT,
                                  VERSION_LESS_THAN_EQUAL)) {
    /* Schannel in Windows XP...
```

[↑ Back to docs](schannel_c_docs.md)

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](schannel_c_docs.md)

### `Verify`

```

  /* Verify the hostname manually when certificate verification is disabled,
     because in that case Schannel will not verify it. */
```

[↑ Back to docs](schannel_c_docs.md)

### `Visual`

```
/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:

```

[↑ Back to docs](schannel_c_docs.md)


## W

### `WARNING`

```
      if((enabled_protocols & SP_PROT_TLS1_3_CLIENT)) {
        infof(data, "schannel: WARNING: This version of Schannel may "
              "negotiat...
```

[↑ Back to docs](schannel_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_c_docs.md)

### `WCHAR`

```
      CRYPT_DATA_BLOB datablob;
      WCHAR* pszPassword;
      size_t pwd_len = 0;
```

[↑ Back to docs](schannel_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_c_docs.md)

### `Warn`

```

  /* Warn if SNI is disabled due to use of an IP address */
  if(connssl->peer.type != CURL_SSL_PEER_DNS) {
```

[↑ Back to docs](schannel_c_docs.md)

### `Warning`

```
cleanup:
  /* Warning- there is no guarantee the encdata state is valid at this point */
  DEBUGF(infof(data, "schannel: schannel_recv cleanup"));
```

[↑ Back to docs](schannel_c_docs.md)

### `When`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* When SSPI is used in combination with Schannel
     * we need the Schannel context to create the Schannel
```

[↑ Back to docs](schannel_c_docs.md)

### `Win`

```

/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:
```

[↑ Back to docs](schannel_c_docs.md)

### `Windows`

```

/* ALPN requires version 8.1 of the Windows SDK, which was
   shipped with Visual Studio 2013, aka _MSC_VER 1800:
```

[↑ Back to docs](schannel_c_docs.md)

### `Wine`

```
  /* ALPN is only supported on Windows 8.1 / Server 2012 R2 and above.
     Also it does not seem to be supported for Wine, see curl bug #983. */
  ba...
```

[↑ Back to docs](schannel_c_docs.md)


## X

### `X509_ASN_ENCODING`

```
      client_certs[0] = CertFindCertificateInStore(
        cert_store, X509_ASN_ENCODING | PKCS_7_ASN_ENCODING, 0,
        CERT_FIND_ANY, NULL, NULL)...
```

[↑ Back to docs](schannel_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_c_docs.md)


## _

### `_tcschr`

```

  sep = _tcschr(path, TEXT('\\'));
  if(!sep)
```

[↑ Back to docs](schannel_c_docs.md)

### `_tcsdup`

```
  *sep = TEXT('\0');
  *store_path = _tcsdup(store_path_start);
  *sep = TEXT('\\');
```

[↑ Back to docs](schannel_c_docs.md)

### `_tcslen`

```
  *thumbprint = sep + 1;
  if(_tcslen(*thumbprint) != CERT_THUMBPRINT_STR_LEN)
    return CURLE_SSL_CERTPROBLEM;
```

[↑ Back to docs](schannel_c_docs.md)

### `_tcsncmp`

```

  if(_tcsncmp(path, TEXT("CurrentUser"), store_name_len) == 0)
    *store_name = CERT_SYSTEM_STORE_CURRENT_USER;
```

[↑ Back to docs](schannel_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
