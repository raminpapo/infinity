# Keywords Index: curl.h

**Source:** `third_party/curl/include/curl/curl.h`
**Total Keywords:** 500

---


## A

### `AIX`

```
   require it! */
#if defined(_AIX) || defined(__NOVELL_LIBC__) || defined(__NetBSD__) || \
    defined(__minix) || defined(__INTEGRITY) || \
```

[↑ Back to docs](curl_h_docs.md)

### `ALL`

```
   pass the given pointer as custom pointer */
#define CURL_HTTPPOST_CALLBACK (1<<6)
/* use size in 'contentlen', added in 7.46.0 */
```

[↑ Back to docs](curl_h_docs.md)

### `ALLOW_BEAST`

```

/* - ALLOW_BEAST tells libcurl to allow the BEAST SSL vulnerability in the
   name of improving interoperability with older servers. Some SSL librari...
```

[↑ Back to docs](curl_h_docs.md)

### `ALPN`

```

  /* Enable/disable TLS ALPN extension (http2 over ssl might fail without) */
  CURLOPT(CURLOPT_SSL_ENABLE_ALPN, CURLOPTTYPE_LONG, 226),
```

[↑ Back to docs](curl_h_docs.md)

### `AMIGA`

```
    defined(ANDROID) || defined(__ANDROID__) || defined(__OpenBSD__) || \
    defined(__CYGWIN__) || defined(AMIGA) || defined(__NuttX__) || \
   (def...
```

[↑ Back to docs](curl_h_docs.md)

### `ANDROID`

```
    defined(__minix) || defined(__INTEGRITY) || \
    defined(ANDROID) || defined(__ANDROID__) || defined(__OpenBSD__) || \
    defined(__CYGWIN__) ||...
```

[↑ Back to docs](curl_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_h_docs.md)

### `API`

```
#if defined(_WIN32) && !defined(_WIN32_WCE) && !defined(__CYGWIN__)
#if !(defined(_WINSOCKAPI_) || defined(_WINSOCK_H) || \
      defined(__LWIP_OPT_H...
```

[↑ Back to docs](curl_h_docs.md)

### `ASCII`

```
#define CURLE_FTP_COULDNT_GET_SIZE CURLE_OBSOLETE32
#define CURLE_FTP_COULDNT_SET_ASCII CURLE_OBSOLETE29
#define CURLE_FTP_WEIRD_USER_REPLY CURLE_OBSO...
```

[↑ Back to docs](curl_h_docs.md)

### `AUTH`

```
                                    inside a callback */
  CURLE_AUTH_ERROR,              /* 94 - an authentication function returned an
             ...
```

[↑ Back to docs](curl_h_docs.md)

### `Accept`

```

  /* Set the Accept-Encoding string. Use this to tell a server you would like
     the response to be compressed. Before 7.21.6, this was known as
```

[↑ Back to docs](curl_h_docs.md)

### `Accepts`

```
 * Serialize a curl_httppost struct built with curl_formadd().
 * Accepts a void pointer as second argument which will be passed to
 * the curl_formge...
```

[↑ Back to docs](curl_h_docs.md)

### `Added`

```
                                       field. Used if CURL_HTTPPOST_LARGE is
                                       set. Added in 7.46.0 */
};
```

[↑ Back to docs](curl_h_docs.md)

### `Address`

```

  /* (IPv6) Address scope */
  CURLOPT(CURLOPT_ADDRESS_SCOPE, CURLOPTTYPE_LONG, 171),
```

[↑ Back to docs](curl_h_docs.md)

### `After`

```
   download of an individual chunk finished.
   Note! After this callback was set then it have to be called FOR ALL chunks.
   Even if downloading of ...
```

[↑ Back to docs](curl_h_docs.md)

### `Agent`

```

  /* Set the User-Agent string (examined by some CGIs) */
  CURLOPT(CURLOPT_USERAGENT, CURLOPTTYPE_STRINGPOINT, 18),
```

[↑ Back to docs](curl_h_docs.md)

### `Alias`

```
 * CURLAUTH_NEGOTIATE    - HTTP Negotiate (SPNEGO) authentication
 * CURLAUTH_GSSNEGOTIATE - Alias for CURLAUTH_NEGOTIATE (deprecated)
 * CURLAUTH_NTL...
```

[↑ Back to docs](curl_h_docs.md)

### `All`

```

/* All possible error codes from all sorts of curl functions. Future versions
   may return other values, stay prepared.
```

[↑ Back to docs](curl_h_docs.md)

### `Alt`

```
#define CURL_VERSION_BROTLI       (1<<23) /* Brotli features are present. */
#define CURL_VERSION_ALTSVC       (1<<24) /* Alt-Svc handling built-in */...
```

[↑ Back to docs](curl_h_docs.md)

### `Always`

```

   Always add new return codes last. Never *EVER* remove any. The return
   codes must remain the same!
```

[↑ Back to docs](curl_h_docs.md)

### `Append`

```

  /* Append instead of overwrite on upload! */
  CURLOPT(CURLOPT_APPEND, CURLOPTTYPE_LONG, 50),
```

[↑ Back to docs](curl_h_docs.md)

### `Appends`

```
 *
 * Appends a string to a linked list. If no list exists, it will be created
 * first. Returns the new list, after appending.
```

[↑ Back to docs](curl_h_docs.md)

### `April`

```
  CURLE_NOT_BUILT_IN,            /* 4 - [was obsoleted in August 2007 for
                                    7.17.0, reused in April 2011 for 7.21.5]...
```

[↑ Back to docs](curl_h_docs.md)

### `Asked`

```

/* info about the certificate chain, for SSL backends that support it. Asked
   for with CURLOPT_CERTINFO / CURLINFO_CERTINFO */
```

[↑ Back to docs](curl_h_docs.md)

### `Asynchronous`

```
#define CURL_VERSION_DEBUG        (1<<6)  /* Built with debug capabilities */
#define CURL_VERSION_ASYNCHDNS    (1<<7)  /* Asynchronous DNS resolves *...
```

[↑ Back to docs](curl_h_docs.md)

### `August`

```
  CURLE_URL_MALFORMAT,           /* 3 */
  CURLE_NOT_BUILT_IN,            /* 4 - [was obsoleted in August 2007 for
                                   ...
```

[↑ Back to docs](curl_h_docs.md)

### `Available`

```

     Available parameters are:
     CURLFTPAUTH_DEFAULT - let libcurl decide
```

[↑ Back to docs](curl_h_docs.md)


## B

### `BEAST`

```

/* - ALLOW_BEAST tells libcurl to allow the BEAST SSL vulnerability in the
   name of improving interoperability with older servers. Some SSL librari...
```

[↑ Back to docs](curl_h_docs.md)

### `BSD`

```

#if defined(__FreeBSD__) || defined(__MidnightBSD__)
/* Needed for __FreeBSD_version or __MidnightBSD_version symbol definition */
```

[↑ Back to docs](curl_h_docs.md)

### `BUILDING_LIBCURL`

```
  !defined(__INTEL_COMPILER) &&                                         \
  !defined(CURL_DISABLE_DEPRECATION) && !defined(BUILDING_LIBCURL)
#define C...
```

[↑ Back to docs](curl_h_docs.md)

### `Backwards`

```

/* Backwards compatibility with older names */
/* These are scheduled to disappear by 2009 */
```

[↑ Back to docs](curl_h_docs.md)

### `Basic`

```
 * CURLAUTH_NONE         - No HTTP authentication
 * CURLAUTH_BASIC        - HTTP Basic authentication (default)
 * CURLAUTH_DIGEST       - HTTP Diges...
```

[↑ Back to docs](curl_h_docs.md)

### `Bearer`

```
 * CURLAUTH_NTLM_WB      - HTTP NTLM authentication delegated to winbind helper
 * CURLAUTH_BEARER       - HTTP Bearer token authentication
 * CURLAUT...
```

[↑ Back to docs](curl_h_docs.md)

### `Before`

```
  /* Set the Accept-Encoding string. Use this to tell a server you would like
     the response to be compressed. Before 7.21.6, this was known as
   ...
```

[↑ Back to docs](curl_h_docs.md)

### `Below`

```

  /* Below here follows defines for the CURLOPT_IPRESOLVE option. If a host
     name resolves addresses using more than one IP protocol version, thi...
```

[↑ Back to docs](curl_h_docs.md)

### `Bitmasks`

```
/*
 * Bitmasks for CURLOPT_HTTPAUTH and CURLOPT_PROXYAUTH options:
 *
```

[↑ Back to docs](curl_h_docs.md)

### `Brotli`

```
  /* These fields were added in CURLVERSION_FIFTH */
  unsigned int brotli_ver_num; /* Numeric Brotli version
                                  (MAJOR...
```

[↑ Back to docs](curl_h_docs.md)

### `Buffer`

```

  /* Buffer to receive error messages in, must be at least CURL_ERROR_SIZE
   * bytes big. */
```

[↑ Back to docs](curl_h_docs.md)

### `Built`

```
                                             (deprecated) */
#define CURL_VERSION_DEBUG        (1<<6)  /* Built with debug capabilities */
#define CUR...
```

[↑ Back to docs](curl_h_docs.md)


## C

### `CACERT`

```
  CURLE_OBSOLETE76,              /* 76 - NOT IN USE since 7.82.0 */
  CURLE_SSL_CACERT_BADFILE,      /* 77 - could not load CACERT file, missing
     ...
```

[↑ Back to docs](curl_h_docs.md)

### `CAfile`

```

  /* The CApath or CAfile used to validate the peer certificate
     this option is used only if SSL_VERIFYPEER is true */
```

[↑ Back to docs](curl_h_docs.md)

### `CApath`

```

  /* The CApath or CAfile used to validate the peer certificate
     this option is used only if SSL_VERIFYPEER is true */
```

[↑ Back to docs](curl_h_docs.md)

### `CCC`

```

/* parameter for the CURLOPT_FTP_SSL_CCC option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CGIs`

```

  /* Set the referrer page (needed by some CGIs) */
  CURLOPT(CURLOPT_REFERER, CURLOPTTYPE_STRINGPOINT, 16),
```

[↑ Back to docs](curl_h_docs.md)

### `CHUNK_BGN_FUNC`

```

/* return codes for CURLOPT_CHUNK_BGN_FUNCTION */
#define CURL_CHUNK_BGN_FUNC_OK      0
```

[↑ Back to docs](curl_h_docs.md)

### `CONNECT`

```
                                CURLE_ABORTED_BY_CALLBACK */
#define CURL_SOCKOPT_ALREADY_CONNECTED 2

```

[↑ Back to docs](curl_h_docs.md)

### `CONNECTTIMEOUT`

```
     OK within this time, then fine... This only aborts the connect phase. */
  CURLOPT(CURLOPT_CONNECTTIMEOUT, CURLOPTTYPE_LONG, 78),

```

[↑ Back to docs](curl_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_h_docs.md)

### `CRL`

```
                                    in 7.18.2) */
  CURLE_SSL_CRL_BADFILE,         /* 82 - could not load CRL file, missing or
                       ...
```

[↑ Back to docs](curl_h_docs.md)

### `CSeq`

```
  CURLE_FTP_PRET_FAILED,         /* 84 - a PRET command failed */
  CURLE_RTSP_CSEQ_ERROR,         /* 85 - mismatch of RTSP CSeq numbers */
  CURLE_RT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURL`

```
#ifndef CURLINC_CURL_H
#define CURLINC_CURL_H
```

[↑ Back to docs](curl_h_docs.md)

### `CURLALTSVC_`

```

/* CURLALTSVC_* are bits for the CURLOPT_ALTSVC_CTRL option */
#define CURLALTSVC_READONLYFILE (1<<2)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLALTSVC_H1`

```
#define CURLALTSVC_READONLYFILE (1<<2)
#define CURLALTSVC_H1           (1<<3)
#define CURLALTSVC_H2           (1<<4)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLALTSVC_H2`

```
#define CURLALTSVC_H1           (1<<3)
#define CURLALTSVC_H2           (1<<4)
#define CURLALTSVC_H3           (1<<5)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLALTSVC_H3`

```
#define CURLALTSVC_H2           (1<<4)
#define CURLALTSVC_H3           (1<<5)

```

[↑ Back to docs](curl_h_docs.md)

### `CURLALTSVC_READONLYFILE`

```
/* CURLALTSVC_* are bits for the CURLOPT_ALTSVC_CTRL option */
#define CURLALTSVC_READONLYFILE (1<<2)
#define CURLALTSVC_H1           (1<<3)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_ANY`

```
 *                         authentication or just that single type
 * CURLAUTH_ANY          - All fine types set
 * CURLAUTH_ANYSAFE      - All fine t...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_ANYSAFE`

```
 * CURLAUTH_ANY          - All fine types set
 * CURLAUTH_ANYSAFE      - All fine types except Basic
 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_AWS_SIGV4`

```
#define CURLAUTH_BEARER       (((unsigned long)1)<<6)
#define CURLAUTH_AWS_SIGV4    (((unsigned long)1)<<7)
#define CURLAUTH_ONLY         (((unsigned ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_BASIC`

```
 * CURLAUTH_NONE         - No HTTP authentication
 * CURLAUTH_BASIC        - HTTP Basic authentication (default)
 * CURLAUTH_DIGEST       - HTTP Diges...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_BEARER`

```
 * CURLAUTH_NTLM_WB      - HTTP NTLM authentication delegated to winbind helper
 * CURLAUTH_BEARER       - HTTP Bearer token authentication
 * CURLAUT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_DIGEST`

```
 * CURLAUTH_BASIC        - HTTP Basic authentication (default)
 * CURLAUTH_DIGEST       - HTTP Digest authentication
 * CURLAUTH_NEGOTIATE    - HTTP N...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_DIGEST_IE`

```
 * CURLAUTH_NTLM         - HTTP NTLM authentication
 * CURLAUTH_DIGEST_IE    - HTTP Digest authentication with IE flavour
 * CURLAUTH_NTLM_WB      - H...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_GSSAPI`

```
/* Used for CURLOPT_SOCKS5_AUTH to stay terminologically correct */
#define CURLAUTH_GSSAPI CURLAUTH_NEGOTIATE
#define CURLAUTH_NTLM         (((unsign...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_GSSNEGOTIATE`

```
 * CURLAUTH_NEGOTIATE    - HTTP Negotiate (SPNEGO) authentication
 * CURLAUTH_GSSNEGOTIATE - Alias for CURLAUTH_NEGOTIATE (deprecated)
 * CURLAUTH_NTL...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_NEGOTIATE`

```
 * CURLAUTH_DIGEST       - HTTP Digest authentication
 * CURLAUTH_NEGOTIATE    - HTTP Negotiate (SPNEGO) authentication
 * CURLAUTH_GSSNEGOTIATE - Ali...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_NONE`

```
 *
 * CURLAUTH_NONE         - No HTTP authentication
 * CURLAUTH_BASIC        - HTTP Basic authentication (default)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_NTLM`

```
 * CURLAUTH_GSSNEGOTIATE - Alias for CURLAUTH_NEGOTIATE (deprecated)
 * CURLAUTH_NTLM         - HTTP NTLM authentication
 * CURLAUTH_DIGEST_IE    - HT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_NTLM_WB`

```
 * CURLAUTH_DIGEST_IE    - HTTP Digest authentication with IE flavour
 * CURLAUTH_NTLM_WB      - HTTP NTLM authentication delegated to winbind helper
...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLAUTH_ONLY`

```
 * CURLAUTH_BEARER       - HTTP Bearer token authentication
 * CURLAUTH_ONLY         - Use together with a single other type to force no
 *           ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_CALLBACK`

```
  CURLCLOSEPOLICY_SLOWEST,
  CURLCLOSEPOLICY_CALLBACK,

```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_LAST`

```

  CURLCLOSEPOLICY_LAST /* last, never use this */
} curl_closepolicy;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_LEAST_RECENTLY_USED`

```
  CURLCLOSEPOLICY_OLDEST,
  CURLCLOSEPOLICY_LEAST_RECENTLY_USED,
  CURLCLOSEPOLICY_LEAST_TRAFFIC,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_LEAST_TRAFFIC`

```
  CURLCLOSEPOLICY_LEAST_RECENTLY_USED,
  CURLCLOSEPOLICY_LEAST_TRAFFIC,
  CURLCLOSEPOLICY_SLOWEST,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_NONE`

```
typedef enum {
  CURLCLOSEPOLICY_NONE, /* first, never use this */

```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_OLDEST`

```

  CURLCLOSEPOLICY_OLDEST,
  CURLCLOSEPOLICY_LEAST_RECENTLY_USED,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLCLOSEPOLICY_SLOWEST`

```
  CURLCLOSEPOLICY_LEAST_TRAFFIC,
  CURLCLOSEPOLICY_SLOWEST,
  CURLCLOSEPOLICY_CALLBACK,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
#define CURL_SOCKOPT_ERROR 1 /* causes libcurl to abort and return
                                CURLE_ABORTED_BY_CALLBACK */
#define CURL_SOCKOPT_A...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_AGAIN`

```
                                    connection */
  CURLE_AGAIN,                   /* 81 - socket is not ready for send/recv,
                        ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_ALREADY_COMPLETE`

```
   make programs break */
#define CURLE_ALREADY_COMPLETE 99999

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_AUTH_ERROR`

```
                                    inside a callback */
  CURLE_AUTH_ERROR,              /* 94 - an authentication function returned an
             ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_BAD_CALLING_ORDER`

```
#define CURLE_BAD_PASSWORD_ENTERED CURLE_OBSOLETE46
#define CURLE_BAD_CALLING_ORDER CURLE_OBSOLETE44
#define CURLE_FTP_USER_PASSWORD_INCORRECT CURLE_O...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
                                     was not verified fine */
  CURLE_BAD_CONTENT_ENCODING,    /* 61 - Unrecognized/bad encoding */
  CURLE_OBSOLETE62...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
  CURLE_SSL_CONNECT_ERROR,       /* 35 - wrong when connecting with SSL */
  CURLE_BAD_DOWNLOAD_RESUME,     /* 36 - could not resume download */
  CUR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  CURLE_ABORTED_BY_CALLBACK,     /* 42 */
  CURLE_BAD_FUNCTION_ARGUMENT,   /* 43 */
  CURLE_OBSOLETE44,              /* 44 - NOT USED */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_BAD_PASSWORD_ENTERED`

```
#define CURLE_OBSOLETE CURLE_OBSOLETE50 /* no one should be using this! */
#define CURLE_BAD_PASSWORD_ENTERED CURLE_OBSOLETE46
#define CURLE_BAD_CALLI...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_CHUNK_FAILED`

```
  CURLE_FTP_BAD_FILE_LIST,       /* 87 - unable to parse FTP file list */
  CURLE_CHUNK_FAILED,            /* 88 - chunk callback reported error */
  ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_CONV_FAILED`

```
#define CURLE_CONV_REQD CURLE_OBSOLETE76
#define CURLE_CONV_FAILED CURLE_OBSOLETE75

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_CONV_REQD`

```
#define CURLE_LDAP_INVALID_URL CURLE_OBSOLETE62
#define CURLE_CONV_REQD CURLE_OBSOLETE76
#define CURLE_CONV_FAILED CURLE_OBSOLETE75
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_COULDNT_CONNECT`

```
  CURLE_COULDNT_RESOLVE_HOST,    /* 6 */
  CURLE_COULDNT_CONNECT,         /* 7 */
  CURLE_WEIRD_SERVER_REPLY,      /* 8 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
  CURLE_COULDNT_RESOLVE_PROXY,   /* 5 */
  CURLE_COULDNT_RESOLVE_HOST,    /* 6 */
  CURLE_COULDNT_CONNECT,         /* 7 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
                                    7.17.0, reused in April 2011 for 7.21.5] */
  CURLE_COULDNT_RESOLVE_PROXY,   /* 5 */
  CURLE_COULDNT_RESOLVE_HOST,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_ECH_REQUIRED`

```
  CURLE_TOO_LARGE,               /* 100 - a value/data met its maximum */
  CURLE_ECH_REQUIRED,            /* 101 - ECH tried but failed */
  CURL_LAS...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FAILED_INIT`

```
  CURLE_UNSUPPORTED_PROTOCOL,    /* 1 */
  CURLE_FAILED_INIT,             /* 2 */
  CURLE_URL_MALFORMAT,           /* 3 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
  CURLE_OBSOLETE62,              /* 62 - NOT IN USE since 7.82.0 */
  CURLE_FILESIZE_EXCEEDED,       /* 63 - Maximum file size exceeded */
  CURLE_USE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FILE_COULDNT_READ_FILE`

```
  CURLE_BAD_DOWNLOAD_RESUME,     /* 36 - could not resume download */
  CURLE_FILE_COULDNT_READ_FILE,  /* 37 */
  CURLE_LDAP_CANNOT_BIND,        /* 38...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_ACCEPT_FAILED`

```
                                    this is not returned. */
  CURLE_FTP_ACCEPT_FAILED,       /* 10 - [was obsoleted in April 2006 for
               ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_ACCEPT_TIMEOUT`

```
  CURLE_FTP_WEIRD_PASS_REPLY,    /* 11 */
  CURLE_FTP_ACCEPT_TIMEOUT,      /* 12 - timeout occurred accepting server
                                 ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_ACCESS_DENIED`

```

#define CURLE_FTP_ACCESS_DENIED CURLE_REMOTE_ACCESS_DENIED
#define CURLE_FTP_COULDNT_SET_BINARY CURLE_FTP_COULDNT_SET_TYPE
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_BAD_DOWNLOAD_RESUME`

```
#define CURLE_FTP_PARTIAL_FILE CURLE_PARTIAL_FILE
#define CURLE_FTP_BAD_DOWNLOAD_RESUME CURLE_BAD_DOWNLOAD_RESUME
#define CURLE_LDAP_INVALID_URL CURLE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_BAD_FILE_LIST`

```
  CURLE_RTSP_SESSION_ERROR,      /* 86 - mismatch of RTSP Session Ids */
  CURLE_FTP_BAD_FILE_LIST,       /* 87 - unable to parse FTP file list */
  C...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_CANT_GET_HOST`

```
  CURLE_FTP_WEIRD_227_FORMAT,    /* 14 */
  CURLE_FTP_CANT_GET_HOST,       /* 15 */
  CURLE_HTTP2,                   /* 16 - A problem in the http2 fr...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_CANT_RECONNECT`

```
#define CURLE_FTP_USER_PASSWORD_INCORRECT CURLE_OBSOLETE10
#define CURLE_FTP_CANT_RECONNECT CURLE_OBSOLETE16
#define CURLE_FTP_COULDNT_GET_SIZE CURLE_...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_GET_SIZE`

```
#define CURLE_FTP_CANT_RECONNECT CURLE_OBSOLETE16
#define CURLE_FTP_COULDNT_GET_SIZE CURLE_OBSOLETE32
#define CURLE_FTP_COULDNT_SET_ASCII CURLE_OBSOLE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_RETR_FILE`

```
  CURLE_PARTIAL_FILE,            /* 18 */
  CURLE_FTP_COULDNT_RETR_FILE,   /* 19 */
  CURLE_OBSOLETE20,              /* 20 - NOT USED */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_SET_ASCII`

```
#define CURLE_FTP_COULDNT_GET_SIZE CURLE_OBSOLETE32
#define CURLE_FTP_COULDNT_SET_ASCII CURLE_OBSOLETE29
#define CURLE_FTP_WEIRD_USER_REPLY CURLE_OBSO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_SET_BINARY`

```
#define CURLE_FTP_ACCESS_DENIED CURLE_REMOTE_ACCESS_DENIED
#define CURLE_FTP_COULDNT_SET_BINARY CURLE_FTP_COULDNT_SET_TYPE
#define CURLE_FTP_QUOTE_ERR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_SET_TYPE`

```
                                    reused in July 2014 for 7.38.0] */
  CURLE_FTP_COULDNT_SET_TYPE,    /* 17 */
  CURLE_PARTIAL_FILE,            /* 1...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_STOR_FILE`

```
#define CURLE_HTTP_PORT_FAILED CURLE_INTERFACE_FAILED
#define CURLE_FTP_COULDNT_STOR_FILE CURLE_UPLOAD_FAILED
#define CURLE_FTP_PARTIAL_FILE CURLE_PAR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```
  CURLE_FTP_PORT_FAILED,         /* 30 - FTP PORT operation failed */
  CURLE_FTP_COULDNT_USE_REST,    /* 31 - the REST command failed */
  CURLE_OBSO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_PARTIAL_FILE`

```
#define CURLE_FTP_COULDNT_STOR_FILE CURLE_UPLOAD_FAILED
#define CURLE_FTP_PARTIAL_FILE CURLE_PARTIAL_FILE
#define CURLE_FTP_BAD_DOWNLOAD_RESUME CURLE_...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_PORT_FAILED`

```
  CURLE_OBSOLETE29,              /* 29 - NOT USED */
  CURLE_FTP_PORT_FAILED,         /* 30 - FTP PORT operation failed */
  CURLE_FTP_COULDNT_USE_RES...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_PRET_FAILED`

```
                                    7.19.0) */
  CURLE_FTP_PRET_FAILED,         /* 84 - a PRET command failed */
  CURLE_RTSP_CSEQ_ERROR,         /* 8...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_QUOTE_ERROR`

```
#define CURLE_FTP_COULDNT_SET_BINARY CURLE_FTP_COULDNT_SET_TYPE
#define CURLE_FTP_QUOTE_ERROR CURLE_QUOTE_ERROR
#define CURLE_TFTP_DISKFULL CURLE_REMO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_SSL_FAILED`

```
#define CURLE_HTTP_RANGE_ERROR CURLE_RANGE_ERROR
#define CURLE_FTP_SSL_FAILED CURLE_USE_SSL_FAILED

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_USER_PASSWORD_INCORRECT`

```
#define CURLE_BAD_CALLING_ORDER CURLE_OBSOLETE44
#define CURLE_FTP_USER_PASSWORD_INCORRECT CURLE_OBSOLETE10
#define CURLE_FTP_CANT_RECONNECT CURLE_OBS...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WEIRD_227_FORMAT`

```
  CURLE_FTP_WEIRD_PASV_REPLY,    /* 13 */
  CURLE_FTP_WEIRD_227_FORMAT,    /* 14 */
  CURLE_FTP_CANT_GET_HOST,       /* 15 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WEIRD_PASS_REPLY`

```
                                    7.15.4, reused in Dec 2011 for 7.24.0]*/
  CURLE_FTP_WEIRD_PASS_REPLY,    /* 11 */
  CURLE_FTP_ACCEPT_TIMEOUT,    ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WEIRD_PASV_REPLY`

```
                                    reused in Dec 2011 for 7.24.0]*/
  CURLE_FTP_WEIRD_PASV_REPLY,    /* 13 */
  CURLE_FTP_WEIRD_227_FORMAT,    /* 14 ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WEIRD_SERVER_REPLY`

```
#define CURLOPT_ENCODING CURLOPT_ACCEPT_ENCODING
#define CURLE_FTP_WEIRD_SERVER_REPLY CURLE_WEIRD_SERVER_REPLY

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WEIRD_USER_REPLY`

```
#define CURLE_FTP_COULDNT_SET_ASCII CURLE_OBSOLETE29
#define CURLE_FTP_WEIRD_USER_REPLY CURLE_OBSOLETE12
#define CURLE_FTP_WRITE_ERROR CURLE_OBSOLETE2...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FTP_WRITE_ERROR`

```
#define CURLE_FTP_WEIRD_USER_REPLY CURLE_OBSOLETE12
#define CURLE_FTP_WRITE_ERROR CURLE_OBSOLETE20
#define CURLE_LIBRARY_NOT_FOUND CURLE_OBSOLETE40
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_FUNCTION_NOT_FOUND`

```
  CURLE_OBSOLETE40,              /* 40 - NOT USED */
  CURLE_FUNCTION_NOT_FOUND,      /* 41 - NOT USED starting with 7.53.0 */
  CURLE_ABORTED_BY_CALL...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_GOT_NOTHING`

```
  CURLE_OBSOLETE51,              /* 51 - NOT USED */
  CURLE_GOT_NOTHING,             /* 52 - when this is a specific error */
  CURLE_SSL_ENGINE_NOTF...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP2`

```
  CURLE_FTP_CANT_GET_HOST,       /* 15 */
  CURLE_HTTP2,                   /* 16 - A problem in the http2 framing layer.
                             ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP2_STREAM`

```
  CURLE_SSL_INVALIDCERTSTATUS,   /* 91 - invalid certificate status */
  CURLE_HTTP2_STREAM,            /* 92 - stream error in HTTP/2 framing layer
 ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP3`

```
                                    error */
  CURLE_HTTP3,                   /* 95 - An HTTP/3 layer problem */
  CURLE_QUIC_CONNECT_ERROR,      /* 9...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP_NOT_FOUND`

```
#define CURLE_OPERATION_TIMEOUTED CURLE_OPERATION_TIMEDOUT
#define CURLE_HTTP_NOT_FOUND CURLE_HTTP_RETURNED_ERROR
#define CURLE_HTTP_PORT_FAILED CURLE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP_PORT_FAILED`

```
#define CURLE_HTTP_NOT_FOUND CURLE_HTTP_RETURNED_ERROR
#define CURLE_HTTP_PORT_FAILED CURLE_INTERFACE_FAILED
#define CURLE_FTP_COULDNT_STOR_FILE CURLE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP_POST_ERROR`

```
  CURLE_RANGE_ERROR,             /* 33 - RANGE "command" did not work */
  CURLE_HTTP_POST_ERROR,         /* 34 */
  CURLE_SSL_CONNECT_ERROR,       /*...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP_RANGE_ERROR`

```
#define CURLE_TFTP_EXISTS CURLE_REMOTE_FILE_EXISTS
#define CURLE_HTTP_RANGE_ERROR CURLE_RANGE_ERROR
#define CURLE_FTP_SSL_FAILED CURLE_USE_SSL_FAILED
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_HTTP_RETURNED_ERROR`

```
  CURLE_QUOTE_ERROR,             /* 21 - quote command failure */
  CURLE_HTTP_RETURNED_ERROR,     /* 22 */
  CURLE_WRITE_ERROR,             /* 23 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_INTERFACE_FAILED`

```
  CURLE_OBSOLETE44,              /* 44 - NOT USED */
  CURLE_INTERFACE_FAILED,        /* 45 - CURLOPT_INTERFACE failed */
  CURLE_OBSOLETE46,         ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_LDAP_CANNOT_BIND`

```
  CURLE_FILE_COULDNT_READ_FILE,  /* 37 */
  CURLE_LDAP_CANNOT_BIND,        /* 38 */
  CURLE_LDAP_SEARCH_FAILED,      /* 39 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_LDAP_INVALID_URL`

```
#define CURLE_FTP_BAD_DOWNLOAD_RESUME CURLE_BAD_DOWNLOAD_RESUME
#define CURLE_LDAP_INVALID_URL CURLE_OBSOLETE62
#define CURLE_CONV_REQD CURLE_OBSOLETE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_LDAP_SEARCH_FAILED`

```
  CURLE_LDAP_CANNOT_BIND,        /* 38 */
  CURLE_LDAP_SEARCH_FAILED,      /* 39 */
  CURLE_OBSOLETE40,              /* 40 - NOT USED */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_LIBRARY_NOT_FOUND`

```
#define CURLE_FTP_WRITE_ERROR CURLE_OBSOLETE20
#define CURLE_LIBRARY_NOT_FOUND CURLE_OBSOLETE40
#define CURLE_MALFORMAT_USER CURLE_OBSOLETE24
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_LOGIN_DENIED`

```
  CURLE_SSL_ENGINE_INITFAILED,   /* 66 - failed to initialise ENGINE */
  CURLE_LOGIN_DENIED,            /* 67 - user, password or similar was not
   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_MALFORMAT_USER`

```
#define CURLE_LIBRARY_NOT_FOUND CURLE_OBSOLETE40
#define CURLE_MALFORMAT_USER CURLE_OBSOLETE24
#define CURLE_SHARE_IN_USE CURLE_OBSOLETE57
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  CURLE_URL_MALFORMAT,           /* 3 */
  CURLE_NOT_BUILT_IN,            /* 4 - [was obsoleted in August 2007 for
                                   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_NO_CONNECTION_AVAILABLE`

```
  CURLE_CHUNK_FAILED,            /* 88 - chunk callback reported error */
  CURLE_NO_CONNECTION_AVAILABLE, /* 89 - No connection available, the
      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE`

```
  CURLE_FTP_COULDNT_RETR_FILE,   /* 19 */
  CURLE_OBSOLETE20,              /* 20 - NOT USED */
  CURLE_QUOTE_ERROR,             /* 21 - quote command ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE10`

```
/* Previously obsolete error codes reused in 7.24.0 */
#define CURLE_OBSOLETE10 CURLE_FTP_ACCEPT_FAILED
#define CURLE_OBSOLETE12 CURLE_FTP_ACCEPT_TIME...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE12`

```
#define CURLE_OBSOLETE10 CURLE_FTP_ACCEPT_FAILED
#define CURLE_OBSOLETE12 CURLE_FTP_ACCEPT_TIMEOUT

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE16`

```
/* Previously obsolete error code reused in 7.38.0 */
#define CURLE_OBSOLETE16 CURLE_HTTP2

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE20`

```
  CURLE_FTP_COULDNT_RETR_FILE,   /* 19 */
  CURLE_OBSOLETE20,              /* 20 - NOT USED */
  CURLE_QUOTE_ERROR,             /* 21 - quote command ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE24`

```
  CURLE_WRITE_ERROR,             /* 23 */
  CURLE_OBSOLETE24,              /* 24 - NOT USED */
  CURLE_UPLOAD_FAILED,           /* 25 - failed upload ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE29`

```
  CURLE_OPERATION_TIMEDOUT,      /* 28 - the timeout time was reached */
  CURLE_OBSOLETE29,              /* 29 - NOT USED */
  CURLE_FTP_PORT_FAILED,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE32`

```
  CURLE_FTP_COULDNT_USE_REST,    /* 31 - the REST command failed */
  CURLE_OBSOLETE32,              /* 32 - NOT USED */
  CURLE_RANGE_ERROR,         ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE40`

```
  CURLE_LDAP_SEARCH_FAILED,      /* 39 */
  CURLE_OBSOLETE40,              /* 40 - NOT USED */
  CURLE_FUNCTION_NOT_FOUND,      /* 41 - NOT USED start...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE44`

```
  CURLE_BAD_FUNCTION_ARGUMENT,   /* 43 */
  CURLE_OBSOLETE44,              /* 44 - NOT USED */
  CURLE_INTERFACE_FAILED,        /* 45 - CURLOPT_INTERF...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE46`

```
  CURLE_INTERFACE_FAILED,        /* 45 - CURLOPT_INTERFACE failed */
  CURLE_OBSOLETE46,              /* 46 - NOT USED */
  CURLE_TOO_MANY_REDIRECTS, ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE50`

```
  CURLE_SETOPT_OPTION_SYNTAX,    /* 49 - Malformed setopt option */
  CURLE_OBSOLETE50,              /* 50 - NOT USED */
  CURLE_OBSOLETE51,          ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE51`

```
  CURLE_OBSOLETE50,              /* 50 - NOT USED */
  CURLE_OBSOLETE51,              /* 51 - NOT USED */
  CURLE_GOT_NOTHING,             /* 52 - whe...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE57`

```
  CURLE_RECV_ERROR,              /* 56 - failure in receiving network data */
  CURLE_OBSOLETE57,              /* 57 - NOT IN USE */
  CURLE_SSL_CERTP...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE62`

```
  CURLE_BAD_CONTENT_ENCODING,    /* 61 - Unrecognized/bad encoding */
  CURLE_OBSOLETE62,              /* 62 - NOT IN USE since 7.82.0 */
  CURLE_FILE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE75`

```
  CURLE_TFTP_NOSUCHUSER,         /* 74 - No such user */
  CURLE_OBSOLETE75,              /* 75 - NOT IN USE since 7.82.0 */
  CURLE_OBSOLETE76,      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OBSOLETE76`

```
  CURLE_OBSOLETE75,              /* 75 - NOT IN USE since 7.82.0 */
  CURLE_OBSOLETE76,              /* 76 - NOT IN USE since 7.82.0 */
  CURLE_SSL_CA...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OK`

```
typedef enum {
  CURLE_OK = 0,
  CURLE_UNSUPPORTED_PROTOCOL,    /* 1 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
  CURLE_OUT_OF_MEMORY,           /* 27 */
  CURLE_OPERATION_TIMEDOUT,      /* 28 - the timeout time was reached */
  CURLE_OBSOLETE29,              /*...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OPERATION_TIMEOUTED`

```

#define CURLE_OPERATION_TIMEOUTED CURLE_OPERATION_TIMEDOUT
#define CURLE_HTTP_NOT_FOUND CURLE_HTTP_RETURNED_ERROR
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  CURLE_READ_ERROR,              /* 26 - could not open/read from file */
  CURLE_OUT_OF_MEMORY,           /* 27 */
  CURLE_OPERATION_TIMEDOUT,      /...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_PARTIAL_FILE`

```
  CURLE_FTP_COULDNT_SET_TYPE,    /* 17 */
  CURLE_PARTIAL_FILE,            /* 18 */
  CURLE_FTP_COULDNT_RETR_FILE,   /* 19 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
  CURLE_SSL_CIPHER,              /* 59 - could not use specified cipher */
  CURLE_PEER_FAILED_VERIFICATION, /* 60 - peer's certificate or fingerprint...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_PROXY`

```
  CURLE_QUIC_CONNECT_ERROR,      /* 96 - QUIC connection error */
  CURLE_PROXY,                   /* 97 - proxy handshake error */
  CURLE_SSL_CLIENT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```
  CURLE_HTTP3,                   /* 95 - An HTTP/3 layer problem */
  CURLE_QUIC_CONNECT_ERROR,      /* 96 - QUIC connection error */
  CURLE_PROXY,  ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_QUOTE_ERROR`

```
  CURLE_OBSOLETE20,              /* 20 - NOT USED */
  CURLE_QUOTE_ERROR,             /* 21 - quote command failure */
  CURLE_HTTP_RETURNED_ERROR,   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_RANGE_ERROR`

```
  CURLE_OBSOLETE32,              /* 32 - NOT USED */
  CURLE_RANGE_ERROR,             /* 33 - RANGE "command" did not work */
  CURLE_HTTP_POST_ERROR,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_READ_ERROR`

```
  CURLE_UPLOAD_FAILED,           /* 25 - failed upload "command" */
  CURLE_READ_ERROR,              /* 26 - could not open/read from file */
  CURLE_...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_RECURSIVE_API_CALL`

```
                                    */
  CURLE_RECURSIVE_API_CALL,      /* 93 - an api function was called from
                                    in...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_RECV_ERROR`

```
  CURLE_SEND_ERROR,              /* 55 - failed sending network data */
  CURLE_RECV_ERROR,              /* 56 - failure in receiving network data */
...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
  CURLE_WEIRD_SERVER_REPLY,      /* 8 */
  CURLE_REMOTE_ACCESS_DENIED,    /* 9 a service was denied by the server
                                    ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_REMOTE_DISK_FULL`

```
  CURLE_TFTP_PERM,               /* 69 - permission problem on server */
  CURLE_REMOTE_DISK_FULL,        /* 70 - out of disk space on server */
  CUR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_REMOTE_FILE_EXISTS`

```
  CURLE_TFTP_UNKNOWNID,          /* 72 - Unknown transfer ID */
  CURLE_REMOTE_FILE_EXISTS,      /* 73 - File already exists */
  CURLE_TFTP_NOSUCHUSE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
                                    or wrong format */
  CURLE_REMOTE_FILE_NOT_FOUND,   /* 78 - remote file not found */
  CURLE_SSH,                 ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_RTSP_CSEQ_ERROR`

```
  CURLE_FTP_PRET_FAILED,         /* 84 - a PRET command failed */
  CURLE_RTSP_CSEQ_ERROR,         /* 85 - mismatch of RTSP CSeq numbers */
  CURLE_RT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_RTSP_SESSION_ERROR`

```
  CURLE_RTSP_CSEQ_ERROR,         /* 85 - mismatch of RTSP CSeq numbers */
  CURLE_RTSP_SESSION_ERROR,      /* 86 - mismatch of RTSP Session Ids */
  C...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SEND_ERROR`

```
                                    default */
  CURLE_SEND_ERROR,              /* 55 - failed sending network data */
  CURLE_RECV_ERROR,            ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SEND_FAIL_REWIND`

```
  CURLE_USE_SSL_FAILED,          /* 64 - Requested FTP SSL level failed */
  CURLE_SEND_FAIL_REWIND,        /* 65 - Sending the data requires a rewind...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```
  CURLE_UNKNOWN_OPTION,          /* 48 - User specified an unknown option */
  CURLE_SETOPT_OPTION_SYNTAX,    /* 49 - Malformed setopt option */
  CUR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SHARE_IN_USE`

```
#define CURLE_MALFORMAT_USER CURLE_OBSOLETE24
#define CURLE_SHARE_IN_USE CURLE_OBSOLETE57
#define CURLE_URL_MALFORMAT_USER CURLE_NOT_BUILT_IN
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSH`

```
  CURLE_REMOTE_FILE_NOT_FOUND,   /* 78 - remote file not found */
  CURLE_SSH,                     /* 79 - error from the SSH layer, somewhat
        ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CACERT`

```
  CURLE_OBSOLETE76,              /* 76 - NOT IN USE since 7.82.0 */
  CURLE_SSL_CACERT_BADFILE,      /* 77 - could not load CACERT file, missing
     ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
  CURLE_OBSOLETE76,              /* 76 - NOT IN USE since 7.82.0 */
  CURLE_SSL_CACERT_BADFILE,      /* 77 - could not load CACERT file, missing
     ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
  CURLE_OBSOLETE57,              /* 57 - NOT IN USE */
  CURLE_SSL_CERTPROBLEM,         /* 58 - problem with the local certificate */
  CURLE_SSL_CIPH...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CIPHER`

```
  CURLE_SSL_CERTPROBLEM,         /* 58 - problem with the local certificate */
  CURLE_SSL_CIPHER,              /* 59 - could not use specified cipher...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CLIENTCERT`

```
  CURLE_PROXY,                   /* 97 - proxy handshake error */
  CURLE_SSL_CLIENTCERT,          /* 98 - client-side certificate required */
  CURLE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
  CURLE_HTTP_POST_ERROR,         /* 34 */
  CURLE_SSL_CONNECT_ERROR,       /* 35 - wrong when connecting with SSL */
  CURLE_BAD_DOWNLOAD_RESUME,     ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_CRL_BADFILE`

```
                                    in 7.18.2) */
  CURLE_SSL_CRL_BADFILE,         /* 82 - could not load CRL file, missing or
                       ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_ENGINE_INITFAILED`

```
                                    that failed */
  CURLE_SSL_ENGINE_INITFAILED,   /* 66 - failed to initialise ENGINE */
  CURLE_LOGIN_DENIED,      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_ENGINE_NOTFOUND`

```
  CURLE_GOT_NOTHING,             /* 52 - when this is a specific error */
  CURLE_SSL_ENGINE_NOTFOUND,     /* 53 - SSL crypto engine not found */
  CU...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_ENGINE_SETFAILED`

```
  CURLE_SSL_ENGINE_NOTFOUND,     /* 53 - SSL crypto engine not found */
  CURLE_SSL_ENGINE_SETFAILED,    /* 54 - can not set SSL crypto engine as
    ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_INVALIDCERTSTATUS`

```
                                     match */
  CURLE_SSL_INVALIDCERTSTATUS,   /* 91 - invalid certificate status */
  CURLE_HTTP2_STREAM,            ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_ISSUER_ERROR`

```
                                    wrong format (Added in 7.19.0) */
  CURLE_SSL_ISSUER_ERROR,        /* 83 - Issuer check failed.  (Added in
       ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_PEER_CERTIFICATE`

```
/* These are scheduled to disappear by 2009 */
#define CURLE_SSL_PEER_CERTIFICATE CURLE_PEER_FAILED_VERIFICATION

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
                                    session will be queued */
  CURLE_SSL_PINNEDPUBKEYNOTMATCH, /* 90 - specified pinned public key did not
          ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_SSL_SHUTDOWN_FAILED`

```

  CURLE_SSL_SHUTDOWN_FAILED,     /* 80 - Failed to shut down the SSL
                                    connection */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TELNET_OPTION_SYNTAX`

```
/* Added for 7.78.0 */
#define CURLE_TELNET_OPTION_SYNTAX CURLE_SETOPT_OPTION_SYNTAX

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_DISKFULL`

```
#define CURLE_FTP_QUOTE_ERROR CURLE_QUOTE_ERROR
#define CURLE_TFTP_DISKFULL CURLE_REMOTE_DISK_FULL
#define CURLE_TFTP_EXISTS CURLE_REMOTE_FILE_EXISTS
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_EXISTS`

```
#define CURLE_TFTP_DISKFULL CURLE_REMOTE_DISK_FULL
#define CURLE_TFTP_EXISTS CURLE_REMOTE_FILE_EXISTS
#define CURLE_HTTP_RANGE_ERROR CURLE_RANGE_ERROR
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_ILLEGAL`

```
  CURLE_REMOTE_DISK_FULL,        /* 70 - out of disk space on server */
  CURLE_TFTP_ILLEGAL,            /* 71 - Illegal TFTP operation */
  CURLE_TFT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_NOSUCHUSER`

```
  CURLE_REMOTE_FILE_EXISTS,      /* 73 - File already exists */
  CURLE_TFTP_NOSUCHUSER,         /* 74 - No such user */
  CURLE_OBSOLETE75,          ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_NOTFOUND`

```
                                    accepted and we failed to login */
  CURLE_TFTP_NOTFOUND,           /* 68 - file not found on server */
  CURLE_TF...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_PERM`

```
  CURLE_TFTP_NOTFOUND,           /* 68 - file not found on server */
  CURLE_TFTP_PERM,               /* 69 - permission problem on server */
  CURLE_...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TFTP_UNKNOWNID`

```
  CURLE_TFTP_ILLEGAL,            /* 71 - Illegal TFTP operation */
  CURLE_TFTP_UNKNOWNID,          /* 72 - Unknown transfer ID */
  CURLE_REMOTE_FILE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TOO_LARGE`

```
  CURLE_UNRECOVERABLE_POLL,      /* 99 - poll/select returned fatal error */
  CURLE_TOO_LARGE,               /* 100 - a value/data met its maximum */...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_TOO_MANY_REDIRECTS`

```
  CURLE_OBSOLETE46,              /* 46 - NOT USED */
  CURLE_TOO_MANY_REDIRECTS,      /* 47 - catch endless re-direct loops */
  CURLE_UNKNOWN_OPTION,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
  CURLE_TOO_MANY_REDIRECTS,      /* 47 - catch endless re-direct loops */
  CURLE_UNKNOWN_OPTION,          /* 48 - User specified an unknown option */...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_UNKNOWN_TELNET_OPTION`

```
/* The following were added in 7.21.5, April 2011 */
#define CURLE_UNKNOWN_TELNET_OPTION CURLE_UNKNOWN_OPTION

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_UNRECOVERABLE_POLL`

```
  CURLE_SSL_CLIENTCERT,          /* 98 - client-side certificate required */
  CURLE_UNRECOVERABLE_POLL,      /* 99 - poll/select returned fatal error...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
  CURLE_OK = 0,
  CURLE_UNSUPPORTED_PROTOCOL,    /* 1 */
  CURLE_FAILED_INIT,             /* 2 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_UPLOAD_FAILED`

```
  CURLE_OBSOLETE24,              /* 24 - NOT USED */
  CURLE_UPLOAD_FAILED,           /* 25 - failed upload "command" */
  CURLE_READ_ERROR,          ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_URL_MALFORMAT`

```
  CURLE_FAILED_INIT,             /* 2 */
  CURLE_URL_MALFORMAT,           /* 3 */
  CURLE_NOT_BUILT_IN,            /* 4 - [was obsoleted in August 200...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_URL_MALFORMAT_USER`

```
#define CURLE_SHARE_IN_USE CURLE_OBSOLETE57
#define CURLE_URL_MALFORMAT_USER CURLE_NOT_BUILT_IN

```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_USE_SSL_FAILED`

```
  CURLE_FILESIZE_EXCEEDED,       /* 63 - Maximum file size exceeded */
  CURLE_USE_SSL_FAILED,          /* 64 - Requested FTP SSL level failed */
  CU...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
  CURLE_COULDNT_CONNECT,         /* 7 */
  CURLE_WEIRD_SERVER_REPLY,      /* 8 */
  CURLE_REMOTE_ACCESS_DENIED,    /* 9 a service was denied by the se...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLE_WRITE_ERROR`

```
  CURLE_HTTP_RETURNED_ERROR,     /* 22 */
  CURLE_WRITE_ERROR,             /* 23 */
  CURLE_OBSOLETE24,              /* 24 - NOT USED */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_DEVICE_BLOCK`

```
  CURLFILETYPE_SYMLINK,
  CURLFILETYPE_DEVICE_BLOCK,
  CURLFILETYPE_DEVICE_CHAR,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_DEVICE_CHAR`

```
  CURLFILETYPE_DEVICE_BLOCK,
  CURLFILETYPE_DEVICE_CHAR,
  CURLFILETYPE_NAMEDPIPE,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_DIRECTORY`

```
  CURLFILETYPE_FILE = 0,
  CURLFILETYPE_DIRECTORY,
  CURLFILETYPE_SYMLINK,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_DOOR`

```
  CURLFILETYPE_SOCKET,
  CURLFILETYPE_DOOR, /* is possible only on Sun Solaris now */

```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_FILE`

```
typedef enum {
  CURLFILETYPE_FILE = 0,
  CURLFILETYPE_DIRECTORY,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_NAMEDPIPE`

```
  CURLFILETYPE_DEVICE_CHAR,
  CURLFILETYPE_NAMEDPIPE,
  CURLFILETYPE_SOCKET,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_SOCKET`

```
  CURLFILETYPE_NAMEDPIPE,
  CURLFILETYPE_SOCKET,
  CURLFILETYPE_DOOR, /* is possible only on Sun Solaris now */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_SYMLINK`

```
  CURLFILETYPE_DIRECTORY,
  CURLFILETYPE_SYMLINK,
  CURLFILETYPE_DEVICE_BLOCK,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFILETYPE_UNKNOWN`

```

  CURLFILETYPE_UNKNOWN /* should never occur */
} curlfiletype;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_FILENAME`

```

#define CURLFINFOFLAG_KNOWN_FILENAME    (1<<0)
#define CURLFINFOFLAG_KNOWN_FILETYPE    (1<<1)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_FILETYPE`

```
#define CURLFINFOFLAG_KNOWN_FILENAME    (1<<0)
#define CURLFINFOFLAG_KNOWN_FILETYPE    (1<<1)
#define CURLFINFOFLAG_KNOWN_TIME        (1<<2)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_GID`

```
#define CURLFINFOFLAG_KNOWN_UID         (1<<4)
#define CURLFINFOFLAG_KNOWN_GID         (1<<5)
#define CURLFINFOFLAG_KNOWN_SIZE        (1<<6)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_HLINKCOUNT`

```
#define CURLFINFOFLAG_KNOWN_SIZE        (1<<6)
#define CURLFINFOFLAG_KNOWN_HLINKCOUNT  (1<<7)

```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_PERM`

```
#define CURLFINFOFLAG_KNOWN_TIME        (1<<2)
#define CURLFINFOFLAG_KNOWN_PERM        (1<<3)
#define CURLFINFOFLAG_KNOWN_UID         (1<<4)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_SIZE`

```
#define CURLFINFOFLAG_KNOWN_GID         (1<<5)
#define CURLFINFOFLAG_KNOWN_SIZE        (1<<6)
#define CURLFINFOFLAG_KNOWN_HLINKCOUNT  (1<<7)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_TIME`

```
#define CURLFINFOFLAG_KNOWN_FILETYPE    (1<<1)
#define CURLFINFOFLAG_KNOWN_TIME        (1<<2)
#define CURLFINFOFLAG_KNOWN_PERM        (1<<3)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFINFOFLAG_KNOWN_UID`

```
#define CURLFINFOFLAG_KNOWN_PERM        (1<<3)
#define CURLFINFOFLAG_KNOWN_UID         (1<<4)
#define CURLFINFOFLAG_KNOWN_GID         (1<<5)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_ARRAY`

```
  CURLFORM_FILECONTENT     CURL_DEPRECATED(7.56.0, "Use curl_mime_data_cb()"),
  CURLFORM_ARRAY           CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_OBSO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_BUFFER`

```

  CURLFORM_BUFFER          CURL_DEPRECATED(7.56.0, "Use curl_mime_filename()"),
  CURLFORM_BUFFERPTR       CURL_DEPRECATED(7.56.0, "Use curl_mime_dat...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_BUFFERLENGTH`

```
  CURLFORM_BUFFERPTR       CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_BUFFERLENGTH    CURL_DEPRECATED(7.56.0, "Use curl_mime_data()")...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_BUFFERPTR`

```
  CURLFORM_BUFFER          CURL_DEPRECATED(7.56.0, "Use curl_mime_filename()"),
  CURLFORM_BUFFERPTR       CURL_DEPRECATED(7.56.0, "Use curl_mime_data...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_CONTENTHEADER`

```
  CURLFORM_CONTENTTYPE     CURL_DEPRECATED(7.56.0, "Use curl_mime_type()"),
  CURLFORM_CONTENTHEADER   CURL_DEPRECATED(7.56.0, "Use curl_mime_headers(...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_CONTENTLEN`

```
  CURLFORM_STREAM          CURL_DEPRECATED(7.56.0, "Use curl_mime_data_cb()"),
  CURLFORM_CONTENTLEN  /* added in 7.46.0, provide a curl_off_t length ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_CONTENTSLENGTH`

```
  CURLFORM_PTRCONTENTS     CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_CONTENTSLENGTH  CURL_DEPRECATED(7.56.0, "Use curl_mime_data()")...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_CONTENTTYPE`

```

  CURLFORM_CONTENTTYPE     CURL_DEPRECATED(7.56.0, "Use curl_mime_type()"),
  CURLFORM_CONTENTHEADER   CURL_DEPRECATED(7.56.0, "Use curl_mime_headers...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_COPYCONTENTS`

```
  CURLFORM_NAMELENGTH      CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_COPYCONTENTS    CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_PTRCONT...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_COPYNAME`

```
  CURLFORM_NOTHING         CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_COPYNAME        CURL_DEPRECATED(7.56.0, "Use curl_mime_name()"),
  CURLFORM_PTRNAME...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_END`

```
  CURLFORM_FILENAME        CURL_DEPRECATED(7.56.0, "Use curl_mime_filename()"),
  CURLFORM_END,
  CURLFORM_OBSOLETE2,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_FILE`

```
  CURLFORM_CONTENTSLENGTH  CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_FILECONTENT     CURL_DEPRECATED(7.56.0, "Use curl_mime_data_cb(...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_FILECONTENT`

```
  CURLFORM_CONTENTSLENGTH  CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_FILECONTENT     CURL_DEPRECATED(7.56.0, "Use curl_mime_data_cb(...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_FILENAME`

```
  CURLFORM_CONTENTHEADER   CURL_DEPRECATED(7.56.0, "Use curl_mime_headers()"),
  CURLFORM_FILENAME        CURL_DEPRECATED(7.56.0, "Use curl_mime_filen...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_LASTENTRY`

```

  CURLFORM_LASTENTRY /* the last unused */
} CURLformoption;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_NAMELENGTH`

```
  CURLFORM_PTRNAME         CURL_DEPRECATED(7.56.0, "Use curl_mime_name()"),
  CURLFORM_NAMELENGTH      CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_COPYCON...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_NOTHING`

```
  /********* the first one is unused ************/
  CURLFORM_NOTHING         CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_COPYNAME        CURL_DEPRECATED(...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_OBSOLETE`

```
  CURLFORM_ARRAY           CURL_DEPRECATED(7.56.0, ""),
  CURLFORM_OBSOLETE,
  CURLFORM_FILE            CURL_DEPRECATED(7.56.0, "Use curl_mime_filedat...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_OBSOLETE2`

```
  CURLFORM_END,
  CURLFORM_OBSOLETE2,

```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_PTRCONTENTS`

```
  CURLFORM_COPYCONTENTS    CURL_DEPRECATED(7.56.0, "Use curl_mime_data()"),
  CURLFORM_PTRCONTENTS     CURL_DEPRECATED(7.56.0, "Use curl_mime_data()")...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_PTRNAME`

```
  CURLFORM_COPYNAME        CURL_DEPRECATED(7.56.0, "Use curl_mime_name()"),
  CURLFORM_PTRNAME         CURL_DEPRECATED(7.56.0, "Use curl_mime_name()")...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORM_STREAM`

```

  CURLFORM_STREAM          CURL_DEPRECATED(7.56.0, "Use curl_mime_data_cb()"),
  CURLFORM_CONTENTLEN  /* added in 7.46.0, provide a curl_off_t length...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFORMcode`

```
  CURL_FORMADD_LAST /* last */
} CURLFORMcode;

```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPAUTH_DEFAULT`

```
typedef enum {
  CURLFTPAUTH_DEFAULT, /* let libcurl decide */
  CURLFTPAUTH_SSL,     /* use "AUTH SSL" */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPAUTH_LAST`

```
  CURLFTPAUTH_TLS,     /* use "AUTH TLS" */
  CURLFTPAUTH_LAST /* not an option, never use */
} curl_ftpauth;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPAUTH_SSL`

```
  CURLFTPAUTH_DEFAULT, /* let libcurl decide */
  CURLFTPAUTH_SSL,     /* use "AUTH SSL" */
  CURLFTPAUTH_TLS,     /* use "AUTH TLS" */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPAUTH_TLS`

```
  CURLFTPAUTH_SSL,     /* use "AUTH SSL" */
  CURLFTPAUTH_TLS,     /* use "AUTH TLS" */
  CURLFTPAUTH_LAST /* not an option, never use */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPMETHOD_DEFAULT`

```
typedef enum {
  CURLFTPMETHOD_DEFAULT,   /* let libcurl pick */
  CURLFTPMETHOD_MULTICWD,  /* single CWD operation for each path part */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPMETHOD_LAST`

```
  CURLFTPMETHOD_SINGLECWD, /* one CWD to full dir, then work on file */
  CURLFTPMETHOD_LAST       /* not an option, never use */
} curl_ftpmethod;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPMETHOD_MULTICWD`

```
  CURLFTPMETHOD_DEFAULT,   /* let libcurl pick */
  CURLFTPMETHOD_MULTICWD,  /* single CWD operation for each path part */
  CURLFTPMETHOD_NOCWD,     ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPMETHOD_NOCWD`

```
  CURLFTPMETHOD_MULTICWD,  /* single CWD operation for each path part */
  CURLFTPMETHOD_NOCWD,     /* no CWD at all */
  CURLFTPMETHOD_SINGLECWD, /* ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPMETHOD_SINGLECWD`

```
  CURLFTPMETHOD_NOCWD,     /* no CWD at all */
  CURLFTPMETHOD_SINGLECWD, /* one CWD to full dir, then work on file */
  CURLFTPMETHOD_LAST       /* n...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_ALL`

```
#define CURLFTPSSL_CONTROL CURLUSESSL_CONTROL
#define CURLFTPSSL_ALL CURLUSESSL_ALL
#define CURLFTPSSL_LAST CURLUSESSL_LAST
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_CCC_ACTIVE`

```
  CURLFTPSSL_CCC_PASSIVE, /* Let the server initiate the shutdown */
  CURLFTPSSL_CCC_ACTIVE,  /* Initiate the shutdown */
  CURLFTPSSL_CCC_LAST     /...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_CCC_LAST`

```
  CURLFTPSSL_CCC_ACTIVE,  /* Initiate the shutdown */
  CURLFTPSSL_CCC_LAST     /* not an option, never use */
} curl_ftpccc;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_CCC_NONE`

```
typedef enum {
  CURLFTPSSL_CCC_NONE,    /* do not send CCC */
  CURLFTPSSL_CCC_PASSIVE, /* Let the server initiate the shutdown */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_CCC_PASSIVE`

```
  CURLFTPSSL_CCC_NONE,    /* do not send CCC */
  CURLFTPSSL_CCC_PASSIVE, /* Let the server initiate the shutdown */
  CURLFTPSSL_CCC_ACTIVE,  /* Init...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_CONTROL`

```
#define CURLFTPSSL_TRY CURLUSESSL_TRY
#define CURLFTPSSL_CONTROL CURLUSESSL_CONTROL
#define CURLFTPSSL_ALL CURLUSESSL_ALL
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_LAST`

```
#define CURLFTPSSL_ALL CURLUSESSL_ALL
#define CURLFTPSSL_LAST CURLUSESSL_LAST
#define curl_ftpssl curl_usessl
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_NONE`

```

#define CURLFTPSSL_NONE CURLUSESSL_NONE
#define CURLFTPSSL_TRY CURLUSESSL_TRY
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTPSSL_TRY`

```
#define CURLFTPSSL_NONE CURLUSESSL_NONE
#define CURLFTPSSL_TRY CURLUSESSL_TRY
#define CURLFTPSSL_CONTROL CURLUSESSL_CONTROL
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTP_CREATE_DIR`

```
typedef enum {
  CURLFTP_CREATE_DIR_NONE,  /* do NOT create missing dirs! */
  CURLFTP_CREATE_DIR,       /* (FTP/SFTP) if CWD fails, try MKD and then ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTP_CREATE_DIR_LAST`

```
                               again even if MKD failed! */
  CURLFTP_CREATE_DIR_LAST   /* not an option, never use */
} curl_ftpcreatedir;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTP_CREATE_DIR_NONE`

```
typedef enum {
  CURLFTP_CREATE_DIR_NONE,  /* do NOT create missing dirs! */
  CURLFTP_CREATE_DIR,       /* (FTP/SFTP) if CWD fails, try MKD and then ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLFTP_CREATE_DIR_RETRY`

```
                               similar magic */
  CURLFTP_CREATE_DIR_RETRY, /* (FTP only) if CWD fails, try MKD and then CWD
                         ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLGSSAPI_DELEGATION_FLAG`

```
#define CURLGSSAPI_DELEGATION_POLICY_FLAG (1<<0) /* if permitted by policy */
#define CURLGSSAPI_DELEGATION_FLAG        (1<<1) /* delegate always */

```

[↑ Back to docs](curl_h_docs.md)

### `CURLGSSAPI_DELEGATION_NONE`

```

#define CURLGSSAPI_DELEGATION_NONE        0      /* no delegation (default) */
#define CURLGSSAPI_DELEGATION_POLICY_FLAG (1<<0) /* if permitted by po...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLGSSAPI_DELEGATION_POLICY_FLAG`

```
#define CURLGSSAPI_DELEGATION_NONE        0      /* no delegation (default) */
#define CURLGSSAPI_DELEGATION_POLICY_FLAG (1<<0) /* if permitted by pol...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLHEADER_SEPARATE`

```
#define CURLHEADER_UNIFIED  0
#define CURLHEADER_SEPARATE (1<<0)

```

[↑ Back to docs](curl_h_docs.md)

### `CURLHEADER_UNIFIED`

```
/* bitmask defines for CURLOPT_HEADEROPT */
#define CURLHEADER_UNIFIED  0
#define CURLHEADER_SEPARATE (1<<0)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLHSTS_`

```

/* CURLHSTS_* are bits for the CURLOPT_HSTS option */
#define CURLHSTS_ENABLE       (long)(1<<0)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLHSTS_ENABLE`

```
/* CURLHSTS_* are bits for the CURLOPT_HSTS option */
#define CURLHSTS_ENABLE       (long)(1<<0)
#define CURLHSTS_READONLYFILE (long)(1<<1)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLHSTS_READONLYFILE`

```
#define CURLHSTS_ENABLE       (long)(1<<0)
#define CURLHSTS_READONLYFILE (long)(1<<1)

```

[↑ Back to docs](curl_h_docs.md)

### `CURLINC_CURL_H`

```
#ifndef CURLINC_CURL_H
#define CURLINC_CURL_H
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO`

```
typedef enum {
  CURLINFO_TEXT = 0,
  CURLINFO_HEADER_IN,    /* 1 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_ACTIVESOCKET`

```
  CURLINFO_COOKIELIST       = CURLINFO_SLIST  + 28,
  CURLINFO_LASTSOCKET  CURL_DEPRECATED(7.45.0, "Use CURLINFO_ACTIVESOCKET")
                      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_APPCONNECT_TIME`

```
  CURLINFO_PRIMARY_IP       = CURLINFO_STRING + 32,
  CURLINFO_APPCONNECT_TIME  = CURLINFO_DOUBLE + 33,
  CURLINFO_CERTINFO         = CURLINFO_PTR    ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_APPCONNECT_TIME_T`

```
  CURLINFO_REDIRECT_TIME_T  = CURLINFO_OFF_T + 55,
  CURLINFO_APPCONNECT_TIME_T = CURLINFO_OFF_T + 56,
  CURLINFO_RETRY_AFTER      = CURLINFO_OFF_T + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CAINFO`

```
  CURLINFO_REFERER          = CURLINFO_STRING + 60,
  CURLINFO_CAINFO           = CURLINFO_STRING + 61,
  CURLINFO_CAPATH           = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CAPATH`

```
  CURLINFO_CAINFO           = CURLINFO_STRING + 61,
  CURLINFO_CAPATH           = CURLINFO_STRING + 62,
  CURLINFO_XFER_ID          = CURLINFO_OFF_T +...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CERTINFO`

```
  /* Collect certificate chain info and allow it to get retrievable with
     CURLINFO_CERTINFO after the transfer is complete. */
  CURLOPT(CURLOPT_C...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONDITION_UNMET`

```
  CURLINFO_CERTINFO         = CURLINFO_PTR    + 34,
  CURLINFO_CONDITION_UNMET  = CURLINFO_LONG   + 35,
  CURLINFO_RTSP_SESSION_ID  = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONNECT_TIME`

```
  CURLINFO_NAMELOOKUP_TIME  = CURLINFO_DOUBLE + 4,
  CURLINFO_CONNECT_TIME     = CURLINFO_DOUBLE + 5,
  CURLINFO_PRETRANSFER_TIME = CURLINFO_DOUBLE + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONNECT_TIME_T`

```
  CURLINFO_NAMELOOKUP_TIME_T = CURLINFO_OFF_T + 51,
  CURLINFO_CONNECT_TIME_T   = CURLINFO_OFF_T + 52,
  CURLINFO_PRETRANSFER_TIME_T = CURLINFO_OFF_T ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONN_ID`

```
  CURLINFO_XFER_ID          = CURLINFO_OFF_T + 63,
  CURLINFO_CONN_ID          = CURLINFO_OFF_T + 64,
  CURLINFO_QUEUE_TIME_T     = CURLINFO_OFF_T + 6...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONTENT_LENGTH_DOWNLOAD`

```
  CURLINFO_FILETIME_T       = CURLINFO_OFF_T  + 14,
  CURLINFO_CONTENT_LENGTH_DOWNLOAD
                       CURL_DEPRECATED(7.55.0,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONTENT_LENGTH_DOWNLOAD_T`

```
                       CURL_DEPRECATED(7.55.0,
                                      "Use CURLINFO_CONTENT_LENGTH_DOWNLOAD_T")
                       ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONTENT_LENGTH_UPLOAD`

```
  CURLINFO_CONTENT_LENGTH_DOWNLOAD_T = CURLINFO_OFF_T  + 15,
  CURLINFO_CONTENT_LENGTH_UPLOAD
                       CURL_DEPRECATED(7.55.0,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONTENT_LENGTH_UPLOAD_T`

```
                       CURL_DEPRECATED(7.55.0,
                                       "Use CURLINFO_CONTENT_LENGTH_UPLOAD_T")
                        ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_CONTENT_TYPE`

```
  CURLINFO_STARTTRANSFER_TIME = CURLINFO_DOUBLE + 17,
  CURLINFO_CONTENT_TYPE     = CURLINFO_STRING + 18,
  CURLINFO_REDIRECT_TIME    = CURLINFO_DOUBL...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_COOKIELIST`

```
  CURLINFO_SSL_ENGINES      = CURLINFO_SLIST  + 27,
  CURLINFO_COOKIELIST       = CURLINFO_SLIST  + 28,
  CURLINFO_LASTSOCKET  CURL_DEPRECATED(7.45.0,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_DATA_IN`

```
  CURLINFO_HEADER_OUT,   /* 2 */
  CURLINFO_DATA_IN,      /* 3 */
  CURLINFO_DATA_OUT,     /* 4 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_DATA_OUT`

```
  CURLINFO_DATA_IN,      /* 3 */
  CURLINFO_DATA_OUT,     /* 4 */
  CURLINFO_SSL_DATA_IN,  /* 5 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_DOUBLE`

```
#define CURLINFO_LONG     0x200000
#define CURLINFO_DOUBLE   0x300000
#define CURLINFO_SLIST    0x400000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_EFFECTIVE_METHOD`

```
  CURLINFO_RETRY_AFTER      = CURLINFO_OFF_T + 57,
  CURLINFO_EFFECTIVE_METHOD = CURLINFO_STRING + 58,
  CURLINFO_PROXY_ERROR      = CURLINFO_LONG + 5...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_EFFECTIVE_URL`

```
  CURLINFO_NONE, /* first, never use this */
  CURLINFO_EFFECTIVE_URL    = CURLINFO_STRING + 1,
  CURLINFO_RESPONSE_CODE    = CURLINFO_LONG   + 2,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_END`

```
  CURLINFO_SSL_DATA_OUT, /* 6 */
  CURLINFO_END
} curl_infotype;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_FILETIME`

```
  CURLINFO_SSL_VERIFYRESULT = CURLINFO_LONG   + 13,
  CURLINFO_FILETIME         = CURLINFO_LONG   + 14,
  CURLINFO_FILETIME_T       = CURLINFO_OFF_T  ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_FILETIME_T`

```
  CURLINFO_FILETIME         = CURLINFO_LONG   + 14,
  CURLINFO_FILETIME_T       = CURLINFO_OFF_T  + 14,
  CURLINFO_CONTENT_LENGTH_DOWNLOAD
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_FTP_ENTRY_PATH`

```
                            = CURLINFO_LONG   + 29,
  CURLINFO_FTP_ENTRY_PATH   = CURLINFO_STRING + 30,
  CURLINFO_REDIRECT_URL     = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HEADER_IN`

```
  CURLINFO_TEXT = 0,
  CURLINFO_HEADER_IN,    /* 1 */
  CURLINFO_HEADER_OUT,   /* 2 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HEADER_OUT`

```
  CURLINFO_HEADER_IN,    /* 1 */
  CURLINFO_HEADER_OUT,   /* 2 */
  CURLINFO_DATA_IN,      /* 3 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HEADER_SIZE`

```
  CURLINFO_SPEED_UPLOAD_T   = CURLINFO_OFF_T  + 10,
  CURLINFO_HEADER_SIZE      = CURLINFO_LONG   + 11,
  CURLINFO_REQUEST_SIZE     = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HTTPAUTH_AVAIL`

```
  CURLINFO_HTTP_CONNECTCODE = CURLINFO_LONG   + 22,
  CURLINFO_HTTPAUTH_AVAIL   = CURLINFO_LONG   + 23,
  CURLINFO_PROXYAUTH_AVAIL  = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HTTP_CODE`

```
/* CURLINFO_RESPONSE_CODE is the new name for the option previously known as
   CURLINFO_HTTP_CODE */
#define CURLINFO_HTTP_CODE CURLINFO_RESPONSE_COD...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HTTP_CONNECTCODE`

```
  CURLINFO_PRIVATE          = CURLINFO_STRING + 21,
  CURLINFO_HTTP_CONNECTCODE = CURLINFO_LONG   + 22,
  CURLINFO_HTTPAUTH_AVAIL   = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_HTTP_VERSION`

```
  CURLINFO_TLS_SSL_PTR      = CURLINFO_PTR    + 45,
  CURLINFO_HTTP_VERSION     = CURLINFO_LONG   + 46,
  CURLINFO_PROXY_SSL_VERIFYRESULT = CURLINFO_L...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_LASTONE`

```
  CURLINFO_USED_PROXY       = CURLINFO_LONG + 66,
  CURLINFO_LASTONE          = 66
} CURLINFO;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_LASTSOCKET`

```
  /* no transfer, set up connection and let application use the socket by
     extracting it with CURLINFO_LASTSOCKET */
  CURLOPT(CURLOPT_CONNECT_ONL...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_LOCAL_IP`

```
  CURLINFO_PRIMARY_PORT     = CURLINFO_LONG   + 40,
  CURLINFO_LOCAL_IP         = CURLINFO_STRING + 41,
  CURLINFO_LOCAL_PORT       = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_LOCAL_PORT`

```
  CURLINFO_LOCAL_IP         = CURLINFO_STRING + 41,
  CURLINFO_LOCAL_PORT       = CURLINFO_LONG   + 42,
  CURLINFO_TLS_SESSION CURL_DEPRECATED(7.48.0,...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_LONG`

```
#define CURLINFO_STRING   0x100000
#define CURLINFO_LONG     0x200000
#define CURLINFO_DOUBLE   0x300000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_MASK`

```
#define CURLINFO_OFF_T    0x600000
#define CURLINFO_MASK     0x0fffff
#define CURLINFO_TYPEMASK 0xf00000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_NAMELOOKUP_TIME`

```
  CURLINFO_TOTAL_TIME       = CURLINFO_DOUBLE + 3,
  CURLINFO_NAMELOOKUP_TIME  = CURLINFO_DOUBLE + 4,
  CURLINFO_CONNECT_TIME     = CURLINFO_DOUBLE + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_NAMELOOKUP_TIME_T`

```
  CURLINFO_TOTAL_TIME_T     = CURLINFO_OFF_T + 50,
  CURLINFO_NAMELOOKUP_TIME_T = CURLINFO_OFF_T + 51,
  CURLINFO_CONNECT_TIME_T   = CURLINFO_OFF_T + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_NONE`

```
typedef enum {
  CURLINFO_NONE, /* first, never use this */
  CURLINFO_EFFECTIVE_URL    = CURLINFO_STRING + 1,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_NUM_CONNECTS`

```
  CURLINFO_OS_ERRNO         = CURLINFO_LONG   + 25,
  CURLINFO_NUM_CONNECTS     = CURLINFO_LONG   + 26,
  CURLINFO_SSL_ENGINES      = CURLINFO_SLIST  ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_OFF_T`

```
#define CURLINFO_SOCKET   0x500000
#define CURLINFO_OFF_T    0x600000
#define CURLINFO_MASK     0x0fffff
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_OS_ERRNO`

```
  CURLINFO_PROXYAUTH_AVAIL  = CURLINFO_LONG   + 24,
  CURLINFO_OS_ERRNO         = CURLINFO_LONG   + 25,
  CURLINFO_NUM_CONNECTS     = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PRETRANSFER_TIME`

```
  CURLINFO_CONNECT_TIME     = CURLINFO_DOUBLE + 5,
  CURLINFO_PRETRANSFER_TIME = CURLINFO_DOUBLE + 6,
  CURLINFO_SIZE_UPLOAD CURL_DEPRECATED(7.55.0, "...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PRETRANSFER_TIME_T`

```
  CURLINFO_CONNECT_TIME_T   = CURLINFO_OFF_T + 52,
  CURLINFO_PRETRANSFER_TIME_T = CURLINFO_OFF_T + 53,
  CURLINFO_STARTTRANSFER_TIME_T = CURLINFO_OFF...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PRIMARY_IP`

```
  CURLINFO_REDIRECT_URL     = CURLINFO_STRING + 31,
  CURLINFO_PRIMARY_IP       = CURLINFO_STRING + 32,
  CURLINFO_APPCONNECT_TIME  = CURLINFO_DOUBLE ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PRIMARY_PORT`

```
  CURLINFO_RTSP_CSEQ_RECV   = CURLINFO_LONG   + 39,
  CURLINFO_PRIMARY_PORT     = CURLINFO_LONG   + 40,
  CURLINFO_LOCAL_IP         = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PRIVATE`

```
  CURLINFO_REDIRECT_COUNT   = CURLINFO_LONG   + 20,
  CURLINFO_PRIVATE          = CURLINFO_STRING + 21,
  CURLINFO_HTTP_CONNECTCODE = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PROTOCOL`

```
  CURLINFO_PROXY_SSL_VERIFYRESULT = CURLINFO_LONG + 47,
  CURLINFO_PROTOCOL    CURL_DEPRECATED(7.85.0, "Use CURLINFO_SCHEME")
                        ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PROXYAUTH_AVAIL`

```
  CURLINFO_HTTPAUTH_AVAIL   = CURLINFO_LONG   + 23,
  CURLINFO_PROXYAUTH_AVAIL  = CURLINFO_LONG   + 24,
  CURLINFO_OS_ERRNO         = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PROXY_ERROR`

```
/*
 * Proxy error codes. Returned in CURLINFO_PROXY_ERROR if CURLE_PROXY was
 * return for the transfers.
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PROXY_SSL_VERIFYRESULT`

```
  CURLINFO_HTTP_VERSION     = CURLINFO_LONG   + 46,
  CURLINFO_PROXY_SSL_VERIFYRESULT = CURLINFO_LONG + 47,
  CURLINFO_PROTOCOL    CURL_DEPRECATED(7.8...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_PTR`

```
#define CURLINFO_SLIST    0x400000
#define CURLINFO_PTR      0x400000 /* same as SLIST */
#define CURLINFO_SOCKET   0x500000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_QUEUE_TIME_T`

```
  CURLINFO_CONN_ID          = CURLINFO_OFF_T + 64,
  CURLINFO_QUEUE_TIME_T     = CURLINFO_OFF_T + 65,
  CURLINFO_USED_PROXY       = CURLINFO_LONG + 66...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REDIRECT_COUNT`

```
  CURLINFO_REDIRECT_TIME    = CURLINFO_DOUBLE + 19,
  CURLINFO_REDIRECT_COUNT   = CURLINFO_LONG   + 20,
  CURLINFO_PRIVATE          = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REDIRECT_TIME`

```
  CURLINFO_CONTENT_TYPE     = CURLINFO_STRING + 18,
  CURLINFO_REDIRECT_TIME    = CURLINFO_DOUBLE + 19,
  CURLINFO_REDIRECT_COUNT   = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REDIRECT_TIME_T`

```
  CURLINFO_STARTTRANSFER_TIME_T = CURLINFO_OFF_T + 54,
  CURLINFO_REDIRECT_TIME_T  = CURLINFO_OFF_T + 55,
  CURLINFO_APPCONNECT_TIME_T = CURLINFO_OFF_...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REDIRECT_URL`

```
  CURLINFO_FTP_ENTRY_PATH   = CURLINFO_STRING + 30,
  CURLINFO_REDIRECT_URL     = CURLINFO_STRING + 31,
  CURLINFO_PRIMARY_IP       = CURLINFO_STRING ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REFERER`

```
  CURLINFO_PROXY_ERROR      = CURLINFO_LONG + 59,
  CURLINFO_REFERER          = CURLINFO_STRING + 60,
  CURLINFO_CAINFO           = CURLINFO_STRING + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_REQUEST_SIZE`

```
  CURLINFO_HEADER_SIZE      = CURLINFO_LONG   + 11,
  CURLINFO_REQUEST_SIZE     = CURLINFO_LONG   + 12,
  CURLINFO_SSL_VERIFYRESULT = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RESPONSE_CODE`

```
  CURLINFO_EFFECTIVE_URL    = CURLINFO_STRING + 1,
  CURLINFO_RESPONSE_CODE    = CURLINFO_LONG   + 2,
  CURLINFO_TOTAL_TIME       = CURLINFO_DOUBLE + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RETRY_AFTER`

```
  CURLINFO_APPCONNECT_TIME_T = CURLINFO_OFF_T + 56,
  CURLINFO_RETRY_AFTER      = CURLINFO_OFF_T + 57,
  CURLINFO_EFFECTIVE_METHOD = CURLINFO_STRING +...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RTSP_CLIENT_CSEQ`

```
  CURLINFO_RTSP_SESSION_ID  = CURLINFO_STRING + 36,
  CURLINFO_RTSP_CLIENT_CSEQ = CURLINFO_LONG   + 37,
  CURLINFO_RTSP_SERVER_CSEQ = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RTSP_CSEQ_RECV`

```
  CURLINFO_RTSP_SERVER_CSEQ = CURLINFO_LONG   + 38,
  CURLINFO_RTSP_CSEQ_RECV   = CURLINFO_LONG   + 39,
  CURLINFO_PRIMARY_PORT     = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RTSP_SERVER_CSEQ`

```
  CURLINFO_RTSP_CLIENT_CSEQ = CURLINFO_LONG   + 37,
  CURLINFO_RTSP_SERVER_CSEQ = CURLINFO_LONG   + 38,
  CURLINFO_RTSP_CSEQ_RECV   = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_RTSP_SESSION_ID`

```
  CURLINFO_CONDITION_UNMET  = CURLINFO_LONG   + 35,
  CURLINFO_RTSP_SESSION_ID  = CURLINFO_STRING + 36,
  CURLINFO_RTSP_CLIENT_CSEQ = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SCHEME`

```
  CURLINFO_PROXY_SSL_VERIFYRESULT = CURLINFO_LONG + 47,
  CURLINFO_PROTOCOL    CURL_DEPRECATED(7.85.0, "Use CURLINFO_SCHEME")
                        ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SIZE_DOWNLOAD`

```
  CURLINFO_SIZE_UPLOAD_T    = CURLINFO_OFF_T  + 7,
  CURLINFO_SIZE_DOWNLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SIZE_DOWNLOAD...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SIZE_DOWNLOAD_T`

```
  CURLINFO_SIZE_DOWNLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SIZE_DOWNLOAD_T")
                            = CURLINFO_DOUBLE ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SIZE_UPLOAD`

```
  CURLINFO_PRETRANSFER_TIME = CURLINFO_DOUBLE + 6,
  CURLINFO_SIZE_UPLOAD CURL_DEPRECATED(7.55.0, "Use CURLINFO_SIZE_UPLOAD_T")
                      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SIZE_UPLOAD_T`

```
  CURLINFO_PRETRANSFER_TIME = CURLINFO_DOUBLE + 6,
  CURLINFO_SIZE_UPLOAD CURL_DEPRECATED(7.55.0, "Use CURLINFO_SIZE_UPLOAD_T")
                      ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SLIST`

```
#define CURLINFO_DOUBLE   0x300000
#define CURLINFO_SLIST    0x400000
#define CURLINFO_PTR      0x400000 /* same as SLIST */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SOCKET`

```
#define CURLINFO_PTR      0x400000 /* same as SLIST */
#define CURLINFO_SOCKET   0x500000
#define CURLINFO_OFF_T    0x600000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SPEED_DOWNLOAD`

```
  CURLINFO_SIZE_DOWNLOAD_T  = CURLINFO_OFF_T  + 8,
  CURLINFO_SPEED_DOWNLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SPEED_DOWNLO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SPEED_DOWNLOAD_T`

```
  CURLINFO_SPEED_DOWNLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SPEED_DOWNLOAD_T")
                            = CURLINFO_DOUBL...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SPEED_UPLOAD`

```
  CURLINFO_SPEED_DOWNLOAD_T = CURLINFO_OFF_T  + 9,
  CURLINFO_SPEED_UPLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SPEED_UPLOAD_T...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SPEED_UPLOAD_T`

```
  CURLINFO_SPEED_UPLOAD
                       CURL_DEPRECATED(7.55.0, "Use CURLINFO_SPEED_UPLOAD_T")
                            = CURLINFO_DOUBLE + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SSL_DATA_IN`

```
  CURLINFO_DATA_OUT,     /* 4 */
  CURLINFO_SSL_DATA_IN,  /* 5 */
  CURLINFO_SSL_DATA_OUT, /* 6 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SSL_DATA_OUT`

```
  CURLINFO_SSL_DATA_IN,  /* 5 */
  CURLINFO_SSL_DATA_OUT, /* 6 */
  CURLINFO_END
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SSL_ENGINES`

```
  CURLINFO_NUM_CONNECTS     = CURLINFO_LONG   + 26,
  CURLINFO_SSL_ENGINES      = CURLINFO_SLIST  + 27,
  CURLINFO_COOKIELIST       = CURLINFO_SLIST  ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_SSL_VERIFYRESULT`

```
  CURLINFO_REQUEST_SIZE     = CURLINFO_LONG   + 12,
  CURLINFO_SSL_VERIFYRESULT = CURLINFO_LONG   + 13,
  CURLINFO_FILETIME         = CURLINFO_LONG   ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_STARTTRANSFER_TIME`

```
  CURLINFO_CONTENT_LENGTH_UPLOAD_T   = CURLINFO_OFF_T  + 16,
  CURLINFO_STARTTRANSFER_TIME = CURLINFO_DOUBLE + 17,
  CURLINFO_CONTENT_TYPE     = CURLI...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_STARTTRANSFER_TIME_T`

```
  CURLINFO_PRETRANSFER_TIME_T = CURLINFO_OFF_T + 53,
  CURLINFO_STARTTRANSFER_TIME_T = CURLINFO_OFF_T + 54,
  CURLINFO_REDIRECT_TIME_T  = CURLINFO_OFF...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_STRING`

```

#define CURLINFO_STRING   0x100000
#define CURLINFO_LONG     0x200000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TEXT`

```
typedef enum {
  CURLINFO_TEXT = 0,
  CURLINFO_HEADER_IN,    /* 1 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TLS_SESSION`

```
   handle, which can be used to obtain further information regarding the
   connection. Asked for with CURLINFO_TLS_SSL_PTR or CURLINFO_TLS_SESSION. *...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TLS_SSL_PTR`

```
   handle, which can be used to obtain further information regarding the
   connection. Asked for with CURLINFO_TLS_SSL_PTR or CURLINFO_TLS_SESSION. *...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TOTAL_TIME`

```
  CURLINFO_RESPONSE_CODE    = CURLINFO_LONG   + 2,
  CURLINFO_TOTAL_TIME       = CURLINFO_DOUBLE + 3,
  CURLINFO_NAMELOOKUP_TIME  = CURLINFO_DOUBLE + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TOTAL_TIME_T`

```
  CURLINFO_SCHEME           = CURLINFO_STRING + 49,
  CURLINFO_TOTAL_TIME_T     = CURLINFO_OFF_T + 50,
  CURLINFO_NAMELOOKUP_TIME_T = CURLINFO_OFF_T +...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_TYPEMASK`

```
#define CURLINFO_MASK     0x0fffff
#define CURLINFO_TYPEMASK 0xf00000

```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_USED_PROXY`

```
  CURLINFO_QUEUE_TIME_T     = CURLINFO_OFF_T + 65,
  CURLINFO_USED_PROXY       = CURLINFO_LONG + 66,
  CURLINFO_LASTONE          = 66
```

[↑ Back to docs](curl_h_docs.md)

### `CURLINFO_XFER_ID`

```
  CURLINFO_CAPATH           = CURLINFO_STRING + 62,
  CURLINFO_XFER_ID          = CURLINFO_OFF_T + 63,
  CURLINFO_CONN_ID          = CURLINFO_OFF_T + ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOCMD_LAST`

```
  CURLIOCMD_RESTARTREAD, /* restart the read stream from start */
  CURLIOCMD_LAST         /* never use */
} curliocmd;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOCMD_NOP`

```
typedef enum {
  CURLIOCMD_NOP,         /* no operation */
  CURLIOCMD_RESTARTREAD, /* restart the read stream from start */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOCMD_RESTARTREAD`

```
  CURLIOCMD_NOP,         /* no operation */
  CURLIOCMD_RESTARTREAD, /* restart the read stream from start */
  CURLIOCMD_LAST         /* never use */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOE_FAILRESTART`

```
  CURLIOE_UNKNOWNCMD,    /* command was unknown to callback */
  CURLIOE_FAILRESTART,   /* failed to restart the read */
  CURLIOE_LAST           /* n...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOE_LAST`

```
  CURLIOE_FAILRESTART,   /* failed to restart the read */
  CURLIOE_LAST           /* never use */
} curlioerr;
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOE_OK`

```
typedef enum {
  CURLIOE_OK,            /* I/O operation successful */
  CURLIOE_UNKNOWNCMD,    /* command was unknown to callback */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLIOE_UNKNOWNCMD`

```
  CURLIOE_OK,            /* I/O operation successful */
  CURLIOE_UNKNOWNCMD,    /* command was unknown to callback */
  CURLIOE_FAILRESTART,   /* fai...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHMATCH_LAST`

```
  CURLKHMATCH_MISSING,  /* no matching host/key found */
  CURLKHMATCH_LAST      /* not for use, only a marker for last-in-list */
};
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHMATCH_MISMATCH`

```
  CURLKHMATCH_OK,       /* match */
  CURLKHMATCH_MISMATCH, /* host found, key mismatch! */
  CURLKHMATCH_MISSING,  /* no matching host/key found */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHMATCH_MISSING`

```
  CURLKHMATCH_MISMATCH, /* host found, key mismatch! */
  CURLKHMATCH_MISSING,  /* no matching host/key found */
  CURLKHMATCH_LAST      /* not for us...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHMATCH_OK`

```
enum curl_khmatch {
  CURLKHMATCH_OK,       /* match */
  CURLKHMATCH_MISMATCH, /* host found, key mismatch! */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_DEFER`

```
  CURLKHSTAT_REJECT, /* reject the connection, return an error */
  CURLKHSTAT_DEFER,  /* do not accept it, but we cannot answer right now.
          ...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_FINE`

```
enum curl_khstat {
  CURLKHSTAT_FINE_ADD_TO_FILE,
  CURLKHSTAT_FINE,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_FINE_ADD_TO_FILE`

```
enum curl_khstat {
  CURLKHSTAT_FINE_ADD_TO_FILE,
  CURLKHSTAT_FINE,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_FINE_REPLACE`

```
                        connection will be left intact etc */
  CURLKHSTAT_FINE_REPLACE, /* accept and replace the wrong key */
  CURLKHSTAT_LAST    /...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_LAST`

```
  CURLKHSTAT_FINE_REPLACE, /* accept and replace the wrong key */
  CURLKHSTAT_LAST    /* not for use, only a marker for last-in-list */
};
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHSTAT_REJECT`

```
  CURLKHSTAT_FINE,
  CURLKHSTAT_REJECT, /* reject the connection, return an error */
  CURLKHSTAT_DEFER,  /* do not accept it, but we cannot answer ri...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE`

```
enum curl_khtype {
  CURLKHTYPE_UNKNOWN,
  CURLKHTYPE_RSA1,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_DSS`

```
  CURLKHTYPE_RSA,
  CURLKHTYPE_DSS,
  CURLKHTYPE_ECDSA,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_ECDSA`

```
  CURLKHTYPE_DSS,
  CURLKHTYPE_ECDSA,
  CURLKHTYPE_ED25519
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_ED25519`

```
  CURLKHTYPE_ECDSA,
  CURLKHTYPE_ED25519
};
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_RSA`

```
  CURLKHTYPE_UNKNOWN,
  CURLKHTYPE_RSA1,
  CURLKHTYPE_RSA,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_RSA1`

```
  CURLKHTYPE_UNKNOWN,
  CURLKHTYPE_RSA1,
  CURLKHTYPE_RSA,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLKHTYPE_UNKNOWN`

```
enum curl_khtype {
  CURLKHTYPE_UNKNOWN,
  CURLKHTYPE_RSA1,
```

[↑ Back to docs](curl_h_docs.md)

### `CURLMIMEOPT_`

```

/* CURLMIMEOPT_ defines are for the CURLOPT_MIME_OPTIONS option. */
#define CURLMIMEOPT_FORMESCAPE  (1<<0) /* Use backslash-escaping for forms. */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLMIMEOPT_FORMESCAPE`

```
/* CURLMIMEOPT_ defines are for the CURLOPT_MIME_OPTIONS option. */
#define CURLMIMEOPT_FORMESCAPE  (1<<0) /* Use backslash-escaping for forms. */

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT`

```

/* This is the CURLOPT_PROGRESSFUNCTION callback prototype. It is now
   considered deprecated but was the only choice up until 7.31.0 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTDEPRECATED`

```
#define CURLOPT(na,t,nu) na = t + nu
#define CURLOPTDEPRECATED(na,t,nu,v,m) na CURL_DEPRECATED(v,m) = t + nu

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_BLOB`

```
#define CURLOPTTYPE_OFF_T         30000
#define CURLOPTTYPE_BLOB          40000

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_CBPOINT`

```
/* 'void *' argument passed untouched to callback */
#define CURLOPTTYPE_CBPOINT     CURLOPTTYPE_OBJECTPOINT

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_FUNCTIONPOINT`

```
#define CURLOPTTYPE_OBJECTPOINT   10000
#define CURLOPTTYPE_FUNCTIONPOINT 20000
#define CURLOPTTYPE_OFF_T         30000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_LONG`

```
   but 32 */
#define CURLOPTTYPE_LONG          0
#define CURLOPTTYPE_OBJECTPOINT   10000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_OBJECTPOINT`

```
#define CURLOPTTYPE_LONG          0
#define CURLOPTTYPE_OBJECTPOINT   10000
#define CURLOPTTYPE_FUNCTIONPOINT 20000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_OFF_T`

```
#define CURLOPTTYPE_FUNCTIONPOINT 20000
#define CURLOPTTYPE_OFF_T         30000
#define CURLOPTTYPE_BLOB          40000
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_SLISTPOINT`

```
/* 'struct curl_slist *' argument */
#define CURLOPTTYPE_SLISTPOINT  CURLOPTTYPE_OBJECTPOINT

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_STRINGPOINT`

```
/* 'char *' argument to a string with a trailing zero */
#define CURLOPTTYPE_STRINGPOINT CURLOPTTYPE_OBJECTPOINT

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPTTYPE_VALUES`

```
/* 'long' argument with a set of values/bitmask */
#define CURLOPTTYPE_VALUES      CURLOPTTYPE_LONG

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_`

```

/* This is the CURLOPT_PROGRESSFUNCTION callback prototype. It is now
   considered deprecated but was the only choice up until 7.31.0 */
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ABSTRACT_UNIX_SOCKET`

```
  /* Path to an abstract Unix domain socket */
  CURLOPT(CURLOPT_ABSTRACT_UNIX_SOCKET, CURLOPTTYPE_STRINGPOINT, 264),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ACCEPTTIMEOUT_MS`

```
     of milliseconds. */
  CURLOPT(CURLOPT_ACCEPTTIMEOUT_MS, CURLOPTTYPE_LONG, 212),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ACCEPT_ENCODING`

```
/*  compatibility with older names */
#define CURLOPT_ENCODING CURLOPT_ACCEPT_ENCODING
#define CURLE_FTP_WEIRD_SERVER_REPLY CURLE_WEIRD_SERVER_REPLY
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ADDRESS_SCOPE`

```
  /* (IPv6) Address scope */
  CURLOPT(CURLOPT_ADDRESS_SCOPE, CURLOPTTYPE_LONG, 171),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ALTSVC`

```

/* CURLALTSVC_* are bits for the CURLOPT_ALTSVC_CTRL option */
#define CURLALTSVC_READONLYFILE (1<<2)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ALTSVC_CTRL`

```

/* CURLALTSVC_* are bits for the CURLOPT_ALTSVC_CTRL option */
#define CURLALTSVC_READONLYFILE (1<<2)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_APPEND`

```
  /* Append instead of overwrite on upload! */
  CURLOPT(CURLOPT_APPEND, CURLOPTTYPE_LONG, 50),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_AUTOREFERER`

```
  /* We want the referrer field set automatically when following locations */
  CURLOPT(CURLOPT_AUTOREFERER, CURLOPTTYPE_LONG, 58),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_AWS_SIGV4`

```
  /* Parameters for V4 signature */
  CURLOPT(CURLOPT_AWS_SIGV4, CURLOPTTYPE_STRINGPOINT, 305),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_BUFFERSIZE`

```
#ifndef CURL_MAX_READ_SIZE
  /* The maximum receive buffer size configurable via CURLOPT_BUFFERSIZE. */
#define CURL_MAX_READ_SIZE (10*1024*1024)
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CAINFO`

```
     this option is used only if SSL_VERIFYPEER is true */
  CURLOPT(CURLOPT_CAINFO, CURLOPTTYPE_STRINGPOINT, 65),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
     this option is used only if SSL_VERIFYPEER is true */
  CURLOPT(CURLOPT_CAINFO_BLOB, CURLOPTTYPE_BLOB, 309),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CAPATH`

```
     this option is used only if SSL_VERIFYPEER is true */
  CURLOPT(CURLOPT_CAPATH, CURLOPTTYPE_STRINGPOINT, 97),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CA_CACHE_TIMEOUT`

```
  /* CA cache timeout */
  CURLOPT(CURLOPT_CA_CACHE_TIMEOUT, CURLOPTTYPE_LONG, 321),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CERTINFO`

```
     CURLINFO_CERTINFO after the transfer is complete. */
  CURLOPT(CURLOPT_CERTINFO, CURLOPTTYPE_LONG, 172),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CHUNK_BGN_FUNCTION`

```

/* return codes for CURLOPT_CHUNK_BGN_FUNCTION */
#define CURL_CHUNK_BGN_FUNC_OK      0
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CHUNK_DATA`

```
  /* Let the application define custom chunk data pointer */
  CURLOPT(CURLOPT_CHUNK_DATA, CURLOPTTYPE_CBPOINT, 201),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CHUNK_END_FUNCTION`

```

/* return codes for CURLOPT_CHUNK_END_FUNCTION */
#define CURL_CHUNK_END_FUNC_OK      0
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CLOSEPOLICY`

```
#define CURLOPT_WRITEINFO CURLOPT_OBSOLETE40
#define CURLOPT_CLOSEPOLICY CURLOPT_OBSOLETE72

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CLOSESOCKETDATA`

```
  CURLOPT(CURLOPT_CLOSESOCKETFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 208),
  CURLOPT(CURLOPT_CLOSESOCKETDATA, CURLOPTTYPE_CBPOINT, 209),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CLOSESOCKETFUNCTION`

```
     should have type curl_closesocket_callback */
  CURLOPT(CURLOPT_CLOSESOCKETFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 208),
  CURLOPT(CURLOPT_CLOSESOCK...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONNECTTIMEOUT`

```
     OK within this time, then fine... This only aborts the connect phase. */
  CURLOPT(CURLOPT_CONNECTTIMEOUT, CURLOPTTYPE_LONG, 78),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONNECTTIMEOUT_MS`

```
  CURLOPT(CURLOPT_TIMEOUT_MS, CURLOPTTYPE_LONG, 155),
  CURLOPT(CURLOPT_CONNECTTIMEOUT_MS, CURLOPTTYPE_LONG, 156),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONNECT_ONLY`

```
     extracting it with CURLINFO_LASTSOCKET */
  CURLOPT(CURLOPT_CONNECT_ONLY, CURLOPTTYPE_LONG, 141),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONNECT_TO`

```
     overrides the URL's host:port (only for the network layer) */
  CURLOPT(CURLOPT_CONNECT_TO, CURLOPTTYPE_SLISTPOINT, 243),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONV_FROM_NETWORK_FUNCTION`

```
     network encoding (instead of using the iconv calls in libcurl) */
  CURLOPTDEPRECATED(CURLOPT_CONV_FROM_NETWORK_FUNCTION,
                    CUR...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONV_FROM_UTF8_FUNCTION`

```
     Note that this is used only for SSL certificate processing */
  CURLOPTDEPRECATED(CURLOPT_CONV_FROM_UTF8_FUNCTION,
                    CURLOPTTYP...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CONV_TO_NETWORK_FUNCTION`

```
     network encoding (instead of using the iconv calls in libcurl) */
  CURLOPTDEPRECATED(CURLOPT_CONV_TO_NETWORK_FUNCTION,
                    CURLO...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COOKIE`

```
  /* Set cookie in request: */
  CURLOPT(CURLOPT_COOKIE, CURLOPTTYPE_STRINGPOINT, 22),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COOKIEFILE`

```
     "cookie awareness" */
  CURLOPT(CURLOPT_COOKIEFILE, CURLOPTTYPE_STRINGPOINT, 31),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COOKIEJAR`

```
     operation. Set filename to "-" (dash) to make it go to stdout. */
  CURLOPT(CURLOPT_COOKIEJAR, CURLOPTTYPE_STRINGPOINT, 82),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COOKIELIST`

```
  /* feed cookie into cookie engine */
  CURLOPT(CURLOPT_COOKIELIST, CURLOPTTYPE_STRINGPOINT, 135),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COOKIESESSION`

```
  /* mark this as start of a cookie session */
  CURLOPT(CURLOPT_COOKIESESSION, CURLOPTTYPE_LONG, 96),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_COPYPOSTFIELDS`

```
  /* POST volatile input fields. */
  CURLOPT(CURLOPT_COPYPOSTFIELDS, CURLOPTTYPE_OBJECTPOINT, 165),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CRLF`

```
  /* send TYPE parameter? */
  CURLOPT(CURLOPT_CRLF, CURLOPTTYPE_LONG, 27),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CRLFILE`

```
  /* CRL file */
  CURLOPT(CURLOPT_CRLFILE, CURLOPTTYPE_STRINGPOINT, 169),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CURLU`

```
  /* Specify URL using CURL URL API. */
  CURLOPT(CURLOPT_CURLU, CURLOPTTYPE_OBJECTPOINT, 282),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_CUSTOMREQUEST`

```
     */
  CURLOPT(CURLOPT_CUSTOMREQUEST, CURLOPTTYPE_STRINGPOINT, 36),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DEBUGDATA`

```
  /* set the data for the debug function */
  CURLOPT(CURLOPT_DEBUGDATA, CURLOPTTYPE_CBPOINT, 95),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
  /* set the debug function */
  CURLOPT(CURLOPT_DEBUGFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 94),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DEFAULT_PROTOCOL`

```
  /* Set the protocol used when curl is given a URL without a protocol */
  CURLOPT(CURLOPT_DEFAULT_PROTOCOL, CURLOPTTYPE_STRINGPOINT, 238),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DIRLISTONLY`

```
  /* bare names when listing directories */
  CURLOPT(CURLOPT_DIRLISTONLY, CURLOPTTYPE_LONG, 48),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DISALLOW_USERNAME_IN_URL`

```
  /* Disallow specifying username/login in URL. */
  CURLOPT(CURLOPT_DISALLOW_USERNAME_IN_URL, CURLOPTTYPE_LONG, 278),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_CACHE_TIMEOUT`

```
  /* DNS cache timeout */
  CURLOPT(CURLOPT_DNS_CACHE_TIMEOUT, CURLOPTTYPE_LONG, 92),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_INTERFACE`

```
   * Only supported by the c-ares DNS backend */
  CURLOPT(CURLOPT_DNS_INTERFACE, CURLOPTTYPE_STRINGPOINT, 221),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_LOCAL_IP4`

```
   * Only supported by the c-ares DNS backend */
  CURLOPT(CURLOPT_DNS_LOCAL_IP4, CURLOPTTYPE_STRINGPOINT, 222),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_LOCAL_IP6`

```
   * Only supported by the c-ares DNS backend */
  CURLOPT(CURLOPT_DNS_LOCAL_IP6, CURLOPTTYPE_STRINGPOINT, 223),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_SERVERS`

```
   * Only supported by the c-ares DNS backend */
  CURLOPT(CURLOPT_DNS_SERVERS, CURLOPTTYPE_STRINGPOINT, 211),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_SHUFFLE_ADDRESSES`

```
  /* shuffle addresses before use when DNS returns multiple */
  CURLOPT(CURLOPT_DNS_SHUFFLE_ADDRESSES, CURLOPTTYPE_LONG, 275),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DNS_USE_GLOBAL_CACHE`

```
  /* DEPRECATED, do not use! */
  CURLOPTDEPRECATED(CURLOPT_DNS_USE_GLOBAL_CACHE, CURLOPTTYPE_LONG, 91,
                    7.11.1, "Use CURLOPT_SHARE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DOH_SSL_VERIFYHOST`

```
  /* Same as CURLOPT_SSL_VERIFYHOST but for DoH (DNS-over-HTTPS) servers. */
  CURLOPT(CURLOPT_DOH_SSL_VERIFYHOST, CURLOPTTYPE_LONG, 307),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DOH_SSL_VERIFYPEER`

```
  /* Same as CURLOPT_SSL_VERIFYPEER but for DoH (DNS-over-HTTPS) servers. */
  CURLOPT(CURLOPT_DOH_SSL_VERIFYPEER, CURLOPTTYPE_LONG, 306),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DOH_SSL_VERIFYSTATUS`

```
  /* Same as CURLOPT_SSL_VERIFYSTATUS but for DoH (DNS-over-HTTPS) servers. */
  CURLOPT(CURLOPT_DOH_SSL_VERIFYSTATUS, CURLOPTTYPE_LONG, 308),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_DOH_URL`

```
  /* DNS-over-HTTPS URL */
  CURLOPT(CURLOPT_DOH_URL, CURLOPTTYPE_STRINGPOINT, 279),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ECH`

```
  /* set ECH configuration */
  CURLOPT(CURLOPT_ECH, CURLOPTTYPE_STRINGPOINT, 325),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_EGDSOCKET`

```
  /* Set to the Entropy Gathering Daemon socket pathname */
  CURLOPTDEPRECATED(CURLOPT_EGDSOCKET, CURLOPTTYPE_STRINGPOINT, 77,
                    7....
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ENCODING`

```
/*  compatibility with older names */
#define CURLOPT_ENCODING CURLOPT_ACCEPT_ENCODING
#define CURLE_FTP_WEIRD_SERVER_REPLY CURLE_WEIRD_SERVER_REPLY
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_ERRORBUFFER`

```
   * bytes big. */
  CURLOPT(CURLOPT_ERRORBUFFER, CURLOPTTYPE_OBJECTPOINT, 10),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_EXPECT_100_TIMEOUT_MS`

```
   * Expect: 100-continue header before sending the data anyway. */
  CURLOPT(CURLOPT_EXPECT_100_TIMEOUT_MS, CURLOPTTYPE_LONG, 227),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FAILONERROR`

```
  /* no output on http error codes >= 400 */
  CURLOPT(CURLOPT_FAILONERROR, CURLOPTTYPE_LONG, 45),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FILE`

```
/* Provide defines for really old option names */
#define CURLOPT_FILE CURLOPT_WRITEDATA /* name changed in 7.9.7 */
#define CURLOPT_INFILE CURLOPT_RE...
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FILETIME`

```
     possible)! Pass a zero to shut it off. */
  CURLOPT(CURLOPT_FILETIME, CURLOPTTYPE_LONG, 69),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FNMATCH_DATA`

```
  /* FNMATCH_FUNCTION user pointer */
  CURLOPT(CURLOPT_FNMATCH_DATA, CURLOPTTYPE_CBPOINT, 202),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FNMATCH_FUNCTION`

```
  /* Change match (fnmatch-like) callback for wildcard matching */
  CURLOPT(CURLOPT_FNMATCH_FUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 200),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FOLLOWLOCATION`

```
  /* use Location: Luke! */
  CURLOPT(CURLOPT_FOLLOWLOCATION, CURLOPTTYPE_LONG, 52),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FORBID_REUSE`

```
     makes the operation slower and is less friendly for the network. */
  CURLOPT(CURLOPT_FORBID_REUSE, CURLOPTTYPE_LONG, 75),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FRESH_CONNECT`

```
     operation slower and is less friendly for the network. */
  CURLOPT(CURLOPT_FRESH_CONNECT, CURLOPTTYPE_LONG, 74),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTPAPPEND`

```
#define CURLOPT_SSLKEYPASSWD CURLOPT_KEYPASSWD
#define CURLOPT_FTPAPPEND CURLOPT_APPEND
#define CURLOPT_FTPLISTONLY CURLOPT_DIRLISTONLY
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTPLISTONLY`

```
#define CURLOPT_FTPAPPEND CURLOPT_APPEND
#define CURLOPT_FTPLISTONLY CURLOPT_DIRLISTONLY
#define CURLOPT_FTP_SSL CURLOPT_USE_SSL
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTPPORT`

```
     Use i.e '-' to use default address. */
  CURLOPT(CURLOPT_FTPPORT, CURLOPTTYPE_STRINGPOINT, 17),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTPSSLAUTH`

```

/* parameter for the CURLOPT_FTPSSLAUTH option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_ACCOUNT`

```
     "account" info */
  CURLOPT(CURLOPT_FTP_ACCOUNT, CURLOPTTYPE_STRINGPOINT, 134),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_ALTERNATIVE_TO_USER`

```
  /* Pointer to command string to send if USER/PASS fails. */
  CURLOPT(CURLOPT_FTP_ALTERNATIVE_TO_USER, CURLOPTTYPE_STRINGPOINT, 147),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_CREATE_MISSING_DIRS`

```

/* parameter for the CURLOPT_FTP_CREATE_MISSING_DIRS option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_FILEMETHOD`

```

/* parameter for the CURLOPT_FTP_FILEMETHOD option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_RESPONSE_TIMEOUT`

```
/* */
#define CURLOPT_FTP_RESPONSE_TIMEOUT CURLOPT_SERVER_RESPONSE_TIMEOUT

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_SKIP_PASV_IP`

```
     control connection. */
  CURLOPT(CURLOPT_FTP_SKIP_PASV_IP, CURLOPTTYPE_LONG, 137),

```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_SSL`

```

/* parameter for the CURLOPT_FTP_SSL_CCC option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_SSL_CCC`

```

/* parameter for the CURLOPT_FTP_SSL_CCC option */
typedef enum {
```

[↑ Back to docs](curl_h_docs.md)

### `CURLOPT_FTP_USE_EPRT`

```
     attempted before the good old traditional PORT command. */
  CURLOPT(CURLOPT_FTP_USE_EPRT, CURLOPTTYPE_LONG, 106),

```

[↑ Back to docs](curl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
