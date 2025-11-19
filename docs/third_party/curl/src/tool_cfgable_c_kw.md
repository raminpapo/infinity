# Keywords Index: tool_cfgable.c

**Source:** `third_party/curl/src/tool_cfgable.c`
**Total Keywords:** 222

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `altsvc`

```
  Curl_safefree(config->useragent);
  Curl_safefree(config->altsvc);
  Curl_safefree(config->hsts);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `aws_sigv4`

```

  Curl_safefree(config->aws_sigv4);
  Curl_safefree(config->proto_str);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## C

### `CLOBBER_DEFAULT`

```
  config->ftp_skip_ip = TRUE;
  config->file_clobber_mode = CLOBBER_DEFAULT;
  curlx_dyn_init(&config->postdata, MAX_FILE2MEMORY);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `CURL_HET_DEFAULT`

```
  config->tcp_nodelay = TRUE; /* enabled by default */
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
  config->http09_allowed = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Curl_dyn_free`

```

  Curl_dyn_free(&config->postdata);
  Curl_safefree(config->query);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Curl_safefree`

```

  Curl_safefree(config->useragent);
  Curl_safefree(config->altsvc);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cacert`

```
  Curl_safefree(config->proxy_cert_type);
  Curl_safefree(config->cacert);
  Curl_safefree(config->login_options);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `capath`

```
  Curl_safefree(config->proxy_cacert);
  Curl_safefree(config->capath);
  Curl_safefree(config->proxy_capath);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cert`

```
  Curl_safefree(config->proxy_cipher13_list);
  Curl_safefree(config->cert);
  Curl_safefree(config->proxy_cert);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cert_type`

```
  Curl_safefree(config->proxy_cert);
  Curl_safefree(config->cert_type);
  Curl_safefree(config->proxy_cert_type);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cipher13_list`

```
  Curl_safefree(config->proxy_cipher_list);
  Curl_safefree(config->cipher13_list);
  Curl_safefree(config->proxy_cipher13_list);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cipher_list`

```
  Curl_safefree(config->doh_url);
  Curl_safefree(config->cipher_list);
  Curl_safefree(config->proxy_cipher_list);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `config`

```

void config_init(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `config_free`

```

void config_free(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `config_init`

```

void config_init(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `connect_to`

```
  curl_slist_free_all(config->resolve);
  curl_slist_free_all(config->connect_to);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cookiefiles`

```
  Curl_safefree(config->cookiejar);
  curl_slist_free_all(config->cookiefiles);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cookiejar`

```
  curl_slist_free_all(config->cookies);
  Curl_safefree(config->cookiejar);
  curl_slist_free_all(config->cookiefiles);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `cookies`

```
  Curl_safefree(config->haproxy_clientip);
  curl_slist_free_all(config->cookies);
  Curl_safefree(config->cookiejar);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `create_dirs`

```
  config->use_httpget = FALSE;
  config->create_dirs = FALSE;
  config->maxredirs = DEFAULT_MAXREDIRS;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `crlfile`

```
  Curl_safefree(config->proxy_capath);
  Curl_safefree(config->crlfile);
  Curl_safefree(config->pinnedpubkey);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `curl_mime_free`

```

  curl_mime_free(config->mimepost);
  config->mimepost = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `curl_slist_free_all`

```
  Curl_safefree(config->haproxy_clientip);
  curl_slist_free_all(config->cookies);
  Curl_safefree(config->cookiejar);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `curlx_dyn_init`

```
  config->file_clobber_mode = CLOBBER_DEFAULT;
  curlx_dyn_init(&config->postdata, MAX_FILE2MEMORY);
}
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `customrequest`

```
  Curl_safefree(config->request_target);
  Curl_safefree(config->customrequest);
  Curl_safefree(config->krblevel);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## D

### `DEFAULT_MAXREDIRS`

```
  config->create_dirs = FALSE;
  config->maxredirs = DEFAULT_MAXREDIRS;
  config->proto_present = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `default`

```
  config->proto_redir_present = FALSE;
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `dns_interface`

```
  Curl_safefree(config->dns_ipv4_addr);
  Curl_safefree(config->dns_interface);
  Curl_safefree(config->dns_servers);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `dns_ipv4_addr`

```
  Curl_safefree(config->dns_ipv6_addr);
  Curl_safefree(config->dns_ipv4_addr);
  Curl_safefree(config->dns_interface);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `dns_ipv6_addr`

```

  Curl_safefree(config->dns_ipv6_addr);
  Curl_safefree(config->dns_ipv4_addr);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `dns_servers`

```
  Curl_safefree(config->dns_interface);
  Curl_safefree(config->dns_servers);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `doh_url`

```
  Curl_safefree(config->ipfs_gateway);
  Curl_safefree(config->doh_url);
  Curl_safefree(config->cipher_list);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## E

### `each`

```

  /* Free each of the structures in reverse order */
  while(last) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ech`

```
#ifdef USE_ECH
  Curl_safefree(config->ech);
  config->ech = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ech_config`

```
  config->ech = NULL;
  Curl_safefree(config->ech_config);
  config->ech_config = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ech_public`

```
  config->ech_config = NULL;
  Curl_safefree(config->ech_public);
  config->ech_public = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `enabled`

```
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `endif`

```
  config->ech_public = NULL;
#endif
}
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `engine`

```
  Curl_safefree(config->hostpubsha256);
  Curl_safefree(config->engine);
  Curl_safefree(config->etag_save_file);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `etag_compare_file`

```
  Curl_safefree(config->etag_save_file);
  Curl_safefree(config->etag_compare_file);
  Curl_safefree(config->ssl_ec_curves);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `etag_save_file`

```
  Curl_safefree(config->engine);
  Curl_safefree(config->etag_save_file);
  Curl_safefree(config->etag_compare_file);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## F

### `FALSE`

```

  config->use_httpget = FALSE;
  config->create_dirs = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Free`

```

  /* Free each of the structures in reverse order */
  while(last) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `file_clobber_mode`

```
  config->ftp_skip_ip = TRUE;
  config->file_clobber_mode = CLOBBER_DEFAULT;
  curlx_dyn_init(&config->postdata, MAX_FILE2MEMORY);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `free`

```

static void free_config_fields(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `free_config_fields`

```

static void free_config_fields(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ftp_account`

```

  Curl_safefree(config->ftp_account);
  Curl_safefree(config->ftp_alternative_to_user);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ftp_alternative_to_user`

```
  Curl_safefree(config->ftp_account);
  Curl_safefree(config->ftp_alternative_to_user);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ftp_skip_ip`

```
  config->http09_allowed = FALSE;
  config->ftp_skip_ip = TRUE;
  config->file_clobber_mode = CLOBBER_DEFAULT;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ftpport`

```
  Curl_safefree(config->headerfile);
  Curl_safefree(config->ftpport);
  Curl_safefree(config->iface);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## G

### `getout`

```
{
  struct getout *urlnode;

```

[↑ Back to docs](tool_cfgable_c_docs.md)


## H

### `happy_eyeballs_timeout_ms`

```
  config->tcp_nodelay = TRUE; /* enabled by default */
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
  config->http09_allowed = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `haproxy_clientip`

```
  Curl_safefree(config->hsts);
  Curl_safefree(config->haproxy_clientip);
  curl_slist_free_all(config->cookies);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `headerfile`

```

  Curl_safefree(config->headerfile);
  Curl_safefree(config->ftpport);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `headers`

```

  curl_slist_free_all(config->headers);
  curl_slist_free_all(config->proxyheaders);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `hostpubmd5`

```
  Curl_safefree(config->pubkey);
  Curl_safefree(config->hostpubmd5);
  Curl_safefree(config->hostpubsha256);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `hostpubsha256`

```
  Curl_safefree(config->hostpubmd5);
  Curl_safefree(config->hostpubsha256);
  Curl_safefree(config->engine);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `hsts`

```
  Curl_safefree(config->altsvc);
  Curl_safefree(config->hsts);
  Curl_safefree(config->haproxy_clientip);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `http09_allowed`

```
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
  config->http09_allowed = FALSE;
  config->ftp_skip_ip = TRUE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `iface`

```
  Curl_safefree(config->ftpport);
  Curl_safefree(config->iface);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ifdef`

```
  Curl_safefree(config->proto_redir_str);
#ifdef USE_ECH
  Curl_safefree(config->ech);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `infile`

```
    Curl_safefree(urlnode->outfile);
    Curl_safefree(urlnode->infile);
    Curl_safefree(urlnode);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ipfs_gateway`

```

  Curl_safefree(config->ipfs_gateway);
  Curl_safefree(config->doh_url);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `key`

```
  Curl_safefree(config->crlfile);
  Curl_safefree(config->pinnedpubkey);
  Curl_safefree(config->proxy_pinnedpubkey);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `key_passwd`

```
  Curl_safefree(config->proxy_key_type);
  Curl_safefree(config->key_passwd);
  Curl_safefree(config->proxy_key_passwd);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `key_type`

```
  Curl_safefree(config->proxy_key);
  Curl_safefree(config->key_type);
  Curl_safefree(config->proxy_key_type);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `krblevel`

```
  Curl_safefree(config->customrequest);
  Curl_safefree(config->krblevel);
  Curl_safefree(config->oauth_bearer);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `last`

```
  config->url_list = NULL;
  config->url_last = NULL;
  config->url_get = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `login_options`

```
  Curl_safefree(config->cacert);
  Curl_safefree(config->login_options);
  Curl_safefree(config->proxy_cacert);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## M

### `MAX_FILE2MEMORY`

```
  config->file_clobber_mode = CLOBBER_DEFAULT;
  curlx_dyn_init(&config->postdata, MAX_FILE2MEMORY);
}
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mail_auth`

```
  curl_slist_free_all(config->mail_rcpt);
  Curl_safefree(config->mail_auth);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mail_from`

```

  Curl_safefree(config->mail_from);
  curl_slist_free_all(config->mail_rcpt);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mail_rcpt`

```
  Curl_safefree(config->mail_from);
  curl_slist_free_all(config->mail_rcpt);
  Curl_safefree(config->mail_auth);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `maxredirs`

```
  config->create_dirs = FALSE;
  config->maxredirs = DEFAULT_MAXREDIRS;
  config->proto_present = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `memset`

```
{
  memset(config, 0, sizeof(struct OperationConfig));

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mimecurrent`

```
  config->mimeroot = NULL;
  config->mimecurrent = NULL;

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mimepost`

```

  curl_mime_free(config->mimepost);
  config->mimepost = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `mimeroot`

```
  config->mimepost = NULL;
  tool_mime_free(config->mimeroot);
  config->mimeroot = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## N

### `NULL`

```
  config->proto_redir_present = FALSE;
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `netrc_file`

```

  Curl_safefree(config->netrc_file);
  Curl_safefree(config->output_dir);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `next`

```
  while(urlnode) {
    struct getout *next = urlnode->next;
    Curl_safefree(urlnode->url);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `noproxy`

```

  Curl_safefree(config->noproxy);

```

[↑ Back to docs](tool_cfgable_c_docs.md)


## O

### `OperationConfig`

```

void config_init(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `oauth_bearer`

```
  Curl_safefree(config->krblevel);
  Curl_safefree(config->oauth_bearer);
  Curl_safefree(config->sasl_authzid);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `order`

```

  /* Free each of the structures in reverse order */
  while(last) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `outfile`

```
    Curl_safefree(urlnode->url);
    Curl_safefree(urlnode->outfile);
    Curl_safefree(urlnode->infile);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `output_dir`

```
  Curl_safefree(config->netrc_file);
  Curl_safefree(config->output_dir);
  Curl_safefree(config->proto_str);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `pinnedpubkey`

```
  Curl_safefree(config->crlfile);
  Curl_safefree(config->pinnedpubkey);
  Curl_safefree(config->proxy_pinnedpubkey);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `postdata`

```
  config->file_clobber_mode = CLOBBER_DEFAULT;
  curlx_dyn_init(&config->postdata, MAX_FILE2MEMORY);
}
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `postquote`

```
  curl_slist_free_all(config->quote);
  curl_slist_free_all(config->postquote);
  curl_slist_free_all(config->prequote);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `preproxy`

```

  Curl_safefree(config->preproxy);
  Curl_safefree(config->proxy_service_name);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `prequote`

```
  curl_slist_free_all(config->postquote);
  curl_slist_free_all(config->prequote);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `prev`

```
  while(last) {
    struct OperationConfig *prev = last->prev;

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proto_default`

```
  config->proto_redir_present = FALSE;
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proto_present`

```
  config->maxredirs = DEFAULT_MAXREDIRS;
  config->proto_present = FALSE;
  config->proto_redir_present = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proto_redir_present`

```
  config->proto_present = FALSE;
  config->proto_redir_present = FALSE;
  config->proto_default = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proto_redir_str`

```
  Curl_safefree(config->proto_str);
  Curl_safefree(config->proto_redir_str);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proto_str`

```
  Curl_safefree(config->output_dir);
  Curl_safefree(config->proto_str);
  Curl_safefree(config->proto_redir_str);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy`

```
  Curl_safefree(config->hsts);
  Curl_safefree(config->haproxy_clientip);
  curl_slist_free_all(config->cookies);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_cacert`

```
  Curl_safefree(config->login_options);
  Curl_safefree(config->proxy_cacert);
  Curl_safefree(config->capath);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_capath`

```
  Curl_safefree(config->capath);
  Curl_safefree(config->proxy_capath);
  Curl_safefree(config->crlfile);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_cert`

```
  Curl_safefree(config->cert);
  Curl_safefree(config->proxy_cert);
  Curl_safefree(config->cert_type);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_cert_type`

```
  Curl_safefree(config->cert_type);
  Curl_safefree(config->proxy_cert_type);
  Curl_safefree(config->cacert);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_cipher13_list`

```
  Curl_safefree(config->cipher13_list);
  Curl_safefree(config->proxy_cipher13_list);
  Curl_safefree(config->cert);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_cipher_list`

```
  Curl_safefree(config->cipher_list);
  Curl_safefree(config->proxy_cipher_list);
  Curl_safefree(config->cipher13_list);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_crlfile`

```
  Curl_safefree(config->proxy_pinnedpubkey);
  Curl_safefree(config->proxy_crlfile);
  Curl_safefree(config->key);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_key`

```
  Curl_safefree(config->key);
  Curl_safefree(config->proxy_key);
  Curl_safefree(config->key_type);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_key_passwd`

```
  Curl_safefree(config->key_passwd);
  Curl_safefree(config->proxy_key_passwd);
  Curl_safefree(config->pubkey);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_key_type`

```
  Curl_safefree(config->key_type);
  Curl_safefree(config->proxy_key_type);
  Curl_safefree(config->key_passwd);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_pinnedpubkey`

```
  Curl_safefree(config->pinnedpubkey);
  Curl_safefree(config->proxy_pinnedpubkey);
  Curl_safefree(config->proxy_crlfile);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_service_name`

```
  Curl_safefree(config->preproxy);
  Curl_safefree(config->proxy_service_name);
  Curl_safefree(config->service_name);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_tls_authtype`

```
  Curl_safefree(config->proxy_tls_password);
  Curl_safefree(config->proxy_tls_authtype);
  Curl_safefree(config->proxyuserpwd);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_tls_password`

```
  Curl_safefree(config->proxy_tls_username);
  Curl_safefree(config->proxy_tls_password);
  Curl_safefree(config->proxy_tls_authtype);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxy_tls_username`

```
  Curl_safefree(config->tls_authtype);
  Curl_safefree(config->proxy_tls_username);
  Curl_safefree(config->proxy_tls_password);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxyheaders`

```
  curl_slist_free_all(config->headers);
  curl_slist_free_all(config->proxyheaders);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `proxyuserpwd`

```
  Curl_safefree(config->proxy_tls_authtype);
  Curl_safefree(config->proxyuserpwd);
  Curl_safefree(config->proxy);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `pubkey`

```
  Curl_safefree(config->crlfile);
  Curl_safefree(config->pinnedpubkey);
  Curl_safefree(config->proxy_pinnedpubkey);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## Q

### `query`

```
  Curl_dyn_free(&config->postdata);
  Curl_safefree(config->query);
  Curl_safefree(config->referer);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `quote`

```

  curl_slist_free_all(config->quote);
  curl_slist_free_all(config->postquote);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## R

### `range`

```

  Curl_safefree(config->range);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `referer`

```
  Curl_safefree(config->query);
  Curl_safefree(config->referer);

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `request_target`

```
  Curl_safefree(config->ssl_ec_curves);
  Curl_safefree(config->request_target);
  Curl_safefree(config->customrequest);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `resolve`

```
  curl_slist_free_all(config->telnet_options);
  curl_slist_free_all(config->resolve);
  curl_slist_free_all(config->connect_to);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `reverse`

```

  /* Free each of the structures in reverse order */
  while(last) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `sasl_authzid`

```
  Curl_safefree(config->oauth_bearer);
  Curl_safefree(config->sasl_authzid);
  Curl_safefree(config->unix_socket_path);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `service_name`

```
  Curl_safefree(config->preproxy);
  Curl_safefree(config->proxy_service_name);
  Curl_safefree(config->service_name);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `sizeof`

```
{
  memset(config, 0, sizeof(struct OperationConfig));

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `ssl_ec_curves`

```
  Curl_safefree(config->etag_compare_file);
  Curl_safefree(config->ssl_ec_curves);
  Curl_safefree(config->request_target);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `static`

```

static void free_config_fields(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `struct`

```

void config_init(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `structures`

```

  /* Free each of the structures in reverse order */
  while(last) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## T

### `TRUE`

```
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tcp_nodelay`

```
  config->proto_default = NULL;
  config->tcp_nodelay = TRUE; /* enabled by default */
  config->happy_eyeballs_timeout_ms = CURL_HET_DEFAULT;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `telnet_options`

```

  curl_slist_free_all(config->telnet_options);
  curl_slist_free_all(config->resolve);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tls_authtype`

```
  Curl_safefree(config->tls_password);
  Curl_safefree(config->tls_authtype);
  Curl_safefree(config->proxy_tls_username);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tls_password`

```
  Curl_safefree(config->tls_username);
  Curl_safefree(config->tls_password);
  Curl_safefree(config->tls_authtype);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tls_username`

```
  Curl_safefree(config->userpwd);
  Curl_safefree(config->tls_username);
  Curl_safefree(config->tls_password);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_formparse.h"
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_formparse`

```
#include "tool_cfgable.h"
#include "tool_formparse.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_main`

```
#include "tool_paramhlp.h"
#include "tool_main.h"

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_mime_free`

```
  config->mimepost = NULL;
  tool_mime_free(config->mimeroot);
  config->mimeroot = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_paramhlp`

```
#include "tool_formparse.h"
#include "tool_paramhlp.h"
#include "tool_main.h"
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cfgable_c_docs.md)


## U

### `USE_ECH`

```
  Curl_safefree(config->proto_redir_str);
#ifdef USE_ECH
  Curl_safefree(config->ech);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `unix_socket_path`

```
  Curl_safefree(config->sasl_authzid);
  Curl_safefree(config->unix_socket_path);
  Curl_safefree(config->writeout);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `url_get`

```
  config->url_last = NULL;
  config->url_get = NULL;
  config->url_out = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `url_last`

```
  config->url_list = NULL;
  config->url_last = NULL;
  config->url_get = NULL;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `url_list`

```

  urlnode = config->url_list;
  while(urlnode) {
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `url_out`

```
  config->url_get = NULL;
  config->url_out = NULL;

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `urlnode`

```
{
  struct getout *urlnode;

```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `use_httpget`

```

  config->use_httpget = FALSE;
  config->create_dirs = FALSE;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `useragent`

```

  Curl_safefree(config->useragent);
  Curl_safefree(config->altsvc);
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `userpwd`

```

  Curl_safefree(config->userpwd);
  Curl_safefree(config->tls_username);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## V

### `void`

```

void config_init(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `while`

```
  urlnode = config->url_list;
  while(urlnode) {
    struct getout *next = urlnode->next;
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `writeout`

```
  Curl_safefree(config->unix_socket_path);
  Curl_safefree(config->writeout);
  Curl_safefree(config->proto_default);
```

[↑ Back to docs](tool_cfgable_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cfgable_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cfgable_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
