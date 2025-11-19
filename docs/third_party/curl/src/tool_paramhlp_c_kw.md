# Keywords Index: tool_paramhlp.c

**Source:** `third_party/curl/src/tool_paramhlp.c`
**Total Keywords:** 478

---


## A

### `ACCEPTS`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter error enum. ONLY ACCEPTS POSITIVE NU...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Accept`

```
    ParameterError err = PARAM_OK;
    /* --json also implies json Content-Type: and Accept: headers - if
       they are not set with -H */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Allow`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Attempt`

```

  /* Attempt to find the password separator */
  psep = strchr(*userpwd, ':');
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `accessing`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `action`

```
      token = strtok(NULL, sep)) {
    enum e_action { allow, deny, set } action = allow;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `active`

```
    return CURLFTPSSL_CCC_PASSIVE;
  if(curl_strequal("active", str))
    return CURLFTPSSL_CCC_ACTIVE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `add2list`

```

ParameterError add2list(struct curl_slist **list, const char *ptr)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `address`

```
/*
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `agent`

```
/*
 * my_useragent: returns allocated string with default user agent
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `all`

```
{
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `allocated`

```
/*
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `allow`

```
 * Parse the string and write the long in the given address if it is below the
 * maximum allowed value. Return PARAM_OK on success, otherwise a param...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `allowed`

```
 * Parse the string and write the long in the given address if it is below the
 * maximum allowed value. Return PARAM_OK on success, otherwise a param...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `alphabetic`

```

  /* We need the protocols in alphabetic order for CI tests requirements. */
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*proto...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `always`

```
    return CURLGSSAPI_DELEGATION_POLICY_FLAG;
  if(curl_strequal("always", str))
    return CURLGSSAPI_DELEGATION_FLAG;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `any`

```
   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `append`

```

    /* append this new node last in the list */
    if(last)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `application`

```
    if(!inlist(config->headers, "Content-Type"))
      err = add2list(&config->headers, "Content-Type: application/json");
    if(!err && !inlist(conf...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `area`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `argument`

```
 *
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `array`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## B

### `BANNEDFUNC`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  for(token = strtok(buffer, sep);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Both`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `badness`

```
  }
  return PARAM_BAD_NUMERIC; /* badness */
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `base`

```
 */
static ParameterError getnum(long *val, const char *str, int base)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `because`

```

  buffer = strdup(str); /* because strtok corrupts it */
  if(!buffer)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `before`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `below`

```
/*
 * Parse the string and write the long in the given address if it is below the
 * maximum allowed value. Return PARAM_OK on success, otherwise a pa...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `big`

```

#define MAX_FILE2STRING (256*1024*1024) /* big enough ? */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `bool`

```
static size_t memcrlf(char *orig,
                      bool countcrlf, /* TRUE if we count CRLF, FALSE
                                         if we...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `break`

```
    if(proto == *p)
      break;
  return p - protoset;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `buffer`

```
    do {
      char buffer[4096];
      char *ptr;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `bufp`

```

ParameterError file2string(char **bufp, FILE *file)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `build`

```

    /* build a nice-looking prompt */
    if(!i && last)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `built_in_protos`

```
        memcpy((char *) protoset,
               built_in_protos, (proto_count + 1) * sizeof(*protoset));
        break;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `bytes`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## C

### `CANNOT`

```
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CCC`

```
  if(curl_strequal("passive", str))
    return CURLFTPSSL_CCC_PASSIVE;
  if(curl_strequal("active", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CRLF`

```

#define ISCRLF(x) (((x) == '\r') || ((x) == '\n') || ((x) == '\0'))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLE_OK`

```
  if(!*userpwd)
    return CURLE_OK;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(curlx_dyn_addf(&dyn, "%s:%s", *userpwd, passwd))
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLFTPMETHOD_MULTICWD`

```
  if(curl_strequal("multicwd", str))
    return CURLFTPMETHOD_MULTICWD;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLFTPMETHOD_NOCWD`

```
  if(curl_strequal("nocwd", str))
    return CURLFTPMETHOD_NOCWD;
  if(curl_strequal("multicwd", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLFTPMETHOD_SINGLECWD`

```
  if(curl_strequal("singlecwd", str))
    return CURLFTPMETHOD_SINGLECWD;
  if(curl_strequal("nocwd", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLFTPSSL_CCC_ACTIVE`

```
  if(curl_strequal("active", str))
    return CURLFTPSSL_CCC_ACTIVE;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLFTPSSL_CCC_PASSIVE`

```
  if(curl_strequal("passive", str))
    return CURLFTPSSL_CCC_PASSIVE;
  if(curl_strequal("active", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLGSSAPI_DELEGATION_FLAG`

```
  if(curl_strequal("always", str))
    return CURLGSSAPI_DELEGATION_FLAG;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLGSSAPI_DELEGATION_NONE`

```
  if(curl_strequal("none", str))
    return CURLGSSAPI_DELEGATION_NONE;
  if(curl_strequal("policy", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLGSSAPI_DELEGATION_POLICY_FLAG`

```
  if(curl_strequal("policy", str))
    return CURLGSSAPI_DELEGATION_POLICY_FLAG;
  if(curl_strequal("always", str))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_NAME`

```
{
  return strdup(CURL_NAME "/" CURL_VERSION);
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_OFFT_FLOW`

```
    CURLofft offt = curlx_strtoofft(str, &endptr, 10, val);
    if(CURL_OFFT_FLOW == offt)
      return PARAM_NUMBER_TOO_LARGE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_OFFT_INVAL`

```
      return PARAM_NUMBER_TOO_LARGE;
    else if(CURL_OFFT_INVAL == offt)
      return PARAM_BAD_NUMERIC;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  } const tls_max_array[] = {
    { "default", CURL_SSLVERSION_MAX_DEFAULT },
    { "1.0",     CURL_SSLVERSION_MAX_TLSv1_0 },
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_0`

```
    { "default", CURL_SSLVERSION_MAX_DEFAULT },
    { "1.0",     CURL_SSLVERSION_MAX_TLSv1_0 },
    { "1.1",     CURL_SSLVERSION_MAX_TLSv1_1 },
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_1`

```
    { "1.0",     CURL_SSLVERSION_MAX_TLSv1_0 },
    { "1.1",     CURL_SSLVERSION_MAX_TLSv1_1 },
    { "1.2",     CURL_SSLVERSION_MAX_TLSv1_2 },
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
    { "1.1",     CURL_SSLVERSION_MAX_TLSv1_1 },
    { "1.2",     CURL_SSLVERSION_MAX_TLSv1_2 },
    { "1.3",     CURL_SSLVERSION_MAX_TLSv1_3 }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
    { "1.2",     CURL_SSLVERSION_MAX_TLSv1_2 },
    { "1.3",     CURL_SSLVERSION_MAX_TLSv1_3 }
  };
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURL_VERSION`

```
{
  return strdup(CURL_NAME "/" CURL_VERSION);
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLcode`

```
  size_t proto;
  CURLcode result;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `CURLofft`

```
  {
    CURLofft offt = curlx_strtoofft(str, &endptr, 10, val);
    if(CURL_OFFT_FLOW == offt)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Can`

```
/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
static size_t protoset_ind...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Check`

```
/**
 * Check if the given string is a protocol supported by libcurl
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Content`

```
    ParameterError err = PARAM_OK;
    /* --json also implies json Content-Type: and Accept: headers - if
       they are not set with -H */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `called`

```
 *
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `calloc`

```
{
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `card`

```

/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `case`

```

#include "strcase.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `char`

```
*/
static size_t memcrlf(char *orig,
                      bool countcrlf, /* TRUE if we count CRLF, FALSE
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `chars`

```

#define MAX_PROTOSTRING (64*11) /* Enough room for 64 10-chars proto names. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `check`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `check_protocol`

```
 */
ParameterError check_protocol(const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `checkfor`

```
/*
 * inlist() returns true if the given 'checkfor' header is present in the
 * header list.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `checkpasswd`

```
#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i, ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `checksrc`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  for(token = strtok(buffer, sep);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `compatible`

```
/*
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `config`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `const`

```
 */
static ParameterError getnum(long *val, const char *str, int base)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `containing`

```
 * @param val  the offset to populate
 * @param str  the buffer containing the offset
 * @return PARAM_OK if successful, a parameter specific error en...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `corresponds`

```
 * Parse the string as seconds with decimals, and write the number of
 * milliseconds that corresponds in the given address. Return PARAM_OK on
 * suc...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `corrupts`

```

  buffer = strdup(str); /* because strtok corrupts it */
  if(!buffer)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `count`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `countcrlf`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `crlf`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl_off_t`

```
 */
ParameterError str2offset(curl_off_t *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl_slist`

```

ParameterError add2list(struct curl_slist **list, const char *ptr)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl_slist_append`

```
{
  struct curl_slist *newlist = curl_slist_append(*list, ptr);
  if(newlist)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl_strequal`

```

    if(curl_strequal(token, "all")) {
      switch(action) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curl_strnequal`

```
  for(; head; head = head->next) {
    if(curl_strnequal(head->data, checkfor, thislen) &&
       isheadersep(head->data[thislen]) )
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_addf`

```
  for(proto = 0; protoset[proto] && !result; proto++)
    result = curlx_dyn_addf(&obuf, "%s,", protoset[proto]);
  free((char *) protoset);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_addn`

```
        size_t nlen = memcrlf(ptr, FALSE, nread);
        if(curlx_dyn_addn(&dyn, ptr, nlen))
          return PARAM_NO_MEM;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_free`

```
      if(ferror(file)) {
        curlx_dyn_free(&dyn);
        *bufp = NULL;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_init`

```
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
  if(file) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_len`

```
    } while(!feof(file));
    *size = curlx_dyn_len(&dyn);
    *bufp = curlx_dyn_ptr(&dyn);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_ptr`

```
  }
  *bufp = curlx_dyn_ptr(&dyn);
  return PARAM_OK;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dyn_setlen`

```
  free((char *) protoset);
  curlx_dyn_setlen(&obuf, curlx_dyn_len(&obuf) - 1);
  free(*ostr);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_dynbuf`

```
{
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_msnprintf`

```
    if(!i && last)
      curlx_msnprintf(prompt, sizeof(prompt),
                      "Enter %s password for user '%s':",
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `curlx_strtoofft`

```
  {
    CURLofft offt = curlx_strtoofft(str, &endptr, 10, val);
    if(CURL_OFFT_FLOW == offt)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## D

### `DEBUGASSERT`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `data`

```
 * getparameter a lot, we must check it for NULL before accessing the str
 * data.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `decimals`

```
/*
 * Parse the string as seconds with decimals, and write the number of
 * milliseconds that corresponds in the given address. Return PARAM_OK on
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `default`

```

    node->flags = config->default_node_flags;
    node->num = outnum++;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `default_node_flags`

```

    node->flags = config->default_node_flags;
    node->num = outnum++;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `delegation`

```

long delegation(struct OperationConfig *config, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `delimiter`

```
  }
  return total; /* no delimiter found */
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `deny`

```
      token = strtok(NULL, sep)) {
    enum e_action { allow, deny, set } action = allow;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `disable`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  for(token = strtok(buffer, sep);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `double`

```
/*
 * Parse the string and write the double in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `dyn`

```
#include "tool_version.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `dynbuf`

```
#include "tool_version.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ERANGE`

```
    num = strtol(str, &endptr, base);
    if(errno == ERANGE)
      return PARAM_NUMBER_TOO_LARGE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Enough`

```

#define MAX_PROTOSTRING (64*11) /* Enough room for 64 10-chars proto names. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Ensure`

```

  DEBUGASSERT(proto == proto_token(proto));     /* Ensure it is tokenized. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Enter`

```
      curlx_msnprintf(prompt, sizeof(prompt),
                      "Enter %s password for user '%s':",
                      kind, *userpwd);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Exclude`

```

/* Exclude protocol token from set. */
static void protoset_clear(const char **protoset, const char *proto)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `e_action`

```
      token = strtok(NULL, sep)) {
    enum e_action { allow, deny, set } action = allow;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `else`

```
      last->next = node;
    else
      config->url_list = node; /* first node */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `endif`

```
    return PARAM_NUMBER_TOO_LARGE;
#endif
  if((endptr != str) && (endptr == str + strlen(str)))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `endptr`

```
  if(str) {
    char *endptr = NULL;
    long num;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `enough`

```

#define MAX_FILE2STRING (256*1024*1024) /* big enough ? */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `enum`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `err`

```
      size_t nread = fread(buffer, 1, sizeof(buffer), file);
      if(ferror(file)) {
        curlx_dyn_free(&dyn);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `errno`

```
      return PARAM_BLANK_STRING;
    errno = 0;
    num = strtol(str, &endptr, base);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `error`

```
      size_t nread = fread(buffer, 1, sizeof(buffer), file);
      if(ferror(file)) {
        curlx_dyn_free(&dyn);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `errorf`

```
    if(!config->useragent) {
      errorf(config->global, "out of memory");
      result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## F

### `FALLTHROUGH`

```
          protoset[0] = NULL;
          FALLTHROUGH();
        case allow:
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `FALSE`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `FILE`

```

#define MAX_FILE2STRING (256*1024*1024) /* big enough ? */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `failure`

```
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `feof`

```
      }
    } while(!feof(file));
  }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ferror`

```
      size_t nread = fread(buffer, 1, sizeof(buffer), file);
      if(ferror(file)) {
        curlx_dyn_free(&dyn);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `file2memory`

```

ParameterError file2memory(char **bufp, size_t *size, FILE *file)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `file2string`

```

ParameterError file2string(char **bufp, FILE *file)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `find`

```

  /* Attempt to find the password separator */
  psep = strchr(*userpwd, ':');
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `first`

```
    else
      config->url_list = node; /* first node */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `fit`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `flags`

```

    node->flags = config->default_node_flags;
    node->num = outnum++;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `for`

```
  size_t total = max;
  for(ptr = orig; max; max--, ptr++) {
    bool crlf = ISCRLF(*ptr);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `found`

```
  }
  return total; /* no delimiter found */
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `fread`

```
      char *ptr;
      size_t nread = fread(buffer, 1, sizeof(buffer), file);
      if(ferror(file)) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `free`

```
      if(ferror(file)) {
        curlx_dyn_free(&dyn);
        *bufp = NULL;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `from`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ftp`

```

int ftpfilemethod(struct OperationConfig *config, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ftpcccmethod`

```

int ftpcccmethod(struct OperationConfig *config, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ftpfilemethod`

```

int ftpfilemethod(struct OperationConfig *config, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## G

### `get`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_getpass.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `get_args`

```

CURLcode get_args(struct OperationConfig *config, const size_t i)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `getnum`

```
 */
static ParameterError getnum(long *val, const char *str, int base)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `getout`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `getparameter`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `getpass_r`

```
    /* get password */
    getpass_r(prompt, passwd, sizeof(passwd));
    if(osep)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `gets`

```
 *
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `given`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `global`

```
          protoset[0] = NULL;
        warnf(config->global, "unrecognized protocol '%s'", token);
      }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## H

### `has`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `head`

```

#define isheadersep(x) ((((x)==':') || ((x)==';')))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `header`

```

#define isheadersep(x) ((((x)==':') || ((x)==';')))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `headers`

```

#define isheadersep(x) ((((x)==':') || ((x)==';')))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `here`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `host`

```

  /* Check we have a password for the given host user */
  if(config->userpwd && !config->oauth_bearer) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## I

### `INT_MAX`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ISALNUM`

```
    /* Process token modifiers */
    while(!ISALNUM(*token)) { /* may be NULL if token is all modifiers */
      switch(*token++) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ISCRLF`

```

#define ISCRLF(x) (((x) == '\r') || ((x) == '\n') || ((x) == '\0'))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Implement`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Include`

```

/* Include protocol token in set. */
static void protoset_set(const char **protoset, const char *proto)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Includes`

```
        break;
      default: /* Includes case of terminating NULL */
        free(buffer);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `if`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `implies`

```
    ParameterError err = PARAM_OK;
    /* --json also implies json Content-Type: and Accept: headers - if
       they are not set with -H */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `index`

```

/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `indicates`

```
  if(str[0] == '-')
    /* offsets are not negative, this indicates weird input */
    return PARAM_NEGATIVE_NUMERIC;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `inlist`

```
/*
 * inlist() returns true if the given 'checkfor' header is present in the
 * header list.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `input`

```
  if(str[0] == '-')
    /* offsets are not negative, this indicates weird input */
    return PARAM_NEGATIVE_NUMERIC;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `integer`

```
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `isheadersep`

```

#define isheadersep(x) ((((x)==':') || ((x)==';')))

```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## J

### `json`

```

  if(config->jsoned) {
    ParameterError err = PARAM_OK;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `jsoned`

```

  if(config->jsoned) {
    ParameterError err = PARAM_OK;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `kind`

```
#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i, ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `LONG_MAX`

```
  double value;
  ParameterError result = str2double(&value, str, (double)LONG_MAX/1000);
  if(result != PARAM_OK)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `LONG_MIN`

```
  *val = strtol(str, &endptr, 0);
  if((*val == LONG_MIN || *val == LONG_MAX) && errno == ERANGE)
    return PARAM_NUMBER_TOO_LARGE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `large`

```
    if(num > max) {
      /* too large */
      return PARAM_NUMBER_TOO_LARGE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `larger`

```
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `last`

```
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
  if(node) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `later`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `libcurl`

```
/*
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `list`

```

    /* append this new node last in the list */
    if(last)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `long`

```
/*
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `looking`

```
/**
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `lot`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## M

### `MAX_FILE2MEMORY`

```
    /* The size needs to fit in an int later */
    DEBUGASSERT(MAX_FILE2MEMORY < INT_MAX);
    curlx_dyn_init(&dyn, MAX_FILE2MEMORY);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `MAX_FILE2STRING`

```

#define MAX_FILE2STRING (256*1024*1024) /* big enough ? */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `MAX_PROTOSTRING`

```

#define MAX_PROTOSTRING (64*11) /* Enough room for 64 10-chars proto names. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `MAX_USERPWDLENGTH`

```

#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `malloc`

```

  protoset = malloc((proto_count + 1) * sizeof(*protoset));
  if(!protoset) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `max`

```
                                         if we count non-CRLF */
                      size_t max)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `maximum`

```
 * Parse the string and write the long in the given address if it is below the
 * maximum allowed value. Return PARAM_OK on success, otherwise a param...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `memcpy`

```
      case set:
        memcpy((char *) protoset,
               built_in_protos, (proto_count + 1) * sizeof(*protoset));
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `memcrlf`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `memory`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `method`

```

int ftpfilemethod(struct OperationConfig *config, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `milliseconds`

```
 * Parse the string as seconds with decimals, and write the number of
 * milliseconds that corresponds in the given address. Return PARAM_OK on
 * suc...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `missing`

```
 * @return PARAM_LIBCURL_UNSUPPORTED_PROTOCOL  protocol not supported
 * @return PARAM_REQUIRES_PARAMETER   missing parameter
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `modes`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `modifiers`

```

    /* Process token modifiers */
    while(!ISALNUM(*token)) { /* may be NULL if token is all modifiers */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `move`

```

    /* move the last pointer */
    config->url_last = node;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `multicwd`

```
    return CURLFTPMETHOD_NOCWD;
  if(curl_strequal("multicwd", str))
    return CURLFTPMETHOD_MULTICWD;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `multiplied`

```
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `must`

```
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the st...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `my_useragent`

```
/*
 * my_useragent: returns allocated string with default user agent
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## N

### `NOT`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `NULL`

```
   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `NUMBERS`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter error enum. ONLY ACCEPTS POSITIVE NU...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `name`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `names`

```

#define MAX_PROTOSTRING (64*11) /* Enough room for 64 10-chars proto names. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `need`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `needs`

```
  struct curlx_dynbuf dyn;
  DEBUGASSERT(MAX_FILE2STRING < INT_MAX); /* needs to fit in an int later */
  curlx_dyn_init(&dyn, MAX_FILE2STRING);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `negative`

```
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `new`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `new_getout`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `newlist`

```
{
  struct curl_slist *newlist = curl_slist_append(*list, ptr);
  if(newlist)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `next`

```
    if(last)
      last->next = node;
    else
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `nextarg`

```
 *
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `nice`

```

    /* build a nice-looking prompt */
    if(!i && last)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `nlen`

```
      while(nread) {
        size_t nlen = memcrlf(ptr, FALSE, nread);
        if(curlx_dyn_addn(&dyn, ptr, nlen))
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `nocwd`

```
    return CURLFTPMETHOD_SINGLECWD;
  if(curl_strequal("nocwd", str))
    return CURLFTPMETHOD_NOCWD;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `node`

```
{
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `non`

```
                      bool countcrlf, /* TRUE if we count CRLF, FALSE
                                         if we count non-CRLF */
               ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `none`

```
{
  if(curl_strequal("none", str))
    return CURLGSSAPI_DELEGATION_NONE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `not`

```

/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `nread`

```
      char *ptr;
      size_t nread = fread(buffer, 1, sizeof(buffer), file);
      if(ferror(file)) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `null`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `num`

```
  if(node) {
    static int outnum = 0;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `number`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `numbers`

```
 *
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## O

### `ONLY`

```

   countcrlf TRUE - return number of bytes from the start that are ONLY CR or
   LF or NULL.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `OperationConfig`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `oauth_bearer`

```
  /* Check we have a password for the given host user */
  if(config->userpwd && !config->oauth_bearer) {
    result = checkpasswd("host", i, last, &c...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `obuf`

```
  const char **protoset;
  struct curlx_dynbuf obuf;
  size_t proto;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `oct2nummax`

```

ParameterError oct2nummax(long *val, const char *str, long max)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `offset`

```
/**
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `offsets`

```
  if(str[0] == '-')
    /* offsets are not negative, this indicates weird input */
    return PARAM_NEGATIVE_NUMERIC;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `offt`

```
  {
    CURLofft offt = curlx_strtoofft(str, &endptr, 10, val);
    if(CURL_OFFT_FLOW == offt)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `often`

```
 *
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `one`

```
  if(!psep && **userpwd != ';') {
    /* no password present, prompt for one */
    char passwd[2048] = "";
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `only`

```
      else { /* unknown protocol */
        /* If they have specified only this protocol, we say treat it as
           if no protocols are allowed */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `operate`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `operation`

```
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i,   /* operation index */
             ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `options`

```

  /* Attempt to find the options separator */
  osep = strchr(*userpwd, ';');
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `order`

```

  /* We need the protocols in alphabetic order for CI tests requirements. */
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*proto...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `orig`

```
*/
static size_t memcrlf(char *orig,
                      bool countcrlf, /* TRUE if we count CRLF, FALSE
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `osep`

```
  char *psep;
  char *osep;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ostr`

```
ParameterError proto2num(struct OperationConfig *config,
                         const char * const *val, char **ostr, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `otherwise`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `out`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `outnum`

```
  if(node) {
    static int outnum = 0;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `output`

```
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## P

### `PARAM_BAD_NUMERIC`

```
  }
  return PARAM_BAD_NUMERIC; /* badness */
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_BAD_USE`

```
        free((char *) protoset);
        return PARAM_BAD_USE;
      }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_BLANK_STRING`

```
    if(!str[0])
      return PARAM_BLANK_STRING;
    errno = 0;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_LIBCURL_UNSUPPORTED_PROTOCOL`

```
 * @return PARAM_OK  protocol supported
 * @return PARAM_LIBCURL_UNSUPPORTED_PROTOCOL  protocol not supported
 * @return PARAM_REQUIRES_PARAMETER   mi...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_NEGATIVE_NUMERIC`

```
  else if(*val < 0)
    return PARAM_NEGATIVE_NUMERIC;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_NO_MEM`

```
        if(curlx_dyn_addn(&dyn, ptr, nlen))
          return PARAM_NO_MEM;
        nread -= nlen;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_NUMBER_TOO_LARGE`

```
    if(errno == ERANGE)
      return PARAM_NUMBER_TOO_LARGE;
    if((endptr != str) && (*endptr == '\0')) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_OK`

```
  *bufp = curlx_dyn_ptr(&dyn);
  return PARAM_OK;
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_OPTION_AMBIGUOUS`

```
  if(!str)
    return PARAM_OPTION_AMBIGUOUS;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_READ_ERROR`

```
        *bufp = NULL;
        return PARAM_READ_ERROR;
      }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `PARAM_REQUIRES_PARAMETER`

```
 * @return PARAM_LIBCURL_UNSUPPORTED_PROTOCOL  protocol not supported
 * @return PARAM_REQUIRES_PARAMETER   missing parameter
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `POSITIVE`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter error enum. ONLY ACCEPTS POSITIVE NU...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ParameterError`

```

ParameterError file2string(char **bufp, FILE *file)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Parse`

```
/*
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Parses`

```
/**
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Preset`

```

  /* Preset protocol set with default values. */
  protoset[0] = NULL;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Process`

```

    /* Process token modifiers */
    while(!ISALNUM(*token)) { /* may be NULL if token is all modifiers */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `param`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_getpass.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `parameter`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `passive`

```
{
  if(curl_strequal("passive", str))
    return CURLFTPSSL_CCC_PASSIVE;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `passwd`

```
#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i, ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `password`

```

  /* Attempt to find the password separator */
  psep = strchr(*userpwd, ':');
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `pointer`

```

    /* move the last pointer */
    config->url_last = node;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `pointers`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `policy`

```
    return CURLGSSAPI_DELEGATION_NONE;
  if(curl_strequal("policy", str))
    return CURLGSSAPI_DELEGATION_POLICY_FLAG;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `populate`

```
 *
 * @param val  the offset to populate
 * @param str  the buffer containing the offset
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `present`

```
  if(!psep && **userpwd != ';') {
    /* no password present, prompt for one */
    char passwd[2048] = "";
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `prompt`

```
  if(!psep && **userpwd != ';') {
    /* no password present, prompt for one */
    char passwd[2048] = "";
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proto`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proto2num`

```

ParameterError proto2num(struct OperationConfig *config,
                         const char * const *val, char **ostr, const char *str)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proto_count`

```
    if(!protoset[n]) {
      DEBUGASSERT(n < proto_count);
      protoset[n] = proto;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proto_token`

```

  DEBUGASSERT(proto == proto_token(proto));     /* Ensure it is tokenized. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protocol`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protocols`

```
 *
 * The string is a list of protocols
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protoset`

```
   Can be called with proto == NULL to get card(set). */
static size_t protoset_index(const char * const *protoset, const char *proto)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protoset_clear`

```
/* Exclude protocol token from set. */
static void protoset_clear(const char **protoset, const char *proto)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protoset_index`

```
   Can be called with proto == NULL to get card(set). */
static size_t protoset_index(const char * const *protoset, const char *proto)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `protoset_set`

```
/* Include protocol token in set. */
static void protoset_set(const char **protoset, const char *proto)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `prototype`

```

/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `provide`

```
/*
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proxy`

```

  /* Check we have a password for the given proxy user */
  if(config->proxyuserpwd) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `proxyuserpwd`

```
  /* Check we have a password for the given proxy user */
  if(config->proxyuserpwd) {
    result = checkpasswd("proxy", i, last, &config->proxyuserpw...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `psep`

```
{
  char *psep;
  char *osep;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ptr`

```
{
  char *ptr;
  size_t total = max;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `purpose`

```
#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i, ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## Q

### `qsort`

```
  /* We need the protocols in alphabetic order for CI tests requirements. */
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*protos...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## R

### `Return`

```
/*
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `requirements`

```

  /* We need the protocols in alphabetic order for CI tests requirements. */
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*proto...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `result`

```
{
  ParameterError result = getnum(val, str, 8);
  if(result != PARAM_OK)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `return`

```
  }
  return node;
}
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `returns`

```
/*
 * my_useragent: returns allocated string with default user agent
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `room`

```

#define MAX_PROTOSTRING (64*11) /* Enough room for 64 10-chars proto names. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_LONG)
  {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `SIZEOF_LONG`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_LONG)
  {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Since`

```
 *
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `s_tls_max`

```
{
   static struct s_tls_max {
    const char *tls_max_str;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `say`

```
      else { /* unknown protocol */
        /* If they have specified only this protocol, we say treat it as
           if no protocols are allowed */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `seconds`

```
/*
 * Parse the string as seconds with decimals, and write the number of
 * milliseconds that corresponds in the given address. Return PARAM_OK on
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `secs2ms`

```

ParameterError secs2ms(long *valp, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `sep`

```
  char *buffer;
  const char *sep = ",";
  char *token;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `separator`

```

  /* Attempt to find the password separator */
  psep = strchr(*userpwd, ':');
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `sets`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `since`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `singlecwd`

```
{
  if(curl_strequal("singlecwd", str))
    return CURLFTPMETHOD_SINGLECWD;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `size`

```
{
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `size_t`

```
*/
static size_t memcrlf(char *orig,
                      bool countcrlf, /* TRUE if we count CRLF, FALSE
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `sizeof`

```
{
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `specific`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `specified`

```
/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `ssl_version`

```
/*
 * Parse the string and modify ssl_version in the val argument. Return PARAM_OK
 * on success, otherwise a parameter error enum. ONLY ACCEPTS POSIT...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `start`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `static`

```
  if(node) {
    static int outnum = 0;

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2double`

```

static ParameterError str2double(double *val, const char *str, double max)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2num`

```

ParameterError str2num(long *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2offset`

```
 */
ParameterError str2offset(curl_off_t *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2tls_max`

```

ParameterError str2tls_max(long *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2unum`

```

ParameterError str2unum(long *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `str2unummax`

```

ParameterError str2unummax(long *val, const char *str, long max)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strchr`

```
  /* Attempt to find the password separator */
  psep = strchr(*userpwd, ':');

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strcmp`

```
  for(i = 0; i < sizeof(tls_max_array)/sizeof(tls_max_array[0]); i++) {
    if(!strcmp(str, tls_max_array[i].tls_max_str)) {
      *val = tls_max_arra...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strdup`

```

  buffer = strdup(str); /* because strtok corrupts it */
  if(!buffer)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `string`

```

ParameterError file2string(char **bufp, FILE *file)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strlen`

```
    }
    if((endptr != str) && (endptr == str + strlen(str))) {
      *val = num;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strtod`

```
    errno = 0;
    num = strtod(str, &endptr);
    if(errno == ERANGE)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strtok`

```

  buffer = strdup(str); /* because strtok corrupts it */
  if(!buffer)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `strtol`

```
    errno = 0;
    num = strtol(str, &endptr, base);
    if(errno == ERANGE)
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `struct`

```

struct getout *new_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `struplocompare4sort`

```
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*protoset),
        struplocompare4sort);

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `success`

```
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `successful`

```
 * @param str  the buffer containing the offset
 * @return PARAM_OK if successful, a parameter specific error enum if failure.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `supported`

```
/**
 * Check if the given string is a protocol supported by libcurl
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `switch`

```
    while(!ISALNUM(*token)) { /* may be NULL if token is all modifiers */
      switch(*token++) {
      case '=':
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## T

### `TRUE`

```

   countcrlf TRUE - return number of bytes from the start that are ONLY CR or
   LF or NULL.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `Type`

```
    ParameterError err = PARAM_OK;
    /* --json also implies json Content-Type: and Accept: headers - if
       they are not set with -H */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `terminated`

```
/*
 * Implement protocol sets in null-terminated array of protocol name pointers.
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `terminating`

```
        break;
      default: /* Includes case of terminating NULL */
        free(buffer);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tests`

```

  /* We need the protocols in alphabetic order for CI tests requirements. */
  qsort((char *) protoset, protoset_index(protoset, NULL), sizeof(*proto...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `than`

```
 * Parses the given string looking for an offset (which may be a
 * larger-than-integer value). The offset CANNOT be negative!
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `that`

```

   countcrlf FALSE - return number of bytes from the start that DO NOT include
   any CR or LF or NULL
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `they`

```
      else { /* unknown protocol */
        /* If they have specified only this protocol, we say treat it as
           if no protocols are allowed */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `thislen`

```
{
  size_t thislen = strlen(checkfor);
  DEBUGASSERT(thislen);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `threaded`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tls_max`

```

ParameterError str2tls_max(long *val, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tls_max_array`

```
    long tls_max;
  } const tls_max_array[] = {
    { "default", CURL_SSLVERSION_MAX_DEFAULT },
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tls_max_str`

```
   static struct s_tls_max {
    const char *tls_max_str;
    long tls_max;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `token`

```

/* Return index of prototype token in set, card(set) if not found.
   Can be called with proto == NULL to get card(set). */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tokenized`

```

  DEBUGASSERT(proto == proto_token(proto));     /* Ensure it is tokenized. */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_getparam.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_getparam`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_getpass.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_getpass`

```
#include "tool_getparam.h"
#include "tool_getpass.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_libinfo`

```
#include "tool_paramhlp.h"
#include "tool_libinfo.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_msgs`

```
#include "tool_getpass.h"
#include "tool_msgs.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_paramhlp`

```
#include "tool_msgs.h"
#include "tool_paramhlp.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_util`

```
#include "tool_libinfo.h"
#include "tool_util.h"
#include "tool_version.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `tool_version`

```
#include "tool_util.h"
#include "tool_version.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `total`

```
  char *ptr;
  size_t total = max;
  for(ptr = orig; max; max--, ptr++) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `treat`

```
      else { /* unknown protocol */
        /* If they have specified only this protocol, we say treat it as
           if no protocols are allowed */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `true`

```
/*
 * inlist() returns true if the given 'checkfor' header is present in the
 * header list.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `two`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## U

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `unknown`

```
        }
      else { /* unknown protocol */
        /* If they have specified only this protocol, we say treat it as
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `unrecognized`

```
          protoset[0] = NULL;
        warnf(config->global, "unrecognized protocol '%s'", token);
      }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `url_last`

```
  struct getout *node = calloc(1, sizeof(struct getout));
  struct getout *last = config->url_last;
  if(node) {
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `url_list`

```
    else
      config->url_list = node; /* first node */

```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `used`

```
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `user`

```
                            const bool last,  /* TRUE if last operation */
                            char **userpwd)   /* pointer to allocated strin...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `useragent`

```
/*
 * my_useragent: returns allocated string with default user agent
 */
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `userpwd`

```
                            const bool last,  /* TRUE if last operation */
                            char **userpwd)   /* pointer to allocated strin...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `using`

```

  warnf(config->global, "unrecognized ftp file method '%s', using default",
        str);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## V

### `val`

```
 */
static ParameterError getnum(long *val, const char *str, int base)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `valp`

```

ParameterError secs2ms(long *valp, const char *str)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `value`

```
 * Parse the string and write the long in the given address if it is below the
 * maximum allowed value. Return PARAM_OK on success, otherwise a param...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `values`

```

  /* Preset protocol set with default values. */
  protoset[0] = NULL;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `void`

```
/* Include protocol token in set. */
static void protoset_set(const char **protoset, const char *proto)
{
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `warnf`

```
          protoset[0] = NULL;
        warnf(config->global, "unrecognized protocol '%s'", token);
      }
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `weird`

```
  if(str[0] == '-')
    /* offsets are not negative, this indicates weird input */
    return PARAM_NEGATIVE_NUMERIC;
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `what`

```
#define MAX_USERPWDLENGTH (100*1024)
static CURLcode checkpasswd(const char *kind, /* for what purpose */
                            const size_t i, ...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `when`

```
 * The 'max' argument is the maximum value allowed, as the numbers are often
 * multiplied when later used.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `while`

```
      ptr = buffer;
      while(nread) {
        size_t nlen = memcrlf(ptr, FALSE, nread);
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `with`

```

/* memcrlf() has two modes. Both operate on a given memory area with
   a specified size.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `within`

```
 *
 * Since this function gets called with the 'nextarg' pointer from within the
 * getparameter a lot, we must check it for NULL before accessing the...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `write`

```
/*
 * Parse the string and write the long in the given address. Return PARAM_OK
 * on success, otherwise a parameter specific error enum.
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_paramhlp_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


## Z

### `zero`

```
 * Parse the string and provide an allocated libcurl compatible protocol
 * string output. Return non-zero on failure, zero on success.
 *
```

[↑ Back to docs](tool_paramhlp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
