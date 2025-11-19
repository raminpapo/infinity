# Keywords Index: ldap.c

**Source:** `third_party/curl/lib/ldap.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ldap_c_docs.md)

### `All`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)

### `Allocate`

```

    /* Allocate our array (+1 for the NULL entry) */
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `already`

```
 *
 * <hostname> already known from 'conn->host.name'.
 * <port>     already known from 'conn->remote_port'.
```

[↑ Back to docs](ldap_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `always`

```
  Curl_xfer_setup_nop(data);
  connclose(conn, "LDAP connection always disable reuse");

```

[↑ Back to docs](ldap_c_docs.md)

### `ancient`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `ansi`

```
#if defined(USE_WIN32_LDAP) && defined(ldap_err2string)
/* Use ansi error strings in UNICODE builds */
#undef ldap_err2string
```

[↑ Back to docs](ldap_c_docs.md)

### `anything`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `anyway`

```
  {
    /* required anyway if one of upper preprocessor definitions enabled */
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `apart`

```
/*
 * Break apart the pieces of an LDAP URL.
 * Syntax:
```

[↑ Back to docs](ldap_c_docs.md)

### `aptr`

```

  if(data->state.aptr.user) {
    user = conn->user;
```

[↑ Back to docs](ldap_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `args`

```
  static int do_trace = -1;
  va_list args;

```

[↑ Back to docs](ldap_c_docs.md)

### `array`

```

    /* Split the string into an array of attributes */
    if(!split_str(p, &attributes, &count)) {
```

[↑ Back to docs](ldap_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,           ...
```

[↑ Back to docs](ldap_c_docs.md)

### `attr`

```
  TCHAR  *lud_dn;
  TCHAR **lud_attrs;
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `attr_len`

```
      BerValue **vals;
      size_t attr_len;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `attribute`

```
#if defined(USE_WIN32_LDAP)
    TCHAR *attribute;
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `attributes`

```

    /* Get the attributes and write them to the client */
    for(attribute = ldap_first_attribute(server, entryIterator, &ber);
```

[↑ Back to docs](ldap_c_docs.md)

### `authflags`

```
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned long authflags)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)


## B

### `BASE64`

```
    if(conn->ssl_config.verifypeer) {
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
```

[↑ Back to docs](ldap_c_docs.md)

### `Bad`

```
  if(rc) {
    failf(data, "Bad LDAP URL: %s", ldap_err2string((curl_ldap_num_t)rc));
    result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](ldap_c_docs.md)

### `BerElement`

```
      entryIterator = ldap_next_entry(server, entryIterator), num++) {
    BerElement *ber = NULL;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `BerValue`

```
        attribute = ldap_next_attribute(server, entryIterator, ber)) {
      BerValue **vals;
      size_t attr_len;
```

[↑ Back to docs](ldap_c_docs.md)

### `Binary`

```
             (strcmp(";binary", attr + (attr_len - 7)) == 0)) {
            /* Binary attribute, encode to base64. */
            result = Curl_base64...
```

[↑ Back to docs](ldap_c_docs.md)

### `BoringSSL`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](ldap_c_docs.md)

### `Break`

```
/*
 * Break apart the pieces of an LDAP URL.
 * Syntax:
```

[↑ Back to docs](ldap_c_docs.md)

### `base`

```
#include "curl_multibyte.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `base64`

```
#include "curl_multibyte.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `base_dn`

```
 * Syntax:
 *   ldap://<hostname>:<port>/<base_dn>?<attributes>?<scope>?<filter>?<ext>
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ldap_c_docs.md)

### `before`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `ber`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `ber_free`

```
        if(ber)
          ber_free(ber, 0);

```

[↑ Back to docs](ldap_c_docs.md)

### `binary`

```
          if((attr_len > 7) &&
             (strcmp(";binary", attr + (attr_len - 7)) == 0)) {
            /* Binary attribute, encode to base64. */
```

[↑ Back to docs](ldap_c_docs.md)

### `bind`

```
#if defined(USE_WINDOWS_SSPI)
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned...
```

[↑ Back to docs](ldap_c_docs.md)

### `bool`

```

static CURLcode ldap_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](ldap_c_docs.md)

### `builds`

```
#if defined(USE_WIN32_LDAP) && defined(ldap_err2string)
/* Use ansi error strings in UNICODE builds */
#undef ldap_err2string
```

[↑ Back to docs](ldap_c_docs.md)

### `built`

```
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 *...
```

[↑ Back to docs](ldap_c_docs.md)

### `bv_len`

```
            /* Binary attribute, encode to base64. */
            result = Curl_base64_encode(vals[i]->bv_val, vals[i]->bv_len,
                      ...
```

[↑ Back to docs](ldap_c_docs.md)

### `bv_val`

```
            /* Binary attribute, encode to base64. */
            result = Curl_base64_encode(vals[i]->bv_val, vals[i]->bv_len,
                      ...
```

[↑ Back to docs](ldap_c_docs.md)


## C

### `CAfile`

```
    int ldap_option;
    char *ldap_ca = conn->ssl_config.CAfile;
#if defined(CURL_HAS_NOVELL_LDAPSDK)
```

[↑ Back to docs](ldap_c_docs.md)

### `CLIENTWRITE_BODY`

```

      result = Curl_client_write(data, CLIENTWRITE_BODY, (char *)"DN: ", 4);
      if(result) {
```

[↑ Back to docs](ldap_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLAUTH_BASIC`

```

  if(user && passwd && (data->set.httpauth & CURLAUTH_BASIC)) {
    inuser = curlx_convert_UTF8_to_tchar((char *) user);
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLAUTH_DIGEST`

```
#if !defined(CURL_DISABLE_DIGEST_AUTH)
  if(authflags & CURLAUTH_DIGEST) {
    method = LDAP_AUTH_DIGEST;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLAUTH_NEGOTIATE`

```
#if defined(USE_SPNEGO)
  if(authflags & CURLAUTH_NEGOTIATE) {
    method = LDAP_AUTH_NEGOTIATE;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLAUTH_NTLM`

```
#if defined(USE_NTLM)
  if(authflags & CURLAUTH_NTLM) {
    method = LDAP_AUTH_NTLM;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
            conn->host.dispname, conn->primary.remote_port);
      result = CURLE_COULDNT_CONNECT;
      goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_LDAP_CANNOT_BIND`

```
#endif
    result = CURLE_LDAP_CANNOT_BIND;
    goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_LDAP_SEARCH_FAILED`

```
    failf(data, "LDAP remote: %s", ldap_err2string((curl_ldap_num_t)rc));
    result = CURLE_LDAP_SEARCH_FAILED;
    goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    failf(data, "LDAP local: explicit TLS not supported");
    result = CURLE_NOT_BUILT_IN;
    goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  int rc = 0;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!host) {
    result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
      failf(data, "LDAP local: ldapssl_client_init %s", ldap_err2string(rc));
      result = CURLE_SSL_CERTPROBLEM;
      goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    failf(data, "Bad LDAP URL: %s", ldap_err2string((curl_ldap_num_t)rc));
    result = CURLE_URL_MALFORMAT;
    goto quit;
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLPROTO_LDAP`

```
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,                       /* protocol */
  CURLPROTO_LDAP,                       /...
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLPROTO_LDAPS`

```
  PORT_LDAPS,                           /* defport */
  CURLPROTO_LDAPS,                      /* protocol */
  CURLPROTO_LDAP,                       /...
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLUSESSL_TRY`

```
  }
  else if(data->set.use_ssl > CURLUSESSL_TRY) {
    failf(data, "LDAP local: explicit TLS not supported");
```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#endif
#if !defined(CURL_DISABLE_DIGEST_AUTH)
  if(authflags & CURLAUTH_DIGEST) {
```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_DISABLE_LDAP`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_HAS_NOVELL_LDAPSDK`

```
    char *ldap_ca = conn->ssl_config.CAfile;
#if defined(CURL_HAS_NOVELL_LDAPSDK)
    rc = ldapssl_client_init(NULL, NULL);
```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_LDAP_USE_SSL`

```
#endif
#endif /* CURL_LDAP_USE_SSL */
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_PRINTF`

```

  static void _ldap_trace(const char *fmt, ...) CURL_PRINTF(1, 2);
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `CURL_TRACE`

```
  if(do_trace == -1) {
    const char *env = getenv("CURL_TRACE");
    do_trace = (env && strtol(env, NULL, 10) > 0);
```

[↑ Back to docs](ldap_c_docs.md)

### `CURLcode`

```

static CURLcode ldap_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](ldap_c_docs.md)

### `Cannot`

```
    if(!server) {
      failf(data, "LDAP local: Cannot connect to %s:%u",
            conn->host.dispname, conn->primary.remote_port);
```

[↑ Back to docs](ldap_c_docs.md)

### `Convert`

```
#if defined(USE_WIN32_LDAP)
    /* Convert the unescaped string to a tchar */
    ludp->lud_dn = curlx_convert_UTF8_to_tchar(unescaped);
```

[↑ Back to docs](ldap_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_base64_encode`

```
            /* Binary attribute, encode to base64. */
            result = Curl_base64_encode(vals[i]->bv_val, vals[i]->bv_len,
                      ...
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_client_write`

```

      result = Curl_client_write(data, CLIENTWRITE_BODY, (char *)"DN: ", 4);
      if(result) {
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_create_sspi_identity`

```
  if(method && user && passwd) {
    CURLcode res = Curl_create_sspi_identity(user, passwd, &cred);
    rc = (int)res;
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_easy`

```

static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_ldap = {
  "ldap",                               /* scheme */
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_handler_ldap`

```

const struct Curl_handler Curl_handler_ldap = {
  "ldap",                               /* scheme */
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_handler_ldaps`

```

const struct Curl_handler Curl_handler_ldaps = {
  "ldaps",                              /* scheme */
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_nop_stmt`

```
#else
  #define LDAP_TRACE(x)   Curl_nop_stmt
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```

  Curl_pgrsSetDownloadCounter(data, 0);
  rc = (int)ldap_search_s(server, ludp->lud_dn,
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_sspi_free_identity`

```
      rc = (int)ldap_bind_s(server, NULL, (TCHAR *)&cred, method);
      Curl_sspi_free_identity(&cred);
    }
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_urldecode`

```
    /* Unescape the DN */
    result = Curl_urldecode(dn, 0, &unescaped, NULL, REJECT_ZERO);
    if(result) {
```

[↑ Back to docs](ldap_c_docs.md)

### `Curl_xfer_setup_nop`

```
  /* no data to transfer */
  Curl_xfer_setup_nop(data);
  connclose(conn, "LDAP connection always disable reuse");
```

[↑ Back to docs](ldap_c_docs.md)

### `calloc`

```

  res = calloc(items, sizeof(char *));
  if(!res)
```

[↑ Back to docs](ldap_c_docs.md)

### `can`

```
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can only be used in code...
```

[↑ Back to docs](ldap_c_docs.md)

### `cast`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'void *' of greater size */
#undef LDAP_OPT_ON
```

[↑ Back to docs](ldap_c_docs.md)

### `cert`

```
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
      if((data->set.ssl.cert_type) &&
```

[↑ Back to docs](ldap_c_docs.md)

### `cert_type`

```
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
      if((data->set.ssl.cert_type) &&
```

[↑ Back to docs](ldap_c_docs.md)

### `char`

```
struct ldap_urldesc {
  char   *lud_host;
  int     lud_port;
```

[↑ Back to docs](ldap_c_docs.md)

### `check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](ldap_c_docs.md)

### `cleartext`

```
  infof(data, "LDAP local: trying to establish %s connection",
        ldap_ssl ? "encrypted" : "cleartext");

```

[↑ Back to docs](ldap_c_docs.md)

### `client`

```
#if defined(CURL_HAS_NOVELL_LDAPSDK)
    rc = ldapssl_client_init(NULL, NULL);
    if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `code`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `come`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `commas`

```
/*
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
```

[↑ Back to docs](ldap_c_docs.md)

### `compilation`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `compiled`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `configure`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `conflicting`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](ldap_c_docs.md)

### `conn`

```
#include "curl_base64.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](ldap_c_docs.md)

### `connclose`

```
  Curl_xfer_setup_nop(data);
  connclose(conn, "LDAP connection always disable reuse");

```

[↑ Back to docs](ldap_c_docs.md)

### `connect`

```
#include "curl_base64.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](ldap_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](ldap_c_docs.md)

### `connectdata`

```
static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
                            LDAPURLDes...
```

[↑ Back to docs](ldap_c_docs.md)

### `connecting`

```
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](ldap_c_docs.md)

### `connection`

```
  "ldap",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  ldap_do,                        ...
```

[↑ Back to docs](ldap_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](ldap_c_docs.md)

### `const`

```
static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
                            LDAPURLDes...
```

[↑ Back to docs](ldap_c_docs.md)

### `conversion`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'void *' of greater size */
#undef LDAP_OPT_ON
```

[↑ Back to docs](ldap_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ldap_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `could`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `count`

```
 */
static bool split_str(char *str, char ***out, size_t *count)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `cred`

```
  ULONG method = 0;
  SEC_WINNT_AUTH_IDENTITY cred;
  int rc = LDAP_AUTH_METHOD_NOT_SUPPORTED;
```

[↑ Back to docs](ldap_c_docs.md)

### `credentials`

```
  else {
    /* proceed with current user credentials */
    method = LDAP_AUTH_NEGOTIATE;
```

[↑ Back to docs](ldap_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_base64`

```
#include "curl_multibyte.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_ldap`

```
#include "strtok.h"
#include "curl_ldap.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_ldap_num_t`

```
#define FREE_ON_WINLDAP(x) curlx_unicodefree(x)
#define curl_ldap_num_t ULONG
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_multibyte`

```
#include "curl_ldap.h"
#include "curl_multibyte.h"
#include "curl_base64.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ldap_c_docs.md)

### `curlx_unicodefree`

```

    curlx_unicodefree(inuser);
    curlx_unicodefree(inpass);
```

[↑ Back to docs](ldap_c_docs.md)

### `current`

```
  else {
    /* proceed with current user credentials */
    method = LDAP_AUTH_NEGOTIATE;
```

[↑ Back to docs](ldap_c_docs.md)


## D

### `DEBUG_LDAP`

```

#ifdef DEBUG_LDAP
  #define LDAP_TRACE(x)   do { \
```

[↑ Back to docs](ldap_c_docs.md)

### `DER`

```
    if(conn->ssl_config.verifypeer) {
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
```

[↑ Back to docs](ldap_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `Defined`

```
 *
 * Defined in RFC4516 section 2.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `Distinguished`

```

  /* Parse the DN (Distinguished Name) */
  if(*p) {
```

[↑ Back to docs](ldap_c_docs.md)

### `Duplicate`

```

  /* Duplicate the path */
  p = path = strdup(data->state.up.path + 1);
```

[↑ Back to docs](ldap_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `definitions`

```
  {
    /* required anyway if one of upper preprocessor definitions enabled */
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,               ...
```

[↑ Back to docs](ldap_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `disable`

```
#  pragma warning(push)
#  pragma warning(disable: 4201)
# endif
```

[↑ Back to docs](ldap_c_docs.md)

### `disconnect`

```
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                   ...
```

[↑ Back to docs](ldap_c_docs.md)

### `dispname`

```
      failf(data, "LDAP local: Cannot connect to %s:%u",
            conn->host.dispname, conn->primary.remote_port);
      result = CURLE_COULDNT_CON...
```

[↑ Back to docs](ldap_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ldap_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `do_it`

```
  ZERO_NULL,                            /* setup_connection */
  ldap_do,                              /* do_it */
  ZERO_NULL,                       ...
```

[↑ Back to docs](ldap_c_docs.md)

### `do_more`

```
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](ldap_c_docs.md)

### `do_trace`

```
{
  static int do_trace = -1;
  va_list args;
```

[↑ Back to docs](ldap_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `does`

```
#ifdef USE_WIN32_LDAP
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->prima...
```

[↑ Back to docs](ldap_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](ldap_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](ldap_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](ldap_c_docs.md)

### `done`

```

static CURLcode ldap_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](ldap_c_docs.md)

### `dup`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)


## E

### `ERROR`

```
      if(!ldap_ca) {
        failf(data, "LDAP local: ERROR %s CA cert not set",
              (cert_type == LDAPSSL_CERT_FILETYPE_DER ? "DER" : "PEM"...
```

[↑ Back to docs](ldap_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `elif`

```
    }
#elif defined(LDAP_OPT_X_TLS)
    if(conn->ssl_config.verifypeer) {
```

[↑ Back to docs](ldap_c_docs.md)

### `else`

```
         Update your Platform SDK, or disable LDAP support!
# else
#  include <winber.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `enabled`

```
  {
    /* required anyway if one of upper preprocessor definitions enabled */
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `encode`

```
             (strcmp(";binary", attr + (attr_len - 7)) == 0)) {
            /* Binary attribute, encode to base64. */
            result = Curl_base64...
```

[↑ Back to docs](ldap_c_docs.md)

### `encrypted`

```
  infof(data, "LDAP local: trying to establish %s connection",
        ldap_ssl ? "encrypted" : "cleartext");

```

[↑ Back to docs](ldap_c_docs.md)

### `endif`

```
#undef OCSP_RESPONSE
#endif

```

[↑ Back to docs](ldap_c_docs.md)

### `entries`

```
    ldap_msgfree(ldapmsg);
    LDAP_TRACE(("Received %d entries\n", num));
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `entry`

```
  LDAPMessage *ldapmsg = NULL;
  LDAPMessage *entryIterator;
  int num = 0;
```

[↑ Back to docs](ldap_c_docs.md)

### `env`

```
  if(do_trace == -1) {
    const char *env = getenv("CURL_TRACE");
    do_trace = (env && strtol(env, NULL, 10) > 0);
```

[↑ Back to docs](ldap_c_docs.md)

### `error`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)

### `escape`

```
#include "sendf.h"
#include "escape.h"
#include "progress.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `establish`

```
    ldap_ssl = 1;
  infof(data, "LDAP local: trying to establish %s connection",
        ldap_ssl ? "encrypted" : "cleartext");
```

[↑ Back to docs](ldap_c_docs.md)

### `explicit`

```
  else if(data->set.use_ssl > CURLUSESSL_TRY) {
    failf(data, "LDAP local: explicit TLS not supported");
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](ldap_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `ext`

```
#endif
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
```

[↑ Back to docs](ldap_c_docs.md)

### `extract`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)


## F

### `FALSE`

```
  if(!res)
    return FALSE;

```

[↑ Back to docs](ldap_c_docs.md)

### `FREE_ON_WINLDAP`

```
#if defined(USE_WIN32_LDAP)
#define FREE_ON_WINLDAP(x) curlx_unicodefree(x)
#define curl_ldap_num_t ULONG
```

[↑ Back to docs](ldap_c_docs.md)

### `Free`

```

        /* Free memory used to store values */
        ldap_value_free_len(vals);
```

[↑ Back to docs](ldap_c_docs.md)

### `failf`

```
  if(rc) {
    failf(data, "Bad LDAP URL: %s", ldap_err2string((curl_ldap_num_t)rc));
    result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](ldap_c_docs.md)

### `family`

```
  CURLPROTO_LDAP,                       /* protocol */
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](ldap_c_docs.md)

### `field`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `fields`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `files`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `filter`

```
#if defined(USE_WIN32_LDAP)
  TCHAR  *lud_filter;
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `first`

```
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS */
    failf(data, "...
```

[↑ Back to docs](ldap_c_docs.md)

### `flags`

```
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](ldap_c_docs.md)

### `fmt`

```

  static void _ldap_trace(const char *fmt, ...) CURL_PRINTF(1, 2);
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `for`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `free`

```
                            LDAPURLDesc **ludp);
static void _ldap_free_urldesc(LDAPURLDesc *ludp);

```

[↑ Back to docs](ldap_c_docs.md)

### `from`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ldap_c_docs.md)


## G

### `Get`

```

  /* Get the URL scheme (either ldap or ldaps) */
  if(conn->given->flags & PROTOPT_SSL)
```

[↑ Back to docs](ldap_c_docs.md)

### `getenv`

```
  if(do_trace == -1) {
    const char *env = getenv("CURL_TRACE");
    do_trace = (env && strtol(env, NULL, 10) > 0);
```

[↑ Back to docs](ldap_c_docs.md)

### `gets`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `given`

```
  /* Get the URL scheme (either ldap or ldaps) */
  if(conn->given->flags & PROTOPT_SSL)
    ldap_ssl = 1;
```

[↑ Back to docs](ldap_c_docs.md)

### `goto`

```
    result = CURLE_URL_MALFORMAT;
    goto quit;
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `greater`

```
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'void *' of greater size */
#undef LDAP_OPT_ON
```

[↑ Back to docs](ldap_c_docs.md)


## H

### `HAVE_LBER_H`

```
# define LDAP_DEPRECATED 1      /* Be sure ldap_init() is defined. */
# ifdef HAVE_LBER_H
#  include <lber.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `HAVE_LDAP_SSL`

```
# include <ldap.h>
# if (defined(HAVE_LDAP_SSL) && defined(HAVE_LDAP_SSL_H))
#  include <ldap_ssl.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `HAVE_LDAP_SSL_H`

```
# include <ldap.h>
# if (defined(HAVE_LDAP_SSL) && defined(HAVE_LDAP_SSL_H))
#  include <ldap_ssl.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `HAVE_LDAP_URL_PARSE`

```

#ifndef HAVE_LDAP_URL_PARSE

```

[↑ Back to docs](ldap_c_docs.md)

### `handler`

```
/*
 * LDAP protocol handler.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `here`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `host`

```
struct ldap_urldesc {
  char   *lud_host;
  int     lud_port;
```

[↑ Back to docs](ldap_c_docs.md)

### `hostname`

```
 * Syntax:
 *   ldap://<hostname>:<port>/<base_dn>?<attributes>?<scope>?<filter>?<ext>
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `how`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `httpauth`

```

  if(user && passwd && (data->set.httpauth & CURLAUTH_BASIC)) {
    inuser = curlx_convert_UTF8_to_tchar((char *) user);
```

[↑ Back to docs](ldap_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ldap_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `ifdef`

```

#ifdef USE_WIN32_LDAP           /* Use Windows LDAP implementation. */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `ifndef`

```
# include <winldap.h>
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
```

[↑ Back to docs](ldap_c_docs.md)

### `implementation`

```

#ifdef USE_WIN32_LDAP           /* Use Windows LDAP implementation. */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ldap_c_docs.md)

### `included`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `infof`

```
  *done = TRUE; /* unconditionally */
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION)...
```

[↑ Back to docs](ldap_c_docs.md)

### `inpass`

```
  PTCHAR inuser = NULL;
  PTCHAR inpass = NULL;

```

[↑ Back to docs](ldap_c_docs.md)

### `insecure`

```
#ifdef USE_WIN32_LDAP
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->prima...
```

[↑ Back to docs](ldap_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `into`

```
/*
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
```

[↑ Back to docs](ldap_c_docs.md)

### `inuser`

```

  PTCHAR inuser = NULL;
  PTCHAR inpass = NULL;
```

[↑ Back to docs](ldap_c_docs.md)

### `items`

```
  size_t  i;
  size_t items = 1;

```

[↑ Back to docs](ldap_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `known`

```
 *
 * <hostname> already known from 'conn->host.name'.
 * <port>     already known from 'conn->remote_port'.
```

[↑ Back to docs](ldap_c_docs.md)


## L

### `LDAP`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPMessage`

```
  LDAPURLDesc *ludp = NULL;
  LDAPMessage *ldapmsg = NULL;
  LDAPMessage *entryIterator;
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPS`

```
/*
 * LDAPS protocol handler.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPSSL_CERT_FILETYPE_B64`

```
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
      if((data->set.ssl.cert_type) &&
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPSSL_CERT_FILETYPE_DER`

```
         (strcasecompare(data->set.ssl.cert_type, "DER")))
        cert_type = LDAPSSL_CERT_FILETYPE_DER;
      if(!ldap_ca) {
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPSSL_VERIFY_NONE`

```
    else
      ldap_option = LDAPSSL_VERIFY_NONE;
    rc = ldapssl_set_verify_mode(ldap_option);
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPSSL_VERIFY_SERVER`

```
      }
      ldap_option = LDAPSSL_VERIFY_SERVER;
    }
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAPURLDesc`

```

#undef LDAPURLDesc
#define LDAPURLDesc struct ldap_urldesc
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_AUTH_DIGEST`

```
  if(authflags & CURLAUTH_DIGEST) {
    method = LDAP_AUTH_DIGEST;
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_AUTH_METHOD_NOT_SUPPORTED`

```
  SEC_WINNT_AUTH_IDENTITY cred;
  int rc = LDAP_AUTH_METHOD_NOT_SUPPORTED;

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_AUTH_NEGOTIATE`

```
  if(authflags & CURLAUTH_NEGOTIATE) {
    method = LDAP_AUTH_NEGOTIATE;
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_AUTH_NTLM`

```
  if(authflags & CURLAUTH_NTLM) {
    method = LDAP_AUTH_NTLM;
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_DEPRECATED`

```
#else
# define LDAP_DEPRECATED 1      /* Be sure ldap_init() is defined. */
# ifdef HAVE_LBER_H
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_INVALID_CREDENTIALS`

```
{
  int rc = LDAP_INVALID_CREDENTIALS;

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_INVALID_SYNTAX`

```
     !strncasecompare("LDAP", data->state.up.scheme, 4))
    return LDAP_INVALID_SYNTAX;

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_NO_MEMORY`

```
  if(!path)
    return LDAP_NO_MEMORY;

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_NETWORK_TIMEOUT`

```
  size_t val_b64_sz = 0;
#ifdef LDAP_OPT_NETWORK_TIMEOUT
  struct timeval ldap_timeout = {10, 0}; /* 10 sec connection/search timeout */
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_OFF`

```
#undef LDAP_OPT_ON
#undef LDAP_OPT_OFF
#define LDAP_OPT_ON   ((void *)(size_t)1)
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_ON`

```
   'type cast' : conversion from 'int' to 'void *' of greater size */
#undef LDAP_OPT_ON
#undef LDAP_OPT_OFF
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_PROTOCOL_VERSION`

```
#endif
  ldap_set_option(NULL, LDAP_OPT_PROTOCOL_VERSION, &ldap_proto);

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_SSL`

```
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->primary.remote_port, 1);
    ldap_set_option(server, LDAP_OPT_SSL, LDAP_OPT_ON);
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS`

```
    }
#elif defined(LDAP_OPT_X_TLS)
    if(conn->ssl_config.verifypeer) {
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS_CACERTFILE`

```
      infof(data, "LDAP local: using PEM CA cert: %s", ldap_ca);
      rc = ldap_set_option(NULL, LDAP_OPT_X_TLS_CACERTFILE, ldap_ca);
      if(rc != ...
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS_DEMAND`

```
      }
      ldap_option = LDAP_OPT_X_TLS_DEMAND;
    }
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS_HARD`

```
    }
    ldap_option = LDAP_OPT_X_TLS_HARD;
    rc = ldap_set_option(server, LDAP_OPT_X_TLS, &ldap_option);
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS_NEVER`

```
    else
      ldap_option = LDAP_OPT_X_TLS_NEVER;

```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_OPT_X_TLS_REQUIRE_CERT`

```

    rc = ldap_set_option(NULL, LDAP_OPT_X_TLS_REQUIRE_CERT, &ldap_option);
    if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_SCOPE_BASE`

```
  if(strcasecompare(p, "base"))
    return LDAP_SCOPE_BASE;
  if(strcasecompare(p, "sub"))
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_SCOPE_ONELEVEL`

```
  if(strcasecompare(p, "one"))
    return LDAP_SCOPE_ONELEVEL;
  if(strcasecompare(p, "onetree"))
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_SCOPE_SUBTREE`

```
  if(strcasecompare(p, "sub"))
    return LDAP_SCOPE_SUBTREE;
  if(strcasecompare(p, "subtree"))
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_SIZELIMIT_EXCEEDED`

```

  if(rc && rc != LDAP_SIZELIMIT_EXCEEDED) {
    failf(data, "LDAP remote: %s", ldap_err2string((curl_ldap_num_t)rc));
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_SUCCESS`

```
    rc = ldapssl_client_init(NULL, NULL);
    if(rc != LDAP_SUCCESS) {
      failf(data, "LDAP local: ldapssl_client_init %s", ldap_err2string(rc));
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_TRACE`

```
#ifdef DEBUG_LDAP
  #define LDAP_TRACE(x)   do { \
                            _ldap_trace("%u: ", __LINE__); \
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_VENDOR_NAME`

```
# include <winldap.h>
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_VENDOR_VERSION`

```
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION);
  infof(data, "LDAP local: %s", data...
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_VERSION2`

```
  if(!ldap_ssl && rc) {
    ldap_proto = LDAP_VERSION2;
    ldap_set_option(server, LDAP_OPT_PROTOCOL_VERSION, &ldap_proto);
```

[↑ Back to docs](ldap_c_docs.md)

### `LDAP_VERSION3`

```
  struct connectdata *conn = data->conn;
  int ldap_proto = LDAP_VERSION3;
  int ldap_ssl = 0;
```

[↑ Back to docs](ldap_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `last`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `lasts`

```
  char **res;
  char *lasts;
  char *s;
```

[↑ Back to docs](ldap_c_docs.md)

### `lber`

```
# ifdef HAVE_LBER_H
#  include <lber.h>
# endif
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_bind_s`

```
    if(!rc) {
      rc = (int)ldap_bind_s(server, NULL, (TCHAR *)&cred, method);
      Curl_sspi_free_identity(&cred);
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_ca`

```
    int ldap_option;
    char *ldap_ca = conn->ssl_config.CAfile;
#if defined(CURL_HAS_NOVELL_LDAPSDK)
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_do`

```

static CURLcode ldap_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_err2string`

```

#if defined(USE_WIN32_LDAP) && defined(ldap_err2string)
/* Use ansi error strings in UNICODE builds */
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_first_attribute`

```
    /* Get the attributes and write them to the client */
    for(attribute = ldap_first_attribute(server, entryIterator, &ber);
        attribute;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_first_entry`

```
  num = 0;
  for(entryIterator = ldap_first_entry(server, ldapmsg);
      entryIterator;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_free_urldesc`

```
                            LDAPURLDesc **ludp);
static void _ldap_free_urldesc(LDAPURLDesc *ludp);

```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_get_dn`

```
#if defined(USE_WIN32_LDAP)
      TCHAR *dn = ldap_get_dn(server, entryIterator);
      name = curlx_convert_tchar_to_UTF8(dn);
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_get_values_len`

```

      vals = ldap_get_values_len(server, entryIterator, attribute);
      if(vals) {
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_init`

```
#else
# define LDAP_DEPRECATED 1      /* Be sure ldap_init() is defined. */
# ifdef HAVE_LBER_H
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_memfree`

```
      if(!name) {
        ldap_memfree(dn);

```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_msgfree`

```
  if(ldapmsg) {
    ldap_msgfree(ldapmsg);
    LDAP_TRACE(("Received %d entries\n", num));
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_next_attribute`

```
        attribute;
        attribute = ldap_next_attribute(server, entryIterator, ber)) {
      BerValue **vals;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_next_entry`

```
      entryIterator;
      entryIterator = ldap_next_entry(server, entryIterator), num++) {
    BerElement *ber = NULL;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_option`

```
#else
    int ldap_option;
    char *ldap_ca = conn->ssl_config.CAfile;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_proto`

```
  struct connectdata *conn = data->conn;
  int ldap_proto = LDAP_VERSION3;
  int ldap_ssl = 0;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_search_s`

```
  Curl_pgrsSetDownloadCounter(data, 0);
  rc = (int)ldap_search_s(server, ludp->lud_dn,
                          (curl_ldap_num_t)ludp->lud_scope,
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_set_option`

```
#ifdef LDAP_OPT_NETWORK_TIMEOUT
  ldap_set_option(NULL, LDAP_OPT_NETWORK_TIMEOUT, &ldap_timeout);
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_simple_bind_s`

```

    rc = (int)ldap_simple_bind_s(server, inuser, inpass);

```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_ssl`

```
# if (defined(HAVE_LDAP_SSL) && defined(HAVE_LDAP_SSL_H))
#  include <ldap_ssl.h>
# endif /* HAVE_LDAP_SSL && HAVE_LDAP_SSL_H */
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_sslinit`

```
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->primary.remote_port, 1);
  ...
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_start_tls_s`

```
/*
    rc = ldap_start_tls_s(server, NULL, NULL);
    if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_timeout`

```
#ifdef LDAP_OPT_NETWORK_TIMEOUT
  struct timeval ldap_timeout = {10, 0}; /* 10 sec connection/search timeout */
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_unbind_s`

```
  if(server)
    ldap_unbind_s(server);
#if defined(HAVE_LDAP_SSL) && defined(CURL_HAS_NOVELL_LDAPSDK)
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_url_parse`

```

static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_urldesc`

```

struct ldap_urldesc {
  char   *lud_host;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_value_free_len`

```
          if(result) {
            ldap_value_free_len(vals);
            FREE_ON_WINLDAP(attr);
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_win_bind`

```
#if defined(USE_WINDOWS_SSPI)
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned...
```

[↑ Back to docs](ldap_c_docs.md)

### `ldap_win_bind_auth`

```
#if defined(USE_WINDOWS_SSPI)
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned...
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapmsg`

```
  LDAPURLDesc *ludp = NULL;
  LDAPMessage *ldapmsg = NULL;
  LDAPMessage *entryIterator;
```

[↑ Back to docs](ldap_c_docs.md)

### `ldaps`

```

const struct Curl_handler Curl_handler_ldaps = {
  "ldaps",                              /* scheme */
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapssl_add_trusted_cert`

```
            ldap_ca);
      rc = ldapssl_add_trusted_cert(ldap_ca, cert_type);
      if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapssl_client_deinit`

```
  if(ldap_ssl)
    ldapssl_client_deinit();
#endif /* HAVE_LDAP_SSL && CURL_HAS_NOVELL_LDAPSDK */
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapssl_client_init`

```
#if defined(CURL_HAS_NOVELL_LDAPSDK)
    rc = ldapssl_client_init(NULL, NULL);
    if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapssl_init`

```
    }
    server = ldapssl_init(host, conn->primary.remote_port, 1);
    if(!server) {
```

[↑ Back to docs](ldap_c_docs.md)

### `ldapssl_set_verify_mode`

```
      ldap_option = LDAPSSL_VERIFY_NONE;
    rc = ldapssl_set_verify_mode(ldap_option);
    if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](ldap_c_docs.md)

### `libcurl`

```
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 *...
```

[↑ Back to docs](ldap_c_docs.md)

### `library`

```
 *
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
```

[↑ Back to docs](ldap_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `local`

```
  *done = TRUE; /* unconditionally */
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION)...
```

[↑ Back to docs](ldap_c_docs.md)

### `long`

```
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned long authflags)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_attrs`

```
  TCHAR  *lud_dn;
  TCHAR **lud_attrs;
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_attrs_dups`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_dn`

```
#if defined(USE_WIN32_LDAP)
  TCHAR  *lud_dn;
  TCHAR **lud_attrs;
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_exts`

```
#endif
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_filter`

```
#if defined(USE_WIN32_LDAP)
  TCHAR  *lud_filter;
#else
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_host`

```
struct ldap_urldesc {
  char   *lud_host;
  int     lud_port;
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_port`

```
  char   *lud_host;
  int     lud_port;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `lud_scope`

```
#endif
  int     lud_scope;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `ludp`

```
                            const struct connectdata *conn,
                            LDAPURLDesc **ludp);
static void _ldap_free_urldesc(LDAPURLDes...
```

[↑ Back to docs](ldap_c_docs.md)

### `ludpp`

```
                           const struct connectdata *conn,
                           LDAPURLDesc **ludpp)
{
```

[↑ Back to docs](ldap_c_docs.md)


## M

### `many`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](ldap_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `memset`

```

  memset(&cred, 0, sizeof(cred));

```

[↑ Back to docs](ldap_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `method`

```
{
  ULONG method = 0;
  SEC_WINNT_AUTH_IDENTITY cred;
```

[↑ Back to docs](ldap_c_docs.md)

### `might`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `mode`

```
#ifdef USE_WIN32_LDAP
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->prima...
```

[↑ Back to docs](ldap_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `more`

```
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](ldap_c_docs.md)

### `must`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)


## N

### `NOT`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)

### `NULL`

```
  "ldap",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  ldap_do,                        ...
```

[↑ Back to docs](ldap_c_docs.md)

### `Name`

```

  /* Parse the DN (Distinguished Name) */
  if(*p) {
```

[↑ Back to docs](ldap_c_docs.md)

### `Note`

```
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `Notice`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `Novell`

```
    if(conn->ssl_config.verifypeer) {
      /* Novell SDK supports DER or BASE64 files. */
      int cert_type = LDAPSSL_CERT_FILETYPE_B64;
```

[↑ Back to docs](ldap_c_docs.md)

### `name`

```
#if defined(USE_WIN32_LDAP)
  host = curlx_convert_UTF8_to_tchar(conn->host.name);
  if(!host) {
```

[↑ Back to docs](ldap_c_docs.md)

### `name_len`

```
      char *name;
      size_t name_len;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `never`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `not`

```
 * might be required for compilation and runtime. In order to use ancient
 * OpenLDAP library versions, USE_OPENLDAP shall not be defined.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `num`

```
#define FREE_ON_WINLDAP(x) curlx_unicodefree(x)
#define curl_ldap_num_t ULONG
#else
```

[↑ Back to docs](ldap_c_docs.md)


## O

### `OCSP_REQUEST`

```
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
```

[↑ Back to docs](ldap_c_docs.md)

### `OCSP_RESPONSE`

```
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `OpenLDAP`

```
 *
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
```

[↑ Back to docs](ldap_c_docs.md)

### `OpenSSL`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `one`

```

static CURLcode ldap_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](ldap_c_docs.md)

### `onetree`

```
    return LDAP_SCOPE_ONELEVEL;
  if(strcasecompare(p, "onetree"))
    return LDAP_SCOPE_ONELEVEL;
```

[↑ Back to docs](ldap_c_docs.md)

### `only`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `openldap`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `optional`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)

### `order`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `otherwise`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](ldap_c_docs.md)

### `our`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `out`

```
                               "real" struct so can only be used in code
                               without HAVE_LDAP_URL_PARSE defined */
};
```

[↑ Back to docs](ldap_c_docs.md)

### `own`

```

/* Use our own implementation. */

```

[↑ Back to docs](ldap_c_docs.md)


## P

### `PEM`

```
        failf(data, "LDAP local: ERROR %s CA cert not set",
              (cert_type == LDAPSSL_CERT_FILETYPE_DER ? "DER" : "PEM"));
        result = ...
```

[↑ Back to docs](ldap_c_docs.md)

### `PKCS7_ISSUER_AND_SERIAL`

```
#undef X509_EXTENSIONS
#undef PKCS7_ISSUER_AND_SERIAL
#undef PKCS7_SIGNER_INFO
```

[↑ Back to docs](ldap_c_docs.md)

### `PKCS7_SIGNER_INFO`

```
#undef PKCS7_ISSUER_AND_SERIAL
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
```

[↑ Back to docs](ldap_c_docs.md)

### `PORT_LDAP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,               ...
```

[↑ Back to docs](ldap_c_docs.md)

### `PORT_LDAPS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAPS,                           /* defport */
  CURLPROTO_LDAPS,              ...
```

[↑ Back to docs](ldap_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](ldap_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_SSL                           /* flags */
};
```

[↑ Back to docs](ldap_c_docs.md)

### `PTCHAR`

```

  PTCHAR inuser = NULL;
  PTCHAR inpass = NULL;
```

[↑ Back to docs](ldap_c_docs.md)

### `Parse`

```

  /* Parse the DN (Distinguished Name) */
  if(*p) {
```

[↑ Back to docs](ldap_c_docs.md)

### `Platform`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)

### `Project`

```
 *                      _   _ ____  _
 *  Project         ___| | | |  _ \| |
 *                 / __| | | | |_) | |
```

[↑ Back to docs](ldap_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `passwd`

```
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned long authflags)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `path`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,               ...
```

[↑ Back to docs](ldap_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ldap_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ldap_c_docs.md)

### `pieces`

```
/*
 * Break apart the pieces of an LDAP URL.
 * Syntax:
```

[↑ Back to docs](ldap_c_docs.md)

### `place`

```
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS */
    failf(data, "...
```

[↑ Back to docs](ldap_c_docs.md)

### `points`

```
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `pop`

```
# ifdef _MSC_VER
#  pragma warning(pop)
# endif
```

[↑ Back to docs](ldap_c_docs.md)

### `port`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)

### `pragma`

```
# ifdef _MSC_VER
#  pragma warning(push)
#  pragma warning(disable: 4201)
```

[↑ Back to docs](ldap_c_docs.md)

### `preprocessor`

```
  {
    /* required anyway if one of upper preprocessor definitions enabled */
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `present`

```

  /* Duplicate the query if present */
  if(data->state.up.query) {
```

[↑ Back to docs](ldap_c_docs.md)

### `primary`

```
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->primary.remote_port, 1);
  ...
```

[↑ Back to docs](ldap_c_docs.md)

### `probably`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `proceed`

```
  else {
    /* proceed with current user credentials */
    method = LDAP_AUTH_NEGOTIATE;
```

[↑ Back to docs](ldap_c_docs.md)

### `progress`

```
#include "escape.h"
#include "progress.h"
#include "transfer.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](ldap_c_docs.md)

### `protocol`

```
/*
 * LDAP protocol handler.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `push`

```
# ifdef _MSC_VER
#  pragma warning(push)
#  pragma warning(disable: 4201)
```

[↑ Back to docs](ldap_c_docs.md)


## Q

### `query`

```
  char *q = NULL;
  char *query = NULL;
  size_t i;
```

[↑ Back to docs](ldap_c_docs.md)

### `quit`

```
    result = CURLE_URL_MALFORMAT;
    goto quit;
  }
```

[↑ Back to docs](ldap_c_docs.md)


## R

### `REJECT_ZERO`

```
    /* Unescape the DN */
    result = Curl_urldecode(dn, 0, &unescaped, NULL, REJECT_ZERO);
    if(result) {
```

[↑ Back to docs](ldap_c_docs.md)

### `RFC4516`

```
 *
 * Defined in RFC4516 section 2.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `Received`

```
    ldap_msgfree(ldapmsg);
    LDAP_TRACE(("Received %d entries\n", num));
  }
```

[↑ Back to docs](ldap_c_docs.md)

### `Return`

```
/*
 * Return scope-value for a scope-string.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `real`

```
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can only be used in code...
```

[↑ Back to docs](ldap_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `recent`

```
 *
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
```

[↑ Back to docs](ldap_c_docs.md)

### `remote`

```
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->primary.remote_port, 1);
  ...
```

[↑ Back to docs](ldap_c_docs.md)

### `remote_port`

```
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->primary.remote_port, 1);
  ...
```

[↑ Back to docs](ldap_c_docs.md)

### `required`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `rest`

```
 * <port>     already known from 'conn->remote_port'.
 * extract the rest from 'data->state.path+1'. All fields are optional.
 * e.g.
```

[↑ Back to docs](ldap_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  int rc = 0;
```

[↑ Back to docs](ldap_c_docs.md)

### `return`

```
  }
  return rc;
}
```

[↑ Back to docs](ldap_c_docs.md)

### `reuse`

```
  Curl_xfer_setup_nop(data);
  connclose(conn, "LDAP connection always disable reuse");

```

[↑ Back to docs](ldap_c_docs.md)

### `runtime`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](ldap_c_docs.md)


## S

### `SDK`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)

### `SEC_WINNT_AUTH_IDENTITY`

```
  ULONG method = 0;
  SEC_WINNT_AUTH_IDENTITY cred;
  int rc = LDAP_AUTH_METHOD_NOT_SUPPORTED;
```

[↑ Back to docs](ldap_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `SSL`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ldap_c_docs.md)

### `Split`

```
/*
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
```

[↑ Back to docs](ldap_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ldap_c_docs.md)

### `Syntax`

```
 * Break apart the pieces of an LDAP URL.
 * Syntax:
 *   ldap://<hostname>:<port>/<base_dn>?<attributes>?<scope>?<filter>?<ext>
```

[↑ Back to docs](ldap_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_ldap = {
  "ldap",                               /* scheme */
  ZERO_NULL,                            /* setup_...
```

[↑ Back to docs](ldap_c_docs.md)

### `scope`

```
#endif
  int     lud_scope;
#if defined(USE_WIN32_LDAP)
```

[↑ Back to docs](ldap_c_docs.md)

### `search`

```
#ifdef LDAP_OPT_NETWORK_TIMEOUT
  struct timeval ldap_timeout = {10, 0}; /* 10 sec connection/search timeout */
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `sec`

```
#ifdef LDAP_OPT_NETWORK_TIMEOUT
  struct timeval ldap_timeout = {10, 0}; /* 10 sec connection/search timeout */
#endif
```

[↑ Back to docs](ldap_c_docs.md)

### `section`

```
 *
 * Defined in RFC4516 section 2.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `selection`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `sendf`

```
#include <curl/curl.h>
#include "sendf.h"
#include "escape.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `separated`

```
/*
 * Split 'str' into strings separated by commas.
 * Note: out[] points into 'str'.
```

[↑ Back to docs](ldap_c_docs.md)

### `server`

```
#if defined(USE_WINDOWS_SSPI)
static int ldap_win_bind_auth(LDAP *server, const char *user,
                              const char *passwd, unsigned...
```

[↑ Back to docs](ldap_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](ldap_c_docs.md)

### `setting`

```
      if(rc != LDAP_SUCCESS) {
        failf(data, "LDAP local: ERROR setting %s CA cert: %s",
              (cert_type == LDAPSSL_CERT_FILETYPE_DER ?...
```

[↑ Back to docs](ldap_c_docs.md)

### `setup_connection`

```
  "ldap",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  ldap_do,                        ...
```

[↑ Back to docs](ldap_c_docs.md)

### `shall`

```
 * might be required for compilation and runtime. In order to use ancient
 * OpenLDAP library versions, USE_OPENLDAP shall not be defined.
 */
```

[↑ Back to docs](ldap_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `since`

```
    (void)ldap_ca;
    /* we should probably never come up to here since configure
       should check in first place if we can support LDAP SSL/TLS *...
```

[↑ Back to docs](ldap_c_docs.md)

### `size`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `size_t`

```
  char  **lud_exts;
  size_t    lud_attrs_dups; /* how many were dup'ed, this field is not in the
                               "real" struct so can ...
```

[↑ Back to docs](ldap_c_docs.md)

### `sizeof`

```

  memset(&cred, 0, sizeof(cred));

```

[↑ Back to docs](ldap_c_docs.md)

### `skip`

```

  /* Parse the attributes. skip "??" */
  q = strchr(p, '?');
```

[↑ Back to docs](ldap_c_docs.md)

### `so`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)

### `source`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `split_str`

```
 */
static bool split_str(char *str, char ***out, size_t *count)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `ssl`

```
# if (defined(HAVE_LDAP_SSL) && defined(HAVE_LDAP_SSL_H))
#  include <ldap_ssl.h>
# endif /* HAVE_LDAP_SSL && HAVE_LDAP_SSL_H */
```

[↑ Back to docs](ldap_c_docs.md)

### `ssl_config`

```
    int ldap_option;
    char *ldap_ca = conn->ssl_config.CAfile;
#if defined(CURL_HAS_NOVELL_LDAPSDK)
```

[↑ Back to docs](ldap_c_docs.md)

### `starting`

```
    if(rc != LDAP_SUCCESS) {
      failf(data, "LDAP local: ERROR starting SSL/TLS mode: %s",
              ldap_err2string(rc));
```

[↑ Back to docs](ldap_c_docs.md)

### `state`

```
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION);
  infof(data, "LDAP local: %s", data->state.url);

```

[↑ Back to docs](ldap_c_docs.md)

### `static`

```

static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
```

[↑ Back to docs](ldap_c_docs.md)

### `stderr`

```
  va_start(args, fmt);
  vfprintf(stderr, fmt, args);
  va_end(args);
```

[↑ Back to docs](ldap_c_docs.md)

### `store`

```

        /* Free memory used to store values */
        ldap_value_free_len(vals);
```

[↑ Back to docs](ldap_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `str2scope`

```
 */
static int str2scope(const char *p)
{
```

[↑ Back to docs](ldap_c_docs.md)

### `strcase`

```
#include "transfer.h"
#include "strcase.h"
#include "strtok.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `strcasecompare`

```
      if((data->set.ssl.cert_type) &&
         (strcasecompare(data->set.ssl.cert_type, "DER")))
        cert_type = LDAPSSL_CERT_FILETYPE_DER;
```

[↑ Back to docs](ldap_c_docs.md)

### `strchr`

```

  s = strchr(str, ',');
  while(s) {
```

[↑ Back to docs](ldap_c_docs.md)

### `strcmp`

```
          if((attr_len > 7) &&
             (strcmp(";binary", attr + (attr_len - 7)) == 0)) {
            /* Binary attribute, encode to base64. */
```

[↑ Back to docs](ldap_c_docs.md)

### `strdup`

```
  /* Duplicate the path */
  p = path = strdup(data->state.up.path + 1);
  if(!path)
```

[↑ Back to docs](ldap_c_docs.md)

### `string`

```

#if defined(USE_WIN32_LDAP) && defined(ldap_err2string)
/* Use ansi error strings in UNICODE builds */
```

[↑ Back to docs](ldap_c_docs.md)

### `strings`

```
#if defined(USE_WIN32_LDAP) && defined(ldap_err2string)
/* Use ansi error strings in UNICODE builds */
#undef ldap_err2string
```

[↑ Back to docs](ldap_c_docs.md)

### `strlen`

```
#endif
      name_len = strlen(name);

```

[↑ Back to docs](ldap_c_docs.md)

### `strncasecompare`

```
     data->state.up.path[0] != '/' ||
     !strncasecompare("LDAP", data->state.up.scheme, 4))
    return LDAP_INVALID_SYNTAX;
```

[↑ Back to docs](ldap_c_docs.md)

### `strtok`

```
#include "strcase.h"
#include "strtok.h"
#include "curl_ldap.h"
```

[↑ Back to docs](ldap_c_docs.md)

### `strtok_r`

```

  for(i = 0, s = strtok_r(str, ",", &lasts); s && i < items;
      s = strtok_r(NULL, ",", &lasts), i++)
```

[↑ Back to docs](ldap_c_docs.md)

### `strtol`

```
    const char *env = getenv("CURL_TRACE");
    do_trace = (env && strtol(env, NULL, 10) > 0);
  }
```

[↑ Back to docs](ldap_c_docs.md)


## T

### `TCHAR`

```
#if defined(USE_WIN32_LDAP)
  TCHAR  *lud_dn;
  TCHAR **lud_attrs;
```

[↑ Back to docs](ldap_c_docs.md)

### `TLS`

```
    }
#elif defined(LDAP_OPT_X_TLS)
    if(conn->ssl_config.verifypeer) {
```

[↑ Back to docs](ldap_c_docs.md)

### `TRUE`

```

  *done = TRUE; /* unconditionally */
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
```

[↑ Back to docs](ldap_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ldap_c_docs.md)

### `There`

```
  if(rc == LDAP_SIZELIMIT_EXCEEDED)
    infof(data, "There are more than %d entries", num);
  if(ludp)
```

[↑ Back to docs](ldap_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ldap_c_docs.md)


## U

### `ULONG`

```
{
  ULONG method = 0;
  SEC_WINNT_AUTH_IDENTITY cred;
```

[↑ Back to docs](ldap_c_docs.md)

### `UNICODE`

```
# endif
# include <subauth.h>  /* for [P]UNICODE_STRING */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `UNICODE_STRING`

```
# endif
# include <subauth.h>  /* for [P]UNICODE_STRING */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `URL`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `USE_NTLM`

```
#endif
#if defined(USE_NTLM)
  if(authflags & CURLAUTH_NTLM) {
```

[↑ Back to docs](ldap_c_docs.md)

### `USE_OPENLDAP`

```

#if !defined(CURL_DISABLE_LDAP) && !defined(USE_OPENLDAP)

```

[↑ Back to docs](ldap_c_docs.md)

### `USE_SPNEGO`

```

#if defined(USE_SPNEGO)
  if(authflags & CURLAUTH_NEGOTIATE) {
```

[↑ Back to docs](ldap_c_docs.md)

### `USE_WIN32_CRYPTO`

```
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](ldap_c_docs.md)

### `USE_WIN32_LDAP`

```

#ifdef USE_WIN32_LDAP           /* Use Windows LDAP implementation. */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI)
static int ldap_win_bind_auth(LDAP *server, const char *user,
```

[↑ Back to docs](ldap_c_docs.md)

### `Undefine`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](ldap_c_docs.md)

### `Unescape`

```

    /* Unescape the DN */
    result = Curl_urldecode(dn, 0, &unescaped, NULL, REJECT_ZERO);
```

[↑ Back to docs](ldap_c_docs.md)

### `Update`

```
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
# else
```

[↑ Back to docs](ldap_c_docs.md)

### `Use`

```

#ifdef USE_WIN32_LDAP           /* Use Windows LDAP implementation. */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)


## V

### `Vendor`

```
  *done = TRUE; /* unconditionally */
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION)...
```

[↑ Back to docs](ldap_c_docs.md)

### `Version`

```
  *done = TRUE; /* unconditionally */
  infof(data, "LDAP local: LDAP Vendor = %s ; LDAP Version = %d",
        LDAP_VENDOR_NAME, LDAP_VENDOR_VERSION)...
```

[↑ Back to docs](ldap_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ldap_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ldap_c_docs.md)

### `When`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](ldap_c_docs.md)

### `Win32`

```
#ifdef USE_WIN32_LDAP
    /* Win32 LDAP SDK does not support insecure mode without CA! */
    server = ldap_sslinit(host, (curl_ldap_num_t)conn->prima...
```

[↑ Back to docs](ldap_c_docs.md)

### `Wincrypt`

```

/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](ldap_c_docs.md)

### `Windows`

```

#ifdef USE_WIN32_LDAP           /* Use Windows LDAP implementation. */
# ifdef _MSC_VER
```

[↑ Back to docs](ldap_c_docs.md)

### `Workaround`

```
#if defined(USE_WIN32_LDAP) && defined(_MSC_VER) && (_MSC_VER <= 1600)
/* Workaround for warning:
   'type cast' : conversion from 'int' to 'void *' o...
```

[↑ Back to docs](ldap_c_docs.md)


## X

### `X509_EXTENSIONS`

```
#undef X509_NAME
#undef X509_EXTENSIONS
#undef PKCS7_ISSUER_AND_SERIAL
```

[↑ Back to docs](ldap_c_docs.md)

### `X509_NAME`

```
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
#undef X509_EXTENSIONS
```

[↑ Back to docs](ldap_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ldap_c_docs.md)

### `Your`

```
# ifndef LDAP_VENDOR_NAME
#  error Your Platform SDK is NOT sufficient for LDAP support! \
         Update your Platform SDK, or disable LDAP support!
```

[↑ Back to docs](ldap_c_docs.md)


## Z

### `ZERO_NULL`

```
  "ldap",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  ldap_do,                        ...
```

[↑ Back to docs](ldap_c_docs.md)


## _

### `_ldap_free_urldesc`

```
                            LDAPURLDesc **ludp);
static void _ldap_free_urldesc(LDAPURLDesc *ludp);

```

[↑ Back to docs](ldap_c_docs.md)

### `_ldap_trace`

```
  #define LDAP_TRACE(x)   do { \
                            _ldap_trace("%u: ", __LINE__); \
                            _ldap_trace x; \
```

[↑ Back to docs](ldap_c_docs.md)

### `_ldap_url_parse`

```

static int  _ldap_url_parse(struct Curl_easy *data,
                            const struct connectdata *conn,
```

[↑ Back to docs](ldap_c_docs.md)

### `_ldap_url_parse2`

```
 */
static int _ldap_url_parse2(struct Curl_easy *data,
                            const struct connectdata *conn, LDAPURLDesc *ludp)
```

[↑ Back to docs](ldap_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
