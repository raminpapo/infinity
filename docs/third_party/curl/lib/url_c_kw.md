# Keywords Index: url.c

**Source:** `third_party/curl/lib/url.c`
**Total Keywords:** 500

---


## A

### `ACCOUNT`

```
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_FTP) {
      /* Also match ACCOUNT, ALTERNATIVE-TO-USER, USE_SSL and CCC options */
  ...
```

[↑ Back to docs](url_c_docs.md)

### `AFTER`

```

  data->magic = 0; /* force a clear AFTER the possibly enforced removal from
                      the multi handle, since that function uses the mag...
```

[↑ Back to docs](url_c_docs.md)

### `ALL_PROXY`

```
      if(!proxy) {
        envp = (char *)"ALL_PROXY";
        proxy = curl_getenv(envp);
```

[↑ Back to docs](url_c_docs.md)

### `ALPN_h1`

```
    struct altsvc *as;
    const int allowed_versions = ( ALPN_h1
#ifdef USE_HTTP2
```

[↑ Back to docs](url_c_docs.md)

### `ALPN_h2`

```
#ifdef USE_HTTP2
                                   | ALPN_h2
#endif
```

[↑ Back to docs](url_c_docs.md)

### `ALPN_h3`

```
#ifdef USE_HTTP3
                                   | ALPN_h3
#endif
```

[↑ Back to docs](url_c_docs.md)

### `ALTERNATIVE`

```
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_FTP) {
      /* Also match ACCOUNT, ALTERNATIVE-TO-USER, USE_SSL and CCC options */
  ...
```

[↑ Back to docs](url_c_docs.md)

### `AND`

```

  /* We can only multiplex iff the transfer allows it AND we know
   * that the server we want to talk to supports it as well. */
```

[↑ Back to docs](url_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](url_c_docs.md)

### `API`

```
#endif
#ifdef HAVE_IPHLPAPI_H
#include <Iphlpapi.h>
```

[↑ Back to docs](url_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](url_c_docs.md)

### `Additional`

```

    /* Additional match requirements if talking TLS OR
     * not talking to an HTTP proxy OR using a tunnel through a proxy */
```

[↑ Back to docs](url_c_docs.md)

### `After`

```

  /* After the unix socket init but before the proxy vars are used, parse and
     initialize the proxy vars */
```

[↑ Back to docs](url_c_docs.md)

### `All`

```
/*
 * Allocate and initialize a new connectdata object.
 */
```

[↑ Back to docs](url_c_docs.md)

### `Allocate`

```
/*
 * Allocate and initialize a new connectdata object.
 */
```

[↑ Back to docs](url_c_docs.md)

### `Allow`

```
      ptr++;
      /* Allow unreserved characters as defined in RFC 3986 */
      while(*ptr && (ISALPHA(*ptr) || ISXDIGIT(*ptr) || (*ptr == '-') ||
```

[↑ Back to docs](url_c_docs.md)

### `Allowing`

```
        if(data->set.dohfor)
          infof(data, "Allowing DoH to override max connection limit");
        else
```

[↑ Back to docs](url_c_docs.md)

### `Also`

```
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_FTP) {
      /* Also match ACCOUNT, ALTERNATIVE-TO-USER, USE_SSL and CCC options */
  ...
```

[↑ Back to docs](url_c_docs.md)

### `Alt`

```
      conn->bits.altused = TRUE;
      infof(data, "Alt-svc connecting from [%s]%s:%d to [%s]%s:%d",
            Curl_alpnid2str(srcalpnid), host, con...
```

[↑ Back to docs](url_c_docs.md)

### `And`

```

/* And now for the protocols */
#include "ftp.h"
```

[↑ Back to docs](url_c_docs.md)

### `Any`

```
    else {
      /* Any other xxx:// reject! */
      failf(data, "Unsupported proxy scheme for \'%s\'", proxy);
```

[↑ Back to docs](url_c_docs.md)

### `Attempt`

```

  /* Attempt to find the password separator */
  psep = memchr(login, ':', len);
```

[↑ Back to docs](url_c_docs.md)


## B

### `BLOB_LAST`

```

  for(j = (enum dupblob)0; j < BLOB_LAST; j++) {
    Curl_safefree(data->set.blobs[j]);
```

[↑ Back to docs](url_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
  infof(data, "Found bundle for host: %p [%s]",
        (void *)bundle, (bundle->multiuse == BUNDLE_MULTIPLEX ?
                         "can multiple...
```

[↑ Back to docs](url_c_docs.md)

### `BUNDLE_NO_MULTIUSE`

```
    }
    else if(bundle->multiuse == BUNDLE_NO_MULTIUSE) {
      infof(data, "Can not multiplex, even if we wanted to");
```

[↑ Back to docs](url_c_docs.md)

### `BUNDLE_UNKNOWN`

```
  if(IsMultiplexingPossible(data, needle)) {
    if(bundle->multiuse == BUNDLE_UNKNOWN) {
      if(data->set.pipewait) {
```

[↑ Back to docs](url_c_docs.md)

### `Both`

```
    if(wantProxyNTLMhttp) {
      /* Both check->http_proxy.user and check->http_proxy.passwd can be
       * NULL */
```

[↑ Back to docs](url_c_docs.md)


## C

### `CCC`

```
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_FTP) {
      /* Also match ACCOUNT, ALTERNATIVE-TO-USER, USE_SSL and CCC options */
  ...
```

[↑ Back to docs](url_c_docs.md)

### `CERN`

```
   * all_proxy=http://some.server.dom:port/
   *   (seems to exist for the CERN www lib. Probably
   *   the first to check for.)
```

[↑ Back to docs](url_c_docs.md)

### `CONNCACHE_LOCK`

```
  DEBUGASSERT(!data->conn); /* no connection */
  CONNCACHE_LOCK(data);
  elapsed =
```

[↑ Back to docs](url_c_docs.md)

### `CONNCACHE_UNLOCK`

```
    Curl_timediff(now, data->state.conn_cache->last_cleanup);
  CONNCACHE_UNLOCK(data);

```

[↑ Back to docs](url_c_docs.md)

### `CONNCHECK_ISDEAD`

```

      state = conn->handler->connection_check(data, conn, CONNCHECK_ISDEAD);
      dead = (state & CONNRESULT_DEAD);
```

[↑ Back to docs](url_c_docs.md)

### `CONNECT`

```
  /* Detach connection if any is left. This should not be normal, but can be
     the case for example with CONNECT_ONLY + recv/send (test 556) */
  C...
```

[↑ Back to docs](url_c_docs.md)

### `CONNECT_ONLY`

```
  /* Detach connection if any is left. This should not be normal, but can be
     the case for example with CONNECT_ONLY + recv/send (test 556) */
  C...
```

[↑ Back to docs](url_c_docs.md)

### `CONNRESULT_DEAD`

```
      state = conn->handler->connection_check(data, conn, CONNCHECK_ISDEAD);
      dead = (state & CONNRESULT_DEAD);
      /* detach the connection ag...
```

[↑ Back to docs](url_c_docs.md)

### `CONN_INUSE`

```
   */
  if(CONN_INUSE(conn) && !aborted) {
    DEBUGF(infof(data, "Curl_disconnect when inuse: %zu", CONN_INUSE(conn)));
```

[↑ Back to docs](url_c_docs.md)

### `CONN_IS_PROXIED`

```
#ifndef CURL_DISABLE_PROXY
  if(CONN_IS_PROXIED(conn))
    return resolve_proxy(data, conn, async);
```

[↑ Back to docs](url_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](url_c_docs.md)

### `CRLF`

```
#ifdef CURL_DO_LINEEND_CONV
  data->state.crlf_conversions = 0; /* reset CRLF conversion counter */
#endif /* CURL_DO_LINEEND_CONV */
```

[↑ Back to docs](url_c_docs.md)

### `CURLAUTH_BASIC`

```

  set->httpauth = CURLAUTH_BASIC;  /* defaults to basic */

```

[↑ Back to docs](url_c_docs.md)

### `CURLAUTH_GSSAPI`

```
  /* SOCKS5 proxy auth defaults to username/password + GSS-API */
  set->socks5auth = CURLAUTH_BASIC | CURLAUTH_GSSAPI;
#endif
```

[↑ Back to docs](url_c_docs.md)

### `CURLAUTH_NONE`

```
      infof(data, "NTLM picked AND auth done set, clear picked");
      data->state.authhost.picked = CURLAUTH_NONE;
      data->state.authhost.done =...
```

[↑ Back to docs](url_c_docs.md)

### `CURLAUTH_NTLM`

```
#ifdef USE_NTLM
  bool wantNTLMhttp = ((data->state.authhost.want & CURLAUTH_NTLM) &&
                       (needle->handler->protocol & PROTO_FAMILY...
```

[↑ Back to docs](url_c_docs.md)

### `CURLEASY_MAGIC_NUMBER`

```

  data->magic = CURLEASY_MAGIC_NUMBER;

```

[↑ Back to docs](url_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
      failf(data, "Unsupported proxy scheme for \'%s\'", proxy);
      result = CURLE_COULDNT_CONNECT;
      goto error;
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
    free(hostaddr);
    return longpath ? CURLE_COULDNT_RESOLVE_HOST : CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
          curl_url_strerror(uc));
    result = CURLE_COULDNT_RESOLVE_PROXY;
    goto error;
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
  case CURLUE_USER_NOT_ALLOWED:
    return CURLE_LOGIN_DENIED;
  }
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
            "HTTPS-proxy support.", proxy);
      result = CURLE_NOT_BUILT_IN;
      goto error;
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_NO_CONNECTION_AVAILABLE`

```

      result = CURLE_NO_CONNECTION_AVAILABLE;
      goto out;
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_OK`

```
  if(!datap || !*datap)
    return CURLE_OK;

```

[↑ Back to docs](url_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
  else if(rc == CURLRESOLV_TIMEDOUT)
    return CURLE_OPERATION_TIMEDOUT;
  else if(!hostaddr) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    DEBUGF(fprintf(stderr, "Error: calloc of Curl_easy failed\n"));
    return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_READ_ERROR`

```
      failf(data, ".netrc parser error");
      return CURLE_READ_ERROR;
    }
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```
              host_portno);
        result = CURLE_SETOPT_OPTION_SYNTAX;
        goto error;
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```

  return CURLE_UNSUPPORTED_PROTOCOL;
}
```

[↑ Back to docs](url_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  default:
    return CURLE_URL_MALFORMAT;
  case CURLUE_UNSUPPORTED_SCHEME:
```

[↑ Back to docs](url_c_docs.md)

### `CURLOPT_CAINFO`

```
   * securetransport when explicitly specified by the user via
   *  CURLOPT_CAINFO / --cacert.
   */
```

[↑ Back to docs](url_c_docs.md)

### `CURLOPT_NOPROGRESS`

```
  /* make libcurl quiet by default: */
  set->hide_progress = TRUE;  /* CURLOPT_NOPROGRESS changes these */

```

[↑ Back to docs](url_c_docs.md)

### `CURLOPT_PIPEWAIT`

```
    infof(data,
          "Found pending candidate for reuse and CURLOPT_PIPEWAIT is set");
    *waitpipe = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `CURLOPT_USERPWD`

```
/*
 * Override the login details from the URL with that in the CURLOPT_USERPWD
 * option or a .netrc file, if applicable.
```

[↑ Back to docs](url_c_docs.md)

### `CURLPIPE_MULTIPLEX`

```
      /* allows HTTP/2 */
      avail |= CURLPIPE_MULTIPLEX;
  }
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROTO_ALL`

```
  set->new_file_perms = 0644;    /* Default permissions */
  set->allowed_protocols = (curl_prot_t) CURLPROTO_ALL;
  set->redir_protocols = CURLPROTO_...
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROTO_FTP`

```
  set->allowed_protocols = (curl_prot_t) CURLPROTO_ALL;
  set->redir_protocols = CURLPROTO_HTTP | CURLPROTO_HTTPS | CURLPROTO_FTP |
                  ...
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROTO_FTPS`

```
  set->redir_protocols = CURLPROTO_HTTP | CURLPROTO_HTTPS | CURLPROTO_FTP |
                         CURLPROTO_FTPS;

```

[↑ Back to docs](url_c_docs.md)

### `CURLPROTO_HTTP`

```
  set->allowed_protocols = (curl_prot_t) CURLPROTO_ALL;
  set->redir_protocols = CURLPROTO_HTTP | CURLPROTO_HTTPS | CURLPROTO_FTP |
                  ...
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROTO_HTTPS`

```
  set->allowed_protocols = (curl_prot_t) CURLPROTO_ALL;
  set->redir_protocols = CURLPROTO_HTTP | CURLPROTO_HTTPS | CURLPROTO_FTP |
                  ...
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_HTTP`

```
  set->proxyport = 0;
  set->proxytype = CURLPROXY_HTTP; /* defaults to HTTP proxy */
  set->proxyauth = CURLAUTH_BASIC; /* defaults to basic */
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_HTTPS`

```
    if(strcasecompare("https", scheme)) {
      if(proxytype != CURLPROXY_HTTPS2)
        proxytype = CURLPROXY_HTTPS;
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_HTTPS2`

```
    if(strcasecompare("https", scheme)) {
      if(proxytype != CURLPROXY_HTTPS2)
        proxytype = CURLPROXY_HTTPS;
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_HTTP_1_0`

```
                          (conn->http_proxy.proxytype == CURLPROXY_HTTP ||
                           conn->http_proxy.proxytype == CURLPROXY_HTTP_1_0...
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_SOCKS4`

```
  conn->http_proxy.proxytype = data->set.proxytype;
  conn->socks_proxy.proxytype = CURLPROXY_SOCKS4;

```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_SOCKS4A`

```
    else if(strcasecompare("socks4a", scheme))
      proxytype = CURLPROXY_SOCKS4A;
    else if(strcasecompare("socks4", scheme) ||
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_SOCKS5`

```
    else if(strcasecompare("socks5h", scheme))
      proxytype = CURLPROXY_SOCKS5_HOSTNAME;
    else if(strcasecompare("socks5", scheme))
```

[↑ Back to docs](url_c_docs.md)

### `CURLPROXY_SOCKS5_HOSTNAME`

```
    else if(strcasecompare("socks5h", scheme))
      proxytype = CURLPROXY_SOCKS5_HOSTNAME;
    else if(strcasecompare("socks5", scheme))
```

[↑ Back to docs](url_c_docs.md)

### `CURLRESOLV_PENDING`

```
  conn->dns_entry = hostaddr;
  if(rc == CURLRESOLV_PENDING)
    *async = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `CURLRESOLV_TIMEDOUT`

```
    *async = TRUE;
  else if(rc == CURLRESOLV_TIMEDOUT)
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](url_c_docs.md)

### `CURLSSH_AUTH_DEFAULT`

```
  /* defaults to any auth type */
  set->ssh_auth_types = CURLSSH_AUTH_DEFAULT;
  set->new_directory_perms = 0755; /* Default permissions */
```

[↑ Back to docs](url_c_docs.md)

### `CURLSSLBACKEND_SCHANNEL`

```
   */
  if(Curl_ssl_backend() != CURLSSLBACKEND_SCHANNEL &&
     Curl_ssl_backend() != CURLSSLBACKEND_SECURETRANSPORT) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLSSLBACKEND_SECURETRANSPORT`

```
  if(Curl_ssl_backend() != CURLSSLBACKEND_SCHANNEL &&
     Curl_ssl_backend() != CURLSSLBACKEND_SECURETRANSPORT) {
#if defined(CURL_CA_BUNDLE)
```

[↑ Back to docs](url_c_docs.md)

### `CURLU`

```

CURLcode Curl_uc_to_curlcode(CURLUcode uc)
{
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_NO_OPTIONS`

```
  }
  else if(uc != CURLUE_NO_OPTIONS)
    return Curl_uc_to_curlcode(uc);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_NO_PASSWORD`

```
    }
    else if(uc != CURLUE_NO_PASSWORD)
      return Curl_uc_to_curlcode(uc);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_NO_USER`

```
    }
    else if(uc != CURLUE_NO_USER)
      return Curl_uc_to_curlcode(uc);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_OUT_OF_MEMORY`

```
    return CURLE_UNSUPPORTED_PROTOCOL;
  case CURLUE_OUT_OF_MEMORY:
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_UNSUPPORTED_SCHEME`

```
    return CURLE_URL_MALFORMAT;
  case CURLUE_UNSUPPORTED_SCHEME:
    return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](url_c_docs.md)

### `CURLUE_USER_NOT_ALLOWED`

```
    return CURLE_OUT_OF_MEMORY;
  case CURLUE_USER_NOT_ALLOWED:
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_HOST`

```

  uc = curl_url_get(uh, CURLUPART_HOST, &data->state.up.hostname, 0);
  if(uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_OPTIONS`

```

  uc = curl_url_get(uh, CURLUPART_OPTIONS, &data->state.up.options,
                    CURLU_URLDECODE);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_PASSWORD`

```
  if(!data->set.str[STRING_PASSWORD]) {
    uc = curl_url_get(uh, CURLUPART_PASSWORD, &data->state.up.password, 0);
    if(!uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_PATH`

```

  uc = curl_url_get(uh, CURLUPART_PATH, &data->state.up.path,
                    CURLU_URLENCODE);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_PORT`

```

  uc = curl_url_get(uh, CURLUPART_PORT, &data->state.up.port,
                    CURLU_DEFAULT_PORT);
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_QUERY`

```

  (void)curl_url_get(uh, CURLUPART_QUERY, &data->state.up.query, 0);

```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_SCHEME`

```

  uc = curl_url_get(uh, CURLUPART_SCHEME, &data->state.up.scheme, 0);
  if(uc)
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_URL`

```
    char *newurl;
    uc = curl_url_set(uh, CURLUPART_URL, data->state.url, (unsigned int)
                      (CURLU_GUESS_SCHEME |
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_USER`

```
       and password fields */
    uc = curl_url_get(uh, CURLUPART_USER, &data->state.up.user, 0);
    if(!uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLUPART_ZONEID`

```
  char *zoneid;
  CURLUcode uc = curl_url_get(uh, CURLUPART_ZONEID, &zoneid, 0);
#ifdef CURL_DISABLE_VERBOSE_STRINGS
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_DEFAULT_PORT`

```
  uc = curl_url_get(uh, CURLUPART_PORT, &data->state.up.port,
                    CURLU_DEFAULT_PORT);
  if(uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_DISALLOW_USER`

```
                       (data->set.disallow_username_in_url ?
                        CURLU_DISALLOW_USER : 0) |
                       (data->set.path...
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
    uc = curl_url_set(uh, CURLUPART_URL, data->state.url, (unsigned int)
                      (CURLU_GUESS_SCHEME |
                       CURLU_NON_...
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
                      (CURLU_GUESS_SCHEME |
                       CURLU_NON_SUPPORT_SCHEME |
                       (data->set.disallow_username_in_u...
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_PATH_AS_IS`

```
                        CURLU_DISALLOW_USER : 0) |
                       (data->set.path_as_is ? CURLU_PATH_AS_IS : 0)));
    if(uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_URLDECODE`

```
  uc = curl_url_get(uh, CURLUPART_OPTIONS, &data->state.up.options,
                    CURLU_URLDECODE);
  if(!uc) {
```

[↑ Back to docs](url_c_docs.md)

### `CURLU_URLENCODE`

```
  uc = curl_url_get(uh, CURLUPART_PATH, &data->state.up.path,
                    CURLU_URLENCODE);
  if(uc)
```

[↑ Back to docs](url_c_docs.md)

### `CURLUcode`

```

CURLcode Curl_uc_to_curlcode(CURLUcode uc)
{
```

[↑ Back to docs](url_c_docs.md)

### `CURL_ALTSVC_HTTP`

```
      /* allow debug builds to circumvent the HTTPS restriction */
      getenv("CURL_ALTSVC_HTTP")
#else
```

[↑ Back to docs](url_c_docs.md)

### `CURL_CA_BUNDLE`

```
     Curl_ssl_backend() != CURLSSLBACKEND_SECURETRANSPORT) {
#if defined(CURL_CA_BUNDLE)
    result = Curl_setstropt(&set->str[STRING_SSL_CAFILE], CUR...
```

[↑ Back to docs](url_c_docs.md)

### `CURL_CA_PATH`

```
#endif
#if defined(CURL_CA_PATH)
    result = Curl_setstropt(&set->str[STRING_SSL_CAPATH], CURL_CA_PATH);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_CF_SSL_DEFAULT`

```
    result = Curl_conn_setup(data, conn, FIRSTSOCKET, conn->dns_entry,
                             CURL_CF_SSL_DEFAULT);
  if(!result)
```

[↑ Back to docs](url_c_docs.md)

### `CURL_CONN_HOST_DISPNAME`

```
    infof(data, "Connected to %s (%s) port %u",
          CURL_CONN_HOST_DISPNAME(conn), conn->primary.remote_ip,
          conn->primary.remote_port)...
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DEFAULT_HTTPS_PROXY_PORT`

```
      if(IS_HTTPS_PROXY(proxytype))
        port = CURL_DEFAULT_HTTPS_PROXY_PORT;
      else
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DEFAULT_PASSWORD`

```
  const char *setuser = CURL_DEFAULT_USER;
  const char *setpasswd = CURL_DEFAULT_PASSWORD;

```

[↑ Back to docs](url_c_docs.md)

### `CURL_DEFAULT_PROXY_PORT`

```
      else
        port = CURL_DEFAULT_PROXY_PORT;
    }
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DEFAULT_USER`

```
  CURLcode result = CURLE_OK;
  const char *setuser = CURL_DEFAULT_USER;
  const char *setpasswd = CURL_DEFAULT_PASSWORD;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```
  Curl_flush_cookies(data, TRUE);
#ifndef CURL_DISABLE_ALTSVC
  Curl_altsvc_save(data, data->asi, data->set.str[STRING_ALTSVC]);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```
  }
#ifndef CURL_DISABLE_BINDLOCAL
  conn->localportrange = data->set.localportrange;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#ifndef CURL_DISABLE_COOKIES
  curl_slist_free_all(data->state.cookielist);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_DICT`

```
    NULL, NULL, NULL,
#ifndef CURL_DISABLE_DICT
    &Curl_handler_dict,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#endif
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_DOH`

```
  Curl_ssl_easy_config_init(data);
#ifndef CURL_DISABLE_DOH
  set->doh_verifyhost = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_FILE`

```
  static const struct Curl_handler * const protocols[67] = {
#ifndef CURL_DISABLE_FILE
    &Curl_handler_file,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_FORM_API`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)
  Curl_mime_cleanpart(data->state.formp);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_FTP`

```
#endif
#ifndef CURL_DISABLE_FTP
  set->ftp_use_epsv = TRUE;   /* FTP defaults to EPSV operations */
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_GOPHER`

```
    NULL, NULL,
#if defined(USE_SSL) && !defined(CURL_DISABLE_GOPHER)
    &Curl_handler_gophers,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  Curl_hsts_save(data, data->hsts, data->set.str[STRING_HSTS]);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_HTTP`

```
#endif
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_IMAP`

```
#endif
#ifndef CURL_DISABLE_IMAP
    &Curl_handler_imap,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_LDAP`

```
    NULL, NULL, NULL,
#if !defined(CURL_DISABLE_LDAP) && \
  !defined(CURL_DISABLE_LDAPS) && \
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_LDAPS`

```
#if !defined(CURL_DISABLE_LDAP) && \
  !defined(CURL_DISABLE_LDAPS) && \
  ((defined(USE_OPENLDAP) && defined(USE_SSL)) || \
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_MQTT`

```
    NULL, NULL, NULL,
#ifndef CURL_DISABLE_MQTT
    &Curl_handler_mqtt,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_NETRC`

```

#ifndef CURL_DISABLE_NETRC
  if(data->set.use_netrc == CURL_NETRC_REQUIRED) {
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_POP3`

```
    NULL, NULL, NULL,
#ifndef CURL_DISABLE_POP3
    &Curl_handler_pop3,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  Curl_safefree(data->state.aptr.proxyuserpwd);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_RTSP`

```
#endif
#ifndef CURL_DISABLE_RTSP
  Curl_safefree(data->state.aptr.rtsp_transport);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_SMB`

```
#endif
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
  (SIZEOF_CURL_OFF_T > 4)
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_SMTP`

```
#endif
#ifndef CURL_DISABLE_SMTP
    &Curl_handler_smtp,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_TELNET`

```
#endif
#ifndef CURL_DISABLE_TELNET
    &Curl_handler_telnet,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_TFTP`

```
#endif
#ifndef CURL_DISABLE_TFTP
    &Curl_handler_tftp,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
 */
#ifndef CURL_DISABLE_VERBOSE_STRINGS
void Curl_verboseconnect(struct Curl_easy *data,
```

[↑ Back to docs](url_c_docs.md)

### `CURL_DO_LINEEND_CONV`

```

#ifdef CURL_DO_LINEEND_CONV
  data->state.crlf_conversions = 0; /* reset CRLF conversion counter */
```

[↑ Back to docs](url_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  DEBUGF(infof(data, "Curl_disconnect(conn #%"
         CURL_FORMAT_CURL_OFF_T ", aborted=%d)",
         conn->connection_id, aborted));
```

[↑ Back to docs](url_c_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
  if(idletime > data->set.maxage_conn) {
    infof(data, "Too old connection (%" CURL_FORMAT_TIMEDIFF_T
          " seconds idle), disconnect it", idl...
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HET_DEFAULT`

```
  set->upload_buffer_size = UPLOADBUFFER_DEFAULT;
  set->happy_eyeballs_timeout = CURL_HET_DEFAULT;
  set->upkeep_interval_ms = CURL_UPKEEP_INTERVAL_D...
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
#else
  set->httpwant = CURL_HTTP_VERSION_1_1
#endif
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
#ifdef USE_HTTP2
  set->httpwant = CURL_HTTP_VERSION_2TLS
#else
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HTTP_VERSION_2TLS`

```
#ifdef USE_HTTP2
  set->httpwant = CURL_HTTP_VERSION_2TLS
#else
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HTTP_VERSION_2_0`

```
  /* plain HTTP with upgrade */
  bool h2upgrade = (data->state.httpwant == CURL_HTTP_VERSION_2_0) &&
    (needle->handler->protocol & CURLPROTO_HTTP)...
```

[↑ Back to docs](url_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
        || ((check->httpversion >= 30) &&
            (data->state.httpwant < CURL_HTTP_VERSION_3))))
      continue;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_IPRESOLVE_WHATEVER`

```

    if(data->set.ipver != CURL_IPRESOLVE_WHATEVER
       && data->set.ipver != check->ip_version) {
```

[↑ Back to docs](url_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(data->share) {
    Curl_share_lock(data, CURL_LOCK_DATA_SHARE, CURL_LOCK_ACCESS_SINGLE);
    data->share->dirty--;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_LOCK_DATA_SHARE`

```
  if(data->share) {
    Curl_share_lock(data, CURL_LOCK_DATA_SHARE, CURL_LOCK_ACCESS_SINGLE);
    data->share->dirty--;
```

[↑ Back to docs](url_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
  if(!result) {
    Curl_dyn_init(&data->state.headerb, CURL_MAX_HTTP_HEADER);
    Curl_initinfo(data);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_NETRC_REQUIRED`

```
#ifndef CURL_DISABLE_NETRC
  if(data->set.use_netrc == CURL_NETRC_REQUIRED) {
    Curl_safefree(*userp);
```

[↑ Back to docs](url_c_docs.md)

### `CURL_SOCKET_BAD`

```

  conn->sock[FIRSTSOCKET] = CURL_SOCKET_BAD;     /* no file descriptor */
  conn->sock[SECONDARYSOCKET] = CURL_SOCKET_BAD; /* no file descriptor */
```

[↑ Back to docs](url_c_docs.md)

### `CURL_UPKEEP_INTERVAL_DEFAULT`

```
  set->happy_eyeballs_timeout = CURL_HET_DEFAULT;
  set->upkeep_interval_ms = CURL_UPKEEP_INTERVAL_DEFAULT;
  set->maxconnects = DEFAULT_CONNCACHE_SIZ...
```

[↑ Back to docs](url_c_docs.md)

### `CURLcode`

```

CURLcode Curl_close(struct Curl_easy **datap)
{
```

[↑ Back to docs](url_c_docs.md)

### `Calculate`

```

  /* Calculate the portion lengths */
  ulen = (psep ?
```

[↑ Back to docs](url_c_docs.md)

### `Can`

```
  struct connectdata *chosen = NULL;
  bool foundPendingCandidate = FALSE;
  bool canmultiplex = FALSE;
```

[↑ Back to docs](url_c_docs.md)

### `Check`

```

  if(p && /* Protocol found in table. Check if allowed */
     (data->set.allowed_protocols & p->protocol)) {
```

[↑ Back to docs](url_c_docs.md)

### `Cleanup`

```

  /* Cleanup NTLM connection-related data */
  Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](url_c_docs.md)

### `Clone`

```

  /* Clone the user portion buffer, which can be zero length */
  ubuf = Curl_memdup0(login, ulen);
```

[↑ Back to docs](url_c_docs.md)

### `Close`

```

  /* Close down all open SSL info and sessions */
  Curl_ssl_close_all(data);
```

[↑ Back to docs](url_c_docs.md)

### `Complete`

```

  /* Complete the easy's SSL configuration for connection cache matching */
  result = Curl_ssl_easy_config_complete(data);
```

[↑ Back to docs](url_c_docs.md)

### `Connected`

```
  if(data->set.verbose && sockindex == SECONDARYSOCKET)
    infof(data, "Connected 2nd connection to %s port %u",
          conn->secondary.remote_ip,...
```

[↑ Back to docs](url_c_docs.md)

### `Connecting`

```

      infof(data, "Connecting to hostname: %s", host);
    }
```

[↑ Back to docs](url_c_docs.md)

### `Connection`

```
      /* remove connection from cache */
      infof(data, "Connection %" CURL_FORMAT_CURL_OFF_T " seems to be dead",
            conn->connection_id)...
```

[↑ Back to docs](url_c_docs.md)

### `ConnectionDone`

```
 * If there is a match, this function returns TRUE - and has marked the
 * connection as 'in-use'. It must later be called with ConnectionDone() to
 *...
```

[↑ Back to docs](url_c_docs.md)

### `ConnectionExists`

```
static bool
ConnectionExists(struct Curl_easy *data,
                 struct connectdata *needle,
```

[↑ Back to docs](url_c_docs.md)

### `Continue`

```
      }
      /* Continue look up for a better connection */
      continue;
```

[↑ Back to docs](url_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](url_c_docs.md)

### `Could`

```
      else
        infof(data, "Could multiplex, but not asked to");
    }
```

[↑ Back to docs](url_c_docs.md)

### `Couldn`

```
    if(ret > 0) {
      infof(data, "Couldn't find host %s in the %s file; using defaults",
            conn->host.name,
```

[↑ Back to docs](url_c_docs.md)

### `Credentials`

```
    if(wantNTLMhttp || wantProxyNTLMhttp) {
      /* Credentials are already checked, we may use this connection.
       * With NTLM being weird as it...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_alpnid2str`

```
      infof(data, "Alt-svc connecting from [%s]%s:%d to [%s]%s:%d",
            Curl_alpnid2str(srcalpnid), host, conn->remote_port,
            Curl_...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_altsvc_cleanup`

```
  Curl_altsvc_save(data, data->asi, data->set.str[STRING_ALTSVC]);
  Curl_altsvc_cleanup(&data->asi);
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_altsvc_lookup`

```
    srcalpnid = ALPN_h2;
    hit = Curl_altsvc_lookup(data->asi,
                             srcalpnid, host, conn->remote_port, /* from */
```

[↑ Back to docs](url_c_docs.md)

### `Curl_altsvc_save`

```
#ifndef CURL_DISABLE_ALTSVC
  Curl_altsvc_save(data, data->asi, data->set.str[STRING_ALTSVC]);
  Curl_altsvc_cleanup(&data->asi);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_attach_connection`

```
         checking it */
      Curl_attach_connection(data, conn);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_cf_recv`

```
  /* Setup filter for network connections */
  conn->recv[FIRSTSOCKET] = Curl_cf_recv;
  conn->send[FIRSTSOCKET] = Curl_cf_send;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_cf_send`

```
  conn->recv[FIRSTSOCKET] = Curl_cf_recv;
  conn->send[FIRSTSOCKET] = Curl_cf_send;
  conn->recv[SECONDARYSOCKET] = Curl_cf_recv;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_check_noproxy`

```

  if(Curl_check_noproxy(conn->host.name, data->set.str[STRING_NOPROXY] ?
                        data->set.str[STRING_NOPROXY] : no_proxy)) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_close`

```

CURLcode Curl_close(struct Curl_easy **datap)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_cf_discard_all`

```
  for(i = 0; i < ARRAYSIZE(conn->cfilter); ++i) {
    Curl_conn_cf_discard_all(data, conn, (int)i);
  }
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_ev_data_setup`

```
   */
  result = Curl_conn_ev_data_setup(data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_free`

```

void Curl_conn_free(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_get_max_concurrent`

```
      if(CONN_INUSE(check) >=
              Curl_conn_get_max_concurrent(data, check, FIRSTSOCKET)) {
        infof(data, "MAX_CONCURRENT_STREAMS reac...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_is_alive`

```
      Curl_attach_connection(data, conn);
      dead = !Curl_conn_is_alive(data, conn, &input_pending);
      if(input_pending) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_is_connected`

```

    if(!Curl_conn_is_connected(check, FIRSTSOCKET)) {
      foundPendingCandidate = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conn_setup`

```
  if(!conn->bits.reuse)
    result = Curl_conn_setup(data, conn, FIRSTSOCKET, conn->dns_entry,
                             CURL_CF_SSL_DEFAULT);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_add_conn`

```
      Curl_attach_connection(data, conn);
      result = Curl_conncache_add_conn(data);
      if(result)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_disconnect`

```

  Curl_conncache_disconnect(data, conn, aborted);
}
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_extract_bundle`

```
        /* The bundle is full. Extract the oldest connection. */
        conn_candidate = Curl_conncache_extract_bundle(data, bundle);
        CONNCAC...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_extract_oldest`

```
      /* The cache is full. Let's see if we can kill a connection. */
      conn_candidate = Curl_conncache_extract_oldest(data);
      if(conn_candid...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_find_bundle`

```
     Locks the connection cache, beware of early returns! */
  bundle = Curl_conncache_find_bundle(data, needle, data->state.conn_cache);
  if(!bundle...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_foreach`

```
 *
 * When this is called as a Curl_conncache_foreach() callback, the connection
 * cache lock is held!
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_remove_conn`

```
            conn->connection_id);
      Curl_conncache_remove_conn(data, conn, FALSE);
      return TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_conncache_size`

```
       (max_total_connections > 0) &&
       (Curl_conncache_size(data) >= max_total_connections)) {
      struct connectdata *conn_candidate;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_connect`

```

CURLcode Curl_connect(struct Curl_easy *data,
                      bool *asyncp,
```

[↑ Back to docs](url_c_docs.md)

### `Curl_data_prio_node`

```
{
  struct Curl_data_prio_node **pnext = &parent->set.priority.children;
  struct Curl_data_prio_node *pnode = parent->set.priority.children;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_data_priority_add_child`

```

CURLcode Curl_data_priority_add_child(struct Curl_easy *parent,
                                      struct Curl_easy *child,
```

[↑ Back to docs](url_c_docs.md)

### `Curl_data_priority_clear_state`

```

void Curl_data_priority_clear_state(struct Curl_easy *data)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_detach_connection`

```
     the case for example with CONNECT_ONLY + recv/send (test 556) */
  Curl_detach_connection(data);
  if(!data->state.internal) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_disconnect`

```
 */
void Curl_disconnect(struct Curl_easy *data,
                     struct connectdata *conn, bool aborted)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_dns_entry`

```
{
  struct Curl_dns_entry *hostaddr = NULL;
  bool longpath = FALSE;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_dyn_free`

```
  up_free(data);
  Curl_dyn_free(&data->state.headerb);
  Curl_flush_cookies(data, TRUE);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_dyn_init`

```
  if(!result) {
    Curl_dyn_init(&data->state.headerb, CURL_MAX_HTTP_HEADER);
    Curl_initinfo(data);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_easy`

```
#ifdef USE_NGHTTP2
static void data_priority_cleanup(struct Curl_easy *data);
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_expire_clear`

```

  Curl_expire_clear(data); /* shut off timers */

```

[↑ Back to docs](url_c_docs.md)

### `Curl_flush_cookies`

```
  Curl_dyn_free(&data->state.headerb);
  Curl_flush_cookies(data, TRUE);
#ifndef CURL_DISABLE_ALTSVC
```

[↑ Back to docs](url_c_docs.md)

### `Curl_free_idnconverted_hostname`

```

  Curl_free_idnconverted_hostname(&conn->host);
  Curl_free_idnconverted_hostname(&conn->conn_to_host);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_freeset`

```

void Curl_freeset(struct Curl_easy *data)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_get_scheme_handler`

```

const struct Curl_handler *Curl_get_scheme_handler(const char *scheme)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_getn_scheme_handler`

```
{
  return Curl_getn_scheme_handler(scheme, strlen(scheme));
}
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler`

```
*
* 'h'  [in]  - struct Curl_handler pointer.
*
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_dict`

```
#ifndef CURL_DISABLE_DICT
    &Curl_handler_dict,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_file`

```
#ifndef CURL_DISABLE_FILE
    &Curl_handler_file,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_ftp`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_FTP)
    &Curl_handler_ftps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_ftps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_FTP)
    &Curl_handler_ftps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_gopher`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_GOPHER)
    &Curl_handler_gophers,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_gophers`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_GOPHER)
    &Curl_handler_gophers,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_http`

```
#ifndef CURL_DISABLE_HTTP
    &Curl_handler_http,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_https`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_HTTP)
    &Curl_handler_https,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_imap`

```
#ifndef CURL_DISABLE_IMAP
    &Curl_handler_imap,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_imaps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_IMAP)
    &Curl_handler_imaps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_ldap`

```
   (!defined(USE_OPENLDAP) && defined(HAVE_LDAP_SSL)))
    &Curl_handler_ldaps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_ldaps`

```
   (!defined(USE_OPENLDAP) && defined(HAVE_LDAP_SSL)))
    &Curl_handler_ldaps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_mqtt`

```
#ifndef CURL_DISABLE_MQTT
    &Curl_handler_mqtt,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_pop3`

```
#ifndef CURL_DISABLE_POP3
    &Curl_handler_pop3,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_pop3s`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_POP3)
    &Curl_handler_pop3s,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmp`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmpe,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmpe`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmpe,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmps`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmpt`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmpt,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmpte`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmpte,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtmpts`

```
#ifdef USE_LIBRTMP
    &Curl_handler_rtmpts,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_rtsp`

```
#ifndef CURL_DISABLE_RTSP
    &Curl_handler_rtsp,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_scp`

```
#if defined(USE_SSH) && !defined(USE_WOLFSSH)
    &Curl_handler_scp,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_sftp`

```
#if defined(USE_SSH)
    &Curl_handler_sftp,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_smb`

```
  (SIZEOF_CURL_OFF_T > 4)
    &Curl_handler_smb,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_smbs`

```
  defined(USE_CURL_NTLM_CORE) && (SIZEOF_CURL_OFF_T > 4)
    &Curl_handler_smbs,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_smtp`

```
#ifndef CURL_DISABLE_SMTP
    &Curl_handler_smtp,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_smtps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_SMTP)
    &Curl_handler_smtps,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_telnet`

```
#ifndef CURL_DISABLE_TELNET
    &Curl_handler_telnet,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_tftp`

```
#ifndef CURL_DISABLE_TFTP
    &Curl_handler_tftp,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_ws`

```
  defined(USE_SSL) && !defined(CURL_DISABLE_HTTP)
    &Curl_handler_wss,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_handler_wss`

```
  defined(USE_SSL) && !defined(CURL_DISABLE_HTTP)
    &Curl_handler_wss,
#else
```

[↑ Back to docs](url_c_docs.md)

### `Curl_headers_cleanup`

```
  Curl_freeset(data);
  Curl_headers_cleanup(data);
  free(data);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_headers_init`

```
  if(!result)
    result = Curl_headers_init(data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_hsts`

```
#ifndef CURL_DISABLE_HSTS
  Curl_hsts_save(data, data->hsts, data->set.str[STRING_HSTS]);
  if(!data->share || !data->share->hsts)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_hsts_cleanup`

```
  if(!data->share || !data->share->hsts)
    Curl_hsts_cleanup(&data->hsts);
  curl_slist_free_all(data->state.hstslist); /* clean up list */
```

[↑ Back to docs](url_c_docs.md)

### `Curl_hsts_save`

```
#ifndef CURL_DISABLE_HSTS
  Curl_hsts_save(data, data->hsts, data->set.str[STRING_HSTS]);
  if(!data->share || !data->share->hsts)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_http_auth_cleanup_digest`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_http_auth_cleanup_negotiate`

```
  /* Cleanup NEGOTIATE connection-related data */
  Curl_http_auth_cleanup_negotiate(conn);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_http_auth_cleanup_ntlm`

```
  /* Cleanup NTLM connection-related data */
  Curl_http_auth_cleanup_ntlm(conn);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_idnconvert_hostname`

```
   *************************************************************/
  result = Curl_idnconvert_hostname(&conn->host);
  if(result)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_if_nametoindex`

```
#elif defined(_WIN32)
    else if(Curl_if_nametoindex) {
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_init_do`

```
    /* since we skip do_init() */
    Curl_init_do(data, conn);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_init_userdefined`

```
 */
CURLcode Curl_init_userdefined(struct Curl_easy *data)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_initinfo`

```
    Curl_dyn_init(&data->state.headerb, CURL_MAX_HTTP_HEADER);
    Curl_initinfo(data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_is_absolute_url`

```
  if(data->set.str[STRING_DEFAULT_PROTOCOL] &&
     !Curl_is_absolute_url(data->state.url, NULL, 0, TRUE)) {
    char *url = aprintf("%s://%s", data->...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_llist_element`

```
  struct connectbundle *bundle;
  struct Curl_llist_element *curr;

```

[↑ Back to docs](url_c_docs.md)

### `Curl_llist_init`

```
  /* Initialize the easy handle list */
  Curl_llist_init(&conn->easyq, NULL);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_memdup0`

```
  /* Clone the user portion buffer, which can be zero length */
  ubuf = Curl_memdup0(login, ulen);
  if(!ubuf)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_mime_cleanpart`

```

  Curl_mime_cleanpart(&data->set.mimepost);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_mime_initpart`

```

  Curl_mime_initpart(&set->mimepost);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_multi_max_concurrent_streams`

```
      if(CONN_INUSE(check) >=
              Curl_multi_max_concurrent_streams(data->multi)) {
        infof(data, "client side MAX_CONCURRENT_STREAMS ...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_multi_max_host_connections`

```
  bool waitpipe = FALSE;
  size_t max_host_connections = Curl_multi_max_host_connections(data->multi);
  size_t max_total_connections = Curl_multi_max...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_multi_max_total_connections`

```
  size_t max_host_connections = Curl_multi_max_host_connections(data->multi);
  size_t max_total_connections = Curl_multi_max_total_connections(data->...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_multiplex_wanted`

```

    if(Curl_multiplex_wanted(handle->multi) &&
       (handle->state.httpwant >= CURL_HTTP_VERSION_2))
```

[↑ Back to docs](url_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define zonefrom_url(a,b,c) Curl_nop_stmt
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_now`

```
    bool dead;
    struct curltime now = Curl_now();
    if(conn_maxage(data, conn, now)) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_open`

```
/**
 * Curl_open()
 *
```

[↑ Back to docs](url_c_docs.md)

### `Curl_parse_login_details`

```
/*
 * Curl_parse_login_details()
 *
```

[↑ Back to docs](url_c_docs.md)

### `Curl_parsenetrc`

```

    ret = Curl_parsenetrc(conn->host.name,
                          userp, passwdp,
```

[↑ Back to docs](url_c_docs.md)

### `Curl_persistconninfo`

```
    DEBUGASSERT(conn->handler->connect_it);
    Curl_persistconninfo(data, conn, NULL);
    result = conn->handler->connect_it(data, &done);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
    Curl_pgrsSetUploadCounter(data, 0);
    Curl_pgrsSetDownloadCounter(data, 0);
  }
```

[↑ Back to docs](url_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
    Curl_speedinit(data);
    Curl_pgrsSetUploadCounter(data, 0);
    Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_pgrsTime`

```

  Curl_pgrsTime(data, TIMER_NAMELOOKUP);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_raw_tolower`

```
      c <<= 5;
      c += (unsigned int)Curl_raw_tolower(*s);
      s++;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_req_free`

```
  /* freed here just in case DONE was not called */
  Curl_req_free(&data->req, data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_req_hard_reset`

```
  /* Set the request to virgin state based on transfer settings */
  Curl_req_hard_reset(&data->req, data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_req_init`

```

  Curl_req_init(&data->req);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_req_start`

```

  result = Curl_req_start(&data->req, data);
  if(!result) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolv_timeout`

```

  rc = Curl_resolv_timeout(data, conn->hostname_resolve,
                           conn->primary.remote_port, &hostaddr, timeout_ms);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolv_unlock`

```
  if(conn->dns_entry) {
    Curl_resolv_unlock(data, conn->dns_entry);
    conn->dns_entry = NULL;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolver_asynch`

```
    if(!canmultiplex) {
      if(Curl_resolver_asynch() &&
         /* remote_ip[0] is NUL only if the resolving of the name has not
```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolver_cancel`

```
  /* this destroys the channel and we cannot use it anymore after this */
  Curl_resolver_cancel(data);
  Curl_resolver_cleanup(data->state.async.reso...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolver_cleanup`

```
  Curl_resolver_cancel(data);
  Curl_resolver_cleanup(data->state.async.resolver);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_resolver_init`

```

  result = Curl_resolver_init(data, &data->state.async.resolver);
  if(result) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_safecmp`

```
{
  return (Curl_safecmp(one->proto.sshc.rsa, two->proto.sshc.rsa) &&
          Curl_safecmp(one->proto.sshc.rsa_pub, two->proto.sshc.rsa_pub));
```

[↑ Back to docs](url_c_docs.md)

### `Curl_safefree`

```
  for(i = (enum dupstring)0; i < STRING_LAST; i++) {
    Curl_safefree(data->set.str[i]);
  }
```

[↑ Back to docs](url_c_docs.md)

### `Curl_setstropt`

```
#if defined(CURL_CA_BUNDLE)
    result = Curl_setstropt(&set->str[STRING_SSL_CAFILE], CURL_CA_BUNDLE);
    if(result)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_setup_conn`

```
 * @param async is set TRUE when an async DNS resolution is pending
 * @see Curl_setup_conn()
 *
```

[↑ Back to docs](url_c_docs.md)

### `Curl_share_lock`

```
  if(data->share) {
    Curl_share_lock(data, CURL_LOCK_DATA_SHARE, CURL_LOCK_ACCESS_SINGLE);
    data->share->dirty--;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_share_unlock`

```
    data->share->dirty--;
    Curl_share_unlock(data, CURL_LOCK_DATA_SHARE);
  }
```

[↑ Back to docs](url_c_docs.md)

### `Curl_speedinit`

```
  if(!result) {
    Curl_speedinit(data);
    Curl_pgrsSetUploadCounter(data, 0);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_backend`

```
   */
  if(Curl_ssl_backend() != CURLSSLBACKEND_SCHANNEL &&
     Curl_ssl_backend() != CURLSSLBACKEND_SECURETRANSPORT) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_close_all`

```
  /* Close down all open SSL info and sessions */
  Curl_ssl_close_all(data);
  Curl_safefree(data->state.first_host);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_conn_config_cleanup`

```
  Curl_safefree(conn->localdev);
  Curl_ssl_conn_config_cleanup(conn);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_conn_config_init`

```
       */
      result = Curl_ssl_conn_config_init(data, conn);
      if(result) {
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_conn_config_match`

```
        /* match SSL config to proxy */
        if(!Curl_ssl_conn_config_match(data, check, TRUE)) {
          DEBUGF(infof(data,
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_easy_config_complete`

```
  /* Complete the easy's SSL configuration for connection cache matching */
  result = Curl_ssl_easy_config_complete(data);
  if(result)
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_easy_config_init`

```

  Curl_ssl_easy_config_init(data);
#ifndef CURL_DISABLE_DOH
```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_free_certinfo`

```
  Curl_safefree(data->state.scratch);
  Curl_ssl_free_certinfo(data);

```

[↑ Back to docs](url_c_docs.md)

### `Curl_ssl_supports`

```
#ifdef USE_SSL
  if(!Curl_ssl_supports(data, SSLSUPP_HTTPS_PROXY))
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_strerror`

```
        infof(data, "Invalid zoneid: %s; %s", zoneid,
              Curl_strerror(errno, buffer, sizeof(buffer)));
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Curl_strntoupper`

```
    /* There was no lowercase variable, try the uppercase version: */
    Curl_strntoupper(proxy_env, proxy_env, sizeof(proxy_env));
    proxy = curl_...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_timediff`

```

  idletime = Curl_timediff(now, conn->lastused);
  idletime /= 1000; /* integer seconds is fine */
```

[↑ Back to docs](url_c_docs.md)

### `Curl_timeleft`

```
  struct hostname *host;
  timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
  int rc;
```

[↑ Back to docs](url_c_docs.md)

### `Curl_timestrcmp`

```
     so do not use it here! */
  if(Curl_timestrcmp(data->user, needle->user) ||
     Curl_timestrcmp(data->passwd, needle->passwd))
```

[↑ Back to docs](url_c_docs.md)

### `Curl_uc_to_curlcode`

```

CURLcode Curl_uc_to_curlcode(CURLUcode uc)
{
```

[↑ Back to docs](url_c_docs.md)

### `Curl_unix2addr`

```

  hostaddr->addr = Curl_unix2addr(unix_path, &longpath,
                                  conn->bits.abstract_unix_socket);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_urldecode`

```
      char *decoded;
      result = Curl_urldecode(data->state.up.password, 0, &decoded, NULL,
                              conn->handler->flags&PROT...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_verboseconnect`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
void Curl_verboseconnect(struct Curl_easy *data,
                         struct connectdata *conn, int sockindex...
```

[↑ Back to docs](url_c_docs.md)

### `Curl_wildcard_dtor`

```
  /* destruct wildcard structures if it is needed */
  Curl_wildcard_dtor(&data->wildcard);
  Curl_freeset(data);
```

[↑ Back to docs](url_c_docs.md)

### `Curl_xfer_setup_nop`

```
      }
      Curl_xfer_setup_nop(data);
    }
```

[↑ Back to docs](url_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(h);
  DEBUGASSERT(h->family);
```

[↑ Back to docs](url_c_docs.md)

### `DEBUGBUILD`

```
     ((conn->handler->protocol == CURLPROTO_HTTPS) ||
#ifdef DEBUGBUILD
      /* allow debug builds to circumvent the HTTPS restriction */
```

[↑ Back to docs](url_c_docs.md)

### `DEBUGF`

```
    /* this is a very serious error */
    DEBUGF(fprintf(stderr, "Error: calloc of Curl_easy failed\n"));
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](url_c_docs.md)

### `DEFAULT_CONNCACHE_SIZE`

```
  set->upkeep_interval_ms = CURL_UPKEEP_INTERVAL_DEFAULT;
  set->maxconnects = DEFAULT_CONNCACHE_SIZE; /* for easy handles */
  set->maxage_conn = 118...
```

[↑ Back to docs](url_c_docs.md)

### `DNS`

```
  /* Unix domain sockets are local. The host gets ignored, just use the
   * specified domain socket address. Do not cache "DNS entries". There is
   ...
```

[↑ Back to docs](url_c_docs.md)

### `DONE`

```

  /* freed here just in case DONE was not called */
  Curl_req_free(&data->req, data);
```

[↑ Back to docs](url_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](url_c_docs.md)

### `Default`

```

  set->method = HTTPREQ_GET; /* Default HTTP request */
#ifndef CURL_DISABLE_RTSP
```

[↑ Back to docs](url_c_docs.md)

### `Detach`

```

  /* Detach connection if any is left. This should not be normal, but can be
     the case for example with CONNECT_ONLY + recv/send (test 556) */
```

[↑ Back to docs](url_c_docs.md)

### `Detect`

```
/****************************************************************
* Detect what (if any) proxy to use. Remember that this selects a host
* name and is...
```

[↑ Back to docs](url_c_docs.md)

### `Disconnects`

```
/*
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
```

[↑ Back to docs](url_c_docs.md)

### `DoH`

```
        if(data->set.dohfor)
          infof(data, "Allowing DoH to override max connection limit");
        else
```

[↑ Back to docs](url_c_docs.md)


## E

### `EPRT`

```
  set->ftp_use_epsv = TRUE;   /* FTP defaults to EPSV operations */
  set->ftp_use_eprt = TRUE;   /* FTP defaults to EPRT operations */
  set->ftp_use...
```

[↑ Back to docs](url_c_docs.md)

### `EPSV`

```
#ifndef CURL_DISABLE_FTP
  set->ftp_use_epsv = TRUE;   /* FTP defaults to EPSV operations */
  set->ftp_use_eprt = TRUE;   /* FTP defaults to EPRT ope...
```

[↑ Back to docs](url_c_docs.md)

### `Error`

```
    /* this is a very serious error */
    DEBUGF(fprintf(stderr, "Error: calloc of Curl_easy failed\n"));
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](url_c_docs.md)

### `Especially`

```
       looking so that we can reuse NTLM connections if
       possible. (Especially we must not reuse the same connection if
       partway through a...
```

[↑ Back to docs](url_c_docs.md)

### `Everything`

```

  /* Everything general done, inform filters that they need
   * to prepare for a data transfer.
```

[↑ Back to docs](url_c_docs.md)

### `Extract`

```
/*
 * Extract the user and password from the authentication string
 */
```

[↑ Back to docs](url_c_docs.md)


## F

### `FALSE`

```
    Curl_safefree(data->state.referer);
    data->state.referer_alloc = FALSE;
  }
```

[↑ Back to docs](url_c_docs.md)

### `FIRSTSOCKET`

```

    if(!Curl_conn_is_connected(check, FIRSTSOCKET)) {
      foundPendingCandidate = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `FTP`

```
#endif
#ifndef CURL_DISABLE_FTP
  set->ftp_use_epsv = TRUE;   /* FTP defaults to EPSV operations */
```

[↑ Back to docs](url_c_docs.md)

### `FTPFILE_MULTICWD`

```
  set->ftp_use_pret = FALSE;  /* mainly useful for drftpd servers */
  set->ftp_filemethod = FTPFILE_MULTICWD;
  set->ftp_skip_ip = TRUE;    /* skip P...
```

[↑ Back to docs](url_c_docs.md)

### `Failed`

```
  else if(rc == CURLRESOLV_TIMEDOUT) {
    failf(data, "Failed to resolve host '%s' with timeout after %"
          CURL_FORMAT_TIMEDIFF_T " ms", conn...
```

[↑ Back to docs](url_c_docs.md)

### `Figure`

```
/*************************************************************
 * Figure out the remote port number and fix it in the URL
 *
```

[↑ Back to docs](url_c_docs.md)

### `Finding`

```

  /* Finding a connection for reuse in the cache matches, among other
   * things on the "remote-relevant" hostname. This is not necessarily
```

[↑ Back to docs](url_c_docs.md)

### `First`

```

  /* First, split up the current URL in parts so that we can use the
     parts for checking against the already present connections. In order
```

[↑ Back to docs](url_c_docs.md)

### `For`

```
      if(input_pending) {
        /* For reuse, we want a "clean" connection state. The includes
         * that we expect - in general - no waiting i...
```

[↑ Back to docs](url_c_docs.md)

### `Found`

```
  }
  infof(data, "Found bundle for host: %p [%s]",
        (void *)bundle, (bundle->multiuse == BUNDLE_MULTIPLEX ?
```

[↑ Back to docs](url_c_docs.md)

### `Free`

```
{
  /* Free all dynamic strings stored in the data->set substructure. */
  enum dupstring i;
```

[↑ Back to docs](url_c_docs.md)


## G

### `GSS`

```
  set->proxyauth = CURLAUTH_BASIC; /* defaults to basic */
  /* SOCKS5 proxy auth defaults to username/password + GSS-API */
  set->socks5auth = CURLA...
```

[↑ Back to docs](url_c_docs.md)

### `Get`

```
    struct connectdata *check = curr->ptr;
    /* Get next node now. We might remove a dead `check` connection which
     * would invalidate `curr` as...
```

[↑ Back to docs](url_c_docs.md)

### `Given`

```
/*
 * Given one filled in connection struct (named needle), this function should
 * detect if there already is one that has all the significant detail...
```

[↑ Back to docs](url_c_docs.md)

### `Guess`

```
  /* When parsing the proxy, allowing non-supported schemes since we have
     these made up ones for proxies. Guess scheme for URLs without it. */
  ...
```

[↑ Back to docs](url_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
  /*
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_IF_NAMETOINDEX`

```
      conn->scope_id = (unsigned int)scope;
#if defined(HAVE_IF_NAMETOINDEX)
    else {
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_IPHLPAPI_H`

```
#endif
#ifdef HAVE_IPHLPAPI_H
#include <Iphlpapi.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_LDAP_SSL`

```
  ((defined(USE_OPENLDAP) && defined(USE_SSL)) || \
   (!defined(USE_OPENLDAP) && defined(HAVE_LDAP_SSL)))
    &Curl_handler_ldaps,
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_SOCKET`

```

#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_SYS_PARAM_H`

```
#endif
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](url_c_docs.md)

### `HAVE_SYS_UN_H`

```

#ifdef HAVE_SYS_UN_H
#include <sys/un.h>
```

[↑ Back to docs](url_c_docs.md)

### `HEAD`

```
  if(!result) {
    Curl_dyn_init(&data->state.headerb, CURL_MAX_HTTP_HEADER);
    Curl_initinfo(data);
```

[↑ Back to docs](url_c_docs.md)

### `HOST`

```
    infof(data, "Connected to %s (%s) port %u",
          CURL_CONN_HOST_DISPNAME(conn), conn->primary.remote_ip,
          conn->primary.remote_port)...
```

[↑ Back to docs](url_c_docs.md)

### `HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  Curl_hsts_save(data, data->hsts, data->set.str[STRING_HSTS]);
```

[↑ Back to docs](url_c_docs.md)

### `HTTP`

```

#ifdef USE_NGHTTP2
static void data_priority_cleanup(struct Curl_easy *data);
```

[↑ Back to docs](url_c_docs.md)

### `HTTPREQ_GET`

```

  set->method = HTTPREQ_GET; /* Default HTTP request */
#ifndef CURL_DISABLE_RTSP
```

[↑ Back to docs](url_c_docs.md)

### `HTTPREQ_HEAD`

```
    /* in HTTP lingo, no body means using the HEAD request... */
    data->state.httpreq = HTTPREQ_HEAD;

```

[↑ Back to docs](url_c_docs.md)

### `HTTPS`

```
  set->allowed_protocols = (curl_prot_t) CURLPROTO_ALL;
  set->redir_protocols = CURLPROTO_HTTP | CURLPROTO_HTTPS | CURLPROTO_FTP |
                  ...
```

[↑ Back to docs](url_c_docs.md)

### `HTTPS_PROXY`

```

      if(IS_HTTPS_PROXY(needle->http_proxy.proxytype)) {
        /* https proxies come in different types, http/1.1, h2, ... */
```

[↑ Back to docs](url_c_docs.md)

### `HTTP_PROXY`

```
  /*
   * We do not try the uppercase version of HTTP_PROXY because of
   * security reasons:
```

[↑ Back to docs](url_c_docs.md)

### `However`

```
  else {
    /* We have decided that we want a new connection. However, we may not
       be able to do that if we have reached the limit of how many
```

[↑ Back to docs](url_c_docs.md)


## I

### `IDN`

```
  /*************************************************************
   * IDN-convert the hostnames
   ***************************************************...
```

[↑ Back to docs](url_c_docs.md)

### `IPv6`

```
/*
 * If the URL was set with an IPv6 numerical address with a zone id part, set
 * the scope_id based on that!
```

[↑ Back to docs](url_c_docs.md)

### `ISALPHA`

```
      /* Allow unreserved characters as defined in RFC 3986 */
      while(*ptr && (ISALPHA(*ptr) || ISXDIGIT(*ptr) || (*ptr == '-') ||
              ...
```

[↑ Back to docs](url_c_docs.md)

### `ISXDIGIT`

```
    char *ptr = ++hostptr; /* advance beyond the initial bracket */
    while(*ptr && (ISXDIGIT(*ptr) || (*ptr == ':') || (*ptr == '.')))
      ptr++;
```

[↑ Back to docs](url_c_docs.md)

### `IS_HTTPS_PROXY`

```

      if(IS_HTTPS_PROXY(needle->http_proxy.proxytype)) {
        /* https proxies come in different types, http/1.1, h2, ... */
```

[↑ Back to docs](url_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](url_c_docs.md)

### `Initialize`

```
/*
 * Initialize the UserDefined fields within a Curl_easy.
 * This may be safely called on a new or existing Curl_easy.
```

[↑ Back to docs](url_c_docs.md)

### `Input`

```
        /* For reuse, we want a "clean" connection state. The includes
         * that we expect - in general - no waiting input data. Input
         ...
```

[↑ Back to docs](url_c_docs.md)

### `Instead`

```
         same it would take a lot of processing to make it really accurate.
         Instead, this matching will assume that reuses of bound connectio...
```

[↑ Back to docs](url_c_docs.md)

### `Invalid`

```
        char buffer[STRERROR_LEN];
        infof(data, "Invalid zoneid: %s; %s", zoneid,
              Curl_strerror(errno, buffer, sizeof(buffer)));
```

[↑ Back to docs](url_c_docs.md)

### `Iphlpapi`

```
#ifdef HAVE_IPHLPAPI_H
#include <Iphlpapi.h>
#endif
```

[↑ Back to docs](url_c_docs.md)

### `IsMultiplexingPossible`

```
/*
 * IsMultiplexingPossible()
 *
```

[↑ Back to docs](url_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](url_c_docs.md)


## L

### `Let`

```

    /* We have found a connection. Let's stop searching. */
    chosen = check;
```

[↑ Back to docs](url_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](url_c_docs.md)

### `Location`

```
      /* set bits.netrc TRUE to remember that we got the name from a .netrc
         file, so that it is safe to use even if we followed a Location: t...
```

[↑ Back to docs](url_c_docs.md)

### `Locks`

```
  /* Look up the bundle with all the connections to this particular host.
     Locks the connection cache, beware of early returns! */
  bundle = Curl...
```

[↑ Back to docs](url_c_docs.md)

### `Long`

```
    if(longpath)
      /* Long paths are not supported for now */
      failf(data, "Unix socket path too long: '%s'", unix_path);
```

[↑ Back to docs](url_c_docs.md)

### `Look`

```

  /* Look up the bundle with all the connections to this particular host.
     Locks the connection cache, beware of early returns! */
```

[↑ Back to docs](url_c_docs.md)

### `Lynx`

```
  /* If proxy was not specified, we check for default proxy environment
   * variables, to enable i.e Lynx compliance:
   *
```

[↑ Back to docs](url_c_docs.md)


## M

### `MAX_CONCURRENT_STREAMS`

```
              Curl_multi_max_concurrent_streams(data->multi)) {
        infof(data, "client side MAX_CONCURRENT_STREAMS reached"
              ", skip...
```

[↑ Back to docs](url_c_docs.md)

### `MAX_URL_LEN`

```
/* Reject URLs exceeding this length */
#define MAX_URL_LEN 0xffff

```

[↑ Back to docs](url_c_docs.md)

### `MUST`

```
 *
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
```

[↑ Back to docs](url_c_docs.md)

### `Make`

```
 * the DO function before the protocol-specific DO functions are invoked) for
 * a transfer, sometimes multiple times on the same Curl_easy. Make sure...
```

[↑ Back to docs](url_c_docs.md)

### `May`

```

    p = conn->handler;              /* May have changed. */
  }
```

[↑ Back to docs](url_c_docs.md)

### `Multiplexed`

```
      /* When not multiplexed, we have a match here! */
      infof(data, "Multiplexed connection found");
    }
```

[↑ Back to docs](url_c_docs.md)


## N

### `NEC`

```
  /* Detach connection if any is left. This should not be normal, but can be
     the case for example with CONNECT_ONLY + recv/send (test 556) */
  C...
```

[↑ Back to docs](url_c_docs.md)

### `NEGOTIATE`

```

  /* Cleanup NEGOTIATE connection-related data */
  Curl_http_auth_cleanup_negotiate(conn);
```

[↑ Back to docs](url_c_docs.md)

### `NOT`

```
 *
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
```

[↑ Back to docs](url_c_docs.md)

### `NO_PROXY`

```
    if(!no_proxy) {
      p = "NO_PROXY";
      no_proxy = curl_getenv(p);
```

[↑ Back to docs](url_c_docs.md)

### `NTLM`

```

  /* Cleanup NTLM connection-related data */
  Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](url_c_docs.md)

### `NTLMSTATE_NONE`

```
           that can be reused and "upgraded" to NTLM */
        if(check->http_ntlm_state == NTLMSTATE_NONE)
          chosen = check;
```

[↑ Back to docs](url_c_docs.md)

### `NUL`

```
  }
  data->state.referer = NULL;
  if(data->state.url_alloc) {
```

[↑ Back to docs](url_c_docs.md)

### `NULL`

```
  }
  data->state.referer = NULL;
  if(data->state.url_alloc) {
```

[↑ Back to docs](url_c_docs.md)

### `Needs`

```
  /*************************************************************
   * Setup internals depending on protocol. Needs to be done after
   * we figured ou...
```

[↑ Back to docs](url_c_docs.md)

### `None`

```
    if(data->set.proxyport)
      /* None given in the proxy string, then get the default one if it is
         given */
```

[↑ Back to docs](url_c_docs.md)

### `Note`

```
/*
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
```

[↑ Back to docs](url_c_docs.md)

### `Notify`

```
         * that we expect - in general - no waiting input data. Input
         * waiting might be a TLS Notify Close, for example. We reject
         ...
```

[↑ Back to docs](url_c_docs.md)


## O

### `OPTIONAL`

```
 *                     holding the password will be stored upon completion.
 * optionsp [in/out] - OPTIONAL address where a pointer to newly allocated...
```

[↑ Back to docs](url_c_docs.md)

### `Override`

```
  if(data->set.scope_id)
    /* Override any scope that was set above.  */
    conn->scope_id = data->set.scope_id;
```

[↑ Back to docs](url_c_docs.md)


## P

### `PASV`

```
  set->ftp_filemethod = FTPFILE_MULTICWD;
  set->ftp_skip_ip = TRUE;    /* skip PASV IP by default */
#endif
```

[↑ Back to docs](url_c_docs.md)

### `PGRS_HIDE`

```

    data->progress.flags |= PGRS_HIDE;
    data->state.current_speed = -1; /* init to negative == impossible */
```

[↑ Back to docs](url_c_docs.md)

### `PING`

```
         * For protocols where data from other end may arrive at
         * any time (HTTP/2 PING for example), the protocol handler needs
         * ...
```

[↑ Back to docs](url_c_docs.md)

### `PORT`

```
  if(Curl_ssl_backend() != CURLSSLBACKEND_SCHANNEL &&
     Curl_ssl_backend() != CURLSSLBACKEND_SECURETRANSPORT) {
#if defined(CURL_CA_BUNDLE)
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_ALPN`

```

    if(conn->handler->flags & PROTOPT_ALPN) {
      /* The protocol wants it, so set the bits if enabled in the easy handle
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_CREDSPERREQUEST`

```

    if(!(needle->handler->flags & PROTOPT_CREDSPERREQUEST)) {
      /* This protocol requires credentials per connection,
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_NEEDSPWD`

```
  /* If our protocol needs a password and we have none, use the defaults */
  if((conn->handler->flags & PROTOPT_NEEDSPWD) && !data->state.aptr.user)
...
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_NONETWORK`

```

  if(proxy && (!*proxy || (conn->handler->flags & PROTOPT_NONETWORK))) {
    free(proxy);  /* Do not bother with an empty proxy string or if the
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_PROXY_AS_HTTP`

```
      if(!(conn->handler->protocol & PROTO_FAMILY_HTTP)) {
        if((conn->handler->flags & PROTOPT_PROXY_AS_HTTP) &&
           !conn->bits.tunnel_...
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_SSL`

```

    if((needle->handler->flags&PROTOPT_SSL) !=
       (check->handler->flags&PROTOPT_SSL))
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_USERPWDCTRL`

```
      result = Curl_urldecode(data->state.up.password, 0, &decoded, NULL,
                              conn->handler->flags&PROTOPT_USERPWDCTRL ?
   ...
```

[↑ Back to docs](url_c_docs.md)

### `PROTOPT_WILDCARD`

```
    if(data->state.wildcardmatch &&
       !(conn->handler->flags & PROTOPT_WILDCARD))
      data->state.wildcardmatch = FALSE;
```

[↑ Back to docs](url_c_docs.md)

### `PROTO_FAMILY_FTP`

```
#ifndef CURL_DISABLE_FTP
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_FTP) {
      /* Also match ACCOUNT, ALTERNATIVE-TO-USER, USE_...
```

[↑ Back to docs](url_c_docs.md)

### `PROTO_FAMILY_HTTP`

```
  /* If an HTTP protocol and multiplexing is enabled */
  if((conn->handler->protocol & PROTO_FAMILY_HTTP) &&
     (!conn->bits.protoconnstart || !con...
```

[↑ Back to docs](url_c_docs.md)

### `PROTO_FAMILY_SSH`

```
#ifdef USE_SSH
    else if(get_protocol_family(needle->handler) & PROTO_FAMILY_SSH) {
      if(!ssh_config_matches(needle, check))
```

[↑ Back to docs](url_c_docs.md)

### `PROT_CLEAR`

```
#ifdef HAVE_GSSAPI
  conn->data_prot = PROT_CLEAR;
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Parameters`

```
*
* Parameters:
*
```

[↑ Back to docs](url_c_docs.md)

### `Parse`

```
/*
 * Parse URL and fill in the relevant members of the connection struct.
 */
```

[↑ Back to docs](url_c_docs.md)

### `Parses`

```
/*
 * Parses a "host:port" string to connect to.
 * The hostname and the port may be empty; in this case, NULL is returned for
```

[↑ Back to docs](url_c_docs.md)

### `Perform`

```
    else {
      /* Perform setup complement if some. */
      conn->handler = conn->given = p;
```

[↑ Back to docs](url_c_docs.md)

### `Please`

```
      if(strncmp("%25", ptr, 3))
        infof(data, "Please URL encode %% as %%25, see RFC 6874.");
      ptr++;
```

[↑ Back to docs](url_c_docs.md)

### `Probably`

```
   * all_proxy=http://some.server.dom:port/
   *   (seems to exist for the CERN www lib. Probably
   *   the first to check for.)
```

[↑ Back to docs](url_c_docs.md)

### `Process`

```
/*
 * Processes all strings in the "connect to" slist, and uses the "connect
 * to host" and "connect to port" of the first string that matches.
```

[↑ Back to docs](url_c_docs.md)

### `Processes`

```
/*
 * Processes all strings in the "connect to" slist, and uses the "connect
 * to host" and "connect to port" of the first string that matches.
```

[↑ Back to docs](url_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](url_c_docs.md)

### `Protocol`

```
  /* Default protocol-independent behavior does not support persistent
     connections, so we set this to force-close. Protocols that support
     th...
```

[↑ Back to docs](url_c_docs.md)

### `Protocols`

```
  /* Default protocol-independent behavior does not support persistent
     connections, so we set this to force-close. Protocols that support
     th...
```

[↑ Back to docs](url_c_docs.md)

### `Proxy`

```
#ifndef CURL_DISABLE_PROXY
  bool wantProxyNTLMhttp = (needle->bits.proxy_user_passwd &&
                            ((data->state.authproxy.want &
```

[↑ Back to docs](url_c_docs.md)


## R

### `READBUFFER_MIN`

```
 */
#if READBUFFER_SIZE < READBUFFER_MIN
# error READBUFFER_SIZE is too small
```

[↑ Back to docs](url_c_docs.md)

### `READBUFFER_SIZE`

```
 */
#if READBUFFER_SIZE < READBUFFER_MIN
# error READBUFFER_SIZE is too small
```

[↑ Back to docs](url_c_docs.md)

### `REJECT_CTRL`

```
                              conn->handler->flags&PROTOPT_USERPWDCTRL ?
                              REJECT_ZERO : REJECT_CTRL);
      if(result)
```

[↑ Back to docs](url_c_docs.md)

### `REJECT_ZERO`

```
                              conn->handler->flags&PROTOPT_USERPWDCTRL ?
                              REJECT_ZERO : REJECT_CTRL);
      if(result)
```

[↑ Back to docs](url_c_docs.md)

### `RFC`

```

  /* detect and extract RFC6874-style IPv6-addresses */
  if(*hostptr == '[') {
```

[↑ Back to docs](url_c_docs.md)

### `RFC6874`

```

  /* detect and extract RFC6874-style IPv6-addresses */
  if(*hostptr == '[') {
```

[↑ Back to docs](url_c_docs.md)

### `RTSP`

```
#endif
#ifndef CURL_DISABLE_RTSP
  Curl_safefree(data->state.aptr.rtsp_transport);
```

[↑ Back to docs](url_c_docs.md)

### `RTSPREQ_OPTIONS`

```
#ifndef CURL_DISABLE_RTSP
  set->rtspreq = RTSPREQ_OPTIONS; /* Default RTSP request */
#endif
```

[↑ Back to docs](url_c_docs.md)

### `Reject`

```

/* Reject URLs exceeding this length */
#define MAX_URL_LEN 0xffff
```

[↑ Back to docs](url_c_docs.md)

### `Remember`

```
/****************************************************************
* Detect what (if any) proxy to use. Remember that this selects a host
* name and is...
```

[↑ Back to docs](url_c_docs.md)

### `Resolve`

```

  /* Resolve target host right on */
  conn->hostname_resolve = strdup(connhost->name);
```

[↑ Back to docs](url_c_docs.md)

### `Return`

```
*
* Returns the family as a single bit protocol identifier.
*/
```

[↑ Back to docs](url_c_docs.md)

### `Returns`

```
*
* Returns the family as a single bit protocol identifier.
*/
```

[↑ Back to docs](url_c_docs.md)


## S

### `SECONDARYSOCKET`

```
{
  if(data->set.verbose && sockindex == SECONDARYSOCKET)
    infof(data, "Connected 2nd connection to %s port %u",
```

[↑ Back to docs](url_c_docs.md)

### `SIGPIPE`

```
 *
 * We ignore SIGPIPE when this is called from curl_easy_cleanup.
 */
```

[↑ Back to docs](url_c_docs.md)

### `SIZEOF_CURL_OFF_T`

```
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
  (SIZEOF_CURL_OFF_T > 4)
    &Curl_handler_smb,
```

[↑ Back to docs](url_c_docs.md)

### `SNI`

```
   * TODO: is this correct in the case of TLS connections that have
   *       used the original hostname in SNI to negotiate? Do we send
   *       r...
```

[↑ Back to docs](url_c_docs.md)

### `SOCKS5`

```
  set->proxyauth = CURLAUTH_BASIC; /* defaults to basic */
  /* SOCKS5 proxy auth defaults to username/password + GSS-API */
  set->socks5auth = CURLA...
```

[↑ Back to docs](url_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](url_c_docs.md)

### `SSL`

```

  /* Close down all open SSL info and sessions */
  Curl_ssl_close_all(data);
```

[↑ Back to docs](url_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
#ifdef USE_SSL
  if(!Curl_ssl_supports(data, SSLSUPP_HTTPS_PROXY))
#endif
```

[↑ Back to docs](url_c_docs.md)

### `STRERROR_LEN`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
        char buffer[STRERROR_LEN];
        infof(data, "Invalid zoneid: %s; %s", zoneid,
```

[↑ Back to docs](url_c_docs.md)

### `STRING_ALTSVC`

```
#ifndef CURL_DISABLE_ALTSVC
  Curl_altsvc_save(data, data->asi, data->set.str[STRING_ALTSVC]);
  Curl_altsvc_cleanup(&data->asi);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_BEARER`

```

  if(data->set.str[STRING_BEARER]) {
    conn->oauth_bearer = strdup(data->set.str[STRING_BEARER]);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_DEFAULT_PROTOCOL`

```

  if(data->set.str[STRING_DEFAULT_PROTOCOL] &&
     !Curl_is_absolute_url(data->state.url, NULL, 0, TRUE)) {
```

[↑ Back to docs](url_c_docs.md)

### `STRING_DEVICE`

```
  /* Store the local bind parameters that will be used for this connection */
  if(data->set.str[STRING_DEVICE]) {
    conn->localdev = strdup(data->s...
```

[↑ Back to docs](url_c_docs.md)

### `STRING_HSTS`

```
#ifndef CURL_DISABLE_HSTS
  Curl_hsts_save(data, data->hsts, data->set.str[STRING_HSTS]);
  if(!data->share || !data->share->hsts)
```

[↑ Back to docs](url_c_docs.md)

### `STRING_LAST`

```

  for(i = (enum dupstring)0; i < STRING_LAST; i++) {
    Curl_safefree(data->set.str[i]);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_NETRC_FILE`

```
                          userp, passwdp,
                          data->set.str[STRING_NETRC_FILE]);
    if(ret > 0) {
```

[↑ Back to docs](url_c_docs.md)

### `STRING_NOPROXY`

```

  if(!data->set.str[STRING_NOPROXY]) {
    const char *p = "no_proxy";
```

[↑ Back to docs](url_c_docs.md)

### `STRING_OPTIONS`

```

  if(data->set.str[STRING_OPTIONS]) {
    free(*optionsp);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_PASSWORD`

```
   */
  if(!data->set.str[STRING_PASSWORD]) {
    uc = curl_url_get(uh, CURLUPART_PASSWORD, &data->state.up.password, 0);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_PRE_PROXY`

```

  if(data->set.str[STRING_PRE_PROXY] && *data->set.str[STRING_PRE_PROXY]) {
    conn->bits.proxy = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `STRING_PROXY`

```
     requested, they may be altered down the road */
  conn->bits.proxy = (data->set.str[STRING_PROXY] &&
                      *data->set.str[STRING_...
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SASL_AUTHZID`

```

  if(data->set.str[STRING_SASL_AUTHZID]) {
    conn->sasl_authzid = strdup(data->set.str[STRING_SASL_AUTHZID]);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SET_RANGE`

```
  s->resume_from = data->set.set_resume_from;
  if(s->resume_from || data->set.str[STRING_SET_RANGE]) {
    if(s->rangestringalloc)
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SSL_CAFILE`

```
#if defined(CURL_CA_BUNDLE)
    result = Curl_setstropt(&set->str[STRING_SSL_CAFILE], CURL_CA_BUNDLE);
    if(result)
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SSL_CAFILE_PROXY`

```
#ifndef CURL_DISABLE_PROXY
    result = Curl_setstropt(&set->str[STRING_SSL_CAFILE_PROXY],
                            CURL_CA_BUNDLE);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SSL_CAPATH`

```
#if defined(CURL_CA_PATH)
    result = Curl_setstropt(&set->str[STRING_SSL_CAPATH], CURL_CA_PATH);
    if(result)
```

[↑ Back to docs](url_c_docs.md)

### `STRING_SSL_CAPATH_PROXY`

```
#ifndef CURL_DISABLE_PROXY
    result = Curl_setstropt(&set->str[STRING_SSL_CAPATH_PROXY], CURL_CA_PATH);
    if(result)
```

[↑ Back to docs](url_c_docs.md)

### `STRING_UNIX_SOCKET_PATH`

```
#ifdef USE_UNIX_SOCKETS
  if(data->set.str[STRING_UNIX_SOCKET_PATH]) {
    conn->unix_domain_socket = strdup(data->set.str[STRING_UNIX_SOCKET_PATH]);
```

[↑ Back to docs](url_c_docs.md)

### `STRING_USERNAME`

```

  if(!data->set.str[STRING_USERNAME]) {
    /* we do not use the URL API's URL decoder option here since it rejects
```

[↑ Back to docs](url_c_docs.md)

### `Same`

```
#ifndef CURL_DISABLE_PROXY
    /* Same for Proxy NTLM authentication */
    if(wantProxyNTLMhttp) {
```

[↑ Back to docs](url_c_docs.md)

### `Schannel`

```
   *
   * If Schannel or SecureTransport is the selected SSL backend then these
   * locations are ignored. We allow setting CA location for schannel ...
```

[↑ Back to docs](url_c_docs.md)

### `SecureTransport`

```
   *
   * If Schannel or SecureTransport is the selected SSL backend then these
   * locations are ignored. We allow setting CA location for schannel ...
```

[↑ Back to docs](url_c_docs.md)

### `See`

```
  if(hostname && hostname[0] == '[') {
    /* This looks like an IPv6 address literal. See if there is an address
       scope. */
```

[↑ Back to docs](url_c_docs.md)

### `Server`

```
      if(data->set.pipewait) {
        infof(data, "Server does not support multiplex yet, wait");
        *waitpipe = TRUE;
```

[↑ Back to docs](url_c_docs.md)

### `Set`

```

  /* Set the default size of the SSL session ID cache */
  set->general_ssl.max_ssl_sessions = 5;
```

[↑ Back to docs](url_c_docs.md)

### `Setup`

```
 *
 * Setup connection internals specific to the requested protocol in the
 * Curl_easy. This is inited and setup before the connection is made but
```

[↑ Back to docs](url_c_docs.md)

### `Since`

```

         This comparison is a bit rough and too strict. Since the input
         parameters can be specified in numerous ways and still end up the
```

[↑ Back to docs](url_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](url_c_docs.md)

### `Some`

```

/* Some parts of the code (e.g. chunked encoding) assume this buffer has at
 * more than just a few bytes to play with. Do not let it become too smal...
```

[↑ Back to docs](url_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](url_c_docs.md)

### `Store`

```

  /* Store creation time to help future close decision making */
  conn->created = Curl_now();
```

[↑ Back to docs](url_c_docs.md)

### `Switched`

```
      data->state.url_alloc = TRUE;
      infof(data, "Switched from HTTP to HTTPS due to HSTS => %s",
            data->state.url);
```

[↑ Back to docs](url_c_docs.md)


## T

### `TCP`

```
  conn->connect_only = data->set.connect_only;
  conn->transport = TRNSPRT_TCP; /* most of them are TCP streams */

```

[↑ Back to docs](url_c_docs.md)

### `TIMER_NAMELOOKUP`

```

  Curl_pgrsTime(data, TIMER_NAMELOOKUP);

```

[↑ Back to docs](url_c_docs.md)

### `TLS`

```
#ifdef USE_HTTP2
  set->httpwant = CURL_HTTP_VERSION_2TLS
#else
```

[↑ Back to docs](url_c_docs.md)

### `TODO`

```
   * switch `existing` conn to `temp` conn's host settings.
   * TODO: is this correct in the case of TLS connections that have
   *       used the or...
```

[↑ Back to docs](url_c_docs.md)

### `TRNSPRT_QUIC`

```
        case ALPN_h3:
          conn->transport = TRNSPRT_QUIC;
          conn->httpversion = 30;
```

[↑ Back to docs](url_c_docs.md)

### `TRNSPRT_TCP`

```
  conn->connect_only = data->set.connect_only;
  conn->transport = TRNSPRT_TCP; /* most of them are TCP streams */

```

[↑ Back to docs](url_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
