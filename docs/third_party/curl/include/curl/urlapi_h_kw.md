# Keywords Index: urlapi.h

**Source:** `third_party/curl/include/curl/urlapi.h`
**Total Keywords:** 247

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_h_docs.md)

### `API`

```
#ifndef CURLINC_URLAPI_H
#define CURLINC_URLAPI_H
```

[↑ Back to docs](urlapi_h_docs.md)

### `Allow`

```
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
   ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `accept`

```
                                           components */
#define CURLU_NO_GUESS_SCHEME (1<<15)   /* for get, do not accept a guess */

```

[↑ Back to docs](urlapi_h_docs.md)

### `act`

```
#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `added`

```
  CURLUPART_FRAGMENT,
  CURLUPART_ZONEID /* added in 7.65.0 */
} CURLUPart;
```

[↑ Back to docs](urlapi_h_docs.md)

### `afterwards`

```
 * handle. Returns error code. The returned pointer MUST be freed with
 * curl_free() afterwards.
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `allow`

```
                                           missing */
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_I...
```

[↑ Back to docs](urlapi_h_docs.md)

### `allowed`

```
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `append`

```
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_G...
```

[↑ Back to docs](urlapi_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `authority`

```
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
   ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLINC_URLAPI_H`

```
#ifndef CURLINC_URLAPI_H
#define CURLINC_URLAPI_H
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU`

```
typedef enum {
  CURLUE_OK,
  CURLUE_BAD_HANDLE,          /* 1 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_FILE_URL`

```
  CURLUE_NO_ZONEID,           /* 18 */
  CURLUE_BAD_FILE_URL,        /* 19 */
  CURLUE_BAD_FRAGMENT,        /* 20 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_FRAGMENT`

```
  CURLUE_BAD_FILE_URL,        /* 19 */
  CURLUE_BAD_FRAGMENT,        /* 20 */
  CURLUE_BAD_HOSTNAME,        /* 21 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_HANDLE`

```
  CURLUE_OK,
  CURLUE_BAD_HANDLE,          /* 1 */
  CURLUE_BAD_PARTPOINTER,     /* 2 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_HOSTNAME`

```
  CURLUE_BAD_FRAGMENT,        /* 20 */
  CURLUE_BAD_HOSTNAME,        /* 21 */
  CURLUE_BAD_IPV6,            /* 22 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_IPV6`

```
  CURLUE_BAD_HOSTNAME,        /* 21 */
  CURLUE_BAD_IPV6,            /* 22 */
  CURLUE_BAD_LOGIN,           /* 23 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_LOGIN`

```
  CURLUE_BAD_IPV6,            /* 22 */
  CURLUE_BAD_LOGIN,           /* 23 */
  CURLUE_BAD_PASSWORD,        /* 24 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_PARTPOINTER`

```
  CURLUE_BAD_HANDLE,          /* 1 */
  CURLUE_BAD_PARTPOINTER,     /* 2 */
  CURLUE_MALFORMED_INPUT,     /* 3 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_PASSWORD`

```
  CURLUE_BAD_LOGIN,           /* 23 */
  CURLUE_BAD_PASSWORD,        /* 24 */
  CURLUE_BAD_PATH,            /* 25 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_PATH`

```
  CURLUE_BAD_PASSWORD,        /* 24 */
  CURLUE_BAD_PATH,            /* 25 */
  CURLUE_BAD_QUERY,           /* 26 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_PORT_NUMBER`

```
  CURLUE_MALFORMED_INPUT,     /* 3 */
  CURLUE_BAD_PORT_NUMBER,     /* 4 */
  CURLUE_UNSUPPORTED_SCHEME,  /* 5 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_QUERY`

```
  CURLUE_BAD_PATH,            /* 25 */
  CURLUE_BAD_QUERY,           /* 26 */
  CURLUE_BAD_SCHEME,          /* 27 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_SCHEME`

```
  CURLUE_BAD_QUERY,           /* 26 */
  CURLUE_BAD_SCHEME,          /* 27 */
  CURLUE_BAD_SLASHES,         /* 28 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_SLASHES`

```
  CURLUE_BAD_SCHEME,          /* 27 */
  CURLUE_BAD_SLASHES,         /* 28 */
  CURLUE_BAD_USER,            /* 29 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_BAD_USER`

```
  CURLUE_BAD_SLASHES,         /* 28 */
  CURLUE_BAD_USER,            /* 29 */
  CURLUE_LACKS_IDN,           /* 30 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_LACKS_IDN`

```
  CURLUE_BAD_USER,            /* 29 */
  CURLUE_LACKS_IDN,           /* 30 */
  CURLUE_TOO_LARGE,           /* 31 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_LAST`

```
  CURLUE_TOO_LARGE,           /* 31 */
  CURLUE_LAST
} CURLUcode;
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_MALFORMED_INPUT`

```
  CURLUE_BAD_PARTPOINTER,     /* 2 */
  CURLUE_MALFORMED_INPUT,     /* 3 */
  CURLUE_BAD_PORT_NUMBER,     /* 4 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_FRAGMENT`

```
  CURLUE_NO_QUERY,            /* 16 */
  CURLUE_NO_FRAGMENT,         /* 17 */
  CURLUE_NO_ZONEID,           /* 18 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_HOST`

```
  CURLUE_NO_OPTIONS,          /* 13 */
  CURLUE_NO_HOST,             /* 14 */
  CURLUE_NO_PORT,             /* 15 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_OPTIONS`

```
  CURLUE_NO_PASSWORD,         /* 12 */
  CURLUE_NO_OPTIONS,          /* 13 */
  CURLUE_NO_HOST,             /* 14 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_PASSWORD`

```
  CURLUE_NO_USER,             /* 11 */
  CURLUE_NO_PASSWORD,         /* 12 */
  CURLUE_NO_OPTIONS,          /* 13 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_PORT`

```
  CURLUE_NO_HOST,             /* 14 */
  CURLUE_NO_PORT,             /* 15 */
  CURLUE_NO_QUERY,            /* 16 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_QUERY`

```
  CURLUE_NO_PORT,             /* 15 */
  CURLUE_NO_QUERY,            /* 16 */
  CURLUE_NO_FRAGMENT,         /* 17 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_SCHEME`

```
  CURLUE_UNKNOWN_PART,        /* 9 */
  CURLUE_NO_SCHEME,           /* 10 */
  CURLUE_NO_USER,             /* 11 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_USER`

```
  CURLUE_NO_SCHEME,           /* 10 */
  CURLUE_NO_USER,             /* 11 */
  CURLUE_NO_PASSWORD,         /* 12 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_NO_ZONEID`

```
  CURLUE_NO_FRAGMENT,         /* 17 */
  CURLUE_NO_ZONEID,           /* 18 */
  CURLUE_BAD_FILE_URL,        /* 19 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_OK`

```
typedef enum {
  CURLUE_OK,
  CURLUE_BAD_HANDLE,          /* 1 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_OUT_OF_MEMORY`

```
  CURLUE_URLDECODE,           /* 6 */
  CURLUE_OUT_OF_MEMORY,       /* 7 */
  CURLUE_USER_NOT_ALLOWED,    /* 8 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_TOO_LARGE`

```
  CURLUE_LACKS_IDN,           /* 30 */
  CURLUE_TOO_LARGE,           /* 31 */
  CURLUE_LAST
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_UNKNOWN_PART`

```
  CURLUE_USER_NOT_ALLOWED,    /* 8 */
  CURLUE_UNKNOWN_PART,        /* 9 */
  CURLUE_NO_SCHEME,           /* 10 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_UNSUPPORTED_SCHEME`

```
  CURLUE_BAD_PORT_NUMBER,     /* 4 */
  CURLUE_UNSUPPORTED_SCHEME,  /* 5 */
  CURLUE_URLDECODE,           /* 6 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_URLDECODE`

```
  CURLUE_UNSUPPORTED_SCHEME,  /* 5 */
  CURLUE_URLDECODE,           /* 6 */
  CURLUE_OUT_OF_MEMORY,       /* 7 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUE_USER_NOT_ALLOWED`

```
  CURLUE_OUT_OF_MEMORY,       /* 7 */
  CURLUE_USER_NOT_ALLOWED,    /* 8 */
  CURLUE_UNKNOWN_PART,        /* 9 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_FRAGMENT`

```
  CURLUPART_QUERY,
  CURLUPART_FRAGMENT,
  CURLUPART_ZONEID /* added in 7.65.0 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_HOST`

```
  CURLUPART_OPTIONS,
  CURLUPART_HOST,
  CURLUPART_PORT,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_OPTIONS`

```
  CURLUPART_PASSWORD,
  CURLUPART_OPTIONS,
  CURLUPART_HOST,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_PASSWORD`

```
  CURLUPART_USER,
  CURLUPART_PASSWORD,
  CURLUPART_OPTIONS,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_PATH`

```
  CURLUPART_PORT,
  CURLUPART_PATH,
  CURLUPART_QUERY,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_PORT`

```
  CURLUPART_HOST,
  CURLUPART_PORT,
  CURLUPART_PATH,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_QUERY`

```
  CURLUPART_PATH,
  CURLUPART_QUERY,
  CURLUPART_FRAGMENT,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_SCHEME`

```
  CURLUPART_URL,
  CURLUPART_SCHEME,
  CURLUPART_USER,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_URL`

```
typedef enum {
  CURLUPART_URL,
  CURLUPART_SCHEME,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_USER`

```
  CURLUPART_SCHEME,
  CURLUPART_USER,
  CURLUPART_PASSWORD,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPART_ZONEID`

```
  CURLUPART_FRAGMENT,
  CURLUPART_ZONEID /* added in 7.65.0 */
} CURLUPart;
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUPart`

```
  CURLUPART_ZONEID /* added in 7.65.0 */
} CURLUPart;

```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_ALLOW_SPACE`

```
                                           scheme is unknown. */
#define CURLU_ALLOW_SPACE (1<<11)       /* Allow spaces in the URL */
#define CURLU_P...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_APPENDQUERY`

```
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_G...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_DEFAULT_PORT`

```

#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_DEFAULT_SCHEME`

```
                                           default for the scheme */
#define CURLU_DEFAULT_SCHEME (1<<2)     /* return default scheme if
             ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_DISALLOW_USER`

```
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_GET_EMPTY`

```
#define CURLU_PUNY2IDN (1<<13)          /* punycode => IDN conversion */
#define CURLU_GET_EMPTY (1<<14)         /* allow empty queries and fragments
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_GUESS_SCHEME`

```
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#defin...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
                                           missing */
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_I...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_NO_AUTHORITY`

```
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
   ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_NO_DEFAULT_PORT`

```
#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_NO_GUESS_SCHEME`

```
                                           components */
#define CURLU_NO_GUESS_SCHEME (1<<15)   /* for get, do not accept a guess */

```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_PATH_AS_IS`

```
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CUR...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_PUNY2IDN`

```
#define CURLU_PUNYCODE (1<<12)          /* get the hostname in punycode */
#define CURLU_PUNY2IDN (1<<13)          /* punycode => IDN conversion */
#d...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_PUNYCODE`

```
#define CURLU_ALLOW_SPACE (1<<11)       /* Allow spaces in the URL */
#define CURLU_PUNYCODE (1<<12)          /* get the hostname in punycode */
#defi...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_URLDECODE`

```
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU_URLDECODE (1<<6)          /* URL decode on get */
#define CURLU_U...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLU_URLENCODE`

```
#define CURLU_URLDECODE (1<<6)          /* URL decode on get */
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `CURLUcode`

```
  CURLUE_LAST
} CURLUcode;

```

[↑ Back to docs](urlapi_h_docs.md)

### `CURL_EXTERN`

```
 */
CURL_EXTERN CURLU *curl_url(void);

```

[↑ Back to docs](urlapi_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `Curl_URL`

```

typedef struct Curl_URL CURLU;

```

[↑ Back to docs](urlapi_h_docs.md)

### `char`

```
CURL_EXTERN CURLUcode curl_url_get(const CURLU *handle, CURLUPart what,
                                   char **part, unsigned int flags);

```

[↑ Back to docs](urlapi_h_docs.md)

### `clears`

```
 * error code. The passed in string will be copied. Passing a NULL instead of
 * a part string, clears that part.
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `code`

```

/* the error codes for the URL API */
typedef enum {
```

[↑ Back to docs](urlapi_h_docs.md)

### `codes`

```

/* the error codes for the URL API */
typedef enum {
```

[↑ Back to docs](urlapi_h_docs.md)

### `components`

```
                                           when extracting the URL or the
                                           components */
#define CURLU_NO_GU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `const`

```
 */
CURL_EXTERN CURLU *curl_url_dup(const CURLU *in);

```

[↑ Back to docs](urlapi_h_docs.md)

### `conversion`

```
#define CURLU_PUNYCODE (1<<12)          /* get the hostname in punycode */
#define CURLU_PUNY2IDN (1<<13)          /* punycode => IDN conversion */
#d...
```

[↑ Back to docs](urlapi_h_docs.md)

### `copied`

```
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL instea...
```

[↑ Back to docs](urlapi_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `creates`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_free`

```
 * handle. Returns error code. The returned pointer MUST be freed with
 * curl_free() afterwards.
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url_cleanup`

```
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url_dup`

```
/*
 * curl_url_dup() duplicates a CURLU handle and returns a new copy. The new
 * handle must also be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url_get`

```
/*
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url_set`

```
/*
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL ins...
```

[↑ Back to docs](urlapi_h_docs.md)

### `curl_url_strerror`

```
/*
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
```

[↑ Back to docs](urlapi_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `decode`

```
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU_URLDECODE (1<<6)          /* URL decode on get */
#define CURLU_U...
```

[↑ Back to docs](urlapi_h_docs.md)

### `default`

```

#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
```

[↑ Back to docs](urlapi_h_docs.md)

### `define`

```
#ifndef CURLINC_URLAPI_H
#define CURLINC_URLAPI_H
/***************************************************************************
```

[↑ Back to docs](urlapi_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `dot`

```
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CUR...
```

[↑ Back to docs](urlapi_h_docs.md)

### `duplicates`

```
/*
 * curl_url_dup() duplicates a CURLU handle and returns a new copy. The new
 * handle must also be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `empty`

```
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
   ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `encode`

```
#define CURLU_URLDECODE (1<<6)          /* URL decode on get */
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `end`

```
extern "C" {
#endif

```

[↑ Back to docs](urlapi_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](urlapi_h_docs.md)

### `enum`

```
/* the error codes for the URL API */
typedef enum {
  CURLUE_OK,
```

[↑ Back to docs](urlapi_h_docs.md)

### `equivalent`

```
/*
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
```

[↑ Back to docs](urlapi_h_docs.md)

### `error`

```

/* the error codes for the URL API */
typedef enum {
```

[↑ Back to docs](urlapi_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `extern`

```
#ifdef  __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](urlapi_h_docs.md)

### `extracting`

```
#define CURLU_GET_EMPTY (1<<14)         /* allow empty queries and fragments
                                           when extracting the URL or the...
```

[↑ Back to docs](urlapi_h_docs.md)

### `extracts`

```
/*
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
```

[↑ Back to docs](urlapi_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `flags`

```
CURL_EXTERN CURLUcode curl_url_get(const CURLU *handle, CURLUPart what,
                                   char **part, unsigned int flags);

```

[↑ Back to docs](urlapi_h_docs.md)

### `for`

```

/* the error codes for the URL API */
typedef enum {
```

[↑ Back to docs](urlapi_h_docs.md)

### `form`

```
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_G...
```

[↑ Back to docs](urlapi_h_docs.md)

### `fragments`

```
#define CURLU_PUNY2IDN (1<<13)          /* punycode => IDN conversion */
#define CURLU_GET_EMPTY (1<<14)         /* allow empty queries and fragments
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `free`

```
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `freed`

```
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `frees`

```
/*
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with t...
```

[↑ Back to docs](urlapi_h_docs.md)

### `from`

```
/*
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
```

[↑ Back to docs](urlapi_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](urlapi_h_docs.md)


## G

### `get`

```
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU_URLDECODE (1<<6)          /* URL decode on get */
#define CURLU_U...
```

[↑ Back to docs](urlapi_h_docs.md)

### `guess`

```
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#defin...
```

[↑ Back to docs](urlapi_h_docs.md)

### `guessing`

```
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#defin...
```

[↑ Back to docs](urlapi_h_docs.md)


## H

### `handle`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `hostname`

```
#define CURLU_ALLOW_SPACE (1<<11)       /* Allow spaces in the URL */
#define CURLU_PUNYCODE (1<<12)          /* get the hostname in punycode */
#defi...
```

[↑ Back to docs](urlapi_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `human`

```
/*
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
```

[↑ Back to docs](urlapi_h_docs.md)


## I

### `IDN`

```
  CURLUE_BAD_USER,            /* 29 */
  CURLUE_LACKS_IDN,           /* 30 */
  CURLUE_TOO_LARGE,           /* 31 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `ifdef`

```

#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](urlapi_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_URLAPI_H
#define CURLINC_URLAPI_H
```

[↑ Back to docs](urlapi_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `include`

```

#include "curl.h"

```

[↑ Back to docs](urlapi_h_docs.md)

### `instead`

```
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL instea...
```

[↑ Back to docs](urlapi_h_docs.md)

### `int`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `into`

```
/*
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
```

[↑ Back to docs](urlapi_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `leave`

```
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CUR...
```

[↑ Back to docs](urlapi_h_docs.md)

### `legacy`

```
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#defin...
```

[↑ Back to docs](urlapi_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)


## M

### `MUST`

```
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
 * curl_free...
```

[↑ Back to docs](urlapi_h_docs.md)

### `Must`

```
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `matches`

```
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
                                           if the port number matches the...
```

[↑ Back to docs](urlapi_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `meaningful`

```
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
 * mes...
```

[↑ Back to docs](urlapi_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `messages`

```
 * readable error string. This is useful for printing meaningful error
 * messages.
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `missing`

```
#define CURLU_DEFAULT_SCHEME (1<<2)     /* return default scheme if
                                           missing */
#define CURLU_NON_SUPPORT_SC...
```

[↑ Back to docs](urlapi_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `must`

```
 * curl_url_dup() duplicates a CURLU handle and returns a new copy. The new
 * handle must also be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)


## N

### `NULL`

```
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL instea...
```

[↑ Back to docs](urlapi_h_docs.md)

### `new`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `non`

```
                                           missing */
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_I...
```

[↑ Back to docs](urlapi_h_docs.md)

### `not`

```
                                           components */
#define CURLU_NO_GUESS_SCHEME (1<<15)   /* for get, do not accept a guess */

```

[↑ Back to docs](urlapi_h_docs.md)

### `number`

```

#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
```

[↑ Back to docs](urlapi_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)


## P

### `Passing`

```
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL instea...
```

[↑ Back to docs](urlapi_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `parsing`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `passed`

```
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL instea...
```

[↑ Back to docs](urlapi_h_docs.md)

### `password`

```
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU...
```

[↑ Back to docs](urlapi_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_h_docs.md)

### `pointer`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `port`

```

#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
```

[↑ Back to docs](urlapi_h_docs.md)

### `previously`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `printing`

```
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
 * mes...
```

[↑ Back to docs](urlapi_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `punycode`

```
#define CURLU_ALLOW_SPACE (1<<11)       /* Allow spaces in the URL */
#define CURLU_PUNYCODE (1<<12)          /* get the hostname in punycode */
#defi...
```

[↑ Back to docs](urlapi_h_docs.md)


## Q

### `queries`

```
#define CURLU_PUNY2IDN (1<<13)          /* punycode => IDN conversion */
#define CURLU_GET_EMPTY (1<<14)         /* allow empty queries and fragments
...
```

[↑ Back to docs](urlapi_h_docs.md)


## R

### `Returns`

```
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
 * curl_free...
```

[↑ Back to docs](urlapi_h_docs.md)

### `readable`

```
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
 * mes...
```

[↑ Back to docs](urlapi_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `related`

```
/*
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with t...
```

[↑ Back to docs](urlapi_h_docs.md)

### `resources`

```
/*
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with t...
```

[↑ Back to docs](urlapi_h_docs.md)

### `return`

```

#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
```

[↑ Back to docs](urlapi_h_docs.md)

### `returned`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `returns`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `scheme`

```
                                           if the port number matches the
                                           default for the scheme */
#define...
```

[↑ Back to docs](urlapi_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `sequences`

```
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CUR...
```

[↑ Back to docs](urlapi_h_docs.md)

### `set`

```
#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `sets`

```
/*
 * curl_url_set() sets a specific part of the URL in a CURLU handle. Returns
 * error code. The passed in string will be copied. Passing a NULL ins...
```

[↑ Back to docs](urlapi_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `spaces`

```
                                           scheme is unknown. */
#define CURLU_ALLOW_SPACE (1<<11)       /* Allow spaces in the URL */
#define CURLU_P...
```

[↑ Back to docs](urlapi_h_docs.md)

### `specific`

```
/*
 * curl_url_get() extracts a specific part of the URL from a CURLU
 * handle. Returns error code. The returned pointer MUST be freed with
```

[↑ Back to docs](urlapi_h_docs.md)

### `string`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `strings`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `struct`

```

typedef struct Curl_URL CURLU;

```

[↑ Back to docs](urlapi_h_docs.md)

### `style`

```
#define CURLU_URLENCODE (1<<7)          /* URL encode on set */
#define CURLU_APPENDQUERY (1<<8)        /* append a form style part */
#define CURLU_G...
```

[↑ Back to docs](urlapi_h_docs.md)

### `supported`

```
                                           missing */
#define CURLU_NON_SUPPORT_SCHEME (1<<3) /* allow non-supported scheme */
#define CURLU_PATH_AS_I...
```

[↑ Back to docs](urlapi_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `that`

```
 * error code. The passed in string will be copied. Passing a NULL instead of
 * a part string, clears that part.
 */
```

[↑ Back to docs](urlapi_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)

### `turns`

```
/*
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
```

[↑ Back to docs](urlapi_h_docs.md)

### `typedef`

```
/* the error codes for the URL API */
typedef enum {
  CURLUE_OK,
```

[↑ Back to docs](urlapi_h_docs.md)


## U

### `URL`

```
#ifndef CURLINC_URLAPI_H
#define CURLINC_URLAPI_H
```

[↑ Back to docs](urlapi_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](urlapi_h_docs.md)

### `unknown`

```
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
                                           scheme is unknown. */
#define CUR...
```

[↑ Back to docs](urlapi_h_docs.md)

### `unsigned`

```
CURL_EXTERN CURLUcode curl_url_get(const CURLU *handle, CURLUPart what,
                                   char **part, unsigned int flags);

```

[↑ Back to docs](urlapi_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `used`

```
/*
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with t...
```

[↑ Back to docs](urlapi_h_docs.md)

### `useful`

```
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
 * mes...
```

[↑ Back to docs](urlapi_h_docs.md)

### `user`

```
#define CURLU_PATH_AS_IS (1<<4)         /* leave dot sequences */
#define CURLU_DISALLOW_USER (1<<5)      /* no user+password allowed */
#define CURLU...
```

[↑ Back to docs](urlapi_h_docs.md)


## V

### `value`

```
/*
 * curl_url_strerror() turns a CURLUcode value into the equivalent human
 * readable error string. This is useful for printing meaningful error
```

[↑ Back to docs](urlapi_h_docs.md)

### `void`

```
 */
CURL_EXTERN CURLU *curl_url(void);

```

[↑ Back to docs](urlapi_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_h_docs.md)

### `was`

```
#define CURLU_DEFAULT_PORT (1<<0)       /* return default port number */
#define CURLU_NO_DEFAULT_PORT (1<<1)    /* act as if no port number was set,
...
```

[↑ Back to docs](urlapi_h_docs.md)

### `what`

```
 */
CURL_EXTERN CURLUcode curl_url_get(const CURLU *handle, CURLUPart what,
                                   char **part, unsigned int flags);
```

[↑ Back to docs](urlapi_h_docs.md)

### `when`

```
#define CURLU_GUESS_SCHEME (1<<9)       /* legacy curl-style guessing */
#define CURLU_NO_AUTHORITY (1<<10)      /* Allow empty authority when the
   ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_h_docs.md)

### `will`

```
 * curl_url_cleanup() frees the CURLU handle and related resources used for
 * the URL parsing. It will not free strings previously returned with the ...
```

[↑ Back to docs](urlapi_h_docs.md)

### `with`

```
 * curl_url() creates a new CURLU handle and returns a pointer to it.
 * Must be freed with curl_url_cleanup().
 */
```

[↑ Back to docs](urlapi_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
