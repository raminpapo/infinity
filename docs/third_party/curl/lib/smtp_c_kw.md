# Keywords Index: smtp.c

**Source:** `third_party/curl/lib/smtp.c`
**Total Keywords:** 500

---


## A

### `ACE`

```
       either the local address or hostname parts. This is regardless of
       whether the hostname is encoded using IDN ACE */
    bool utf8 = FALSE...
```

[↑ Back to docs](smtp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_c_docs.md)

### `API`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `ASCII`

```
      utf8 = (conn->proto.smtpc.utf8_supported) &&
             ((host.encalloc) || (!Curl_is_ASCII_name(address)) ||
              (!Curl_is_ASCII_na...
```

[↑ Back to docs](smtp_c_docs.md)

### `AUTH`

```
  smtp_get_message,     /* Get SASL response message */
  512 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  334,          ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Access`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-...
```

[↑ Back to docs](smtp_c_docs.md)

### `Add`

```

    /* Add external headers and mime version. */
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
```

[↑ Back to docs](smtp_c_docs.md)

### `Advance`

```

      /* Advance past the AUTH keyword */
      line += 5;
```

[↑ Back to docs](smtp_c_docs.md)

### `Allocate`

```

/* Allocate and initialize the SMTP struct for the current Curl_easy if
   required */
```

[↑ Back to docs](smtp_c_docs.md)

### `Applications`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `Attempt`

```

    /* Attempt to convert the hostname to IDN ACE */
    (void) Curl_idnconvert_hostname(host);
```

[↑ Back to docs](smtp_c_docs.md)

### `Authenticated`

```
    case SASL_DONE:
      smtp_state(data, SMTP_STOP);  /* Authenticated */
      break;
```

[↑ Back to docs](smtp_c_docs.md)

### `Authentication`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Authorization`

```
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](smtp_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `about`

```
      /* An invalid mailbox was provided but we will simply let the server
         worry about that and reply with a 501 error */
      from = aprint...
```

[↑ Back to docs](smtp_c_docs.md)

### `absent`

```

      /* Send the VRFY command (Note: The hostname part may be absent when the
         host is a local system) */
```

[↑ Back to docs](smtp_c_docs.md)

### `access`

```
    else {
      failf(data, "Remote access denied: %d", smtpcode);
      result = CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](smtp_c_docs.md)

### `according`

```
 * This is the actual DO function for SMTP. Transfer a mail, send a command
 * or get some data according to the options previously setup.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `action`

```
 *
 * Performs the quit action prior to sclose() being called.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `actual`

```
 *
 * This is the actual DO function for SMTP. Transfer a mail, send a command
 * or get some data according to the options previously setup.
```

[↑ Back to docs](smtp_c_docs.md)

### `add`

```
static CURLcode smtp_parse_custom_request(struct Curl_easy *data);
static CURLcode smtp_parse_address(const char *fqma,
                              ...
```

[↑ Back to docs](smtp_c_docs.md)

### `additional`

```
        if(ctx->n_eob >= SMTP_EOB_FIND_LEN) {
          /* matched the EOB prefix and seeing additional char, add '.' */
          result = Curl_bufq_...
```

[↑ Back to docs](smtp_c_docs.md)

### `address`

```
static CURLcode smtp_parse_custom_request(struct Curl_easy *data);
static CURLcode smtp_parse_address(const char *fqma,
                              ...
```

[↑ Back to docs](smtp_c_docs.md)

### `addresses`

```
  /* If there is multiple RCPT TO to be issued, it is possible to ignore errors
     and proceed with only the valid addresses. */
  is_smtp_blocking_...
```

[↑ Back to docs](smtp_c_docs.md)

### `after`

```
      break;
    case SASL_IDLE:            /* No mechanism left after cancellation */
      failf(data, "Authentication cancelled");
```

[↑ Back to docs](smtp_c_docs.md)

### `all`

```
  /* Do we have a command response? This should be the response code followed
     by a space and optionally some text as per RFC-5321 and as outlined...
```

[↑ Back to docs](smtp_c_docs.md)

### `allocated`

```
 *                           may not contain UTF-8 characters).
 * address        [in/out] - A new allocated buffer which holds the local
 *          ...
```

[↑ Back to docs](smtp_c_docs.md)

### `allow`

```
 *
 * Sends an AUTH command allowing the client to login with the given SASL
 * authentication mechanism.
```

[↑ Back to docs](smtp_c_docs.md)

### `allowing`

```
 *
 * Sends an AUTH command allowing the client to login with the given SASL
 * authentication mechanism.
```

[↑ Back to docs](smtp_c_docs.md)

### `already`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `always`

```

  /* We always support persistent connections in SMTP */
  connkeep(conn, "SMTP default");
```

[↑ Back to docs](smtp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_c_docs.md)

### `another`

```
        if(buf[i] == SMTP_EOB[ctx->n_eob]) {
          /* matching another char of the EOB */
          ++ctx->n_eob;
```

[↑ Back to docs](smtp_c_docs.md)

### `any`

```
     based address then quickly scan through the recipient list and check if
     any there do, as we need to correctly identify our support for SMTPU...
```

[↑ Back to docs](smtp_c_docs.md)

### `appropriate`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism.
```

[↑ Back to docs](smtp_c_docs.md)

### `aprintf`

```
    if(host.name) {
      from = aprintf("<%s@%s>", address, host.name);

```

[↑ Back to docs](smtp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_c_docs.md)

### `argument`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `around`

```
  /* We cannot send quit unconditionally. If this connection is stale or
     bad in any way, sending quit and waiting around here will make the
     ...
```

[↑ Back to docs](smtp_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](smtp_c_docs.md)

### `attach`

```
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                        /* attach connection */
  PORT_SMTP,                   ...
```

[↑ Back to docs](smtp_c_docs.md)

### `attempt`

```

    /* If Curl_idnconvert_hostname() fails then we shall attempt to continue
       and send the hostname using UTF-8 rather than as 7-bit ACE (which...
```

[↑ Back to docs](smtp_c_docs.md)

### `auth`

```
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `auth_supported`

```
  smtpc->tls_supported = FALSE;           /* Clear the TLS capability */
  smtpc->auth_supported = FALSE;          /* Clear the AUTH capability */

```

[↑ Back to docs](smtp_c_docs.md)

### `authenticate`

```

  /* Check we have enough data to authenticate with, and the
     server supports authentication, and end the connect phase if not */
```

[↑ Back to docs](smtp_c_docs.md)

### `authentication`

```
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `authmechs`

```

  smtpc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanism yet */
  smtpc->sasl.authused = SASL_AUTH_NONE;  /* Clear the authentication me...
```

[↑ Back to docs](smtp_c_docs.md)

### `authused`

```
  smtpc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanism yet */
  smtpc->sasl.authused = SASL_AUTH_NONE;  /* Clear the authentication mec...
```

[↑ Back to docs](smtp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)


## B

### `BIT`

```
                       have been received so far */
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned ...
```

[↑ Back to docs](smtp_c_docs.md)

### `BLOCKING`

```
 * Disconnect from an SMTP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  ctx->n_eob = 2;
  Curl_bufq_init2(&ctx->buf, (16 * 1024), 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](smtp_c_docs.md)

### `Body`

```
  size_t n_eob; /* how many EOB bytes we matched so far */
  size_t eob;       /* Number of bytes of the EOB (End Of Body) that
                      ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Busy`

```

  /* Busy upgrading the connection; right now all I/O is SSL/TLS, not SMTP */
upgrade_tls:
```

[↑ Back to docs](smtp_c_docs.md)

### `back`

```
        else if(data->set.use_ssl == CURLUSESSL_TRY)
          /* Fallback and carry on with authentication */
          result = smtp_perform_authent...
```

[↑ Back to docs](smtp_c_docs.md)

### `bad`

```
  if(status) {
    connclose(conn, "SMTP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](smtp_c_docs.md)

### `based`

```
 *
 * Sends a SMTP based command.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_c_docs.md)

### `been`

```
/* For POSTDATA responses, which are received after the entire DATA
   part has been sent to the server */
static CURLcode smtp_state_postdata_resp(st...
```

[↑ Back to docs](smtp_c_docs.md)

### `before`

```
      /* During UPGRADETLS, leave the read loop as we need to connect
       * (e.g. TLS handshake) before we continue sending/receiving. */
      if(...
```

[↑ Back to docs](smtp_c_docs.md)

### `being`

```
 *
 * Performs the quit action prior to sclose() being called.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `between`

```
 *
 * Performs all commands done before a regular transfer between a local and a
 * remote host.
```

[↑ Back to docs](smtp_c_docs.md)

### `bit`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](smtp_c_docs.md)

### `bits`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](smtp_c_docs.md)

### `blen`

```
                            struct Curl_creader *reader,
                            char *buf, size_t blen,
                            size_t *pnrea...
```

[↑ Back to docs](smtp_c_docs.md)

### `body`

```
  else {
    if(!data->req.no_body)
      result = Curl_client_write(data, CLIENTWRITE_BODY, line, len);
```

[↑ Back to docs](smtp_c_docs.md)

### `bool`

```
/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode smtp_do(struct Curl_easy *data, b...
```

[↑ Back to docs](smtp_c_docs.md)

### `break`

```
         message[len] != '\t')
        break;

```

[↑ Back to docs](smtp_c_docs.md)

### `buf`

```
#include "curl_gethostname.h"
#include "bufref.h"
#include "curl_sasl.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `buffer`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `bufq`

```
  struct Curl_creader super;
  struct bufq buf;
  size_t n_eob; /* how many EOB bytes we matched so far */
```

[↑ Back to docs](smtp_c_docs.md)

### `bufref`

```
#include "curl_gethostname.h"
#include "bufref.h"
#include "curl_sasl.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_c_docs.md)

### `bytes`

```
  struct bufq buf;
  size_t n_eob; /* how many EOB bytes we matched so far */
  size_t eob;       /* Number of bytes of the EOB (End Of Body) that
```

[↑ Back to docs](smtp_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
    if(!data->req.no_body)
      result = Curl_client_write(data, CLIENTWRITE_BODY, line, len);

```

[↑ Back to docs](smtp_c_docs.md)

### `COMMAND`

```
  else if(line[3] == '-' &&
          (smtpc->state == SMTP_EHLO || smtpc->state == SMTP_COMMAND)) {
    result = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_c_docs.md)

### `CRAM`

```
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `CRLF`

```
  /* Initial data character is the first character in line: it is implicitly
     preceded by a virtual CRLF. */
  smtp->trailing_crlf = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
      infof(data, "No known authentication mechanisms supported");
      result = CURLE_LOGIN_DENIED;
    }
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!from) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
      failf(data, "Remote access denied: %d", smtpcode);
      result = CURLE_REMOTE_ACCESS_DENIED;
    }
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_SEND_ERROR`

```
    failf(data, "MAIL failed: %d", smtpcode);
    result = CURLE_SEND_ERROR;
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    else
      result = CURLE_URL_MALFORMAT;

```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
      failf(data, "STARTTLS denied, code %d", smtpcode);
      result = CURLE_USE_SSL_FAILED;
    }
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
    failf(data, "Got unexpected smtp-server response: %d", smtpcode);
    result = CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLPROTO_SMTP`

```
  PORT_SMTP,                        /* defport */
  CURLPROTO_SMTP,                   /* protocol */
  CURLPROTO_SMTP,                   /* family */
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLPROTO_SMTPS`

```
  PORT_SMTPS,                       /* defport */
  CURLPROTO_SMTPS,                  /* protocol */
  CURLPROTO_SMTP,                   /* family */
```

[↑ Back to docs](smtp_c_docs.md)

### `CURLUSESSL_TRY`

```
  if(smtpcode != 220) {
    if(data->set.use_ssl != CURLUSESSL_TRY) {
      failf(data, "STARTTLS denied, code %d", smtpcode);
```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_CR_CONTENT_ENCODE`

```
  result = Curl_creader_create(&reader, data, &cr_eob,
                               CURL_CR_CONTENT_ENCODE);
  if(!result)
```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_DISABLE_MIME`

```

#ifndef CURL_DISABLE_MIME
  /* Prepare the mime data if some. */
```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#ifndef CURL_DISABLE_SMTP

```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct smtp_conn *smtpc = &data->conn->proto.smtpc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  if(conn->proto.smtpc.size_supported && data->state.infilesize > 0) {
    size = aprintf("%" CURL_FORMAT_CURL_OFF_T, data->state.infilesize);

```

[↑ Back to docs](smtp_c_docs.md)

### `CURL_XFER_SEND`

```
    /* SMTP upload */
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](smtp_c_docs.md)

### `CURLcode`

```
/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode smtp_do(struct Curl_easy *data, b...
```

[↑ Back to docs](smtp_c_docs.md)

### `Calculate`

```

  /* Calculate the SASL login details */
  result = Curl_sasl_start(&smtpc->sasl, data, FALSE, &progress);
```

[↑ Back to docs](smtp_c_docs.md)

### `Call`

```

/* Called repeatedly until done from multi.c */
static CURLcode smtp_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](smtp_c_docs.md)

### `Called`

```

/* Called repeatedly until done from multi.c */
static CURLcode smtp_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](smtp_c_docs.md)

### `Cancel`

```
  smtp_continue_auth,   /* Send authentication continuation */
  smtp_cancel_auth,     /* Cancel authentication */
  smtp_get_message,     /* Get SASL...
```

[↑ Back to docs](smtp_c_docs.md)

### `Carry`

```

  /* Carry out the perform */
  result = smtp_perform(data, &connected, dophase_done);
```

[↑ Back to docs](smtp_c_docs.md)

### `Change`

```
{
  /* Change the connection handler */
  conn->handler = &Curl_handler_smtps;
```

[↑ Back to docs](smtp_c_docs.md)

### `Check`

```
 *
 * Checks for an ending SMTP status code at the start of the given string, but
 * also detects various capabilities from the EHLO response includin...
```

[↑ Back to docs](smtp_c_docs.md)

### `Checks`

```
 *
 * Checks for an ending SMTP status code at the start of the given string, but
 * also detects various capabilities from the EHLO response includin...
```

[↑ Back to docs](smtp_c_docs.md)

### `Cleanup`

```

  /* Cleanup our per-request based variables */
  Curl_safefree(smtp->custom);
```

[↑ Back to docs](smtp_c_docs.md)

### `Clear`

```
  smtpc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanism yet */
  smtpc->sasl.authused = SASL_AUTH_NONE;  /* Clear the authentication mec...
```

[↑ Back to docs](smtp_c_docs.md)

### `Code`

```
  512 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  334,                  /* Code received when continuation is expected *...
```

[↑ Back to docs](smtp_c_docs.md)

### `Command`

```
     (!smtp->rcpt && smtpcode/100 != 2 && smtpcode != 1)) {
    failf(data, "Command failed: %d", smtpcode);
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](smtp_c_docs.md)

### `Configuration`

```
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* Configuration flags */
};
```

[↑ Back to docs](smtp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufq_cread`

```
  if(!Curl_bufq_is_empty(&ctx->buf)) {
    result = Curl_bufq_cread(&ctx->buf, buf, blen, pnread);
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufq_cwrite`

```
          /* matched the EOB prefix and seeing additional char, add '.' */
          result = Curl_bufq_cwrite(&ctx->buf, buf + start, i - start, &n);...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufq_free`

```
  (void)data;
  Curl_bufq_free(&ctx->buf);
}
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufq_init2`

```
  ctx->n_eob = 2;
  Curl_bufq_init2(&ctx->buf, (16 * 1024), 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(!ctx->read_eos && Curl_bufq_is_empty(&ctx->buf)) {
    /* Get more and convert it when needed */
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufref_ptr`

```
  struct smtp_conn *smtpc = &data->conn->proto.smtpc;
  const char *ir = (const char *) Curl_bufref_ptr(initresp);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_bufref_set`

```
    message[++len] = '\0';
    Curl_bufref_set(out, message, len, NULL);
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_checkheaders`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_client_write`

```
    if(!data->req.no_body)
      result = Curl_client_write(data, CLIENTWRITE_BODY, line, len);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_conn_connect`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);
  if(!result) {
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_conn_is_connected`

```

  *connected = Curl_conn_is_connected(data->conn, FIRSTSOCKET);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_conn_is_ssl`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader`

```
    if(!result)
      result = Curl_creader_set_mime(data, &data->set.mimepost);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_add`

```
  if(!result)
    result = Curl_creader_add(data, reader);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_create`

```

  result = Curl_creader_create(&reader, data, &cr_eob,
                               CURL_CR_CONTENT_ENCODE);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_done`

```
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
  sizeof(struct cr_eob_ctx)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_is_paused`

```
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_needs_rewind`

```
  cr_eob_close,
  Curl_creader_def_needs_rewind,
  cr_eob_total_length,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_resume_from`

```
  cr_eob_total_length,
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_rewind`

```
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_def_unpause`

```
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_free`

```
  if(result && reader)
    Curl_creader_free(data, reader);
  return result;
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_read`

```
    /* Get more and convert it when needed */
    result = Curl_creader_read(data, reader->next, buf, blen, &nread, &eos);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_set_fread`

```
  {
    result = Curl_creader_set_fread(data, data->state.infilesize);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_set_mime`

```
    if(!result)
      result = Curl_creader_set_mime(data, &data->set.mimepost);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_creader_total_length`

```
      goto out;
    data->state.infilesize = Curl_creader_total_length(data);
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_crtype`

```

static const struct Curl_crtype cr_eob = {
  "cr-smtp-eob",
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_dyn_ptr`

```
{
  char *message = Curl_dyn_ptr(&data->conn->proto.smtpc.pp.recvbuf);
  size_t len = data->conn->proto.smtpc.pp.nfinal;
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_easy`

```
/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode smtp_do(struct Curl_easy *data, b...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_free_idnconverted_hostname`

```

      Curl_free_idnconverted_hostname(&host);
      free(address);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_gethostname`

```
  if(!*path) {
    if(!Curl_gethostname(localhost, sizeof(localhost)))
      path = localhost;
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_smtp = {
  "smtp",                           /* scheme */
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_handler_smtp`

```

const struct Curl_handler Curl_handler_smtp = {
  "smtp",                           /* scheme */
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_handler_smtps`

```

const struct Curl_handler Curl_handler_smtps = {
  "smtps",                          /* scheme */
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_idnconvert_hostname`

```
    /* Attempt to convert the hostname to IDN ACE */
    (void) Curl_idnconvert_hostname(host);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_is_ASCII_name`

```
      utf8 = (conn->proto.smtpc.utf8_supported) &&
             ((host.encalloc) || (!Curl_is_ASCII_name(address)) ||
              (!Curl_is_ASCII_na...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_mime_add_header`

```
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
                  ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_mime_prepare_headers`

```
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
    result = Curl_mime_prepare_headers(data, &data->set.mimepost, NULL,
            ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define smtp_to_smtps(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
  Curl_pgrsSetUploadSize(data, -1);
  Curl_pgrsSetDownloadSize(data, -1);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
  /* Set the progress data */
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
    /* Set the progress upload size */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_disconnect`

```
  /* Disconnect from the server */
  Curl_pp_disconnect(&smtpc->pp);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_flushsend`

```
  if(pp->sendleft)
    return Curl_pp_flushsend(data, pp);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_getsock`

```
{
  return Curl_pp_getsock(data, &conn->proto.smtpc.pp, socks);
}
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_init`

```
  /* Initialise the pingpong layer */
  Curl_pp_init(pp);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_moredata`

```
    }
  } while(!result && smtpc->state != SMTP_STOP && Curl_pp_moredata(pp));

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_readresp`

```
    /* Read the response from the server */
    result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &smtpcode, &nread);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_sendf`

```
  /* Send the EHLO command */
  result = Curl_pp_sendf(data, &smtpc->pp, "EHLO %s", smtpc->domain);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_pp_statemach`

```

  result = Curl_pp_statemach(data, &smtpc->pp, FALSE, FALSE);
  *done = (smtpc->state == SMTP_STOP) ? TRUE : FALSE;
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_safefree`

```
  /* Cleanup our per-request based variables */
  Curl_safefree(smtp->custom);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_can_authenticate`

```
  if(!smtpc->auth_supported ||
     !Curl_sasl_can_authenticate(&smtpc->sasl, data)) {
    smtp_state(data, SMTP_STOP);
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_cleanup`

```
  /* Cleanup the SASL module */
  Curl_sasl_cleanup(conn, smtpc->sasl.authused);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_continue`

```

  result = Curl_sasl_continue(&smtpc->sasl, data, smtpcode, &progress);
  if(!result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_decode_mech`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_init`

```
  /* Initialize the SASL storage */
  Curl_sasl_init(&smtpc->sasl, data, &saslsmtp);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
    if(strncasecompare(key, "AUTH=", 5))
      result = Curl_sasl_parse_url_auth_option(&smtpc->sasl,
                                               v...
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_sasl_start`

```
  /* Calculate the SASL login details */
  result = Curl_sasl_start(&smtpc->sasl, data, FALSE, &progress);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_ssl_cfilter_add`

```
  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
    if(result)
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_urldecode`

```
  /* URL decode the path and use it as the domain in our EHLO */
  return Curl_urldecode(path, 0, &smtpc->domain, NULL, REJECT_CTRL);
}
```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_xfer_setup1`

```
    /* SMTP upload */
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](smtp_c_docs.md)

### `Curl_xfer_setup_nop`

```
    /* no data to transfer */
    Curl_xfer_setup_nop(data);

```

[↑ Back to docs](smtp_c_docs.md)

### `called`

```
 *
 * Performs the quit action prior to sclose() being called.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `caller`

```
 *                           address part of the mailbox. This buffer must be
 *                           free'ed by the caller.
 * host           [i...
```

[↑ Back to docs](smtp_c_docs.md)

### `calling`

```
 * to be either a local mailbox or an invalid mailbox (depending on what the
 * calling function deems it to be) then the input will simply be returne...
```

[↑ Back to docs](smtp_c_docs.md)

### `calloc`

```
      utf8 = (conn->proto.smtpc.utf8_supported) &&
             ((host.encalloc) || (!Curl_is_ASCII_name(address)) ||
              (!Curl_is_ASCII_na...
```

[↑ Back to docs](smtp_c_docs.md)

### `can`

```
                                   const struct bufref *resp);
static CURLcode smtp_cancel_auth(struct Curl_easy *data, const char *mech);
static CURL...
```

[↑ Back to docs](smtp_c_docs.md)

### `cancellation`

```
 *
 * Sends SASL cancellation.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `cancelled`

```
    case SASL_IDLE:            /* No mechanism left after cancellation */
      failf(data, "Authentication cancelled");
      result = CURLE_LOGIN_DE...
```

[↑ Back to docs](smtp_c_docs.md)

### `cannot`

```
    /* Remembering the last failure which we can report if all "RCPT TO" have
       failed and we cannot proceed. */
    smtp->rcpt_last_error = smtp...
```

[↑ Back to docs](smtp_c_docs.md)

### `capabilities`

```
 * Checks for an ending SMTP status code at the start of the given string, but
 * also detects various capabilities from the EHLO response including t...
```

[↑ Back to docs](smtp_c_docs.md)

### `capability`

```
                                             used for esmtp connections */
  smtpc->tls_supported = FALSE;           /* Clear the TLS capability */
  ...
```

[↑ Back to docs](smtp_c_docs.md)

### `carry`

```
        else if(data->set.use_ssl == CURLUSESSL_TRY)
          /* Fallback and carry on with authentication */
          result = smtp_perform_authent...
```

[↑ Back to docs](smtp_c_docs.md)

### `case`

```
#include "strtoofft.h"
#include "strcase.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `cause`

```
     bad in any way, sending quit and waiting around here will make the
     disconnect wait in vain and cause more problems than we need to. */

```

[↑ Back to docs](smtp_c_docs.md)

### `cfilters`

```
#include "vtls/vtls.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `change`

```
 *
 * This is the ONLY way to change SMTP state!
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `changes`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](smtp_c_docs.md)

### `char`

```
static CURLcode smtp_parse_custom_request(struct Curl_easy *data);
static CURLcode smtp_parse_address(const char *fqma,
                              ...
```

[↑ Back to docs](smtp_c_docs.md)

### `character`

```
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains UTF-8 characters, in...
```

[↑ Back to docs](smtp_c_docs.md)

### `characters`

```
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains UTF-8 characters, in...
```

[↑ Back to docs](smtp_c_docs.md)

### `check`

```
  ZERO_NULL,                        /* write_resp_hd */
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                       ...
```

[↑ Back to docs](smtp_c_docs.md)

### `checked`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `client`

```
 *
 * Sends an AUTH command allowing the client to login with the given SASL
 * authentication mechanism.
```

[↑ Back to docs](smtp_c_docs.md)

### `closure`

```
  if(status) {
    connclose(conn, "SMTP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](smtp_c_docs.md)

### `code`

```
/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode smtp_do(struct Curl_easy *data, b...
```

[↑ Back to docs](smtp_c_docs.md)

### `command`

```
  "smtp",               /* The service name */
  smtp_perform_auth,    /* Send authentication command */
  smtp_continue_auth,   /* Send authenticatio...
```

[↑ Back to docs](smtp_c_docs.md)

### `commands`

```
      /* Establish whether we should report that we support SMTPUTF8 for EXPN
         commands to the server as per RFC-6531 sect. 3.1 point 6 */
   ...
```

[↑ Back to docs](smtp_c_docs.md)

### `communication`

```
 *
 * Sends the EHLO command to not only initialise communication with the ESMTP
 * server but to also obtain a list of server side supported capabili...
```

[↑ Back to docs](smtp_c_docs.md)

### `complete`

```
  if(*dophase_done)
    DEBUGF(infof(data, "DO phase is complete"));

```

[↑ Back to docs](smtp_c_docs.md)

### `completed`

```

/* Call this when the DO phase has completed */
static CURLcode smtp_dophase_done(struct Curl_easy *data, bool connected)
```

[↑ Back to docs](smtp_c_docs.md)

### `components`

```
 *
 * Parse the URL path into separate path components.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `connclose`

```
  if(status) {
    connclose(conn, "SMTP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](smtp_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                        /* do_more */
  smtp_connect,                     /* connect_it */
  smtp_multi_statemach,             /* connecti...
```

[↑ Back to docs](smtp_c_docs.md)

### `connect_only`

```
  }
  else if(!data->set.connect_only && data->set.mail_rcpt &&
          (data->state.upload || IS_MIME_POST(data))) {
```

[↑ Back to docs](smtp_c_docs.md)

### `connectdata`

```
static CURLcode smtp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode smtp_mul...
```

[↑ Back to docs](smtp_c_docs.md)

### `connected`

```
 */
static CURLcode smtp_perform(struct Curl_easy *data, bool *connected,
                             bool *dophase_done)
```

[↑ Back to docs](smtp_c_docs.md)

### `connecting`

```
  smtp_connect,                     /* connect_it */
  smtp_multi_statemach,             /* connecting */
  smtp_doing,                       /* doing...
```

[↑ Back to docs](smtp_c_docs.md)

### `connection`

```
static CURLcode smtp_doing(struct Curl_easy *data, bool *dophase_done);
static CURLcode smtp_setup_connection(struct Curl_easy *data,
                ...
```

[↑ Back to docs](smtp_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                        /* write_resp_hd */
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                       ...
```

[↑ Back to docs](smtp_c_docs.md)

### `connections`

```
  smtpc->sasl.authused = SASL_AUTH_NONE;  /* Clear the authentication mechanism
                                             used for esmtp connection...
```

[↑ Back to docs](smtp_c_docs.md)

### `connkeep`

```
  /* We always support persistent connections in SMTP */
  connkeep(conn, "SMTP default");

```

[↑ Back to docs](smtp_c_docs.md)

### `considered`

```
 *
 * This function should do everything that is to be considered a part of
 * the connection phase.
```

[↑ Back to docs](smtp_c_docs.md)

### `const`

```
static CURLcode smtp_parse_custom_request(struct Curl_easy *data);
static CURLcode smtp_parse_address(const char *fqma,
                              ...
```

[↑ Back to docs](smtp_c_docs.md)

### `contain`

```
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains UTF-8 characters, in...
```

[↑ Back to docs](smtp_c_docs.md)

### `contains`

```
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains UTF-8 characters, in...
```

[↑ Back to docs](smtp_c_docs.md)

### `continuation`

```
  smtp_perform_auth,    /* Send authentication command */
  smtp_continue_auth,   /* Send authentication continuation */
  smtp_cancel_auth,     /* Ca...
```

[↑ Back to docs](smtp_c_docs.md)

### `continue`

```
                                  const struct bufref *initresp);
static CURLcode smtp_continue_auth(struct Curl_easy *data, const char *mech,
       ...
```

[↑ Back to docs](smtp_c_docs.md)

### `conversion`

```
 *
 * Should a UTF-8 hostname require conversion to IDN ACE and we cannot honor
 * that conversion then we shall return success. This allow the caller...
```

[↑ Back to docs](smtp_c_docs.md)

### `convert`

```
      /* Parse the mailbox to verify into the local address and hostname
         parts, converting the hostname to an IDN A-label if necessary */
   ...
```

[↑ Back to docs](smtp_c_docs.md)

### `converting`

```
      /* Parse the mailbox to verify into the local address and hostname
         parts, converting the hostname to an IDN A-label if necessary */
   ...
```

[↑ Back to docs](smtp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `correctly`

```
     based address then quickly scan through the recipient list and check if
     any there do, as we need to correctly identify our support for SMTPU...
```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob`

```
static CURLcode smtp_get_message(struct Curl_easy *data, struct bufref *out);
static CURLcode cr_eob_add(struct Curl_easy *data);

```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_add`

```
static CURLcode smtp_get_message(struct Curl_easy *data, struct bufref *out);
static CURLcode cr_eob_add(struct Curl_easy *data);

```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_close`

```

static void cr_eob_close(struct Curl_easy *data, struct Curl_creader *reader)
{
```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_ctx`

```

struct cr_eob_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_init`

```

static CURLcode cr_eob_init(struct Curl_easy *data,
                            struct Curl_creader *reader)
```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_read`

```
/* client reader doing SMTP End-Of-Body escaping. */
static CURLcode cr_eob_read(struct Curl_easy *data,
                            struct Curl_cread...
```

[↑ Back to docs](smtp_c_docs.md)

### `cr_eob_total_length`

```

static curl_off_t cr_eob_total_length(struct Curl_easy *data,
                                      struct Curl_creader *reader)
```

[↑ Back to docs](smtp_c_docs.md)

### `crlf`

```
  smtp_get_message,     /* Get SASL response message */
  512 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  334,          ...
```

[↑ Back to docs](smtp_c_docs.md)

### `ctx`

```

struct cr_eob_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](smtp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_do`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (smtp_perform).
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_gethostname`

```
#include "url.h"
#include "curl_gethostname.h"
#include "bufref.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_mime_headers`

```
    /* Add external headers and mime version. */
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
    result = Curl_mime_prepare_head...
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_off_t`

```

static curl_off_t cr_eob_total_length(struct Curl_easy *data,
                                      struct Curl_creader *reader)
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_sasl`

```
#include "bufref.h"
#include "curl_sasl.h"
#include "warnless.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](smtp_c_docs.md)

### `curl_slist`

```
    struct SMTP *smtp = data->req.p.smtp;
    struct curl_slist *rcpt = smtp->rcpt;

```

[↑ Back to docs](smtp_c_docs.md)

### `curl_socket_t`

```
static int smtp_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode smtp_doing(st...
```

[↑ Back to docs](smtp_c_docs.md)

### `curlheaders`

```
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
                  ...
```

[↑ Back to docs](smtp_c_docs.md)

### `curlx_sltosi`

```
    memcpy(tmpline, line, (len == 5 ? 5 : 3));
    *resp = curlx_sltosi(strtol(tmpline, NULL, 10));

```

[↑ Back to docs](smtp_c_docs.md)

### `current`

```

/* Allocate and initialize the SMTP struct for the current Curl_easy if
   required */
```

[↑ Back to docs](smtp_c_docs.md)

### `custom`

```
static CURLcode smtp_parse_url_path(struct Curl_easy *data);
static CURLcode smtp_parse_custom_request(struct Curl_easy *data);
static CURLcode smtp_p...
```

[↑ Back to docs](smtp_c_docs.md)


## D

### `DATA`

```
    "RCPT",
    "DATA",
    "POSTDATA",
```

[↑ Back to docs](smtp_c_docs.md)

### `DEBUGASSERT`

```
  CURLcode result = CURLE_OK;
  DEBUGASSERT(data);
  DEBUGASSERT(data->conn);
```

[↑ Back to docs](smtp_c_docs.md)

### `DEBUGBUILD`

```
  struct smtp_conn *smtpc = &data->conn->proto.smtpc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](smtp_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "DO phase starts"));

```

[↑ Back to docs](smtp_c_docs.md)

### `DIGEST`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
 * RFC3207 SMTP over TLS
```

[↑ Back to docs](smtp_c_docs.md)

### `DONE`

```
    switch(progress) {
    case SASL_DONE:
      smtp_state(data, SMTP_STOP);  /* Authenticated */
```

[↑ Back to docs](smtp_c_docs.md)

### `DOing`

```

/* Called from multi.c while DOing */
static CURLcode smtp_doing(struct Curl_easy *data, bool *dophase_done)
```

[↑ Back to docs](smtp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Default`

```
  235,                  /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Disconnect`

```
 *
 * Disconnect from an SMTP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
```

[↑ Back to docs](smtp_c_docs.md)

### `Does`

```
    while(rcpt && !utf8) {
      /* Does the hostname contain non-ASCII characters? */
      if(!Curl_is_ASCII_name(rcpt->data))
```

[↑ Back to docs](smtp_c_docs.md)

### `Domain`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `Draft`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-smtp-00.txt>
 * Draft   LOGIN SASL Mechanism ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Duplicate`

```

  /* Duplicate the fully qualified email address so we can manipulate it,
     ensuring it does not contain the delimiters if specified */
```

[↑ Back to docs](smtp_c_docs.md)

### `During`

```
      result = smtp_state_starttls_resp(data, smtpcode, smtpc->state);
      /* During UPGRADETLS, leave the read loop as we need to connect
       * ...
```

[↑ Back to docs](smtp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `dead`

```
static CURLcode smtp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode smtp_mul...
```

[↑ Back to docs](smtp_c_docs.md)

### `dead_connection`

```
                                struct connectdata *conn,
                                bool dead_connection)
{
```

[↑ Back to docs](smtp_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](smtp_c_docs.md)

### `decode`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](smtp_c_docs.md)

### `decodes`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (smtp_perform).
```

[↑ Back to docs](smtp_c_docs.md)

### `deems`

```
 * to be either a local mailbox or an invalid mailbox (depending on what the
 * calling function deems it to be) then the input will simply be returne...
```

[↑ Back to docs](smtp_c_docs.md)

### `default`

```
      break;
    default:
      break;
```

[↑ Back to docs](smtp_c_docs.md)

### `define`

```
#else
#define smtp_to_smtps(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](smtp_c_docs.md)

### `defined`

```
  struct smtp_conn *smtpc = &data->conn->proto.smtpc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](smtp_c_docs.md)

### `defport`

```
  ZERO_NULL,                        /* attach connection */
  PORT_SMTP,                        /* defport */
  CURLPROTO_SMTP,                   /* p...
```

[↑ Back to docs](smtp_c_docs.md)

### `delimiters`

```
  /* Duplicate the fully qualified email address so we can manipulate it,
     ensuring it does not contain the delimiters if specified */
  char *dup...
```

[↑ Back to docs](smtp_c_docs.md)

### `denied`

```
    if(data->set.use_ssl != CURLUSESSL_TRY) {
      failf(data, "STARTTLS denied, code %d", smtpcode);
      result = CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](smtp_c_docs.md)

### `depending`

```
 * If an mailbox '@' separator cannot be located then the mailbox is considered
 * to be either a local mailbox or an invalid mailbox (depending on wh...
```

[↑ Back to docs](smtp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_c_docs.md)

### `details`

```

  /* Calculate the SASL login details */
  result = Curl_sasl_start(&smtpc->sasl, data, FALSE, &progress);
```

[↑ Back to docs](smtp_c_docs.md)

### `detects`

```
 * Checks for an ending SMTP status code at the start of the given string, but
 * also detects various capabilities from the EHLO response including t...
```

[↑ Back to docs](smtp_c_docs.md)

### `did`

```
      /* if we last matched a CRLF or if the data was empty, add ".\r\n"
       * to end the body. If we sent something and it did not end with "\r\n"...
```

[↑ Back to docs](smtp_c_docs.md)

### `disconnect`

```
static CURLcode smtp_connect(struct Curl_easy *data, bool *done);
static CURLcode smtp_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](smtp_c_docs.md)

### `disconnecting`

```
                                     struct connectdata *conn,
                                     bool disconnecting)
{
```

[↑ Back to docs](smtp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_c_docs.md)

### `do_it`

```
  smtp_setup_connection,            /* setup_connection */
  smtp_do,                          /* do_it */
  smtp_done,                        /* done...
```

[↑ Back to docs](smtp_c_docs.md)

### `do_more`

```
  smtp_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  smtp_connect,                     /* connect_it */
```

[↑ Back to docs](smtp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `does`

```
 *
 * The DONE function. This does what needs to be done after a single DO has
 * performed.
```

[↑ Back to docs](smtp_c_docs.md)

### `doing`

```
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode smtp_doing(struct Curl_easy *data, bool *dophase_done);
stati...
```

[↑ Back to docs](smtp_c_docs.md)

### `doing_getsock`

```
  smtp_getsock,                     /* proto_getsock */
  smtp_getsock,                     /* doing_getsock */
  ZERO_NULL,                        /*...
```

[↑ Back to docs](smtp_c_docs.md)

### `domain`

```
  /* Send the EHLO command */
  result = Curl_pp_sendf(data, &smtpc->pp, "EHLO %s", smtpc->domain);

```

[↑ Back to docs](smtp_c_docs.md)

### `domore_getsock`

```
  smtp_getsock,                     /* doing_getsock */
  ZERO_NULL,                        /* domore_getsock */
  ZERO_NULL,                        /...
```

[↑ Back to docs](smtp_c_docs.md)

### `done`

```
/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode smtp_do(struct Curl_easy *data, b...
```

[↑ Back to docs](smtp_c_docs.md)

### `dophase_done`

```
                        struct connectdata *conn, curl_socket_t *socks);
static CURLcode smtp_doing(struct Curl_easy *data, bool *dophase_done);
stati...
```

[↑ Back to docs](smtp_c_docs.md)

### `draft`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-smtp-00.txt>
 * Draft   LOGIN SASL Mechanism ...
```

[↑ Back to docs](smtp_c_docs.md)


## E

### `EHLO`

```
 * Checks for an ending SMTP status code at the start of the given string, but
 * also detects various capabilities from the EHLO response including t...
```

[↑ Back to docs](smtp_c_docs.md)

### `EOB`

```

  /* Add the client reader doing STMP EOB escaping */
  result = cr_eob_add(data);
```

[↑ Back to docs](smtp_c_docs.md)

### `EOS`

```
                       have been received so far */
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned ...
```

[↑ Back to docs](smtp_c_docs.md)

### `ESMTP`

```
 *
 * Sends the EHLO command to not only initialise communication with the ESMTP
 * server but to also obtain a list of server side supported capabili...
```

[↑ Back to docs](smtp_c_docs.md)

### `EXPN`

```
    else {
      /* Establish whether we should report that we support SMTPUTF8 for EXPN
         commands to the server as per RFC-6531 sect. 3.1 poi...
```

[↑ Back to docs](smtp_c_docs.md)

### `Email`

```
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
 * RFC6532 Internationalized E...
```

[↑ Back to docs](smtp_c_docs.md)

### `Empty`

```
    else
      /* Empty AUTH, RFC-2554, sect. 5 */
      auth = strdup("<>");
```

[↑ Back to docs](smtp_c_docs.md)

### `End`

```
  else
    /* End of connect phase */
    smtp_state(data, SMTP_STOP);
```

[↑ Back to docs](smtp_c_docs.md)

### `Establish`

```

      /* Establish whether we should report SMTPUTF8 to the server for this
         mailbox as per RFC-6531 sect. 3.1 point 6 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Examples`

```
     by a space and optionally some text as per RFC-5321 and as outlined in
     Section 4. Examples of RFC-4954 but some email servers ignore this an...
```

[↑ Back to docs](smtp_c_docs.md)

### `Extension`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Extract`

```

        /* Extract the word */
        for(wordlen = 0; wordlen < len && line[wordlen] != ' ' &&
```

[↑ Back to docs](smtp_c_docs.md)


## F

### `FALSE`

```
  struct smtp_conn *smtpc = &conn->proto.smtpc;
  bool result = FALSE;
  (void)data;
```

[↑ Back to docs](smtp_c_docs.md)

### `FIRSTSOCKET`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](smtp_c_docs.md)

### `FROM`

```

  /* Calculate the FROM parameter */
  if(data->set.str[STRING_MAIL_FROM]) {
```

[↑ Back to docs](smtp_c_docs.md)

### `Fallback`

```
        else if(data->set.use_ssl == CURLUSESSL_TRY)
          /* Fallback and carry on with authentication */
          result = smtp_perform_authent...
```

[↑ Back to docs](smtp_c_docs.md)

### `Find`

```
  if(len > 4) {
    /* Find the start of the message */
    len -= 4;
```

[↑ Back to docs](smtp_c_docs.md)

### `Flush`

```

  /* Flush any data that needs to be sent */
  if(pp->sendleft)
```

[↑ Back to docs](smtp_c_docs.md)

### `For`

```

/* For the initial server greeting */
static CURLcode smtp_state_servergreet_resp(struct Curl_easy *data,
```

[↑ Back to docs](smtp_c_docs.md)

### `Framework`

```
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](smtp_c_docs.md)


## G

### `GSSAPI`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Get`

```
  smtp_cancel_auth,     /* Cancel authentication */
  smtp_get_message,     /* Get SASL response message */
  512 - 8,              /* Max line len - ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Gets`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Got`

```
  if(smtpcode/100 != 2) {
    failf(data, "Got unexpected smtp-server response: %d", smtpcode);
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](smtp_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](smtp_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](smtp_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](smtp_c_docs.md)

### `HELO`

```
    "EHLO",
    "HELO",
    "STARTTLS",
```

[↑ Back to docs](smtp_c_docs.md)

### `HELP`

```
  else
    /* Send the non-recipient based command such as HELP */
    result = Curl_pp_sendf(data, &conn->proto.smtpc.pp, "%s",
```

[↑ Back to docs](smtp_c_docs.md)

### `HOSTNAME_MAX`

```
  const char *path = &data->state.up.path[1]; /* skip leading path */
  char localhost[HOSTNAME_MAX + 1];

```

[↑ Back to docs](smtp_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
#include "mime.h"
```

[↑ Back to docs](smtp_c_docs.md)

### `Headers`

```
 * RFC6531 SMTP Extension for Internationalized Email
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](smtp_c_docs.md)


## I

### `IDN`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `IDNA`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `ISDIGIT`

```
  /* Nothing for us */
  if(len < 4 || !ISDIGIT(line[0]) || !ISDIGIT(line[1]) || !ISDIGIT(line[2]))
    return FALSE;
```

[↑ Back to docs](smtp_c_docs.md)

### `IS_MIME_POST`

```
  else if(!data->set.connect_only && data->set.mail_rcpt &&
          (data->state.upload || IS_MIME_POST(data))) {

```

[↑ Back to docs](smtp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Initial`

```

  /* Initialize the SASL storage */
  Curl_sasl_init(&smtpc->sasl, data, &saslsmtp);
```

[↑ Back to docs](smtp_c_docs.md)

### `Initialise`

```

  /* Initialise the pingpong layer */
  Curl_pp_init(pp);
```

[↑ Back to docs](smtp_c_docs.md)

### `Initialize`

```

  /* Initialize the SASL storage */
  Curl_sasl_init(&smtpc->sasl, data, &saslsmtp);
```

[↑ Back to docs](smtp_c_docs.md)

### `Initiates`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism.
```

[↑ Back to docs](smtp_c_docs.md)

### `Input`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Interface`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-smtp-00.txt>
 * Draft   LOGIN SASL Mechanism ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Internal`

```
    result = TRUE;
    *resp = 1;  /* Internal response code */
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `Internationalised`

```
                         size ? size : "",     /*                           */
                         utf8 ? " SMTPUTF8"    /* Internationalised mai...
```

[↑ Back to docs](smtp_c_docs.md)

### `Internationalized`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Kerberos`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
```

[↑ Back to docs](smtp_c_docs.md)


## L

### `LAST`

```
    "QUIT",
    /* LAST */
  };
```

[↑ Back to docs](smtp_c_docs.md)

### `LOGIN`

```
 * Draft   SMTP URL Interface   <draft-earhart-url-smtp-00.txt>
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Layer`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Local`

```

/* Local API functions */
static CURLcode smtp_regular_transfer(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](smtp_c_docs.md)

### `Loop`

```

      /* Loop through the data line */
      for(;;) {
```

[↑ Back to docs](smtp_c_docs.md)


## M

### `MAIL`

```
    "COMMAND",
    "MAIL",
    "RCPT",
```

[↑ Back to docs](smtp_c_docs.md)

### `MD5`

```
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `MIMEKIND_NONE`

```
  /* Prepare the mime data if some. */
  if(data->set.mimepost.kind != MIMEKIND_NONE) {
    /* Use the whole structure as data. */
```

[↑ Back to docs](smtp_c_docs.md)

### `MIMESTRATEGY_MAIL`

```
    result = Curl_mime_prepare_headers(data, &data->set.mimepost, NULL,
                                       NULL, MIMESTRATEGY_MAIL);

```

[↑ Back to docs](smtp_c_docs.md)

### `MIME_BODY_ONLY`

```
    /* Use the whole structure as data. */
    data->set.mimepost.flags &= ~(unsigned int)MIME_BODY_ONLY;

```

[↑ Back to docs](smtp_c_docs.md)

### `Make`

```

    /* Make sure real server never sends internal value */
    if(*resp == 1)
```

[↑ Back to docs](smtp_c_docs.md)

### `Mandatory`

```
                         "MAIL FROM:%s%s%s%s%s%s",
                         from,                 /* Mandatory                 */
                    ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Max`

```
  smtp_get_message,     /* Get SASL response message */
  512 - 8,              /* Max line len - strlen("AUTH ") - 1 space - crlf */
  334,          ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Mechanism`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Message`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Mime`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](smtp_c_docs.md)


## N

### `NOOP`

```
  else
    /* SMTP based command (VRFY, EXPN, NOOP, RSET or HELP) */
    result = smtp_perform_command(data);
```

[↑ Back to docs](smtp_c_docs.md)

### `NULL`

```
  smtp_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  smtp_connect,                     /* connect_it */
```

[↑ Back to docs](smtp_c_docs.md)

### `Names`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `Note`

```

      /* Send the VRFY command (Note: The hostname part may be absent when the
         host is a local system) */
```

[↑ Back to docs](smtp_c_docs.md)

### `Notes`

```
 *
 * Notes:
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Nothing`

```

  /* Nothing for us */
  if(len < 4 || !ISDIGIT(line[0]) || !ISDIGIT(line[1]) || !ISDIGIT(line[2]))
```

[↑ Back to docs](smtp_c_docs.md)

### `Null`

```
  else
    /* Null reverse-path, RFC-5321, sect. 3.6.3 */
    from = strdup("<>");
```

[↑ Back to docs](smtp_c_docs.md)

### `Number`

```
  size_t n_eob; /* how many EOB bytes we matched so far */
  size_t eob;       /* Number of bytes of the EOB (End Of Body) that
                      ...
```

[↑ Back to docs](smtp_c_docs.md)


## O

### `OAuth`

```
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](smtp_c_docs.md)

### `ONLY`

```
 *
 * This is the ONLY way to change SMTP state!
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Optional`

```
                         from,                 /* Mandatory                 */
                         auth ? " AUTH=" : "", /* Optional on AUTH supp...
```

[↑ Back to docs](smtp_c_docs.md)

### `Other`

```
    else {
      /* Other mechanisms not supported */
      infof(data, "No known authentication mechanisms supported");
```

[↑ Back to docs](smtp_c_docs.md)


## P

### `PINGPONG_SETUP`

```

  PINGPONG_SETUP(pp, smtp_statemachine, smtp_endofresp);

```

[↑ Back to docs](smtp_c_docs.md)

### `PLAIN`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](smtp_c_docs.md)

### `PORT_SMTP`

```
  ZERO_NULL,                        /* attach connection */
  PORT_SMTP,                        /* defport */
  CURLPROTO_SMTP,                   /* p...
```

[↑ Back to docs](smtp_c_docs.md)

### `PORT_SMTPS`

```
  ZERO_NULL,                        /* attach connection */
  PORT_SMTPS,                       /* defport */
  CURLPROTO_SMTPS,                  /* p...
```

[↑ Back to docs](smtp_c_docs.md)

### `POSTDATA`

```
    "DATA",
    "POSTDATA",
    "QUIT",
```

[↑ Back to docs](smtp_c_docs.md)

### `PPTRANSFER_BODY`

```
  /* Clear the transfer mode for the next request */
  smtp->transfer = PPTRANSFER_BODY;

```

[↑ Back to docs](smtp_c_docs.md)

### `PPTRANSFER_INFO`

```
    /* Requested no body means no transfer */
    smtp->transfer = PPTRANSFER_INFO;
  }
```

[↑ Back to docs](smtp_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_SMTP,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](smtp_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_SMTP,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](smtp_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_SMTP,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_SSL
  | PROTOPT_NOURLQUERY | PROTOPT_URLOPTIONS /* flags */
```

[↑ Back to docs](smtp_c_docs.md)

### `PROTOPT_URLOPTIONS`

```
  PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY | /* flags */
  PROTOPT_URLOPTIONS
};
```

[↑ Back to docs](smtp_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Parse`

```

      /* Parse the mailbox to verify into the local address and hostname
         parts, converting the hostname to an IDN A-label if necessary */
```

[↑ Back to docs](smtp_c_docs.md)

### `Perform`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Performs`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `Pipelining`

```

  /* Pipelining in response is forbidden. */
  if(data->conn->proto.smtpc.pp.overflow)
```

[↑ Back to docs](smtp_c_docs.md)

### `Prepare`

```
#ifndef CURL_DISABLE_MIME
  /* Prepare the mime data if some. */
  if(data->set.mimepost.kind != MIMEKIND_NONE) {
```

[↑ Back to docs](smtp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](smtp_c_docs.md)


## Q

### `QUIT`

```
    "POSTDATA",
    "QUIT",
    /* LAST */
```

[↑ Back to docs](smtp_c_docs.md)


## R

### `RCPT`

```
    "MAIL",
    "RCPT",
    "DATA",
```

[↑ Back to docs](smtp_c_docs.md)

### `REJECT_CTRL`

```
  /* URL decode the path and use it as the domain in our EHLO */
  return Curl_urldecode(path, 0, &smtpc->domain, NULL, REJECT_CTRL);
}
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC1870`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC2195`

```
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC2831`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2831 DIGEST-MD5 authentication
 * RFC3207 SMTP over TLS
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC3207`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC4422`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC4616`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC4752`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC4954`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4954 SMTP Authentication
 * RFC5321 SMTP protocol
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC5321`

```
 * RFC4954 SMTP Authentication
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC5890`

```
 * RFC5321 SMTP protocol
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC6531`

```
 * RFC5890 Internationalized Domain Names for Applications (IDNA)
 * RFC6531 SMTP Extension for Internationalized Email
 * RFC6532 Internationalized E...
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC6532`

```
 * RFC6531 SMTP Extension for Internationalized Email
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC6749`

```
 * RFC6532 Internationalized Email Headers
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](smtp_c_docs.md)

### `RFC8314`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-...
```

[↑ Back to docs](smtp_c_docs.md)

### `RSET`

```
  else
    /* SMTP based command (VRFY, EXPN, NOOP, RSET or HELP) */
    result = smtp_perform_command(data);
```

[↑ Back to docs](smtp_c_docs.md)

### `Read`

```
  do {
    /* Read the response from the server */
    result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &smtpcode, &nread);
```

[↑ Back to docs](smtp_c_docs.md)

### `Remembering`

```
  if(is_smtp_err) {
    /* Remembering the last failure which we can report if all "RCPT TO" have
       failed and we cannot proceed. */
```

[↑ Back to docs](smtp_c_docs.md)

### `Remote`

```
    else {
      failf(data, "Remote access denied: %d", smtpcode);
      result = CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](smtp_c_docs.md)

### `Requested`

```
  if(data->req.no_body) {
    /* Requested no body means no transfer */
    smtp->transfer = PPTRANSFER_INFO;
```

[↑ Back to docs](smtp_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Run`

```

    /* Run the state-machine */
    result = smtp_block_statemach(data, conn, FALSE);
```

[↑ Back to docs](smtp_c_docs.md)


## S

### `SASL`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_AUTH_DEFAULT`

```
  235,                  /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* ...
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_AUTH_NONE`

```

  smtpc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanism yet */
  smtpc->sasl.authused = SASL_AUTH_NONE;  /* Clear the authentication me...
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_DONE`

```
    switch(progress) {
    case SASL_DONE:
      smtp_state(data, SMTP_STOP);  /* Authenticated */
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_FLAG_BASE64`

```
  SASL_AUTH_DEFAULT,    /* Default mechanisms */
  SASL_FLAG_BASE64      /* Configuration flags */
};
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_IDLE`

```
      break;
    case SASL_IDLE:            /* No mechanism left after cancellation */
      failf(data, "Authentication cancelled");
```

[↑ Back to docs](smtp_c_docs.md)

### `SASL_INPROGRESS`

```
  if(!result) {
    if(progress == SASL_INPROGRESS)
      smtp_state(data, SMTP_AUTH);
```

[↑ Back to docs](smtp_c_docs.md)

### `SASLproto`

```
/* SASL parameters for the smtp protocol */
static const struct SASLproto saslsmtp = {
  "smtp",               /* The service name */
```

[↑ Back to docs](smtp_c_docs.md)

### `SERVERGREET`

```
    "STOP",
    "SERVERGREET",
    "EHLO",
```

[↑ Back to docs](smtp_c_docs.md)

### `SIZE`

```

  /* Calculate the optional SIZE parameter */
  if(conn->proto.smtpc.size_supported && data->state.infilesize > 0) {
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTPS`

```
/*
 * SMTPS protocol handler.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTPUTF8`

```
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains UTF-8 characters, in...
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_AUTH`

```
    if(progress == SASL_INPROGRESS)
      smtp_state(data, SMTP_AUTH);
    else {
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_COMMAND`

```
  else if(line[3] == '-' &&
          (smtpc->state == SMTP_EHLO || smtpc->state == SMTP_COMMAND)) {
    result = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_DATA`

```
        if(!result)
          smtp_state(data, SMTP_DATA);
      }
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_EHLO`

```
  else if(line[3] == '-' &&
          (smtpc->state == SMTP_EHLO || smtpc->state == SMTP_COMMAND)) {
    result = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_EOB`

```
/* this is the 5-bytes End-Of-Body marker for SMTP */
#define SMTP_EOB "\r\n.\r\n"
#define SMTP_EOB_FIND_LEN 3
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_EOB_FIND_LEN`

```
#define SMTP_EOB "\r\n.\r\n"
#define SMTP_EOB_FIND_LEN 3

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_HELO`

```
  if(!result)
    smtp_state(data, SMTP_HELO);

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_MAIL`

```
  if(!result)
    smtp_state(data, SMTP_MAIL);

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_POSTDATA`

```

    case SMTP_POSTDATA:
      result = smtp_state_postdata_resp(data, smtpcode, smtpc->state);
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_QUIT`

```
  if(!result)
    smtp_state(data, SMTP_QUIT);

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_RCPT`

```
  if(!result)
    smtp_state(data, SMTP_RCPT);

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_SERVERGREET`

```
    switch(smtpc->state) {
    case SMTP_SERVERGREET:
      result = smtp_state_servergreet_resp(data, smtpcode, smtpc->state);
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_STARTTLS`

```
  if(!result)
    smtp_state(data, SMTP_STARTTLS);

```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_STOP`

```
     !Curl_sasl_can_authenticate(&smtpc->sasl, data)) {
    smtp_state(data, SMTP_STOP);
    return result;
```

[↑ Back to docs](smtp_c_docs.md)

### `SMTP_UPGRADETLS`

```
    smtpc->ssldone = ssldone;
    if(smtpc->state != SMTP_UPGRADETLS)
      smtp_state(data, SMTP_UPGRADETLS);
```

[↑ Back to docs](smtp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](smtp_c_docs.md)

### `STARTTLS`

```
    "HELO",
    "STARTTLS",
    "UPGRADETLS",
```

[↑ Back to docs](smtp_c_docs.md)

### `STLS`

```
 *
 * Sends the STLS command to start the upgrade to TLS.
 */
```

[↑ Back to docs](smtp_c_docs.md)

### `STMP`

```

  /* Add the client reader doing STMP EOB escaping */
  result = cr_eob_add(data);
```

[↑ Back to docs](smtp_c_docs.md)

### `STOP`

```
  static const char * const names[] = {
    "STOP",
    "SERVERGREET",
```

[↑ Back to docs](smtp_c_docs.md)

### `STRCONST`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](smtp_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
  struct SMTP *smtp = data->req.p.smtp;
  const char *custom = data->set.str[STRING_CUSTOMREQUEST];

```

[↑ Back to docs](smtp_c_docs.md)

### `STRING_MAIL_AUTH`

```
  /* Calculate the optional AUTH parameter */
  if(data->set.str[STRING_MAIL_AUTH] && conn->proto.smtpc.sasl.authused) {
    if(data->set.str[STRING_M...
```

[↑ Back to docs](smtp_c_docs.md)

### `STRING_MAIL_FROM`

```
  /* Calculate the FROM parameter */
  if(data->set.str[STRING_MAIL_FROM]) {
    char *address = NULL;
```

[↑ Back to docs](smtp_c_docs.md)

### `Section`

```
     by a space and optionally some text as per RFC-5321 and as outlined in
     Section 4. Examples of RFC-4954 but some email servers ignore this an...
```

[↑ Back to docs](smtp_c_docs.md)

### `Security`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Send`

```
  "smtp",               /* The service name */
  smtp_perform_auth,    /* Send authentication command */
  smtp_continue_auth,   /* Send authenticatio...
```

[↑ Back to docs](smtp_c_docs.md)

### `Sending`

```
      /* We were not able to issue a successful RCPT TO command while going
         over recipients (potentially multiple). Sending back last error. ...
```

[↑ Back to docs](smtp_c_docs.md)

### `Sends`

```
 *
 * Sends the EHLO command to not only initialise communication with the ESMTP
 * server but to also obtain a list of server side supported capabili...
```

[↑ Back to docs](smtp_c_docs.md)

### `Service`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Set`

```

  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `Should`

```
 *
 * Should a UTF-8 hostname require conversion to IDN ACE and we cannot honor
 * that conversion then we shall return success. This allow the caller...
```

[↑ Back to docs](smtp_c_docs.md)

### `Simple`

```
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Size`

```
 *
 * RFC1870 SMTP Service Extension for Message Size
 * RFC2195 CRAM-MD5 authentication
```

[↑ Back to docs](smtp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_c_docs.md)

### `Some`

```
  else {
    /* Some RCPT TO commands have succeeded. */
    smtp->rcpt_had_ok = TRUE;
```

[↑ Back to docs](smtp_c_docs.md)

### `Start`

```
{
  /* Start the SSL connection */
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](smtp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_c_docs.md)

### `Store`

```

    /* Store the latest response for later retrieval if necessary */
    if(smtpc->state != SMTP_QUIT && smtpcode != 1)
```

[↑ Back to docs](smtp_c_docs.md)

### `Submission`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-...
```

[↑ Back to docs](smtp_c_docs.md)

### `Switch`

```
        if(smtpc->tls_supported)
          /* Switch to TLS connection now */
          result = smtp_perform_starttls(data, conn);
```

[↑ Back to docs](smtp_c_docs.md)


## T

### `TLS`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC3207 SMTP over TLS
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](smtp_c_docs.md)

### `TRUE`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](smtp_c_docs.md)

### `Terminate`

```

    /* Terminate the message */
    message[++len] = '\0';
```

[↑ Back to docs](smtp_c_docs.md)

### `Test`

```

        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
```

[↑ Back to docs](smtp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_c_docs.md)

### `Track`

```

  /* Track of whether we have successfully sent at least one RCPT TO command */
  smtp->rcpt_had_ok = FALSE;
```

[↑ Back to docs](smtp_c_docs.md)

### `Transfer`

```
 *
 * This is the actual DO function for SMTP. Transfer a mail, send a command
 * or get some data according to the options previously setup.
```

[↑ Back to docs](smtp_c_docs.md)


## U

### `UPGRADETLS`

```
    "STARTTLS",
    "UPGRADETLS",
    "AUTH",
```

[↑ Back to docs](smtp_c_docs.md)

### `URL`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-smtp-00.txt>
 * Draft   LOGIN SASL Mechanism ...
```

[↑ Back to docs](smtp_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](smtp_c_docs.md)

### `UTF`

```
  if(smtp->rcpt) {
    /* We notify the server we are sending UTF-8 data if a) it supports the
       SMTPUTF8 extension and b) The mailbox contains U...
```

[↑ Back to docs](smtp_c_docs.md)

### `Unexpectedly`

```
  else {
    failf(data, "Unexpectedly short EHLO response");
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](smtp_c_docs.md)

### `Use`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   SMTP URL Interface   <draft-earhart-url-...
```

[↑ Back to docs](smtp_c_docs.md)


## V

### `VRFY`

```

      /* Send the VRFY command (Note: The hostname part may be absent when the
         host is a local system) */
```

[↑ Back to docs](smtp_c_docs.md)

### `Version`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](smtp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_c_docs.md)


## Z

### `ZERO_NULL`

```
  smtp_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  smtp_connect,                     /* connect_it */
```

[↑ Back to docs](smtp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
