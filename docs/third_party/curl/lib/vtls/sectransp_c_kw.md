# Keywords Index: sectransp.c

**Source:** `third_party/curl/lib/vtls/sectransp.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```
      }
      err = SSLSetALPNProtocols(backend->ssl_ctx, alpnArr);
      if(err != noErr)
```

[↑ Back to docs](sectransp_c_docs.md)

### `ALPN_H2`

```
        if(chosenProtocol &&
           !CFStringCompare(chosenProtocol, CFSTR(ALPN_H2), 0)) {
          cf->conn->alpn = CURL_HTTP_VERSION_2;
```

[↑ Back to docs](sectransp_c_docs.md)

### `ALPN_HTTP_1_1`

```
        if(chosenProtocol &&
           !CFStringCompare(chosenProtocol, CFSTR(ALPN_HTTP_1_1), 0)) {
          cf->conn->alpn = CURL_HTTP_VERSION_1_1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sectransp_c_docs.md)

### `API`

```
#define CURL_BUILD_MAC 1
/* This is the maximum API level we are allowed to use when building: */
#define CURL_BUILD_MAC_10_5 MAC_OS_X_VERSION_MAX_ALL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `APIs`

```
#ifdef SECTRANSP_PINNEDPUBKEY
/* both new and old APIs return rsa keys missing the spki header (not DER) */
static const unsigned char rsa4096SpkiHead...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Access`

```
      /* Problem with access */
      case errSSLPeerAccessDenied:
        failf(data, "Access was denied");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Alias`

```
#if CURL_BUILD_MAC_10_9
      /* Alias for errSSLLast, end of error range */
      case errSSLUnexpectedRecord:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Also`

```
   * Both hostname check and SNI require SSLSetPeerDomainName().
   * Also: the verifyhost setting influences SNI usage */
  if(conn_config->verifyhos...
```

[↑ Back to docs](sectransp_c_docs.md)

### `App`

```

/* Apple provides a myriad of ways of getting information about a certificate
   into a string. Some are not available under iOS or newer cats. Here'...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Apple`

```

/* Apple provides a myriad of ways of getting information about a certificate
   into a string. Some are not available under iOS or newer cats. Here'...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Assume`

```

    /* User wants to authenticate with a client cert. Look for it. Assume that
       the user wants to use an identity loaded from the Keychain. If ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `abort`

```
      case errSSLClosedAbort:
        failf(data, "Server aborted the SSL handshake");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `aborted`

```
      case errSSLClosedAbort:
        failf(data, "Server aborted the SSL handshake");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `about`

```

/* Apple provides a myriad of ways of getting information about a certificate
   into a string. Some are not available under iOS or newer cats. Here'...
```

[↑ Back to docs](sectransp_c_docs.md)

### `above`

```
#include <Security/Security.h>
/* For some reason, when building for iOS, the omnibus header above does
 * not include SecureTransport.h as of iOS SDK...
```

[↑ Back to docs](sectransp_c_docs.md)

### `access`

```

      /* Problem with access */
      case errSSLPeerAccessDenied:
```

[↑ Back to docs](sectransp_c_docs.md)

### `actually`

```
     fourth argument (processed) is currently documented in Apple's
     documentation as: "On return, the length, in bytes, of the data actually
    ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `add`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Waddress"
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `add_cert_to_certinfo`

```
static CURLcode
add_cert_to_certinfo(struct Curl_easy *data,
                     SecCertificateRef server_cert,
```

[↑ Back to docs](sectransp_c_docs.md)

### `added`

```
  /* macOS 10.5-10.7 supported TLS 1.0 only.
     macOS 10.8 and later, and iOS 5 and later, added TLS 1.1 and 1.2.
     macOS 10.13 and later, and iO...
```

[↑ Back to docs](sectransp_c_docs.md)

### `address`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Waddress"
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `adjust_pollset`

```
  sectransp_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,            /* adjust_pollset */
  sectransp_get_internals, ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `affected`

```
       Work around the problem here by disabling those ciphers if we are
       running in an affected version of OS X. */
    if(maj == 12 && min <= ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `after`

```

  /* Find separator after the end of the certificate. */
  cert_end = strstr(cert_start, "-----");
```

[↑ Back to docs](sectransp_c_docs.md)

### `again`

```
   In general, you want to build this using the most recent OS SDK, since some
   features require curl to be built against the latest SDK. TLS 1.1 an...
```

[↑ Back to docs](sectransp_c_docs.md)

### `against`

```
   In general, you want to build this using the most recent OS SDK, since some
   features require curl to be built against the latest SDK. TLS 1.1 an...
```

[↑ Back to docs](sectransp_c_docs.md)

### `alert`

```
  else if(nread == 0) {
    /* We got the close notify alert and are done. */
    CURL_TRC_CF(data, cf, "shutdown done");
```

[↑ Back to docs](sectransp_c_docs.md)

### `algorithms`

```
         * ecDSA secp384r1 header already included too
         * we assume rest of algorithms do same, so do nothing
         */
```

[↑ Back to docs](sectransp_c_docs.md)

### `all`

```
/*
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these funct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `allocate`

```
    else {
      failf(data, "SSL: could not allocate %zu bytes of memory", cbuf_size);
      result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](sectransp_c_docs.md)

### `allocated`

```

/* allocated memory must be freed */
static SSLCipherSuite * sectransp_get_supported_ciphers(SSLContextRef ssl_ctx,
```

[↑ Back to docs](sectransp_c_docs.md)

### `allow`

```
#define CURL_BUILD_MAC 1
/* This is the maximum API level we are allowed to use when building: */
#define CURL_BUILD_MAC_10_5 MAC_OS_X_VERSION_MAX_ALL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `allowed`

```
#define CURL_BUILD_MAC 1
/* This is the maximum API level we are allowed to use when building: */
#define CURL_BUILD_MAC_10_5 MAC_OS_X_VERSION_MAX_ALL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `alpn`

```
    defined(HAVE_BUILTIN_AVAILABLE)
  if(connssl->alpn) {
    if(__builtin_available(macOS 10.13.4, iOS 11, tvOS 11, *)) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `alpn_proto_buf`

```
    if(__builtin_available(macOS 10.13.4, iOS 11, tvOS 11, *)) {
      struct alpn_proto_buf proto;
      size_t i;
```

[↑ Back to docs](sectransp_c_docs.md)

### `already`

```

  /* If the subject is already available as UTF-8 encoded (ie 'direct') then
     use that, else convert it. */
```

[↑ Back to docs](sectransp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `always`

```

  /* On macOS SecPKCS12Import will always add the client certificate to
   * the Keychain.
```

[↑ Back to docs](sectransp_c_docs.md)

### `amount`

```
     Now, one could interpret that as "written to the socket," but actually,
     it returns the amount of data that was written to a buffer internal ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `anchors`

```

  CURL_TRC_CF(data, cf, "setting %d trust anchors", n);
  ret = SecTrustSetAnchorCertificates(trust, array);
```

[↑ Back to docs](sectransp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sectransp_c_docs.md)

### `any`

```
/* The Security framework has changed greatly between iOS and different macOS
   versions, and we will try to support as many of them as we can (back ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `anything`

```
    char cipher_str[64];
    /* we have been connected fine, we are not waiting for anything else. */
    connssl->connecting_state = ssl_connect_3;
```

[↑ Back to docs](sectransp_c_docs.md)

### `anyway`

```
   * fail to connect if the verification fails, or if it should continue
   * anyway. In the latter case the result of the verification is checked wit...
```

[↑ Back to docs](sectransp_c_docs.md)

### `appeared`

```
  /* We can import P12 files on iOS or OS X 10.7 or later: */
  /* These constants are documented as having first appeared in 10.6 but they
     raise...
```

[↑ Back to docs](sectransp_c_docs.md)

### `append_cert`

```

static CURLcode append_cert_to_array(struct Curl_easy *data,
                                     const unsigned char *buf, size_t buflen,
```

[↑ Back to docs](sectransp_c_docs.md)

### `append_cert_to_array`

```

static CURLcode append_cert_to_array(struct Curl_easy *data,
                                     const unsigned char *buf, size_t buflen,
```

[↑ Back to docs](sectransp_c_docs.md)

### `application`

```
     function that does this, but I do not want to have to explain to you why I
     got your application rejected from the App Store due to the use o...
```

[↑ Back to docs](sectransp_c_docs.md)

### `apps`

```
   *
   * As this does not match iOS, and apps may not want to see their client
   * certificate saved in the user's keychain, we use SecItemImport
```

[↑ Back to docs](sectransp_c_docs.md)

### `aprintf`

```
      ssl_sessionid =
        aprintf("%s:%d:%d:%s:%d",
                ssl_cafile ? ssl_cafile : "(blob memory)",
```

[↑ Back to docs](sectransp_c_docs.md)

### `arbitrary`

```

#define MAX_CERTS_SIZE (50*1024*1024) /* arbitrary - to catch mistakes */

```

[↑ Back to docs](sectransp_c_docs.md)

### `arc4random`

```
{
  /* arc4random_buf() is not available on cats older than Lion, so let's
     do this manually for the benefit of the older cats. */
```

[↑ Back to docs](sectransp_c_docs.md)

### `arc4random_buf`

```
{
  /* arc4random_buf() is not available on cats older than Lion, so let's
     do this manually for the benefit of the older cats. */
```

[↑ Back to docs](sectransp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sectransp_c_docs.md)

### `argh`

```
        break;
      case errSSLWouldBlock: /* argh, try again */
        *curlcode = CURLE_AGAIN;
```

[↑ Back to docs](sectransp_c_docs.md)

### `argument`

```
  /* The SSLWrite() function works a little differently than expected. The
     fourth argument (processed) is currently documented in Apple's
     do...
```

[↑ Back to docs](sectransp_c_docs.md)

### `around`

```
       ciphers (cipher suite 0xC001 through 0xC032) simply do not work.
       Work around the problem here by disabling those ciphers if we are
     ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `array`

```
     got your application rejected from the App Store due to the use of a
     private API, so the best we can do is free up our own char array that w...
```

[↑ Back to docs](sectransp_c_docs.md)

### `assert`

```
  (void)sha256len;
  assert(sha256len >= CURL_SHA256_DIGEST_LENGTH);
  (void)CC_SHA256(tmp, (CC_LONG)tmplen, sha256sum);
```

[↑ Back to docs](sectransp_c_docs.md)

### `associate_connection`

```
  sectransp_sha256sum,                /* sha256sum */
  NULL,                               /* associate_connection */
  NULL,                        ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `assume`

```
     * Check if the certificate is in PEM format, and convert it to DER. If
     * this fails, we assume the certificate is in DER format.
     */
```

[↑ Back to docs](sectransp_c_docs.md)

### `assuming`

```
      if(!ssl_config->cert_type)
        infof(data, "SSL: Certificate type not set, assuming "
              "PKCS#12 format.");
```

[↑ Back to docs](sectransp_c_docs.md)

### `atoi`

```
  os_version_minor = strtok_r(NULL, ".", &tok_buf);
  *major = atoi(os_version_major);
  *minor = atoi(os_version_minor);
```

[↑ Back to docs](sectransp_c_docs.md)

### `attach`

```
      case errSSLModuleAttach:
        failf(data, "Module attach failure");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `attempt`

```
      case errSSLSessionNotFound:
        failf(data, "An attempt to restore an unknown session failed");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `attr`

```
  OSStatus status = errSecItemNotFound;
  SecKeychainAttributeList attr_list;
  SecKeychainAttribute attr;
```

[↑ Back to docs](sectransp_c_docs.md)

### `attr_list`

```
  OSStatus status = errSecItemNotFound;
  SecKeychainAttributeList attr_list;
  SecKeychainAttribute attr;
```

[↑ Back to docs](sectransp_c_docs.md)

### `attribute`

```

  /* Set up the attribute list: */
  attr_list.count = 1L;
```

[↑ Back to docs](sectransp_c_docs.md)

### `authenticate`

```

    /* User wants to authenticate with a client cert. Look for it. Assume that
       the user wants to use an identity loaded from the Keychain. If ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `authentication`

```
      case errSSLPeerBadRecordMac:
        failf(data, "A record with a bad message authentication code (MAC) "
                    "was encountered")...
```

[↑ Back to docs](sectransp_c_docs.md)

### `authority`

```
              "the certificate being signed by an unknown certificate "
              "authority");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `avoid`

```
   * certificate saved in the user's keychain, we use SecItemImport
   * with a NULL keychain to avoid importing it.
   *
```

[↑ Back to docs](sectransp_c_docs.md)


## B

### `BIT`

```
  size_t ssl_write_buffered_length;
  BIT(sent_shutdown);
};
```

[↑ Back to docs](sectransp_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
        Curl_multiuse_state(data, cf->conn->alpn == CURL_HTTP_VERSION_2 ?
                            BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);

```

[↑ Back to docs](sectransp_c_docs.md)

### `BUNDLE_NO_MULTIUSE`

```
        Curl_multiuse_state(data, cf->conn->alpn == CURL_HTTP_VERSION_2 ?
                            BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);

```

[↑ Back to docs](sectransp_c_docs.md)

### `Because`

```

    /* Because kSecAttrLabel matching does not work with kSecClassIdentity,
     * we need to find the correct identity ourselves */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Both`

```
  /* Configure hostname check. SNI is used if available.
   * Both hostname check and SNI require SSLSetPeerDomainName().
   * Also: the verifyhost se...
```

[↑ Back to docs](sectransp_c_docs.md)

### `b64`

```
  size_t len;
  char *b64;

```

[↑ Back to docs](sectransp_c_docs.md)

### `back`

```
/* The Security framework has changed greatly between iOS and different macOS
   versions, and we will try to support as many of them as we can (back ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `backend`

```
#if MAC_OS_X_VERSION_MAX_ALLOWED < 1050
#error "The Secure Transport backend requires Leopard or later."
#endif /* MAC_OS_X_VERSION_MAX_ALLOWED < 1050...
```

[↑ Back to docs](sectransp_c_docs.md)

### `backward`

```
#define CURL_BUILD_MAC_10_15 MAC_OS_X_VERSION_MAX_ALLOWED >= 101500
/* These macros mean "the following code is present to allow runtime backward
   c...
```

[↑ Back to docs](sectransp_c_docs.md)

### `bad`

```
      case errSSLBadCipherSuite:
        failf(data, "A bad SSL cipher suite was encountered");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `balancing`

```
 * of the former.
 * This list is based on TLS recommendations by Mozilla, balancing between
 * security and wide compatibility: "Most ciphers that ar...
```

[↑ Back to docs](sectransp_c_docs.md)

### `base64`

```
#include "urldata.h" /* for the Curl_easy definition */
#include "curl_base64.h"
#include "strtok.h"
```

[↑ Back to docs](sectransp_c_docs.md)

### `based`

```
 * of the former.
 * This list is based on TLS recommendations by Mozilla, balancing between
 * security and wide compatibility: "Most ciphers that ar...
```

[↑ Back to docs](sectransp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sectransp_c_docs.md)

### `because`

```

/* From MacTypes.h (which we cannot include because it is not present in
   iOS: */
```

[↑ Back to docs](sectransp_c_docs.md)


## C

### `CAfile`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ssl_cablob ? NULL : conn_config->CAfile);
  const bool verifypeer = conn_config->verifypee...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CBC`

```
static const uint16_t default_ciphers[] = {
  TLS_RSA_WITH_3DES_EDE_CBC_SHA,                    /* 0x000A */
  TLS_RSA_WITH_AES_128_CBC_SHA,          ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CC_LONG`

```
  assert(sha256len >= CURL_SHA256_DIGEST_LENGTH);
  (void)CC_SHA256(tmp, (CC_LONG)tmplen, sha256sum);
  return CURLE_OK;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CC_SHA256`

```
  assert(sha256len >= CURL_SHA256_DIGEST_LENGTH);
  (void)CC_SHA256(tmp, (CC_LONG)tmplen, sha256sum);
  return CURLE_OK;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayAppendValue`

```
          return CURLE_OUT_OF_MEMORY;
        CFArrayAppendValue(alpnArr, cstr);
        CFRelease(cstr);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayCreate`

```
      CFStringRef cstr;
      CFMutableArrayRef alpnArr = CFArrayCreateMutable(NULL, 0,
                                                       &kCFTyp...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayCreateMutable`

```
      CFStringRef cstr;
      CFMutableArrayRef alpnArr = CFArrayCreateMutable(NULL, 0,
                                                       &kCFTyp...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayGetCount`

```
    if(status == noErr) {
      keys_list_count = CFArrayGetCount(keys_list);
      *out_cert_and_key = NULL;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayGetValueAtIndex`

```
        SecIdentityRef identity =
          (SecIdentityRef) CFArrayGetValueAtIndex(keys_list, i);
        err = SecIdentityCopyCertificate(identity, ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFArrayRef`

```
#if CURL_BUILD_MAC_10_7 || CURL_BUILD_IOS
  CFArrayRef keys_list;
  CFIndex keys_list_count;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDataCreate`

```
  if(blob) {
    pkcs_data = CFDataCreate(kCFAllocatorDefault,
                             (const unsigned char *)blob->data,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDataGetBytePtr`

```
    pubkeylen = (size_t)CFDataGetLength(publicKeyBits);
    pubkey = (unsigned char *)CFDataGetBytePtr(publicKeyBits);

```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDataGetLength`

```

    pubkeylen = (size_t)CFDataGetLength(publicKeyBits);
    pubkey = (unsigned char *)CFDataGetBytePtr(publicKeyBits);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDataRef`

```
    cPassword, kCFStringEncodingUTF8) : NULL;
  CFDataRef pkcs_data = NULL;

```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDictionaryCreate`

```
    keys[4] = kSecAttrLabel;
    query_dict = CFDictionaryCreate(NULL, (const void **)keys,
                                    (const void **)values,...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDictionaryGetTypeID`

```

        if(itemID == CFDictionaryGetTypeID()) {
          CFTypeRef identity = (CFTypeRef) CFDictionaryGetValue(
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDictionaryGetValue`

```
        if(itemID == CFDictionaryGetTypeID()) {
          CFTypeRef identity = (CFTypeRef) CFDictionaryGetValue(
                                     ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFDictionaryRef`

```
    CFTypeRef values[5];
    CFDictionaryRef query_dict;
    CFStringRef label_cf = CFStringCreateWithCString(NULL, label,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFGetTypeID`

```
        CFTypeRef item = (CFTypeRef) CFArrayGetValueAtIndex(items, i);
        CFTypeID  itemID = CFGetTypeID(item);

```

[↑ Back to docs](sectransp_c_docs.md)

### `CFIndex`

```
    if(cbuf) {
      if(!CFStringGetCString(c, cbuf, (CFIndex)cbuf_size,
                             kCFStringEncodingUTF8)) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFMutableArrayRef`

```
      CFStringRef cstr;
      CFMutableArrayRef alpnArr = CFArrayCreateMutable(NULL, 0,
                                                       &kCFTyp...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFRelease`

```
    free(cbuf);
  CFRelease(c);
  return result;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFRetain`

```
            CFRelease(common_name);
            CFRetain(identity);
            *out_cert_and_key = identity;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFSTR`

```
{
  CFStringRef server_cert_summary = CFSTR("(null)");

```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringCompare`

```
          if(copy_status == noErr &&
            CFStringCompare(common_name, label_cf, 0) == kCFCompareEqualTo) {
            CFRelease(cert);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringCreateWithCString`

```
    CFDictionaryRef query_dict;
    CFStringRef label_cf = CFStringCreateWithCString(NULL, label,
      kCFStringEncodingUTF8);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringGetCString`

```
     use that, else convert it. */
  direct = CFStringGetCStringPtr(c, kCFStringEncodingUTF8);
  if(direct) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringGetCStringPtr`

```
     use that, else convert it. */
  direct = CFStringGetCStringPtr(c, kCFStringEncodingUTF8);
  if(direct) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringGetLength`

```
  else {
    size_t cbuf_size = ((size_t)CFStringGetLength(c) * 4) + 1;
    cbuf = calloc(1, cbuf_size);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFStringRef`

```
   to work in all cats starting with Leopard. */
CF_INLINE CFStringRef getsubject(SecCertificateRef cert)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFTypeID`

```
        CFTypeRef item = (CFTypeRef) CFArrayGetValueAtIndex(items, i);
        CFTypeID  itemID = CFGetTypeID(item);

```

[↑ Back to docs](sectransp_c_docs.md)

### `CFTypeRef`

```
  if(&SecItemCopyMatching && kSecClassIdentity) {
    CFTypeRef keys[5];
    CFTypeRef values[5];
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFURLCreateDataAndPropertiesFromResource`

```
    resource_imported =
      CFURLCreateDataAndPropertiesFromResource(NULL,
                                               pkcs_url, &pkcs_data,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFURLCreateFromFileSystemRepresentation`

```
    pkcs_url =
      CFURLCreateFromFileSystemRepresentation(NULL,
                                              (const UInt8 *)cPath,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CFURLRef`

```
  OSStatus status = errSecItemNotFound;
  CFURLRef pkcs_url = NULL;
  CFStringRef password = cPassword ? CFStringCreateWithCString(NULL,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CF_DATA_CURRENT`

```
    (struct st_ssl_backend_data *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nread;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CF_INLINE`

```
#if CURL_BUILD_MAC
CF_INLINE void GetDarwinVersionNumber(int *major, int *minor)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sectransp_c_docs.md)

### `CTL_KERN`

```
  /* Get the Darwin kernel version from the kernel using sysctl(): */
  mib[0] = CTL_KERN;
  mib[1] = KERN_OSRELEASE;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_AGAIN`

```
      case CURLE_OK:
      case CURLE_AGAIN:
        rtn = errSSLWouldBlock;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
      failf(data, "SSL versions not supported");
      return CURLE_NOT_BUILT_IN;
    default:
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_OK`

```
    switch(result) {
      case CURLE_OK:
      case CURLE_AGAIN:
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      failf(data, "SSL: out of memory");
      result = CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
    failf(data, "SSL: invalid CA certificate subject");
    return CURLE_PEER_FAILED_VERIFICATION;
  }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_RECV_ERROR`

```
        failf(data, "SSLRead() return error %d", err);
        *curlcode = CURLE_RECV_ERROR;
        return -1L;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SEND_ERROR`

```
        CURL_TRC_CF(data, cf, "shutdown, error: %d", (int)err);
        result = CURLE_SEND_ERROR;
        goto out;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
            ssl_cafile ? ssl_cafile : "(blob memory)");
      return CURLE_SSL_CACERT_BADFILE;
    }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
              "loading identities that are in PKCS#12 format.");
        return CURLE_SSL_CERTPROBLEM;
      }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_CIPHER`

```
{
  CURLcode ret = CURLE_SSL_CIPHER;
  size_t count = 0, i, j;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_CLIENTCERT`

```
              "handshake");
        return CURLE_SSL_CLIENTCERT;
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
  }
  return CURLE_SSL_CONNECT_ERROR;
}
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;

```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLINFO`

```
static void *sectransp_get_internals(struct ssl_connect_data *connssl,
                                     CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ssl_cablob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ssl_cablob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLOPT_PINNEDPUBLICKEY`

```
#if defined(SECTRANSP_PINNEDPUBKEY_V1) || defined(SECTRANSP_PINNEDPUBKEY_V2)
/* this backend supports CURLOPT_PINNEDPUBLICKEY */
#define SECTRANSP_PIN...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLOPT_SSLKEY`

```
  if(ssl_config->key) {
    infof(data, "WARNING: SSL: CURLOPT_SSLKEY is ignored by Secure "
          "Transport. The private key must be in the Keyc...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLOPT_SSLVERSION`

```
    if(result) {
      failf(data, "unsupported min version passed via CURLOPT_SSLVERSION");
      return result;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLSSLBACKEND_SECURETRANSPORT`

```
const struct Curl_ssl Curl_ssl_sectransp = {
  { CURLSSLBACKEND_SECURETRANSPORT, "secure-transport" }, /* info */

```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_IOS`

```

#define CURL_BUILD_IOS 0
#define CURL_BUILD_IOS_7 0
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_IOS_11`

```
#define CURL_BUILD_IOS_9 0
#define CURL_BUILD_IOS_11 0
#define CURL_BUILD_IOS_13 0
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_IOS_13`

```
#define CURL_BUILD_IOS_11 0
#define CURL_BUILD_IOS_13 0
#define CURL_BUILD_MAC 1
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_IOS_7`

```
#define CURL_BUILD_IOS 0
#define CURL_BUILD_IOS_7 0
#define CURL_BUILD_IOS_9 0
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_IOS_9`

```
#define CURL_BUILD_IOS_7 0
#define CURL_BUILD_IOS_9 0
#define CURL_BUILD_IOS_11 0
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC`

```
#define CURL_BUILD_IOS_13 0
#define CURL_BUILD_MAC 1
/* This is the maximum API level we are allowed to use when building: */
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_11`

```
#define CURL_BUILD_MAC_10_9 MAC_OS_X_VERSION_MAX_ALLOWED >= 1090
#define CURL_BUILD_MAC_10_11 MAC_OS_X_VERSION_MAX_ALLOWED >= 101100
#define CURL_BUIL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_13`

```
#define CURL_BUILD_MAC_10_11 MAC_OS_X_VERSION_MAX_ALLOWED >= 101100
#define CURL_BUILD_MAC_10_13 MAC_OS_X_VERSION_MAX_ALLOWED >= 101300
#define CURL_B...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_15`

```
#define CURL_BUILD_MAC_10_13 MAC_OS_X_VERSION_MAX_ALLOWED >= 101300
#define CURL_BUILD_MAC_10_15 MAC_OS_X_VERSION_MAX_ALLOWED >= 101500
/* These macro...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_5`

```
/* This is the maximum API level we are allowed to use when building: */
#define CURL_BUILD_MAC_10_5 MAC_OS_X_VERSION_MAX_ALLOWED >= 1050
#define CURL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_6`

```
#define CURL_BUILD_MAC_10_5 MAC_OS_X_VERSION_MAX_ALLOWED >= 1050
#define CURL_BUILD_MAC_10_6 MAC_OS_X_VERSION_MAX_ALLOWED >= 1060
#define CURL_BUILD_M...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_7`

```
#define CURL_BUILD_MAC_10_6 MAC_OS_X_VERSION_MAX_ALLOWED >= 1060
#define CURL_BUILD_MAC_10_7 MAC_OS_X_VERSION_MAX_ALLOWED >= 1070
#define CURL_BUILD_M...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_8`

```
#define CURL_BUILD_MAC_10_7 MAC_OS_X_VERSION_MAX_ALLOWED >= 1070
#define CURL_BUILD_MAC_10_8 MAC_OS_X_VERSION_MAX_ALLOWED >= 1080
#define CURL_BUILD_M...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_BUILD_MAC_10_9`

```
#define CURL_BUILD_MAC_10_8 MAC_OS_X_VERSION_MAX_ALLOWED >= 1080
#define CURL_BUILD_MAC_10_9 MAC_OS_X_VERSION_MAX_ALLOWED >= 1090
#define CURL_BUILD_M...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  if(data->set.verbose) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
           !CFStringCompare(chosenProtocol, CFSTR(ALPN_HTTP_1_1), 0)) {
          cf->conn->alpn = CURL_HTTP_VERSION_1_1;
        }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
           !CFStringCompare(chosenProtocol, CFSTR(ALPN_H2), 0)) {
          cf->conn->alpn = CURL_HTTP_VERSION_2;
        }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SHA256_DIGEST_LENGTH`

```
  (void)sha256len;
  assert(sha256len >= CURL_SHA256_DIGEST_LENGTH);
  (void)CC_SHA256(tmp, (CC_LONG)tmplen, sha256sum);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t re...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
  switch(ssl_version) {
    case CURL_SSLVERSION_DEFAULT:
    case CURL_SSLVERSION_TLSv1:
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
    case CURL_SSLVERSION_MAX_NONE:
    case CURL_SSLVERSION_MAX_DEFAULT:
      ssl_version_max = max_supported_version_by_os;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
  switch(ssl_version_max) {
    case CURL_SSLVERSION_MAX_NONE:
    case CURL_SSLVERSION_MAX_DEFAULT:
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
  else {
    max_supported_version_by_os = CURL_SSLVERSION_MAX_TLSv1_2;
  }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
  if(__builtin_available(macOS 10.13, iOS 11.0, *)) {
    max_supported_version_by_os = CURL_SSLVERSION_MAX_TLSv1_3;
  }
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
    case CURL_SSLVERSION_SSLv3:
    case CURL_SSLVERSION_SSLv2:
      failf(data, "SSL versions not supported");
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
      break;
    case CURL_SSLVERSION_SSLv3:
    case CURL_SSLVERSION_SSLv2:
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  switch(ssl_version) {
    case CURL_SSLVERSION_TLSv1_0:
      *darwinver = kTLSProtocol1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
  switch(ssl_version) {
    case CURL_SSLVERSION_TLSv1_0:
      *darwinver = kTLSProtocol1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
      return CURLE_OK;
    case CURL_SSLVERSION_TLSv1_1:
      *darwinver = kTLSProtocol11;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
      return CURLE_OK;
    case CURL_SSLVERSION_TLSv1_2:
      *darwinver = kTLSProtocol12;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
      return CURLE_OK;
    case CURL_SSLVERSION_TLSv1_3:
      /* TLS 1.3 support first appeared in iOS 11 and macOS 10.13 */
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```
check_handshake:
  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  err = SSLHandshake(backend->ssl_ctx);
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
        connssl->io_need = backend->ssl_direction ?
            CURL_SSL_IO_NEED_SEND : CURL_SSL_IO_NEED_RECV;
        return CURLE_OK;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
        connssl->io_need = backend->ssl_direction ?
            CURL_SSL_IO_NEED_SEND : CURL_SSL_IO_NEED_RECV;
        return CURLE_OK;
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SSL_PEER_DNS`

```

    if(connssl->peer.type != CURL_SSL_PEER_DNS) {
      infof(data, "WARNING: using IP address, SNI is being disabled by "
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SUPPORT_MAC_10_5`

```
   "-mmacosx-version-min.") */
#define CURL_SUPPORT_MAC_10_5 MAC_OS_X_VERSION_MIN_REQUIRED <= 1050
#define CURL_SUPPORT_MAC_10_6 MAC_OS_X_VERSION_MIN_...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SUPPORT_MAC_10_6`

```
#define CURL_SUPPORT_MAC_10_5 MAC_OS_X_VERSION_MIN_REQUIRED <= 1050
#define CURL_SUPPORT_MAC_10_6 MAC_OS_X_VERSION_MIN_REQUIRED <= 1060
#define CURL_S...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SUPPORT_MAC_10_7`

```
#define CURL_SUPPORT_MAC_10_6 MAC_OS_X_VERSION_MIN_REQUIRED <= 1060
#define CURL_SUPPORT_MAC_10_7 MAC_OS_X_VERSION_MIN_REQUIRED <= 1070
#define CURL_S...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SUPPORT_MAC_10_8`

```
#define CURL_SUPPORT_MAC_10_7 MAC_OS_X_VERSION_MIN_REQUIRED <= 1070
#define CURL_SUPPORT_MAC_10_8 MAC_OS_X_VERSION_MIN_REQUIRED <= 1080
#define CURL_S...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_SUPPORT_MAC_10_9`

```
#define CURL_SUPPORT_MAC_10_8 MAC_OS_X_VERSION_MIN_REQUIRED <= 1080
#define CURL_SUPPORT_MAC_10_9 MAC_OS_X_VERSION_MIN_REQUIRED <= 1090

```

[↑ Back to docs](sectransp_c_docs.md)

### `CURL_TRC_CF`

```
  nread = Curl_conn_cf_recv(cf->next, data, buf, *dataLength, &result);
  CURL_TRC_CF(data, cf, "bio_read(len=%zu) -> %zd, result=%d",
              *...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CURLcode`

```
  ssize_t nread;
  CURLcode result;
  OSStatus rtn = noErr;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Capitan`

```
  Darwin 14.x.x is Yosemite (10.10)
  Darwin 15.x.x is El Capitan (10.11)
  */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Certbuf`

```
  /*
   * Certbuf now contains the contents of the certificate file, which can be
   * - a single DER certificate,
```

[↑ Back to docs](sectransp_c_docs.md)

### `Certificate`

```
   to work in all cats starting with Leopard. */
CF_INLINE CFStringRef getsubject(SecCertificateRef cert)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `Check`

```

    /* Check if cipher is supported */
    if(id) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Client`

```
      CFRelease(backend->ssl_ctx);
    backend->ssl_ctx = SSLCreateContext(NULL, kSSLClientSide, kSSLStreamType);
    if(!backend->ssl_ctx) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Codes`

```
      default:
        /* May also return codes listed in Security Framework Result Codes */
        failf(data, "Unknown SSL protocol error in connec...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CommonCrypto`

```
#include <CoreFoundation/CoreFoundation.h>
#include <CommonCrypto/CommonDigest.h>

```

[↑ Back to docs](sectransp_c_docs.md)

### `CommonDigest`

```
#include <CoreFoundation/CoreFoundation.h>
#include <CommonCrypto/CommonDigest.h>

```

[↑ Back to docs](sectransp_c_docs.md)

### `Configure`

```

  /* Configure hostname check. SNI is used if available.
   * Both hostname check and SNI require SSLSetPeerDomainName().
```

[↑ Back to docs](sectransp_c_docs.md)

### `CopyCertSubject`

```

static CURLcode CopyCertSubject(struct Curl_easy *data,
                                SecCertificateRef cert, char **certp)
```

[↑ Back to docs](sectransp_c_docs.md)

### `CopyIdentityFromPKCS12File`

```

static OSStatus CopyIdentityFromPKCS12File(const char *cPath,
                                           const struct curl_blob *blob,
```

[↑ Back to docs](sectransp_c_docs.md)

### `CopyIdentityWithLabel`

```
   deprecation warnings, so let's not compile this unless it is necessary: */
static OSStatus CopyIdentityWithLabelOldSchool(char *label,
            ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `CopyIdentityWithLabelOldSchool`

```
   deprecation warnings, so let's not compile this unless it is necessary: */
static OSStatus CopyIdentityWithLabelOldSchool(char *label,
            ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Nick Zitzmann, <nickzman@gmail.com>.
```

[↑ Back to docs](sectransp_c_docs.md)

### `CoreFoundation`

```
#include <Security/SecureTransport.h>
#include <CoreFoundation/CoreFoundation.h>
#include <CommonCrypto/CommonDigest.h>
```

[↑ Back to docs](sectransp_c_docs.md)

### `Could`

```
      case -26275: /* errSecDecode */ case -25257: /* errSecUnknownFormat */
        failf(data, "SSL: Couldn't make sense of the data in the "
      ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Couldn`

```
      case -26275: /* errSecDecode */ case -25257: /* errSecUnknownFormat */
        failf(data, "SSL: Couldn't make sense of the data in the "
      ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Create`

```

/* Create the list of default ciphers to use by making an intersection of the
 * ciphers supported by Secure Transport and the list below, using the ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_alpn_to_proto_str`

```
      CFRelease(alpnArr);
      Curl_alpn_to_proto_str(&proto, connssl->alpn);
      infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_base64_decode`

```

  err = Curl_base64_decode((const char *)b64, out, outlen);
  free(b64);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_cfilter`

```
{
  struct Curl_cfilter *cf = (struct Curl_cfilter *)connection;
  struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_cipher_suite_get_str`

```
  else
    return Curl_cipher_suite_get_str(id, buf, buf_size, prefer_rfc);
  return 0;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_cipher_suite_walk_str`

```
{
  uint16_t id = Curl_cipher_suite_walk_str(str, end);
  size_t len = *end - *str;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  int what;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_conn_cf_recv`

```
  DEBUGASSERT(data);
  nread = Curl_conn_cf_recv(cf->next, data, buf, *dataLength, &result);
  CURL_TRC_CF(data, cf, "bio_read(len=%zu) -> %zd, result...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_conn_cf_send`

```
  DEBUGASSERT(data);
  nwritten = Curl_conn_cf_send(cf->next, data, buf, *dataLength, &result);
  CURL_TRC_CF(data, cf, "bio_send(len=%zu) -> %zd, res...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_dyn_addn`

```
    }
    if(Curl_dyn_addn(&certs, buf, n)) {
      close(fd);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_dyn_free`

```
      close(fd);
      Curl_dyn_free(&certs);
      return -1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&certs, MAX_CERTS_SIZE);

```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_dyn_len`

```
  *out = Curl_dyn_uptr(&certs);
  *outlen = Curl_dyn_len(&certs);

```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_dyn_uptr`

```

  *out = Curl_dyn_uptr(&certs);
  *outlen = Curl_dyn_len(&certs);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_easy`

```

#include "urldata.h" /* for the Curl_easy definition */
#include "curl_base64.h"
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_extract_certinfo`

```
  end = beg + CFDataGetLength(cert_data);
  result = Curl_extract_certinfo(data, idx, beg, end);
  CFRelease(cert_data);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_multiuse_state`

```

        Curl_multiuse_state(data, cf->conn->alpn == CURL_HTTP_VERSION_2 ?
                            BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_cert_status_request`

```
  sectransp_random,                   /* random */
  Curl_none_cert_status_request,      /* cert_status_request */
  sectransp_connect,               ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_check_cxn`

```
  sectransp_version,                  /* version */
  Curl_none_check_cxn,                /* check_cxn */
  sectransp_shutdown,                 /* shu...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_cleanup`

```
  Curl_none_init,                     /* init */
  Curl_none_cleanup,                  /* cleanup */
  sectransp_version,                  /* version ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_close_all`

```
  sectransp_close,                    /* close_one */
  Curl_none_close_all,                /* close_all */
  Curl_none_set_engine,               /* s...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,       /* set_engine_default */
  Curl_none_engines_list,             /* engines_list */
  sectransp_false_start,      ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_init`

```

  Curl_none_init,                     /* init */
  Curl_none_cleanup,                  /* cleanup */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,                /* close_all */
  Curl_none_set_engine,               /* set_engine */
  Curl_none_set_engine_default,       /* ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,               /* set_engine */
  Curl_none_set_engine_default,       /* set_engine_default */
  Curl_none_engines_list,       ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_pin_peer_pubkey`

```
         */
        result = Curl_pin_peer_pubkey(data, pinnedpubkey, pubkey,
                                    pubkeylen);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_safefree`

```
  *len = 0;
  Curl_safefree(ciphers);
  return NULL;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               nonblocking ? 0 : timeout_ms);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl`

```
    (struct st_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  long ssl_version ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  sectransp_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,            /* adjust_pollset */
  sectransp_get_internals, ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
    (struct st_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  long ssl_version ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
                              (void **)&ssl_sessionid, &ssl...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_init_certinfo`

```
    if(ssl_config->certinfo)
      result = Curl_ssl_init_certinfo(data, (int)count);
    for(i = 0L ; !result && (i < count) ; i++) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_sectransp`

```

const struct Curl_ssl Curl_ssl_sectransp = {
  { CURLSSLBACKEND_SECURETRANSPORT, "secure-transport" }, /* info */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_sessionid_lock`

```

    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
      err = SSLSetPeerID(backend->ssl_ctx, ssl_sessionid, ssl_sessionid_len);
      Curl_ssl_sessionid_unlock(data);
      if(err != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_ssl_set_sessionid`

```

      result = Curl_ssl_set_sessionid(cf, data, &connssl->peer, ssl_sessionid,
                                      ssl_sessionid_len,
```

[↑ Back to docs](sectransp_c_docs.md)

### `Curl_timeleft`

```
    /* Find out how much more time we are allowed */
    const timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](sectransp_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);
  nread = Curl_conn_cf_recv(cf->next, data, buf, *dataLength, &result);
```

[↑ Back to docs](sectransp_c_docs.md)

### `DEFAULT_CIPHERS_LEN`

```

#define DEFAULT_CIPHERS_LEN sizeof(default_ciphers)/sizeof(default_ciphers[0])

```

[↑ Back to docs](sectransp_c_docs.md)

### `DER`

```
#ifdef SECTRANSP_PINNEDPUBKEY
/* both new and old APIs return rsa keys missing the spki header (not DER) */
static const unsigned char rsa4096SpkiHead...
```

[↑ Back to docs](sectransp_c_docs.md)

### `DTLS`

```
      case errSSLUnexpectedRecord:
        failf(data, "Unexpected (skipped) record in DTLS");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Nick Zitzmann, <nickzman@gmail.com>.
```

[↑ Back to docs](sectransp_c_docs.md)

### `Darwin`

```
#if CURL_BUILD_MAC
CF_INLINE void GetDarwinVersionNumber(int *major, int *minor)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `Data`

```
    cPassword, kCFStringEncodingUTF8) : NULL;
  CFDataRef pkcs_data = NULL;

```

[↑ Back to docs](sectransp_c_docs.md)

### `Decode`

```
        break;
      case -26275: /* errSecDecode */ case -25257: /* errSecUnknownFormat */
        failf(data, "SSL: Couldn't make sense of the data ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Decompression`

```
      case errSSLPeerDecompressFail:
        failf(data, "Decompression failed");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Decryption`

```
        break;
      case errSSLDecryptionFail:
      case errSSLPeerDecryptionFail:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Deny`

```
      goto out;
    case kSecTrustResultDeny:
      failf(data, "SSL: peer not verified:  Deny");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Determine`

```
/* This code was borrowed from nss.c, with some modifications:
 * Determine whether the nickname passed in is a filename that needs to
 * be loaded as...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Diffie`

```
      case errSSLWeakPeerEphemeralDHKey:
        failf(data, "Indicates a weak ephemeral Diffie-Hellman key");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)


## E

### `ECC`

```
    GetDarwinVersionNumber(&maj, &min);
    /* There is a known bug in early versions of Mountain Lion where ST's ECC
       ciphers (cipher suite 0xC...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Either`

```
           closure alert notice, read() is returning 0
         Either way, inform the caller that the server disconnected. */
      case errSSLClosed...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Error`

```
    failf(data, "SSL: Unable to set ciphers for SSL/TLS handshake. "
          "Error code: %d", (int)result);
    return CURLE_SSL_CIPHER;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Extract`

```

    /* Extract the SecIdentityRef */
    if(status == errSecSuccess && items && CFArrayGetCount(items)) {
```

[↑ Back to docs](sectransp_c_docs.md)


## F

### `FALSE`

```
  size_t buflen;
  bool free_certbuf = FALSE;

```

[↑ Back to docs](sectransp_c_docs.md)

### `Failed`

```
  if(!ciphers) {
    failf(data, "SSL: Failed to get supported ciphers");
    goto failed;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Fatal`

```
        break;
      case errSSLFatalAlert:
        failf(data, "Fatal SSL engine error encountered during the SSL "
```

[↑ Back to docs](sectransp_c_docs.md)

### `Find`

```

  /* Find separator after the end of the certificate. */
  cert_end = strstr(cert_start, "-----");
```

[↑ Back to docs](sectransp_c_docs.md)

### `For`

```
#include <Security/Security.h>
/* For some reason, when building for iOS, the omnibus header above does
 * not include SecureTransport.h as of iOS SDK...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Framework`

```
      default:
        /* May also return codes listed in Security Framework Result Codes */
        failf(data, "Unknown SSL protocol error in connec...
```

[↑ Back to docs](sectransp_c_docs.md)

### `From`

```

/* From MacTypes.h (which we cannot include because it is not present in
   iOS: */
```

[↑ Back to docs](sectransp_c_docs.md)


## G

### `GCC`

```
#ifdef __GNUC__
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Waddress"
```

[↑ Back to docs](sectransp_c_docs.md)

### `Generic`

```

      /* Generic handshake errors: */
      case errSSLConnectionRefused:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Get`

```
#if CURL_BUILD_MAC
CF_INLINE void GetDarwinVersionNumber(int *major, int *minor)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `GetDarwinVersionNumber`

```
#if CURL_BUILD_MAC
CF_INLINE void GetDarwinVersionNumber(int *major, int *minor)
{
```

[↑ Back to docs](sectransp_c_docs.md)


## H

### `HAVE_BUILTIN_AVAILABLE`

```
#if (CURL_BUILD_MAC_10_13 || CURL_BUILD_IOS_11) && \
    defined(HAVE_BUILTIN_AVAILABLE)
      if(__builtin_available(macOS 10.13, iOS 11.0, *)) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Hellman`

```
      case errSSLWeakPeerEphemeralDHKey:
        failf(data, "Indicates a weak ephemeral Diffie-Hellman key");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Here`

```
/* Apple provides a myriad of ways of getting information about a certificate
   into a string. Some are not available under iOS or newer cats. Here's...
```

[↑ Back to docs](sectransp_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `Incorrect`

```
      case errSecAuthFailed: case -25264: /* errSecPkcs12VerifyFailure */
        failf(data, "SSL: Incorrect password for the certificate \"%s\" "
  ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Indicates`

```
      case errSSLWeakPeerEphemeralDHKey:
        failf(data, "Indicates a weak ephemeral Diffie-Hellman key");
        break;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Informational`

```
      }
      /* Informational message */
      infof(data, "SSL reusing session ID");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Internal`

```
      case paramErr:
      case errSSLInternal:
      case errSSLPeerInternalError:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Intersect`

```

  /* Intersect the ciphers supported by Secure Transport with the default
   * ciphers, using the order of the former. */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Invalid`

```
      /* These are all certificate problems with the server: */
      case errSSLXCertChainInvalid:
        failf(data, "SSL certificate problem: Inva...
```

[↑ Back to docs](sectransp_c_docs.md)


## J

### `Jump`

```

  /* Jump through the separators at the beginning of the certificate. */
  sep_start = strstr(in, "-----");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Just`

```
    err = SSLCopyPeerCertificates(backend->ssl_ctx, &server_certs);
    /* Just in case SSLCopyPeerCertificates() returns null too... */
    if(err ==...
```

[↑ Back to docs](sectransp_c_docs.md)


## K

### `KERN_OSRELEASE`

```
  mib[0] = CTL_KERN;
  mib[1] = KERN_OSRELEASE;
  if(sysctl(mib, 2, NULL, &os_version_len, NULL, 0) == -1)
```

[↑ Back to docs](sectransp_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `Keychain`

```
#if CURL_SUPPORT_MAC_10_6
/* The SecKeychainSearch API was deprecated in Lion, and using it will raise
   deprecation warnings, so let's not compile t...
```

[↑ Back to docs](sectransp_c_docs.md)


## L

### `Leopard`

```
   versions, and we will try to support as many of them as we can (back to
   Leopard and iOS 5) by using macros and weak-linking.

```

[↑ Back to docs](sectransp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `Lion`

```
#if CURL_BUILD_MAC_10_7
  /* Lion & later: Get the long description if we can. */
  if(&SecCertificateCopyLongDescription)
```

[↑ Back to docs](sectransp_c_docs.md)

### `Look`

```

    /* User wants to authenticate with a client cert. Look for it. Assume that
       the user wants to use an identity loaded from the Keychain. If ...
```

[↑ Back to docs](sectransp_c_docs.md)


## M

### `MAC`

```
   requires the macOS 10.13 or iOS 11 SDK or later. */
#if (TARGET_OS_MAC && !(TARGET_OS_EMBEDDED || TARGET_OS_IPHONE))

```

[↑ Back to docs](sectransp_c_docs.md)

### `MAC_OS_X_VERSION_MAX_ALLOWED`

```

#if MAC_OS_X_VERSION_MAX_ALLOWED < 1050
#error "The Secure Transport backend requires Leopard or later."
```

[↑ Back to docs](sectransp_c_docs.md)

### `MAC_OS_X_VERSION_MIN_REQUIRED`

```
   "-mmacosx-version-min.") */
#define CURL_SUPPORT_MAC_10_5 MAC_OS_X_VERSION_MIN_REQUIRED <= 1050
#define CURL_SUPPORT_MAC_10_6 MAC_OS_X_VERSION_MIN_...
```

[↑ Back to docs](sectransp_c_docs.md)

### `MAX_CERTS_SIZE`

```

#define MAX_CERTS_SIZE (50*1024*1024) /* arbitrary - to catch mistakes */

```

[↑ Back to docs](sectransp_c_docs.md)

### `MacOSX`

```

/* version 2 supports MacOSX 10.7+ */
#if (!TARGET_OS_IPHONE && __MAC_OS_X_VERSION_MIN_REQUIRED >= 1070)
```

[↑ Back to docs](sectransp_c_docs.md)

### `MacTypes`

```

/* From MacTypes.h (which we cannot include because it is not present in
   iOS: */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Mavericks`

```
  Darwin 12.x.x is Mountain Lion (10.8)
  Darwin 13.x.x is Mavericks (10.9)
  Darwin 14.x.x is Yosemite (10.10)
```

[↑ Back to docs](sectransp_c_docs.md)

### `May`

```
      default:
        /* May also return codes listed in Security Framework Result Codes */
        failf(data, "Unknown SSL protocol error in connec...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Module`

```
        break;
      case errSSLModuleAttach:
        failf(data, "Module attach failure");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Most`

```
 * This list is based on TLS recommendations by Mozilla, balancing between
 * security and wide compatibility: "Most ciphers that are not clearly brok...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Mountain`

```
    GetDarwinVersionNumber(&maj, &min);
    /* There is a known bug in early versions of Mountain Lion where ST's ECC
       ciphers (cipher suite 0xC...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Mozilla`

```
 * of the former.
 * This list is based on TLS recommendations by Mozilla, balancing between
 * security and wide compatibility: "Most ciphers that ar...
```

[↑ Back to docs](sectransp_c_docs.md)


## N

### `NULL`

```
  mib[1] = KERN_OSRELEASE;
  if(sysctl(mib, 2, NULL, &os_version_len, NULL, 0) == -1)
    return;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Nick`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Nick Zitzmann, <nickzman@gmail.com>.
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `Note`

```
     default.)
  Note:
  Darwin 11.x.x is Lion (10.7)
```

[↑ Back to docs](sectransp_c_docs.md)

### `Now`

```

     Now, one could interpret that as "written to the socket," but actually,
     it returns the amount of data that was written to a buffer internal...
```

[↑ Back to docs](sectransp_c_docs.md)


## O

### `OSStatus`

```

static OSStatus sectransp_bio_cf_in_read(SSLConnectionRef connection,
                                         void *buf,
```

[↑ Back to docs](sectransp_c_docs.md)

### `OUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sectransp_c_docs.md)

### `Only`

```
  }
  ret = SecTrustSetAnchorCertificatesOnly(trust, true);
  if(ret != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)


## P

### `P12`

```

  /* We can import P12 files on iOS or OS X 10.7 or later: */
  /* These constants are documented as having first appeared in 10.6 but they
```

[↑ Back to docs](sectransp_c_docs.md)

### `PEM`

```
 * Determine whether the nickname passed in is a filename that needs to
 * be loaded as a PEM or a nickname.
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `PKCS`

```

static OSStatus CopyIdentityFromPKCS12File(const char *cPath,
                                           const struct curl_blob *blob,
```

[↑ Back to docs](sectransp_c_docs.md)

### `Parse`

```

  /* Parse the version: */
  os_version_major = strtok_r(os_version, ".", &tok_buf);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Peer`

```
  /* Configure hostname check. SNI is used if available.
   * Both hostname check and SNI require SSLSetPeerDomainName().
   * Also: the verifyhost se...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Problem`

```

      /* Problem with encrypt / decrypt */
      case errSSLPeerDecodeError:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Proceed`

```
      goto out;
    case kSecTrustResultProceed:
      CURL_TRC_CF(data, cf, "trust result: Proceed");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](sectransp_c_docs.md)


## R

### `RSA`

```
static const uint16_t default_ciphers[] = {
  TLS_RSA_WITH_3DES_EDE_CBC_SHA,                    /* 0x000A */
  TLS_RSA_WITH_AES_128_CBC_SHA,          ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `RecoverableTrustFailure`

```

    case kSecTrustResultRecoverableTrustFailure:
      failf(data, "SSL: peer not verified:  RecoverableTrustFailure");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Reset`

```

  /* Reset our connect state machine */
  connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Result`

```
  OSStatus ret;
  SecTrustResultType trust_eval;
  CFMutableArrayRef array = NULL;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Run`

```

    /* Run transaction, and return to the caller if it failed or if this
     * connection is done nonblocking and this loop would execute again. Thi...
```

[↑ Back to docs](sectransp_c_docs.md)


## S

### `SDK`

```
/* For some reason, when building for iOS, the omnibus header above does
 * not include SecureTransport.h as of iOS SDK 5.1. */
#include <Security/Sec...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SECTRANSP_PINNEDPUBKEY`

```
    (!TARGET_OS_IPHONE && __MAC_OS_X_VERSION_MIN_REQUIRED  >= 101200))
#define SECTRANSP_PINNEDPUBKEY_V1 1
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `SECTRANSP_PINNEDPUBKEY_V1`

```
    (!TARGET_OS_IPHONE && __MAC_OS_X_VERSION_MIN_REQUIRED  >= 101200))
#define SECTRANSP_PINNEDPUBKEY_V1 1
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `SECTRANSP_PINNEDPUBKEY_V2`

```
#if (!TARGET_OS_IPHONE && __MAC_OS_X_VERSION_MIN_REQUIRED >= 1070)
#define SECTRANSP_PINNEDPUBKEY_V2 1
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `SEC_KEY_IMPORT_EXPORT_PARAMS_VERSION`

```
    memset(&keyParams, 0x00, sizeof(keyParams));
    keyParams.version    = SEC_KEY_IMPORT_EXPORT_PARAMS_VERSION;
    keyParams.passphrase = password;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SNI`

```

  /* Configure hostname check. SNI is used if available.
   * Both hostname check and SNI require SSLSetPeerDomainName().
```

[↑ Back to docs](sectransp_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL`

```
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these function...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL2`

```
    msnprintf(buf, buf_size, "%s", "TLS_EMPTY_RENEGOTIATION_INFO_SCSV");
  /* do we still need to support these SSL2-only ciphers ? */
  else if(id ==...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLCipherSuite`

```
/* allocated memory must be freed */
static SSLCipherSuite * sectransp_get_supported_ciphers(SSLContextRef ssl_ctx,
                                  ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLClose`

```
  else if(nread == 0) {
    rtn = errSSLClosedGraceful;
  }
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLConnectionRef`

```

static OSStatus sectransp_bio_cf_in_read(SSLConnectionRef connection,
                                         void *buf,
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLContextRef`

```
struct st_ssl_backend_data {
  SSLContextRef ssl_ctx;
  bool ssl_direction; /* true if writing, false if reading */
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLCopyALPNProtocols`

```
        CFStringRef chosenProtocol = NULL;
        err = SSLCopyALPNProtocols(backend->ssl_ctx, &alpnArr);

```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLCopyPeerCertificates`

```
#else
  /* SSLCopyPeerCertificates() is deprecated as of Mountain Lion.
     The function SecTrustGetCertificateAtIndex() is officially present
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLCopyPeerTrust`

```

  ret = SSLCopyPeerTrust(ctx, &trust);
  if(!trust) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLCreateContext`

```
#if CURL_BUILD_MAC_10_8 || CURL_BUILD_IOS
  if(&SSLCreateContext) {  /* use the newer API if available */
    if(backend->ssl_ctx)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLDisposeContext`

```
    if(backend->ssl_ctx)
      (void)SSLDisposeContext(backend->ssl_ctx);
    err = SSLNewContext(false, &(backend->ssl_ctx));
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLGetBufferedReadSize`

```
    CURL_TRC_CF((struct Curl_easy *)data, cf, "data_pending");
    err = SSLGetBufferedReadSize(backend->ssl_ctx, &buffer);
    if(err == noErr)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLGetNegotiatedCipher`

```
    /* Informational message */
    (void)SSLGetNegotiatedCipher(backend->ssl_ctx, &cipher);
    (void)SSLGetNegotiatedProtocolVersion(backend->ssl_ct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLGetNegotiatedProtocolVersion`

```
    (void)SSLGetNegotiatedCipher(backend->ssl_ctx, &cipher);
    (void)SSLGetNegotiatedProtocolVersion(backend->ssl_ctx, &protocol);

```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLGetNumberSupportedCiphers`

```

  err = SSLGetNumberSupportedCiphers(ssl_ctx, len);
  if(err != noErr)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLGetSupportedCiphers`

```

  err = SSLGetSupportedCiphers(ssl_ctx, ciphers, len);
  if(err != noErr)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLHandshake`

```
  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  err = SSLHandshake(backend->ssl_ctx);

```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLNewContext`

```
      (void)SSLDisposeContext(backend->ssl_ctx);
    err = SSLNewContext(false, &(backend->ssl_ctx));
    if(err != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLProtocol`

```
#if CURL_BUILD_MAC_10_8 || CURL_BUILD_IOS
static CURLcode sectransp_version_from_curl(SSLProtocol *darwinver,
                                        ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLRead`

```
      /* We would like to read the close notify from the server using
       * secure transport, however SSLRead() no longer works after we
       * s...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```

  SSLSUPP_CAINFO_BLOB |
  SSLSUPP_CERTINFO |
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSUPP_CERTINFO`

```
  SSLSUPP_CAINFO_BLOB |
  SSLSUPP_CERTINFO |
#ifdef SECTRANSP_PINNEDPUBKEY
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
#endif /* SECTRANSP_PINNEDPUBKEY */
  SSLSUPP_HTTPS_PROXY,

```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
#ifdef SECTRANSP_PINNEDPUBKEY
  SSLSUPP_PINNEDPUBKEY |
#endif /* SECTRANSP_PINNEDPUBKEY */
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetALPNProtocols`

```
      }
      err = SSLSetALPNProtocols(backend->ssl_ctx, alpnArr);
      if(err != noErr)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetCertificate`

```
                            &kCFTypeArrayCallBacks);
      err = SSLSetCertificate(backend->ssl_ctx, certs);
      if(certs)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetConnection`

```

  err = SSLSetConnection(backend->ssl_ctx, cf);
  if(err != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetEnableCertVerify`

```
     Mountain Lion.
     So we need to call SSLSetEnableCertVerify() on those older cats in order
     to disable certificate validation if the user t...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetEnabledCiphers`

```

  err = SSLSetEnabledCiphers(ssl_ctx, ciphers, count);
  if(err != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetIOFuncs`

```

  err = SSLSetIOFuncs(backend->ssl_ctx,
                      sectransp_bio_cf_in_read,
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetPeerDomainName`

```
  /* Configure hostname check. SNI is used if available.
   * Both hostname check and SNI require SSLSetPeerDomainName().
   * Also: the verifyhost se...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetPeerID`

```
      /* we got a session id, use it! */
      err = SSLSetPeerID(backend->ssl_ctx, ssl_sessionid, ssl_sessionid_len);
      Curl_ssl_sessionid_unlock...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetProtocolVersionEnabled`

```
    long i = ssl_version;
    (void)SSLSetProtocolVersionEnabled(backend->ssl_ctx,
                                       kSSLProtocolAll,
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetProtocolVersionMax`

```
#if CURL_BUILD_MAC_10_8 || CURL_BUILD_IOS
  if(&SSLSetProtocolVersionMax) {
    SSLProtocol darwin_ver_min = kTLSProtocol1;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetProtocolVersionMin`

```

    (void)SSLSetProtocolVersionMin(backend->ssl_ctx, darwin_ver_min);
    (void)SSLSetProtocolVersionMax(backend->ssl_ctx, darwin_ver_max);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLSetSessionOption`

```
#if CURL_BUILD_MAC_10_6 || CURL_BUILD_IOS
  /* Snow Leopard introduced the SSLSetSessionOption() function, but due to
     a library bug with the way ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSLWrite`

```

  /* The SSLWrite() function works a little differently than expected. The
     fourth argument (processed) is currently documented in Apple's
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_FORTEZZA_DMS_WITH_FORTEZZA_CBC_SHA`

```
  /* are these fortezza suites even supported ? */
  if(id == SSL_FORTEZZA_DMS_WITH_FORTEZZA_CBC_SHA)
    msnprintf(buf, buf_size, "%s", "SSL_FORTEZZA...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_FORTEZZA_DMS_WITH_NULL_SHA`

```
    msnprintf(buf, buf_size, "%s", "SSL_FORTEZZA_DMS_WITH_FORTEZZA_CBC_SHA");
  else if(id == SSL_FORTEZZA_DMS_WITH_NULL_SHA)
    msnprintf(buf, buf_s...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_RSA_WITH_3DES_EDE_CBC_MD5`

```
    msnprintf(buf, buf_size, "%s", "SSL_RSA_WITH_DES_CBC_MD5");
  else if(id == SSL_RSA_WITH_3DES_EDE_CBC_MD5)
    msnprintf(buf, buf_size, "%s", "SSL...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_RSA_WITH_DES_CBC_MD5`

```
    msnprintf(buf, buf_size, "%s", "SSL_RSA_WITH_IDEA_CBC_MD5");
  else if(id == SSL_RSA_WITH_DES_CBC_MD5)
    msnprintf(buf, buf_size, "%s", "SSL_RSA...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_RSA_WITH_IDEA_CBC_MD5`

```
    msnprintf(buf, buf_size, "%s", "SSL_RSA_WITH_RC2_CBC_MD5");
  else if(id == SSL_RSA_WITH_IDEA_CBC_MD5)
    msnprintf(buf, buf_size, "%s", "SSL_RSA...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_RSA_WITH_RC2_CBC_MD5`

```
  /* do we still need to support these SSL2-only ciphers ? */
  else if(id == SSL_RSA_WITH_RC2_CBC_MD5)
    msnprintf(buf, buf_size, "%s", "SSL_RSA_WI...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SSL_get_verify_result`

```
   * anyway. In the latter case the result of the verification is checked with
   * SSL_get_verify_result() below. */
#if CURL_BUILD_MAC_10_6 || CURL_...
```

[↑ Back to docs](sectransp_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
#ifdef SECTRANSP_PINNEDPUBKEY
    if(data->set.str[STRING_SSL_PINNEDPUBLICKEY]) {
      CURLcode result =
```

[↑ Back to docs](sectransp_c_docs.md)

### `S_ISREG`

```
  if(stat(filename, &st) == 0)
    return S_ISREG(st.st_mode);
  return false;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Scratch`

```
                                    const char *pinnedpubkey)
{  /* Scratch */
  size_t pubkeylen, realpubkeylen, spkiHeaderLength = 24;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificate`

```
   to work in all cats starting with Leopard. */
CF_INLINE CFStringRef getsubject(SecCertificateRef cert)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateCopyCommonName`

```
  /* Leopard is as far back as we go... */
  (void)SecCertificateCopyCommonName(cert, &server_cert_summary);
#endif /* CURL_BUILD_IOS */
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateCopyData`

```
  const char *end;
  CFDataRef cert_data = SecCertificateCopyData(server_cert);

```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateCopyLongDescription`

```
  /* Lion & later: Get the long description if we can. */
  if(&SecCertificateCopyLongDescription)
    server_cert_summary =
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateCopySubjectSummary`

```
  /* iOS: There is only one way to do this. */
  server_cert_summary = SecCertificateCopySubjectSummary(cert);
#else
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateCreateWithData`

```

    cacert = SecCertificateCreateWithData(kCFAllocatorDefault, certdata);
    CFRelease(certdata);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateGetTypeID`

```
#if CURL_BUILD_MAC_10_7
        else if(itemID == SecCertificateGetTypeID()) {
          status = SecIdentityCreateWithCertificate(NULL,
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecCertificateRef`

```
   to work in all cats starting with Leopard. */
CF_INLINE CFStringRef getsubject(SecCertificateRef cert)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecExternalFormat`

```
    SecItemImportExportKeyParameters keyParams;
    SecExternalFormat inputFormat = kSecFormatPKCS12;
    SecExternalItemType inputType = kSecItemType...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecExternalItemType`

```
    SecExternalFormat inputFormat = kSecFormatPKCS12;
    SecExternalItemType inputType = kSecItemTypeCertificate;

```

[↑ Back to docs](sectransp_c_docs.md)

### `SecIdentityCopyCertificate`

```
          (SecIdentityRef) CFArrayGetValueAtIndex(keys_list, i);
        err = SecIdentityCopyCertificate(identity, &cert);
        if(err == noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecIdentityCreateWithCertificate`

```
      /* If we found a certificate, does it have a private key? */
      status = SecIdentityCreateWithCertificate(NULL, cert, out_c_a_k);
      CFRel...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecIdentityRef`

```
static OSStatus CopyIdentityWithLabelOldSchool(char *label,
                                               SecIdentityRef *out_c_a_k)
{
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecItemCopyMatching`

```

  /* SecItemCopyMatching() was introduced in iOS and Snow Leopard.
     kSecClassIdentity was introduced in Lion. If both exist, let's use them
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecItemExport`

```
      OSStatus success;
      success = SecItemExport(keyRef, kSecFormatOpenSSL, 0, NULL,
                              &publicKeyBits);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecItemImport`

```
   * As this does not match iOS, and apps may not want to see their client
   * certificate saved in the user's keychain, we use SecItemImport
   * wi...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecItemImportExportKeyParameters`

```
#elif CURL_BUILD_MAC_10_7
    SecItemImportExportKeyParameters keyParams;
    SecExternalFormat inputFormat = kSecFormatPKCS12;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeyCopyExternalRepresentation`

```

    publicKeyBits = SecKeyCopyExternalRepresentation(keyRef, NULL);
    CFRelease(keyRef);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeyRef`

```
    OSStatus ret;
    SecKeyRef keyRef;

```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainAttribute`

```
  OSStatus status = errSecItemNotFound;
  SecKeychainAttributeList attr_list;
  SecKeychainAttribute attr;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainAttributeList`

```
  OSStatus status = errSecItemNotFound;
  SecKeychainAttributeList attr_list;
  SecKeychainAttribute attr;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainItemRef`

```
    status = SecKeychainSearchCopyNext(search,
                                       (SecKeychainItemRef *)&cert);
    if(status == noErr && cert) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainSearch`

```
#if CURL_SUPPORT_MAC_10_6
/* The SecKeychainSearch API was deprecated in Lion, and using it will raise
   deprecation warnings, so let's not compile t...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainSearchCopyNext`

```
  if(status == noErr) {
    status = SecKeychainSearchCopyNext(search,
                                       (SecKeychainItemRef *)&cert);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainSearchCreateFromAttributes`

```
  /* Start searching: */
  status = SecKeychainSearchCreateFromAttributes(NULL,
                                                 kSecCertificateItemCl...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecKeychainSearchRef`

```
  SecKeychainAttribute attr;
  SecKeychainSearchRef search = NULL;
  SecCertificateRef cert = NULL;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecPKCS12Import`

```

  /* On iOS SecPKCS12Import will never add the client certificate to the
   * Keychain.
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecPolicyCreateSSL`

```
    /* identity searches need a SecPolicyRef in order to work */
    values[3] = SecPolicyCreateSSL(false, NULL);
    keys[3] = kSecMatchPolicy;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecPolicyRef`

```
    keys[2] = kSecMatchLimit;
    /* identity searches need a SecPolicyRef in order to work */
    values[3] = SecPolicyCreateSSL(false, NULL);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustCopyPublicKey`

```

    keyRef = SecTrustCopyPublicKey(trust);
    CFRelease(trust);
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustEvaluate`

```
  trust_eval = 0;
  ret = SecTrustEvaluate(trust, &trust_eval);
  if(ret != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustGetCertificateAtIndex`

```
    for(i = 0L ; !result && (i < count) ; i++) {
      server_cert = SecTrustGetCertificateAtIndex(trust, i);
      result = collect_server_cert_singl...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustGetCertificateCount`

```
  if(err == noErr && trust) {
    count = SecTrustGetCertificateCount(trust);
    if(ssl_config->certinfo)
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustRef`

```
  CFMutableArrayRef array = NULL;
  SecTrustRef trust = NULL;
  CURLcode result = CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustResultType`

```
  OSStatus ret;
  SecTrustResultType trust_eval;
  CFMutableArrayRef array = NULL;
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustSetAnchorCertificates`

```
  CURL_TRC_CF(data, cf, "setting %d trust anchors", n);
  ret = SecTrustSetAnchorCertificates(trust, array);
  if(ret != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecTrustSetAnchorCertificatesOnly`

```
  }
  ret = SecTrustSetAnchorCertificatesOnly(trust, true);
  if(ret != noErr) {
```

[↑ Back to docs](sectransp_c_docs.md)

### `Secure`

```
/*
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these funct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `SecureTransport`

```
/*
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these funct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Security`

```

#include <Security/Security.h>
/* For some reason, when building for iOS, the omnibus header above does
```

[↑ Back to docs](sectransp_c_docs.md)

### `Server`

```
  /* Snow Leopard introduced the SSLSetSessionOption() function, but due to
     a library bug with the way the kSSLSessionOptionBreakOnServerAuth fla...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Set`

```

  /* Set up the attribute list: */
  attr_list.count = 1L;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Snow`

```
#if CURL_BUILD_MAC_10_6
  /* Snow Leopard: Get the certificate summary. */
  if(&SecCertificateCopySubjectSummary)
```

[↑ Back to docs](sectransp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Some`

```
/* Apple provides a myriad of ways of getting information about a certificate
   into a string. Some are not available under iOS or newer cats. Here's...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Sometimes`

```
        break;
      /* Sometimes paramErr happens with buggy ciphers: */
      case paramErr:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Source`

```
/*
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these funct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Start`

```

  /* Start searching: */
  status = SecKeychainSearchCreateFromAttributes(NULL,
```

[↑ Back to docs](sectransp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Nick Zitzmann, <nickzman@gmail.com>.
```

[↑ Back to docs](sectransp_c_docs.md)

### `Store`

```
     function that does this, but I do not want to have to explain to you why I
     got your application rejected from the App Store due to the use o...
```

[↑ Back to docs](sectransp_c_docs.md)


## T

### `TARGET_OS_EMBEDDED`

```
   requires the macOS 10.13 or iOS 11 SDK or later. */
#if (TARGET_OS_MAC && !(TARGET_OS_EMBEDDED || TARGET_OS_IPHONE))

```

[↑ Back to docs](sectransp_c_docs.md)

### `TARGET_OS_IPHONE`

```
   requires the macOS 10.13 or iOS 11 SDK or later. */
#if (TARGET_OS_MAC && !(TARGET_OS_EMBEDDED || TARGET_OS_IPHONE))

```

[↑ Back to docs](sectransp_c_docs.md)

### `TARGET_OS_MAC`

```
   requires the macOS 10.13 or iOS 11 SDK or later. */
#if (TARGET_OS_MAC && !(TARGET_OS_EMBEDDED || TARGET_OS_IPHONE))

```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS`

```
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these function...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_AES_128_GCM_SHA256`

```
   * code referencing TLSv1.3, like: kTLSProtocol13 ? */
  TLS_AES_128_GCM_SHA256,                           /* 0x1301 */
  TLS_AES_256_GCM_SHA384,   ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_AES_256_GCM_SHA384`

```
  TLS_AES_128_GCM_SHA256,                           /* 0x1301 */
  TLS_AES_256_GCM_SHA384,                           /* 0x1302 */
  TLS_CHACHA20_POLY1...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_CHACHA20_POLY1305_SHA256`

```
  TLS_AES_256_GCM_SHA384,                           /* 0x1302 */
  TLS_CHACHA20_POLY1305_SHA256,                     /* 0x1303 */
#endif /* CURL_BUILD...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_DHE_RSA_WITH_AES_128_CBC_SHA256`

```
  TLS_RSA_WITH_AES_256_CBC_SHA256,                  /* 0x003D */
  TLS_DHE_RSA_WITH_AES_128_CBC_SHA256,              /* 0x0067 */
  TLS_DHE_RSA_WITH_A...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_DHE_RSA_WITH_AES_128_GCM_SHA256`

```
  TLS_RSA_WITH_AES_256_GCM_SHA384,                  /* 0x009D */
  TLS_DHE_RSA_WITH_AES_128_GCM_SHA256,              /* 0x009E */
  TLS_DHE_RSA_WITH_A...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_DHE_RSA_WITH_AES_256_CBC_SHA256`

```
  TLS_DHE_RSA_WITH_AES_128_CBC_SHA256,              /* 0x0067 */
  TLS_DHE_RSA_WITH_AES_256_CBC_SHA256,              /* 0x006B */
  TLS_RSA_WITH_AES_1...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_DHE_RSA_WITH_AES_256_GCM_SHA384`

```
  TLS_DHE_RSA_WITH_AES_128_GCM_SHA256,              /* 0x009E */
  TLS_DHE_RSA_WITH_AES_256_GCM_SHA384,              /* 0x009F */
  TLS_ECDHE_ECDSA_WI...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA`

```
#if CURL_BUILD_MAC_10_6 || CURL_BUILD_IOS
  TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA,             /* 0xC009 */
  TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,    ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256`

```
  TLS_DHE_RSA_WITH_AES_256_GCM_SHA384,              /* 0x009F */
  TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,          /* 0xC023 */
  TLS_ECDHE_ECDSA_WI...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`

```
  TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384,            /* 0xC028 */
  TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,          /* 0xC02B */
  TLS_ECDHE_ECDSA_WI...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA`

```
  TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA,             /* 0xC009 */
  TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,             /* 0xC00A */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384`

```
  TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,          /* 0xC023 */
  TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384,          /* 0xC024 */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384`

```
  TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,          /* 0xC02B */
  TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,          /* 0xC02C */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256`

```
  TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,      /* 0xCCA8 */
  TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256,    /* 0xCCA9 */

```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA`

```
  TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA,             /* 0xC00A */
  TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,               /* 0xC013 */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256`

```
  TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384,          /* 0xC024 */
  TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256,            /* 0xC027 */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`

```
  TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,          /* 0xC02C */
  TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,            /* 0xC02F */
  TLS_ECDHE_RSA_WITH...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA`

```
  TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,               /* 0xC013 */
  TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA,               /* 0xC014 */
#endif /* CURL_BUILD...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384`

```
  TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256,            /* 0xC027 */
  TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384,            /* 0xC028 */
  TLS_ECDHE_ECDSA_WI...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`

```
  TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,            /* 0xC02F */
  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,            /* 0xC030 */
#endif /* CURL_BUILD...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256`

```
#if CURL_BUILD_MAC_10_13 || CURL_BUILD_IOS_11
  TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,      /* 0xCCA8 */
  TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY130...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_EMPTY_RENEGOTIATION_INFO_SCSV`

```
    msnprintf(buf, buf_size, "%s", "SSL_FORTEZZA_DMS_WITH_NULL_SHA");
  /* can TLS_EMPTY_RENEGOTIATION_INFO_SCSV even be set ? */
  else if(id == TLS_...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_3DES_EDE_CBC_SHA`

```
static const uint16_t default_ciphers[] = {
  TLS_RSA_WITH_3DES_EDE_CBC_SHA,                    /* 0x000A */
  TLS_RSA_WITH_AES_128_CBC_SHA,          ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_128_CBC_SHA`

```
  TLS_RSA_WITH_3DES_EDE_CBC_SHA,                    /* 0x000A */
  TLS_RSA_WITH_AES_128_CBC_SHA,                     /* 0x002F */
  TLS_RSA_WITH_AES_2...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_128_CBC_SHA256`

```
#if CURL_BUILD_MAC_10_8 || CURL_BUILD_IOS
  TLS_RSA_WITH_AES_128_CBC_SHA256,                  /* 0x003C */
  TLS_RSA_WITH_AES_256_CBC_SHA256,         ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_128_GCM_SHA256`

```
  TLS_DHE_RSA_WITH_AES_256_CBC_SHA256,              /* 0x006B */
  TLS_RSA_WITH_AES_128_GCM_SHA256,                  /* 0x009C */
  TLS_RSA_WITH_AES_2...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_256_CBC_SHA`

```
  TLS_RSA_WITH_AES_128_CBC_SHA,                     /* 0x002F */
  TLS_RSA_WITH_AES_256_CBC_SHA,                     /* 0x0035 */

```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_256_CBC_SHA256`

```
  TLS_RSA_WITH_AES_128_CBC_SHA256,                  /* 0x003C */
  TLS_RSA_WITH_AES_256_CBC_SHA256,                  /* 0x003D */
  TLS_DHE_RSA_WITH_A...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLS_RSA_WITH_AES_256_GCM_SHA384`

```
  TLS_RSA_WITH_AES_128_GCM_SHA256,                  /* 0x009C */
  TLS_RSA_WITH_AES_256_GCM_SHA384,                  /* 0x009D */
  TLS_DHE_RSA_WITH_A...
```

[↑ Back to docs](sectransp_c_docs.md)

### `TLSv1`

```

  /* TLSv1.3 is not supported by sectransp, but there is also other
   * code referencing TLSv1.3, like: kTLSProtocol13 ? */
```

[↑ Back to docs](sectransp_c_docs.md)

### `TRUE`

```
    }
    free_certbuf = TRUE;
  }
```

[↑ Back to docs](sectransp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sectransp_c_docs.md)

### `There`

```
#if CURL_BUILD_IOS
  /* iOS: There is only one way to do this. */
  server_cert_summary = SecCertificateCopySubjectSummary(cert);
```

[↑ Back to docs](sectransp_c_docs.md)

### `These`

```
#define CURL_BUILD_MAC_10_15 MAC_OS_X_VERSION_MAX_ALLOWED >= 101500
/* These macros mean "the following code is present to allow runtime backward
   c...
```

[↑ Back to docs](sectransp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sectransp_c_docs.md)

### `Transport`

```
/*
 * Source file for all iOS and macOS SecureTransport-specific code for the
 * TLS/SSL layer. No code but vtls.c should ever call or use these funct...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Treating`

```
#if CURL_BUILD_MAC_10_11 || CURL_BUILD_IOS_9
      /* Treating non-fatal error as fatal like before */
      case errSSLClientHelloReceived:
```

[↑ Back to docs](sectransp_c_docs.md)


## U

### `UInt32`

```
  attr.data = label;
  attr.length = (UInt32)strlen(label);

```

[↑ Back to docs](sectransp_c_docs.md)

### `UInt8`

```
      CFURLCreateFromFileSystemRepresentation(NULL,
                                              (const UInt8 *)cPath,
                              ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `UNUSED_PARAM`

```

static CURLcode sectransp_random(struct Curl_easy *data UNUSED_PARAM,
                                 unsigned char *entropy, size_t length)
```

[↑ Back to docs](sectransp_c_docs.md)

### `USE_HTTP2`

```

#ifdef USE_HTTP2
        if(chosenProtocol &&
```

[↑ Back to docs](sectransp_c_docs.md)

### `USE_SECTRANSP`

```

#ifdef USE_SECTRANSP

```

[↑ Back to docs](sectransp_c_docs.md)

### `UTF`

```

  /* If the subject is already available as UTF-8 encoded (ie 'direct') then
     use that, else convert it. */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unable`

```
  if(result != CURLE_OK) {
    failf(data, "SSL: Unable to set ciphers for SSL/TLS handshake. "
          "Error code: %d", (int)result);
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unclassified`

```
        break;
      /* Unclassified error */
      case errSSLBufferOverflow:
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unexpected`

```
        break;
      case errSSLPeerUnexpectedMsg:
        failf(data, "Peer rejected unexpected message");
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unknown`

```
        break;
      case -26275: /* errSecDecode */ case -25257: /* errSecUnknownFormat */
        failf(data, "SSL: Couldn't make sense of the data ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unrecognized`

```
    default:
      failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](sectransp_c_docs.md)

### `Unspecified`

```
  switch(trust_eval) {
    case kSecTrustResultUnspecified:
      /* what does this really mean? */
```

[↑ Back to docs](sectransp_c_docs.md)

### `Untrusted`

```
      case errSSLUnknownRootCert:
        failf(data, "SSL certificate problem: Untrusted root certificate");
        return CURLE_PEER_FAILED_VERIFIC...
```

[↑ Back to docs](sectransp_c_docs.md)

### `User`

```

    /* User wants to authenticate with a client cert. Look for it. Assume that
       the user wants to use an identity loaded from the Keychain. If ...
```

[↑ Back to docs](sectransp_c_docs.md)


## V

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
      Curl_alpn_to_proto_str(&proto, connssl->alpn);
      infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
    }
```

[↑ Back to docs](sectransp_c_docs.md)

### `VTLS_INFOF_NO_ALPN`

```
        else
          infof(data, VTLS_INFOF_NO_ALPN);

```

[↑ Back to docs](sectransp_c_docs.md)


## W

### `WARNING`

```
      if(err != noErr)
        infof(data, "WARNING: failed to set ALPN protocols; OSStatus %d",
              err);
```

[↑ Back to docs](sectransp_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sectransp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sectransp_c_docs.md)

### `Waddress`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Waddress"
#endif
```

[↑ Back to docs](sectransp_c_docs.md)

### `Well`

```
  /* There is no step 3!
   * Well, okay, let's collect server certificates, and if verbose mode is on,
   * let's print the details of the server cer...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Work`

```
       ciphers (cipher suite 0xC001 through 0xC032) simply do not work.
       Work around the problem here by disabling those ciphers if we are
     ...
```

[↑ Back to docs](sectransp_c_docs.md)

### `Write`

```

  /* The SSLWrite() function works a little differently than expected. The
     fourth argument (processed) is currently documented in Apple's
```

[↑ Back to docs](sectransp_c_docs.md)

### `Wunreachable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunreachable-code"
#endif /* __clang__ */
```

[↑ Back to docs](sectransp_c_docs.md)


## Y

### `Yosemite`

```
  Darwin 13.x.x is Mavericks (10.9)
  Darwin 14.x.x is Yosemite (10.10)
  Darwin 15.x.x is El Capitan (10.11)
```

[↑ Back to docs](sectransp_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sectransp_c_docs.md)

### `Your`

```
        case CURL_SSLVERSION_TLSv1_3:
          failf(data, "Your version of the OS does not support TLSv1.3");
          return CURLE_SSL_CONNECT_ERR...
```

[↑ Back to docs](sectransp_c_docs.md)


## Z

### `Zitzmann`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Nick Zitzmann, <nickzman@gmail.com>.
 *
```

[↑ Back to docs](sectransp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
