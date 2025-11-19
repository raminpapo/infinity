# Keywords Index: multi.h

**Source:** `third_party/curl/include/curl/multi.h`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_h_docs.md)

### `Ask`

```
  *
  * Desc:    Ask curl for its fd_set sets. The app can use these to select() or
  *          poll() on. We want curl_multi_perform() called as soo...
```

[↑ Back to docs](multi_h_docs.md)

### `above`

```
                                    curl_socket_t s, /* socket */
                                    int what,        /* see above */
               ...
```

[↑ Back to docs](multi_h_docs.md)

### `action`

```
 *          application to pass in one of the file descriptors that have been
 *          detected to have "action" on them and let libcurl perform.
 ...
```

[↑ Back to docs](multi_h_docs.md)

### `actually`

```
  *          as soon as the reads and writes are done. This function does not
  *          require that there actually is data available for reading o...
```

[↑ Back to docs](multi_h_docs.md)

### `add`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `added`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `additional`

```
 * Desc:     Poll on all fds within a CURLM set as well as any
 *           additional fds passed to the function.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `after`

```
 *          of structs. It also writes the number of messages left in the
 *          queue (after this read) in the integer the second argument point...
```

[↑ Back to docs](multi_h_docs.md)

### `again`

```
  CURLM_ADDED_ALREADY,   /* an easy handle already added to a multi handle was
                            attempted to get added - again */
  CURLM_R...
```

[↑ Back to docs](multi_h_docs.md)

### `all`

```
/*
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #inc...
```

[↑ Back to docs](multi_h_docs.md)

### `allocated`

```
 *
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL point...
```

[↑ Back to docs](multi_h_docs.md)

### `allow`

```
 *
 * Desc:    An alternative version of curl_multi_perform() that allows the
 *          application to pass in one of the file descriptors that have...
```

[↑ Back to docs](multi_h_docs.md)

### `allowed`

```
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait befor...
```

[↑ Back to docs](multi_h_docs.md)

### `allows`

```
 *
 * Desc:    An alternative version of curl_multi_perform() that allows the
 *          application to pass in one of the file descriptors that have...
```

[↑ Back to docs](multi_h_docs.md)

### `already`

```
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
  CURLM_ADDED_ALREADY,   /* an easy handle already added to a multi handle ...
```

[↑ Back to docs](multi_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `alternative`

```
 *
 * Desc:    An alternative version of curl_multi_perform() that allows the
 *          application to pass in one of the file descriptors that have...
```

[↑ Back to docs](multi_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `any`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `api`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `app`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `application`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `applications`

```
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #includ...
```

[↑ Back to docs](multi_h_docs.md)

### `approves`

```
 * Desc: This callback gets called when a new stream is being pushed by the
 *       server. It approves or denies the new stream. It can also decide
...
```

[↑ Back to docs](multi_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `argument`

```
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION...
```

[↑ Back to docs](multi_h_docs.md)

### `array`

```
 *
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL point...
```

[↑ Back to docs](multi_h_docs.md)

### `ask`

```
  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.

```

[↑ Back to docs](multi_h_docs.md)

### `association`

```
 *
 * Desc:    This function sets an association in the multi handle between the
 *          given socket and a private pointer of the application. Th...
```

[↑ Back to docs](multi_h_docs.md)

### `attached`

```
 * break existing (wrongly written) libcurl applications, we leave it as-is
 * but with this warning attached.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `attempted`

```
  CURLM_ADDED_ALREADY,   /* an easy handle already added to a multi handle was
                            attempted to get added - again */
  CURLM_R...
```

[↑ Back to docs](multi_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `away`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)


## B

### `BUILDING_LIBCURL`

```

#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
```

[↑ Back to docs](multi_h_docs.md)

### `Based`

```

/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
```

[↑ Back to docs](multi_h_docs.md)

### `backwards`

```
 *          must never expose complex structs to applications, as then we will
 *          undoubtably get backwards compatibility problems in the fut...
```

[↑ Back to docs](multi_h_docs.md)

### `bad`

```
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function called with a bad parameter */
  CURLM_ABORT...
```

[↑ Back to docs](multi_h_docs.md)

### `basic`

```
 *          The 'CURLMsg' struct is meant to be very simple and only contain
 *          very basic information. If more involved information is wante...
```

[↑ Back to docs](multi_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_h_docs.md)

### `been`

```
 * Desc:    An alternative version of curl_multi_perform() that allows the
 *          application to pass in one of the file descriptors that have be...
```

[↑ Back to docs](multi_h_docs.md)

### `before`

```
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait befor...
```

[↑ Back to docs](multi_h_docs.md)

### `being`

```
 *          and that should/could/would be used in subsequent
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          ...
```

[↑ Back to docs](multi_h_docs.md)

### `below`

```
#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() i...
```

[↑ Back to docs](multi_h_docs.md)

### `between`

```
 *
 * Desc:    This function sets an association in the multi handle between the
 *          given socket and a private pointer of the application. Th...
```

[↑ Back to docs](multi_h_docs.md)

### `bitmask`

```

/* bitmask bits for CURLMOPT_PIPELINING */
#define CURLPIPE_NOTHING   0L
```

[↑ Back to docs](multi_h_docs.md)

### `bits`

```

/* bitmask bits for CURLMOPT_PIPELINING */
#define CURLPIPE_NOTHING   0L
```

[↑ Back to docs](multi_h_docs.md)

### `blocked`

```

  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),
```

[↑ Back to docs](multi_h_docs.md)

### `break`

```
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave it a...
```

[↑ Back to docs](multi_h_docs.md)

### `bug`

```
  CURLM_OUT_OF_MEMORY,   /* if you ever get this, you are in deep sh*t */
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,    ...
```

[↑ Back to docs](multi_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `CURL`

```
#ifndef CURLINC_MULTI_H
#define CURLINC_MULTI_H
```

[↑ Back to docs](multi_h_docs.md)

### `CURLINC_MULTI_H`

```
#ifndef CURLINC_MULTI_H
#define CURLINC_MULTI_H
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM`

```
#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
#else
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_CHUNK_LENGTH_PENALTY_SIZE`

```
     will not be considered for pipelining */
  CURLOPT(CURLMOPT_CHUNK_LENGTH_PENALTY_SIZE, CURLOPTTYPE_OFF_T, 10),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE`

```
     will not be considered for pipelining */
  CURLOPT(CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE, CURLOPTTYPE_OFF_T, 9),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_LASTENTRY`

```

  CURLMOPT_LASTENTRY /* the last unused */
} CURLMoption;
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_MAXCONNECTS`

```
  /* maximum number of entries in the connection cache */
  CURLOPT(CURLMOPT_MAXCONNECTS, CURLOPTTYPE_LONG, 6),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_MAX_CONCURRENT_STREAMS`

```
  /* maximum number of concurrent streams to support on a connection */
  CURLOPT(CURLMOPT_MAX_CONCURRENT_STREAMS, CURLOPTTYPE_LONG, 16),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_MAX_HOST_CONNECTIONS`

```
  /* maximum number of (pipelining) connections to one host */
  CURLOPT(CURLMOPT_MAX_HOST_CONNECTIONS, CURLOPTTYPE_LONG, 7),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_MAX_PIPELINE_LENGTH`

```
  /* maximum number of requests in a pipeline */
  CURLOPT(CURLMOPT_MAX_PIPELINE_LENGTH, CURLOPTTYPE_LONG, 8),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_MAX_TOTAL_CONNECTIONS`

```
  /* maximum number of open connections in total */
  CURLOPT(CURLMOPT_MAX_TOTAL_CONNECTIONS, CURLOPTTYPE_LONG, 13),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_PIPELINING`

```

/* bitmask bits for CURLMOPT_PIPELINING */
#define CURLPIPE_NOTHING   0L
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_PIPELINING_SERVER_BL`

```
  /* a list of server types that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SERVER_BL, CURLOPTTYPE_OBJECTPOINT, 12),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_PIPELINING_SITE_BL`

```
  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_PUSHDATA`

```
  /* This is the argument passed to the server push callback */
  CURLOPT(CURLMOPT_PUSHDATA, CURLOPTTYPE_OBJECTPOINT, 15),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_PUSHFUNCTION`

```
   /* This is the server push callback function pointer */
  CURLOPT(CURLMOPT_PUSHFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 14),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_SOCKETDATA`

```
  /* This is the argument passed to the socket callback */
  CURLOPT(CURLMOPT_SOCKETDATA, CURLOPTTYPE_OBJECTPOINT, 2),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_SOCKETFUNCTION`

```
  /* This is the socket callback function pointer */
  CURLOPT(CURLMOPT_SOCKETFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 1),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_TIMERDATA`

```
  /* This is the argument passed to the timer callback */
  CURLOPT(CURLMOPT_TIMERDATA, CURLOPTTYPE_OBJECTPOINT, 5),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMOPT_TIMERFUNCTION`

```
   /* This is the timer callback function pointer */
  CURLOPT(CURLMOPT_TIMERFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 4),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMSG`

```
typedef enum {
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMSG_DONE`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMSG_LAST`

```
                   the CURLcode of the transfer */
  CURLMSG_LAST /* last, not used */
} CURLMSG;
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMSG_NONE`

```
typedef enum {
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_ABORTED_BY_CALLBACK`

```
  CURLM_BAD_FUNCTION_ARGUMENT, /* function called with a bad parameter */
  CURLM_ABORTED_BY_CALLBACK,
  CURLM_UNRECOVERABLE_POLL,
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_ADDED_ALREADY`

```
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
  CURLM_ADDED_ALREADY,   /* an easy handle already added to a multi handle ...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_BAD_EASY_HANDLE`

```
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CUR...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_BAD_FUNCTION_ARGUMENT`

```
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function called with a bad parameter */
  CURLM_ABORT...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_BAD_HANDLE`

```
  CURLM_OK,
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/va...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_BAD_SOCKET`

```
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_CALL_MULTI_PERFORM`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_CALL_MULTI_SOCKET`

```
/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
   curl_...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_INTERNAL_ERROR`

```
  CURLM_OUT_OF_MEMORY,   /* if you ever get this, you are in deep sh*t */
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,    ...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_LAST`

```
  CURLM_UNRECOVERABLE_POLL,
  CURLM_LAST
} CURLMcode;
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_OK`

```
                                    curl_multi_socket*() soon */
  CURLM_OK,
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM han...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_OUT_OF_MEMORY`

```
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CURLM_OUT_OF_MEMORY,   /* if you ever get this, you are in deep sh*t */
  CURLM_INT...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_RECURSIVE_API_CALL`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_UNKNOWN_OPTION`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_UNRECOVERABLE_POLL`

```
  CURLM_ABORTED_BY_CALLBACK,
  CURLM_UNRECOVERABLE_POLL,
  CURLM_LAST
```

[↑ Back to docs](multi_h_docs.md)

### `CURLM_WAKEUP_FAILURE`

```
                               callback */
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function c...
```

[↑ Back to docs](multi_h_docs.md)

### `CURLMcode`

```
  CURLM_LAST
} CURLMcode;

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMoption`

```
  CURLMOPT_LASTENTRY /* the last unused */
} CURLMoption;

```

[↑ Back to docs](multi_h_docs.md)

### `CURLMsg`

```

struct CURLMsg {
  CURLMSG msg;       /* what this message means */
```

[↑ Back to docs](multi_h_docs.md)

### `CURLOPT`

```
  /* This is the socket callback function pointer */
  CURLOPT(CURLMOPT_SOCKETFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 1),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLOPTTYPE_FUNCTIONPOINT`

```
  /* This is the socket callback function pointer */
  CURLOPT(CURLMOPT_SOCKETFUNCTION, CURLOPTTYPE_FUNCTIONPOINT, 1),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLOPTTYPE_LONG`

```
    /* set to 1 to enable pipelining for this multi handle */
  CURLOPT(CURLMOPT_PIPELINING, CURLOPTTYPE_LONG, 3),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLOPTTYPE_OBJECTPOINT`

```
  /* This is the argument passed to the socket callback */
  CURLOPT(CURLMOPT_SOCKETDATA, CURLOPTTYPE_OBJECTPOINT, 2),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLOPTTYPE_OFF_T`

```
     will not be considered for pipelining */
  CURLOPT(CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE, CURLOPTTYPE_OFF_T, 9),

```

[↑ Back to docs](multi_h_docs.md)

### `CURLPIPE_HTTP1`

```
#define CURLPIPE_NOTHING   0L
#define CURLPIPE_HTTP1     1L
#define CURLPIPE_MULTIPLEX 2L
```

[↑ Back to docs](multi_h_docs.md)

### `CURLPIPE_MULTIPLEX`

```
#define CURLPIPE_HTTP1     1L
#define CURLPIPE_MULTIPLEX 2L

```

[↑ Back to docs](multi_h_docs.md)

### `CURLPIPE_NOTHING`

```
/* bitmask bits for CURLMOPT_PIPELINING */
#define CURLPIPE_NOTHING   0L
#define CURLPIPE_HTTP1     1L
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_ALLOW_OLD_MULTI_SOCKET`

```

#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_CSELECT_ERR`

```
#define CURL_CSELECT_OUT  0x02
#define CURL_CSELECT_ERR  0x04

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_CSELECT_IN`

```

#define CURL_CSELECT_IN   0x01
#define CURL_CSELECT_OUT  0x02
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_CSELECT_OUT`

```
#define CURL_CSELECT_IN   0x01
#define CURL_CSELECT_OUT  0x02
#define CURL_CSELECT_ERR  0x04
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_DEPRECATED`

```

CURL_EXTERN CURLMcode CURL_DEPRECATED(7.19.5, "Use curl_multi_socket_action()")
curl_multi_socket(CURLM *multi_handle, curl_socket_t s, int *running_...
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_EXTERN`

```
 */
CURL_EXTERN CURLM *curl_multi_init(void);

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_POLL_IN`

```
#define CURL_POLL_NONE   0
#define CURL_POLL_IN     1
#define CURL_POLL_OUT    2
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_POLL_INOUT`

```
#define CURL_POLL_OUT    2
#define CURL_POLL_INOUT  3
#define CURL_POLL_REMOVE 4
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_POLL_NONE`

```
 */
#define CURL_POLL_NONE   0
#define CURL_POLL_IN     1
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_POLL_OUT`

```
#define CURL_POLL_IN     1
#define CURL_POLL_OUT    2
#define CURL_POLL_INOUT  3
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_POLL_REMOVE`

```
#define CURL_POLL_INOUT  3
#define CURL_POLL_REMOVE 4

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_PUSH_DENY`

```
 *
 * Returns: CURL_PUSH_OK, CURL_PUSH_DENY or CURL_PUSH_ERROROUT
 */
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_PUSH_ERROROUT`

```
 *
 * Returns: CURL_PUSH_OK, CURL_PUSH_DENY or CURL_PUSH_ERROROUT
 */
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_PUSH_OK`

```
 *
 * Returns: CURL_PUSH_OK, CURL_PUSH_DENY or CURL_PUSH_ERROROUT
 */
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_SOCKET_BAD`

```

#define CURL_SOCKET_TIMEOUT CURL_SOCKET_BAD

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_SOCKET_TIMEOUT`

```

#define CURL_SOCKET_TIMEOUT CURL_SOCKET_BAD

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_STRICTER`

```

#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_WAIT_POLLIN`

```
 * to cover platforms without poll(). */
#define CURL_WAIT_POLLIN    0x0001
#define CURL_WAIT_POLLPRI   0x0002
```

[↑ Back to docs](multi_h_docs.md)

### `CURL_WAIT_POLLOUT`

```
#define CURL_WAIT_POLLPRI   0x0002
#define CURL_WAIT_POLLOUT   0x0004

```

[↑ Back to docs](multi_h_docs.md)

### `CURL_WAIT_POLLPRI`

```
#define CURL_WAIT_POLLIN    0x0001
#define CURL_WAIT_POLLPRI   0x0002
#define CURL_WAIT_POLLOUT   0x0004
```

[↑ Back to docs](multi_h_docs.md)

### `CURLcode`

```
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the transfer */
  CURLMSG_LAST /* last, not us...
```

[↑ Back to docs](multi_h_docs.md)

### `Called`

```
 *
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait be...
```

[↑ Back to docs](multi_h_docs.md)

### `Cleans`

```
  *
  * Desc:    Cleans up and removes a whole multi stack. It does not free or
  *          touch any individual easy handles in any way. We need to ...
```

[↑ Back to docs](multi_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `Curl_multi`

```
#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
#else
```

[↑ Back to docs](multi_h_docs.md)

### `cache`

```

  /* maximum number of entries in the connection cache */
  CURLOPT(CURLMOPT_MAXCONNECTS, CURLOPTTYPE_LONG, 6),
```

[↑ Back to docs](multi_h_docs.md)

### `call`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `callback`

```
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                               callback */
  CURLM_WAKEUP_FAILURE,  /* wakeup ...
```

[↑ Back to docs](multi_h_docs.md)

### `called`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `calling`

```
 *
 *          The data the returned pointer points to will not survive calling
 *          curl_multi_cleanup().
```

[↑ Back to docs](multi_h_docs.md)

### `calls`

```
  *
  * Desc:    When the app thinks there is data available for curl it calls this
  *          function to read/write whatever there is right now. T...
```

[↑ Back to docs](multi_h_docs.md)

### `can`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)

### `case`

```
  *          require that there actually is data available for reading or that
  *          data can be written, it can be called just in case. It ret...
```

[↑ Back to docs](multi_h_docs.md)

### `change`

```
 *
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait be...
```

[↑ Back to docs](multi_h_docs.md)

### `char`

```
 */
CURL_EXTERN const char *curl_multi_strerror(CURLMcode);

```

[↑ Back to docs](multi_h_docs.md)

### `check`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)

### `chunk`

```

  /* a connection with a chunk length longer than this
     will not be considered for pipelining */
```

[↑ Back to docs](multi_h_docs.md)

### `code`

```
  CURLM_LAST
} CURLMcode;

```

[↑ Back to docs](multi_h_docs.md)

### `compatibility`

```
 *          must never expose complex structs to applications, as then we will
 *          undoubtably get backwards compatibility problems in the fut...
```

[↑ Back to docs](multi_h_docs.md)

### `completed`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `completely`

```
 *       server. It approves or denies the new stream. It can also decide
 *       to completely fail the connection.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `complex`

```
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          must never expose complex structs to applications, as then we ...
```

[↑ Back to docs](multi_h_docs.md)

### `complicated`

```
  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.

```

[↑ Back to docs](multi_h_docs.md)

### `concerns`

```
  CURLMSG msg;       /* what this message means */
  CURL *easy_handle; /* the handle it concerns */
  union {
```

[↑ Back to docs](multi_h_docs.md)

### `concurrent`

```

  /* maximum number of concurrent streams to support on a connection */
  CURLOPT(CURLMOPT_MAX_CONCURRENT_STREAMS, CURLOPTTYPE_LONG, 16),
```

[↑ Back to docs](multi_h_docs.md)

### `connection`

```

  /* maximum number of entries in the connection cache */
  CURLOPT(CURLMOPT_MAXCONNECTS, CURLOPTTYPE_LONG, 6),
```

[↑ Back to docs](multi_h_docs.md)

### `connections`

```

  /* maximum number of (pipelining) connections to one host */
  CURLOPT(CURLMOPT_MAX_HOST_CONNECTIONS, CURLOPTTYPE_LONG, 7),
```

[↑ Back to docs](multi_h_docs.md)

### `considered`

```
  /* a connection with a content-length longer than this
     will not be considered for pipelining */
  CURLOPT(CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE,...
```

[↑ Back to docs](multi_h_docs.md)

### `const`

```
/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
```

[↑ Back to docs](multi_h_docs.md)

### `constants`

```
/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
```

[↑ Back to docs](multi_h_docs.md)

### `contain`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `contains`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `content`

```

  /* a connection with a content-length longer than this
     will not be considered for pipelining */
```

[↑ Back to docs](multi_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multi_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `could`

```
 *          we will provide the particular "transfer handle" in that struct
 *          and that should/could/would be used in subsequent
 *          ...
```

[↑ Back to docs](multi_h_docs.md)

### `cover`

```
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
#define CURL_WAIT_POLLIN    0x0001
```

[↑ Back to docs](multi_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_easy_getinfo`

```
 *          and that should/could/would be used in subsequent
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          ...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_handle`

```
CURL_EXTERN CURLMcode curl_multi_add_handle(CURLM *multi_handle,
                                            CURL *curl_handle);

```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_add_handle`

```
/*
 * Name:    curl_multi_add_handle()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_assign`

```
/*
 * Name:    curl_multi_assign()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_cleanup`

```
 /*
  * Name:    curl_multi_cleanup()
  *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_fdset`

```
 /*
  * Name:    curl_multi_fdset()
  *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_get_handles`

```
/*
 * Name:    curl_multi_get_handles()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_info_read`

```
/*
 * Name:    curl_multi_info_read()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_init`

```
/*
 * Name:    curl_multi_init()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_perform`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_poll`

```
/*
 * Name:     curl_multi_poll()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_remove_handle`

```
 /*
  * Name:    curl_multi_remove_handle()
  *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_setopt`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_socket`

```
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon */
  CURLM_OK,
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_socket_action`

```

CURL_EXTERN CURLMcode CURL_DEPRECATED(7.19.5, "Use curl_multi_socket_action()")
curl_multi_socket(CURLM *multi_handle, curl_socket_t s, int *running_...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_socket_all`

```
 * Name:    curl_multi_socket() and
 *          curl_multi_socket_all()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_strerror`

```
/*
 * Name:    curl_multi_strerror()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_timeout`

```
/*
 * Name:    curl_multi_timeout()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_timer_callback`

```
/*
 * Name:    curl_multi_timer_callback
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_wait`

```
/*
 * Name:     curl_multi_wait()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_waitfds`

```
/*
 * Name:    curl_multi_waitfds()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_multi_wakeup`

```
/*
 * Name:     curl_multi_wakeup()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_push_callback`

```
/*
 * Name: curl_push_callback
 *
```

[↑ Back to docs](multi_h_docs.md)

### `curl_pushheader_byname`

```
                                        size_t num);
CURL_EXTERN char *curl_pushheader_byname(struct curl_pushheaders *h,
                            ...
```

[↑ Back to docs](multi_h_docs.md)

### `curl_pushheader_bynum`

```

CURL_EXTERN char *curl_pushheader_bynum(struct curl_pushheaders *h,
                                        size_t num);
```

[↑ Back to docs](multi_h_docs.md)

### `curl_pushheaders`

```

struct curl_pushheaders;  /* forward declaration only */

```

[↑ Back to docs](multi_h_docs.md)

### `curl_socket_callback`

```

typedef int (*curl_socket_callback)(CURL *easy,      /* easy handle */
                                    curl_socket_t s, /* socket */
```

[↑ Back to docs](multi_h_docs.md)

### `curl_socket_t`

```
struct curl_waitfd {
  curl_socket_t fd;
  short events;
```

[↑ Back to docs](multi_h_docs.md)

### `curl_waitfd`

```

struct curl_waitfd {
  curl_socket_t fd;
```

[↑ Back to docs](multi_h_docs.md)

### `currently`

```
 *
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL point...
```

[↑ Back to docs](multi_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `Desc`

```
 *
 * Desc:    initialize multi-style curl usage
 *
```

[↑ Back to docs](multi_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `data`

```
  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.

```

[↑ Back to docs](multi_h_docs.md)

### `decide`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `decides`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `declaration`

```

struct curl_pushheaders;  /* forward declaration only */

```

[↑ Back to docs](multi_h_docs.md)

### `deep`

```
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CURLM_OUT_OF_MEMORY,   /* if you ever get this, you are in deep sh*t */
  CURLM_INT...
```

[↑ Back to docs](multi_h_docs.md)

### `define`

```
#ifndef CURLINC_MULTI_H
#define CURLINC_MULTI_H
/***************************************************************************
```

[↑ Back to docs](multi_h_docs.md)

### `defined`

```

#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
```

[↑ Back to docs](multi_h_docs.md)

### `denies`

```
 * Desc: This callback gets called when a new stream is being pushed by the
 *       server. It approves or denies the new stream. It can also decide
...
```

[↑ Back to docs](multi_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `descriptors`

```

  o Enable the application to select() on its own file descriptors and curl's
    file descriptors simultaneous easily.
```

[↑ Back to docs](multi_h_docs.md)

### `details`

```
 *          error code from the transfer or just the fact that a transfer is
 *          completed. More details on these should be written down as we...
```

[↑ Back to docs](multi_h_docs.md)

### `detected`

```
 *          application to pass in one of the file descriptors that have been
 *          detected to have "action" on them and let libcurl perform.
 ...
```

[↑ Back to docs](multi_h_docs.md)

### `detects`

```
 *
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait be...
```

[↑ Back to docs](multi_h_docs.md)

### `did`

```
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION...
```

[↑ Back to docs](multi_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `does`

```
  *          function to read/write whatever there is right now. This returns
  *          as soon as the reads and writes are done. This function doe...
```

[↑ Back to docs](multi_h_docs.md)

### `done`

```
  *          function to read/write whatever there is right now. This returns
  *          as soon as the reads and writes are done. This function doe...
```

[↑ Back to docs](multi_h_docs.md)

### `down`

```
 *          error code from the transfer or just the fact that a transfer is
 *          completed. More details on these should be written down as we...
```

[↑ Back to docs](multi_h_docs.md)


## E

### `Enable`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `each`

```
 *
 *          Repeated calls to this function will return a new struct each
 *          time, until a special "end of msgs" struct is returned as a s...
```

[↑ Back to docs](multi_h_docs.md)

### `easily`

```
  o Enable the application to select() on its own file descriptors and curl's
    file descriptors simultaneous easily.

```

[↑ Back to docs](multi_h_docs.md)

### `easy`

```
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CUR...
```

[↑ Back to docs](multi_h_docs.md)

### `easy_handle`

```
  CURLMSG msg;       /* what this message means */
  CURL *easy_handle; /* the handle it concerns */
  union {
```

[↑ Back to docs](multi_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `else`

```
typedef struct Curl_multi CURLM;
#else
typedef void CURLM;
```

[↑ Back to docs](multi_h_docs.md)

### `enable`

```

    /* set to 1 to enable pipelining for this multi handle */
  CURLOPT(CURLMOPT_PIPELINING, CURLOPTTYPE_LONG, 3),
```

[↑ Back to docs](multi_h_docs.md)

### `end`

```
  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.

```

[↑ Back to docs](multi_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](multi_h_docs.md)

### `entries`

```

  /* maximum number of entries in the connection cache */
  CURLOPT(CURLMOPT_MAXCONNECTS, CURLOPTTYPE_LONG, 6),
```

[↑ Back to docs](multi_h_docs.md)

### `entry`

```
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL pointer....
```

[↑ Back to docs](multi_h_docs.md)

### `enum`

```

typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
```

[↑ Back to docs](multi_h_docs.md)

### `equivalent`

```
 * Desc:    The curl_multi_strerror function may be used to turn a CURLMcode
 *          value into the equivalent human readable error string. This i...
```

[↑ Back to docs](multi_h_docs.md)

### `error`

```
 *
 * Returns: CURLMcode type, general multi error code.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `errors`

```
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. There mi...
```

[↑ Back to docs](multi_h_docs.md)

### `especially`

```
 * itself includes this file and we expect user applications to do #include
 * <curl/curl.h> without the need for especially including multi.h.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `etc`

```
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. There mi...
```

[↑ Back to docs](multi_h_docs.md)

### `ev_bitmask`

```
                                               curl_socket_t s,
                                               int ev_bitmask,
                       ...
```

[↑ Back to docs](multi_h_docs.md)

### `even`

```
  curl_socket_t fd;
  short events;
  short revents;
```

[↑ Back to docs](multi_h_docs.md)

### `events`

```
  curl_socket_t fd;
  short events;
  short revents;
```

[↑ Back to docs](multi_h_docs.md)

### `ever`

```
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CURLM_OUT_OF_MEMORY,   /* if you ever get this, you are in deep sh*t */
  CURLM_INT...
```

[↑ Back to docs](multi_h_docs.md)

### `exc_fd_set`

```
                                       fd_set *write_fd_set,
                                       fd_set *exc_fd_set,
                              ...
```

[↑ Back to docs](multi_h_docs.md)

### `existing`

```
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave it a...
```

[↑ Back to docs](multi_h_docs.md)

### `expect`

```
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #includ...
```

[↑ Back to docs](multi_h_docs.md)

### `explicitly`

```
/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
```

[↑ Back to docs](multi_h_docs.md)

### `expose`

```
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          must never expose complex structs to applications, as then we ...
```

[↑ Back to docs](multi_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `extern`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `external`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `extra_fds`

```
CURL_EXTERN CURLMcode curl_multi_wait(CURLM *multi_handle,
                                      struct curl_waitfd extra_fds[],
                     ...
```

[↑ Back to docs](multi_h_docs.md)

### `extra_nfds`

```
                                      struct curl_waitfd extra_fds[],
                                      unsigned int extra_nfds,
                 ...
```

[↑ Back to docs](multi_h_docs.md)


## F

### `For`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `fact`

```
 *          the individual transfers. Messages include informationals such as
 *          error code from the transfer or just the fact that a transfe...
```

[↑ Back to docs](multi_h_docs.md)

### `fail`

```
                               callback */
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function c...
```

[↑ Back to docs](multi_h_docs.md)

### `failed`

```
                               callback */
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function c...
```

[↑ Back to docs](multi_h_docs.md)

### `failure`

```
 *
 * Returns: NULL on failure, otherwise a CURL **array pointer
 */
```

[↑ Back to docs](multi_h_docs.md)

### `fd_count`

```
                                         unsigned int size,
                                         unsigned int *fd_count);

```

[↑ Back to docs](multi_h_docs.md)

### `fd_set`

```
  *
  * Desc:    Ask curl for its fd_set sets. The app can use these to select() or
  *          poll() on. We want curl_multi_perform() called as soo...
```

[↑ Back to docs](multi_h_docs.md)

### `fds`

```
 /*
  * Name:    curl_multi_fdset()
  *
```

[↑ Back to docs](multi_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `filled`

```
 *
 * Returns: A pointer to a filled-in struct, or NULL if it failed or ran out
 *          of structs. It also writes the number of messages left in ...
```

[↑ Back to docs](multi_h_docs.md)

### `final`

```
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL pointer....
```

[↑ Back to docs](multi_h_docs.md)

### `first`

```
typedef enum {
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
```

[↑ Back to docs](multi_h_docs.md)

### `for`

```
  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.

```

[↑ Back to docs](multi_h_docs.md)

### `forward`

```

struct curl_pushheaders;  /* forward declaration only */

```

[↑ Back to docs](multi_h_docs.md)

### `free`

```
  *
  * Desc:    Cleans up and removes a whole multi stack. It does not free or
  *          touch any individual easy handles in any way. We need to ...
```

[↑ Back to docs](multi_h_docs.md)

### `from`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `function`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `functions`

```
 *
 * Returns: a new CURLM handle to use in all 'curl_multi' functions.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `future`

```
 *          must never expose complex structs to applications, as then we will
 *          undoubtably get backwards compatibility problems in the fut...
```

[↑ Back to docs](multi_h_docs.md)


## G

### `GOALS`

```

  GOALS

```

[↑ Back to docs](multi_h_docs.md)

### `general`

```
 *
 * Returns: CURLMcode type, general multi error code.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `get`

```
  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.

```

[↑ Back to docs](multi_h_docs.md)

### `gets`

```
 *
 * Desc: This callback gets called when a new stream is being pushed by the
 *       server. It approves or denies the new stream. It can also deci...
```

[↑ Back to docs](multi_h_docs.md)

### `give`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `given`

```
 * Desc:    This function sets an association in the multi handle between the
 *          given socket and a private pointer of the application. This ...
```

[↑ Back to docs](multi_h_docs.md)

### `good`

```
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/valid */
  CUR...
```

[↑ Back to docs](multi_h_docs.md)


## H

### `handle`

```
  CURLM_OK,
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/va...
```

[↑ Back to docs](multi_h_docs.md)

### `handles`

```
  *          data can be written, it can be called just in case. It returns
  *          the number of handles that still transfer data in the second
...
```

[↑ Back to docs](multi_h_docs.md)

### `has`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `header`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `headers`

```

struct curl_pushheaders;  /* forward declaration only */

```

[↑ Back to docs](multi_h_docs.md)

### `here`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `holding`

```
 *
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL point...
```

[↑ Back to docs](multi_h_docs.md)

### `host`

```

  /* maximum number of (pipelining) connections to one host */
  CURLOPT(CURLMOPT_MAX_HOST_CONNECTIONS, CURLOPTTYPE_LONG, 7),
```

[↑ Back to docs](multi_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `human`

```
 * Desc:    The curl_multi_strerror function may be used to turn a CURLMcode
 *          value into the equivalent human readable error string. This i...
```

[↑ Back to docs](multi_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_h_docs.md)

### `ifdef`

```

#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](multi_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_MULTI_H
#define CURLINC_MULTI_H
```

[↑ Back to docs](multi_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `include`

```
/*
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #inc...
```

[↑ Back to docs](multi_h_docs.md)

### `includes`

```
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #includ...
```

[↑ Back to docs](multi_h_docs.md)

### `including`

```
 * itself includes this file and we expect user applications to do #include
 * <curl/curl.h> without the need for especially including multi.h.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `individual`

```
  *          returns errors etc regarding the whole multi stack. There might
  *          still have occurred problems on individual transfers even wh...
```

[↑ Back to docs](multi_h_docs.md)

### `information`

```
 *
 * Desc:    Ask the multi handle if there is any messages/informationals from
 *          the individual transfers. Messages include informationals...
```

[↑ Back to docs](multi_h_docs.md)

### `informationals`

```
 *
 * Desc:    Ask the multi handle if there is any messages/informationals from
 *          the individual transfers. Messages include informationals...
```

[↑ Back to docs](multi_h_docs.md)

### `initialize`

```
 *
 * Desc:    initialize multi-style curl usage
 *
```

[↑ Back to docs](multi_h_docs.md)

### `inside`

```
                            attempted to get added - again */
  CURLM_RECURSIVE_API_CALL, /* an api function was called from inside a
                ...
```

[↑ Back to docs](multi_h_docs.md)

### `instead`

```
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() instead of the old curl_multi_socket(...
```

[↑ Back to docs](multi_h_docs.md)

### `int`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `integer`

```
  *          the number of handles that still transfer data in the second
  *          argument's integer-pointer.
  *
```

[↑ Back to docs](multi_h_docs.md)

### `interface`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `internals`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `into`

```
 * Desc:    The curl_multi_strerror function may be used to turn a CURLMcode
 *          value into the equivalent human readable error string. This i...
```

[↑ Back to docs](multi_h_docs.md)

### `involved`

```
 *          The 'CURLMsg' struct is meant to be very simple and only contain
 *          very basic information. If more involved information is wante...
```

[↑ Back to docs](multi_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `its`

```

  o Enable the application to select() on its own file descriptors and curl's
    file descriptors simultaneous easily.
```

[↑ Back to docs](multi_h_docs.md)

### `itself`

```
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #includ...
```

[↑ Back to docs](multi_h_docs.md)


## J

### `just`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multi_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_h_docs.md)

### `last`

```
                   the CURLcode of the transfer */
  CURLMSG_LAST /* last, not used */
} CURLMSG;
```

[↑ Back to docs](multi_h_docs.md)

### `leave`

```
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave it a...
```

[↑ Back to docs](multi_h_docs.md)

### `left`

```
 * Returns: A pointer to a filled-in struct, or NULL if it failed or ran out
 *          of structs. It also writes the number of messages left in the...
```

[↑ Back to docs](multi_h_docs.md)

### `length`

```

  /* a connection with a content-length longer than this
     will not be considered for pipelining */
```

[↑ Back to docs](multi_h_docs.md)

### `let`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `libcurl`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `library`

```
 *
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait be...
```

[↑ Back to docs](multi_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `list`

```

  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),
```

[↑ Back to docs](multi_h_docs.md)

### `long`

```
typedef int (*curl_multi_timer_callback)(CURLM *multi,    /* multi handle */
                                         long timeout_ms, /* see above */...
```

[↑ Back to docs](multi_h_docs.md)

### `longer`

```

  /* a connection with a content-length longer than this
     will not be considered for pipelining */
```

[↑ Back to docs](multi_h_docs.md)


## M

### `Marks`

```
 * Desc:    Returns an allocated array holding all handles currently added to
 *          the multi handle. Marks the final entry with a NULL pointer....
```

[↑ Back to docs](multi_h_docs.md)

### `Messages`

```
 * Desc:    Ask the multi handle if there is any messages/informationals from
 *          the individual transfers. Messages include informationals su...
```

[↑ Back to docs](multi_h_docs.md)

### `More`

```
 *          error code from the transfer or just the fact that a transfer is
 *          completed. More details on these should be written down as we...
```

[↑ Back to docs](multi_h_docs.md)

### `macro`

```
#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() i...
```

[↑ Back to docs](multi_h_docs.md)

### `make`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)

### `making`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `manpage`

```
 *          detected to have "action" on them and let libcurl perform.
 *          See manpage for details.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `match`

```
  CURLM_INTERNAL_ERROR,  /* this is a libcurl bug */
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION...
```

[↑ Back to docs](multi_h_docs.md)

### `max_fd`

```
                                       fd_set *exc_fd_set,
                                       int *max_fd);

```

[↑ Back to docs](multi_h_docs.md)

### `maximum`

```
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait befor...
```

[↑ Back to docs](multi_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `meaningful`

```
 *          value into the equivalent human readable error string. This is
 *          useful for printing meaningful error messages.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `means`

```
struct CURLMsg {
  CURLMSG msg;       /* what this message means */
  CURL *easy_handle; /* the handle it concerns */
```

[↑ Back to docs](multi_h_docs.md)

### `meant`

```
 *
 *          The 'CURLMsg' struct is meant to be very simple and only contain
 *          very basic information. If more involved information is wa...
```

[↑ Back to docs](multi_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `message`

```
struct CURLMsg {
  CURLMSG msg;       /* what this message means */
  CURL *easy_handle; /* the handle it concerns */
```

[↑ Back to docs](multi_h_docs.md)

### `messages`

```
 *
 * Desc:    Ask the multi handle if there is any messages/informationals from
 *          the individual transfers. Messages include informationals...
```

[↑ Back to docs](multi_h_docs.md)

### `middle`

```
  *          in what state those handles will be if this function is called
  *          in the middle of a transfer.
  *
```

[↑ Back to docs](multi_h_docs.md)

### `might`

```
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. There mi...
```

[↑ Back to docs](multi_h_docs.md)

### `milliseconds`

```
 * Desc:    Called by libcurl whenever the library detects a change in the
 *          maximum number of milliseconds the app is allowed to wait befor...
```

[↑ Back to docs](multi_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `more`

```
 *          time, until a special "end of msgs" struct is returned as a signal
 *          that there is no more to get at this point.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `msg`

```
struct CURLMsg {
  CURLMSG msg;       /* what this message means */
  CURL *easy_handle; /* the handle it concerns */
```

[↑ Back to docs](multi_h_docs.md)

### `msgs`

```
 *          Repeated calls to this function will return a new struct each
 *          time, until a special "end of msgs" struct is returned as a sign...
```

[↑ Back to docs](multi_h_docs.md)

### `msgs_in_queue`

```
CURL_EXTERN CURLMsg *curl_multi_info_read(CURLM *multi_handle,
                                          int *msgs_in_queue);

```

[↑ Back to docs](multi_h_docs.md)

### `multi`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `multi_handle`

```
 */
CURL_EXTERN CURLMcode curl_multi_add_handle(CURLM *multi_handle,
                                            CURL *curl_handle);
```

[↑ Back to docs](multi_h_docs.md)

### `multiple`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `must`

```
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          must never expose complex structs to applications, as then we ...
```

[↑ Back to docs](multi_h_docs.md)


## N

### `NOTE`

```
  *
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. Ther...
```

[↑ Back to docs](multi_h_docs.md)

### `NULL`

```
 *
 * Returns: A pointer to a filled-in struct, or NULL if it failed or ran out
 *          of structs. It also writes the number of messages left in ...
```

[↑ Back to docs](multi_h_docs.md)

### `Name`

```
/*
 * Name:    curl_multi_init()
 *
```

[↑ Back to docs](multi_h_docs.md)

### `name`

```

  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),
```

[↑ Back to docs](multi_h_docs.md)

### `names`

```

  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),
```

[↑ Back to docs](multi_h_docs.md)

### `need`

```
/*
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #inc...
```

[↑ Back to docs](multi_h_docs.md)

### `never`

```
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          must never expose complex structs to applications, as then we ...
```

[↑ Back to docs](multi_h_docs.md)

### `new`

```
 *
 * Returns: a new CURLM handle to use in all 'curl_multi' functions.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `nicer`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)

### `not`

```
/*
  This is an "external" header file. Do not give away any internals here!

```

[↑ Back to docs](multi_h_docs.md)

### `now`

```

/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
```

[↑ Back to docs](multi_h_docs.md)

### `null`

```
 *
 * Returns: A pointer to a null-terminated error message.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `num`

```

typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
```

[↑ Back to docs](multi_h_docs.md)

### `num_headers`

```
                                  CURL *easy,
                                  size_t num_headers,
                                  struct curl_push...
```

[↑ Back to docs](multi_h_docs.md)

### `number`

```
  *          data can be written, it can be called just in case. It returns
  *          the number of handles that still transfer data in the second
...
```

[↑ Back to docs](multi_h_docs.md)


## O

### `occurred`

```
  *          returns errors etc regarding the whole multi stack. There might
  *          still have occurred problems on individual transfers even wh...
```

[↑ Back to docs](multi_h_docs.md)

### `of`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `old`

```
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() instead of the old curl_multi_socket(...
```

[↑ Back to docs](multi_h_docs.md)

### `one`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `only`

```
  *
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. Ther...
```

[↑ Back to docs](multi_h_docs.md)

### `open`

```

  /* maximum number of open connections in total */
  CURLOPT(CURLMOPT_MAX_TOTAL_CONNECTIONS, CURLOPTTYPE_LONG, 13),
```

[↑ Back to docs](multi_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `option`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `options`

```
 *
 * Desc:    Sets options for the multi handle.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `otherwise`

```
 *
 * Returns: NULL on failure, otherwise a CURL **array pointer
 */
```

[↑ Back to docs](multi_h_docs.md)

### `out`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `own`

```

  o Enable the application to select() on its own file descriptors and curl's
    file descriptors simultaneous easily.
```

[↑ Back to docs](multi_h_docs.md)


## P

### `POLL`

```
  CURLM_ABORTED_BY_CALLBACK,
  CURLM_UNRECOVERABLE_POLL,
  CURLM_LAST
```

[↑ Back to docs](multi_h_docs.md)

### `Passing`

```
 *          We want curl_multi_perform() called as soon as one of them are
 *          ready. Passing zero size allows to get just a number of fds.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `Poll`

```
 *
 * Desc:     Poll on all fds within a CURLM set as well as any
 *           additional fds passed to the function.
```

[↑ Back to docs](multi_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](multi_h_docs.md)

### `parameter`

```
  CURLM_WAKEUP_FAILURE,  /* wakeup is unavailable or failed */
  CURLM_BAD_FUNCTION_ARGUMENT, /* function called with a bad parameter */
  CURLM_ABORT...
```

[↑ Back to docs](multi_h_docs.md)

### `parent`

```

typedef int (*curl_push_callback)(CURL *parent,
                                  CURL *easy,
```

[↑ Back to docs](multi_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `particular`

```
 *          very basic information. If more involved information is wanted,
 *          we will provide the particular "transfer handle" in that struc...
```

[↑ Back to docs](multi_h_docs.md)

### `pass`

```
  CURLM_OK,
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/va...
```

[↑ Back to docs](multi_h_docs.md)

### `passed`

```
  CURLM_OK,
  CURLM_BAD_HANDLE,      /* the passed-in handle is not a valid CURLM handle */
  CURLM_BAD_EASY_HANDLE, /* an easy handle was not good/va...
```

[↑ Back to docs](multi_h_docs.md)

### `perform`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multi_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multi_h_docs.md)

### `pipeline`

```

  /* maximum number of requests in a pipeline */
  CURLOPT(CURLMOPT_MAX_PIPELINE_LENGTH, CURLOPTTYPE_LONG, 8),
```

[↑ Back to docs](multi_h_docs.md)

### `pipelining`

```

    /* set to 1 to enable pipelining for this multi handle */
  CURLOPT(CURLMOPT_PIPELINING, CURLOPTTYPE_LONG, 3),
```

[↑ Back to docs](multi_h_docs.md)

### `place`

```
 *          curl_multi_socket() or curl_multi_perform() must be called
 *          (to allow libcurl's timed events to take place).
 *
```

[↑ Back to docs](multi_h_docs.md)

### `platforms`

```
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
#define CURL_WAIT_POLLIN    0x0001
```

[↑ Back to docs](multi_h_docs.md)

### `please`

```
typedef enum {
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon *...
```

[↑ Back to docs](multi_h_docs.md)

### `point`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `pointer`

```
  *          the number of handles that still transfer data in the second
  *          argument's integer-pointer.
  *
```

[↑ Back to docs](multi_h_docs.md)

### `points`

```
 *
 *          The data the returned pointer points to will not survive calling
 *          curl_multi_cleanup().
```

[↑ Back to docs](multi_h_docs.md)

### `poll`

```

/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
```

[↑ Back to docs](multi_h_docs.md)

### `pollfd`

```
/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
 * to cover platforms without poll(). */
```

[↑ Back to docs](multi_h_docs.md)

### `polling`

```
 *
 * Desc:    Ask curl for fds for polling. The app can use these to poll on.
 *          We want curl_multi_perform() called as soon as one of them ...
```

[↑ Back to docs](multi_h_docs.md)

### `port`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `printing`

```
 *          value into the equivalent human readable error string. This is
 *          useful for printing meaningful error messages.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `private`

```
                                    int what,        /* see above */
                                    void *userp,     /* private callback
        ...
```

[↑ Back to docs](multi_h_docs.md)

### `problems`

```
  *          returns errors etc regarding the whole multi stack. There might
  *          still have occurred problems on individual transfers even wh...
```

[↑ Back to docs](multi_h_docs.md)

### `provide`

```
 *          very basic information. If more involved information is wanted,
 *          we will provide the particular "transfer handle" in that struc...
```

[↑ Back to docs](multi_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `pull`

```

  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.
```

[↑ Back to docs](multi_h_docs.md)

### `push`

```
#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() i...
```

[↑ Back to docs](multi_h_docs.md)

### `pushed`

```
 *
 * Desc: This callback gets called when a new stream is being pushed by the
 *       server. It approves or denies the new stream. It can also deci...
```

[↑ Back to docs](multi_h_docs.md)


## Q

### `queue`

```
 *          of structs. It also writes the number of messages left in the
 *          queue (after this read) in the integer the second argument point...
```

[↑ Back to docs](multi_h_docs.md)


## R

### `Repeated`

```
 *
 *          Repeated calls to this function will return a new struct each
 *          time, until a special "end of msgs" struct is returned as a s...
```

[↑ Back to docs](multi_h_docs.md)

### `Returns`

```
 *
 * Returns: a new CURLM handle to use in all 'curl_multi' functions.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `ran`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `rather`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `read`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `read_fd_set`

```
CURL_EXTERN CURLMcode curl_multi_fdset(CURLM *multi_handle,
                                       fd_set *read_fd_set,
                              ...
```

[↑ Back to docs](multi_h_docs.md)

### `readable`

```
 * Desc:    The curl_multi_strerror function may be used to turn a CURLMcode
 *          value into the equivalent human readable error string. This i...
```

[↑ Back to docs](multi_h_docs.md)

### `reading`

```
  *          as soon as the reads and writes are done. This function does not
  *          require that there actually is data available for reading o...
```

[↑ Back to docs](multi_h_docs.md)

### `reads`

```
  *          function to read/write whatever there is right now. This returns
  *          as soon as the reads and writes are done. This function doe...
```

[↑ Back to docs](multi_h_docs.md)

### `ready`

```
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
  CURLM_ADDED_ALREADY,   /* an easy handle already added to a multi handle ...
```

[↑ Back to docs](multi_h_docs.md)

### `really`

```
/*
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #inc...
```

[↑ Back to docs](multi_h_docs.md)

### `reason`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `recompile`

```
#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() i...
```

[↑ Back to docs](multi_h_docs.md)

### `regarding`

```
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. There mi...
```

[↑ Back to docs](multi_h_docs.md)

### `removes`

```
  *
  * Desc:    removes a curl handle from the multi stack again
  *
```

[↑ Back to docs](multi_h_docs.md)

### `requests`

```

  /* maximum number of requests in a pipeline */
  CURLOPT(CURLMOPT_MAX_PIPELINE_LENGTH, CURLOPTTYPE_LONG, 8),
```

[↑ Back to docs](multi_h_docs.md)

### `require`

```
  *          as soon as the reads and writes are done. This function does not
  *          require that there actually is data available for reading o...
```

[↑ Back to docs](multi_h_docs.md)

### `result`

```
  CURLMSG_NONE, /* first, not used */
  CURLMSG_DONE, /* This easy handle has completed. 'result' contains
                   the CURLcode of the tran...
```

[↑ Back to docs](multi_h_docs.md)

### `ret`

```
    void *whatever;    /* message-specific data */
    CURLcode result;   /* return code for transfer */
  } data;
```

[↑ Back to docs](multi_h_docs.md)

### `return`

```
    void *whatever;    /* message-specific data */
    CURLcode result;   /* return code for transfer */
  } data;
```

[↑ Back to docs](multi_h_docs.md)

### `returned`

```
 *          Repeated calls to this function will return a new struct each
 *          time, until a special "end of msgs" struct is returned as a sign...
```

[↑ Back to docs](multi_h_docs.md)

### `returns`

```
  * Desc:    When the app thinks there is data available for curl it calls this
  *          function to read/write whatever there is right now. This ...
```

[↑ Back to docs](multi_h_docs.md)

### `revents`

```
  short events;
  short revents;
};
```

[↑ Back to docs](multi_h_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `running_handles`

```
CURL_EXTERN CURLMcode curl_multi_perform(CURLM *multi_handle,
                                         int *running_handles);

```

[↑ Back to docs](multi_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_h_docs.md)

### `See`

```
 *          detected to have "action" on them and let libcurl perform.
 *          See manpage for details.
 */
```

[↑ Back to docs](multi_h_docs.md)

### `Sets`

```
 *
 * Desc:    Sets options for the multi handle.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multi_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `same`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `second`

```
  *          data can be written, it can be called just in case. It returns
  *          the number of handles that still transfer data in the second
...
```

[↑ Back to docs](multi_h_docs.md)

### `see`

```
                                    curl_socket_t s, /* socket */
                                    int what,        /* see above */
               ...
```

[↑ Back to docs](multi_h_docs.md)

### `select`

```

  o Enable the application to select() on its own file descriptors and curl's
    file descriptors simultaneous easily.
```

[↑ Back to docs](multi_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)

### `send`

```
  o Enable a "pull" interface. The application that uses libcurl decides where
    and when to ask libcurl to get/send data.

```

[↑ Back to docs](multi_h_docs.md)

### `server`

```

  /* a list of server types that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SERVER_BL, CURLOPTTYPE_OBJECTPOINT, 12),
```

[↑ Back to docs](multi_h_docs.md)

### `set`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `sets`

```
  *
  * Desc:    Ask curl for its fd_set sets. The app can use these to select() or
  *          poll() on. We want curl_multi_perform() called as soo...
```

[↑ Back to docs](multi_h_docs.md)

### `short`

```
  curl_socket_t fd;
  short events;
  short revents;
```

[↑ Back to docs](multi_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `signal`

```
 *          Repeated calls to this function will return a new struct each
 *          time, until a special "end of msgs" struct is returned as a sign...
```

[↑ Back to docs](multi_h_docs.md)

### `similar`

```
 *          and that should/could/would be used in subsequent
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          ...
```

[↑ Back to docs](multi_h_docs.md)

### `simple`

```
 *
 *          The 'CURLMsg' struct is meant to be very simple and only contain
 *          very basic information. If more involved information is wa...
```

[↑ Back to docs](multi_h_docs.md)

### `simultaneous`

```

  o Enable multiple simultaneous transfers in the same thread without making it
    complicated for the application.
```

[↑ Back to docs](multi_h_docs.md)

### `since`

```
/*
 * This header file should not really need to include "curl.h" since curl.h
 * itself includes this file and we expect user applications to do #inc...
```

[↑ Back to docs](multi_h_docs.md)

### `site`

```

  /* a list of site names(+port) that are blocked from pipelining */
  CURLOPT(CURLMOPT_PIPELINING_SITE_BL, CURLOPTTYPE_OBJECTPOINT, 11),
```

[↑ Back to docs](multi_h_docs.md)

### `size`

```
CURL_EXTERN char *curl_pushheader_bynum(struct curl_pushheaders *h,
                                        size_t num);
CURL_EXTERN char *curl_pushhe...
```

[↑ Back to docs](multi_h_docs.md)

### `size_t`

```
CURL_EXTERN char *curl_pushheader_bynum(struct curl_pushheaders *h,
                                        size_t num);
CURL_EXTERN char *curl_pushhe...
```

[↑ Back to docs](multi_h_docs.md)

### `sleeping`

```
 *
 * Desc:     wakes up a sleeping curl_multi_poll call.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `socket`

```
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon */
  CURLM_OK,
```

[↑ Back to docs](multi_h_docs.md)

### `socketp`

```
                                                        pointer */
                                    void *socketp);  /* private socket
            ...
```

[↑ Back to docs](multi_h_docs.md)

### `sockfd`

```
CURL_EXTERN CURLMcode curl_multi_assign(CURLM *multi_handle,
                                        curl_socket_t sockfd, void *sockp);

```

[↑ Back to docs](multi_h_docs.md)

### `sockp`

```
CURL_EXTERN CURLMcode curl_multi_assign(CURLM *multi_handle,
                                        curl_socket_t sockfd, void *sockp);

```

[↑ Back to docs](multi_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `some`

```
 *
 * For some reason we added this include here at one point, and rather than to
 * break existing (wrongly written) libcurl applications, we leave i...
```

[↑ Back to docs](multi_h_docs.md)

### `soon`

```
  CURLM_CALL_MULTI_PERFORM = -1, /* please call curl_multi_perform() or
                                    curl_multi_socket*() soon */
  CURLM_OK,
```

[↑ Back to docs](multi_h_docs.md)

### `special`

```
 * itself includes this file and we expect user applications to do #include
 * <curl/curl.h> without the need for especially including multi.h.
 *
```

[↑ Back to docs](multi_h_docs.md)

### `specific`

```
  union {
    void *whatever;    /* message-specific data */
    CURLcode result;   /* return code for transfer */
```

[↑ Back to docs](multi_h_docs.md)

### `stack`

```
 *
 * Desc:    add a standard curl handle to the multi stack
 *
```

[↑ Back to docs](multi_h_docs.md)

### `standard`

```
 *
 * Desc:    add a standard curl handle to the multi stack
 *
```

[↑ Back to docs](multi_h_docs.md)

### `state`

```
  *          touch any individual easy handles in any way. We need to define
  *          in what state those handles will be if this function is call...
```

[↑ Back to docs](multi_h_docs.md)

### `still`

```
  *          data can be written, it can be called just in case. It returns
  *          the number of handles that still transfer data in the second
...
```

[↑ Back to docs](multi_h_docs.md)

### `stream`

```

  /* maximum number of concurrent streams to support on a connection */
  CURLOPT(CURLMOPT_MAX_CONCURRENT_STREAMS, CURLOPTTYPE_LONG, 16),
```

[↑ Back to docs](multi_h_docs.md)

### `streams`

```

  /* maximum number of concurrent streams to support on a connection */
  CURLOPT(CURLMOPT_MAX_CONCURRENT_STREAMS, CURLOPTTYPE_LONG, 16),
```

[↑ Back to docs](multi_h_docs.md)

### `string`

```
 * Desc:    The curl_multi_strerror function may be used to turn a CURLMcode
 *          value into the equivalent human readable error string. This i...
```

[↑ Back to docs](multi_h_docs.md)

### `struct`

```
#if defined(BUILDING_LIBCURL) || defined(CURL_STRICTER)
typedef struct Curl_multi CURLM;
#else
```

[↑ Back to docs](multi_h_docs.md)

### `structs`

```
 *          curl_easy_getinfo() calls (or similar). The point being that we
 *          must never expose complex structs to applications, as then we ...
```

[↑ Back to docs](multi_h_docs.md)

### `structure`

```

/* Based on poll(2) structure and values.
 * We do not use pollfd and POLL* constants explicitly
```

[↑ Back to docs](multi_h_docs.md)

### `style`

```
/* just to make code nicer when using curl_multi_socket() you can now check
   for CURLM_CALL_MULTI_SOCKET too in the same style it works for
   curl_...
```

[↑ Back to docs](multi_h_docs.md)

### `subsequent`

```
 *          we will provide the particular "transfer handle" in that struct
 *          and that should/could/would be used in subsequent
 *          ...
```

[↑ Back to docs](multi_h_docs.md)

### `such`

```
 * Desc:    Ask the multi handle if there is any messages/informationals from
 *          the individual transfers. Messages include informationals su...
```

[↑ Back to docs](multi_h_docs.md)

### `support`

```
  CURLM_BAD_SOCKET,      /* the passed in socket argument did not match */
  CURLM_UNKNOWN_OPTION,  /* curl_multi_setopt() with unsupported option */
...
```

[↑ Back to docs](multi_h_docs.md)

### `survive`

```
 *
 *          The data the returned pointer points to will not survive calling
 *          curl_multi_cleanup().
```

[↑ Back to docs](multi_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_h_docs.md)

### `There`

```
  * Returns: CURLMcode type, general multi error code. *NOTE* that this only
  *          returns errors etc regarding the whole multi stack. There mi...
```

[↑ Back to docs](multi_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_h_docs.md)

### `take`

```
 *          curl_multi_socket() or curl_multi_perform() must be called
 *          (to allow libcurl's timed events to take place).
 *
```

[↑ Back to docs](multi_h_docs.md)

### `terminated`

```
 *
 * Returns: A pointer to a null-terminated error message.
 */
```

[↑ Back to docs](multi_h_docs.md)


## U

### `Use`

```

CURL_EXTERN CURLMcode CURL_DEPRECATED(7.19.5, "Use curl_multi_socket_action()")
curl_multi_socket(CURLM *multi_handle, curl_socket_t s, int *running_...
```

[↑ Back to docs](multi_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_h_docs.md)

### `When`

```
  *
  * Desc:    When the app thinks there is data available for curl it calls this
  *          function to read/write whatever there is right now. T...
```

[↑ Back to docs](multi_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
