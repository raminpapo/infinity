# Keywords Index: tool_help.c

**Source:** `third_party/curl/src/tool_help.c`
**Total Keywords:** 333

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](tool_help_c_docs.md)

### `Authentication`

```
  /* important is left out because it is the default help page */
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connec...
```

[↑ Back to docs](tool_help_c_docs.md)

### `affected`

```
    printf("WARNING: curl and libcurl versions do not match. "
           "Functionality may be affected.\n");
  }
```

[↑ Back to docs](tool_help_c_docs.md)

### `all`

```

/* Prints all categories and their description */
static void get_categories(void)
```

[↑ Back to docs](tool_help_c_docs.md)

### `alphabetical`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `appear`

```
      /* Special case: do not list rtmp?* protocols.
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `auth`

```
  /* important is left out because it is the default help page */
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connec...
```

[↑ Back to docs](tool_help_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)


## B

### `Build`

```

  puts("Build-time engines:");
  if(engines) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_c_docs.md)

### `because`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `bool`

```

static bool is_debug(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `break`

```
        else
          break;
      }
```

[↑ Back to docs](tool_help_c_docs.md)

### `built_in_protos`

```
#endif
  if(built_in_protos[0]) {
    const char *insert = NULL;
```

[↑ Back to docs](tool_help_c_docs.md)

### `builtin`

```
{
  const char *const *builtin;
  for(builtin = feature_names; *builtin; ++builtin)
```

[↑ Back to docs](tool_help_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURL`

```
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_ALL`

```
    /* Print everything */
    print_category(CURLHELP_ALL, cols);
  /* Lets handle the string "category" differently to not print an errormsg */
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_AUTH`

```
  /* important is left out because it is the default help page */
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connec...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_CONNECTION`

```
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool it...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_CURL`

```
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CUR...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_DEPRECATED`

```
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_DNS`

```
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_FILE`

```
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_FTP`

```
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_GLOBAL`

```
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_HTTP`

```
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_IMAP`

```
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_IMPORTANT`

```
      " or \"--help all\".";
    print_category(CURLHELP_IMPORTANT, cols);
    puts(category_note);
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_LDAP`

```
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_OUTPUT`

```
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_POP3`

```
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_POST`

```
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_PROXY`

```
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_SCP`

```
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_SFTP`

```
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_SMTP`

```
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_SSH`

```
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_TELNET`

```
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_TFTP`

```
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_TIMEOUT`

```
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_TLS`

```
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLO...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_UPLOAD`

```
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERB...
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLHELP_VERBOSE`

```
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERBOSE}
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURLINFO_SSL_ENGINES`

```
  /* Get the list of engines */
  curl_easy_getinfo(curl, CURLINFO_SSL_ENGINES, &engines);

```

[↑ Back to docs](tool_help_c_docs.md)

### `CURL_ID`

```

  printf(CURL_ID "%s\n", curl_version());
#ifdef CURL_PATCHSTAMP
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURL_PATCHSTAMP`

```
  printf(CURL_ID "%s\n", curl_version());
#ifdef CURL_PATCHSTAMP
  printf("Release-Date: %s, security patched: %s\n",
```

[↑ Back to docs](tool_help_c_docs.md)

### `CURL_VERSION`

```
  }
  if(strcmp(CURL_VERSION, curlinfo->version)) {
    printf("WARNING: curl and libcurl versions do not match. "
```

[↑ Back to docs](tool_help_c_docs.md)

### `Cleanup`

```

  /* Cleanup the list of engines */
  curl_slist_free_all(engines);
```

[↑ Back to docs](tool_help_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `case`

```
    get_categories();
  /* Otherwise print category and handle the case if the cat was not found */
  else if(get_category_content(category, cols)) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `cat`

```

struct category_descriptors {
  const char *opt;
```

[↑ Back to docs](tool_help_c_docs.md)

### `categories`

```

static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
```

[↑ Back to docs](tool_help_c_docs.md)

### `category`

```

struct category_descriptors {
  const char *opt;
```

[↑ Back to docs](tool_help_c_docs.md)

### `category_descriptors`

```

struct category_descriptors {
  const char *opt;
```

[↑ Back to docs](tool_help_c_docs.md)

### `category_note`

```
  if(!category) {
    const char *category_note = "\nThis is not the full help; this "
      "menu is split into categories.\nUse \"--help category\" ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `category_note2`

```
      "an overview of all categories, which are:";
    const char *category_note2 = "For all options use the manual"
      " or \"--help all\".";
```

[↑ Back to docs](tool_help_c_docs.md)

### `char`

```
struct category_descriptors {
  const char *opt;
  const char *desc;
```

[↑ Back to docs](tool_help_c_docs.md)

### `col`

```
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `cols`

```

static void print_category(unsigned int category, unsigned int cols)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `comma`

```
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CUR...
```

[↑ Back to docs](tool_help_c_docs.md)

### `command`

```
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CUR...
```

[↑ Back to docs](tool_help_c_docs.md)

### `connection`

```
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool it...
```

[↑ Back to docs](tool_help_c_docs.md)

### `connections`

```
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool it...
```

[↑ Back to docs](tool_help_c_docs.md)

### `const`

```
struct category_descriptors {
  const char *opt;
  const char *desc;
```

[↑ Back to docs](tool_help_c_docs.md)

### `continue`

```
    if(!(helptext[i].categories & category))
      continue;
    len = strlen(helptext[i].opt);
```

[↑ Back to docs](tool_help_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_easy_cleanup`

```
  curl_slist_free_all(engines);
  curl_easy_cleanup(curl);
}
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_easy_getinfo`

```
  /* Get the list of engines */
  curl_easy_getinfo(curl, CURLINFO_SSL_ENGINES, &engines);

```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_easy_init`

```
{
  CURL *curl = curl_easy_init();
  struct curl_slist *engines = NULL;
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_slist`

```
  CURL *curl = curl_easy_init();
  struct curl_slist *engines = NULL;

```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_slist_free_all`

```
  /* Cleanup the list of engines */
  curl_slist_free_all(engines);
  curl_easy_cleanup(curl);
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_strequal`

```
  for(i = 0; i < ARRAYSIZE(categories); ++i)
    if(curl_strequal(categories[i].opt, category)) {
      printf("%s: %s\n", categories[i].opt, categori...
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_strnequal`

```
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", 4) || !builtin[0][4])
        printf(" %s", *builtin)...
```

[↑ Back to docs](tool_help_c_docs.md)

### `curl_version`

```

  printf(CURL_ID "%s\n", curl_version());
#ifdef CURL_PATCHSTAMP
```

[↑ Back to docs](tool_help_c_docs.md)

### `curlinfo`

```
  }
  if(strcmp(CURL_VERSION, curlinfo->version)) {
    printf("WARNING: curl and libcurl versions do not match. "
```

[↑ Back to docs](tool_help_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_help_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `Date`

```
#ifdef CURL_PATCHSTAMP
  printf("Release-Date: %s, security patched: %s\n",
         LIBCURL_TIMESTAMP, CURL_PATCHSTAMP);
```

[↑ Back to docs](tool_help_c_docs.md)

### `Debug`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `data`

```
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERB...
```

[↑ Back to docs](tool_help_c_docs.md)

### `debug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_help_c_docs.md)

### `default`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `define`

```
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_help_c_docs.md)

### `delays`

```
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
```

[↑ Back to docs](tool_help_c_docs.md)

### `deprecated`

```
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_...
```

[↑ Back to docs](tool_help_c_docs.md)

### `desc`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `desclen`

```
      size_t opt = longopt;
      size_t desclen = strlen(helptext[i].desc);
      if(opt + desclen >= (cols - 2)) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `description`

```

/* Prints all categories and their description */
static void get_categories(void)
```

[↑ Back to docs](tool_help_c_docs.md)

### `differently`

```
    print_category(CURLHELP_ALL, cols);
  /* Lets handle the string "category" differently to not print an errormsg */
  else if(curl_strequal(categor...
```

[↑ Back to docs](tool_help_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `dns`

```
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
```

[↑ Back to docs](tool_help_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_help_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `else`

```
          opt = (cols - 3) - desclen;
        else
          opt = 0;
```

[↑ Back to docs](tool_help_c_docs.md)

### `enabled`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `endif`

```
#  define USE_WATT32
#endif

```

[↑ Back to docs](tool_help_c_docs.md)

### `engines`

```

void tool_list_engines(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `errormsg`

```
    print_category(CURLHELP_ALL, cols);
  /* Lets handle the string "category" differently to not print an errormsg */
  else if(curl_strequal(categor...
```

[↑ Back to docs](tool_help_c_docs.md)

### `etc`

```
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERBOSE}
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `everything`

```
  }
  /* Lets print everything if "all" was provided */
  else if(curl_strequal(category, "all"))
```

[↑ Back to docs](tool_help_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_c_docs.md)


## F

### `FALSE`

```
      return TRUE;
  return FALSE;
}
```

[↑ Back to docs](tool_help_c_docs.md)

### `FILE`

```
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `FTP`

```
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_help_c_docs.md)

### `Features`

```
  if(feature_names[0]) {
    printf("Features:");
    for(builtin = feature_names; *builtin; ++builtin)
```

[↑ Back to docs](tool_help_c_docs.md)

### `Filesystem`

```
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
```

[↑ Back to docs](tool_help_c_docs.md)

### `For`

```
      "an overview of all categories, which are:";
    const char *category_note2 = "For all options use the manual"
      " or \"--help all\".";
```

[↑ Back to docs](tool_help_c_docs.md)

### `Functionality`

```
    printf("WARNING: curl and libcurl versions do not match. "
           "Functionality may be affected.\n");
  }
```

[↑ Back to docs](tool_help_c_docs.md)

### `feature_names`

```
  const char *const *builtin;
  for(builtin = feature_names; *builtin; ++builtin)
    if(curl_strequal("debug", *builtin))
```

[↑ Back to docs](tool_help_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `final`

```
    if(i == ARRAYSIZE(categories) - 1) {
      /* final category */
      if(col + len + 1 < width)
```

[↑ Back to docs](tool_help_c_docs.md)

### `first`

```
      else
        /* start a new line first */
        printf("\n%s.\n", categories[i].opt);
```

[↑ Back to docs](tool_help_c_docs.md)

### `for`

```
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `found`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)

### `fprintf`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `free`

```
  }
  free(category);
}
```

[↑ Back to docs](tool_help_c_docs.md)

### `ftp`

```
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
```

[↑ Back to docs](tool_help_c_docs.md)

### `full`

```
  if(!category) {
    const char *category_note = "\nThis is not the full help; this "
      "menu is split into categories.\nUse \"--help category\" ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_help_c_docs.md)


## G

### `Get`

```

  /* Get the list of engines */
  curl_easy_getinfo(curl, CURLINFO_SSL_ENGINES, &engines);
```

[↑ Back to docs](tool_help_c_docs.md)

### `Global`

```
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `get`

```
/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `get_categories`

```
/* Prints all categories and their description */
static void get_categories(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `get_categories_list`

```
/* Prints all categories as a comma-separated list of given width */
static void get_categories_list(unsigned int width)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `get_category_content`

```
/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `get_terminal_columns`

```
{
  unsigned int cols = get_terminal_columns();
  puts("Usage: curl [options...] <url>");
```

[↑ Back to docs](tool_help_c_docs.md)

### `given`

```

/* Prints all categories as a comma-separated list of given width */
static void get_categories_list(unsigned int width)
```

[↑ Back to docs](tool_help_c_docs.md)

### `global`

```
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
```

[↑ Back to docs](tool_help_c_docs.md)


## H

### `HTTP`

```
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `HTTPS`

```
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `handle`

```
    print_category(CURLHELP_ALL, cols);
  /* Lets handle the string "category" differently to not print an errormsg */
  else if(curl_strequal(categor...
```

[↑ Back to docs](tool_help_c_docs.md)

### `has`

```
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
    for(builtin = built_in_protos; *builtin; ++buil...
```

[↑ Back to docs](tool_help_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `help`

```

#include "tool_help.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `helptext`

```

  for(i = 0; helptext[i].opt; ++i) {
    size_t len;
```

[↑ Back to docs](tool_help_c_docs.md)

### `here`

```
  else if(get_category_content(category, cols)) {
    puts("Unknown category provided, here is a list of all categories:\n");
    get_categories();
```

[↑ Back to docs](tool_help_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)


## I

### `IMAP`

```
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `ifdef`

```

#ifdef MSDOS
#  define USE_WATT32
```

[↑ Back to docs](tool_help_c_docs.md)

### `ifndef`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](tool_help_c_docs.md)

### `imap`

```
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `important`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
```

[↑ Back to docs](tool_help_c_docs.md)

### `insert`

```
  if(built_in_protos[0]) {
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
```

[↑ Back to docs](tool_help_c_docs.md)

### `insertion`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `into`

```
    const char *category_note = "\nThis is not the full help; this "
      "menu is split into categories.\nUse \"--help category\" to get "
      "an...
```

[↑ Back to docs](tool_help_c_docs.md)

### `ipfs`

```
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
    for(builtin = built_in_protos; *builtin; ++buil...
```

[↑ Back to docs](tool_help_c_docs.md)

### `ipns`

```
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
    for(builtin = built_in_protos; *builtin; ++buil...
```

[↑ Back to docs](tool_help_c_docs.md)

### `is_debug`

```

static bool is_debug(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `itself`

```
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CUR...
```

[↑ Back to docs](tool_help_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_help_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_help_c_docs.md)

### `LDAP`

```
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `LIBCURL_TIMESTAMP`

```
  printf("Release-Date: %s, security patched: %s\n",
         LIBCURL_TIMESTAMP, CURL_PATCHSTAMP);
#else
```

[↑ Back to docs](tool_help_c_docs.md)

### `Legacy`

```
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Lets`

```
  }
  /* Lets print everything if "all" was provided */
  else if(curl_strequal(category, "all"))
```

[↑ Back to docs](tool_help_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `ldap`

```
  {"imap", "IMAP protocol", CURLHELP_IMAP},
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `left`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `len`

```
  for(i = 0; helptext[i].opt; ++i) {
    size_t len;
    if(!(helptext[i].categories & category))
```

[↑ Back to docs](tool_help_c_docs.md)

### `libcurl`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `line`

```
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool itself", CURLHELP_CURL},
  {"deprecated", "Legacy", CUR...
```

[↑ Back to docs](tool_help_c_docs.md)

### `list`

```

/* Prints all categories as a comma-separated list of given width */
static void get_categories_list(unsigned int width)
```

[↑ Back to docs](tool_help_c_docs.md)

### `logging`

```
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERBOSE}
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `longdesc`

```
  size_t longopt = 5;
  size_t longdesc = 5;

```

[↑ Back to docs](tool_help_c_docs.md)

### `longopt`

```
  unsigned int i;
  size_t longopt = 5;
  size_t longdesc = 5;
```

[↑ Back to docs](tool_help_c_docs.md)


## M

### `MSDOS`

```

#ifdef MSDOS
#  define USE_WATT32
```

[↑ Back to docs](tool_help_c_docs.md)

### `Manage`

```
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connections", CURLHELP_CONNECTION},
  {"curl", "The command line tool it...
```

[↑ Back to docs](tool_help_c_docs.md)

### `manual`

```
      "an overview of all categories, which are:";
    const char *category_note2 = "For all options use the manual"
      " or \"--help all\".";
```

[↑ Back to docs](tool_help_c_docs.md)

### `match`

```
  if(strcmp(CURL_VERSION, curlinfo->version)) {
    printf("WARNING: curl and libcurl versions do not match. "
           "Functionality may be affect...
```

[↑ Back to docs](tool_help_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_help_c_docs.md)

### `menu`

```
    const char *category_note = "\nThis is not the full help; this "
      "menu is split into categories.\nUse \"--help category\" to get "
      "an...
```

[↑ Back to docs](tool_help_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `methods`

```
  /* important is left out because it is the default help page */
  {"auth", "Authentication methods", CURLHELP_AUTH},
  {"connection", "Manage connec...
```

[↑ Back to docs](tool_help_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)


## N

### `NULL`

```
  if(built_in_protos[0]) {
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
```

[↑ Back to docs](tool_help_c_docs.md)

### `Names`

```
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
```

[↑ Back to docs](tool_help_c_docs.md)

### `new`

```
      else
        /* start a new line first */
        printf("\n%s.\n", categories[i].opt);
```

[↑ Back to docs](tool_help_c_docs.md)

### `newline`

```
    }
    puts(""); /* newline */
  }
```

[↑ Back to docs](tool_help_c_docs.md)

### `next`

```
  if(engines) {
    for(; engines; engines = engines->next)
      printf("  %s\n", engines->data);
```

[↑ Back to docs](tool_help_c_docs.md)

### `none`

```
  else {
    puts("  <none>");
  }
```

[↑ Back to docs](tool_help_c_docs.md)

### `not`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)


## O

### `Options`

```
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `Otherwise`

```
    get_categories();
  /* Otherwise print category and handle the case if the cat was not found */
  else if(get_category_content(category, cols)) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `only`

```
      /* Special case: do not list rtmp?* protocols.
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `options`

```
  {"ftp", "FTP protocol", CURLHELP_FTP},
  {"global", "Global options", CURLHELP_GLOBAL},
  {"http", "HTTP and HTTPS protocol", CURLHELP_HTTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `order`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `out`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `output`

```
  {"ldap", "LDAP protocol", CURLHELP_LDAP},
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
```

[↑ Back to docs](tool_help_c_docs.md)

### `overview`

```
      "menu is split into categories.\nUse \"--help category\" to get "
      "an overview of all categories, which are:";
    const char *category_no...
```

[↑ Back to docs](tool_help_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)


## P

### `POP3`

```
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
```

[↑ Back to docs](tool_help_c_docs.md)

### `POST`

```
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
```

[↑ Back to docs](tool_help_c_docs.md)

### `Print`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)

### `Prints`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Protocols`

```
    }
    printf("Protocols:");
    for(builtin = built_in_protos; *builtin; ++builtin) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `page`

```
static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
  {"auth", "Authentication...
```

[↑ Back to docs](tool_help_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `patched`

```
#ifdef CURL_PATCHSTAMP
  printf("Release-Date: %s, security patched: %s\n",
         LIBCURL_TIMESTAMP, CURL_PATCHSTAMP);
```

[↑ Back to docs](tool_help_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_c_docs.md)

### `pop3`

```
  {"output", "Filesystem output", CURLHELP_OUTPUT},
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
```

[↑ Back to docs](tool_help_c_docs.md)

### `post`

```
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
```

[↑ Back to docs](tool_help_c_docs.md)

### `print`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `print_category`

```

static void print_category(unsigned int category, unsigned int cols)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `printed`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `production`

```
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");

```

[↑ Back to docs](tool_help_c_docs.md)

### `protocol`

```
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
  {"ftp", "FTP protocol", CURLHELP_FTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `protocols`

```
    for(builtin = built_in_protos; *builtin; ++builtin) {
      /* Special case: do not list rtmp?* protocols.
         They may only appear together ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `provided`

```
  puts("Usage: curl [options...] <url>");
  /* If no category was provided */
  if(!category) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `proxies`

```
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `proxy`

```
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `puts`

```
  unsigned int cols = get_terminal_columns();
  puts("Usage: curl [options...] <url>");
  /* If no category was provided */
```

[↑ Back to docs](tool_help_c_docs.md)


## R

### `Release`

```
#ifdef CURL_PATCHSTAMP
  printf("Release-Date: %s, security patched: %s\n",
         LIBCURL_TIMESTAMP, CURL_PATCHSTAMP);
```

[↑ Back to docs](tool_help_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `related`

```
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLO...
```

[↑ Back to docs](tool_help_c_docs.md)

### `resolving`

```
  {"deprecated", "Legacy", CURLHELP_DEPRECATED},
  {"dns", "Names and resolving", CURLHELP_DNS},
  {"file", "FILE protocol", CURLHELP_FILE},
```

[↑ Back to docs](tool_help_c_docs.md)

### `return`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)

### `returns`

```

/* Prints category if found. If not, it returns 1 */
static int get_category_content(const char *category, unsigned int cols)
```

[↑ Back to docs](tool_help_c_docs.md)

### `rtmp`

```
    for(builtin = built_in_protos; *builtin; ++builtin) {
      /* Special case: do not list rtmp?* protocols.
         They may only appear together ...
```

[↑ Back to docs](tool_help_c_docs.md)


## S

### `SCP`

```
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `SFTP`

```
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `SMTP`

```
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
```

[↑ Back to docs](tool_help_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `SSH`

```
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
```

[↑ Back to docs](tool_help_c_docs.md)

### `SSL`

```
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLO...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Special`

```
    for(builtin = built_in_protos; *builtin; ++builtin) {
      /* Special case: do not list rtmp?* protocols.
         They may only appear together ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `scp`

```
  {"proxy", "Options for proxies", CURLHELP_PROXY},
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `security`

```
#ifdef CURL_PATCHSTAMP
  printf("Release-Date: %s, security patched: %s\n",
         LIBCURL_TIMESTAMP, CURL_PATCHSTAMP);
```

[↑ Back to docs](tool_help_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `sending`

```
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERB...
```

[↑ Back to docs](tool_help_c_docs.md)

### `separated`

```

/* Prints all categories as a comma-separated list of given width */
static void get_categories_list(unsigned int width)
```

[↑ Back to docs](tool_help_c_docs.md)

### `sftp`

```
  {"scp", "SCP protocol", CURLHELP_SCP},
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `size_t`

```
  unsigned int i;
  size_t longopt = 5;
  size_t longdesc = 5;
```

[↑ Back to docs](tool_help_c_docs.md)

### `sizeof`

```
#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif
```

[↑ Back to docs](tool_help_c_docs.md)

### `smtp`

```
  {"sftp", "SFTP protocol", CURLHELP_SFTP},
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
```

[↑ Back to docs](tool_help_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `specific`

```
  {"pop3", "POP3 protocol", CURLHELP_POP3},
  {"post", "HTTP POST specific", CURLHELP_POST},
  {"proxy", "Options for proxies", CURLHELP_PROXY},
```

[↑ Back to docs](tool_help_c_docs.md)

### `split`

```
    const char *category_note = "\nThis is not the full help; this "
      "menu is split into categories.\nUse \"--help category\" to get "
      "an...
```

[↑ Back to docs](tool_help_c_docs.md)

### `ssh`

```
  {"smtp", "SMTP protocol", CURLHELP_SMTP},
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
```

[↑ Back to docs](tool_help_c_docs.md)

### `start`

```
      else
        /* start a new line first */
        printf("\n%s.\n", categories[i].opt);
```

[↑ Back to docs](tool_help_c_docs.md)

### `static`

```

static const struct category_descriptors categories[] = {
  /* important is left out because it is the default help page */
```

[↑ Back to docs](tool_help_c_docs.md)

### `strcmp`

```
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
          insert = *builtin;
```

[↑ Back to docs](tool_help_c_docs.md)

### `string`

```
    print_category(CURLHELP_ALL, cols);
  /* Lets handle the string "category" differently to not print an errormsg */
  else if(curl_strequal(categor...
```

[↑ Back to docs](tool_help_c_docs.md)

### `strlen`

```
      continue;
    len = strlen(helptext[i].opt);
    if(len > longopt)
```

[↑ Back to docs](tool_help_c_docs.md)

### `struct`

```

struct category_descriptors {
  const char *opt;
```

[↑ Back to docs](tool_help_c_docs.md)

### `support`

```
    const char *insert = NULL;
    /* we have ipfs and ipns support if libcurl has http support */
    for(builtin = built_in_protos; *builtin; ++buil...
```

[↑ Back to docs](tool_help_c_docs.md)


## T

### `TELNET`

```
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `TFTP`

```
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `TLS`

```
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLO...
```

[↑ Back to docs](tool_help_c_docs.md)

### `TRUE`

```
    if(curl_strequal("debug", *builtin))
      return TRUE;
  return FALSE;
```

[↑ Back to docs](tool_help_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `They`

```
      /* Special case: do not list rtmp?* protocols.
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `Timeouts`

```
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
```

[↑ Back to docs](tool_help_c_docs.md)

### `Tracing`

```
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERBOSE}
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `telnet`

```
  {"ssh", "SSH protocol", CURLHELP_SSH},
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
```

[↑ Back to docs](tool_help_c_docs.md)

### `terminal`

```
#include "tool_cb_prg.h"
#include "terminal.h"

```

[↑ Back to docs](tool_help_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `tftp`

```
  {"telnet", "TELNET protocol", CURLHELP_TELNET},
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
```

[↑ Back to docs](tool_help_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `their`

```

/* Prints all categories and their description */
static void get_categories(void)
```

[↑ Back to docs](tool_help_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)

### `time`

```
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
```

[↑ Back to docs](tool_help_c_docs.md)

### `timeout`

```
  {"tftp", "TFTP protocol", CURLHELP_TFTP},
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
```

[↑ Back to docs](tool_help_c_docs.md)

### `tls`

```
  {"timeout", "Timeouts and delays", CURLHELP_TIMEOUT},
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLO...
```

[↑ Back to docs](tool_help_c_docs.md)

### `together`

```
      /* Special case: do not list rtmp?* protocols.
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", ...
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool`

```
 ***************************************************************************/
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_cb_prg`

```
#include "tool_version.h"
#include "tool_cb_prg.h"
#include "terminal.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_help`

```

#include "tool_help.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_libinfo`

```
#include "tool_help.h"
#include "tool_libinfo.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_list_engines`

```

void tool_list_engines(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_stderr`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_util`

```
#include "tool_libinfo.h"
#include "tool_util.h"
#include "tool_version.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_version`

```
#include "tool_util.h"
#include "tool_version.h"
#include "tool_cb_prg.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `tool_version_info`

```

void tool_version_info(void)
{
```

[↑ Back to docs](tool_help_c_docs.md)


## U

### `USE_WATT32`

```
#ifdef MSDOS
#  define USE_WATT32
#endif
```

[↑ Back to docs](tool_help_c_docs.md)

### `Unknown`

```
  else if(get_category_content(category, cols)) {
    puts("Unknown category provided, here is a list of all categories:\n");
    get_categories();
```

[↑ Back to docs](tool_help_c_docs.md)

### `Upload`

```
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERB...
```

[↑ Back to docs](tool_help_c_docs.md)

### `Usage`

```
  unsigned int cols = get_terminal_columns();
  puts("Usage: curl [options...] <url>");
  /* If no category was provided */
```

[↑ Back to docs](tool_help_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `unsigned`

```
  const char *desc;
  unsigned int category;
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `update`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `upload`

```
  {"tls", "TLS/SSL related", CURLHELP_TLS},
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERB...
```

[↑ Back to docs](tool_help_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)


## V

### `verbose`

```
  {"upload", "Upload, sending data", CURLHELP_UPLOAD},
  {"verbose", "Tracing, logging etc", CURLHELP_VERBOSE}
};
```

[↑ Back to docs](tool_help_c_docs.md)

### `version`

```
#include "tool_util.h"
#include "tool_version.h"
#include "tool_cb_prg.h"
```

[↑ Back to docs](tool_help_c_docs.md)

### `versions`

```
  if(strcmp(CURL_VERSION, curlinfo->version)) {
    printf("WARNING: curl and libcurl versions do not match. "
           "Functionality may be affect...
```

[↑ Back to docs](tool_help_c_docs.md)

### `void`

```

static void print_category(unsigned int category, unsigned int cols)
{
```

[↑ Back to docs](tool_help_c_docs.md)


## W

### `WARNING`

```
  if(is_debug())
    fprintf(tool_stderr, "WARNING: this libcurl is Debug-enabled, "
            "do not use in production\n\n");
```

[↑ Back to docs](tool_help_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_c_docs.md)

### `was`

```
  puts("Usage: curl [options...] <url>");
  /* If no category was provided */
  if(!category) {
```

[↑ Back to docs](tool_help_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_c_docs.md)

### `width`

```

/* Prints all categories as a comma-separated list of given width */
static void get_categories_list(unsigned int width)
```

[↑ Back to docs](tool_help_c_docs.md)

### `will`

```
      if(insert) {
        /* update insertion so ipfs will be printed in alphabetical order */
        if(strcmp(*builtin, "ipfs") < 0)
```

[↑ Back to docs](tool_help_c_docs.md)

### `with`

```
      /* Special case: do not list rtmp?* protocols.
         They may only appear together with "rtmp" */
      if(!curl_strnequal(*builtin, "rtmp", ...
```

[↑ Back to docs](tool_help_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
