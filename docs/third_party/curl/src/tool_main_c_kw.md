# Keywords Index: tool_main.c

**Source:** `third_party/curl/src/tool_main.c`
**Total Keywords:** 377

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_main_c_docs.md)

### `Allocate`

```

  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
```

[↑ Back to docs](tool_main_c_docs.md)

### `about`

```
    if(!result) {
      /* Get information about libcurl */
      result = get_libcurl_info();
```

[↑ Back to docs](tool_main_c_docs.md)

### `after`

```
/*
 * This is the main global destructor for the app. Call this after
 * _all_ libcurl usage is done.
```

[↑ Back to docs](tool_main_c_docs.md)

### `all`

```
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may b...
```

[↑ Back to docs](tool_main_c_docs.md)

### `alloc`

```
       curl_dbg_memdebug() as otherwise memory tracking will log a free()
       without an alloc! */
  }
```

[↑ Back to docs](tool_main_c_docs.md)

### `allow`

```
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may b...
```

[↑ Back to docs](tool_main_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `any`

```
 * the library level code from this client-side is ugly, but we do this
 * anyway for convenience.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `anyway`

```
 * the library level code from this client-side is ugly, but we do this
 * anyway for convenience.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `app`

```
/*
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
```

[↑ Back to docs](tool_main_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `argc`

```
#endif
int wmain(int argc, wchar_t *argv[])
#else
```

[↑ Back to docs](tool_main_c_docs.md)

### `argument`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `arguments`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `argv`

```
#endif
int wmain(int argc, wchar_t *argv[])
#else
```

[↑ Back to docs](tool_main_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_main_c_docs.md)

### `before`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `buffers`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)

### `build`

```

/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS
```

[↑ Back to docs](tool_main_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURLDEBUG`

```

#ifdef CURLDEBUG
static void memory_tracking_init(void)
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURLE_FAILED_INIT`

```
    errorf(config, "error initializing curl");
    result = CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_main_c_docs.md)

### `CURL_GLOBAL_DEFAULT`

```
    /* Perform the libcurl initialization */
    result = curl_global_init(CURL_GLOBAL_DEFAULT);
    if(!result) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURL_MEMDEBUG`

```
  char *env;
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURL_MEMLIMIT`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURL_MT_LOGFNAME_BUFSIZE`

```
    /* use the value as filename */
    char fname[CURL_MT_LOGFNAME_BUFSIZE];
    if(strlen(env) >= CURL_MT_LOGFNAME_BUFSIZE)
```

[↑ Back to docs](tool_main_c_docs.md)

### `CURLcode`

```
 */
static CURLcode main_init(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `Call`

```
/*
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
```

[↑ Back to docs](tool_main_c_docs.md)

### `Cleanup`

```
{
  /* Cleanup the easy handle */
  /* Main cleanup */
```

[↑ Back to docs](tool_main_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `Curl_nop_stmt`

```
#else
#  define memory_tracking_init() Curl_nop_stmt
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `Curl_safefree`

```
{
  Curl_safefree(config->trace_dump);

```

[↑ Back to docs](tool_main_c_docs.md)

### `call`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)

### `called`

```
    curl_dbg_memdebug(fname);
    /* this weird stuff here is to make curl_free() get called before
       curl_dbg_memdebug() as otherwise memory tra...
```

[↑ Back to docs](tool_main_c_docs.md)

### `can`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)

### `char`

```
#ifdef _WIN32
#include <tchar.h>
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `cleanup`

```
  /* Cleanup the easy handle */
  /* Main cleanup */
  curl_global_cleanup();
```

[↑ Back to docs](tool_main_c_docs.md)

### `client`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `closed`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `code`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `command`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `config`

```
 */
static CURLcode main_init(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `config_free`

```
  /* Free the config structures */
  config_free(config->last);
  config->first = NULL;
```

[↑ Back to docs](tool_main_c_docs.md)

### `config_init`

```
        /* Initialise the config */
        config_init(config->first);
        config->first->global = config;
```

[↑ Back to docs](tool_main_c_docs.md)

### `constructor`

```
/*
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
```

[↑ Back to docs](tool_main_c_docs.md)

### `convenience`

```
 * the library level code from this client-side is ugly, but we do this
 * anyway for convenience.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_main_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `could`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_dbg_memdebug`

```
    curl_free(env);
    curl_dbg_memdebug(fname);
    /* this weird stuff here is to make curl_free() get called before
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_dbg_memlimit`

```
    if((endptr != env) && (endptr == env + strlen(env)) && (num > 0))
      curl_dbg_memlimit(num);
    curl_free(env);
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_free`

```
    strcpy(fname, env);
    curl_free(env);
    curl_dbg_memdebug(fname);
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_getenv`

```
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
  if(env) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_global_cleanup`

```
  /* Main cleanup */
  curl_global_cleanup();
  free_globalconfig(config);
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_global_init`

```
    /* Perform the libcurl initialization */
    result = curl_global_init(CURL_GLOBAL_DEFAULT);
    if(!result) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_slist`

```
  if(argc == 2 && !_tcscmp(argv[1], _T("--dump-module-paths"))) {
    struct curl_slist *item, *head = GetLoadedModulePaths();
    for(item = head; it...
```

[↑ Back to docs](tool_main_c_docs.md)

### `curl_slist_free_all`

```
      printf("%s\n", item->data);
    curl_slist_free_all(head);
    return head ? 0 : 1;
```

[↑ Back to docs](tool_main_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_main_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `data`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `declaration`

```
 * Its value may be set in other tool_*.c source files thanks to
 * forward declaration present in tool_vms.h
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `declarations`

```
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
#pragma GCC diagnostic ignored "-Wmissing-declarations"
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_main_c_docs.md)

### `defined`

```

#if defined(HAVE_PIPE) && defined(HAVE_FCNTL)
/*
```

[↑ Back to docs](tool_main_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `descriptor`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `descriptors`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `destructor`

```
/*
 * This is the main global destructor for the app. Call this after
 * _all_ libcurl usage is done.
```

[↑ Back to docs](tool_main_c_docs.md)

### `detection`

```
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enable detection */
  config->parallel_ma...
```

[↑ Back to docs](tool_main_c_docs.md)

### `diagnostic`

```
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
```

[↑ Back to docs](tool_main_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_main_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `does`

```
#if defined(__GNUC__)
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
```

[↑ Back to docs](tool_main_c_docs.md)

### `done`

```
 * This is the main global destructor for the app. Call this after
 * _all_ libcurl usage is done.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `downloaded`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `dump`

```
{
  Curl_safefree(config->trace_dump);

```

[↑ Back to docs](tool_main_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_main_c_docs.md)

### `Ensure`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `easy`

```
{
  /* Cleanup the easy handle */
  /* Main cleanup */
```

[↑ Back to docs](tool_main_c_docs.md)

### `effectively`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `else`

```
}
#else
#define main_checkfds() 0
```

[↑ Back to docs](tool_main_c_docs.md)

### `enable`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `enabled`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `enables`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)

### `endif`

```
#include <tchar.h>
#endif

```

[↑ Back to docs](tool_main_c_docs.md)

### `endptr`

```
  if(env) {
    char *endptr;
    long num = strtol(env, &endptr, 10);
```

[↑ Back to docs](tool_main_c_docs.md)

### `env`

```
{
  char *env;
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
```

[↑ Back to docs](tool_main_c_docs.md)

### `error`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `errorf`

```
      else {
        errorf(config, "error retrieving curl library information");
        free(config->first);
```

[↑ Back to docs](tool_main_c_docs.md)

### `errors`

```
  /* Initialise the global config */
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enab...
```

[↑ Back to docs](tool_main_c_docs.md)

### `escape`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `exiting`

```
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may b...
```

[↑ Back to docs](tool_main_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `extern`

```
 */
extern int _CRT_glob;
int _CRT_glob = 0;
```

[↑ Back to docs](tool_main_c_docs.md)


## F

### `FALSE`

```
  /* Initialise the global config */
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enab...
```

[↑ Back to docs](tool_main_c_docs.md)

### `FD_CLOEXEC`

```
 * otherwise it returns "the file descriptor flags (which typically can only
 * be FD_CLOEXEC, which is not set here).
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `F_GETFD`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `Flush`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)

### `Free`

```

  /* Free the config structures */
  config_free(config->last);
```

[↑ Back to docs](tool_main_c_docs.md)

### `fail`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)

### `failed`

```
  if(result) {
    errorf(&global, "(%d) Windows-specific init failed", result);
    return (int)result;
```

[↑ Back to docs](tool_main_c_docs.md)

### `fails`

```
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `fclose`

```
  if(config->trace_fopened && config->trace_stream)
    fclose(config->trace_stream);
  config->trace_stream = NULL;
```

[↑ Back to docs](tool_main_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `feature`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)

### `fflush`

```
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `filename`

```
  if(env) {
    /* use the value as filename */
    char fname[CURL_MT_LOGFNAME_BUFSIZE];
```

[↑ Back to docs](tool_main_c_docs.md)

### `files`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `first`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `flags`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)

### `fname`

```
    /* use the value as filename */
    char fname[CURL_MT_LOGFNAME_BUFSIZE];
    if(strlen(env) >= CURL_MT_LOGFNAME_BUFSIZE)
```

[↑ Back to docs](tool_main_c_docs.md)

### `for`

```
 * the library level code from this client-side is ugly, but we do this
 * anyway for convenience.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `forward`

```
 * Its value may be set in other tool_*.c source files thanks to
 * forward declaration present in tool_vms.h
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `free`

```
    strcpy(fname, env);
    curl_free(env);
    curl_dbg_memdebug(fname);
```

[↑ Back to docs](tool_main_c_docs.md)

### `free_globalconfig`

```

static void free_globalconfig(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `from`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `full`

```
#ifdef _WIN32
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
```

[↑ Back to docs](tool_main_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_main_c_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__)
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
```

[↑ Back to docs](tool_main_c_docs.md)

### `Get`

```
    if(!result) {
      /* Get information about libcurl */
      result = get_libcurl_info();
```

[↑ Back to docs](tool_main_c_docs.md)

### `GetLoadedModulePaths`

```
  if(argc == 2 && !_tcscmp(argv[1], _T("--dump-module-paths"))) {
    struct curl_slist *item, *head = GetLoadedModulePaths();
    for(item = head; it...
```

[↑ Back to docs](tool_main_c_docs.md)

### `GlobalConfig`

```
 */
static CURLcode main_init(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `get`

```
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
  if(env) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `get_libcurl_info`

```
      /* Get information about libcurl */
      result = get_libcurl_info();

```

[↑ Back to docs](tool_main_c_docs.md)

### `global`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)

### `globbing`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)


## H

### `HAVE_FCNTL`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](tool_main_c_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](tool_main_c_docs.md)

### `HAVE_PIPE`

```

#if defined(HAVE_PIPE) && defined(HAVE_FCNTL)
/*
```

[↑ Back to docs](tool_main_c_docs.md)

### `HAVE_SIGNAL`

```

#if defined(HAVE_SIGNAL) && defined(SIGPIPE)
  (void)signal(SIGPIPE, SIG_IGN);
```

[↑ Back to docs](tool_main_c_docs.md)

### `hacking`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `handle`

```
{
  /* Cleanup the easy handle */
  /* Main cleanup */
```

[↑ Back to docs](tool_main_c_docs.md)

### `hard`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `havoc`

```
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or havoc may be the result.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `head`

```
  if(argc == 2 && !_tcscmp(argv[1], _T("--dump-module-paths"))) {
    struct curl_slist *item, *head = GetLoadedModulePaths();
    for(item = head; it...
```

[↑ Back to docs](tool_main_c_docs.md)

### `here`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_main_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `Initialise`

```

  /* Initialise the global config */
  config->showerror = FALSE;          /* show errors when silent */
```

[↑ Back to docs](tool_main_c_docs.md)

### `Initialize`

```

  /* Initialize memory tracking */
  memory_tracking_init();
```

[↑ Back to docs](tool_main_c_docs.md)

### `Its`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `ifdef`

```

#ifdef _WIN32
#include <tchar.h>
```

[↑ Back to docs](tool_main_c_docs.md)

### `ifndef`

```
/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS

```

[↑ Back to docs](tool_main_c_docs.md)

### `ignored`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
#pragma GCC diagnostic ignored "-Wmissing-declarations"
```

[↑ Back to docs](tool_main_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `information`

```
    if(!result) {
      /* Get information about libcurl */
      result = get_libcurl_info();
```

[↑ Back to docs](tool_main_c_docs.md)

### `init`

```
#ifdef CURLDEBUG
static void memory_tracking_init(void)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `initial`

```

  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
```

[↑ Back to docs](tool_main_c_docs.md)

### `initialization`

```
  if(config->first) {
    /* Perform the libcurl initialization */
    result = curl_global_init(CURL_GLOBAL_DEFAULT);
```

[↑ Back to docs](tool_main_c_docs.md)

### `initializing`

```
    else {
      errorf(config, "error initializing curl library");
      free(config->first);
```

[↑ Back to docs](tool_main_c_docs.md)

### `input`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `instruction`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `item`

```
  if(argc == 2 && !_tcscmp(argv[1], _T("--dump-module-paths"))) {
    struct curl_slist *item, *head = GetLoadedModulePaths();
    for(item = head; it...
```

[↑ Back to docs](tool_main_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `keep`

```
 */
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_main_c_docs.md)

### `know`

```
#if defined(__GNUC__)
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
```

[↑ Back to docs](tool_main_c_docs.md)


## L

### `LAST`

```
 */
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_main_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `last`

```
  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
  if(config->first) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `leak`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `level`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `libcurl`

```
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `library`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `line`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `list`

```
#ifdef _WIN32
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
```

[↑ Back to docs](tool_main_c_docs.md)

### `loaded`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `log`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `logging`

```
  char *env;
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
```

[↑ Back to docs](tool_main_c_docs.md)

### `logs`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `long`

```
    char *endptr;
    long num = strtol(env, &endptr, 10);
    if((endptr != env) && (endptr == env + strlen(env)) && (num > 0))
```

[↑ Back to docs](tool_main_c_docs.md)

### `low`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)


## M

### `MSYS`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `Main`

```
  /* Cleanup the easy handle */
  /* Main cleanup */
  curl_global_cleanup();
```

[↑ Back to docs](tool_main_c_docs.md)

### `MinGW`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `main`

```
#include "tool_vms.h"
#include "tool_main.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `main_checkfds`

```
 */
static int main_checkfds(void)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `main_free`

```
 */
static void main_free(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `main_init`

```
 */
static CURLcode main_init(struct GlobalConfig *config)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `make`

```
    curl_dbg_memdebug(fname);
    /* this weird stuff here is to make curl_free() get called before
       curl_dbg_memdebug() as otherwise memory tra...
```

[↑ Back to docs](tool_main_c_docs.md)

### `malloc`

```
  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
  if(config->first) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `memdebug`

```
 */
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_main_c_docs.md)

### `memory`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `memory_tracking_init`

```
#ifdef CURLDEBUG
static void memory_tracking_init(void)
{
```

[↑ Back to docs](tool_main_c_docs.md)

### `memset`

```
  struct GlobalConfig global;
  memset(&global, 0, sizeof(global));

```

[↑ Back to docs](tool_main_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `message`

```
  char *env;
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
```

[↑ Back to docs](tool_main_c_docs.md)

### `mode`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `module`

```
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
  if(argc == 2 && !_tcscmp(argv[...
```

[↑ Back to docs](tool_main_c_docs.md)

### `modules`

```
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
  if(argc == 2 && !_tcscmp(argv[...
```

[↑ Back to docs](tool_main_c_docs.md)

### `must`

```
  }
  /* win32_init must be called before other init routines. */
  result = win32_init();
```

[↑ Back to docs](tool_main_c_docs.md)


## N

### `NULL`

```
    fclose(config->trace_stream);
  config->trace_stream = NULL;

```

[↑ Back to docs](tool_main_c_docs.md)

### `ndef`

```
/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS

```

[↑ Back to docs](tool_main_c_docs.md)

### `network`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `next`

```
    struct curl_slist *item, *head = GetLoadedModulePaths();
    for(item = head; item; item = item->next)
      printf("%s\n", item->data);
```

[↑ Back to docs](tool_main_c_docs.md)

### `not`

```
 * otherwise it returns "the file descriptor flags (which typically can only
 * be FD_CLOEXEC, which is not set here).
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `num`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)

### `number`

```
  }
  /* if CURL_MEMLIMIT is set, this enables fail-on-alloc-number-N feature */
  env = curl_getenv("CURL_MEMLIMIT");
```

[↑ Back to docs](tool_main_c_docs.md)


## O

### `OperationConfig`

```
  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
  if(config->first) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `Otherwise`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `off`

```
 * when command-line argument globbing is enabled under the MSYS shell, so turn
 * it off.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `only`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)

### `open`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `opened`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `operate`

```
#include "tool_msgs.h"
#include "tool_operate.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `operation`

```
  if(!result) {
    /* Start our curl operation */
    result = operate(&global, argc, argv);
```

[↑ Back to docs](tool_main_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `option`

```
#ifdef _WIN32
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
```

[↑ Back to docs](tool_main_c_docs.md)

### `other`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `otherwise`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `out`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)


## P

### `PARALLEL_DEFAULT`

```
  config->styled_output = TRUE;       /* enable detection */
  config->parallel_max = PARALLEL_DEFAULT;

```

[↑ Back to docs](tool_main_c_docs.md)

### `Perform`

```
  if(config->first) {
    /* Perform the libcurl initialization */
    result = curl_global_init(CURL_GLOBAL_DEFAULT);
```

[↑ Back to docs](tool_main_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `parallel_max`

```
  config->styled_output = TRUE;       /* enable detection */
  config->parallel_max = PARALLEL_DEFAULT;

```

[↑ Back to docs](tool_main_c_docs.md)

### `parameter`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `paths`

```
#ifdef _WIN32
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
```

[↑ Back to docs](tool_main_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_main_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_main_c_docs.md)

### `pipe`

```
        (fcntl(STDERR_FILENO, F_GETFD) == -1))
    if(pipe(fd))
      return 1;
```

[↑ Back to docs](tool_main_c_docs.md)

### `point`

```
  /* Initialize the curl library - do not call any libcurl functions before
     this point */
  result = main_init(&global);
```

[↑ Back to docs](tool_main_c_docs.md)

### `pop`

```
#ifdef __GNUC__
#pragma GCC diagnostic pop
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `pragma`

```
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
```

[↑ Back to docs](tool_main_c_docs.md)

### `pre`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `present`

```
 * Its value may be set in other tool_*.c source files thanks to
 * forward declaration present in tool_vms.h
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `proper`

```
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may b...
```

[↑ Back to docs](tool_main_c_docs.md)

### `prototypes`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
#pragma GCC diagnostic ignored "-Wmissing-declarations"
```

[↑ Back to docs](tool_main_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `purposely`

```
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
  if(argc == 2 && !_tcscmp(argv[...
```

[↑ Back to docs](tool_main_c_docs.md)

### `push`

```
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
```

[↑ Back to docs](tool_main_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `result`

```
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or havoc may be the result.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `retrieving`

```
      else {
        errorf(config, "error retrieving curl library information");
        free(config->first);
```

[↑ Back to docs](tool_main_c_docs.md)

### `return`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `returns`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `routines`

```
  }
  /* win32_init must be called before other init routines. */
  result = win32_init();
```

[↑ Back to docs](tool_main_c_docs.md)

### `run`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)


## S

### `SIGPIPE`

```

#if defined(HAVE_SIGNAL) && defined(SIGPIPE)
  (void)signal(SIGPIPE, SIG_IGN);
```

[↑ Back to docs](tool_main_c_docs.md)

### `SIG_IGN`

```
#if defined(HAVE_SIGNAL) && defined(SIGPIPE)
  (void)signal(SIGPIPE, SIG_IGN);
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `STDERR_FILENO`

```
        (fcntl(STDOUT_FILENO, F_GETFD) == -1) ||
        (fcntl(STDERR_FILENO, F_GETFD) == -1))
    if(pipe(fd))
```

[↑ Back to docs](tool_main_c_docs.md)

### `STDIN_FILENO`

```
  int fd[2];
  while((fcntl(STDIN_FILENO, F_GETFD) == -1) ||
        (fcntl(STDOUT_FILENO, F_GETFD) == -1) ||
```

[↑ Back to docs](tool_main_c_docs.md)

### `STDOUT_FILENO`

```
  while((fcntl(STDIN_FILENO, F_GETFD) == -1) ||
        (fcntl(STDOUT_FILENO, F_GETFD) == -1) ||
        (fcntl(STDERR_FILENO, F_GETFD) == -1))
```

[↑ Back to docs](tool_main_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_main_c_docs.md)

### `Start`

```
  if(!result) {
    /* Start our curl operation */
    result = operate(&global, argc, argv);
```

[↑ Back to docs](tool_main_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `seems`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `shell`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `show`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)

### `showerror`

```
  /* Initialise the global config */
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enab...
```

[↑ Back to docs](tool_main_c_docs.md)

### `side`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `signal`

```

#include <signal.h>

```

[↑ Back to docs](tool_main_c_docs.md)

### `silent`

```
  /* Initialise the global config */
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enab...
```

[↑ Back to docs](tool_main_c_docs.md)

### `similar`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `sizeof`

```
  /* Allocate the initial operate config */
  config->first = config->last = malloc(sizeof(struct OperationConfig));
  if(config->first) {
```

[↑ Back to docs](tool_main_c_docs.md)

### `sockets`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `source`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `sources`

```
 * open before starting to run. Otherwise, the first three network
 * sockets opened by curl could be used for input sources, downloaded data
 * or er...
```

[↑ Back to docs](tool_main_c_docs.md)

### `specific`

```
  if(result) {
    errorf(&global, "(%d) Windows-specific init failed", result);
    return (int)result;
```

[↑ Back to docs](tool_main_c_docs.md)

### `starting`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `starts`

```
  char *env;
  /* if CURL_MEMDEBUG is set, this starts memory tracking message logging */
  env = curl_getenv("CURL_MEMDEBUG");
```

[↑ Back to docs](tool_main_c_docs.md)

### `stat`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_main_c_docs.md)

### `static`

```

/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS
```

[↑ Back to docs](tool_main_c_docs.md)

### `stderr`

```
#include "tool_libinfo.h"
#include "tool_stderr.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `stdin`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `stdout`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `stop`

```
#if defined(__DJGPP__) || defined(__GO32__)
  /* stop stat() wasting time */
  _djstat_flags |= _STAT_INODE | _STAT_EXEC_MAGIC | _STAT_DIRSIZE;
```

[↑ Back to docs](tool_main_c_docs.md)

### `strcpy`

```
      env[CURL_MT_LOGFNAME_BUFSIZE-1] = '\0';
    strcpy(fname, env);
    curl_free(env);
```

[↑ Back to docs](tool_main_c_docs.md)

### `streams`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)

### `strlen`

```
    char fname[CURL_MT_LOGFNAME_BUFSIZE];
    if(strlen(env) >= CURL_MT_LOGFNAME_BUFSIZE)
      env[CURL_MT_LOGFNAME_BUFSIZE-1] = '\0';
```

[↑ Back to docs](tool_main_c_docs.md)

### `strtol`

```
    char *endptr;
    long num = strtol(env, &endptr, 10);
    if((endptr != env) && (endptr == env + strlen(env)) && (num > 0))
```

[↑ Back to docs](tool_main_c_docs.md)

### `struct`

```
 *
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can...
```

[↑ Back to docs](tool_main_c_docs.md)

### `structures`

```

  /* Free the config structures */
  config_free(config->last);
```

[↑ Back to docs](tool_main_c_docs.md)

### `stuff`

```
    curl_dbg_memdebug(fname);
    /* this weird stuff here is to make curl_free() get called before
       curl_dbg_memdebug() as otherwise memory tra...
```

[↑ Back to docs](tool_main_c_docs.md)

### `styled_output`

```
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enable detection */
  config->parallel_ma...
```

[↑ Back to docs](tool_main_c_docs.md)

### `sys`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_main_c_docs.md)


## T

### `TRUE`

```
  config->showerror = FALSE;          /* show errors when silent */
  config->styled_output = TRUE;       /* enable detection */
  config->parallel_ma...
```

[↑ Back to docs](tool_main_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `There`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `tchar`

```
#ifdef _WIN32
#include <tchar.h>
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `tests`

```

/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS
```

[↑ Back to docs](tool_main_c_docs.md)

### `thanks`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `that`

```
/*
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
```

[↑ Back to docs](tool_main_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `there`

```

/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS
```

[↑ Back to docs](tool_main_c_docs.md)

### `they`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `three`

```
 * Ensure that file descriptors 0, 1 and 2 (stdin, stdout, stderr) are
 * open before starting to run. Otherwise, the first three network
 * sockets o...
```

[↑ Back to docs](tool_main_c_docs.md)

### `time`

```
#if defined(__DJGPP__) || defined(__GO32__)
  /* stop stat() wasting time */
  _djstat_flags |= _STAT_INODE | _STAT_EXEC_MAGIC | _STAT_DIRSIZE;
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_doswin.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_doswin`

```
#include "tool_cfgable.h"
#include "tool_doswin.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_init_stderr`

```

  tool_init_stderr();

```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_libinfo`

```
#include "tool_main.h"
#include "tool_libinfo.h"
#include "tool_stderr.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_main`

```
#include "tool_vms.h"
#include "tool_main.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_msgs`

```
#include "tool_doswin.h"
#include "tool_msgs.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_operate`

```
#include "tool_msgs.h"
#include "tool_operate.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_stderr`

```
#include "tool_libinfo.h"
#include "tool_stderr.h"

```

[↑ Back to docs](tool_main_c_docs.md)

### `tool_vms`

```
#include "tool_operate.h"
#include "tool_vms.h"
#include "tool_main.h"
```

[↑ Back to docs](tool_main_c_docs.md)

### `trace_dump`

```
{
  Curl_safefree(config->trace_dump);

```

[↑ Back to docs](tool_main_c_docs.md)

### `trace_fopened`

```

  if(config->trace_fopened && config->trace_stream)
    fclose(config->trace_stream);
```

[↑ Back to docs](tool_main_c_docs.md)

### `trace_stream`

```

  if(config->trace_fopened && config->trace_stream)
    fclose(config->trace_stream);
```

[↑ Back to docs](tool_main_c_docs.md)

### `tracking`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `turn`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `typically`

```
 * fcntl's F_GETFD instruction returns -1 if the file descriptor is closed,
 * otherwise it returns "the file descriptor flags (which typically can on...
```

[↑ Back to docs](tool_main_c_docs.md)


## U

### `UNITTESTS`

```
/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS

```

[↑ Back to docs](tool_main_c_docs.md)

### `Undocumented`

```
#ifdef _WIN32
  /* Undocumented diagnostic option to list the full paths of all loaded
     modules. This is purposely pre-init. */
```

[↑ Back to docs](tool_main_c_docs.md)

### `Using`

```
/*
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
```

[↑ Back to docs](tool_main_c_docs.md)

### `ugly`

```
 * This is low-level hard-hacking memory leak tracking and similar. Using
 * the library level code from this client-side is ugly, but we do this
 * a...
```

[↑ Back to docs](tool_main_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_main_c_docs.md)

### `unit`

```

/* if we build a static library for unit tests, there is no main() function */
#ifndef UNITTESTS
```

[↑ Back to docs](tool_main_c_docs.md)

### `update`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)

### `usage`

```
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `used`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)


## V

### `value`

```
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may be set in other tool_*.c source files thanks to
 * forward declarat...
```

[↑ Back to docs](tool_main_c_docs.md)

### `variable`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)

### `vms_show`

```
/*
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
```

[↑ Back to docs](tool_main_c_docs.md)

### `vms_special_exit`

```
 * vms_show is a global variable, used in main() as parameter for
 * function vms_special_exit() to allow proper curl tool exiting.
 * Its value may b...
```

[↑ Back to docs](tool_main_c_docs.md)

### `void`

```
 */
static int main_checkfds(void)
{
```

[↑ Back to docs](tool_main_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_main_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_main_c_docs.md)

### `Windows`

```
  if(result) {
    errorf(&global, "(%d) Windows-specific init failed", result);
    return (int)result;
```

[↑ Back to docs](tool_main_c_docs.md)

### `Wmissing`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmissing-prototypes"
#pragma GCC diagnostic ignored "-Wmissing-declarations"
```

[↑ Back to docs](tool_main_c_docs.md)

### `wasting`

```
#if defined(__DJGPP__) || defined(__GO32__)
  /* stop stat() wasting time */
  _djstat_flags |= _STAT_INODE | _STAT_EXEC_MAGIC | _STAT_DIRSIZE;
```

[↑ Back to docs](tool_main_c_docs.md)

### `way`

```
 * the library level code from this client-side is ugly, but we do this
 * anyway for convenience.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `wchar_t`

```
#endif
int wmain(int argc, wchar_t *argv[])
#else
```

[↑ Back to docs](tool_main_c_docs.md)

### `weird`

```
    curl_dbg_memdebug(fname);
    /* this weird stuff here is to make curl_free() get called before
       curl_dbg_memdebug() as otherwise memory tra...
```

[↑ Back to docs](tool_main_c_docs.md)

### `when`

```
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS shell,...
```

[↑ Back to docs](tool_main_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_main_c_docs.md)

### `while`

```
  int fd[2];
  while((fcntl(STDIN_FILENO, F_GETFD) == -1) ||
        (fcntl(STDOUT_FILENO, F_GETFD) == -1) ||
```

[↑ Back to docs](tool_main_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_main_c_docs.md)

### `will`

```
 * sockets opened by curl could be used for input sources, downloaded data
 * or error logs as they will effectively be stdin, stdout and/or stderr.
 ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `win32_init`

```
  }
  /* win32_init must be called before other init routines. */
  result = win32_init();
```

[↑ Back to docs](tool_main_c_docs.md)

### `with`

```
/*
 * There seems to be no way to escape "*" in command-line arguments with MinGW
 * when command-line argument globbing is enabled under the MSYS she...
```

[↑ Back to docs](tool_main_c_docs.md)

### `without`

```
       curl_dbg_memdebug() as otherwise memory tracking will log a free()
       without an alloc! */
  }
```

[↑ Back to docs](tool_main_c_docs.md)

### `wmain`

```
#if defined(__GNUC__)
/* GCC does not know about wmain() */
#pragma GCC diagnostic push
```

[↑ Back to docs](tool_main_c_docs.md)

### `write`

```
#ifdef _WIN32
  /* Flush buffers of all streams opened in write or update mode */
  fflush(NULL);
```

[↑ Back to docs](tool_main_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_main_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_main_c_docs.md)


## _

### `_all_`

```
 * This is the main global destructor for the app. Call this after
 * _all_ libcurl usage is done.
 */
```

[↑ Back to docs](tool_main_c_docs.md)

### `_any_`

```
 * This is the main global constructor for the app. Call this before
 * _any_ libcurl usage. If this fails, *NO* libcurl functions may be
 * used, or ...
```

[↑ Back to docs](tool_main_c_docs.md)

### `_djstat_flags`

```
  /* stop stat() wasting time */
  _djstat_flags |= _STAT_INODE | _STAT_EXEC_MAGIC | _STAT_DIRSIZE;
#endif
```

[↑ Back to docs](tool_main_c_docs.md)

### `_tcscmp`

```
     modules. This is purposely pre-init. */
  if(argc == 2 && !_tcscmp(argv[1], _T("--dump-module-paths"))) {
    struct curl_slist *item, *head = Ge...
```

[↑ Back to docs](tool_main_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
