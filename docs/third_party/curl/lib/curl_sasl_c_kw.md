# Keywords Index: curl_sasl.c

**Source:** `third_party/curl/lib/curl_sasl.c`
**Total Keywords:** 486

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `AUTH`

```
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Access`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Acknowledge`

```
    else if(code == sasl->params->contcode) {
      /* Acknowledge the continuation by sending a 0x01 response. */
      Curl_bufref_set(&resp, "\x01"...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Authentication`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Authorization`

```
 * RFC7677 SCRAM-SHA-256 authentication
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `alternative`

```

    /* Start an alternative SASL authentication */
    return Curl_sasl_start(sasl, data, sasl->force_ir, progress);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `any`

```
 *
 * This is used to cleanup any libraries or curl modules used by the sasl
 * functions.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `appropriate`

```
  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
  if...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `aptr`

```
  /* Have credentials been provided? */
  if(data->state.aptr.user)
    return TRUE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `auth`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `authenticate`

```
/*
 * Curl_sasl_can_authenticate()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `authentication`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `authmechs`

```
  sasl->curmech = NULL;            /* No mechanism yet. */
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->pre...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `authorization`

```
  case SASL_OAUTH2:
    /* Create the authorization message */
    if(sasl->authused == SASL_MECH_OAUTHBEARER) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `authused`

```
 * conn     [in]     - The connection data.
 * authused [in]     - The authentication mechanism used.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)


## B

### `Basic`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `base64`

```

#include "curl_base64.h"
#include "curl_md5.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `base64len`

```
      char *base64;
      size_t base64len;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `been`

```

    /* If some usable http authentication options have been set, determine
       new defaults from them. */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `binary`

```
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl,...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `bit`

```
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
} mechtable[] = {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `bool`

```
 */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `break`

```
                                            conn->user, conn->passwd, &resp);
    break;
  case SASL_LOGIN:
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `bufref`

```
static CURLcode get_server_message(struct SASL *sasl, struct Curl_easy *data,
                                   struct bufref *out)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `build_message`

```
/* Encode the outgoing SASL message. */
static CURLcode build_message(struct SASL *sasl, struct bufref *msg)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)


## C

### `CANCEL`

```
    "GSASL",
    "CANCEL",
    "FINAL",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CRAM`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CRAMMD5`

```
    "EXTERNAL",
    "CRAMMD5",
    "DIGESTMD5",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLAUTH_BASIC`

```

  if(auth != CURLAUTH_BASIC) {
    unsigned short mechs = SASL_AUTH_NONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLAUTH_BEARER`

```
      mechs |= SASL_MECH_NTLM;
    if(auth & CURLAUTH_BEARER)
      mechs |= SASL_MECH_OAUTHBEARER | SASL_MECH_XOAUTH2;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLAUTH_DIGEST`

```
      mechs |= SASL_MECH_PLAIN | SASL_MECH_LOGIN;
    if(auth & CURLAUTH_DIGEST)
      mechs |= SASL_MECH_DIGEST_MD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLAUTH_GSSAPI`

```
      mechs |= SASL_MECH_OAUTHBEARER | SASL_MECH_XOAUTH2;
    if(auth & CURLAUTH_GSSAPI)
      mechs |= SASL_MECH_GSSAPI;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLAUTH_NTLM`

```
      mechs |= SASL_MECH_DIGEST_MD5;
    if(auth & CURLAUTH_NTLM)
      mechs |= SASL_MECH_NTLM;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  switch(result) {
  case CURLE_BAD_CONTENT_ENCODING:
    /* Cancel dialog */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    if(code != sasl->params->finalcode)
      result = CURLE_LOGIN_DENIED;
    *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  size_t mechlen;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
    failf(data, "Unsupported SASL authentication mechanism");
    result = CURLE_UNSUPPORTED_PROTOCOL;  /* Should not happen */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  if(!len)
    return CURLE_URL_MALFORMAT;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#if defined(USE_NTLM) || defined(USE_GSASL) || defined(USE_KERBEROS5) || \
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and con...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_IMAP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_LDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_POP3`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_O...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
                                         const char *value, size_t len)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Calculate`

```
 *
 * Calculate the required login details for SASL authentication.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Cancel`

```
  case CURLE_BAD_CONTENT_ENCODING:
    /* Cancel dialog */
    result = sasl->params->cancelauth(data, sasl->curmech);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Check`

```
 *
 * Check if we have enough auth data and capabilities to authenticate.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Cleanup`

```
#if defined(USE_KERBEROS5)
  /* Cleanup the gssapi structure */
  if(authused == SASL_MECH_GSSAPI) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Continue`

```
 *
 * Continue the authentication.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Convert`

```
 *
 * Convert a SASL mechanism name into a token.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Create`

```
  case SASL_NTLM:
    /* Create the type-1 message */
    result = Curl_auth_create_ntlm_type1_message(data,
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_cleanup_gssapi`

```
  if(authused == SASL_MECH_GSSAPI) {
    Curl_auth_cleanup_gssapi(&conn->krb5);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_cleanup_ntlm`

```
  if(authused == SASL_MECH_NTLM) {
    Curl_auth_cleanup_ntlm(&conn->ntlm);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_cram_md5_message`

```
    if(!result)
      result = Curl_auth_create_cram_md5_message(&serverdata, conn->user,
                                                 conn->passw...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_digest_md5_message`

```
    if(!result)
      result = Curl_auth_create_digest_md5_message(data, &serverdata,
                                                   conn->user, c...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_external_message`

```
    if(force_ir || data->set.sasl_ir)
      Curl_auth_create_external_message(conn->user, &resp);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_gssapi_security_message`

```
        /* Decode the security challenge and create the response message */
        result = Curl_auth_create_gssapi_security_message(data,
          ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_gssapi_user_message`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_gssapi_user_message(data, conn->user,
                                      ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_login_message`

```
      if(force_ir || data->set.sasl_ir)
        Curl_auth_create_login_message(conn->user, &resp);
    }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_ntlm_type1_message`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_ntlm_type1_message(data,
                                                   ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_ntlm_type3_message`

```
    if(!result)
      result = Curl_auth_create_ntlm_type3_message(data, conn->user,
                                                   conn->passwd, ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_oauth_bearer_message`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_oauth_bearer_message(conn->user,
                                           ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_plain_message`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_plain_message(conn->sasl_authzid,
                                          ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_create_xoauth_bearer_message`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_xoauth_bearer_message(conn->user,
                                          ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_decode_ntlm_type2_message`

```
    if(!result)
      result = Curl_auth_decode_ntlm_type2_message(data, &serverdata,
                                                   &conn->ntlm);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_gsasl_cleanup`

```
  if(authused & (SASL_MECH_SCRAM_SHA_1 | SASL_MECH_SCRAM_SHA_256)) {
    Curl_auth_gsasl_cleanup(&conn->gsasl);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_gsasl_is_supported`

```
    if((enabledmechs & SASL_MECH_SCRAM_SHA_256) &&
       Curl_auth_gsasl_is_supported(data, SASL_MECH_STRING_SCRAM_SHA_256,
                         ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_gsasl_start`

```

      result = Curl_auth_gsasl_start(data, conn->user,
                                     conn->passwd, &conn->gsasl);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_gsasl_token`

```
      if(result == CURLE_OK && (force_ir || data->set.sasl_ir))
        result = Curl_auth_gsasl_token(data, &nullmsg, &conn->gsasl, &resp);
    }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_is_digest_supported`

```
    if((enabledmechs & SASL_MECH_DIGEST_MD5) &&
       Curl_auth_is_digest_supported()) {
      mech = SASL_MECH_STRING_DIGEST_MD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_is_gssapi_supported`

```
#if defined(USE_KERBEROS5)
    if((enabledmechs & SASL_MECH_GSSAPI) && Curl_auth_is_gssapi_supported() &&
       Curl_auth_user_contains_domain(conn->...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_is_ntlm_supported`

```
#ifdef USE_NTLM
    if((enabledmechs & SASL_MECH_NTLM) && Curl_auth_is_ntlm_supported()) {
      mech = SASL_MECH_STRING_NTLM;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_auth_user_contains_domain`

```
    if((enabledmechs & SASL_MECH_GSSAPI) && Curl_auth_is_gssapi_supported() &&
       Curl_auth_user_contains_domain(conn->user)) {
      sasl->mutual...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_base64_decode`

```
    else {
      result = Curl_base64_decode(serverdata, &msg, &msglen);
      if(!result)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_base64_encode`

```

      result = Curl_base64_encode((const char *) Curl_bufref_ptr(msg),
                                  Curl_bufref_len(msg), &base64, &base64len);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_bufref_free`

```
       strlen(mech) + Curl_bufref_len(&resp) > sasl->params->maxirlen)
      Curl_bufref_free(&resp);

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_bufref_init`

```
  Curl_conn_get_host(data, FIRSTSOCKET, &hostname, &disp_hostname, &port);
  Curl_bufref_init(&nullmsg);
  Curl_bufref_init(&resp);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_bufref_len`

```
      Curl_bufref_set(msg, "", 0, NULL);
    else if(!Curl_bufref_len(msg))              /* Explicit empty response. */
      Curl_bufref_set(msg, "="...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_bufref_ptr`

```
    size_t msglen;
    const char *serverdata = (const char *) Curl_bufref_ptr(out);

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_bufref_set`

```
    if(!*serverdata || *serverdata == '=')
      Curl_bufref_set(out, NULL, 0, NULL);
    else {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_conn_get_host`

```

  Curl_conn_get_host(data, FIRSTSOCKET, &hostname, &disp_hostname, &port);
  Curl_bufref_init(&nullmsg);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_easy`

```
 */
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
                    const struct SASLproto *params)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_can_authenticate`

```
/*
 * Curl_sasl_can_authenticate()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_cleanup`

```
/*
 * Curl_sasl_cleanup()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_continue`

```
/*
 * Curl_sasl_continue()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_decode_mech`

```
/*
 * Curl_sasl_decode_mech()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_init`

```
/*
 * Curl_sasl_init()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
/*
 * Curl_sasl_parse_url_auth_option()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Curl_sasl_start`

```
/*
 * Curl_sasl_start()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `can`

```
/*
 * Curl_sasl_can_authenticate()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `cancelauth`

```
    /* Cancel dialog */
    result = sasl->params->cancelauth(data, sasl->curmech);
    newstate = SASL_CANCEL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `capabilities`

```
 *
 * Check if we have enough auth data and capabilities to authenticate.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `case`

```
  switch(sasl->state) {
  case SASL_STOP:
    *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `cfilters`

```
#include "vauth/vauth.h"
#include "cfilters.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `challenge`

```
      if(sasl->mutual_auth) {
        /* Decode the user token challenge and create the optional response
           message */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `change`

```
 *
 * This is the ONLY way to change SASL state!
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `char`

```
static const struct {
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `check`

```
  case SASL_OAUTH2_RESP:
    /* The continuation is optional so check the response code */
    if(code == sasl->params->finalcode) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `cleanup`

```
/*
 * Curl_sasl_cleanup()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `code`

```
/*
 * Curl_sasl_decode_mech()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `conn`

```
 *
 * conn     [in]     - The connection data.
 * authused [in]     - The authentication mechanism used.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `connectdata`

```
 */
void Curl_sasl_cleanup(struct connectdata *conn, unsigned short authused)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `connection`

```
 *
 * conn     [in]     - The connection data.
 * authused [in]     - The authentication mechanism used.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `const`

```
/* Supported mechanisms */
static const struct {
  const char    *name;  /* Name */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `contauth`

```
    if(!result)
      result = sasl->params->contauth(data, sasl->curmech, &resp);
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `contcode`

```
  if(sasl->state != SASL_CANCEL && sasl->state != SASL_OAUTH2_RESP &&
     code != sasl->params->contcode) {
    *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `continuation`

```

      /* Failures maybe sent by the server as continuations for OAUTHBEARER */
      newstate = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `continuations`

```

      /* Failures maybe sent by the server as continuations for OAUTHBEARER */
      newstate = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `convert`

```
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl,...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `create`

```
    if(force_ir || data->set.sasl_ir)
      Curl_auth_create_external_message(conn->user, &resp);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `credentials`

```
{
  /* Have credentials been provided? */
  if(data->state.aptr.user)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_base64`

```

#include "curl_base64.h"
#include "curl_md5.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_free`

```
      if(!result)
        Curl_bufref_set(out, msg, msglen, curl_free);
    }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_hmac`

```
#include "vtls/vtls.h"
#include "curl_hmac.h"
#include "curl_sasl.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_md5`

```
#include "curl_base64.h"
#include "curl_md5.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_sasl`

```
#include "curl_hmac.h"
#include "curl_sasl.h"
#include "warnless.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `curmech`

```
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = NULL;            /* No mechanism yet. */
  sasl->authmechs = SASL_AUTH_NONE...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## D

### `DEBUGBUILD`

```
{
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `DIGEST`

```
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `DIGESTMD5`

```
    "CRAMMD5",
    "DIGESTMD5",
    "DIGESTMD5_RESP",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `DIGESTMD5_RESP`

```
    "DIGESTMD5",
    "DIGESTMD5_RESP",
    "NTLM",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Decode`

```
  case SASL_NTLM_TYPE2MSG:
    /* Decode the type-2 message */
    result = get_server_message(sasl, data, &serverdata);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Default`

```
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->prefmech = params->defmechs; /* Default preferred mechanisms *...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Digest`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Draft`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `decreasing`

```

  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `default`

```
    /* If some usable http authentication options have been set, determine
       new defaults from them. */
    if(auth & CURLAUTH_BASIC)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `defaults`

```
    /* If some usable http authentication options have been set, determine
       new defaults from them. */
    if(auth & CURLAUTH_BASIC)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `defmechs`

```
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->prefmech = params->defmechs; /* Default preferred mechanisms *...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `dependent`

```

  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `details`

```
 *
 * Calculate the required login details for SASL authentication.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `determine`

```

    /* If some usable http authentication options have been set, determine
       new defaults from them. */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `dialog`

```
  case CURLE_BAD_CONTENT_ENCODING:
    /* Cancel dialog */
    result = sasl->params->cancelauth(data, sasl->curmech);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `disp_hostname`

```
  saslstate state2 = SASL_FINAL;
  const char *hostname, *disp_hostname;
  int port;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `done`

```
    if(code == sasl->params->finalcode) {
      /* Final response was received so we are done */
      *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `draft`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)


## E

### `EXTERNAL`

```
  { "GSSAPI",       6,  SASL_MECH_GSSAPI },
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
  { "NTLM",         4,  SASL_MECH_NTLM },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Empty`

```
  if(sasl->params->flags & SASL_FLAG_BASE64) {
    if(!Curl_bufref_ptr(msg))                   /* Empty message. */
      Curl_bufref_set(msg, "", 0, ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Encode`

```

/* Encode the outgoing SASL message. */
static CURLcode build_message(struct SASL *sasl, struct bufref *msg)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Explicit`

```
      Curl_bufref_set(msg, "", 0, NULL);
    else if(!Curl_bufref_len(msg))              /* Explicit empty response. */
      Curl_bufref_set(msg, "="...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `effective`

```
 * maxlen [in]     - Maximum mechanism string length.
 * len    [out]    - If not NULL, effective name length.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `else`

```
    sasl->prefmech = SASL_AUTH_DEFAULT;
  else {
    unsigned short mechbit = Curl_sasl_decode_mech(value, len, &mechlen);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `empty`

```
      Curl_bufref_set(msg, "", 0, NULL);
    else if(!Curl_bufref_len(msg))              /* Explicit empty response. */
      Curl_bufref_set(msg, "="...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `enabled`

```
  struct connectdata *conn = data->conn;
  unsigned short enabledmechs;
  const char *mech = NULL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `enabledmechs`

```
  struct connectdata *conn = data->conn;
  unsigned short enabledmechs;
  const char *mech = NULL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `endif`

```
  }
#endif

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `enough`

```
 *
 * Check if we have enough auth data and capabilities to authenticate.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `error`

```
  default:
    newstate = SASL_STOP;    /* Stop on error */
    *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `external`

```
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only) */
  sasl->force_ir = FALSE;          /* Respect external option */

```

[↑ Back to docs](curl_sasl_c_docs.md)


## F

### `FALSE`

```
  if(sasl->resetprefs) {
    sasl->resetprefs = FALSE;
    sasl->prefmech = SASL_AUTH_NONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `FINAL`

```
    "CANCEL",
    "FINAL",
    /* LAST */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `FIRSTSOCKET`

```

  Curl_conn_get_host(data, FIRSTSOCKET, &hostname, &disp_hostname, &port);
  Curl_bufref_init(&nullmsg);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Failures`

```

      /* Failures maybe sent by the server as continuations for OAUTHBEARER */
      newstate = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Final`

```
    if(code == sasl->params->finalcode) {
      /* Final response was received so we are done */
      *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Flag`

```
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
} mechtable[] = {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Framework`

```
 * RFC7677 SCRAM-SHA-256 authentication
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `failf`

```
  default:
    failf(data, "Unsupported SASL authentication mechanism");
    result = CURLE_UNSUPPORTED_PROTOCOL;  /* Should not happen */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `files`

```
#include "sendf.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `finalcode`

```
  if(sasl->state == SASL_FINAL) {
    if(code != sasl->params->finalcode)
      result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `flags`

```
  result = sasl->params->getmessage(data, out);
  if(!result && (sasl->params->flags & SASL_FLAG_BASE64)) {
    unsigned char *msg;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `for`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `force_ir`

```
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only) */
  sasl->force_ir = FALSE;          /* Respect external option */

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `from`

```
    /* If some usable http authentication options have been set, determine
       new defaults from them. */
    if(auth & CURLAUTH_BASIC)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `functions`

```
 * This is used to cleanup any libraries or curl modules used by the sasl
 * functions.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `future`

```
  Curl_bufref_init(&resp);
  sasl->force_ir = force_ir;    /* Latch for future use */
  sasl->authused = 0;           /* No mechanism used yet */
```

[↑ Back to docs](curl_sasl_c_docs.md)


## G

### `GSASL`

```

#if defined(USE_GSASL)
  /* Cleanup the GSASL structure */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `GSSAPI`

```
  { "DIGEST-MD5",   10, SASL_MECH_DIGEST_MD5 },
  { "GSSAPI",       6,  SASL_MECH_GSSAPI },
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `GSSAPI_NO_DATA`

```
    "GSSAPI_TOKEN",
    "GSSAPI_NO_DATA",
    "OAUTH2",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `GSSAPI_TOKEN`

```
    "GSSAPI",
    "GSSAPI_TOKEN",
    "GSSAPI_NO_DATA",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Get`

```
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl,...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `get_server_message`

```
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl, struct Curl_easy *data,
            ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `getmessage`

```

  result = sasl->params->getmessage(data, out);
  if(!result && (sasl->params->flags & SASL_FLAG_BASE64)) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `gsasl`

```
  if(authused & (SASL_MECH_SCRAM_SHA_1 | SASL_MECH_SCRAM_SHA_256)) {
    Curl_auth_gsasl_cleanup(&conn->gsasl);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `gssapi`

```
#if defined(USE_KERBEROS5)
  /* Cleanup the gssapi structure */
  if(authused == SASL_MECH_GSSAPI) {
```

[↑ Back to docs](curl_sasl_c_docs.md)


## H

### `Have`

```
{
  /* Have credentials been provided? */
  if(data->state.aptr.user)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `happen`

```
    failf(data, "Unsupported SASL authentication mechanism");
    result = CURLE_UNSUPPORTED_PROTOCOL;  /* Should not happen */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `host`

```
  saslstate state2 = SASL_FINAL;
  const char *hostname, *disp_hostname;
  int port;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `hostname`

```
  saslstate state2 = SASL_FINAL;
  const char *hostname, *disp_hostname;
  int port;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `httpauth`

```
{
  unsigned long auth = data->set.httpauth;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)


## I

### `ISDIGIT`

```
      c = ptr[mechtable[i].len];
      if(!ISUPPER(c) && !ISDIGIT(c) && c != '-' && c != '_')
        return mechtable[i].bit;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ISUPPER`

```
      c = ptr[mechtable[i].len];
      if(!ISUPPER(c) && !ISDIGIT(c) && c != '-' && c != '_')
        return mechtable[i].bit;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Initializes`

```
 *
 * Initializes the SASL structure.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ifdef`

```
#endif
#ifdef USE_GSASL
    if((enabledmechs & SASL_MECH_SCRAM_SHA_256) &&
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ifndef`

```
#endif
#ifndef CURL_DISABLE_DIGEST_AUTH
    if((enabledmechs & SASL_MECH_DIGEST_MD5) &&
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `infof`

```
  if(sasl->state != newstate)
    infof(data, "SASL %p state change from %s to %s",
          (void *)sasl, names[sasl->state], names[newstate]);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `initial`

```
  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
  if...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `into`

```
 *
 * Convert a SASL mechanism name into a token.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Keep`

```
  case SASL_DIGESTMD5_RESP:
    /* Keep response NULL to output an empty line. */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `known`

```
  sasl->curmech = NULL;            /* No mechanism yet. */
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->pre...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `krb5`

```
  if(authused == SASL_MECH_GSSAPI) {
    Curl_auth_cleanup_gssapi(&conn->krb5);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)


## L

### `LAST`

```
    "FINAL",
    /* LAST */
  };
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `LOGIN`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `LOGIN_PASSWD`

```
    "LOGIN",
    "LOGIN_PASSWD",
    "EXTERNAL",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Latch`

```
  Curl_bufref_init(&resp);
  sasl->force_ir = force_ir;    /* Latch for future use */
  sasl->authused = 0;           /* No mechanism used yet */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Layer`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `last`

```
#include "sendf.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `len`

```
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `length`

```
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `libraries`

```
 *
 * This is used to cleanup any libraries or curl modules used by the sasl
 * functions.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `line`

```
  case SASL_DIGESTMD5_RESP:
    /* Keep response NULL to output an empty line. */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `list`

```
  case SASL_CANCEL:
    /* Remove the offending mechanism from the supported list */
    sasl->authmechs ^= sasl->authused;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `login`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `long`

```
{
  unsigned long auth = data->set.httpauth;

```

[↑ Back to docs](curl_sasl_c_docs.md)


## M

### `MD5`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Maximum`

```
 * ptr    [in]     - The mechanism string.
 * maxlen [in]     - Maximum mechanism string length.
 * len    [out]    - If not NULL, effective name leng...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Mechanism`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Mechanisms`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `match`

```
 *
 * Returns the SASL mechanism token or 0 if no match.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `maxirlen`

```

    if(sasl->params->maxirlen &&
       strlen(mech) + Curl_bufref_len(&resp) > sasl->params->maxirlen)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `maxlen`

```
 * ptr    [in]     - The mechanism string.
 * maxlen [in]     - Maximum mechanism string length.
 * len    [out]    - If not NULL, effective name leng...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `maybe`

```

      /* Failures maybe sent by the server as continuations for OAUTHBEARER */
      newstate = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mech`

```

/* Supported mechanisms */
static const struct {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechanism`

```

/* Supported mechanisms */
static const struct {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechanisms`

```

/* Supported mechanisms */
static const struct {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechbit`

```
  else {
    unsigned short mechbit = Curl_sasl_decode_mech(value, len, &mechlen);
    if(mechbit && mechlen == len)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechlen`

```
  CURLcode result = CURLE_OK;
  size_t mechlen;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechs`

```
  sasl->curmech = NULL;            /* No mechanism yet. */
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->pre...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mechtable`

```
  unsigned short bit;   /* Flag bit */
} mechtable[] = {
  { "LOGIN",        5,  SASL_MECH_LOGIN },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `memcmp`

```
    if(maxlen >= mechtable[i].len &&
       !memcmp(ptr, mechtable[i].name, mechtable[i].len)) {
      if(len)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `message`

```
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl,...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `modules`

```
 *
 * This is used to cleanup any libraries or curl modules used by the sasl
 * functions.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `msg`

```
  if(!result && (sasl->params->flags & SASL_FLAG_BASE64)) {
    unsigned char *msg;
    size_t msglen;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `msglen`

```
    unsigned char *msg;
    size_t msglen;
    const char *serverdata = (const char *) Curl_bufref_ptr(out);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `murchison`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mutual`

```
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `mutual_auth`

```
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## N

### `NTLM`

```
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `NTLM_TYPE2MSG`

```
    "NTLM",
    "NTLM_TYPE2MSG",
    "GSSAPI",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `NULL`

```
  { "SCRAM-SHA-256",13, SASL_MECH_SCRAM_SHA_256 },
  { ZERO_NULL,      0,  0 }
};
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Name`

```
static const struct {
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Not`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `name`

```
static const struct {
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `names`

```
  /* for debug purposes */
  static const char * const names[]={
    "STOP",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `new`

```
    /* If some usable http authentication options have been set, determine
       new defaults from them. */
    if(auth & CURLAUTH_BASIC)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `newstate`

```
static void sasl_state(struct SASL *sasl, struct Curl_easy *data,
                       saslstate newstate)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `not`

```
 * maxlen [in]     - Maximum mechanism string length.
 * len    [out]    - If not NULL, effective name length.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ntlm`

```
  if(authused == SASL_MECH_NTLM) {
    Curl_auth_cleanup_ntlm(&conn->ntlm);
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `nullmsg`

```
  const char *oauth_bearer = data->set.str[STRING_BEARER];
  struct bufref nullmsg;

```

[↑ Back to docs](curl_sasl_c_docs.md)


## O

### `OAUTH2`

```
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `OAUTH2_RESP`

```
    "OAUTH2",
    "OAUTH2_RESP",
    "GSASL",
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `OAUTHBEARER`

```
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
  { "SCRAM-SHA-1",  11, SASL_MECH_SCRAM_SHA_1 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `OAuth`

```
 * RFC7677 SCRAM-SHA-256 authentication
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ONLY`

```
 *
 * This is the ONLY way to change SASL state!
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `oauth_bearer`

```
#endif
  const char *oauth_bearer = data->set.str[STRING_BEARER];
  struct bufref nullmsg;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `offending`

```
  case SASL_CANCEL:
    /* Remove the offending mechanism from the supported list */
    sasl->authmechs ^= sasl->authused;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `only`

```
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `option`

```
/*
 * Curl_sasl_parse_url_auth_option()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `optional`

```
      if(sasl->mutual_auth) {
        /* Decode the user token challenge and create the optional response
           message */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `options`

```
 *
 * Parse the URL login options.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `order`

```
#include "sendf.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `out`

```
 * maxlen [in]     - Maximum mechanism string length.
 * len    [out]    - If not NULL, effective name length.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `outgoing`

```

/* Encode the outgoing SASL message. */
static CURLcode build_message(struct SASL *sasl, struct bufref *msg)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `output`

```
  case SASL_DIGESTMD5_RESP:
    /* Keep response NULL to output an empty line. */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)


## P

### `PLAIN`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC5802 SCRAM-SHA-1 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Parse`

```
 *
 * Parse the URL login options.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `parameters`

```

  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `params`

```
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
                    const struct SASLproto *params)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `parsing`

```
  sasl->authused = SASL_AUTH_NONE; /* The authentication mechanism used */
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `passwd`

```
     security, as well as the initial response where appropriate */
  if((enabledmechs & SASL_MECH_EXTERNAL) && !conn->passwd[0]) {
    mech = SASL_ME...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `password`

```

  /* EXTERNAL can authenticate without a username and/or password */
  if(sasl->authmechs & sasl->prefmech & SASL_MECH_EXTERNAL)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `port`

```

/* Supported mechanisms */
static const struct {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `preferred`

```
  sasl->authmechs = SASL_AUTH_NONE; /* No known authentication mechanism yet */
  sasl->prefmech = params->defmechs; /* Default preferred mechanisms *...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `prefmech`

```
    sasl->resetprefs = FALSE;
    sasl->prefmech = SASL_AUTH_NONE;
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `progress`

```
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
                         bool force_ir, saslprogress *progress)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `protocol`

```

  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `protocols`

```
}
#endif /* protocols are enabled that use SASL */

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `provided`

```
{
  /* Have credentials been provided? */
  if(data->state.aptr.user)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `ptr`

```
 *
 * ptr    [in]     - The mechanism string.
 * maxlen [in]     - Maximum mechanism string length.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `purposes`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
  static const char * const names[]={
```

[↑ Back to docs](curl_sasl_c_docs.md)


## R

### `RFC2195`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC2617`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC2831`

```
 * RFC2617 Basic and Digest Access Authentication
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC4422`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC4616`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC5802 SCRAM-SHA-1 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC5802`

```
 * RFC4616 PLAIN authentication
 * RFC5802 SCRAM-SHA-1 authentication
 * RFC7677 SCRAM-SHA-256 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC6749`

```
 * RFC7677 SCRAM-SHA-256 authentication
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC7628`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `RFC7677`

```
 * RFC5802 SCRAM-SHA-1 authentication
 * RFC7677 SCRAM-SHA-256 authentication
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Remove`

```
  case SASL_CANCEL:
    /* Remove the offending mechanism from the supported list */
    sasl->authmechs ^= sasl->authused;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Reset`

```
  sasl->authused = SASL_AUTH_NONE; /* The authentication mechanism used */
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Respect`

```
  sasl->mutual_auth = FALSE;       /* No mutual authentication (GSSAPI only) */
  sasl->force_ir = FALSE;          /* Respect external option */

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Returns`

```
 *
 * Returns the SASL mechanism token or 0 if no match.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `required`

```
 *
 * Calculate the required login details for SASL authentication.
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `resetprefs`

```

  if(sasl->resetprefs) {
    sasl->resetprefs = FALSE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `resp`

```
      Curl_bufref_set(msg, "", 0, NULL);
    else if(!Curl_bufref_len(msg))              /* Explicit empty response. */
      Curl_bufref_set(msg, "="...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `response`

```
      Curl_bufref_set(msg, "", 0, NULL);
    else if(!Curl_bufref_len(msg))              /* Explicit empty response. */
      Curl_bufref_set(msg, "="...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  size_t mechlen;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `return`

```
      if(maxlen == mechtable[i].len)
        return mechtable[i].bit;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `running`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## S

### `SASL`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_AUTH_DEFAULT`

```
  if(!strncmp(value, "*", len))
    sasl->prefmech = SASL_AUTH_DEFAULT;
  else {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_AUTH_NONE`

```
    sasl->resetprefs = FALSE;
    sasl->prefmech = SASL_AUTH_NONE;
  }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_CANCEL`

```

  if(sasl->state != SASL_CANCEL && sasl->state != SASL_OAUTH2_RESP &&
     code != sasl->params->contcode) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_CRAMMD5`

```
      mech = SASL_MECH_STRING_CRAM_MD5;
      state1 = SASL_CRAMMD5;
      sasl->authused = SASL_MECH_CRAM_MD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_DIGESTMD5`

```
      mech = SASL_MECH_STRING_DIGEST_MD5;
      state1 = SASL_DIGESTMD5;
      sasl->authused = SASL_MECH_DIGEST_MD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_DIGESTMD5_RESP`

```
    if(!result && (sasl->params->flags & SASL_FLAG_BASE64))
      newstate = SASL_DIGESTMD5_RESP;
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_DONE`

```
      result = CURLE_LOGIN_DENIED;
    *progress = SASL_DONE;
    sasl_state(sasl, data, SASL_STOP);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_EXTERNAL`

```
    mech = SASL_MECH_STRING_EXTERNAL;
    state1 = SASL_EXTERNAL;
    sasl->authused = SASL_MECH_EXTERNAL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_FINAL`

```
  saslstate state1 = SASL_STOP;
  saslstate state2 = SASL_FINAL;
  const char *hostname, *disp_hostname;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_FLAG_BASE64`

```
  result = sasl->params->getmessage(data, out);
  if(!result && (sasl->params->flags & SASL_FLAG_BASE64)) {
    unsigned char *msg;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_GSASL`

```
      sasl->authused = SASL_MECH_SCRAM_SHA_256;
      state1 = SASL_GSASL;
      state2 = SASL_GSASL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_GSSAPI`

```
      mech = SASL_MECH_STRING_GSSAPI;
      state1 = SASL_GSSAPI;
      state2 = SASL_GSSAPI_TOKEN;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_GSSAPI_NO_DATA`

```
                                                      &resp);
        newstate = SASL_GSSAPI_NO_DATA;
      }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_GSSAPI_TOKEN`

```
      state1 = SASL_GSSAPI;
      state2 = SASL_GSSAPI_TOKEN;
      sasl->authused = SASL_MECH_GSSAPI;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_IDLE`

```
  enabledmechs = sasl->authmechs & sasl->prefmech;
  *progress = SASL_IDLE;

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_INPROGRESS`

```
    if(!result) {
      *progress = SASL_INPROGRESS;
      sasl_state(sasl, data, Curl_bufref_ptr(&resp) ? state2 : state1);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_LOGIN`

```
      mech = SASL_MECH_STRING_LOGIN;
      state1 = SASL_LOGIN;
      state2 = SASL_LOGIN_PASSWD;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_LOGIN_PASSWD`

```
      state1 = SASL_LOGIN;
      state2 = SASL_LOGIN_PASSWD;
      sasl->authused = SASL_MECH_LOGIN;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_CRAM_MD5`

```
  { "PLAIN",        5,  SASL_MECH_PLAIN },
  { "CRAM-MD5",     8,  SASL_MECH_CRAM_MD5 },
  { "DIGEST-MD5",   10, SASL_MECH_DIGEST_MD5 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_DIGEST_MD5`

```
  { "CRAM-MD5",     8,  SASL_MECH_CRAM_MD5 },
  { "DIGEST-MD5",   10, SASL_MECH_DIGEST_MD5 },
  { "GSSAPI",       6,  SASL_MECH_GSSAPI },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_EXTERNAL`

```
  { "GSSAPI",       6,  SASL_MECH_GSSAPI },
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
  { "NTLM",         4,  SASL_MECH_NTLM },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_GSSAPI`

```
  { "DIGEST-MD5",   10, SASL_MECH_DIGEST_MD5 },
  { "GSSAPI",       6,  SASL_MECH_GSSAPI },
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_LOGIN`

```
} mechtable[] = {
  { "LOGIN",        5,  SASL_MECH_LOGIN },
  { "PLAIN",        5,  SASL_MECH_PLAIN },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_NTLM`

```
  { "EXTERNAL",     8,  SASL_MECH_EXTERNAL },
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_OAUTHBEARER`

```
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
  { "SCRAM-SHA-1",  11, SASL_MECH_SCRAM_SHA_1 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_PLAIN`

```
  { "LOGIN",        5,  SASL_MECH_LOGIN },
  { "PLAIN",        5,  SASL_MECH_PLAIN },
  { "CRAM-MD5",     8,  SASL_MECH_CRAM_MD5 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_SCRAM_SHA_1`

```
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
  { "SCRAM-SHA-1",  11, SASL_MECH_SCRAM_SHA_1 },
  { "SCRAM-SHA-256",13, SASL_MECH_SCRAM_SHA_256 },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_SCRAM_SHA_256`

```
  { "SCRAM-SHA-1",  11, SASL_MECH_SCRAM_SHA_1 },
  { "SCRAM-SHA-256",13, SASL_MECH_SCRAM_SHA_256 },
  { ZERO_NULL,      0,  0 }
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_CRAM_MD5`

```
    else if(enabledmechs & SASL_MECH_CRAM_MD5) {
      mech = SASL_MECH_STRING_CRAM_MD5;
      state1 = SASL_CRAMMD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_DIGEST_MD5`

```
       Curl_auth_is_digest_supported()) {
      mech = SASL_MECH_STRING_DIGEST_MD5;
      state1 = SASL_DIGESTMD5;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_EXTERNAL`

```
  if((enabledmechs & SASL_MECH_EXTERNAL) && !conn->passwd[0]) {
    mech = SASL_MECH_STRING_EXTERNAL;
    state1 = SASL_EXTERNAL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_GSSAPI`

```
      sasl->mutual_auth = FALSE;
      mech = SASL_MECH_STRING_GSSAPI;
      state1 = SASL_GSSAPI;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_LOGIN`

```
    else if(enabledmechs & SASL_MECH_LOGIN) {
      mech = SASL_MECH_STRING_LOGIN;
      state1 = SASL_LOGIN;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_NTLM`

```
    if((enabledmechs & SASL_MECH_NTLM) && Curl_auth_is_ntlm_supported()) {
      mech = SASL_MECH_STRING_NTLM;
      state1 = SASL_NTLM;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_OAUTHBEARER`

```
    if((enabledmechs & SASL_MECH_OAUTHBEARER) && oauth_bearer) {
      mech = SASL_MECH_STRING_OAUTHBEARER;
      state1 = SASL_OAUTH2;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_PLAIN`

```
    else if(enabledmechs & SASL_MECH_PLAIN) {
      mech = SASL_MECH_STRING_PLAIN;
      state1 = SASL_PLAIN;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_SCRAM_SHA_1`

```
    else if((enabledmechs & SASL_MECH_SCRAM_SHA_1) &&
            Curl_auth_gsasl_is_supported(data, SASL_MECH_STRING_SCRAM_SHA_1,
                   ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_SCRAM_SHA_256`

```
    if((enabledmechs & SASL_MECH_SCRAM_SHA_256) &&
       Curl_auth_gsasl_is_supported(data, SASL_MECH_STRING_SCRAM_SHA_256,
                         ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_STRING_XOAUTH2`

```
    else if((enabledmechs & SASL_MECH_XOAUTH2) && oauth_bearer) {
      mech = SASL_MECH_STRING_XOAUTH2;
      state1 = SASL_OAUTH2;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_MECH_XOAUTH2`

```
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_NTLM`

```
      mech = SASL_MECH_STRING_NTLM;
      state1 = SASL_NTLM;
      state2 = SASL_NTLM_TYPE2MSG;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_NTLM_TYPE2MSG`

```
      state1 = SASL_NTLM;
      state2 = SASL_NTLM_TYPE2MSG;
      sasl->authused = SASL_MECH_NTLM;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_OAUTH2`

```
      mech = SASL_MECH_STRING_OAUTHBEARER;
      state1 = SASL_OAUTH2;
      state2 = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_OAUTH2_RESP`

```
      state1 = SASL_OAUTH2;
      state2 = SASL_OAUTH2_RESP;
      sasl->authused = SASL_MECH_OAUTHBEARER;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_PLAIN`

```
      mech = SASL_MECH_STRING_PLAIN;
      state1 = SASL_PLAIN;
      sasl->authused = SASL_MECH_PLAIN;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASL_STOP`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SASLproto`

```
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
                    const struct SASLproto *params)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SCRAM`

```
 * RFC4616 PLAIN authentication
 * RFC5802 SCRAM-SHA-1 authentication
 * RFC7677 SCRAM-SHA-256 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SHA`

```
 * RFC4616 PLAIN authentication
 * RFC5802 SCRAM-SHA-1 authentication
 * RFC7677 SCRAM-SHA-256 authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `STOP`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `STRING_BEARER`

```
#endif
  const char *oauth_bearer = data->set.str[STRING_BEARER];
  struct bufref nullmsg;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `STRING_SERVICE_NAME`

```
#if defined(USE_KERBEROS5) || defined(USE_NTLM)
  const char *service = data->set.str[STRING_SERVICE_NAME] ?
    data->set.str[STRING_SERVICE_NAME] :
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Security`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Set`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Should`

```
    failf(data, "Unsupported SASL authentication mechanism");
    result = CURLE_UNSUPPORTED_PROTOCOL;  /* Should not happen */
    break;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Simple`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Start`

```

    /* Start an alternative SASL authentication */
    return Curl_sasl_start(sasl, data, sasl->force_ir, progress);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Stop`

```
  default:
    newstate = SASL_STOP;    /* Stop on error */
    *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Supported`

```

/* Supported mechanisms */
static const struct {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sasl`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sasl_authzid`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_plain_message(conn->sasl_authzid,
                                          ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sasl_ir`

```

    if(force_ir || data->set.sasl_ir)
      Curl_auth_create_external_message(conn->user, &resp);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sasl_state`

```
/*
 * sasl_state()
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `saslprogress`

```
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
                         bool force_ir, saslprogress *progress)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `saslstate`

```
static void sasl_state(struct SASL *sasl, struct Curl_easy *data,
                       saslstate newstate)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `security`

```
  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
  if...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sendauth`

```
    if(!result)
      result = sasl->params->sendauth(data, mech, &resp);

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sendf`

```
#include "strtok.h"
#include "sendf.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sending`

```
    else if(code == sasl->params->contcode) {
      /* Acknowledge the continuation by sending a 0x01 response. */
      Curl_bufref_set(&resp, "\x01"...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `sent`

```

      /* Failures maybe sent by the server as continuations for OAUTHBEARER */
      newstate = SASL_OAUTH2_RESP;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `server`

```
  !defined(CURL_DISABLE_DIGEST_AUTH)
/* Get the SASL server message and convert it to binary. */
static CURLcode get_server_message(struct SASL *sasl,...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `serverdata`

```
    size_t msglen;
    const char *serverdata = (const char *) Curl_bufref_ptr(out);

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `service`

```
#if defined(USE_KERBEROS5) || defined(USE_NTLM)
  const char *service = data->set.str[STRING_SERVICE_NAME] ?
    data->set.str[STRING_SERVICE_NAME] :
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `short`

```
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
} mechtable[] = {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `size_t`

```
  const char    *name;  /* Name */
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `some`

```

    /* If some usable http authentication options have been set, determine
       new defaults from them. */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `state`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `state1`

```
  struct bufref resp;
  saslstate state1 = SASL_STOP;
  saslstate state2 = SASL_FINAL;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `state2`

```
  saslstate state1 = SASL_STOP;
  saslstate state2 = SASL_FINAL;
  const char *hostname, *disp_hostname;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `static`

```
/* Supported mechanisms */
static const struct {
  const char    *name;  /* Name */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `string`

```
 *
 * ptr    [in]     - The mechanism string.
 * maxlen [in]     - Maximum mechanism string length.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `strlen`

```
    if(sasl->params->maxirlen &&
       strlen(mech) + Curl_bufref_len(&resp) > sasl->params->maxirlen)
      Curl_bufref_free(&resp);
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `strncmp`

```

  if(!strncmp(value, "*", len))
    sasl->prefmech = SASL_AUTH_DEFAULT;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `strtok`

```
#include "warnless.h"
#include "strtok.h"
#include "sendf.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `struct`

```
/* Supported mechanisms */
static const struct {
  const char    *name;  /* Name */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `structure`

```
#if defined(USE_KERBEROS5)
  /* Cleanup the gssapi structure */
  if(authused == SASL_MECH_GSSAPI) {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `supported`

```

  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `switch`

```

  switch(sasl->state) {
  case SASL_STOP:
```

[↑ Back to docs](curl_sasl_c_docs.md)


## T

### `TRUE`

```
  sasl->authused = SASL_AUTH_NONE; /* The authentication mechanism used */
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `that`

```
}
#endif /* protocols are enabled that use SASL */

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `them`

```
    /* If some usable http authentication options have been set, determine
       new defaults from them. */
    if(auth & CURLAUTH_BASIC)
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `token`

```
 *
 * Convert a SASL mechanism name into a token.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `txt`

```
 * RFC7628 A Set of SASL Mechanisms for OAuth
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `type`

```
      if(force_ir || data->set.sasl_ir)
        result = Curl_auth_create_ntlm_type1_message(data,
                                                   ...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## U

### `URL`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `USE_GSASL`

```

#if defined(USE_GSASL)
  /* Cleanup the GSASL structure */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `USE_KERBEROS5`

```

#if defined(USE_KERBEROS5)
  /* Cleanup the gssapi structure */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `USE_NTLM`

```

#if defined(USE_NTLM)
  /* Cleanup the NTLM structure */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `USE_OPENLDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `Unsupported`

```
  default:
    failf(data, "Unsupported SASL authentication mechanism");
    result = CURLE_UNSUPPORTED_PROTOCOL;  /* Should not happen */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `unsigned`

```
  size_t         len;   /* Name length */
  unsigned short bit;   /* Flag bit */
} mechtable[] = {
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `upon`

```
  sasl->authused = SASL_AUTH_NONE; /* The authentication mechanism used */
  sasl->resetprefs = TRUE;         /* Reset prefmech upon AUTH parsing. */
...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"

```

[↑ Back to docs](curl_sasl_c_docs.md)

### `usable`

```

    /* If some usable http authentication options have been set, determine
       new defaults from them. */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `used`

```
 *
 * This is used to cleanup any libraries or curl modules used by the sasl
 * functions.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `user`

```
  /* Have credentials been provided? */
  if(data->state.aptr.user)
    return TRUE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `username`

```

  /* EXTERNAL can authenticate without a username and/or password */
  if(sasl->authmechs & sasl->prefmech & SASL_MECH_EXTERNAL)
```

[↑ Back to docs](curl_sasl_c_docs.md)


## V

### `value`

```
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
                                         const char *value, size_t len)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `vauth`

```
#include "curl_md5.h"
#include "vauth/vauth.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `void`

```
 */
void Curl_sasl_cleanup(struct connectdata *conn, unsigned short authused)
{
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `vtls`

```
#include "cfilters.h"
#include "vtls/vtls.h"
#include "curl_hmac.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `warnless`

```
#include "curl_sasl.h"
#include "warnless.h"
#include "strtok.h"
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `was`

```
    if(code == sasl->params->finalcode) {
      /* Final response was received so we are done */
      *progress = SASL_DONE;
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `way`

```
 *
 * This is the ONLY way to change SASL state!
 */
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `well`

```
  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
  if...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `where`

```
  /* Calculate the supported authentication mechanism, by decreasing order of
     security, as well as the initial response where appropriate */
  if...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `without`

```

  /* EXTERNAL can authenticate without a username and/or password */
  if(sasl->authmechs & sasl->prefmech & SASL_MECH_EXTERNAL)
```

[↑ Back to docs](curl_sasl_c_docs.md)


## X

### `XOAUTH2`

```
  { "NTLM",         4,  SASL_MECH_NTLM },
  { "XOAUTH2",      7,  SASL_MECH_XOAUTH2 },
  { "OAUTHBEARER",  11, SASL_MECH_OAUTHBEARER },
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `x01`

```
    else if(code == sasl->params->contcode) {
      /* Acknowledge the continuation by sending a 0x01 response. */
      Curl_bufref_set(&resp, "\x01"...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `yet`

```
  sasl->params = params;           /* Set protocol dependent parameters */
  sasl->state = SASL_STOP;         /* Not yet running */
  sasl->curmech = ...
```

[↑ Back to docs](curl_sasl_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_c_docs.md)


## Z

### `ZERO_NULL`

```
  { "SCRAM-SHA-256",13, SASL_MECH_SCRAM_SHA_256 },
  { ZERO_NULL,      0,  0 }
};
```

[↑ Back to docs](curl_sasl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
