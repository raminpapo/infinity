# Keywords Index: imap.c

**Source:** `third_party/curl/lib/imap.c`
**Total Keywords:** 500

---


## A

### `ACAP`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_c_docs.md)

### `API`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
```

[↑ Back to docs](imap_c_docs.md)

### `APPEND`

```
     a space and optionally some text as per RFC-3501 for the AUTHENTICATE and
     APPEND commands and as outlined in Section 4. Examples of RFC-4959...
```

[↑ Back to docs](imap_c_docs.md)

### `APPEND_FINAL`

```
    "APPEND",
    "APPEND_FINAL",
    "SEARCH",
```

[↑ Back to docs](imap_c_docs.md)

### `ASCII`

```
{
  /* Performing the alnum check with this macro is faster because of ASCII
     arithmetic */
```

[↑ Back to docs](imap_c_docs.md)

### `AUTH`

```
#define IMAP_RESP_NOT_OK   2
#define IMAP_RESP_PREAUTH  3

```

[↑ Back to docs](imap_c_docs.md)

### `AUTHENTICATE`

```
  /* Do we have a continuation response? This should be a + symbol followed by
     a space and optionally some text as per RFC-3501 for the AUTHENTIC...
```

[↑ Back to docs](imap_c_docs.md)

### `Access`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](imap_c_docs.md)

### `Add`

```

    /* Add external headers and mime version. */
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
```

[↑ Back to docs](imap_c_docs.md)

### `Allocate`

```

/* Allocate and initialize the struct IMAP for the current Curl_easy if
   required */
```

[↑ Back to docs](imap_c_docs.md)

### `Any`

```

  /* Any extra stuff at the end of the URL is an error */
  if(*ptr)
```

[↑ Back to docs](imap_c_docs.md)

### `Authenticated`

```
    case SASL_DONE:
      imap_state(data, IMAP_STOP);  /* Authenticated */
      break;
```

[↑ Back to docs](imap_c_docs.md)

### `Authentication`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `Authorization`

```
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](imap_c_docs.md)

### `above`

```
    /* bchar -> achar -> uchar -> pct-encoded */
    case '%': /* HEXDIG chars are already included above */
      return true;
```

[↑ Back to docs](imap_c_docs.md)

### `accept`

```
        /* SELECT is special in that its untagged responses do not have a
           common prefix so accept anything! */
        break;
```

[↑ Back to docs](imap_c_docs.md)

### `according`

```
 * This is the actual DO function for IMAP. Fetch or append a message, or do
 * other things according to the options previously setup.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `achar`

```
    case ':': case '@': case '/':
    /* bchar -> achar */
    case '&': case '=':
```

[↑ Back to docs](imap_c_docs.md)

### `action`

```
 *
 * Performs the logout action prior to sclose() being called.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `actual`

```
 *
 * This is the actual DO function for IMAP. Fetch or append a message, or do
 * other things according to the options previously setup.
```

[↑ Back to docs](imap_c_docs.md)

### `additional`

```
         content, send it as body and then skip it. Do note that there may
         even be additional "headers" after the body. */
      size_t chunk...
```

[↑ Back to docs](imap_c_docs.md)

### `after`

```

  /* Do we have a number after the marker? */
  if(line < end && ISDIGIT(*line)) {
```

[↑ Back to docs](imap_c_docs.md)

### `all`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `allocated`

```

  /* The IMAP session may or may not have been allocated/setup at this
     point! */
```

[↑ Back to docs](imap_c_docs.md)

### `allowing`

```
 *
 * Sends an AUTHENTICATE command allowing the client to login with the given
 * SASL authentication mechanism.
```

[↑ Back to docs](imap_c_docs.md)

### `alnum`

```
{
  /* Performing the alnum check with this macro is faster because of ASCII
     arithmetic */
```

[↑ Back to docs](imap_c_docs.md)

### `alphanumeric`

```
    case '&': case '=':
    /* bchar -> achar -> uchar -> unreserved (without alphanumeric) */
    case '-': case '.': case '_': case '~':
```

[↑ Back to docs](imap_c_docs.md)

### `already`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `alternative`

```
 *
 * Sends a LIST command or an alternative custom request.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `always`

```
      if(chunk > (size_t)size)
        /* The conversion from curl_off_t to size_t is always fine here */
        chunk = (size_t)size;
```

[↑ Back to docs](imap_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_c_docs.md)

### `any`

```
        /* SELECT is special in that its untagged responses do not have a
           common prefix so accept anything! */
        break;
```

[↑ Back to docs](imap_c_docs.md)

### `anything`

```
        /* SELECT is special in that its untagged responses do not have a
           common prefix so accept anything! */
        break;
```

[↑ Back to docs](imap_c_docs.md)

### `append`

```
 *
 * imap_perform_append()
 *
```

[↑ Back to docs](imap_c_docs.md)

### `appropriate`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to clear text should a common
```

[↑ Back to docs](imap_c_docs.md)

### `aptr`

```
     connect phase if we do not */
  if(!data->state.aptr.user) {
    imap_state(data, IMAP_STOP);
```

[↑ Back to docs](imap_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_c_docs.md)

### `argument`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `arithmetic`

```
  /* Performing the alnum check with this macro is faster because of ASCII
     arithmetic */
  if(ISALNUM(ch))
```

[↑ Back to docs](imap_c_docs.md)

### `around`

```
  /* We cannot send quit unconditionally. If this connection is stale or
     bad in any way, sending quit and waiting around here will make the
     ...
```

[↑ Back to docs](imap_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](imap_c_docs.md)

### `ask`

```
 *
 * Sends a SELECT command to ask the server to change the selected mailbox.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `assumed`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `atom`

```
                                      struct connectdata *conn);
static char *imap_atom(const char *str, bool escape_only);
static CURLcode imap_sendf...
```

[↑ Back to docs](imap_c_docs.md)

### `attach`

```
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                        /* attach connection */
  PORT_IMAP,                   ...
```

[↑ Back to docs](imap_c_docs.md)

### `auth`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `authenticate`

```
static CURLcode imap_parse_custom_request(struct Curl_easy *data);
static CURLcode imap_perform_authenticate(struct Curl_easy *data,
                 ...
```

[↑ Back to docs](imap_c_docs.md)

### `authenticated`

```

  /* Check if already authenticated OR if there is enough data to authenticate
     with and end the connect phase if we do not */
```

[↑ Back to docs](imap_c_docs.md)

### `authentication`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `authmechs`

```
  struct imap_conn *imapc = &conn->proto.imapc;
  imapc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  imapc->sasl.authused =...
```

[↑ Back to docs](imap_c_docs.md)

### `authused`

```
  imapc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  imapc->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism u...
```

[↑ Back to docs](imap_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)


## B

### `BLOCKING`

```
 * Disconnect from an IMAP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `BODY`

```
    if(imap->partial)
      result = imap_sendf(data, "UID FETCH %s BODY[%s]<%s>",
                          imap->uid, imap->section ? imap->section ...
```

[↑ Back to docs](imap_c_docs.md)

### `Busy`

```

  /* Busy upgrading the connection; right now all I/O is SSL/TLS, not IMAP */
  if(imapc->state == IMAP_UPGRADETLS)
```

[↑ Back to docs](imap_c_docs.md)

### `back`

```
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to clear text should a common
 * mechani...
```

[↑ Back to docs](imap_c_docs.md)

### `bad`

```
  if(status) {
    connclose(conn, "IMAP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](imap_c_docs.md)

### `based`

```

      /* Do we have a SASL based authentication mechanism? */
      else if(wordlen > 5 && !memcmp(line, "AUTH=", 5)) {
```

[↑ Back to docs](imap_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_c_docs.md)

### `bchar`

```
 *
 * imap_is_bchar()
 *
```

[↑ Back to docs](imap_c_docs.md)

### `because`

```
{
  /* Performing the alnum check with this macro is faster because of ASCII
     arithmetic */
```

[↑ Back to docs](imap_c_docs.md)

### `been`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `before`

```
 *
 * Performs all commands done before a regular transfer between a local and a
 * remote host.
```

[↑ Back to docs](imap_c_docs.md)

### `begin`

```
  struct IMAP *imap = data->req.p.imap;
  const char *begin = &data->state.up.path[1]; /* skip leading slash */
  const char *ptr = begin;
```

[↑ Back to docs](imap_c_docs.md)

### `being`

```
 *
 * Performs the logout action prior to sclose() being called.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `between`

```
 * authentication mechanism, falling back to clear text should a common
 * mechanism not be available between the client and server.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `bits`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](imap_c_docs.md)

### `blank`

```

  /* start with a blank buffer */
  Curl_dyn_reset(&imapc->dyn);
```

[↑ Back to docs](imap_c_docs.md)

### `block`

```

static CURLcode imap_block_statemach(struct Curl_easy *data,
                                     struct connectdata *conn,
```

[↑ Back to docs](imap_c_docs.md)

### `body`

```
    if(pp->overflow) {
      /* At this point there is a data in the receive buffer that is body
         content, send it as body and then skip it. D...
```

[↑ Back to docs](imap_c_docs.md)

### `bool`

```
/* Local API functions */
static CURLcode imap_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode imap_do(struct Curl_easy *data, b...
```

[↑ Back to docs](imap_c_docs.md)

### `brackets`

```
  /* Something like this is received "* 1 FETCH (BODY[TEXT] {2021}\r" so parse
     the continuation data contained within the curly brackets */
  ptr...
```

[↑ Back to docs](imap_c_docs.md)

### `break`

```
          return FALSE;
        break;

```

[↑ Back to docs](imap_c_docs.md)

### `buffer`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `bufref`

```
#include "url.h"
#include "bufref.h"
#include "curl_sasl.h"
```

[↑ Back to docs](imap_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_c_docs.md)

### `bytecount`

```

    if(data->req.bytecount == size)
      /* The entire data is already transferred! */
```

[↑ Back to docs](imap_c_docs.md)

### `bytes`

```
  if(parsed) {
    infof(data, "Found %" CURL_FORMAT_CURL_OFF_T " bytes to download",
          size);
```

[↑ Back to docs](imap_c_docs.md)


## C

### `CAPABILITY`

```
      /* States which are interested in untagged responses */
      case IMAP_CAPABILITY:
        if(!imap_matchresp(line, len, "CAPABILITY"))
```

[↑ Back to docs](imap_c_docs.md)

### `CLIENTWRITE_BODY`

```
  if(imapcode == '*')
    result = Curl_client_write(data, CLIENTWRITE_BODY, line, len);
  else if(imapcode != IMAP_RESP_OK)
```

[↑ Back to docs](imap_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_c_docs.md)

### `CRAM`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
      infof(data, "No known authentication mechanisms supported");
      result = CURLE_LOGIN_DENIED;
    }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!mailbox)
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_QUOTE_ERROR`

```
  else if(imapcode != IMAP_RESP_OK)
    result = CURLE_QUOTE_ERROR;
  else
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
      failf(data, "Mailbox UIDVALIDITY has changed");
      result = CURLE_REMOTE_FILE_NOT_FOUND;
    }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
    failf(data, "Cannot APPEND with unknown input file size");
    return CURLE_UPLOAD_FAILED;
  }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    failf(data, "Cannot SELECT without a mailbox.");
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
      failf(data, "STARTTLS not available.");
      result = CURLE_USE_SSL_FAILED;
    }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
    failf(data, "Got unexpected imap-server response");
    return CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](imap_c_docs.md)

### `CURLPROTO_IMAP`

```
  PORT_IMAP,                        /* defport */
  CURLPROTO_IMAP,                   /* protocol */
  CURLPROTO_IMAP,                   /* family */
```

[↑ Back to docs](imap_c_docs.md)

### `CURLPROTO_IMAPS`

```
  PORT_IMAPS,                       /* defport */
  CURLPROTO_IMAPS,                  /* protocol */
  CURLPROTO_IMAP,                   /* family */
```

[↑ Back to docs](imap_c_docs.md)

### `CURLUPART_QUERY`

```
    /* Get the query parameter, URL decoded */
    (void)curl_url_get(data->state.uh, CURLUPART_QUERY, &imap->query,
                       CURLU_URLD...
```

[↑ Back to docs](imap_c_docs.md)

### `CURLUSESSL_TRY`

```
    }
    else if(data->set.use_ssl <= CURLUSESSL_TRY)
      result = imap_perform_authentication(data, conn);
```

[↑ Back to docs](imap_c_docs.md)

### `CURLU_URLDECODE`

```
    (void)curl_url_get(data->state.uh, CURLUPART_QUERY, &imap->query,
                       CURLU_URLDECODE);
  }
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_CSELECT_IN`

```
       read off the socket already */
      data->state.select_bits = CURL_CSELECT_IN;
      Curl_xfer_setup1(data, CURL_XFER_RECV, size, FALSE);
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_DISABLE_IMAP`

```

#ifndef CURL_DISABLE_IMAP

```

[↑ Back to docs](imap_c_docs.md)

### `CURL_DISABLE_MIME`

```

#ifndef CURL_DISABLE_MIME
  /* Prepare the mime data if some. */
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct imap_conn *imapc = &data->conn->proto.imapc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  result = imap_sendf(data,
                      "APPEND %s (\\Seen) {%" CURL_FORMAT_CURL_OFF_T "}",
                      mailbox, data->state.infil...
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_FORMAT_CURL_OFF_TU`

```

      infof(data, "Written %zu bytes, %" CURL_FORMAT_CURL_OFF_TU
            " bytes are left for transfer", chunk, size - chunk);
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_PRINTF`

```
static CURLcode imap_sendf(struct Curl_easy *data, const char *fmt, ...)
  CURL_PRINTF(2, 3);
static CURLcode imap_parse_url_options(struct connectdat...
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_XFER_RECV`

```
      data->state.select_bits = CURL_CSELECT_IN;
      Curl_xfer_setup1(data, CURL_XFER_RECV, size, FALSE);
    }
```

[↑ Back to docs](imap_c_docs.md)

### `CURL_XFER_SEND`

```
    /* IMAP upload */
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](imap_c_docs.md)

### `CURLcode`

```
/* Local API functions */
static CURLcode imap_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode imap_do(struct Curl_easy *data, b...
```

[↑ Back to docs](imap_c_docs.md)

### `Calculate`

```

  /* Calculate the SASL login details */
  result = Curl_sasl_start(&imapc->sasl, data, imapc->ir_supported, &progress);
```

[↑ Back to docs](imap_c_docs.md)

### `Call`

```

/* Called repeatedly until done from multi.c */
static CURLcode imap_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](imap_c_docs.md)

### `Called`

```

/* Called repeatedly until done from multi.c */
static CURLcode imap_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](imap_c_docs.md)

### `Cannot`

```
  if(!imap->mailbox) {
    failf(data, "Cannot SELECT without a mailbox.");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](imap_c_docs.md)

### `Carry`

```

  /* Carry out the perform */
  result = imap_perform(data, &connected, dophase_done);
```

[↑ Back to docs](imap_c_docs.md)

### `Change`

```
{
  /* Change the connection handler */
  conn->handler = &Curl_handler_imaps;
```

[↑ Back to docs](imap_c_docs.md)

### `Check`

```
 *
 * Checks whether the given string is a valid tagged, untagged or continuation
 * response which can be processed by the response handler.
```

[↑ Back to docs](imap_c_docs.md)

### `Checks`

```
 *
 * Checks whether the given string is a valid tagged, untagged or continuation
 * response which can be processed by the response handler.
```

[↑ Back to docs](imap_c_docs.md)

### `Cleanup`

```

  /* Cleanup our per-request based variables */
  Curl_safefree(imap->mailbox);
```

[↑ Back to docs](imap_c_docs.md)

### `Clear`

```
  imapc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  imapc->sasl.authused = SASL_AUTH_NONE;  /* Clear the auth. mechanism u...
```

[↑ Back to docs](imap_c_docs.md)

### `Client`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
```

[↑ Back to docs](imap_c_docs.md)

### `Code`

```
  0,                          /* No maximum initial response length */
  '+',                        /* Code received when continuation is expected */...
```

[↑ Back to docs](imap_c_docs.md)

### `Configuration`

```
  SASL_AUTH_DEFAULT,          /* Default mechanisms */
  SASL_FLAG_BASE64            /* Configuration flags */
};
```

[↑ Back to docs](imap_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_bufref_ptr`

```
  CURLcode result = CURLE_OK;
  const char *ir = (const char *) Curl_bufref_ptr(initresp);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_bufref_set`

```
    message[++len] = '\0';
    Curl_bufref_set(out, message, len, NULL);
  }
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_checkheaders`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_client_write`

```
  if(imapcode == '*')
    result = Curl_client_write(data, CLIENTWRITE_BODY, line, len);
  else if(imapcode != IMAP_RESP_OK)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_conn_connect`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);
  if(!result) {
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_conn_is_connected`

```

  *connected = Curl_conn_is_connected(conn, FIRSTSOCKET);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_conn_is_ssl`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_creader_client_length`

```
      return result;
    data->state.infilesize = Curl_creader_client_length(data);
  }
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_creader_set_fread`

```
  {
    result = Curl_creader_set_fread(data, data->state.infilesize);
    if(result)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_creader_set_mime`

```
    if(!result)
      result = Curl_creader_set_mime(data, &data->set.mimepost);
    if(result)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_addf`

```
  /* append tag + space + fmt */
  result = Curl_dyn_addf(&imapc->dyn, "%s %s", imapc->resptag, fmt);
  if(!result) {
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_addn`

```
        Curl_dyn_init(&uid, 20);
        if(Curl_dyn_addn(&uid, p, len))
          return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_free`

```
  Curl_pp_disconnect(&imapc->pp);
  Curl_dyn_free(&imapc->dyn);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_init`

```
        struct dynbuf uid;
        Curl_dyn_init(&uid, 20);
        if(Curl_dyn_addn(&uid, p, len))
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_ptr`

```
{
  char *message = Curl_dyn_ptr(&data->conn->proto.imapc.pp.recvbuf);
  size_t len = data->conn->proto.imapc.pp.nfinal;
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_reset`

```
        /* Free the cache */
        Curl_dyn_reset(&pp->recvbuf);
      }
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_dyn_tail`

```
      /* keep only the overflow */
      Curl_dyn_tail(&pp->recvbuf, chunk);
      pp->nfinal = 0; /* done */
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_easy`

```
/* Local API functions */
static CURLcode imap_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode imap_do(struct Curl_easy *data, b...
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_imap = {
  "imap",                           /* scheme */
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_handler_imap`

```

const struct Curl_handler Curl_handler_imap = {
  "imap",                           /* scheme */
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_handler_imaps`

```

const struct Curl_handler Curl_handler_imaps = {
  "imaps",                          /* scheme */
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_mime_add_header`

```
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
                  ...
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_mime_prepare_headers`

```
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
    result = Curl_mime_prepare_headers(data, &data->set.mimepost, NULL,
            ...
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define imap_to_imaps(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
  if(imapcode != '*') {
    Curl_pgrsSetDownloadSize(data, -1);
    imap_state(data, IMAP_STOP);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
  /* Set the progress data */
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
    /* Set the progress upload size */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_disconnect`

```
  /* Disconnect from the server */
  Curl_pp_disconnect(&imapc->pp);
  Curl_dyn_free(&imapc->dyn);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_flushsend`

```
  if(pp->sendleft)
    return Curl_pp_flushsend(data, pp);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_getsock`

```
{
  return Curl_pp_getsock(data, &conn->proto.imapc.pp, socks);
}
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_init`

```
  Curl_dyn_init(&imapc->dyn, DYN_IMAP_CMD);
  Curl_pp_init(pp);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_moredata`

```
    }
  } while(!result && imapc->state != IMAP_STOP && Curl_pp_moredata(pp));

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_readresp`

```
    /* Read the response from the server */
    result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &imapcode, &nread);
    if(result)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_sendf`

```

  return Curl_pp_sendf(data, &imapc->pp,
                       "%s", (const char *) Curl_bufref_ptr(resp));
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_statemach`

```

  result = Curl_pp_statemach(data, &imapc->pp, FALSE, FALSE);
  *done = (imapc->state == IMAP_STOP) ? TRUE : FALSE;
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_pp_vsendf`

```
#endif
    result = Curl_pp_vsendf(data, &imapc->pp, Curl_dyn_ptr(&imapc->dyn), ap);
#ifdef __clang__
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_safefree`

```
  /* Invalidate old information as we are switching mailboxes */
  Curl_safefree(imapc->mailbox);
  Curl_safefree(imapc->mailbox_uidvalidity);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_can_authenticate`

```
  if(imapc->preauth ||
     !Curl_sasl_can_authenticate(&imapc->sasl, data)) {
    imap_state(data, IMAP_STOP);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_cleanup`

```
  /* Cleanup the SASL module */
  Curl_sasl_cleanup(conn, imapc->sasl.authused);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_continue`

```

  result = Curl_sasl_continue(&imapc->sasl, data, imapcode, &progress);
  if(!result)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_decode_mech`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_init`

```
  imapc->preftype = IMAP_TYPE_ANY;
  Curl_sasl_init(&imapc->sasl, data, &saslimap);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
      prefer_login = false;
      result = Curl_sasl_parse_url_auth_option(&imapc->sasl,
                                               value, ptr - v...
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_sasl_start`

```
  /* Calculate the SASL login details */
  result = Curl_sasl_start(&imapc->sasl, data, imapc->ir_supported, &progress);

```

[↑ Back to docs](imap_c_docs.md)

### `Curl_ssl_cfilter_add`

```
  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
    if(result)
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_urldecode`

```

    result = Curl_urldecode(begin, end - begin, &imap->mailbox, NULL,
                            REJECT_CTRL);
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_xfer_setup1`

```
      data->state.select_bits = CURL_CSELECT_IN;
      Curl_xfer_setup1(data, CURL_XFER_RECV, size, FALSE);
    }
```

[↑ Back to docs](imap_c_docs.md)

### `Curl_xfer_setup_nop`

```
      /* The entire data is already transferred! */
      Curl_xfer_setup_nop(data);
    else {
```

[↑ Back to docs](imap_c_docs.md)

### `Custom`

```
  else if(imap->custom && (selected || !imap->mailbox))
    /* Custom command using the same mailbox or no mailbox */
    result = imap_perform_list(d...
```

[↑ Back to docs](imap_c_docs.md)

### `cache`

```
        pp->overflow = 0; /* handled */
        /* Free the cache */
        Curl_dyn_reset(&pp->recvbuf);
```

[↑ Back to docs](imap_c_docs.md)

### `called`

```
 *
 * Performs the logout action prior to sclose() being called.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `caller`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `calloc`

```

  imap = data->req.p.imap = calloc(1, sizeof(struct IMAP));
  if(!imap)
```

[↑ Back to docs](imap_c_docs.md)

### `can`

```
                                           const struct bufref *resp);
static CURLcode imap_cancel_authenticate(struct Curl_easy *data,
              ...
```

[↑ Back to docs](imap_c_docs.md)

### `cancellation`

```
  imap_continue_authenticate, /* Send authentication continuation */
  imap_cancel_authenticate,   /* Send authentication cancellation */
  imap_get_m...
```

[↑ Back to docs](imap_c_docs.md)

### `cancelled`

```
      else {
        failf(data, "Authentication cancelled");
        result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](imap_c_docs.md)

### `cannot`

```

  /* We cannot send quit unconditionally. If this connection is stale or
     bad in any way, sending quit and waiting around here will make the
```

[↑ Back to docs](imap_c_docs.md)

### `capabilities`

```
 * Sends the CAPABILITY command in order to obtain a list of server side
 * supported capabilities.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `capability`

```
 *
 * imap_perform_capability()
 *
```

[↑ Back to docs](imap_c_docs.md)

### `case`

```
#include "strtoofft.h"
#include "strcase.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](imap_c_docs.md)

### `cause`

```
     bad in any way, sending quit and waiting around here will make the
     disconnect wait in vain and cause more problems than we need to. */

```

[↑ Back to docs](imap_c_docs.md)

### `cfilters`

```
#include "vtls/vtls.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](imap_c_docs.md)

### `change`

```
 *
 * This is the ONLY way to change IMAP state!
 */
```

[↑ Back to docs](imap_c_docs.md)

### `changed`

```
       !strcasecompare(imap->uidvalidity, imapc->mailbox_uidvalidity)) {
      failf(data, "Mailbox UIDVALIDITY has changed");
      result = CURLE_RE...
```

[↑ Back to docs](imap_c_docs.md)

### `char`

```
                                      struct connectdata *conn);
static char *imap_atom(const char *str, bool escape_only);
static CURLcode imap_sendf...
```

[↑ Back to docs](imap_c_docs.md)

### `character`

```

    /* Do we have the space character? */
    if(line == end || *line != ' ')
```

[↑ Back to docs](imap_c_docs.md)

### `characters`

```
 *
 * Checks the input string for characters that need escaping and returns an
 * atom ready for sending to the server.
```

[↑ Back to docs](imap_c_docs.md)

### `chars`

```
    /* bchar -> achar -> uchar -> pct-encoded */
    case '%': /* HEXDIG chars are already included above */
      return true;
```

[↑ Back to docs](imap_c_docs.md)

### `check`

```
  ZERO_NULL,                        /* write_resp_hd */
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                       ...
```

[↑ Back to docs](imap_c_docs.md)

### `checked`

```
 *
 * The "* " marker is assumed to have already been checked by the caller.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `checking`

```
 * Determines whether the untagged response is related to the specified
 * command by checking if it is in format "* <command-name> ..." or
 * "* <num...
```

[↑ Back to docs](imap_c_docs.md)

### `checkprefix`

```
    /* See if this is an UIDVALIDITY response */
    if(checkprefix("OK [UIDVALIDITY ", line + 2)) {
      size_t len = 0;
```

[↑ Back to docs](imap_c_docs.md)

### `chunk`

```
         even be additional "headers" after the body. */
      size_t chunk = pp->overflow;

```

[↑ Back to docs](imap_c_docs.md)

### `clang`

```
    va_start(ap, fmt);
#ifdef __clang__
#pragma clang diagnostic push
```

[↑ Back to docs](imap_c_docs.md)

### `clear`

```
 *
 * Sends a clear text LOGIN command to authenticate with.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `client`

```
 *
 * Sends an AUTHENTICATE command allowing the client to login with the given
 * SASL authentication mechanism.
```

[↑ Back to docs](imap_c_docs.md)

### `closure`

```
  if(status) {
    connclose(conn, "IMAP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](imap_c_docs.md)

### `cmd`

```
 */
static bool imap_matchresp(const char *line, size_t len, const char *cmd)
{
```

[↑ Back to docs](imap_c_docs.md)

### `cmd_len`

```
  const char *end = line + len;
  size_t cmd_len = strlen(cmd);

```

[↑ Back to docs](imap_c_docs.md)

### `cmdid`

```
            'A' + curlx_sltosi((long)(data->conn->connection_id % 26)),
            ++imapc->cmdid);

```

[↑ Back to docs](imap_c_docs.md)

### `code`

```
/* Local API functions */
static CURLcode imap_regular_transfer(struct Curl_easy *data, bool *done);
static CURLcode imap_do(struct Curl_easy *data, b...
```

[↑ Back to docs](imap_c_docs.md)

### `command`

```
  "imap",                     /* The service name */
  imap_perform_authenticate,  /* Send authentication command */
  imap_continue_authenticate, /* ...
```

[↑ Back to docs](imap_c_docs.md)

### `commands`

```
     a space and optionally some text as per RFC-3501 for the AUTHENTICATE and
     APPEND commands and as outlined in Section 4. Examples of RFC-4959...
```

[↑ Back to docs](imap_c_docs.md)

### `common`

```
        /* SELECT is special in that its untagged responses do not have a
           common prefix so accept anything! */
        break;
```

[↑ Back to docs](imap_c_docs.md)

### `compatible`

```
  else if(data->set.use_ssl && !Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    /* PREAUTH is not compatible with STARTTLS. */
    if(imapcode == IMAP_RESP...
```

[↑ Back to docs](imap_c_docs.md)

### `complete`

```
  if(*dophase_done)
    DEBUGF(infof(data, "DO phase is complete"));

```

[↑ Back to docs](imap_c_docs.md)

### `completed`

```

/* Call this when the DO phase has completed */
static CURLcode imap_dophase_done(struct Curl_easy *data, bool connected)
```

[↑ Back to docs](imap_c_docs.md)

### `components`

```
 *
 * Parse the URL path into separate path components.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](imap_c_docs.md)

### `connclose`

```
  if(status) {
    connclose(conn, "IMAP done with bad status"); /* marked for closure */
    result = status;         /* use the already set error co...
```

[↑ Back to docs](imap_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](imap_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                        /* do_more */
  imap_connect,                     /* connect_it */
  imap_multi_statemach,             /* connecti...
```

[↑ Back to docs](imap_c_docs.md)

### `connect_only`

```
  }
  else if(!data->set.connect_only && !imap->custom &&
          (imap->uid || imap->mindex || data->state.upload ||
```

[↑ Back to docs](imap_c_docs.md)

### `connectdata`

```
static CURLcode imap_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode imap_mul...
```

[↑ Back to docs](imap_c_docs.md)

### `connected`

```
 */
static CURLcode imap_perform(struct Curl_easy *data, bool *connected,
                             bool *dophase_done)
```

[↑ Back to docs](imap_c_docs.md)

### `connecting`

```
  imap_connect,                     /* connect_it */
  imap_multi_statemach,             /* connecting */
  imap_doing,                       /* doing...
```

[↑ Back to docs](imap_c_docs.md)

### `connection`

```
static CURLcode imap_doing(struct Curl_easy *data, bool *dophase_done);
static CURLcode imap_setup_connection(struct Curl_easy *data,
                ...
```

[↑ Back to docs](imap_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                        /* write_resp_hd */
  ZERO_NULL,                        /* connection_check */
  ZERO_NULL,                       ...
```

[↑ Back to docs](imap_c_docs.md)

### `connection_id`

```
  msnprintf(imapc->resptag, sizeof(imapc->resptag), "%c%03d",
            'A' + curlx_sltosi((long)(data->conn->connection_id % 26)),
            ++im...
```

[↑ Back to docs](imap_c_docs.md)

### `connections`

```

  /* We always support persistent connections in IMAP */
  connkeep(conn, "IMAP default");
```

[↑ Back to docs](imap_c_docs.md)

### `connkeep`

```
  /* We always support persistent connections in IMAP */
  connkeep(conn, "IMAP default");

```

[↑ Back to docs](imap_c_docs.md)

### `considered`

```
 *
 * This function should do everything that is to be considered a part of the
 * connection phase.
```

[↑ Back to docs](imap_c_docs.md)

### `const`

```
                                      struct connectdata *conn);
static char *imap_atom(const char *str, bool escape_only);
static CURLcode imap_sendf...
```

[↑ Back to docs](imap_c_docs.md)

### `contain`

```
  /* Something like this is received "* 1 FETCH (BODY[TEXT] {2021}\r" so parse
     the continuation data contained within the curly brackets */
  ptr...
```

[↑ Back to docs](imap_c_docs.md)

### `contained`

```
  /* Something like this is received "* 1 FETCH (BODY[TEXT] {2021}\r" so parse
     the continuation data contained within the curly brackets */
  ptr...
```

[↑ Back to docs](imap_c_docs.md)

### `content`

```
      /* At this point there is a data in the receive buffer that is body
         content, send it as body and then skip it. Do note that there may
 ...
```

[↑ Back to docs](imap_c_docs.md)

### `continuation`

```
  imap_perform_authenticate,  /* Send authentication command */
  imap_continue_authenticate, /* Send authentication continuation */
  imap_cancel_aut...
```

[↑ Back to docs](imap_c_docs.md)

### `conversion`

```
      if(chunk > (size_t)size)
        /* The conversion from curl_off_t to size_t is always fine here */
        chunk = (size_t)size;
```

[↑ Back to docs](imap_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `correct`

```

  /* Make sure the username and password are in the correct atom format */
  user = imap_atom(conn->user, false);
```

[↑ Back to docs](imap_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `curl_ctype`

```
#include "warnless.h"
#include "curl_ctype.h"

```

[↑ Back to docs](imap_c_docs.md)

### `curl_do`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (imap_perform).
```

[↑ Back to docs](imap_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](imap_c_docs.md)

### `curl_mime_headers`

```
    /* Add external headers and mime version. */
    curl_mime_headers(&data->set.mimepost, data->set.headers, 0);
    result = Curl_mime_prepare_head...
```

[↑ Back to docs](imap_c_docs.md)

### `curl_off_t`

```
  bool parsed = FALSE;
  curl_off_t size = 0;

```

[↑ Back to docs](imap_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](imap_c_docs.md)

### `curl_sasl`

```
#include "bufref.h"
#include "curl_sasl.h"
#include "warnless.h"
```

[↑ Back to docs](imap_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](imap_c_docs.md)

### `curl_socket_t`

```
static int imap_getsock(struct Curl_easy *data, struct connectdata *conn,
                        curl_socket_t *socks);
static CURLcode imap_doing(st...
```

[↑ Back to docs](imap_c_docs.md)

### `curl_url_get`

```
    /* Get the query parameter, URL decoded */
    (void)curl_url_get(data->state.uh, CURLUPART_QUERY, &imap->query,
                       CURLU_URLD...
```

[↑ Back to docs](imap_c_docs.md)

### `curlheaders`

```
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
                  ...
```

[↑ Back to docs](imap_c_docs.md)

### `curlx_sltosi`

```
  msnprintf(imapc->resptag, sizeof(imapc->resptag), "%c%03d",
            'A' + curlx_sltosi((long)(data->conn->connection_id % 26)),
            ++im...
```

[↑ Back to docs](imap_c_docs.md)

### `curlx_strtoofft`

```
    char *endptr;
    if(!curlx_strtoofft(ptr + 1, &endptr, 10, &size) &&
       (endptr - ptr > 1 && *endptr == '}'))
```

[↑ Back to docs](imap_c_docs.md)

### `curly`

```
  /* Something like this is received "* 1 FETCH (BODY[TEXT] {2021}\r" so parse
     the continuation data contained within the curly brackets */
  ptr...
```

[↑ Back to docs](imap_c_docs.md)

### `current`

```
    else {
      /* Note the currently opened mailbox on this connection */
      DEBUGASSERT(!imapc->mailbox);
```

[↑ Back to docs](imap_c_docs.md)

### `currently`

```
    else {
      /* Note the currently opened mailbox on this connection */
      DEBUGASSERT(!imapc->mailbox);
```

[↑ Back to docs](imap_c_docs.md)

### `custom`

```
static CURLcode imap_parse_url_path(struct Curl_easy *data);
static CURLcode imap_parse_custom_request(struct Curl_easy *data);
static CURLcode imap_p...
```

[↑ Back to docs](imap_c_docs.md)

### `custom_params`

```
    result = imap_sendf(data, "%s%s", imap->custom,
                        imap->custom_params ? imap->custom_params : "");
  else {
```

[↑ Back to docs](imap_c_docs.md)


## D

### `DEBUGASSERT`

```
      /* Note the currently opened mailbox on this connection */
      DEBUGASSERT(!imapc->mailbox);
      imapc->mailbox = strdup(imap->mailbox);
```

[↑ Back to docs](imap_c_docs.md)

### `DEBUGBUILD`

```
  struct imap_conn *imapc = &data->conn->proto.imapc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](imap_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "DO phase starts"));

```

[↑ Back to docs](imap_c_docs.md)

### `DIGEST`

```
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
 * RFC3501 IMAPv4 protocol
```

[↑ Back to docs](imap_c_docs.md)

### `DONE`

```
    switch(progress) {
    case SASL_DONE:
      imap_state(data, IMAP_STOP);  /* Authenticated */
```

[↑ Back to docs](imap_c_docs.md)

### `DOing`

```

/* Called from multi.c while DOing */
static CURLcode imap_doing(struct Curl_easy *data, bool *dophase_done)
```

[↑ Back to docs](imap_c_docs.md)

### `DYN_IMAP_CMD`

```

  Curl_dyn_init(&imapc->dyn, DYN_IMAP_CMD);
  Curl_pp_init(pp);
```

[↑ Back to docs](imap_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Decode`

```

    /* Decode the name parameter */
    result = Curl_urldecode(begin, ptr - begin, &name, NULL,
```

[↑ Back to docs](imap_c_docs.md)

### `Default`

```
  IMAP_RESP_OK,               /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,          /* Default mechanisms */
  SASL_FLAG_BAS...
```

[↑ Back to docs](imap_c_docs.md)

### `Designed`

```
 *
 * Designed to never block.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Determine`

```
 *
 * Determines whether the untagged response is related to the specified
 * command by checking if it is in format "* <command-name> ..." or
```

[↑ Back to docs](imap_c_docs.md)

### `Determines`

```
 *
 * Determines whether the untagged response is related to the specified
 * command by checking if it is in format "* <command-name> ..." or
```

[↑ Back to docs](imap_c_docs.md)

### `Disconnect`

```
 *
 * Disconnect from an IMAP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
```

[↑ Back to docs](imap_c_docs.md)

### `Does`

```

  /* Does the command name match and is it followed by a space character or at
     the end of line? */
```

[↑ Back to docs](imap_c_docs.md)

### `Draft`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](imap_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](imap_c_docs.md)

### `dead`

```
static CURLcode imap_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static CURLcode imap_mul...
```

[↑ Back to docs](imap_c_docs.md)

### `dead_connection`

```
static CURLcode imap_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead_connection)
{
```

[↑ Back to docs](imap_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](imap_c_docs.md)

### `decode`

```
        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
        if(mechbit ...
```

[↑ Back to docs](imap_c_docs.md)

### `decoded`

```
  if(imap->mailbox && !imap->uid && !imap->mindex) {
    /* Get the query parameter, URL decoded */
    (void)curl_url_get(data->state.uh, CURLUPART_Q...
```

[↑ Back to docs](imap_c_docs.md)

### `decodes`

```
 *
 * This function is registered as 'curl_do' function. It decodes the path
 * parts etc as a wrapper to the actual DO function (imap_perform).
```

[↑ Back to docs](imap_c_docs.md)

### `default`

```
      /* Ignore other untagged responses */
      default:
        return FALSE;
```

[↑ Back to docs](imap_c_docs.md)

### `define`

```

#define IMAP_RESP_OK       1
#define IMAP_RESP_NOT_OK   2
```

[↑ Back to docs](imap_c_docs.md)

### `defined`

```
  struct imap_conn *imapc = &data->conn->proto.imapc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](imap_c_docs.md)

### `defport`

```
  ZERO_NULL,                        /* attach connection */
  PORT_IMAP,                        /* defport */
  CURLPROTO_IMAP,                   /* p...
```

[↑ Back to docs](imap_c_docs.md)

### `delims`

```
    case '-': case '.': case '_': case '~':
    /* bchar -> achar -> uchar -> sub-delims-sh */
    case '!': case '$': case '\'': case '(': case ')': ...
```

[↑ Back to docs](imap_c_docs.md)

### `denied`

```
    if(data->set.use_ssl != CURLUSESSL_TRY) {
      failf(data, "STARTTLS denied");
      result = CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](imap_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_c_docs.md)

### `details`

```

  /* Calculate the SASL login details */
  result = Curl_sasl_start(&imapc->sasl, data, imapc->ir_supported, &progress);
```

[↑ Back to docs](imap_c_docs.md)

### `diagnostic`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](imap_c_docs.md)

### `directly`

```
  if(data->state.upload || IS_MIME_POST(data))
    /* APPEND can be executed directly */
    result = imap_perform_append(data);
```

[↑ Back to docs](imap_c_docs.md)

### `disabled`

```
      imap_state(data, IMAP_AUTHENTICATE);
    else if(!imapc->login_disabled && (imapc->preftype & IMAP_TYPE_CLEARTEXT))
      /* Perform clear text ...
```

[↑ Back to docs](imap_c_docs.md)

### `disconnect`

```
static CURLcode imap_connect(struct Curl_easy *data, bool *done);
static CURLcode imap_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](imap_c_docs.md)

### `disconnecting`

```
                                     struct connectdata *conn,
                                     bool disconnecting)
{
```

[↑ Back to docs](imap_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_c_docs.md)

### `do_it`

```
  imap_setup_connection,            /* setup_connection */
  imap_do,                          /* do_it */
  imap_done,                        /* done...
```

[↑ Back to docs](imap_c_docs.md)

### `do_more`

```
  imap_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  imap_connect,                     /* connect_it */
```

[↑ Back to docs](imap_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `does`

```
 *
 * The DONE function. This does what needs to be done after a single DO has
 * performed.
```

[↑ Back to docs](imap_c_docs.md)

### `doing`

```
                        curl_socket_t *socks);
static CURLcode imap_doing(struct Curl_easy *data, bool *dophase_done);
static CURLcode imap_setup_conn...
```

[↑ Back to docs](imap_c_docs.md)


## E

### `EXAMINE`

```
           !strcasecompare(imap->custom, "SELECT") &&
           !strcasecompare(imap->custom, "EXAMINE") &&
           !strcasecompare(imap->custom, ...
```

[↑ Back to docs](imap_c_docs.md)

### `EXPUNGE`

```
           !strcasecompare(imap->custom, "SEARCH") &&
           !strcasecompare(imap->custom, "EXPUNGE") &&
           !strcasecompare(imap->custom, ...
```

[↑ Back to docs](imap_c_docs.md)

### `Email`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](imap_c_docs.md)

### `End`

```
  else
    /* End of connect phase */
    imap_state(data, IMAP_STOP);
```

[↑ Back to docs](imap_c_docs.md)

### `Examples`

```
     a space and optionally some text as per RFC-3501 for the AUTHENTICATE and
     APPEND commands and as outlined in Section 4. Examples of RFC-4959...
```

[↑ Back to docs](imap_c_docs.md)

### `Extension`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
```

[↑ Back to docs](imap_c_docs.md)

### `Extract`

```

      /* Extract the word */
      for(wordlen = 0; line[wordlen] && line[wordlen] != ' ' &&
```

[↑ Back to docs](imap_c_docs.md)


## F

### `FALSE`

```
    if(line == end || *line != ' ')
      return FALSE;

```

[↑ Back to docs](imap_c_docs.md)

### `FETCH`

```
           (!strcasecompare(imap->custom, "STORE") ||
            !imap_matchresp(line, len, "FETCH")) &&
           !strcasecompare(imap->custom, "SE...
```

[↑ Back to docs](imap_c_docs.md)

### `FETCH_FINAL`

```
    "FETCH",
    "FETCH_FINAL",
    "APPEND",
```

[↑ Back to docs](imap_c_docs.md)

### `FIRSTSOCKET`

```

  if(!Curl_conn_is_ssl(conn, FIRSTSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](imap_c_docs.md)

### `Failed`

```
    /* We do not know how to parse this line */
    failf(data, "Failed to parse FETCH response.");
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](imap_c_docs.md)

### `Fetch`

```
 *
 * This is the actual DO function for IMAP. Fetch or append a message, or do
 * other things according to the options previously setup.
```

[↑ Back to docs](imap_c_docs.md)

### `Find`

```
  if(len > 2) {
    /* Find the start of the message */
    len -= 2;
```

[↑ Back to docs](imap_c_docs.md)

### `Flush`

```

  /* Flush any data that needs to be sent */
  if(pp->sendleft)
```

[↑ Back to docs](imap_c_docs.md)

### `For`

```

/* For the initial server greeting */
static CURLcode imap_state_servergreet_resp(struct Curl_easy *data,
```

[↑ Back to docs](imap_c_docs.md)

### `Found`

```
  if(parsed) {
    infof(data, "Found %" CURL_FORMAT_CURL_OFF_T " bytes to download",
          size);
```

[↑ Back to docs](imap_c_docs.md)

### `Framework`

```
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](imap_c_docs.md)

### `Free`

```
        pp->overflow = 0; /* handled */
        /* Free the cache */
        Curl_dyn_reset(&pp->recvbuf);
```

[↑ Back to docs](imap_c_docs.md)


## G

### `GETQUOTAROOT`

```
           !strcasecompare(imap->custom, "UID") &&
           !strcasecompare(imap->custom, "GETQUOTAROOT") &&
           !strcasecompare(imap->custom...
```

[↑ Back to docs](imap_c_docs.md)

### `GSSAPI`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
```

[↑ Back to docs](imap_c_docs.md)

### `Get`

```
  imap_cancel_authenticate,   /* Send authentication cancellation */
  imap_get_message,           /* Get SASL response message */
  0,               ...
```

[↑ Back to docs](imap_c_docs.md)

### `Gets`

```
 *
 * Gets the authentication message from the response buffer.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Got`

```
  else if(imapcode != IMAP_RESP_OK) {
    failf(data, "Got unexpected imap-server response");
    return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](imap_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](imap_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](imap_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](imap_c_docs.md)

### `HEXDIG`

```
    /* bchar -> achar -> uchar -> pct-encoded */
    case '%': /* HEXDIG chars are already included above */
      return true;
```

[↑ Back to docs](imap_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
#include "socks.h"
```

[↑ Back to docs](imap_c_docs.md)

### `Handle`

```
          IS_MIME_POST(data))) {
    /* Handle responses after FETCH or APPEND transfer has finished */

```

[↑ Back to docs](imap_c_docs.md)

### `Has`

```

      /* Has the server explicitly disabled clear text authentication? */
      else if(wordlen == 13 && !memcmp(line, "LOGINDISABLED", 13))
```

[↑ Back to docs](imap_c_docs.md)

### `Have`

```

      /* Have we used the entire overflow or just part of it?*/
      if(pp->overflow > chunk) {
```

[↑ Back to docs](imap_c_docs.md)


## I

### `IMAP`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)

### `IMAPS`

```
/*
 * IMAPS protocol handler.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_APPEND`

```
      case IMAP_AUTHENTICATE:
      case IMAP_APPEND:
        *resp = '+';
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_APPEND_FINAL`

```

    case IMAP_APPEND_FINAL:
      result = imap_state_append_final_resp(data, imapcode, imapc->state);
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_AUTHENTICATE`

```
      /* States which are interested in continuation responses */
      case IMAP_AUTHENTICATE:
      case IMAP_APPEND:
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_CAPABILITY`

```
      /* States which are interested in untagged responses */
      case IMAP_CAPABILITY:
        if(!imap_matchresp(line, len, "CAPABILITY"))
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_FETCH`

```

      case IMAP_FETCH:
        if(!imap_matchresp(line, len, "FETCH"))
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_FETCH_FINAL`

```

    case IMAP_FETCH_FINAL:
      result = imap_state_fetch_final_resp(data, imapcode, imapc->state);
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_LIST`

```

      case IMAP_LIST:
        if((!imap->custom && !imap_matchresp(line, len, "LIST")) ||
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_LOGIN`

```
  if(!result)
    imap_state(data, IMAP_LOGIN);

```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_LOGOUT`

```
  if(!result)
    imap_state(data, IMAP_LOGOUT);

```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_RESP_NOT_OK`

```
#define IMAP_RESP_OK       1
#define IMAP_RESP_NOT_OK   2
#define IMAP_RESP_PREAUTH  3
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_RESP_OK`

```

#define IMAP_RESP_OK       1
#define IMAP_RESP_NOT_OK   2
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_RESP_PREAUTH`

```
#define IMAP_RESP_NOT_OK   2
#define IMAP_RESP_PREAUTH  3

```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_SEARCH`

```

      case IMAP_SEARCH:
        if(!imap_matchresp(line, len, "SEARCH"))
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_SELECT`

```

      case IMAP_SELECT:
        /* SELECT is special in that its untagged responses do not have a
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_SERVERGREET`

```
    switch(imapc->state) {
    case IMAP_SERVERGREET:
      result = imap_state_servergreet_resp(data, imapcode, imapc->state);
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_STARTTLS`

```
  if(!result)
    imap_state(data, IMAP_STARTTLS);

```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_STOP`

```
  if(!data->state.aptr.user) {
    imap_state(data, IMAP_STOP);

```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_TYPE_ANY`

```
  /* Set the default preferred authentication type and mechanism */
  imapc->preftype = IMAP_TYPE_ANY;
  Curl_sasl_init(&imapc->sasl, data, &saslimap)...
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_TYPE_CLEARTEXT`

```
      imap_state(data, IMAP_AUTHENTICATE);
    else if(!imapc->login_disabled && (imapc->preftype & IMAP_TYPE_CLEARTEXT))
      /* Perform clear text ...
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_TYPE_NONE`

```
    case SASL_AUTH_NONE:
      imapc->preftype = IMAP_TYPE_NONE;
      break;
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_TYPE_SASL`

```
    default:
      imapc->preftype = IMAP_TYPE_SASL;
      break;
```

[↑ Back to docs](imap_c_docs.md)

### `IMAP_UPGRADETLS`

```
    imapc->ssldone = ssldone;
    if(imapc->state != IMAP_UPGRADETLS)
      imap_state(data, IMAP_UPGRADETLS);
```

[↑ Back to docs](imap_c_docs.md)

### `IMAPv4`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](imap_c_docs.md)

### `ISALNUM`

```
     arithmetic */
  if(ISALNUM(ch))
    return true;
```

[↑ Back to docs](imap_c_docs.md)

### `ISDIGIT`

```
  /* Do we have a number after the marker? */
  if(line < end && ISDIGIT(*line)) {
    /* Skip the number */
```

[↑ Back to docs](imap_c_docs.md)

### `IS_MIME_POST`

```
          (imap->uid || imap->mindex || data->state.upload ||
          IS_MIME_POST(data))) {
    /* Handle responses after FETCH or APPEND transfer ...
```

[↑ Back to docs](imap_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Ignore`

```

      /* Ignore other untagged responses */
      default:
```

[↑ Back to docs](imap_c_docs.md)

### `Initial`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
```

[↑ Back to docs](imap_c_docs.md)

### `Initialise`

```
{
  /* Initialise the IMAP layer */
  CURLcode result = imap_init(data);
```

[↑ Back to docs](imap_c_docs.md)

### `Initiates`

```
 *
 * Initiates the authentication sequence, with the appropriate SASL
 * authentication mechanism, falling back to clear text should a common
```

[↑ Back to docs](imap_c_docs.md)

### `Input`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Invalidate`

```

  /* Invalidate old information as we are switching mailboxes */
  Curl_safefree(imapc->mailbox);
```

[↑ Back to docs](imap_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Kerberos`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
```

[↑ Back to docs](imap_c_docs.md)


## L

### `LAST`

```
    "LOGOUT",
    /* LAST */
  };
```

[↑ Back to docs](imap_c_docs.md)

### `LIST`

```

      case IMAP_LIST:
        if((!imap->custom && !imap_matchresp(line, len, "LIST")) ||
```

[↑ Back to docs](imap_c_docs.md)

### `LOGIN`

```
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](imap_c_docs.md)

### `LOGINDISABLED`

```
      /* Has the server explicitly disabled clear text authentication? */
      else if(wordlen == 13 && !memcmp(line, "LOGINDISABLED", 13))
        i...
```

[↑ Back to docs](imap_c_docs.md)

### `LOGOUT`

```
    "SEARCH",
    "LOGOUT",
    /* LAST */
```

[↑ Back to docs](imap_c_docs.md)

### `LSUB`

```
           !strcasecompare(imap->custom, "EXPUNGE") &&
           !strcasecompare(imap->custom, "LSUB") &&
           !strcasecompare(imap->custom, "U...
```

[↑ Back to docs](imap_c_docs.md)

### `Layer`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Local`

```

/* Local API functions */
static CURLcode imap_regular_transfer(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](imap_c_docs.md)

### `Loop`

```

    /* Loop through the data line */
    for(;;) {
```

[↑ Back to docs](imap_c_docs.md)


## M

### `MAILINDEX`

```
    }
    else if(strcasecompare(name, "MAILINDEX") && !imap->mindex) {
      if(valuelen > 0 && value[valuelen - 1] == '/')
```

[↑ Back to docs](imap_c_docs.md)

### `MD5`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `MIMEKIND_NONE`

```
  /* Prepare the mime data if some. */
  if(data->set.mimepost.kind != MIMEKIND_NONE) {
    /* Use the whole structure as data. */
```

[↑ Back to docs](imap_c_docs.md)

### `MIMESTRATEGY_MAIL`

```
    result = Curl_mime_prepare_headers(data, &data->set.mimepost, NULL,
                                       NULL, MIMESTRATEGY_MAIL);

```

[↑ Back to docs](imap_c_docs.md)

### `MIME_BODY_ONLY`

```
    /* Use the whole structure as data. */
    data->set.mimepost.flags &= ~(unsigned int)MIME_BODY_ONLY;

```

[↑ Back to docs](imap_c_docs.md)

### `Mailbox`

```
       !strcasecompare(imap->uidvalidity, imapc->mailbox_uidvalidity)) {
      failf(data, "Mailbox UIDVALIDITY has changed");
      result = CURLE_RE...
```

[↑ Back to docs](imap_c_docs.md)

### `Make`

```

  /* Make sure the username and password are in the correct atom format */
  user = imap_atom(conn->user, false);
```

[↑ Back to docs](imap_c_docs.md)

### `Mechanism`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
```

[↑ Back to docs](imap_c_docs.md)

### `Mime`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](imap_c_docs.md)


## N

### `NAME`

```

  /* There can be any number of parameters in the form ";NAME=VALUE" */
  while(*ptr == ';') {
```

[↑ Back to docs](imap_c_docs.md)

### `NOOP`

```
           !strcasecompare(imap->custom, "GETQUOTAROOT") &&
           !strcasecompare(imap->custom, "NOOP")))
          return FALSE;
```

[↑ Back to docs](imap_c_docs.md)

### `NULL`

```
  imap_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  imap_connect,                     /* connect_it */
```

[↑ Back to docs](imap_c_docs.md)

### `Note`

```
    else {
      /* Note the currently opened mailbox on this connection */
      DEBUGASSERT(!imapc->mailbox);
```

[↑ Back to docs](imap_c_docs.md)

### `Nothing`

```

  return FALSE; /* Nothing for us */
}
```

[↑ Back to docs](imap_c_docs.md)


## O

### `OAuth`

```
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](imap_c_docs.md)

### `ONLY`

```
 *
 * This is the ONLY way to change IMAP state!
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Only`

```

  /* Does the URL contain a query parameter? Only valid when we have a mailbox
     and no UID as per RFC-5092 */
```

[↑ Back to docs](imap_c_docs.md)

### `Other`

```
    else {
      /* Other mechanisms not supported */
      infof(data, "No known authentication mechanisms supported");
```

[↑ Back to docs](imap_c_docs.md)


## P

### `PARTIAL`

```
    /* Process the known hierarchical parameters (UIDVALIDITY, UID, SECTION and
       PARTIAL) stripping of the trailing slash character if it is pre...
```

[↑ Back to docs](imap_c_docs.md)

### `PINGPONG_SETUP`

```

  PINGPONG_SETUP(pp, imap_statemachine, imap_endofresp);

```

[↑ Back to docs](imap_c_docs.md)

### `PLAIN`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](imap_c_docs.md)

### `POP3`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)

### `PORT_IMAP`

```
  ZERO_NULL,                        /* attach connection */
  PORT_IMAP,                        /* defport */
  CURLPROTO_IMAP,                   /* p...
```

[↑ Back to docs](imap_c_docs.md)

### `PORT_IMAPS`

```
  ZERO_NULL,                        /* attach connection */
  PORT_IMAPS,                       /* defport */
  CURLPROTO_IMAPS,                  /* p...
```

[↑ Back to docs](imap_c_docs.md)

### `PPTRANSFER_BODY`

```
  /* Clear the transfer mode for the next request */
  imap->transfer = PPTRANSFER_BODY;

```

[↑ Back to docs](imap_c_docs.md)

### `PPTRANSFER_INFO`

```
    /* Requested no body means no transfer */
    imap->transfer = PPTRANSFER_INFO;
  }
```

[↑ Back to docs](imap_c_docs.md)

### `PREAUTH`

```
#define IMAP_RESP_NOT_OK   2
#define IMAP_RESP_PREAUTH  3

```

[↑ Back to docs](imap_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_IMAP,                   /* family */
  PROTOPT_CLOSEACTION|              /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](imap_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_IMAP,                   /* family */
  PROTOPT_CLOSEACTION | PROTOPT_SSL | /* flags */
  PROTOPT_URLOPTIONS
```

[↑ Back to docs](imap_c_docs.md)

### `PROTOPT_URLOPTIONS`

```
  PROTOPT_CLOSEACTION|              /* flags */
  PROTOPT_URLOPTIONS
};
```

[↑ Back to docs](imap_c_docs.md)

### `Parse`

```

  /* Parse the URL options */
  result = imap_parse_url_options(conn);
```

[↑ Back to docs](imap_c_docs.md)

### `Perform`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Performing`

```
{
  /* Performing the alnum check with this macro is faster because of ASCII
     arithmetic */
```

[↑ Back to docs](imap_c_docs.md)

### `Performs`

```
 *
 * Performs the upgrade to TLS.
 */
```

[↑ Back to docs](imap_c_docs.md)

### `Pipelining`

```

  /* Pipelining in response is forbidden. */
  if(data->conn->proto.imapc.pp.overflow)
```

[↑ Back to docs](imap_c_docs.md)

### `Portable`

```
 *
 * Portable test of whether the specified char is a "bchar" as defined in the
 * grammar of RFC-5092.
```

[↑ Back to docs](imap_c_docs.md)

### `Prepare`

```
#ifndef CURL_DISABLE_MIME
  /* Prepare the mime data if some. */
  if(data->set.mimepost.kind != MIMEKIND_NONE) {
```

[↑ Back to docs](imap_c_docs.md)

### `Process`

```

    /* Process the known hierarchical parameters (UIDVALIDITY, UID, SECTION and
       PARTIAL) stripping of the trailing slash character if it is pr...
```

[↑ Back to docs](imap_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](imap_c_docs.md)


## R

### `REJECT_CTRL`

```
    result = Curl_urldecode(begin, end - begin, &imap->mailbox, NULL,
                            REJECT_CTRL);
    if(result)
```

[↑ Back to docs](imap_c_docs.md)

### `RFC`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `RFC2195`

```
 *
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
```

[↑ Back to docs](imap_c_docs.md)

### `RFC2595`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)

### `RFC2831`

```
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
 * RFC3501 IMAPv4 protocol
```

[↑ Back to docs](imap_c_docs.md)

### `RFC3501`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
```

[↑ Back to docs](imap_c_docs.md)

### `RFC4422`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `RFC4616`

```
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
```

[↑ Back to docs](imap_c_docs.md)

### `RFC4752`

```
 * RFC4616 PLAIN authentication
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
```

[↑ Back to docs](imap_c_docs.md)

### `RFC4959`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
```

[↑ Back to docs](imap_c_docs.md)

### `RFC5092`

```
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](imap_c_docs.md)

### `RFC6749`

```
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
```

[↑ Back to docs](imap_c_docs.md)

### `RFC8314`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](imap_c_docs.md)

### `Read`

```
  do {
    /* Read the response from the server */
    result = Curl_pp_readresp(data, FIRSTSOCKET, pp, &imapcode, &nread);
```

[↑ Back to docs](imap_c_docs.md)

### `Remove`

```
  if(ptr != begin) {
    /* Remove the trailing slash if present */
    const char *end = ptr;
```

[↑ Back to docs](imap_c_docs.md)

### `Requested`

```
  if(data->req.no_body) {
    /* Requested no body means no transfer */
    imap->transfer = PPTRANSFER_INFO;
```

[↑ Back to docs](imap_c_docs.md)

### `Response`

```
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
```

[↑ Back to docs](imap_c_docs.md)

### `Run`

```

    /* Run the state-machine */
    if(!result)
```

[↑ Back to docs](imap_c_docs.md)


## S

### `SASL`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_AUTH_DEFAULT`

```
  IMAP_RESP_OK,               /* Code to receive upon authentication success */
  SASL_AUTH_DEFAULT,          /* Default mechanisms */
  SASL_FLAG_BAS...
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_AUTH_NONE`

```
  struct imap_conn *imapc = &conn->proto.imapc;
  imapc->sasl.authmechs = SASL_AUTH_NONE; /* No known auth. mechanisms yet */
  imapc->sasl.authused =...
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_DONE`

```
    switch(progress) {
    case SASL_DONE:
      imap_state(data, IMAP_STOP);  /* Authenticated */
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_FLAG_BASE64`

```
  SASL_AUTH_DEFAULT,          /* Default mechanisms */
  SASL_FLAG_BASE64            /* Configuration flags */
};
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_IDLE`

```
      break;
    case SASL_IDLE:            /* No mechanism left after cancellation */
      if((!imapc->login_disabled) && (imapc->preftype & IMAP_TY...
```

[↑ Back to docs](imap_c_docs.md)

### `SASL_INPROGRESS`

```
  if(!result) {
    if(progress == SASL_INPROGRESS)
      imap_state(data, IMAP_AUTHENTICATE);
```

[↑ Back to docs](imap_c_docs.md)

### `SASLproto`

```
/* SASL parameters for the imap protocol */
static const struct SASLproto saslimap = {
  "imap",                     /* The service name */
```

[↑ Back to docs](imap_c_docs.md)

### `SEARCH`

```
           !strcasecompare(imap->custom, "EXAMINE") &&
           !strcasecompare(imap->custom, "SEARCH") &&
           !strcasecompare(imap->custom, ...
```

[↑ Back to docs](imap_c_docs.md)

### `SECTION`

```

    /* Process the known hierarchical parameters (UIDVALIDITY, UID, SECTION and
       PARTIAL) stripping of the trailing slash character if it is pr...
```

[↑ Back to docs](imap_c_docs.md)

### `SELECT`

```
            !imap_matchresp(line, len, "FETCH")) &&
           !strcasecompare(imap->custom, "SELECT") &&
           !strcasecompare(imap->custom, "EX...
```

[↑ Back to docs](imap_c_docs.md)

### `SERVERGREET`

```
    "STOP",
    "SERVERGREET",
    "CAPABILITY",
```

[↑ Back to docs](imap_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_c_docs.md)

### `SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](imap_c_docs.md)

### `STARTTLS`

```
    "CAPABILITY",
    "STARTTLS",
    "UPGRADETLS",
```

[↑ Back to docs](imap_c_docs.md)

### `STOP`

```
  static const char * const names[]={
    "STOP",
    "SERVERGREET",
```

[↑ Back to docs](imap_c_docs.md)

### `STORE`

```
          (imap->custom && !imap_matchresp(line, len, imap->custom) &&
           (!strcasecompare(imap->custom, "STORE") ||
            !imap_matchre...
```

[↑ Back to docs](imap_c_docs.md)

### `STRCONST`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](imap_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
  struct IMAP *imap = data->req.p.imap;
  const char *custom = data->set.str[STRING_CUSTOMREQUEST];

```

[↑ Back to docs](imap_c_docs.md)

### `Scheme`

```
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](imap_c_docs.md)

### `Section`

```
     a space and optionally some text as per RFC-3501 for the AUTHENTICATE and
     APPEND commands and as outlined in Section 4. Examples of RFC-4959...
```

[↑ Back to docs](imap_c_docs.md)

### `Security`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `See`

```
  result = imap_sendf(data,
                      "APPEND %s (\\Seen) {%" CURL_FORMAT_CURL_OFF_T "}",
                      mailbox, data->state.infil...
```

[↑ Back to docs](imap_c_docs.md)

### `Seen`

```
  result = imap_sendf(data,
                      "APPEND %s (\\Seen) {%" CURL_FORMAT_CURL_OFF_T "}",
                      mailbox, data->state.infil...
```

[↑ Back to docs](imap_c_docs.md)

### `Select`

```
  else {
    failf(data, "Select failed");
    result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](imap_c_docs.md)

### `Send`

```
  "imap",                     /* The service name */
  imap_perform_authenticate,  /* Send authentication command */
  imap_continue_authenticate, /* ...
```

[↑ Back to docs](imap_c_docs.md)

### `Sends`

```
 *
 * Sends the CAPABILITY command in order to obtain a list of server side
 * supported capabilities.
```

[↑ Back to docs](imap_c_docs.md)

### `Set`

```

  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
```

[↑ Back to docs](imap_c_docs.md)

### `Simple`

```
 * RFC3501 IMAPv4 protocol
 * RFC4422 Simple Authentication and Security Layer (SASL)
 * RFC4616 PLAIN authentication
```

[↑ Back to docs](imap_c_docs.md)

### `Skip`

```

  /* Skip the untagged response marker */
  line += 2;
```

[↑ Back to docs](imap_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_c_docs.md)

### `Something`

```

  /* Something like this is received "* 1 FETCH (BODY[TEXT] {2021}\r" so parse
     the continuation data contained within the curly brackets */
```

[↑ Back to docs](imap_c_docs.md)

### `Start`

```
{
  /* Start the SSL connection */
  struct imap_conn *imapc = &conn->proto.imapc;
```

[↑ Back to docs](imap_c_docs.md)

### `States`

```
    switch(imapc->state) {
      /* States which are interested in untagged responses */
      case IMAP_CAPABILITY:
```

[↑ Back to docs](imap_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_c_docs.md)

### `Submission`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](imap_c_docs.md)

### `Switch`

```
    if(imapcode == IMAP_RESP_OK && imapc->tls_supported && !imapc->preauth) {
      /* Switch to TLS connection now */
      result = imap_perform_sta...
```

[↑ Back to docs](imap_c_docs.md)


## T

### `TEXT`

```
      imap_state(data, IMAP_AUTHENTICATE);
    else if(!imapc->login_disabled && (imapc->preftype & IMAP_TYPE_CLEARTEXT))
      /* Perform clear text ...
```

[↑ Back to docs](imap_c_docs.md)

### `TLS`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)

### `TRUE`

```
  /* Set the connection's upgraded to TLS flag */
  conn->bits.tls_upgraded = TRUE;
}
```

[↑ Back to docs](imap_c_docs.md)

### `Terminate`

```

    /* Terminate the message */
    message[++len] = '\0';
```

[↑ Back to docs](imap_c_docs.md)

### `Test`

```

        /* Test the word for a matching authentication mechanism */
        mechbit = Curl_sasl_decode_mech(line, wordlen, &llen);
```

[↑ Back to docs](imap_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_c_docs.md)

### `There`

```

  /* There can be any number of parameters in the form ";NAME=VALUE" */
  while(*ptr == ';') {
```

[↑ Back to docs](imap_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_c_docs.md)


## U

### `UID`

```
           !strcasecompare(imap->custom, "LSUB") &&
           !strcasecompare(imap->custom, "UID") &&
           !strcasecompare(imap->custom, "GETQU...
```

[↑ Back to docs](imap_c_docs.md)

### `UIDVALIDITY`

```
  if(imapcode == '*') {
    /* See if this is an UIDVALIDITY response */
    if(checkprefix("OK [UIDVALIDITY ", line + 2)) {
```

[↑ Back to docs](imap_c_docs.md)

### `UPGRADETLS`

```
    "STARTTLS",
    "UPGRADETLS",
    "AUTHENTICATE",
```

[↑ Back to docs](imap_c_docs.md)

### `URL`

```
 * RFC4959 IMAP Extension for SASL Initial Client Response
 * RFC5092 IMAP URL Scheme
 * RFC6749 OAuth 2.0 Authorization Framework
```

[↑ Back to docs](imap_c_docs.md)

### `URL_MALFORMAT`

```
    failf(data, "Cannot SELECT without a mailbox.");
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](imap_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](imap_c_docs.md)

### `Unexpected`

```
      default:
        failf(data, "Unexpected continuation response");
        *resp = -1;
```

[↑ Back to docs](imap_c_docs.md)

### `Unknown`

```

       Note: Unknown parameters trigger a URL_MALFORMAT error. */
    if(strcasecompare(name, "UIDVALIDITY") && !imap->uidvalidity) {
```

[↑ Back to docs](imap_c_docs.md)

### `Use`

```
 * RFC6749 OAuth 2.0 Authorization Framework
 * RFC8314 Use of TLS for Email Submission and Access
 * Draft   LOGIN SASL Mechanism <draft-murchison-sa...
```

[↑ Back to docs](imap_c_docs.md)

### `User`

```
    if(strncasecompare(key, "AUTH=+LOGIN", 11)) {
      /* User prefers plaintext LOGIN over any SASL, including SASL LOGIN */
      prefer_login = tr...
```

[↑ Back to docs](imap_c_docs.md)

### `Using`

```
 * RFC2195 CRAM-MD5 authentication
 * RFC2595 Using TLS with IMAP, POP3 and ACAP
 * RFC2831 DIGEST-MD5 authentication
```

[↑ Back to docs](imap_c_docs.md)


## V

### `VALUE`

```

  /* There can be any number of parameters in the form ";NAME=VALUE" */
  while(*ptr == ';') {
```

[↑ Back to docs](imap_c_docs.md)

### `Version`

```
    if(!result)
      if(!Curl_checkheaders(data, STRCONST("Mime-Version")))
        result = Curl_mime_add_header(&data->set.mimepost.curlheaders,
```

[↑ Back to docs](imap_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_c_docs.md)

### `Was`

```

    /* Was there an error parsing the response line? */
    if(imapcode == -1)
```

[↑ Back to docs](imap_c_docs.md)

### `Wformat`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](imap_c_docs.md)

### `Written`

```

      infof(data, "Written %zu bytes, %" CURL_FORMAT_CURL_OFF_TU
            " bytes are left for transfer", chunk, size - chunk);
```

[↑ Back to docs](imap_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_c_docs.md)


## Z

### `ZERO_NULL`

```
  imap_done,                        /* done */
  ZERO_NULL,                        /* do_more */
  imap_connect,                     /* connect_it */
```

[↑ Back to docs](imap_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
