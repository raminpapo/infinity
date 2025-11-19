# Keywords Index: curl_memory.h

**Source:** `third_party/curl/lib/curl_memory.h`
**Total Keywords:** 252

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_memory_h_docs.md)

### `All`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Any`

```
 *
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
```

[↑ Back to docs](curl_memory_h_docs.md)

### `above`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `accept`

```
#undef socket
#undef accept
#ifdef HAVE_SOCKETPAIR
```

[↑ Back to docs](curl_memory_h_docs.md)

### `after`

```
#ifdef HEADER_CURL_MEMDEBUG_H
/* cleanup after memdebug.h */

```

[↑ Back to docs](curl_memory_h_docs.md)

### `ahead`

```
/*
 * Nasty internal details ahead...
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `allowing`

```
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
 * memory cal...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `along`

```
 * libcurl's 'memory tracking' system defines strdup, malloc, calloc,
 * realloc and free, along with others, in memdebug.h in a different
 * way alth...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `already`

```

/* sclose is probably already defined, redefine it! */
#undef sclose
```

[↑ Back to docs](curl_memory_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `although`

```
 * realloc and free, along with others, in memdebug.h in a different
 * way although still using memory callbacks forward declared above.
 * When usin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `any`

```
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
 * mentioned abov...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `applies`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](curl_memory_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `avoid`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_memory_h_docs.md)

### `before`

```
 * or free, and given source file is used to build libcurl library.
 * It should be included immediately before memdebug.h as the last files
 * includ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `build`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)


## C

### `COPIED`

```
/*
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
```

[↑ Back to docs](curl_memory_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `CURLDEBUG`

```
#ifdef MEMDEBUG_NODEFINES
#ifdef CURLDEBUG

```

[↑ Back to docs](curl_memory_h_docs.md)

### `CURL_DID_MEMORY_FUNC_TYPEDEFS`

```

#ifndef CURL_DID_MEMORY_FUNC_TYPEDEFS /* only if not already done */
/*
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_ccalloc`

```
extern curl_strdup_callback Curl_cstrdup;
extern curl_calloc_callback Curl_ccalloc;
#if defined(_WIN32) && defined(UNICODE)
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_cfree`

```
extern curl_malloc_callback Curl_cmalloc;
extern curl_free_callback Curl_cfree;
extern curl_realloc_callback Curl_crealloc;
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_cmalloc`

```

extern curl_malloc_callback Curl_cmalloc;
extern curl_free_callback Curl_cfree;
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_crealloc`

```
extern curl_free_callback Curl_cfree;
extern curl_realloc_callback Curl_crealloc;
extern curl_strdup_callback Curl_cstrdup;
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_cstrdup`

```
extern curl_realloc_callback Curl_crealloc;
extern curl_strdup_callback Curl_cstrdup;
extern curl_calloc_callback Curl_ccalloc;
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Curl_cwcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
extern curl_wcsdup_callback Curl_cwcsdup;
#endif
```

[↑ Back to docs](curl_memory_h_docs.md)

### `callbacks`

```
 * of allowing library user to provide memory replacement functions,
 * memory callbacks, at runtime with curl_global_init_mem()
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `calloc`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `care`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `char`

```
typedef void *(*curl_realloc_callback)(void *ptr, size_t size);
typedef char *(*curl_strdup_callback)(const char *str);
typedef void *(*curl_calloc_ca...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `cleanup`

```
#ifdef HEADER_CURL_MEMDEBUG_H
/* cleanup after memdebug.h */

```

[↑ Back to docs](curl_memory_h_docs.md)

### `clone`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `compile`

```
 * include curl_memory.h and uses any memory function of the five
 * mentioned above will compile without any indication, but it will
 * trigger weird...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `const`

```
typedef void *(*curl_realloc_callback)(void *ptr, size_t size);
typedef char *(*curl_strdup_callback)(const char *str);
typedef void *(*curl_calloc_ca...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_calloc_callback`

```
typedef char *(*curl_strdup_callback)(const char *str);
typedef void *(*curl_calloc_callback)(size_t nmemb, size_t size);
#define CURL_DID_MEMORY_FUNC...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_free_callback`

```
typedef void *(*curl_malloc_callback)(size_t size);
typedef void (*curl_free_callback)(void *ptr);
typedef void *(*curl_realloc_callback)(void *ptr, s...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_global_init_mem`

```
 * of allowing library user to provide memory replacement functions,
 * memory callbacks, at runtime with curl_global_init_mem()
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_malloc_callback`

```
 */
typedef void *(*curl_malloc_callback)(size_t size);
typedef void (*curl_free_callback)(void *ptr);
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_memory`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_realloc_callback`

```
typedef void (*curl_free_callback)(void *ptr);
typedef void *(*curl_realloc_callback)(void *ptr, size_t size);
typedef char *(*curl_strdup_callback)(c...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_strdup_callback`

```
typedef void *(*curl_realloc_callback)(void *ptr, size_t size);
typedef char *(*curl_strdup_callback)(const char *str);
typedef void *(*curl_calloc_ca...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `curl_wcsdup_callback`

```
#if defined(_WIN32) && defined(UNICODE)
extern curl_wcsdup_callback Curl_cwcsdup;
#endif
```

[↑ Back to docs](curl_memory_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `declared`

```
 * realloc and free, along with others, in memdebug.h in a different
 * way although still using memory callbacks forward declared above.
 * When usin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `deep`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MEMORY_H
#define HEADER_CURL_MEMORY_H
/***************************************************************************
```

[↑ Back to docs](curl_memory_h_docs.md)

### `defined`

```
#ifdef HAVE_GETADDRINFO
#if defined(getaddrinfo) && defined(__osf__)
#undef ogetaddrinfo
```

[↑ Back to docs](curl_memory_h_docs.md)

### `defines`

```
 * include curl/curl.h here. We avoid that include since it includes stdio.h
 * and other headers that may get messed up with defines done here.
 */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `definitions`

```
 * When using the 'memory tracking' system (CURLDEBUG defined) we do
 * not define here the five memory functions given that definitions
 * from memde...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `dependent`

```
 * included to avoid undesired interaction with other memory function
 * headers in dependent libraries.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `details`

```
/*
 * Nasty internal details ahead...
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `different`

```
 * libcurl's 'memory tracking' system defines strdup, malloc, calloc,
 * realloc and free, along with others, in memdebug.h in a different
 * way alth...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_memory_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `does`

```
 *
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
```

[↑ Back to docs](curl_memory_h_docs.md)

### `done`

```

#ifndef CURL_DID_MEMORY_FUNC_TYPEDEFS /* only if not already done */
/*
```

[↑ Back to docs](curl_memory_h_docs.md)

### `due`

```
 *
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
```

[↑ Back to docs](curl_memory_h_docs.md)


## E

### `Extra`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `else`

```
#    undef _tcsdup
#  else
#    undef _tcsdup
```

[↑ Back to docs](curl_memory_h_docs.md)

### `endif`

```
#    undef _tcsdup
#  endif
#endif
```

[↑ Back to docs](curl_memory_h_docs.md)

### `even`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](curl_memory_h_docs.md)

### `exception`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `extern`

```

extern curl_malloc_callback Curl_cmalloc;
extern curl_free_callback Curl_cfree;
```

[↑ Back to docs](curl_memory_h_docs.md)


## F

### `File`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Following`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](curl_memory_h_docs.md)

### `fake_sclose`

```

#undef fake_sclose

```

[↑ Back to docs](curl_memory_h_docs.md)

### `fclose`

```
#undef fdopen
#undef fclose

```

[↑ Back to docs](curl_memory_h_docs.md)

### `fdopen`

```
#undef fopen
#undef fdopen
#undef fclose
```

[↑ Back to docs](curl_memory_h_docs.md)

### `feature`

```
 *
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
```

[↑ Back to docs](curl_memory_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `files`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `five`

```
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
 * mentioned abov...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `follow`

```
 * 'packages' subdirectories and linked together in order to build
 * libcurl library shall follow it.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `following`

```
/*
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
```

[↑ Back to docs](curl_memory_h_docs.md)

### `fopen`

```
#undef sclose
#undef fopen
#undef fdopen
```

[↑ Back to docs](curl_memory_h_docs.md)

### `for`

```
 * or free, and given source file is used to build libcurl library.
 * It should be included immediately before memdebug.h as the last files
 * includ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `forward`

```
 * realloc and free, along with others, in memdebug.h in a different
 * way although still using memory callbacks forward declared above.
 * When usin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `free`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `freeaddrinfo`

```
#ifdef HAVE_FREEADDRINFO
#undef freeaddrinfo
#endif /* HAVE_FREEADDRINFO */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `from`

```
/*
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
```

[↑ Back to docs](curl_memory_h_docs.md)

### `function`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `functions`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)


## G

### `get`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `getaddrinfo`

```
#ifdef HAVE_GETADDRINFO
#if defined(getaddrinfo) && defined(__osf__)
#undef ogetaddrinfo
```

[↑ Back to docs](curl_memory_h_docs.md)

### `given`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)


## H

### `HAVE_FREEADDRINFO`

```

#ifdef HAVE_FREEADDRINFO
#undef freeaddrinfo
```

[↑ Back to docs](curl_memory_h_docs.md)

### `HAVE_GETADDRINFO`

```

#ifdef HAVE_GETADDRINFO
#if defined(getaddrinfo) && defined(__osf__)
```

[↑ Back to docs](curl_memory_h_docs.md)

### `HAVE_SOCKETPAIR`

```
#undef accept
#ifdef HAVE_SOCKETPAIR
#undef socketpair
```

[↑ Back to docs](curl_memory_h_docs.md)

### `HEADER_CURL_MEMDEBUG_H`

```

#ifdef HEADER_CURL_MEMDEBUG_H
/* cleanup after memdebug.h */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `HEADER_CURL_MEMORY_H`

```
#ifndef HEADER_CURL_MEMORY_H
#define HEADER_CURL_MEMORY_H
```

[↑ Back to docs](curl_memory_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `having`

```
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 *...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `headers`

```
 * included to avoid undesired interaction with other memory function
 * headers in dependent libraries.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `here`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `ifdef`

```

#ifdef HEADER_CURL_MEMDEBUG_H
/* cleanup after memdebug.h */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MEMORY_H
#define HEADER_CURL_MEMORY_H
```

[↑ Back to docs](curl_memory_h_docs.md)

### `immediately`

```
 * or free, and given source file is used to build libcurl library.
 * It should be included immediately before memdebug.h as the last files
 * includ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `implementation`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `include`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `included`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `includes`

```
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 * include curl/curl.h here. We avoid that include since it includes stdi...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `inclusion`

```
 *
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
```

[↑ Back to docs](curl_memory_h_docs.md)

### `indication`

```
 * include curl_memory.h and uses any memory function of the five
 * mentioned above will compile without any indication, but it will
 * trigger weird...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `inside`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `interaction`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `internal`

```
/*
 * Nasty internal details ahead...
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `issues`

```
 * mentioned above will compile without any indication, but it will
 * trigger weird memory related issues at runtime.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `last`

```
 * or free, and given source file is used to build libcurl library.
 * It should be included immediately before memdebug.h as the last files
 * includ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `lib`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `libcurl`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `libraries`

```
 * included to avoid undesired interaction with other memory function
 * headers in dependent libraries.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `library`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `linked`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `living`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)


## M

### `MEMDEBUG_NODEFINES`

```

#ifdef MEMDEBUG_NODEFINES
#ifdef CURLDEBUG
```

[↑ Back to docs](curl_memory_h_docs.md)

### `MUST`

```
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 *...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `malloc`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `match`

```
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 *...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `memdebug`

```
 * or free, and given source file is used to build libcurl library.
 * It should be included immediately before memdebug.h as the last files
 * includ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `memory`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `mentioned`

```
 * include curl_memory.h and uses any memory function of the five
 * mentioned above will compile without any indication, but it will
 * trigger weird...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `messed`

```
 * include curl/curl.h here. We avoid that include since it includes stdio.h
 * and other headers that may get messed up with defines done here.
 */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `must`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)


## N

### `Nasty`

```
/*
 * Nasty internal details ahead...
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `nbelem`

```
#undef calloc
#define calloc(nbelem,size) Curl_ccalloc(nbelem, size)
#undef realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `nearly`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `need`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `needed`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `nmemb`

```
typedef char *(*curl_strdup_callback)(const char *str);
typedef void *(*curl_calloc_callback)(size_t nmemb, size_t size);
#define CURL_DID_MEMORY_FUNC...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `not`

```
 *
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
```

[↑ Back to docs](curl_memory_h_docs.md)


## O

### `of`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `ogetaddrinfo`

```
#if defined(getaddrinfo) && defined(__osf__)
#undef ogetaddrinfo
#else
```

[↑ Back to docs](curl_memory_h_docs.md)

### `one`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `ones`

```
 * not define here the five memory functions given that definitions
 * from memdebug.h are the ones that shall be used.
 */
```

[↑ Back to docs](curl_memory_h_docs.md)

### `only`

```

#ifndef CURL_DID_MEMORY_FUNC_TYPEDEFS /* only if not already done */
/*
```

[↑ Back to docs](curl_memory_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `order`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `originals`

```
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 *...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `other`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `others`

```
 * libcurl's 'memory tracking' system defines strdup, malloc, calloc,
 * realloc and free, along with others, in memdebug.h in a different
 * way alth...
```

[↑ Back to docs](curl_memory_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `packages`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `probably`

```

/* sclose is probably already defined, redefine it! */
#undef sclose
```

[↑ Back to docs](curl_memory_h_docs.md)

### `provide`

```
 *
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `provides`

```
 *
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `ptr`

```
typedef void *(*curl_malloc_callback)(size_t size);
typedef void (*curl_free_callback)(void *ptr);
typedef void *(*curl_realloc_callback)(void *ptr, s...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)


## R

### `realloc`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `recv`

```
#undef send
#undef recv

```

[↑ Back to docs](curl_memory_h_docs.md)

### `redefine`

```

/* sclose is probably already defined, redefine it! */
#undef sclose
```

[↑ Back to docs](curl_memory_h_docs.md)

### `related`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `replacement`

```
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
 * memory cal...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `rule`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `runtime`

```
 * of allowing library user to provide memory replacement functions,
 * memory callbacks, at runtime with curl_global_init_mem()
 *
```

[↑ Back to docs](curl_memory_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `sclose`

```

/* sclose is probably already defined, redefine it! */
#undef sclose
```

[↑ Back to docs](curl_memory_h_docs.md)

### `section`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](curl_memory_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `send`

```
#undef free
#undef send
#undef recv
```

[↑ Back to docs](curl_memory_h_docs.md)

### `shall`

```
 * 'packages' subdirectories and linked together in order to build
 * libcurl library shall follow it.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `since`

```
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 * include curl/curl.h here. We avoid that include since it includes stdi...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `size`

```
 */
typedef void *(*curl_malloc_callback)(size_t size);
typedef void (*curl_free_callback)(void *ptr);
```

[↑ Back to docs](curl_memory_h_docs.md)

### `size_t`

```
 */
typedef void *(*curl_malloc_callback)(size_t size);
typedef void (*curl_free_callback)(void *ptr);
```

[↑ Back to docs](curl_memory_h_docs.md)

### `socket`

```

#undef socket
#undef accept
```

[↑ Back to docs](curl_memory_h_docs.md)

### `socketpair`

```
#ifdef HAVE_SOCKETPAIR
#undef socketpair
#endif
```

[↑ Back to docs](curl_memory_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `source`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `stdio`

```
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 * include curl/curl.h here. We avoid that include since it includes stdi...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `still`

```
 * realloc and free, along with others, in memdebug.h in a different
 * way although still using memory callbacks forward declared above.
 * When usin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `strdup`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `subdirectories`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `subdirectory`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `system`

```
/*
 * libcurl's 'memory tracking' system defines strdup, malloc, calloc,
 * realloc and free, along with others, in memdebug.h in a different
```

[↑ Back to docs](curl_memory_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `There`

```
 *
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
```

[↑ Back to docs](curl_memory_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `that`

```
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `them`

```
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
 *...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `those`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `together`

```
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' subdirectories and linked together in order to build
 * libcurl libra...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `tracking`

```
/*
 * libcurl's 'memory tracking' system defines strdup, malloc, calloc,
 * realloc and free, along with others, in memdebug.h in a different
```

[↑ Back to docs](curl_memory_h_docs.md)

### `trigger`

```
 * mentioned above will compile without any indication, but it will
 * trigger weird memory related issues at runtime.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `typedef`

```
/*
 * The following memory function replacement typedef's are COPIED from
 * curl/curl.h and MUST match the originals. We copy them to avoid having to
```

[↑ Back to docs](curl_memory_h_docs.md)


## U

### `UNICODE`

```
#ifdef _WIN32
#  ifdef UNICODE
#    undef wcsdup
```

[↑ Back to docs](curl_memory_h_docs.md)

### `undef`

```

#undef strdup
#undef malloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `undesired`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `used`

```
 * that use memory related functions strdup, malloc, calloc, realloc
 * or free, and given source file is used to build libcurl library.
 * It should ...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `user`

```
 * The need for curl_memory.h inclusion is due to libcurl's feature
 * of allowing library user to provide memory replacement functions,
 * memory cal...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `uses`

```
 * Any *.c source file used to build libcurl library that does not
 * include curl_memory.h and uses any memory function of the five
 * mentioned abov...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `using`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)


## V

### `void`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_memory_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_memory_h_docs.md)

### `When`

```
 * way although still using memory callbacks forward declared above.
 * When using the 'memory tracking' system (CURLDEBUG defined) we do
 * not defin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `way`

```
 * realloc and free, along with others, in memdebug.h in a different
 * way although still using memory callbacks forward declared above.
 * When usin...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `wcsdup`

```
#  ifdef UNICODE
#    undef wcsdup
#    undef _wcsdup
```

[↑ Back to docs](curl_memory_h_docs.md)

### `weird`

```
 * mentioned above will compile without any indication, but it will
 * trigger weird memory related issues at runtime.
 *
```

[↑ Back to docs](curl_memory_h_docs.md)

### `well`

```
 * There is nearly no exception to above rule. All libcurl source
 * files in 'lib' subdirectory as well as those living deep inside
 * 'packages' sub...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `when`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](curl_memory_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_memory_h_docs.md)

### `while`

```
 * File lib/strdup.c is an exception, given that it provides a strdup
 * clone implementation while using malloc. Extra care needed inside
 * this one...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `will`

```
 * include curl_memory.h and uses any memory function of the five
 * mentioned above will compile without any indication, but it will
 * trigger weird...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `with`

```
 * It should be included immediately before memdebug.h as the last files
 * included to avoid undesired interaction with other memory function
 * head...
```

[↑ Back to docs](curl_memory_h_docs.md)

### `without`

```
 * include curl_memory.h and uses any memory function of the five
 * mentioned above will compile without any indication, but it will
 * trigger weird...
```

[↑ Back to docs](curl_memory_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_memory_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_memory_h_docs.md)


## _

### `_all_`

```
 *
 * File curl_memory.h must be included by _all_ *.c source files
 * that use memory related functions strdup, malloc, calloc, realloc
```

[↑ Back to docs](curl_memory_h_docs.md)

### `_tcsdup`

```
#    undef _wcsdup
#    undef _tcsdup
#  else
```

[↑ Back to docs](curl_memory_h_docs.md)

### `_wcsdup`

```
#    undef wcsdup
#    undef _wcsdup
#    undef _tcsdup
```

[↑ Back to docs](curl_memory_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
