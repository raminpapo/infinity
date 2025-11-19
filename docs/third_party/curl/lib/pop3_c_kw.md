# Keywords Index: pop3.c

**Source:** `third_party/curl/lib/pop3.c`
**Total Keywords:** 500

---


## A

### `ACAP`

```
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_c_docs.md)

### `API`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC5034 POP3 SASL Authentication Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `APOP`

```
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and various...
```

[↑ Back to docs](pop3_c_docs.md)

### `AUTH`

```
  pop3_get_message,     /* Get SASL response message */
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',          ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Access`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `Additionally`

```
     the eob so the server will have prefixed it with an extra dot which we
     need to strip out. Additionally the marker could of course be spread ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Advance`

```

      /* Advance past the SASL keyword */
      line += 5;
```

[↑ Back to docs](pop3_c_docs.md)

### `Allocate`

```

/* Allocate and initialize the POP3 struct for the current Curl_easy if
   required */
```

[↑ Back to docs](pop3_c_docs.md)

### `Are`

```

  /* Are we processing CAPA command responses? */
  if(pop3c->state == POP3_CAPA) {
```

[↑ Back to docs](pop3_c_docs.md)

### `Authenticated`

```
    case SASL_DONE:
      pop3_state(data, POP3_STOP);  /* Authenticated */
      break;
```

[↑ Back to docs](pop3_c_docs.md)

### `Authentication`

```
 *
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
```

[↑ Back to docs](pop3_c_docs.md)

### `Authorization`

```
 * RFC5034 POP3 SASL Authentication Mechanism
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](pop3_c_docs.md)

### `according`

```
 *
 * This is the actual DO function for POP3. Get a message/listing according to
 * the options previously setup.
```

[↑ Back to docs](pop3_c_docs.md)

### `action`

```
 *
 * Performs the quit action prior to sclose() be called.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `actual`

```

  /* But since this initial CR LF pair is not part of the actual body, we set
     the strip counter here so that these bytes will not be delivered. ...
```

[↑ Back to docs](pop3_c_docs.md)

### `actually`

```
    if(pp->overflow) {
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be a...
```

[↑ Back to docs](pop3_c_docs.md)

### `additional`

```
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be additional "headers" aft...
```

[↑ Back to docs](pop3_c_docs.md)

### `after`

```
      break;
    case SASL_IDLE:            /* No mechanism left after cancellation */
#ifndef CURL_DISABLE_DIGEST_AUTH
```

[↑ Back to docs](pop3_c_docs.md)

### `again`

```
        /* If the character match was not at position 1 or 4 then start the
           search again */
        pop3c->eob = 0;
```

[↑ Back to docs](pop3_c_docs.md)

### `all`

```
 * capabilities from the CAPA response including the supported authentication
 * types and allowed SASL mechanisms.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `allowed`

```
 * capabilities from the CAPA response including the supported authentication
 * types and allowed SASL mechanisms.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `allowing`

```
 *
 * Sends an AUTH command allowing the client to login with the given SASL
 * authentication mechanism.
```

[↑ Back to docs](pop3_c_docs.md)

### `already`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `always`

```

  /* We always support persistent connections in POP3 */
  connkeep(conn, "POP3 default");
```

[↑ Back to docs](pop3_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_c_docs.md)

### `any`

```

  /* Flush any data that needs to be sent */
  if(pp->sendleft)
```

[↑ Back to docs](pop3_c_docs.md)

### `apoptimestamp`

```

  Curl_MD5_update(ctxt, (const unsigned char *) pop3c->apoptimestamp,
                  curlx_uztoui(strlen(pop3c->apoptimestamp)));
```

[↑ Back to docs](pop3_c_docs.md)

### `appropriate`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to APOP and clear text should a
```

[↑ Back to docs](pop3_c_docs.md)

### `aptr`

```
     connect phase if we do not */
  if(!data->state.aptr.user) {
    pop3_state(data, POP3_STOP);
```

[↑ Back to docs](pop3_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `argument`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `around`

```
  /* We cannot send quit unconditionally. If this connection is stale or
     bad in any way, sending quit and waiting around here will make the
     ...
```

[↑ Back to docs](pop3_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](pop3_c_docs.md)

### `attach`

```
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                        /* attach connection */
  PORT_POP3,                   ...
```

[↑ Back to docs](pop3_c_docs.md)

### `auth`

```
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
```

[↑ Back to docs](pop3_c_docs.md)

### `authenticate`

```
 *
 * Sends a clear text USER command to authenticate with.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `authentication`

```
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
```

[↑ Back to docs](pop3_c_docs.md)

### `authmechs`

```

  pop3c->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism ...
```

[↑ Back to docs](pop3_c_docs.md)

### `authtypes`

```

  if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_SASL) {
    /* Calculate the SASL login details */
```

[↑ Back to docs](pop3_c_docs.md)

### `authused`

```
  pop3c->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism u...
```

[↑ Back to docs](pop3_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)


## B

### `BLOCKING`

```
 * Disconnect from an POP3 server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `BODY`

```
    if(pop3->id[0] != '\0')
      /* Message specific LIST so skip the BODY transfer */
      pop3->transfer = PPTRANSFER_INFO;
```

[↑ Back to docs](pop3_c_docs.md)

### `Busy`

```

  /* Busy upgrading the connection; right now all I/O is SSL/TLS, not POP3 */
  if(pop3c->state == POP3_UPGRADETLS)
```

[↑ Back to docs](pop3_c_docs.md)

### `But`

```

  /* But since this initial CR LF pair is not part of the actual body, we set
     the strip counter here so that these bytes will not be delivered. ...
```

[↑ Back to docs](pop3_c_docs.md)

### `back`

```
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to APOP and clear text should a
 * commo...
```

[↑ Back to docs](pop3_c_docs.md)

### `bad`

```
  if(status) {
    connclose(data->conn, "POP3 done with bad status");
    result = status;         /* use the already set error code */
```

[↑ Back to docs](pop3_c_docs.md)

### `based`

```
 *
 * Sends a POP3 based command.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_c_docs.md)

### `before`

```
 *
 * Performs all commands done before a regular transfer between a local and a
 * remote host.
```

[↑ Back to docs](pop3_c_docs.md)

### `below`

```
         and then both prev and strip are equal and nothing will be output
         below */
      while(prev && pop3c->strip) {
```

[↑ Back to docs](pop3_c_docs.md)

### `between`

```
 * authentication mechanism, falling back to APOP and clear text should a
 * common mechanism not be available between the client and server.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `bits`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](pop3_c_docs.md)

### `body`

```
     the code detect the EOB if the only data than comes now is %2e CR LF like
     when there is no body to return. */
  pop3c->eob = 2;
```

[↑ Back to docs](pop3_c_docs.md)

### `bool`

```
/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode pop3_do(struct Curl_easy *data, b...
```

[↑ Back to docs](pop3_c_docs.md)

### `both`

```
      /* Strip can only be non-zero for the very first mismatch after CRLF
         and then both prev and strip are equal and nothing will be output
...
```

[↑ Back to docs](pop3_c_docs.md)

### `brackets`

```
    if(gt) {
      /* the length of the timestamp, including the brackets */
      size_t timestamplen = gt - lt + 1;
```

[↑ Back to docs](pop3_c_docs.md)

### `break`

```
         message[len] != '\t')
        break;

```

[↑ Back to docs](pop3_c_docs.md)

### `buffer`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `bufref`

```
#include "url.h"
#include "bufref.h"
#include "curl_sasl.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_c_docs.md)

### `byte`

```

  /* Convert the calculated 16 octet digest into a 32 byte hex string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](pop3_c_docs.md)

### `bytes`

```

  /* This 'OK' line ends with a CR LF pair which is the two first bytes of the
     EOB string so count this is two matching bytes. This is necessary...
```

[↑ Back to docs](pop3_c_docs.md)


## C

### `CAPA`

```
 * also detects the APOP timestamp from the server greeting and various
 * capabilities from the CAPA response including the supported authentication
...
```

[↑ Back to docs](pop3_c_docs.md)

### `CLIENTWRITE_BODY`

```
          /* Write out the body part that did not match */
          result = Curl_client_write(data, CLIENTWRITE_BODY, &str[last],
                  ...
```

[↑ Back to docs](pop3_c_docs.md)

### `COMMAND`

```
    "PASS",
    "COMMAND",
    "QUIT",
```

[↑ Back to docs](pop3_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `CRAM`

```
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
```

[↑ Back to docs](pop3_c_docs.md)

### `CRLF`

```
      else if(pop3c->eob == 3) {
        /* We have an extra dot after the CRLF which we need to strip off */
        strip_dot = TRUE;
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
      infof(data, "No known authentication mechanisms supported");
      result = CURLE_LOGIN_DENIED;
    }
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctxt)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    else
      result = CURLE_URL_MALFORMAT;

```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
      failf(data, "STLS not supported.");
      result = CURLE_USE_SSL_FAILED;
    }
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
    failf(data, "Got unexpected pop3-server response");
    result = CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLPROTO_POP3`

```
  PORT_POP3,                        /* defport */
  CURLPROTO_POP3,                   /* protocol */
  CURLPROTO_POP3,                   /* family */
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLPROTO_POP3S`

```
  PORT_POP3S,                       /* defport */
  CURLPROTO_POP3S,                  /* protocol */
  CURLPROTO_POP3,                   /* family */
```

[↑ Back to docs](pop3_c_docs.md)

### `CURLUSESSL_TRY`

```
      result = pop3_perform_starttls(data, conn);
    else if(data->set.use_ssl <= CURLUSESSL_TRY)
      /* Fallback and carry on with authentication ...
```

[↑ Back to docs](pop3_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#ifndef CURL_DISABLE_DIGEST_AUTH
/***********************************************************************
```

[↑ Back to docs](pop3_c_docs.md)

### `CURL_DISABLE_POP3`

```

#ifndef CURL_DISABLE_POP3

```

[↑ Back to docs](pop3_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct pop3_conn *pop3c = &data->conn->proto.pop3c;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](pop3_c_docs.md)

### `CURL_XFER_RECV`

```
    /* POP3 download */
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);

```

[↑ Back to docs](pop3_c_docs.md)

### `CURLcode`

```
/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode pop3_do(struct Curl_easy *data, b...
```

[↑ Back to docs](pop3_c_docs.md)

### `Calculate`

```
  if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_SASL) {
    /* Calculate the SASL login details */
    result = Curl_sasl_start(&pop3c->sasl, data...
```

[↑ Back to docs](pop3_c_docs.md)

### `Call`

```

/* Called repeatedly until done from multi.c */
static CURLcode pop3_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](pop3_c_docs.md)

### `Called`

```

/* Called repeatedly until done from multi.c */
static CURLcode pop3_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](pop3_c_docs.md)

### `Carry`

```

  /* Carry out the perform */
  result = pop3_perform(data, &connected, dophase_done);
```

[↑ Back to docs](pop3_c_docs.md)

### `Change`

```
{
  /* Change the connection handler */
  conn->handler = &Curl_handler_pop3s;
```

[↑ Back to docs](pop3_c_docs.md)

### `Check`

```
 *
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and vari...
```

[↑ Back to docs](pop3_c_docs.md)

### `Checks`

```
 *
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and vari...
```

[↑ Back to docs](pop3_c_docs.md)

### `Cleanup`

```

  /* Cleanup our per-request based variables */
  Curl_safefree(pop3->id);
```

[↑ Back to docs](pop3_c_docs.md)

### `Clear`

```
  pop3c->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism u...
```

[↑ Back to docs](pop3_c_docs.md)

### `Code`

```
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',                  /* Code received when continuation is expected *...
```

[↑ Back to docs](pop3_c_docs.md)

### `Configuration`

```
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* Configuration flags */
};
```

[↑ Back to docs](pop3_c_docs.md)

### `Convert`

```

  /* Convert the calculated 16 octet digest into a 32 byte hex string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](pop3_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Create`

```

  /* Create the digest */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_DIGEST_MD5`

```
  /* Create the digest */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
  if(!ctxt)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_MD5_final`

```
  /* Finalise the digest */
  Curl_MD5_final(ctxt, digest);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_MD5_init`

```
  /* Create the digest */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
  if(!ctxt)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_MD5_update`

```

  Curl_MD5_update(ctxt, (const unsigned char *) pop3c->apoptimestamp,
                  curlx_uztoui(strlen(pop3c->apoptimestamp)));
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_bufref_ptr`

```
  struct pop3_conn *pop3c = &data->conn->proto.pop3c;
  const char *ir = (const char *) Curl_bufref_ptr(initresp);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_bufref_set`

```
    message[++len] = '\0';
    Curl_bufref_set(out, message, len, NULL);
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_client_write`

```
          /* Write out the body part that did not match */
          result = Curl_client_write(data, CLIENTWRITE_BODY, &str[last],
                  ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_conn_connect`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_conn_is_connected`

```
  result = pop3_multi_statemach(data, dophase_done);
  *connected = Curl_conn_is_connected(data->conn, FIRSTSOCKET);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_conn_is_ssl`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_dyn_len`

```
        result = Curl_pop3_write(data, Curl_dyn_ptr(&pp->recvbuf),
                                 Curl_dyn_len(&pp->recvbuf));
        if(result)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_dyn_ptr`

```
{
  char *message = Curl_dyn_ptr(&data->conn->proto.pop3c.pp.recvbuf);
  size_t len = data->conn->proto.pop3c.pp.nfinal;
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_dyn_reset`

```
      /* reset the buffer */
      Curl_dyn_reset(&pp->recvbuf);
      pp->overflow = 0;
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_dyn_tail`

```
      /* keep only the overflow */
      Curl_dyn_tail(&pp->recvbuf, pp->overflow);
      pp->nfinal = 0; /* done */
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_easy`

```
/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode pop3_do(struct Curl_easy *data, b...
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_pop3 = {
  "pop3",                           /* scheme */
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_handler_pop3`

```

const struct Curl_handler Curl_handler_pop3 = {
  "pop3",                           /* scheme */
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_handler_pop3s`

```

const struct Curl_handler Curl_handler_pop3s = {
  "pop3s",                          /* scheme */
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_memdup0`

```
        /* dupe the timestamp */
        pop3c->apoptimestamp = Curl_memdup0(lt, timestamplen);
        if(!pop3c->apoptimestamp)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define pop3_to_pop3s(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
  Curl_pgrsSetUploadSize(data, -1);
  Curl_pgrsSetDownloadSize(data, -1);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
  /* Set the progress data */
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
  Curl_pgrsSetDownloadSize(data, -1);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pop3_write`

```
      if(!data->req.no_body) {
        result = Curl_pop3_write(data, Curl_dyn_ptr(&pp->recvbuf),
                                 Curl_dyn_len(&pp->r...
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_disconnect`

```
  /* Disconnect from the server */
  Curl_pp_disconnect(&pop3c->pp);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_flushsend`

```
  if(pp->sendleft)
    return Curl_pp_flushsend(data, pp);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_getsock`

```
{
  return Curl_pp_getsock(data, &conn->proto.pop3c.pp, socks);
}
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_init`

```
  /* Initialise the pingpong layer */
  Curl_pp_init(pp);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_moredata`

```
    }
  } while(!result && pop3c->state != POP3_STOP && Curl_pp_moredata(pp));

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_readresp`

```
    /* Read the response from the server */
   result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &pop3code, &nread);
   if(result)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_sendf`

```
  /* Send the CAPA command */
  result = Curl_pp_sendf(data, &pop3c->pp, "%s", "CAPA");

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_pp_statemach`

```

  result = Curl_pp_statemach(data, &pop3c->pp, FALSE, FALSE);
  *done = (pop3c->state == POP3_STOP) ? TRUE : FALSE;
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_safefree`

```
  /* Cleanup our per-request based variables */
  Curl_safefree(pop3->id);
  Curl_safefree(pop3->custom);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_can_authenticate`

```
     connect phase if we do not */
  if(!Curl_sasl_can_authenticate(&pop3c->sasl, data)) {
    pop3_state(data, POP3_STOP);
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_cleanup`

```
  /* Cleanup the SASL module */
  Curl_sasl_cleanup(conn, pop3c->sasl.authused);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_continue`

```

  result = Curl_sasl_continue(&pop3c->sasl, data, pop3code, &progress);
  if(!result)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_decode_mech`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_init`

```
  pop3c->preftype = POP3_TYPE_ANY;
  Curl_sasl_init(&pop3c->sasl, data, &saslpop3);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
    if(strncasecompare(key, "AUTH=", 5)) {
      result = Curl_sasl_parse_url_auth_option(&pop3c->sasl,
                                              ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_sasl_start`

```
    /* Calculate the SASL login details */
    result = Curl_sasl_start(&pop3c->sasl, data, FALSE, &progress);

```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_ssl_cfilter_add`

```
  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
    if(result)
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_urldecode`

```
  /* URL decode the path for the message ID */
  return Curl_urldecode(path, 0, &pop3->id, NULL, REJECT_CTRL);
}
```

[↑ Back to docs](pop3_c_docs.md)

### `Curl_xfer_setup1`

```
    /* POP3 download */
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);

```

[↑ Back to docs](pop3_c_docs.md)

### `calculated`

```

  /* Convert the calculated 16 octet digest into a 32 byte hex string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](pop3_c_docs.md)

### `called`

```
 *
 * Performs the quit action prior to sclose() be called.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `calloc`

```

  pop3 = data->req.p.pop3 = calloc(1, sizeof(struct POP3));
  if(!pop3)
```

[↑ Back to docs](pop3_c_docs.md)

### `can`

```
                                   const struct bufref *resp);
static CURLcode pop3_cancel_auth(struct Curl_easy *data, const char *mech);
static CURL...
```

[↑ Back to docs](pop3_c_docs.md)

### `cancellation`

```
  pop3_continue_auth,   /* Send authentication continuation */
  pop3_cancel_auth,     /* Send authentication cancellation */
  pop3_get_message,     ...
```

[↑ Back to docs](pop3_c_docs.md)

### `cancelled`

```
      else {
        failf(data, "Authentication cancelled");
        result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](pop3_c_docs.md)

### `cannot`

```

  /* We cannot send quit unconditionally. If this connection is stale or
     bad in any way, sending quit and waiting around here will make the
```

[↑ Back to docs](pop3_c_docs.md)

### `capabilities`

```
 * also detects the APOP timestamp from the server greeting and various
 * capabilities from the CAPA response including the supported authentication
...
```

[↑ Back to docs](pop3_c_docs.md)

### `capability`

```
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism used */
  pop3c->tls_supported = FALSE;           /* Clear the TLS capability *...
```

[↑ Back to docs](pop3_c_docs.md)

### `carry`

```
    else if(data->set.use_ssl <= CURLUSESSL_TRY)
      /* Fallback and carry on with authentication */
      result = pop3_perform_authentication(data...
```

[↑ Back to docs](pop3_c_docs.md)

### `case`

```
#include "strtoofft.h"
#include "strcase.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `cause`

```
     bad in any way, sending quit and waiting around here will make the
     disconnect wait in vain and cause more problems than we need to. */

```

[↑ Back to docs](pop3_c_docs.md)

### `cfilters`

```
#include "vtls/vtls.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `change`

```
 *
 * This is the ONLY way to change POP3 state!
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `char`

```
static CURLcode pop3_parse_custom_request(struct Curl_easy *data);
static CURLcode pop3_perform_auth(struct Curl_easy *data, const char *mech,
       ...
```

[↑ Back to docs](pop3_c_docs.md)

### `character`

```
      else
        /* If the character match was not at position 0 or 3 then restart the
           pattern matching */
```

[↑ Back to docs](pop3_c_docs.md)

### `checked`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `chunks`

```
     need to strip out. Additionally the marker could of course be spread out
     over 5 different data chunks. */
  for(i = 0; i < nread; i++) {
```

[↑ Back to docs](pop3_c_docs.md)

### `clear`

```
 *
 * Sends a clear text USER command to authenticate with.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `client`

```
 *
 * Sends an AUTH command allowing the client to login with the given SASL
 * authentication mechanism.
```

[↑ Back to docs](pop3_c_docs.md)

### `code`

```
/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode pop3_do(struct Curl_easy *data, b...
```

[↑ Back to docs](pop3_c_docs.md)

### `comes`

```
     EOB string so count this is two matching bytes. This is necessary to make
     the code detect the EOB if the only data than comes now is %2e CR ...
```

[↑ Back to docs](pop3_c_docs.md)

### `command`

```
  "pop",                /* The service name */
  pop3_perform_auth,    /* Send authentication command */
  pop3_continue_auth,   /* Send authenticatio...
```

[↑ Back to docs](pop3_c_docs.md)

### `commands`

```
 *
 * Performs all commands done before a regular transfer between a local and a
 * remote host.
```

[↑ Back to docs](pop3_c_docs.md)

### `common`

```
 * authentication mechanism, falling back to APOP and clear text should a
 * common mechanism not be available between the client and server.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `complete`

```
  if(*dophase_done)
    DEBUGF(infof(data, "DO phase is complete"));

```

[↑ Back to docs](pop3_c_docs.md)

### `completed`

```

/* Call this when the DO phase has completed */
static CURLcode pop3_dophase_done(struct Curl_easy *data, bool connected)
```

[↑ Back to docs](pop3_c_docs.md)

### `components`

```
 *
 * Parse the URL path into separate path components.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `conformant`

```
      /* If the timestamp does not contain '@' it is not (as required by
         RFC-1939) conformant to the RFC-822 message id syntax, and we
      ...
```

[↑ Back to docs](pop3_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `connclose`

```
  if(status) {
    connclose(data->conn, "POP3 done with bad status");
    result = status;         /* use the already set error code */
```

[↑ Back to docs](pop3_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                        /* do_more */
  pop3_connect,                     /* connect_it */
  pop3_multi_statemach,             /* connecti...
```

[↑ Back to docs](pop3_c_docs.md)

### `connectdata`

```
static CURLcode pop3_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode pop3_mul...
```

[↑ Back to docs](pop3_c_docs.md)

### `connected`

```
 */
static CURLcode pop3_perform(struct Curl_easy *data, bool *connected,
                             bool *dophase_done)
```

[↑ Back to docs](pop3_c_docs.md)

### `connecting`

```
  pop3_connect,                     /* connect_it */
  pop3_multi_statemach,             /* connecting */
  pop3_doing,                       /* doing...
```

[↑ Back to docs](pop3_c_docs.md)

### `connection`

```
static CURLcode pop3_doing(struct Curl_easy *data, bool *dophase_done);
static CURLcode pop3_setup_connection(struct Curl_easy *data,
                ...
```

[↑ Back to docs](pop3_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                        /* write_resp_hd */
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                       ...
```

[↑ Back to docs](pop3_c_docs.md)

### `connections`

```

  /* We always support persistent connections in POP3 */
  connkeep(conn, "POP3 default");
```

[↑ Back to docs](pop3_c_docs.md)

### `connkeep`

```
  /* We always support persistent connections in POP3 */
  connkeep(conn, "POP3 default");

```

[↑ Back to docs](pop3_c_docs.md)

### `considered`

```
 *
 * This function should do everything that is to be considered a part of the
 * connection phase.
```

[↑ Back to docs](pop3_c_docs.md)

### `const`

```
static CURLcode pop3_parse_custom_request(struct Curl_easy *data);
static CURLcode pop3_perform_auth(struct Curl_easy *data, const char *mech,
       ...
```

[↑ Back to docs](pop3_c_docs.md)

### `contain`

```
      char *at = memchr(lt, '@', timestamplen);
      /* If the timestamp does not contain '@' it is not (as required by
         RFC-1939) conformant...
```

[↑ Back to docs](pop3_c_docs.md)

### `contains`

```
    if(pp->overflow) {
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be a...
```

[↑ Back to docs](pop3_c_docs.md)

### `content`

```
    if(pp->overflow) {
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be a...
```

[↑ Back to docs](pop3_c_docs.md)

### `continuation`

```
  pop3_perform_auth,    /* Send authentication command */
  pop3_continue_auth,   /* Send authentication continuation */
  pop3_cancel_auth,     /* Se...
```

[↑ Back to docs](pop3_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `could`

```
{
  /* This code could be made into a special function in the handler struct */
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](pop3_c_docs.md)

### `count`

```
  /* This 'OK' line ends with a CR LF pair which is the two first bytes of the
     EOB string so count this is two matching bytes. This is necessary ...
```

[↑ Back to docs](pop3_c_docs.md)

### `counter`

```
  /* But since this initial CR LF pair is not part of the actual body, we set
     the strip counter here so that these bytes will not be delivered. *...
```

[↑ Back to docs](pop3_c_docs.md)

### `course`

```
     the eob so the server will have prefixed it with an extra dot which we
     need to strip out. Additionally the marker could of course be spread ...
```

[↑ Back to docs](pop3_c_docs.md)

### `crlf`

```
  pop3_get_message,     /* Get SASL response message */
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',          ...
```

[↑ Back to docs](pop3_c_docs.md)

### `ctxt`

```
  size_t i;
  struct MD5_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
```

[↑ Back to docs](pop3_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_do`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (pop3_perform).
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_md5`

```
#include "curl_sasl.h"
#include "curl_md5.h"
#include "warnless.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_sasl`

```
#include "bufref.h"
#include "curl_sasl.h"
#include "curl_md5.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](pop3_c_docs.md)

### `curl_socket_t`

```
static int pop3_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode pop3_doing(st...
```

[↑ Back to docs](pop3_c_docs.md)

### `curlx_uztoui`

```
  Curl_MD5_update(ctxt, (const unsigned char *) pop3c->apoptimestamp,
                  curlx_uztoui(strlen(pop3c->apoptimestamp)));

```

[↑ Back to docs](pop3_c_docs.md)

### `current`

```

/* Allocate and initialize the POP3 struct for the current Curl_easy if
   required */
```

[↑ Back to docs](pop3_c_docs.md)

### `custom`

```
static CURLcode pop3_parse_url_path(struct Curl_easy *data);
static CURLcode pop3_parse_custom_request(struct Curl_easy *data);
static CURLcode pop3_p...
```

[↑ Back to docs](pop3_c_docs.md)


## D

### `DEBUGBUILD`

```
  struct pop3_conn *pop3c = &data->conn->proto.pop3c;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](pop3_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "DO phase starts"));

```

[↑ Back to docs](pop3_c_docs.md)

### `DIGEST`

```
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](pop3_c_docs.md)

### `DONE`

```
    switch(progress) {
    case SASL_DONE:
      pop3_state(data, POP3_STOP);  /* Authenticated */
```

[↑ Back to docs](pop3_c_docs.md)

### `DOing`

```

/* Called from multi.c while DOing */
static CURLcode pop3_doing(struct Curl_easy *data, bool *dophase_done)
```

[↑ Back to docs](pop3_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Default`

```
  '+',                  /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Did`

```

    /* Did we have a partial match which has subsequently failed? */
    if(prev && prev >= pop3c->eob) {
```

[↑ Back to docs](pop3_c_docs.md)

### `Disconnect`

```
 *
 * Disconnect from an POP3 server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
```

[↑ Back to docs](pop3_c_docs.md)

### `Does`

```
  else if(len > 3) {
    /* Does the server support APOP authentication? */
    char *lt;
```

[↑ Back to docs](pop3_c_docs.md)

### `Draft`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `dead`

```
static CURLcode pop3_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode pop3_mul...
```

[↑ Back to docs](pop3_c_docs.md)

### `dead_connection`

```
static CURLcode pop3_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead_connection)
{
```

[↑ Back to docs](pop3_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](pop3_c_docs.md)

### `decode`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](pop3_c_docs.md)

### `decodes`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (pop3_perform).
```

[↑ Back to docs](pop3_c_docs.md)

### `default`

```

  /* Calculate the default command */
  if(pop3->id[0] == '\0' || data->set.list_only) {
```

[↑ Back to docs](pop3_c_docs.md)

### `define`

```
#else
#define pop3_to_pop3s(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](pop3_c_docs.md)

### `defined`

```
  struct pop3_conn *pop3c = &data->conn->proto.pop3c;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](pop3_c_docs.md)

### `defport`

```
  ZERO_NULL,                        /* attach connection */
  PORT_POP3,                        /* defport */
  CURLPROTO_POP3,                   /* p...
```

[↑ Back to docs](pop3_c_docs.md)

### `delivered`

```
  /* But since this initial CR LF pair is not part of the actual body, we set
     the strip counter here so that these bytes will not be delivered. *...
```

[↑ Back to docs](pop3_c_docs.md)

### `denied`

```
    if(data->set.use_ssl != CURLUSESSL_TRY) {
      failf(data, "STARTTLS denied");
      result = CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](pop3_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `details`

```
  if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_SASL) {
    /* Calculate the SASL login details */
    result = Curl_sasl_start(&pop3c->sasl, data...
```

[↑ Back to docs](pop3_c_docs.md)

### `detect`

```
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and various...
```

[↑ Back to docs](pop3_c_docs.md)

### `detects`

```
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and various...
```

[↑ Back to docs](pop3_c_docs.md)

### `did`

```
        if(i) {
          /* Write out the body part that did not match */
          result = Curl_client_write(data, CLIENTWRITE_BODY, &str[last],
```

[↑ Back to docs](pop3_c_docs.md)

### `different`

```
     need to strip out. Additionally the marker could of course be spread out
     over 5 different data chunks. */
  for(i = 0; i < nread; i++) {
```

[↑ Back to docs](pop3_c_docs.md)

### `digest`

```
  struct MD5_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
  char secret[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](pop3_c_docs.md)

### `disconnect`

```
static CURLcode pop3_connect(struct Curl_easy *data, bool *done);
static CURLcode pop3_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](pop3_c_docs.md)

### `disconnecting`

```
                                     struct connectdata *conn,
                                     bool disconnecting)
{
```

[↑ Back to docs](pop3_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_c_docs.md)

### `do_it`

```
  pop3_setup_connection,            /* setup_connection */
  pop3_do,                          /* do_it */
  pop3_done,                        /* done...
```

[↑ Back to docs](pop3_c_docs.md)

### `do_more`

```
  pop3_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  pop3_connect,                     /* connect_it */
```

[↑ Back to docs](pop3_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `does`

```
      char *at = memchr(lt, '@', timestamplen);
      /* If the timestamp does not contain '@' it is not (as required by
         RFC-1939) conformant...
```

[↑ Back to docs](pop3_c_docs.md)

### `doing`

```
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode pop3_doing(struct Curl_easy *data, bool *dophase_done);
stati...
```

[↑ Back to docs](pop3_c_docs.md)

### `doing_getsock`

```
  pop3_getsock,                     /* proto_getsock */
  pop3_getsock,                     /* doing_getsock */
  ZERO_NULL,                        /*...
```

[↑ Back to docs](pop3_c_docs.md)

### `domore_getsock`

```
  pop3_getsock,                     /* doing_getsock */
  ZERO_NULL,                        /* domore_getsock */
  ZERO_NULL,                        /...
```

[↑ Back to docs](pop3_c_docs.md)

### `done`

```
/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode pop3_do(struct Curl_easy *data, b...
```

[↑ Back to docs](pop3_c_docs.md)

### `dophase_done`

```
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode pop3_doing(struct Curl_easy *data, bool *dophase_done);
stati...
```

[↑ Back to docs](pop3_c_docs.md)

### `dot`

```
  struct pop3_conn *pop3c = &conn->proto.pop3c;
  bool strip_dot = FALSE;
  size_t last = 0;
```

[↑ Back to docs](pop3_c_docs.md)

### `download`

```
  if(pop3->transfer == PPTRANSFER_BODY) {
    /* POP3 download */
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
```

[↑ Back to docs](pop3_c_docs.md)

### `draft`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `dupe`

```
      if(at) {
        /* dupe the timestamp */
        pop3c->apoptimestamp = Curl_memdup0(lt, timestamplen);
```

[↑ Back to docs](pop3_c_docs.md)


## E

### `EOB`

```
  /* This 'OK' line ends with a CR LF pair which is the two first bytes of the
     EOB string so count this is two matching bytes. This is necessary ...
```

[↑ Back to docs](pop3_c_docs.md)

### `ERR`

```
  /* Do we have an error response? */
  if(len >= 4 && !memcmp("-ERR", line, 4)) {
    *resp = '-';
```

[↑ Back to docs](pop3_c_docs.md)

### `Email`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `End`

```
  else
    /* End of connect phase */
    pop3_state(data, POP3_STOP);
```

[↑ Back to docs](pop3_c_docs.md)

### `Extension`

```
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](pop3_c_docs.md)

### `Extract`

```

        /* Extract the word */
        for(wordlen = 0; wordlen < len && line[wordlen] != ' ' &&
```

[↑ Back to docs](pop3_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `else`

```
}
#else
#define pop3_to_pop3s(x) Curl_nop_stmt
```

[↑ Back to docs](pop3_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](pop3_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](pop3_c_docs.md)

### `ending`

```
 *
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and vari...
```

[↑ Back to docs](pop3_c_docs.md)

### `ends`

```
 *
 * Sends the CAPA command in order to obtain a list of server side supported
 * capabilities.
```

[↑ Back to docs](pop3_c_docs.md)

### `enough`

```

  /* Check we have enough data to authenticate with and end the
     connect phase if we do not */
```

[↑ Back to docs](pop3_c_docs.md)

### `eob`

```
     when there is no body to return. */
  pop3c->eob = 2;

```

[↑ Back to docs](pop3_c_docs.md)

### `equal`

```
      /* Strip can only be non-zero for the very first mismatch after CRLF
         and then both prev and strip are equal and nothing will be output
...
```

[↑ Back to docs](pop3_c_docs.md)

### `error`

```

  /* Do we have an error response? */
  if(len >= 4 && !memcmp("-ERR", line, 4)) {
```

[↑ Back to docs](pop3_c_docs.md)

### `errors`

```
    if(!pop3_perform_quit(data, conn))
      (void)pop3_block_statemach(data, conn, TRUE); /* ignore errors on QUIT */
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `escape`

```
#include "transfer.h"
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
```

[↑ Back to docs](pop3_c_docs.md)

### `etc`

```
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (pop3_perform).
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `even`

```
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be additional "headers" aft...
```

[↑ Back to docs](pop3_c_docs.md)

### `everything`

```
 *
 * This function should do everything that is to be considered a part of the
 * connection phase.
```

[↑ Back to docs](pop3_c_docs.md)

### `expected`

```
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',                  /* Code received when continuation is expected *...
```

[↑ Back to docs](pop3_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `extra`

```
     5 bytes (0d 0a 2e 0d 0a). Note that a line starting with a dot matches
     the eob so the server will have prefixed it with an extra dot which w...
```

[↑ Back to docs](pop3_c_docs.md)


## F

### `FALSE`

```

  return FALSE; /* Nothing for us */
}
```

[↑ Back to docs](pop3_c_docs.md)

### `FIRSTSOCKET`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](pop3_c_docs.md)

### `Fallback`

```
    else if(data->set.use_ssl <= CURLUSESSL_TRY)
      /* Fallback and carry on with authentication */
      result = pop3_perform_authentication(data...
```

[↑ Back to docs](pop3_c_docs.md)

### `Finalise`

```

  /* Finalise the digest */
  Curl_MD5_final(ctxt, digest);
```

[↑ Back to docs](pop3_c_docs.md)

### `Find`

```
  if(len > 2) {
    /* Find the start of the message */
    len -= 2;
```

[↑ Back to docs](pop3_c_docs.md)

### `Flush`

```

  /* Flush any data that needs to be sent */
  if(pp->sendleft)
```

[↑ Back to docs](pop3_c_docs.md)

### `For`

```

/* For the initial server greeting */
static CURLcode pop3_state_servergreet_resp(struct Curl_easy *data,
```

[↑ Back to docs](pop3_c_docs.md)

### `Framework`

```
 * RFC5034 POP3 SASL Authentication Mechanism
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](pop3_c_docs.md)

### `failed`

```
  if(pop3code != '+') {
    failf(data, "Authentication failed: %d", pop3code);
    result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](pop3_c_docs.md)

### `failf`

```
  if(pop3code != '+') {
    failf(data, "Got unexpected pop3-server response");
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](pop3_c_docs.md)

### `falling`

```
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to APOP and clear text should a
 * commo...
```

[↑ Back to docs](pop3_c_docs.md)

### `false`

```
  CURLcode result = CURLE_OK;
  *done = FALSE; /* default to false */

```

[↑ Back to docs](pop3_c_docs.md)

### `family`

```
  CURLPROTO_POP3,                   /* protocol */
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* fl...
```

[↑ Back to docs](pop3_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `files`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `first`

```

  /* This 'OK' line ends with a CR LF pair which is the two first bytes of the
     EOB string so count this is two matching bytes. This is necessary...
```

[↑ Back to docs](pop3_c_docs.md)

### `flag`

```
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](pop3_c_docs.md)

### `flags`

```
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](pop3_c_docs.md)

### `for`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `forbidden`

```

  /* Pipelining in response is forbidden. */
  if(data->conn->proto.pop3c.pp.overflow)
```

[↑ Back to docs](pop3_c_docs.md)

### `found`

```
 * This function scans the body after the end-of-body and writes everything
 * until the end is found.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `from`

```
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and various...
```

[↑ Back to docs](pop3_c_docs.md)

### `full`

```

    /* We have now received a full POP3 server response */
    switch(pop3c->state) {
```

[↑ Back to docs](pop3_c_docs.md)

### `function`

```

/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](pop3_c_docs.md)

### `functions`

```

/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](pop3_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pop3_c_docs.md)


## G

### `GSSAPI`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC5034 POP3 SASL Authentication Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `Get`

```
  pop3_cancel_auth,     /* Send authentication cancellation */
  pop3_get_message,     /* Get SASL response message */
  255 - 8,              /* Max ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Gets`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `Got`

```
  if(pop3code != '+') {
    failf(data, "Got unexpected pop3-server response");
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](pop3_c_docs.md)

### `given`

```
 *
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and vari...
```

[↑ Back to docs](pop3_c_docs.md)

### `goto`

```
    if(result)
      goto out;
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `greeting`

```
 * Checks for an ending POP3 status code at the start of the given string, but
 * also detects the APOP timestamp from the server greeting and various...
```

[↑ Back to docs](pop3_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](pop3_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](pop3_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](pop3_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
#include "socks.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `handler`

```
/*
 * POP3 protocol handler.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `has`

```
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode pop3_doing(struct Curl_easy *data, bool *dophase_done);
stati...
```

[↑ Back to docs](pop3_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `headers`

```
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be additional "headers" aft...
```

[↑ Back to docs](pop3_c_docs.md)

### `here`

```
         RFC-1939) conformant to the RFC-822 message id syntax, and we
         therefore do not use APOP authentication. */
      if(at) {
```

[↑ Back to docs](pop3_c_docs.md)

### `hex`

```

  /* Convert the calculated 16 octet digest into a 32 byte hex string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](pop3_c_docs.md)

### `host`

```
#include "sendf.h"
#include "hostip.h"
#include "progress.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "progress.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `however`

```
  if(pop3c->eob == POP3_EOB_LEN) {
    /* We have a full match so the transfer is done, however we must transfer
    the CRLF at the start of the EOB ...
```

[↑ Back to docs](pop3_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_c_docs.md)


## I

### `IMAP`

```
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Initialise`

```

  /* Initialise the pingpong layer */
  Curl_pp_init(pp);
```

[↑ Back to docs](pop3_c_docs.md)

### `Initiates`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to APOP and clear text should a
```

[↑ Back to docs](pop3_c_docs.md)

### `Input`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](pop3_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_POP3

```

[↑ Back to docs](pop3_c_docs.md)

### `ignore`

```
    if(!pop3_perform_quit(data, conn))
      (void)pop3_block_statemach(data, conn, TRUE); /* ignore errors on QUIT */
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](pop3_c_docs.md)

### `including`

```
 * also detects the APOP timestamp from the server greeting and various
 * capabilities from the CAPA response including the supported authentication
...
```

[↑ Back to docs](pop3_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](pop3_c_docs.md)

### `infof`

```
  if(pop3c->state != newstate)
    infof(data, "POP3 %p state change from %s to %s",
          (void *)pop3c, names[pop3c->state], names[newstate]);
```

[↑ Back to docs](pop3_c_docs.md)

### `initial`

```
  if(ir) {                                  /* AUTH <mech> ...<crlf> */
    /* Send the AUTH command with the initial response */
    result = Curl_pp...
```

[↑ Back to docs](pop3_c_docs.md)

### `initialised`

```
{
  /* The POP3 struct is already initialised in pop3_connect() */
  struct POP3 *pop3 = data->req.p.pop3;
```

[↑ Back to docs](pop3_c_docs.md)

### `initialize`

```

/* Allocate and initialize the POP3 struct for the current Curl_easy if
   required */
```

[↑ Back to docs](pop3_c_docs.md)

### `initresp`

```
static CURLcode pop3_perform_auth(struct Curl_easy *data, const char *mech,
                                  const struct bufref *initresp);
static C...
```

[↑ Back to docs](pop3_c_docs.md)

### `input`

```
  else
    /* junk input => zero length output */
    Curl_bufref_set(out, "", 0, NULL);
```

[↑ Back to docs](pop3_c_docs.md)

### `inserted`

```
        /* If the partial match was the CRLF and dot then only write the CRLF
           as the server would have inserted the dot */
        if(strip...
```

[↑ Back to docs](pop3_c_docs.md)

### `instate`

```
                                            int pop3code,
                                            pop3state instate)
{
```

[↑ Back to docs](pop3_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `internal`

```
    default:
      /* internal error */
      pop3_state(data, POP3_STOP);
```

[↑ Back to docs](pop3_c_docs.md)

### `into`

```

  /* Convert the calculated 16 octet digest into a 32 byte hex string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](pop3_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)


## J

### `junk`

```
  else
    /* junk input => zero length output */
    Curl_bufref_set(out, "", 0, NULL);
```

[↑ Back to docs](pop3_c_docs.md)


## K

### `KEEP_RECV`

```

    k->keepon &= ~KEEP_RECV;
    pop3c->eob = 0;
```

[↑ Back to docs](pop3_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Kerberos`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC5034 POP3 SASL Authentication Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `keep`

```

      /* keep only the overflow */
      Curl_dyn_tail(&pp->recvbuf, pp->overflow);
```

[↑ Back to docs](pop3_c_docs.md)

### `keepon`

```

    k->keepon &= ~KEEP_RECV;
    pop3c->eob = 0;
```

[↑ Back to docs](pop3_c_docs.md)

### `key`

```

      /* Advance past the SASL keyword */
      line += 5;
```

[↑ Back to docs](pop3_c_docs.md)

### `keyword`

```

      /* Advance past the SASL keyword */
      line += 5;
```

[↑ Back to docs](pop3_c_docs.md)

### `known`

```

  pop3c->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism ...
```

[↑ Back to docs](pop3_c_docs.md)


## L

### `LAST`

```
    "QUIT",
    /* LAST */
  };
```

[↑ Back to docs](pop3_c_docs.md)

### `LIST`

```
  if(pop3->id[0] == '\0' || data->set.list_only) {
    command = "LIST";

```

[↑ Back to docs](pop3_c_docs.md)

### `LOGIN`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Layer`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Local`

```

/* Local API functions */
static CURLcode pop3_regular_transfer(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](pop3_c_docs.md)

### `Look`

```

    /* Look for the APOP timestamp */
    lt = memchr(line, '<', len);
```

[↑ Back to docs](pop3_c_docs.md)

### `Loop`

```

      /* Loop through the data line */
      for(;;) {
```

[↑ Back to docs](pop3_c_docs.md)

### `last`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](pop3_c_docs.md)

### `layer`

```
 *
 * The variable 'done' points to will be TRUE if the protocol-layer connect
 * phase is done when this function returns, or FALSE if not.
```

[↑ Back to docs](pop3_c_docs.md)

### `leading`

```
  struct POP3 *pop3 = data->req.p.pop3;
  const char *path = &data->state.up.path[1]; /* skip leading path */

```

[↑ Back to docs](pop3_c_docs.md)

### `left`

```
      break;
    case SASL_IDLE:            /* No mechanism left after cancellation */
#ifndef CURL_DISABLE_DIGEST_AUTH
```

[↑ Back to docs](pop3_c_docs.md)

### `len`

```
  pop3_get_message,     /* Get SASL response message */
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',          ...
```

[↑ Back to docs](pop3_c_docs.md)

### `length`

```
  else
    /* junk input => zero length output */
    Curl_bufref_set(out, "", 0, NULL);
```

[↑ Back to docs](pop3_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)


## M

### `MD5`

```
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
```

[↑ Back to docs](pop3_c_docs.md)

### `MD5_DIGEST_LEN`

```
  struct MD5_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
  char secret[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](pop3_c_docs.md)

### `MD5_context`

```
  size_t i;
  struct MD5_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
```

[↑ Back to docs](pop3_c_docs.md)

### `Make`

```

  /* Make sure size is unknown at this point */
  data->req.size = -1;
```

[↑ Back to docs](pop3_c_docs.md)

### `Max`

```
  pop3_get_message,     /* Get SASL response message */
  255 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  '*',          ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Mechanism`

```
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](pop3_c_docs.md)

### `Message`

```
    if(pop3->id[0] != '\0')
      /* Message specific LIST so skip the BODY transfer */
      pop3->transfer = PPTRANSFER_INFO;
```

[↑ Back to docs](pop3_c_docs.md)


## N

### `NULL`

```
  pop3_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  pop3_connect,                     /* connect_it */
```

[↑ Back to docs](pop3_c_docs.md)

### `Note`

```
      /* The recv buffer contains data that is actually body content so send
         it as such. Note that there may even be additional "headers" aft...
```

[↑ Back to docs](pop3_c_docs.md)

### `Nothing`

```

  return FALSE; /* Nothing for us */
}
```

[↑ Back to docs](pop3_c_docs.md)


## O

### `OAuth`

```
 * RFC5034 POP3 SASL Authentication Mechanism
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](pop3_c_docs.md)

### `ONLY`

```
 *
 * This is the ONLY way to change POP3 state!
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `Other`

```
    else {
      /* Other mechanisms not supported */
      infof(data, "No known authentication mechanisms supported");
```

[↑ Back to docs](pop3_c_docs.md)


## P

### `PASS`

```
    "USER",
    "PASS",
    "COMMAND",
```

[↑ Back to docs](pop3_c_docs.md)

### `PINGPONG_SETUP`

```

  PINGPONG_SETUP(pp, pop3_statemachine, pop3_endofresp);

```

[↑ Back to docs](pop3_c_docs.md)

### `PLAIN`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `POP`

```
 *
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3`

```
 *
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3S`

```
/*
 * POP3S protocol handler.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_APOP`

```
  if(!result)
    pop3_state(data, POP3_APOP);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_AUTH`

```
      if(progress == SASL_INPROGRESS)
        pop3_state(data, POP3_AUTH);
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_CAPA`

```
  /* Are we processing CAPA command responses? */
  if(pop3c->state == POP3_CAPA) {
    /* Do we have the terminating line? */
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_COMMAND`

```
  if(!result)
    pop3_state(data, POP3_COMMAND);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_EOB`

```
        if(strip_dot && prev - 1 > 0) {
          result = Curl_client_write(data, CLIENTWRITE_BODY, (char *)POP3_EOB,
                               ...
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_EOB_LEN`

```

  if(pop3c->eob == POP3_EOB_LEN) {
    /* We have a full match so the transfer is done, however we must transfer
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_PASS`

```
  if(!result)
    pop3_state(data, POP3_PASS);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_QUIT`

```
  if(!result)
    pop3_state(data, POP3_QUIT);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_SERVERGREET`

```
    switch(pop3c->state) {
    case POP3_SERVERGREET:
      result = pop3_state_servergreet_resp(data, pop3code, pop3c->state);
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_STARTTLS`

```
  if(!result)
    pop3_state(data, POP3_STARTTLS);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_STOP`

```
  if(!data->state.aptr.user) {
    pop3_state(data, POP3_STOP);

```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_TYPE_ANY`

```
  /* Set the default preferred authentication type and mechanism */
  pop3c->preftype = POP3_TYPE_ANY;
  Curl_sasl_init(&pop3c->sasl, data, &saslpop3)...
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_TYPE_APOP`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
    if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_APOP)
      /* Perform APOP authentication */
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_TYPE_CLEARTEXT`

```
#endif
    if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_CLEARTEXT)
      /* Perform clear text authentication */
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_TYPE_NONE`

```
    case SASL_AUTH_NONE:
      pop3c->preftype = POP3_TYPE_NONE;
      break;
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_TYPE_SASL`

```

  if(pop3c->authtypes & pop3c->preftype & POP3_TYPE_SASL) {
    /* Calculate the SASL login details */
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_UPGRADETLS`

```
    pop3c->ssldone = ssldone;
    if(pop3c->state != POP3_UPGRADETLS)
      pop3_state(data, POP3_UPGRADETLS);
```

[↑ Back to docs](pop3_c_docs.md)

### `POP3_USER`

```
  if(!result)
    pop3_state(data, POP3_USER);

```

[↑ Back to docs](pop3_c_docs.md)

### `PORT_POP3`

```
  ZERO_NULL,                        /* attach connection */
  PORT_POP3,                        /* defport */
  CURLPROTO_POP3,                   /* p...
```

[↑ Back to docs](pop3_c_docs.md)

### `PORT_POP3S`

```
  ZERO_NULL,                        /* attach connection */
  PORT_POP3S,                       /* defport */
  CURLPROTO_POP3S,                  /* p...
```

[↑ Back to docs](pop3_c_docs.md)

### `PPTRANSFER_BODY`

```

  if(pop3->transfer == PPTRANSFER_BODY) {
    /* POP3 download */
```

[↑ Back to docs](pop3_c_docs.md)

### `PPTRANSFER_INFO`

```
      /* Message specific LIST so skip the BODY transfer */
      pop3->transfer = PPTRANSFER_INFO;
  }
```

[↑ Back to docs](pop3_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](pop3_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](pop3_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_POP3,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_SSL
  | PROTOPT_NOURLQUERY | PROTOPT_URLOPTIONS /* flags */
```

[↑ Back to docs](pop3_c_docs.md)

### `PROTOPT_URLOPTIONS`

```
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
};
```

[↑ Back to docs](pop3_c_docs.md)

### `Parse`

```

  /* Parse the URL options */
  result = pop3_parse_url_options(conn);
```

[↑ Back to docs](pop3_c_docs.md)

### `Perform`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `Performs`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `Pipelining`

```

  /* Pipelining in response is forbidden. */
  if(data->conn->proto.pop3c.pp.overflow)
```

[↑ Back to docs](pop3_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](pop3_c_docs.md)


## Q

### `QUIT`

```
    "COMMAND",
    "QUIT",
    /* LAST */
```

[↑ Back to docs](pop3_c_docs.md)


## R

### `REJECT_CTRL`

```
  /* URL decode the path for the message ID */
  return Curl_urldecode(path, 0, &pop3->id, NULL, REJECT_CTRL);
}
```

[↑ Back to docs](pop3_c_docs.md)

### `RETR`

```
  else
    command = "RETR";

```

[↑ Back to docs](pop3_c_docs.md)

### `RFC`

```
 *
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC1734`

```
 *
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC1939`

```
 * RFC1734 POP3 Authentication
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC2195`

```
 * RFC1939 POP3 protocol
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC2384`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC2449`

```
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC2595`

```
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC2831`

```
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC4422`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC4616`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC4752`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC5034 POP3 SASL Authentication Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC5034`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC5034 POP3 SASL Authentication Mechanism
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC6749`

```
 * RFC5034 POP3 SASL Authentication Mechanism
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](pop3_c_docs.md)

### `RFC8314`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `Read`

```
 do {
    /* Read the response from the server */
   result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &pop3code, &nread);
```

[↑ Back to docs](pop3_c_docs.md)

### `Requested`

```
  if(data->req.no_body) {
    /* Requested no body means no transfer */
    pop3->transfer = PPTRANSFER_INFO;
```

[↑ Back to docs](pop3_c_docs.md)

### `Run`

```

  /* Run the state-machine */
  result = pop3_multi_statemach(data, dophase_done);
```

[↑ Back to docs](pop3_c_docs.md)


## S

### `SASL`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_AUTH_DEFAULT`

```
  '+',                  /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* ...
```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_AUTH_NONE`

```

  pop3c->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  pop3c->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism ...
```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_DONE`

```
    switch(progress) {
    case SASL_DONE:
      pop3_state(data, POP3_STOP);  /* Authenticated */
```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_FLAG_BASE64`

```
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* Configuration flags */
};
```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_IDLE`

```
  struct pop3_conn *pop3c = &conn->proto.pop3c;
  saslprogress progress = SASL_IDLE;

```

[↑ Back to docs](pop3_c_docs.md)

### `SASL_INPROGRESS`

```
    if(!result)
      if(progress == SASL_INPROGRESS)
        pop3_state(data, POP3_AUTH);
```

[↑ Back to docs](pop3_c_docs.md)

### `SASLproto`

```
/* SASL parameters for the pop3 protocol */
static const struct SASLproto saslpop3 = {
  "pop",                /* The service name */
```

[↑ Back to docs](pop3_c_docs.md)

### `SERVERGREET`

```
    "STOP",
    "SERVERGREET",
    "CAPA",
```

[↑ Back to docs](pop3_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](pop3_c_docs.md)

### `STARTTLS`

```
    "CAPA",
    "STARTTLS",
    "UPGRADETLS",
```

[↑ Back to docs](pop3_c_docs.md)

### `STLS`

```
 *
 * Sends the STLS command to start the upgrade to TLS.
 */
```

[↑ Back to docs](pop3_c_docs.md)

### `STOP`

```
  static const char * const names[] = {
    "STOP",
    "SERVERGREET",
```

[↑ Back to docs](pop3_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
  struct POP3 *pop3 = data->req.p.pop3;
  const char *custom = data->set.str[STRING_CUSTOMREQUEST];

```

[↑ Back to docs](pop3_c_docs.md)

### `Scheme`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `Search`

```

  /* Search through the buffer looking for the end-of-body marker which is
     5 bytes (0d 0a 2e 0d 0a). Note that a line starting with a dot matche...
```

[↑ Back to docs](pop3_c_docs.md)

### `Security`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `Send`

```
  "pop",                /* The service name */
  pop3_perform_auth,    /* Send authentication command */
  pop3_continue_auth,   /* Send authenticatio...
```

[↑ Back to docs](pop3_c_docs.md)

### `Sends`

```
 *
 * Sends the CAPA command in order to obtain a list of server side supported
 * capabilities.
```

[↑ Back to docs](pop3_c_docs.md)

### `Set`

```

  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
```

[↑ Back to docs](pop3_c_docs.md)

### `Simple`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `SingleRequest`

```
  CURLcode result = CURLE_OK;
  struct SingleRequest *k = &data->req;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](pop3_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_c_docs.md)

### `Start`

```
{
  /* Start the SSL connection */
  struct pop3_conn *pop3c = &conn->proto.pop3c;
```

[↑ Back to docs](pop3_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_c_docs.md)

### `Store`

```
          return CURLE_OUT_OF_MEMORY;
        /* Store the APOP capability */
        pop3c->authtypes |= POP3_TYPE_APOP;
```

[↑ Back to docs](pop3_c_docs.md)

### `Strip`

```
    if(prev && prev >= pop3c->eob) {
      /* Strip can only be non-zero for the very first mismatch after CRLF
         and then both prev and strip ...
```

[↑ Back to docs](pop3_c_docs.md)

### `Submission`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `Switch`

```
    else if(pop3code == '+' && pop3c->tls_supported)
      /* Switch to TLS connection now */
      result = pop3_perform_starttls(data, conn);
```

[↑ Back to docs](pop3_c_docs.md)


## T

### `TLS`

```
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)

### `TRUE`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](pop3_c_docs.md)

### `Terminate`

```

    /* Terminate the message */
    message[++len] = '\0';
```

[↑ Back to docs](pop3_c_docs.md)

### `Test`

```

        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
```

[↑ Back to docs](pop3_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_c_docs.md)

### `Treat`

```
    if(len >= 1 && line[0] == '.')
      /* Treat the response as a success */
      *resp = '+';
```

[↑ Back to docs](pop3_c_docs.md)


## U

### `UPGRADETLS`

```
    "STARTTLS",
    "UPGRADETLS",
    "AUTH",
```

[↑ Back to docs](pop3_c_docs.md)

### `URL`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2384 POP URL Scheme
 * RFC2449 POP3 Extension Mechanism
```

[↑ Back to docs](pop3_c_docs.md)

### `USER`

```
    "APOP",
    "USER",
    "PASS",
```

[↑ Back to docs](pop3_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](pop3_c_docs.md)

### `Use`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](pop3_c_docs.md)

### `Using`

```
 * RFC2449 POP3 Extension Mechanism
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](pop3_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_c_docs.md)

### `While`

```
  if(pop3c->eob)
    /* While EOB is matching nothing should be output */
    return CURLE_OK;
```

[↑ Back to docs](pop3_c_docs.md)

### `Write`

```
        if(i) {
          /* Write out the body part that did not match */
          result = Curl_client_write(data, CLIENTWRITE_BODY, &str[last],
```

[↑ Back to docs](pop3_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_c_docs.md)


## Z

### `ZERO_NULL`

```
  pop3_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  pop3_connect,                     /* connect_it */
```

[↑ Back to docs](pop3_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
