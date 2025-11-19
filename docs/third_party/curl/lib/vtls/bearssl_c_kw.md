# Keywords Index: bearssl.c

**Source:** `third_party/curl/lib/vtls/bearssl.c`
**Total Keywords:** 500

---


## A

### `AES`

```

  /* RFC 3268 TLS 1.0 AES */
  BR_TLS_RSA_WITH_AES_128_CBC_SHA,                         /* 0x002F */
```

[↑ Back to docs](bearssl_c_docs.md)

### `ALPN_ENTRIES_MAX`

```
  size_t anchors_len;
  const char *protocols[ALPN_ENTRIES_MAX];
  /* SSL client context is active */
```

[↑ Back to docs](bearssl_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bearssl_c_docs.md)

### `abort`

```
     * connection is done nonblocking and this loop would execute again. This
     * permits the owner of a multi handle to abort a connection attempt...
```

[↑ Back to docs](bearssl_c_docs.md)

### `active`

```
  const char *protocols[ALPN_ENTRIES_MAX];
  /* SSL client context is active */
  bool active;
```

[↑ Back to docs](bearssl_c_docs.md)

### `add`

```
        }
        /* add trust anchor */
        if(ca.anchors_len == SIZE_MAX / sizeof(ca.anchors[0])) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `address`

```
      failf(data, "BearSSL: "
            "host verification of IP address is not supported");
      return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](bearssl_c_docs.md)

### `adjust_pollset`

```

static void bearssl_adjust_pollset(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `again`

```
    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. This...
```

[↑ Back to docs](bearssl_c_docs.md)

### `allow`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `allowed`

```

    /* No duplicates allowed */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](bearssl_c_docs.md)

### `alpn`

```

  if(connssl->alpn) {
    struct alpn_proto_buf proto;
```

[↑ Back to docs](bearssl_c_docs.md)

### `alpn_proto_buf`

```
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
    size_t i;
```

[↑ Back to docs](bearssl_c_docs.md)

### `already`

```
  CURL_TRC_CF(data, cf, "connect_common(blocking=%d)", !nonblocking);
  /* check if the connection has already been established */
  if(ssl_connection...
```

[↑ Back to docs](bearssl_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `always`

```
     * before step2 has completed while ensuring that a client using select()
     * or epoll() will always have a valid fdset to wait on.
     */
```

[↑ Back to docs](bearssl_c_docs.md)

### `anchor`

```
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
  size_t anchors_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `anchors`

```
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
  size_t anchors_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `anchors_len`

```
  br_x509_trust_anchor *anchors;
  size_t anchors_len;
  const char *protocols[ALPN_ENTRIES_MAX];
```

[↑ Back to docs](bearssl_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)

### `app`

```

static void append_dn(void *ctx, const void *buf, size_t len)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `append`

```

static void append_dn(void *ctx, const void *buf, size_t len)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `append_dn`

```

static void append_dn(void *ctx, const void *buf, size_t len)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `applen`

```
  unsigned char *app;
  size_t applen;

```

[↑ Back to docs](bearssl_c_docs.md)

### `application`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)

### `array`

```
  br_x509_decoder_context xc;
  /* array of trust anchors loaded from CAfile */
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `associate_connection`

```
  bearssl_sha256sum,               /* sha256sum */
  NULL,                            /* associate_connection */
  NULL,                            /*...
```

[↑ Back to docs](bearssl_c_docs.md)

### `attempt`

```
     * connection is done nonblocking and this loop would execute again. This
     * permits the owner of a multi handle to abort a connection attempt...
```

[↑ Back to docs](bearssl_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)


## B

### `BIT`

```
  size_t pending_write;
  BIT(sent_shutdown);
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_ERR_OK`

```
      switch(err) {
      case BR_ERR_OK:
        /* TLS close notify */
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_ERR_X509_BAD_SERVER_NAME`

```
        return CURLE_PEER_FAILED_VERIFICATION;
      case BR_ERR_X509_BAD_SERVER_NAME:
        failf(data, "SSL: X.509 verification: "
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_ERR_X509_EXPIRED`

```
        return CURLE_OK;
      case BR_ERR_X509_EXPIRED:
        failf(data, "SSL: X.509 verification: "
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_ERR_X509_NOT_TRUSTED`

```
        return CURLE_PEER_FAILED_VERIFICATION;
      case BR_ERR_X509_NOT_TRUSTED:
        failf(data, "SSL: X.509 verification: "
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_KEYTYPE_EC`

```
          break;
        case BR_KEYTYPE_EC:
          ta_size += pkey->key.ec.qlen;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_KEYTYPE_KEYX`

```
    if(usages)
      *usages = BR_KEYTYPE_KEYX | BR_KEYTYPE_SIGN;
    return br_x509_decoder_get_pkey(&x509->decoder);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_KEYTYPE_RSA`

```
        switch(pkey->key_type) {
        case BR_KEYTYPE_RSA:
          ta_size += pkey->key.rsa.nlen + pkey->key.rsa.elen;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_KEYTYPE_SIGN`

```
    if(usages)
      *usages = BR_KEYTYPE_KEYX | BR_KEYTYPE_SIGN;
    return br_x509_decoder_get_pkey(&x509->decoder);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_PEM_BEGIN_OBJ`

```
        break;
      case BR_PEM_BEGIN_OBJ:
        name = br_pem_decoder_name(&pc);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_PEM_END_OBJ`

```
        break;
      case BR_PEM_END_OBJ:
        if(!ca.in_cert)
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_BUFSIZE_BIDI`

```
  struct x509_context x509;
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_CLOSED`

```
    state = br_ssl_engine_current_state(&backend->ctx.eng);
    if(state & BR_SSL_CLOSED) {
      err = br_ssl_engine_last_error(&backend->ctx.eng);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_RECVAPP`

```

  ret = bearssl_run_until(cf, data, BR_SSL_SENDAPP | BR_SSL_RECVAPP);
  if(ret == CURLE_AGAIN)
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_RECVREC`

```
    }
    else if(state & BR_SSL_RECVREC) {
      buf = br_ssl_engine_recvrec_buf(&backend->ctx.eng, &len);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_SENDAPP`

```

  ret = bearssl_run_until(cf, data, BR_SSL_SENDAPP | BR_SSL_RECVAPP);
  if(ret == CURLE_AGAIN)
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_SSL_SENDREC`

```

      if(state & BR_SSL_SENDREC) {
        Curl_pollset_set_out_only(data, ps, sock);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS10`

```
  case CURL_SSLVERSION_TLSv1_0:
    version_min = BR_TLS10;
    version_max = BR_TLS10;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS11`

```
  case CURL_SSLVERSION_TLSv1_1:
    version_min = BR_TLS11;
    version_max = BR_TLS11;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS12`

```
  case CURL_SSLVERSION_TLSv1_2:
    version_min = BR_TLS12;
    version_max = BR_TLS12;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA,                  /* 0xC005 */
  BR_TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA,                /* 0xC008 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA`

```
  BR_TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA,                /* 0xC008 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA,                 /* 0xC009 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256`

```
  /* RFC 5289 TLS 1.2 ECC HMAC SHA256/384 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,              /* 0xC023 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM`

```
     Supported since BearSSL 0.6 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM,                     /* 0xC0AC */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM,    ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM,                     /* 0xC0AD */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8,                   /* 0xC0AE */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`

```
  /* RFC 5289 TLS 1.2 GCM */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,              /* 0xC02B */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,    ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA,                 /* 0xC009 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,                 /* 0xC00A */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,              /* 0xC023 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384,              /* 0xC024 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM,                     /* 0xC0AC */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM,                     /* 0xC0AD */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM_8`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8,                   /* 0xC0AE */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM_8,                   /* 0xC0AF */
#endif
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,              /* 0xC02B */
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,              /* 0xC02C */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256`

```
  BR_TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,          /* 0xCCA8 */
  BR_TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256,        /* 0xCCA9 */
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA`

```
  BR_TLS_ECDH_RSA_WITH_AES_256_CBC_SHA,                    /* 0xC00F */
  BR_TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA,                  /* 0xC012 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA`

```
  BR_TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA,                  /* 0xC012 */
  BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,                   /* 0xC013 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA384,               /* 0xC026 */
  BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256,                /* 0xC027 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_256_GCM_SHA384,               /* 0xC02E */
  BR_TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,                /* 0xC02F */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA`

```
  BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,                   /* 0xC013 */
  BR_TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA,                   /* 0xC014 */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384`

```
  BR_TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256,                /* 0xC027 */
  BR_TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384,                /* 0xC028 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`

```
  BR_TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,                /* 0xC02F */
  BR_TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,                /* 0xC030 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256`

```
     Supported since BearSSL 0.2 */
  BR_TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,          /* 0xCCA8 */
  BR_TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY130...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA`

```
  /* RFC 4492 TLS 1.0 ECC */
  BR_TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA,                 /* 0xC003 */
  BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA,        ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA`

```
  BR_TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA,                 /* 0xC003 */
  BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA,                  /* 0xC004 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384,              /* 0xC024 */
  BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256,               /* 0xC025 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,              /* 0xC02C */
  BR_TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256,               /* 0xC02D */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA,                  /* 0xC004 */
  BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA,                  /* 0xC005 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA384`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256,               /* 0xC025 */
  BR_TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA384,               /* 0xC026 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_ECDSA_WITH_AES_256_GCM_SHA384`

```
  BR_TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256,               /* 0xC02D */
  BR_TLS_ECDH_ECDSA_WITH_AES_256_GCM_SHA384,               /* 0xC02E */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,                 /* 0xC00A */
  BR_TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA,                   /* 0xC00D */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA`

```
  BR_TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA,                   /* 0xC00D */
  BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA,                    /* 0xC00E */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256`

```
  BR_TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384,                /* 0xC028 */
  BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256,                 /* 0xC029 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256`

```
  BR_TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,                /* 0xC030 */
  BR_TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256,                 /* 0xC031 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_256_CBC_SHA`

```
  BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA,                    /* 0xC00E */
  BR_TLS_ECDH_RSA_WITH_AES_256_CBC_SHA,                    /* 0xC00F */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_256_CBC_SHA384`

```
  BR_TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256,                 /* 0xC029 */
  BR_TLS_ECDH_RSA_WITH_AES_256_CBC_SHA384,                 /* 0xC02A */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_ECDH_RSA_WITH_AES_256_GCM_SHA384`

```
  BR_TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256,                 /* 0xC031 */
  BR_TLS_ECDH_RSA_WITH_AES_256_GCM_SHA384,                 /* 0xC032 */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_3DES_EDE_CBC_SHA`

```
  /* RFC 2246 TLS 1.0 */
  BR_TLS_RSA_WITH_3DES_EDE_CBC_SHA,                        /* 0x000A */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_128_CBC_SHA`

```
  /* RFC 3268 TLS 1.0 AES */
  BR_TLS_RSA_WITH_AES_128_CBC_SHA,                         /* 0x002F */
  BR_TLS_RSA_WITH_AES_256_CBC_SHA,               ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_128_CBC_SHA256`

```
  /* RFC 5246 TLS 1.2 */
  BR_TLS_RSA_WITH_AES_128_CBC_SHA256,                      /* 0x003C */
  BR_TLS_RSA_WITH_AES_256_CBC_SHA256,                ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_128_CCM`

```

#ifdef BR_TLS_RSA_WITH_AES_128_CCM
  /* RFC 6655 TLS 1.2 CCM
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_128_CCM_8`

```
  BR_TLS_RSA_WITH_AES_256_CCM,                             /* 0xC09D */
  BR_TLS_RSA_WITH_AES_128_CCM_8,                           /* 0xC0A0 */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_128_GCM_SHA256`

```
  /* RFC 5288 TLS 1.2 AES GCM */
  BR_TLS_RSA_WITH_AES_128_GCM_SHA256,                      /* 0x009C */
  BR_TLS_RSA_WITH_AES_256_GCM_SHA384,        ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_256_CBC_SHA`

```
  BR_TLS_RSA_WITH_AES_128_CBC_SHA,                         /* 0x002F */
  BR_TLS_RSA_WITH_AES_256_CBC_SHA,                         /* 0x0035 */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_256_CBC_SHA256`

```
  BR_TLS_RSA_WITH_AES_128_CBC_SHA256,                      /* 0x003C */
  BR_TLS_RSA_WITH_AES_256_CBC_SHA256,                      /* 0x003D */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_256_CCM`

```
  BR_TLS_RSA_WITH_AES_128_CCM,                             /* 0xC09C */
  BR_TLS_RSA_WITH_AES_256_CCM,                             /* 0xC09D */
  BR_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_256_CCM_8`

```
  BR_TLS_RSA_WITH_AES_128_CCM_8,                           /* 0xC0A0 */
  BR_TLS_RSA_WITH_AES_256_CCM_8,                           /* 0xC0A1 */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_TLS_RSA_WITH_AES_256_GCM_SHA384`

```
  BR_TLS_RSA_WITH_AES_128_GCM_SHA256,                      /* 0x009C */
  BR_TLS_RSA_WITH_AES_256_GCM_SHA384,                      /* 0x009D */

```

[↑ Back to docs](bearssl_c_docs.md)

### `BR_X509_TA_CA`

```
        if(br_x509_decoder_isCA(&ca.xc))
          ta->flags |= BR_X509_TA_CA;
        pkey = br_x509_decoder_get_pkey(&ca.xc);
```

[↑ Back to docs](bearssl_c_docs.md)

### `BUFSIZ`

```
  struct x509_context x509;
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `BearSSL`

```
  /* RFC 6655 TLS 1.2 CCM
     Supported since BearSSL 0.6 */
  BR_TLS_RSA_WITH_AES_128_CCM,                             /* 0xC09C */
```

[↑ Back to docs](bearssl_c_docs.md)

### `backend`

```

struct bearssl_ssl_backend_data {
  br_ssl_client_context ctx;
```

[↑ Back to docs](bearssl_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl`

```

#include <bearssl.h>

```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_adjust_pollset`

```

static void bearssl_adjust_pollset(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_close`

```

static void bearssl_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect`

```

static CURLcode bearssl_connect_step1(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect_common`

```

static CURLcode bearssl_connect_common(struct Curl_cfilter *cf,
                                       struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect_nonblocking`

```

static CURLcode bearssl_connect_nonblocking(struct Curl_cfilter *cf,
                                            struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect_step1`

```

static CURLcode bearssl_connect_step1(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect_step2`

```

static CURLcode bearssl_connect_step2(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_connect_step3`

```

static CURLcode bearssl_connect_step3(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_data_pending`

```

static bool bearssl_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_get_internals`

```

static void *bearssl_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_random`

```

static CURLcode bearssl_random(struct Curl_easy *data UNUSED_PARAM,
                               unsigned char *entropy, size_t length)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_recv`

```

static ssize_t bearssl_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                            char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_run_until`

```

static CURLcode bearssl_run_until(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_send`

```

static ssize_t bearssl_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                            const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_session_free`

```

static void bearssl_session_free(void *sessionid, size_t idsize)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_set_selected_ciphers`

```

static CURLcode bearssl_set_selected_ciphers(struct Curl_easy *data,
                                             br_ssl_engine_context *ssl_eng,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_sha256sum`

```

static CURLcode bearssl_sha256sum(const unsigned char *input,
                                  size_t inputlen,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_shutdown`

```

static CURLcode bearssl_shutdown(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_ssl_backend_data`

```

struct bearssl_ssl_backend_data {
  br_ssl_client_context ctx;
```

[↑ Back to docs](bearssl_c_docs.md)

### `bearssl_version`

```

static size_t bearssl_version(char *buffer, size_t size)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `been`

```
  CURL_TRC_CF(data, cf, "connect_common(blocking=%d)", !nonblocking);
  /* check if the connection has already been established */
  if(ssl_connection...
```

[↑ Back to docs](bearssl_c_docs.md)

### `before`

```
     * permits the owner of a multi handle to abort a connection attempt
     * before step2 has completed while ensuring that a client using select()...
```

[↑ Back to docs](bearssl_c_docs.md)

### `blob`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `blocking`

```
                                       struct Curl_easy *data,
                                       bool nonblocking,
                              ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `bool`

```
  br_x509_decoder_context decoder;
  bool verifyhost;
  bool verifypeer;
```

[↑ Back to docs](bearssl_c_docs.md)

### `both`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_hmac_drbg_context`

```
{
  static br_hmac_drbg_context ctx;
  static bool seeded = FALSE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_hmac_drbg_generate`

```
  }
  br_hmac_drbg_generate(&ctx, entropy, length);

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_hmac_drbg_init`

```

    br_hmac_drbg_init(&ctx, &br_sha256_vtable, NULL, 0);
    seeder = br_prng_seeder_system(NULL);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_context`

```
  struct cafile_parser ca;
  br_pem_decoder_context pc;
  br_x509_trust_anchor *ta;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_event`

```

      switch(br_pem_decoder_event(&pc)) {
      case 0:
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_init`

```
  ca.anchors_len = 0;
  br_pem_decoder_init(&pc);
  br_pem_decoder_setdest(&pc, x509_push, &ca);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_name`

```
      case BR_PEM_BEGIN_OBJ:
        name = br_pem_decoder_name(&pc);
        if(strcmp(name, "CERTIFICATE") && strcmp(name, "X509 CERTIFICATE"))
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_push`

```
    while(n) {
      pushed = br_pem_decoder_push(&pc, p, n);
      if(ca.err)
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_pem_decoder_setdest`

```
  br_pem_decoder_init(&pc);
  br_pem_decoder_setdest(&pc, x509_push, &ca);
  do {
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_prng_seeder`

```
  if(!seeded) {
    br_prng_seeder seeder;

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_prng_seeder_system`

```
    br_hmac_drbg_init(&ctx, &br_sha256_vtable, NULL, 0);
    seeder = br_prng_seeder_system(NULL);
    if(!seeder || !seeder(&ctx.vtable))
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_sha256_context`

```
{
  br_sha256_context ctx;

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_sha256_init`

```

  br_sha256_init(&ctx);
  br_sha256_update(&ctx, input, inputlen);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_sha256_out`

```
  br_sha256_update(&ctx, input, inputlen);
  br_sha256_out(&ctx, sha256sum);
  return CURLE_OK;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_sha256_update`

```
  br_sha256_init(&ctx);
  br_sha256_update(&ctx, input, inputlen);
  br_sha256_out(&ctx, sha256sum);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_sha256_vtable`

```

    br_hmac_drbg_init(&ctx, &br_sha256_vtable, NULL, 0);
    seeder = br_prng_seeder_system(NULL);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_client_context`

```
struct bearssl_ssl_backend_data {
  br_ssl_client_context ctx;
  struct x509_context x509;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_client_init_full`

```
  /* initialize SSL context */
  br_ssl_client_init_full(&backend->ctx, &backend->x509.minimal,
                          backend->anchors, backend->a...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_client_reset`

```

  if(!br_ssl_client_reset(&backend->ctx, hostname, session_set))
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_close`

```
    (void)send_shutdown; /* unknown how to suppress our close notify */
    br_ssl_engine_close(&backend->ctx.eng);
    backend->sent_shutdown = TRUE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_context`

```
static CURLcode bearssl_set_selected_ciphers(struct Curl_easy *data,
                                             br_ssl_engine_context *ssl_eng,
    ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_current_state`

```
        (struct bearssl_ssl_backend_data *)connssl->backend;
      unsigned state = br_ssl_engine_current_state(&backend->ctx.eng);

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_flush`

```
    br_ssl_engine_sendapp_ack(&backend->ctx.eng, applen);
    br_ssl_engine_flush(&backend->ctx.eng, 0);
    backend->pending_write = applen;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_get_selected_protocol`

```

    proto = br_ssl_engine_get_selected_protocol(&backend->ctx.eng);
    Curl_alpn_set_negotiated(cf, data, (const unsigned char *)proto,
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_get_session_parameters`

```
    }
    br_ssl_engine_get_session_parameters(&backend->ctx.eng, &session);
    Curl_cipher_suite_get_str(session.cipher_suite, cipher_str,
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_get_version`

```
    /* Informational message */
    tver = br_ssl_engine_get_version(&backend->ctx.eng);
    if(tver == BR_TLS12)
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_last_error`

```
    if(state & BR_SSL_CLOSED) {
      err = br_ssl_engine_last_error(&backend->ctx.eng);
      switch(err) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_recvapp_ack`

```
  memcpy(buf, app, applen);
  br_ssl_engine_recvapp_ack(&backend->ctx.eng, applen);

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_recvapp_buf`

```
    return -1;
  app = br_ssl_engine_recvapp_buf(&backend->ctx.eng, &applen);
  if(!app)
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_recvrec_ack`

```
      }
      br_ssl_engine_recvrec_ack(&backend->ctx.eng, ret);
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_recvrec_buf`

```
    else if(state & BR_SSL_RECVREC) {
      buf = br_ssl_engine_recvrec_buf(&backend->ctx.eng, &len);
      ret = Curl_conn_cf_recv(cf->next, data, (c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_sendapp_ack`

```
    memcpy(app, buf, applen);
    br_ssl_engine_sendapp_ack(&backend->ctx.eng, applen);
    br_ssl_engine_flush(&backend->ctx.eng, 0);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_sendapp_buf`

```
      return -1;
    app = br_ssl_engine_sendapp_buf(&backend->ctx.eng, &applen);
    if(!app) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_sendrec_ack`

```
      }
      br_ssl_engine_sendrec_ack(&backend->ctx.eng, ret);
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_sendrec_buf`

```
    if(state & BR_SSL_SENDREC) {
      buf = br_ssl_engine_sendrec_buf(&backend->ctx.eng, &len);
      ret = Curl_conn_cf_send(cf->next, data, (char *...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_buffer`

```
  br_ssl_engine_set_versions(&backend->ctx.eng, version_min, version_max);
  br_ssl_engine_set_buffer(&backend->ctx.eng, backend->buf,
               ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_protocol_names`

```
    }
    br_ssl_engine_set_protocol_names(&backend->ctx.eng, backend->protocols,
                                     connssl->alpn->count);
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_session_parameters`

```
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer, &session, NULL)) {
      br_ssl_engine_set_session_parameters(&backend->ctx.eng, session);
   ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_suites`

```

  br_ssl_engine_set_suites(ssl_eng, selected, count);
  return CURLE_OK;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_versions`

```
                          backend->anchors, backend->anchors_len);
  br_ssl_engine_set_versions(&backend->ctx.eng, version_min, version_max);
  br_ssl...
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_engine_set_x509`

```
  backend->x509.verifyhost = verifyhost;
  br_ssl_engine_set_x509(&backend->ctx.eng, &backend->x509.vtable);

```

[↑ Back to docs](bearssl_c_docs.md)

### `br_ssl_session_parameters`

```
    (struct bearssl_ssl_backend_data *)connssl->backend;
  br_ssl_session_parameters session;
  char cipher_str[64];
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_class`

```
struct x509_context {
  const br_x509_class *vtable;
  br_x509_minimal_context minimal;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_decoder_context`

```
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
  bool verifyhost;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_decoder_get_pkey`

```
          ta->flags |= BR_X509_TA_CA;
        pkey = br_x509_decoder_get_pkey(&ca.xc);
        if(!pkey) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_decoder_init`

```
          break;
        br_x509_decoder_init(&ca.xc, append_dn, &ca);
        ca.in_cert = TRUE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_decoder_last_error`

```
        ca.in_cert = FALSE;
        if(br_x509_decoder_last_error(&ca.xc)) {
          ca.err = CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_decoder_push`

```
  if(ca->in_cert)
    br_x509_decoder_push(&ca->xc, buf, len);
}
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_minimal_context`

```
  const br_x509_class *vtable;
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_pkey`

```
  size_t new_anchors_len;
  br_x509_pkey *pkey;
  FILE *fp = 0;
```

[↑ Back to docs](bearssl_c_docs.md)

### `br_x509_trust_anchor`

```
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
  size_t anchors_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `break`

```
      if(n == 0)
        break;
      p = buf;
```

[↑ Back to docs](bearssl_c_docs.md)

### `buf`

```
  struct x509_context x509;
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `buffer`

```
  size_t anchors_len;
  /* buffer for DN data */
  unsigned char dn[1024];
```

[↑ Back to docs](bearssl_c_docs.md)


## C

### `CAFILE_SOURCE_BLOB`

```
#define CAFILE_SOURCE_PATH 1
#define CAFILE_SOURCE_BLOB 2
struct cafile_source {
```

[↑ Back to docs](bearssl_c_docs.md)

### `CAFILE_SOURCE_PATH`

```

#define CAFILE_SOURCE_PATH 1
#define CAFILE_SOURCE_BLOB 2
```

[↑ Back to docs](bearssl_c_docs.md)

### `CAfile`

```
  br_x509_decoder_context xc;
  /* array of trust anchors loaded from CAfile */
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CCM`

```

#ifdef BR_TLS_RSA_WITH_AES_128_CCM
  /* RFC 6655 TLS 1.2 CCM
```

[↑ Back to docs](bearssl_c_docs.md)

### `CERTIFICATE`

```
        name = br_pem_decoder_name(&pc);
        if(strcmp(name, "CERTIFICATE") && strcmp(name, "X509 CERTIFICATE"))
          break;
```

[↑ Back to docs](bearssl_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_AGAIN`

```
      if(ret <= 0) {
        if(result == CURLE_AGAIN)
          connssl->io_need |= CURL_SSL_IO_NEED_SEND;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(sizeof(ca->dn) - ca->dn_len < len) {
    ca->err = CURLE_FAILED_INIT;
    return;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_OK`

```

  if(ca->err != CURLE_OK || !ca->in_cert)
    return;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        if(ca.anchors_len == SIZE_MAX / sizeof(ca.anchors[0])) {
          ca.err = CURLE_OUT_OF_MEMORY;
          goto fail;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
            "host verification of IP address is not supported");
      return CURLE_PEER_FAILED_VERIFICATION;
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_READ_ERROR`

```
  if(fp && ferror(fp))
    ca.err = CURLE_READ_ERROR;
  else if(ca.in_cert)
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_RECV_ERROR`

```
        failf(data, "SSL: EOF without close notify");
        return CURLE_RECV_ERROR;
      }
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_SEND_ERROR`

```
      failf(data, "SSL: connection closed during write");
      *err = CURLE_SEND_ERROR;
      return -1;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
    if(!fp)
      return CURLE_SSL_CACERT_BADFILE;
  }
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_SSL_CIPHER`

```
    failf(data, "BearSSL: no supported cipher in list");
    return CURLE_SSL_CIPHER;
  }
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
    failf(data, "BearSSL does not support SSLv2");
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_SSLv3:
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLINFO`

```
static void *bearssl_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLOPT_SSLVERSION`

```
  default:
    failf(data, "BearSSL: unknown CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLSSLBACKEND_BEARSSL`

```
const struct Curl_ssl Curl_ssl_bearssl = {
  { CURLSSLBACKEND_BEARSSL, "bearssl" }, /* info */
  SSLSUPP_CAINFO_BLOB | SSLSUPP_SSL_CTX | SSLSUPP_HTTPS...
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SOCKET_BAD`

```
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
      struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
    break;
  case CURL_SSLVERSION_DEFAULT:
  case CURL_SSLVERSION_TLSv1:
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
  switch(conn_config->version) {
  case CURL_SSLVERSION_SSLv2:
    failf(data, "BearSSL does not support SSLv2");
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_SSLv3:
    failf(data, "BearSSL does not support SSLv3");
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_TLSv1_0:
    version_min = BR_TLS10;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_TLSv1_0:
    version_min = BR_TLS10;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
    break;
  case CURL_SSLVERSION_TLSv1_1:
    version_min = BR_TLS11;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
    break;
  case CURL_SSLVERSION_TLSv1_2:
    version_min = BR_TLS12;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```
     */
    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    ret = bearssl_connect_step2(cf, data);
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
        if(result == CURLE_AGAIN)
          connssl->io_need |= CURL_SSL_IO_NEED_RECV;
        return result;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
        if(result == CURLE_AGAIN)
          connssl->io_need |= CURL_SSL_IO_NEED_SEND;
        return result;
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_SSL_PEER_DNS`

```

  if(connssl->peer.type != CURL_SSL_PEER_DNS) {
    if(verifyhost) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `CURL_TRC_CF`

```
  DEBUGASSERT(backend);
  CURL_TRC_CF(data, cf, "connect_step1");

```

[↑ Back to docs](bearssl_c_docs.md)

### `CURLcode`

```
struct cafile_parser {
  CURLcode err;
  bool in_cert;
```

[↑ Back to docs](bearssl_c_docs.md)

### `ChaCha20`

```

  /* RFC 7905 TLS 1.2 ChaCha20-Poly1305
     Supported since BearSSL 0.2 */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Check`

```

    /* Check if cipher is supported */
    if(id) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_alpn_set_negotiated`

```
    proto = br_ssl_engine_get_selected_protocol(&backend->ctx.eng);
    Curl_alpn_set_negotiated(cf, data, (const unsigned char *)proto,
             ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_alpn_to_proto_str`

```
                                     connssl->alpn->count);
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_cfilter`

```

static CURLcode bearssl_connect_step1(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_cipher_suite_get_str`

```
    br_ssl_engine_get_session_parameters(&backend->ctx.eng, &session);
    Curl_cipher_suite_get_str(session.cipher_suite, cipher_str,
               ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_cipher_suite_walk_str`

```
  for(ptr = ciphers; ptr[0] != '\0' && count < NUM_OF_CIPHERS; ptr = end) {
    uint16_t id = Curl_cipher_suite_walk_str(&ptr, &end);

```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  if(!cf->connected) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_conn_cf_recv`

```
      buf = br_ssl_engine_recvrec_buf(&backend->ctx.eng, &len);
      ret = Curl_conn_cf_recv(cf->next, data, (char *)buf, len, &result);
      CURL_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_conn_cf_send`

```
      buf = br_ssl_engine_sendrec_buf(&backend->ctx.eng, &len);
      ret = Curl_conn_cf_send(cf->next, data, (char *)buf, len, &result);
      CURL_T...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_easy`

```

static CURLcode bearssl_set_selected_ciphers(struct Curl_easy *data,
                                             br_ssl_engine_context *ssl_eng,
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_cert_status_request`

```
  bearssl_random,                  /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  bearssl_connect,                 /* con...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_check_cxn`

```
  bearssl_version,                 /* version */
  Curl_none_check_cxn,             /* check_cxn */
  bearssl_shutdown,                /* shutdown */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_cleanup`

```
  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
  bearssl_version,                 /* version */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_close_all`

```
  bearssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /* false_start */
  bearssl_sha256sum,               /* sha25...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_init`

```

  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engin...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_pollset_set_in_only`

```
      else {
        Curl_pollset_set_in_only(data, ps, sock);
      }
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_pollset_set_out_only`

```
      if(state & BR_SSL_SENDREC) {
        Curl_pollset_set_out_only(data, ps, sock);
      }
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_safefree`

```
      free(backend->anchors[i].dn.data);
    Curl_safefree(backend->anchors);
  }
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_set_in_callback`

```
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
    ret = (*data->set.ssl.fsslctx)(data, &backend->ctx,
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_socket_check`

```
      CURL_TRC_CF(data, cf, "connect_common, check socket");
      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                        ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl`

```
    (struct bearssl_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_bearssl`

```

const struct Curl_ssl Curl_ssl_bearssl = {
  { CURLSSLBACKEND_BEARSSL, "bearssl" }, /* info */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
    (struct bearssl_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer, &session, NULL)) {
      br_ssl_engine_set_session_paramete...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_sessionid_lock`

```
    CURL_TRC_CF(data, cf, "connect_step1, check session cache");
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
    }
    Curl_ssl_sessionid_unlock(data);
  }
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_ssl_set_sessionid`

```
    Curl_ssl_sessionid_lock(data);
    ret = Curl_ssl_set_sessionid(cf, data, &connssl->peer, session, 0,
                                 bearssl_ses...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Curl_timeleft`

```
    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](bearssl_c_docs.md)

### `ca_info_blob`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `cache`

```

  if(ssl_config->primary.cache_session) {
    void *session;
```

[↑ Back to docs](bearssl_c_docs.md)

### `cache_session`

```

  if(ssl_config->primary.cache_session) {
    void *session;
```

[↑ Back to docs](bearssl_c_docs.md)

### `cafile`

```

struct cafile_parser {
  CURLcode err;
```

[↑ Back to docs](bearssl_c_docs.md)

### `cafile_parser`

```

struct cafile_parser {
  CURLcode err;
```

[↑ Back to docs](bearssl_c_docs.md)

### `cafile_source`

```
#define CAFILE_SOURCE_BLOB 2
struct cafile_source {
  int type;
```

[↑ Back to docs](bearssl_c_docs.md)

### `calculate`

```

        /* calculate space needed for trust anchor data */
        ta_size = ca.dn_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `callback`

```
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
    ret = (*data->set.ssl.fsslctx)(data, &backend->ctx,
```

[↑ Back to docs](bearssl_c_docs.md)

### `caller`

```

    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. Thi...
```

[↑ Back to docs](bearssl_c_docs.md)

### `case`

```
      switch(br_pem_decoder_event(&pc)) {
      case 0:
        break;
```

[↑ Back to docs](bearssl_c_docs.md)

### `cert`

```
  bool verifypeer;
  int cert_num;
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `cert_num`

```
  bool verifypeer;
  int cert_num;
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `cert_status_request`

```
  bearssl_random,                  /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  bearssl_connect,                 /* con...
```

[↑ Back to docs](bearssl_c_docs.md)

### `certificate`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `chain`

```

static void x509_start_chain(const br_x509_class **ctx,
                             const char *server_name)
```

[↑ Back to docs](bearssl_c_docs.md)

### `chance`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `char`

```
  struct x509_context x509;
  unsigned char buf[BR_SSL_BUFSIZE_BIDI];
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `check`

```

    CURL_TRC_CF(data, cf, "connect_step1, check session cache");
    Curl_ssl_sessionid_lock(data);
```

[↑ Back to docs](bearssl_c_docs.md)

### `check_cxn`

```
  bearssl_version,                 /* version */
  Curl_none_check_cxn,             /* check_cxn */
  bearssl_shutdown,                /* shutdown */
```

[↑ Back to docs](bearssl_c_docs.md)

### `cipher`

```
#include "bearssl.h"
#include "cipher_suite.h"
#include "urldata.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `cipher_list`

```

  if(conn_config->cipher_list) {
    /* Override the ciphers as specified. For the default cipher list see the
```

[↑ Back to docs](bearssl_c_docs.md)

### `cipher_str`

```
  br_ssl_session_parameters session;
  char cipher_str[64];
  char ver_str[16];
```

[↑ Back to docs](bearssl_c_docs.md)

### `cipher_suite`

```
#include "bearssl.h"
#include "cipher_suite.h"
#include "urldata.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `ciphers`

```

static CURLcode bearssl_set_selected_ciphers(struct Curl_easy *data,
                                             br_ssl_engine_context *ssl_eng,
```

[↑ Back to docs](bearssl_c_docs.md)

### `ciphertable`

```

static const uint16_t ciphertable[] = {
  /* RFC 2246 TLS 1.0 */
```

[↑ Back to docs](bearssl_c_docs.md)

### `cleanup`

```
  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
  bearssl_version,                 /* version */
```

[↑ Back to docs](bearssl_c_docs.md)

### `client`

```
struct bearssl_ssl_backend_data {
  br_ssl_client_context ctx;
  struct x509_context x509;
```

[↑ Back to docs](bearssl_c_docs.md)

### `close`

```
  if(fp)
    fclose(fp);
  if(ca.err == CURLE_OK) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `close_all`

```
  bearssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](bearssl_c_docs.md)

### `close_one`

```
  bearssl_get_internals,           /* get_internals */
  bearssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_...
```

[↑ Back to docs](bearssl_c_docs.md)

### `closed`

```
        if(connssl->state != ssl_connection_complete) {
          failf(data, "SSL: connection closed during handshake");
          return CURLE_SSL_C...
```

[↑ Back to docs](bearssl_c_docs.md)

### `code`

```
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
  bool verifyhost;
```

[↑ Back to docs](bearssl_c_docs.md)

### `completed`

```
     * permits the owner of a multi handle to abort a connection attempt
     * before step2 has completed while ensuring that a client using select()...
```

[↑ Back to docs](bearssl_c_docs.md)

### `conn_config`

```
    (struct bearssl_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect`

```
#include "vtls_int.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect_common`

```

static CURLcode bearssl_connect_common(struct Curl_cfilter *cf,
                                       struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect_nonblocking`

```

static CURLcode bearssl_connect_nonblocking(struct Curl_cfilter *cf,
                                            struct Curl_easy *data,
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect_step1`

```

static CURLcode bearssl_connect_step1(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect_step2`

```

static CURLcode bearssl_connect_step2(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `connect_step3`

```

static CURLcode bearssl_connect_step3(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `connected`

```
{
  if(!cf->connected) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
```

[↑ Back to docs](bearssl_c_docs.md)

### `connecting_state`

```

  connssl->connecting_state = ssl_connect_2;

```

[↑ Back to docs](bearssl_c_docs.md)

### `connection`

```
        /* TLS close notify */
        if(connssl->state != ssl_connection_complete) {
          failf(data, "SSL: connection closed during handshake"...
```

[↑ Back to docs](bearssl_c_docs.md)

### `connssl`

```
{
  struct ssl_connect_data *connssl = cf->ctx;
  struct bearssl_ssl_backend_data *backend =
```

[↑ Back to docs](bearssl_c_docs.md)

### `const`

```
struct x509_context {
  const br_x509_class *vtable;
  br_x509_minimal_context minimal;
```

[↑ Back to docs](bearssl_c_docs.md)

### `context`

```

struct x509_context {
  const br_x509_class *vtable;
```

[↑ Back to docs](bearssl_c_docs.md)

### `continue`

```
              (int) (end - ptr), ptr);
      continue;
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bearssl_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `could`

```
        failf(data, "SSL: X.509 verification: "
              "chain could not be linked to a trust anchor");
        return CURLE_PEER_FAILED_VERIFIC...
```

[↑ Back to docs](bearssl_c_docs.md)

### `count`

```
  uint16_t selected[NUM_OF_CIPHERS];
  size_t count = 0, i;
  const char *ptr, *end;
```

[↑ Back to docs](bearssl_c_docs.md)

### `ctx`

```
struct bearssl_ssl_backend_data {
  br_ssl_client_context ctx;
  struct x509_context x509;
```

[↑ Back to docs](bearssl_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `curl_blob`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const c...
```

[↑ Back to docs](bearssl_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `curl_printf`

```
#include "multiif.h"
#include "curl_printf.h"

```

[↑ Back to docs](bearssl_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](bearssl_c_docs.md)

### `curl_socket_t`

```
  if(!cf->connected) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
```

[↑ Back to docs](bearssl_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(source->type == CAFILE_SOURCE_PATH
              || source->type == CAFILE_SOURCE_BLOB);
```

[↑ Back to docs](bearssl_c_docs.md)

### `data`

```
#include "cipher_suite.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `data_pending`

```

static bool bearssl_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](bearssl_c_docs.md)

### `decode`

```
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
  bool verifyhost;
```

[↑ Back to docs](bearssl_c_docs.md)

### `decoder`

```
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
  bool verifyhost;
```

[↑ Back to docs](bearssl_c_docs.md)

### `decrypted`

```
  NULL,                            /* disassociate_connection */
  bearssl_recv,                    /* recv decrypted data */
  bearssl_send,         ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `default`

```
          break;
        default:
          ca.err = CURLE_FAILED_INIT;
```

[↑ Back to docs](bearssl_c_docs.md)

### `define`

```

#define CAFILE_SOURCE_PATH 1
#define CAFILE_SOURCE_BLOB 2
```

[↑ Back to docs](bearssl_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)

### `disassociate_connection`

```
  NULL,                            /* associate_connection */
  NULL,                            /* disassociate_connection */
  bearssl_recv,        ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bearssl_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bearssl_c_docs.md)

### `dn_len`

```
  unsigned char dn[1024];
  size_t dn_len;
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `documented`

```
      }
      /* X.509 errors are documented to have the range 32..63 */
      if(err >= 32 && err < 64)
```

[↑ Back to docs](bearssl_c_docs.md)

### `does`

```
  case CURL_SSLVERSION_SSLv2:
    failf(data, "BearSSL does not support SSLv2");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `done`

```

  connssl->connecting_state = ssl_connect_done;

```

[↑ Back to docs](bearssl_c_docs.md)

### `duplicate`

```

    /* No duplicates allowed */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](bearssl_c_docs.md)

### `duplicates`

```

    /* No duplicates allowed */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](bearssl_c_docs.md)

### `during`

```
        if(connssl->state != ssl_connection_complete) {
          failf(data, "SSL: connection closed during handshake");
          return CURLE_SSL_C...
```

[↑ Back to docs](bearssl_c_docs.md)


## E

### `ECC`

```

  /* RFC 4492 TLS 1.0 ECC */
  BR_TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA,                 /* 0xC003 */
```

[↑ Back to docs](bearssl_c_docs.md)

### `EOF`

```
      if(ret == 0) {
        failf(data, "SSL: EOF without close notify");
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `easy_pollset`

```
                                   struct Curl_easy *data,
                                   struct easy_pollset *ps)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `elen`

```
        case BR_KEYTYPE_RSA:
          ta_size += pkey->key.rsa.nlen + pkey->key.rsa.elen;
          break;
```

[↑ Back to docs](bearssl_c_docs.md)

### `else`

```
    }
    else if(source->type == CAFILE_SOURCE_BLOB) {
      n = source->len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `encrypt`

```
  bearssl_recv,                    /* recv decrypted data */
  bearssl_send,                    /* send data to encrypt */
};
```

[↑ Back to docs](bearssl_c_docs.md)

### `end`

```
#include "urldata.h"
#include "sendf.h"
#include "inet_pton.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `end_cert`

```

static void x509_end_cert(const br_x509_class **ctx)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `end_chain`

```

static unsigned x509_end_chain(const br_x509_class **ctx)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `endif`

```
  BR_TLS_ECDHE_ECDSA_WITH_AES_256_CCM_8,                   /* 0xC0AF */
#endif

```

[↑ Back to docs](bearssl_c_docs.md)

### `eng`

```

static void x509_start_cert(const br_x509_class **ctx, uint32_t length)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `engines_list`

```
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /...
```

[↑ Back to docs](bearssl_c_docs.md)

### `ensuring`

```
     * permits the owner of a multi handle to abort a connection attempt
     * before step2 has completed while ensuring that a client using select()...
```

[↑ Back to docs](bearssl_c_docs.md)

### `entries`

```
    for(i = 0; i < connssl->alpn->count; ++i) {
      backend->protocols[i] = connssl->alpn->entries[i];
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `entropy`

```
static CURLcode bearssl_random(struct Curl_easy *data UNUSED_PARAM,
                               unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `epoll`

```
     * before step2 has completed while ensuring that a client using select()
     * or epoll() will always have a valid fdset to wait on.
     */
```

[↑ Back to docs](bearssl_c_docs.md)

### `err`

```
struct cafile_parser {
  CURLcode err;
  bool in_cert;
```

[↑ Back to docs](bearssl_c_docs.md)

### `errno`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `error`

```
        ca.in_cert = FALSE;
        if(br_x509_decoder_last_error(&ca.xc)) {
          ca.err = CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `errors`

```
      }
      /* X.509 errors are documented to have the range 32..63 */
      if(err >= 32 && err < 64)
```

[↑ Back to docs](bearssl_c_docs.md)

### `established`

```
  CURL_TRC_CF(data, cf, "connect_common(blocking=%d)", !nonblocking);
  /* check if the connection has already been established */
  if(ssl_connection...
```

[↑ Back to docs](bearssl_c_docs.md)

### `execute`

```
    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. This...
```

[↑ Back to docs](bearssl_c_docs.md)

### `expected`

```
        failf(data, "SSL: X.509 verification: "
              "expected server name was not found in the chain");
        return CURLE_PEER_FAILED_VER...
```

[↑ Back to docs](bearssl_c_docs.md)

### `expecting`

```

    /* if ssl is expecting something, check if it is available. */
    if(connssl->io_need) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `expired`

```
        failf(data, "SSL: X.509 verification: "
              "certificate is expired or not yet valid");
        return CURLE_PEER_FAILED_VERIFICATIO...
```

[↑ Back to docs](bearssl_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bearssl_c_docs.md)


## F

### `FALSE`

```
  ca.err = CURLE_OK;
  ca.in_cert = FALSE;
  ca.anchors = NULL;
```

[↑ Back to docs](bearssl_c_docs.md)

### `FILE`

```

#define CAFILE_SOURCE_PATH 1
#define CAFILE_SOURCE_BLOB 2
```

[↑ Back to docs](bearssl_c_docs.md)

### `Failed`

```
    if(!connssl->peer.sni) {
      failf(data, "Failed to set SNI");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `For`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `Forney`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `fail`

```
      if(ca.err)
        goto fail;
      p += pushed;
```

[↑ Back to docs](bearssl_c_docs.md)

### `failed`

```

    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. Thi...
```

[↑ Back to docs](bearssl_c_docs.md)

### `failf`

```
  if(count == 0) {
    failf(data, "BearSSL: no supported cipher in list");
    return CURLE_SSL_CIPHER;
```

[↑ Back to docs](bearssl_c_docs.md)

### `false`

```
                                   data->set.ssl.fsslctxp);
    Curl_set_in_callback(data, false);
    if(ret) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `false_start`

```
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /* false_start */
  bearssl_sha256sum,               /* sha25...
```

[↑ Back to docs](bearssl_c_docs.md)

### `fatal`

```
      if(what < 0) {
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
```

[↑ Back to docs](bearssl_c_docs.md)

### `fclose`

```
  if(fp)
    fclose(fp);
  if(ca.err == CURLE_OK) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `fdset`

```
     * before step2 has completed while ensuring that a client using select()
     * or epoll() will always have a valid fdset to wait on.
     */
```

[↑ Back to docs](bearssl_c_docs.md)

### `ferror`

```
  } while(source->type != CAFILE_SOURCE_BLOB);
  if(fp && ferror(fp))
    ca.err = CURLE_READ_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `fill`

```

        /* fill in trust anchor DN and public key data */
        ta->dn.data = malloc(ta_size);
```

[↑ Back to docs](bearssl_c_docs.md)

### `first`

```
  if(!x509->verifypeer) {
    /* Only decode the first cert in the chain to obtain the public key */
    if(x509->cert_num == 0)
```

[↑ Back to docs](bearssl_c_docs.md)

### `flags`

```
        ta->dn.data = NULL;
        ta->flags = 0;
        if(br_x509_decoder_isCA(&ca.xc))
```

[↑ Back to docs](bearssl_c_docs.md)

### `flushed`

```
  bool active;
  /* size of pending write, yet to be flushed */
  size_t pending_write;
```

[↑ Back to docs](bearssl_c_docs.md)

### `fopen`

```
  if(source->type == CAFILE_SOURCE_PATH) {
    fp = fopen(source->data, "rb");
    if(!fp)
```

[↑ Back to docs](bearssl_c_docs.md)

### `for`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `found`

```
        failf(data, "SSL: X.509 verification: "
              "expected server name was not found in the chain");
        return CURLE_PEER_FAILED_VER...
```

[↑ Back to docs](bearssl_c_docs.md)

### `fread`

```
    if(source->type == CAFILE_SOURCE_PATH) {
      n = fread(buf, 1, sizeof(buf), fp);
      if(n == 0)
```

[↑ Back to docs](bearssl_c_docs.md)

### `free`

```
    for(i = 0; i < ca.anchors_len; ++i)
      free(ca.anchors[i].dn.data);
    free(ca.anchors);
```

[↑ Back to docs](bearssl_c_docs.md)

### `from`

```
  br_x509_decoder_context xc;
  /* array of trust anchors loaded from CAfile */
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `fsslctx`

```
  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
```

[↑ Back to docs](bearssl_c_docs.md)

### `fsslctxp`

```
    ret = (*data->set.ssl.fsslctx)(data, &backend->ctx,
                                   data->set.ssl.fsslctxp);
    Curl_set_in_callback(data, fal...
```

[↑ Back to docs](bearssl_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bearssl_c_docs.md)


## G

### `GCM`

```

  /* RFC 5288 TLS 1.2 AES GCM */
  BR_TLS_RSA_WITH_AES_128_GCM_SHA256,                      /* 0x009C */
```

[↑ Back to docs](bearssl_c_docs.md)

### `get_internals`

```

static void *bearssl_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
```

[↑ Back to docs](bearssl_c_docs.md)

### `get_pkey`

```
          ta->flags |= BR_X509_TA_CA;
        pkey = br_x509_decoder_get_pkey(&ca.xc);
        if(!pkey) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `give`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `goto`

```
      if(ca.err)
        goto fail;
      p += pushed;
```

[↑ Back to docs](bearssl_c_docs.md)


## H

### `HMAC`

```

  /* RFC 5289 TLS 1.2 ECC HMAC SHA256/384 */
  BR_TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,              /* 0xC023 */
```

[↑ Back to docs](bearssl_c_docs.md)

### `handle`

```
     * connection is done nonblocking and this loop would execute again. This
     * permits the owner of a multi handle to abort a connection attempt...
```

[↑ Back to docs](bearssl_c_docs.md)

### `handshake`

```
        if(connssl->state != ssl_connection_complete) {
          failf(data, "SSL: connection closed during handshake");
          return CURLE_SSL_C...
```

[↑ Back to docs](bearssl_c_docs.md)

### `has`

```
  CURL_TRC_CF(data, cf, "connect_common(blocking=%d)", !nonblocking);
  /* check if the connection has already been established */
  if(ssl_connection...
```

[↑ Back to docs](bearssl_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bearssl_c_docs.md)

### `host`

```
  br_x509_decoder_context decoder;
  bool verifyhost;
  bool verifypeer;
```

[↑ Back to docs](bearssl_c_docs.md)

### `hostname`

```
    (ca_info_blob ? NULL : conn_config->CAfile);
  const char *hostname = connssl->peer.hostname;
  const bool verifypeer = conn_config->verifypeer;
```

[↑ Back to docs](bearssl_c_docs.md)

### `how`

```
  if(!backend->sent_shutdown) {
    (void)send_shutdown; /* unknown how to suppress our close notify */
    br_ssl_engine_close(&backend->ctx.eng);
```

[↑ Back to docs](bearssl_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bearssl_c_docs.md)


## I

### `INT_MAX`

```

  if(source->type == CAFILE_SOURCE_BLOB && source->len > (size_t)INT_MAX)
    return CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](bearssl_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `Informational`

```
    connssl->connecting_state = ssl_connect_3;
    /* Informational message */
    tver = br_ssl_engine_get_version(&backend->ctx.eng);
```

[↑ Back to docs](bearssl_c_docs.md)

### `idsize`

```

static void bearssl_session_free(void *sessionid, size_t idsize)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `ifdef`

```

#ifdef USE_BEARSSL

```

[↑ Back to docs](bearssl_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `importing`

```
      if(ret != CURLE_OK) {
        failf(data, "error importing CA certificate blob");
        return ret;
```

[↑ Back to docs](bearssl_c_docs.md)

### `in_cert`

```
  CURLcode err;
  bool in_cert;
  br_x509_decoder_context xc;
```

[↑ Back to docs](bearssl_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](bearssl_c_docs.md)

### `inet_pton`

```
#include "sendf.h"
#include "inet_pton.h"
#include "vtls.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `info`

```
      if(ptr[0] != '\0')
        infof(data, "BearSSL: unknown cipher in list: \"%.*s\"",
              (int) (end - ptr), ptr);
```

[↑ Back to docs](bearssl_c_docs.md)

### `infof`

```
      if(ptr[0] != '\0')
        infof(data, "BearSSL: unknown cipher in list: \"%.*s\"",
              (int) (end - ptr), ptr);
```

[↑ Back to docs](bearssl_c_docs.md)

### `init`

```
  ca.anchors_len = 0;
  br_pem_decoder_init(&pc);
  br_pem_decoder_setdest(&pc, x509_push, &ca);
```

[↑ Back to docs](bearssl_c_docs.md)

### `initialize`

```

  /* initialize SSL context */
  br_ssl_client_init_full(&backend->ctx, &backend->x509.minimal,
```

[↑ Back to docs](bearssl_c_docs.md)

### `input`

```

static CURLcode bearssl_sha256sum(const unsigned char *input,
                                  size_t inputlen,
```

[↑ Back to docs](bearssl_c_docs.md)

### `inputlen`

```
static CURLcode bearssl_sha256sum(const unsigned char *input,
                                  size_t inputlen,
                                  uns...
```

[↑ Back to docs](bearssl_c_docs.md)

### `int`

```
#include "vtls.h"
#include "vtls_int.h"
#include "connect.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `interfere`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `io_need`

```
        if(result == CURLE_AGAIN)
          connssl->io_need |= CURL_SSL_IO_NEED_SEND;
        return result;
```

[↑ Back to docs](bearssl_c_docs.md)

### `its`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)


## J

### `just`

```
  if(!x509->verifypeer) {
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for ...
```

[↑ Back to docs](bearssl_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `key`

```
  size_t new_anchors_len;
  br_x509_pkey *pkey;
  FILE *fp = 0;
```

[↑ Back to docs](bearssl_c_docs.md)

### `key_type`

```
        ta_size = ca.dn_len;
        switch(pkey->key_type) {
        case BR_KEYTYPE_RSA:
```

[↑ Back to docs](bearssl_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `left`

```
  while(ssl_connect_2 == connssl->connecting_state) {
    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);
```

[↑ Back to docs](bearssl_c_docs.md)

### `len`

```
  br_x509_trust_anchor *anchors;
  size_t anchors_len;
  const char *protocols[ALPN_ENTRIES_MAX];
```

[↑ Back to docs](bearssl_c_docs.md)

### `length`

```

static void x509_start_cert(const br_x509_class **ctx, uint32_t length)
{
```

[↑ Back to docs](bearssl_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)

### `linked`

```
        failf(data, "SSL: X.509 verification: "
              "chain could not be linked to a trust anchor");
        return CURLE_PEER_FAILED_VERIFIC...
```

[↑ Back to docs](bearssl_c_docs.md)

### `list`

```
      if(ptr[0] != '\0')
        infof(data, "BearSSL: unknown cipher in list: \"%.*s\"",
              (int) (end - ptr), ptr);
```

[↑ Back to docs](bearssl_c_docs.md)

### `load`

```
  br_x509_decoder_context xc;
  /* array of trust anchors loaded from CAfile */
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `load_cafile`

```

static CURLcode load_cafile(struct cafile_source *source,
                            br_x509_trust_anchor **anchors,
```

[↑ Back to docs](bearssl_c_docs.md)

### `loaded`

```
  br_x509_decoder_context xc;
  /* array of trust anchors loaded from CAfile */
  br_x509_trust_anchor *anchors;
```

[↑ Back to docs](bearssl_c_docs.md)

### `locations`

```
      if(ret != CURLE_OK) {
        failf(data, "error setting certificate verify locations."
              " CAfile: %s", ssl_cafile);
```

[↑ Back to docs](bearssl_c_docs.md)

### `loop`

```
    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. This...
```

[↑ Back to docs](bearssl_c_docs.md)


## M

### `Michael`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `machine`

```

  /* Reset our connect state machine */
  connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](bearssl_c_docs.md)

### `malloc`

```
        /* fill in trust anchor DN and public key data */
        ta->dn.data = malloc(ta_size);
        if(!ta->dn.data) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)

### `memcpy`

```
  }
  memcpy(ca->dn + ca->dn_len, buf, len);
  ca->dn_len += len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](bearssl_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)

### `message`

```
    connssl->connecting_state = ssl_connect_3;
    /* Informational message */
    tver = br_ssl_engine_get_version(&backend->ctx.eng);
```

[↑ Back to docs](bearssl_c_docs.md)

### `mforney`

```
 *
 * Copyright (C) Michael Forney, <mforney@mforney.org>
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `minimal`

```
  const br_x509_class *vtable;
  br_x509_minimal_context minimal;
  br_x509_decoder_context decoder;
```

[↑ Back to docs](bearssl_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)

### `msnprintf`

```
    else {
      msnprintf(ver_str, sizeof(ver_str), "TLS 0x%04x", tver);
    }
```

[↑ Back to docs](bearssl_c_docs.md)

### `multi`

```
#include "select.h"
#include "multiif.h"
#include "curl_printf.h"
```

[↑ Back to docs](bearssl_c_docs.md)

### `multiif`

```
#include "select.h"
#include "multiif.h"
#include "curl_printf.h"
```

[↑ Back to docs](bearssl_c_docs.md)


## N

### `NULL`

```
  unsigned char buf[BUFSIZ];
  const unsigned char *p = NULL;
  const char *name;
```

[↑ Back to docs](bearssl_c_docs.md)

### `NUM_OF_CIPHERS`

```

#define NUM_OF_CIPHERS (sizeof(ciphertable) / sizeof(ciphertable[0]))

```

[↑ Back to docs](bearssl_c_docs.md)

### `Nothing`

```
  if(!x509->verifypeer) {
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `name`

```
  const unsigned char *p = NULL;
  const char *name;
  size_t n = 0, i, pushed;
```

[↑ Back to docs](bearssl_c_docs.md)

### `need`

```

        /* calculate space needed for trust anchor data */
        ta_size = ca.dn_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `needed`

```

        /* calculate space needed for trust anchor data */
        ta_size = ca.dn_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `new_anchors`

```
  size_t ta_size;
  br_x509_trust_anchor *new_anchors;
  size_t new_anchors_len;
```

[↑ Back to docs](bearssl_c_docs.md)

### `new_anchors_len`

```
  br_x509_trust_anchor *new_anchors;
  size_t new_anchors_len;
  br_x509_pkey *pkey;
```

[↑ Back to docs](bearssl_c_docs.md)

### `next`

```
  if(!cf->connected) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
```

[↑ Back to docs](bearssl_c_docs.md)

### `nlen`

```
        case BR_KEYTYPE_RSA:
          ta_size += pkey->key.rsa.nlen + pkey->key.rsa.elen;
          break;
```

[↑ Back to docs](bearssl_c_docs.md)

### `nonblocking`

```
                                       struct Curl_easy *data,
                                       bool nonblocking,
                              ...
```

[↑ Back to docs](bearssl_c_docs.md)


## O

### `Only`

```
  if(!x509->verifypeer) {
    /* Only decode the first cert in the chain to obtain the public key */
    if(x509->cert_num == 0)
```

[↑ Back to docs](bearssl_c_docs.md)

### `Override`

```
  if(conn_config->cipher_list) {
    /* Override the ciphers as specified. For the default cipher list see the
       BearSSL source code of br_ssl_cl...
```

[↑ Back to docs](bearssl_c_docs.md)


## P

### `Poly1305`

```

  /* RFC 7905 TLS 1.2 ChaCha20-Poly1305
     Supported since BearSSL 0.2 */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](bearssl_c_docs.md)


## R

### `RFC`

```
static const uint16_t ciphertable[] = {
  /* RFC 2246 TLS 1.0 */
  BR_TLS_RSA_WITH_3DES_EDE_CBC_SHA,                        /* 0x000A */
```

[↑ Back to docs](bearssl_c_docs.md)

### `Reset`

```

  /* Reset our connect state machine */
  connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](bearssl_c_docs.md)

### `Run`

```

    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. Thi...
```

[↑ Back to docs](bearssl_c_docs.md)


## S

### `SHA256`

```
  /* RFC 5246 TLS 1.2 */
  BR_TLS_RSA_WITH_AES_128_CBC_SHA256,                      /* 0x003C */
  BR_TLS_RSA_WITH_AES_256_CBC_SHA256,                ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `SIZE_MAX`

```
        /* add trust anchor */
        if(ca.anchors_len == SIZE_MAX / sizeof(ca.anchors[0])) {
          ca.err = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](bearssl_c_docs.md)

### `SNI`

```
    if(!connssl->peer.sni) {
      failf(data, "Failed to set SNI");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](bearssl_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bearssl_c_docs.md)

### `SSL`

```

#ifdef USE_BEARSSL

```

[↑ Back to docs](bearssl_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
  { CURLSSLBACKEND_BEARSSL, "bearssl" }, /* info */
  SSLSUPP_CAINFO_BLOB | SSLSUPP_SSL_CTX | SSLSUPP_HTTPS_PROXY,
  sizeof(struct bearssl_ssl_backend...
```

[↑ Back to docs](bearssl_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  { CURLSSLBACKEND_BEARSSL, "bearssl" }, /* info */
  SSLSUPP_CAINFO_BLOB | SSLSUPP_SSL_CTX | SSLSUPP_HTTPS_PROXY,
  sizeof(struct bearssl_ssl_backend...
```

[↑ Back to docs](bearssl_c_docs.md)

### `SSLSUPP_SSL_CTX`

```
  { CURLSSLBACKEND_BEARSSL, "bearssl" }, /* info */
  SSLSUPP_CAINFO_BLOB | SSLSUPP_SSL_CTX | SSLSUPP_HTTPS_PROXY,
  sizeof(struct bearssl_ssl_backend...
```

[↑ Back to docs](bearssl_c_docs.md)

### `SSLv2`

```
  switch(conn_config->version) {
  case CURL_SSLVERSION_SSLv2:
    failf(data, "BearSSL does not support SSLv2");
```

[↑ Back to docs](bearssl_c_docs.md)

### `SSLv3`

```
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_SSLv3:
    failf(data, "BearSSL does not support SSLv3");
```

[↑ Back to docs](bearssl_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bearssl_c_docs.md)

### `Supported`

```
  /* RFC 6655 TLS 1.2 CCM
     Supported since BearSSL 0.6 */
  BR_TLS_RSA_WITH_AES_128_CCM,                             /* 0xC09C */
```

[↑ Back to docs](bearssl_c_docs.md)


## T

### `TLS`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `TLS_ECDHE_`

```
       first certificate and allow its usage for both TLS_RSA_* and
       TLS_ECDHE_* */
    if(usages)
```

[↑ Back to docs](bearssl_c_docs.md)

### `TLS_RSA_`

```
    /* Nothing in the chain is verified, just return the public key of the
       first certificate and allow its usage for both TLS_RSA_* and
       ...
```

[↑ Back to docs](bearssl_c_docs.md)

### `TLSv1`

```
    return CURLE_SSL_CONNECT_ERROR;
  case CURL_SSLVERSION_TLSv1_0:
    version_min = BR_TLS10;
```

[↑ Back to docs](bearssl_c_docs.md)

### `TRUE`

```
        br_x509_decoder_init(&ca.xc, append_dn, &ca);
        ca.in_cert = TRUE;
        ca.dn_len = 0;
```

[↑ Back to docs](bearssl_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bearssl_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bearssl_c_docs.md)


## U

### `UNUSED_PARAM`

```

static CURLcode bearssl_random(struct Curl_easy *data UNUSED_PARAM,
                               unsigned char *entropy, size_t length)
```

[↑ Back to docs](bearssl_c_docs.md)

### `USE_BEARSSL`

```

#ifdef USE_BEARSSL

```

[↑ Back to docs](bearssl_c_docs.md)


## V

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](bearssl_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bearssl_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bearssl_c_docs.md)


## X

### `X509`

```
        name = br_pem_decoder_name(&pc);
        if(strcmp(name, "CERTIFICATE") && strcmp(name, "X509 CERTIFICATE"))
          break;
```

[↑ Back to docs](bearssl_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bearssl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
