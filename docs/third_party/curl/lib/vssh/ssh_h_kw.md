# Keywords Index: ssh.h

**Source:** `third_party/curl/lib/vssh/ssh.h`
**Total Keywords:** 402

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ssh_h_docs.md)

### `acceptfail`

```
  bool authed;                /* the connection has been authenticated fine */
  bool acceptfail;            /* used by the SFTP_QUOTE (continue if
  ...
```

[↑ Back to docs](ssh_h_docs.md)

### `actions`

```
  int sftp_file_index; /* for async read */
  sftp_attributes readdir_attrs; /* used by the SFTP readdir actions */
  sftp_attributes readdir_link_att...
```

[↑ Back to docs](ssh_h_docs.md)

### `actual`

```
  sshstate nextstate;         /* the state to goto after stopping */
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *qu...
```

[↑ Back to docs](ssh_h_docs.md)

### `actualcode`

```
  sshstate nextstate;         /* the state to goto after stopping */
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *qu...
```

[↑ Back to docs](ssh_h_docs.md)

### `after`

```
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate nextstate;         /* the state to goto after stopping */
  C...
```

[↑ Back to docs](ssh_h_docs.md)

### `agent`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `always`

```
                                 quote command fails) */
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate next...
```

[↑ Back to docs](ssh_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `ask`

```
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
...
```

[↑ Back to docs](ssh_h_docs.md)

### `async`

```
  unsigned sftp_recv_state; /* 0 or 1 */
  int sftp_file_index; /* for async read */
  sftp_attributes readdir_attrs; /* used by the SFTP readdir acti...
```

[↑ Back to docs](ssh_h_docs.md)

### `attempt`

```
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
  SSH_AUTH_AGENT,      /* attempt one key at a time */
  SSH_AUTH_HOST_INI...
```

[↑ Back to docs](ssh_h_docs.md)

### `auth`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `auth_methods`

```
  ssh_key pubkey;
  unsigned int auth_methods;
  ssh_session ssh_session;
```

[↑ Back to docs](ssh_h_docs.md)

### `authed`

```
  char *rsa;                  /* strdup'ed private key file */
  bool authed;                /* the connection has been authenticated fine */
  bool a...
```

[↑ Back to docs](ssh_h_docs.md)

### `authenticated`

```
  char *rsa;                  /* strdup'ed private key file */
  bool authed;                /* the connection has been authenticated fine */
  bool a...
```

[↑ Back to docs](ssh_h_docs.md)

### `authlist`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)


## B

### `backend`

```

/* generic SSH backend functions */
CURLcode Curl_ssh_init(void);
```

[↑ Back to docs](ssh_h_docs.md)

### `banned`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `based`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ssh_h_docs.md)

### `been`

```
  char *rsa;                  /* strdup'ed private key file */
  bool authed;                /* the connection has been authenticated fine */
  bool a...
```

[↑ Back to docs](ssh_h_docs.md)

### `better`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)

### `bits`

```
                                   to/create a directory */
  int orig_waitfor;             /* default READ/WRITE bits wait for */
  char *slash_pos; ...
```

[↑ Back to docs](ssh_h_docs.md)

### `bool`

```
  char *rsa;                  /* strdup'ed private key file */
  bool authed;                /* the connection has been authenticated fine */
  bool a...
```

[↑ Back to docs](ssh_h_docs.md)

### `buffer`

```
void Curl_ssh_cleanup(void);
void Curl_ssh_version(char *buffer, size_t buflen);
void Curl_ssh_attach(struct Curl_easy *data,
```

[↑ Back to docs](ssh_h_docs.md)

### `buflen`

```
void Curl_ssh_cleanup(void);
void Curl_ssh_version(char *buffer, size_t buflen);
void Curl_ssh_attach(struct Curl_easy *data,
```

[↑ Back to docs](ssh_h_docs.md)

### `build`

```
#else
/* use build-time if runtime not possible */
#define CURL_LIBSSH2_VERSION LIBSSH2_VERSION
```

[↑ Back to docs](ssh_h_docs.md)

### `builds`

```
#else
/* for non-SSH builds */
#define Curl_ssh_cleanup()
```

[↑ Back to docs](ssh_h_docs.md)

### `byte`

```
  word32 handleSz;
  byte handle[WOLFSSH_MAX_HANDLE];
  curl_off_t offset;
```

[↑ Back to docs](ssh_h_docs.md)


## C

### `CONNECT`

```

  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
```

[↑ Back to docs](ssh_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  /* for HTTPS proxy storage */
```

[↑ Back to docs](ssh_h_docs.md)

### `CURL_LIBSSH2_VERSION`

```
/* get it runtime if possible */
#define CURL_LIBSSH2_VERSION libssh2_version(0)
#else
```

[↑ Back to docs](ssh_h_docs.md)

### `CURLcode`

```
  sshstate nextstate;         /* the state to goto after stopping */
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *qu...
```

[↑ Back to docs](ssh_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_easy`

```
/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything ...
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_scp;
extern const struct Curl_handler Curl_handler_sftp;
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_handler_scp`

```

extern const struct Curl_handler Curl_handler_scp;
extern const struct Curl_handler Curl_handler_sftp;
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_handler_sftp`

```
extern const struct Curl_handler Curl_handler_scp;
extern const struct Curl_handler Curl_handler_sftp;

```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_recv`

```
  /* for HTTPS proxy storage */
  Curl_recv *tls_recv;
  Curl_send *tls_send;
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_send`

```
  Curl_recv *tls_recv;
  Curl_send *tls_send;
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_ssh_attach`

```
void Curl_ssh_version(char *buffer, size_t buflen);
void Curl_ssh_attach(struct Curl_easy *data,
                     struct connectdata *conn);
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_ssh_cleanup`

```
CURLcode Curl_ssh_init(void);
void Curl_ssh_cleanup(void);
void Curl_ssh_version(char *buffer, size_t buflen);
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_ssh_init`

```
/* generic SSH backend functions */
CURLcode Curl_ssh_init(void);
void Curl_ssh_cleanup(void);
```

[↑ Back to docs](ssh_h_docs.md)

### `Curl_ssh_version`

```
void Curl_ssh_cleanup(void);
void Curl_ssh_version(char *buffer, size_t buflen);
void Curl_ssh_attach(struct Curl_easy *data,
```

[↑ Back to docs](ssh_h_docs.md)

### `change`

```
                                 quote command fails) */
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate next...
```

[↑ Back to docs](ssh_h_docs.md)

### `channel`

```
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle */
  LIBSSH2_SFTP *sftp_sess...
```

[↑ Back to docs](ssh_h_docs.md)

### `char`

```
struct SSHPROTO {
  char *path;                  /* the path we operate on */
#ifdef USE_LIBSSH2
```

[↑ Back to docs](ssh_h_docs.md)

### `code`

```
  sshstate nextstate;         /* the state to goto after stopping */
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *qu...
```

[↑ Back to docs](ssh_h_docs.md)

### `come`

```
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
...
```

[↑ Back to docs](ssh_h_docs.md)

### `command`

```
  bool acceptfail;            /* used by the SFTP_QUOTE (continue if
                                 quote command fails) */
  sshstate state;       ...
```

[↑ Back to docs](ssh_h_docs.md)

### `common`

```

  /* common */
  const char *passphrase;     /* pass-phrase to use */
```

[↑ Back to docs](ssh_h_docs.md)

### `configure`

```
/* Feature detection based on version numbers to better work with
   non-configure platforms */

```

[↑ Back to docs](ssh_h_docs.md)

### `conn`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `connect`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `connectdata`

```

/* ssh_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ssh_h_docs.md)

### `connection`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `const`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `continue`

```
  bool authed;                /* the connection has been authenticated fine */
  bool acceptfail;            /* used by the SFTP_QUOTE (continue if
  ...
```

[↑ Back to docs](ssh_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `counter`

```

  int secondCreateDirs;         /* counter use by the code to see if the
                                   second attempt has been made to change
```

[↑ Back to docs](ssh_h_docs.md)

### `create`

```
                                   second attempt has been made to change
                                   to/create a directory */
  int orig_waitf...
```

[↑ Back to docs](ssh_h_docs.md)

### `ctx`

```
  WOLFSSH *ssh_session;
  WOLFSSH_CTX *ctx;
  word32 handleSz;
```

[↑ Back to docs](ssh_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `curl_off_t`

```
  byte handle[WOLFSSH_MAX_HANDLE];
  curl_off_t offset;
#endif /* USE_LIBSSH */
```

[↑ Back to docs](ssh_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ssh_h_docs.md)

### `curl_slist`

```
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /*...
```

[↑ Back to docs](ssh_h_docs.md)


## D

### `DISCONNECT`

```
  SSH_SFTP_CLOSE,    /* Last state in SFTP-DONE */
  SSH_SFTP_SHUTDOWN, /* First state in SFTP-DISCONNECT */
  SSH_SCP_TRANS_INIT, /* First state in S...
```

[↑ Back to docs](ssh_h_docs.md)

### `DONE`

```
  SSH_AUTH_GSSAPI,
  SSH_AUTH_DONE,
  SSH_SFTP_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `data`

```

/* ssh_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ssh_h_docs.md)

### `default`

```
                                   to/create a directory */
  int orig_waitfor;             /* default READ/WRITE bits wait for */
  char *slash_pos; ...
```

[↑ Back to docs](ssh_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SSH_H
#define HEADER_CURL_SSH_H
/***************************************************************************
```

[↑ Back to docs](ssh_h_docs.md)

### `defined`

```

#if defined(USE_LIBSSH2)
#include <libssh2.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `detection`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)

### `dir`

```
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
  struct dynbuf readdir;
```

[↑ Back to docs](ssh_h_docs.md)

### `directory`

```
                                   second attempt has been made to change
                                   to/create a directory */
  int orig_waitf...
```

[↑ Back to docs](ssh_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ssh_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `doing`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)

### `dynbuf`

```
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
  struct dynbuf readdir;
```

[↑ Back to docs](ssh_h_docs.md)


## E

### `Everything`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `easy`

```
/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything ...
```

[↑ Back to docs](ssh_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `elif`

```
#include <libssh2_sftp.h>
#elif defined(USE_LIBSSH)
#include <libssh/libssh.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `else`

```
#define CURL_LIBSSH2_VERSION libssh2_version(0)
#else
/* use build-time if runtime not possible */
```

[↑ Back to docs](ssh_h_docs.md)

### `end`

```
#include <wolfssh/wolfsftp.h>
#endif

```

[↑ Back to docs](ssh_h_docs.md)

### `endif`

```
#include <wolfssh/wolfsftp.h>
#endif

```

[↑ Back to docs](ssh_h_docs.md)

### `entire`

```
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
...
```

[↑ Back to docs](ssh_h_docs.md)

### `enum`

```
 ***************************************************************************/
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say ther...
```

[↑ Back to docs](ssh_h_docs.md)

### `error`

```
  sshstate nextstate;         /* the state to goto after stopping */
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *qu...
```

[↑ Back to docs](ssh_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_scp;
extern const struct Curl_handler Curl_handler_sftp;
```

[↑ Back to docs](ssh_h_docs.md)


## F

### `Feature`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)

### `First`

```

  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
```

[↑ Back to docs](ssh_h_docs.md)

### `fails`

```
  bool acceptfail;            /* used by the SFTP_QUOTE (continue if
                                 quote command fails) */
  sshstate state;       ...
```

[↑ Back to docs](ssh_h_docs.md)

### `figure`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `fine`

```
#ifndef HEADER_CURL_SSH_H
#define HEADER_CURL_SSH_H
/***************************************************************************
```

[↑ Back to docs](ssh_h_docs.md)

### `for`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `from`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `functions`

```

/* generic SSH backend functions */
CURLcode Curl_ssh_init(void);
```

[↑ Back to docs](ssh_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ssh_h_docs.md)


## G

### `generic`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)

### `get`

```
#ifdef HAVE_LIBSSH2_VERSION
/* get it runtime if possible */
#define CURL_LIBSSH2_VERSION libssh2_version(0)
```

[↑ Back to docs](ssh_h_docs.md)

### `goto`

```
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate nextstate;         /* the state to goto after stopping */
  C...
```

[↑ Back to docs](ssh_h_docs.md)


## H

### `HAVE_LIBSSH2_AGENT_API`

```

#ifdef HAVE_LIBSSH2_AGENT_API
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_EXIT`

```
#define HAVE_LIBSSH2_INIT 1
#define HAVE_LIBSSH2_EXIT 1
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_INIT`

```
#if LIBSSH2_VERSION_NUM >= 0x010205
#define HAVE_LIBSSH2_INIT 1
#define HAVE_LIBSSH2_EXIT 1
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_KNOWNHOST_API`

```

  /* note that HAVE_LIBSSH2_KNOWNHOST_API is a define set in the libssh2.h
     header */
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_KNOWNHOST_CHECKP`

```
#if LIBSSH2_VERSION_NUM >= 0x010206
#define HAVE_LIBSSH2_KNOWNHOST_CHECKP 1
#define HAVE_LIBSSH2_SCP_SEND64 1
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_SCP_SEND64`

```
#define HAVE_LIBSSH2_KNOWNHOST_CHECKP 1
#define HAVE_LIBSSH2_SCP_SEND64 1
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_SESSION_HANDSHAKE`

```
#if LIBSSH2_VERSION_NUM >= 0x010208
#define HAVE_LIBSSH2_SESSION_HANDSHAKE 1
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_SFTP_SEEK64`

```
#if LIBSSH2_VERSION_NUM >= 0x010000
#define HAVE_LIBSSH2_SFTP_SEEK64 1
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `HAVE_LIBSSH2_VERSION`

```
#if LIBSSH2_VERSION_NUM >= 0x010100
#define HAVE_LIBSSH2_VERSION 1
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `HEADER_CURL_SSH_H`

```
#ifndef HEADER_CURL_SSH_H
#define HEADER_CURL_SSH_H
```

[↑ Back to docs](ssh_h_docs.md)

### `HTTPS`

```
#ifndef CURL_DISABLE_PROXY
  /* for HTTPS proxy storage */
  Curl_recv *tls_recv;
```

[↑ Back to docs](ssh_h_docs.md)

### `HandleData`

```

/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
```

[↑ Back to docs](ssh_h_docs.md)

### `Here`

```

  /* Here's a set of struct members used by the SFTP_READDIR state */
  LIBSSH2_SFTP_ATTRIBUTES readdir_attrs;
```

[↑ Back to docs](ssh_h_docs.md)

### `handle`

```
/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything ...
```

[↑ Back to docs](ssh_h_docs.md)

### `has`

```
  char *rsa;                  /* strdup'ed private key file */
  bool authed;                /* the connection has been authenticated fine */
  bool a...
```

[↑ Back to docs](ssh_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `header`

```
  /* note that HAVE_LIBSSH2_KNOWNHOST_API is a define set in the libssh2.h
     header */
#ifdef HAVE_LIBSSH2_KNOWNHOST_API
```

[↑ Back to docs](ssh_h_docs.md)

### `home`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)

### `homedir`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)

### `hostkey`

```
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
  SSH_AUTHLIST,
```

[↑ Back to docs](ssh_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ssh_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `ifdef`

```
  char *path;                  /* the path we operate on */
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
```

[↑ Back to docs](ssh_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SSH_H
#define HEADER_CURL_SSH_H
```

[↑ Back to docs](ssh_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ssh_h_docs.md)

### `initialize`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `int`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `kbd_state`

```
/* our variables */
  unsigned kbd_state; /* 0 or 1 */
  ssh_key privkey;
```

[↑ Back to docs](ssh_h_docs.md)

### `key`

```
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
  SSH_AUTHLIST,
```

[↑ Back to docs](ssh_h_docs.md)


## L

### `LIBSSH2_AGENT`

```

#ifdef HAVE_LIBSSH2_AGENT_API
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_CHANNEL`

```
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle */
  LIBSSH2_SFTP *sftp_sess...
```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_KNOWNHOSTS`

```
#ifdef HAVE_LIBSSH2_KNOWNHOST_API
  LIBSSH2_KNOWNHOSTS *kh;
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_SESSION`

```
#elif defined(USE_LIBSSH2)
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle *...
```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_SFTP`

```

  LIBSSH2_SFTP_ATTRIBUTES quote_attrs; /* used by the SFTP_QUOTE state */

```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_SFTP_ATTRIBUTES`

```

  LIBSSH2_SFTP_ATTRIBUTES quote_attrs; /* used by the SFTP_QUOTE state */

```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_SFTP_HANDLE`

```
  LIBSSH2_SFTP *sftp_session;   /* SFTP handle */
  LIBSSH2_SFTP_HANDLE *sftp_handle;

```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_VERSION`

```

#if !defined(LIBSSH2_VERSION_NUM) || (LIBSSH2_VERSION_NUM < 0x001000)
#  error "SCP/SFTP protocols require libssh2 0.16 or later"
```

[↑ Back to docs](ssh_h_docs.md)

### `LIBSSH2_VERSION_NUM`

```

#if !defined(LIBSSH2_VERSION_NUM) || (LIBSSH2_VERSION_NUM < 0x001000)
#  error "SCP/SFTP protocols require libssh2 0.16 or later"
```

[↑ Back to docs](ssh_h_docs.md)

### `Last`

```
  SSH_SFTP_INIT,
  SSH_SFTP_REALPATH,   /* Last state in SSH-CONNECT */

```

[↑ Back to docs](ssh_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `List`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `later`

```
#if !defined(LIBSSH2_VERSION_NUM) || (LIBSSH2_VERSION_NUM < 0x001000)
#  error "SCP/SFTP protocols require libssh2 0.16 or later"
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `libssh`

```
#if defined(USE_LIBSSH2)
#include <libssh2.h>
#include <libssh2_sftp.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `libssh2`

```
#if defined(USE_LIBSSH2)
#include <libssh2.h>
#include <libssh2_sftp.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `libssh2_agent_publickey`

```
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
  struct libssh2_agent_publickey *sshagent_identity,
                                ...
```

[↑ Back to docs](ssh_h_docs.md)

### `libssh2_sftp`

```
#include <libssh2.h>
#include <libssh2_sftp.h>
#elif defined(USE_LIBSSH)
```

[↑ Back to docs](ssh_h_docs.md)

### `libssh2_version`

```
/* get it runtime if possible */
#define CURL_LIBSSH2_VERSION libssh2_version(0)
#else
```

[↑ Back to docs](ssh_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `list`

```
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
...
```

[↑ Back to docs](ssh_h_docs.md)


## M

### `machine`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `made`

```
  int secondCreateDirs;         /* counter use by the code to see if the
                                   second attempt has been made to change
   ...
```

[↑ Back to docs](ssh_h_docs.md)

### `managed`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `means`

```
/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything ...
```

[↑ Back to docs](ssh_h_docs.md)

### `members`

```

  /* Here's a set of struct members used by the SFTP_READDIR state */
  LIBSSH2_SFTP_ATTRIBUTES readdir_attrs;
```

[↑ Back to docs](ssh_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `methods`

```
struct ssh_conn {
  const char *authlist;       /* List of auth. methods, managed by libssh2 */

```

[↑ Back to docs](ssh_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)


## N

### `never`

```
  SSH_QUIT,
  SSH_LAST  /* never used */
} sshstate;
```

[↑ Back to docs](ssh_h_docs.md)

### `nextstate`

```
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate nextstate;         /* the state to goto after stopping */
  C...
```

[↑ Back to docs](ssh_h_docs.md)

### `non`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `none`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `not`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `note`

```

  /* note that HAVE_LIBSSH2_KNOWNHOST_API is a define set in the libssh2.h
     header */
```

[↑ Back to docs](ssh_h_docs.md)

### `nothing`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `numbers`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)


## O

### `offset`

```
  byte handle[WOLFSSH_MAX_HANDLE];
  curl_off_t offset;
#endif /* USE_LIBSSH */
```

[↑ Back to docs](ssh_h_docs.md)

### `one`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `operate`

```
struct SSHPROTO {
  char *path;                  /* the path we operate on */
#ifdef USE_LIBSSH2
```

[↑ Back to docs](ssh_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `option`

```
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /*...
```

[↑ Back to docs](ssh_h_docs.md)

### `oriented`

```

/* ssh_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ssh_h_docs.md)

### `orig_waitfor`

```
                                   to/create a directory */
  int orig_waitfor;             /* default READ/WRITE bits wait for */
  char *slash_pos; ...
```

[↑ Back to docs](ssh_h_docs.md)

### `our`

```
  struct dynbuf readdir_buf;
/* our variables */
  unsigned kbd_state; /* 0 or 1 */
```

[↑ Back to docs](ssh_h_docs.md)

### `out`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)


## P

### `Possibly`

```
  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
  SSH_SFTP_QUOTE,
```

[↑ Back to docs](ssh_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ssh_h_docs.md)

### `pageant`

```
#ifdef HAVE_LIBSSH2_AGENT_API
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
  struct libssh2_agent_publickey *sshagent_identity,
```

[↑ Back to docs](ssh_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `pass`

```
  /* common */
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
```

[↑ Back to docs](ssh_h_docs.md)

### `passphrase`

```
  /* common */
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
```

[↑ Back to docs](ssh_h_docs.md)

### `path`

```
struct SSHPROTO {
  char *path;                  /* the path we operate on */
#ifdef USE_LIBSSH2
```

[↑ Back to docs](ssh_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `phase`

```
  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
  /* end of READDIR s...
```

[↑ Back to docs](ssh_h_docs.md)

### `phrase`

```
  /* common */
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
```

[↑ Back to docs](ssh_h_docs.md)

### `platforms`

```
/* Feature detection based on version numbers to better work with
   non-configure platforms */

```

[↑ Back to docs](ssh_h_docs.md)

### `pointers`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)

### `points`

```

  const char *readdir_filename; /* points within readdir_attrs */
  const char *readdir_longentry;
```

[↑ Back to docs](ssh_h_docs.md)

### `possible`

```
#ifdef HAVE_LIBSSH2_VERSION
/* get it runtime if possible */
#define CURL_LIBSSH2_VERSION libssh2_version(0)
```

[↑ Back to docs](ssh_h_docs.md)

### `private`

```
  char *rsa_pub;              /* strdup'ed public key file */
  char *rsa;                  /* strdup'ed private key file */
  bool authed;           ...
```

[↑ Back to docs](ssh_h_docs.md)

### `privkey`

```
  unsigned kbd_state; /* 0 or 1 */
  ssh_key privkey;
  ssh_key pubkey;
```

[↑ Back to docs](ssh_h_docs.md)

### `protocols`

```
#if !defined(LIBSSH2_VERSION_NUM) || (LIBSSH2_VERSION_NUM < 0x001000)
#  error "SCP/SFTP protocols require libssh2 0.16 or later"
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `proxy`

```
#ifndef CURL_DISABLE_PROXY
  /* for HTTPS proxy storage */
  Curl_recv *tls_recv;
```

[↑ Back to docs](ssh_h_docs.md)

### `pubkey`

```
  ssh_key privkey;
  ssh_key pubkey;
  unsigned int auth_methods;
```

[↑ Back to docs](ssh_h_docs.md)

### `public`

```
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
  char *rsa;                  /* ...
```

[↑ Back to docs](ssh_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)


## Q

### `QUOTE`

```

  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `quote`

```

  LIBSSH2_SFTP_ATTRIBUTES quote_attrs; /* used by the SFTP_QUOTE state */

```

[↑ Back to docs](ssh_h_docs.md)

### `quote_attrs`

```

  LIBSSH2_SFTP_ATTRIBUTES quote_attrs; /* used by the SFTP_QUOTE state */

```

[↑ Back to docs](ssh_h_docs.md)

### `quote_item`

```
  CURLcode actualcode;        /* the actual error code */
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /*...
```

[↑ Back to docs](ssh_h_docs.md)

### `quote_path1`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)

### `quote_path2`

```
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote_path2;

```

[↑ Back to docs](ssh_h_docs.md)


## R

### `READ`

```
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
  SSH_SFTP_READDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `READDIR`

```
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
  SSH_SFTP_READDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `read`

```
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
  struct dynbuf readdir;
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir`

```
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
  struct dynbuf readdir;
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_attrs`

```
  /* Here's a set of struct members used by the SFTP_READDIR state */
  LIBSSH2_SFTP_ATTRIBUTES readdir_attrs;
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_buf`

```
  size_t readdir_len;
  struct dynbuf readdir_buf;
/* our variables */
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_filename`

```
  struct dynbuf readdir;
  char *readdir_filename;
  char *readdir_longentry;
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_len`

```
  char *readdir_linkPath;
  size_t readdir_len;
  struct dynbuf readdir_buf;
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_link`

```
#ifdef USE_LIBSSH2
  struct dynbuf readdir_link;
  struct dynbuf readdir;
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_link_attrs`

```
  sftp_attributes readdir_attrs; /* used by the SFTP readdir actions */
  sftp_attributes readdir_link_attrs; /* used by the SFTP readdir actions */
 ...
```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_longentry`

```
  char *readdir_filename;
  char *readdir_longentry;

```

[↑ Back to docs](ssh_h_docs.md)

### `readdir_tmp`

```
  const char *readdir_longentry;
  char *readdir_tmp;
#elif defined(USE_LIBSSH2)
```

[↑ Back to docs](ssh_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `related`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `require`

```
#if !defined(LIBSSH2_VERSION_NUM) || (LIBSSH2_VERSION_NUM < 0x001000)
#  error "SCP/SFTP protocols require libssh2 0.16 or later"
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `rsa`

```
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
  char *rsa;                  /* ...
```

[↑ Back to docs](ssh_h_docs.md)

### `rsa_pub`

```
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
  char *rsa;                  /* ...
```

[↑ Back to docs](ssh_h_docs.md)

### `runtime`

```
#ifdef HAVE_LIBSSH2_VERSION
/* get it runtime if possible */
#define CURL_LIBSSH2_VERSION libssh2_version(0)
```

[↑ Back to docs](ssh_h_docs.md)


## S

### `SCP`

```
  SSH_SFTP_SHUTDOWN, /* First state in SFTP-DISCONNECT */
  SSH_SCP_TRANS_INIT, /* First state in SCP-DO */
  SSH_SCP_UPLOAD_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SFTP`

```
  SSH_AUTH_DONE,
  SSH_SFTP_INIT,
  SSH_SFTP_REALPATH,   /* Last state in SSH-CONNECT */
```

[↑ Back to docs](ssh_h_docs.md)

### `SFTP_CREATE_DIRS`

```
  SSH_SFTP_UPLOAD_INIT,
  SSH_SFTP_CREATE_DIRS_INIT,
  SSH_SFTP_CREATE_DIRS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SFTP_QUOTE`

```

  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `SFTP_READDIR`

```
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
  SSH_SFTP_READDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH`

```
#ifndef HEADER_CURL_SSH_H
#define HEADER_CURL_SSH_H
```

[↑ Back to docs](ssh_h_docs.md)

### `SSHPROTO`

```
   struct. */
struct SSHPROTO {
  char *path;                  /* the path we operate on */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTHLIST`

```
  SSH_HOSTKEY,        /* verify hostkey */
  SSH_AUTHLIST,
  SSH_AUTH_PKEY_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_AGENT`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_AGENT_INIT`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_AGENT_LIST`

```
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_DONE`

```
  SSH_AUTH_GSSAPI,
  SSH_AUTH_DONE,
  SSH_SFTP_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_GSSAPI`

```
  SSH_AUTH_KEY,
  SSH_AUTH_GSSAPI,
  SSH_AUTH_DONE,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_HOST`

```
  SSH_AUTH_AGENT,      /* attempt one key at a time */
  SSH_AUTH_HOST_INIT,
  SSH_AUTH_HOST,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_HOST_INIT`

```
  SSH_AUTH_AGENT,      /* attempt one key at a time */
  SSH_AUTH_HOST_INIT,
  SSH_AUTH_HOST,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_KEY`

```
  SSH_AUTH_HOST,
  SSH_AUTH_KEY_INIT,
  SSH_AUTH_KEY,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_KEY_INIT`

```
  SSH_AUTH_HOST,
  SSH_AUTH_KEY_INIT,
  SSH_AUTH_KEY,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_PASS`

```
  SSH_AUTH_PKEY,
  SSH_AUTH_PASS_INIT,
  SSH_AUTH_PASS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_PASS_INIT`

```
  SSH_AUTH_PKEY,
  SSH_AUTH_PASS_INIT,
  SSH_AUTH_PASS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_PKEY`

```
  SSH_AUTHLIST,
  SSH_AUTH_PKEY_INIT,
  SSH_AUTH_PKEY,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_AUTH_PKEY_INIT`

```
  SSH_AUTHLIST,
  SSH_AUTH_PKEY_INIT,
  SSH_AUTH_PKEY,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_HOSTKEY`

```
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
  SSH_AUTHLIST,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_INIT`

```

  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_LAST`

```
  SSH_QUIT,
  SSH_LAST  /* never used */
} sshstate;
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_NO_STATE`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_QUIT`

```
  SSH_SESSION_FREE,       /* Last state in SCP/SFTP-DISCONNECT */
  SSH_QUIT,
  SSH_LAST  /* never used */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_CHANNEL_FREE`

```
  SSH_SCP_WAIT_CLOSE,
  SSH_SCP_CHANNEL_FREE,   /* Last state in SCP-DONE */
  SSH_SESSION_DISCONNECT, /* First state in SCP-DISCONNECT */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_DONE`

```
  SSH_SCP_DOWNLOAD,
  SSH_SCP_DONE,
  SSH_SCP_SEND_EOF,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_DOWNLOAD`

```
  SSH_SCP_UPLOAD_INIT,
  SSH_SCP_DOWNLOAD_INIT,
  SSH_SCP_DOWNLOAD,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_DOWNLOAD_INIT`

```
  SSH_SCP_UPLOAD_INIT,
  SSH_SCP_DOWNLOAD_INIT,
  SSH_SCP_DOWNLOAD,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_SEND_EOF`

```
  SSH_SCP_DONE,
  SSH_SCP_SEND_EOF,
  SSH_SCP_WAIT_EOF,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_TRANS_INIT`

```
  SSH_SFTP_SHUTDOWN, /* First state in SFTP-DISCONNECT */
  SSH_SCP_TRANS_INIT, /* First state in SCP-DO */
  SSH_SCP_UPLOAD_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_UPLOAD_INIT`

```
  SSH_SCP_TRANS_INIT, /* First state in SCP-DO */
  SSH_SCP_UPLOAD_INIT,
  SSH_SCP_DOWNLOAD_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_WAIT_CLOSE`

```
  SSH_SCP_WAIT_EOF,
  SSH_SCP_WAIT_CLOSE,
  SSH_SCP_CHANNEL_FREE,   /* Last state in SCP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SCP_WAIT_EOF`

```
  SSH_SCP_SEND_EOF,
  SSH_SCP_WAIT_EOF,
  SSH_SCP_WAIT_CLOSE,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SESSION_DISCONNECT`

```
  SSH_SCP_CHANNEL_FREE,   /* Last state in SCP-DONE */
  SSH_SESSION_DISCONNECT, /* First state in SCP-DISCONNECT */
  SSH_SESSION_FREE,       /* Last...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SESSION_FREE`

```
  SSH_SESSION_DISCONNECT, /* First state in SCP-DISCONNECT */
  SSH_SESSION_FREE,       /* Last state in SCP/SFTP-DISCONNECT */
  SSH_QUIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_CLOSE`

```
  SSH_SFTP_DOWNLOAD_STAT, /* Last state in SFTP-DO */
  SSH_SFTP_CLOSE,    /* Last state in SFTP-DONE */
  SSH_SFTP_SHUTDOWN, /* First state in SFTP-D...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_CREATE_DIRS`

```
  SSH_SFTP_UPLOAD_INIT,
  SSH_SFTP_CREATE_DIRS_INIT,
  SSH_SFTP_CREATE_DIRS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_CREATE_DIRS_INIT`

```
  SSH_SFTP_UPLOAD_INIT,
  SSH_SFTP_CREATE_DIRS_INIT,
  SSH_SFTP_CREATE_DIRS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_CREATE_DIRS_MKDIR`

```
  SSH_SFTP_CREATE_DIRS,
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_DOWNLOAD_INIT`

```
  SSH_SFTP_READDIR_DONE,
  SSH_SFTP_DOWNLOAD_INIT,
  SSH_SFTP_DOWNLOAD_STAT, /* Last state in SFTP-DO */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_DOWNLOAD_STAT`

```
  SSH_SFTP_DOWNLOAD_INIT,
  SSH_SFTP_DOWNLOAD_STAT, /* Last state in SFTP-DO */
  SSH_SFTP_CLOSE,    /* Last state in SFTP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_FILETIME`

```
  SSH_SFTP_GETINFO,
  SSH_SFTP_FILETIME,
  SSH_SFTP_TRANS_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_GETINFO`

```
  SSH_SFTP_QUOTE_STATVFS,
  SSH_SFTP_GETINFO,
  SSH_SFTP_FILETIME,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_INIT`

```
  SSH_AUTH_DONE,
  SSH_SFTP_INIT,
  SSH_SFTP_REALPATH,   /* Last state in SSH-CONNECT */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_NEXT_QUOTE`

```
  SSH_SFTP_QUOTE,
  SSH_SFTP_NEXT_QUOTE,
  SSH_SFTP_QUOTE_STAT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_POSTQUOTE_INIT`

```
  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
  SSH_SFTP_QUOTE,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE`

```

  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_INIT`

```

  SSH_SFTP_QUOTE_INIT, /* First state in SFTP-DO */
  SSH_SFTP_POSTQUOTE_INIT, /* (Possibly) First state in SFTP-DONE */
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_MKDIR`

```
  SSH_SFTP_QUOTE_SYMLINK,
  SSH_SFTP_QUOTE_MKDIR,
  SSH_SFTP_QUOTE_RENAME,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_RENAME`

```
  SSH_SFTP_QUOTE_MKDIR,
  SSH_SFTP_QUOTE_RENAME,
  SSH_SFTP_QUOTE_RMDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_RMDIR`

```
  SSH_SFTP_QUOTE_RENAME,
  SSH_SFTP_QUOTE_RMDIR,
  SSH_SFTP_QUOTE_UNLINK,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_SETSTAT`

```
  SSH_SFTP_QUOTE_STAT,
  SSH_SFTP_QUOTE_SETSTAT,
  SSH_SFTP_QUOTE_SYMLINK,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_STAT`

```
  SSH_SFTP_NEXT_QUOTE,
  SSH_SFTP_QUOTE_STAT,
  SSH_SFTP_QUOTE_SETSTAT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_STATVFS`

```
  SSH_SFTP_QUOTE_UNLINK,
  SSH_SFTP_QUOTE_STATVFS,
  SSH_SFTP_GETINFO,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_SYMLINK`

```
  SSH_SFTP_QUOTE_SETSTAT,
  SSH_SFTP_QUOTE_SYMLINK,
  SSH_SFTP_QUOTE_MKDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_QUOTE_UNLINK`

```
  SSH_SFTP_QUOTE_RMDIR,
  SSH_SFTP_QUOTE_UNLINK,
  SSH_SFTP_QUOTE_STATVFS,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_READDIR`

```
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
  SSH_SFTP_READDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_READDIR_BOTTOM`

```
  SSH_SFTP_READDIR_LINK,
  SSH_SFTP_READDIR_BOTTOM,
  SSH_SFTP_READDIR_DONE,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_READDIR_DONE`

```
  SSH_SFTP_READDIR_BOTTOM,
  SSH_SFTP_READDIR_DONE,
  SSH_SFTP_DOWNLOAD_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_READDIR_INIT`

```
  SSH_SFTP_CREATE_DIRS_MKDIR,
  SSH_SFTP_READDIR_INIT,
  SSH_SFTP_READDIR,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_READDIR_LINK`

```
  SSH_SFTP_READDIR,
  SSH_SFTP_READDIR_LINK,
  SSH_SFTP_READDIR_BOTTOM,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_REALPATH`

```
  SSH_SFTP_INIT,
  SSH_SFTP_REALPATH,   /* Last state in SSH-CONNECT */

```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_SHUTDOWN`

```
  SSH_SFTP_CLOSE,    /* Last state in SFTP-DONE */
  SSH_SFTP_SHUTDOWN, /* First state in SFTP-DISCONNECT */
  SSH_SCP_TRANS_INIT, /* First state in S...
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_TRANS_INIT`

```
  SSH_SFTP_FILETIME,
  SSH_SFTP_TRANS_INIT,
  SSH_SFTP_UPLOAD_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_SFTP_UPLOAD_INIT`

```
  SSH_SFTP_TRANS_INIT,
  SSH_SFTP_UPLOAD_INIT,
  SSH_SFTP_CREATE_DIRS_INIT,
```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_STOP`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `SSH_S_STARTUP`

```
  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
```

[↑ Back to docs](ssh_h_docs.md)

### `Secure`

```
#elif defined(USE_LIBSSH2)
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle *...
```

[↑ Back to docs](ssh_h_docs.md)

### `Session`

```
  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
```

[↑ Back to docs](ssh_h_docs.md)

### `Shell`

```
#elif defined(USE_LIBSSH2)
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle *...
```

[↑ Back to docs](ssh_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `say`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `scp_session`

```
  ssh_session ssh_session;
  ssh_scp scp_session;
  sftp_session sftp_session;
```

[↑ Back to docs](ssh_h_docs.md)

### `second`

```

  int secondCreateDirs;         /* counter use by the code to see if the
                                   second attempt has been made to change
```

[↑ Back to docs](ssh_h_docs.md)

### `see`

```

  int secondCreateDirs;         /* counter use by the code to see if the
                                   second attempt has been made to change
```

[↑ Back to docs](ssh_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `session`

```
  unsigned int auth_methods;
  ssh_session ssh_session;
  ssh_scp scp_session;
```

[↑ Back to docs](ssh_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](ssh_h_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ssh_h_docs.md)

### `sftp`

```
#include <libssh2.h>
#include <libssh2_sftp.h>
#elif defined(USE_LIBSSH)
```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_attributes`

```
  int sftp_file_index; /* for async read */
  sftp_attributes readdir_attrs; /* used by the SFTP readdir actions */
  sftp_attributes readdir_link_att...
```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_dir`

```
  sftp_file sftp_file;
  sftp_dir sftp_dir;

```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_file`

```
  sftp_session sftp_session;
  sftp_file sftp_file;
  sftp_dir sftp_dir;
```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_file_index`

```
  unsigned sftp_recv_state; /* 0 or 1 */
  int sftp_file_index; /* for async read */
  sftp_attributes readdir_attrs; /* used by the SFTP readdir acti...
```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_handle`

```
  LIBSSH2_SFTP *sftp_session;   /* SFTP handle */
  LIBSSH2_SFTP_HANDLE *sftp_handle;

```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_recv_state`

```

  unsigned sftp_recv_state; /* 0 or 1 */
  int sftp_file_index; /* for async read */
```

[↑ Back to docs](ssh_h_docs.md)

### `sftp_session`

```
  ssh_scp scp_session;
  sftp_session sftp_session;
  sftp_file sftp_file;
```

[↑ Back to docs](ssh_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `size_t`

```
  char *readdir_linkPath;
  size_t readdir_len;
  struct dynbuf readdir_buf;
```

[↑ Back to docs](ssh_h_docs.md)

### `slash_pos`

```
  int orig_waitfor;             /* default READ/WRITE bits wait for */
  char *slash_pos;              /* used by the SFTP_CREATE_DIRS state */

```

[↑ Back to docs](ssh_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh`

```
#if defined(USE_LIBSSH2)
#include <libssh2.h>
#include <libssh2_sftp.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_agent`

```
#ifdef HAVE_LIBSSH2_AGENT_API
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
  struct libssh2_agent_publickey *sshagent_identity,
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_channel`

```
  LIBSSH2_SESSION *ssh_session; /* Secure Shell session */
  LIBSSH2_CHANNEL *ssh_channel; /* Secure Shell channel handle */
  LIBSSH2_SFTP *sftp_sess...
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_conn`

```

/* ssh_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_key`

```
  unsigned kbd_state; /* 0 or 1 */
  ssh_key privkey;
  ssh_key pubkey;
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_scp`

```
  ssh_session ssh_session;
  ssh_scp scp_session;
  sftp_session sftp_session;
```

[↑ Back to docs](ssh_h_docs.md)

### `ssh_session`

```
  unsigned int auth_methods;
  ssh_session ssh_session;
  ssh_scp scp_session;
```

[↑ Back to docs](ssh_h_docs.md)

### `sshagent_identity`

```
  LIBSSH2_AGENT *ssh_agent;     /* proxy to ssh-agent/pageant */
  struct libssh2_agent_publickey *sshagent_identity,
                                ...
```

[↑ Back to docs](ssh_h_docs.md)

### `sshagent_prev_identity`

```
  struct libssh2_agent_publickey *sshagent_identity,
                                 *sshagent_prev_identity;
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `sshstate`

```
  SSH_LAST  /* never used */
} sshstate;

```

[↑ Back to docs](ssh_h_docs.md)

### `startup`

```
  SSH_INIT,           /* First state in SSH-CONNECT */
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
```

[↑ Back to docs](ssh_h_docs.md)

### `state`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `stopping`

```
  sshstate state;             /* always use ssh.c:state() to change state! */
  sshstate nextstate;         /* the state to goto after stopping */
  C...
```

[↑ Back to docs](ssh_h_docs.md)

### `stops`

```
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machine */

```

[↑ Back to docs](ssh_h_docs.md)

### `storage`

```
#ifndef CURL_DISABLE_PROXY
  /* for HTTPS proxy storage */
  Curl_recv *tls_recv;
```

[↑ Back to docs](ssh_h_docs.md)

### `strdup`

```
  const char *passphrase;     /* pass-phrase to use */
  char *rsa_pub;              /* strdup'ed public key file */
  char *rsa;                  /* ...
```

[↑ Back to docs](ssh_h_docs.md)

### `strictly`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `struct`

```

/* this struct is used in the HandleData struct which is part of the
   Curl_easy, which means this is used on a per-easy handle basis.
```

[↑ Back to docs](ssh_h_docs.md)

### `stuff`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `that`

```
   Curl_easy, which means this is used on a per-easy handle basis.
   Everything that is strictly related to a connection is banned from this
   struc...
```

[↑ Back to docs](ssh_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `then`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `there`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)

### `time`

```
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire list to come */
  SSH_AUTH_AGENT,      /* attempt one key at a time */
  SSH_AUTH_HOST_INI...
```

[↑ Back to docs](ssh_h_docs.md)

### `tls_recv`

```
  /* for HTTPS proxy storage */
  Curl_recv *tls_recv;
  Curl_send *tls_send;
```

[↑ Back to docs](ssh_h_docs.md)

### `tls_send`

```
  Curl_recv *tls_recv;
  Curl_send *tls_send;
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `two`

```
  struct curl_slist *quote_item; /* for the quote option */
  char *quote_path1;          /* two generic pointers for the QUOTE stuff */
  char *quote...
```

[↑ Back to docs](ssh_h_docs.md)

### `typedef`

```
 ***************************************************************************/
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say ther...
```

[↑ Back to docs](ssh_h_docs.md)


## U

### `USE_LIBSSH`

```

#if defined(USE_LIBSSH2)
#include <libssh2.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `USE_LIBSSH2`

```

#if defined(USE_LIBSSH2)
#include <libssh2.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `USE_SSH`

```

#ifdef USE_SSH

```

[↑ Back to docs](ssh_h_docs.md)

### `USE_WOLFSSH`

```
#include <libssh/sftp.h>
#elif defined(USE_WOLFSSH)
#include <wolfssh/ssh.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `Used`

```
typedef enum {
  SSH_NO_STATE = -1,  /* Used for "nextState" so say there is none */
  SSH_STOP = 0,       /* do nothing state, stops the state machin...
```

[↑ Back to docs](ssh_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ssh_h_docs.md)

### `unique`

```
/****************************************************************************
 * SSH unique setup
 ***************************************************...
```

[↑ Back to docs](ssh_h_docs.md)

### `unsigned`

```
/* our variables */
  unsigned kbd_state; /* 0 or 1 */
  ssh_key privkey;
```

[↑ Back to docs](ssh_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `used`

```
  SSH_QUIT,
  SSH_LAST  /* never used */
} sshstate;
```

[↑ Back to docs](ssh_h_docs.md)


## V

### `variables`

```
  struct dynbuf readdir_buf;
/* our variables */
  unsigned kbd_state; /* 0 or 1 */
```

[↑ Back to docs](ssh_h_docs.md)

### `verify`

```
  SSH_S_STARTUP,      /* Session startup */
  SSH_HOSTKEY,        /* verify hostkey */
  SSH_AUTHLIST,
```

[↑ Back to docs](ssh_h_docs.md)

### `version`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)

### `void`

```
/* generic SSH backend functions */
CURLcode Curl_ssh_init(void);
void Curl_ssh_cleanup(void);
```

[↑ Back to docs](ssh_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ssh_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ssh_h_docs.md)

### `WOLFSSH`

```
#include <libssh/sftp.h>
#elif defined(USE_WOLFSSH)
#include <wolfssh/ssh.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `WOLFSSH_CTX`

```
  WOLFSSH *ssh_session;
  WOLFSSH_CTX *ctx;
  word32 handleSz;
```

[↑ Back to docs](ssh_h_docs.md)

### `WOLFSSH_MAX_HANDLE`

```
  word32 handleSz;
  byte handle[WOLFSSH_MAX_HANDLE];
  curl_off_t offset;
```

[↑ Back to docs](ssh_h_docs.md)

### `WRITE`

```
                                   to/create a directory */
  int orig_waitfor;             /* default READ/WRITE bits wait for */
  char *slash_pos; ...
```

[↑ Back to docs](ssh_h_docs.md)

### `wait`

```
  SSH_AUTH_PASS,
  SSH_AUTH_AGENT_INIT, /* initialize then wait for connection to agent */
  SSH_AUTH_AGENT_LIST, /* ask for list then wait for entire...
```

[↑ Back to docs](ssh_h_docs.md)

### `when`

```

  char *homedir;              /* when doing SFTP we figure out home dir in the
                                 connect phase */
```

[↑ Back to docs](ssh_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ssh_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ssh_h_docs.md)

### `with`

```

  const char *readdir_filename; /* points within readdir_attrs */
  const char *readdir_longentry;
```

[↑ Back to docs](ssh_h_docs.md)

### `within`

```

  const char *readdir_filename; /* points within readdir_attrs */
  const char *readdir_longentry;
```

[↑ Back to docs](ssh_h_docs.md)

### `wolfsftp`

```
#include <wolfssh/ssh.h>
#include <wolfssh/wolfsftp.h>
#endif
```

[↑ Back to docs](ssh_h_docs.md)

### `wolfssh`

```
#elif defined(USE_WOLFSSH)
#include <wolfssh/ssh.h>
#include <wolfssh/wolfsftp.h>
```

[↑ Back to docs](ssh_h_docs.md)

### `word32`

```
  WOLFSSH_CTX *ctx;
  word32 handleSz;
  byte handle[WOLFSSH_MAX_HANDLE];
```

[↑ Back to docs](ssh_h_docs.md)

### `work`

```

/* Feature detection based on version numbers to better work with
   non-configure platforms */
```

[↑ Back to docs](ssh_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ssh_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ssh_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
