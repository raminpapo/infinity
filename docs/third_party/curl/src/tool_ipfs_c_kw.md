# Keywords Index: tool_ipfs.c

**Source:** `third_party/curl/src/tool_ipfs.c`
**Total Keywords:** 238

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `aprintf`

```
    if(home && *home)
      ipfs_path = aprintf("%s/.ipfs/", home);
    /* fallback to "~/.ipfs", as that is the default location. */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `argument`

```

  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `automatic`

```
    case CURLE_FILE_COULDNT_READ_FILE:
      helpf(tool_stderr, "IPFS automatic gateway detection failed");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `break`

```
      helpf(tool_stderr, "malformed target URL");
      break;
    case CURLE_FILE_COULDNT_READ_FILE:
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    else {
      result = CURLE_BAD_FUNCTION_ARGUMENT;
      goto clean;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!gatewayurl) {
    result = CURLE_FAILED_INIT;
    goto clean;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_FILE_COULDNT_READ_FILE`

```
    if(!gateway) {
      result = CURLE_FILE_COULDNT_READ_FILE;
      goto clean;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        Curl_safefree(*input);
        return CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
{
  CURLcode result = CURLE_URL_MALFORMAT;
  CURLUcode getResult;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLU`

```
 */
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUE_NO_QUERY`

```
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
                  != CURLUE_NO_QUERY) {
    result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_HOST`

```

  getResult = curl_url_get(uh, CURLUPART_HOST, &cid, CURLU_URLDECODE);
  if(getResult || !cid)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_PATH`

```
  curl_url_get(gatewayurl, CURLUPART_PORT, &gwport, CURLU_URLDECODE);
  curl_url_get(gatewayurl, CURLUPART_PATH, &gwpath, CURLU_URLDECODE);

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_PORT`

```

  curl_url_get(gatewayurl, CURLUPART_PORT, &gwport, CURLU_URLDECODE);
  curl_url_get(gatewayurl, CURLUPART_PATH, &gwpath, CURLU_URLDECODE);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_QUERY`

```
  /* check for unsupported gateway parts */
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
                  != CURLUE_NO_QUERY) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_SCHEME`

```

  if(curl_url_get(gatewayurl, CURLUPART_SCHEME,
                  &gwscheme, CURLU_URLDECODE)) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUPART_URL`

```

    if(!curl_url_set(gatewayurl, CURLUPART_URL, config->ipfs_gateway,
                    CURLU_GUESS_SCHEME)) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
    if(!curl_url_set(gatewayurl, CURLUPART_URL, config->ipfs_gateway,
                    CURLU_GUESS_SCHEME)) {
      gateway = strdup(config->ipfs_g...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLU_URLDECODE`

```

  getResult = curl_url_get(uh, CURLUPART_HOST, &cid, CURLU_URLDECODE);
  if(getResult || !cid)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLU_URLENCODE`

```
  /* set gateway parts in input url */
  if(curl_url_set(uh, CURLUPART_SCHEME, gwscheme, CURLU_URLENCODE) ||
     curl_url_set(uh, CURLUPART_HOST, gwh...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLUcode`

```
  CURLcode result = CURLE_URL_MALFORMAT;
  CURLUcode getResult;
  char *gateway = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `CURLcode`

```
/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Check`

```

  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Curl_safefree`

```
      if(curlx_dyn_addn(&dyn, *input, len)) {
        Curl_safefree(*input);
        return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `c_char`

```
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
      char c_char = (char)c;
      if(curlx_dyn_addn(&dyn, &c_char, 1))
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `call`

```
  }
  /* we need to strdup the URL so that we can call free() on it later */
  *url = strdup(cloneurl);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `can`

```
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
 */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `case`

```
    switch(result) {
    case CURLE_URL_MALFORMAT:
      helpf(tool_stderr, "malformed target URL");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `char`

```
/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `check`

```

  /* check for unsupported gateway parts */
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `cid`

```
/*
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `clean`

```
    result = CURLE_FAILED_INIT;
    goto clean;
  }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `clear`

```

  /* if the input path is just a slash, clear it */
  if(inputpath && (inputpath[0] == '/') && !inputpath[1])
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `cloneurl`

```
  char *pathbuffer = NULL;
  char *cloneurl;
  CURLU *gatewayurl = curl_url();
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `config`

```
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `const`

```
 */
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_free`

```
  *url = strdup(cloneurl);
  curl_free(cloneurl);
  if(!*url)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_getenv`

```
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_url`

```
  char *cloneurl;
  CURLU *gatewayurl = curl_url();

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_url_cleanup`

```
  curl_free(pathbuffer);
  curl_url_cleanup(gatewayurl);
  {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_url_get`

```

  getResult = curl_url_get(uh, CURLUPART_HOST, &cid, CURLU_URLDECODE);
  if(getResult || !cid)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curl_url_set`

```

    if(!curl_url_set(gatewayurl, CURLUPART_URL, config->ipfs_gateway,
                    CURLU_GUESS_SCHEME)) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx_dyn_addn`

```

      if(curlx_dyn_addn(&dyn, *input, len)) {
        Curl_safefree(*input);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx_dyn_init`

```
      struct curlx_dynbuf dyn;
      curlx_dyn_init(&dyn, len + 2);

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx_dyn_len`

```

    if(curlx_dyn_len(&dyn))
      gateway = curlx_dyn_ptr(&dyn);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx_dyn_ptr`

```

      *input = curlx_dyn_ptr(&dyn);
    }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `curlx_dynbuf`

```
    if(((*input)[len - 1] != '/')) {
      struct curlx_dynbuf dyn;
      curlx_dyn_init(&dyn, len + 2);
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `data`

```

  /* Try to find the gateway in the IPFS data folder. */
  ipfs_path = curl_getenv("IPFS_PATH");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `default`

```
      ipfs_path = aprintf("%s/.ipfs/", home);
    /* fallback to "~/.ipfs", as that is the default location. */
  }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `detection`

```
    case CURLE_FILE_COULDNT_READ_FILE:
      helpf(tool_stderr, "IPFS automatic gateway detection failed");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `dyn`

```
#include "curlx.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `dynbuf`

```
#include "curlx.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `EOF`

```
    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
      char c_...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Error`

```

  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `else`

```
    }
    else {
      result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `end`

```

/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ends`

```

/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ensure`

```

/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ensure_trailing_slash`

```
/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ensured`

```
  else {
    /* this is ensured to end in a trailing / within ipfs_gateway() */
    gateway = ipfs_gateway();
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `environment`

```

  /* Gateway is found from environment variable. */
  if(gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## F

### `FILE`

```
  char *gateway_composed_file_path = NULL;
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `FOPEN_READTEXT`

```

  gateway_file = fopen(gateway_composed_file_path, FOPEN_READTEXT);
  Curl_safefree(gateway_composed_file_path);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Free`

```

  /* Free whatever it has now, rewriting is next */
  Curl_safefree(*url);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `fail`

```
    if(ensure_trailing_slash(&gateway))
      goto fail;
    return gateway;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `failed`

```
    case CURLE_FILE_COULDNT_READ_FILE:
      helpf(tool_stderr, "IPFS automatic gateway detection failed");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `fallback`

```
      ipfs_path = aprintf("%s/.ipfs/", home);
    /* fallback to "~/.ipfs", as that is the default location. */
  }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `fclose`

```

    fclose(gateway_file);
    gateway_file = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `find`

```

  /* Try to find the gateway in the IPFS data folder. */
  ipfs_path = curl_getenv("IPFS_PATH");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `first`

```

    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `folder`

```

  /* Try to find the gateway in the IPFS data folder. */
  ipfs_path = curl_getenv("IPFS_PATH");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `fopen`

```

  gateway_file = fopen(gateway_composed_file_path, FOPEN_READTEXT);
  Curl_safefree(gateway_composed_file_path);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `for`

```

  /* check for unsupported gateway parts */
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `found`

```

  /* Gateway is found from environment variable. */
  if(gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `free`

```
      if(curlx_dyn_addn(&dyn, *input, len)) {
        Curl_safefree(*input);
        return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `from`

```

  /* Gateway is found from environment variable. */
  if(gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## G

### `Gateway`

```

  /* Gateway is found from environment variable. */
  if(gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gateway`

```

static char *ipfs_gateway(void)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gateway_composed_file_path`

```
  char *ipfs_path = NULL;
  char *gateway_composed_file_path = NULL;
  FILE *gateway_file = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gateway_file`

```
  char *gateway_composed_file_path = NULL;
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gatewayurl`

```
  char *cloneurl;
  CURLU *gatewayurl = curl_url();

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `get`

```
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `getc`

```
    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
      char c_...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `getenv`

```
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `given`

```
    case CURLE_BAD_FUNCTION_ARGUMENT:
      helpf(tool_stderr, "--ipfs-gateway was given a malformed URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `goto`

```
    if(ensure_trailing_slash(&gateway))
      goto fail;
    return gateway;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gwhost`

```
  char *gateway = NULL;
  char *gwhost = NULL;
  char *gwpath = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gwpath`

```
  char *gwhost = NULL;
  char *gwpath = NULL;
  char *gwquery = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gwport`

```
  char *gwscheme = NULL;
  char *gwport = NULL;
  char *inputpath = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gwquery`

```
  char *gwpath = NULL;
  char *gwquery = NULL;
  char *gwscheme = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `gwscheme`

```
  char *gwquery = NULL;
  char *gwscheme = NULL;
  char *gwport = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## H

### `HOME`

```
  if(!ipfs_path) {
    char *home = getenv("HOME");
    if(home && *home)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `HTTP`

```
/*
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `handled`

```
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
 */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `has`

```

  /* Free whatever it has now, rewriting is next */
  Curl_safefree(*url);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `helpf`

```
    case CURLE_URL_MALFORMAT:
      helpf(tool_stderr, "malformed target URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `home`

```
  if(!ipfs_path) {
    char *home = getenv("HOME");
    if(home && *home)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## I

### `IPFS`

```
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `IPFS_GATEWAY`

```
  FILE *gateway_file = NULL;
  char *gateway = curl_getenv("IPFS_GATEWAY");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `IPFS_PATH`

```
  /* Try to find the gateway in the IPFS data folder. */
  ipfs_path = curl_getenv("IPFS_PATH");

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ignore`

```

    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `input`

```

/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `inputpath`

```
  char *gwport = NULL;
  char *inputpath = NULL;
  char *cid = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `invalid`

```
  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
   */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ipfs`

```
#include "tool_msgs.h"
#include "tool_ipfs.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ipfs_gateway`

```

static char *ipfs_gateway(void)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ipfs_path`

```
{
  char *ipfs_path = NULL;
  char *gateway_composed_file_path = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ipfs_url_rewrite`

```
 */
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `ipns`

```
/*
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## J

### `just`

```

  /* if the input path is just a slash, clear it */
  if(inputpath && (inputpath[0] == '/') && !inputpath[1])
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_ipfs_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `later`

```
  }
  /* we need to strdup the URL so that we can call free() on it later */
  *url = strdup(cloneurl);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `len`

```
  if(*input && **input) {
    size_t len = strlen(*input);
    if(((*input)[len - 1] != '/')) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `line`

```

    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `location`

```
      ipfs_path = aprintf("%s/.ipfs/", home);
    /* fallback to "~/.ipfs", as that is the default location. */
  }
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## M

### `MAX_GATEWAY_URL_LEN`

```
    struct curlx_dynbuf dyn;
    curlx_dyn_init(&dyn, MAX_GATEWAY_URL_LEN);

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `malformed`

```
    case CURLE_URL_MALFORMAT:
      helpf(tool_stderr, "malformed target URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `might`

```

  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## N

### `NULL`

```
{
  char *ipfs_path = NULL;
  char *gateway_composed_file_path = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `need`

```
  }
  /* we need to strdup the URL so that we can call free() on it later */
  *url = strdup(cloneurl);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `next`

```

  /* Free whatever it has now, rewriting is next */
  Curl_safefree(*url);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `now`

```
  curl_url_get(uh, CURLUPART_PATH, &inputpath, CURLU_URLDECODE);
  /* inputpath might be NULL or a valid pointer now */

```

[↑ Back to docs](tool_ipfs_c_docs.md)


## O

### `OperationConfig`

```
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `parts`

```

  /* check for unsupported gateway parts */
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `path`

```
{
  char *ipfs_path = NULL;
  char *gateway_composed_file_path = NULL;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `pathbuffer`

```
  char *cid = NULL;
  char *pathbuffer = NULL;
  char *cloneurl;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `pointer`

```
  curl_url_get(uh, CURLUPART_PATH, &inputpath, CURLU_URLDECODE);
  /* inputpath might be NULL or a valid pointer now */

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `protocol`

```
 */
CURLcode ipfs_url_rewrite(CURLU *uh, const char *protocol, char **url,
                          struct OperationConfig *config)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## R

### `Rewrite`

```
/*
 * Rewrite ipfs://<cid> and ipns://<cid> to an HTTP(S)
 * URL that can be handled by an IPFS gateway.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `rest`

```

    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_URL_MALFORMAT;
  CURLUcode getResult;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `return`

```
        Curl_safefree(*input);
        return CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `rewriting`

```

  /* Free whatever it has now, rewriting is next */
  Curl_safefree(*url);
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `sgateway`

```

  gateway_composed_file_path = aprintf("%sgateway", ipfs_path);

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `size_t`

```
  if(*input && **input) {
    size_t len = strlen(*input);
    if(((*input)[len - 1] != '/')) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `slash`

```

/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `something`

```
  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
   */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `static`

```
/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `strdup`

```
                    CURLU_GUESS_SCHEME)) {
      gateway = strdup(config->ipfs_gateway);
      if(!gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `strlen`

```
  if(*input && **input) {
    size_t len = strlen(*input);
    if(((*input)[len - 1] != '/')) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `struct`

```
    if(((*input)[len - 1] != '/')) {
      struct curlx_dynbuf dyn;
      curlx_dyn_init(&dyn, len + 2);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `switch`

```
  {
    switch(result) {
    case CURLE_URL_MALFORMAT:
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `Try`

```

  /* Try to find the gateway in the IPFS data folder. */
  ipfs_path = curl_getenv("IPFS_PATH");
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `target`

```
    case CURLE_URL_MALFORMAT:
      helpf(tool_stderr, "malformed target URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `that`

```
      ipfs_path = aprintf("%s/.ipfs/", home);
    /* fallback to "~/.ipfs", as that is the default location. */
  }
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `tool_ipfs`

```
#include "tool_msgs.h"
#include "tool_ipfs.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_ipfs.h"
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `tool_stderr`

```
    case CURLE_URL_MALFORMAT:
      helpf(tool_stderr, "malformed target URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `trailing`

```
/* ensure input ends in slash */
static CURLcode ensure_trailing_slash(char **input)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## U

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `unsupported`

```

  /* check for unsupported gateway parts */
  if(curl_url_get(gatewayurl, CURLUPART_QUERY, &gwquery, 0)
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `user`

```

  /* get the path from user input */
  curl_url_get(uh, CURLUPART_PATH, &inputpath, CURLU_URLDECODE);
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## V

### `valid`

```
  /* We might have a --ipfs-gateway argument. Check it first and use it. Error
   * if we do have something but if it is an invalid url.
   */
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `variable`

```

  /* Gateway is found from environment variable. */
  if(gateway) {
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `void`

```

static char *ipfs_gateway(void)
{
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `was`

```
    case CURLE_BAD_FUNCTION_ARGUMENT:
      helpf(tool_stderr, "--ipfs-gateway was given a malformed URL");
      break;
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `whatever`

```

  /* Free whatever it has now, rewriting is next */
  Curl_safefree(*url);
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `while`

```
    /* get the first line of the gateway file, ignore the rest */
    while((c = getc(gateway_file)) != EOF && c != '\n' && c != '\r') {
      char c_...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `with`

```
  else {
    /* this is ensured to end in a trailing / within ipfs_gateway() */
    gateway = ipfs_gateway();
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `within`

```
  else {
    /* this is ensured to end in a trailing / within ipfs_gateway() */
    gateway = ipfs_gateway();
```

[↑ Back to docs](tool_ipfs_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_ipfs_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_ipfs_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
