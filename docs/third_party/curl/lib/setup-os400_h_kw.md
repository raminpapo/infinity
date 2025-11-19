# Keywords Index: setup-os400.h

**Source:** `third_party/curl/lib/setup-os400.h`
**Total Keywords:** 236

---


## A

### `AF_UNIX`

```
/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `API`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `ASCII`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `actual_mech_type`

```
                                             gss_buffer_t input_token,
                                             gss_OID * actual_mech_type,
      ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `addr`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `addresses`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `addrinfo`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `addrlen`

```

extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int add...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)


## B

### `BUILDING_LIBCURL`

```

#ifdef BUILDING_LIBCURL

```

[↑ Back to docs](setup-os400_h_docs.md)

### `BerValue`

```

#define BerValue                struct berval

```

[↑ Back to docs](setup-os400_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `before`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `berval`

```

#define BerValue                struct berval

```

[↑ Back to docs](setup-os400_h_docs.md)

### `bind`

```
                                             OM_uint32 time_req,
                                             gss_channel_bindings_t
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `buffer`

```
extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
                      ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `buflen`

```
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int addrlen);
extern int Curl_os400_sendto(int sd, char *buffer, int buflen, int flags,...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `bug`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_getaddrinfo_a`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_getnameinfo_a`

```
/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_gss_delete_sec_context_a`

```

extern OM_uint32 Curl_gss_delete_sec_context_a(OM_uint32 * minor_status,
                                               gss_ctx_id_t * context_handle...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_gss_display_status_a`

```

extern OM_uint32 Curl_gss_display_status_a(OM_uint32 * minor_status,
                                           OM_uint32 status_value,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_gss_import_name_a`

```

extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_gss_init_sec_context_a`

```

extern OM_uint32 Curl_gss_init_sec_context_a(OM_uint32 * minor_status,
                                             gss_cred_id_t cred_handle,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_err2string_a`

```
#define ldap_get_values_len     Curl_ldap_get_values_len_a
#define ldap_err2string         Curl_ldap_err2string_a
#define ldap_get_dn             Curl...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_first_attribute_a`

```
#define ldap_get_dn             Curl_ldap_get_dn_a
#define ldap_first_attribute    Curl_ldap_first_attribute_a
#define ldap_next_attribute     Curl_ld...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_get_dn_a`

```
#define ldap_err2string         Curl_ldap_err2string_a
#define ldap_get_dn             Curl_ldap_get_dn_a
#define ldap_first_attribute    Curl_ldap_fi...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_get_values_len_a`

```
#define ldap_search_s           Curl_ldap_search_s_a
#define ldap_get_values_len     Curl_ldap_get_values_len_a
#define ldap_err2string         Curl_l...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_init_a`

```
#define ldap_url_parse          ldap_url_parse_utf8
#define ldap_init               Curl_ldap_init_a
#define ldap_simple_bind_s      Curl_ldap_simple_...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_next_attribute_a`

```
#define ldap_first_attribute    Curl_ldap_first_attribute_a
#define ldap_next_attribute     Curl_ldap_next_attribute_a

```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_search_s_a`

```
#define ldap_simple_bind_s      Curl_ldap_simple_bind_s_a
#define ldap_search_s           Curl_ldap_search_s_a
#define ldap_get_values_len     Curl_ld...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_ldap_simple_bind_s_a`

```
#define ldap_init               Curl_ldap_init_a
#define ldap_simple_bind_s      Curl_ldap_simple_bind_s_a
#define ldap_search_s           Curl_ldap_s...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_bind`

```
extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int addr...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_connect`

```

extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int add...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_getpeername`

```
                               struct sockaddr *fromaddr, int *addrlen);
extern int Curl_os400_getpeername(int sd, struct sockaddr *addr, int *addrlen...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_getsockname`

```
extern int Curl_os400_getpeername(int sd, struct sockaddr *addr, int *addrlen);
extern int Curl_os400_getsockname(int sd, struct sockaddr *addr, int *...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_inflate`

```
#define zlibVersion             Curl_os400_zlibVersion
#define inflateInit_            Curl_os400_inflateInit_
#define inflateInit2_           Curl_os...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_inflateEnd`

```
#define inflate                 Curl_os400_inflate
#define inflateEnd              Curl_os400_inflateEnd
#endif
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_inflateInit2_`

```
#define inflateInit_            Curl_os400_inflateInit_
#define inflateInit2_           Curl_os400_inflateInit2_
#define inflate                 Curl_...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_inflateInit_`

```
#define zlibVersion             Curl_os400_zlibVersion
#define inflateInit_            Curl_os400_inflateInit_
#define inflateInit2_           Curl_os...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_recvfrom`

```
                             const struct sockaddr *dstaddr, int addrlen);
extern int Curl_os400_recvfrom(int sd, char *buffer, int buflen, int flags,...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_sendto`

```
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int addrlen);
extern int Curl_os400_sendto(int sd, char *buffer, int buflen, int flags,...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Curl_os400_zlibVersion`

```
#ifdef HAVE_LIBZ
#define zlibVersion             Curl_os400_zlibVersion
#define inflateInit_            Curl_os400_inflateInit_
```

[↑ Back to docs](setup-os400_h_docs.md)

### `char`

```
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))

```

[↑ Back to docs](setup-os400_h_docs.md)

### `connect`

```

extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int add...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `const`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `context_handle`

```
                                             gss_cred_id_t cred_handle,
                                             gss_ctx_id_t * context_handle,
  ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `cred_handle`

```
extern OM_uint32 Curl_gss_init_sec_context_a(OM_uint32 * minor_status,
                                             gss_cred_id_t cred_handle,
       ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `curl_socklen_t`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `declared`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SETUP_OS400_H
#define HEADER_CURL_SETUP_OS400_H
/***************************************************************************
```

[↑ Back to docs](setup-os400_h_docs.md)

### `defines`

```

/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;
```

[↑ Back to docs](setup-os400_h_docs.md)

### `definitions`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `destaddr`

```

extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int add...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `does`

```

/* OS/400 netdb.h does not define NI_MAXHOST. */
#define NI_MAXHOST      1025
```

[↑ Back to docs](setup-os400_h_docs.md)

### `dstaddr`

```
extern int Curl_os400_sendto(int sd, char *buffer, int buflen, int flags,
                             const struct sockaddr *dstaddr, int addrlen);
e...
```

[↑ Back to docs](setup-os400_h_docs.md)


## E

### `EOF`

```
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))

```

[↑ Back to docs](setup-os400_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `endif`

```
#define inflateEnd              Curl_os400_inflateEnd
#endif

```

[↑ Back to docs](setup-os400_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `extern`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `flags`

```
                              char *servname, socklen_t servnamelen,
                              int flags);
#define getnameinfo             Curl_ge...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `fputs`

```
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))

```

[↑ Back to docs](setup-os400_h_docs.md)

### `fromaddr`

```
extern int Curl_os400_recvfrom(int sd, char *buffer, int buflen, int flags,
                               struct sockaddr *fromaddr, int *addrlen);
e...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `function`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `functions`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)


## G

### `GSSAPI`

```

/* GSSAPI wrappers. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `getaddrinfo`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `getnameinfo`

```
/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `getpeername`

```
                               struct sockaddr *fromaddr, int *addrlen);
extern int Curl_os400_getpeername(int sd, struct sockaddr *addr, int *addrlen...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `getsockname`

```
extern int Curl_os400_getpeername(int sd, struct sockaddr *addr, int *addrlen);
extern int Curl_os400_getsockname(int sd, struct sockaddr *addr, int *...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gskssl`

```
#include <netdb.h>
#include <gskssl.h>
#include <qsoasync.h>
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_buffer_t`

```
extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
                      ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_channel_bindings_t`

```
                                             OM_uint32 time_req,
                                             gss_channel_bindings_t
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_cred_id_t`

```
extern OM_uint32 Curl_gss_init_sec_context_a(OM_uint32 * minor_status,
                                             gss_cred_id_t cred_handle,
       ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_ctx_id_t`

```
                                             gss_cred_id_t cred_handle,
                                             gss_ctx_id_t * context_handle,
  ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_delete_sec_context`

```

extern OM_uint32 Curl_gss_delete_sec_context_a(OM_uint32 * minor_status,
                                               gss_ctx_id_t * context_handle...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_display_status`

```

extern OM_uint32 Curl_gss_display_status_a(OM_uint32 * minor_status,
                                           OM_uint32 status_value,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_flags_t`

```
                                             gss_OID mech_type,
                                             gss_flags_t req_flags,
                  ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_import_name`

```

extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_init_sec_context`

```

extern OM_uint32 Curl_gss_init_sec_context_a(OM_uint32 * minor_status,
                                             gss_cred_id_t cred_handle,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_msg_ctx_t`

```
                                           int status_type, gss_OID mech_type,
                                           gss_msg_ctx_t * message_cont...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gss_name_t`

```
                                        gss_OID in_name_type,
                                        gss_name_t * out_name);
#define gss_import_name ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `gssapi`

```
#include <qsoasync.h>
#include <gssapi.h>

```

[↑ Back to docs](setup-os400_h_docs.md)


## H

### `HAVE_LIBZ`

```

#ifdef HAVE_LIBZ
#define zlibVersion             Curl_os400_zlibVersion
```

[↑ Back to docs](setup-os400_h_docs.md)

### `HEADER_CURL_SETUP_OS400_H`

```
#ifndef HEADER_CURL_SETUP_OS400_H
#define HEADER_CURL_SETUP_OS400_H
```

[↑ Back to docs](setup-os400_h_docs.md)

### `has`

```

/* OS/400 has no idea of a tty! */
#define isatty(fd)      0
```

[↑ Back to docs](setup-os400_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `header`

```

/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;
```

[↑ Back to docs](setup-os400_h_docs.md)

### `hints`

```
                              const char *servname,
                              const struct addrinfo *hints,
                              struct a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)


## I

### `IBM`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `idea`

```

/* OS/400 has no idea of a tty! */
#define isatty(fd)      0
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ifdef`

```

#ifdef BUILDING_LIBCURL

```

[↑ Back to docs](setup-os400_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SETUP_OS400_H
#define HEADER_CURL_SETUP_OS400_H
```

[↑ Back to docs](setup-os400_h_docs.md)

### `implicit`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `in_name`

```
extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
                      ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `in_name_type`

```
                                        gss_buffer_t in_name,
                                        gss_OID in_name_type,
                          ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `include`

```

#include <stdio.h>      /* Be sure it is loaded. */
#undef puts
```

[↑ Back to docs](setup-os400_h_docs.md)

### `inflate`

```
#define zlibVersion             Curl_os400_zlibVersion
#define inflateInit_            Curl_os400_inflateInit_
#define inflateInit2_           Curl_os...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `input_chan_bindings`

```
                                             gss_channel_bindings_t
                                             input_chan_bindings,
                ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `input_token`

```
                                             input_chan_bindings,
                                             gss_buffer_t input_token,
             ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `int`

```

/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;
```

[↑ Back to docs](setup-os400_h_docs.md)

### `isatty`

```
/* OS/400 has no idea of a tty! */
#define isatty(fd)      0

```

[↑ Back to docs](setup-os400_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)


## L

### `LDAP`

```

/* LDAP wrappers. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_err2string`

```
#define ldap_get_values_len     Curl_ldap_get_values_len_a
#define ldap_err2string         Curl_ldap_err2string_a
#define ldap_get_dn             Curl...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_first_attribute`

```
#define ldap_get_dn             Curl_ldap_get_dn_a
#define ldap_first_attribute    Curl_ldap_first_attribute_a
#define ldap_next_attribute     Curl_ld...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_get_dn`

```
#define ldap_err2string         Curl_ldap_err2string_a
#define ldap_get_dn             Curl_ldap_get_dn_a
#define ldap_first_attribute    Curl_ldap_fi...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_get_values_len`

```
#define ldap_search_s           Curl_ldap_search_s_a
#define ldap_get_values_len     Curl_ldap_get_values_len_a
#define ldap_err2string         Curl_l...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_init`

```
#define ldap_url_parse          ldap_url_parse_utf8
#define ldap_init               Curl_ldap_init_a
#define ldap_simple_bind_s      Curl_ldap_simple_...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_next_attribute`

```
#define ldap_first_attribute    Curl_ldap_first_attribute_a
#define ldap_next_attribute     Curl_ldap_next_attribute_a

```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_search_s`

```
#define ldap_simple_bind_s      Curl_ldap_simple_bind_s_a
#define ldap_search_s           Curl_ldap_search_s_a
#define ldap_get_values_len     Curl_ld...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_simple_bind_s`

```
#define ldap_init               Curl_ldap_init_a
#define ldap_simple_bind_s      Curl_ldap_simple_bind_s_a
#define ldap_search_s           Curl_ldap_s...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_url_parse`

```

#define ldap_url_parse          ldap_url_parse_utf8
#define ldap_init               Curl_ldap_init_a
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ldap_url_parse_utf8`

```

#define ldap_url_parse          ldap_url_parse_utf8
#define ldap_init               Curl_ldap_init_a
```

[↑ Back to docs](setup-os400_h_docs.md)

### `library`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `like`

```
/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `loaded`

```

#include <stdio.h>      /* Be sure it is loaded. */
#undef puts
```

[↑ Back to docs](setup-os400_h_docs.md)

### `localaddr`

```
extern int Curl_os400_connect(int sd, struct sockaddr *destaddr, int addrlen);
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int addr...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `long`

```
/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;

```

[↑ Back to docs](setup-os400_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `mech_type`

```
                                           OM_uint32 status_value,
                                           int status_type, gss_OID mech_type,
    ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `message_context`

```
                                           int status_type, gss_OID mech_type,
                                           gss_msg_ctx_t * message_cont...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `minor_status`

```

extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `must`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)


## N

### `NI_MAXHOST`

```

/* OS/400 netdb.h does not define NI_MAXHOST. */
#define NI_MAXHOST      1025
```

[↑ Back to docs](setup-os400_h_docs.md)

### `NI_MAXSERV`

```

/* OS/400 netdb.h does not define NI_MAXSERV. */
#define NI_MAXSERV      32
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Note`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `netdb`

```

/* OS/400 netdb.h does not define NI_MAXHOST. */
#define NI_MAXHOST      1025
```

[↑ Back to docs](setup-os400_h_docs.md)

### `newline`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `nodename`

```

extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `nodenamelen`

```
                              socklen_t salen,
                              char *nodename, socklen_t nodenamelen,
                              char...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `not`

```

/* OS/400 netdb.h does not define NI_MAXHOST. */
#define NI_MAXHOST      1025
```

[↑ Back to docs](setup-os400_h_docs.md)


## O

### `OM_uint32`

```

extern OM_uint32 Curl_gss_import_name_a(OM_uint32 * minor_status,
                                        gss_buffer_t in_name,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `out_name`

```
                                        gss_OID in_name_type,
                                        gss_name_t * out_name);
#define gss_import_name ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `output`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `output_token`

```
                                             gss_OID * actual_mech_type,
                                             gss_buffer_t output_token,
     ...
```

[↑ Back to docs](setup-os400_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `parameters`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `process`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `prototypes`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `putchar`

```
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))

```

[↑ Back to docs](setup-os400_h_docs.md)

### `puts`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)


## Q

### `QADRT`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `qsoasync`

```
#include <gskssl.h>
#include <qsoasync.h>
#include <gssapi.h>
```

[↑ Back to docs](setup-os400_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `recvfrom`

```
                             const struct sockaddr *dstaddr, int addrlen);
extern int Curl_os400_recvfrom(int sd, char *buffer, int buflen, int flags,...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `req_flags`

```
                                             gss_OID mech_type,
                                             gss_flags_t req_flags,
                  ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `ret_flags`

```
                                             gss_buffer_t output_token,
                                             gss_flags_t * ret_flags,
        ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `runtime`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Some`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `System`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `salen`

```
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
                              socklen_t salen,
                              char *nodename, ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `sendto`

```
extern int Curl_os400_bind(int sd, struct sockaddr *localaddr, int addrlen);
extern int Curl_os400_sendto(int sd, char *buffer, int buflen, int flags,...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `servname`

```
extern int Curl_getaddrinfo_a(const char *nodename,
                              const char *servname,
                              const struct add...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `servnamelen`

```
                              char *nodename, socklen_t nodenamelen,
                              char *servname, socklen_t servnamelen,
            ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `sockaddr`

```
/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `socket`

```

#include <sys/socket.h>
#include <netdb.h>
```

[↑ Back to docs](setup-os400_h_docs.md)

### `socklen_t`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `status_string`

```
                                           gss_msg_ctx_t * message_context,
                                           gss_buffer_t status_string);
#d...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `status_type`

```
                                           OM_uint32 status_value,
                                           int status_type, gss_OID mech_type,
    ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `status_value`

```
extern OM_uint32 Curl_gss_display_status_a(OM_uint32 * minor_status,
                                           OM_uint32 status_value,
              ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `stdio`

```

#include <stdio.h>      /* Be sure it is loaded. */
#undef puts
```

[↑ Back to docs](setup-os400_h_docs.md)

### `stdout`

```
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))

```

[↑ Back to docs](setup-os400_h_docs.md)

### `struct`

```
                              const char *servname,
                              const struct addrinfo *hints,
                              struct a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `support`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `sure`

```

#include <stdio.h>      /* Be sure it is loaded. */
#undef puts
```

[↑ Back to docs](setup-os400_h_docs.md)

### `sys`

```

#include <sys/socket.h>
#include <netdb.h>
```

[↑ Back to docs](setup-os400_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `target_name`

```
                                             gss_ctx_id_t * context_handle,
                                             gss_name_t target_name,
     ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `textual`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `time_rec`

```
                                             gss_flags_t * ret_flags,
                                             OM_uint32 * time_rec);
#define gss_...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `time_req`

```
                                             gss_flags_t req_flags,
                                             OM_uint32 time_req,
                 ...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `trailing`

```
/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
 */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `tty`

```

/* OS/400 has no idea of a tty! */
#define isatty(fd)      0
```

[↑ Back to docs](setup-os400_h_docs.md)

### `typedef`

```
/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;

```

[↑ Back to docs](setup-os400_h_docs.md)


## U

### `u_int32_t`

```

/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;
```

[↑ Back to docs](setup-os400_h_docs.md)

### `undef`

```
#include <stdio.h>      /* Be sure it is loaded. */
#undef puts
#define puts(s) (fputs((s), stdout) == EOF? EOF: putchar('\n'))
```

[↑ Back to docs](setup-os400_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](setup-os400_h_docs.md)

### `unsigned`

```
/* No OS/400 header file defines u_int32_t. */
typedef unsigned long   u_int32_t;

```

[↑ Back to docs](setup-os400_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `used`

```

/* Note socklen_t must be used as this is declared before curl_socklen_t */
extern int Curl_getnameinfo_a(const struct sockaddr *sa,
```

[↑ Back to docs](setup-os400_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `Workaround`

```

/* Workaround bug in IBM QADRT runtime library:
 * function puts() does not output the implicit trailing newline.
```

[↑ Back to docs](setup-os400_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-os400_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-os400_h_docs.md)

### `wrapped`

```

/* Some socket functions must be wrapped to process textual addresses
   like AF_UNIX. */
```

[↑ Back to docs](setup-os400_h_docs.md)

### `wrapper`

```

/* System API wrapper prototypes & definitions to support ASCII parameters. */

```

[↑ Back to docs](setup-os400_h_docs.md)

### `wrappers`

```

/* GSSAPI wrappers. */

```

[↑ Back to docs](setup-os400_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-os400_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-os400_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
