# Keywords Index: tool_writeout.c

**Source:** `third_party/curl/src/tool_writeout.c`
**Total Keywords:** 451

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `add`

```
            if(curl_strnequal(slist->data, "cert:", 5)) {
              if(curlx_dyn_add(&buf, &slist->data[5])) {
                error = TRUE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `alphabetical`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `anything`

```

  return 1; /* return 1 if anything was written */
}
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `append`

```
        else if(!strncmp("output{", &ptr[1], 7)) {
          bool append = FALSE;
          ptr += 8;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `better`

```
              if(ptr[len -1] != '\n') {
                /* add a newline to make things look better */
                if(curlx_dyn_addn(&buf, "\n", 1...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `bool`

```
                     struct per_transfer *per, CURLcode per_result,
                     bool use_json);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `break`

```
        cpart = CURLUPART_SCHEME;
        break;
      case VAR_INPUT_URLUSER:
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `bsearch`

```
            find.name = curlx_dyn_ptr(&name);
            wv = bsearch(&find,
                         variables, sizeof(variables)/sizeof(variables[0...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `buf`

```
#include "tool_writeout_json.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_writeout_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLE_OK`

```
            case VAR_ONERROR:
              if(per_result == CURLE_OK)
                /* this is not error so skip the rest */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLHE_OK`

```
              hname[vlen] = 0;
              if(CURLHE_OK == curl_easy_header(per->curl, hname, 0,
                                               CURL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLH_HEADER`

```
              if(CURLHE_OK == curl_easy_header(per->curl, hname, 0,
                                               CURLH_HEADER, -1, &header))
       ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO`

```

/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For exam...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_APPCONNECT_TIME_T`

```
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
  {"time_appconnect", VAR_APPCONNECT_TIME, CURLINFO_APPCONNECT_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_CERTINFO`

```
    struct curl_certinfo *certinfo;
    CURLcode res = curl_easy_getinfo(per->curl, CURLINFO_CERTINFO, &certinfo);
    per->certinfo = (!res && certin...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_CONNECT_TIME_T`

```
   writeTime},
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_CONN_ID`

```
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CUR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_CONTENT_TYPE`

```
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_EFFECTIVE_METHOD`

```
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFECTIVE_METHOD, CURLINFO_EFFECTIVE_METHOD, writeString},
  {"num_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_EFFECTIVE_URL`

```
  {"url.zoneid", VAR_INPUT_URLZONEID, CURLINFO_NONE, writeString},
  {"url_effective", VAR_EFFECTIVE_URL, CURLINFO_EFFECTIVE_URL, writeString},
  {"ur...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_FTP_ENTRY_PATH`

```
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_HEADER_SIZE`

```
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_HTTP_CONNECTCODE`

```
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTTP_CODE_PROXY, CURLINFO_HTTP_CONNECTCODE, writeLong},
  {"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_HTTP_VERSION`

```
   with exceptions special cased in the respective function. For example,
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a lo...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_LOCAL_IP`

```
  {"json", VAR_JSON, CURLINFO_NONE, NULL},
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_LOCAL_PORT`

```
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFEC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_NAMELOOKUP_TIME_T`

```
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKUP_TIME_T,
   wr...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_NONE`

```
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_NUM_CONNECTS`

```
  {"num_certs", VAR_NUM_CERTS, CURLINFO_NONE, writeLong},
  {"num_connects", VAR_NUM_CONNECTS, CURLINFO_NUM_CONNECTS, writeLong},
  {"num_headers", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_PRETRANSFER_TIME_T`

```
   writeTime},
  {"time_pretransfer", VAR_PRETRANSFER_TIME, CURLINFO_PRETRANSFER_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_PRIMARY_IP`

```
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_PRIMARY_PORT`

```
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PRIMARY_PORT, CURLINFO_PRIMARY_PORT, writeLong},
  {"response...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_PROXY_SSL_VERIFYRESULT`

```
  {"proxy_ssl_verify_result", VAR_PROXY_SSL_VERIFY_RESULT,
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeLong},
  {"proxy_used", VAR_PROXY_USED, CURLINFO_U...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_REDIRECT_COUNT`

```
  {"num_headers", VAR_NUM_HEADERS, CURLINFO_NONE, writeLong},
  {"num_redirects", VAR_REDIRECT_COUNT, CURLINFO_REDIRECT_COUNT, writeLong},
  {"num_ret...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_REDIRECT_TIME_T`

```
   writeTime},
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_REDIRECT_URL`

```
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"refere...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_REFERER`

```
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", V...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_REQUEST_SIZE`

```
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_RESPONSE_CODE`

```
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTT...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SCHEME`

```
  {"response_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SIZE_DOWNLOAD_T`

```
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SIZE_UPLOAD_T`

```
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"s...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SPEED_DOWNLOAD_T`

```
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"speed_download", VAR_SPEED_DOWNLOAD, CURLINFO_SPEED_DOWNLOAD_T,
   writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SPEED_UPLOAD_T`

```
   writeOffset},
  {"speed_upload", VAR_SPEED_UPLOAD, CURLINFO_SPEED_UPLOAD_T, writeOffset},
  {"ssl_verify_result", VAR_SSL_VERIFY_RESULT, CURLINFO_S...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_SSL_VERIFYRESULT`

```
  {"speed_upload", VAR_SPEED_UPLOAD, CURLINFO_SPEED_UPLOAD_T, writeOffset},
  {"ssl_verify_result", VAR_SSL_VERIFY_RESULT, CURLINFO_SSL_VERIFYRESULT,
...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_STARTTRANSFER_TIME_T`

```
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_STARTTRANSFER_T...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_TOTAL_TIME_T`

```
   writeTime},
  {"time_total", VAR_TOTAL_TIME, CURLINFO_TOTAL_TIME_T, writeTime},
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_USED_PROXY`

```
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeLong},
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL,...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLINFO_XFER_ID`

```
  {"urlnum", VAR_URLNUM, CURLINFO_NONE, writeLong},
  {"xfer_id", VAR_EASY_ID, CURLINFO_XFER_ID, writeOffset}
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLU`

```
{
  CURLU *uh = curl_url();
  int rc = 0;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_FRAGMENT`

```
      case VAR_INPUT_URLEFRAGMENT:
        cpart = CURLUPART_FRAGMENT;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_HOST`

```
  if(uh) {
    CURLUPart cpart = CURLUPART_HOST;
    char *part = NULL;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_OPTIONS`

```
      case VAR_INPUT_URLEOPTIONS:
        cpart = CURLUPART_OPTIONS;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_PASSWORD`

```
      case VAR_INPUT_URLEPASSWORD:
        cpart = CURLUPART_PASSWORD;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_PATH`

```
      case VAR_INPUT_URLEPATH:
        cpart = CURLUPART_PATH;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_PORT`

```
      case VAR_INPUT_URLEPORT:
        cpart = CURLUPART_PORT;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_QUERY`

```
      case VAR_INPUT_URLEQUERY:
        cpart = CURLUPART_QUERY;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_SCHEME`

```
      case VAR_INPUT_URLESCHEME:
        cpart = CURLUPART_SCHEME;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_URL`

```
    }
    if(!rc && curl_url_set(uh, CURLUPART_URL, url,
                           CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME))
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_USER`

```
      case VAR_INPUT_URLEUSER:
        cpart = CURLUPART_USER;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPART_ZONEID`

```
      case VAR_INPUT_URLEZONEID:
        cpart = CURLUPART_ZONEID;
        break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLUPart`

```
  if(uh) {
    CURLUPart cpart = CURLUPART_HOST;
    char *part = NULL;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLU_DEFAULT_PORT`

```

    if(!rc && curl_url_get(uh, cpart, &part, CURLU_DEFAULT_PORT))
      rc = 3;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
    if(!rc && curl_url_set(uh, CURLUPART_URL, url,
                           CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME))
      rc = 2;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
    if(!rc && curl_url_set(uh, CURLUPART_URL, url,
                           CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME))
      rc = 2;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```

    fprintf(stream, "%" CURL_FORMAT_CURL_OFF_TU
            ".%06" CURL_FORMAT_CURL_OFF_TU, secs, us);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_FORMAT_CURL_OFF_TU`

```

    fprintf(stream, "%" CURL_FORMAT_CURL_OFF_TU
            ".%06" CURL_FORMAT_CURL_OFF_TU, secs, us);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
  { "0",   CURL_HTTP_VERSION_NONE},
  { "1",   CURL_HTTP_VERSION_1_0},
  { "1.1", CURL_HTTP_VERSION_1_1},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
  { "1",   CURL_HTTP_VERSION_1_0},
  { "1.1", CURL_HTTP_VERSION_1_1},
  { "2",   CURL_HTTP_VERSION_2},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
  { "1.1", CURL_HTTP_VERSION_1_1},
  { "2",   CURL_HTTP_VERSION_2},
  { "3",   CURL_HTTP_VERSION_3},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
  { "2",   CURL_HTTP_VERSION_2},
  { "3",   CURL_HTTP_VERSION_3},
  { NULL, 0} /* end of list */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
static const struct httpmap http_version[] = {
  { "0",   CURL_HTTP_VERSION_NONE},
  { "1",   CURL_HTTP_VERSION_1_0},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `CURLcode`

```
static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
              ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `case`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `cased`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `cert`

```
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `certinfo`

```

static void certinfo(struct per_transfer *per)
{
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `certs`

```
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `change`

```
              if(stream2) {
                /* only change if the open worked */
                if(fclose_stream)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `char`

```
struct httpmap {
  const char *str;
  int num;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `characters`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `config`

```

void ourWriteOut(struct OperationConfig *config, struct per_transfer *per,
                 CURLcode per_result)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `conn_id`

```
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CUR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `const`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `content_type`

```
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `contentp`

```
static int urlpart(struct per_transfer *per, writeoutid vid,
                   const char **contentp)
{
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `continue`

```
            fputs("%{", stream);
            continue;
          }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `cpart`

```
  if(uh) {
    CURLUPart cpart = CURLUPART_HOST;
    char *part = NULL;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_certinfo`

```
  if(!per->certinfo) {
    struct curl_certinfo *certinfo;
    CURLcode res = curl_easy_getinfo(per->curl, CURLINFO_CERTINFO, &certinfo);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_easy_getinfo`

```
  if(wovar->ci) {
    if(!curl_easy_getinfo(per->curl, wovar->ci, &us))
      valid = true;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_easy_header`

```
              hname[vlen] = 0;
              if(CURLHE_OK == curl_easy_header(per->curl, hname, 0,
                                               CURL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_easy_strerror`

```
        strinfo = (per->errorbuffer && per->errorbuffer[0]) ?
          per->errorbuffer : curl_easy_strerror(per_result);
        valid = true;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_free`

```
  }
  curl_free((char *)freestr);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_header`

```
            char hname[256]; /* holds the longest header field name */
            struct curl_header *header;
            vlen = end - ptr;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_off_t`

```
  bool valid = false;
  curl_off_t us = 0;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_slist`

```
        for(i = 0; (i < per->certinfo->num_of_certs) && !error; i++) {
          struct curl_slist *slist;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_strnequal`

```
            size_t len;
            if(curl_strnequal(slist->data, "cert:", 5)) {
              if(curlx_dyn_add(&buf, &slist->data[5])) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_url`

```
{
  CURLU *uh = curl_url();
  int rc = 0;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_url_cleanup`

```
      *contentp = part;
    curl_url_cleanup(uh);
  }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_url_get`

```

    if(!rc && curl_url_get(uh, cpart, &part, CURLU_DEFAULT_PORT))
      rc = 3;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curl_url_set`

```
    }
    if(!rc && curl_url_set(uh, CURLUPART_URL, url,
                           CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME))
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_add`

```
            if(curl_strnequal(slist->data, "cert:", 5)) {
              if(curlx_dyn_add(&buf, &slist->data[5])) {
                error = TRUE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_addn`

```
                /* add a newline to make things look better */
                if(curlx_dyn_addn(&buf, "\n", 1)) {
                  error = TRUE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_free`

```

  curlx_dyn_free(&buf);
  return 1; /* return 1 if anything was written */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_init`

```
  struct dynbuf buf;
  curlx_dyn_init(&buf, 256*1024);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_len`

```
            }
            len = curlx_dyn_len(&buf);
            if(len) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_ptr`

```
            if(len) {
              char *ptr = curlx_dyn_ptr(&buf);
              if(ptr[len -1] != '\n') {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `curlx_dyn_reset`

```

          curlx_dyn_reset(&name);
          if(!curlx_dyn_addn(&name, ptr, vlen)) {
```

[↑ Back to docs](tool_writeout_c_docs.md)


## D

### `DEBUGASSERT`

```
  (void)per_result;
  DEBUGASSERT(wovar->writefunc == writeTime);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `data`

```
            size_t len;
            if(curl_strnequal(slist->data, "cert:", 5)) {
              if(curlx_dyn_add(&buf, &slist->data[5])) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `default`

```
        break;
      default:
        /* not implemented */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `define`

```
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `designated`

```

/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For exam...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `done`

```
  const char *ptr = writeinfo;
  bool done = FALSE;
  bool fclose_stream = FALSE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `dynbuf`

```
#include "tool_writeout_json.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_writeout_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `else`

```
  }
  else {
    DEBUGASSERT(0);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `end`

```
  { "3",   CURL_HTTP_VERSION_3},
  { NULL, 0} /* end of list */
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `error`

```
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VAR_ERRORMSG, CURLINFO_NONE, writeString},
  {"exitcode", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `errorbuffer`

```
      if(per_result) {
        strinfo = (per->errorbuffer && per->errorbuffer[0]) ?
          per->errorbuffer : curl_easy_strerror(per_result);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `errormsg`

```
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VAR_ERRORMSG, CURLINFO_NONE, writeString},
  {"exitcode", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `escaped`

```
      if('%' == ptr[1]) {
        /* an escaped %-letter */
        fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `example`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `exceptions`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `exitcode`

```
  {"errormsg", VAR_ERRORMSG, CURLINFO_NONE, writeString},
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTI...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)


## F

### `FALSE`

```
        int i;
        bool error = FALSE;
        for(i = 0; (i < per->certinfo->num_of_certs) && !error; i++) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `FILE`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `FOPEN_APPENDTEXT`

```
              fname[flen] = 0;
              stream2 = fopen(fname, append? FOPEN_APPENDTEXT :
                              FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `FOPEN_WRITETEXT`

```
              stream2 = fopen(fname, append? FOPEN_APPENDTEXT :
                              FOPEN_WRITETEXT);
              if(stream2) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `For`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `false`

```
{
  bool valid = false;
  curl_off_t us = 0;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fclose`

```
  bool done = FALSE;
  bool fclose_stream = FALSE;
  struct dynbuf name;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fclose_stream`

```
  bool done = FALSE;
  bool fclose_stream = FALSE;
  struct dynbuf name;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `field`

```
          if(end) {
            char hname[256]; /* holds the longest header field name */
            struct curl_header *header;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `filename`

```
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `filename_effective`

```
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `find`

```
          struct writeoutvar *wv = NULL;
          struct writeoutvar find = { 0 };
          end = strchr(ptr, '}');
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `flen`

```
            char fname[512]; /* holds the longest filename */
            size_t flen = end - ptr;
            if(flen < sizeof(fname)) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fname`

```
          if(end) {
            char fname[512]; /* holds the longest filename */
            size_t flen = end - ptr;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fopen`

```
              fname[flen] = 0;
              stream2 = fopen(fname, append? FOPEN_APPENDTEXT :
                              FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `for`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fprintf`

```
    if(use_json)
      fprintf(stream, "\"%s\":", wovar->name);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fputc`

```
        /* an escaped %-letter */
        fputc('%', stream);
        ptr += 2;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fputs`

```
    else
      fputs(strinfo, stream);
  }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `fragment`

```
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
  {"url.fragment", VAR_INPUT_URLFRAGMENT, CURLINFO_NONE, writeString},
  {"url.host", VAR_INPUT_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `freestr`

```
  const char *strinfo = NULL;
  const char *freestr = NULL;
  struct dynbuf buf;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `ftp_entry_path`

```
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)


## H

### `handled`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `header`

```
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeString},
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `header_json`

```
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeString},
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `hname`

```
          if(end) {
            char hname[256]; /* holds the longest header field name */
            struct curl_header *header;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `holds`

```
          if(end) {
            char hname[256]; /* holds the longest header field name */
            struct curl_header *header;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `host`

```
  {"url.fragment", VAR_INPUT_URLFRAGMENT, CURLINFO_NONE, writeString},
  {"url.host", VAR_INPUT_URLHOST, CURLINFO_NONE, writeString},
  {"url.options"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `however`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `http_code`

```
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTT...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `http_connect`

```
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTTP_CODE_PROXY, CURLINFO_HTTP_CONNECTCODE, writeLong},
  {"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `http_version`

```

static const struct httpmap http_version[] = {
  { "0",   CURL_HTTP_VERSION_NONE},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `httpmap`

```

struct httpmap {
  const char *str;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)


## I

### `INT_MAX`

```
    case VAR_URLNUM:
      if(per->urlnum <= INT_MAX) {
        longinfo = (long)per->urlnum;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `illegal`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `implemented`

```
      default:
        /* not implemented */
        rc = 4;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `info`

```
  if(wovar->ci) {
    if(!curl_easy_getinfo(per->curl, wovar->ci, &us))
      valid = true;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)


## J

### `json`

```
#include "tool_writeout.h"
#include "tool_writeout_json.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `just`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_writeout_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `len`

```
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `letter`

```
      if('%' == ptr[1]) {
        /* an escaped %-letter */
        fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `list`

```
  { "3",   CURL_HTTP_VERSION_3},
  { NULL, 0} /* end of list */
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `local_ip`

```
  {"json", VAR_JSON, CURLINFO_NONE, NULL},
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `local_port`

```
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFEC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `long`

```
   with exceptions special cased in the respective function. For example,
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a lo...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `longest`

```
          if(end) {
            char hname[256]; /* holds the longest header field name */
            struct curl_header *header;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `longinfo`

```
  bool valid = false;
  long longinfo = 0;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `look`

```
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKUP_TIME_T,
   wr...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## M

### `MAX_WRITEOUT_NAME_LENGTH`

```

#define MAX_WRITEOUT_NAME_LENGTH 24

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `MUST`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `make`

```
              if(ptr[len -1] != '\n') {
                /* add a newline to make things look better */
                if(curlx_dyn_addn(&buf, "\n", 1...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `matchvar`

```
static int
matchvar(const void *m1, const void *m2)
{
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `maybe`

```
          if(!strinfo)
            /* maybe not a TLS protocol */
            strinfo = "";
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `meant`

```
      else {
        /* this is meant as a variable to output */
        char *end;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `memcpy`

```
            if(vlen < sizeof(hname)) {
              memcpy(hname, ptr, vlen);
              hname[vlen] = 0;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `method`

```
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFECTIVE_METHOD, CURLINFO_EFFECTIVE_METHOD, writeString},
  {"num_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)


## N

### `NULL`

```
  { "3",   CURL_HTTP_VERSION_3},
  { NULL, 0} /* end of list */
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `name`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `names`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `newline`

```
              if(ptr[len -1] != '\n') {
                /* add a newline to make things look better */
                if(curlx_dyn_addn(&buf, "\n", 1...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `next`

```

          for(slist = per->certinfo->certinfo[i]; slist; slist = slist->next) {
            size_t len;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `not`

```
      default:
        /* not implemented */
        rc = 4;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `null`

```
    if(use_json)
      fprintf(stream, "\"%s\":null", wovar->name);
  }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num`

```
  const char *str;
  int num;
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_certs`

```
  {"method", VAR_EFFECTIVE_METHOD, CURLINFO_EFFECTIVE_METHOD, writeString},
  {"num_certs", VAR_NUM_CERTS, CURLINFO_NONE, writeLong},
  {"num_connects...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_connects`

```
  {"num_certs", VAR_NUM_CERTS, CURLINFO_NONE, writeLong},
  {"num_connects", VAR_NUM_CONNECTS, CURLINFO_NUM_CONNECTS, writeLong},
  {"num_headers", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_headers`

```
  {"num_connects", VAR_NUM_CONNECTS, CURLINFO_NUM_CONNECTS, writeLong},
  {"num_headers", VAR_NUM_HEADERS, CURLINFO_NONE, writeLong},
  {"num_redirect...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_of_certs`

```
        bool error = FALSE;
        for(i = 0; (i < per->certinfo->num_of_certs) && !error; i++) {
          struct curl_slist *slist;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_redirects`

```
  {"num_headers", VAR_NUM_HEADERS, CURLINFO_NONE, writeLong},
  {"num_redirects", VAR_REDIRECT_COUNT, CURLINFO_REDIRECT_COUNT, writeLong},
  {"num_ret...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `num_retries`

```
  {"num_redirects", VAR_REDIRECT_COUNT, CURLINFO_REDIRECT_COUNT, writeLong},
  {"num_retries", VAR_NUM_RETRY, CURLINFO_NONE, writeLong},
  {"onerror",...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## O

### `OperationConfig`

```

void ourWriteOut(struct OperationConfig *config, struct per_transfer *per,
                 CURLcode per_result)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `offinfo`

```
  bool valid = false;
  curl_off_t offinfo = 0;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `onerror`

```
  {"num_retries", VAR_NUM_RETRY, CURLINFO_NONE, writeLong},
  {"onerror", VAR_ONERROR, CURLINFO_NONE, NULL},
  {"proxy_ssl_verify_result", VAR_PROXY_S...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `only`

```
              if(stream2) {
                /* only change if the open worked */
                if(fclose_stream)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `open`

```
              fname[flen] = 0;
              stream2 = fopen(fname, append? FOPEN_APPENDTEXT :
                              FOPEN_WRITETEXT);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `options`

```
  {"url.host", VAR_INPUT_URLHOST, CURLINFO_NONE, writeString},
  {"url.options", VAR_INPUT_URLOPTIONS, CURLINFO_NONE, writeString},
  {"url.password",...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `order`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `out`

```
#include "tool_cfgable.h"
#include "tool_writeout.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `output`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `outs`

```
    case VAR_EFFECTIVE_FILENAME:
      if(per->outs.filename) {
        strinfo = per->outs.filename;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `pass`

```
  {"url.options", VAR_INPUT_URLOPTIONS, CURLINFO_NONE, writeString},
  {"url.password", VAR_INPUT_URLPASSWORD, CURLINFO_NONE, writeString},
  {"url.pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `password`

```
  {"url.options", VAR_INPUT_URLOPTIONS, CURLINFO_NONE, writeString},
  {"url.password", VAR_INPUT_URLPASSWORD, CURLINFO_NONE, writeString},
  {"url.pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `path`

```
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `per_result`

```
static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
              ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `per_transfer`

```
static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
              ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `port`

```
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFEC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `protocol`

```
          if(!strinfo)
            /* maybe not a TLS protocol */
            strinfo = "";
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `proxy_ssl_verify_result`

```
  {"onerror", VAR_ONERROR, CURLINFO_NONE, NULL},
  {"proxy_ssl_verify_result", VAR_PROXY_SSL_VERIFY_RESULT,
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `proxy_used`

```
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeLong},
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL,...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `ptr`

```
            if(len) {
              char *ptr = curlx_dyn_ptr(&buf);
              if(ptr[len -1] != '\n') {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)


## Q

### `query`

```
  {"url.port", VAR_INPUT_URLPORT, CURLINFO_NONE, writeString},
  {"url.query", VAR_INPUT_URLQUERY, CURLINFO_NONE, writeString},
  {"url.scheme", VAR_I...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `redirect_url`

```
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"refere...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `referer`

```
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", V...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `remote_ip`

```
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `remote_port`

```
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PRIMARY_PORT, CURLINFO_PRIMARY_PORT, writeLong},
  {"response...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `respective`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `response_code`

```
  {"remote_port", VAR_PRIMARY_PORT, CURLINFO_PRIMARY_PORT, writeLong},
  {"response_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"sche...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `rest`

```
              if(per_result == CURLE_OK)
                /* this is not error so skip the rest */
                done = TRUE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `return`

```

/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For exam...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `returns`

```
   with exceptions special cased in the respective function. For example,
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a lo...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `same`

```

/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For exam...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `scheme`

```
  {"response_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `secs`

```
  if(valid) {
    curl_off_t secs = us / 1000000;
    us %= 1000000;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `size_download`

```
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `size_header`

```
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `size_request`

```
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `size_t`

```
          for(slist = per->certinfo->certinfo[i]; slist; slist = slist->next) {
            size_t len;
            if(curl_strnequal(slist->data, "ce...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `size_upload`

```
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"s...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `sizeof`

```
            wv = bsearch(&find,
                         variables, sizeof(variables)/sizeof(variables[0]),
                         sizeof(variables[...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `skip`

```
              if(per_result == CURLE_OK)
                /* this is not error so skip the rest */
                done = TRUE;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `slist`

```
        for(i = 0; (i < per->certinfo->num_of_certs) && !error; i++) {
          struct curl_slist *slist;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `special`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `speed_download`

```
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"speed_download", VAR_SPEED_DOWNLOAD, CURLINFO_SPEED_DOWNLOAD_T,
   writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `speed_upload`

```
   writeOffset},
  {"speed_upload", VAR_SPEED_UPLOAD, CURLINFO_SPEED_UPLOAD_T, writeOffset},
  {"ssl_verify_result", VAR_SSL_VERIFY_RESULT, CURLINFO_S...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `ssl_verify_result`

```
  {"onerror", VAR_ONERROR, CURLINFO_NONE, NULL},
  {"proxy_ssl_verify_result", VAR_PROXY_SSL_VERIFY_RESULT,
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `static`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `stderr`

```
   writeLong},
  {"stderr", VAR_STDERR, CURLINFO_NONE, NULL},
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `stdout`

```
  {"stderr", VAR_STDERR, CURLINFO_NONE, NULL},
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
  {"time_appconnect", VAR_APPCONNECT_TIME, CURLINFO_APPC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `strchr`

```
          struct writeoutvar find = { 0 };
          end = strchr(ptr, '}');
          ptr += 2; /* pass the % and the { */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `strcmp`

```

  return strcmp(v1->name, v2->name);
}
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `stream`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `stream2`

```
            if(flen < sizeof(fname)) {
              FILE *stream2;
              memcpy(fname, ptr, flen);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `strinfo`

```
  bool valid = false;
  const char *strinfo = NULL;
  const char *freestr = NULL;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `string`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `strncmp`

```
        }
        else if(!strncmp("header{", &ptr[1], 7)) {
          ptr += 8;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `struct`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `switch`

```
    if(!rc) {
      switch(vid) {
      case VAR_INPUT_URLSCHEME:
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `syntax`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)


## T

### `TLS`

```
          if(!strinfo)
            /* maybe not a TLS protocol */
            strinfo = "";
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `TRUE`

```
              if(curlx_dyn_add(&buf, &slist->data[5])) {
                error = TRUE;
                break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `that`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `then`

```
        else {
          /* illegal syntax, then just output the characters that are used */
          fputc('%', stream);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `therefore`

```
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a long,
   however it is output as a string and therefore is handled in writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `things`

```
              if(ptr[len -1] != '\n') {
                /* add a newline to make things look better */
                if(curlx_dyn_addn(&buf, "\n", 1...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `this_url`

```
    else
      url = per->this_url;

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_appconnect`

```
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
  {"time_appconnect", VAR_APPCONNECT_TIME, CURLINFO_APPCONNECT_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_connect`

```
   writeTime},
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_namelookup`

```
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKUP_TIME_T,
   wr...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_pretransfer`

```
   writeTime},
  {"time_pretransfer", VAR_PRETRANSFER_TIME, CURLINFO_PRETRANSFER_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_redirect`

```
   writeTime},
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_starttransfer`

```
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_STARTTRANSFER_T...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `time_total`

```
   writeTime},
  {"time_total", VAR_TOTAL_TIME, CURLINFO_TOTAL_TIME_T, writeTime},
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `tool_cfgable`

```
#include "curlx.h"
#include "tool_cfgable.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#define ENABLE_CURLX_PRINTF
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `tool_stderr`

```
              fclose_stream = FALSE;
              stream = tool_stderr;
              break;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `tool_writeout`

```
#include "tool_cfgable.h"
#include "tool_writeout.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `tool_writeout_json`

```
#include "tool_writeout.h"
#include "tool_writeout_json.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `true`

```
    if(!curl_easy_getinfo(per->curl, wovar->ci, &us))
      valid = true;
  }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `type`

```

/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For exam...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `unknown`

```
            fprintf(tool_stderr,
                    "curl: unknown --write-out variable: '%.*s'\n",
                    (int)vlen, ptr);
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `url_effective`

```
  {"url.zoneid", VAR_INPUT_URLZONEID, CURLINFO_NONE, writeString},
  {"url_effective", VAR_EFFECTIVE_URL, CURLINFO_EFFECTIVE_URL, writeString},
  {"ur...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `urle`

```
  {"url_effective", VAR_EFFECTIVE_URL, CURLINFO_EFFECTIVE_URL, writeString},
  {"urle.fragment", VAR_INPUT_URLEFRAGMENT, CURLINFO_NONE, writeString},
...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `urlnum`

```
  {"urle.zoneid", VAR_INPUT_URLEZONEID, CURLINFO_NONE, writeString},
  {"urlnum", VAR_URLNUM, CURLINFO_NONE, writeLong},
  {"xfer_id", VAR_EASY_ID, CU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `urlpart`

```

static int urlpart(struct per_transfer *per, writeoutid vid,
                   const char **contentp)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `use_json`

```
                     struct per_transfer *per, CURLcode per_result,
                     bool use_json);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `used`

```
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeLong},
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL,...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `user`

```
  {"url.scheme", VAR_INPUT_URLSCHEME, CURLINFO_NONE, writeString},
  {"url.user", VAR_INPUT_URLUSER, CURLINFO_NONE, writeString},
  {"url.zoneid", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `uses`

```
   with exceptions special cased in the respective function. For example,
   http_version uses CURLINFO_HTTP_VERSION which returns the version as a lo...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## V

### `VAR_APPCONNECT_TIME`

```
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
  {"time_appconnect", VAR_APPCONNECT_TIME, CURLINFO_APPCONNECT_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_CERT`

```
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_CONNECT_TIME`

```
   writeTime},
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_CONN_ID`

```
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CUR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_CONTENT_TYPE`

```
  {"conn_id", VAR_CONN_ID, CURLINFO_CONN_ID, writeOffset},
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_EASY_ID`

```
  {"urlnum", VAR_URLNUM, CURLINFO_NONE, writeLong},
  {"xfer_id", VAR_EASY_ID, CURLINFO_XFER_ID, writeOffset}
};
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_EFFECTIVE_FILENAME`

```
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_EFFECTIVE_METHOD`

```
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFECTIVE_METHOD, CURLINFO_EFFECTIVE_METHOD, writeString},
  {"num_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_EFFECTIVE_URL`

```
  {"url.zoneid", VAR_INPUT_URLZONEID, CURLINFO_NONE, writeString},
  {"url_effective", VAR_EFFECTIVE_URL, CURLINFO_EFFECTIVE_URL, writeString},
  {"ur...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_ERRORMSG`

```
  {"content_type", VAR_CONTENT_TYPE, CURLINFO_CONTENT_TYPE, writeString},
  {"errormsg", VAR_ERRORMSG, CURLINFO_NONE, writeString},
  {"exitcode", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_EXITCODE`

```
  {"errormsg", VAR_ERRORMSG, CURLINFO_NONE, writeString},
  {"exitcode", VAR_EXITCODE, CURLINFO_NONE, writeLong},
  {"filename_effective", VAR_EFFECTI...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_FTP_ENTRY_PATH`

```
  {"filename_effective", VAR_EFFECTIVE_FILENAME, CURLINFO_NONE, writeString},
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeS...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_HEADER_JSON`

```
  {"ftp_entry_path", VAR_FTP_ENTRY_PATH, CURLINFO_FTP_ENTRY_PATH, writeString},
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_HEADER_SIZE`

```
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_HTTP_CODE`

```
  {"header_json", VAR_HEADER_JSON, CURLINFO_NONE, NULL},
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTT...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_HTTP_CODE_PROXY`

```
  {"http_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"http_connect", VAR_HTTP_CODE_PROXY, CURLINFO_HTTP_CONNECTCODE, writeLong},
  {"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_HTTP_VERSION`

```
  {"http_connect", VAR_HTTP_CODE_PROXY, CURLINFO_HTTP_CONNECTCODE, writeLong},
  {"http_version", VAR_HTTP_VERSION, CURLINFO_HTTP_VERSION, writeString...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URL`

```
  {"time_total", VAR_TOTAL_TIME, CURLINFO_TOTAL_TIME_T, writeTime},
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
  {"url.fragment", VAR_INPUT...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEFRAGMENT`

```
  {"url_effective", VAR_EFFECTIVE_URL, CURLINFO_EFFECTIVE_URL, writeString},
  {"urle.fragment", VAR_INPUT_URLEFRAGMENT, CURLINFO_NONE, writeString},
...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEHOST`

```
  {"urle.fragment", VAR_INPUT_URLEFRAGMENT, CURLINFO_NONE, writeString},
  {"urle.host", VAR_INPUT_URLEHOST, CURLINFO_NONE, writeString},
  {"urle.opt...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEOPTIONS`

```
  {"urle.host", VAR_INPUT_URLEHOST, CURLINFO_NONE, writeString},
  {"urle.options", VAR_INPUT_URLEOPTIONS, CURLINFO_NONE, writeString},
  {"urle.passw...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEPASSWORD`

```
  {"urle.options", VAR_INPUT_URLEOPTIONS, CURLINFO_NONE, writeString},
  {"urle.password", VAR_INPUT_URLEPASSWORD, CURLINFO_NONE, writeString},
  {"ur...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEPATH`

```
  {"urle.password", VAR_INPUT_URLEPASSWORD, CURLINFO_NONE, writeString},
  {"urle.path", VAR_INPUT_URLEPATH, CURLINFO_NONE, writeString},
  {"urle.por...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEPORT`

```
  {"urle.path", VAR_INPUT_URLEPATH, CURLINFO_NONE, writeString},
  {"urle.port", VAR_INPUT_URLEPORT, CURLINFO_NONE, writeString},
  {"urle.query", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEQUERY`

```
  {"urle.port", VAR_INPUT_URLEPORT, CURLINFO_NONE, writeString},
  {"urle.query", VAR_INPUT_URLEQUERY, CURLINFO_NONE, writeString},
  {"urle.scheme", ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLESCHEME`

```
  {"urle.query", VAR_INPUT_URLEQUERY, CURLINFO_NONE, writeString},
  {"urle.scheme", VAR_INPUT_URLESCHEME, CURLINFO_NONE, writeString},
  {"urle.user"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEUSER`

```
  {"urle.scheme", VAR_INPUT_URLESCHEME, CURLINFO_NONE, writeString},
  {"urle.user", VAR_INPUT_URLEUSER, CURLINFO_NONE, writeString},
  {"urle.zoneid"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLEZONEID`

```
  {"urle.user", VAR_INPUT_URLEUSER, CURLINFO_NONE, writeString},
  {"urle.zoneid", VAR_INPUT_URLEZONEID, CURLINFO_NONE, writeString},
  {"urlnum", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLFRAGMENT`

```
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
  {"url.fragment", VAR_INPUT_URLFRAGMENT, CURLINFO_NONE, writeString},
  {"url.host", VAR_INPUT_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLHOST`

```
  {"url.fragment", VAR_INPUT_URLFRAGMENT, CURLINFO_NONE, writeString},
  {"url.host", VAR_INPUT_URLHOST, CURLINFO_NONE, writeString},
  {"url.options"...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLOPTIONS`

```
  {"url.host", VAR_INPUT_URLHOST, CURLINFO_NONE, writeString},
  {"url.options", VAR_INPUT_URLOPTIONS, CURLINFO_NONE, writeString},
  {"url.password",...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLPASSWORD`

```
  {"url.options", VAR_INPUT_URLOPTIONS, CURLINFO_NONE, writeString},
  {"url.password", VAR_INPUT_URLPASSWORD, CURLINFO_NONE, writeString},
  {"url.pa...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLPATH`

```
  {"url.password", VAR_INPUT_URLPASSWORD, CURLINFO_NONE, writeString},
  {"url.path", VAR_INPUT_URLPATH, CURLINFO_NONE, writeString},
  {"url.port", V...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLPORT`

```
  {"url.path", VAR_INPUT_URLPATH, CURLINFO_NONE, writeString},
  {"url.port", VAR_INPUT_URLPORT, CURLINFO_NONE, writeString},
  {"url.query", VAR_INPU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLQUERY`

```
  {"url.port", VAR_INPUT_URLPORT, CURLINFO_NONE, writeString},
  {"url.query", VAR_INPUT_URLQUERY, CURLINFO_NONE, writeString},
  {"url.scheme", VAR_I...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLSCHEME`

```
  {"url.query", VAR_INPUT_URLQUERY, CURLINFO_NONE, writeString},
  {"url.scheme", VAR_INPUT_URLSCHEME, CURLINFO_NONE, writeString},
  {"url.user", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLUSER`

```
  {"url.scheme", VAR_INPUT_URLSCHEME, CURLINFO_NONE, writeString},
  {"url.user", VAR_INPUT_URLUSER, CURLINFO_NONE, writeString},
  {"url.zoneid", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_INPUT_URLZONEID`

```
  {"url.user", VAR_INPUT_URLUSER, CURLINFO_NONE, writeString},
  {"url.zoneid", VAR_INPUT_URLZONEID, CURLINFO_NONE, writeString},
  {"url_effective", ...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_JSON`

```
  {"http_version", VAR_HTTP_VERSION, CURLINFO_HTTP_VERSION, writeString},
  {"json", VAR_JSON, CURLINFO_NONE, NULL},
  {"local_ip", VAR_LOCAL_IP, CURL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_LOCAL_IP`

```
  {"json", VAR_JSON, CURLINFO_NONE, NULL},
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_LOCAL_PORT`

```
  {"local_ip", VAR_LOCAL_IP, CURLINFO_LOCAL_IP, writeString},
  {"local_port", VAR_LOCAL_PORT, CURLINFO_LOCAL_PORT, writeLong},
  {"method", VAR_EFFEC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_NAMELOOKUP_TIME`

```
  {"time_connect", VAR_CONNECT_TIME, CURLINFO_CONNECT_TIME_T, writeTime},
  {"time_namelookup", VAR_NAMELOOKUP_TIME, CURLINFO_NAMELOOKUP_TIME_T,
   wr...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_NUM_CERTS`

```
  {"method", VAR_EFFECTIVE_METHOD, CURLINFO_EFFECTIVE_METHOD, writeString},
  {"num_certs", VAR_NUM_CERTS, CURLINFO_NONE, writeLong},
  {"num_connects...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_NUM_CONNECTS`

```
  {"num_certs", VAR_NUM_CERTS, CURLINFO_NONE, writeLong},
  {"num_connects", VAR_NUM_CONNECTS, CURLINFO_NUM_CONNECTS, writeLong},
  {"num_headers", VA...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_NUM_HEADERS`

```
  {"num_connects", VAR_NUM_CONNECTS, CURLINFO_NUM_CONNECTS, writeLong},
  {"num_headers", VAR_NUM_HEADERS, CURLINFO_NONE, writeLong},
  {"num_redirect...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_NUM_RETRY`

```
  {"num_redirects", VAR_REDIRECT_COUNT, CURLINFO_REDIRECT_COUNT, writeLong},
  {"num_retries", VAR_NUM_RETRY, CURLINFO_NONE, writeLong},
  {"onerror",...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_ONERROR`

```
  {"num_retries", VAR_NUM_RETRY, CURLINFO_NONE, writeLong},
  {"onerror", VAR_ONERROR, CURLINFO_NONE, NULL},
  {"proxy_ssl_verify_result", VAR_PROXY_S...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_PRETRANSFER_TIME`

```
   writeTime},
  {"time_pretransfer", VAR_PRETRANSFER_TIME, CURLINFO_PRETRANSFER_TIME_T,
   writeTime},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_PRIMARY_IP`

```
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_PRIMARY_PORT`

```
  {"remote_ip", VAR_PRIMARY_IP, CURLINFO_PRIMARY_IP, writeString},
  {"remote_port", VAR_PRIMARY_PORT, CURLINFO_PRIMARY_PORT, writeLong},
  {"response...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_PROXY_SSL_VERIFY_RESULT`

```
  {"onerror", VAR_ONERROR, CURLINFO_NONE, NULL},
  {"proxy_ssl_verify_result", VAR_PROXY_SSL_VERIFY_RESULT,
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeL...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_PROXY_USED`

```
   CURLINFO_PROXY_SSL_VERIFYRESULT, writeLong},
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL,...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_REDIRECT_COUNT`

```
  {"num_headers", VAR_NUM_HEADERS, CURLINFO_NONE, writeLong},
  {"num_redirects", VAR_REDIRECT_COUNT, CURLINFO_REDIRECT_COUNT, writeLong},
  {"num_ret...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_REDIRECT_TIME`

```
   writeTime},
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_REDIRECT_URL`

```
  {"proxy_used", VAR_PROXY_USED, CURLINFO_USED_PROXY, writeLong},
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"refere...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_REFERER`

```
  {"redirect_url", VAR_REDIRECT_URL, CURLINFO_REDIRECT_URL, writeString},
  {"referer", VAR_REFERER, CURLINFO_REFERER, writeString},
  {"remote_ip", V...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_REQUEST_SIZE`

```
  {"size_header", VAR_HEADER_SIZE, CURLINFO_HEADER_SIZE, writeLong},
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SCHEME`

```
  {"response_code", VAR_HTTP_CODE, CURLINFO_RESPONSE_CODE, writeLong},
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SIZE_DOWNLOAD`

```
  {"scheme", VAR_SCHEME, CURLINFO_SCHEME, writeString},
  {"size_download", VAR_SIZE_DOWNLOAD, CURLINFO_SIZE_DOWNLOAD_T, writeOffset},
  {"size_header...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SIZE_UPLOAD`

```
  {"size_request", VAR_REQUEST_SIZE, CURLINFO_REQUEST_SIZE, writeLong},
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"s...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SPEED_DOWNLOAD`

```
  {"size_upload", VAR_SIZE_UPLOAD, CURLINFO_SIZE_UPLOAD_T, writeOffset},
  {"speed_download", VAR_SPEED_DOWNLOAD, CURLINFO_SPEED_DOWNLOAD_T,
   writeO...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SPEED_UPLOAD`

```
   writeOffset},
  {"speed_upload", VAR_SPEED_UPLOAD, CURLINFO_SPEED_UPLOAD_T, writeOffset},
  {"ssl_verify_result", VAR_SSL_VERIFY_RESULT, CURLINFO_S...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_SSL_VERIFY_RESULT`

```
  {"speed_upload", VAR_SPEED_UPLOAD, CURLINFO_SPEED_UPLOAD_T, writeOffset},
  {"ssl_verify_result", VAR_SSL_VERIFY_RESULT, CURLINFO_SSL_VERIFYRESULT,
...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_STARTTRANSFER_TIME`

```
  {"time_redirect", VAR_REDIRECT_TIME, CURLINFO_REDIRECT_TIME_T, writeTime},
  {"time_starttransfer", VAR_STARTTRANSFER_TIME, CURLINFO_STARTTRANSFER_T...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_STDERR`

```
   writeLong},
  {"stderr", VAR_STDERR, CURLINFO_NONE, NULL},
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_STDOUT`

```
  {"stderr", VAR_STDERR, CURLINFO_NONE, NULL},
  {"stdout", VAR_STDOUT, CURLINFO_NONE, NULL},
  {"time_appconnect", VAR_APPCONNECT_TIME, CURLINFO_APPC...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_TOTAL_TIME`

```
   writeTime},
  {"time_total", VAR_TOTAL_TIME, CURLINFO_TOTAL_TIME_T, writeTime},
  {"url", VAR_INPUT_URL, CURLINFO_NONE, writeString},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `VAR_URLNUM`

```
  {"urle.zoneid", VAR_INPUT_URLEZONEID, CURLINFO_NONE, writeString},
  {"urlnum", VAR_URLNUM, CURLINFO_NONE, writeLong},
  {"xfer_id", VAR_EASY_ID, CU...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `Variable`

```

   Variable names MUST be in alphabetical order.
   */
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `valid`

```
{
  bool valid = false;
  curl_off_t us = 0;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `value`

```
                                               CURLH_HEADER, -1, &header))
                fputs(header->value, stream);
            }
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `variable`

```
   */
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `variables`

```
   */
static const struct writeoutvar variables[] = {
  {"certs", VAR_CERT, CURLINFO_NONE, writeString},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `version`

```

static const struct httpmap http_version[] = {
  { "0",   CURL_HTTP_VERSION_NONE},
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `vid`

```

static int urlpart(struct per_transfer *per, writeoutid vid,
                   const char **contentp)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `vlen`

```
        char *end;
        size_t vlen;
        if('{' == ptr[1]) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `void`

```

  (void)per;
  (void)per_result;
```

[↑ Back to docs](tool_writeout_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `was`

```

  return 1; /* return 1 if anything was written */
}
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `while`

```
        const struct httpmap *m = &http_version[0];
        while(m->str) {
          if(m->num == version) {
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `with`

```
/* The designated write function should be the same as the CURLINFO return type
   with exceptions special cased in the respective function. For examp...
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `worked`

```
              if(stream2) {
                /* only change if the open worked */
                if(fclose_stream)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `wovar`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `write`

```
#include "tool_cfgable.h"
#include "tool_writeout.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `writefunc`

```
  (void)per_result;
  DEBUGASSERT(wovar->writefunc == writeTime);

```

[↑ Back to docs](tool_writeout_c_docs.md)

### `writeinfo`

```
  FILE *stream = stdout;
  const char *writeinfo = config->writeout;
  const char *ptr = writeinfo;
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `writeout`

```
#include "tool_cfgable.h"
#include "tool_writeout.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `writeoutid`

```

static int urlpart(struct per_transfer *per, writeoutid vid,
                   const char **contentp)
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `writeoutvar`

```

static int writeTime(FILE *stream, const struct writeoutvar *wovar,
                     struct per_transfer *per, CURLcode per_result,
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `written`

```

  return 1; /* return 1 if anything was written */
}
```

[↑ Back to docs](tool_writeout_c_docs.md)


## X

### `xfer_id`

```
  {"urlnum", VAR_URLNUM, CURLINFO_NONE, writeLong},
  {"xfer_id", VAR_EASY_ID, CURLINFO_XFER_ID, writeOffset}
};
```

[↑ Back to docs](tool_writeout_c_docs.md)


## Y

### `Yes`

```

   Yes: "http_version": "1.1"
   No:  "http_version": 1.1
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_c_docs.md)


## Z

### `zoneid`

```
  {"url.user", VAR_INPUT_URLUSER, CURLINFO_NONE, writeString},
  {"url.zoneid", VAR_INPUT_URLZONEID, CURLINFO_NONE, writeString},
  {"url_effective", ...
```

[↑ Back to docs](tool_writeout_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
