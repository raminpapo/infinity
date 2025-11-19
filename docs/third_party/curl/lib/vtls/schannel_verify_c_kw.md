# Keywords Index: schannel_verify.c

**Source:** `third_party/curl/lib/vtls/schannel_verify.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ASCII`

```
    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
     * (or...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `acceptable`

```
    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
     * (or...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `actual_content_type`

```
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
        DWORD cert_size = (DWORD)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `actual_len`

```
{
  DWORD actual_length = 0;
#if defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `actual_length`

```
{
  DWORD actual_length = 0;
#if defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `add`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `add_cert_result`

```
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `add_certs_data_to_store`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `add_certs_file_to_store`

```

static CURLcode add_certs_file_to_store(HCERTSTORE trust_store,
                                        const char *ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `added`

```
      infof(data,
            "schannel: added %d certificate(s) from CA file '%s'",
            num_certs, ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `adjust`

```
    if(bytes_read == 0) {
      /* Premature EOF -- adjust the bufsize to the new value */
      ca_file_bufsize = total_bytes_read;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `against`

```
              "schannel: connection hostname (%s) validated "
              "against certificate name (%s)",
              conn_hostname, cert_hostnam...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `all`

```
   * optimizes for the common case where the CA file will be relatively
   * small ( < 1 MiB ).
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `alt_name_info`

```
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
  CERT_ALT_NAME_INFO *alt_name_info = NULL;
  DWORD alt_name_info_size = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `alt_name_info_size`

```
  CERT_ALT_NAME_INFO *alt_name_info = NULL;
  DWORD alt_name_info_size = 0;
  BOOL ret_val = FALSE;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `alternate`

```
    failf(data,
          "schannel: CryptDecodeObjectEx() returned no alternate name "
          "information.");
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `any`

```
      infof(data,
            "schannel: did not add any certificates from CA file '%s'",
            ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `appears`

```
  /* CertGetNameString guarantees that the returned name will not contain
   * embedded null bytes. This appears to be undocumented behavior.
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ascii`

```
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
    while(*dns_w != '\0') {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `assumed`

```
    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
     * (or...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)


## B

### `BACKEND`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `BEGIN`

```
#define MAX_CAFILE_SIZE 1048576 /* 1 MiB */
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
#define END_CERT "\n-----END CERTIFICATE-----"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `BEGIN_CERT`

```
#define MAX_CAFILE_SIZE 1048576 /* 1 MiB */
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
#define END_CERT "\n-----END CERTIFICATE-----"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `BOOL`

```
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `BYTE`

```

        cert_blob.pbData = (BYTE *)begin_cert_ptr;
        cert_blob.cbData = cert_size;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `backend`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `because`

```
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when the list could not be downloaded because the
 ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `before`

```
  /*
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `begin_cert_len`

```
{
  const size_t begin_cert_len = strlen(BEGIN_CERT);
  const size_t end_cert_len = strlen(END_CERT);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `begin_cert_ptr`

```
  while(more_certs && (current_ca_file_ptr<ca_buffer_limit)) {
    const char *begin_cert_ptr = c_memmem(current_ca_file_ptr,
                        ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `beginning`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `behavior`

```
  /* CertGetNameString guarantees that the returned name will not contain
   * embedded null bytes. This appears to be undocumented behavior.
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bit`

```
                                  VERSION_GREATER_THAN_EQUAL)) {
    /* CertGetNameString will provide the 8-bit character string without
     * any d...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `blob`

```
      else {
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bool`

```
  int num_certs = 0;
  bool more_certs = 1;
  const char *current_ca_file_ptr = ca_buffer;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `both`

```
    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
     * (or...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `break`

```
      failf(data, "schannel: Not enough memory to list all hostnames.");
      break;
    }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `buffer`

```
static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
                       ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bufsize`

```
  TCHAR *ca_file_tstr = NULL;
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bundle`

```
      failf(data, "schannel: this version of Windows is too old to support "
            "certificate verification via CA bundle file.");
      result...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bytes`

```
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bytes_read`

```
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `bytes_to_read`

```
  while(total_bytes_read < ca_file_bufsize) {
    DWORD bytes_to_read = (DWORD)(ca_file_bufsize - total_bytes_read);
    DWORD bytes_read = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)


## C

### `CAINFO`

```
       * does not match the expected size. When this occurs, it indicates that
       * CAINFO is not supported on the version of Windows in use.
    ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CAfile`

```
  if(result == CURLE_OK &&
      (conn_config->CAfile || conn_config->ca_info_blob) &&
      BACKEND->use_manual_cred_validation) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERTIFICATE`

```
#define MAX_CAFILE_SIZE 1048576 /* 1 MiB */
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
#define END_CERT "\n-----END CERTIFICATE-----"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_ALT_NAME_DNS_NAME`

```

    if(entry->dwAltNameChoice != CERT_ALT_NAME_DNS_NAME) {
      continue;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_ALT_NAME_ENTRY`

```
  for(i = 0; i < alt_name_info->cAltEntry; i++) {
    const CERT_ALT_NAME_ENTRY *entry = &alt_name_info->rgAltEntry[i];
    wchar_t *dns_w = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_ALT_NAME_INFO`

```
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
  CERT_ALT_NAME_INFO *alt_name_info = NULL;
  DWORD alt_name_info_size = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_BLOB`

```
      else {
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_CHAIN_CONTEXT`

```
  CERT_CONTEXT *pCertContextServer = NULL;
  const CERT_CHAIN_CONTEXT *pChainContext = NULL;
  HCERTCHAINENGINE cert_chain_engine = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_CHAIN_ENGINE_CONFIG`

```
      /* CertCreateCertificateChainEngine will check the expected size of the
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified si...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_CHAIN_PARA`

```
  if(result == CURLE_OK) {
    CERT_CHAIN_PARA ChainPara;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_CHAIN_REVOCATION_CHECK_CHAIN`

```
                                (ssl_config->no_revoke ? 0 :
                                 CERT_CHAIN_REVOCATION_CHECK_CHAIN),
                    ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_CONTEXT`

```
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_EXTENSION`

```
  CERT_INFO *cert_info = NULL;
  CERT_EXTENSION *extension = NULL;
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_INFO`

```
  BOOL compute_content = FALSE;
  CERT_INFO *cert_info = NULL;
  CERT_EXTENSION *extension = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_NAME_DISABLE_IE4_UTF8_FLAG`

```
    DWORD name_flags =
      CERT_NAME_DISABLE_IE4_UTF8_FLAG | CERT_NAME_SEARCH_ALL_NAMES_FLAG;
    actual_length = CertGetNameString(cert_context,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_NAME_DNS_TYPE`

```
    actual_length = CertGetNameString(cert_context,
                                      CERT_NAME_DNS_TYPE,
                                      na...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_NAME_SEARCH_ALL_NAMES_FLAG`

```

#ifdef CERT_NAME_SEARCH_ALL_NAMES_FLAG
  /* CERT_NAME_SEARCH_ALL_NAMES_FLAG is available from Windows 8 onwards. */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_QUERY_CONTENT_CERT`

```
          /* Sanity check that the cert_context object is the right type */
          if(CERT_QUERY_CONTENT_CERT != actual_content_type) {
           ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_QUERY_CONTENT_FLAG_CERT`

```
                             &cert_blob,
                             CERT_QUERY_CONTENT_FLAG_CERT,
                             CERT_QUERY_FORMAT_FLA...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_QUERY_FORMAT_FLAG_ALL`

```
                             CERT_QUERY_CONTENT_FLAG_CERT,
                             CERT_QUERY_FORMAT_FLAG_ALL,
                             0,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_QUERY_OBJECT_BLOB`

```
        cert_blob.cbData = cert_size;
        if(!CryptQueryObject(CERT_QUERY_OBJECT_BLOB,
                             &cert_blob,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_SIMPLE_CHAIN`

```
    if(result == CURLE_OK) {
      CERT_SIMPLE_CHAIN *pSimpleChain = pChainContext->rgpChain[0];
      DWORD dwTrustErrorMask = ~(DWORD)(CERT_TRUST_IS...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_STORE_ADD_ALWAYS`

```
                                               cert_context,
                                               CERT_STORE_ADD_ALWAYS,
                   ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_STORE_CREATE_NEW_FLAG`

```
                                    (HCRYPTPROV)NULL,
                                    CERT_STORE_CREATE_NEW_FLAG,
                                ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_STORE_PROV_MEMORY`

```
        /* Open the certificate store */
        trust_store = CertOpenStore(CERT_STORE_PROV_MEMORY,
                                    0,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_NOT_TIME_NESTED`

```
      CERT_SIMPLE_CHAIN *pSimpleChain = pChainContext->rgpChain[0];
      DWORD dwTrustErrorMask = ~(DWORD)(CERT_TRUST_IS_NOT_TIME_NESTED);
      dwTr...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_NOT_TIME_VALID`

```
                " CERT_TRUST_IS_UNTRUSTED_ROOT");
        else if(dwTrustErrorMask & CERT_TRUST_IS_NOT_TIME_VALID)
          failf(data, "schannel: Ce...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_OFFLINE_REVOCATION`

```
        dwTrustErrorMask &= ~(DWORD)(CERT_TRUST_REVOCATION_STATUS_UNKNOWN |
          CERT_TRUST_IS_OFFLINE_REVOCATION);
      }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_PARTIAL_CHAIN`

```
                " CERT_TRUST_IS_REVOKED");
        else if(dwTrustErrorMask & CERT_TRUST_IS_PARTIAL_CHAIN)
          failf(data, "schannel: CertGetCer...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_REVOKED`

```
      if(dwTrustErrorMask) {
        if(dwTrustErrorMask & CERT_TRUST_IS_REVOKED)
          failf(data, "schannel: CertGetCertificateChain trust error...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_IS_UNTRUSTED_ROOT`

```
                " CERT_TRUST_IS_PARTIAL_CHAIN");
        else if(dwTrustErrorMask & CERT_TRUST_IS_UNTRUSTED_ROOT)
          failf(data, "schannel: Cer...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CERT_TRUST_REVOCATION_STATUS_UNKNOWN`

```
         * server is currently unreachable. */
        dwTrustErrorMask &= ~(DWORD)(CERT_TRUST_REVOCATION_STATUS_UNKNOWN |
          CERT_TRUST_IS_OFF...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CRYPT_DECODE_ALLOC_FLAG`

```
                        extension->Value.cbData,
                        CRYPT_DECODE_ALLOC_FLAG | CRYPT_DECODE_NOCOPY_FLAG,
                        &...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CRYPT_DECODE_NOCOPY_FLAG`

```
                        extension->Value.cbData,
                        CRYPT_DECODE_ALLOC_FLAG | CRYPT_DECODE_NOCOPY_FLAG,
                        &...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CRYPT_DECODE_PARA`

```
  CERT_EXTENSION *extension = NULL;
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
  CERT_ALT_NAME_INFO *alt_name_info = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURLE_OK`

```
  const size_t end_cert_len = strlen(END_CERT);
  CURLcode result = CURLE_OK;
  int num_certs = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ca_file_buffer) {
    result = CURLE_OUT_OF_MEMORY;
    goto cleanup;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
  SECURITY_STATUS sspi_status;
  CURLcode result = CURLE_PEER_FAILED_VERIFICATION;
  CERT_CONTEXT *pCertContextServer = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
              ca_file_text);
        result = CURLE_SSL_CACERT_BADFILE;
        more_certs = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURL_WINDOWS_APP`

```
  DWORD actual_length = 0;
#if defined(CURL_WINDOWS_APP)
  (void)data;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CURLcode`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertAddCertificateContextToStore`

```
            add_cert_result =
              CertAddCertificateContextToStore(trust_store,
                                               cert_context,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertCloseStore`

```
  if(own_trust_store) {
    CertCloseStore(own_trust_store, 0);
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertCreateCertificateChainEngine`

```

      /* CertCreateCertificateChainEngine will check the expected size of the
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified s...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertFindExtension`

```

  extension = CertFindExtension(szOID_SUBJECT_ALT_NAME2,
                                cert_info->cExtension,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertFreeCertificateChain`

```
  if(cert_chain_engine) {
    CertFreeCertificateChainEngine(cert_chain_engine);
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertFreeCertificateChainEngine`

```
  if(cert_chain_engine) {
    CertFreeCertificateChainEngine(cert_chain_engine);
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertFreeCertificateContext`

```
                                               NULL);
            CertFreeCertificateContext(cert_context);
            if(!add_cert_result) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertGetCertificateChain`

```

    if(!CertGetCertificateChain(cert_chain_engine,
                                pCertContextServer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertGetNameString`

```
                                  VERSION_GREATER_THAN_EQUAL)) {
    /* CertGetNameString will provide the 8-bit character string without
     * any d...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CertOpenStore`

```
        /* Open the certificate store */
        trust_store = CertOpenStore(CERT_STORE_PROV_MEMORY,
                                    0,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ChainPara`

```
  if(result == CURLE_OK) {
    CERT_CHAIN_PARA ChainPara;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CloseHandle`

```
  if(ca_file_handle != INVALID_HANDLE_VALUE) {
    CloseHandle(ca_file_handle);
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Comparing`

```

    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Create`

```
   */
  ca_file_handle = CreateFile(ca_file_tstr,
                              GENERIC_READ,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CreateFile`

```
   */
  ca_file_handle = CreateFile(ca_file_tstr,
                              GENERIC_READ,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CryptDecodeObjectEx`

```
  ret_val =
    CryptDecodeObjectEx(X509_ASN_ENCODING | PKCS_7_ASN_ENCODING,
                        szOID_SUBJECT_ALT_NAME2,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CryptQueryObject`

```
        cert_blob.cbData = cert_size;
        if(!CryptQueryObject(CERT_QUERY_OBJECT_BLOB,
                             &cert_blob,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_cert_hostcheck`

```
    else {
      if(Curl_cert_hostcheck(cert_hostname, strlen(cert_hostname),
                             conn_hostname, hostlen)) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_cfilter`

```
/* Verify the server's hostname */
CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_easy`

```
                                        const char *ca_file_text,
                                        struct Curl_easy *data)
{
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_safefree`

```
  }
  Curl_safefree(ca_file_buffer);
  curlx_unicodefree(ca_file_tstr);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_schannel_get_cached_cert_store`

```
      /* try cache */
      trust_store = Curl_schannel_get_cached_cert_store(cf, data);

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_schannel_set_cached_cert_store`

```
          if(result == CURLE_OK) {
            if(Curl_schannel_set_cached_cert_store(cf, data, trust_store)) {
              own_trust_store = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_sspi_strerror`

```
    failf(data, "schannel: Failed to read remote certificate context: %s",
          Curl_sspi_strerror(sspi_status, buffer, sizeof(buffer)));
    res...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_verify_certificate`

```
/* Verify the server's certificate and hostname */
CURLcode Curl_verify_certificate(struct Curl_cfilter *cf,
                                 struct C...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_verify_host`

```
/* Verify the server's hostname */
CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Curl_winapi_strerror`

```
                ca_file_text,
                Curl_winapi_strerror(GetLastError(), buffer, sizeof(buffer)));
          result = CURLE_SSL_CACERT_BADFI...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `CycleDetectionModulus`

```
  DWORD MaximumCachedCertificates;
  DWORD CycleDetectionModulus;
  HCERTSTORE hExclusiveRoot;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `c_memmem`

```
 */
static const char *c_memmem(const void *haystack, size_t haystacklen,
                            const void *needle, size_t needlelen)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_buffer`

```
static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
                       ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_buffer_limit`

```
  const char *current_ca_file_ptr = ca_buffer;
  const char *ca_buffer_limit = ca_buffer + ca_buffer_size;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_buffer_size`

```
                                        const char *ca_buffer,
                                        size_t ca_buffer_size,
                        ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file`

```
                                        size_t ca_buffer_size,
                                        const char *ca_file_text,
                     ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file_buffer`

```
  LARGE_INTEGER file_size;
  char *ca_file_buffer = NULL;
  TCHAR *ca_file_tstr = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file_bufsize`

```
  TCHAR *ca_file_tstr = NULL;
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file_handle`

```
  CURLcode result;
  HANDLE ca_file_handle = INVALID_HANDLE_VALUE;
  LARGE_INTEGER file_size;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file_text`

```
                                        size_t ca_buffer_size,
                                        const char *ca_file_text,
                     ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_file_tstr`

```
  char *ca_file_buffer = NULL;
  TCHAR *ca_file_tstr = NULL;
  size_t ca_file_bufsize = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ca_info_blob`

```
  if(result == CURLE_OK &&
      (conn_config->CAfile || conn_config->ca_info_blob) &&
      BACKEND->use_manual_cred_validation) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cache`

```
    else {
      /* try cache */
      trust_store = Curl_schannel_get_cached_cert_store(cf, data);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cannot`

```
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
#endif
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `case`

```
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
   * smal...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_blob`

```
      else {
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_chain_engine`

```

struct cert_chain_engine_config_win7 {
  DWORD cbSize;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_chain_engine_config_win7`

```

struct cert_chain_engine_config_win7 {
  DWORD cbSize;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_context`

```
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_get_name_string`

```
 */
static DWORD cert_get_name_string(struct Curl_easy *data,
                                  CERT_CONTEXT *cert_context,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_hostname`

```
  CERT_CONTEXT *pCertContextServer = NULL;
  TCHAR *cert_hostname_buff = NULL;
  size_t cert_hostname_buff_index = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_hostname_buff`

```
  CERT_CONTEXT *pCertContextServer = NULL;
  TCHAR *cert_hostname_buff = NULL;
  size_t cert_hostname_buff_index = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_hostname_buff_index`

```
  TCHAR *cert_hostname_buff = NULL;
  size_t cert_hostname_buff_index = 0;
  const char *conn_hostname = connssl->peer.hostname;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_hostname_len`

```
      else {
        size_t cert_hostname_len;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_info`

```
  BOOL compute_content = FALSE;
  CERT_INFO *cert_info = NULL;
  CERT_EXTENSION *extension = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cert_size`

```
        DWORD actual_content_type = 0;
        DWORD cert_size = (DWORD)
          ((end_cert_ptr + end_cert_len) - begin_cert_ptr);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `certificate`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `certificates`

```
      infof(data,
            "schannel: did not add any certificates from CA file '%s'",
            ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `chain`

```

struct cert_chain_engine_config_win7 {
  DWORD cbSize;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `char`

```

static int is_cr_or_lf(char c)
{
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `character`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `characters`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `check`

```
#include "curl_printf.h"
#include "hostcheck.h"
#include "version_win32.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `cleanup`

```
    result = CURLE_SSL_CACERT_BADFILE;
    goto cleanup;
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `code`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `com`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <da...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `common`

```
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
   * smal...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `compile`

```
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
#endif
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `completely`

```
  /*
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `compute_content`

```
#else
  BOOL compute_content = FALSE;
  CERT_INFO *cert_info = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `conn_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `conn_hostname`

```
  size_t cert_hostname_buff_index = 0;
  const char *conn_hostname = connssl->peer.hostname;
  size_t hostlen = strlen(conn_hostname);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `connection`

```

    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `connssl`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `const`

```
 */
static const char *c_memmem(const void *haystack, size_t haystacklen,
                            const void *needle, size_t needlelen)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `contain`

```
    dns_w = entry->pwszDNSName;
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `contains`

```

  /* cert_hostname_buff contains all DNS names, where each name is
   * null-terminated and the last DNS name is double null-terminated. Due to
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `content`

```
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
        DWORD cert_size = (DWORD)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `context`

```
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `continue`

```
    if(entry->dwAltNameChoice != CERT_ALT_NAME_DNS_NAME) {
      continue;
    }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `correctly`

```
        failf(data,
              "schannel: CA file '%s' is not correctly formatted",
              ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `could`

```
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when the list could not be downloaded because the
 ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `create`

```
          char buffer[STRERROR_LEN];
          failf(data, "schannel: failed to create certificate store: %s",
                Curl_winapi_strerror(Ge...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `create_engine_result`

```
      struct cert_chain_engine_config_win7 engine_config;
      BOOL create_engine_result;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ctx`

```
{
  struct ssl_connect_data *connssl = cf->ctx;
  SECURITY_STATUS sspi_status;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ctxt`

```
  sspi_status =
    s_pSecFn->QueryContextAttributes(&BACKEND->ctxt->ctxt_handle,
                                     SECPKG_ATTR_REMOTE_CERT_CONTEXT...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ctxt_handle`

```
  sspi_status =
    s_pSecFn->QueryContextAttributes(&BACKEND->ctxt->ctxt_handle,
                                     SECPKG_ATTR_REMOTE_CERT_CONTEXT...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl_blob`

```
        else {
          const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
          own_trust_store = trust_store;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl_memory`

```
/* The last #include file should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl_multibyte`

```
#include "strerror.h"
#include "curl_multibyte.h"
#include "curl_printf.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl_printf`

```
#include "curl_multibyte.h"
#include "curl_printf.h"
#include "hostcheck.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curlx_unicodefree`

```
  Curl_safefree(ca_file_buffer);
  curlx_unicodefree(ca_file_tstr);

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `curlx_verify_windows_version`

```
  /* CERT_NAME_SEARCH_ALL_NAMES_FLAG is available from Windows 8 onwards. */
  if(curlx_verify_windows_version(6, 2, 0, PLATFORM_WINNT,
              ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `current_ca_file_ptr`

```
  bool more_certs = 1;
  const char *current_ca_file_ptr = ca_buffer;
  const char *ca_buffer_limit = ca_buffer + ca_buffer_size;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `current_length`

```
    wchar_t *dns_w = NULL;
    size_t current_length = 0;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `current_pos`

```
  BOOL ret_val = FALSE;
  LPTSTR current_pos = NULL;
  DWORD i;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `currently`

```
         * list URL, or when the list could not be downloaded because the
         * server is currently unreachable. */
        dwTrustErrorMask &= ~...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(BACKEND);

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `DNS`

```
 * in the host_names is null-terminated and the last string is double
 * null-terminated. If no DNS names are found, a single null-terminated empty
 *...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `DWORD`

```
struct cert_chain_engine_config_win7 {
  DWORD cbSize;
  HCERTSTORE hRestrictedRoot;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Daniel`

```
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Determine`

```

  /* Determine the size of the string needed for the cert hostname */
  len = cert_get_name_string(data, pCertContextServer, NULL, 0);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Due`

```
  /* cert_hostname_buff contains all DNS names, where each name is
   * null-terminated and the last DNS name is double null-terminated. Due to
   * t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `daniel`

```
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `data`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `decode_para`

```
  CERT_EXTENSION *extension = NULL;
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
  CERT_ALT_NAME_INFO *alt_name_info = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `decoding`

```
    /* CertGetNameString will provide the 8-bit character string without
     * any decoding */
    DWORD name_flags =
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `default`

```

  /* Initialize default return values. */
  actual_length = 1;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `define`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `defined`

```
  DWORD actual_length = 0;
#if defined(CURL_WINDOWS_APP)
  (void)data;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `determine`

```
    failf(data,
          "schannel: failed to determine size of CA file '%s': %s",
          ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `did`

```
      infof(data,
            "schannel: did not add any certificates from CA file '%s'",
            ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `dns_w`

```
    const CERT_ALT_NAME_ENTRY *entry = &alt_name_info->rgAltEntry[i];
    wchar_t *dns_w = NULL;
    size_t current_length = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `does`

```
    dns_w = entry->pwszDNSName;
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `double`

```
 * If host_names is not NULL, populate it with all the hostnames. Each string
 * in the host_names is null-terminated and the last string is double
 *...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `downloaded`

```
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when the list could not be downloaded because the
 ...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## E

### `END`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `END_CERT`

```
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
#define END_CERT "\n-----END CERTIFICATE-----"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `EOF`

```
    if(bytes_read == 0) {
      /* Premature EOF -- adjust the bufsize to the new value */
      ca_file_bufsize = total_bytes_read;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Each`

```
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Each s...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Empty`

```
    if(!entry->pwszDNSName) {
      infof(data, "schannel: Empty DNS name.");
      continue;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `each`

```

  /* cert_hostname_buff contains all DNS names, where each name is
   * null-terminated and the last DNS name is double null-terminated. Due to
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `else`

```
    }
    else {
      const char *end_cert_ptr = c_memmem(begin_cert_ptr,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `embedded`

```
  /* CertGetNameString guarantees that the returned name will not contain
   * embedded null bytes. This appears to be undocumented behavior.
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `empty`

```
 * in the host_names is null-terminated and the last string is double
 * null-terminated. If no DNS names are found, a single null-terminated empty
 *...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `encoded`

```

    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `encoding`

```
   * null-terminated and the last DNS name is double null-terminated. Due to
   * this encoding, use the length of the buffer to iterate over all name...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `end_cert_len`

```
  const size_t begin_cert_len = strlen(BEGIN_CERT);
  const size_t end_cert_len = strlen(END_CERT);
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `end_cert_ptr`

```
    else {
      const char *end_cert_ptr = c_memmem(begin_cert_ptr,
                                          ca_buffer_limit-begin_cert_ptr,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `endif`

```
#  error "cannot compile SCHANNEL support without SSPI."
#endif

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `engine`

```

struct cert_chain_engine_config_win7 {
  DWORD cbSize;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `engine_config`

```

struct cert_chain_engine_config_win7 {
  DWORD cbSize;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `enough`

```
    if((actual_length + current_length) > length) {
      failf(data, "schannel: Not enough memory to list all hostnames.");
      break;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `entry`

```
  for(i = 0; i < alt_name_info->cAltEntry; i++) {
    const CERT_ALT_NAME_ENTRY *entry = &alt_name_info->rgAltEntry[i];
    wchar_t *dns_w = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `equivalent`

```
     * is acceptable since both values are assumed to use ASCII
     * (or some equivalent) encoding
     */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `error`

```
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
#endif
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `errors`

```
      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `exceeds`

```
    failf(data,
          "schannel: CA file exceeds max size of %u bytes",
          MAX_CAFILE_SIZE);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `expected`

```
            failf(data,
                  "schannel: unexpected content type '%lu' when extracting "
                  "certificate from CA file '%s'"...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `extension`

```
  CERT_INFO *cert_info = NULL;
  CERT_EXTENSION *extension = NULL;
  CRYPT_DECODE_PARA decode_para = {0, 0, 0};
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `extract`

```
          failf(data,
                "schannel: failed to extract certificate from CA file "
                "'%s': %s",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `extracting`

```
            failf(data,
                  "schannel: unexpected content type '%lu' when extracting "
                  "certificate from CA file '%s'"...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## F

### `FALSE`

```
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `FILE_ATTRIBUTE_NORMAL`

```
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL,
                              NULL);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `FILE_SHARE_READ`

```
                              GENERIC_READ,
                              FILE_SHARE_READ,
                              NULL,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Failed`

```
    char buffer[STRERROR_LEN];
    failf(data, "schannel: Failed to read remote certificate context: %s",
          Curl_sspi_strerror(sspi_status, bu...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `fail`

```
      if(!end_cert_ptr) {
        failf(data,
              "schannel: CA file '%s' is not correctly formatted",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `failed`

```
          failf(data,
                "schannel: failed to extract certificate from CA file "
                "'%s': %s",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `failf`

```
      if(!end_cert_ptr) {
        failf(data,
              "schannel: CA file '%s' is not correctly formatted",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `file_size`

```
  HANDLE ca_file_handle = INVALID_HANDLE_VALUE;
  LARGE_INTEGER file_size;
  char *ca_file_buffer = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `first`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `for`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `format`

```
        failf(data,
              "schannel: CA file '%s' is not correctly formatted",
              ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `formatted`

```
        failf(data,
              "schannel: CA file '%s' is not correctly formatted",
              ca_file_text);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `found`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `from`

```
          failf(data,
                "schannel: failed to extract certificate from CA file "
                "'%s': %s",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)


## G

### `GENERIC_READ`

```
  ca_file_handle = CreateFile(ca_file_tstr,
                              GENERIC_READ,
                              FILE_SHARE_READ,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `GetFileSizeEx`

```

  if(!GetFileSizeEx(ca_file_handle, &file_size)) {
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `GetLastError`

```
                ca_file_text,
                Curl_winapi_strerror(GetLastError(), buffer, sizeof(buffer)));
          result = CURLE_SSL_CACERT_BADFI...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `goto`

```
    result = CURLE_SSL_CACERT_BADFILE;
    goto cleanup;
  }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `guarantees`

```

  /* CertGetNameString guarantees that the returned name will not contain
   * embedded null bytes. This appears to be undocumented behavior.
```

[↑ Back to docs](schannel_verify_c_docs.md)


## H

### `HANDLE`

```
  CURLcode result;
  HANDLE ca_file_handle = INVALID_HANDLE_VALUE;
  LARGE_INTEGER file_size;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `HAS_MANUAL_VERIFY_API`

```

#ifdef HAS_MANUAL_VERIFY_API

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `HCERTCHAINENGINE`

```
  const CERT_CHAIN_CONTEXT *pChainContext = NULL;
  HCERTCHAINENGINE cert_chain_engine = NULL;
  HCERTSTORE trust_store = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `HCERTSTORE`

```
  DWORD cbSize;
  HCERTSTORE hRestrictedRoot;
  HCERTSTORE hRestrictedTrust;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `HCRYPTPROV`

```
                                    0,
                                    (HCRYPTPROV)NULL,
                                    CERT_STORE_CREATE_NEW...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `has`

```
  if(compute_content) {
    /* Last string has double null-terminator. */
    *current_pos = '\0';
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `haxx`

```
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `haystack`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `haystacklen`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hence`

```
    dns_w = entry->pwszDNSName;
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `host_names`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hostcheck`

```
#include "curl_printf.h"
#include "hostcheck.h"
#include "version_win32.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hostlen`

```
  const char *conn_hostname = connssl->peer.hostname;
  size_t hostlen = strlen(conn_hostname);
  DWORD len = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hostname`

```
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Each s...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `hostnames`

```
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Each s...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
  CURLcode result;
  HANDLE ca_file_handle = INVALID_HANDLE_VALUE;
  LARGE_INTEGER file_size;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Ignore`

```
      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Initialize`

```

  /* Initialize default return values. */
  actual_length = 1;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Iterate`

```

  /* Iterate over the alternate names and populate host_names. */
  for(i = 0; i < alt_name_info->cAltEntry; i++) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ia5`

```
    dns_w = entry->pwszDNSName;
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ifdef`

```

#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ifndef`

```
#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `indicates`

```
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified size
       * does not match the expected size. When this occurs, it indicates t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `info`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `infof`

```
    if(!num_certs) {
      infof(data,
            "schannel: did not add any certificates from CA file '%s'",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `information`

```
          "schannel: CryptDecodeObjectEx() returned no alternate name "
          "information.");
    return actual_length;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `int`

```
#include "schannel.h"
#include "schannel_int.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `into`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `invalid`

```
    failf(data,
          "schannel: invalid path name for CA file '%s': %s",
          ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `invoked`

```
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `is_cr_or_lf`

```

static int is_cr_or_lf(char c)
{
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `iterate`

```
   * null-terminated and the last DNS name is double null-terminated. Due to
   * this encoding, use the length of the buffer to iterate over all name...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)


## L

### `LARGE_INTEGER`

```
  HANDLE ca_file_handle = INVALID_HANDLE_VALUE;
  LARGE_INTEGER file_size;
  char *ca_file_buffer = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `LPTSTR`

```
                                  CERT_CONTEXT *cert_context,
                                  LPTSTR host_names,
                                  D...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Last`

```
                ca_file_text,
                Curl_winapi_strerror(GetLastError(), buffer, sizeof(buffer)));
          result = CURLE_SSL_CACERT_BADFI...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Linux`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `last`

```

/* The last #include file should be: */
#include "curl_memory.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `len`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `length`

```
                                  LPTSTR host_names,
                                  DWORD length)
{
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `list`

```
    if((actual_length + current_length) > length) {
      failf(data, "schannel: Not enough memory to list all hostnames.");
      break;
```

[↑ Back to docs](schannel_verify_c_docs.md)


## M

### `MAX_CAFILE_SIZE`

```

#define MAX_CAFILE_SIZE 1048576 /* 1 MiB */
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Mark`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <da...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `MaximumCachedCertificates`

```
  DWORD dwUrlRetrievalTimeout;
  DWORD MaximumCachedCertificates;
  DWORD CycleDetectionModulus;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `MiB`

```

#define MAX_CAFILE_SIZE 1048576 /* 1 MiB */
#define BEGIN_CERT "-----BEGIN CERTIFICATE-----"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Move`

```

        /* Move on to next cert name */
        cert_hostname_buff_index += cert_hostname_len + 1;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `malloc`

```
  ca_file_bufsize = (size_t)file_size.QuadPart;
  ca_file_buffer = (char *)malloc(ca_file_bufsize + 1);
  if(!ca_file_buffer) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `mark`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <da...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `mask`

```
        else
          failf(data, "schannel: CertGetCertificateChain error mask: 0x%08lx",
                dwTrustErrorMask);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `match`

```
        infof(data,
              "schannel: connection hostname (%s) did not match "
              "against certificate name (%s)",
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `max`

```
    failf(data,
          "schannel: CA file exceeds max size of %u bytes",
          MAX_CAFILE_SIZE);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `memcmp`

```
  for(p = (const char *)haystack; p <= (str_limit - needlelen); p++)
    if(((*p) == first) && (memcmp(p, needle, needlelen) == 0))
      return p;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `memmem`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `memory`

```
/* The last #include file should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `memset`

```

      memset(&engine_config, 0, sizeof(engine_config));
      engine_config.cbSize = sizeof(engine_config);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `missing`

```
      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `more_certs`

```
  int num_certs = 0;
  bool more_certs = 1;
  const char *current_ca_file_ptr = ca_buffer;
```

[↑ Back to docs](schannel_verify_c_docs.md)


## N

### `NULL`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Not`

```
    if((actual_length + current_length) > length) {
      failf(data, "schannel: Not enough memory to list all hostnames.");
      break;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Null`

```

  /* Null terminate the buffer */
  ca_file_buffer[ca_file_bufsize] = '\0';
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `name`

```
    failf(data,
          "schannel: invalid path name for CA file '%s': %s",
          ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `name_flags`

```
     * any decoding */
    DWORD name_flags =
      CERT_NAME_DISABLE_IE4_UTF8_FLAG | CERT_NAME_SEARCH_ALL_NAMES_FLAG;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `names`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `necessary`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `need`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `needed`

```

  /* Determine the size of the string needed for the cert hostname */
  len = cert_get_name_string(data, pCertContextServer, NULL, 0);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `needle`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `needlelen`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `new`

```
    if(bytes_read == 0) {
      /* Premature EOF -- adjust the bufsize to the new value */
      ca_file_bufsize = total_bytes_read;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `next`

```

        /* Move on to next cert name */
        cert_hostname_buff_index += cert_hostname_len + 1;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `no_revoke`

```
                                &ChainPara,
                                (ssl_config->no_revoke ? 0 :
                                 CERT_CHAIN_R...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `non`

```
    /* pwszDNSName is in ia5 string format and hence does not contain any
     * non-ascii characters. */
    while(*dns_w != '\0') {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `not`

```
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
#endif
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `null`

```
 * If host_names is not NULL, populate it with all the hostnames. Each string
 * in the host_names is null-terminated and the last string is double
 *...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `num_certs`

```
  CURLcode result = CURLE_OK;
  int num_certs = 0;
  bool more_certs = 1;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `number`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## O

### `OPEN_EXISTING`

```
                              NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `OSX`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Open`

```
      else {
        /* Open the certificate store */
        trust_store = CertOpenStore(CERT_STORE_PROV_MEMORY,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `object`

```

          /* Sanity check that the cert_context object is the right type */
          if(CERT_QUERY_CONTENT_CERT != actual_content_type) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `occurrence`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `occurs`

```
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified size
       * does not match the expected size. When this occurs, it indicates t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `old`

```
                                    VERSION_LESS_THAN)) {
      failf(data, "schannel: this version of Windows is too old to support "
            "ce...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `only`

```
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `onwards`

```
#ifdef CERT_NAME_SEARCH_ALL_NAMES_FLAG
  /* CERT_NAME_SEARCH_ALL_NAMES_FLAG is available from Windows 8 onwards. */
  if(curlx_verify_windows_version(...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `open`

```
    failf(data,
          "schannel: failed to open CA file '%s': %s",
          ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `optimizes`

```
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
   * smal...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `over`

```

  /* Iterate over the alternate names and populate host_names. */
  for(i = 0; i < alt_name_info->cAltEntry; i++) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `overrun`

```
    }
    /* Sanity check to prevent buffer overrun. */
    if((actual_length + current_length) > length) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `own_trust_store`

```
  HCERTSTORE trust_store = NULL;
  HCERTSTORE own_trust_store = NULL;

```

[↑ Back to docs](schannel_verify_c_docs.md)


## P

### `PKCS_7_ASN_ENCODING`

```
  ret_val =
    CryptDecodeObjectEx(X509_ASN_ENCODING | PKCS_7_ASN_ENCODING,
                        szOID_SUBJECT_ALT_NAME2,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `PLATFORM_WINNT`

```
  /* CERT_NAME_SEARCH_ALL_NAMES_FLAG is available from Windows 8 onwards. */
  if(curlx_verify_windows_version(6, 2, 0, PLATFORM_WINNT,
              ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Premature`

```
    if(bytes_read == 0) {
      /* Premature EOF -- adjust the bufsize to the new value */
      ca_file_bufsize = total_bytes_read;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `parsing`

```
  /*
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `path`

```
    failf(data,
          "schannel: invalid path name for CA file '%s': %s",
          ca_file,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `peer`

```
  size_t cert_hostname_buff_index = 0;
  const char *conn_hostname = connssl->peer.hostname;
  size_t hostlen = strlen(conn_hostname);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `populate`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `position`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `prevent`

```
    }
    /* Sanity check to prevent buffer overrun. */
    if((actual_length + current_length) > length) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `provide`

```
                                  VERSION_GREATER_THAN_EQUAL)) {
    /* CertGetNameString will provide the 8-bit character string without
     * any d...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)


## Q

### `QuadPart`

```

  if(file_size.QuadPart > MAX_CAFILE_SIZE) {
    failf(data,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `QueryContextAttributes`

```
  sspi_status =
    s_pSecFn->QueryContextAttributes(&BACKEND->ctxt->ctxt_handle,
                                     SECPKG_ATTR_REMOTE_CERT_CONTEXT...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## R

### `Read`

```
  /*
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ReadFile`

```

    if(!ReadFile(ca_file_handle, ca_file_buffer + total_bytes_read,
                 bytes_to_read, &bytes_read, NULL)) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Return`

```
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of first occurrence or NULL if not found
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Returns`

```
/*
 * Returns the number of characters necessary to populate all the host_names.
 * If host_names is not NULL, populate it with all the hostnames. Eac...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `read`

```
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `relatively`

```
   * Read the CA file completely into memory before parsing it. This
   * optimizes for the common case where the CA file will be relatively
   * smal...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `remote`

```
    char buffer[STRERROR_LEN];
    failf(data, "schannel: Failed to read remote certificate context: %s",
          Curl_sspi_strerror(sspi_status, bu...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `result`

```
  const size_t end_cert_len = strlen(END_CERT);
  CURLcode result = CURLE_OK;
  int num_certs = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ret_val`

```
  DWORD alt_name_info_size = 0;
  BOOL ret_val = FALSE;
  LPTSTR current_pos = NULL;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `return`

```
{
  return c == '\r' || c == '\n';
}
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `returned`

```
 * null-terminated. If no DNS names are found, a single null-terminated empty
 * string is returned.
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `reusing`

```
      if(trust_store) {
        infof(data, "schannel: reusing certificate store from cache");
      }
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `revocation`

```
      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `revoke_best_effort`

```

      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `right`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `root`

```
      if(data->set.ssl.revoke_best_effort) {
        /* Ignore errors when root certificates are missing the revocation
         * list URL, or when t...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## S

### `SCHANNEL`

```

#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `SECPKG_ATTR_REMOTE_CERT_CONTEXT`

```
    s_pSecFn->QueryContextAttributes(&BACKEND->ctxt->ctxt_handle,
                                     SECPKG_ATTR_REMOTE_CERT_CONTEXT,
              ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `SECURITY_STATUS`

```
  struct ssl_connect_data *connssl = cf->ctx;
  SECURITY_STATUS sspi_status;
  CURLcode result = CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `SEC_E_OK`

```

  if((sspi_status != SEC_E_OK) || !pCertContextServer) {
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `SSPI`

```
#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `STRERROR_LEN`

```
                             (const void **)&cert_context)) {
          char buffer[STRERROR_LEN];
          failf(data,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Salisbury`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <da...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Sanity`

```

          /* Sanity check that the cert_context object is the right type */
          if(CERT_QUERY_CONTENT_CERT != actual_content_type) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Schannel`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Search`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Similar`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Source`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Stenberg`

```
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Strings`

```
/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux m...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Studio`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `salisbury`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>
 * Copyright (C) Mark Salisbury, <mark.salisbury@hp.com>
 * Copyright (C) Daniel Stenberg, <da...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `schannel`

```
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
 */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `schannel_int`

```
#include "schannel.h"
#include "schannel_int.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `schannel_ssl_backend_data`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `sendf`

```
#include "vtls_int.h"
#include "sendf.h"
#include "strerror.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `server`

```

/* Verify the server's hostname */
CURLcode Curl_verify_host(struct Curl_cfilter *cf,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `since`

```
    /* Comparing the cert name and the connection hostname encoded as UTF-8
     * is acceptable since both values are assumed to use ASCII
     * (or...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `single`

```
 * in the host_names is null-terminated and the last string is double
 * null-terminated. If no DNS names are found, a single null-terminated empty
 *...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `size`

```
 */
static const char *c_memmem(const void *haystack, size_t haystacklen,
                            const void *needle, size_t needlelen)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `size_t`

```
 */
static const char *c_memmem(const void *haystack, size_t haystacklen,
                            const void *needle, size_t needlelen)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `sizeof`

```
                ca_file_text,
                Curl_winapi_strerror(GetLastError(), buffer, sizeof(buffer)));
          result = CURLE_SSL_CACERT_BADFI...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `small`

```
   * optimizes for the common case where the CA file will be relatively
   * small ( < 1 MiB ).
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `some`

```
     * is acceptable since both values are assumed to use ASCII
     * (or some equivalent) encoding
     */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `specific`

```
/*
 * Source file for Schannel-specific certificate verification. This code should
 * only be invoked by code in schannel.c.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `specified`

```
      /* CertCreateCertificateChainEngine will check the expected size of the
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified si...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ssl`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ssl_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ssl_config_data`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ssl_connect_data`

```
{
  struct ssl_connect_data *connssl = cf->ctx;
  SECURITY_STATUS sspi_status;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `ssl_primary_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data ...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `sspi_status`

```
  struct ssl_connect_data *connssl = cf->ctx;
  SECURITY_STATUS sspi_status;
  CURLcode result = CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `static`

```

static int is_cr_or_lf(char c)
{
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `store`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `str_limit`

```
  char first;
  const char *str_limit = (const char *)haystack + haystacklen;
  if(!needlelen || needlelen > haystacklen)
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `strerror`

```
#include "sendf.h"
#include "strerror.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `string`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `strlen`

```
{
  const size_t begin_cert_len = strlen(BEGIN_CERT);
  const size_t end_cert_len = strlen(END_CERT);
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `struct`

```

#define BACKEND ((struct schannel_ssl_backend_data *)connssl->backend)

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `structure`

```
      /* CertCreateCertificateChainEngine will check the expected size of the
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified si...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `substring`

```

/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `support`

```
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
#endif
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `supported`

```
     * Create a chain engine that uses the certificates in the CA file as
     * trusted certificates. This is only supported on Windows 7+.
     */
```

[↑ Back to docs](schannel_verify_c_docs.md)


## T

### `TCHAR`

```
  char *ca_file_buffer = NULL;
  TCHAR *ca_file_tstr = NULL;
  size_t ca_file_bufsize = 0;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `TEXT`

```
        CERT_BLOB cert_blob;
        CERT_CONTEXT *cert_context = NULL;
        BOOL add_cert_result = FALSE;
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `TrustStatus`

```
      DWORD dwTrustErrorMask = ~(DWORD)(CERT_TRUST_IS_NOT_TIME_NESTED);
      dwTrustErrorMask &= pSimpleChain->TrustStatus.dwErrorStatus;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `terminate`

```
/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux m...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `terminated`

```
/* Search the substring needle,needlelen into string haystack,haystacklen
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux m...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `terminator`

```
  if(compute_content) {
    /* Last string has double null-terminator. */
    *current_pos = '\0';
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `that`

```

          /* Sanity check that the cert_context object is the right type */
          if(CERT_QUERY_CONTENT_CERT != actual_content_type) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `too`

```
                                    VERSION_LESS_THAN)) {
      failf(data, "schannel: this version of Windows is too old to support "
            "ce...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `total_bytes_read`

```
  size_t ca_file_bufsize = 0;
  DWORD total_bytes_read = 0;

```

[↑ Back to docs](schannel_verify_c_docs.md)

### `trust`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `trust_store`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `trusted`

```
     * Create a chain engine that uses the certificates in the CA file as
     * trusted certificates. This is only supported on Windows 7+.
     */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `try`

```
  /* Iterate over the alternate names and populate host_names. */
  for(i = 0; i < alt_name_info->cAltEntry; i++) {
    const CERT_ALT_NAME_ENTRY *ent...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `type`

```
        BOOL add_cert_result = FALSE;
        DWORD actual_content_type = 0;
        DWORD cert_size = (DWORD)
```

[↑ Back to docs](schannel_verify_c_docs.md)


## U

### `URL`

```

static CURLcode add_certs_data_to_store(HCERTSTORE trust_store,
                                        const char *ca_buffer,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `USE_SCHANNEL`

```

#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `USE_WINDOWS_SSPI`

```
#ifdef USE_SCHANNEL
#ifndef USE_WINDOWS_SSPI
#  error "cannot compile SCHANNEL support without SSPI."
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `UTF`

```

  ca_file_tstr = curlx_convert_UTF8_to_tchar((char *)ca_file);
  if(!ca_file_tstr) {
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `undocumented`

```
  /* CertGetNameString guarantees that the returned name will not contain
   * embedded null bytes. This appears to be undocumented behavior.
   */
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `unexpected`

```
            failf(data,
                  "schannel: unexpected content type '%lu' when extracting "
                  "certificate from CA file '%s'"...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `unreachable`

```
         * list URL, or when the list could not be downloaded because the
         * server is currently unreachable. */
        dwTrustErrorMask &= ~...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## V

### `VERSION_GREATER_THAN_EQUAL`

```
  if(curlx_verify_windows_version(6, 2, 0, PLATFORM_WINNT,
                                  VERSION_GREATER_THAN_EQUAL)) {
    /* CertGetNameString w...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `VERSION_LESS_THAN`

```
    if(curlx_verify_windows_version(6, 1, 0, PLATFORM_WINNT,
                                    VERSION_LESS_THAN)) {
      failf(data, "schannel: th...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Value`

```
                        szOID_SUBJECT_ALT_NAME2,
                        extension->Value.pbData,
                        extension->Value.cbData,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Verify`

```

/* Verify the server's hostname */
CURLcode Curl_verify_host(struct Curl_cfilter *cf,
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Visual`

```
 * Strings do not need to be terminated by a '\0'.
 * Similar of OSX/Linux memmem (not available on Visual Studio).
 * Return position of beginning of...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `When`

```
       * CERT_CHAIN_ENGINE_CONFIG structure and fail if the specified size
       * does not match the expected size. When this occurs, it indicates t...
```

[↑ Back to docs](schannel_verify_c_docs.md)

### `Windows`

```
#ifdef CERT_NAME_SEARCH_ALL_NAMES_FLAG
  /* CERT_NAME_SEARCH_ALL_NAMES_FLAG is available from Windows 8 onwards. */
  if(curlx_verify_windows_version(...
```

[↑ Back to docs](schannel_verify_c_docs.md)


## X

### `X509_ASN_ENCODING`

```
  ret_val =
    CryptDecodeObjectEx(X509_ASN_ENCODING | PKCS_7_ASN_ENCODING,
                        szOID_SUBJECT_ALT_NAME2,
```

[↑ Back to docs](schannel_verify_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_verify_c_docs.md)


## _

### `_tcslen`

```
        cert_hostname_len =
          _tcslen(&cert_hostname_buff[cert_hostname_buff_index]);

```

[↑ Back to docs](schannel_verify_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
