# Keywords Index: openssl.c

**Source:** `third_party/curl/lib/vtls/openssl.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
  case CURL_SSL_PEER_IPV4:
    if(!Curl_inet_pton(AF_INET, peer->hostname, &addr))
      return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](openssl_c_docs.md)

### `AF_INET6`

```
  case CURL_SSL_PEER_IPV6:
    if(!Curl_inet_pton(AF_INET6, peer->hostname, &addr))
      return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](openssl_c_docs.md)

### `ALL`

```

/* Uncomment the ALLOW_RENEG line to a real #define if you want to allow TLS
   renegotiations when built with BoringSSL. Renegotiating is non-compli...
```

[↑ Back to docs](openssl_c_docs.md)

### `ALLOW_RENEG`

```

/* Uncomment the ALLOW_RENEG line to a real #define if you want to allow TLS
   renegotiations when built with BoringSSL. Renegotiating is non-compli...
```

[↑ Back to docs](openssl_c_docs.md)

### `ALPN`

```

/* Check for OpenSSL 1.0.2 which has ALPN support. */
#undef HAS_ALPN
```

[↑ Back to docs](openssl_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_c_docs.md)

### `API`

```

/* funny typecast define due to difference in API */
#ifdef LIBRESSL_VERSION_NUMBER
```

[↑ Back to docs](openssl_c_docs.md)

### `ARG2_X509_signature_print`

```
#ifdef LIBRESSL_VERSION_NUMBER
#define ARG2_X509_signature_print (X509_ALGOR *)
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](openssl_c_docs.md)

### `ASCII`

```
             "The actual format of the data will depend on the actual string
             type itself: for example for an IA5String the data will be A...
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1`

```
/* For OpenSSL before 1.1.0 */
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
#define X509_get0_notBefore(x) X509_get_notBefore(x)
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_BIT_STRING`

```
    char *ptr;
    const ASN1_BIT_STRING *psig = NULL;

```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_GENERALIZEDTIME`

```
  int cert_status, crl_reason;
  ASN1_GENERALIZEDTIME *rev, *thisupd, *nextupd;
  int ret;
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_INTEGER`

```
  for(i = 0; i < (int)numcerts; i++) {
    ASN1_INTEGER *num;
    X509 *x = sk_X509_value(sk, (ossl_valsize_t)i);
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_OBJECT`

```

static int asn1_object_dump(ASN1_OBJECT *a, char *buf, size_t len)
{
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING`

```
/* For OpenSSL before 1.1.0 */
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
#define X509_get0_notBefore(x) X509_get_notBefore(x)
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_data`

```
/* For OpenSSL before 1.1.0 */
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
#define X509_get0_notBefore(x) X509_get_notBefore(x)
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_get0_data`

```
/* For OpenSSL before 1.1.0 */
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
#define X509_get0_notBefore(x) X509_get_notBefore(x)
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_length`

```
        const char *altptr = (char *)ASN1_STRING_get0_data(check->d.ia5);
        size_t altlen = (size_t) ASN1_STRING_length(check->d.ia5);

```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_print`

```
    if(!X509V3_EXT_print(bio_out, ext, 0, 0))
      ASN1_STRING_print(bio_out, (ASN1_STRING *)X509_EXTENSION_get_data(ext));

```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_to_UTF8`

```

      /* In OpenSSL 0.9.7d and earlier, ASN1_STRING_to_UTF8 fails if the input
         is already UTF-8 encoded. We check for this case and copy the...
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_STRING_type`

```
      if(tmp) {
        if(ASN1_STRING_type(tmp) == V_ASN1_UTF8STRING) {
          peerlen = ASN1_STRING_length(tmp);
```

[↑ Back to docs](openssl_c_docs.md)

### `ASN1_TIME_print`

```

    ASN1_TIME_print(mem, X509_get0_notBefore(x));
    push_certinfo("Start date", i);
```

[↑ Back to docs](openssl_c_docs.md)

### `AWS`

```
  #define HAVE_SSL_CTX_SET_CIPHERSUITES
  #if !defined(OPENSSL_IS_AWSLC)
    #define HAVE_SSL_CTX_SET_POST_HANDSHAKE_AUTH
```

[↑ Back to docs](openssl_c_docs.md)

### `AWSLC_VERSION_NUMBER_STRING`

```
                   OSSL_PACKAGE,
                   AWSLC_VERSION_NUMBER_STRING);
#elif defined(HAVE_OPENSSL_VERSION) && defined(OPENSSL_VERSION_STRIN...
```

[↑ Back to docs](openssl_c_docs.md)

### `After`

```
#define X509_get0_notBefore(x) X509_get_notBefore(x)
#define X509_get0_notAfter(x) X509_get_notAfter(x)
#define CONST_EXTS /* nope */
```

[↑ Back to docs](openssl_c_docs.md)

### `Alert`

```

  /* Log progress for interesting records only (like Handshake or Alert), skip
   * all raw record headers (content_type == SSL3_RT_HEADER or ssl_ver...
```

[↑ Back to docs](openssl_c_docs.md)

### `Algorithm`

```
        i2a_ASN1_OBJECT(mem, sigalgoid);
        push_certinfo("Signature Algorithm", i);
      }
```

[↑ Back to docs](openssl_c_docs.md)

### `All`

```
  /* OpenSSL 1.0.1 and 1.0.2 build an error queue that is stored per-thread
     so we need to clean it here in case the thread will be killed. All Op...
```

[↑ Back to docs](openssl_c_docs.md)

### `Also`

```
     The enabled extension concerns the session management. I wonder how often
     libcurl stops a connection and then resumes a TLS session. Also, s...
```

[↑ Back to docs](openssl_c_docs.md)

### `Although`

```
   be used as the identity. Otherwise, the (most specific) Common Name
   field in the Subject field of the certificate MUST be used. Although
   the ...
```

[↑ Back to docs](openssl_c_docs.md)

### `April`

```
 * BoringSSL: supported since 5fd1807d95f7 (committed 2016-09-30)
 * LibreSSL: since 2.5.3 (April 12, 2017)
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Authorities`

```
   the use of the Common Name is existing practice, it is deprecated and
   Certification Authorities are encouraged to use the dNSName instead.

```

[↑ Back to docs](openssl_c_docs.md)


## B

### `BIGNUM`

```
#include <openssl/core_names.h>
#define DECLARE_PKEY_PARAM_BIGNUM(name) BIGNUM *name = NULL
#define FREE_PKEY_PARAM_BIGNUM(name) BN_clear_free(name)
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO`

```
do {                              \
  long info_len = BIO_get_mem_data(mem, &ptr); \
  Curl_ssl_push_certinfo_len(data, _num, _label, ptr, info_len); ...
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_CTRL_DUP`

```
    break;
  case BIO_CTRL_DUP:
    ret = 1;
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_CTRL_EOF`

```
    break;
#ifdef BIO_CTRL_EOF
  case BIO_CTRL_EOF:
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_CTRL_FLUSH`

```
    break;
  case BIO_CTRL_FLUSH:
    /* we do no delayed writes, but if we ever would, this
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_CTRL_GET_CLOSE`

```
  switch(cmd) {
  case BIO_CTRL_GET_CLOSE:
    ret = (long)BIO_get_shutdown(bio);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_CTRL_SET_CLOSE`

```
    break;
  case BIO_CTRL_SET_CLOSE:
    BIO_set_shutdown(bio, (int)num);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_METHOD`

```

static BIO_METHOD ossl_bio_cf_meth_1_0 = {
  BIO_TYPE_MEM,
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_TYPE_MEM`

```
static BIO_METHOD ossl_bio_cf_meth_1_0 = {
  BIO_TYPE_MEM,
  "OpenSSL CF BIO",
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_clear_retry_flags`

```
              blen, (int)nwritten, result);
  BIO_clear_retry_flags(bio);
  octx->io_result = result;
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_free`

```
                               biomem->length);
    BIO_free(bio_out);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_get_data`

```
#define BIO_set_init(x,v)          ((x)->init=(v))
#define BIO_get_data(x)            ((x)->ptr)
#define BIO_set_data(x,v)          ((x)->ptr=(v))
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_get_mem_data`

```
do {                              \
  long info_len = BIO_get_mem_data(mem, &ptr); \
  Curl_ssl_push_certinfo_len(data, _num, _label, ptr, info_len); ...
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_get_mem_ptr`

```

    BIO_get_mem_ptr(bio_out, &biomem);
    Curl_ssl_push_certinfo_len(data, certnum, namebuf, biomem->data,
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_get_shutdown`

```
#endif
#define BIO_get_shutdown(x)        ((x)->shutdown)
#define BIO_set_shutdown(x,v)      ((x)->shutdown=(v))
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_free`

```
  if(m)
    BIO_meth_free(m);
}
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_new`

```
{
  BIO_METHOD *m = BIO_meth_new(BIO_TYPE_MEM, "OpenSSL CF BIO");
  if(m) {
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_set_create`

```
    BIO_meth_set_ctrl(m, &ossl_bio_cf_ctrl);
    BIO_meth_set_create(m, &ossl_bio_cf_create);
    BIO_meth_set_destroy(m, &ossl_bio_cf_destroy);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_set_ctrl`

```
    BIO_meth_set_read(m, &ossl_bio_cf_in_read);
    BIO_meth_set_ctrl(m, &ossl_bio_cf_ctrl);
    BIO_meth_set_create(m, &ossl_bio_cf_create);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_set_destroy`

```
    BIO_meth_set_create(m, &ossl_bio_cf_create);
    BIO_meth_set_destroy(m, &ossl_bio_cf_destroy);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_set_read`

```
    BIO_meth_set_write(m, &ossl_bio_cf_out_write);
    BIO_meth_set_read(m, &ossl_bio_cf_in_read);
    BIO_meth_set_ctrl(m, &ossl_bio_cf_ctrl);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_meth_set_write`

```
  if(m) {
    BIO_meth_set_write(m, &ossl_bio_cf_out_write);
    BIO_meth_set_read(m, &ossl_bio_cf_in_read);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_new`

```
    char namebuf[128];
    BIO *bio_out = BIO_new(BIO_s_mem());

```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_new_mem_buf`

```
     larger than CURL_MAX_INPUT_LENGTH */
  BIO *in = BIO_new_mem_buf(blob->data, (int)(blob->len));
  if(!in)
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_printf`

```

    BIO_printf(mem, "%lx", X509_get_version(x));
    push_certinfo("Version", i);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_puts`

```
    if(num->type == V_ASN1_NEG_INTEGER)
      BIO_puts(mem, "-");
    for(j = 0; j < num->length; j++)
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_read_filename`

```

        if(BIO_read_filename(cert_bio, cert_file) <= 0) {
          failf(data, "could not open PKCS12 file '%s'", cert_file);
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_reset`

```
  Curl_ssl_push_certinfo_len(data, _num, _label, ptr, info_len); \
  if(1 != BIO_reset(mem))                                        \
    break;      ...
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_s_file`

```
      else {
        cert_bio = BIO_new(BIO_s_file());
        if(!cert_bio) {
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_s_mem`

```
    char namebuf[128];
    BIO *bio_out = BIO_new(BIO_s_mem());

```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_set_data`

```
#define BIO_get_data(x)            ((x)->ptr)
#define BIO_set_data(x,v)          ((x)->ptr=(v))
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_set_init`

```
#if !defined(LIBRESSL_VERSION_NUMBER) || LIBRESSL_VERSION_NUMBER < 0x2070000fL
#define BIO_set_init(x,v)          ((x)->init=(v))
#define BIO_get_data...
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_set_retry_read`

```
    if(CURLE_AGAIN == result)
      BIO_set_retry_read(bio);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_set_retry_write`

```
    if(CURLE_AGAIN == result)
      BIO_set_retry_write(bio);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_set_shutdown`

```
#define BIO_get_shutdown(x)        ((x)->shutdown)
#define BIO_set_shutdown(x,v)      ((x)->shutdown=(v))
#endif /* USE_PRE_1_1_API */
```

[↑ Back to docs](openssl_c_docs.md)

### `BIO_up_ref`

```
   * each have their own versions to add support for this. */
  BIO_up_ref(bio);
  SSL_set0_rbio(octx->ssl, bio);
```

[↑ Back to docs](openssl_c_docs.md)

### `BMPstring`

```
    /* we have the name entry and we will now convert this to a string
       that we can use for comparison. Doing this we support BMPstring,
       ...
```

[↑ Back to docs](openssl_c_docs.md)

### `BN_clear_free`

```
#define DECLARE_PKEY_PARAM_BIGNUM(name) BIGNUM *name = NULL
#define FREE_PKEY_PARAM_BIGNUM(name) BN_clear_free(name)
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `BN_num_bits`

```
#endif /* HAVE_EVP_PKEY_GET_PARAMS */
          BIO_printf(mem, "%d", n ? BN_num_bits(n) : 0);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `BN_print`

```
  if(bn)
    BN_print(mem, bn);
  push_certinfo(namebuf, num);
```

[↑ Back to docs](openssl_c_docs.md)

### `BORING`

```
#ifdef USE_ECH
# ifndef OPENSSL_IS_BORINGSSL
#  include <openssl/ech.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `BUF_MEM`

```
    X509_EXTENSION *ext = sk_X509_EXTENSION_value(exts, (ossl_valsize_t)i);
    BUF_MEM *biomem;
    char namebuf[128];
```

[↑ Back to docs](openssl_c_docs.md)

### `BYTE`

```
      FILETIME now;
      BYTE key_usage[2];
      DWORD req_size;
```

[↑ Back to docs](openssl_c_docs.md)

### `Before`

```
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
#define X509_get0_notBefore(x) X509_get_notBefore(x)
#define X509_get0_notAfter(x) X509_get_notAf...
```

[↑ Back to docs](openssl_c_docs.md)

### `Begin`

```
  do {
    /* Begin Gyrations to get the subjectPublicKeyInfo     */
    /* Thanks to Viktor Dukhovni on the OpenSSL mailing list */
```

[↑ Back to docs](openssl_c_docs.md)

### `Beware`

```
   renegotiations when built with BoringSSL. Renegotiating is non-compliant
   with HTTP/2 and "an extremely dangerous protocol feature". Beware.

```

[↑ Back to docs](openssl_c_docs.md)

### `Bits`

```
          "  Certificate level %d: "
          "Public key type %s%s (%d/%d Bits/secBits), signed using %s",
          cert_level, type_name ? type_na...
```

[↑ Back to docs](openssl_c_docs.md)

### `BoringSSL`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](openssl_c_docs.md)

### `But`

```
             assumed that the data returned by ASN1_STRING_data() is null
             terminated or does not contain embedded nulls." But also that
 ...
```

[↑ Back to docs](openssl_c_docs.md)


## C

### `CAfile`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
  const char * const ssl_capath = conn_config-...
```

[↑ Back to docs](openssl_c_docs.md)

### `CApath`

```
    (ca_info_blob ? NULL : conn_config->CAfile);
  const char * const ssl_capath = conn_config->CApath;
  const char * const ssl_crlfile = ssl_config-...
```

[↑ Back to docs](openssl_c_docs.md)

### `CBC`

```

     OpenSSL added a work-around for a SSL 3.0/TLS 1.0 CBC vulnerability:
     https://web.archive.org/web/20240114184648/openssl.org/~bodo/tls-cbc.t...
```

[↑ Back to docs](openssl_c_docs.md)

### `CERT`

```
              "(no key found, wrong pass phrase, or wrong file format?)",
              (cert_blob ? "CURLOPT_SSLCERT_BLOB" : cert_file),
            ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CERT_ENHKEY_USAGE`

```
       iteration we can grow it with realloc, when necessary. */
    CERT_ENHKEY_USAGE *enhkey_usage = NULL;
    DWORD enhkey_usage_size = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `CERT_KEY_CERT_SIGN_KEY_USAGE`

```
                                 key_usage, sizeof(key_usage))) {
        if(!(key_usage[0] & CERT_KEY_CERT_SIGN_KEY_USAGE))
          continue;
```

[↑ Back to docs](openssl_c_docs.md)

### `CERT_NAME_SIMPLE_DISPLAY_TYPE`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
      if(!CertGetNameStringA(pContext, CERT_NAME_SIMPLE_DISPLAY_TYPE, 0,
           ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CF_DATA_CURRENT`

```
  struct ossl_ctx *octx = (struct ossl_ctx *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](openssl_c_docs.md)

### `CLIENT_RANDOM`

```
/*
 * ossl_log_tls12_secret is called by libcurl to make the CLIENT_RANDOMs if the
 * OpenSSL being used does not have native support for doing that.
```

[↑ Back to docs](openssl_c_docs.md)

### `CLIENT_RANDOMs`

```
/*
 * ossl_log_tls12_secret is called by libcurl to make the CLIENT_RANDOMs if the
 * OpenSSL being used does not have native support for doing that.
```

[↑ Back to docs](openssl_c_docs.md)

### `CONF_MFLAGS_DEFAULT_SECTION`

```

/* CONF_MFLAGS_DEFAULT_SECTION was introduced some time between 0.9.8b and
   0.9.8e */
```

[↑ Back to docs](openssl_c_docs.md)

### `CONF_MFLAGS_IGNORE_MISSING_FILE`

```
                         CONF_MFLAGS_DEFAULT_SECTION|
                         CONF_MFLAGS_IGNORE_MISSING_FILE);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `CONF_modules_free`

```
  /* Free all memory allocated by all configuration modules */
  CONF_modules_free();

```

[↑ Back to docs](openssl_c_docs.md)

### `CONF_modules_load_file`

```
#ifndef CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
  CONF_modules_load_file(NULL, NULL,
                         CONF_MFLAGS_DEFAULT_SECTION|
```

[↑ Back to docs](openssl_c_docs.md)

### `CONST_EXTS`

```
#define HAVE_OPAQUE_RSA_DSA_DH 1 /* since 1.1.0 -pre5 */
#define CONST_EXTS const
#define HAVE_ERR_REMOVE_THREAD_STATE_DEPRECATED 1
```

[↑ Back to docs](openssl_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_c_docs.md)

### `CRL`

```
  const char * const ssl_capath = conn_config->CApath;
  const char * const ssl_crlfile = ssl_config->primary.CRLfile;
  const bool verifypeer = conn_...
```

[↑ Back to docs](openssl_c_docs.md)

### `CRLfile`

```
  const char * const ssl_capath = conn_config->CApath;
  const char * const ssl_crlfile = ssl_config->primary.CRLfile;
  const bool verifypeer = conn_...
```

[↑ Back to docs](openssl_c_docs.md)

### `CRYPT_E_NOT_FOUND`

```
          if(!enhkey_usage->cUsageIdentifier) {
            /* "If GetLastError returns CRYPT_E_NOT_FOUND, the certificate
               is good for ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLECH_CLA_CFG`

```
    }
    else if(data->set.tls_ech & CURLECH_CLA_CFG) {
# ifdef OPENSSL_IS_BORINGSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLECH_DISABLE`

```
    (__data__->set.tls_ech && \
     !(__data__->set.tls_ech & CURLECH_DISABLE)\
    )
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLECH_GREASE`

```

    if(data->set.tls_ech & CURLECH_GREASE) {
      infof(data, "ECH: will GREASE ClientHello");
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLECH_HARD`

```
        infof(data, "ECH: cannot base64 decode ECHConfig from command line");
        if(data->set.tls_ech & CURLECH_HARD)
          return result;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_AGAIN`

```
  if(nwritten < 0) {
    if(CURLE_AGAIN == result)
      BIO_set_retry_write(bio);
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      failf(data, "Unable to set SRP username");
      return CURLE_BAD_FUNCTION_ARGUMENT;
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_ECH_REQUIRED`

```

        result = CURLE_ECH_REQUIRED;
        ossl_strerror(errdetail, error_buffer, sizeof(error_buffer));
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_FAILED_INIT`

```
    if(ossl_seed(data)) /* Initiate the seed if not already done */
      return CURLE_FAILED_INIT; /* could not seed for some reason */
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!sk) {
    return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
    if(!Curl_inet_pton(AF_INET, peer->hostname, &addr))
      return CURLE_PEER_FAILED_VERIFICATION;
    target = GEN_IPADD;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_RECV_ERROR`

```
  ssize_t nread;
  CURLcode result = CURLE_RECV_ERROR;

```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SEND_ERROR`

```
  ssize_t nwritten;
  CURLcode result = CURLE_SEND_ERROR;

```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
  if(ca_info_blob->len > (size_t)INT_MAX)
    return CURLE_SSL_CACERT_BADFILE;

```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
  if(rv != 1) {
    return CURLE_SSL_CERTPROBLEM;
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CIPHER`

```
      failf(data, "failed setting cipher list: %s", ciphers);
      return CURLE_SSL_CIPHER;
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CLIENTCERT`

```
           error to client */
        result = CURLE_SSL_CLIENTCERT;
        ossl_strerror(errdetail, error_buffer, sizeof(error_buffer));
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
  failf(data, "Insufficient randomness");
  return CURLE_SSL_CONNECT_ERROR;
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_CRL_BADFILE`

```
      failf(data, "error loading CRL file: %s", ssl_crlfile);
      return CURLE_SSL_CRL_BADFILE;
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_ENGINE_INITFAILED`

```
          engine, ossl_strerror(ERR_get_error(), buf, sizeof(buf)));
    return CURLE_SSL_ENGINE_INITFAILED;
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_ENGINE_NOTFOUND`

```
    failf(data, "SSL Engine '%s' not found", engine);
    return CURLE_SSL_ENGINE_NOTFOUND;
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_ENGINE_SETFAILED`

```
            ENGINE_get_id(data->state.engine));
      return CURLE_SSL_ENGINE_SETFAILED;
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_INVALIDCERTSTATUS`

```
    failf(data, "No OCSP response received");
    result = CURLE_SSL_INVALIDCERTSTATUS;
    goto end;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_ISSUER_ERROR`

```
          octx->server_cert = NULL;
          return CURLE_SSL_ISSUER_ERROR;
        }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;

```

[↑ Back to docs](openssl_c_docs.md)

### `CURLINFO`

```
    if(0 <= txt_len && (unsigned)txt_len < sizeof(ssl_buf)) {
      Curl_debug(data, CURLINFO_TEXT, ssl_buf, (size_t)txt_len);
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLINFO_SSL_DATA_IN`

```
  Curl_debug(data, (direction == 1) ? CURLINFO_SSL_DATA_OUT :
             CURLINFO_SSL_DATA_IN, (char *)buf, len);
  (void) ssl;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLINFO_SSL_DATA_OUT`

```

  Curl_debug(data, (direction == 1) ? CURLINFO_SSL_DATA_OUT :
             CURLINFO_SSL_DATA_IN, (char *)buf, len);
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLINFO_TEXT`

```
    if(0 <= txt_len && (unsigned)txt_len < sizeof(ssl_buf)) {
      Curl_debug(data, CURLINFO_TEXT, ssl_buf, (size_t)txt_len);
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLINFO_TLS_SESSION`

```
{
  /* Legacy: CURLINFO_TLS_SESSION must return an SSL_CTX pointer. */
  struct ossl_ctx *octx = (struct ossl_ctx *)connssl->backend;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLOPT_SSLCERT_BLOB`

```
              "(no key found, wrong pass phrase, or wrong file format?)",
              (cert_blob ? "CURLOPT_SSLCERT_BLOB" : cert_file),
            ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLOPT_SSLVERSION`

```
    default:
      failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLSSLBACKEND_OPENSSL`

```
const struct Curl_ssl Curl_ssl_openssl = {
  { CURLSSLBACKEND_OPENSSL, "openssl" }, /* info */

```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_BORINGSSL_VERSION`

```
#elif defined(OPENSSL_IS_BORINGSSL)
#ifdef CURL_BORINGSSL_VERSION
  return msnprintf(buffer, size, "%s/%s",
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_CA_FALLBACK`

```

#ifdef CURL_CA_FALLBACK
    if(!ssl_cafile && !ssl_capath &&
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG`

```
#endif
#ifdef CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
    OPENSSL_INIT_NO_LOAD_CONFIG |
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  ptr = Curl_ssl_cf_is_proxy(cf)?
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#ifdef CURL_DISABLE_VERBOSE_STRINGS
  (void)dispname;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
  /* the typecast of blob->len is fine since it is guaranteed to never be
     larger than CURL_MAX_INPUT_LENGTH */
  BIO *in = BIO_new_mem_buf(blob->...
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t re...
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```

  /* CURL_SSLVERSION_DEFAULT means that no option was selected.
     We do not want to pass 0 to SSL_CTX_set_min_proto_version as
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  case CURL_SSLVERSION_MAX_NONE:  /* none selected */
  case CURL_SSLVERSION_MAX_DEFAULT:  /* max selected */
  default:
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
#endif
  case CURL_SSLVERSION_MAX_NONE:  /* none selected */
  case CURL_SSLVERSION_MAX_DEFAULT:  /* max selected */
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_0`

```
  switch(curl_ssl_version_max) {
  case CURL_SSLVERSION_MAX_TLSv1_0:
    ossl_ssl_version_max = TLS1_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_1`

```
    break;
  case CURL_SSLVERSION_MAX_TLSv1_1:
    ossl_ssl_version_max = TLS1_1_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
    break;
  case CURL_SSLVERSION_MAX_TLSv1_2:
    ossl_ssl_version_max = TLS1_2_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
#ifdef TLS1_3_VERSION
  case CURL_SSLVERSION_MAX_TLSv1_3:
    ossl_ssl_version_max = TLS1_3_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
      break;
    case CURL_SSLVERSION_SSLv2:
      failf(data, "No SSLv2 support");
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
      return CURLE_NOT_BUILT_IN;
    case CURL_SSLVERSION_SSLv3:
      failf(data, "No SSLv3 support");
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  switch(curl_ssl_version_min) {
  case CURL_SSLVERSION_TLSv1: /* TLS 1.x */
  case CURL_SSLVERSION_TLSv1_0:
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
  case CURL_SSLVERSION_TLSv1: /* TLS 1.x */
  case CURL_SSLVERSION_TLSv1_0:
    ossl_ssl_version_min = TLS1_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
    break;
  case CURL_SSLVERSION_TLSv1_1:
    ossl_ssl_version_min = TLS1_1_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
    break;
  case CURL_SSLVERSION_TLSv1_2:
    ossl_ssl_version_min = TLS1_2_VERSION;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
    break;
  case CURL_SSLVERSION_TLSv1_3:
#ifdef TLS1_3_VERSION
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```

  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  *done = FALSE;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
    CURL_TRC_CF(data, cf, "SSL shutdown sent, want receive");
    connssl->io_need = CURL_SSL_IO_NEED_RECV;
    break;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
    CURL_TRC_CF(data, cf, "SSL shutdown send blocked");
    connssl->io_need = CURL_SSL_IO_NEED_SEND;
    break;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_PEER_DNS`

```
#endif
  case CURL_SSL_PEER_DNS:
    target = GEN_DNS;
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_PEER_IPV4`

```
  switch(peer->type) {
  case CURL_SSL_PEER_IPV4:
    if(!Curl_inet_pton(AF_INET, peer->hostname, &addr))
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_SSL_PEER_IPV6`

```
#ifdef USE_IPV6
  case CURL_SSL_PEER_IPV6:
    if(!Curl_inet_pton(AF_INET6, peer->hostname, &addr))
```

[↑ Back to docs](openssl_c_docs.md)

### `CURL_TRC_CF`

```
  nwritten = Curl_conn_cf_send(cf->next, data, buf, (size_t)blen, &result);
  CURL_TRC_CF(data, cf, "ossl_bio_cf_out_write(len=%d) -> %d, err=%d",
   ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CURLcode`

```

CURLcode Curl_ossl_certchain(struct Curl_easy *data, SSL *ssl)
{
```

[↑ Back to docs](openssl_c_docs.md)

### `CVE`

```

     Due to CVE-2010-4180, option SSL_OP_NETSCAPE_REUSE_CIPHER_CHANGE_BUG has
     become ineffective as of OpenSSL 0.9.8q and 1.0.0c. In order to mi...
```

[↑ Back to docs](openssl_c_docs.md)

### `Cert`

```
    PEM_write_bio_X509(mem, x);
    push_certinfo("Cert", i);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `CertCloseStore`

```
    CertFreeCertificateContext(pContext);
    CertCloseStore(hStore, 0);

```

[↑ Back to docs](openssl_c_docs.md)

### `CertEnumCertificatesInStore`

```

      pContext = CertEnumCertificatesInStore(hStore, pContext);
      if(!pContext)
```

[↑ Back to docs](openssl_c_docs.md)

### `CertFreeCertificateContext`

```
    free(enhkey_usage);
    CertFreeCertificateContext(pContext);
    CertCloseStore(hStore, 0);
```

[↑ Back to docs](openssl_c_docs.md)

### `CertGetEnhancedKeyUsage`

```
       * depending on what is found. For more details see
       * CertGetEnhancedKeyUsage doc.
       */
```

[↑ Back to docs](openssl_c_docs.md)

### `CertGetIntendedKeyUsage`

```
      /* If key usage exists check for signing attribute */
      if(CertGetIntendedKeyUsage(pContext->dwCertEncodingType,
                           ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CertGetNameStringA`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
      if(!CertGetNameStringA(pContext, CERT_NAME_SIMPLE_DISPLAY_TYPE, 0,
           ...
```

[↑ Back to docs](openssl_c_docs.md)

### `CertOpenSystemStoreA`

```

  hStore = CertOpenSystemStoreA(0, name);
  if(hStore) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Certificate`

```
      }
      /* Set Certificate Verification chain */
      if(ca) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Certificate_and_Public_Key_Pinning`

```
 * Heavily modified from:
 * https://www.owasp.org/index.php/Certificate_and_Public_Key_Pinning#OpenSSL
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Certification`

```
   the use of the Common Name is existing practice, it is deprecated and
   Certification Authorities are encouraged to use the dNSName instead.

```

[↑ Back to docs](openssl_c_docs.md)

### `Change`

```
      msg_type = *(char *)buf;
      msg_name = "Change cipher spec";
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `Check`

```
/*
 * Check if a given string is a PKCS#11 URI
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Checking`

```
      }
      infof(data, "SSL: Checking cert \"%s\"", cert_name);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Cipher`

```
    }
    infof(data, "Cipher selection: %s", ciphers);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `Client`

```
    case SSL2_MT_CLIENT_HELLO:
      return "Client hello";
    case SSL2_MT_CLIENT_MASTER_KEY:
```

[↑ Back to docs](openssl_c_docs.md)

### `ClientHello`

```
    if(data->set.tls_ech & CURLECH_GREASE) {
      infof(data, "ECH: will GREASE ClientHello");
# ifdef OPENSSL_IS_BORINGSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `Close`

```
/*
 * This function is called when the 'data' struct is going away. Close
 * down everything and free all resources!
```

[↑ Back to docs](openssl_c_docs.md)

### `Common`

```
   If a subjectAltName extension of type dNSName is present, that MUST
   be used as the identity. Otherwise, the (most specific) Common Name
   field...
```

[↑ Back to docs](openssl_c_docs.md)

### `CompareFileTime`

```
      GetSystemTimeAsFileTime(&now);
      if(CompareFileTime(&pContext->pCertInfo->NotBefore, &now) > 0 ||
         CompareFileTime(&now, &pContext->...
```

[↑ Back to docs](openssl_c_docs.md)

### `Compute`

```

  /* Compute the certificate's ID */
  cert = SSL_get1_peer_certificate(octx->ssl);
```

[↑ Back to docs](openssl_c_docs.md)

### `Connection`

```
          msnprintf(error_buffer, sizeof(error_buffer),
                    "Connection closed abruptly");
        }
```

[↑ Back to docs](openssl_c_docs.md)

### `Consider`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's buil...
```

[↑ Back to docs](openssl_c_docs.md)

### `Content`

```
   * all raw record headers (content_type == SSL3_RT_HEADER or ssl_ver == 0).
   * For TLS 1.3, skip notification of the decrypted inner Content-Type....
```

[↑ Back to docs](openssl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Could`

```
  if(!ch) {
    failf(data, "Could not get peer certificate chain");
    result = CURLE_SSL_INVALIDCERTSTATUS;
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_alpn_set_negotiated`

```

      return Curl_alpn_set_negotiated(cf, data, neg_protocol, len);
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_alpn_to_proto_buf`

```
  if(connssl->alpn) {
    result = Curl_alpn_to_proto_buf(&proto, connssl->alpn);
    if(result) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_alpn_to_proto_str`

```
  if(connssl->alpn) {
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_auth_allowed_to_host`

```
#ifdef USE_OPENSSL_SRP
  if(ssl_config->primary.username && Curl_auth_allowed_to_host(data)) {
    char * const ssl_username = ssl_config->primary.use...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_base64_decode`

```
      ech_config_len = 2 * strlen(b64);
      result = Curl_base64_decode(b64, &ech_config, &ech_config_len);
      if(result || !ech_config) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_base64_encode`

```

    result = Curl_base64_encode((const char *)rcs, rcl,
                                &b64str, &blen);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_cert_hostcheck`

```
#endif
  if(Curl_cert_hostcheck(match_pattern, matchlen, hostname, hostlen)) {
    infof(data, " subjectAltName: host \"%s\" matched cert's \"%s\"",
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_cfilter`

```
{
  struct Curl_cfilter *cf = BIO_get_data(bio);
  long ret = 1;
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  int what;
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_conn_cf_recv`

```

  nread = Curl_conn_cf_recv(cf->next, data, buf, (size_t)blen, &result);
  CURL_TRC_CF(data, cf, "ossl_bio_cf_in_read(len=%d) -> %d, err=%d",
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_conn_cf_send`

```

  nwritten = Curl_conn_cf_send(cf->next, data, buf, (size_t)blen, &result);
  CURL_TRC_CF(data, cf, "ossl_bio_cf_out_write(len=%d) -> %d, err=%d",
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_debug`

```
    if(0 <= txt_len && (unsigned)txt_len < sizeof(ssl_buf)) {
      Curl_debug(data, CURLINFO_TEXT, ssl_buf, (size_t)txt_len);
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_dns_entry`

```
    else {
      struct Curl_dns_entry *dns = NULL;

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_easy`

```

static void pubkey_show(struct Curl_easy *data,
                        BIO *mem,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_fetch_addr`

```
      if(peer->hostname)
        dns = Curl_fetch_addr(data, peer->hostname, peer->port);
      if(!dns) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_hash_add2`

```
      return;
    if(!Curl_hash_add2(&multi->proto_hash,
                       (void *)MPROTO_OSSL_X509_KEY,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_hash_pick`

```
  DEBUGASSERT(multi);
  share = multi? Curl_hash_pick(&multi->proto_hash,
                                (void *)MPROTO_OSSL_X509_KEY,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_https_rrinfo`

```
      else {
        struct Curl_https_rrinfo *rinfo = NULL;

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_inet_pton`

```
  case CURL_SSL_PEER_IPV4:
    if(!Curl_inet_pton(AF_INET, peer->hostname, &addr))
      return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_multi`

```
{
  struct Curl_multi *multi = data->multi;
  struct ossl_x509_share *share;
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_none_check_cxn`

```
  ossl_version,             /* version */
  Curl_none_check_cxn,      /* check_cxn */
  ossl_shutdown,            /* shutdown */
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_none_false_start`

```
  ossl_engines_list,        /* engines_list */
  Curl_none_false_start,    /* false_start */
#if (OPENSSL_VERSION_NUMBER >= 0x0090800fL) && !defined(O...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_nop_stmt`

```

#define ossl_bio_cf_method_free(m) Curl_nop_stmt

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_now`

```
    for(i = 0, i_max = len / sizeof(struct curltime); i < i_max; ++i) {
      struct curltime tv = Curl_now();
      Curl_wait_ms(1);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_oss_check_peer_cert`

```

CURLcode Curl_oss_check_peer_cert(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_add_session`

```

CURLcode Curl_ossl_add_session(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_certchain`

```

CURLcode Curl_ossl_certchain(struct Curl_easy *data, SSL *ssl)
{
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_ctx_init`

```

CURLcode Curl_ossl_ctx_init(struct ossl_ctx *octx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_ctx_setup_cb`

```
                            const unsigned char *alpn, size_t alpn_len,
                            Curl_ossl_ctx_setup_cb *cb_setup,
                ...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_new_session_cb`

```
                            void *cb_user_data,
                            Curl_ossl_new_session_cb *cb_new_session,
                            void...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_set_client_cert`

```

CURLcode Curl_ossl_set_client_cert(struct Curl_easy *data, SSL_CTX *ctx,
                                   char *cert_file,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ossl_verifyhost`

```
*/
CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_c...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_pin_peer_pubkey`

```
    /* The one good exit point */
    result = Curl_pin_peer_pubkey(data, pinnedpubkey, buff1, len1);
  } while(0);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_resolv_unlock`

```
        }
        Curl_resolv_unlock(data, dns);
      }
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_set_in_callback`

```
    }
    Curl_set_in_callback(data, true);
    result = (*data->set.ssl.fsslctx)(data, octx->ssl_ctx,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               timeout_ms);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl`

```
  long info_len = BIO_get_mem_data(mem, &ptr); \
  Curl_ssl_push_certinfo_len(data, _num, _label, ptr, info_len); \
  if(1 != BIO_reset(mem))         ...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  ossl_connect_nonblocking, /* connect_nonblocking */
  Curl_ssl_adjust_pollset,  /* adjust_pollset */
  ossl_get_internals,       /* get_internals */
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_cf_get_config`

```

  config = Curl_ssl_cf_get_config(cf, data);
  if(config->primary.cache_session) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  /* first, TLS min version... */
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
  infof(data, "%s certificate:",
        Curl_ssl_cf_is_proxy(cf)? "Proxy" : "Server");

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_delsessionid`

```
          infof(data, "Remove session ID again from cache");
          Curl_ssl_delsessionid(data, old_ssl_sessionid);
        }
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, peer, &ssl_sessionid, NULL)) {
      /* we got a session id, use it! */
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_init_certinfo`

```

  result = Curl_ssl_init_certinfo(data, (int)numcerts);
  if(result) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_openssl`

```

const struct Curl_ssl Curl_ssl_openssl = {
  { CURLSSLBACKEND_OPENSSL, "openssl" }, /* info */
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_push_certinfo_len`

```
  long info_len = BIO_get_mem_data(mem, &ptr); \
  Curl_ssl_push_certinfo_len(data, _num, _label, ptr, info_len); \
  if(1 != BIO_reset(mem))         ...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_sessionid_lock`

```

    Curl_ssl_sessionid_lock(data);
    result = Curl_ssl_set_sessionid(cf, data, peer, session, 0,
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
    session = NULL; /* call has taken ownership */
    Curl_ssl_sessionid_unlock(data);
  }
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_set_sessionid`

```
    Curl_ssl_sessionid_lock(data);
    result = Curl_ssl_set_sessionid(cf, data, peer, session, 0,
                                    ossl_session_fr...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_ssl_setup_x509_store`

```
  if(!octx->x509_store_setup) {
    result = Curl_ssl_setup_x509_store(cf, data, octx->ssl_ctx);
    if(result) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_strerror`

```
        if(sockerr && detail == SSL_ERROR_SYSCALL)
          Curl_strerror(sockerr, extramsg, sizeof(extramsg));
        failf(data, OSSL_PACKAGE " SS...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_timediff`

```
    struct curltime now = Curl_now();
    timediff_t elapsed_ms = Curl_timediff(now, mb->time);
    timediff_t timeout_ms = cfg->ca_cache_timeout * (t...
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_timeleft`

```
    /* Find out how much more time we are allowed */
    const timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_tls_keylog_close`

```

  Curl_tls_keylog_close();
}
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_tls_keylog_enabled`

```
#ifdef HAVE_KEYLOG_CALLBACK
  if(Curl_tls_keylog_enabled()) {
    SSL_CTX_set_keylog_callback(octx->ssl_ctx, ossl_keylog_callback);
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_tls_keylog_open`

```

  Curl_tls_keylog_open();

```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_tls_keylog_write`

```

  Curl_tls_keylog_write_line(line);
}
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_tls_keylog_write_line`

```

  Curl_tls_keylog_write_line(line);
}
```

[↑ Back to docs](openssl_c_docs.md)

### `Curl_wait_ms`

```
      struct curltime tv = Curl_now();
      Curl_wait_ms(1);
      tv.tv_sec *= (time_t)i + 1;
```

[↑ Back to docs](openssl_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(ssl);

```

[↑ Back to docs](openssl_c_docs.md)

### `DEBUGBUILD`

```
      const unsigned char *encoded_cert;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
      char cert_name[256];
```

[↑ Back to docs](openssl_c_docs.md)

### `DECLARE_PKEY_PARAM_BIGNUM`

```
#include <openssl/core_names.h>
#define DECLARE_PKEY_PARAM_BIGNUM(name) BIGNUM *name = NULL
#define FREE_PKEY_PARAM_BIGNUM(name) BN_clear_free(name)
```

[↑ Back to docs](openssl_c_docs.md)

### `DEFAULT_CIPHER_SELECTION`

```
 */
#define DEFAULT_CIPHER_SELECTION NULL
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `DER`

```
    return SSL_FILETYPE_PEM;
  if(strcasecompare(type, "DER"))
    return SSL_FILETYPE_ASN1;
```

[↑ Back to docs](openssl_c_docs.md)

### `DH_get0_key`

```
          DH_get0_pqg(dh, &p, &q, &g);
          DH_get0_key(dh, &pub_key, NULL);
#endif /* HAVE_EVP_PKEY_GET_PARAMS */
```

[↑ Back to docs](openssl_c_docs.md)

### `DH_get0_pqg`

```
#else
          DH_get0_pqg(dh, &p, &q, &g);
          DH_get0_key(dh, &pub_key, NULL);
```

[↑ Back to docs](openssl_c_docs.md)

### `DNS`

```
  bool matched = FALSE;
  int target; /* target type, GEN_DNS or GEN_IPADD */
  size_t addrlen = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `DSA`

```
#include <openssl/x509v3.h>
#ifndef OPENSSL_NO_DSA
#include <openssl/dsa.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `DSA_get0_key`

```
          DSA_get0_pqg(dsa, &p, &q, &g);
          DSA_get0_key(dsa, &pub_key, NULL);
#endif /* HAVE_EVP_PKEY_GET_PARAMS */
```

[↑ Back to docs](openssl_c_docs.md)

### `DSA_get0_pqg`

```
#else
          DSA_get0_pqg(dsa, &p, &q, &g);
          DSA_get0_key(dsa, &pub_key, NULL);
```

[↑ Back to docs](openssl_c_docs.md)

### `DWORD`

```
    CERT_ENHKEY_USAGE *enhkey_usage = NULL;
    DWORD enhkey_usage_size = 0;

```

[↑ Back to docs](openssl_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Decrement`

```
          check_privkey = FALSE;
        RSA_free(rsa); /* Decrement reference count */
      }
```

[↑ Back to docs](openssl_c_docs.md)

### `Display`

```
       https://web.archive.org/web/20190422050538/
       rt.openssl.org/Ticket/Display.html?id=3621
    */
```

[↑ Back to docs](openssl_c_docs.md)

### `DoH`

```

          infof(data, "ECH: ECHConfig from DoH HTTPS RR");
# ifndef OPENSSL_IS_BORINGSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `Does`

```

        /* Does the engine supports LOAD_CERT_CTRL ? */
        if(!ENGINE_ctrl(data->state.engine, ENGINE_CTRL_GET_CMD_FROM_NAME,
```

[↑ Back to docs](openssl_c_docs.md)

### `Doing`

```
    /* we have the name entry and we will now convert this to a string
       that we can use for comparison. Doing this we support BMPstring,
       ...
```

[↑ Back to docs](openssl_c_docs.md)

### `Due`

```

         Due to OpenSSL bug https://github.com/openssl/openssl/issues/5081 we
         cannot do partial chains with a CRL check.
```

[↑ Back to docs](openssl_c_docs.md)

### `Dukhovni`

```
    /* Begin Gyrations to get the subjectPublicKeyInfo     */
    /* Thanks to Viktor Dukhovni on the OpenSSL mailing list */

```

[↑ Back to docs](openssl_c_docs.md)


## E

### `ECH`

```

#ifdef USE_ECH
# ifndef OPENSSL_IS_BORINGSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `ECHConfig`

```
      if(!b64) {
        infof(data, "ECH: ECHConfig from command line empty");
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](openssl_c_docs.md)

### `ECHConfigList`

```
            trying_ech_now = 1;
            infof(data, "ECH: imported ECHConfigList of length %zu", elen);
          }
```

[↑ Back to docs](openssl_c_docs.md)

### `ECH_ENABLED`

```
# include "curl_base64.h"
# define ECH_ENABLED(__data__) \
    (__data__->set.tls_ech && \
```

[↑ Back to docs](openssl_c_docs.md)

### `EKU`

```
       * Note "In a Microsoft environment, a certificate might also have
       * EKU extended properties that specify valid uses for the
       * cer...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENG`

```
#if (OPENSSL_VERSION_NUMBER >= 0x0090700fL) && /* 0.9.7 or later */     \
  !defined(OPENSSL_NO_ENGINE) && !defined(OPENSSL_NO_UI_CONSOLE)
#define USE...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE`

```
#if (OPENSSL_VERSION_NUMBER >= 0x0090700fL) && /* 0.9.7 or later */     \
  !defined(OPENSSL_NO_ENGINE) && !defined(OPENSSL_NO_UI_CONSOLE)
#define USE...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_CTRL_GET_CMD_FROM_NAME`

```
    case SSL_FILETYPE_ENGINE:
#if defined(USE_OPENSSL_ENGINE) && defined(ENGINE_CTRL_GET_CMD_FROM_NAME)
    {
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_METHOD_ALL`

```
  if(data->state.engine) {
    if(ENGINE_set_default(data->state.engine, ENGINE_METHOD_ALL) > 0) {
      infof(data, "set default crypto engine '%s'",
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_by_id`

```
#if OPENSSL_VERSION_NUMBER >= 0x00909000L
  e = ENGINE_by_id(engine);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_cleanup`

```
  /* Free engine list */
  ENGINE_cleanup();
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_ctrl`

```
        /* Does the engine supports LOAD_CERT_CTRL ? */
        if(!ENGINE_ctrl(data->state.engine, ENGINE_CTRL_GET_CMD_FROM_NAME,
                   ...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_ctrl_cmd`

```
        /* Load the certificate from the engine */
        if(!ENGINE_ctrl_cmd(data->state.engine, cmd_name,
                            0, &params, N...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_finish`

```
  if(data->state.engine) {
    ENGINE_finish(data->state.engine);
    ENGINE_free(data->state.engine);
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_free`

```
    ENGINE_finish(data->state.engine);
    ENGINE_free(data->state.engine);
    data->state.engine = NULL;
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_get_first`

```
  /* avoid memory leak */
  for(e = ENGINE_get_first(); e; e = ENGINE_get_next(e)) {
    const char *e_id = ENGINE_get_id(e);
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_get_id`

```
  for(e = ENGINE_get_first(); e; e = ENGINE_get_next(e)) {
    const char *e_id = ENGINE_get_id(e);
    if(!strcmp(engine, e_id))
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_get_next`

```
  /* avoid memory leak */
  for(e = ENGINE_get_first(); e; e = ENGINE_get_next(e)) {
    const char *e_id = ENGINE_get_id(e);
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_init`

```
  }
  if(!ENGINE_init(e)) {
    char buf[256];
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_load_builtin_engines`

```
#ifdef USE_OPENSSL_ENGINE
  ENGINE_load_builtin_engines();
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_load_private_key`

```
 * Supply default password to the engine user interface conversation.
 * The password is passed by OpenSSL engine from ENGINE_load_private_key()
 * la...
```

[↑ Back to docs](openssl_c_docs.md)

### `ENGINE_set_default`

```
  if(data->state.engine) {
    if(ENGINE_set_default(data->state.engine, ENGINE_METHOD_ALL) > 0) {
      infof(data, "set default crypto engine '%s'",
```

[↑ Back to docs](openssl_c_docs.md)

### `EOF`

```
    break;
#ifdef BIO_CTRL_EOF
  case BIO_CTRL_EOF:
```

[↑ Back to docs](openssl_c_docs.md)

### `ERROR`

```
  ssize_t nwritten;
  CURLcode result = CURLE_SEND_ERROR;

```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_GET_LIB`

```
    err = ERR_peek_last_error();
    if((ERR_GET_LIB(err) == ERR_LIB_PEM) &&
       (ERR_GET_REASON(err) == PEM_R_NO_START_LINE))
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_GET_REASON`

```
    if((ERR_GET_LIB(err) == ERR_LIB_PEM) &&
       (ERR_GET_REASON(err) == PEM_R_NO_START_LINE))
      ERR_clear_error();
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_LIB_PEM`

```
    err = ERR_peek_last_error();
    if((ERR_GET_LIB(err) == ERR_LIB_PEM) &&
       (ERR_GET_REASON(err) == PEM_R_NO_START_LINE))
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_LIB_SSL`

```

      if((lib == ERR_LIB_SSL) &&
         ((reason == SSL_R_CERTIFICATE_VERIFY_FAILED) ||
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_R_ASN1_LIB`

```
  if(type == SSL_FILETYPE_ASN1) {
    /* j = ERR_R_ASN1_LIB; */
    x = d2i_X509_bio(in, NULL);
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_R_PEM_LIB`

```
  else if(type == SSL_FILETYPE_PEM) {
    /* ERR_R_PEM_LIB; */
    x = PEM_read_bio_X509(in, NULL,
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_clear_error`

```

  ERR_clear_error();

```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_error_string_n`

```
#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
  ERR_error_string_n((uint32_t)error, buf, size);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_free_strings`

```
  /* Free OpenSSL error strings */
  ERR_free_strings();

```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_get_error`

```
              (cert_blob ? "CURLOPT_SSLCERT_BLOB" : cert_file),
              ossl_strerror(ERR_get_error(), error_buffer,
                           ...
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_peek_error`

```

  if(ERR_peek_error() != 0)
    ret = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_peek_last_error`

```

    err = ERR_peek_last_error();
    if((ERR_GET_LIB(err) == ERR_LIB_PEM) &&
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_remove_state`

```
#else
  ERR_remove_state(0);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `ERR_remove_thread_state`

```
#ifdef HAVE_ERR_REMOVE_THREAD_STATE
  ERR_remove_thread_state(NULL);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_DigestFinal_ex`

```
  EVP_DigestUpdate(mdctx, tmp, tmplen);
  EVP_DigestFinal_ex(mdctx, sha256sum, &len);
  EVP_MD_CTX_destroy(mdctx);
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_DigestInit`

```
    return CURLE_OUT_OF_MEMORY;
  if(!EVP_DigestInit(mdctx, EVP_sha256())) {
    EVP_MD_CTX_destroy(mdctx);
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_DigestUpdate`

```
  }
  EVP_DigestUpdate(mdctx, tmp, tmplen);
  EVP_DigestFinal_ex(mdctx, sha256sum, &len);
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_MD_CTX`

```
{
  EVP_MD_CTX *mdctx;
  unsigned int len = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_MD_CTX_create`

```

  mdctx = EVP_MD_CTX_create();
  if(!mdctx)
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_MD_CTX_destroy`

```
  if(!EVP_DigestInit(mdctx, EVP_sha256())) {
    EVP_MD_CTX_destroy(mdctx);
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY`

```
#define HAVE_X509_GET0_EXTENSIONS 1 /* added in 1.1.0 -pre1 */
#define HAVE_OPAQUE_EVP_PKEY 1 /* since 1.1.0 -pre3 */
#define HAVE_OPAQUE_RSA_DSA_DH 1...
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_DH`

```
      }
      case EVP_PKEY_DH:
      {
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_DSA`

```
      }
      case EVP_PKEY_DSA:
      {
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_RSA`

```
      switch(pktype) {
      case EVP_PKEY_RSA:
      {
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_bits`

```
    current_pkey = X509_get0_pubkey(current_cert);
    key_bits = EVP_PKEY_bits(current_pkey);
#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_copy_parameters`

```
      EVP_PKEY *pktmp = X509_get_pubkey(x509);
      EVP_PKEY_copy_parameters(pktmp, SSL_get_privatekey(ssl));
      EVP_PKEY_free(pktmp);
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_free`

```
      }
      EVP_PKEY_free(pubkey);
    }
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get0_DH`

```
#ifdef HAVE_OPAQUE_EVP_PKEY
        dh = EVP_PKEY_get0_DH(pubkey);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get0_DSA`

```
#ifdef HAVE_OPAQUE_EVP_PKEY
        dsa = EVP_PKEY_get0_DSA(pubkey);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get0_RSA`

```
#ifdef HAVE_OPAQUE_EVP_PKEY
        rsa = EVP_PKEY_get0_RSA(pubkey);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get0_type_name`

```
    }
    type_name = EVP_PKEY_get0_type_name(current_pkey);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get1_RSA`

```
      if(pktype == EVP_PKEY_RSA) {
        RSA *rsa = EVP_PKEY_get1_RSA(priv_key);
        if(RSA_flags(rsa) & RSA_METHOD_FLAG_NO_CHECK)
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get_bn_param`

```
#ifdef HAVE_EVP_PKEY_GET_PARAMS
          EVP_PKEY_get_bn_param(pubkey, OSSL_PKEY_PARAM_RSA_N, &n);
          EVP_PKEY_get_bn_param(pubkey, OSSL_PKEY_...
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get_group_name`

```
      char group_name[80] = "";
      get_group_name = EVP_PKEY_get_group_name(current_pkey, group_name,
                                             ...
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_get_security_bits`

```
#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
#define EVP_PKEY_get_security_bits EVP_PKEY_security_bits
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_id`

```
#ifdef HAVE_OPAQUE_EVP_PKEY
      pktype = EVP_PKEY_id(pubkey);
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_PKEY_security_bits`

```
#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
#define EVP_PKEY_get_security_bits EVP_PKEY_security_bits
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_cleanup`

```
  /* Free ciphers and digests lists */
  EVP_cleanup();

```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_sha1`

```
    if(X509_check_issued(issuer, cert) == X509_V_OK) {
      id = OCSP_cert_to_id(EVP_sha1(), cert, issuer);
      break;
```

[↑ Back to docs](openssl_c_docs.md)

### `EVP_sha256`

```
    return CURLE_OUT_OF_MEMORY;
  if(!EVP_DigestInit(mdctx, EVP_sha256())) {
    EVP_MD_CTX_destroy(mdctx);
```

[↑ Back to docs](openssl_c_docs.md)

### `EWOULDBLOCK`

```
      /* The operation did not complete; the same TLS/SSL I/O function
         should be called again later. This is basically an EWOULDBLOCK
       ...
```

[↑ Back to docs](openssl_c_docs.md)

### `EXPORT`

```
#define DEFAULT_CIPHER_SELECTION \
  "ALL:!EXPORT:!EXPORT40:!EXPORT56:!aNULL:!LOW:!RC4:@STRENGTH"
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `EXPORT40`

```
#define DEFAULT_CIPHER_SELECTION \
  "ALL:!EXPORT:!EXPORT40:!EXPORT56:!aNULL:!LOW:!RC4:@STRENGTH"
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `EXPORT56`

```
#define DEFAULT_CIPHER_SELECTION \
  "ALL:!EXPORT:!EXPORT40:!EXPORT56:!aNULL:!LOW:!RC4:@STRENGTH"
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Enable`

```

  /* Enable logging of secrets to the file specified in env SSLKEYLOGFILE. */
#ifdef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_c_docs.md)

### `Encrypted`

```
    case SSL3_MT_ENCRYPTED_EXTENSIONS:
      return "Encrypted Extensions";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `End`

```
    case SSL3_MT_END_OF_EARLY_DATA:
      return "End of early data";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Engine`

```
  if(!e) {
    failf(data, "SSL Engine '%s' not found", engine);
    return CURLE_SSL_ENGINE_NOTFOUND;
```

[↑ Back to docs](openssl_c_docs.md)

### `Enterprise`

```
     SSL_OP_NETSCAPE_REUSE_CIPHER_CHANGE_BUG option enabling allowed proper
     interoperability with web server Netscape Enterprise Server 2.0.1 whi...
```

[↑ Back to docs](openssl_c_docs.md)

### `Error`

```
  if(!cert) {
    failf(data, "Error getting peer certificate");
    result = CURLE_SSL_INVALIDCERTSTATUS;
```

[↑ Back to docs](openssl_c_docs.md)

### `Evan`

```

    /* This version was provided by Evan Jordan and is supposed to not
       leak memory as the previous version: */
```

[↑ Back to docs](openssl_c_docs.md)

### `Every`

```
    }
    /* Everything is fine. */
    infof(data, "successfully loaded CRL file:");
```

[↑ Back to docs](openssl_c_docs.md)

### `Everything`

```
    }
    /* Everything is fine. */
    infof(data, "successfully loaded CRL file:");
```

[↑ Back to docs](openssl_c_docs.md)

### `Expire`

```
    ASN1_TIME_print(mem, X509_get0_notAfter(x));
    push_certinfo("Expire date", i);

```

[↑ Back to docs](openssl_c_docs.md)

### `Extensions`

```
    case SSL3_MT_ENCRYPTED_EXTENSIONS:
      return "Encrypted Extensions";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Extract`

```

      /* Extract which lib and reason */
      lib = ERR_GET_LIB(errdetail);
```

[↑ Back to docs](openssl_c_docs.md)


## F

### `FALLTHROUGH`

```
    }
    FALLTHROUGH();
  default:
```

[↑ Back to docs](openssl_c_docs.md)

### `FALSE`

```
{
  return (0 != RAND_status()) ? TRUE : FALSE;
}
```

[↑ Back to docs](openssl_c_docs.md)

### `FILETIME`

```
      X509 *x509;
      FILETIME now;
      BYTE key_usage[2];
```

[↑ Back to docs](openssl_c_docs.md)

### `FIRSTSOCKET`

```
      /* close_notify alert */
      if(cf->sockindex == FIRSTSOCKET)
        /* mark the connection for close if it is indeed the control
```

[↑ Back to docs](openssl_c_docs.md)

### `FREE_PKEY_PARAM_BIGNUM`

```
#define DECLARE_PKEY_PARAM_BIGNUM(name) BIGNUM *name = NULL
#define FREE_PKEY_PARAM_BIGNUM(name) BN_clear_free(name)
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `Fail`

```
    ENGINE_free(e);
    failf(data, "Failed to initialise SSL Engine '%s': %s",
          engine, ossl_strerror(ERR_get_error(), buf, sizeof(buf)));
```

[↑ Back to docs](openssl_c_docs.md)

### `Failed`

```
    ENGINE_free(e);
    failf(data, "Failed to initialise SSL Engine '%s': %s",
          engine, ossl_strerror(ERR_get_error(), buf, sizeof(buf)));
```

[↑ Back to docs](openssl_c_docs.md)

### `Fatal`

```
        failf(data, OSSL_PACKAGE " SSL_read: %s, errno %d"
              " (Fatal because this is a curl debug build)",
              error_buffer, so...
```

[↑ Back to docs](openssl_c_docs.md)

### `Find`

```

    /* Find issuer of responder cert and add it to the OCSP response chain */
    for(i = 0; i < sk_X509_num(ch); i++) {
```

[↑ Back to docs](openssl_c_docs.md)

### `Finished`

```
    case SSL3_MT_FINISHED:
      return "Finished";
#ifdef SSL3_MT_CERTIFICATE_STATUS
```

[↑ Back to docs](openssl_c_docs.md)

### `First`

```

  /* First make sure the peer cert chain includes both a peer and an issuer,
     and the OCSP response contains a responder cert. */
```

[↑ Back to docs](openssl_c_docs.md)

### `Fixed`

```

#if ((OPENSSL_VERSION_NUMBER <= 0x1000201fL) /* Fixed after 1.0.2a */ || \
     (defined(LIBRESSL_VERSION_NUMBER) &&                               \
```

[↑ Back to docs](openssl_c_docs.md)

### `For`

```
#else
/* For OpenSSL before 1.1.0 */
#define ASN1_STRING_get0_data(x) ASN1_STRING_data(x)
```

[↑ Back to docs](openssl_c_docs.md)

### `Free`

```
#else
  /* Free ciphers and digests lists */
  EVP_cleanup();
```

[↑ Back to docs](openssl_c_docs.md)


## G

### `GENERAL_NAME`

```
  size_t addrlen = 0;
  STACK_OF(GENERAL_NAME) *altnames;
#ifdef USE_IPV6
```

[↑ Back to docs](openssl_c_docs.md)

### `GENERAL_NAMES_free`

```
    }
    GENERAL_NAMES_free(altnames);

```

[↑ Back to docs](openssl_c_docs.md)

### `GEN_DNS`

```
  bool matched = FALSE;
  int target; /* target type, GEN_DNS or GEN_IPADD */
  size_t addrlen = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `GEN_IPADD`

```
  bool matched = FALSE;
  int target; /* target type, GEN_DNS or GEN_IPADD */
  size_t addrlen = 0;
```

[↑ Back to docs](openssl_c_docs.md)

### `GREASE`

```

    if(data->set.tls_ech & CURLECH_GREASE) {
      infof(data, "ECH: will GREASE ClientHello");
```

[↑ Back to docs](openssl_c_docs.md)

### `Get`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
      if(!CertGetNameStringA(pContext, CERT_NAME_SIMPLE_DISPLAY_TYPE, 0,
           ...
```

[↑ Back to docs](openssl_c_docs.md)

### `GetLastError`

```
      }
      else if(GetLastError())
        continue;
```

[↑ Back to docs](openssl_c_docs.md)

### `GetSystemTimeAsFileTime`

```

      GetSystemTimeAsFileTime(&now);
      if(CompareFileTime(&pContext->pCertInfo->NotBefore, &now) > 0 ||
```

[↑ Back to docs](openssl_c_docs.md)

### `Global`

```
/**
 * Global SSL init
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Gyrations`

```
  do {
    /* Begin Gyrations to get the subjectPublicKeyInfo     */
    /* Thanks to Viktor Dukhovni on the OpenSSL mailing list */
```

[↑ Back to docs](openssl_c_docs.md)


## H

### `HAS_ALPN`

```
/* Check for OpenSSL 1.0.2 which has ALPN support. */
#undef HAS_ALPN
#if OPENSSL_VERSION_NUMBER >= 0x10002000L       \
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_ERR_REMOVE_THREAD_STATE`

```
#if (OPENSSL_VERSION_NUMBER >= 0x10000000L)
#define HAVE_ERR_REMOVE_THREAD_STATE 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_ERR_REMOVE_THREAD_STATE_DEPRECATED`

```
#define CONST_EXTS const
#define HAVE_ERR_REMOVE_THREAD_STATE_DEPRECATED 1

```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_EVP_PKEY_GET_PARAMS`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L)
#define HAVE_EVP_PKEY_GET_PARAMS 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_KEYLOG_CALLBACK`

```
    defined(OPENSSL_IS_BORINGSSL)
#define HAVE_KEYLOG_CALLBACK
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_OPAQUE_EVP_PKEY`

```
#define HAVE_X509_GET0_EXTENSIONS 1 /* added in 1.1.0 -pre1 */
#define HAVE_OPAQUE_EVP_PKEY 1 /* since 1.1.0 -pre3 */
#define HAVE_OPAQUE_RSA_DSA_DH 1...
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_OPAQUE_RSA_DSA_DH`

```
#define HAVE_OPAQUE_EVP_PKEY 1 /* since 1.1.0 -pre3 */
#define HAVE_OPAQUE_RSA_DSA_DH 1 /* since 1.1.0 -pre5 */
#define CONST_EXTS const
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_OPENSSL_SRP`

```

#ifdef HAVE_OPENSSL_SRP
/* the function exists */
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_OPENSSL_VERSION`

```
    !defined(OPENSSL_IS_AWSLC)
#define HAVE_OPENSSL_VERSION
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_RANDOM_INIT_BY_DEFAULT`

```
#if (OPENSSL_VERSION_NUMBER >= 0x10100000L)
#define HAVE_RANDOM_INIT_BY_DEFAULT 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_COMP_FREE_COMPRESSION_METHODS`

```
  !defined(OPENSSL_NO_COMP)
#define HAVE_SSL_COMP_FREE_COMPRESSION_METHODS 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_CTX_SET_CIPHERSUITES`

```
    !defined(OPENSSL_IS_BORINGSSL)
  #define HAVE_SSL_CTX_SET_CIPHERSUITES
  #if !defined(OPENSSL_IS_AWSLC)
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_CTX_SET_EC_CURVES`

```
  defined(OPENSSL_IS_BORINGSSL)
#define HAVE_SSL_CTX_SET_EC_CURVES
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_CTX_SET_POST_HANDSHAKE_AUTH`

```
  #if !defined(OPENSSL_IS_AWSLC)
    #define HAVE_SSL_CTX_SET_POST_HANDSHAKE_AUTH
  #endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_GET_SHUTDOWN`

```
#if (OPENSSL_VERSION_NUMBER >= 0x1000200fL) /* 1.0.2 or later */
#define HAVE_SSL_GET_SHUTDOWN 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_SET0_WBIO`

```
  BIO_set_data(bio, cf);
#ifdef HAVE_SSL_SET0_WBIO
  /* with OpenSSL v1.1.1 we get an alternative to SSL_set_bio() that works
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_SSL_X509_STORE_SHARE`

```
#if (OPENSSL_VERSION_NUMBER >= 0x10100000L) /* OpenSSL >= 1.1.0 */
#define HAVE_SSL_X509_STORE_SHARE
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_X509_GET0_EXTENSIONS`

```
#define SSLEAY_VERSION_NUMBER OPENSSL_VERSION_NUMBER
#define HAVE_X509_GET0_EXTENSIONS 1 /* added in 1.1.0 -pre1 */
#define HAVE_OPAQUE_EVP_PKEY 1 /* ...
```

[↑ Back to docs](openssl_c_docs.md)

### `HAVE_X509_GET0_SIGNATURE`

```
      LIBRESSL_VERSION_NUMBER < 0x20700000L)
#define HAVE_X509_GET0_SIGNATURE 1
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `HCERTSTORE`

```
  CURLcode result = CURLE_OK;
  HCERTSTORE hStore;

```

[↑ Back to docs](openssl_c_docs.md)

### `HEXSTR_MAX`

```
  if(rv && rcs) {
# define HEXSTR_MAX 800
    char *b64str = NULL;
```

[↑ Back to docs](openssl_c_docs.md)

### `HRESULT`

```
               has no valid uses." */
            if((HRESULT)GetLastError() != CRYPT_E_NOT_FOUND)
              continue;
```

[↑ Back to docs](openssl_c_docs.md)

### `HTTP`

```
   renegotiations when built with BoringSSL. Renegotiating is non-compliant
   with HTTP/2 and "an extremely dangerous protocol feature". Beware.

```

[↑ Back to docs](openssl_c_docs.md)

### `HTTPS`

```

          infof(data, "ECH: ECHConfig from DoH HTTPS RR");
# ifndef OPENSSL_IS_BORINGSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `Handshake`

```

  /* Log progress for interesting records only (like Handshake or Alert), skip
   * all raw record headers (content_type == SSL3_RT_HEADER or ssl_ver...
```

[↑ Back to docs](openssl_c_docs.md)

### `Have`

```
    if(!ssl_config->no_partialchain && !ssl_crlfile) {
      /* Have intermediate certificates in the trust store be treated as
         trust-anchors...
```

[↑ Back to docs](openssl_c_docs.md)

### `Heavily`

```
/*
 * Heavily modified from:
 * https://www.owasp.org/index.php/Certificate_and_Public_Key_Pinning#OpenSSL
```

[↑ Back to docs](openssl_c_docs.md)

### `Hello`

```
    case SSL3_MT_HELLO_REQUEST:
      return "Hello request";
    case SSL3_MT_CLIENT_HELLO:
```

[↑ Back to docs](openssl_c_docs.md)


## I

### `IA5String`

```
             "The actual format of the data will depend on the actual string
             type itself: for example for an IA5String the data will be A...
```

[↑ Back to docs](openssl_c_docs.md)

### `INT_MAX`

```

  if(ca_info_blob->len > (size_t)INT_MAX)
    return CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](openssl_c_docs.md)

### `ISBLANK`

```
  for(p = buffer; *p; ++p) {
    if(ISBLANK(*p))
      *p = '_';
```

[↑ Back to docs](openssl_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Identity`

```

/* Quote from RFC2818 section 3.1 "Server Identity"

```

[↑ Back to docs](openssl_c_docs.md)

### `Implicitly`

```
    {
      /* Implicitly use pkcs11 engine if none was provided and the
       * cert_file is a PKCS#11 URI */
```

[↑ Back to docs](openssl_c_docs.md)

### `Import`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
        infof(data, "SSL: Imported cert \"%s\"", cert_name);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Imported`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
        infof(data, "SSL: Imported cert \"%s\"", cert_name);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Informational`

```
      }
      /* Informational message */
      infof(data, "SSL reusing session ID");
```

[↑ Back to docs](openssl_c_docs.md)

### `Init`

```

  /* Init the global ciphers and digests */
  if(!SSLeay_add_ssl_algorithms())
```

[↑ Back to docs](openssl_c_docs.md)

### `Initiate`

```
  if(data) {
    if(ossl_seed(data)) /* Initiate the seed if not already done */
      return CURLE_FAILED_INIT; /* could not seed for some reason */
```

[↑ Back to docs](openssl_c_docs.md)

### `Insufficient`

```
  /* with OpenSSL 1.1.0+, a failed RAND_status is a showstopper */
  failf(data, "Insufficient randomness");
  return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](openssl_c_docs.md)

### `Intermediate`

```
        "ROOT",   /* Trusted Root Certification Authorities */
        "CA"      /* Intermediate Certification Authorities */
      };
```

[↑ Back to docs](openssl_c_docs.md)

### `Introduced`

```
 * X509_STORE between connections. The API is:
 * * `X509_STORE_up_ref`       -- Introduced: OpenSSL 1.1.0.
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Invalid`

```
  if(!rsp) {
    failf(data, "Invalid OCSP response");
    result = CURLE_SSL_INVALIDCERTSTATUS;
```

[↑ Back to docs](openssl_c_docs.md)

### `Issuer`

```
    X509_NAME_print_ex(mem, X509_get_issuer_name(x), 0, XN_FLAG_ONELINE);
    push_certinfo("Issuer", i);

```

[↑ Back to docs](openssl_c_docs.md)


## J

### `Jordan`

```

    /* This version was provided by Evan Jordan and is supposed to not
       leak memory as the previous version: */
```

[↑ Back to docs](openssl_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Key`

```
          i2a_ASN1_OBJECT(mem, pubkeyoid);
          push_certinfo("Public Key Algorithm", i);
        }
```

[↑ Back to docs](openssl_c_docs.md)


## L

### `L1037`

```
       https://stackoverflow.com/questions/9507184/
       https://github.com/d3x0r/SACK/blob/master/src/netlib/ssl_layer.c#L1037
       https://datat...
```

[↑ Back to docs](openssl_c_docs.md)

### `LIBRESSL_VERSION_NUMBER`

```
#if (OPENSSL_VERSION_NUMBER >= 0x10100000L) && /* OpenSSL 1.1.0+ */ \
    !(defined(LIBRESSL_VERSION_NUMBER) && \
      LIBRESSL_VERSION_NUMBER < 0x20...
```

[↑ Back to docs](openssl_c_docs.md)

### `LOAD_CERT_CTRL`

```
      if(data->state.engine) {
        const char *cmd_name = "LOAD_CERT_CTRL";
        struct {
```

[↑ Back to docs](openssl_c_docs.md)

### `LOW`

```

/* Uncomment the ALLOW_RENEG line to a real #define if you want to allow TLS
   renegotiations when built with BoringSSL. Renegotiating is non-compli...
```

[↑ Back to docs](openssl_c_docs.md)

### `Legacy`

```
{
  /* Legacy: CURLINFO_TLS_SESSION must return an SSL_CTX pointer. */
  struct ossl_ctx *octx = (struct ossl_ctx *)connssl->backend;
```

[↑ Back to docs](openssl_c_docs.md)

### `Let`

```

  /* Let's get nice error messages */
  SSL_load_error_strings();
```

[↑ Back to docs](openssl_c_docs.md)

### `LibreSSL`

```
 * BoringSSL: supported since d28f59c27bac (committed 2015-11-19)
 * LibreSSL: not supported. 3.5.0+ has a stub function that does nothing.
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openssl_c_docs.md)

### `Load`

```

        /* Load the certificate from the engine */
        if(!ENGINE_ctrl_cmd(data->state.engine, cmd_name,
```

[↑ Back to docs](openssl_c_docs.md)

### `Log`

```

  /* Log progress for interesting records only (like Handshake or Alert), skip
   * all raw record headers (content_type == SSL3_RT_HEADER or ssl_ver...
```

[↑ Back to docs](openssl_c_docs.md)


## M

### `MPROTO_OSSL_X509_KEY`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_OSSL_X509_KEY   "tls:ossl:x509:share"

```

[↑ Back to docs](openssl_c_docs.md)

### `MUST`

```

   If a subjectAltName extension of type dNSName is present, that MUST
   be used as the identity. Otherwise, the (most specific) Common Name
```

[↑ Back to docs](openssl_c_docs.md)

### `Make`

```

  /* Make funny stuff to get random input */
  result = ossl_seed(data);
```

[↑ Back to docs](openssl_c_docs.md)

### `Match`

```
/*
 * Match subjectAltName against the hostname.
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Matching`

```

   Matching is performed using the matching rules specified by
   [RFC2459]. If more than one identity of a given type is present in
```

[↑ Back to docs](openssl_c_docs.md)

### `Message`

```
    case SSL3_MT_MESSAGE_HASH:
      return "Message hash";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Microsoft`

```
       *
       * Note "In a Microsoft environment, a certificate might also have
       * EKU extended properties that specify valid uses for the
```

[↑ Back to docs](openssl_c_docs.md)


## N

### `NEVERTHELESS`

```
   * We check certificates to authenticate the server; otherwise we risk
   * man-in-the-middle attack; NEVERTHELESS, if we are told explicitly not to...
```

[↑ Back to docs](openssl_c_docs.md)

### `NID_commonName`

```
      int j;
      while((j = X509_NAME_get_index_by_NID(name, NID_commonName, i)) >= 0)
        i = j;
```

[↑ Back to docs](openssl_c_docs.md)

### `NID_subject_alt_name`

```
  /* get a "list" of alternative names */
  altnames = X509_get_ext_d2i(server_cert, NID_subject_alt_name, NULL, NULL);

```

[↑ Back to docs](openssl_c_docs.md)

### `NID_undef`

```
  else {
    int psigtype_nid = NID_undef;
    const char *negotiated_group_name = NULL;
```

[↑ Back to docs](openssl_c_docs.md)

### `NONE`

```
  switch(err) {
  case SSL_ERROR_NONE:
    return "SSL_ERROR_NONE";
```

[↑ Back to docs](openssl_c_docs.md)

### `NULL`

```
#include <openssl/core_names.h>
#define DECLARE_PKEY_PARAM_BIGNUM(name) BIGNUM *name = NULL
#define FREE_PKEY_PARAM_BIGNUM(name) BN_clear_free(name)
```

[↑ Back to docs](openssl_c_docs.md)

### `Name`

```
/*
 * Match subjectAltName against the hostname.
 */
```

[↑ Back to docs](openssl_c_docs.md)

### `Names`

```
   the certificate (e.g., more than one dNSName name, a match in any one
   of the set is considered acceptable.) Names may contain the wildcard
   ch...
```

[↑ Back to docs](openssl_c_docs.md)

### `Netscape`

```
     SSL_OP_NETSCAPE_REUSE_CIPHER_CHANGE_BUG option enabling allowed proper
     interoperability with web server Netscape Enterprise Server 2.0.1 whi...
```

[↑ Back to docs](openssl_c_docs.md)

### `Newer`

```
    /* Try building a chain using issuers in the trusted store first to avoid
       problems with server-sent legacy intermediates. Newer versions of...
```

[↑ Back to docs](openssl_c_docs.md)

### `Newsession`

```
    case SSL3_MT_NEWSESSION_TICKET:
      return "Newsession Ticket";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `Next`

```
    case SSL3_MT_NEXT_PROTO:
      return "Next protocol";
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `NotAfter`

```
      if(CompareFileTime(&pContext->pCertInfo->NotBefore, &now) > 0 ||
         CompareFileTime(&now, &pContext->pCertInfo->NotAfter) > 0)
        con...
```

[↑ Back to docs](openssl_c_docs.md)

### `NotBefore`

```
      GetSystemTimeAsFileTime(&now);
      if(CompareFileTime(&pContext->pCertInfo->NotBefore, &now) > 0 ||
         CompareFileTime(&now, &pContext->...
```

[↑ Back to docs](openssl_c_docs.md)

### `Note`

```
          /*
           * Note that sk_X509_pop() is used below to make sure the cert is
           * removed from the stack properly before getting p...
```

[↑ Back to docs](openssl_c_docs.md)

### `Now`

```
    if(check_privkey == TRUE) {
      /* Now we know that a key and cert have been set against
       * the SSL context */
```

[↑ Back to docs](openssl_c_docs.md)

### `Number`

```

    num = X509_get_serialNumber(x);
    if(num->type == V_ASN1_NEG_INTEGER)
```

[↑ Back to docs](openssl_c_docs.md)


## O

### `OBJ_nid2sn`

```
    negotiated_group_name =
      OBJ_nid2sn(SSL_get_negotiated_group(octx->ssl) & 0x0000FFFF);
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `OBJ_obj2txt`

```
    X509_ALGOR_get0(&paobj_cert, NULL, NULL, palg_cert);
    OBJ_obj2txt(cert_algorithm, sizeof(cert_algorithm), paobj_cert, 0);

```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP`

```
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_BASICRESP`

```
  OCSP_RESPONSE *rsp = NULL;
  OCSP_BASICRESP *br = NULL;
  X509_STORE     *st = NULL;
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_BASICRESP_free`

```
  if(br)
    OCSP_BASICRESP_free(br);
  OCSP_RESPONSE_free(rsp);
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_CERTID`

```
  X509 *cert;
  OCSP_CERTID *id = NULL;
  int cert_status, crl_reason;
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_CERTID_free`

```
                              &thisupd, &nextupd);
  OCSP_CERTID_free(id);
  if(ret != 1) {
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_REQUEST`

```
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_RESPONSE`

```
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_RESPONSE_STATUS_SUCCESSFUL`

```
  ocsp_status = OCSP_response_status(rsp);
  if(ocsp_status != OCSP_RESPONSE_STATUS_SUCCESSFUL) {
    failf(data, "Invalid OCSP response status: %s (%...
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_RESPONSE_free`

```
    OCSP_BASICRESP_free(br);
  OCSP_RESPONSE_free(rsp);

```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_basic_add1_cert`

```
      if(X509_check_issued(issuer, responder) == X509_V_OK) {
        if(!OCSP_basic_add1_cert(br, issuer)) {
          failf(data, "Could not add iss...
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_basic_verify`

```

  if(OCSP_basic_verify(br, ch, st, 0) <= 0) {
    failf(data, "OCSP response verification failed");
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_cert_status_str`

```
  infof(data, "SSL certificate status: %s (%d)",
        OCSP_cert_status_str(cert_status), cert_status);

```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_cert_to_id`

```
    if(X509_check_issued(issuer, cert) == X509_V_OK) {
      id = OCSP_cert_to_id(EVP_sha1(), cert, issuer);
      break;
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_check_validity`

```
  /* Validate the corresponding single OCSP response */
  if(!OCSP_check_validity(thisupd, nextupd, 300L, -1L)) {
    failf(data, "OCSP response has e...
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_crl_reason_str`

```
    failf(data, "SSL certificate revocation reason: %s (%d)",
          OCSP_crl_reason_str(crl_reason), crl_reason);
    goto end;
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_resp_find_status`

```
  /* Find the single OCSP response corresponding to the certificate ID */
  ret = OCSP_resp_find_status(br, id, &cert_status, &crl_reason, &rev,
     ...
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_response_get1_basic`

```

  br = OCSP_response_get1_basic(rsp);
  if(!br) {
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_response_status`

```

  ocsp_status = OCSP_response_status(rsp);
  if(ocsp_status != OCSP_RESPONSE_STATUS_SUCCESSFUL) {
```

[↑ Back to docs](openssl_c_docs.md)

### `OCSP_response_status_str`

```
    failf(data, "Invalid OCSP response status: %s (%d)",
          OCSP_response_status_str(ocsp_status), ocsp_status);
    result = CURLE_SSL_INVALID...
```

[↑ Back to docs](openssl_c_docs.md)

### `OID`

```
    PCCERT_CONTEXT pContext = NULL;
    /* The array of enhanced key usage OIDs will vary per certificate and
       is declared outside of the loop s...
```

[↑ Back to docs](openssl_c_docs.md)

### `OIDs`

```
    PCCERT_CONTEXT pContext = NULL;
    /* The array of enhanced key usage OIDs will vary per certificate and
       is declared outside of the loop s...
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_FIPS`

```
  return msnprintf(buffer, size, "%s/%lx.%lx.%lx%s"
#ifdef OPENSSL_FIPS
                   "-fips"
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_INIT_ENGINE_ALL_BUILTIN`

```
  const uint64_t flags =
#ifdef OPENSSL_INIT_ENGINE_ALL_BUILTIN
    /* not present in BoringSSL */
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_INIT_LOAD_CONFIG`

```
#else
    OPENSSL_INIT_LOAD_CONFIG |
#endif
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_INIT_NO_LOAD_CONFIG`

```
#ifdef CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
    OPENSSL_INIT_NO_LOAD_CONFIG |
#else
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_IS_AWSLC`

```
  #define HAVE_SSL_CTX_SET_CIPHERSUITES
  #if !defined(OPENSSL_IS_AWSLC)
    #define HAVE_SSL_CTX_SET_POST_HANDSHAKE_AUTH
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_IS_BORINGSSL`

```
#ifdef USE_ECH
# ifndef OPENSSL_IS_BORINGSSL
#  include <openssl/ech.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_COMP`

```
  OPENSSL_VERSION_NUMBER <= 0x10002FFFL && \
  !defined(OPENSSL_NO_COMP)
#define HAVE_SSL_COMP_FREE_COMPRESSION_METHODS 1
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_DEPRECATED_3_0`

```
#if !defined(OPENSSL_NO_RSA) && !defined(OPENSSL_IS_BORINGSSL) &&       \
  !defined(OPENSSL_NO_DEPRECATED_3_0)
    {
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_DSA`

```
#include <openssl/x509v3.h>
#ifndef OPENSSL_NO_DSA
#include <openssl/dsa.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_ENGINE`

```
#if (OPENSSL_VERSION_NUMBER >= 0x0090700fL) && /* 0.9.7 or later */     \
  !defined(OPENSSL_NO_ENGINE) && !defined(OPENSSL_NO_UI_CONSOLE)
#define USE...
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_OCSP`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090808fL) && !defined(OPENSSL_NO_OCSP)
#include <openssl/ocsp.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_RSA`

```

#if !defined(OPENSSL_NO_RSA) && !defined(OPENSSL_IS_BORINGSSL) &&       \
  !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_SHA256`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090800fL) && !defined(OPENSSL_NO_SHA256)
static CURLcode ossl_sha256sum(const unsigned char *tmp, /* input */
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_TLSEXT`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090808fL) && !defined(OPENSSL_NO_TLSEXT) && \
  !defined(OPENSSL_NO_OCSP)
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_NO_UI_CONSOLE`

```
#if (OPENSSL_VERSION_NUMBER >= 0x0090700fL) && /* 0.9.7 or later */     \
  !defined(OPENSSL_NO_ENGINE) && !defined(OPENSSL_NO_UI_CONSOLE)
#define USE...
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_VERSION`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090808fL) && !defined(OPENSSL_NO_OCSP)
#include <openssl/ocsp.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_VERSION_NUMBER`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090808fL) && !defined(OPENSSL_NO_OCSP)
#include <openssl/ocsp.h>
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_VERSION_STRING`

```
                   AWSLC_VERSION_NUMBER_STRING);
#elif defined(HAVE_OPENSSL_VERSION) && defined(OPENSSL_VERSION_STRING)
  return msnprintf(buffer, siz...
```

[↑ Back to docs](openssl_c_docs.md)

### `OPENSSL_free`

```
    if(peer_CN)
      OPENSSL_free(peer_CN);
  }
```

[↑ Back to docs](openssl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
