# Keywords Index: ftp.h

**Source:** `third_party/curl/lib/ftp.h`
**Total Keywords:** 353

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_h_docs.md)

### `APPE`

```
  FTP_RETR,
  FTP_STOR, /* generic state for STOR and APPE */
  FTP_QUIT,
```

[↑ Back to docs](ftp_h_docs.md)

### `AUTH`

```
                  a connect */
  FTP_AUTH,
  FTP_USER,
```

[↑ Back to docs](ftp_h_docs.md)

### `All`

```

/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
```

[↑ Back to docs](ftp_h_docs.md)

### `about`

```
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to do a dir list */
  FTP_RETR_TYPE, /* set type ...
```

[↑ Back to docs](ftp_h_docs.md)

### `account`

```
  struct pingpong pp;
  char *account;
  char *alternative_to_user;
```

[↑ Back to docs](ftp_h_docs.md)

### `addr`

```
  int count3; /* general purpose counter for the state machine */
  /* newhost is the (allocated) IP addr or hostname to connect the data
     connect...
```

[↑ Back to docs](ftp_h_docs.md)

### `after`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `allocated`

```
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */

```

[↑ Back to docs](ftp_h_docs.md)

### `already`

```
  BIT(cwddone);     /* if it has been determined that the proper CWD combo
                       already has been done */
  BIT(cwdfail);     /* set ...
```

[↑ Back to docs](ftp_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `alternative_to_user`

```
  char *account;
  char *alternative_to_user;
  char *entrypath; /* the PWD reply when we logged on */
```

[↑ Back to docs](ftp_h_docs.md)

### `always`

```
  unsigned short newport;
  ftpstate state; /* always use ftp.c:state() to change state! */
  ftpstate state_saved; /* transfer type saved to be reloa...
```

[↑ Back to docs](ftp_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `anything`

```
                       read the line, just ignore the result. */
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `array`

```
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array for path components */
  char *newhost;
```

[↑ Back to docs](ftp_h_docs.md)

### `asking`

```
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /*...
```

[↑ Back to docs](ftp_h_docs.md)

### `attempted`

```
                           connection is established */
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)


## B

### `BIT`

```
  unsigned char ccc;       /* ccc level for this connection */
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final ...
```

[↑ Back to docs](ftp_h_docs.md)

### `backup`

```
    FILE *file_descriptor;
  } backup;
};
```

[↑ Back to docs](ftp_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_h_docs.md)

### `been`

```
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
                       the connection has timed out or been closed, thi...
```

[↑ Back to docs](ftp_h_docs.md)

### `between`

```
   connection-oriented must be in FTP_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection is...
```

[↑ Back to docs](ftp_h_docs.md)

### `body`

```

  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
```

[↑ Back to docs](ftp_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;
```

[↑ Back to docs](ftp_h_docs.md)

### `CURLcode`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `CWD`

```
  FTP_POSTQUOTE,
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
```

[↑ Back to docs](ftp_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_GetFTPResponse`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_client_write`

```
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use by Curl_client_wri...
```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_easy`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_ftp_quit`

```
                       read the line, just ignore the result. */
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_handler`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_handler_ftp`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)

### `Curl_handler_ftps`

```
#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_ftps;
#endif
```

[↑ Back to docs](ftp_h_docs.md)

### `caching`

```
  BIT(cwdfail);     /* set TRUE if a CWD command fails, as then we must prevent
                       caching the current directory */
  BIT(wait_dat...
```

[↑ Back to docs](ftp_h_docs.md)

### `ccc`

```
                              IMAP or POP3 or others! (type: curl_usessl)*/
  unsigned char ccc;       /* ccc level for this connection */
  BIT(ftp_t...
```

[↑ Back to docs](ftp_h_docs.md)

### `change`

```
  FTP_POSTQUOTE,
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
```

[↑ Back to docs](ftp_h_docs.md)

### `changed`

```
   connection-oriented must be in FTP_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection is...
```

[↑ Back to docs](ftp_h_docs.md)

### `char`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)

### `check`

```
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when aski...
```

[↑ Back to docs](ftp_h_docs.md)

### `closed`

```
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
                       the connection has timed out or been closed, thi...
```

[↑ Back to docs](ftp_h_docs.md)

### `combo`

```
                       should be FALSE when it gets to Curl_ftp_quit() */
  BIT(cwddone);     /* if it has been determined that the proper CWD combo
 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `command`

```
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `commands`

```
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)

### `components`

```
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array for path components */
  char *newhost;
```

[↑ Back to docs](ftp_h_docs.md)

### `conn`

```
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
                  a connect */
  FTP_AUTH,
```

[↑ Back to docs](ftp_h_docs.md)

### `connect`

```
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
                  a connect */
  FTP_AUTH,
```

[↑ Back to docs](ftp_h_docs.md)

### `connectdata`

```

/* ftp_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ftp_h_docs.md)

### `connection`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `const`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `count1`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `count2`

```
  int count1; /* general purpose counter for the state machine */
  int count2; /* general purpose counter for the state machine */
  int count3; /* g...
```

[↑ Back to docs](ftp_h_docs.md)

### `count3`

```
  int count2; /* general purpose counter for the state machine */
  int count3; /* general purpose counter for the state machine */
  /* newhost is th...
```

[↑ Back to docs](ftp_h_docs.md)

### `counter`

```
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general purpose counter for the state machine */
  int count2; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)

### `ctl_valid`

```
                       read the line, just ignore the result. */
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `curl_ftpfile`

```
                            file */
} curl_ftpfile;

```

[↑ Back to docs](ftp_h_docs.md)

### `curl_off_t`

```
  curl_pp_transfer transfer;
  curl_off_t downloadsize;
};
```

[↑ Back to docs](ftp_h_docs.md)

### `curl_pp_transfer`

```
     debuggers display the full symbol and not just the numerical value */
  curl_pp_transfer transfer;
  curl_off_t downloadsize;
```

[↑ Back to docs](ftp_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftp_h_docs.md)

### `curl_usessl`

```
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                              IMAP or POP3 or others! (type: curl_usessl)...
```

[↑ Back to docs](ftp_h_docs.md)

### `curl_write_callback`

```
  struct {
    curl_write_callback write_function;
    FILE *file_descriptor;
```

[↑ Back to docs](ftp_h_docs.md)

### `current`

```
  BIT(cwdfail);     /* set TRUE if a CWD command fails, as then we must prevent
                       caching the current directory */
  BIT(wait_dat...
```

[↑ Back to docs](ftp_h_docs.md)

### `custom`

```
  FTP_PASV, /* generic state for PASV and EPSV, check count1 */
  FTP_LIST, /* generic state for LIST, NLST or a custom list command */
  FTP_RETR,
```

[↑ Back to docs](ftp_h_docs.md)

### `cwdcount`

```
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)

### `cwddone`

```
                       should be FALSE when it gets to Curl_ftp_quit() */
  BIT(cwddone);     /* if it has been determined that the proper CWD combo
 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `cwdfail`

```
                       already has been done */
  BIT(cwdfail);     /* set TRUE if a CWD command fails, as then we must prevent
                      ...
```

[↑ Back to docs](ftp_h_docs.md)


## D

### `DEFAULT_ACCEPT_TIMEOUT`

```

#define DEFAULT_ACCEPT_TIMEOUT   60000 /* milliseconds == one minute */

```

[↑ Back to docs](ftp_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `data`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `datestamp`

```
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
```

[↑ Back to docs](ftp_h_docs.md)

### `deal`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `debuggers`

```
  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
  c...
```

[↑ Back to docs](ftp_h_docs.md)

### `decoded`

```
  char *entrypath; /* the PWD reply when we logged on */
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array f...
```

[↑ Back to docs](ftp_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_FTP_H
#define HEADER_CURL_FTP_H
/***************************************************************************
```

[↑ Back to docs](ftp_h_docs.md)

### `defined`

```

struct ftp_parselist_data; /* defined later in ftplistparser.c */

```

[↑ Back to docs](ftp_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `determined`

```
                       should be FALSE when it gets to Curl_ftp_quit() */
  BIT(cwddone);     /* if it has been determined that the proper CWD combo
 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `did`

```
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
```

[↑ Back to docs](ftp_h_docs.md)

### `different`

```
  char *server_os;     /* The target server operating system. */
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
         ...
```

[↑ Back to docs](ftp_h_docs.md)

### `dir`

```
  FTP_POSTQUOTE,
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
```

[↑ Back to docs](ftp_h_docs.md)

### `dirdepth`

```
                                it */
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands ...
```

[↑ Back to docs](ftp_h_docs.md)

### `directory`

```
  BIT(cwdfail);     /* set TRUE if a CWD command fails, as then we must prevent
                       caching the current directory */
  BIT(wait_dat...
```

[↑ Back to docs](ftp_h_docs.md)

### `dirs`

```
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array for path components */
  char *newhost;
```

[↑ Back to docs](ftp_h_docs.md)

### `display`

```
  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
  c...
```

[↑ Back to docs](ftp_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `doing`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `done`

```

  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
```

[↑ Back to docs](ftp_h_docs.md)

### `dont_check`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `downloadsize`

```
  curl_pp_transfer transfer;
  curl_off_t downloadsize;
};
```

[↑ Back to docs](ftp_h_docs.md)


## E

### `EPRT`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `EPSV`

```
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FTP_PASV, /* generic state for PASV and EPSV, check count1 */
  FTP_LIST...
```

[↑ Back to docs](ftp_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `endif`

```
extern const struct Curl_handler Curl_handler_ftps;
#endif

```

[↑ Back to docs](ftp_h_docs.md)

### `entries`

```
                                it */
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands ...
```

[↑ Back to docs](ftp_h_docs.md)

### `entrypath`

```
  char *alternative_to_user;
  char *entrypath; /* the PWD reply when we logged on */
  char *file;    /* url-decoded filename (or path) */
```

[↑ Back to docs](ftp_h_docs.md)

### `enum`

```
 ***************************************************************************/
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
```

[↑ Back to docs](ftp_h_docs.md)

### `established`

```
  ftpstate state_saved; /* transfer type saved to be reloaded after data
                           connection is established */
  unsigned char use_s...
```

[↑ Back to docs](ftp_h_docs.md)

### `etc`

```
                           connection is established */
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `exist`

```
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
```

[↑ Back to docs](ftp_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `extern`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)


## F

### `FALSE`

```
                       the connection has timed out or been closed, this
                       should be FALSE when it gets to Curl_ftp_quit() */
  B...
```

[↑ Back to docs](ftp_h_docs.md)

### `FILE`

```
    curl_write_callback write_function;
    FILE *file_descriptor;
  } backup;
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP`

```
#ifndef HEADER_CURL_FTP_H
#define HEADER_CURL_FTP_H
```

[↑ Back to docs](ftp_h_docs.md)

### `FTPFILE_MULTICWD`

```
typedef enum {
  FTPFILE_MULTICWD  = 1, /* as defined by RFC1738 */
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTPFILE_NOCWD`

```
  FTPFILE_MULTICWD  = 1, /* as defined by RFC1738 */
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTPFILE_SINGLECWD`

```
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /* make one CWD, then SIZE / RETR / STOR on the
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_ACCT`

```
  FTP_PASS,
  FTP_ACCT,
  FTP_PBSZ,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_AUTH`

```
                  a connect */
  FTP_AUTH,
  FTP_USER,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_CCC`

```
  FTP_PROT,
  FTP_CCC,
  FTP_PWD,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_CWD`

```
  FTP_POSTQUOTE,
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_LAST`

```
  FTP_QUIT,
  FTP_LAST  /* never used */
};
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_LIST`

```
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to do a dir list */
  FTP_RETR_TYPE, /* set type ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_LIST_TYPE`

```
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to do a dir list */
  FTP_RETR_TYPE, /* set type ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_MDTM`

```
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_MKD`

```
  FTP_CWD,  /* change dir */
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_NAMEFMT`

```
  FTP_SYST,
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PASS`

```
  FTP_USER,
  FTP_PASS,
  FTP_ACCT,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PASV`

```
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FTP_PASV, /* generic state for PASV and EPSV, check count1 */
  FTP_LIST...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PBSZ`

```
  FTP_ACCT,
  FTP_PBSZ,
  FTP_PROT,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PORT`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_POSTQUOTE`

```
  FTP_STOR_PREQUOTE,
  FTP_POSTQUOTE,
  FTP_CWD,  /* change dir */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PRET`

```
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FT...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PROT`

```
  FTP_PBSZ,
  FTP_PROT,
  FTP_CCC,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_PWD`

```
  FTP_CCC,
  FTP_PWD,
  FTP_SYST,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_QUIT`

```
  FTP_STOR, /* generic state for STOR and APPE */
  FTP_QUIT,
  FTP_LAST  /* never used */
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_QUOTE`

```
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_REST`

```
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when aski...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_RETR`

```
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_RETR_PREQUOTE`

```
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_RETR_REST`

```
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /*...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_RETR_SIZE`

```
  FTP_SIZE, /* get the remote file's size for head-like request */
  FTP_RETR_SIZE, /* get the remote file's size for RETR */
  FTP_STOR_SIZE, /* get ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_RETR_TYPE`

```
  FTP_LIST_TYPE, /* set type when about to do a dir list */
  FTP_RETR_TYPE, /* set type when about to RETR a file */
  FTP_STOR_TYPE, /* set type whe...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_SIZE`

```
  FTP_STOR_TYPE, /* set type when about to STOR a file */
  FTP_SIZE, /* get the remote file's size for head-like request */
  FTP_RETR_SIZE, /* get t...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_STOP`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_STOR`

```
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
  FTP_POSTQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_STOR_PREQUOTE`

```
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
  FTP_POSTQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_STOR_SIZE`

```
  FTP_RETR_SIZE, /* get the remote file's size for RETR */
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the serve...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_STOR_TYPE`

```
  FTP_RETR_TYPE, /* set type when about to RETR a file */
  FTP_STOR_TYPE, /* set type when about to STOR a file */
  FTP_SIZE, /* get the remote file...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_SYST`

```
  FTP_PWD,
  FTP_SYST,
  FTP_NAMEFMT,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_TYPE`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_USER`

```
  FTP_AUTH,
  FTP_USER,
  FTP_PASS,
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_WAIT220`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `FTP_conn`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `fact`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `fails`

```
                       already has been done */
  BIT(cwdfail);     /* set TRUE if a CWD command fails, as then we must prevent
                      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `field`

```
struct FTP {
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */
```

[↑ Back to docs](ftp_h_docs.md)

### `figure`

```
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
```

[↑ Back to docs](ftp_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `file_descriptor`

```
    curl_write_callback write_function;
    FILE *file_descriptor;
  } backup;
```

[↑ Back to docs](ftp_h_docs.md)

### `filename`

```
  char *entrypath; /* the PWD reply when we logged on */
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array f...
```

[↑ Back to docs](ftp_h_docs.md)

### `final`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `for`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `from`

```
  char *newhost;
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use b...
```

[↑ Back to docs](ftp_h_docs.md)

### `ftp`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)

### `ftp_conn`

```

/* ftp_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](ftp_h_docs.md)

### `ftp_parselist_data`

```

struct ftp_parselist_data; /* defined later in ftplistparser.c */

```

[↑ Back to docs](ftp_h_docs.md)

### `ftp_transfertype`

```
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use by Curl_client_wri...
```

[↑ Back to docs](ftp_h_docs.md)

### `ftp_trying_alternative`

```
  unsigned char ccc;       /* ccc level for this connection */
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final ...
```

[↑ Back to docs](ftp_h_docs.md)

### `ftp_wc`

```

struct ftp_wc {
  struct ftp_parselist_data *parser;
```

[↑ Back to docs](ftp_h_docs.md)

### `ftpcode`

```
CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
#endif /* CURL_DISABLE_FTP */
```

[↑ Back to docs](ftp_h_docs.md)

### `ftplistparser`

```

struct ftp_parselist_data; /* defined later in ftplistparser.c */

```

[↑ Back to docs](ftp_h_docs.md)

### `ftpstate`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)

### `full`

```
  FTPFILE_MULTICWD  = 1, /* as defined by RFC1738 */
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /...
```

[↑ Back to docs](ftp_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftp_h_docs.md)


## G

### `general`

```
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general purpose counter for the state machine */
  int count2; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)

### `generic`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `get`

```
  FTP_STOR_TYPE, /* set type when about to STOR a file */
  FTP_SIZE, /* get the remote file's size for head-like request */
  FTP_RETR_SIZE, /* get t...
```

[↑ Back to docs](ftp_h_docs.md)

### `gets`

```
                       the connection has timed out or been closed, this
                       should be FALSE when it gets to Curl_ftp_quit() */
  B...
```

[↑ Back to docs](ftp_h_docs.md)


## H

### `HEADER_CURL_FTP_H`

```
#ifndef HEADER_CURL_FTP_H
#define HEADER_CURL_FTP_H
```

[↑ Back to docs](ftp_h_docs.md)

### `has`

```
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
                       the connection has timed out or been closed, thi...
```

[↑ Back to docs](ftp_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `head`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `hostname`

```
  int count3; /* general purpose counter for the state machine */
  /* newhost is the (allocated) IP addr or hostname to connect the data
     connect...
```

[↑ Back to docs](ftp_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)


## I

### `IMAP`

```
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                              IMAP or POP3 or others! (type: curl_usessl)...
```

[↑ Back to docs](ftp_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `ifdef`

```

#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_ftps;
```

[↑ Back to docs](ftp_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_FTP_H
#define HEADER_CURL_FTP_H
```

[↑ Back to docs](ftp_h_docs.md)

### `ignore`

```
                       file size and 226/250 status check. It should still
                       read the line, just ignore the result. */
  BIT(ctl_...
```

[↑ Back to docs](ftp_h_docs.md)

### `immediately`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftp_h_docs.md)

### `initial`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `int`

```
CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
#endif /* CURL_DISABLE_FTP */
```

[↑ Back to docs](ftp_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `issued`

```
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)


## J

### `just`

```

  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
```

[↑ Back to docs](ftp_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `known_filesize`

```
  char *server_os;     /* The target server operating system. */
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
         ...
```

[↑ Back to docs](ftp_h_docs.md)


## L

### `LIST`

```
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to do a dir list */
  FTP_RETR_TYPE, /* set type ...
```

[↑ Back to docs](ftp_h_docs.md)

### `LPRT`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `later`

```

struct ftp_parselist_data; /* defined later in ftplistparser.c */

```

[↑ Back to docs](ftp_h_docs.md)

### `level`

```
                              IMAP or POP3 or others! (type: curl_usessl)*/
  unsigned char ccc;       /* ccc level for this connection */
  BIT(ftp_t...
```

[↑ Back to docs](ftp_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `like`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `line`

```
                       file size and 226/250 status check. It should still
                       read the line, just ignore the result. */
  BIT(ctl_...
```

[↑ Back to docs](ftp_h_docs.md)

### `list`

```
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `logged`

```
  char *alternative_to_user;
  char *entrypath; /* the PWD reply when we logged on */
  char *file;    /* url-decoded filename (or path) */
```

[↑ Back to docs](ftp_h_docs.md)


## M

### `machine`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `make`

```
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /* make one CWD, then SIZE / RETR / STOR on the
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `milliseconds`

```

#define DEFAULT_ACCEPT_TIMEOUT   60000 /* milliseconds == one minute */

```

[↑ Back to docs](ftp_h_docs.md)

### `minute`

```

#define DEFAULT_ACCEPT_TIMEOUT   60000 /* milliseconds == one minute */

```

[↑ Back to docs](ftp_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `must`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)


## N

### `NLST`

```
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FT...
```

[↑ Back to docs](ftp_h_docs.md)

### `NULL`

```
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */

```

[↑ Back to docs](ftp_h_docs.md)

### `never`

```
  FTP_QUIT,
  FTP_LAST  /* never used */
};
```

[↑ Back to docs](ftp_h_docs.md)

### `newhost`

```
  char **dirs;   /* realloc()ed array for path components */
  char *newhost;
  char *prevpath;   /* url-decoded conn->path from the previous transfer...
```

[↑ Back to docs](ftp_h_docs.md)

### `newport`

```
     connection to */
  unsigned short newport;
  ftpstate state; /* always use ftp.c:state() to change state! */
```

[↑ Back to docs](ftp_h_docs.md)

### `non`

```
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */

```

[↑ Back to docs](ftp_h_docs.md)

### `not`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `nothing`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `nread`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `number`

```
                                it */
  int dirdepth;  /* number of entries used in the 'dirs' array */
  int cwdcount;     /* number of CWD commands ...
```

[↑ Back to docs](ftp_h_docs.md)

### `numerical`

```
  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
  c...
```

[↑ Back to docs](ftp_h_docs.md)


## O

### `one`

```
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /* make one CWD, then SIZE / RETR / STOR on the
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `operating`

```
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The target server operating system. */
  curl_off_t known_f...
```

[↑ Back to docs](ftp_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `oriented`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `others`

```
  char transfertype; /* set by ftp_transfertype for use by Curl_client_write()a
                        and others (A/I or zero) */
  curl_off_t retr_...
```

[↑ Back to docs](ftp_h_docs.md)

### `out`

```
  FTP_MKD,  /* if the dir did not exist */
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
```

[↑ Back to docs](ftp_h_docs.md)


## P

### `PASV`

```
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FTP_PASV, /* generic state for PASV and EPSV, check count1 */
  FTP_LIST...
```

[↑ Back to docs](ftp_h_docs.md)

### `POP3`

```
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                              IMAP or POP3 or others! (type: curl_usessl)...
```

[↑ Back to docs](ftp_h_docs.md)

### `PORT`

```
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* gener...
```

[↑ Back to docs](ftp_h_docs.md)

### `PRET`

```
  FTP_PORT, /* generic state for PORT, LPRT and EPRT, check count1 */
  FTP_PRET, /* generic state for PRET RETR, PRET STOR and PRET LIST/NLST */
  FT...
```

[↑ Back to docs](ftp_h_docs.md)

### `PWD`

```
  FTP_CCC,
  FTP_PWD,
  FTP_SYST,
```

[↑ Back to docs](ftp_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ftp_h_docs.md)

### `parser`

```

struct ftp_parselist_data; /* defined later in ftplistparser.c */

```

[↑ Back to docs](ftp_h_docs.md)

### `parsing`

```
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
                                LIST parsing was done and wc_statemach set...
```

[↑ Back to docs](ftp_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `path`

```
  FTPFILE_MULTICWD  = 1, /* as defined by RFC1738 */
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /...
```

[↑ Back to docs](ftp_h_docs.md)

### `pathalloc`

```
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */

```

[↑ Back to docs](ftp_h_docs.md)

### `perhaps`

```
   connection-oriented must be in FTP_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection is...
```

[↑ Back to docs](ftp_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_h_docs.md)

### `pingpong`

```

#include "pingpong.h"

```

[↑ Back to docs](ftp_h_docs.md)

### `pointer`

```
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */

```

[↑ Back to docs](ftp_h_docs.md)

### `points`

```
struct FTP {
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */
```

[↑ Back to docs](ftp_h_docs.md)

### `post`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `prevent`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `previous`

```
  char *newhost;
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use b...
```

[↑ Back to docs](ftp_h_docs.md)

### `prevpath`

```
  char *newhost;
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use b...
```

[↑ Back to docs](ftp_h_docs.md)

### `proper`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `properly`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `purpose`

```
  int cwdcount;     /* number of CWD commands issued */
  int count1; /* general purpose counter for the state machine */
  int count2; /* general pur...
```

[↑ Back to docs](ftp_h_docs.md)


## Q

### `quote`

```
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)


## R

### `RETR`

```
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `RFC1738`

```
typedef enum {
  FTPFILE_MULTICWD  = 1, /* as defined by RFC1738 */
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
```

[↑ Back to docs](ftp_h_docs.md)

### `read`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `realloc`

```
  char *file;    /* url-decoded filename (or path) */
  char **dirs;   /* realloc()ed array for path components */
  char *newhost;
```

[↑ Back to docs](ftp_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `reloaded`

```
  ftpstate state; /* always use ftp.c:state() to change state! */
  ftpstate state_saved; /* transfer type saved to be reloaded after data
           ...
```

[↑ Back to docs](ftp_h_docs.md)

### `remote`

```
  FTP_STOR_TYPE, /* set type when about to STOR a file */
  FTP_SIZE, /* get the remote file's size for head-like request */
  FTP_RETR_SIZE, /* get t...
```

[↑ Back to docs](ftp_h_docs.md)

### `reply`

```
  char *alternative_to_user;
  char *entrypath; /* the PWD reply when we logged on */
  char *file;    /* url-decoded filename (or path) */
```

[↑ Back to docs](ftp_h_docs.md)

### `request`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `response`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `result`

```
                       file size and 226/250 status check. It should still
                       read the line, just ignore the result. */
  BIT(ctl_...
```

[↑ Back to docs](ftp_h_docs.md)

### `resume`

```
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when asking for "resume" in for RETR */
  FTP_PORT, /*...
```

[↑ Back to docs](ftp_h_docs.md)

### `retr_size_saved`

```
                        and others (A/I or zero) */
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The tar...
```

[↑ Back to docs](ftp_h_docs.md)

### `retrieved`

```
                        and others (A/I or zero) */
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The tar...
```

[↑ Back to docs](ftp_h_docs.md)


## S

### `SIZE`

```
  FTP_STOR_TYPE, /* set type when about to STOR a file */
  FTP_SIZE, /* get the remote file's size for head-like request */
  FTP_RETR_SIZE, /* get t...
```

[↑ Back to docs](ftp_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `STOR`

```
  FTP_RETR_PREQUOTE,
  FTP_STOR_PREQUOTE,
  FTP_POSTQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `Set`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `Size`

```
                        and others (A/I or zero) */
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The tar...
```

[↑ Back to docs](ftp_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `saved`

```
                        and others (A/I or zero) */
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The tar...
```

[↑ Back to docs](ftp_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `sent`

```
  FTP_NAMEFMT,
  FTP_QUOTE, /* waiting for a response to a command sent in a quote list */
  FTP_RETR_PREQUOTE,
```

[↑ Back to docs](ftp_h_docs.md)

### `server`

```
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when aski...
```

[↑ Back to docs](ftp_h_docs.md)

### `server_os`

```
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The target server operating system. */
  curl_off_t known_f...
```

[↑ Back to docs](ftp_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftp_h_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftp_h_docs.md)

### `short`

```
     connection to */
  unsigned short newport;
  ftpstate state; /* always use ftp.c:state() to change state! */
```

[↑ Back to docs](ftp_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `size`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `ssize_t`

```

CURLcode Curl_GetFTPResponse(struct Curl_easy *data, ssize_t *nread,
                             int *ftpcode);
```

[↑ Back to docs](ftp_h_docs.md)

### `state`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `state_saved`

```
  ftpstate state; /* always use ftp.c:state() to change state! */
  ftpstate state_saved; /* transfer type saved to be reloaded after data
           ...
```

[↑ Back to docs](ftp_h_docs.md)

### `status`

```
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 status check. It should still
   ...
```

[↑ Back to docs](ftp_h_docs.md)

### `still`

```
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 status check. It should still
   ...
```

[↑ Back to docs](ftp_h_docs.md)

### `stops`

```
enum {
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
```

[↑ Back to docs](ftp_h_docs.md)

### `struct`

```
#ifndef CURL_DISABLE_FTP
extern const struct Curl_handler Curl_handler_ftp;

```

[↑ Back to docs](ftp_h_docs.md)

### `supports`

```
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when aski...
```

[↑ Back to docs](ftp_h_docs.md)

### `symbol`

```
  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
  c...
```

[↑ Back to docs](ftp_h_docs.md)

### `system`

```
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The target server operating system. */
  curl_off_t known_f...
```

[↑ Back to docs](ftp_h_docs.md)


## T

### `TLS`

```
                           connection is established */
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `TRUE`

```
  BIT(ftp_trying_alternative);
  BIT(dont_check);  /* Set to TRUE to prevent the final (post-transfer)
                       file size and 226/250 st...
```

[↑ Back to docs](ftp_h_docs.md)

### `Tells`

```
                       read the line, just ignore the result. */
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `target`

```
  curl_off_t retr_size_saved; /* Size of retrieved file saved */
  char *server_os;     /* The target server operating system. */
  curl_off_t known_f...
```

[↑ Back to docs](ftp_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `that`

```

/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
```

[↑ Back to docs](ftp_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `then`

```
  FTPFILE_NOCWD     = 2, /* use SIZE / RETR / STOR on the full path */
  FTPFILE_SINGLECWD = 3  /* make one CWD, then SIZE / RETR / STOR on the
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)

### `timed`

```
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
                       the connection has timed out or been closed, thi...
```

[↑ Back to docs](ftp_h_docs.md)

### `times`

```
   connection-oriented must be in FTP_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection is...
```

[↑ Back to docs](ftp_h_docs.md)

### `transfer`

```

  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
```

[↑ Back to docs](ftp_h_docs.md)

### `transfertype`

```
  char *prevpath;   /* url-decoded conn->path from the previous transfer */
  char transfertype; /* set by ftp_transfertype for use by Curl_client_wri...
```

[↑ Back to docs](ftp_h_docs.md)

### `type`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `typedef`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)

### `typedefed`

```

  /* transfer a file/body or not, done as a typedefed enum just to make
     debuggers display the full symbol and not just the numerical value */
```

[↑ Back to docs](ftp_h_docs.md)


## U

### `USE_SSL`

```

#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_ftps;
```

[↑ Back to docs](ftp_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `unique`

```
/****************************************************************************
 * FTP unique setup
 ***************************************************...
```

[↑ Back to docs](ftp_h_docs.md)

### `unsigned`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftp_h_docs.md)

### `urlpieces`

```
struct FTP {
  char *path;    /* points to the urlpieces struct field */
  char *pathalloc; /* if non-NULL a pointer to an allocated path */
```

[↑ Back to docs](ftp_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `use_ssl`

```
                           connection is established */
  unsigned char use_ssl;   /* if AUTH TLS is to be attempted etc, for FTP or
                 ...
```

[↑ Back to docs](ftp_h_docs.md)

### `used`

```
  FTP_STOR_SIZE, /* get the size for STOR */
  FTP_REST, /* when used to check if the server supports it in head-like */
  FTP_RETR_REST, /* when aski...
```

[↑ Back to docs](ftp_h_docs.md)


## V

### `value`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)

### `values`

```
};
typedef unsigned char ftpstate; /* use the enum values */

```

[↑ Back to docs](ftp_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_h_docs.md)

### `wait_data_conn`

```
                       caching the current directory */
  BIT(wait_data_conn); /* this is set TRUE if data connection is waited */
};
```

[↑ Back to docs](ftp_h_docs.md)

### `waited`

```
                       caching the current directory */
  BIT(wait_data_conn); /* this is set TRUE if data connection is waited */
};
```

[↑ Back to docs](ftp_h_docs.md)

### `waiting`

```
  FTP_STOP,    /* do nothing state, stops the state machine */
  FTP_WAIT220, /* waiting for the initial 220 response immediately after
              ...
```

[↑ Back to docs](ftp_h_docs.md)

### `was`

```
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
                                LIST parsing was done and wc_statemach set...
```

[↑ Back to docs](ftp_h_docs.md)

### `wc_statemach`

```
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
                                LIST parsing was done and wc_statemach set...
```

[↑ Back to docs](ftp_h_docs.md)

### `when`

```
  FTP_MDTM, /* to figure out the datestamp */
  FTP_TYPE, /* to set type when doing a head-like request */
  FTP_LIST_TYPE, /* set type when about to ...
```

[↑ Back to docs](ftp_h_docs.md)

### `whether`

```
                       read the line, just ignore the result. */
  BIT(ctl_valid);   /* Tells Curl_ftp_quit() whether or not to do anything. If
      ...
```

[↑ Back to docs](ftp_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_h_docs.md)

### `wildcard`

```
  char *server_os;     /* The target server operating system. */
  curl_off_t known_filesize; /* file size is different from -1, if wildcard
         ...
```

[↑ Back to docs](ftp_h_docs.md)

### `with`

```
/* This FTP struct is used in the Curl_easy. All FTP data that is
   connection-oriented must be in FTP_conn to properly deal with the fact that
   pe...
```

[↑ Back to docs](ftp_h_docs.md)

### `write_function`

```
  struct {
    curl_write_callback write_function;
    FILE *file_descriptor;
```

[↑ Back to docs](ftp_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftp_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_h_docs.md)


## Z

### `zero`

```
  char transfertype; /* set by ftp_transfertype for use by Curl_client_write()a
                        and others (A/I or zero) */
  curl_off_t retr_...
```

[↑ Back to docs](ftp_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
