# Keywords Index: urldata.h

**Source:** `third_party/curl/lib/urldata.h`
**Total Keywords:** 500

---


## A

### `AFTER`

```

  /* AFTER all slot definitions, establish how many we have */
  DOH_PROBE_SLOTS
```

[↑ Back to docs](urldata_h_docs.md)

### `ALPN`

```
  BIT(tcp_fastopen); /* use TCP Fast Open */
  BIT(tls_enable_alpn); /* TLS ALPN extension? */
#ifndef CURL_DISABLE_DOH
```

[↑ Back to docs](urldata_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urldata_h_docs.md)

### `API`

```
   public header and shall exclude protocols added since which are not exposed
   in the API */
#define CURLPROTO_MASK   (0x3ffffff)
```

[↑ Back to docs](urldata_h_docs.md)

### `APLN`

```
                                    (ftp) */
  unsigned char alpn; /* APLN TLS negotiated protocol, a CURL_HTTP_VERSION*
                         valu...
```

[↑ Back to docs](urldata_h_docs.md)

### `ASCII`

```
#endif
  BIT(prefer_ascii);   /* ASCII rather than binary */
#ifdef CURL_LIST_ONLY_PROTOCOL
```

[↑ Back to docs](urldata_h_docs.md)

### `AUTH`

```

#ifndef CURL_DISABLE_DIGEST_AUTH
/* Struct used for Digest challenge-response authentication */
```

[↑ Back to docs](urldata_h_docs.md)

### `Accept`

```
  STRING_BINDHOST,        /* local address to use */
  STRING_ENCODING,        /* Accept-Encoding string */
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](urldata_h_docs.md)

### `Adding`

```
  * remove KEEP_SEND to suppress POLLOUTs of the connection.
  * Adding KEEP_SEND_TIMED will then attempt to send whenever the transfer
  * enters the...
```

[↑ Back to docs](urldata_h_docs.md)

### `After`

```
  char *wouldredirect; /* URL this would have been redirected to if asked to */
  curl_off_t retry_after; /* info from Retry-After: header */
  unsign...
```

[↑ Back to docs](urldata_h_docs.md)

### `Agent`

```
  STRING_SET_URL,         /* what original URL to work on */
  STRING_USERAGENT,       /* User-Agent string */
  STRING_SSL_ENGINE,      /* name of ss...
```

[↑ Back to docs](urldata_h_docs.md)

### `All`

```
#define PROTOPT_WILDCARD (1<<12) /* protocol supports wildcard matching */
#define PROTOPT_USERPWDCTRL (1<<13) /* Allow "control bytes" (< 32 ascii) i...
```

[↑ Back to docs](urldata_h_docs.md)

### `Allow`

```
#define PROTOPT_WILDCARD (1<<12) /* protocol supports wildcard matching */
#define PROTOPT_USERPWDCTRL (1<<13) /* Allow "control bytes" (< 32 ascii) i...
```

[↑ Back to docs](urldata_h_docs.md)

### `Array`

```

  /* Array with the plain socket numbers this handle takes care of, in no
     particular order. Note that all sockets are added to the sockhash, whe...
```

[↑ Back to docs](urldata_h_docs.md)

### `Asked`

```
  unsigned int conn_protocol;
  struct curl_certinfo certs; /* info about the certs. Asked for with
                                 CURLOPT_CERTINFO ...
```

[↑ Back to docs](urldata_h_docs.md)


## B

### `BIT`

```
  size_t index;
  BIT(eof_flag);
};
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_CAINFO`

```
  BLOB_SSL_ISSUERCERT,
  BLOB_CAINFO,
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_CAINFO_PROXY`

```
  BLOB_SSL_ISSUERCERT_PROXY,
  BLOB_CAINFO_PROXY,
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_CERT`

```
enum dupblob {
  BLOB_CERT,
  BLOB_KEY,
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_CERT_PROXY`

```
#ifndef CURL_DISABLE_PROXY
  BLOB_CERT_PROXY,
  BLOB_KEY_PROXY,
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_KEY`

```
  BLOB_CERT,
  BLOB_KEY,
  BLOB_SSL_ISSUERCERT,
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_KEY_PROXY`

```
  BLOB_CERT_PROXY,
  BLOB_KEY_PROXY,
  BLOB_SSL_ISSUERCERT_PROXY,
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_LAST`

```
#endif
  BLOB_LAST
};
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_SSL_ISSUERCERT`

```
  BLOB_KEY,
  BLOB_SSL_ISSUERCERT,
  BLOB_CAINFO,
```

[↑ Back to docs](urldata_h_docs.md)

### `BLOB_SSL_ISSUERCERT_PROXY`

```
  BLOB_KEY_PROXY,
  BLOB_SSL_ISSUERCERT_PROXY,
  BLOB_CAINFO_PROXY,
```

[↑ Back to docs](urldata_h_docs.md)

### `BYTE`

```
#if defined(USE_WINDOWS_SSPI)
  BYTE *input_token;
  size_t input_token_len;
```

[↑ Back to docs](urldata_h_docs.md)

### `Bitmask`

```
struct auth {
  unsigned long want;  /* Bitmask set to the authentication methods wanted by
                          app (with CURLOPT_HTTPAUTH or CU...
```

[↑ Back to docs](urldata_h_docs.md)

### `Boolean`

```
/*
 * Boolean values that concerns this connection.
 */
```

[↑ Back to docs](urldata_h_docs.md)


## C

### `CAfile`

```
  char *CApath;          /* certificate dir (does not work on windows) */
  char *CAfile;          /* certificate to verify peer against */
  char *is...
```

[↑ Back to docs](urldata_h_docs.md)

### `CApath`

```
struct ssl_primary_config {
  char *CApath;          /* certificate dir (does not work on windows) */
  char *CAfile;          /* certificate to verif...
```

[↑ Back to docs](urldata_h_docs.md)

### `CCC`

```
  unsigned char ftpsslauth; /* what AUTH XXX to try: curl_ftpauth */
  unsigned char ftp_ccc;   /* FTP CCC options: curl_ftpccc */
  unsigned int acce...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNCHECK_`

```
  /* This function can perform various checks on the connection. See
     CONNCHECK_* for more information about the checks that can be performed,
   ...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNCHECK_ISDEAD`

```
#define CONNCHECK_NONE 0                 /* No checks */
#define CONNCHECK_ISDEAD (1<<0)          /* Check if the connection is dead. */
#define CONNC...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNCHECK_KEEPALIVE`

```
#define CONNCHECK_ISDEAD (1<<0)          /* Check if the connection is dead. */
#define CONNCHECK_KEEPALIVE (1<<1)       /* Perform any keepalive func...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNCHECK_NONE`

```

#define CONNCHECK_NONE 0                 /* No checks */
#define CONNCHECK_ISDEAD (1<<0)          /* Check if the connection is dead. */
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNECT`

```
  BIT(proxy_user_passwd); /* user+password for the proxy? */
  BIT(tunnel_proxy);  /* if CONNECT is used to "tunnel" through the proxy.
              ...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNRESULT_`

```
     CONNCHECK_* for more information about the checks that can be performed,
     and CONNRESULT_* for the results that can be returned. */
  unsigne...
```

[↑ Back to docs](urldata_h_docs.md)

### `CONNRESULT_DEAD`

```
#define CONNRESULT_NONE 0                /* No extra information. */
#define CONNRESULT_DEAD (1<<0)           /* The connection is dead. */

```

[↑ Back to docs](urldata_h_docs.md)

### `CONNRESULT_NONE`

```

#define CONNRESULT_NONE 0                /* No extra information. */
#define CONNRESULT_DEAD (1<<0)           /* The connection is dead. */
```

[↑ Back to docs](urldata_h_docs.md)

### `CONN_INUSE`

```
     multiplexing) and it cannot be used by another multi handle! */
#define CONN_INUSE(c) ((c)->easyq.size)

```

[↑ Back to docs](urldata_h_docs.md)

### `CONN_IS_PROXIED`

```
#ifdef CURL_DISABLE_PROXY
#define CONN_IS_PROXIED(x) 0
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `COOKIEFILE`

```
  struct curl_slist *cookielist; /* list of cookie files set by
                                    curl_easy_setopt(COOKIEFILE) calls */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urldata_h_docs.md)

### `CRL`

```
  char *pinned_key;
  char *CRLfile;         /* CRL to check certificate revocation */
  struct curl_blob *cert_blob;
```

[↑ Back to docs](urldata_h_docs.md)

### `CRLF`

```
  int os_errno;  /* filled in with errno whenever an error occurs */
  char *scratch; /* huge buffer[set.buffer_size*2] for upload CRLF replacing */
 ...
```

[↑ Back to docs](urldata_h_docs.md)

### `CRLFs`

```
#define CURL_DO_LINEEND_CONV
  /* for FTP downloads: how many CRLFs did we converted to LFs? */
  curl_off_t crlf_conversions;
```

[↑ Back to docs](urldata_h_docs.md)

### `CRLfile`

```
  char *pinned_key;
  char *CRLfile;         /* CRL to check certificate revocation */
  struct curl_blob *cert_blob;
```

[↑ Back to docs](urldata_h_docs.md)

### `CSeq`

```
  /* This RTSP state information survives requests and connections */
  long rtsp_next_client_CSeq; /* the session's next client CSeq */
  long rtsp_n...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLEASY_MAGIC_NUMBER`

```

#define CURLEASY_MAGIC_NUMBER 0xc0dedbadU
#ifdef DEBUGBUILD
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_`

```
#ifdef USE_ECH
/* CURLECH_ bits for the tls_ech option */
# define CURLECH_DISABLE    (1<<0)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_CLA_CFG`

```
# define CURLECH_HARD       (1<<3)
# define CURLECH_CLA_CFG    (1<<4)
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_DISABLE`

```
/* CURLECH_ bits for the tls_ech option */
# define CURLECH_DISABLE    (1<<0)
# define CURLECH_GREASE     (1<<1)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_ENABLE`

```
# define CURLECH_GREASE     (1<<1)
# define CURLECH_ENABLE     (1<<2)
# define CURLECH_HARD       (1<<3)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_GREASE`

```
# define CURLECH_DISABLE    (1<<0)
# define CURLECH_GREASE     (1<<1)
# define CURLECH_ENABLE     (1<<2)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLECH_HARD`

```
# define CURLECH_ENABLE     (1<<2)
# define CURLECH_HARD       (1<<3)
# define CURLECH_CLA_CFG    (1<<4)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLINFO_CERTINFO`

```
  struct curl_certinfo certs; /* info about the certs. Asked for with
                                 CURLOPT_CERTINFO / CURLINFO_CERTINFO */
  CURLp...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLMstate`

```

  CURLMstate mstate;  /* the handle's state */
  CURLcode result;   /* previous result */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_ALTSVC`

```
#ifndef CURL_DISABLE_ALTSVC
  STRING_ALTSVC,                /* CURLOPT_ALTSVC */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_CERTINFO`

```
  struct curl_certinfo certs; /* info about the certs. Asked for with
                                 CURLOPT_CERTINFO / CURLINFO_CERTINFO */
  CURLp...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_DIRLISTONLY`

```
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_FILE)
/* these protocols support CURLOPT_DIRLISTONLY */
#define CURL_LIST_ONLY_PROTOCOL 1
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_DOH_URL`

```
#ifndef CURL_DISABLE_DOH
  STRING_DOH,                   /* CURLOPT_DOH_URL */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_ECH_CONFIG`

```
#endif
  STRING_ECH_CONFIG,            /* CURLOPT_ECH_CONFIG */
  STRING_ECH_PUBLIC,            /* CURLOPT_ECH_PUBLIC */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_ECH_PUBLIC`

```
  STRING_ECH_CONFIG,            /* CURLOPT_ECH_CONFIG */
  STRING_ECH_PUBLIC,            /* CURLOPT_ECH_PUBLIC */

```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_FTP_USE_EPRT`

```
                         requests */
  BIT(ftp_use_eprt);  /* As set with CURLOPT_FTP_USE_EPRT, but if we find out
                         EPRT does ...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_FTP_USE_EPSV`

```
#ifndef CURL_DISABLE_FTP
  BIT(ftp_use_epsv);  /* As set with CURLOPT_FTP_USE_EPSV, but if we find out
                         EPSV does not work we ...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_GSSAPI_DELEGATION`

```
 /* GSS-API credential delegation, see the documentation of
    CURLOPT_GSSAPI_DELEGATION */
  unsigned char gssapi_delegation;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_HAPROXY_CLIENT_IP`

```
#ifndef CURL_DISABLE_PROXY
  STRING_HAPROXY_CLIENT_IP,     /* CURLOPT_HAPROXY_CLIENT_IP */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_HSTS`

```
#ifndef CURL_DISABLE_HSTS
  STRING_HSTS,                  /* CURLOPT_HSTS */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_HTTPAUTH`

```
  unsigned long want;  /* Bitmask set to the authentication methods wanted by
                          app (with CURLOPT_HTTPAUTH or CURLOPT_PROXYAUT...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_NOBODY`

```
                             location: */
  BIT(opt_no_body);    /* as set with CURLOPT_NOBODY */
  BIT(verbose);        /* output verbosity */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_PROXYAUTH`

```
  unsigned long want;  /* Bitmask set to the authentication methods wanted by
                          app (with CURLOPT_HTTPAUTH or CURLOPT_PROXYAUT...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_READDATA`

```
  curl_read_callback fread_func; /* read callback/function */
  void *in;                      /* CURLOPT_READDATA */
  CURLU *uh; /* URL handle for t...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_REQUEST_TARGET`

```
#endif
  STRING_TARGET,                /* CURLOPT_REQUEST_TARGET */
#ifndef CURL_DISABLE_DOH
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_SASL_AUTHZID`

```
#endif
  STRING_SASL_AUTHZID,          /* CURLOPT_SASL_AUTHZID */
#ifdef USE_ARES
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_SSL_OPTIONS`

```
  char *curves;          /* list of curves to use */
  unsigned char ssl_options;  /* the CURLOPT_SSL_OPTIONS bitmask */
  unsigned int version_max; /...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLOPT_WRITEDATA`

```
  char *errorbuffer; /* (Static) store failure messages in here */
  void *out;         /* CURLOPT_WRITEDATA */
  void *in_set;      /* CURLOPT_READDA...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_`

```
#ifdef USE_WEBSOCKETS
/* CURLPROTO_GOPHERS (29) is the highest publicly used protocol bit number,
 * the rest are internal information. If we use high...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_FTP`

```
                           CURLPROTO_WSS)
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_FTPS`

```
                           CURLPROTO_WSS)
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_GOPHERS`

```
#ifdef USE_WEBSOCKETS
/* CURLPROTO_GOPHERS (29) is the highest publicly used protocol bit number,
 * the rest are internal information. If we use high...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_HTTP`

```
   field. */
#define PROTO_FAMILY_HTTP (CURLPROTO_HTTP|CURLPROTO_HTTPS|CURLPROTO_WS| \
                           CURLPROTO_WSS)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_HTTPS`

```
   field. */
#define PROTO_FAMILY_HTTP (CURLPROTO_HTTP|CURLPROTO_HTTPS|CURLPROTO_WS| \
                           CURLPROTO_WSS)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_MASK`

```
   in the API */
#define CURLPROTO_MASK   (0x3ffffff)

```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_POP3`

```
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_POP3S`

```
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SCP`

```
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPROTO_SCP|CURLPROTO_SFTP)

```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SFTP`

```
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPROTO_SCP|CURLPROTO_SFTP)

```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SMB`

```
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SMBS`

```
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SMTP`

```
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_SMTPS`

```
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_WS`

```
 */
#define CURLPROTO_WS     (1<<30)
#define CURLPROTO_WSS    ((curl_prot_t)1<<31)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLPROTO_WSS`

```
#define CURLPROTO_WS     (1<<30)
#define CURLPROTO_WSS    ((curl_prot_t)1<<31)
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLRES_ASYNCH`

```

#if defined(CURLRES_ASYNCH) || !defined(CURL_DISABLE_DOH)
#define USE_CURL_ASYNC
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLU`

```
  void *in;                      /* CURLOPT_READDATA */
  CURLU *uh; /* URL handle for the current parsed URL */
  struct urlpieces up;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_CONN_HOST_DISPNAME`

```
#ifndef CURL_DISABLE_PROXY
#define CURL_CONN_HOST_DISPNAME(c) \
          ((c)->bits.socksproxy ? (c)->socks_proxy.host.dispname : \
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DEFAULT_PASSWORD`

```
#define CURL_DEFAULT_USER "anonymous"
#define CURL_DEFAULT_PASSWORD "ftp@example.com"

```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DEFAULT_USER`

```

#define CURL_DEFAULT_USER "anonymous"
#define CURL_DEFAULT_PASSWORD "ftp@example.com"
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_ALTSVC`

```
#endif
#ifndef CURL_DISABLE_ALTSVC
  STRING_ALTSVC,                /* CURLOPT_ALTSVC */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_AWS`

```
  STRING_SSL_EC_CURVES,
#ifndef CURL_DISABLE_AWS
  STRING_AWS_SIGV4, /* Parameters for V4 signature */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```
                               (contain zero bytes) */
#ifndef CURL_DISABLE_BINDLOCAL
  unsigned short localport; /* local port number to bind to */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_COOKIES`

```
#endif
#ifndef CURL_DISABLE_COOKIES
  struct curl_slist *cookielist; /* list of cookie files set by
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#ifndef CURL_DISABLE_DIGEST_AUTH
/* Struct used for Digest challenge-response authentication */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_DOH`

```
  BIT(tls_enable_alpn); /* TLS ALPN extension? */
#ifndef CURL_DISABLE_DOH
  BIT(doh);
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_FILE`

```
#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH) ||   \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_FILE)
/* these protocols support CURL...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_FORM_API`

```
  curl_mimepart *mimepost;
#ifndef CURL_DISABLE_FORM_API
  curl_mimepart *formp; /* storage for old API form-posting, allocated on
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_FTP`

```

#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH) ||   \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  STRING_HSTS,                  /* CURLOPT_HSTS */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_HTTP`

```
                                 this should be dealt with in pretransfer */
#ifndef CURL_DISABLE_HTTP
  curl_mimepart *mimepost;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_IMAP`

```
#endif
#ifndef CURL_DISABLE_IMAP
    struct imap_conn imapc;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_MIME`

```
  struct curl_httppost *httppost;  /* linked list of old POST data */
#if !defined(CURL_DISABLE_MIME) || !defined(CURL_DISABLE_FORM_API)
  curl_mimepa...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_MQTT`

```
#endif
#ifndef CURL_DISABLE_MQTT
    struct mqtt_conn mqtt;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_NETRC`

```
#endif
#ifndef CURL_DISABLE_NETRC
  BIT(netrc);         /* name+password provided by netrc */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_POP3`

```
#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH) ||   \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_FILE)
/* these protocols support CURL...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifdef CURL_DISABLE_PROXY
#define CONN_IS_PROXIED(x) 0
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_RTSP`

```
#endif
#ifndef CURL_DISABLE_RTSP
    struct rtsp_conn rtspc;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_SMB`

```
#endif
#ifndef CURL_DISABLE_SMB
    struct smb_conn smbc;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_SMTP`

```
#endif
#ifndef CURL_DISABLE_SMTP
    struct smtp_conn smtpc;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_TELNET`

```
#endif
#ifndef CURL_DISABLE_TELNET
  struct curl_slist *telnet_options; /* linked list of telnet options */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_TFTP`

```
#endif
#ifndef CURL_DISABLE_TFTP
    struct tftp_state_data *tftpc;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
  struct curl_trc_feat *feat; /* opt. trace feature transfer is part of */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_DO_LINEEND_CONV`

```
/* do FTP line-end conversions on most platforms */
#define CURL_DO_LINEEND_CONV
  /* for FTP downloads: how many CRLFs did we converted to LFs? */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_HTTP_VERSION`

```
                                    (ftp) */
  unsigned char alpn; /* APLN TLS negotiated protocol, a CURL_HTTP_VERSION*
                         valu...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_IPRESOLVE_`

```
#endif
  unsigned char ipver; /* the CURL_IPRESOLVE_* defines in the public header
                          file 0 - whatever, 1 - v2, 2 - v6 */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_LIST_ONLY_PROTOCOL`

```
/* these protocols support CURLOPT_DIRLISTONLY */
#define CURL_LIST_ONLY_PROTOCOL 1
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
   input easier and better. */
#define CURL_MAX_INPUT_LENGTH 8000000

```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_MAX_READ_SIZE`

```
#define READBUFFER_SIZE CURL_MAX_WRITE_SIZE
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
#define READBUFFER_MIN  1024
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_MAX_WRITE_SIZE`

```

#define READBUFFER_SIZE CURL_MAX_WRITE_SIZE
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_NETRC_OPTION`

```
#ifndef CURL_DISABLE_NETRC
  unsigned char use_netrc;        /* enum CURL_NETRC_OPTION values  */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_POLL_IN`

```
/* Polling requested by an easy handle.
 * `action` is CURL_POLL_IN, CURL_POLL_OUT or CURL_POLL_INOUT.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_POLL_INOUT`

```
/* Polling requested by an easy handle.
 * `action` is CURL_POLL_IN, CURL_POLL_OUT or CURL_POLL_INOUT.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_POLL_OUT`

```
/* Polling requested by an easy handle.
 * `action` is CURL_POLL_IN, CURL_POLL_OUT or CURL_POLL_INOUT.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_SOCKET_BAD`

```

  curl_socket_t sockfd;   /* socket to read from or CURL_SOCKET_BAD */
  curl_socket_t writesockfd; /* socket to write to, it may very
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_SSL_PEER_DNS`

```
typedef enum {
  CURL_SSL_PEER_DNS,
  CURL_SSL_PEER_IPV4,
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_SSL_PEER_IPV4`

```
  CURL_SSL_PEER_DNS,
  CURL_SSL_PEER_IPV4,
  CURL_SSL_PEER_IPV6
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_SSL_PEER_IPV6`

```
  CURL_SSL_PEER_IPV4,
  CURL_SSL_PEER_IPV6
} ssl_peer_type;
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_WANT_RECV`

```
/* transfer receive is not on PAUSE or HOLD */
#define CURL_WANT_RECV(data) \
  (((data)->req.keepon & KEEP_RECVBITS) == KEEP_RECV)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURL_WANT_SEND`

```
/* transfer wants to send is not PAUSE or HOLD */
#define CURL_WANT_SEND(data) \
  (((data)->req.keepon & KEEP_SENDBITS) == KEEP_SEND)
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLcode`

```
                            size_t len,               /* max amount to write */
                            CURLcode *err);           /* error to retu...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURLproxycode`

```
                                 CURLOPT_CERTINFO / CURLINFO_CERTINFO */
  CURLproxycode pxcode;
  BIT(timecond);  /* set to TRUE if the time conditio...
```

[↑ Back to docs](urldata_h_docs.md)

### `CURR_TIME`

```

#define CURR_TIME (5 + 1) /* 6 entries for 5 seconds */

```

[↑ Back to docs](urldata_h_docs.md)

### `Called`

```

  /* Called from the multi interface during the PROTOCONNECT phase, and it
     should then return a proper fd set */
```

[↑ Back to docs](urldata_h_docs.md)

### `Certificate`

```
  size_t max_ssl_sessions; /* SSL session id cache size */
  int ca_cache_timeout;  /* Certificate store cache timeout (seconds) */
};
```

[↑ Back to docs](urldata_h_docs.md)

### `Character`

```
 * the 'DynamicStatic' struct.
 * Character pointer fields point to dynamic storage, unless otherwise stated.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `Check`

```
#define CONNCHECK_NONE 0                 /* No checks */
#define CONNCHECK_ISDEAD (1<<0)          /* Check if the connection is dead. */
#define CONNC...
```

[↑ Back to docs](urldata_h_docs.md)

### `Common`

```
  void *rtp_out;     /* write RTP to this if non-NULL */
  /* Common RTSP header options */
  Curl_RtspReq rtspreq; /* RTSP request type */
```

[↑ Back to docs](urldata_h_docs.md)

### `Complement`

```

  /* Complement to setup_connection_internals(). This is done before the
     transfer "owns" the connection. */
```

[↑ Back to docs](urldata_h_docs.md)

### `ConnectBits`

```
 */
struct ConnectBits {
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](urldata_h_docs.md)

### `Connection`

```

  const struct Curl_handler *handler; /* Connection's protocol handler */
  const struct Curl_handler *given;   /* The protocol first given */
```

[↑ Back to docs](urldata_h_docs.md)

### `Consider`

```

#if defined(USE_KERBEROS5)    /* Consider moving some of the above GSS-API */
  struct kerberos5data krb5;  /* variables into the structure definitio...
```

[↑ Back to docs](urldata_h_docs.md)

### `Contains`

```
  /**** Fields set when inited and not modified again */
  curl_off_t connection_id; /* Contains a unique number to make it easier to
                ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Convenience`

```

/* Convenience defines for checking protocols or their SSL based version. Each
   protocol handler should only ever have a single CURLPROTO_ in its p...
```

[↑ Back to docs](urldata_h_docs.md)

### `CookieInfo`

```
#ifndef CURL_DISABLE_COOKIES
  struct CookieInfo *cookies;  /* the cookies, read from files and servers.
                                  NOTE that t...
```

[↑ Back to docs](urldata_h_docs.md)

### `Copied`

```
  curl_off_t infilesize; /* size of file to upload, -1 means unknown.
                            Copied from set.filesize at start of operation */
#i...
```

[↑ Back to docs](urldata_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `CredHandle`

```
#if defined(USE_WINDOWS_SSPI)
  CredHandle *credentials;
  CtxtHandle *context;
```

[↑ Back to docs](urldata_h_docs.md)

### `CtxtHandle`

```
  size_t input_token_len;
  CtxtHandle *http_context;
  /* copy of user/passwd used to make the identity for http_context.
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_HttpReq`

```
                                server involved in this request */
  unsigned char httpreq; /* Curl_HttpReq; what kind of HTTP request (if any)
      ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_RtspReq`

```
    RTSPREQ_LAST /* last in list */
} Curl_RtspReq;

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_async`

```
#define USE_CURL_ASYNC
struct Curl_async {
  char *hostname;
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_cfilter`

```
  Curl_send *send[2];
  struct Curl_cfilter *cfilter[2]; /* connection filters */
  struct {
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_data_prio_node`

```
#ifdef USE_NGHTTP2
struct Curl_data_prio_node {
  struct Curl_data_prio_node *next;
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_data_priority`

```
 */
struct Curl_data_priority {
#ifdef USE_NGHTTP2
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_datastream`

```
#ifdef USE_HYPER
typedef CURLcode (*Curl_datastream)(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_dns_entry`

```
  char *hostname;
  struct Curl_dns_entry *dns;
  struct thread_data *tdata;
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_easy`

```
/* return the count of bytes sent, or -1 on error */
typedef ssize_t (Curl_send)(struct Curl_easy *data,   /* transfer */
                            ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_expire`

```
#endif /* USE_OPENSSL */
  struct curltime expiretime; /* set this with Curl_expire() only */
  struct Curl_tree timenode; /* for the splay stuff */
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_handler`

```

struct Curl_handler {
  const char *scheme;        /* URL scheme name in lowercase */
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_hash`

```
struct Names {
  struct Curl_hash *hostcache;
  enum {
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_header_store`

```
  struct curl_header headerout[2]; /* for external purposes */
  struct Curl_header_store *prevhead; /* the latest added header */
  trailers_state tr...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_init_do`

```
  BIT(rangestringalloc); /* the range string is malloc()'ed */
  BIT(done); /* set to FALSE when Curl_init_do() is called and set to TRUE
            ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_initinfo`

```
 * Struct to keep statistical and informational data.
 * All variables in this struct must be initialized/reset in Curl_initinfo().
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_llist`

```
struct connectdata {
  struct Curl_llist_element bundle_node; /* conncache */

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_llist_element`

```
struct connectdata {
  struct Curl_llist_element bundle_node; /* conncache */

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_message`

```

  struct Curl_message msg; /* A single posted message. */

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_multi`

```

struct Curl_multi;    /* declared in multihandle.c */

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_recv`

```
/* return the count of bytes read, or -1 on error */
typedef ssize_t (Curl_recv)(struct Curl_easy *data,   /* transfer */
                            ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_sec_client_mech`

```
  void *app_data;
  const struct Curl_sec_client_mech *mech;
  struct sockaddr_in local_addr;
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_send`

```
/* return the count of bytes sent, or -1 on error */
typedef ssize_t (Curl_send)(struct Curl_easy *data,   /* transfer */
                            ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_share`

```
                                    by the easy interface */
  struct Curl_share *share;    /* Share, handles global variable mutexing */
#ifdef USE_L...
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_sockaddr_ex`

```
   * and NULLed by the connected socket filter (if there is one). */
  const struct Curl_sockaddr_ex *remote_addr;

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_ssl_session`

```

typedef void Curl_ssl_sessionid_dtor(void *sessionid, size_t idsize);

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_ssl_sessionid_dtor`

```

typedef void Curl_ssl_sessionid_dtor(void *sessionid, size_t idsize);

```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_transfer_keeper`

```
/*
 * Flags on the keepon member of the Curl_transfer_keeper
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `Curl_tree`

```
  struct curltime expiretime; /* set this with Curl_expire() only */
  struct Curl_tree timenode; /* for the splay stuff */
  struct Curl_llist timeou...
```

[↑ Back to docs](urldata_h_docs.md)


## D

### `DEBUGASSERT`

```
  (((x) && ((x)->magic == CURLEASY_MAGIC_NUMBER))? TRUE: \
  (DEBUGASSERT(!(x)), FALSE))
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `DEBUGBUILD`

```
#define CURLEASY_MAGIC_NUMBER 0xc0dedbadU
#ifdef DEBUGBUILD
/* On a debug build, we want to fail hard on easy handles that
```

[↑ Back to docs](urldata_h_docs.md)

### `DEFAULT_CONNCACHE_SIZE`

```

#define DEFAULT_CONNCACHE_SIZE 5

```

[↑ Back to docs](urldata_h_docs.md)

### `DEFINE`

```
#define DICT_MATCH3 "/FIND:"
#define DICT_DEFINE "/DEFINE:"
#define DICT_DEFINE2 "/D:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_DEFINE`

```
#define DICT_MATCH3 "/FIND:"
#define DICT_DEFINE "/DEFINE:"
#define DICT_DEFINE2 "/D:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_DEFINE2`

```
#define DICT_DEFINE "/DEFINE:"
#define DICT_DEFINE2 "/D:"
#define DICT_DEFINE3 "/LOOKUP:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_DEFINE3`

```
#define DICT_DEFINE2 "/D:"
#define DICT_DEFINE3 "/LOOKUP:"

```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_MATCH`

```

#define DICT_MATCH "/MATCH:"
#define DICT_MATCH2 "/M:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_MATCH2`

```
#define DICT_MATCH "/MATCH:"
#define DICT_MATCH2 "/M:"
#define DICT_MATCH3 "/FIND:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DICT_MATCH3`

```
#define DICT_MATCH2 "/M:"
#define DICT_MATCH3 "/FIND:"
#define DICT_DEFINE "/DEFINE:"
```

[↑ Back to docs](urldata_h_docs.md)

### `DNS`

```
typedef enum {
  CURL_SSL_PEER_DNS,
  CURL_SSL_PEER_IPV4,
```

[↑ Back to docs](urldata_h_docs.md)

### `DOH_PROBE_SLOTS`

```
  /* AFTER all slot definitions, establish how many we have */
  DOH_PROBE_SLOTS
};
```

[↑ Back to docs](urldata_h_docs.md)

### `DOH_PROBE_SLOT_FOOBAR_TXT`

```
  /* #ifdef WANT_DOH_FOOBAR_TXT */
  /*   DOH_PROBE_SLOT_FOOBAR_TXT, */
  /* #endif */
```

[↑ Back to docs](urldata_h_docs.md)

### `DOH_PROBE_SLOT_HTTPS`

```
#ifdef USE_HTTPSRR
  DOH_PROBE_SLOT_HTTPS = 2,     /* for HTTPS RR */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `DOH_PROBE_SLOT_IPADDR_V4`

```
   */
  DOH_PROBE_SLOT_IPADDR_V4 = 0, /* make 'V4' stand out for readability */
  DOH_PROBE_SLOT_IPADDR_V6 = 1, /* 'V6' likewise */
```

[↑ Back to docs](urldata_h_docs.md)

### `DOH_PROBE_SLOT_IPADDR_V6`

```
  DOH_PROBE_SLOT_IPADDR_V4 = 0, /* make 'V4' stand out for readability */
  DOH_PROBE_SLOT_IPADDR_V6 = 1, /* 'V6' likewise */

```

[↑ Back to docs](urldata_h_docs.md)

### `DOING`

```

  /* Called from the multi interface during the DOING phase, and it should
     then return a proper fd set */
```

[↑ Back to docs](urldata_h_docs.md)

### `DO_DONE`

```

  /* Called from the multi interface during the DO_DONE, PERFORM and
     WAITPERFORM phases, and it should then return a proper fd set. Not setting
```

[↑ Back to docs](urldata_h_docs.md)

### `DO_MORE`

```

  /* Called from the multi interface during the DO_MORE phase, and it should
     then return a proper fd set */
```

[↑ Back to docs](urldata_h_docs.md)

### `DWORD`

```
#endif
  DWORD status;
  CredHandle *credentials;
```

[↑ Back to docs](urldata_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `Default`

```

/* Default FTP/IMAP etc response timeout in milliseconds */
#define RESP_TIMEOUT (120*1000)
```

[↑ Back to docs](urldata_h_docs.md)

### `Despite`

```
  struct curl_slist *prequote; /* before the transfer, after type */
  /* Despite the name, ftp_create_missing_dirs is for FTP(S) and SFTP
     1 - cr...
```

[↑ Back to docs](urldata_h_docs.md)

### `Digest`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
/* Struct used for Digest challenge-response authentication */
struct digestdata {
```

[↑ Back to docs](urldata_h_docs.md)

### `DoH`

```
   handle. Only used for internally created transfers, like for example
   DoH. */
typedef int (*multidone_func)(struct Curl_easy *easy, CURLcode resu...
```

[↑ Back to docs](urldata_h_docs.md)

### `DynamicStatic`

```
 * 'struct UrlState' instead. The only exceptions MUST note the changes in
 * the 'DynamicStatic' struct.
 * Character pointer fields point to dynamic...
```

[↑ Back to docs](urldata_h_docs.md)

### `Dynamically`

```

  /* Dynamically allocated strings, MUST be freed before this struct is
     killed. */
```

[↑ Back to docs](urldata_h_docs.md)


## E

### `ECH`

```

#ifdef USE_ECH
/* CURLECH_ bits for the tls_ech option */
```

[↑ Back to docs](urldata_h_docs.md)

### `ENGINE`

```
#if defined(USE_OPENSSL)
  /* void instead of ENGINE to avoid bleeding OpenSSL into this header */
  void *engine;
```

[↑ Back to docs](urldata_h_docs.md)

### `EPRT`

```
                         requests */
  BIT(ftp_use_eprt);  /* As set with CURLOPT_FTP_USE_EPRT, but if we find out
                         EPRT does ...
```

[↑ Back to docs](urldata_h_docs.md)

### `EPSV`

```
#ifndef CURL_DISABLE_FTP
  BIT(ftp_use_epsv);  /* As set with CURLOPT_FTP_USE_EPSV, but if we find out
                         EPSV does not work we ...
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_100_TIMEOUT`

```
typedef enum {
  EXPIRE_100_TIMEOUT,
  EXPIRE_ASYNC_NAME,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_ALPN_EYEBALLS`

```
  EXPIRE_FTP_ACCEPT,
  EXPIRE_ALPN_EYEBALLS,
  EXPIRE_LAST /* not an actual timer, used as a marker only */
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_ASYNC_NAME`

```
  EXPIRE_100_TIMEOUT,
  EXPIRE_ASYNC_NAME,
  EXPIRE_CONNECTTIMEOUT,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_CONNECTTIMEOUT`

```
  EXPIRE_ASYNC_NAME,
  EXPIRE_CONNECTTIMEOUT,
  EXPIRE_DNS_PER_NAME, /* family1 */
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_DNS_PER_NAME`

```
  EXPIRE_CONNECTTIMEOUT,
  EXPIRE_DNS_PER_NAME, /* family1 */
  EXPIRE_DNS_PER_NAME2, /* family2 */
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_DNS_PER_NAME2`

```
  EXPIRE_DNS_PER_NAME, /* family1 */
  EXPIRE_DNS_PER_NAME2, /* family2 */
  EXPIRE_HAPPY_EYEBALLS_DNS, /* See asyn-ares.c */
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_FTP_ACCEPT`

```
  EXPIRE_QUIC,
  EXPIRE_FTP_ACCEPT,
  EXPIRE_ALPN_EYEBALLS,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_HAPPY_EYEBALLS`

```
  EXPIRE_DNS_PER_NAME2, /* family2 */
  EXPIRE_HAPPY_EYEBALLS_DNS, /* See asyn-ares.c */
  EXPIRE_HAPPY_EYEBALLS,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_HAPPY_EYEBALLS_DNS`

```
  EXPIRE_DNS_PER_NAME2, /* family2 */
  EXPIRE_HAPPY_EYEBALLS_DNS, /* See asyn-ares.c */
  EXPIRE_HAPPY_EYEBALLS,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_LAST`

```
  EXPIRE_ALPN_EYEBALLS,
  EXPIRE_LAST /* not an actual timer, used as a marker only */
} expire_id;
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_MULTI_PENDING`

```
  EXPIRE_HAPPY_EYEBALLS,
  EXPIRE_MULTI_PENDING,
  EXPIRE_RUN_NOW,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_QUIC`

```
  EXPIRE_TOOFAST,
  EXPIRE_QUIC,
  EXPIRE_FTP_ACCEPT,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_RUN_NOW`

```
  EXPIRE_MULTI_PENDING,
  EXPIRE_RUN_NOW,
  EXPIRE_SPEEDCHECK,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_SPEEDCHECK`

```
  EXPIRE_RUN_NOW,
  EXPIRE_SPEEDCHECK,
  EXPIRE_TIMEOUT,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_TIMEOUT`

```
  EXPIRE_SPEEDCHECK,
  EXPIRE_TIMEOUT,
  EXPIRE_TOOFAST,
```

[↑ Back to docs](urldata_h_docs.md)

### `EXPIRE_TOOFAST`

```
  EXPIRE_TIMEOUT,
  EXPIRE_TOOFAST,
  EXPIRE_QUIC,
```

[↑ Back to docs](urldata_h_docs.md)

### `Each`

```

/* Convenience defines for checking protocols or their SSL based version. Each
   protocol handler should only ever have a single CURLPROTO_ in its p...
```

[↑ Back to docs](urldata_h_docs.md)

### `Enable`

```
                         requests */
  BIT(ftp_use_data_ssl); /* Enabled SSL for the data connection */
  BIT(ftp_use_control_ssl); /* Enabled SSL for...
```

[↑ Back to docs](urldata_h_docs.md)

### `Enabled`

```
                         requests */
  BIT(ftp_use_data_ssl); /* Enabled SSL for the data connection */
  BIT(ftp_use_control_ssl); /* Enabled SSL for...
```

[↑ Back to docs](urldata_h_docs.md)

### `Encoding`

```
  STRING_BINDHOST,        /* local address to use */
  STRING_ENCODING,        /* Accept-Encoding string */
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](urldata_h_docs.md)

### `Even`

```
   The size was 16KB for many years but was bumped to 64KB because it makes
   libcurl able to do significantly faster uploads in some circumstances. ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Expect`

```
  * enters the "readwrite" loop, e.g. when a timer fires.
  * This is used in HTTP for 'Expect: 100-continue' waiting. */
#define KEEP_SEND_TIMED (1<<...
```

[↑ Back to docs](urldata_h_docs.md)

### `Explicit`

```
enum doh_slots {
  /* Explicit values for first two symbols so as to match hard-coded
   * constants in existing code
```

[↑ Back to docs](urldata_h_docs.md)

### `Extra`

```
                            non-TLS name of the protocol this is */
  unsigned int flags;     /* Extra particular characteristics, see PROTOPT_* */

```

[↑ Back to docs](urldata_h_docs.md)


## F

### `FALSE`

```
  (((x) && ((x)->magic == CURLEASY_MAGIC_NUMBER))? TRUE: \
  (DEBUGASSERT(!(x)), FALSE))
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `FILE`

```
#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH) ||   \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_FILE)
/* these protocols support CURL...
```

[↑ Back to docs](urldata_h_docs.md)

### `FIND`

```
#define DICT_MATCH2 "/M:"
#define DICT_MATCH3 "/FIND:"
#define DICT_DEFINE "/DEFINE:"
```

[↑ Back to docs](urldata_h_docs.md)

### `FIRSTSOCKET`

```

#define FIRSTSOCKET     0
#define SECONDARYSOCKET 1
```

[↑ Back to docs](urldata_h_docs.md)

### `FTP`

```

#define PORT_FTP 21
#define PORT_FTPS 990
```

[↑ Back to docs](urldata_h_docs.md)

### `Fast`

```
  BIT(multiplex); /* connection is multiplexed */
  BIT(tcp_fastopen); /* use TCP Fast Open */
  BIT(tls_enable_alpn); /* TLS ALPN extension? */
```

[↑ Back to docs](urldata_h_docs.md)

### `Fields`

```

  /**** Fields set when inited and not modified again */
  curl_off_t connection_id; /* Contains a unique number to make it easier to
```

[↑ Back to docs](urldata_h_docs.md)

### `First`

```
struct Curl_easy {
  /* First a simple identifier to easier detect if a user mix up this easy
     handle with a multi handle. Set this to CURLEASY_MA...
```

[↑ Back to docs](urldata_h_docs.md)

### `Flag`

```
/*
 * Flags on the keepon member of the Curl_transfer_keeper
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `Flags`

```
/*
 * Flags on the keepon member of the Curl_transfer_keeper
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `For`

```
  /* If the curl_do() function is better made in two halves, this
   * curl_do_more() function will be called afterwards, if set. For example
   * for...
```

[↑ Back to docs](urldata_h_docs.md)


## G

### `GOOD_EASY_HANDLE`

```
 * us early warning on things only discovered by valgrind otherwise. */
#define GOOD_EASY_HANDLE(x) \
  (((x) && ((x)->magic == CURLEASY_MAGIC_NUMBER)...
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS`

```

#ifdef HAVE_GSSAPI
# ifdef HAVE_GSSGNU
```

[↑ Back to docs](urldata_h_docs.md)

### `GSSAPI`

```

#ifdef HAVE_GSSAPI
# ifdef HAVE_GSSGNU
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS_AUTHDONE`

```
  GSS_AUTHSENT,
  GSS_AUTHDONE,
  GSS_AUTHSUCC
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS_AUTHNONE`

```
typedef enum {
  GSS_AUTHNONE,
  GSS_AUTHRECV,
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS_AUTHRECV`

```
  GSS_AUTHNONE,
  GSS_AUTHRECV,
  GSS_AUTHSENT,
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS_AUTHSENT`

```
  GSS_AUTHRECV,
  GSS_AUTHSENT,
  GSS_AUTHDONE,
```

[↑ Back to docs](urldata_h_docs.md)

### `GSS_AUTHSUCC`

```
  GSS_AUTHDONE,
  GSS_AUTHSUCC
} curlnegotiate;
```

[↑ Back to docs](urldata_h_docs.md)

### `Gsasl`

```
struct gsasldata {
  Gsasl *ctx;
  Gsasl_session *client;
```

[↑ Back to docs](urldata_h_docs.md)

### `Gsasl_session`

```
  Gsasl *ctx;
  Gsasl_session *client;
};
```

[↑ Back to docs](urldata_h_docs.md)


## H

### `HAProxy`

```
#ifndef CURL_DISABLE_PROXY
  BIT(haproxyprotocol); /* whether to send HAProxy PROXY protocol v1
                           header */
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_GSSAPI`

```

#ifdef HAVE_GSSAPI
# ifdef HAVE_GSSGNU
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_GSSAPI_GSSAPI_GENERIC_H`

```
# endif
# ifdef HAVE_GSSAPI_GSSAPI_GENERIC_H
#  include <gssapi/gssapi_generic.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_GSSAPI_GSSAPI_H`

```
#  include <gss.h>
# elif defined HAVE_GSSAPI_GSSAPI_H
#  include <gssapi/gssapi.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_GSSGNU`

```
#ifdef HAVE_GSSAPI
# ifdef HAVE_GSSGNU
#  include <gss.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_NETINET_IN6_H`

```
#endif
#ifdef HAVE_NETINET_IN6_H
#include <netinet/in6.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `HAVE_SIGNAL`

```
  int requests; /* request counter: redirects + authentication retakes */
#ifdef HAVE_SIGNAL
  /* storage for the previous bag^H^H^HSIGPIPE signal han...
```

[↑ Back to docs](urldata_h_docs.md)

### `HCACHE_MULTI`

```
    HCACHE_NONE,    /* not pointing to anything */
    HCACHE_MULTI,   /* points to a shared one in the multi handle */
    HCACHE_SHARED   /* points ...
```

[↑ Back to docs](urldata_h_docs.md)

### `HCACHE_NONE`

```
  enum {
    HCACHE_NONE,    /* not pointing to anything */
    HCACHE_MULTI,   /* points to a shared one in the multi handle */
```

[↑ Back to docs](urldata_h_docs.md)

### `HCACHE_SHARED`

```
    HCACHE_MULTI,   /* points to a shared one in the multi handle */
    HCACHE_SHARED   /* points to a shared one in a shared object */
  } hostcache...
```

[↑ Back to docs](urldata_h_docs.md)

### `HEADER_CURL_URLDATA_H`

```
#ifndef HEADER_CURL_URLDATA_H
#define HEADER_CURL_URLDATA_H
```

[↑ Back to docs](urldata_h_docs.md)

### `HOLD`

```
#define KEEP_SEND (1<<1)     /* there is or may be data to write */
#define KEEP_RECV_HOLD (1<<2) /* when set, no reading should be done but there
   ...
```

[↑ Back to docs](urldata_h_docs.md)

### `HOME`

```
  STRING_NETRC_FILE,      /* if not NULL, use this instead of trying to find
                             $HOME/.netrc */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `HSIGPIPE`

```
#ifdef HAVE_SIGNAL
  /* storage for the previous bag^H^H^HSIGPIPE signal handler :-) */
  void (*prev_signal)(int sig);
```

[↑ Back to docs](urldata_h_docs.md)

### `HSTS`

```
  struct dynbuf headerb; /* buffer to store headers in */
  struct curl_slist *hstslist; /* list of HSTS files set by
                                ...
```

[↑ Back to docs](urldata_h_docs.md)

### `HTTP`

```
#define PORT_TELNET 23
#define PORT_HTTP 80
#define PORT_HTTPS 443
```

[↑ Back to docs](urldata_h_docs.md)

### `HTTPS`

```
#define PORT_HTTP 80
#define PORT_HTTPS 443
#define PORT_DICT 2628
```

[↑ Back to docs](urldata_h_docs.md)

### `Here`

```

/* Here follows boolean settings that define how to behave during
   this session. They are STATIC, set by libcurl users or at least initially
```

[↑ Back to docs](urldata_h_docs.md)


## I

### `IDN`

```
  char *rawalloc; /* allocated "raw" version of the name */
  char *encalloc; /* allocated IDN-encoded version of the name */
  char *name;     /* nam...
```

[↑ Back to docs](urldata_h_docs.md)

### `IMAP`

```
#define PORT_SSH 22
#define PORT_IMAP 143
#define PORT_IMAPS 993
```

[↑ Back to docs](urldata_h_docs.md)

### `IPv6`

```

/* length of longest IPv6 address string including the trailing null */
#define MAX_IPADR_LEN sizeof("ffff:ffff:ffff:ffff:ffff:ffff:255.255.255.255")
```

[↑ Back to docs](urldata_h_docs.md)

### `IS_MIME_POST`

```
#ifndef CURL_DISABLE_MIME
#define IS_MIME_POST(a) ((a)->set.mimepost.kind != MIMEKIND_NONE)
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `Information`

```
  struct PureInfo info;        /* stats, reports and info data */
  struct curl_tlssessioninfo tsi; /* Information about the TLS session, only
       ...
```

[↑ Back to docs](urldata_h_docs.md)


## K

### `KEEP_NONE`

```

#define KEEP_NONE  0
#define KEEP_RECV  (1<<0)     /* there is or may be data to read */
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_RECV`

```
#define KEEP_NONE  0
#define KEEP_RECV  (1<<0)     /* there is or may be data to read */
#define KEEP_SEND (1<<1)     /* there is or may be data to wr...
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_RECVBITS`

```

#define KEEP_RECVBITS (KEEP_RECV | KEEP_RECV_HOLD | KEEP_RECV_PAUSE)
#define KEEP_SENDBITS (KEEP_SEND | KEEP_SEND_HOLD | KEEP_SEND_PAUSE)
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_RECV_HOLD`

```
#define KEEP_SEND (1<<1)     /* there is or may be data to write */
#define KEEP_RECV_HOLD (1<<2) /* when set, no reading should be done but there
   ...
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_RECV_PAUSE`

```
                                  might still be data to write */
#define KEEP_RECV_PAUSE (1<<4) /* reading is paused */
#define KEEP_SEND_PAUSE (1<<5...
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_SEND`

```
#define KEEP_RECV  (1<<0)     /* there is or may be data to read */
#define KEEP_SEND (1<<1)     /* there is or may be data to write */
#define KEEP_R...
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_SENDBITS`

```
#define KEEP_RECVBITS (KEEP_RECV | KEEP_RECV_HOLD | KEEP_RECV_PAUSE)
#define KEEP_SENDBITS (KEEP_SEND | KEEP_SEND_HOLD | KEEP_SEND_PAUSE)

```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_SEND_HOLD`

```
                                 might still be data to read */
#define KEEP_SEND_HOLD (1<<3) /* when set, no writing should be done but there
       ...
```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_SEND_PAUSE`

```
#define KEEP_RECV_PAUSE (1<<4) /* reading is paused */
#define KEEP_SEND_PAUSE (1<<5) /* writing is paused */

```

[↑ Back to docs](urldata_h_docs.md)

### `KEEP_SEND_TIMED`

```

/* KEEP_SEND_TIMED is set when the transfer should attempt sending
 * at timer (or other) events. A transfer waiting on a timer will
```

[↑ Back to docs](urldata_h_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `Kerberos`

```

/* Struct used for GSSAPI (Kerberos V5) authentication */
#if defined(USE_KERBEROS5)
```

[↑ Back to docs](urldata_h_docs.md)


## L

### `LFs`

```
#define CURL_DO_LINEEND_CONV
  /* for FTP downloads: how many CRLFs did we converted to LFs? */
  curl_off_t crlf_conversions;
```

[↑ Back to docs](urldata_h_docs.md)

### `LIBCURL_NAME`

```

#define LIBCURL_NAME "libcurl"

```

[↑ Back to docs](urldata_h_docs.md)

### `LONG_MAX`

```
     in log output.
     This may wrap around after LONG_MAX to 0 again, so it
     has no uniqueness guarantee for very large processings. */
```

[↑ Back to docs](urldata_h_docs.md)

### `LOOKUP`

```
#define DICT_DEFINE2 "/D:"
#define DICT_DEFINE3 "/LOOKUP:"

```

[↑ Back to docs](urldata_h_docs.md)

### `Last`

```
  } shutdown;
  /* Last pollset used in connection shutdown. Used to detect changes
   * for multi_socket API. */
```

[↑ Back to docs](urldata_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `List`

```

  struct Curl_llist easyq;    /* List of easy handles using this connection */

```

[↑ Back to docs](urldata_h_docs.md)

### `Location`

```
     if set, this should be the hostname that we will sent authorization to,
     no else. Used to make Location: following not keep sending user+pass...
```

[↑ Back to docs](urldata_h_docs.md)


## M

### `MAGIC`

```

#define CURLEASY_MAGIC_NUMBER 0xc0dedbadU
#ifdef DEBUGBUILD
```

[↑ Back to docs](urldata_h_docs.md)

### `MATCH`

```

#define DICT_MATCH "/MATCH:"
#define DICT_MATCH2 "/M:"
```

[↑ Back to docs](urldata_h_docs.md)

### `MAX_IPADR_LEN`

```
/* length of longest IPv6 address string including the trailing null */
#define MAX_IPADR_LEN sizeof("ffff:ffff:ffff:ffff:ffff:ffff:255.255.255.255")

```

[↑ Back to docs](urldata_h_docs.md)

### `MAX_SOCKSPEREASYHANDLE`

```
struct easy_pollset {
  curl_socket_t sockets[MAX_SOCKSPEREASYHANDLE];
  unsigned int num;
```

[↑ Back to docs](urldata_h_docs.md)

### `MAY`

```

  /* This function *MAY* be set to a protocol-dependent function that is run
   * after the connect() and everything is done, as a step in the connec...
```

[↑ Back to docs](urldata_h_docs.md)

### `MIME`

```
  struct curl_httppost *httppost;  /* linked list of old POST data */
#if !defined(CURL_DISABLE_MIME) || !defined(CURL_DISABLE_FORM_API)
  curl_mimepa...
```

[↑ Back to docs](urldata_h_docs.md)

### `MIMEKIND_NONE`

```
#ifndef CURL_DISABLE_MIME
#define IS_MIME_POST(a) ((a)->set.mimepost.kind != MIMEKIND_NONE)
#else
```

[↑ Back to docs](urldata_h_docs.md)

### `MKD`

```
     1 - create directories that do not exist
     2 - the same but also allow MKD to fail once
  */
```

[↑ Back to docs](urldata_h_docs.md)

### `MSDOS`

```
  char *most_recent_ftp_entrypath;
#if !defined(_WIN32) && !defined(MSDOS) && !defined(__EMX__)
/* do FTP line-end conversions on most platforms */
```

[↑ Back to docs](urldata_h_docs.md)

### `MUST`

```

  /* These two functions MUST be set to be protocol dependent */
  CURLcode (*do_it)(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](urldata_h_docs.md)

### `Max`

```

/* Max string input length is a precaution against abuse and to detect junk
   input easier and better. */
```

[↑ Back to docs](urldata_h_docs.md)

### `Maximum`

```
                          file 0 - whatever, 1 - v2, 2 - v6 */
  curl_off_t max_filesize; /* Maximum file size to download */
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](urldata_h_docs.md)


## N

### `NEC`

```
  BIT(proxy_user_passwd); /* user+password for the proxy? */
  BIT(tunnel_proxy);  /* if CONNECT is used to "tunnel" through the proxy.
              ...
```

[↑ Back to docs](urldata_h_docs.md)

### `NOT`

```
                                       username and password */
#define PROTOPT_NOTCPPROXY (1<<14) /* this protocol cannot proxy over TCP */

```

[↑ Back to docs](urldata_h_docs.md)

### `NOTE`

```
  struct CookieInfo *cookies;  /* the cookies, read from files and servers.
                                  NOTE that the 'cookie' field in the
    ...
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLM`

```
typedef enum {
  NTLMSTATE_NONE,
  NTLMSTATE_TYPE1,
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLMSTATE_LAST`

```
  NTLMSTATE_TYPE3,
  NTLMSTATE_LAST
} curlntlm;
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLMSTATE_NONE`

```
typedef enum {
  NTLMSTATE_NONE,
  NTLMSTATE_TYPE1,
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLMSTATE_TYPE1`

```
  NTLMSTATE_NONE,
  NTLMSTATE_TYPE1,
  NTLMSTATE_TYPE2,
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLMSTATE_TYPE2`

```
  NTLMSTATE_TYPE1,
  NTLMSTATE_TYPE2,
  NTLMSTATE_TYPE3,
```

[↑ Back to docs](urldata_h_docs.md)

### `NTLMSTATE_TYPE3`

```
  NTLMSTATE_TYPE2,
  NTLMSTATE_TYPE3,
  NTLMSTATE_LAST
```

[↑ Back to docs](urldata_h_docs.md)

### `NULL`

```
/* On a debug build, we want to fail hard on easy handles that
 * are not NULL, but no longer have the MAGIC touch. This gives
 * us early warning on ...
```

[↑ Back to docs](urldata_h_docs.md)

### `NULLed`

```
  /* 'remote_addr' is the particular IP we connected to. it is owned, set
   * and NULLed by the connected socket filter (if there is one). */
  const...
```

[↑ Back to docs](urldata_h_docs.md)

### `Names`

```

struct Names {
  struct Curl_hash *hostcache;
```

[↑ Back to docs](urldata_h_docs.md)

### `Negotiate`

```

/* Struct used for Negotiate (SPNEGO) authentication */
#ifdef USE_SPNEGO
```

[↑ Back to docs](urldata_h_docs.md)

### `Not`

```
  /* Called from the multi interface during the DO_DONE, PERFORM and
     WAITPERFORM phases, and it should then return a proper fd set. Not setting
 ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Note`

```
  /* Array with the plain socket numbers this handle takes care of, in no
     particular order. Note that all sockets are added to the sockhash, wher...
```

[↑ Back to docs](urldata_h_docs.md)


## O

### `OAUTH2`

```
  char *sasl_authzid;     /* authorization identity string, allocated */
  char *oauth_bearer; /* OAUTH2 bearer, allocated */
  struct curltime now;  ...
```

[↑ Back to docs](urldata_h_docs.md)

### `OLD`

```
#define KEEP_SEND (1<<1)     /* there is or may be data to write */
#define KEEP_RECV_HOLD (1<<2) /* when set, no reading should be done but there
   ...
```

[↑ Back to docs](urldata_h_docs.md)

### `OM_uint32`

```
#ifdef HAVE_GSSAPI
  OM_uint32 status;
  gss_ctx_id_t context;
```

[↑ Back to docs](urldata_h_docs.md)

### `One`

```
/*
 * One instance for each timeout an easy handle can set.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `Only`

```
/* callback that gets called when this easy handle is completed within a multi
   handle. Only used for internally created transfers, like for example...
```

[↑ Back to docs](urldata_h_docs.md)

### `Open`

```
  BIT(multiplex); /* connection is multiplexed */
  BIT(tcp_fastopen); /* use TCP Fast Open */
  BIT(tls_enable_alpn); /* TLS ALPN extension? */
```

[↑ Back to docs](urldata_h_docs.md)

### `OpenSSL`

```
#if defined(USE_OPENSSL)
  /* void instead of ENGINE to avoid bleeding OpenSSL into this header */
  void *engine;
```

[↑ Back to docs](urldata_h_docs.md)


## P

### `PASS`

```
#define CURL_DEFAULT_USER "anonymous"
#define CURL_DEFAULT_PASSWORD "ftp@example.com"

```

[↑ Back to docs](urldata_h_docs.md)

### `PASV`

```
   * curl_do_more() function will be called afterwards, if set. For example
   * for doing the FTP stuff after the PASV/PORT command.
   */
```

[↑ Back to docs](urldata_h_docs.md)

### `PAUSE`

```
                                  might still be data to write */
#define KEEP_RECV_PAUSE (1<<4) /* reading is paused */
#define KEEP_SEND_PAUSE (1<<5...
```

[↑ Back to docs](urldata_h_docs.md)

### `PEM`

```
  void *fsslctxp;        /* parameter for call back */
  char *cert_type; /* format for certificate (default: PEM)*/
  char *key; /* private key filen...
```

[↑ Back to docs](urldata_h_docs.md)

### `PERFORM`

```

  /* Called from the multi interface during the DO_DONE, PERFORM and
     WAITPERFORM phases, and it should then return a proper fd set. Not setting
```

[↑ Back to docs](urldata_h_docs.md)

### `POLLOUTs`

```
 * at timer (or other) events. A transfer waiting on a timer will
  * remove KEEP_SEND to suppress POLLOUTs of the connection.
  * Adding KEEP_SEND_TI...
```

[↑ Back to docs](urldata_h_docs.md)

### `POP3`

```
#define PORT_IMAPS 993
#define PORT_POP3 110
#define PORT_POP3S 995
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT`

```

#define PORT_FTP 21
#define PORT_FTPS 990
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_DICT`

```
#define PORT_HTTPS 443
#define PORT_DICT 2628
#define PORT_LDAP 389
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_FTP`

```

#define PORT_FTP 21
#define PORT_FTPS 990
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_FTPS`

```
#define PORT_FTP 21
#define PORT_FTPS 990
#define PORT_TELNET 23
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_GOPHER`

```
#define PORT_RTMPS PORT_HTTPS
#define PORT_GOPHER 70
#define PORT_MQTT 1883
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_HTTP`

```
#define PORT_TELNET 23
#define PORT_HTTP 80
#define PORT_HTTPS 443
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_HTTPS`

```
#define PORT_HTTP 80
#define PORT_HTTPS 443
#define PORT_DICT 2628
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_IMAP`

```
#define PORT_SSH 22
#define PORT_IMAP 143
#define PORT_IMAPS 993
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_IMAPS`

```
#define PORT_IMAP 143
#define PORT_IMAPS 993
#define PORT_POP3 110
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_LDAP`

```
#define PORT_DICT 2628
#define PORT_LDAP 389
#define PORT_LDAPS 636
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_LDAPS`

```
#define PORT_LDAP 389
#define PORT_LDAPS 636
#define PORT_TFTP 69
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_MQTT`

```
#define PORT_GOPHER 70
#define PORT_MQTT 1883

```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_POP3`

```
#define PORT_IMAPS 993
#define PORT_POP3 110
#define PORT_POP3S 995
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_POP3S`

```
#define PORT_POP3 110
#define PORT_POP3S 995
#define PORT_SMB 445
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_RTMP`

```
#define PORT_RTSP 554
#define PORT_RTMP 1935
#define PORT_RTMPT PORT_HTTP
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_RTMPS`

```
#define PORT_RTMPT PORT_HTTP
#define PORT_RTMPS PORT_HTTPS
#define PORT_GOPHER 70
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_RTMPT`

```
#define PORT_RTMP 1935
#define PORT_RTMPT PORT_HTTP
#define PORT_RTMPS PORT_HTTPS
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_RTSP`

```
#define PORT_SMTPS 465 /* sometimes called SSMTP */
#define PORT_RTSP 554
#define PORT_RTMP 1935
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_SMB`

```
#define PORT_POP3S 995
#define PORT_SMB 445
#define PORT_SMBS 445
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_SMBS`

```
#define PORT_SMB 445
#define PORT_SMBS 445
#define PORT_SMTP 25
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_SMTP`

```
#define PORT_SMBS 445
#define PORT_SMTP 25
#define PORT_SMTPS 465 /* sometimes called SSMTP */
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_SMTPS`

```
#define PORT_SMTP 25
#define PORT_SMTPS 465 /* sometimes called SSMTP */
#define PORT_RTSP 554
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_SSH`

```
#define PORT_TFTP 69
#define PORT_SSH 22
#define PORT_IMAP 143
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_TELNET`

```
#define PORT_FTPS 990
#define PORT_TELNET 23
#define PORT_HTTP 80
```

[↑ Back to docs](urldata_h_docs.md)

### `PORT_TFTP`

```
#define PORT_LDAPS 636
#define PORT_TFTP 69
#define PORT_SSH 22
```

[↑ Back to docs](urldata_h_docs.md)

### `POST`

```

  STRING_COPYPOSTFIELDS,  /* if POST, set the fields' values here */

```

[↑ Back to docs](urldata_h_docs.md)

### `POSTs`

```
#endif
  char keep_post;     /* keep POSTs as POSTs after a 30x request; each
                         bit represents a request, from 301 to 303 */
```

[↑ Back to docs](urldata_h_docs.md)

### `PRET`

```
  BIT(ftp_use_eprt);     /* if EPRT is to be attempted or not */
  BIT(ftp_use_pret);     /* if PRET is to be used before PASV or not */
  BIT(ftp_ski...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOCONNECT`

```

  /* Called from the multi interface during the PROTOCONNECT phase, and it
     should then return a proper fd set */
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_`

```
                            non-TLS name of the protocol this is */
  unsigned int flags;     /* Extra particular characteristics, see PROTOPT_* */

```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_ALPN`

```
                                          request instead of per connection */
#define PROTOPT_ALPN (1<<8) /* set ALPN for this */
/* (1<<9) was PROTO...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_CLOSEACTION`

```
#define PROTOPT_DUAL (1<<1)        /* this protocol uses two connections */
#define PROTOPT_CLOSEACTION (1<<2) /* need action before socket close */
/...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_CREDSPERREQUEST`

```
                                       URL query strings (?foo=bar) ! */
#define PROTOPT_CREDSPERREQUEST (1<<7) /* requires login credentials per
    ...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_DIRLOCK`

```
*/
#define PROTOPT_DIRLOCK (1<<3)
#define PROTOPT_NONETWORK (1<<4)   /* protocol does not use the network! */
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_DUAL`

```
#define PROTOPT_SSL (1<<0)         /* uses SSL */
#define PROTOPT_DUAL (1<<1)        /* this protocol uses two connections */
#define PROTOPT_CLOSEACT...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_NEEDSPWD`

```
#define PROTOPT_NONETWORK (1<<4)   /* protocol does not use the network! */
#define PROTOPT_NEEDSPWD (1<<5)    /* needs a password, and if none is set...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_NONE`

```

#define PROTOPT_NONE 0             /* nothing extra */
#define PROTOPT_SSL (1<<0)         /* uses SSL */
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_NONETWORK`

```
#define PROTOPT_DIRLOCK (1<<3)
#define PROTOPT_NONETWORK (1<<4)   /* protocol does not use the network! */
#define PROTOPT_NEEDSPWD (1<<5)    /* needs...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_NOTCPPROXY`

```
                                       username and password */
#define PROTOPT_NOTCPPROXY (1<<14) /* this protocol cannot proxy over TCP */

```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_NOURLQUERY`

```
                                      gets a default */
#define PROTOPT_NOURLQUERY (1<<6)   /* protocol cannot handle
                                ...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_PROXY_AS_HTTP`

```
                                      of the URL */
#define PROTOPT_PROXY_AS_HTTP (1<<11) /* allow this non-HTTP scheme over a
                       ...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_SSL`

```
#define PROTOPT_NONE 0             /* nothing extra */
#define PROTOPT_SSL (1<<0)         /* uses SSL */
#define PROTOPT_DUAL (1<<1)        /* this pr...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_STREAM`

```
#define PROTOPT_ALPN (1<<8) /* set ALPN for this */
/* (1<<9) was PROTOPT_STREAM, now free */
#define PROTOPT_URLOPTIONS (1<<10) /* allow options part...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_URLOPTIONS`

```
/* (1<<9) was PROTOPT_STREAM, now free */
#define PROTOPT_URLOPTIONS (1<<10) /* allow options part in the userinfo field
                             ...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_USERPWDCTRL`

```
#define PROTOPT_WILDCARD (1<<12) /* protocol supports wildcard matching */
#define PROTOPT_USERPWDCTRL (1<<13) /* Allow "control bytes" (< 32 ascii) i...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTOPT_WILDCARD`

```
                                         this protocol and act as a gateway */
#define PROTOPT_WILDCARD (1<<12) /* protocol supports wildcard matching...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_FTP`

```
                           CURLPROTO_WSS)
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_HTTP`

```
   field. */
#define PROTO_FAMILY_HTTP (CURLPROTO_HTTP|CURLPROTO_HTTPS|CURLPROTO_WS| \
                           CURLPROTO_WSS)
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_POP3`

```
#define PROTO_FAMILY_FTP  (CURLPROTO_FTP|CURLPROTO_FTPS)
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_SMB`

```
#define PROTO_FAMILY_POP3 (CURLPROTO_POP3|CURLPROTO_POP3S)
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_SMTP`

```
#define PROTO_FAMILY_SMB  (CURLPROTO_SMB|CURLPROTO_SMBS)
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPRO...
```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_FAMILY_SSH`

```
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPROTO_SCP|CURLPROTO_SFTP)

```

[↑ Back to docs](urldata_h_docs.md)

### `PROTO_TYPE_SMALL`

```
/* This should be undefined once we need bit 32 or higher */
#define PROTO_TYPE_SMALL

```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_CLEAR`

```
  PROT_NONE, /* first in list */
  PROT_CLEAR,
  PROT_SAFE,
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_CMD`

```
  PROT_PRIVATE,
  PROT_CMD,
  PROT_LAST /* last in list */
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_CONFIDENTIAL`

```
  PROT_SAFE,
  PROT_CONFIDENTIAL,
  PROT_PRIVATE,
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_LAST`

```
  PROT_CMD,
  PROT_LAST /* last in list */
};
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_NONE`

```
enum protection_level {
  PROT_NONE, /* first in list */
  PROT_CLEAR,
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_PRIVATE`

```
  PROT_CONFIDENTIAL,
  PROT_PRIVATE,
  PROT_CMD,
```

[↑ Back to docs](urldata_h_docs.md)

### `PROT_SAFE`

```
  PROT_CLEAR,
  PROT_SAFE,
  PROT_CONFIDENTIAL,
```

[↑ Back to docs](urldata_h_docs.md)

### `PROXY`

```

#ifdef CURL_DISABLE_PROXY
#define CONN_IS_PROXIED(x) 0
```

[↑ Back to docs](urldata_h_docs.md)

### `PSL`

```
  struct Curl_share *share;    /* Share, handles global variable mutexing */
#ifdef USE_LIBPSL
  struct PslCache *psl;        /* The associated PSL ca...
```

[↑ Back to docs](urldata_h_docs.md)

### `Parameters`

```
#ifndef CURL_DISABLE_AWS
  STRING_AWS_SIGV4, /* Parameters for V4 signature */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `Perform`

```
#define CONNCHECK_ISDEAD (1<<0)          /* Check if the connection is dead. */
#define CONNCHECK_KEEPALIVE (1<<1)       /* Perform any keepalive func...
```

[↑ Back to docs](urldata_h_docs.md)

### `Points`

```
struct UrlState {
  /* Points to the connection cache */
  struct conncache *conn_cache;
```

[↑ Back to docs](urldata_h_docs.md)

### `Polling`

```

/* Polling requested by an easy handle.
 * `action` is CURL_POLL_IN, CURL_POLL_OUT or CURL_POLL_INOUT.
```

[↑ Back to docs](urldata_h_docs.md)

### `Priority`

```
/**
 * Priority information for an easy handle in relation to others
 * on the same connection.
```

[↑ Back to docs](urldata_h_docs.md)

### `Progress`

```

struct Progress {
  time_t lastshow; /* time() of the last displayed progress meter or NULL to
```

[↑ Back to docs](urldata_h_docs.md)

### `ProgressShow`

```
                                  curl_easy_setopt(HSTS) calls */
  curl_off_t current_speed;  /* the ProgressShow() function sets this,
             ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Protocol`

```

  /* Protocols can use a custom keepalive mechanism to keep connections alive.
     This allows those protocols to track the last time the keepalive ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Protocols`

```

  /* Protocols can use a custom keepalive mechanism to keep connections alive.
     This allows those protocols to track the last time the keepalive ...
```

[↑ Back to docs](urldata_h_docs.md)

### `Proxy`

```
  STRING_SSL_ISSUERCERT_PROXY, /* issuer cert file to check certificate */
  STRING_PROXY_SERVICE_NAME, /* Proxy service name */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `PslCache`

```
#ifdef USE_LIBPSL
  struct PslCache *psl;        /* The associated PSL cache. */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `PureInfo`

```
 */
struct PureInfo {
  int httpcode;  /* Recent HTTP, FTP, RTSP or SMTP response code */
```

[↑ Back to docs](urldata_h_docs.md)


## Q

### `QUIC`

```
  int port;              /* port we are talking to */
  int transport;         /* TCP or QUIC */
};
```

[↑ Back to docs](urldata_h_docs.md)


## R

### `RCPT`

```
  struct curl_slist *mail_rcpt; /* linked list of mail recipients */
  BIT(mail_rcpt_allowfails); /* allow RCPT TO command to fail for some
          ...
```

[↑ Back to docs](urldata_h_docs.md)

### `READ`

```

#define READBUFFER_SIZE CURL_MAX_WRITE_SIZE
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
```

[↑ Back to docs](urldata_h_docs.md)

### `READBUFFER_MAX`

```
#define READBUFFER_SIZE CURL_MAX_WRITE_SIZE
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
#define READBUFFER_MIN  1024
```

[↑ Back to docs](urldata_h_docs.md)

### `READBUFFER_MIN`

```
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
#define READBUFFER_MIN  1024

```

[↑ Back to docs](urldata_h_docs.md)

### `READBUFFER_SIZE`

```

#define READBUFFER_SIZE CURL_MAX_WRITE_SIZE
#define READBUFFER_MAX  CURL_MAX_READ_SIZE
```

[↑ Back to docs](urldata_h_docs.md)

### `README`

```
#endif
  char *range; /* range, if used. See README for detailed specification on
                  this syntax. */
```

[↑ Back to docs](urldata_h_docs.md)

### `RESP_TIMEOUT`

```
/* Default FTP/IMAP etc response timeout in milliseconds */
#define RESP_TIMEOUT (120*1000)

```

[↑ Back to docs](urldata_h_docs.md)

### `RFC`

```
  BIT(iestyle); /* TRUE if digest should be done IE-style or FALSE if it
                   should be RFC compliant */
};
```

[↑ Back to docs](urldata_h_docs.md)

### `RTP`

```
  curl_write_callback fwrite_header; /* function that stores headers */
  curl_write_callback fwrite_rtp;    /* function that stores interleaved RTP *...
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSP`

```
#define PORT_SMTPS 465 /* sometimes called SSMTP */
#define PORT_RTSP 554
#define PORT_RTMP 1935
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_ANNOUNCE`

```
    RTSPREQ_DESCRIBE,
    RTSPREQ_ANNOUNCE,
    RTSPREQ_SETUP,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_DESCRIBE`

```
    RTSPREQ_OPTIONS,
    RTSPREQ_DESCRIBE,
    RTSPREQ_ANNOUNCE,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_GET_PARAMETER`

```
    RTSPREQ_TEARDOWN,
    RTSPREQ_GET_PARAMETER,
    RTSPREQ_SET_PARAMETER,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_LAST`

```
    RTSPREQ_RECEIVE,
    RTSPREQ_LAST /* last in list */
} Curl_RtspReq;
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_NONE`

```
typedef enum {
    RTSPREQ_NONE, /* first in list */
    RTSPREQ_OPTIONS,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_OPTIONS`

```
    RTSPREQ_NONE, /* first in list */
    RTSPREQ_OPTIONS,
    RTSPREQ_DESCRIBE,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_PAUSE`

```
    RTSPREQ_PLAY,
    RTSPREQ_PAUSE,
    RTSPREQ_TEARDOWN,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_PLAY`

```
    RTSPREQ_SETUP,
    RTSPREQ_PLAY,
    RTSPREQ_PAUSE,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_RECEIVE`

```
    RTSPREQ_RECORD,
    RTSPREQ_RECEIVE,
    RTSPREQ_LAST /* last in list */
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_RECORD`

```
    RTSPREQ_SET_PARAMETER,
    RTSPREQ_RECORD,
    RTSPREQ_RECEIVE,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_SETUP`

```
    RTSPREQ_ANNOUNCE,
    RTSPREQ_SETUP,
    RTSPREQ_PLAY,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_SET_PARAMETER`

```
    RTSPREQ_GET_PARAMETER,
    RTSPREQ_SET_PARAMETER,
    RTSPREQ_RECORD,
```

[↑ Back to docs](urldata_h_docs.md)

### `RTSPREQ_TEARDOWN`

```
    RTSPREQ_PAUSE,
    RTSPREQ_TEARDOWN,
    RTSPREQ_GET_PARAMETER,
```

[↑ Back to docs](urldata_h_docs.md)

### `Recent`

```
struct PureInfo {
  int httpcode;  /* Recent HTTP, FTP, RTSP or SMTP response code */
  int httpproxycode; /* response code from proxy when received s...
```

[↑ Back to docs](urldata_h_docs.md)

### `Request`

```

  /*************** Request - specific items ************/
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](urldata_h_docs.md)

### `Retry`

```
  char *wouldredirect; /* URL this would have been redirected to if asked to */
  curl_off_t retry_after; /* info from Retry-After: header */
  unsign...
```

[↑ Back to docs](urldata_h_docs.md)


## S

### `SAN`

```
  BIT(verifypeer);       /* set TRUE if this is desired */
  BIT(verifyhost);       /* set TRUE if CN/SAN must match hostname */
  BIT(verifystatus); ...
```

[↑ Back to docs](urldata_h_docs.md)

### `SASL`

```
/* Struct used for SCRAM-SHA-1 authentication */
#ifdef USE_GSASL
#include <gsasl.h>
```

[↑ Back to docs](urldata_h_docs.md)

### `SCRAM`

```

/* Struct used for SCRAM-SHA-1 authentication */
#ifdef USE_GSASL
```

[↑ Back to docs](urldata_h_docs.md)

### `SDK`

```
/* The sslContext is used for the Schannel bindings. The
 * api is available on the Windows 7 SDK and later.
 */
```

[↑ Back to docs](urldata_h_docs.md)

### `SECONDARYSOCKET`

```
  BIT(tls_upgraded);
  BIT(sock_accepted); /* TRUE if the SECONDARYSOCKET was created with
                         accept() */
```

[↑ Back to docs](urldata_h_docs.md)

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```
 */
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  CtxtHandle *sslContext;
```

[↑ Back to docs](urldata_h_docs.md)

### `SEC_WINNT_AUTH_IDENTITY`

```
  TCHAR *spn;
  SEC_WINNT_AUTH_IDENTITY identity;
  SEC_WINNT_AUTH_IDENTITY *p_identity;
```

[↑ Back to docs](urldata_h_docs.md)

### `SFTP`

```
#define PROTO_FAMILY_SMTP (CURLPROTO_SMTP|CURLPROTO_SMTPS)
#define PROTO_FAMILY_SSH  (CURLPROTO_SCP|CURLPROTO_SFTP)

```

[↑ Back to docs](urldata_h_docs.md)

### `SHA`

```

/* Struct used for SCRAM-SHA-1 authentication */
#ifdef USE_GSASL
```

[↑ Back to docs](urldata_h_docs.md)

### `SMTP`

```
#define PORT_SMBS 445
#define PORT_SMTP 25
#define PORT_SMTPS 465 /* sometimes called SSMTP */
```

[↑ Back to docs](urldata_h_docs.md)

### `SNI`

```
  char *dispname;        /* display version of hostname */
  char *sni;             /* SNI version of hostname or NULL if not usable */
  ssl_peer_typ...
```

[↑ Back to docs](urldata_h_docs.md)

### `SOCKS5`

```
  unsigned char proxytype; /* what kind of proxy: curl_proxytype */
  unsigned char socks5auth;/* kind of SOCKS5 authentication to use (bitmask) */
#e...
```

[↑ Back to docs](urldata_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urldata_h_docs.md)

### `SPNEGO`

```

/* Struct used for Negotiate (SPNEGO) authentication */
#ifdef USE_SPNEGO
```

[↑ Back to docs](urldata_h_docs.md)

### `SRP`

```
  struct curl_blob *issuercert_blob;
#ifdef USE_TLS_SRP
  char *username; /* TLS username (for, e.g., SRP) */
```

[↑ Back to docs](urldata_h_docs.md)

### `SSH`

```
#define PORT_TFTP 69
#define PORT_SSH 22
#define PORT_IMAP 143
```

[↑ Back to docs](urldata_h_docs.md)

### `SSL`

```

/* Convenience defines for checking protocols or their SSL based version. Each
   protocol handler should only ever have a single CURLPROTO_ in its p...
```

[↑ Back to docs](urldata_h_docs.md)

### `SSMTP`

```
#define PORT_SMTP 25
#define PORT_SMTPS 465 /* sometimes called SSMTP */
#define PORT_RTSP 554
```

[↑ Back to docs](urldata_h_docs.md)

### `STARTED`

```
                   supposed to be called, after ->curl_do() */
  BIT(protoconnstart);/* the protocol layer has STARTED its operation after
           ...
```

[↑ Back to docs](urldata_h_docs.md)

### `STATIC`

```
/* Here follows boolean settings that define how to behave during
   this session. They are STATIC, set by libcurl users or at least initially
   and ...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_ALTSVC`

```
#ifndef CURL_DISABLE_ALTSVC
  STRING_ALTSVC,                /* CURLOPT_ALTSVC */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_AWS_SIGV4`

```
#ifndef CURL_DISABLE_AWS
  STRING_AWS_SIGV4, /* Parameters for V4 signature */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_BEARER`

```
#endif
  STRING_BEARER,                /* <bearer>, if used */
#ifdef USE_UNIX_SOCKETS
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_BINDHOST`

```
  STRING_INTERFACE,       /* local network interface to use */
  STRING_BINDHOST,        /* local address to use */
  STRING_ENCODING,        /* Accep...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_CERT`

```
enum dupstring {
  STRING_CERT,            /* client certificate filename */
  STRING_CERT_TYPE,       /* format for certificate (default: PEM)*/
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_CERT_PROXY`

```
#ifndef CURL_DISABLE_PROXY
  STRING_CERT_PROXY,      /* client certificate filename */
  STRING_CERT_TYPE_PROXY, /* format for certificate (default: P...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_CERT_TYPE`

```
  STRING_CERT,            /* client certificate filename */
  STRING_CERT_TYPE,       /* format for certificate (default: PEM)*/
  STRING_KEY,        ...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_CERT_TYPE_PROXY`

```
  STRING_CERT_PROXY,      /* client certificate filename */
  STRING_CERT_TYPE_PROXY, /* format for certificate (default: PEM)*/
  STRING_KEY_PROXY,  ...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_COOKIE`

```
#ifndef CURL_DISABLE_COOKIES
  STRING_COOKIE,          /* HTTP cookie string to send */
  STRING_COOKIEJAR,       /* dump all cookies to this file */
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_COOKIEJAR`

```
  STRING_COOKIE,          /* HTTP cookie string to send */
  STRING_COOKIEJAR,       /* dump all cookies to this file */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_COPYPOSTFIELDS`

```

  STRING_COPYPOSTFIELDS,  /* if POST, set the fields' values here */

```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_CUSTOMREQUEST`

```
#endif
  STRING_CUSTOMREQUEST,   /* HTTP/FTP/RTSP request/method to use */
  STRING_DEFAULT_PROTOCOL, /* Protocol to use when the URL does not specify...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DEFAULT_PROTOCOL`

```
  STRING_CUSTOMREQUEST,   /* HTTP/FTP/RTSP request/method to use */
  STRING_DEFAULT_PROTOCOL, /* Protocol to use when the URL does not specify */
  S...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DEVICE`

```
  STRING_DEFAULT_PROTOCOL, /* Protocol to use when the URL does not specify */
  STRING_DEVICE,          /* local network interface/address to use */
...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DNS_INTERFACE`

```
  STRING_DNS_SERVERS,
  STRING_DNS_INTERFACE,
  STRING_DNS_LOCAL_IP4,
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DNS_LOCAL_IP4`

```
  STRING_DNS_INTERFACE,
  STRING_DNS_LOCAL_IP4,
  STRING_DNS_LOCAL_IP6,
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DNS_LOCAL_IP6`

```
  STRING_DNS_LOCAL_IP4,
  STRING_DNS_LOCAL_IP6,
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DNS_SERVERS`

```
#ifdef USE_ARES
  STRING_DNS_SERVERS,
  STRING_DNS_INTERFACE,
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_DOH`

```
#ifndef CURL_DISABLE_DOH
  STRING_DOH,                   /* CURLOPT_DOH_URL */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_ECH_CONFIG`

```
#endif
  STRING_ECH_CONFIG,            /* CURLOPT_ECH_CONFIG */
  STRING_ECH_PUBLIC,            /* CURLOPT_ECH_PUBLIC */
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_ECH_PUBLIC`

```
  STRING_ECH_CONFIG,            /* CURLOPT_ECH_CONFIG */
  STRING_ECH_PUBLIC,            /* CURLOPT_ECH_PUBLIC */

```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_ENCODING`

```
  STRING_BINDHOST,        /* local address to use */
  STRING_ENCODING,        /* Accept-Encoding string */
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_FTPPORT`

```
  STRING_FTP_ALTERNATIVE_TO_USER, /* command to send if USER/PASS fails */
  STRING_FTPPORT,         /* port to send with the FTP PORT command */
#end...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_FTP_ACCOUNT`

```
#ifndef CURL_DISABLE_FTP
  STRING_FTP_ACCOUNT,     /* ftp account data */
  STRING_FTP_ALTERNATIVE_TO_USER, /* command to send if USER/PASS fails */
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_FTP_ALTERNATIVE_TO_USER`

```
  STRING_FTP_ACCOUNT,     /* ftp account data */
  STRING_FTP_ALTERNATIVE_TO_USER, /* command to send if USER/PASS fails */
  STRING_FTPPORT,         ...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_HAPROXY_CLIENT_IP`

```
#ifndef CURL_DISABLE_PROXY
  STRING_HAPROXY_CLIENT_IP,     /* CURLOPT_HAPROXY_CLIENT_IP */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_HSTS`

```
#ifndef CURL_DISABLE_HSTS
  STRING_HSTS,                  /* CURLOPT_HSTS */
#endif
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_INTERFACE`

```
  STRING_DEVICE,          /* local network interface/address to use */
  STRING_INTERFACE,       /* local network interface to use */
  STRING_BINDHOS...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_KEY`

```
  STRING_CERT_TYPE,       /* format for certificate (default: PEM)*/
  STRING_KEY,             /* private key filename */
  STRING_KEY_PASSWD,      /*...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_KEY_PASSWD`

```
  STRING_KEY,             /* private key filename */
  STRING_KEY_PASSWD,      /* plain text private key password */
  STRING_KEY_TYPE,        /* form...
```

[↑ Back to docs](urldata_h_docs.md)

### `STRING_KEY_PASSWD_PROXY`

```
  STRING_KEY_PROXY,       /* private key filename */
  STRING_KEY_PASSWD_PROXY, /* plain text private key password */
  STRING_KEY_TYPE_PROXY,  /* for...
```

[↑ Back to docs](urldata_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
