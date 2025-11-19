# Keywords Index: tool_cfgable.h

**Source:** `third_party/curl/src/tool_cfgable.h`
**Total Keywords:** 500

---


## A

### `ACCT`

```

  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ALPN`

```
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `APPE`

```
  bool proxytunnel;
  bool ftp_append;          /* APPE on ftp */
  bool use_ascii;           /* select ascii or text transfer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Accept`

```
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding please */
  bool tr_encoding;         /* Transfer-Encodi...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Always`

```
  struct OperationConfig *prev;
  struct OperationConfig *next;   /* Always last in the struct */
  struct State state;             /* for create_tran...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Authorization`

```
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `abstract`

```
  char *unix_socket_path;         /* path to Unix domain socket */
  bool abstract_unix_socket;      /* path to an abstract Unix domain socket */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `abstract_unix_socket`

```
  char *unix_socket_path;         /* path to Unix domain socket */
  bool abstract_unix_socket;      /* path to an abstract Unix domain socket */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `added`

```
  bool proxyanyauth;
  bool jsoned; /* added json content-type */
  char *writeout;           /* %-styled format string to output */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `after`

```
  bool styled_output;             /* enable fancy output style detection */
  long ms_per_transfer;           /* start next transfer after (at least) ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `alivecnt`

```
  long alivetime;           /* keepalive-time */
  long alivecnt;            /* keepalive-cnt */
  bool content_disposition; /* use Content-dispositio...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `alivetime`

```
  bool nokeepalive;         /* for keepalive needs */
  long alivetime;           /* keepalive-time */
  long alivecnt;            /* keepalive-cnt */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `allow`

```
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `allowfails`

```
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `alt`

```
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;          ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `altsvc`

```
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;          ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `always`

```
                        -J, this will not overwrite any files. */
    CLOBBER_NEVER, /* If the file exists, always fail */
    CLOBBER_ALWAYS /* If th...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `any`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ascii`

```
  bool ftp_append;          /* APPE on ftp */
  bool use_ascii;           /* select ascii or text transfer */
  bool autoreferer;         /* automatic...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `attributes`

```

  bool xattr;               /* store metadata in extended attributes */
  long gssapi_delegation;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `auth`

```
  bool tr_encoding;         /* Transfer-Encoding please */
  unsigned long authtype;   /* auth bitmask */
  bool use_resume;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `authentication`

```
  bool followlocation;      /* follow http redirects */
  bool unrestricted_auth;   /* Continue to send authentication (user+password)
               ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `authtype`

```
  bool tr_encoding;         /* Transfer-Encoding please */
  unsigned long authtype;   /* auth bitmask */
  bool use_resume;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `automatically`

```
  bool use_ascii;           /* select ascii or text transfer */
  bool autoreferer;         /* automatically set referer */
  bool failonerror;       ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `autoreferer`

```
  bool use_ascii;           /* select ascii or text transfer */
  bool autoreferer;         /* automatically set referer */
  bool failonerror;       ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `aws_sigv4`

```
  bool disallow_username_in_url;  /* disallow usernames in URLs */
  char *aws_sigv4;
  enum {
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## B

### `BLKSIZE`

```
  long mime_options;        /* Mime option flags. */
  long tftp_blksize;        /* TFTP BLKSIZE option */
  bool tftp_no_options;     /* do not send ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `bandwidth`

```

  /* for bandwidth limiting features: */
  curl_off_t sendpersecond; /* send to peer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `bar`

```
  bool silent;                    /* do not show messages, --silent given */
  bool noprogress;                /* do not show progress bar */
  bool i...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `basically`

```
  int default_node_flags;   /* default flags to search for each 'node', which
                               is basically each given URL to transfer *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `bearer`

```
  bool proxy_ssl_auto_client_cert; /* proxy version of ssl_auto_client_cert */
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool n...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `behavior`

```
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, -O, and -...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `between`

```
  bool retry_connrefused;   /* set connection refused as a transient error */
  long retry_delay;         /* delay between retries (in seconds) */
  l...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `bitmask`

```
  bool tr_encoding;         /* Transfer-Encoding please */
  unsigned long authtype;   /* auth bitmask */
  bool use_resume;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `body`

```
  bool failonerror;         /* fail on (HTTP) errors */
  bool failwithbody;        /* fail on (HTTP) errors but still store body */
  bool show_heade...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `bool`

```
struct OperationConfig {
  bool remote_time;
  char *useragent;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## C

### `CLOBBER_ALWAYS`

```
    CLOBBER_NEVER, /* If the file exists, always fail */
    CLOBBER_ALWAYS /* If the file exists, always overwrite it */
  } file_clobber_mode;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CLOBBER_DEFAULT`

```
  enum {
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CLOBBER_NEVER`

```
                        -J, this will not overwrite any files. */
    CLOBBER_NEVER, /* If the file exists, always fail */
    CLOBBER_ALWAYS /* If th...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CONNECT`

```
  long expect100timeout_ms;
  bool suppress_connect_headers;  /* suppress proxy CONNECT response headers
                                     from use...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CURLOPT_NEW_FILE_PERMS`

```
  long ip_version;
  long create_file_mode; /* CURLOPT_NEW_FILE_PERMS */
  curl_TimeCond timecond;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CURLPROXY_HTTP`

```
  char *proxy;
  int proxyver;             /* set to CURLPROXY_HTTP* define */
  char *noproxy;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CURL_HET_DEFAULT`

```
  long happy_eyeballs_timeout_ms; /* happy eyeballs timeout in milliseconds.
                                     0 is valid. default: CURL_HET_DEFAUL...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CURL_PROGRESS_BAR`

```
  bool traceids;                  /* include xfer-/conn-id? */
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `CURL_PROGRESS_STATS`

```
  bool traceids;                  /* include xfer-/conn-id? */
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Config`

```

struct GlobalConfig;

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Content`

```
  long alivecnt;            /* keepalive-cnt */
  bool content_disposition; /* use Content-disposition filename */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Continue`

```
  bool followlocation;      /* follow http redirects */
  bool unrestricted_auth;   /* Continue to send authentication (user+password)
               ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cacert`

```
  char *proxy_cert_type;
  char *cacert;
  char *proxy_cacert;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cache`

```
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;          ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `callbacks`

```
  bool suppress_connect_headers;  /* suppress proxy CONNECT response headers
                                     from user callbacks */
  bool synthe...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `capath`

```
  char *proxy_cacert;
  char *capath;
  char *proxy_capath;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `case`

```
                        If those options would have overwritten files, like
                        -o and -O would, then overwrite them. In the case ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `category`

```
  bool parallel_connect;
  char *help_category;            /* The help category, if set */
  struct var *variables;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cert`

```
  char *proxy_cipher13_list;
  char *cert;
  char *proxy_cert;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cert_type`

```
  char *proxy_cert;
  char *cert_type;
  char *proxy_cert_type;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `certificate`

```
  bool proxy_ssl_allow_beast; /* allow this SSL vulnerability for proxy */
  bool ssl_no_revoke;       /* disable SSL certificate revocation checks */...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `changed`

```
                               when following redirects, even when hostname
                               changed */
  bool netrc_opt;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `char`

```
  struct URLGlob *urls;
  char *outfiles;
  char *httpgetfields;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `checks`

```
  bool proxy_ssl_allow_beast; /* allow this SSL vulnerability for proxy */
  bool ssl_no_revoke;       /* disable SSL certificate revocation checks */...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cipher13_list`

```
  char *proxy_cipher_list;
  char *cipher13_list;
  char *proxy_cipher13_list;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cipher_list`

```
  char *doh_url;
  char *cipher_list;
  char *proxy_cipher_list;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `client`

```
  bool proxy_native_ca_store;  /* use the native OS CA store for proxy */
  bool ssl_auto_client_cert;   /* automatically locate and use a client
    ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cnt`

```
  long alivetime;           /* keepalive-time */
  long alivecnt;            /* keepalive-cnt */
  bool content_disposition; /* use Content-dispositio...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `code`

```
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char *libcurl;                  /* Output libcurl code to this filen...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `command`

```
  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `compatibility`

```
  enum {
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `compression`

```
  bool synthetic_error;           /* if TRUE, this is tool-internal error */
  bool ssh_compression;           /* enable/disable SSH compression */
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `condtime`

```
  curl_TimeCond timecond;
  curl_off_t condtime;
  struct curl_slist *headers;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `config`

```
  char *ech;                      /* Config set by --ech keywords */
  char *ech_config;               /* Config set by "--ech esl:" option */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `config_free`

```
void config_init(struct OperationConfig *config);
void config_free(struct OperationConfig *config);

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `config_init`

```

void config_init(struct OperationConfig *config);
void config_free(struct OperationConfig *config);
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `conn`

```
  long timeout_ms;
  long connecttimeout_ms;
  long maxredirs;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `connect_to`

```
  struct curl_slist *resolve;
  struct curl_slist *connect_to;
  HttpReq httpreq;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `connection`

```
  bool retry_all_errors;    /* retry on any error */
  bool retry_connrefused;   /* set connection refused as a transient error */
  long retry_delay;...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `connects`

```
  bool use_httpget;
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecur...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `connecttimeout_ms`

```
  long timeout_ms;
  long connecttimeout_ms;
  long maxredirs;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `content`

```
  bool proxyanyauth;
  bool jsoned; /* added json content-type */
  char *writeout;           /* %-styled format string to output */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `content_disposition`

```
  long alivecnt;            /* keepalive-cnt */
  bool content_disposition; /* use Content-disposition filename */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cookiefiles`

```
  char *cookiejar;          /* write to this file */
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;            ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cookiejar`

```
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
  struct curl_slist ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cookies`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `cookiesession`

```
  char *hsts;               /* HSTS cache filename */
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding pl...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `counter`

```
  curl_off_t infilenum; /* number of files to upload */
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t url...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `create_dirs`

```
  bool doh_verifystatus;
  bool create_dirs;
  bool ftp_create_dirs;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `create_file_mode`

```
  long ip_version;
  long create_file_mode; /* CURLOPT_NEW_FILE_PERMS */
  curl_TimeCond timecond;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `create_transfer`

```
  struct OperationConfig *next;   /* Always last in the struct */
  struct State state;             /* for create_transfer() */
  bool rm_partial;    ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `crlf`

```
  char *proxy_capath;
  char *crlfile;
  char *proxy_crlfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `crlfile`

```
  char *proxy_capath;
  char *crlfile;
  char *proxy_crlfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `curl_mime`

```
  struct tool_mime *mimecurrent;
  curl_mime *mimepost;
  struct curl_slist *telnet_options;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `curl_off_t`

```
  char *uploadfile;
  curl_off_t infilenum; /* number of files to upload */
  curl_off_t up;        /* upload file counter within a single upload glob...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `curl_slist`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `curlx_dynbuf`

```
  char *postfields;
  struct curlx_dynbuf postdata;
  char *referer;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `current`

```
  bool use_resume;
  bool resume_from_current;
  bool disable_epsv;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `customrequest`

```
  bool crlf;
  char *customrequest;
  char *ssl_ec_curves;
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## D

### `DEBUGBUILD`

```
                                     many milliseconds */
#ifdef DEBUGBUILD
  bool test_event_based;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `DIGEST`

```
                               SOCKS5 proxies */
  char *service_name;       /* set authentication service name for DIGEST-MD5,
                      ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `DoH`

```
  bool doh_insecure_ok;     /* set TRUE to allow insecure SSL connects
                               for DoH */
  bool proxy_insecure_ok;   /* set TR...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `data`

```
  char *postfields;
  struct curlx_dynbuf postdata;
  char *referer;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `default`

```
  bool proto_redir_present;
  char *proto_default;
  curl_off_t resume_from;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `default_node_flags`

```

  int default_node_flags;   /* default flags to search for each 'node', which
                               is basically each given URL to transfer ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_CFGABLE_H
#define HEADER_CURL_TOOL_CFGABLE_H
/***************************************************************************
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `delay`

```

  bool tcp_nodelay;
  bool tcp_fastopen;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `detection`

```
  bool fail_early;                /* exit on first transfer error */
  bool styled_output;             /* enable fancy output style detection */
  lon...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dir`

```
  bool proto_present;
  char *proto_redir_str;
  bool proto_redir_present;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dirlistonly`

```
  bool no_body;             /* do not get the body */
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disable`

```
  bool resume_from_current;
  bool disable_epsv;
  bool disable_eprt;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disable_eprt`

```
  bool disable_epsv;
  bool disable_eprt;
  bool ftp_pret;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disable_epsv`

```
  bool resume_from_current;
  bool disable_epsv;
  bool disable_eprt;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disable_sessionid`

```
  bool ignorecl;            /* --ignore-content-length */
  bool disable_sessionid;

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disallow`

```
  char *haproxy_clientip;         /* client IP for HAProxy protocol */
  bool disallow_username_in_url;  /* disallow usernames in URLs */
  char *aws_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disallow_username_in_url`

```
  char *haproxy_clientip;         /* client IP for HAProxy protocol */
  bool disallow_username_in_url;  /* disallow usernames in URLs */
  char *aws_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `disposition`

```
  long alivecnt;            /* keepalive-cnt */
  bool content_disposition; /* use Content-disposition filename */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dns_interface`

```
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
  char *dns_ipv4_addr; /* dot notation */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dns_ipv4_addr`

```
  char *dns_interface; /* interface name */
  char *dns_ipv4_addr; /* dot notation */
  char *dns_ipv6_addr; /* dot notation */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dns_ipv6_addr`

```
  char *dns_ipv4_addr; /* dot notation */
  char *dns_ipv6_addr; /* dot notation */
  char *userpwd;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dns_servers`

```
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `does`

```
  char *preproxy;
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `doh_insecure_ok`

```
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecure SSL connects
     ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `doh_url`

```
  char *ipfs_gateway;
  char *doh_url;
  char *cipher_list;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `doh_verifystatus`

```
  bool verifystatus;
  bool doh_verifystatus;
  bool create_dirs;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `domain`

```
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_socket_path;         /* path to Unix domain socket */
  bool ab...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dot`

```
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `dump`

```
  bool isatty;                    /* Updated internally if output is a tty */
  char *trace_dump;               /* file to dump the network trace to *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## E

### `EAGAIN`

```
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Enable`

```
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Encoding`

```
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding please */
  bool tr_encoding;         /* Transfer-Encodi...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `each`

```

  int default_node_flags;   /* default flags to search for each 'node', which
                               is basically each given URL to transfer ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ech`

```
#ifdef USE_ECH
  char *ech;                      /* Config set by --ech keywords */
  char *ech_config;               /* Config set by "--ech esl:" op...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ech_config`

```
  char *ech;                      /* Config set by --ech keywords */
  char *ech_config;               /* Config set by "--ech esl:" option */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ech_public`

```
  char *ech_config;               /* Config set by "--ech esl:" option */
  char *ech_public;               /* Config set by "--ech pn:" option */
#en...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `enable`

```
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `encoding`

```
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding please */
  bool tr_encoding;         /* Transfer-Encodi...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `encryption`

```
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange */
  unsigned lon...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `endif`

```
  char *ech_public;               /* Config set by "--ech pn:" option */
#endif

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `engine`

```
  char *hostpubsha256;
  char *engine;
  char *etag_save_file;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `enum`

```
  char *uploadfile;
  curl_off_t infilenum; /* number of files to upload */
  curl_off_t up;        /* upload file counter within a single upload glob...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `error`

```
  bool autoreferer;         /* automatically set referer */
  bool failonerror;         /* fail on (HTTP) errors */
  bool failwithbody;        /* fai...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `errors`

```
  bool autoreferer;         /* automatically set referer */
  bool failonerror;         /* fail on (HTTP) errors */
  bool failwithbody;        /* fai...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `esl`

```
  char *ech;                      /* Config set by --ech keywords */
  char *ech_config;               /* Config set by "--ech esl:" option */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `etag_compare_file`

```
  char *etag_save_file;
  char *etag_compare_file;
  bool crlf;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `etag_save_file`

```
  char *engine;
  char *etag_save_file;
  char *etag_compare_file;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `etc`

```
  curl_off_t urlnum;    /* how many iterations this single URL has with ranges
                           etc */
  curl_off_t li;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `even`

```
  bool unrestricted_auth;   /* Continue to send authentication (user+password)
                               when following redirects, even when host...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `exchange`

```
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange */
  unsigned lon...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `exists`

```
                        -J, this will not overwrite any files. */
    CLOBBER_NEVER, /* If the file exists, always fail */
    CLOBBER_ALWAYS /* If th...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `exit`

```
  char *libcurl;                  /* Output libcurl code to this filename */
  bool fail_early;                /* exit on first transfer error */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `expect100timeout_ms`

```
  bool path_as_is;
  long expect100timeout_ms;
  bool suppress_connect_headers;  /* suppress proxy CONNECT response headers
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `extended`

```

  bool xattr;               /* store metadata in extended attributes */
  long gssapi_delegation;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `extension`

```
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `eyeballs`

```
  bool ssh_compression;           /* enable/disable SSH compression */
  long happy_eyeballs_timeout_ms; /* happy eyeballs timeout in milliseconds.
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## F

### `FILE`

```
  long ip_version;
  long create_file_mode; /* CURLOPT_NEW_FILE_PERMS */
  curl_TimeCond timecond;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `FTP`

```
  bool no_body;             /* do not get the body */
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `fail`

```
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `fail_early`

```
  char *libcurl;                  /* Output libcurl code to this filename */
  bool fail_early;                /* exit on first transfer error */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `failonerror`

```
  bool autoreferer;         /* automatically set referer */
  bool failonerror;         /* fail on (HTTP) errors */
  bool failwithbody;        /* fai...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `fails`

```
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `failwithbody`

```
  bool failonerror;         /* fail on (HTTP) errors */
  bool failwithbody;        /* fail on (HTTP) errors but still store body */
  bool show_heade...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `falsestart`

```
  bool abstract_unix_socket;      /* path to an abstract Unix domain socket */
  bool falsestart;
  bool path_as_is;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `fancy`

```
  bool fail_early;                /* exit on first transfer error */
  bool styled_output;             /* enable fancy output style detection */
  lon...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `features`

```

  /* for bandwidth limiting features: */
  curl_off_t sendpersecond; /* send to peer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `file_clobber_mode`

```
    CLOBBER_ALWAYS /* If the file exists, always overwrite it */
  } file_clobber_mode;
  bool mptcp;                     /* enable MPTCP support */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `filename`

```
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;          ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `files`

```
  struct URLGlob *urls;
  char *outfiles;
  char *httpgetfields;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `fill`

```
  struct getout *url_last;  /* point to the last/current node */
  struct getout *url_get;   /* point to the node to fill in URL */
  struct getout *u...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `first`

```
  char *netrc_file;
  struct getout *url_list;  /* point to the first node */
  struct getout *url_last;  /* point to the last/current node */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `flags`

```
  int ftp_filemethod;
  long mime_options;        /* Mime option flags. */
  long tftp_blksize;        /* TFTP BLKSIZE option */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `follow`

```
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follow http redirects */
  bool unrestricted_auth;   /* Con...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `following`

```
  bool unrestricted_auth;   /* Continue to send authentication (user+password)
                               when following redirects, even when host...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `followlocation`

```
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follow http redirects */
  bool unrestricted_auth;   /* Con...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `for`

```
  bool doh_insecure_ok;     /* set TRUE to allow insecure SSL connects
                               for DoH */
  bool proxy_insecure_ok;   /* set TR...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `format`

```
  bool jsoned; /* added json content-type */
  char *writeout;           /* %-styled format string to output */
  struct curl_slist *quote;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `from`

```
  char *cookiejar;          /* write to this file */
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;            ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp`

```
  bool disable_eprt;
  bool ftp_pret;
  char *proto_str;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_account`

```

  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_alternative_to_user`

```
  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_append`

```
  bool proxytunnel;
  bool ftp_append;          /* APPE on ftp */
  bool use_ascii;           /* select ascii or text transfer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_create_dirs`

```
  bool create_dirs;
  bool ftp_create_dirs;
  bool ftp_skip_ip;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_filemethod`

```
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
  long mime_options;        /* Mime option flags. */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_pret`

```
  bool disable_eprt;
  bool ftp_pret;
  char *proto_str;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_skip_ip`

```
  bool ftp_create_dirs;
  bool ftp_skip_ip;
  bool proxynegotiate;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_ssl`

```

  bool ftp_ssl;
  bool ftp_ssl_reqd;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_ssl_ccc`

```
  bool ftp_ssl_control;
  bool ftp_ssl_ccc;
  int ftp_ssl_ccc_mode;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_ssl_ccc_mode`

```
  bool ftp_ssl_ccc;
  int ftp_ssl_ccc_mode;
  char *preproxy;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_ssl_control`

```
  bool ftp_ssl_reqd;
  bool ftp_ssl_control;
  bool ftp_ssl_ccc;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftp_ssl_reqd`

```
  bool ftp_ssl;
  bool ftp_ssl_reqd;
  bool ftp_ssl_control;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ftpport`

```
  char *headerfile;
  char *ftpport;
  char *iface;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## G

### `GlobalConfig`

```

struct GlobalConfig;

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `get`

```
struct State {
  struct getout *urlnode;
  struct URLGlob *inglob;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `getout`

```
struct State {
  struct getout *urlnode;
  struct URLGlob *inglob;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `given`

```
  int default_node_flags;   /* default flags to search for each 'node', which
                               is basically each given URL to transfer *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `glob`

```
#include "tool_sdecls.h"
#include "tool_urlglob.h"
#include "var.h"
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `global`

```
  bool mptcp;                     /* enable MPTCP support */
  struct GlobalConfig *global;
  struct OperationConfig *prev;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `globoff`

```
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
  bool use_httpget;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `gssapi_delegation`

```
  bool xattr;               /* store metadata in extended attributes */
  long gssapi_delegation;
  bool ssl_allow_beast;     /* allow this SSL vulner...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## H

### `HAProxy`

```
                                     0 is valid. default: CURL_HET_DEFAULT. */
  bool haproxy_protocol;          /* whether to send HAProxy protocol v...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `HEADER_CURL_TOOL_CFGABLE_H`

```
#ifndef HEADER_CURL_TOOL_CFGABLE_H
#define HEADER_CURL_TOOL_CFGABLE_H
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `HSTS`

```
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;               /* HSTS cache filename */
  bool cookiesession;       /* new sess...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `HTTP`

```
  char *proxy;
  int proxyver;             /* set to CURLPROXY_HTTP* define */
  char *noproxy;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `HttpReq`

```
  struct curl_slist *connect_to;
  HttpReq httpreq;

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `happy`

```
  bool ssh_compression;           /* enable/disable SSH compression */
  long happy_eyeballs_timeout_ms; /* happy eyeballs timeout in milliseconds.
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `happy_eyeballs_timeout_ms`

```
  bool ssh_compression;           /* enable/disable SSH compression */
  long happy_eyeballs_timeout_ms; /* happy eyeballs timeout in milliseconds.
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `haproxy_clientip`

```
  bool haproxy_protocol;          /* whether to send HAProxy protocol v1 */
  char *haproxy_clientip;         /* client IP for HAProxy protocol */
  b...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `haproxy_protocol`

```
                                     0 is valid. default: CURL_HET_DEFAULT. */
  bool haproxy_protocol;          /* whether to send HAProxy protocol v...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `has`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `headerfile`

```
  char *output_dir;
  char *headerfile;
  char *ftpport;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `headers`

```
  bool failwithbody;        /* fail on (HTTP) errors but still store body */
  bool show_headers;        /* show headers to data output */
  bool no_b...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `help`

```
  bool parallel_connect;
  char *help_category;            /* The help category, if set */
  struct var *variables;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `help_category`

```
  bool parallel_connect;
  char *help_category;            /* The help category, if set */
  struct var *variables;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `hostname`

```
  bool unrestricted_auth;   /* Continue to send authentication (user+password)
                               when following redirects, even when host...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `hostpubmd5`

```
  char *pubkey;
  char *hostpubmd5;
  char *hostpubsha256;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `hostpubsha256`

```
  char *hostpubmd5;
  char *hostpubsha256;
  char *engine;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `how`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `hsts`

```
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;               /* HSTS cache filename */
  bool cookiesession;       /* new sess...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `http09_allowed`

```
  long httpversion;
  bool http09_allowed;
  bool nobuffer;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `httpgetfields`

```
  char *outfiles;
  char *httpgetfields;
  char *uploadfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `httpreq`

```
  struct curl_slist *connect_to;
  HttpReq httpreq;

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `httpversion`

```
  char *request_target;
  long httpversion;
  bool http09_allowed;
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `identity`

```
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `iface`

```
  char *ftpport;
  char *iface;
  long localport;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ifdef`

```
                                     files */
#ifdef USE_ECH
  char *ech;                      /* Config set by --ech keywords */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_CFGABLE_H
#define HEADER_CURL_TOOL_CFGABLE_H
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ignore`

```
  bool tftp_no_options;     /* do not send TFTP options requests */
  bool ignorecl;            /* --ignore-content-length */
  bool disable_sessionid...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ignorecl`

```
  bool tftp_no_options;     /* do not send TFTP options requests */
  bool ignorecl;            /* --ignore-content-length */
  bool disable_sessionid...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_sdecls.h"
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `infilenum`

```
  char *uploadfile;
  curl_off_t infilenum; /* number of files to upload */
  curl_off_t up;        /* upload file counter within a single upload glob...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `inglob`

```
  struct getout *urlnode;
  struct URLGlob *inglob;
  struct URLGlob *urls;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `initial`

```
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `input`

```
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `insecure`

```
  bool use_httpget;
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecur...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `insecure_ok`

```
  bool use_httpget;
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecur...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `int`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `interface`

```
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
  char *dns_ipv4_addr; /* dot notation */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `internal`

```
                                     from user callbacks */
  bool synthetic_error;           /* if TRUE, this is tool-internal error */
  bool ssh_co...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `internally`

```
  bool noprogress;                /* do not show progress bar */
  bool isatty;                    /* Updated internally if output is a tty */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `into`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ip_tos`

```
  long low_speed_time;
  long ip_tos;         /* IP Type of Service */
  long vlan_priority;  /* VLAN priority */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ip_version`

```
  long proxy_ssl_version;
  long ip_version;
  long create_file_mode; /* CURLOPT_NEW_FILE_PERMS */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ipfs_gateway`

```
  struct getout *url_ul;    /* point to the node to fill in upload */
  char *ipfs_gateway;
  char *doh_url;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `isatty`

```
  bool noprogress;                /* do not show progress bar */
  bool isatty;                    /* Updated internally if output is a tty */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `iterations`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## J

### `json`

```
  bool proxyanyauth;
  bool jsoned; /* added json content-type */
  char *writeout;           /* %-styled format string to output */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `jsoned`

```
  bool proxyanyauth;
  bool jsoned; /* added json content-type */
  char *writeout;           /* %-styled format string to output */
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Kerberos`

```
  char *service_name;       /* set authentication service name for DIGEST-MD5,
                               Kerberos 5 and SPNEGO */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `keep`

```
  long retry_delay;         /* delay between retries (in seconds) */
  long retry_maxtime;       /* maximum time to keep retrying */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `keepalive`

```
  bool post303;
  bool nokeepalive;         /* for keepalive needs */
  long alivetime;           /* keepalive-time */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `key`

```
  char *proxy_crlfile;
  char *pinnedpubkey;
  char *proxy_pinnedpubkey;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `key_passwd`

```
  char *proxy_key_type;
  char *key_passwd;
  char *proxy_key_passwd;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `key_type`

```
  char *proxy_key;
  char *key_type;
  char *proxy_key_type;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `keywords`

```
#ifdef USE_ECH
  char *ech;                      /* Config set by --ech keywords */
  char *ech_config;               /* Config set by "--ech esl:" op...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `krblevel`

```
  char *ssl_ec_curves;
  char *krblevel;
  char *request_target;
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `last`

```
  struct getout *url_list;  /* point to the first node */
  struct getout *url_last;  /* point to the last/current node */
  struct getout *url_get;  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `least`

```
  bool styled_output;             /* enable fancy output style detection */
  long ms_per_transfer;           /* start next transfer after (at least) ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `length`

```
  bool tftp_no_options;     /* do not send TFTP options requests */
  bool ignorecl;            /* --ignore-content-length */
  bool disable_sessionid...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `libcurl`

```
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char *libcurl;                  /* Output libcurl code to this filen...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `like`

```
                        by using the default behavior for -o, -O, and -J.
                        If those options would have overwritten files, like
...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `limiting`

```

  /* for bandwidth limiting features: */
  curl_off_t sendpersecond; /* send to peer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `line`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `list`

```
  char *useragent;
  struct curl_slist *cookies;  /* cookies to serialize into a single line */
  char *cookiejar;          /* write to this file */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `load`

```
  char *httpgetfields;
  char *uploadfile;
  curl_off_t infilenum; /* number of files to upload */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `localport`

```
  char *iface;
  long localport;
  long localportrange;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `localportrange`

```
  long localport;
  long localportrange;
  unsigned short porttouse;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `locate`

```
  bool proxy_native_ca_store;  /* use the native OS CA store for proxy */
  bool ssl_auto_client_cert;   /* automatically locate and use a client
    ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `login_options`

```
  char *userpwd;
  char *login_options;
  char *tls_username;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `long`

```
  bool tr_encoding;         /* Transfer-Encoding please */
  unsigned long authtype;   /* auth bitmask */
  bool use_resume;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `low_speed_limit`

```
  char *range;
  long low_speed_limit;
  long low_speed_time;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `low_speed_time`

```
  long low_speed_limit;
  long low_speed_time;
  long ip_tos;         /* IP Type of Service */
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## M

### `MAX_PARALLEL`

```
  bool parallel;
  unsigned short parallel_max; /* MAX_PARALLEL is the maximum */
  bool parallel_connect;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `MD5`

```
                               SOCKS5 proxies */
  char *service_name;       /* set authentication service name for DIGEST-MD5,
                      ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `MPTCP`

```
  } file_clobber_mode;
  bool mptcp;                     /* enable MPTCP support */
  struct GlobalConfig *global;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Mime`

```
  int ftp_filemethod;
  long mime_options;        /* Mime option flags. */
  long tftp_blksize;        /* TFTP BLKSIZE option */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mail`

```
  char *noproxy;
  char *mail_from;
  struct curl_slist *mail_rcpt;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mail_auth`

```
  struct curl_slist *mail_rcpt;
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mail_from`

```
  char *noproxy;
  char *mail_from;
  struct curl_slist *mail_rcpt;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mail_rcpt`

```
  char *mail_from;
  struct curl_slist *mail_rcpt;
  char *mail_auth;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mail_rcpt_allowfails`

```
  char *mail_auth;
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `many`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `max_filesize`

```
  long maxredirs;
  curl_off_t max_filesize;
  char *output_dir;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `maximum`

```
  long retry_delay;         /* delay between retries (in seconds) */
  long retry_maxtime;       /* maximum time to keep retrying */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `maxredirs`

```
  long connecttimeout_ms;
  long maxredirs;
  curl_off_t max_filesize;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `messages`

```
  bool showerror;                 /* show errors when silent */
  bool silent;                    /* do not show messages, --silent given */
  bool no...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `metadata`

```

  bool xattr;               /* store metadata in extended attributes */
  long gssapi_delegation;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `milliseconds`

```
  bool ssh_compression;           /* enable/disable SSH compression */
  long happy_eyeballs_timeout_ms; /* happy eyeballs timeout in milliseconds.
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mime_options`

```
  int ftp_filemethod;
  long mime_options;        /* Mime option flags. */
  long tftp_blksize;        /* TFTP BLKSIZE option */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mimecurrent`

```
  struct tool_mime *mimeroot;
  struct tool_mime *mimecurrent;
  curl_mime *mimepost;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mimepost`

```
  struct tool_mime *mimecurrent;
  curl_mime *mimepost;
  struct curl_slist *telnet_options;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mimeroot`

```
  struct curl_slist *proxyheaders;
  struct tool_mime *mimeroot;
  struct tool_mime *mimecurrent;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `missing`

```
  bool ssl_no_revoke;       /* disable SSL certificate revocation checks */
  bool ssl_revoke_best_effort; /* ignore SSL revocation offline/missing
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `mptcp`

```
  } file_clobber_mode;
  bool mptcp;                     /* enable MPTCP support */
  struct GlobalConfig *global;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ms_per_transfer`

```
  bool styled_output;             /* enable fancy output style detection */
  long ms_per_transfer;           /* start next transfer after (at least) ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## N

### `NEC`

```
  char *preproxy;
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `name`

```
  struct curl_slist *cookiefiles;  /* file(s) to load cookies from */
  char *altsvc;             /* alt-svc cache filename */
  char *hsts;          ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `native`

```
  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `native_ca_store`

```

  bool native_ca_store;        /* use the native OS CA store */
  bool proxy_native_ca_store;  /* use the native OS CA store for proxy */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `needs`

```
  bool post303;
  bool nokeepalive;         /* for keepalive needs */
  long alivetime;           /* keepalive-time */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `netrc`

```
                               changed */
  bool netrc_opt;
  bool netrc;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `netrc_file`

```
  bool netrc;
  char *netrc_file;
  struct getout *url_list;  /* point to the first node */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `netrc_opt`

```
                               changed */
  bool netrc_opt;
  bool netrc;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `network`

```
  bool isatty;                    /* Updated internally if output is a tty */
  char *trace_dump;               /* file to dump the network trace to *...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `new`

```
  char *hsts;               /* HSTS cache filename */
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding pl...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `next`

```
  struct OperationConfig *prev;
  struct OperationConfig *next;   /* Always last in the struct */
  struct State state;             /* for create_tran...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `no_body`

```
  bool show_headers;        /* show headers to data output */
  bool no_body;             /* do not get the body */
  bool dirlistonly;         /* onl...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `noalpn`

```
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `nobuffer`

```
  bool http09_allowed;
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `node`

```
struct State {
  struct getout *urlnode;
  struct URLGlob *inglob;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `nokeepalive`

```
  bool post303;
  bool nokeepalive;         /* for keepalive needs */
  long alivetime;           /* keepalive-time */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `noprogress`

```
  bool silent;                    /* do not show messages, --silent given */
  bool noprogress;                /* do not show progress bar */
  bool i...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `noproxy`

```
  int proxyver;             /* set to CURLPROXY_HTTP* define */
  char *noproxy;
  char *mail_from;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `not`

```
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `notation`

```
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
  char *dns_interface; /* interface name */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `number`

```
  char *uploadfile;
  curl_off_t infilenum; /* number of files to upload */
  curl_off_t up;        /* upload file counter within a single upload glob...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## O

### `OAuth`

```
  bool proxy_ssl_auto_client_cert; /* proxy version of ssl_auto_client_cert */
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool n...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `OperationConfig`

```

struct OperationConfig {
  bool remote_time;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Output`

```
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char *libcurl;                  /* Output libcurl code to this filen...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `oauth_bearer`

```
  bool proxy_ssl_auto_client_cert; /* proxy version of ssl_auto_client_cert */
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool n...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `offline`

```
  bool ssl_no_revoke;       /* disable SSL certificate revocation checks */
  bool ssl_revoke_best_effort; /* ignore SSL revocation offline/missing
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `only`

```
  bool no_body;             /* do not get the body */
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `option`

```
  char *userpwd;
  char *login_options;
  char *tls_username;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `options`

```
  char *userpwd;
  char *login_options;
  char *tls_username;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `outfile`

```
  struct URLGlob *urls;
  char *outfiles;
  char *httpgetfields;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `outfiles`

```
  struct URLGlob *urls;
  char *outfiles;
  char *httpgetfields;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `output`

```
  curl_off_t max_filesize;
  char *output_dir;
  char *headerfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `output_dir`

```
  curl_off_t max_filesize;
  char *output_dir;
  char *headerfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `overwrite`

```
                        If those options would have overwritten files, like
                        -o and -O would, then overwrite them. In the case ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `overwritten`

```
                        by using the default behavior for -o, -O, and -J.
                        If those options would have overwritten files, like
...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## P

### `PASS`

```
  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Provides`

```
  enum {
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `parallel`

```
#endif
  bool parallel;
  unsigned short parallel_max; /* MAX_PARALLEL is the maximum */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `parallel_connect`

```
  unsigned short parallel_max; /* MAX_PARALLEL is the maximum */
  bool parallel_connect;
  char *help_category;            /* The help category, if s...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `parallel_max`

```
  bool parallel;
  unsigned short parallel_max; /* MAX_PARALLEL is the maximum */
  bool parallel_connect;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `partially`

```
  struct State state;             /* for create_transfer() */
  bool rm_partial;                /* on error, remove partially written output
         ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `password`

```
  char *tls_username;
  char *tls_password;
  char *tls_authtype;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `path`

```
  char *proxy_cacert;
  char *capath;
  char *proxy_capath;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `path_as_is`

```
  bool falsestart;
  bool path_as_is;
  long expect100timeout_ms;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `peer`

```
  /* for bandwidth limiting features: */
  curl_off_t sendpersecond; /* send to peer */
  curl_off_t recvpersecond; /* receive from peer */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `pinnedpubkey`

```
  char *proxy_crlfile;
  char *pinnedpubkey;
  char *proxy_pinnedpubkey;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `please`

```
  bool cookiesession;       /* new session? */
  bool encoding;            /* Accept-Encoding please */
  bool tr_encoding;         /* Transfer-Encodi...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `point`

```
  char *netrc_file;
  struct getout *url_list;  /* point to the first node */
  struct getout *url_last;  /* point to the last/current node */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `porttouse`

```
  long localportrange;
  unsigned short porttouse;
  char *range;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `post301`

```
  bool raw;
  bool post301;
  bool post302;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `post302`

```
  bool post301;
  bool post302;
  bool post303;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `post303`

```
  bool post302;
  bool post303;
  bool nokeepalive;         /* for keepalive needs */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `postdata`

```
  char *postfields;
  struct curlx_dynbuf postdata;
  char *referer;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `postfields`

```
  curl_off_t resume_from;
  char *postfields;
  struct curlx_dynbuf postdata;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `postquote`

```
  struct curl_slist *quote;
  struct curl_slist *postquote;
  struct curl_slist *prequote;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `preproxy`

```
  int ftp_ssl_ccc_mode;
  char *preproxy;
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `prequote`

```
  struct curl_slist *postquote;
  struct curl_slist *prequote;
  long ssl_version;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `prev`

```
  enum {
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `previous`

```
  enum {
    CLOBBER_DEFAULT, /* Provides compatibility with previous versions of curl,
                        by using the default behavior for -o, ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `priority`

```
  long ip_tos;         /* IP Type of Service */
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `progress`

```
  bool silent;                    /* do not show messages, --silent given */
  bool noprogress;                /* do not show progress bar */
  bool i...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `progressmode`

```
  bool traceids;                  /* include xfer-/conn-id? */
  int progressmode;               /* CURL_PROGRESS_BAR / CURL_PROGRESS_STATS */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `protect`

```
  char *preproxy;
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proto_default`

```
  bool proto_redir_present;
  char *proto_default;
  curl_off_t resume_from;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proto_present`

```
  char *proto_str;
  bool proto_present;
  char *proto_redir_str;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proto_redir_present`

```
  char *proto_redir_str;
  bool proto_redir_present;
  char *proto_default;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proto_redir_str`

```
  bool proto_present;
  char *proto_redir_str;
  bool proto_redir_present;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proto_str`

```
  bool ftp_pret;
  char *proto_str;
  bool proto_present;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `protocol`

```
                                     0 is valid. default: CURL_HET_DEFAULT. */
  bool haproxy_protocol;          /* whether to send HAProxy protocol v...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxies`

```
                               encryption type exchange */
  unsigned long socks5_auth;/* auth bitmask for socks5 proxies */
  char *proxy_service_nam...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy`

```
  char *tls_authtype;
  char *proxy_tls_username;
  char *proxy_tls_password;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_cacert`

```
  char *cacert;
  char *proxy_cacert;
  char *capath;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_capath`

```
  char *capath;
  char *proxy_capath;
  char *crlfile;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_cert`

```
  char *cert;
  char *proxy_cert;
  char *cert_type;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_cert_type`

```
  char *cert_type;
  char *proxy_cert_type;
  char *cacert;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_cipher13_list`

```
  char *cipher13_list;
  char *proxy_cipher13_list;
  char *cert;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_cipher_list`

```
  char *cipher_list;
  char *proxy_cipher_list;
  char *cipher13_list;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_crlfile`

```
  char *crlfile;
  char *proxy_crlfile;
  char *pinnedpubkey;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_insecure_ok`

```
                               for DoH */
  bool proxy_insecure_ok;   /* set TRUE to allow insecure SSL connects
                               for pr...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_key`

```
  char *key;
  char *proxy_key;
  char *key_type;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_key_passwd`

```
  char *key_passwd;
  char *proxy_key_passwd;
  char *pubkey;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_key_type`

```
  char *key_type;
  char *proxy_key_type;
  char *key_passwd;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_native_ca_store`

```
  bool native_ca_store;        /* use the native OS CA store */
  bool proxy_native_ca_store;  /* use the native OS CA store for proxy */
  bool ssl_a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_pinnedpubkey`

```
  char *pinnedpubkey;
  char *proxy_pinnedpubkey;
  char *key;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_service_name`

```
  unsigned long socks5_auth;/* auth bitmask for socks5 proxies */
  char *proxy_service_name; /* set authentication service name for HTTP and
        ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_ssl_allow_beast`

```
  bool ssl_allow_beast;     /* allow this SSL vulnerability */
  bool proxy_ssl_allow_beast; /* allow this SSL vulnerability for proxy */
  bool ssl_n...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_ssl_auto_client_cert`

```
                                  certificate for authentication (Schannel) */
  bool proxy_ssl_auto_client_cert; /* proxy version of ssl_auto_client_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_ssl_version`

```
  long ssl_version_max;
  long proxy_ssl_version;
  long ip_version;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_tls_authtype`

```
  char *proxy_tls_password;
  char *proxy_tls_authtype;
  char *proxyuserpwd;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_tls_password`

```
  char *proxy_tls_username;
  char *proxy_tls_password;
  char *proxy_tls_authtype;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxy_tls_username`

```
  char *tls_authtype;
  char *proxy_tls_username;
  char *proxy_tls_password;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxyanyauth`

```
  bool proxybasic;
  bool proxyanyauth;
  bool jsoned; /* added json content-type */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxybasic`

```
  bool proxydigest;
  bool proxybasic;
  bool proxyanyauth;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxydigest`

```
  bool proxyntlm;
  bool proxydigest;
  bool proxybasic;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxyheaders`

```
  struct curl_slist *headers;
  struct curl_slist *proxyheaders;
  struct tool_mime *mimeroot;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxynegotiate`

```
  bool ftp_skip_ip;
  bool proxynegotiate;
  bool proxyntlm;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxyntlm`

```
  bool proxynegotiate;
  bool proxyntlm;
  bool proxydigest;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxytunnel`

```
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bool proxytunnel;
  bool ftp_append;          /* APPE on ftp */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxyuserpwd`

```
  char *proxy_tls_authtype;
  char *proxyuserpwd;
  char *proxy;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `proxyver`

```
  char *proxy;
  int proxyver;             /* set to CURLPROXY_HTTP* define */
  char *noproxy;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `pubkey`

```
  char *proxy_crlfile;
  char *pinnedpubkey;
  char *proxy_pinnedpubkey;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## Q

### `query`

```
  char *referer;
  char *query;
  long timeout_ms;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `quote`

```
  char *writeout;           /* %-styled format string to output */
  struct curl_slist *quote;
  struct curl_slist *postquote;
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## R

### `range`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `ranges`

```
  curl_off_t up;        /* upload file counter within a single upload glob */
  curl_off_t urlnum;    /* how many iterations this single URL has with ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `raw`

```

  bool raw;
  bool post301;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `rcpt`

```
  char *mail_from;
  struct curl_slist *mail_rcpt;
  char *mail_auth;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `readbusy`

```
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `reading`

```
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `recvpersecond`

```
  curl_off_t sendpersecond; /* send to peer */
  curl_off_t recvpersecond; /* receive from peer */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `redirects`

```
  bool dirlistonly;         /* only get the FTP dir list */
  bool followlocation;      /* follow http redirects */
  bool unrestricted_auth;   /* Con...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `reference`

```
  char *preproxy;
  bool socks5_gssapi_nec;   /* The NEC reference server does not protect the
                               encryption type exchange...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `referer`

```
  struct curlx_dynbuf postdata;
  char *referer;
  char *query;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `refused`

```
  bool retry_all_errors;    /* retry on any error */
  bool retry_connrefused;   /* set connection refused as a transient error */
  long retry_delay;...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `remote_time`

```
struct OperationConfig {
  bool remote_time;
  char *useragent;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `remove`

```
  struct State state;             /* for create_transfer() */
  bool rm_partial;                /* on error, remove partially written output
         ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `req_retry`

```
  bool tcp_fastopen;
  long req_retry;           /* number of retries */
  bool retry_all_errors;    /* retry on any error */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `request_target`

```
  char *krblevel;
  char *request_target;
  long httpversion;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `requests`

```
  long tftp_blksize;        /* TFTP BLKSIZE option */
  bool tftp_no_options;     /* do not send TFTP options requests */
  bool ignorecl;            ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `resolve`

```
  struct curl_slist *telnet_options;
  struct curl_slist *resolve;
  struct curl_slist *connect_to;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `response`

```
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `resume_from`

```
  bool use_resume;
  bool resume_from_current;
  bool disable_epsv;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `resume_from_current`

```
  bool use_resume;
  bool resume_from_current;
  bool disable_epsv;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retries`

```
  bool tcp_fastopen;
  long req_retry;           /* number of retries */
  bool retry_all_errors;    /* retry on any error */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retry`

```
  bool tcp_fastopen;
  long req_retry;           /* number of retries */
  bool retry_all_errors;    /* retry on any error */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retry_all_errors`

```
  long req_retry;           /* number of retries */
  bool retry_all_errors;    /* retry on any error */
  bool retry_connrefused;   /* set connection...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retry_connrefused`

```
  bool retry_all_errors;    /* retry on any error */
  bool retry_connrefused;   /* set connection refused as a transient error */
  long retry_delay;...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retry_delay`

```
  bool retry_connrefused;   /* set connection refused as a transient error */
  long retry_delay;         /* delay between retries (in seconds) */
  l...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retry_maxtime`

```
  long retry_delay;         /* delay between retries (in seconds) */
  long retry_maxtime;       /* maximum time to keep retrying */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `retrying`

```
  long retry_delay;         /* delay between retries (in seconds) */
  long retry_maxtime;       /* maximum time to keep retrying */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `returns`

```
  bool nobuffer;
  bool readbusy;            /* set when reading input returns EAGAIN */
  bool globoff;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `revocation`

```
  bool proxy_ssl_allow_beast; /* allow this SSL vulnerability for proxy */
  bool ssl_no_revoke;       /* disable SSL certificate revocation checks */...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `rm_partial`

```
  struct State state;             /* for create_transfer() */
  bool rm_partial;                /* on error, remove partially written output
         ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## S

### `SASL`

```
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `SOCKS5`

```
  char *proxy_service_name; /* set authentication service name for HTTP and
                               SOCKS5 proxies */
  char *service_name;    ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `SPNEGO`

```
  char *service_name;       /* set authentication service name for DIGEST-MD5,
                               Kerberos 5 and SPNEGO */

```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `SSH`

```
  bool synthetic_error;           /* if TRUE, this is tool-internal error */
  bool ssh_compression;           /* enable/disable SSH compression */
  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `SSL`

```
  bool use_httpget;
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecur...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Schannel`

```
  bool ssl_auto_client_cert;   /* automatically locate and use a client
                                  certificate for authentication (Schannel) */...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Service`

```
  long low_speed_time;
  long ip_tos;         /* IP Type of Service */
  long vlan_priority;  /* VLAN priority */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `State`

```

struct State {
  struct getout *urlnode;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `sasl_authzid`

```
  bool mail_rcpt_allowfails; /* --mail-rcpt-allowfails */
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;  ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `sasl_ir`

```
  char *sasl_authzid;       /* Authorization identity (identity to use) */
  bool sasl_ir;             /* Enable/disable SASL initial response */
  bo...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `search`

```

  int default_node_flags;   /* default flags to search for each 'node', which
                               is basically each given URL to transfer ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## T

### `TFTP`

```
  long mime_options;        /* Mime option flags. */
  long tftp_blksize;        /* TFTP BLKSIZE option */
  bool tftp_no_options;     /* do not send ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `TLS`

```
  char *oauth_bearer;             /* OAuth 2.0 bearer token */
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `TRUE`

```
  bool use_httpget;
  bool insecure_ok;         /* set TRUE to allow insecure SSL connects */
  bool doh_insecure_ok;     /* set TRUE to allow insecur...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Transfer`

```
  bool encoding;            /* Accept-Encoding please */
  bool tr_encoding;         /* Transfer-Encoding please */
  unsigned long authtype;   /* aut...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Type`

```
  long low_speed_time;
  long ip_tos;         /* IP Type of Service */
  long vlan_priority;  /* VLAN priority */
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## U

### `URL`

```
#ifndef HEADER_CURL_TOOL_CFGABLE_H
#define HEADER_CURL_TOOL_CFGABLE_H
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `URLGlob`

```
  struct getout *urlnode;
  struct URLGlob *inglob;
  struct URLGlob *urls;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `URLs`

```
  char *haproxy_clientip;         /* client IP for HAProxy protocol */
  bool disallow_username_in_url;  /* disallow usernames in URLs */
  char *aws_...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `USER`

```
  char *ftp_account;        /* for ACCT */
  char *ftp_alternative_to_user;  /* send command if USER/PASS fails */
  int ftp_filemethod;
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `USE_ECH`

```
                                     files */
#ifdef USE_ECH
  char *ech;                      /* Config set by --ech keywords */
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Unix`

```
  bool noalpn;                    /* enable/disable TLS ALPN extension */
  char *unix_socket_path;         /* path to Unix domain socket */
  bool ab...
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `Updated`

```
  bool noprogress;                /* do not show progress bar */
  bool isatty;                    /* Updated internally if output is a tty */
  char ...
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## V

### `VLAN`

```
  long ip_tos;         /* IP Type of Service */
  long vlan_priority;  /* VLAN priority */
  char *dns_servers;   /* dot notation: 1.1.1.1;2.2.2.2 */
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
