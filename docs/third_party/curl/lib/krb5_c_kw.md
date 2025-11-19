# Keywords Index: krb5.c

**Source:** `third_party/curl/lib/krb5.c`
**Total Keywords:** 500

---


## A

### `ACCT`

```
  if(iscmd) {
    if(!strncmp(from, "PASS ", 5) || !strncmp(from, "ACCT ", 5))
      prot_level = PROT_PRIVATE;
```

[↑ Back to docs](krb5_c_docs.md)

### `ADAT`

```

        cmd = aprintf("ADAT %s", p);
        if(cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `ADVISED`

```
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
 * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF...
```

[↑ Back to docs](krb5_c_docs.md)

### `AND`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `ANY`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `ARE`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `ARISING`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `AUTH`

```
{
  int ret = AUTH_OK;
  char *p;
```

[↑ Back to docs](krb5_c_docs.md)

### `AUTH_CONTINUE`

```
            failf(data, "base64-decoding: %s", curl_easy_strerror(result));
            ret = AUTH_CONTINUE;
            break;
```

[↑ Back to docs](krb5_c_docs.md)

### `AUTH_ERROR`

```
        failf(data, "Error importing service name %s@%s", service, host);
        return AUTH_ERROR;
      }
```

[↑ Back to docs](krb5_c_docs.md)

### `AUTH_OK`

```
{
  int ret = AUTH_OK;
  char *p;
```

[↑ Back to docs](krb5_c_docs.md)

### `All`

```
 * Copyright (C) Daniel Stenberg
 * All rights reserved.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `Authenticate`

```

  /* Authenticate */
  ret = mech->auth(conn->app_data, data, conn);
```

[↑ Back to docs](krb5_c_docs.md)

### `above`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `accept`

```
  chan.initiator_address.value = &conn->local_addr.sin_addr.s_addr;
  chan.acceptor_addrtype = GSS_C_AF_INET;
  chan.acceptor_address.length = l - 4;
```

[↑ Back to docs](krb5_c_docs.md)

### `acceptor_address`

```
  chan.acceptor_addrtype = GSS_C_AF_INET;
  chan.acceptor_address.length = l - 4;
  chan.acceptor_address.value = &remote_addr->sin_addr.s_addr;
```

[↑ Back to docs](krb5_c_docs.md)

### `acceptor_addrtype`

```
  chan.initiator_address.value = &conn->local_addr.sin_addr.s_addr;
  chan.acceptor_addrtype = GSS_C_AF_INET;
  chan.acceptor_address.length = l - 4;
```

[↑ Back to docs](krb5_c_docs.md)

### `after`

```
  if(!conn->sec_complete) {
    infof(data, "Trying to change the protection level after the"
                " completion of the data exchange.");
```

[↑ Back to docs](krb5_c_docs.md)

### `against`

```
    gss_display_name(&min, gssname, &output_buffer, NULL);
    infof(data, "Trying against %s", (char *)output_buffer.value);
    gssresp = GSS_C_NO_B...
```

[↑ Back to docs](krb5_c_docs.md)

### `alternative`

```
  DEBUGASSERT(0);
  /* Default to the most secure alternative. */
  return 'P';
```

[↑ Back to docs](krb5_c_docs.md)

### `and`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `app_data`

```
static int
krb5_init(void *app_data)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `append`

```
  memcpy(&s, cmd, write_len);
  strcpy(&s[write_len], "\r\n"); /* append a trailing CRLF */
  write_len += 2;
```

[↑ Back to docs](krb5_c_docs.md)

### `application_data`

```
  chan.acceptor_address.value = &remote_addr->sin_addr.s_addr;
  chan.application_data.length = 0;
  chan.application_data.value = NULL;
```

[↑ Back to docs](krb5_c_docs.md)

### `aprintf`

```

    stringp = aprintf("%s@%s", service, host);
    if(!stringp)
```

[↑ Back to docs](krb5_c_docs.md)

### `are`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)

### `args`

```
  ssize_t nread = 0;
  va_list args;
  char print_buffer[50];
```

[↑ Back to docs](krb5_c_docs.md)

### `arguments`

```

/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
```

[↑ Back to docs](krb5_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `atoi`

```
  if(buf[3] != '-')
    ret_code = atoi(buf);

```

[↑ Back to docs](krb5_c_docs.md)

### `auth`

```
static int
krb5_auth(void *app_data, struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `avoid`

```
    }
    /* We pass NULL as |output_name_type| to avoid a leak. */
    gss_display_name(&min, gssname, &output_buffer, NULL);
```

[↑ Back to docs](krb5_c_docs.md)


## B

### `BLOCKING`

```
    /* Set the requested protection level */
    /* BLOCKING */
    (void)sec_set_protection_level(data);
```

[↑ Back to docs](krb5_c_docs.md)

### `BSD`

```
 *
 * SPDX-License-Identifier: BSD-3-Clause
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `BUSINESS`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `BUT`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `Bail`

```

  /* Bail out if we try to set up the same level */
  if(conn->data_prot == level)
```

[↑ Back to docs](krb5_c_docs.md)

### `base64`

```
#include "cf-socket.h"
#include "curl_base64.h"
#include "ftp.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `base64_sz`

```
  struct gss_channel_bindings_struct chan;
  size_t base64_sz = 0;
  struct sockaddr_in *remote_addr =
```

[↑ Back to docs](krb5_c_docs.md)

### `based`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `binary`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `bit`

```
{
  int bytes, htonl_bytes; /* 32-bit integers for htonl */
  char *buffer = NULL;
```

[↑ Back to docs](krb5_c_docs.md)

### `bool`

```
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;

```

[↑ Back to docs](krb5_c_docs.md)

### `break`

```
    if(result)
      break;

```

[↑ Back to docs](krb5_c_docs.md)

### `buf`

```
static int
krb5_decode(void *app_data, void *buf, int len,
            int level UNUSED_PARAM,
```

[↑ Back to docs](krb5_c_docs.md)

### `buffer`

```
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;

```

[↑ Back to docs](krb5_c_docs.md)

### `buffer_read`

```
static size_t
buffer_read(struct krb5buffer *buf, void *data, size_t len)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `buffer_size`

```
{
  ssize_t tx = 0, len = conn->buffer_size;

```

[↑ Back to docs](krb5_c_docs.md)

### `but`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `bytes`

```
{
  size_t bytes_written;
#define SBUF_SIZE 1024
```

[↑ Back to docs](krb5_c_docs.md)

### `bytes_read`

```
{
  size_t bytes_read;
  size_t total_read = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `bytes_written`

```
{
  size_t bytes_written;
#define SBUF_SIZE 1024
```

[↑ Back to docs](krb5_c_docs.md)


## C

### `CAUSED`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `CONSEQUENTIAL`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `CONTRACT`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `CONTRIBUTORS`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `CRLF`

```
  memcpy(&s, cmd, write_len);
  strcpy(&s[write_len], "\r\n"); /* append a trailing CRLF */
  write_len += 2;
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_AGAIN`

```
    else {
      if(result == CURLE_AGAIN)
        continue;
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(!write_len || write_len > (sizeof(s) -3))
    return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
  if(ret < 0)
    return CURLE_COULDNT_CONNECT;

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_FAILED_INIT`

```
            mech->name);
      return CURLE_FAILED_INIT;
    }
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    }
    return CURLE_LOGIN_DENIED;
  }
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_OK`

```
  char *sptr = s;
  CURLcode result = CURLE_OK;
#ifdef HAVE_GSSAPI
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        else
          result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_RECV_ERROR`

```
  else
    return CURLE_RECV_ERROR;

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_TOO_LARGE`

```
    if(len > CURL_MAX_INPUT_LENGTH)
      return CURLE_TOO_LARGE;

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
        infof(data, "server does not support the security extensions");
        return CURLE_USE_SSL_FAILED;
      }
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLINFO_HEADER_IN`

```
    buf[decoded_len] = '\n';
    Curl_debug(data, CURLINFO_HEADER_IN, buf, decoded_len + 1);
  }
```

[↑ Back to docs](krb5_c_docs.md)

### `CURLINFO_HEADER_OUT`

```

    Curl_debug(data, CURLINFO_HEADER_OUT, sptr, bytes_written);

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLMIN`

```
    char buffer[1024];
    nread = CURLMIN(len, (int)sizeof(buffer));
    result = socket_read(data, sockindex, buffer, (size_t)nread);
```

[↑ Back to docs](krb5_c_docs.md)

### `CURL_DISABLE_FTP`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_FTP)

```

[↑ Back to docs](krb5_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
    len = (int)ntohl((uint32_t)len);
    if(len > CURL_MAX_INPUT_LENGTH)
      return CURLE_TOO_LARGE;
```

[↑ Back to docs](krb5_c_docs.md)

### `CURL_PRINTF`

```
static int ftp_send_command(struct Curl_easy *data, const char *message, ...)
  CURL_PRINTF(2, 3);

```

[↑ Back to docs](krb5_c_docs.md)

### `CURLcode`

```

static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `Clause`

```
 *
 * SPDX-License-Identifier: BSD-3-Clause
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `Convert`

```

/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
```

[↑ Back to docs](krb5_c_docs.md)

### `Copyright`

```
 *
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_GetFTPResponse`

```

      if(Curl_GetFTPResponse(data, &nread, NULL))
        return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_base64_decode`

```
        if(p) {
          result = Curl_base64_decode(p + 5,
                                      (unsigned char **)&_gssresp.value,
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_base64_encode`

```

        result = Curl_base64_encode((char *)output_buffer.value,
                                    output_buffer.length, &p, &base64_sz);
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_conn_recv`

```
  while(len > 0) {
    result = Curl_conn_recv(data, sockindex, to_p, len, &nread);
    if(nread > 0) {
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_conn_send`

```
  while(len > 0) {
    result = Curl_conn_send(data, sockindex, to_p, len, &written);
    if(!result && written > 0) {
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_debug`

```

    Curl_debug(data, CURLINFO_HEADER_OUT, sptr, bytes_written);

```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_addn`

```
      return result;
    result = Curl_dyn_addn(&buf->buf, buffer, nread);
    if(result)
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_free`

```
  Curl_safefree(conn->app_data);
  Curl_dyn_free(&conn->in_buffer.buf);
  conn->in_buffer.index = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_init`

```
    }
    Curl_dyn_init(&conn->in_buffer.buf, CURL_MAX_INPUT_LENGTH);
  }
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_len`

```
          struct pingpong *pp = &conn->proto.ftpc.pp;
          size_t len = Curl_dyn_len(&pp->recvbuf);
          p = Curl_dyn_ptr(&pp->recvbuf);
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_ptr`

```
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
        if(line[0] != '3')
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_reset`

```

    Curl_dyn_reset(&buf->buf);
  }
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_dyn_setlen`

```
    return CURLE_RECV_ERROR;
  Curl_dyn_setlen(&buf->buf, nread);
  buf->index = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_easy`

```

static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_gss_init_sec_context`

```
      ret = AUTH_OK;
      maj = Curl_gss_init_sec_context(data,
                                      &min,
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_krb5_client_mech`

```

static const struct Curl_sec_client_mech Curl_krb5_client_mech = {
  "GSSAPI",
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_krb5_mech_oid`

```
                                      gssname,
                                      &Curl_krb5_mech_oid,
                                      &chan,
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_recv`

```

/* Matches Curl_recv signature */
static ssize_t sec_recv(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_safefree`

```
    conn->mech->end(conn->app_data);
  Curl_safefree(conn->app_data);
  Curl_dyn_free(&conn->in_buffer.buf);
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_sec_client_mech`

```

static const struct Curl_sec_client_mech Curl_krb5_client_mech = {
  "GSSAPI",
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_sec_end`

```
void
Curl_sec_end(struct connectdata *conn)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_sec_login`

```
CURLcode
Curl_sec_login(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_sec_read_msg`

```

int Curl_sec_read_msg(struct Curl_easy *data, struct connectdata *conn,
                      char *buffer, enum protection_level level)
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_sec_request_prot`

```
int
Curl_sec_request_prot(struct connectdata *conn, const char *level)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_send`

```

/* Matches Curl_send signature */
static ssize_t sec_send(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](krb5_c_docs.md)

### `Curl_xfer_send`

```
#endif
    result = Curl_xfer_send(data, sptr, write_len, &bytes_written);
#ifdef HAVE_GSSAPI
```

[↑ Back to docs](krb5_c_docs.md)

### `can`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `cannot`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `care`

```
         we are releasing the memory from gss_display_name. The last item is
         taken care by a final gss_release_buffer. */
      gss_release_b...
```

[↑ Back to docs](krb5_c_docs.md)

### `case`

```
#include "warnless.h"
#include "strcase.h"
#include "strdup.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `cases`

```
  default:
    /* Those 2 cases should not be reached! */
    break;
```

[↑ Back to docs](krb5_c_docs.md)

### `cast`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `catch`

```
/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
static char level_to_char(int level)
```

[↑ Back to docs](krb5_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `chan`

```
  gss_ctx_id_t *context = app_data;
  struct gss_channel_bindings_struct chan;
  size_t base64_sz = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `change`

```
  if(!conn->sec_complete) {
    infof(data, "Trying to change the protection level after the"
                " completion of the data exchange.");
```

[↑ Back to docs](krb5_c_docs.md)

### `char`

```
static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `check`

```
static int
krb5_check_prot(void *app_data, int level)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `choose_mech`

```

static CURLcode choose_mech(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `clear`

```
} level_names[] = {
  { PROT_CLEAR, "clear" },
  { PROT_SAFE, "safe" },
```

[↑ Back to docs](krb5_c_docs.md)

### `cmd`

```
static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `cmd_buffer`

```
  char *buffer = NULL;
  char *cmd_buffer;
  size_t cmd_size = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `cmd_size`

```
  char *cmd_buffer;
  size_t cmd_size = 0;
  CURLcode error;
```

[↑ Back to docs](krb5_c_docs.md)

### `code`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `command`

```

/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
```

[↑ Back to docs](krb5_c_docs.md)

### `command_prot`

```
    else
      prot_level = conn->command_prot;
  }
```

[↑ Back to docs](krb5_c_docs.md)

### `completion`

```
    infof(data, "Trying to change the protection level after the"
                " completion of the data exchange.");
    return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `conditions`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)

### `confidential`

```
  { PROT_SAFE, "safe" },
  { PROT_CONFIDENTIAL, "confidential" },
  { PROT_PRIVATE, "private" }
```

[↑ Back to docs](krb5_c_docs.md)

### `conn`

```

static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `connectdata`

```

static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `const`

```
static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `context`

```
{
  gss_ctx_id_t *context = app_data;
  /* Make sure our context is initialized for krb5_end. */
```

[↑ Back to docs](krb5_c_docs.md)

### `continue`

```
      service = srv_host;
      continue;
    }
```

[↑ Back to docs](krb5_c_docs.md)

### `contributors`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)

### `copyright`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `creating`

```
      if(GSS_ERROR(maj)) {
        infof(data, "Error creating security context");
        ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_base64`

```
#include "cf-socket.h"
#include "curl_base64.h"
#include "ftp.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_easy_strerror`

```
        if(result) {
          infof(data, "base64-encoding: %s", curl_easy_strerror(result));
          ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_gssapi`

```
#include "ftp.h"
#include "curl_gssapi.h"
#include "sendf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_krb5`

```
#include "transfer.h"
#include "curl_krb5.h"
#include "warnless.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_c_docs.md)

### `curl_socket_t`

```
static void do_sec_send(struct Curl_easy *data, struct connectdata *conn,
                        curl_socket_t fd, const char *from, int length)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_socklen_t`

```
  ssize_t nread;
  curl_socklen_t l = sizeof(conn->local_addr);
  CURLcode result;
```

[↑ Back to docs](krb5_c_docs.md)

### `curl_strequal`

```
  for(i = 0; i < (int)sizeof(level_names)/(int)sizeof(level_names[0]); i++)
    if(curl_strequal(name, level_names[i].name))
      return level_names[...
```

[↑ Back to docs](krb5_c_docs.md)

### `curlx_sitouz`

```
  if(iscmd) {
    error = Curl_base64_encode(buffer, curlx_sitouz(bytes),
                               &cmd_buffer, &cmd_size);
```

[↑ Back to docs](krb5_c_docs.md)

### `curlx_sztosi`

```

    do_sec_send(data, conn, fd, buffer, curlx_sztosi(len));
    length -= len;
```

[↑ Back to docs](krb5_c_docs.md)

### `curlx_uztosi`

```
  memcpy(buf, dec.value, dec.length);
  len = curlx_uztosi(dec.length);
  gss_release_buffer(&min, &dec);
```

[↑ Back to docs](krb5_c_docs.md)


## D

### `DAMAGE`

```
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOO...
```

[↑ Back to docs](krb5_c_docs.md)

### `DAMAGES`

```
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOO...
```

[↑ Back to docs](krb5_c_docs.md)

### `DATA`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `DEBUGASSERT`

```

  DEBUGASSERT(cmd);

```

[↑ Back to docs](krb5_c_docs.md)

### `DIRECT`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `DISCLAIMED`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LI...
```

[↑ Back to docs](krb5_c_docs.md)

### `Daniel`

```
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Daniel Stenberg
 * All rights reserved.
```

[↑ Back to docs](krb5_c_docs.md)

### `Default`

```
  DEBUGASSERT(0);
  /* Default to the most secure alternative. */
  return 'P';
```

[↑ Back to docs](krb5_c_docs.md)

### `data`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `data_prot`

```
#ifdef HAVE_GSSAPI
  unsigned char data_sec = conn->data_prot;
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `data_sec`

```
#ifdef HAVE_GSSAPI
  unsigned char data_sec = conn->data_prot;
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `dec`

```
static int
krb5_decode(void *app_data, void *buf, int len,
            int level UNUSED_PARAM,
```

[↑ Back to docs](krb5_c_docs.md)

### `decode`

```
static int
krb5_decode(void *app_data, void *buf, int len,
            int level UNUSED_PARAM,
```

[↑ Back to docs](krb5_c_docs.md)

### `decoded_len`

```
{
  /* decoded_len should be size_t or ssize_t but conn->mech->decode returns an
     int */
```

[↑ Back to docs](krb5_c_docs.md)

### `decoded_sz`

```
  int ret_code = 0;
  size_t decoded_sz = 0;
  CURLcode error;
```

[↑ Back to docs](krb5_c_docs.md)

### `decodes`

```
  } while(len);
  /* this decodes the dynbuf *in place* */
  nread = conn->mech->decode(conn->app_data,
```

[↑ Back to docs](krb5_c_docs.md)

### `decoding`

```
          if(result) {
            failf(data, "base64-decoding: %s", curl_easy_strerror(result));
            ret = AUTH_CONTINUE;
```

[↑ Back to docs](krb5_c_docs.md)

### `default`

```
  case PROT_CMD:
  default:
    /* Those 2 cases should not be reached! */
```

[↑ Back to docs](krb5_c_docs.md)

### `define`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_FTP)

```

[↑ Back to docs](krb5_c_docs.md)

### `defined`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_FTP)

```

[↑ Back to docs](krb5_c_docs.md)

### `derived`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `did`

```
          if((len < 4) || (p[0] != '2' && p[0] != '3')) {
            infof(data, "Server did not accept auth data");
            ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `disclaimer`

```
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `distribution`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `do_sec_send`

```
   and negotiating with the server. |from| can be NULL. */
static void do_sec_send(struct Curl_easy *data, struct connectdata *conn,
                 ...
```

[↑ Back to docs](krb5_c_docs.md)

### `documentation`

```
 *    notice, this list of conditions and the following disclaimer in the
 *    documentation and/or other materials provided with the distribution.
 ...
```

[↑ Back to docs](krb5_c_docs.md)

### `does`

```

  /* malloc a new buffer, in case gss_release_buffer does not work as
     expected */
```

[↑ Back to docs](krb5_c_docs.md)

### `dumped`

```
    if(ret != AUTH_OK) {
      /* Mechanism has dumped the error to stderr, do not error here. */
      return CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](krb5_c_docs.md)

### `dynbuf`

```
  } while(len);
  /* this decodes the dynbuf *in place* */
  nread = conn->mech->decode(conn->app_data,
```

[↑ Back to docs](krb5_c_docs.md)


## E

### `ENC`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `EVEN`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LI...
```

[↑ Back to docs](krb5_c_docs.md)

### `EVENT`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LI...
```

[↑ Back to docs](krb5_c_docs.md)

### `EXEMPLARY`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `EXPRESS`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `Error`

```
      if(service == srv_host) {
        failf(data, "Error importing service name %s@%s", service, host);
        return AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `each`

```
    do {
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. Th...
```

[↑ Back to docs](krb5_c_docs.md)

### `else`

```
    }
    else
      break;
```

[↑ Back to docs](krb5_c_docs.md)

### `enc`

```
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;

```

[↑ Back to docs](krb5_c_docs.md)

### `encode`

```
static int
krb5_encode(void *app_data, const void *from, int length, int level, void **to)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `encoding`

```
        if(result) {
          infof(data, "base64-encoding: %s", curl_easy_strerror(result));
          ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `end`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `endif`

```
#include <netdb.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](krb5_c_docs.md)

### `endorse`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `enum`

```
  CURLcode error;
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;
```

[↑ Back to docs](krb5_c_docs.md)

### `eof_flag`

```

  if(conn->in_buffer.eof_flag) {
    conn->in_buffer.eof_flag = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `err`

```
                 (struct sockaddr *)&conn->local_addr, &l) < 0)
    perror("getsockname()");

```

[↑ Back to docs](krb5_c_docs.md)

### `error`

```
                 (struct sockaddr *)&conn->local_addr, &l) < 0)
    perror("getsockname()");

```

[↑ Back to docs](krb5_c_docs.md)

### `exchange`

```
    infof(data, "Trying to change the protection level after the"
                " completion of the data exchange.");
    return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `execute`

```

  /* this loop will execute twice (once for service, once for host) */
  for(;;) {
```

[↑ Back to docs](krb5_c_docs.md)

### `expected`

```
  /* malloc a new buffer, in case gss_release_buffer does not work as
     expected */
  *to = malloc(enc.length);
```

[↑ Back to docs](krb5_c_docs.md)

### `extensions`

```
      if(ret/100 == 5) {
        infof(data, "server does not support the security extensions");
        return CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](krb5_c_docs.md)


## F

### `FALSE`

```
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;

```

[↑ Back to docs](krb5_c_docs.md)

### `FIRSTSOCKET`

```

  if(getsockname(conn->sock[FIRSTSOCKET],
                 (struct sockaddr *)&conn->local_addr, &l) < 0)
```

[↑ Back to docs](krb5_c_docs.md)

### `FITNESS`

```
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](krb5_c_docs.md)

### `FOR`

```
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](krb5_c_docs.md)

### `FTP`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `Failed`

```
    if(code/100 != 2) {
      failf(data, "Failed to set the protection's buffer size.");
      return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `failf`

```
      if(service == srv_host) {
        failf(data, "Error importing service name %s@%s", service, host);
        return AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `fails`

```
    if(pbsz) {
      /* stick to default value if the check fails */
      if(ISDIGIT(pbsz[5]))
```

[↑ Back to docs](krb5_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `final`

```
         we are releasing the memory from gss_display_name. The last item is
         taken care by a final gss_release_buffer. */
      gss_release_b...
```

[↑ Back to docs](krb5_c_docs.md)

### `first`

```
    do {
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. Th...
```

[↑ Back to docs](krb5_c_docs.md)

### `following`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)

### `for`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `form`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `forms`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `free`

```
                          &gssname);
    free(stringp);
    if(maj != GSS_S_COMPLETE) {
```

[↑ Back to docs](krb5_c_docs.md)

### `from`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `ftp`

```
#include "curl_base64.h"
#include "ftp.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `ftp_code`

```
/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
s...
```

[↑ Back to docs](krb5_c_docs.md)

### `ftp_send_command`

```
   function returns the ftp_code. If an error occurs, -1 is returned. */
static int ftp_send_command(struct Curl_easy *data, const char *message, ...)...
```

[↑ Back to docs](krb5_c_docs.md)

### `ftpc`

```
      else {
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
```

[↑ Back to docs](krb5_c_docs.md)

### `ftpsend`

```

static CURLcode ftpsend(struct Curl_easy *data, struct connectdata *conn,
                        const char *cmd)
```

[↑ Back to docs](krb5_c_docs.md)

### `function`

```
/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
s...
```

[↑ Back to docs](krb5_c_docs.md)


## G

### `GOODS`

```
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOO...
```

[↑ Back to docs](krb5_c_docs.md)

### `GSSAPI`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_C_AF_INET`

```

  chan.initiator_addrtype = GSS_C_AF_INET;
  chan.initiator_address.length = l - 4;
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_C_NO_BUFFER`

```
    infof(data, "Trying against %s", (char *)output_buffer.value);
    gssresp = GSS_C_NO_BUFFER;
    *context = GSS_C_NO_CONTEXT;
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_C_NO_CONTEXT`

```
  /* Make sure our context is initialized for krb5_end. */
  *context = GSS_C_NO_CONTEXT;
  return 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```
    input_buffer.length = strlen(stringp);
    maj = gss_import_name(&min, &input_buffer, GSS_C_NT_HOSTBASED_SERVICE,
                          &gssna...
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_C_QOP_DEFAULT`

```
                 level == PROT_PRIVATE,
                 GSS_C_QOP_DEFAULT,
                 &dec, &state, &enc);
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_ERROR`

```

      if(GSS_ERROR(maj)) {
        infof(data, "Error creating security context");
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_S_COMPLETE`

```
  maj = gss_unwrap(&min, *context, &enc, &dec, NULL, NULL);
  if(maj != GSS_S_COMPLETE)
    return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `GSS_S_CONTINUE_NEEDED`

```
      }
    } while(maj == GSS_S_CONTINUE_NEEDED);

```

[↑ Back to docs](krb5_c_docs.md)

### `getsockname`

```

  if(getsockname(conn->sock[FIRSTSOCKET],
                 (struct sockaddr *)&conn->local_addr, &l) < 0)
```

[↑ Back to docs](krb5_c_docs.md)

### `gnu`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `gss`

```
#include "ftp.h"
#include "curl_gssapi.h"
#include "sendf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_buffer_desc`

```
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;

```

[↑ Back to docs](krb5_c_docs.md)

### `gss_channel_bindings_struct`

```
  gss_ctx_id_t *context = app_data;
  struct gss_channel_bindings_struct chan;
  size_t base64_sz = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_ctx_id_t`

```
{
  gss_ctx_id_t *context = app_data;
  /* Make sure our context is initialized for krb5_end. */
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_delete_sec_context`

```
    if(*context != GSS_C_NO_CONTEXT) {
      OM_uint32 maj = gss_delete_sec_context(&min, context, GSS_C_NO_BUFFER);
      (void)maj;
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_display_name`

```
    /* We pass NULL as |output_name_type| to avoid a leak. */
    gss_display_name(&min, gssname, &output_buffer, NULL);
    infof(data, "Trying again...
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_import_name`

```
    input_buffer.length = strlen(stringp);
    maj = gss_import_name(&min, &input_buffer, GSS_C_NT_HOSTBASED_SERVICE,
                          &gssna...
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_name_t`

```
  OM_uint32 maj, min;
  gss_name_t gssname;
  gss_ctx_id_t *context = app_data;
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_release_buffer`

```
  len = curlx_uztosi(dec.length);
  gss_release_buffer(&min, &dec);

```

[↑ Back to docs](krb5_c_docs.md)

### `gss_release_name`

```
    if(maj != GSS_S_COMPLETE) {
      gss_release_name(&min, &gssname);
      if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_unwrap`

```
  enc.length = len;
  maj = gss_unwrap(&min, *context, &enc, &dec, NULL, NULL);
  if(maj != GSS_S_COMPLETE)
```

[↑ Back to docs](krb5_c_docs.md)

### `gss_wrap`

```
  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
   */
```

[↑ Back to docs](krb5_c_docs.md)

### `gssname`

```
  OM_uint32 maj, min;
  gss_name_t gssname;
  gss_ctx_id_t *context = app_data;
```

[↑ Back to docs](krb5_c_docs.md)

### `gssresp`

```
  const char *srv_host = "host";
  gss_buffer_desc input_buffer, output_buffer, _gssresp, *gssresp;
  OM_uint32 maj, min;
```

[↑ Back to docs](krb5_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](krb5_c_docs.md)

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_FTP)

```

[↑ Back to docs](krb5_c_docs.md)

### `HAVE_NETDB_H`

```

#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](krb5_c_docs.md)

### `HOWEVER`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `Handle`

```

  /* Handle clear text response. */
  if(conn->sec_complete == 0 || conn->data_prot == PROT_CLEAR) {
```

[↑ Back to docs](krb5_c_docs.md)

### `has`

```
    if(ret != AUTH_OK) {
      /* Mechanism has dumped the error to stderr, do not error here. */
      return CURLE_USE_SSL_FAILED;
```

[↑ Back to docs](krb5_c_docs.md)

### `heimdal`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `help`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `here`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `host`

```
  char *p;
  const char *host = conn->host.name;
  ssize_t nread;
```

[↑ Back to docs](krb5_c_docs.md)

### `htonl`

```
{
  int bytes, htonl_bytes; /* 32-bit integers for htonl */
  char *buffer = NULL;
```

[↑ Back to docs](krb5_c_docs.md)

### `htonl_bytes`

```
{
  int bytes, htonl_bytes; /* 32-bit integers for htonl */
  char *buffer = NULL;
```

[↑ Back to docs](krb5_c_docs.md)


## I

### `IMPLIED`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `INCIDENTAL`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `INCLUDING`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `INDIRECT`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `INSTITUTE`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `INTERRUPTION`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `INT_MAX`

```

  if(decoded_sz > (size_t)INT_MAX) {
    free(buf);
```

[↑ Back to docs](krb5_c_docs.md)

### `ISDIGIT`

```
      /* stick to default value if the check fails */
      if(ISDIGIT(pbsz[5]))
        buffer_size = (unsigned int)atoi(&pbsz[5]);
```

[↑ Back to docs](krb5_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: BSD-3-Clause
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `Institute`

```
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Dani...
```

[↑ Back to docs](krb5_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](krb5_c_docs.md)

### `importing`

```
      if(service == srv_host) {
        failf(data, "Error importing service name %s@%s", service, host);
        return AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `in_buffer`

```

  if(conn->in_buffer.eof_flag) {
    conn->in_buffer.eof_flag = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_c_docs.md)

### `index`

```
static CURLcode
socket_read(struct Curl_easy *data, int sockindex, void *to, size_t len)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `inet`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `infof`

```
    gss_display_name(&min, gssname, &output_buffer, NULL);
    infof(data, "Trying against %s", (char *)output_buffer.value);
    gssresp = GSS_C_NO_B...
```

[↑ Back to docs](krb5_c_docs.md)

### `init`

```
static int
krb5_init(void *app_data)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `initialization`

```
    if(ret) {
      infof(data, "Failed initialization for %s. Skipping it.",
            mech->name);
```

[↑ Back to docs](krb5_c_docs.md)

### `initialized`

```
  gss_ctx_id_t *context = app_data;
  /* Make sure our context is initialized for krb5_end. */
  *context = GSS_C_NO_CONTEXT;
```

[↑ Back to docs](krb5_c_docs.md)

### `initiator_address`

```
  chan.initiator_addrtype = GSS_C_AF_INET;
  chan.initiator_address.length = l - 4;
  chan.initiator_address.value = &conn->local_addr.sin_addr.s_addr...
```

[↑ Back to docs](krb5_c_docs.md)

### `initiator_addrtype`

```

  chan.initiator_addrtype = GSS_C_AF_INET;
  chan.initiator_address.length = l - 4;
```

[↑ Back to docs](krb5_c_docs.md)

### `input`

```
  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
   */
```

[↑ Back to docs](krb5_c_docs.md)

### `input_buffer`

```
  const char *srv_host = "host";
  gss_buffer_desc input_buffer, output_buffer, _gssresp, *gssresp;
  OM_uint32 maj, min;
```

[↑ Back to docs](krb5_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `integers`

```
{
  int bytes, htonl_bytes; /* 32-bit integers for htonl */
  char *buffer = NULL;
```

[↑ Back to docs](krb5_c_docs.md)

### `iscmd`

```
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;

```

[↑ Back to docs](krb5_c_docs.md)

### `item`

```
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. The last it...
```

[↑ Back to docs](krb5_c_docs.md)

### `iteration`

```
    do {
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. Th...
```

[↑ Back to docs](krb5_c_docs.md)

### `its`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)


## K

### `Kungliga`

```
 *
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
```

[↑ Back to docs](krb5_c_docs.md)

### `krb4`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_auth`

```
static int
krb5_auth(void *app_data, struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_check_prot`

```
static int
krb5_check_prot(void *app_data, int level)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_decode`

```
static int
krb5_decode(void *app_data, void *buf, int len,
            int level UNUSED_PARAM,
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_encode`

```
static int
krb5_encode(void *app_data, const void *from, int length, int level, void **to)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_end`

```
  gss_ctx_id_t *context = app_data;
  /* Make sure our context is initialized for krb5_end. */
  *context = GSS_C_NO_CONTEXT;
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5_init`

```
static int
krb5_init(void *app_data)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `krb5buffer`

```
static CURLcode read_data(struct Curl_easy *data, int sockindex,
                          struct krb5buffer *buf)
{
```

[↑ Back to docs](krb5_c_docs.md)


## L

### `LIABILITY`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `LIABLE`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LI...
```

[↑ Back to docs](krb5_c_docs.md)

### `LIMITED`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `LOSS`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: BSD-3-Clause
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `leak`

```
    }
    /* We pass NULL as |output_name_type| to avoid a leak. */
    gss_display_name(&min, gssname, &output_buffer, NULL);
```

[↑ Back to docs](krb5_c_docs.md)

### `leaking`

```
    do {
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. Th...
```

[↑ Back to docs](krb5_c_docs.md)

### `len`

```
  char s[SBUF_SIZE];
  size_t write_len;
  char *sptr = s;
```

[↑ Back to docs](krb5_c_docs.md)

### `length`

```
  enc.value = buf;
  enc.length = len;
  maj = gss_unwrap(&min, *context, &enc, &dec, NULL, NULL);
```

[↑ Back to docs](krb5_c_docs.md)

### `level`

```
static int
krb5_check_prot(void *app_data, int level)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `level_names`

```
  const char *name;
} level_names[] = {
  { PROT_CLEAR, "clear" },
```

[↑ Back to docs](krb5_c_docs.md)

### `level_to_char`

```
   We take an int to catch programming mistakes. */
static char level_to_char(int level)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `libraries`

```
  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
   */
```

[↑ Back to docs](krb5_c_docs.md)

### `line`

```
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
        if(line[0] != '3')
```

[↑ Back to docs](krb5_c_docs.md)

### `list`

```
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `local_addr`

```
  ssize_t nread;
  curl_socklen_t l = sizeof(conn->local_addr);
  CURLcode result;
```

[↑ Back to docs](krb5_c_docs.md)

### `loop`

```

  /* this loop will execute twice (once for service, once for host) */
  for(;;) {
```

[↑ Back to docs](krb5_c_docs.md)

### `loosely`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)


## M

### `MERCHANTABILITY`

```
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](krb5_c_docs.md)

### `MIC`

```
      static const char *enc = "ENC ";
      static const char *mic = "MIC ";
      if(prot_level == PROT_PRIVATE)
```

[↑ Back to docs](krb5_c_docs.md)

### `Make`

```
  gss_ctx_id_t *context = app_data;
  /* Make sure our context is initialized for krb5_end. */
  *context = GSS_C_NO_CONTEXT;
```

[↑ Back to docs](krb5_c_docs.md)

### `Matches`

```

/* Matches Curl_recv signature */
static ssize_t sec_recv(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](krb5_c_docs.md)

### `Mechanism`

```
    case 504:
      infof(data, "Mechanism %s is not supported by the server (server "
            "returned ftp code: 504).", mech->name);
```

[↑ Back to docs](krb5_c_docs.md)

### `maj`

```
  gss_ctx_id_t *context = app_data;
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;
```

[↑ Back to docs](krb5_c_docs.md)

### `make`

```

        _gssresp.value = NULL; /* make sure it is initialized */
        p += 4; /* over '789 ' */
```

[↑ Back to docs](krb5_c_docs.md)

### `malloc`

```

  /* malloc a new buffer, in case gss_release_buffer does not work as
     expected */
```

[↑ Back to docs](krb5_c_docs.md)

### `materials`

```
 *    notice, this list of conditions and the following disclaimer in the
 *    documentation and/or other materials provided with the distribution.
 ...
```

[↑ Back to docs](krb5_c_docs.md)

### `may`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `mech`

```
                                      gssname,
                                      &Curl_krb5_mech_oid,
                                      &chan,
```

[↑ Back to docs](krb5_c_docs.md)

### `mechanism`

```

  infof(data, "Trying mechanism %s...", mech->name);
  ret = ftp_send_command(data, "AUTH %s", mech->name);
```

[↑ Back to docs](krb5_c_docs.md)

### `memcpy`

```

  memcpy(&s, cmd, write_len);
  strcpy(&s[write_len], "\r\n"); /* append a trailing CRLF */
```

[↑ Back to docs](krb5_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](krb5_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `message`

```

/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
```

[↑ Back to docs](krb5_c_docs.md)

### `met`

```
 * modification, are permitted provided that the following conditions
 * are met:
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `mic`

```
      static const char *enc = "ENC ";
      static const char *mic = "MIC ";
      if(prot_level == PROT_PRIVATE)
```

[↑ Back to docs](krb5_c_docs.md)

### `min`

```
  gss_ctx_id_t *context = app_data;
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;
```

[↑ Back to docs](krb5_c_docs.md)

### `mistakes`

```
/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
static char level_to_char(int level)
```

[↑ Back to docs](krb5_c_docs.md)

### `modification`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)

### `modify`

```
  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
   */
```

[↑ Back to docs](krb5_c_docs.md)

### `most`

```
  DEBUGASSERT(0);
  /* Default to the most secure alternative. */
  return 'P';
```

[↑ Back to docs](krb5_c_docs.md)

### `must`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `mvsnprintf`

```
  va_start(args, message);
  mvsnprintf(print_buffer, sizeof(print_buffer), message, args);
  va_end(args);
```

[↑ Back to docs](krb5_c_docs.md)


## N

### `NEGLIGENCE`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `NOT`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `NOTE`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `NULL`

```
  enc.length = len;
  maj = gss_unwrap(&min, *context, &enc, &dec, NULL, NULL);
  if(maj != GSS_S_COMPLETE)
```

[↑ Back to docs](krb5_c_docs.md)

### `Neither`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)

### `Now`

```

  /* Now try to negotiate the protection level. */
  code = ftp_send_command(data, "PROT %c", level_to_char(level));
```

[↑ Back to docs](krb5_c_docs.md)

### `name`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)

### `name_to_level`

```

static unsigned char name_to_level(const char *name)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `names`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)

### `negotiate`

```

  /* Now try to negotiate the protection level. */
  code = ftp_send_command(data, "PROT %c", level_to_char(level));
```

[↑ Back to docs](krb5_c_docs.md)

### `negotiating`

```
/* Send |length| bytes from |from| to the |fd| socket taking care of encoding
   and negotiating with the server. |from| can be NULL. */
static void d...
```

[↑ Back to docs](krb5_c_docs.md)

### `neither`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `new`

```

  /* malloc a new buffer, in case gss_release_buffer does not work as
     expected */
```

[↑ Back to docs](krb5_c_docs.md)

### `nor`

```
 *
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this softwa...
```

[↑ Back to docs](krb5_c_docs.md)

### `not`

```
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `notice`

```
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `nread`

```
  const char *host = conn->host.name;
  ssize_t nread;
  curl_socklen_t l = sizeof(conn->local_addr);
```

[↑ Back to docs](krb5_c_docs.md)

### `ntohl`

```
  if(len) {
    len = (int)ntohl((uint32_t)len);
    if(len > CURL_MAX_INPUT_LENGTH)
```

[↑ Back to docs](krb5_c_docs.md)


## O

### `OM_uint32`

```
  gss_ctx_id_t *context = app_data;
  OM_uint32 maj, min;
  gss_buffer_desc enc, dec;
```

[↑ Back to docs](krb5_c_docs.md)

### `OTHERWISE`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `OUT`

```
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
 * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF...
```

[↑ Back to docs](krb5_c_docs.md)

### `occurred`

```
/* Read |len| from the socket |fd| and store it in |to|. Return a CURLcode
   saying whether an error occurred or CURLE_OK if |len| was read. */
stati...
```

[↑ Back to docs](krb5_c_docs.md)

### `occurs`

```
/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
s...
```

[↑ Back to docs](krb5_c_docs.md)

### `old`

```
/* GSSAPI/krb5 support for FTP - loosely based on old krb4.c
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `once`

```

  /* this loop will execute twice (once for service, once for host) */
  for(;;) {
```

[↑ Back to docs](krb5_c_docs.md)

### `optional`

```

/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
```

[↑ Back to docs](krb5_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `other`

```
 *    notice, this list of conditions and the following disclaimer in the
 *    documentation and/or other materials provided with the distribution.
 ...
```

[↑ Back to docs](krb5_c_docs.md)

### `our`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `out`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `output_buffer`

```
  const char *srv_host = "host";
  gss_buffer_desc input_buffer, output_buffer, _gssresp, *gssresp;
  OM_uint32 maj, min;
```

[↑ Back to docs](krb5_c_docs.md)

### `output_name_type`

```
    }
    /* We pass NULL as |output_name_type| to avoid a leak. */
    gss_display_name(&min, gssname, &output_buffer, NULL);
```

[↑ Back to docs](krb5_c_docs.md)

### `over`

```
        _gssresp.value = NULL; /* make sure it is initialized */
        p += 4; /* over '789 ' */
        p = strstr(p, "ADAT=");
```

[↑ Back to docs](krb5_c_docs.md)


## P

### `PARTICULAR`

```
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](krb5_c_docs.md)

### `PASS`

```
  if(iscmd) {
    if(!strncmp(from, "PASS ", 5) || !strncmp(from, "ACCT ", 5))
      prot_level = PROT_PRIVATE;
```

[↑ Back to docs](krb5_c_docs.md)

### `PBSZ`

```

    code = ftp_send_command(data, "PBSZ %u", buffer_size);
    if(code < 0)
```

[↑ Back to docs](krb5_c_docs.md)

### `POSSIBILITY`

```
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
 * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF...
```

[↑ Back to docs](krb5_c_docs.md)

### `PROCUREMENT`

```
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOO...
```

[↑ Back to docs](krb5_c_docs.md)

### `PROFITS`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT`

```
#ifdef HAVE_GSSAPI
    conn->data_prot = PROT_CMD;
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_CLEAR`

```
} level_names[] = {
  { PROT_CLEAR, "clear" },
  { PROT_SAFE, "safe" },
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_CMD`

```
#ifdef HAVE_GSSAPI
    conn->data_prot = PROT_CMD;
#endif
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_CONFIDENTIAL`

```
  (void)app_data; /* unused */
  if(level == PROT_CONFIDENTIAL)
    return -1;
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_LAST`

```
#ifdef HAVE_GSSAPI
    DEBUGASSERT(data_sec > PROT_NONE && data_sec < PROT_LAST);
    conn->data_prot = data_sec;
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_NONE`

```
#ifdef HAVE_GSSAPI
    DEBUGASSERT(data_sec > PROT_NONE && data_sec < PROT_LAST);
    conn->data_prot = data_sec;
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_PRIVATE`

```
  maj = gss_wrap(&min, *context,
                 level == PROT_PRIVATE,
                 GSS_C_QOP_DEFAULT,
```

[↑ Back to docs](krb5_c_docs.md)

### `PROT_SAFE`

```
  { PROT_CLEAR, "clear" },
  { PROT_SAFE, "safe" },
  { PROT_CONFIDENTIAL, "confidential" },
```

[↑ Back to docs](krb5_c_docs.md)

### `PROVIDED`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `PURPOSE`

```
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](krb5_c_docs.md)

### `pass`

```
    }
    /* We pass NULL as |output_name_type| to avoid a leak. */
    gss_display_name(&min, gssname, &output_buffer, NULL);
```

[↑ Back to docs](krb5_c_docs.md)

### `pbsz`

```
  if(level) {
    char *pbsz;
    unsigned int buffer_size = 1 << 20; /* 1048576 */
```

[↑ Back to docs](krb5_c_docs.md)

### `permission`

```
 *    may be used to endorse or promote products derived from this software
 *    without specific prior written permission.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `permitted`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)

### `perror`

```
                 (struct sockaddr *)&conn->local_addr, &l) < 0)
    perror("getsockname()");

```

[↑ Back to docs](krb5_c_docs.md)

### `pingpong`

```
      else {
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
```

[↑ Back to docs](krb5_c_docs.md)

### `place`

```
  } while(len);
  /* this decodes the dynbuf *in place* */
  nread = conn->mech->decode(conn->app_data,
```

[↑ Back to docs](krb5_c_docs.md)

### `print_buffer`

```
  va_list args;
  char print_buffer[50];

```

[↑ Back to docs](krb5_c_docs.md)

### `prior`

```
 *    may be used to endorse or promote products derived from this software
 *    without specific prior written permission.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `private`

```
  { PROT_CONFIDENTIAL, "confidential" },
  { PROT_PRIVATE, "private" }
};
```

[↑ Back to docs](krb5_c_docs.md)

### `products`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `programming`

```
/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
static char level_to_char(int level)
```

[↑ Back to docs](krb5_c_docs.md)

### `promote`

```
 * 3. Neither the name of the Institute nor the names of its contributors
 *    may be used to endorse or promote products derived from this software
...
```

[↑ Back to docs](krb5_c_docs.md)

### `prot_level`

```
  CURLcode error;
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;
```

[↑ Back to docs](krb5_c_docs.md)

### `protection`

```
  CURLcode error;
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;
```

[↑ Back to docs](krb5_c_docs.md)

### `protection_level`

```
  CURLcode error;
  enum protection_level prot_level = conn->data_prot;
  bool iscmd = (prot_level == PROT_CMD)?TRUE:FALSE;
```

[↑ Back to docs](krb5_c_docs.md)

### `proto`

```
      else {
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
```

[↑ Back to docs](krb5_c_docs.md)

### `protocol`

```

/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
```

[↑ Back to docs](krb5_c_docs.md)

### `provided`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
 * are met...
```

[↑ Back to docs](krb5_c_docs.md)


## R

### `Read`

```

/* Read |len| from the socket |fd| and store it in |to|. Return a CURLcode
   saying whether an error occurred or CURLE_OK if |len| was read. */
```

[↑ Back to docs](krb5_c_docs.md)

### `Redistribution`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions
```

[↑ Back to docs](krb5_c_docs.md)

### `Redistributions`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `Release`

```
    do {
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. Th...
```

[↑ Back to docs](krb5_c_docs.md)

### `Return`

```

/* Read |len| from the socket |fd| and store it in |to|. Return a CURLcode
   saying whether an error occurred or CURLE_OK if |len| was read. */
```

[↑ Back to docs](krb5_c_docs.md)

### `Royal`

```
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Dani...
```

[↑ Back to docs](krb5_c_docs.md)

### `reached`

```
  default:
    /* Those 2 cases should not be reached! */
    break;
```

[↑ Back to docs](krb5_c_docs.md)

### `read`

```
  const char *host = conn->host.name;
  ssize_t nread;
  curl_socklen_t l = sizeof(conn->local_addr);
```

[↑ Back to docs](krb5_c_docs.md)

### `read_data`

```

static CURLcode read_data(struct Curl_easy *data, int sockindex,
                          struct krb5buffer *buf)
```

[↑ Back to docs](krb5_c_docs.md)

### `realloc`

```

  tmp_allocation = realloc(conn->app_data, mech->size);
  if(!tmp_allocation) {
```

[↑ Back to docs](krb5_c_docs.md)

### `really`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `recv`

```
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
        if(line[0] != '3')
```

[↑ Back to docs](krb5_c_docs.md)

### `recvbuf`

```
        struct pingpong *pp = &conn->proto.ftpc.pp;
        char *line = Curl_dyn_ptr(&pp->recvbuf);
        if(line[0] != '3')
```

[↑ Back to docs](krb5_c_docs.md)

### `rejected`

```
    case 534:
      infof(data, "Mechanism %s was rejected by the server (server returned "
            "ftp code: 534).", mech->name);
```

[↑ Back to docs](krb5_c_docs.md)

### `releasing`

```
      /* Release the buffer at each iteration to avoid leaking: the first time
         we are releasing the memory from gss_display_name. The last it...
```

[↑ Back to docs](krb5_c_docs.md)

### `remote_addr`

```
  size_t base64_sz = 0;
  struct sockaddr_in *remote_addr =
    (struct sockaddr_in *)(void *)&conn->remote_addr->sa_addr;
```

[↑ Back to docs](krb5_c_docs.md)

### `repeated`

```
  for(;;) {
    /* this really should not be repeated here, but cannot help it */
    if(service == srv_host) {
```

[↑ Back to docs](krb5_c_docs.md)

### `representation`

```

/* Convert a protocol |level| to its char representation.
   We take an int to catch programming mistakes. */
```

[↑ Back to docs](krb5_c_docs.md)

### `reproduce`

```
 *
 * 2. Redistributions in binary form must reproduce the above copyright
 *    notice, this list of conditions and the following disclaimer in the
```

[↑ Back to docs](krb5_c_docs.md)

### `request_data_prot`

```
  struct connectdata *conn = data->conn;
  unsigned char level = conn->request_data_prot;

```

[↑ Back to docs](krb5_c_docs.md)

### `requested`

```
    conn->command_prot = PROT_SAFE;
    /* Set the requested protection level */
    /* BLOCKING */
```

[↑ Back to docs](krb5_c_docs.md)

### `reserved`

```
 * Copyright (C) Daniel Stenberg
 * All rights reserved.
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `response`

```

  /* Handle clear text response. */
  if(conn->sec_complete == 0 || conn->data_prot == PROT_CLEAR) {
```

[↑ Back to docs](krb5_c_docs.md)

### `result`

```
  char *sptr = s;
  CURLcode result = CURLE_OK;
#ifdef HAVE_GSSAPI
```

[↑ Back to docs](krb5_c_docs.md)

### `ret`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `ret_code`

```
  char *buf;
  int ret_code = 0;
  size_t decoded_sz = 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `retain`

```
 *
 * 1. Redistributions of source code must retain the above copyright
 *    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](krb5_c_docs.md)

### `return`

```
  if(!write_len || write_len > (sizeof(s) -3))
    return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](krb5_c_docs.md)

### `returned`

```
/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
s...
```

[↑ Back to docs](krb5_c_docs.md)

### `returns`

```
/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
s...
```

[↑ Back to docs](krb5_c_docs.md)

### `rights`

```
 * Copyright (C) Daniel Stenberg
 * All rights reserved.
 *
```

[↑ Back to docs](krb5_c_docs.md)


## S

### `SBUF_SIZE`

```
  size_t bytes_written;
#define SBUF_SIZE 1024
  char s[SBUF_SIZE];
```

[↑ Back to docs](krb5_c_docs.md)

### `SECONDARYSOCKET`

```
    conn->send[FIRSTSOCKET] = sec_send;
    conn->recv[SECONDARYSOCKET] = sec_recv;
    conn->send[SECONDARYSOCKET] = sec_send;
```

[↑ Back to docs](krb5_c_docs.md)

### `SERVICES`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `SHALL`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LI...
```

[↑ Back to docs](krb5_c_docs.md)

### `SOFTWARE`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: BSD-3-Clause
 *
```

[↑ Back to docs](krb5_c_docs.md)

### `SPECIAL`

```
 * ARE DISCLAIMED. IN NO EVENT SHALL THE INSTITUTE OR CONTRIBUTORS BE LIABLE
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUEN...
```

[↑ Back to docs](krb5_c_docs.md)

### `STRICT`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `STRING_SERVICE_NAME`

```
  CURLcode result;
  const char *service = data->set.str[STRING_SERVICE_NAME] ?
                        data->set.str[STRING_SERVICE_NAME] :
```

[↑ Back to docs](krb5_c_docs.md)

### `SUBSTITUTE`

```
 * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOO...
```

[↑ Back to docs](krb5_c_docs.md)

### `SUCH`

```
 * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
 * SUCH DAMAGE.  */

```

[↑ Back to docs](krb5_c_docs.md)

### `Send`

```

/* Send an FTP command defined by |message| and the optional arguments. The
   function returns the ftp_code. If an error occurs, -1 is returned. */
```

[↑ Back to docs](krb5_c_docs.md)

### `Server`

```
          if((len < 4) || (p[0] != '2' && p[0] != '3')) {
            infof(data, "Server did not accept auth data");
            ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `Set`

```
    conn->command_prot = PROT_SAFE;
    /* Set the requested protection level */
    /* BLOCKING */
```

[↑ Back to docs](krb5_c_docs.md)

### `Skipping`

```
    if(ret) {
      infof(data, "Failed initialization for %s. Skipping it.",
            mech->name);
```

[↑ Back to docs](krb5_c_docs.md)

### `Stenberg`

```
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Daniel Stenberg
 * All rights reserved.
```

[↑ Back to docs](krb5_c_docs.md)

### `Stockholm`

```
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Dani...
```

[↑ Back to docs](krb5_c_docs.md)

### `Sweden`

```
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Dani...
```

[↑ Back to docs](krb5_c_docs.md)

### `s_addr`

```
  chan.initiator_address.length = l - 4;
  chan.initiator_address.value = &conn->local_addr.sin_addr.s_addr;
  chan.acceptor_addrtype = GSS_C_AF_INET;
```

[↑ Back to docs](krb5_c_docs.md)

### `sa_addr`

```
  struct sockaddr_in *remote_addr =
    (struct sockaddr_in *)(void *)&conn->remote_addr->sa_addr;
  char *stringp;
```

[↑ Back to docs](krb5_c_docs.md)

### `safe`

```

  /* NOTE that the cast is safe, neither of the krb5, gnu gss and heimdal
   * libraries modify the input buffer in gss_wrap()
```

[↑ Back to docs](krb5_c_docs.md)

### `same`

```

  /* Bail out if we try to set up the same level */
  if(conn->data_prot == level)
```

[↑ Back to docs](krb5_c_docs.md)

### `saying`

```
/* Read |len| from the socket |fd| and store it in |to|. Return a CURLcode
   saying whether an error occurred or CURLE_OK if |len| was read. */
stati...
```

[↑ Back to docs](krb5_c_docs.md)

### `sec_complete`

```
  /* Handle clear text response. */
  if(conn->sec_complete == 0 || conn->data_prot == PROT_CLEAR) {
    ssize_t nread;
```

[↑ Back to docs](krb5_c_docs.md)

### `sec_recv`

```
/* Matches Curl_recv signature */
static ssize_t sec_recv(struct Curl_easy *data, int sockindex,
                        char *buffer, size_t len, CUR...
```

[↑ Back to docs](krb5_c_docs.md)

### `sec_send`

```
   and negotiating with the server. |from| can be NULL. */
static void do_sec_send(struct Curl_easy *data, struct connectdata *conn,
                 ...
```

[↑ Back to docs](krb5_c_docs.md)

### `sec_set_protection_level`

```

static int sec_set_protection_level(struct Curl_easy *data)
{
```

[↑ Back to docs](krb5_c_docs.md)

### `sec_write`

```

static ssize_t sec_write(struct Curl_easy *data, struct connectdata *conn,
                         curl_socket_t fd, const char *buffer, size_t leng...
```

[↑ Back to docs](krb5_c_docs.md)

### `secure`

```
  DEBUGASSERT(0);
  /* Default to the most secure alternative. */
  return 'P';
```

[↑ Back to docs](krb5_c_docs.md)

### `security`

```
      if(GSS_ERROR(maj)) {
        infof(data, "Error creating security context");
        ret = AUTH_ERROR;
```

[↑ Back to docs](krb5_c_docs.md)

### `send`

```
#include "curl_gssapi.h"
#include "sendf.h"
#include "transfer.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `sendf`

```
#include "curl_gssapi.h"
#include "sendf.h"
#include "transfer.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `server`

```
/* Send |length| bytes from |from| to the |fd| socket taking care of encoding
   and negotiating with the server. |from| can be NULL. */
static void d...
```

[↑ Back to docs](krb5_c_docs.md)

### `service`

```
  CURLcode result;
  const char *service = data->set.str[STRING_SERVICE_NAME] ?
                        data->set.str[STRING_SERVICE_NAME] :
```

[↑ Back to docs](krb5_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_c_docs.md)

### `short`

```
  if(decoded_len <= 3)
    /* suspiciously short */
    return 0;
```

[↑ Back to docs](krb5_c_docs.md)

### `should`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `signature`

```

/* Matches Curl_recv signature */
static ssize_t sec_recv(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](krb5_c_docs.md)

### `sin_addr`

```
  chan.initiator_address.length = l - 4;
  chan.initiator_address.value = &conn->local_addr.sin_addr.s_addr;
  chan.acceptor_addrtype = GSS_C_AF_INET;
```

[↑ Back to docs](krb5_c_docs.md)


## T

### `THE`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `THEORY`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `THIS`

```
 *
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, T...
```

[↑ Back to docs](krb5_c_docs.md)

### `TORT`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `TRUE`

```
                                      &output_buffer,
                                      TRUE,
                                      NULL);
```

[↑ Back to docs](krb5_c_docs.md)

### `Technology`

```
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
 * Copyright (C) Dani...
```

[↑ Back to docs](krb5_c_docs.md)

### `Tekniska`

```
 *
 * Copyright (c) 1995, 1996, 1997, 1998, 1999 Kungliga Tekniska Högskolan
 * (Royal Institute of Technology, Stockholm, Sweden).
```

[↑ Back to docs](krb5_c_docs.md)

### `The`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](krb5_c_docs.md)

### `Those`

```
  default:
    /* Those 2 cases should not be reached! */
    break;
```

[↑ Back to docs](krb5_c_docs.md)

### `Trying`

```
    gss_display_name(&min, gssname, &output_buffer, NULL);
    infof(data, "Trying against %s", (char *)output_buffer.value);
    gssresp = GSS_C_NO_B...
```

[↑ Back to docs](krb5_c_docs.md)


## U

### `UNUSED_PARAM`

```
krb5_decode(void *app_data, void *buf, int len,
            int level UNUSED_PARAM,
            struct connectdata *conn UNUSED_PARAM)
```

[↑ Back to docs](krb5_c_docs.md)

### `USE`

```
 * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 *...
```

[↑ Back to docs](krb5_c_docs.md)

### `Unused`

```

  (void)nread; /* Unused */
  return ftp_code;
```

[↑ Back to docs](krb5_c_docs.md)


## W

### `WARRANTIES`

```
 * THIS SOFTWARE IS PROVIDED BY THE INSTITUTE AND CONTRIBUTORS ``AS IS'' AND
 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
...
```

[↑ Back to docs](krb5_c_docs.md)

### `WAY`

```
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
 * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY...
```

[↑ Back to docs](krb5_c_docs.md)

### `WHETHER`

```
 * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
 * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT...
```

[↑ Back to docs](krb5_c_docs.md)

### `Write`

```

/* Write |len| bytes from the buffer |to| to the socket |fd|. Return a
   CURLcode saying whether an error occurred or CURLE_OK if |len| was
```

[↑ Back to docs](krb5_c_docs.md)


## _

### `_gssresp`

```
  const char *srv_host = "host";
  gss_buffer_desc input_buffer, output_buffer, _gssresp, *gssresp;
  OM_uint32 maj, min;
```

[↑ Back to docs](krb5_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
