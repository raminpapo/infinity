# Keywords Index: tool_getparam.c

**Source:** `third_party/curl/src/tool_getparam.c`
**Total Keywords:** 500

---


## A

### `ADMIT`

```
  {"THROUGHPUT",  0x08},
  {"VOICE-ADMIT", 0xb0}
};
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF11`

```
static const struct TOSEntry tos_entries[] = {
  {"AF11", 0x28},
  {"AF12", 0x30},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF12`

```
  {"AF11", 0x28},
  {"AF12", 0x30},
  {"AF13", 0x38},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF13`

```
  {"AF12", 0x30},
  {"AF13", 0x38},
  {"AF21", 0x48},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF21`

```
  {"AF13", 0x38},
  {"AF21", 0x48},
  {"AF22", 0x50},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF22`

```
  {"AF21", 0x48},
  {"AF22", 0x50},
  {"AF23", 0x58},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF23`

```
  {"AF22", 0x50},
  {"AF23", 0x58},
  {"AF31", 0x68},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF31`

```
  {"AF23", 0x58},
  {"AF31", 0x68},
  {"AF32", 0x70},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF32`

```
  {"AF31", 0x68},
  {"AF32", 0x70},
  {"AF33", 0x78},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF33`

```
  {"AF32", 0x70},
  {"AF33", 0x78},
  {"AF41", 0x88},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF41`

```
  {"AF33", 0x78},
  {"AF41", 0x88},
  {"AF42", 0x90},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF42`

```
  {"AF41", 0x88},
  {"AF42", 0x90},
  {"AF43", 0x98},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `AF43`

```
  {"AF42", 0x90},
  {"AF43", 0x98},
  {"CE",   0x03},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ALLOW_BLANK`

```

#define ALLOW_BLANK TRUE
#define DENY_BLANK FALSE
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `APPE`

```
  C_ANYAUTH,
  C_APPEND,
  C_AWS_SIGV4,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ARG_BOOL`

```
    ARG_NONE, /* stand-alone but not a boolean */
    ARG_BOOL, /* accepts a --no-[name] prefix */
    ARG_STRG, /* requires an argument */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ARG_FILE`

```
    ARG_STRG, /* requires an argument */
    ARG_FILE  /* requires an argument, usually a filename */
  } desc;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ARG_NONE`

```
  enum {
    ARG_NONE, /* stand-alone but not a boolean */
    ARG_BOOL, /* accepts a --no-[name] prefix */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ARG_STRG`

```
    ARG_BOOL, /* accepts a --no-[name] prefix */
    ARG_STRG, /* requires an argument */
    ARG_FILE  /* requires an argument, usually a filename */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ASCII`

```
  C_DATA,
  C_DATA_ASCII,
  C_DATA_BINARY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Allocate`

```
          if(config->url_list && config->url_list->url) {
            /* Allocate the next config */
            config->next = malloc(sizeof(struct O...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Allow`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Also`

```
   * looks like a RFC7512 PKCS#11 URI which can be used as-is.
   * Also if cert_parameter contains no colon nor backslash, this
   * means no passphr...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Anything`

```
      /* This makes the FTP sessions use PORT instead of PASV */
      /* use <eth0> or <192.168.10.10> style addresses. Anything except
         this...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Appending`

```
                "A specified range MUST include at least one dash (-). "
                "Appending one for you");
          msnprintf(buffer, sizeof(...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Automatic`

```
      if(ptr) {
        /* Automatic referer requested, this may be combined with a
           set initial one */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `above`

```
      /* escaped colons and Windows drive letter colons were handled
       * above; if we are still here, this is a separating colon */
      param_p...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `abstract`

```
static const struct LongShort aliases[]= {
  {"abstract-unix-socket",       ARG_FILE, ' ', C_ABSTRACT_UNIX_SOCKET},
  {"alpn",                       A...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `abstract_unix_socket`

```
    case C_UNIX_SOCKET: /* --unix-socket */
      config->abstract_unix_socket = FALSE;
      err = getstr(&config->unix_socket_path, nextarg, DENY_BL...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `accepts`

```
    ARG_NONE, /* stand-alone but not a boolean */
    ARG_BOOL, /* accepts a --no-[name] prefix */
    ARG_STRG, /* requires an argument */
```

[↑ Back to docs](tool_getparam_c_docs.md)


## B

### `BANNEDFUNC`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  token = strtok(tmp, ", ");
```

[↑ Back to docs](tool_getparam_c_docs.md)


## C

### `CLOBBER_ALWAYS`

```
    case C_CLOBBER: /* --clobber */
      config->file_clobber_mode = toggle ? CLOBBER_ALWAYS : CLOBBER_NEVER;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CLOBBER_NEVER`

```
    case C_CLOBBER: /* --clobber */
      config->file_clobber_mode = toggle ? CLOBBER_ALWAYS : CLOBBER_NEVER;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CRLF`

```
  C_CREATE_FILE_MODE,
  C_CRLF,
  C_CRLFILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS0`

```
  {"CE",   0x03},
  {"CS0",  0x00},
  {"CS1",  0x20},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS1`

```
  {"CS0",  0x00},
  {"CS1",  0x20},
  {"CS2",  0x40},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS2`

```
  {"CS1",  0x20},
  {"CS2",  0x40},
  {"CS3",  0x60},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS3`

```
  {"CS2",  0x40},
  {"CS3",  0x60},
  {"CS4",  0x80},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS4`

```
  {"CS3",  0x60},
  {"CS4",  0x80},
  {"CS5",  0xa0},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS5`

```
  {"CS4",  0x80},
  {"CS5",  0xa0},
  {"CS6",  0xc0},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS6`

```
  {"CS5",  0xa0},
  {"CS6",  0xc0},
  {"CS7",  0xe0},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CS7`

```
  {"CS6",  0xc0},
  {"CS7",  0xe0},
  {"ECT0", 0x02},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_ANY`

```
      if(toggle)
        config->authtype = CURLAUTH_ANY;
      /* --no-anyauth simply does not touch it */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_AWS_SIGV4`

```
    case C_AWS_SIGV4: /* --aws-sigv4 */
      config->authtype |= CURLAUTH_AWS_SIGV4;
      err = getstr(&config->aws_sigv4, nextarg, DENY_BLANK);
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_BASIC`

```
      if(toggle)
        config->authtype |= CURLAUTH_BASIC;
      else
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_BEARER`

```
        cleanarg(clearthis);
        config->authtype |= CURLAUTH_BEARER;
      }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_DIGEST`

```
      if(toggle)
        config->authtype |= CURLAUTH_DIGEST;
      else
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_GSSAPI`

```
      if(toggle)
        config->socks5_auth |= CURLAUTH_GSSAPI;
      else
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_NEGOTIATE`

```
      if(!toggle)
        config->authtype &= ~CURLAUTH_NEGOTIATE;
      else if(feature_spnego)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLAUTH_NTLM`

```
      if(!toggle)
        config->authtype &= ~CURLAUTH_NTLM;
      else if(feature_ntlm)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  char *token, *tmp, *name;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!tmp)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLFTPSSL_CCC_PASSIVE`

```
      if(!config->ftp_ssl_ccc_mode)
        config->ftp_ssl_ccc_mode = CURLFTPSSL_CCC_PASSIVE;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLMIMEOPT_FORMESCAPE`

```
    case C_FORM_ESCAPE: /* --form-escape */
      config->mime_options &= ~CURLMIMEOPT_FORMESCAPE;
      if(toggle)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_HTTP`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_HTTP_1_0;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_HTTPS2`

```
      else
        config->proxyver = CURLPROXY_HTTPS2;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_HTTP_1_0`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_HTTP_1_0;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_SOCKS4`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_SOCKS4;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_SOCKS4A`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_SOCKS4A;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_SOCKS5`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_SOCKS5;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLPROXY_SOCKS5_HOSTNAME`

```
      err = getstr(&config->proxy, nextarg, DENY_BLANK);
      config->proxyver = CURLPROXY_SOCKS5_HOSTNAME;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```
    case C_LIBCURL: /* --libcurl */
#ifdef CURL_DISABLE_LIBCURL_OPTION
      warnf(global,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
                "Appending one for you");
          msnprintf(buffer, sizeof(buffer), "%" CURL_FORMAT_CURL_OFF_T "-",
                    value);
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
      /* HTTP version 1.0 */
      sethttpver(global, config, CURL_HTTP_VERSION_1_0);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
      /* HTTP version 1.1 */
      sethttpver(global, config, CURL_HTTP_VERSION_1_1);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_2_0`

```
        return PARAM_LIBCURL_DOESNT_SUPPORT;
      sethttpver(global, config, CURL_HTTP_VERSION_2_0);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE`

```
        return PARAM_LIBCURL_DOESNT_SUPPORT;
      sethttpver(global, config, CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
      else
        sethttpver(global, config, CURL_HTTP_VERSION_3);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_HTTP_VERSION_3ONLY`

```
      else
        sethttpver(global, config, CURL_HTTP_VERSION_3ONLY);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
    case C_IPV4: /* --ipv4 */
      config->ip_version = CURL_IPRESOLVE_V4;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
    case C_IPV6: /* --ipv6 */
      config->ip_version = CURL_IPRESOLVE_V6;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_OFF_T_MAX`

```
  case 'g':
    if(value > (CURL_OFF_T_MAX / (1024*1024*1024)))
      return PARAM_NUMBER_TOO_LARGE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_PROGRESS_BAR`

```
    case C_PROGRESS_BAR: /* --progress-bar */
      global->progressmode = toggle ? CURL_PROGRESS_BAR : CURL_PROGRESS_STATS;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_PROGRESS_STATS`

```
    case C_PROGRESS_BAR: /* --progress-bar */
      global->progressmode = toggle ? CURL_PROGRESS_BAR : CURL_PROGRESS_STATS;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
    case C_TLSV1: /* --tlsv1 */
      config->ssl_version = CURL_SSLVERSION_TLSv1;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
    case C_TLSV1_0: /* --tlsv1.0 */
      config->ssl_version = CURL_SSLVERSION_TLSv1_0;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
    case C_TLSV1_1: /* --tlsv1.1 */
      config->ssl_version = CURL_SSLVERSION_TLSv1_1;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
    case C_TLSV1_2: /* --tlsv1.2 */
      config->ssl_version = CURL_SSLVERSION_TLSv1_2;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
    case C_TLSV1_3: /* --tlsv1.3 */
      config->ssl_version = CURL_SSLVERSION_TLSv1_3;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_TIMECOND_IFMODSINCE`

```
        /* If-Modified-Since: (section 14.28 in RFC2068) */
        config->timecond = CURL_TIMECOND_IFMODSINCE;
        break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_TIMECOND_IFUNMODSINCE`

```
        /* If-Unmodified-Since:  (section 14.24 in RFC2068) */
        config->timecond = CURL_TIMECOND_IFUNMODSINCE;
        nextarg++;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_TIMECOND_LASTMOD`

```
        /* Last-Modified:  (section 14.29 in RFC2068) */
        config->timecond = CURL_TIMECOND_LASTMOD;
        nextarg++;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURL_TIMECOND_NONE`

```
          /* failed, remove time condition */
          config->timecond = CURL_TIMECOND_NONE;
          warnf(global,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `CURLcode`

```

static CURLcode set_trace_config(struct GlobalConfig *global,
                                 const char *config)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ABSTRACT_UNIX_SOCKET`

```
typedef enum {
  C_ABSTRACT_UNIX_SOCKET,
  C_ALPN,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ALPN`

```
  C_ABSTRACT_UNIX_SOCKET,
  C_ALPN,
  C_ALT_SVC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ALT_SVC`

```
  C_ALPN,
  C_ALT_SVC,
  C_ANYAUTH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ANYAUTH`

```
  C_ALT_SVC,
  C_ANYAUTH,
  C_APPEND,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_APPEND`

```
  C_ANYAUTH,
  C_APPEND,
  C_AWS_SIGV4,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_AWS_SIGV4`

```
  C_APPEND,
  C_AWS_SIGV4,
  C_BASIC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_BASIC`

```
  C_AWS_SIGV4,
  C_BASIC,
  C_BUFFER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_BUFFER`

```
  C_BASIC,
  C_BUFFER,
  C_CA_NATIVE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CACERT`

```
  C_CA_NATIVE,
  C_CACERT,
  C_CAPATH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CAPATH`

```
  C_CACERT,
  C_CAPATH,
  C_CERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CA_NATIVE`

```
  C_BUFFER,
  C_CA_NATIVE,
  C_CACERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CERT`

```
  C_CAPATH,
  C_CERT,
  C_CERT_STATUS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CERT_STATUS`

```
  C_CERT,
  C_CERT_STATUS,
  C_CERT_TYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CERT_TYPE`

```
  C_CERT_STATUS,
  C_CERT_TYPE,
  C_CIPHERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CIPHERS`

```
  C_CERT_TYPE,
  C_CIPHERS,
  C_CLOBBER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CLOBBER`

```
  C_CIPHERS,
  C_CLOBBER,
  C_COMPRESSED,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_COMPRESSED`

```
  C_CLOBBER,
  C_COMPRESSED,
  C_COMPRESSED_SSH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_COMPRESSED_SSH`

```
  C_COMPRESSED,
  C_COMPRESSED_SSH,
  C_CONFIG,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CONFIG`

```
  C_COMPRESSED_SSH,
  C_CONFIG,
  C_CONNECT_TIMEOUT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CONNECT_TIMEOUT`

```
  C_CONFIG,
  C_CONNECT_TIMEOUT,
  C_CONNECT_TO,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CONNECT_TO`

```
  C_CONNECT_TIMEOUT,
  C_CONNECT_TO,
  C_CONTINUE_AT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CONTINUE_AT`

```
  C_CONNECT_TO,
  C_CONTINUE_AT,
  C_COOKIE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_COOKIE`

```
  C_CONTINUE_AT,
  C_COOKIE,
  C_COOKIE_JAR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_COOKIE_JAR`

```
  C_COOKIE,
  C_COOKIE_JAR,
  C_CREATE_DIRS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CREATE_DIRS`

```
  C_COOKIE_JAR,
  C_CREATE_DIRS,
  C_CREATE_FILE_MODE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CREATE_FILE_MODE`

```
  C_CREATE_DIRS,
  C_CREATE_FILE_MODE,
  C_CRLF,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CRLF`

```
  C_CREATE_FILE_MODE,
  C_CRLF,
  C_CRLFILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CRLFILE`

```
  C_CRLF,
  C_CRLFILE,
  C_CURVES,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_CURVES`

```
  C_CRLFILE,
  C_CURVES,
  C_DATA,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DATA`

```
  C_CURVES,
  C_DATA,
  C_DATA_ASCII,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DATA_ASCII`

```
  C_DATA,
  C_DATA_ASCII,
  C_DATA_BINARY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DATA_BINARY`

```
  C_DATA_ASCII,
  C_DATA_BINARY,
  C_DATA_RAW,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DATA_RAW`

```
  C_DATA_BINARY,
  C_DATA_RAW,
  C_DATA_URLENCODE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DATA_URLENCODE`

```
  C_DATA_RAW,
  C_DATA_URLENCODE,
  C_DELEGATION,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DELEGATION`

```
  C_DATA_URLENCODE,
  C_DELEGATION,
  C_DIGEST,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DIGEST`

```
  C_DELEGATION,
  C_DIGEST,
  C_DISABLE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DISABLE`

```
  C_DIGEST,
  C_DISABLE,
  C_DISABLE_EPRT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DISABLE_EPRT`

```
  C_DISABLE,
  C_DISABLE_EPRT,
  C_DISABLE_EPSV,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DISABLE_EPSV`

```
  C_DISABLE_EPRT,
  C_DISABLE_EPSV,
  C_DISALLOW_USERNAME_IN_URL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DISALLOW_USERNAME_IN_URL`

```
  C_DISABLE_EPSV,
  C_DISALLOW_USERNAME_IN_URL,
  C_DNS_INTERFACE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DNS_INTERFACE`

```
  C_DISALLOW_USERNAME_IN_URL,
  C_DNS_INTERFACE,
  C_DNS_IPV4_ADDR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DNS_IPV4_ADDR`

```
  C_DNS_INTERFACE,
  C_DNS_IPV4_ADDR,
  C_DNS_IPV6_ADDR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DNS_IPV6_ADDR`

```
  C_DNS_IPV4_ADDR,
  C_DNS_IPV6_ADDR,
  C_DNS_SERVERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DNS_SERVERS`

```
  C_DNS_IPV6_ADDR,
  C_DNS_SERVERS,
  C_DOH_CERT_STATUS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DOH_CERT_STATUS`

```
  C_DNS_SERVERS,
  C_DOH_CERT_STATUS,
  C_DOH_INSECURE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DOH_INSECURE`

```
  C_DOH_CERT_STATUS,
  C_DOH_INSECURE,
  C_DOH_URL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DOH_URL`

```
  C_DOH_INSECURE,
  C_DOH_URL,
  C_DUMP_HEADER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_DUMP_HEADER`

```
  C_DOH_URL,
  C_DUMP_HEADER,
  C_ECH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ECH`

```
  C_DUMP_HEADER,
  C_ECH,
  C_EGD_FILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_EGD_FILE`

```
  C_ECH,
  C_EGD_FILE,
  C_ENGINE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ENGINE`

```
  C_EGD_FILE,
  C_ENGINE,
  C_EPRT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_EPRT`

```
  C_ENGINE,
  C_EPRT,
  C_EPSV,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_EPSV`

```
  C_EPRT,
  C_EPSV,
  C_ETAG_COMPARE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ETAG_COMPARE`

```
  C_EPSV,
  C_ETAG_COMPARE,
  C_ETAG_SAVE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_ETAG_SAVE`

```
  C_ETAG_COMPARE,
  C_ETAG_SAVE,
  C_EXPECT100_TIMEOUT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_EXPECT100_TIMEOUT`

```
  C_ETAG_SAVE,
  C_EXPECT100_TIMEOUT,
  C_FAIL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FAIL`

```
  C_EXPECT100_TIMEOUT,
  C_FAIL,
  C_FAIL_EARLY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FAIL_EARLY`

```
  C_FAIL,
  C_FAIL_EARLY,
  C_FAIL_WITH_BODY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FAIL_WITH_BODY`

```
  C_FAIL_EARLY,
  C_FAIL_WITH_BODY,
  C_FALSE_START,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FALSE_START`

```
  C_FAIL_WITH_BODY,
  C_FALSE_START,
  C_FORM,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FORM`

```
  C_FALSE_START,
  C_FORM,
  C_FORM_ESCAPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FORM_ESCAPE`

```
  C_FORM,
  C_FORM_ESCAPE,
  C_FORM_STRING,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FORM_STRING`

```
  C_FORM_ESCAPE,
  C_FORM_STRING,
  C_FTP_ACCOUNT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_ACCOUNT`

```
  C_FORM_STRING,
  C_FTP_ACCOUNT,
  C_FTP_ALTERNATIVE_TO_USER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_ALTERNATIVE_TO_USER`

```
  C_FTP_ACCOUNT,
  C_FTP_ALTERNATIVE_TO_USER,
  C_FTP_CREATE_DIRS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_CREATE_DIRS`

```
  C_FTP_ALTERNATIVE_TO_USER,
  C_FTP_CREATE_DIRS,
  C_FTP_METHOD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_METHOD`

```
  C_FTP_CREATE_DIRS,
  C_FTP_METHOD,
  C_FTP_PASV,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_PASV`

```
  C_FTP_METHOD,
  C_FTP_PASV,
  C_FTP_PORT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_PORT`

```
  C_FTP_PASV,
  C_FTP_PORT,
  C_FTP_PRET,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_PRET`

```
  C_FTP_PORT,
  C_FTP_PRET,
  C_FTP_SKIP_PASV_IP,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SKIP_PASV_IP`

```
  C_FTP_PRET,
  C_FTP_SKIP_PASV_IP,
  C_FTP_SSL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SSL`

```
  C_FTP_SKIP_PASV_IP,
  C_FTP_SSL,
  C_FTP_SSL_CCC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SSL_CCC`

```
  C_FTP_SSL,
  C_FTP_SSL_CCC,
  C_FTP_SSL_CCC_MODE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SSL_CCC_MODE`

```
  C_FTP_SSL_CCC,
  C_FTP_SSL_CCC_MODE,
  C_FTP_SSL_CONTROL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SSL_CONTROL`

```
  C_FTP_SSL_CCC_MODE,
  C_FTP_SSL_CONTROL,
  C_FTP_SSL_REQD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_FTP_SSL_REQD`

```
  C_FTP_SSL_CONTROL,
  C_FTP_SSL_REQD,
  C_GET,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_GET`

```
  C_FTP_SSL_REQD,
  C_GET,
  C_GLOBOFF,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_GLOBOFF`

```
  C_GET,
  C_GLOBOFF,
  C_HAPPY_EYEBALLS_TIMEOUT_MS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HAPPY_EYEBALLS_TIMEOUT_MS`

```
  C_GLOBOFF,
  C_HAPPY_EYEBALLS_TIMEOUT_MS,
  C_HAPROXY_CLIENTIP,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HAPROXY_CLIENTIP`

```
  C_HAPPY_EYEBALLS_TIMEOUT_MS,
  C_HAPROXY_CLIENTIP,
  C_HAPROXY_PROTOCOL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HAPROXY_PROTOCOL`

```
  C_HAPROXY_CLIENTIP,
  C_HAPROXY_PROTOCOL,
  C_HEAD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HEAD`

```
  C_HAPROXY_PROTOCOL,
  C_HEAD,
  C_HEADER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HEADER`

```
  C_HEAD,
  C_HEADER,
  C_HELP,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HELP`

```
  C_HEADER,
  C_HELP,
  C_HOSTPUBMD5,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HOSTPUBMD5`

```
  C_HELP,
  C_HOSTPUBMD5,
  C_HOSTPUBSHA256,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HOSTPUBSHA256`

```
  C_HOSTPUBMD5,
  C_HOSTPUBSHA256,
  C_HSTS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HSTS`

```
  C_HOSTPUBSHA256,
  C_HSTS,
  C_HTTP0_9,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP0_9`

```
  C_HSTS,
  C_HTTP0_9,
  C_HTTP1_0,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP1_0`

```
  C_HTTP0_9,
  C_HTTP1_0,
  C_HTTP1_1,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP1_1`

```
  C_HTTP1_0,
  C_HTTP1_1,
  C_HTTP2,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP2`

```
  C_HTTP1_1,
  C_HTTP2,
  C_HTTP2_PRIOR_KNOWLEDGE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP2_PRIOR_KNOWLEDGE`

```
  C_HTTP2,
  C_HTTP2_PRIOR_KNOWLEDGE,
  C_HTTP3,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP3`

```
  C_HTTP2_PRIOR_KNOWLEDGE,
  C_HTTP3,
  C_HTTP3_ONLY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_HTTP3_ONLY`

```
  C_HTTP3,
  C_HTTP3_ONLY,
  C_IGNORE_CONTENT_LENGTH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_IGNORE_CONTENT_LENGTH`

```
  C_HTTP3_ONLY,
  C_IGNORE_CONTENT_LENGTH,
  C_INCLUDE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_INCLUDE`

```
  C_IGNORE_CONTENT_LENGTH,
  C_INCLUDE,
  C_INSECURE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_INSECURE`

```
  C_INCLUDE,
  C_INSECURE,
  C_INTERFACE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_INTERFACE`

```
  C_INSECURE,
  C_INTERFACE,
  C_IPFS_GATEWAY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_IPFS_GATEWAY`

```
  C_INTERFACE,
  C_IPFS_GATEWAY,
  C_IPV4,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_IPV4`

```
  C_IPFS_GATEWAY,
  C_IPV4,
  C_IPV6,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_IPV6`

```
  C_IPV4,
  C_IPV6,
  C_JSON,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_IP_TOS`

```
  C_TRACE_TIME,
  C_IP_TOS,
  C_UNIX_SOCKET,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_JSON`

```
  C_IPV6,
  C_JSON,
  C_JUNK_SESSION_COOKIES,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_JUNK_SESSION_COOKIES`

```
  C_JSON,
  C_JUNK_SESSION_COOKIES,
  C_KEEPALIVE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KEEPALIVE`

```
  C_JUNK_SESSION_COOKIES,
  C_KEEPALIVE,
  C_KEEPALIVE_CNT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KEEPALIVE_CNT`

```
  C_KEEPALIVE,
  C_KEEPALIVE_CNT,
  C_KEEPALIVE_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KEEPALIVE_TIME`

```
  C_KEEPALIVE_CNT,
  C_KEEPALIVE_TIME,
  C_KEY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KEY`

```
  C_KEEPALIVE_TIME,
  C_KEY,
  C_KEY_TYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KEY_TYPE`

```
  C_KEY,
  C_KEY_TYPE,
  C_KRB,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KRB`

```
  C_KEY_TYPE,
  C_KRB,
  C_KRB4,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_KRB4`

```
  C_KRB,
  C_KRB4,
  C_LIBCURL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LIBCURL`

```
  C_KRB4,
  C_LIBCURL,
  C_LIMIT_RATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LIMIT_RATE`

```
  C_LIBCURL,
  C_LIMIT_RATE,
  C_LIST_ONLY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LIST_ONLY`

```
  C_LIMIT_RATE,
  C_LIST_ONLY,
  C_LOCAL_PORT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LOCAL_PORT`

```
  C_LIST_ONLY,
  C_LOCAL_PORT,
  C_LOCATION,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LOCATION`

```
  C_LOCAL_PORT,
  C_LOCATION,
  C_LOCATION_TRUSTED,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LOCATION_TRUSTED`

```
  C_LOCATION,
  C_LOCATION_TRUSTED,
  C_LOGIN_OPTIONS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_LOGIN_OPTIONS`

```
  C_LOCATION_TRUSTED,
  C_LOGIN_OPTIONS,
  C_MAIL_AUTH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAIL_AUTH`

```
  C_LOGIN_OPTIONS,
  C_MAIL_AUTH,
  C_MAIL_FROM,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAIL_FROM`

```
  C_MAIL_AUTH,
  C_MAIL_FROM,
  C_MAIL_RCPT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAIL_RCPT`

```
  C_MAIL_FROM,
  C_MAIL_RCPT,
  C_MAIL_RCPT_ALLOWFAILS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAIL_RCPT_ALLOWFAILS`

```
  C_MAIL_RCPT,
  C_MAIL_RCPT_ALLOWFAILS,
  C_MANUAL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MANUAL`

```
  C_MAIL_RCPT_ALLOWFAILS,
  C_MANUAL,
  C_MAX_FILESIZE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAX_FILESIZE`

```
  C_MANUAL,
  C_MAX_FILESIZE,
  C_MAX_REDIRS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAX_REDIRS`

```
  C_MAX_FILESIZE,
  C_MAX_REDIRS,
  C_MAX_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MAX_TIME`

```
  C_MAX_REDIRS,
  C_MAX_TIME,
  C_METALINK,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_METALINK`

```
  C_MAX_TIME,
  C_METALINK,
  C_MPTCP,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_MPTCP`

```
  C_METALINK,
  C_MPTCP,
  C_NEGOTIATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NEGOTIATE`

```
  C_MPTCP,
  C_NEGOTIATE,
  C_NETRC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NETRC`

```
  C_NEGOTIATE,
  C_NETRC,
  C_NETRC_FILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NETRC_FILE`

```
  C_NETRC,
  C_NETRC_FILE,
  C_NETRC_OPTIONAL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NETRC_OPTIONAL`

```
  C_NETRC_FILE,
  C_NETRC_OPTIONAL,
  C_NEXT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NEXT`

```
  C_NETRC_OPTIONAL,
  C_NEXT,
  C_NOPROXY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NOPROXY`

```
  C_NEXT,
  C_NOPROXY,
  C_NPN,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NPN`

```
  C_NOPROXY,
  C_NPN,
  C_NTLM,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NTLM`

```
  C_NPN,
  C_NTLM,
  C_NTLM_WB,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_NTLM_WB`

```
  C_NTLM,
  C_NTLM_WB,
  C_OAUTH2_BEARER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_OAUTH2_BEARER`

```
  C_NTLM_WB,
  C_OAUTH2_BEARER,
  C_OUTPUT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_OUTPUT`

```
  C_OAUTH2_BEARER,
  C_OUTPUT,
  C_OUTPUT_DIR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_OUTPUT_DIR`

```
  C_OUTPUT,
  C_OUTPUT_DIR,
  C_PARALLEL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PARALLEL`

```
  C_OUTPUT_DIR,
  C_PARALLEL,
  C_PARALLEL_IMMEDIATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PARALLEL_IMMEDIATE`

```
  C_PARALLEL,
  C_PARALLEL_IMMEDIATE,
  C_PARALLEL_MAX,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PARALLEL_MAX`

```
  C_PARALLEL_IMMEDIATE,
  C_PARALLEL_MAX,
  C_PASS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PASS`

```
  C_PARALLEL_MAX,
  C_PASS,
  C_PATH_AS_IS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PATH_AS_IS`

```
  C_PASS,
  C_PATH_AS_IS,
  C_PINNEDPUBKEY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PINNEDPUBKEY`

```
  C_PATH_AS_IS,
  C_PINNEDPUBKEY,
  C_POST301,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_POST301`

```
  C_PINNEDPUBKEY,
  C_POST301,
  C_POST302,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_POST302`

```
  C_POST301,
  C_POST302,
  C_POST303,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_POST303`

```
  C_POST302,
  C_POST303,
  C_PREPROXY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PREPROXY`

```
  C_POST303,
  C_PREPROXY,
  C_PROGRESS_BAR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROGRESS_BAR`

```
  C_PREPROXY,
  C_PROGRESS_BAR,
  C_PROGRESS_METER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROGRESS_METER`

```
  C_PROGRESS_BAR,
  C_PROGRESS_METER,
  C_PROTO,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROTO`

```
  C_PROGRESS_METER,
  C_PROTO,
  C_PROTO_DEFAULT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROTO_DEFAULT`

```
  C_PROTO,
  C_PROTO_DEFAULT,
  C_PROTO_REDIR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROTO_REDIR`

```
  C_PROTO_DEFAULT,
  C_PROTO_REDIR,
  C_PROXY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY`

```
  C_PROTO_REDIR,
  C_PROXY,
  C_PROXY_ANYAUTH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY1_0`

```
  C_PROXY_USER,
  C_PROXY1_0,
  C_PROXYTUNNEL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXYTUNNEL`

```
  C_PROXY1_0,
  C_PROXYTUNNEL,
  C_PUBKEY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_ANYAUTH`

```
  C_PROXY,
  C_PROXY_ANYAUTH,
  C_PROXY_BASIC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_BASIC`

```
  C_PROXY_ANYAUTH,
  C_PROXY_BASIC,
  C_PROXY_CA_NATIVE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CACERT`

```
  C_PROXY_CA_NATIVE,
  C_PROXY_CACERT,
  C_PROXY_CAPATH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CAPATH`

```
  C_PROXY_CACERT,
  C_PROXY_CAPATH,
  C_PROXY_CERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CA_NATIVE`

```
  C_PROXY_BASIC,
  C_PROXY_CA_NATIVE,
  C_PROXY_CACERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CERT`

```
  C_PROXY_CAPATH,
  C_PROXY_CERT,
  C_PROXY_CERT_TYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CERT_TYPE`

```
  C_PROXY_CERT,
  C_PROXY_CERT_TYPE,
  C_PROXY_CIPHERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CIPHERS`

```
  C_PROXY_CERT_TYPE,
  C_PROXY_CIPHERS,
  C_PROXY_CRLFILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_CRLFILE`

```
  C_PROXY_CIPHERS,
  C_PROXY_CRLFILE,
  C_PROXY_DIGEST,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_DIGEST`

```
  C_PROXY_CRLFILE,
  C_PROXY_DIGEST,
  C_PROXY_HEADER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_HEADER`

```
  C_PROXY_DIGEST,
  C_PROXY_HEADER,
  C_PROXY_HTTP2,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_HTTP2`

```
  C_PROXY_HEADER,
  C_PROXY_HTTP2,
  C_PROXY_INSECURE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_INSECURE`

```
  C_PROXY_HTTP2,
  C_PROXY_INSECURE,
  C_PROXY_KEY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_KEY`

```
  C_PROXY_INSECURE,
  C_PROXY_KEY,
  C_PROXY_KEY_TYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_KEY_TYPE`

```
  C_PROXY_KEY,
  C_PROXY_KEY_TYPE,
  C_PROXY_NEGOTIATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_NEGOTIATE`

```
  C_PROXY_KEY_TYPE,
  C_PROXY_NEGOTIATE,
  C_PROXY_NTLM,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_NTLM`

```
  C_PROXY_NEGOTIATE,
  C_PROXY_NTLM,
  C_PROXY_PASS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_PASS`

```
  C_PROXY_NTLM,
  C_PROXY_PASS,
  C_PROXY_PINNEDPUBKEY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_PINNEDPUBKEY`

```
  C_PROXY_PASS,
  C_PROXY_PINNEDPUBKEY,
  C_PROXY_SERVICE_NAME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_SERVICE_NAME`

```
  C_PROXY_PINNEDPUBKEY,
  C_PROXY_SERVICE_NAME,
  C_PROXY_SSL_ALLOW_BEAST,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_SSL_ALLOW_BEAST`

```
  C_PROXY_SERVICE_NAME,
  C_PROXY_SSL_ALLOW_BEAST,
  C_PROXY_SSL_AUTO_CLIENT_CERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_SSL_AUTO_CLIENT_CERT`

```
  C_PROXY_SSL_ALLOW_BEAST,
  C_PROXY_SSL_AUTO_CLIENT_CERT,
  C_PROXY_TLS13_CIPHERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_TLS13_CIPHERS`

```
  C_PROXY_SSL_AUTO_CLIENT_CERT,
  C_PROXY_TLS13_CIPHERS,
  C_PROXY_TLSAUTHTYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_TLSAUTHTYPE`

```
  C_PROXY_TLS13_CIPHERS,
  C_PROXY_TLSAUTHTYPE,
  C_PROXY_TLSPASSWORD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_TLSPASSWORD`

```
  C_PROXY_TLSAUTHTYPE,
  C_PROXY_TLSPASSWORD,
  C_PROXY_TLSUSER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_TLSUSER`

```
  C_PROXY_TLSPASSWORD,
  C_PROXY_TLSUSER,
  C_PROXY_TLSV1,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_TLSV1`

```
  C_PROXY_TLSUSER,
  C_PROXY_TLSV1,
  C_PROXY_USER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PROXY_USER`

```
  C_PROXY_TLSV1,
  C_PROXY_USER,
  C_PROXY1_0,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_PUBKEY`

```
  C_PROXYTUNNEL,
  C_PUBKEY,
  C_QUOTE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_QUOTE`

```
  C_PUBKEY,
  C_QUOTE,
  C_RANDOM_FILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RANDOM_FILE`

```
  C_QUOTE,
  C_RANDOM_FILE,
  C_RANGE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RANGE`

```
  C_RANDOM_FILE,
  C_RANGE,
  C_RATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RATE`

```
  C_RANGE,
  C_RATE,
  C_RAW,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RAW`

```
  C_RATE,
  C_RAW,
  C_REFERER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REFERER`

```
  C_RAW,
  C_REFERER,
  C_REMOTE_HEADER_NAME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REMOTE_HEADER_NAME`

```
  C_REFERER,
  C_REMOTE_HEADER_NAME,
  C_REMOTE_NAME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REMOTE_NAME`

```
  C_REMOTE_HEADER_NAME,
  C_REMOTE_NAME,
  C_REMOTE_NAME_ALL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REMOTE_NAME_ALL`

```
  C_REMOTE_NAME,
  C_REMOTE_NAME_ALL,
  C_REMOTE_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REMOTE_TIME`

```
  C_REMOTE_NAME_ALL,
  C_REMOTE_TIME,
  C_REMOVE_ON_ERROR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REMOVE_ON_ERROR`

```
  C_REMOTE_TIME,
  C_REMOVE_ON_ERROR,
  C_REQUEST,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REQUEST`

```
  C_REMOVE_ON_ERROR,
  C_REQUEST,
  C_REQUEST_TARGET,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_REQUEST_TARGET`

```
  C_REQUEST,
  C_REQUEST_TARGET,
  C_RESOLVE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RESOLVE`

```
  C_REQUEST_TARGET,
  C_RESOLVE,
  C_RETRY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RETRY`

```
  C_RESOLVE,
  C_RETRY,
  C_RETRY_ALL_ERRORS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RETRY_ALL_ERRORS`

```
  C_RETRY,
  C_RETRY_ALL_ERRORS,
  C_RETRY_CONNREFUSED,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RETRY_CONNREFUSED`

```
  C_RETRY_ALL_ERRORS,
  C_RETRY_CONNREFUSED,
  C_RETRY_DELAY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RETRY_DELAY`

```
  C_RETRY_CONNREFUSED,
  C_RETRY_DELAY,
  C_RETRY_MAX_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_RETRY_MAX_TIME`

```
  C_RETRY_DELAY,
  C_RETRY_MAX_TIME,
  C_SASL_AUTHZID,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SASL_AUTHZID`

```
  C_RETRY_MAX_TIME,
  C_SASL_AUTHZID,
  C_SASL_IR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SASL_IR`

```
  C_SASL_AUTHZID,
  C_SASL_IR,
  C_SERVICE_NAME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SERVICE_NAME`

```
  C_SASL_IR,
  C_SERVICE_NAME,
  C_SESSIONID,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SESSIONID`

```
  C_SERVICE_NAME,
  C_SESSIONID,
  C_SHOW_ERROR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SHOW_ERROR`

```
  C_SESSIONID,
  C_SHOW_ERROR,
  C_SILENT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SILENT`

```
  C_SHOW_ERROR,
  C_SILENT,
  C_SOCKS4,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS4`

```
  C_SILENT,
  C_SOCKS4,
  C_SOCKS4A,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS4A`

```
  C_SOCKS4,
  C_SOCKS4A,
  C_SOCKS5,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5`

```
  C_SOCKS4A,
  C_SOCKS5,
  C_SOCKS5_BASIC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5_BASIC`

```
  C_SOCKS5,
  C_SOCKS5_BASIC,
  C_SOCKS5_GSSAPI,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5_GSSAPI`

```
  C_SOCKS5_BASIC,
  C_SOCKS5_GSSAPI,
  C_SOCKS5_GSSAPI_NEC,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5_GSSAPI_NEC`

```
  C_SOCKS5_GSSAPI,
  C_SOCKS5_GSSAPI_NEC,
  C_SOCKS5_GSSAPI_SERVICE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5_GSSAPI_SERVICE`

```
  C_SOCKS5_GSSAPI_NEC,
  C_SOCKS5_GSSAPI_SERVICE,
  C_SOCKS5_HOSTNAME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SOCKS5_HOSTNAME`

```
  C_SOCKS5_GSSAPI_SERVICE,
  C_SOCKS5_HOSTNAME,
  C_SPEED_LIMIT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SPEED_LIMIT`

```
  C_SOCKS5_HOSTNAME,
  C_SPEED_LIMIT,
  C_SPEED_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SPEED_TIME`

```
  C_SPEED_LIMIT,
  C_SPEED_TIME,
  C_SSL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL`

```
  C_SPEED_TIME,
  C_SSL,
  C_SSL_ALLOW_BEAST,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSLV2`

```
  C_SSL_REVOKE_BEST_EFFORT,
  C_SSLV2,
  C_SSLV3,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSLV3`

```
  C_SSLV2,
  C_SSLV3,
  C_STDERR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL_ALLOW_BEAST`

```
  C_SSL,
  C_SSL_ALLOW_BEAST,
  C_SSL_AUTO_CLIENT_CERT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL_AUTO_CLIENT_CERT`

```
  C_SSL_ALLOW_BEAST,
  C_SSL_AUTO_CLIENT_CERT,
  C_SSL_NO_REVOKE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL_NO_REVOKE`

```
  C_SSL_AUTO_CLIENT_CERT,
  C_SSL_NO_REVOKE,
  C_SSL_REQD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL_REQD`

```
  C_SSL_NO_REVOKE,
  C_SSL_REQD,
  C_SSL_REVOKE_BEST_EFFORT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SSL_REVOKE_BEST_EFFORT`

```
  C_SSL_REQD,
  C_SSL_REVOKE_BEST_EFFORT,
  C_SSLV2,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_STDERR`

```
  C_SSLV3,
  C_STDERR,
  C_STYLED_OUTPUT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_STYLED_OUTPUT`

```
  C_STDERR,
  C_STYLED_OUTPUT,
  C_SUPPRESS_CONNECT_HEADERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_SUPPRESS_CONNECT_HEADERS`

```
  C_STYLED_OUTPUT,
  C_SUPPRESS_CONNECT_HEADERS,
  C_TCP_FASTOPEN,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TCP_FASTOPEN`

```
  C_SUPPRESS_CONNECT_HEADERS,
  C_TCP_FASTOPEN,
  C_TCP_NODELAY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TCP_NODELAY`

```
  C_TCP_FASTOPEN,
  C_TCP_NODELAY,
  C_TELNET_OPTION,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TELNET_OPTION`

```
  C_TCP_NODELAY,
  C_TELNET_OPTION,
  C_TEST_EVENT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TEST_EVENT`

```
  C_TELNET_OPTION,
  C_TEST_EVENT,
  C_TFTP_BLKSIZE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TFTP_BLKSIZE`

```
  C_TEST_EVENT,
  C_TFTP_BLKSIZE,
  C_TFTP_NO_OPTIONS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TFTP_NO_OPTIONS`

```
  C_TFTP_BLKSIZE,
  C_TFTP_NO_OPTIONS,
  C_TIME_COND,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TIME_COND`

```
  C_TFTP_NO_OPTIONS,
  C_TIME_COND,
  C_TLS_MAX,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLS13_CIPHERS`

```
  C_TLS_MAX,
  C_TLS13_CIPHERS,
  C_TLSAUTHTYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSAUTHTYPE`

```
  C_TLS13_CIPHERS,
  C_TLSAUTHTYPE,
  C_TLSPASSWORD,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSPASSWORD`

```
  C_TLSAUTHTYPE,
  C_TLSPASSWORD,
  C_TLSUSER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSUSER`

```
  C_TLSPASSWORD,
  C_TLSUSER,
  C_TLSV1,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSV1`

```
  C_TLSUSER,
  C_TLSV1,
  C_TLSV1_0,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSV1_0`

```
  C_TLSV1,
  C_TLSV1_0,
  C_TLSV1_1,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSV1_1`

```
  C_TLSV1_0,
  C_TLSV1_1,
  C_TLSV1_2,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSV1_2`

```
  C_TLSV1_1,
  C_TLSV1_2,
  C_TLSV1_3,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLSV1_3`

```
  C_TLSV1_2,
  C_TLSV1_3,
  C_TR_ENCODING,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TLS_MAX`

```
  C_TIME_COND,
  C_TLS_MAX,
  C_TLS13_CIPHERS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TRACE`

```
  C_TR_ENCODING,
  C_TRACE,
  C_TRACE_ASCII,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TRACE_ASCII`

```
  C_TRACE,
  C_TRACE_ASCII,
  C_TRACE_CONFIG,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TRACE_CONFIG`

```
  C_TRACE_ASCII,
  C_TRACE_CONFIG,
  C_TRACE_IDS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TRACE_IDS`

```
  C_TRACE_CONFIG,
  C_TRACE_IDS,
  C_TRACE_TIME,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TRACE_TIME`

```
  C_TRACE_IDS,
  C_TRACE_TIME,
  C_IP_TOS,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_TR_ENCODING`

```
  C_TLSV1_3,
  C_TR_ENCODING,
  C_TRACE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_UNIX_SOCKET`

```
  C_IP_TOS,
  C_UNIX_SOCKET,
  C_UPLOAD_FILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_UPLOAD_FILE`

```
  C_UNIX_SOCKET,
  C_UPLOAD_FILE,
  C_URL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_URL`

```
  C_UPLOAD_FILE,
  C_URL,
  C_URL_QUERY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_URL_QUERY`

```
  C_URL,
  C_URL_QUERY,
  C_USE_ASCII,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_USER`

```
  C_USE_ASCII,
  C_USER,
  C_USER_AGENT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_USER_AGENT`

```
  C_USER,
  C_USER_AGENT,
  C_VARIABLE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_USE_ASCII`

```
  C_URL_QUERY,
  C_USE_ASCII,
  C_USER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_VARIABLE`

```
  C_USER_AGENT,
  C_VARIABLE,
  C_VERBOSE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_VERBOSE`

```
  C_VARIABLE,
  C_VERBOSE,
  C_VERSION,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_VERSION`

```
  C_VERBOSE,
  C_VERSION,
  C_VLAN_PRIORITY,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_VLAN_PRIORITY`

```
  C_VERSION,
  C_VLAN_PRIORITY,
  C_WDEBUG,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_WDEBUG`

```
  C_VLAN_PRIORITY,
  C_WDEBUG,
  C_WRITE_OUT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_WRITE_OUT`

```
  C_WDEBUG,
  C_WRITE_OUT,
  C_XATTR
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `C_XATTR`

```
  C_WRITE_OUT,
  C_XATTR
} cmdline_t;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Case`

```
   *
   * Case 2: we first load the file using that name and then encode
   * the content.
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Continue`

```
    case C_LOCATION_TRUSTED: /* --location-trusted */
      /* Continue to send authentication (user+password) when following
       * locations, even...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Controlled`

```
  ParameterError err = PARAM_OK;
  bool toggle = TRUE; /* how to switch boolean options, on or off. Controlled
                         by using --OPT...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Couldn`

```
            warnf(global,
                  "Couldn't read file \"%s\" "
                  "specified for \"--ech ecl:\" option",
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Curl_safefree`

```
    parse_cert_parameter(nextarg, &certname, &passphrase);
    Curl_safefree(*file);
    *file = certname;
```

[↑ Back to docs](tool_getparam_c_docs.md)


## D

### `DASH`

```
    case C_RANGE: /* --range */
      /* Specifying a range WITHOUT A DASH will create an illegal HTTP range
         (and will not actually be range ...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `DEBUGBUILD`

```
    case C_TEST_EVENT: /* --test-event */
#ifdef DEBUGBUILD
      global->test_event_based = toggle;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `DENY_BLANK`

```
#define ALLOW_BLANK TRUE
#define DENY_BLANK FALSE

```

[↑ Back to docs](tool_getparam_c_docs.md)

### `DNS`

```
  C_DISALLOW_USERNAME_IN_URL,
  C_DNS_INTERFACE,
  C_DNS_IPV4_ADDR,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Disabling`

```
                "Illegal date format for -z, --time-cond (and not "
                "a filename). Disabling time condition. "
                "See cur...
```

[↑ Back to docs](tool_getparam_c_docs.md)


## E

### `ECHConfigList`

```
      else if(strlen(nextarg) > 5 && strncasecompare("ecl:", nextarg, 4)) {
        /* an ECHConfigList */
        if('@' != *(nextarg + 4)) {
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ECT0`

```
  {"CS7",  0xe0},
  {"ECT0", 0x02},
  {"ECT1", 0x01},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ECT1`

```
  C_ETAG_SAVE,
  C_EXPECT100_TIMEOUT,
  C_FAIL,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_getparam_c_docs.md)


## F

### `FALLTHROUGH`

```
      config->unrestricted_auth = toggle;
      FALLTHROUGH();
    case C_LOCATION: /* --location */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `FALSE`

```
#define ALLOW_BLANK TRUE
#define DENY_BLANK FALSE

```

[↑ Back to docs](tool_getparam_c_docs.md)

### `FILE`

```
  C_CREATE_DIRS,
  C_CREATE_FILE_MODE,
  C_CRLF,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `FOPEN_READTEXT`

```
          else {
            file = fopen(nextarg, FOPEN_READTEXT);
          }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `FTP`

```
  C_FORM_STRING,
  C_FTP_ACCOUNT,
  C_FTP_ALTERNATIVE_TO_USER,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Failed`

```
      if(!file) {
        errorf(global, "Failed to open %s", p);
        return PARAM_READ_ERROR;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Follow`

```
    case C_LOCATION: /* --location */
      config->followlocation = toggle; /* Follow Location: HTTP headers */
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)


## G

### `GETOUT_NOUPLOAD`

```
      if(!*nextarg)
        url->flags |= GETOUT_NOUPLOAD;
      else {
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GETOUT_OUTFILE`

```
           an "empty" node */
        while(config->url_out && (config->url_out->flags & GETOUT_OUTFILE))
          config->url_out = config->url_out-...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GETOUT_UPLOAD`

```
           an "empty" node */
        while(config->url_ul && (config->url_ul->flags & GETOUT_UPLOAD))
          config->url_ul = config->url_ul->next...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GETOUT_URL`

```
           an "empty" node */
        while(config->url_get && (config->url_get->flags & GETOUT_URL))
          config->url_get = config->url_get->nex...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GETOUT_USEREMOTE`

```
    case C_REMOTE_NAME_ALL: /* --remote-name-all */
      config->default_node_flags = toggle?GETOUT_USEREMOTE:0;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Get`

```
static void
GetFileAndPassword(char *nextarg, char **file, char **password)
{
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GetFileAndPassword`

```
static void
GetFileAndPassword(char *nextarg, char **file, char **password)
{
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GetSizeParameter`

```
  */
static ParameterError GetSizeParameter(struct GlobalConfig *global,
                                       const char *arg,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `GlobalConfig`

```
  */
static ParameterError GetSizeParameter(struct GlobalConfig *global,
                                       const char *arg,
```

[↑ Back to docs](tool_getparam_c_docs.md)


## H

### `HAVE_WRITABLE_ARGV`

```

#ifdef HAVE_WRITABLE_ARGV
static void cleanarg(argv_item_t str)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `HTTP`

```
  C_HSTS,
  C_HTTP0_9,
  C_HTTP1_0,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `HTTPREQ_GET`

```
      if(SetHTTPrequest(config,
                        (config->no_body)?HTTPREQ_HEAD:HTTPREQ_GET,
                        &config->httpreq))
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `HTTPREQ_HEAD`

```
      if(SetHTTPrequest(config,
                        (config->no_body)?HTTPREQ_HEAD:HTTPREQ_GET,
                        &config->httpreq))
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `HTTPREQ_MIMEPOST`

```
        err = PARAM_BAD_USE;
      else if(SetHTTPrequest(config, HTTPREQ_MIMEPOST, &config->httpreq))
        err = PARAM_BAD_USE;
```

[↑ Back to docs](tool_getparam_c_docs.md)


## I

### `ISALPHA`

```
         (cert_parameter[2] == '\\' || cert_parameter[2] == '/') &&
         (ISALPHA(cert_parameter[0])) ) {
        /* colon in the second column, f...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ISDIGIT`

```
      char *p = nextarg;
      while(ISDIGIT(*p))
        p++;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Ignores`

```
    case C_SSLV2: /* --sslv2 */
      warnf(global, "Ignores instruction to use SSLv2");
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Illegal`

```
          warnf(global,
                "Illegal date format for -z, --time-cond (and not "
                "a filename). Disabling time condition. "
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Indirect`

```
        else {
          /* Indirect case: @filename or @- for stdin */
          char *tmpcfg = NULL;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Initialise`

```
            if(config->next) {
              /* Initialise the newly created config */
              config_init(config->next);
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Invalid`

```
          if(!ISDIGIT(*tmp_range) && *tmp_range != '-' && *tmp_range != ',') {
            warnf(global, "Invalid character is found in given range. "...
```

[↑ Back to docs](tool_getparam_c_docs.md)


## J

### `Just`

```

      /* Just add the URL please */
      result = getparameter("--url", orig_opt, argv[i], &used, global, config);
```

[↑ Back to docs](tool_getparam_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_getparam_c_docs.md)

### `LONG_MAX`

```
    case C_RETRY_DELAY: /* --retry-delay */
      err = str2unummax(&config->retry_delay, nextarg, LONG_MAX/1000);
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `LOWCOST`

```
  {"LE",   0x04},
  {"LOWCOST",     0x02},
  {"LOWDELAY",    0x10},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `LOWDELAY`

```
  {"LOWCOST",     0x02},
  {"LOWDELAY",    0x10},
  {"MINCOST",     0x02},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Last`

```
      case '=':
        /* Last-Modified:  (section 14.29 in RFC2068) */
        config->timecond = CURL_TIMECOND_LASTMOD;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Location`

```
    case C_LOCATION: /* --location */
      config->followlocation = toggle; /* Follow Location: HTTP headers */
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `LongShort`

```

struct LongShort {
  const char *lname;  /* long name option */
```

[↑ Back to docs](tool_getparam_c_docs.md)


## M

### `MAX_PARALLEL`

```
        break;
      if(val > MAX_PARALLEL)
        global->parallel_max = MAX_PARALLEL;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `MAX_QUERY_LEN`

```

#define MAX_QUERY_LEN 100000 /* larger is not likely to ever work */
static ParameterError url_query(char *nextarg,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `MINCOST`

```
  {"LOWDELAY",    0x10},
  {"MINCOST",     0x02},
  {"RELIABILITY", 0x04},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `MSDOS`

```

#ifdef MSDOS
#  define USE_WATT32
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `MUST`

```

/* this array MUST be alphasorted based on the 'lname' */
static const struct LongShort aliases[]= {
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Modified`

```
      default:
        /* If-Modified-Since: (section 14.28 in RFC2068) */
        config->timecond = CURL_TIMECOND_IFMODSINCE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Move`

```

              /* Move onto the new config */
              config->next->prev = config;
```

[↑ Back to docs](tool_getparam_c_docs.md)


## N

### `NOTE`

```
         this will make us try to get the "default" address.
         NOTE: this is a changed behavior since the released 4.1!
      */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `NULL`

```
    free(*str);
    *str = NULL;
  }
```

[↑ Back to docs](tool_getparam_c_docs.md)


## O

### `OPTION`

```
  C_LOCATION_TRUSTED,
  C_LOGIN_OPTIONS,
  C_MAIL_AUTH,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `OperationConfig`

```
static void sethttpver(struct GlobalConfig *global,
                       struct OperationConfig *config,
                       long httpversion)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Overrides`

```
     (config->httpversion != httpversion))
    warnf(global, "Overrides previous HTTP version option");

```

[↑ Back to docs](tool_getparam_c_docs.md)


## P

### `PARALLEL_DEFAULT`

```
      else if(val < 1)
        global->parallel_max = PARALLEL_DEFAULT;
      else
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_BAD_NUMERIC`

```
      if(!err && (config->maxredirs < -1))
        err = PARAM_BAD_NUMERIC;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_BAD_USE`

```
    warnf(global, "invalid number specified for %s", which);
    return PARAM_BAD_USE;
  }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_BLANK_STRING`

```
    if(!allowblank && !val[0])
      return PARAM_BLANK_STRING;

```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_CONTDISP_RESUME_FROM`

```
    else if(config->resume_from_current)
      result = PARAM_CONTDISP_RESUME_FROM;
  }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_CONTDISP_SHOW_HEADER`

```
    if(config->show_headers)
      result = PARAM_CONTDISP_SHOW_HEADER;
    else if(config->resume_from_current)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_ENGINES_REQUESTED`

```
         config->engine && !strcmp(config->engine, "list")) {
        err = PARAM_ENGINES_REQUESTED;
      }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_EXPAND_ERROR`

```
        /* --expand on an option that is not a string or a filename */
        err = PARAM_EXPAND_ERROR;
        goto error;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_HELP_REQUESTED`

```
        }
        err = PARAM_HELP_REQUESTED;
      }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_LIBCURL_DOESNT_SUPPORT`

```
      if(!curlinfo->ares_num) /* c-ares is needed for this */
        err = PARAM_LIBCURL_DOESNT_SUPPORT;
      else
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_MANUAL_REQUESTED`

```
#endif
        err = PARAM_MANUAL_REQUESTED;
      }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_NEXT_OPERATION`

```
    case C_NEXT: /* --next */
      err = PARAM_NEXT_OPERATION;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_NO_MEM`

```
    if(!*str)
      return PARAM_NO_MEM;
  }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_NO_NOT_BOOLEAN`

```
      /* --no- prefixed an option that is not boolean! */
      err = PARAM_NO_NOT_BOOLEAN;
      goto error;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_NO_PREFIX`

```
    else if((a->desc == ARG_NONE) && !toggle) {
      err = PARAM_NO_PREFIX;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_NUMBER_TOO_LARGE`

```
    if(value > (CURL_OFF_T_MAX / (1024*1024*1024)))
      return PARAM_NUMBER_TOO_LARGE;
    value *= 1024*1024*1024;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_OK`

```
  }
  return PARAM_OK;
}
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_OPTION_UNKNOWN`

```
    else {
      err = PARAM_OPTION_UNKNOWN;
      goto error;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_READ_ERROR`

```
        errorf(global, "Failed to open %s", p);
        return PARAM_READ_ERROR;
      }
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_REQUIRES_PARAMETER`

```
      else if(!nextarg) {
        err = PARAM_REQUIRES_PARAMETER;
        break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PARAM_VERSION_INFO_REQUESTED`

```
      if(toggle)    /* --no-version yields no output! */
        err = PARAM_VERSION_INFO_REQUESTED;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PASV`

```
  C_FTP_METHOD,
  C_FTP_PASV,
  C_FTP_PORT,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PKCS`

```
  /* next less trivial: cert_parameter starts 'pkcs11:' and thus
   * looks like a RFC7512 PKCS#11 URI which can be used as-is.
   * Also if cert_para...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `PORT`

```
  C_FTP_PASV,
  C_FTP_PORT,
  C_FTP_PRET,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `POST`

```
  C_PINNEDPUBKEY,
  C_POST301,
  C_POST302,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `ParameterError`

```

static ParameterError getstr(char **str, const char *val, bool allowblank)
{
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Proxy`

```
    case C_PROXY_USER: /* --proxy-user */
      /* Proxy user:password  */
      err = getstr(&config->proxyuserpwd, nextarg, ALLOW_BLANK);
```

[↑ Back to docs](tool_getparam_c_docs.md)


## Q

### `QUOTE`

```
  C_PUBKEY,
  C_QUOTE,
  C_RANDOM_FILE,
```

[↑ Back to docs](tool_getparam_c_docs.md)


## R

### `RELIABILITY`

```
  {"MINCOST",     0x02},
  {"RELIABILITY", 0x04},
  {"THROUGHPUT",  0x08},
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `RFC1866`

```

/* Replace (in-place) '%20' by '+' according to RFC1866 */
static size_t replace_url_encoded_space_by_plus(char *url)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `RFC2068`

```
      default:
        /* If-Modified-Since: (section 14.28 in RFC2068) */
        config->timecond = CURL_TIMECOND_IFMODSINCE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `RFC7512`

```
  /* next less trivial: cert_parameter starts 'pkcs11:' and thus
   * looks like a RFC7512 PKCS#11 URI which can be used as-is.
   * Also if cert_para...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Replace`

```

/* Replace (in-place) '%20' by '+' according to RFC1866 */
static size_t replace_url_encoded_space_by_plus(char *url)
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Reset`

```
        if(result == PARAM_NEXT_OPERATION) {
          /* Reset result as PARAM_NEXT_OPERATION is only used here and not
             returned from th...
```

[↑ Back to docs](tool_getparam_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `SRP`

```
        err = getstr(&config->tls_authtype, nextarg, DENY_BLANK);
        if(!err && strcmp(config->tls_authtype, "SRP"))
          err = PARAM_LIBCUR...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `SSLv2`

```
    case C_SSLV2: /* --sslv2 */
      warnf(global, "Ignores instruction to use SSLv2");
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `SSLv3`

```
    case C_SSLV3: /* --sslv3 */
      warnf(global, "Ignores instruction to use SSLv3");
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `STOR`

```
    case C_APPEND: /* --append */
      /* This makes the FTP sessions use APPE instead of STOR */
      config->ftp_append = toggle;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `See`

```
 * We allow ':' and '\' to be escaped by '\' so that we can use certificate
 * nicknames containing ':'. See <https://sourceforge.net/p/curl/bugs/1196...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Set`

```
        err = PARAM_BAD_USE;
      else if(SetHTTPrequest(config, HTTPREQ_MIMEPOST, &config->httpreq))
        err = PARAM_BAD_USE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `SetHTTPrequest`

```
        err = PARAM_BAD_USE;
      else if(SetHTTPrequest(config, HTTPREQ_MIMEPOST, &config->httpreq))
        err = PARAM_BAD_USE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Simple`

```
    else {
      /* Simple case: just a string, with a keyword */
      err = getstr(&config->ech, nextarg, DENY_BLANK);
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Since`

```
    case ':':
      /* Since we live in a world of weirdness and confusion, the win32
         dudes can use : when using drive letters and thus c:\fi...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Specifying`

```
    case C_RANGE: /* --range */
      /* Specifying a range WITHOUT A DASH will create an illegal HTTP range
         (and will not actually be range ...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Split`

```

/* Split the argument of -E to 'certname' and 'passphrase' separated by colon.
 * We allow ':' and '\' to be escaped by '\' so that we can use certif...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getparam_c_docs.md)


## T

### `TCP`

```
  C_METALINK,
  C_MPTCP,
  C_NEGOTIATE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `THROUGHPUT`

```
  {"RELIABILITY", 0x04},
  {"THROUGHPUT",  0x08},
  {"VOICE-ADMIT", 0xb0}
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TLS`

```
  C_PROXY_SSL_AUTO_CLIENT_CERT,
  C_PROXY_TLS13_CIPHERS,
  C_PROXY_TLSAUTHTYPE,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TOSEntry`

```

struct TOSEntry {
  const char *name;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRACE_ASCII`

```
  C_TRACE,
  C_TRACE_ASCII,
  C_TRACE_CONFIG,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRACE_BIN`

```
      if(!err) {
        if(global->tracetype && (global->tracetype != TRACE_BIN))
          warnf(global, "--trace overrides an earlier trace/verbose...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRACE_NONE`

```
        /* verbose is disabled here */
        global->tracetype = TRACE_NONE;
      break;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRACE_PLAIN`

```
        else {
          if(global->tracetype && (global->tracetype != TRACE_PLAIN))
            warnf(global,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRANSFER`

```
      case '-':
        /* prefixed with a dash makes it a POST TRANSFER one */
        nextarg++;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `TRUE`

```

#define ALLOW_BLANK TRUE
#define DENY_BLANK FALSE
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Telnet`

```
    case C_TELNET_OPTION: /* --telnet-option */
      /* Telnet options */
      err = add2list(&config->telnet_options, nextarg);
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Try`

```
    case C_HTTP3: /* --http3: */
      /* Try HTTP/3, allow fallback */
      if(!feature_http3)
```

[↑ Back to docs](tool_getparam_c_docs.md)


## U

### `UNITTESTS`

```
 * for details. */
#ifndef UNITTESTS
static
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `URI`

```
  /* next less trivial: cert_parameter starts 'pkcs11:' and thus
   * looks like a RFC7512 PKCS#11 URI which can be used as-is.
   * Also if cert_para...
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `USE_ECH`

```
      break;
#ifndef USE_ECH
    case C_ECH: /* --ech, not implemented by default */
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `USE_MANUAL`

```
      if(toggle) { /* --no-manual shows no manual... */
#ifndef USE_MANUAL
        warnf(global,
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `USE_WATT32`

```
#ifdef MSDOS
#  define USE_WATT32
#endif
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Unmodified`

```
      case '-':
        /* If-Unmodified-Since:  (section 14.24 in RFC2068) */
        config->timecond = CURL_TIMECOND_IFUNMODSINCE;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Update`

```

              /* Update the last config pointer */
              global->last = config->next;
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Use`

```
  default:
    warnf(global, "unsupported %s unit. Use G, M, K or B", which);
    return PARAM_BAD_USE;
```

[↑ Back to docs](tool_getparam_c_docs.md)


## V

### `VOICE`

```
  {"THROUGHPUT",  0x08},
  {"VOICE-ADMIT", 0xb0}
};
```

[↑ Back to docs](tool_getparam_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getparam_c_docs.md)

### `Windows`

```
#endif
      /* escaped colons and Windows drive letter colons were handled
       * above; if we are still here, this is a separating colon */
```

[↑ Back to docs](tool_getparam_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getparam_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
