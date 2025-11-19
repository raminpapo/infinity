# Keywords Index: telnet.c

**Source:** `third_party/curl/lib/telnet.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](telnet_c_docs.md)

### `ASCII`

```
    if(str_is_nonascii(data->conn->user)) {
      DEBUGF(infof(data, "set a non ASCII username in telnet"));
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](telnet_c_docs.md)

### `According`

```
     Default values are (0,0) initialized by calloc.
     According to the RFC1013 it is valid:
     A value equal to zero is acceptable for the width...
```

[↑ Back to docs](telnet_c_docs.md)

### `Add`

```

  /* Add the username as an environment variable if it
     was given on the command line */
```

[↑ Back to docs](telnet_c_docs.md)

### `Already`

```
    case CURL_YES:
      /* Already enabled */
      break;
```

[↑ Back to docs](telnet_c_docs.md)

### `abort`

```
    switch(Curl_poll(pfd, 1, -1)) {
      case -1:                    /* error, abort writing */
      case 0:                     /* timeout (will ne...
```

[↑ Back to docs](telnet_c_docs.md)

### `acceptable`

```
     According to the RFC1013 it is valid:
     A value equal to zero is acceptable for the width (or height),
         and means that no character wi...
```

[↑ Back to docs](telnet_c_docs.md)

### `according`

```
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according to the 'network order' */
    x = htons(t...
```

[↑ Back to docs](telnet_c_docs.md)

### `achieve`

```
    else if(tn->subnegotiation[option] == CURL_YES) {
      /* send information to achieve this option */
      tn->us[option] = CURL_YES;
```

[↑ Back to docs](telnet_c_docs.md)

### `act`

```
     A value equal to zero is acceptable for the width (or height),
         and means that no character width (or height) is being sent.
         In ...
```

[↑ Back to docs](telnet_c_docs.md)

### `actually`

```
        }
        /* returned zero but actually received 0 or less here,
           the server closed the connection and we bail out */
```

[↑ Back to docs](telnet_c_docs.md)

### `after`

```
  /* Set the subnegotiation fields to send information
    just after negotiation passed (do/will)

```

[↑ Back to docs](telnet_c_docs.md)

### `again`

```
        result = Curl_xfer_recv(data, buffer, sizeof(buffer), &nread);
        /* read would have blocked. Loop again */
        if(result == CURLE_AG...
```

[↑ Back to docs](telnet_c_docs.md)

### `all`

```

  tn = calloc(1, sizeof(struct TELNET));
  if(!tn)
```

[↑ Back to docs](telnet_c_docs.md)

### `allow`

```

  /* We must allow the server to echo what we sent
         but it is not necessary to request the server
```

[↑ Back to docs](telnet_c_docs.md)

### `already`

```
  int please_negotiate;
  int already_negotiated;
  int us[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `already_negotiated`

```
  int please_negotiate;
  int already_negotiated;
  int us[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `another`

```
             * Several things may have happened. An IAC was not doubled, the
             * IAC SE was left off, or another option got inserted into t...
```

[↑ Back to docs](telnet_c_docs.md)

### `answered`

```
    case CURL_EMPTY:
      /* Error: DONT answered by WILL */
      tn->him[option] = CURL_NO;
```

[↑ Back to docs](telnet_c_docs.md)

### `aptr`

```
     was given on the command line */
  if(data->state.aptr.user) {
    char buffer[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `arg`

```
    char *option = head->data;
    char *arg;
    char *sep = strchr(option, '=');
```

[↑ Back to docs](telnet_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `arpa_telnet`

```
#include "system_win32.h"
#include "arpa_telnet.h"
#include "select.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `assignment`

```
#pragma warning(push)
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](telnet_c_docs.md)

### `assume`

```
         and means that no character width (or height) is being sent.
         In this case, the width (or height) that will be assumed by the
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `assumed`

```
         and means that no character width (or height) is being sent.
         In this case, the width (or height) that will be assumed by the
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `atoi`

```
        if(strncasecompare(option, "BINARY", 6)) {
          int binary_option = atoi(arg);
          if(binary_option != 1) {
```

[↑ Back to docs](telnet_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_TELNET,         ...
```

[↑ Back to docs](telnet_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `avoid`

```
  while(!result && total_written < outlen) {
    /* Make sure socket is writable to avoid EWOULDBLOCK condition */
    struct pollfd pfd[1];
```

[↑ Back to docs](telnet_c_docs.md)


## B

### `BINARY`

```
     we enable this option by default. This behavior
         can be changed thanks to the "BINARY" option in
         CURLOPT_TELNETOPTIONS
```

[↑ Back to docs](telnet_c_docs.md)

### `bail`

```
        /* returned zero but actually received 0 or less here,
           the server closed the connection and we bail out */
        else if(nread <=...
```

[↑ Back to docs](telnet_c_docs.md)

### `based`

```
         Telnet server is operating system specific (it will probably be
         based upon the terminal type information that may have been sent
   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](telnet_c_docs.md)

### `been`

```
         Telnet server is operating system specific (it will probably be
         based upon the terminal type information that may have been sent
   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `beg`

```
  struct curl_slist *head;
  struct curl_slist *beg;
  struct TELNET *tn = data->req.p.telnet;
```

[↑ Back to docs](telnet_c_docs.md)

### `behavior`

```
  /* To be compliant with previous releases of libcurl
     we enable this option by default. This behavior
         can be changed thanks to the "BIN...
```

[↑ Back to docs](telnet_c_docs.md)

### `being`

```
     A value equal to zero is acceptable for the width (or height),
         and means that no character width (or height) is being sent.
         In ...
```

[↑ Back to docs](telnet_c_docs.md)

### `big`

```
    CURL_SB_ACCUM(tn, CURL_TELOPT_NAWS);
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according ...
```

[↑ Back to docs](telnet_c_docs.md)

### `binary_option`

```
        if(strncasecompare(option, "BINARY", 6)) {
          int binary_option = atoi(arg);
          if(binary_option != 1) {
```

[↑ Back to docs](telnet_c_docs.md)

### `bit`

```
      case 6:
        /* To take care or not of the 8th bit in data exchange */
        if(strncasecompare(option, "BINARY", 6)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `block`

```

/* Escape and send a telnet data block */
static CURLcode send_telnet_data(struct Curl_easy *data,
```

[↑ Back to docs](telnet_c_docs.md)

### `blocked`

```
        result = Curl_xfer_recv(data, buffer, sizeof(buffer), &nread);
        /* read would have blocked. Loop again */
        if(result == CURLE_AG...
```

[↑ Back to docs](telnet_c_docs.md)

### `bool`

```

static CURLcode telnet_do(struct Curl_easy *data, bool *done);
static CURLcode telnet_done(struct Curl_easy *data,
```

[↑ Back to docs](telnet_c_docs.md)

### `both`

```
#ifdef USE_WINSOCK
  /* We want to wait for both stdin and the socket. Since
  ** the select() function in winsock only works on sockets
```

[↑ Back to docs](telnet_c_docs.md)

### `break`

```
      send_negotiation(data, CURL_DO, option);
      break;

```

[↑ Back to docs](telnet_c_docs.md)

### `buf`

```

#define CURL_SB_CLEAR(x)  x->subpointer = x->subbuffer
#define CURL_SB_TERM(x)                                 \
```

[↑ Back to docs](telnet_c_docs.md)

### `buf_size`

```
  while(keepon) {
    const DWORD buf_size = (DWORD)sizeof(buffer);
    DWORD waitret = WaitForMultipleObjects(obj_count, objs,
```

[↑ Back to docs](telnet_c_docs.md)

### `buffer`

```

#define CURL_SB_CLEAR(x)  x->subpointer = x->subbuffer
#define CURL_SB_TERM(x)                                 \
```

[↑ Back to docs](telnet_c_docs.md)

### `bufferflush`

```

#define bufferflush() startskipping()

```

[↑ Back to docs](telnet_c_docs.md)

### `build`

```
           * in a clean way? Seems to be timing related, happens more
           * on slow debug build */
          if(data->state.os_errno == ECONNRE...
```

[↑ Back to docs](telnet_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](telnet_c_docs.md)

### `bytes`

```
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);             /* Number of bytes received */...
```

[↑ Back to docs](telnet_c_docs.md)

### `bytes_written`

```
  unsigned char buf[3];
  ssize_t bytes_written;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](telnet_c_docs.md)


## C

### `C4706`

```
#pragma warning(push)
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](telnet_c_docs.md)

### `CLIENTWRITE_BODY`

```
    result = Curl_client_write(data,                          \
                               CLIENTWRITE_BODY,              \
                      ...
```

[↑ Back to docs](telnet_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data)) {
      result = CURLE_ABORTED_BY_CALLBACK;
      break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_AGAIN`

```
        /* read would have blocked. Loop again */
        if(result == CURLE_AGAIN)
          break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      DEBUGF(infof(data, "set a non ASCII username in telnet"));
      return CURLE_BAD_FUNCTION_ARGUMENT;
    }
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_FAILED_INIT`

```
    failf(data, "WSACreateEvent failed (%d)", SOCKERRNO);
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_OK`

```
  tn->subnegotiation[CURL_TELOPT_NAWS] = CURL_YES;
  return CURLE_OK;
}
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
        failf(data, "Time-out");
        result = CURLE_OPERATION_TIMEDOUT;
        keepon = FALSE;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!tn)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_READ_ERROR`

```
            keepon = FALSE;
            result = CURLE_READ_ERROR;
            break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_RECV_ERROR`

```
      failf(data, "cannot read input");
      result = CURLE_RECV_ERROR;
      keepon = FALSE;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_SEND_ERROR`

```
      case 0:                     /* timeout (will never happen) */
        result = CURLE_SEND_ERROR;
        break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```
            failf(data, "Syntax error in telnet option: %s", head->data);
            result = CURLE_SETOPT_OPTION_SYNTAX;
          }
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_TOO_LARGE`

```
  if(nread < 0)
    return CURLE_TOO_LARGE;

```

[↑ Back to docs](telnet_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
        }
        result = CURLE_UNKNOWN_OPTION;
        break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLOPT_TELNETOPTIONS`

```
         can be changed thanks to the "BINARY" option in
         CURLOPT_TELNETOPTIONS
  */
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLPROTO_TELNET`

```
  PORT_TELNET,                          /* defport */
  CURLPROTO_TELNET,                     /* protocol */
  CURLPROTO_TELNET,                     /...
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_DISABLE_TELNET`

```

#ifndef CURL_DISABLE_TELNET

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define printoption(a,b,c,d)  Curl_nop_stmt
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_DM`

```
        break;
      case CURL_DM:
      case CURL_NOP:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_DO`

```
                        (cmd == CURL_WONT) ? "WONT" :
                        (cmd == CURL_DO) ? "DO" :
                        (cmd == CURL_DONT) ? "...
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_DONT`

```
                        (cmd == CURL_DO) ? "DO" :
                        (cmd == CURL_DONT) ? "DONT" : 0;
      if(fmt) {
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_EMPTY`

```

#define CURL_EMPTY       0
#define CURL_OPPOSITE    1
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_GA`

```
      case CURL_NOP:
      case CURL_GA:
      default:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_IAC`

```
  if(data->set.verbose) {
    if(cmd == CURL_IAC) {
      if(CURL_TELCMD_OK(option))
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_NEW_ENV_VALUE`

```
              break;
            case CURL_NEW_ENV_VALUE:
              infof(data, " = ");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_NEW_ENV_VAR`

```
            switch(pointer[i]) {
            case CURL_NEW_ENV_VAR:
              infof(data, ", ");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_NO`

```
/* For negotiation compliant to RFC 1143 */
#define CURL_NO          0
#define CURL_YES         1
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_NOP`

```
      case CURL_DM:
      case CURL_NOP:
      case CURL_GA:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_NTELOPTS`

```

  for(i = 0; i < CURL_NTELOPTS; i++) {
    if(i == CURL_TELOPT_ECHO)
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_OPPOSITE`

```
#define CURL_EMPTY       0
#define CURL_OPPOSITE    1

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_READFUNC_ABORT`

```
          n = data->state.fread_func(buffer, 1, buf_size, data->state.in);
          if(n == CURL_READFUNC_ABORT) {
            keepon = FALSE;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_READFUNC_PAUSE`

```

          if(n == CURL_READFUNC_PAUSE)
            break;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB`

```

#define CURL_SB_CLEAR(x)  x->subpointer = x->subbuffer
#define CURL_SB_TERM(x)                                 \
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_ACCUM`

```
  } while(0)
#define CURL_SB_ACCUM(x,c)                                      \
  do {                                                          \
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_CLEAR`

```

#define CURL_SB_CLEAR(x)  x->subpointer = x->subbuffer
#define CURL_SB_TERM(x)                                 \
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_EOF`

```
#define  CURL_SB_PEEK(x) ((*x->subpointer)&0xff)
#define  CURL_SB_EOF(x) (x->subpointer >= x->subend) */

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_GET`

```

#define  CURL_SB_GET(x) ((*x->subpointer++)&0xff)
#define  CURL_SB_LEN(x) (x->subend - x->subpointer)
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_LEN`

```
#define  CURL_SB_GET(x) ((*x->subpointer++)&0xff)
#define  CURL_SB_LEN(x) (x->subend - x->subpointer)

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_PEEK`

```
/* For posterity:
#define  CURL_SB_PEEK(x) ((*x->subpointer)&0xff)
#define  CURL_SB_EOF(x) (x->subpointer >= x->subend) */
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SB_TERM`

```
#define CURL_SB_CLEAR(x)  x->subpointer = x->subbuffer
#define CURL_SB_TERM(x)                                 \
  do {                               ...
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_SE`

```

        if(i != CURL_IAC || j != CURL_SE) {
          infof(data, "(terminated by ");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELCMD`

```
    if(cmd == CURL_IAC) {
      if(CURL_TELCMD_OK(option))
        infof(data, "%s IAC %s", direction, CURL_TELCMD(option));
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELCMD_OK`

```
    if(cmd == CURL_IAC) {
      if(CURL_TELCMD_OK(option))
        infof(data, "%s IAC %s", direction, CURL_TELCMD(option));
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT`

```
  /* Set the options we want by default */
  tn->us_preferred[CURL_TELOPT_SGA] = CURL_YES;
  tn->him_preferred[CURL_TELOPT_SGA] = CURL_YES;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_BINARY`

```
  */
  tn->us_preferred[CURL_TELOPT_BINARY] = CURL_YES;
  tn->him_preferred[CURL_TELOPT_BINARY] = CURL_YES;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_ECHO`

```
  */
  tn->him_preferred[CURL_TELOPT_ECHO] = CURL_YES;

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_EXOPL`

```
          opt = CURL_TELOPT(option);
        else if(option == CURL_TELOPT_EXOPL)
          opt = "EXOPL";
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_NAWS`

```
         using the TERMINAL TYPE Telnet option). */
  tn->subnegotiation[CURL_TELOPT_NAWS] = CURL_YES;
  return CURLE_OK;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_NEW_ENVIRON`

```
      case CURL_TELOPT_XDISPLOC:
      case CURL_TELOPT_NEW_ENVIRON:
      case CURL_TELOPT_NAWS:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_OK`

```
        const char *opt;
        if(CURL_TELOPT_OK(option))
          opt = CURL_TELOPT(option);
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_SGA`

```
  /* Set the options we want by default */
  tn->us_preferred[CURL_TELOPT_SGA] = CURL_YES;
  tn->him_preferred[CURL_TELOPT_SGA] = CURL_YES;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_TTYPE`

```
      switch(pointer[0]) {
      case CURL_TELOPT_TTYPE:
      case CURL_TELOPT_XDISPLOC:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELOPT_XDISPLOC`

```
      case CURL_TELOPT_TTYPE:
      case CURL_TELOPT_XDISPLOC:
      case CURL_TELOPT_NEW_ENVIRON:
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELQUAL_INFO`

```
        break;
      case CURL_TELQUAL_INFO:
        infof(data, " INFO/REPLY");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELQUAL_IS`

```
      switch(pointer[1]) {
      case CURL_TELQUAL_IS:
        infof(data, " IS");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELQUAL_NAME`

```
        break;
      case CURL_TELQUAL_NAME:
        infof(data, " NAME");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TELQUAL_SEND`

```
        break;
      case CURL_TELQUAL_SEND:
        infof(data, " SEND");
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_CR`

```
   CURL_TS_DONT,
   CURL_TS_CR,
   CURL_TS_SB,   /* sub-option collection */
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_DATA`

```
{
   CURL_TS_DATA = 0,
   CURL_TS_IAC,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_DO`

```
   CURL_TS_WONT,
   CURL_TS_DO,
   CURL_TS_DONT,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_DONT`

```
   CURL_TS_DO,
   CURL_TS_DONT,
   CURL_TS_CR,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_IAC`

```
   CURL_TS_DATA = 0,
   CURL_TS_IAC,
   CURL_TS_WILL,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_SB`

```
   CURL_TS_CR,
   CURL_TS_SB,   /* sub-option collection */
   CURL_TS_SE   /* looking for sub-option end */
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_SE`

```
   CURL_TS_SB,   /* sub-option collection */
   CURL_TS_SE   /* looking for sub-option end */
} TelnetReceive;
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_WILL`

```
   CURL_TS_IAC,
   CURL_TS_WILL,
   CURL_TS_WONT,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_TS_WONT`

```
   CURL_TS_WILL,
   CURL_TS_WONT,
   CURL_TS_DO,
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_WANTNO`

```
#define CURL_WANTYES     2
#define CURL_WANTNO      3

```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_WANTYES`

```
#define CURL_YES         1
#define CURL_WANTYES     2
#define CURL_WANTNO      3
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_WILL`

```
    else {
      const char *fmt = (cmd == CURL_WILL) ? "WILL" :
                        (cmd == CURL_WONT) ? "WONT" :
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_WONT`

```
      const char *fmt = (cmd == CURL_WILL) ? "WILL" :
                        (cmd == CURL_WONT) ? "WONT" :
                        (cmd == CURL_DO) ?...
```

[↑ Back to docs](telnet_c_docs.md)

### `CURL_YES`

```
#define CURL_NO          0
#define CURL_YES         1
#define CURL_WANTYES     2
```

[↑ Back to docs](telnet_c_docs.md)

### `CURLcode`

```
static
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
```

[↑ Back to docs](telnet_c_docs.md)

### `Check`

```
    obj_count = 1;
    /* Check stdin_handle per 100 milliseconds */
    wait_timeout = 100;
```

[↑ Back to docs](telnet_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Create`

```
  /* First, create a sockets event object */
  event_handle = WSACreateEvent();
  if(event_handle == WSA_INVALID_EVENT) {
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_client_write`

```
  if(startwrite >= 0) {                                       \
    result = Curl_client_write(data,                          \
                      ...
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_addn`

```
    for(i = 0; i < (size_t)nread && !result; i++) {
      result = Curl_dyn_addn(&tn->out, &buffer[i], 1);
      if(!result && ((unsigned char)buffer[...
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_free`

```
  tn->telnet_vars = NULL;
  Curl_dyn_free(&tn->out);
  return CURLE_OK;
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&tn->out, 0xffff);
  data->req.p.telnet = tn; /* make us known */
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_len`

```

    outlen = Curl_dyn_len(&tn->out);
    outbuf = Curl_dyn_uptr(&tn->out);
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_reset`

```
    /* only use the escape buffer when necessary */
    Curl_dyn_reset(&tn->out);

```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_dyn_uptr`

```
    outlen = Curl_dyn_len(&tn->out);
    outbuf = Curl_dyn_uptr(&tn->out);
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_easy`

```
static
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_telnet = {
  "telnet",                             /* scheme */
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_handler_telnet`

```

const struct Curl_handler Curl_handler_telnet = {
  "telnet",                             /* scheme */
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_nop_stmt`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define printoption(a,b,c,d)  Curl_nop_stmt
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_now`

```
    if(data->set.timeout) {
      now = Curl_now();
      if(Curl_timediff(now, conn->created) >= data->set.timeout) {
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
        total_dl += nread;
        result = Curl_pgrsSetDownloadCounter(data, total_dl);
        if(!result)
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
        total_ul += nread;
        Curl_pgrsSetUploadCounter(data, total_ul);
      }
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_pgrsUpdate`

```

    if(Curl_pgrsUpdate(data)) {
      result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_poll`

```
    pfd[0].events = POLLOUT;
    switch(Curl_poll(pfd, 1, -1)) {
      case -1:                    /* error, abort writing */
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_raw_tolower`

```
          unsigned long y = 0;
          if(x && (x <= 0xffff) && Curl_raw_tolower(*p) == 'x') {
            p++;
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_timediff`

```
      now = Curl_now();
      if(Curl_timediff(now, conn->created) >= data->set.timeout) {
        failf(data, "Time-out");
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_xfer_recv`

```
        /* read data from network */
        result = Curl_xfer_recv(data, buffer, sizeof(buffer), &nread);
        /* read would have blocked. Loop a...
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_xfer_send`

```
        bytes_written = 0;
        result = Curl_xfer_send(data, outbuf + total_written,
                                outlen - total_written, &byte...
```

[↑ Back to docs](telnet_c_docs.md)

### `Curl_xfer_setup_nop`

```
  /* mark this as "no further transfer wanted" */
  Curl_xfer_setup_nop(data);

```

[↑ Back to docs](telnet_c_docs.md)

### `call`

```

  tn = calloc(1, sizeof(struct TELNET));
  if(!tn)
```

[↑ Back to docs](telnet_c_docs.md)

### `called`

```

  /* We called WSACreateEvent, so call WSACloseEvent */
  if(!WSACloseEvent(event_handle)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `calloc`

```

  tn = calloc(1, sizeof(struct TELNET));
  if(!tn)
```

[↑ Back to docs](telnet_c_docs.md)

### `can`

```
     we enable this option by default. This behavior
         can be changed thanks to the "BINARY" option in
         CURLOPT_TELNETOPTIONS
```

[↑ Back to docs](telnet_c_docs.md)

### `cannot`

```
    if(pfd[1].fd < 0) {
      failf(data, "cannot read input");
      result = CURLE_RECV_ERROR;
```

[↑ Back to docs](telnet_c_docs.md)

### `care`

```
      case 6:
        /* To take care or not of the 8th bit in data exchange */
        if(strncasecompare(option, "BINARY", 6)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `case`

```
#include "select.h"
#include "strcase.h"
#include "warnless.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `cases`

```
    /* ... then the window size with the send_telnet_data() function
       to deal with 0xFF cases ... */
    send_telnet_data(data, (char *)tn->subb...
```

[↑ Back to docs](telnet_c_docs.md)

### `changed`

```
     we enable this option by default. This behavior
         can be changed thanks to the "BINARY" option in
         CURLOPT_TELNETOPTIONS
```

[↑ Back to docs](telnet_c_docs.md)

### `char`

```
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `character`

```
     A value equal to zero is acceptable for the width (or height),
         and means that no character width (or height) is being sent.
         In ...
```

[↑ Back to docs](telnet_c_docs.md)

### `check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](telnet_c_docs.md)

### `check_telnet_options`

```

static CURLcode check_telnet_options(struct Curl_easy *data)
{
```

[↑ Back to docs](telnet_c_docs.md)

### `clean`

```
           * Is this the telnet test server not shutting down the socket
           * in a clean way? Seems to be timing related, happens more
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `close`

```
         but it is not necessary to request the server
         to do so (it might forces the server to close
         the connection). Hence, we igno...
```

[↑ Back to docs](telnet_c_docs.md)

### `closed`

```
        /* returned zero but actually received 0 or less here,
           the server closed the connection and we bail out */
        else if(nread <=...
```

[↑ Back to docs](telnet_c_docs.md)

### `cmd`

```
                        const char *direction,
                        int cmd, int option);
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `collection`

```
   CURL_TS_CR,
   CURL_TS_SB,   /* sub-option collection */
   CURL_TS_SE   /* looking for sub-option end */
```

[↑ Back to docs](telnet_c_docs.md)

### `command`

```
  /* Add the username as an environment variable if it
     was given on the command line */
  if(data->state.aptr.user) {
```

[↑ Back to docs](telnet_c_docs.md)

### `compliant`

```

/* For negotiation compliant to RFC 1143 */
#define CURL_NO          0
```

[↑ Back to docs](telnet_c_docs.md)

### `condition`

```
#pragma warning(push)
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](telnet_c_docs.md)

### `conditional`

```
#pragma warning(push)
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](telnet_c_docs.md)

### `conn`

```
#include "telnet.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `connect`

```
#include "telnet.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](telnet_c_docs.md)

### `connectdata`

```
  ssize_t bytes_written;
  struct connectdata *conn = data->conn;

```

[↑ Back to docs](telnet_c_docs.md)

### `connecting`

```
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](telnet_c_docs.md)

### `connection`

```
  "telnet",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  telnet_do,                      ...
```

[↑ Back to docs](telnet_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](telnet_c_docs.md)

### `const`

```
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `continue`

```
    if(i == CURL_TELOPT_ECHO)
      continue;

```

[↑ Back to docs](telnet_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](telnet_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `could`

```
             * suboption are all possibilities. If we assume that the IAC was
             * not doubled, and really the IAC SE was left off, we could...
```

[↑ Back to docs](telnet_c_docs.md)

### `count`

```
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);             /* Number of bytes received */...
```

[↑ Back to docs](telnet_c_docs.md)

### `create`

```

  /* First, create a sockets event object */
  event_handle = WSACreateEvent();
```

[↑ Back to docs](telnet_c_docs.md)

### `created`

```
      now = Curl_now();
      if(Curl_timediff(now, conn->created) >= data->set.timeout) {
        failf(data, "Time-out");
```

[↑ Back to docs](telnet_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_off_t`

```
  int poll_cnt;
  curl_off_t total_dl = 0;
  curl_off_t total_ul = 0;
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](telnet_c_docs.md)

### `curl_slist`

```
  TelnetReceive telrcv_state;
  struct curl_slist *telnet_vars;    /* Environment variables */
  struct dynbuf out;                 /* output buffer *...
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_slist_append`

```
    msnprintf(buffer, sizeof(buffer), "USER,%s", data->conn->user);
    beg = curl_slist_append(tn->telnet_vars, buffer);
    if(!beg) {
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_slist_free_all`

```
    if(!beg) {
      curl_slist_free_all(tn->telnet_vars);
      tn->telnet_vars = NULL;
```

[↑ Back to docs](telnet_c_docs.md)

### `curl_socket_t`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
#ifdef USE_WINSOCK
```

[↑ Back to docs](telnet_c_docs.md)

### `curltime`

```
  ssize_t nread;
  struct curltime now;
  bool keepon = TRUE;
```

[↑ Back to docs](telnet_c_docs.md)


## D

### `DEBUGASSERT`

```
process_iac:
      DEBUGASSERT(startwrite < 0);
      switch(c) {
```

[↑ Back to docs](telnet_c_docs.md)

### `DEBUGF`

```
    if(str_is_nonascii(data->conn->user)) {
      DEBUGF(infof(data, "set a non ASCII username in telnet"));
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](telnet_c_docs.md)

### `DONT`

```
   CURL_TS_DO,
   CURL_TS_DONT,
   CURL_TS_CR,
```

[↑ Back to docs](telnet_c_docs.md)

### `DWORD`

```
  HANDLE objs[2];
  DWORD  obj_count;
  DWORD  wait_timeout;
```

[↑ Back to docs](telnet_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Data`

```
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `Default`

```

     Default values are (0,0) initialized by calloc.
     According to the RFC1013 it is valid:
```

[↑ Back to docs](telnet_c_docs.md)

### `Display`

```
      case 8:
        /* Display variable */
        if(strncasecompare(option, "XDISPLOC", 8)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `deal`

```
    CURL_SB_ACCUM(tn, CURL_TELOPT_NAWS);
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according ...
```

[↑ Back to docs](telnet_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](telnet_c_docs.md)

### `default`

```

  /* Set the options we want by default */
  tn->us_preferred[CURL_TELOPT_SGA] = CURL_YES;
```

[↑ Back to docs](telnet_c_docs.md)

### `define`

```

#define SUBBUFSIZE 512

```

[↑ Back to docs](telnet_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_TELNET,                          /* defport */
  CURLPROTO_TELNET,             ...
```

[↑ Back to docs](telnet_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `direction`

```
static void printoption(struct Curl_easy *data,
                        const char *direction,
                        int cmd, int option);
```

[↑ Back to docs](telnet_c_docs.md)

### `disable`

```
    case CURL_NO:
      /* Already disabled */
      break;
```

[↑ Back to docs](telnet_c_docs.md)

### `disabled`

```
    case CURL_NO:
      /* Already disabled */
      break;
```

[↑ Back to docs](telnet_c_docs.md)

### `disconnect`

```
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](telnet_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](telnet_c_docs.md)

### `do_it`

```
  ZERO_NULL,                            /* setup_connection */
  telnet_do,                            /* do_it */
  telnet_done,                     ...
```

[↑ Back to docs](telnet_c_docs.md)

### `do_more`

```
  telnet_done,                          /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](telnet_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](telnet_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](telnet_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](telnet_c_docs.md)

### `done`

```

static CURLcode telnet_do(struct Curl_easy *data, bool *done);
static CURLcode telnet_done(struct Curl_easy *data,
```

[↑ Back to docs](telnet_c_docs.md)

### `doubled`

```
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC was not doubled,...
```

[↑ Back to docs](telnet_c_docs.md)

### `down`

```
          /* TODO: in test 1452, macOS sees a ECONNRESET sometimes?
           * Is this the telnet test server not shutting down the socket
         ...
```

[↑ Back to docs](telnet_c_docs.md)

### `dynbuf`

```
  struct curl_slist *telnet_vars;    /* Environment variables */
  struct dynbuf out;                 /* output buffer */

```

[↑ Back to docs](telnet_c_docs.md)


## E

### `ECHO`

```
         to do so (it might forces the server to close
         the connection). Hence, we ignore ECHO in the
         negotiate function
```

[↑ Back to docs](telnet_c_docs.md)

### `ECONNRESET`

```
          keepon = FALSE;
          /* TODO: in test 1452, macOS sees a ECONNRESET sometimes?
           * Is this the telnet test server not shutting...
```

[↑ Back to docs](telnet_c_docs.md)

### `EINPROGRESS`

```
        err = SOCKERRNO;
        if(err != EINPROGRESS) {
          infof(data, "WSAEnumNetworkEvents failed (%d)", err);
```

[↑ Back to docs](telnet_c_docs.md)

### `EWOULDBLOCK`

```
  while(!result && total_written < outlen) {
    /* Make sure socket is writable to avoid EWOULDBLOCK condition */
    struct pollfd pfd[1];
```

[↑ Back to docs](telnet_c_docs.md)

### `EXOPL`

```
          opt = CURL_TELOPT(option);
        else if(option == CURL_TELOPT_EXOPL)
          opt = "EXOPL";
```

[↑ Back to docs](telnet_c_docs.md)

### `Empty`

```
    if(length < 1) {
      infof(data, "(Empty suboption?)");
      return;
```

[↑ Back to docs](telnet_c_docs.md)

### `Environment`

```
  TelnetReceive telrcv_state;
  struct curl_slist *telnet_vars;    /* Environment variables */
  struct dynbuf out;                 /* output buffer *...
```

[↑ Back to docs](telnet_c_docs.md)

### `Error`

```
      case CURL_OPPOSITE:
        /* Error: already queued an enable request */
        break;
```

[↑ Back to docs](telnet_c_docs.md)

### `Escape`

```

/* Escape and send a telnet data block */
static CURLcode send_telnet_data(struct Curl_easy *data,
```

[↑ Back to docs](telnet_c_docs.md)

### `echo`

```

  /* We must allow the server to echo what we sent
         but it is not necessary to request the server
```

[↑ Back to docs](telnet_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `else`

```
        infof(data, "%s IAC %s", direction, CURL_TELCMD(option));
      else
        infof(data, "%s IAC %d", direction, option);
```

[↑ Back to docs](telnet_c_docs.md)

### `enable`

```
  /* To be compliant with previous releases of libcurl
     we enable this option by default. This behavior
         can be changed thanks to the "BIN...
```

[↑ Back to docs](telnet_c_docs.md)

### `enabled`

```
    case CURL_YES:
      /* Already enabled */
      break;
```

[↑ Back to docs](telnet_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](telnet_c_docs.md)

### `endian`

```
    CURL_SB_ACCUM(tn, CURL_TELOPT_NAWS);
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according ...
```

[↑ Back to docs](telnet_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](telnet_c_docs.md)

### `enum`

```
 */
typedef enum
{
```

[↑ Back to docs](telnet_c_docs.md)

### `environment`

```

  /* Add the username as an environment variable if it
     was given on the command line */
```

[↑ Back to docs](telnet_c_docs.md)

### `equal`

```
     According to the RFC1013 it is valid:
     A value equal to zero is acceptable for the width (or height),
         and means that no character wi...
```

[↑ Back to docs](telnet_c_docs.md)

### `err`

```
  int usq[256];
  int us_preferred[256];
  int him[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `error`

```
          if(!y) {
            failf(data, "Syntax error in telnet option: %s", head->data);
            result = CURLE_SETOPT_OPTION_SYNTAX;
```

[↑ Back to docs](telnet_c_docs.md)

### `escape`

```
  if(memchr(buffer, CURL_IAC, nread)) {
    /* only use the escape buffer when necessary */
    Curl_dyn_reset(&tn->out);
```

[↑ Back to docs](telnet_c_docs.md)

### `event`

```
    pfd[0].fd = conn->sock[FIRSTSOCKET];
    pfd[0].events = POLLOUT;
    switch(Curl_poll(pfd, 1, -1)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `event_handle`

```
#ifdef USE_WINSOCK
  WSAEVENT event_handle;
  WSANETWORKEVENTS events;
```

[↑ Back to docs](telnet_c_docs.md)

### `events`

```
    pfd[0].fd = conn->sock[FIRSTSOCKET];
    pfd[0].events = POLLOUT;
    switch(Curl_poll(pfd, 1, -1)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `exchange`

```
      case 6:
        /* To take care or not of the 8th bit in data exchange */
        if(strncasecompare(option, "BINARY", 6)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `expect`

```
            /*
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC w...
```

[↑ Back to docs](telnet_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `expression`

```
#pragma warning(push)
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](telnet_c_docs.md)


## F

### `FALLTHROUGH`

```
      pfd[1].revents = 0;
      FALLTHROUGH();
    default:                    /* read! */
```

[↑ Back to docs](telnet_c_docs.md)

### `FALSE`

```

  return FALSE;
}
```

[↑ Back to docs](telnet_c_docs.md)

### `FD_CLOSE`

```
  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
    WSACloseEvent...
```

[↑ Back to docs](telnet_c_docs.md)

### `FD_READ`

```
  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
    WSACloseEvent...
```

[↑ Back to docs](telnet_c_docs.md)

### `FILE`

```
     else use the old WaitForMultipleObjects() way */
  if(GetFileType(stdin_handle) == FILE_TYPE_PIPE ||
     data->set.is_fread_set) {
```

[↑ Back to docs](telnet_c_docs.md)

### `FILE_TYPE_PIPE`

```
     else use the old WaitForMultipleObjects() way */
  if(GetFileType(stdin_handle) == FILE_TYPE_PIPE ||
     data->set.is_fread_set) {
```

[↑ Back to docs](telnet_c_docs.md)

### `FIRSTSOCKET`

```

  bytes_written = swrite(conn->sock[FIRSTSOCKET], buf, 3);
  if(bytes_written < 0) {
```

[↑ Back to docs](telnet_c_docs.md)

### `First`

```

  /* First, create a sockets event object */
  event_handle = WSACreateEvent();
```

[↑ Back to docs](telnet_c_docs.md)

### `For`

```

/* For posterity:
#define  CURL_SB_PEEK(x) ((*x->subpointer)&0xff)
```

[↑ Back to docs](telnet_c_docs.md)

### `failed`

```
    int err = SOCKERRNO;
    failf(data,"Sending data failed (%d)",err);
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `failf`

```
    int err = SOCKERRNO;
    failf(data,"Sending data failed (%d)",err);
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `fall`

```

          /* fall through with number of bytes read */
          readfile_read = (DWORD)n;
```

[↑ Back to docs](telnet_c_docs.md)

### `family`

```
  CURLPROTO_TELNET,                     /* protocol */
  CURLPROTO_TELNET,                     /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /*...
```

[↑ Back to docs](telnet_c_docs.md)

### `fds`

```
  while(keepon) {
    DEBUGF(infof(data, "telnet_do, poll %d fds", poll_cnt));
    switch(Curl_poll(pfd, (unsigned int)poll_cnt, interval_ms)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `fields`

```

  /* Set the subnegotiation fields to send information
    just after negotiation passed (do/will)
```

[↑ Back to docs](telnet_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `fileno`

```
    /* really using fread, so infile is a FILE* */
    pfd[1].fd = fileno((FILE *)data->state.in);
    pfd[1].events = POLLIN;
```

[↑ Back to docs](telnet_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `fits`

```
        size_t tmplen = (strlen(v->data) + 1);
        /* Add the variable if it fits */
        if(len + tmplen < (int)sizeof(temp)-6) {
```

[↑ Back to docs](telnet_c_docs.md)

### `flags`

```
  CURLPROTO_TELNET,                     /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](telnet_c_docs.md)

### `fmt`

```
    else {
      const char *fmt = (cmd == CURL_WILL) ? "WILL" :
                        (cmd == CURL_WONT) ? "WONT" :
```

[↑ Back to docs](telnet_c_docs.md)

### `footer`

```
    send_telnet_data(data, (char *)tn->subbuffer + 3, 4);
    /* ... and the footer */
    bytes_written = swrite(conn->sock[FIRSTSOCKET], tn->subbuff...
```

[↑ Back to docs](telnet_c_docs.md)

### `for`

```
/*
 * Telnet receiver states for fsm
 */
```

[↑ Back to docs](telnet_c_docs.md)

### `forces`

```
         but it is not necessary to request the server
         to do so (it might forces the server to close
         the connection). Hence, we igno...
```

[↑ Back to docs](telnet_c_docs.md)

### `fread`

```
  if(GetFileType(stdin_handle) == FILE_TYPE_PIPE ||
     data->set.is_fread_set) {
    /* Do not wait for stdin_handle, just wait for event_handle */
```

[↑ Back to docs](telnet_c_docs.md)

### `fread_func`

```
          /* read from user-supplied method */
          n = data->state.fread_func(buffer, 1, buf_size, data->state.in);
          if(n == CURL_READF...
```

[↑ Back to docs](telnet_c_docs.md)

### `from`

```
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `fsm`

```
/*
 * Telnet receiver states for fsm
 */
```

[↑ Back to docs](telnet_c_docs.md)

### `function`

```
         the connection). Hence, we ignore ECHO in the
         negotiate function
  */
```

[↑ Back to docs](telnet_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `further`

```
#endif
  /* mark this as "no further transfer wanted" */
  Curl_xfer_setup_nop(data);
```

[↑ Back to docs](telnet_c_docs.md)


## G

### `GetFileType`

```
     else use the old WaitForMultipleObjects() way */
  if(GetFileType(stdin_handle) == FILE_TYPE_PIPE ||
     data->set.is_fread_set) {
```

[↑ Back to docs](telnet_c_docs.md)

### `GetStdHandle`

```
  /* The get the Windows file handle for stdin */
  stdin_handle = GetStdHandle(STD_INPUT_HANDLE);

```

[↑ Back to docs](telnet_c_docs.md)

### `get`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](telnet_c_docs.md)

### `given`

```
  /* Add the username as an environment variable if it
     was given on the command line */
  if(data->state.aptr.user) {
```

[↑ Back to docs](telnet_c_docs.md)

### `got`

```

static void negotiate(struct Curl_easy *data);
static void send_negotiation(struct Curl_easy *data, int cmd, int option);
```

[↑ Back to docs](telnet_c_docs.md)

### `goto`

```
            tn->telrcv_state = CURL_TS_IAC;
            goto process_iac;
          }
```

[↑ Back to docs](telnet_c_docs.md)


## H

### `HANDLE`

```
  WSANETWORKEVENTS events;
  HANDLE stdin_handle;
  HANDLE objs[2];
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `Height`

```
      if(length > 4)
        infof(data, "Width: %d ; Height: %d", (pointer[1]<<8) | pointer[2],
              (pointer[3]<<8) | pointer[4]);
```

[↑ Back to docs](telnet_c_docs.md)

### `Hence`

```
         to do so (it might forces the server to close
         the connection). Hence, we ignore ECHO in the
         negotiate function
```

[↑ Back to docs](telnet_c_docs.md)

### `handle`

```
/*
 * TELNET protocol handler.
 */
```

[↑ Back to docs](telnet_c_docs.md)

### `handler`

```
/*
 * TELNET protocol handler.
 */
```

[↑ Back to docs](telnet_c_docs.md)

### `happen`

```
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC was not doubled,...
```

[↑ Back to docs](telnet_c_docs.md)

### `happened`

```
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC was not doubled,...
```

[↑ Back to docs](telnet_c_docs.md)

### `happens`

```
           * Is this the telnet test server not shutting down the socket
           * in a clean way? Seems to be timing related, happens more
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `has`

```

        /* Negotiate if the peer has started negotiating,
           otherwise do not. We do not want to speak telnet with
```

[↑ Back to docs](telnet_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](telnet_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `head`

```
{
  struct curl_slist *head;
  struct curl_slist *beg;
```

[↑ Back to docs](telnet_c_docs.md)

### `header`

```

    /* we send the header of the suboption... */
    bytes_written = swrite(conn->sock[FIRSTSOCKET], tn->subbuffer, 3);
```

[↑ Back to docs](telnet_c_docs.md)

### `height`

```
     According to the RFC1013 it is valid:
     A value equal to zero is acceptable for the width (or height),
         and means that no character wi...
```

[↑ Back to docs](telnet_c_docs.md)

### `helpful`

```
 *
 * Look at the sub-option buffer, and try to be helpful to the other
 * side.
```

[↑ Back to docs](telnet_c_docs.md)

### `here`

```
                     int direction,             /* '<' or '>' */
                     unsigned char *pointer,    /* where suboption data is */
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `hex`

```
      if(!result && ((unsigned char)buffer[i] == CURL_IAC))
        /* IAC is FF in hex */
        result = Curl_dyn_addn(&tn->out, "\xff", 1);
```

[↑ Back to docs](telnet_c_docs.md)

### `him`

```
  int us_preferred[256];
  int him[256];
  int himq[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `him_preferred`

```
  int himq[256];
  int him_preferred[256];
  int subnegotiation[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `himq`

```
  int him[256];
  int himq[256];
  int him_preferred[256];
```

[↑ Back to docs](telnet_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `htons`

```
    /* Window size must be sent according to the 'network order' */
    x = htons(tn->subopt_wsx);
    y = htons(tn->subopt_wsy);
```

[↑ Back to docs](telnet_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](telnet_c_docs.md)


## I

### `IAC`

```
   CURL_TS_DATA = 0,
   CURL_TS_IAC,
   CURL_TS_WILL,
```

[↑ Back to docs](telnet_c_docs.md)

### `INFO`

```
        break;
      case CURL_TELQUAL_INFO:
        infof(data, " INFO/REPLY");
```

[↑ Back to docs](telnet_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Ignore`

```
        startskipping();
        break;   /* Ignore \0 after CR */
      }
```

[↑ Back to docs](telnet_c_docs.md)

### `Init`

```

  /* Init suboptions */
  CURL_SB_CLEAR(tn);
```

[↑ Back to docs](telnet_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](telnet_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_TELNET

```

[↑ Back to docs](telnet_c_docs.md)

### `ignore`

```
         to do so (it might forces the server to close
         the connection). Hence, we ignore ECHO in the
         negotiate function
```

[↑ Back to docs](telnet_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `inbuf`

```
CURLcode telrcv(struct Curl_easy *data,
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);   ...
```

[↑ Back to docs](telnet_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](telnet_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `infile`

```
  else {
    /* really using fread, so infile is a FILE* */
    pfd[1].fd = fileno((FILE *)data->state.in);
```

[↑ Back to docs](telnet_c_docs.md)

### `infinite`

```
             * not doubled, and really the IAC SE was left off, we could get
             * into an infinite loop here. So, instead, we terminate the
...
```

[↑ Back to docs](telnet_c_docs.md)

### `infof`

```
      if(CURL_TELCMD_OK(option))
        infof(data, "%s IAC %s", direction, CURL_TELCMD(option));
      else
```

[↑ Back to docs](telnet_c_docs.md)

### `information`

```

  /* Set the subnegotiation fields to send information
    just after negotiation passed (do/will)
```

[↑ Back to docs](telnet_c_docs.md)

### `init_telnet`

```
static
CURLcode init_telnet(struct Curl_easy *data)
{
```

[↑ Back to docs](telnet_c_docs.md)

### `initialized`

```

     Default values are (0,0) initialized by calloc.
     According to the RFC1013 it is valid:
```

[↑ Back to docs](telnet_c_docs.md)

### `input`

```
    if(pfd[1].fd < 0) {
      failf(data, "cannot read input");
      result = CURLE_RECV_ERROR;
```

[↑ Back to docs](telnet_c_docs.md)

### `inserted`

```
             * Several things may have happened. An IAC was not doubled, the
             * IAC SE was left off, or another option got inserted into t...
```

[↑ Back to docs](telnet_c_docs.md)

### `instead`

```
             * not doubled, and really the IAC SE was left off, we could get
             * into an infinite loop here. So, instead, we terminate the
...
```

[↑ Back to docs](telnet_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `interval_ms`

```
#else
  timediff_t interval_ms;
  struct pollfd pfd[2];
```

[↑ Back to docs](telnet_c_docs.md)

### `into`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define printoption(a,b,c,d)  Curl_nop_stmt
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `is_fread_set`

```
  if(GetFileType(stdin_handle) == FILE_TYPE_PIPE ||
     data->set.is_fread_set) {
    /* Do not wait for stdin_handle, just wait for event_handle */
```

[↑ Back to docs](telnet_c_docs.md)


## J

### `just`

```
  /* Set the subnegotiation fields to send information
    just after negotiation passed (do/will)

```

[↑ Back to docs](telnet_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Keep`

```

  /* Keep on listening and act on events */
  while(keepon) {
```

[↑ Back to docs](telnet_c_docs.md)

### `keepon`

```
  struct curltime now;
  bool keepon = TRUE;
  char buffer[4*1024];
```

[↑ Back to docs](telnet_c_docs.md)

### `known`

```
  Curl_dyn_init(&tn->out, 0xffff);
  data->req.p.telnet = tn; /* make us known */

```

[↑ Back to docs](telnet_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Look`

```
 *
 * Look at the sub-option buffer, and try to be helpful to the other
 * side.
```

[↑ Back to docs](telnet_c_docs.md)

### `Loop`

```
        result = Curl_xfer_recv(data, buffer, sizeof(buffer), &nread);
        /* read would have blocked. Loop again */
        if(result == CURLE_AG...
```

[↑ Back to docs](telnet_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](telnet_c_docs.md)

### `left`

```
             * Several things may have happened. An IAC was not doubled, the
             * IAC SE was left off, or another option got inserted into t...
```

[↑ Back to docs](telnet_c_docs.md)

### `len`

```
                     int direction, unsigned char *pointer,
                     size_t length);
static void suboption(struct Curl_easy *data);
```

[↑ Back to docs](telnet_c_docs.md)

### `length`

```
                     int direction, unsigned char *pointer,
                     size_t length);
static void suboption(struct Curl_easy *data);
```

[↑ Back to docs](telnet_c_docs.md)

### `less`

```
#include "strcase.h"
#include "warnless.h"

```

[↑ Back to docs](telnet_c_docs.md)

### `libcurl`

```

  /* To be compliant with previous releases of libcurl
     we enable this option by default. This behavior
```

[↑ Back to docs](telnet_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `like`

```
           otherwise do not. We do not want to speak telnet with
           non-telnet servers, like POP or SMTP. */
        if(tn->please_negotiate &...
```

[↑ Back to docs](telnet_c_docs.md)

### `line`

```
  /* Add the username as an environment variable if it
     was given on the command line */
  if(data->state.aptr.user) {
```

[↑ Back to docs](telnet_c_docs.md)

### `list`

```
  TelnetReceive telrcv_state;
  struct curl_slist *telnet_vars;    /* Environment variables */
  struct dynbuf out;                 /* output buffer *...
```

[↑ Back to docs](telnet_c_docs.md)

### `listen`

```

  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
```

[↑ Back to docs](telnet_c_docs.md)

### `listening`

```

  /* Keep on listening and act on events */
  while(keepon) {
```

[↑ Back to docs](telnet_c_docs.md)

### `little`

```
    CURL_SB_ACCUM(tn, CURL_TELOPT_NAWS);
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according ...
```

[↑ Back to docs](telnet_c_docs.md)

### `long`

```
          char *p;
          unsigned long x = strtoul(arg, &p, 10);
          unsigned long y = 0;
```

[↑ Back to docs](telnet_c_docs.md)

### `looking`

```
   CURL_TS_SB,   /* sub-option collection */
   CURL_TS_SE   /* looking for sub-option end */
} TelnetReceive;
```

[↑ Back to docs](telnet_c_docs.md)

### `loop`

```
             * not doubled, and really the IAC SE was left off, we could get
             * into an infinite loop here. So, instead, we terminate the
...
```

[↑ Back to docs](telnet_c_docs.md)


## M

### `Make`

```
  while(!result && total_written < outlen) {
    /* Make sure socket is writable to avoid EWOULDBLOCK condition */
    struct pollfd pfd[1];
```

[↑ Back to docs](telnet_c_docs.md)

### `make`

```
  Curl_dyn_init(&tn->out, 0xffff);
  data->req.p.telnet = tn; /* make us known */

```

[↑ Back to docs](telnet_c_docs.md)

### `mark`

```
#endif
  /* mark this as "no further transfer wanted" */
  Curl_xfer_setup_nop(data);
```

[↑ Back to docs](telnet_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `means`

```
     A value equal to zero is acceptable for the width (or height),
         and means that no character width (or height) is being sent.
         In ...
```

[↑ Back to docs](telnet_c_docs.md)

### `memchr`

```

  if(memchr(buffer, CURL_IAC, nread)) {
    /* only use the escape buffer when necessary */
```

[↑ Back to docs](telnet_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](telnet_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `method`

```

  /* If stdin_handle is a pipe, use PeekNamedPipe() method to check it,
     else use the old WaitForMultipleObjects() way */
```

[↑ Back to docs](telnet_c_docs.md)

### `might`

```
         but it is not necessary to request the server
         to do so (it might forces the server to close
         the connection). Hence, we igno...
```

[↑ Back to docs](telnet_c_docs.md)

### `milliseconds`

```
    obj_count = 1;
    /* Check stdin_handle per 100 milliseconds */
    wait_timeout = 100;
```

[↑ Back to docs](telnet_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `more`

```
  telnet_done,                          /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](telnet_c_docs.md)

### `msnprintf`

```
    }
    msnprintf(buffer, sizeof(buffer), "USER,%s", data->conn->user);
    beg = curl_slist_append(tn->telnet_vars, buffer);
```

[↑ Back to docs](telnet_c_docs.md)

### `must`

```

  /* We must allow the server to echo what we sent
         but it is not necessary to request the server
```

[↑ Back to docs](telnet_c_docs.md)


## N

### `NAME`

```
        break;
      case CURL_TELQUAL_NAME:
        infof(data, " NAME");
```

[↑ Back to docs](telnet_c_docs.md)

### `NAWS`

```
  char subopt_xdisploc[128];         /* Set with suboption XDISPLOC */
  unsigned short subopt_wsx;         /* Set with suboption NAWS */
  unsigned s...
```

[↑ Back to docs](telnet_c_docs.md)

### `NEW_ENV`

```
      case CURL_TELOPT_XDISPLOC:
      case CURL_TELOPT_NEW_ENVIRON:
      case CURL_TELOPT_NAWS:
```

[↑ Back to docs](telnet_c_docs.md)

### `NULL`

```
  "telnet",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  telnet_do,                      ...
```

[↑ Back to docs](telnet_c_docs.md)

### `Negotiate`

```

        /* Negotiate if the peer has started negotiating,
           otherwise do not. We do not want to speak telnet with
```

[↑ Back to docs](telnet_c_docs.md)

### `Number`

```
                const unsigned char *inbuf, /* Data received from socket */
                ssize_t count);             /* Number of bytes received */...
```

[↑ Back to docs](telnet_c_docs.md)

### `necessary`

```
  /* We must allow the server to echo what we sent
         but it is not necessary to request the server
         to do so (it might forces the serve...
```

[↑ Back to docs](telnet_c_docs.md)

### `negotiate`

```

static void negotiate(struct Curl_easy *data);
static void send_negotiation(struct Curl_easy *data, int cmd, int option);
```

[↑ Back to docs](telnet_c_docs.md)

### `negotiating`

```
      case CURL_EMPTY:
        /* Already negotiating for CURL_YES, queue the request */
        tn->himq[option] = CURL_OPPOSITE;
```

[↑ Back to docs](telnet_c_docs.md)

### `negotiation`

```
static void negotiate(struct Curl_easy *data);
static void send_negotiation(struct Curl_easy *data, int cmd, int option);
static void set_local_option...
```

[↑ Back to docs](telnet_c_docs.md)

### `net`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `network`

```
    /* We must deal either with little or big endian processors */
    /* Window size must be sent according to the 'network order' */
    x = htons(t...
```

[↑ Back to docs](telnet_c_docs.md)

### `never`

```
      case -1:                    /* error, abort writing */
      case 0:                     /* timeout (will never happen) */
        result = CURL...
```

[↑ Back to docs](telnet_c_docs.md)

### `newstate`

```
static void set_local_option(struct Curl_easy *data,
                             int option, int newstate);
static void set_remote_option(struct Curl...
```

[↑ Back to docs](telnet_c_docs.md)

### `next`

```

  for(head = data->set.telnet_options; head && !result; head = head->next) {
    size_t olen;
```

[↑ Back to docs](telnet_c_docs.md)

### `non`

```
#endif
static bool str_is_nonascii(const char *str)
{
```

[↑ Back to docs](telnet_c_docs.md)

### `not`

```
  /* We must allow the server to echo what we sent
         but it is not necessary to request the server
         to do so (it might forces the serve...
```

[↑ Back to docs](telnet_c_docs.md)

### `now`

```
  Curl_dyn_init(&tn->out, 0xffff);
  data->req.p.telnet = tn; /* make us known */

```

[↑ Back to docs](telnet_c_docs.md)

### `nread`

```
static CURLcode send_telnet_data(struct Curl_easy *data,
                                 char *buffer, ssize_t nread);

```

[↑ Back to docs](telnet_c_docs.md)

### `number`

```

          /* fall through with number of bytes read */
          readfile_read = (DWORD)n;
```

[↑ Back to docs](telnet_c_docs.md)


## O

### `obj_count`

```
  HANDLE objs[2];
  DWORD  obj_count;
  DWORD  wait_timeout;
```

[↑ Back to docs](telnet_c_docs.md)

### `object`

```

  /* First, create a sockets event object */
  event_handle = WSACreateEvent();
```

[↑ Back to docs](telnet_c_docs.md)

### `objects`

```

  /* Create the list of objects to wait for */
  objs[0] = event_handle;
```

[↑ Back to docs](telnet_c_docs.md)

### `objs`

```
  HANDLE stdin_handle;
  HANDLE objs[2];
  DWORD  obj_count;
```

[↑ Back to docs](telnet_c_docs.md)

### `off`

```
             * Several things may have happened. An IAC was not doubled, the
             * IAC SE was left off, or another option got inserted into t...
```

[↑ Back to docs](telnet_c_docs.md)

### `old`

```
  /* If stdin_handle is a pipe, use PeekNamedPipe() method to check it,
     else use the old WaitForMultipleObjects() way */
  if(GetFileType(stdin_h...
```

[↑ Back to docs](telnet_c_docs.md)

### `olen`

```
  for(head = data->set.telnet_options; head && !result; head = head->next) {
    size_t olen;
    char *option = head->data;
```

[↑ Back to docs](telnet_c_docs.md)

### `only`

```
            /*
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC w...
```

[↑ Back to docs](telnet_c_docs.md)

### `operating`

```
         In this case, the width (or height) that will be assumed by the
         Telnet server is operating system specific (it will probably be
    ...
```

[↑ Back to docs](telnet_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)

### `option`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define printoption(a,b,c,d)  Curl_nop_stmt
#endif
```

[↑ Back to docs](telnet_c_docs.md)

### `options`

```

  /* suboptions */
  unsigned char subbuffer[SUBBUFSIZE];
```

[↑ Back to docs](telnet_c_docs.md)


## P

### `POLLIN`

```
  pfd[0].fd = sockfd;
  pfd[0].events = POLLIN;

```

[↑ Back to docs](telnet_c_docs.md)

### `POLLOUT`

```
    pfd[0].fd = conn->sock[FIRSTSOCKET];
    pfd[0].events = POLLOUT;
    switch(Curl_poll(pfd, 1, -1)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `POP`

```
           otherwise do not. We do not want to speak telnet with
           non-telnet servers, like POP or SMTP. */
        if(tn->please_negotiate &...
```

[↑ Back to docs](telnet_c_docs.md)

### `PORT_TELNET`

```
  ZERO_NULL,                            /* attach connection */
  PORT_TELNET,                          /* defport */
  CURLPROTO_TELNET,             ...
```

[↑ Back to docs](telnet_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_TELNET,                     /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](telnet_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_TELNET,                     /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](telnet_c_docs.md)

### `PeekNamedPipe`

```

  /* If stdin_handle is a pipe, use PeekNamedPipe() method to check it,
     else use the old WaitForMultipleObjects() way */
```

[↑ Back to docs](telnet_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](telnet_c_docs.md)


## R

### `RCVD`

```
    if(direction) {
      infof(data, "%s IAC SB ", (direction == '<')? "RCVD":"SENT");
      if(length >= 3) {
```

[↑ Back to docs](telnet_c_docs.md)

### `REPLY`

```
      case CURL_TELQUAL_INFO:
        infof(data, " INFO/REPLY");
        break;
```

[↑ Back to docs](telnet_c_docs.md)

### `RFC`

```

/* For negotiation compliant to RFC 1143 */
#define CURL_NO          0
```

[↑ Back to docs](telnet_c_docs.md)

### `RFC1013`

```
     Default values are (0,0) initialized by calloc.
     According to the RFC1013 it is valid:
     A value equal to zero is acceptable for the width...
```

[↑ Back to docs](telnet_c_docs.md)

### `ReadFile`

```

          if(!ReadFile(stdin_handle, buffer, buf_size,
                       &readfile_read, NULL)) {
```

[↑ Back to docs](telnet_c_docs.md)


## S

### `SEND`

```
        break;
      case CURL_TELQUAL_SEND:
        infof(data, " SEND");
```

[↑ Back to docs](telnet_c_docs.md)

### `SENT`

```

  printoption(data, "SENT", cmd, option);
}
```

[↑ Back to docs](telnet_c_docs.md)

### `SMTP`

```
           otherwise do not. We do not want to speak telnet with
           non-telnet servers, like POP or SMTP. */
        if(tn->please_negotiate &...
```

[↑ Back to docs](telnet_c_docs.md)

### `SOCKERRNO`

```
  if(bytes_written < 0) {
    int err = SOCKERRNO;
    failf(data,"Sending data failed (%d)",err);
```

[↑ Back to docs](telnet_c_docs.md)

### `SOCKET_ERROR`

```
  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
    WSACloseEvent...
```

[↑ Back to docs](telnet_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `STD_INPUT_HANDLE`

```
  /* The get the Windows file handle for stdin */
  stdin_handle = GetStdHandle(STD_INPUT_HANDLE);

```

[↑ Back to docs](telnet_c_docs.md)

### `SUBBUFSIZE`

```

#define SUBBUFSIZE 512

```

[↑ Back to docs](telnet_c_docs.md)

### `SUBOPTION`

```

            printoption(data, "In SUBOPTION processing, RCVD", CURL_IAC, c);
            suboption(data);   /* handle sub-option */
```

[↑ Back to docs](telnet_c_docs.md)

### `Seems`

```
           * Is this the telnet test server not shutting down the socket
           * in a clean way? Seems to be timing related, happens more
       ...
```

[↑ Back to docs](telnet_c_docs.md)

### `Send`

```
    int err = SOCKERRNO;
    failf(data,"Sending data failed (%d)",err);
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `Sending`

```
    int err = SOCKERRNO;
    failf(data,"Sending data failed (%d)",err);
  }
```

[↑ Back to docs](telnet_c_docs.md)

### `Set`

```
  int subnegotiation[256];
  char subopt_ttype[32];             /* Set with suboption TTYPE */
  char subopt_xdisploc[128];         /* Set with subopt...
```

[↑ Back to docs](telnet_c_docs.md)

### `Several`

```
             * This is an error. We only expect to get "IAC IAC" or "IAC SE".
             * Several things may have happened. An IAC was not doubled,...
```

[↑ Back to docs](telnet_c_docs.md)

### `Since`

```
#ifdef USE_WINSOCK
  /* We want to wait for both stdin and the socket. Since
  ** the select() function in winsock only works on sockets
```

[↑ Back to docs](telnet_c_docs.md)

### `Size`

```
      case 2:
        /* Window Size */
        if(strncasecompare(option, "WS", 2)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](telnet_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](telnet_c_docs.md)

### `Syntax`

```
          if(!y) {
            failf(data, "Syntax error in telnet option: %s", head->data);
            result = CURLE_SETOPT_OPTION_SYNTAX;
```

[↑ Back to docs](telnet_c_docs.md)


## T

### `TELNET`

```

#ifndef CURL_DISABLE_TELNET

```

[↑ Back to docs](telnet_c_docs.md)

### `TERMINAL`

```
         based upon the terminal type information that may have been sent
         using the TERMINAL TYPE Telnet option). */
  tn->subnegotiation[CUR...
```

[↑ Back to docs](telnet_c_docs.md)

### `TODO`

```
          keepon = FALSE;
          /* TODO: in test 1452, macOS sees a ECONNRESET sometimes?
           * Is this the telnet test server not shutting...
```

[↑ Back to docs](telnet_c_docs.md)

### `TRUE`

```
    if(c & 0x80)
      return TRUE;

```

[↑ Back to docs](telnet_c_docs.md)

### `TTYPE`

```
  int subnegotiation[256];
  char subopt_ttype[32];             /* Set with suboption TTYPE */
  char subopt_xdisploc[128];         /* Set with subopt...
```

[↑ Back to docs](telnet_c_docs.md)

### `TYPE`

```
  int subnegotiation[256];
  char subopt_ttype[32];             /* Set with suboption TTYPE */
  char subopt_xdisploc[128];         /* Set with subopt...
```

[↑ Back to docs](telnet_c_docs.md)

### `Tell`

```

  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
```

[↑ Back to docs](telnet_c_docs.md)

### `Telnet`

```
/*
 * Telnet receiver states for fsm
 */
```

[↑ Back to docs](telnet_c_docs.md)

### `TelnetReceive`

```
   CURL_TS_SE   /* looking for sub-option end */
} TelnetReceive;

```

[↑ Back to docs](telnet_c_docs.md)

### `Terminal`

```
      case 5:
        /* Terminal type */
        if(strncasecompare(option, "TTYPE", 5)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](telnet_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](telnet_c_docs.md)

### `Time`

```
      if(Curl_timediff(now, conn->created) >= data->set.timeout) {
        failf(data, "Time-out");
        result = CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](telnet_c_docs.md)


## U

### `USER`

```
    }
    msnprintf(buffer, sizeof(buffer), "USER,%s", data->conn->user);
    beg = curl_slist_append(tn->telnet_vars, buffer);
```

[↑ Back to docs](telnet_c_docs.md)

### `USE_WINSOCK`

```
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
#ifdef USE_WINSOCK
  WSAEVENT event_handle;
```

[↑ Back to docs](telnet_c_docs.md)

### `Unknown`

```
      default:
        failf(data, "Unknown telnet option %s", head->data);
        result = CURLE_UNKNOWN_OPTION;
```

[↑ Back to docs](telnet_c_docs.md)


## W

### `WAIT_OBJECT_0`

```

    case WAIT_OBJECT_0 + 1:
    {
```

[↑ Back to docs](telnet_c_docs.md)

### `WAIT_TIMEOUT`

```

    case WAIT_TIMEOUT:
    {
```

[↑ Back to docs](telnet_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](telnet_c_docs.md)

### `WILL`

```
   CURL_TS_IAC,
   CURL_TS_WILL,
   CURL_TS_WONT,
```

[↑ Back to docs](telnet_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](telnet_c_docs.md)

### `WONT`

```
   CURL_TS_WILL,
   CURL_TS_WONT,
   CURL_TS_DO,
```

[↑ Back to docs](telnet_c_docs.md)

### `WSACloseEvent`

```
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
    WSACloseEvent(event_handle);
    return CURLE_OK;
```

[↑ Back to docs](telnet_c_docs.md)

### `WSACreateEvent`

```
  /* First, create a sockets event object */
  event_handle = WSACreateEvent();
  if(event_handle == WSA_INVALID_EVENT) {
```

[↑ Back to docs](telnet_c_docs.md)

### `WSAEVENT`

```
#ifdef USE_WINSOCK
  WSAEVENT event_handle;
  WSANETWORKEVENTS events;
```

[↑ Back to docs](telnet_c_docs.md)

### `WSAEnumNetworkEvents`

```
      events.lNetworkEvents = 0;
      if(WSAEnumNetworkEvents(sockfd, event_handle, &events) == SOCKET_ERROR) {
        err = SOCKERRNO;
```

[↑ Back to docs](telnet_c_docs.md)

### `WSAEventSelect`

```
  /* Tell winsock what events we want to listen to */
  if(WSAEventSelect(sockfd, event_handle, FD_READ|FD_CLOSE) == SOCKET_ERROR) {
    WSACloseEvent...
```

[↑ Back to docs](telnet_c_docs.md)

### `WSANETWORKEVENTS`

```
  WSAEVENT event_handle;
  WSANETWORKEVENTS events;
  HANDLE stdin_handle;
```

[↑ Back to docs](telnet_c_docs.md)

### `WSA_INVALID_EVENT`

```
  event_handle = WSACreateEvent();
  if(event_handle == WSA_INVALID_EVENT) {
    failf(data, "WSACreateEvent failed (%d)", SOCKERRNO);
```

[↑ Back to docs](telnet_c_docs.md)

### `WaitForMultipleObjects`

```
  ** the select() function in winsock only works on sockets
  ** we have to use the WaitForMultipleObjects() call.
  */
```

[↑ Back to docs](telnet_c_docs.md)

### `Width`

```
      if(length > 4)
        infof(data, "Width: %d ; Height: %d", (pointer[1]<<8) | pointer[2],
              (pointer[3]<<8) | pointer[4]);
```

[↑ Back to docs](telnet_c_docs.md)

### `Window`

```
      case 2:
        /* Window Size */
        if(strncasecompare(option, "WS", 2)) {
```

[↑ Back to docs](telnet_c_docs.md)

### `Windows`

```

  /* The get the Windows file handle for stdin */
  stdin_handle = GetStdHandle(STD_INPUT_HANDLE);
```

[↑ Back to docs](telnet_c_docs.md)


## X

### `XDISPLOC`

```
  char subopt_ttype[32];             /* Set with suboption TTYPE */
  char subopt_xdisploc[128];         /* Set with suboption XDISPLOC */
  unsigned ...
```

[↑ Back to docs](telnet_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](telnet_c_docs.md)


## Z

### `ZERO_NULL`

```
  "telnet",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  telnet_do,                      ...
```

[↑ Back to docs](telnet_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
