# Keywords Index: x509asn1.c

**Source:** `third_party/curl/lib/vtls/x509asn1.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ARGUMENT`

```
  if(end - beg != 1)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ASCII`

```
/*
 * ASCII encode distinguished name at `dn' into the store dynbuf.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ASN`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ASN1tostr`

```
 */
static CURLcode ASN1tostr(struct dynbuf *store,
                          struct Curl_asn1Element *elem, int type)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Algorithm`

```
    return -1;
  /* Skip the signatureAlgorithm. */
  beg = getASN1Element(&cert->signatureAlgorithm, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `added`

```
  CURLcode result = CURLE_OK;
  bool added = FALSE;
  struct dynbuf temp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `after`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `algo`

```
  cert->serialNumber = elem;
  /* Get signature algorithm. */
  beg = getASN1Element(&cert->signatureAlgorithm, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `algorithm`

```
  cert->serialNumber = elem;
  /* Get signature algorithm. */
  beg = getASN1Element(&cert->signatureAlgorithm, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `all`

```
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element unti...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `allocated`

```
  /* Convert an ASN.1 Generalized time to a printable string.
     Return the dynamically allocated string, or NULL if an error occurs. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `already`

```
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `always`

```

  /* Version (always fits in less than 32 bits). */
  version = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `assumed`

```
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `attribute`

```
      /* Encode delimiter.
         If attribute has a short uppercase name, delimiter is ", ". */
      for(p3 = str; ISUPPER(*p3); p3++)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `atv`

```
  struct Curl_asn1Element rdn;
  struct Curl_asn1Element atv;
  struct Curl_asn1Element oid;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)


## B

### `BAD`

```
  if(end - beg != 1)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
```

[↑ Back to docs](x509asn1_c_docs.md)

### `BEGIN`

```
  /* Generate the final output certificate string. Format is:
     -----BEGIN CERTIFICATE-----\n
     <max 64 base64 characters>\n
```

[↑ Back to docs](x509asn1_c_docs.md)

### `BIT`

```
#define CURL_ASN1_INTEGER               2
#define CURL_ASN1_BIT_STRING            3
#define CURL_ASN1_OCTET_STRING          4
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Boolean`

```
/*
 * Convert an ASN.1 Boolean value into its string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Build`

```

  /* Build the certificate string. */
  result = Curl_dyn_add(&out, "-----BEGIN CERTIFICATE-----\n");
```

[↑ Back to docs](x509asn1_c_docs.md)

### `backend`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `backends`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `base64`

```
#include "inet_pton.h"
#include "curl_base64.h"
#include "x509asn1.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `been`

```
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `beg`

```
static const char *getASN1Element(struct Curl_asn1Element *elem,
                                  const char *beg, const char *end)
  WARN_UNUSED_RES...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bit`

```
      if(len & 0xFF000000L)
        return NULL;  /* Lengths > 32 bits are not supported. */
      len = (len << 8) | (unsigned char) *beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bit2str`

```

static CURLcode bit2str(struct dynbuf *store,
                        const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bits`

```
      if(len & 0xFF000000L)
        return NULL;  /* Lengths > 32 bits are not supported. */
      len = (len << 8) | (unsigned char) *beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bool`

```

static CURLcode bool2str(struct dynbuf *store,
                         const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bool2str`

```

static CURLcode bool2str(struct dynbuf *store,
                         const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bounds`

```
  if(!getASN1Element(&elem, beg, end))
    return -1;  /* Invalid bounds/size. */
  beg = elem.beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `break`

```
    size = 2;
    break;
  case CURL_ASN1_UNIVERSAL_STRING:
```

[↑ Back to docs](x509asn1_c_docs.md)

### `buf`

```
#include "x509asn1.h"
#include "dynbuf.h"

```

[↑ Back to docs](x509asn1_c_docs.md)

### `buffer`

```
    while(!result && (from < end)) {
      char buf[4]; /* decode buffer */
      size_t charsize = 1;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `byte`

```

  /* Process header byte. */
  elem->header = beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `bytes`

```
    if(len > 32)
      elem.beg = q;     /* Strip leading zero bytes. */
    if(!certnum)
```

[↑ Back to docs](x509asn1_c_docs.md)


## C

### `CERTIFICATE`

```
  /* Generate the final output certificate string. Format is:
     -----BEGIN CERTIFICATE-----\n
     <max 64 base64 characters>\n
```

[↑ Back to docs](x509asn1_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(end - beg != 1)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(rc) {
    result = CURLE_OUT_OF_MEMORY; /* the most likely error */
    goto done;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
  if(Curl_parseX509(&cert, beg, end))
    return CURLE_PEER_FAILED_VERIFICATION;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
              /* Invalid char. size for target encoding. */
              return CURLE_WEIRD_SERVER_REPLY;
            }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_APPLICATION`

```
#define CURL_ASN1_UNIVERSAL             0
#define CURL_ASN1_APPLICATION           1
#define CURL_ASN1_CONTEXT_SPECIFIC      2
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_BIT_STRING`

```
#define CURL_ASN1_INTEGER               2
#define CURL_ASN1_BIT_STRING            3
#define CURL_ASN1_OCTET_STRING          4
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_BMP_STRING`

```
#define CURL_ASN1_CHARACTER_STRING      29
#define CURL_ASN1_BMP_STRING            30

```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_BOOLEAN`

```
/* ASN.1 types. */
#define CURL_ASN1_BOOLEAN               1
#define CURL_ASN1_INTEGER               2
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_CHARACTER_STRING`

```
#define CURL_ASN1_UNIVERSAL_STRING      28
#define CURL_ASN1_CHARACTER_STRING      29
#define CURL_ASN1_BMP_STRING            30
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_CONTEXT_SPECIFIC`

```
#define CURL_ASN1_APPLICATION           1
#define CURL_ASN1_CONTEXT_SPECIFIC      2
#define CURL_ASN1_PRIVATE               3
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_EMBEDDED`

```
#define CURL_ASN1_ENUMERATED            10
#define CURL_ASN1_EMBEDDED              11
#define CURL_ASN1_UTF8_STRING           12
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_ENUMERATED`

```
#define CURL_ASN1_REAL                  9
#define CURL_ASN1_ENUMERATED            10
#define CURL_ASN1_EMBEDDED              11
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_GENERALIZED_TIME`

```
#define CURL_ASN1_UTC_TIME              23
#define CURL_ASN1_GENERALIZED_TIME      24
#define CURL_ASN1_GRAPHIC_STRING        25
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_GENERAL_STRING`

```
#define CURL_ASN1_VISIBLE_STRING        26
#define CURL_ASN1_GENERAL_STRING        27
#define CURL_ASN1_UNIVERSAL_STRING      28
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_GRAPHIC_STRING`

```
#define CURL_ASN1_GENERALIZED_TIME      24
#define CURL_ASN1_GRAPHIC_STRING        25
#define CURL_ASN1_VISIBLE_STRING        26
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_IA5_STRING`

```
#define CURL_ASN1_VIDEOTEX_STRING       21
#define CURL_ASN1_IA5_STRING            22
#define CURL_ASN1_UTC_TIME              23
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_INSTANCE_OF`

```
#define CURL_ASN1_OBJECT_DESCRIPTOR     7
#define CURL_ASN1_INSTANCE_OF           8
#define CURL_ASN1_REAL                  9
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_INTEGER`

```
#define CURL_ASN1_BOOLEAN               1
#define CURL_ASN1_INTEGER               2
#define CURL_ASN1_BIT_STRING            3
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_MAX`

```
/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_NULL`

```
#define CURL_ASN1_OCTET_STRING          4
#define CURL_ASN1_NULL                  5
#define CURL_ASN1_OBJECT_IDENTIFIER     6
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_NUMERIC_STRING`

```
#define CURL_ASN1_SET                   17
#define CURL_ASN1_NUMERIC_STRING        18
#define CURL_ASN1_PRINTABLE_STRING      19
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_OBJECT_DESCRIPTOR`

```
#define CURL_ASN1_OBJECT_IDENTIFIER     6
#define CURL_ASN1_OBJECT_DESCRIPTOR     7
#define CURL_ASN1_INSTANCE_OF           8
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_OBJECT_IDENTIFIER`

```
#define CURL_ASN1_NULL                  5
#define CURL_ASN1_OBJECT_IDENTIFIER     6
#define CURL_ASN1_OBJECT_DESCRIPTOR     7
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_OCTET_STRING`

```
#define CURL_ASN1_BIT_STRING            3
#define CURL_ASN1_OCTET_STRING          4
#define CURL_ASN1_NULL                  5
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_PRINTABLE_STRING`

```
#define CURL_ASN1_NUMERIC_STRING        18
#define CURL_ASN1_PRINTABLE_STRING      19
#define CURL_ASN1_TELETEX_STRING        20
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_PRIVATE`

```
#define CURL_ASN1_CONTEXT_SPECIFIC      2
#define CURL_ASN1_PRIVATE               3

```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_REAL`

```
#define CURL_ASN1_INSTANCE_OF           8
#define CURL_ASN1_REAL                  9
#define CURL_ASN1_ENUMERATED            10
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_RELATIVE_OID`

```
#define CURL_ASN1_UTF8_STRING           12
#define CURL_ASN1_RELATIVE_OID          13
#define CURL_ASN1_SEQUENCE              16
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_SEQUENCE`

```
#define CURL_ASN1_RELATIVE_OID          13
#define CURL_ASN1_SEQUENCE              16
#define CURL_ASN1_SET                   17
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_SET`

```
#define CURL_ASN1_SEQUENCE              16
#define CURL_ASN1_SET                   17
#define CURL_ASN1_NUMERIC_STRING        18
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_TELETEX_STRING`

```
#define CURL_ASN1_PRINTABLE_STRING      19
#define CURL_ASN1_TELETEX_STRING        20
#define CURL_ASN1_VIDEOTEX_STRING       21
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_UNIVERSAL`

```
/* ASN.1 classes. */
#define CURL_ASN1_UNIVERSAL             0
#define CURL_ASN1_APPLICATION           1
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_UNIVERSAL_STRING`

```
#define CURL_ASN1_GENERAL_STRING        27
#define CURL_ASN1_UNIVERSAL_STRING      28
#define CURL_ASN1_CHARACTER_STRING      29
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_UTC_TIME`

```
#define CURL_ASN1_IA5_STRING            22
#define CURL_ASN1_UTC_TIME              23
#define CURL_ASN1_GENERALIZED_TIME      24
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_UTF8_STRING`

```
#define CURL_ASN1_EMBEDDED              11
#define CURL_ASN1_UTF8_STRING           12
#define CURL_ASN1_RELATIVE_OID          13
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_VIDEOTEX_STRING`

```
#define CURL_ASN1_TELETEX_STRING        20
#define CURL_ASN1_VIDEOTEX_STRING       21
#define CURL_ASN1_IA5_STRING            22
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURL_ASN1_VISIBLE_STRING`

```
#define CURL_ASN1_GRAPHIC_STRING        25
#define CURL_ASN1_VISIBLE_STRING        26
#define CURL_ASN1_GENERAL_STRING        27
```

[↑ Back to docs](x509asn1_c_docs.md)

### `CURLcode`

```

static CURLcode bool2str(struct dynbuf *store,
                         const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Cert`

```
  struct Curl_asn1Element elem;
  struct Curl_asn1Element tbsCertificate;
  const char *ccp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Compute`

```

    /* Compute key length. */
    for(q = elem.beg; !*q && q < elem.end; q++)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Constants`

```
/*
 * Constants.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Conversion`

```
  default:
    return CURLE_BAD_FUNCTION_ARGUMENT;  /* Conversion not supported. */
  }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Convert`

```
/*
 * Convert an ASN.1 Boolean value into its string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_OID`

```
/* ASN.1 OID table entry. */
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_X509certificate`

```
 */
int Curl_parseX509(struct Curl_X509certificate *cert,
                   const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_asn1Element`

```

static const char *getASN1Element(struct Curl_asn1Element *elem,
                                  const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_base64_encode`

```
  /* Generate PEM certificate. */
  result = Curl_base64_encode(cert.certificate.beg,
                              cert.certificate.end - cert.certif...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_add`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
}
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_addf`

```
  while(!result && beg < end)
    result = Curl_dyn_addf(store, "%02x:", (unsigned char) *beg++);

```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_addn`

```
    if(inlength)
      result = Curl_dyn_addn(to, from, inlength);
  }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_free`

```
          result = Curl_dyn_add(store, Curl_dyn_ptr(&buf));
        Curl_dyn_free(&buf);
      }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_init`

```
      struct dynbuf buf;
      Curl_dyn_init(&buf, MAX_X509_STR);
      result = encodeOID(&buf, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_len`

```
{
  size_t valuelen = Curl_dyn_len(ptr);
  char *value = Curl_dyn_ptr(ptr);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_ptr`

```
      if(!result) {
        const struct Curl_OID *op = searchOID(Curl_dyn_ptr(&buf));
        if(op)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_dyn_reset`

```
      }
      Curl_dyn_reset(&temp);
      result = ASN1tostr(&temp, &oid, 0);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_easy`

```
 */
static CURLcode ssl_push_certinfo(struct Curl_easy *data,
                                  int certnum,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_extract_certinfo`

```
  defined(USE_MBEDTLS)
#define WANT_EXTRACT_CERTINFO /* uses Curl_extract_certinfo() */
#define WANT_PARSEX509 /* ... uses Curl_parseX509() */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_parseX509`

```
#if defined(USE_WOLFSSL) || defined(USE_SCHANNEL)
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_ssl_push_certinfo_len`

```

  return Curl_ssl_push_certinfo_len(data, certnum, label, value, valuelen);
}
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Curl_x509_GTime2str`

```
/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
                             const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `c2pnb163v1`

```
  { "1.2.840.10045.2.1",        "ecPublicKey" },
  { "1.2.840.10045.3.0.1",      "c2pnb163v1" },
  { "1.2.840.10045.4.1",        "ecdsa-with-SHA1" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `can`

```
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element unti...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `case`

```
#include "urldata.h"
#include "strcase.h"
#include "curl_ctype.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ccp`

```
  struct Curl_asn1Element tbsCertificate;
  const char *ccp;
  static const char defaultVersion = 0;  /* v1. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `cert`

```
  defined(USE_MBEDTLS)
#define WANT_EXTRACT_CERTINFO /* uses Curl_extract_certinfo() */
#define WANT_PARSEX509 /* ... uses Curl_parseX509() */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `certificate`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `certificates`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `certinfo`

```
  defined(USE_MBEDTLS)
#define WANT_EXTRACT_CERTINFO /* uses Curl_extract_certinfo() */
#define WANT_PARSEX509 /* ... uses Curl_parseX509() */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `certnum`

```
static CURLcode ssl_push_certinfo(struct Curl_easy *data,
                                  int certnum,
                                  const char ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `certptr`

```
  struct Curl_asn1Element param;
  char *certptr;
  size_t clen;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `chain`

```
  if(result)
    failf(data, "Failed extracting certificate chain");
  Curl_dyn_free(&out);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `char`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `character`

```
  if(inlength % size)
    /* Length inconsistent with character size. */
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `characters`

```
     -----BEGIN CERTIFICATE-----\n
     <max 64 base64 characters>\n
     .
```

[↑ Back to docs](x509asn1_c_docs.md)

### `charsize`

```
      char buf[4]; /* decode buffer */
      size_t charsize = 1;
      unsigned int wc = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `check`

```
#include "curl_ctype.h"
#include "hostcheck.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `checked`

```
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `chunksize`

```
    while(!result && (j < clen)) {
      size_t chunksize = (clen - j) > 64 ? 64 : (clen - j);
      result = Curl_dyn_addn(&out, &certptr[j], chunksi...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `class`

```

/* ASN.1 classes. */
#define CURL_ASN1_UNIVERSAL             0
```

[↑ Back to docs](x509asn1_c_docs.md)

### `classes`

```

/* ASN.1 classes. */
#define CURL_ASN1_UNIVERSAL             0
```

[↑ Back to docs](x509asn1_c_docs.md)

### `clen`

```
  char *certptr;
  size_t clen;
  struct dynbuf out;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `code`

```
 *
 * Return error code.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `coefficients`

```
    }
    /* Generate coefficients. */
    if(do_pubkey_field(data, certnum, "rsa(n)", &elem))
```

[↑ Back to docs](x509asn1_c_docs.md)

### `const`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `constructed`

```
  b = (unsigned char) *beg++;
  elem->constructed = (b & 0x20) != 0;
  elem->class = (b >> 6) & 3;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `content`

```

  /* Get the sequence content. */
  if(!getASN1Element(&elem, beg, end))
```

[↑ Back to docs](x509asn1_c_docs.md)

### `convenience`

```
/*
 * This is a convenience function for push_certinfo_len that takes a zero
 * terminated value.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `conversion`

```
  if(elem->constructed)
    return result; /* No conversion of structured elements. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_base64`

```
#include "inet_pton.h"
#include "curl_base64.h"
#include "x509asn1.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_ctype`

```
#include "strcase.h"
#include "curl_ctype.h"
#include "hostcheck.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_easy_getinfo`

```
  Curl_dyn_init(&out, MAX_X509_STR);
  /* Prepare the certificate information for curl_easy_getinfo(). */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](x509asn1_c_docs.md)


## D

### `DEBUGASSERT`

```
    fracl = tzp - fracp; /* number of fractional sec digits */
    DEBUGASSERT(fracl > 0);
    /* Strip trailing zeroes in fractional seconds.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `DNtostr`

```
 */
static CURLcode DNtostr(struct dynbuf *store,
                        struct Curl_asn1Element *dn)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Date`

```

  /* Start Date. */
  result = ASN1tostr(&out, &cert.notBefore, 0);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Does`

```
  else if((unsigned)b > (size_t)(end - beg))
    return NULL; /* Does not fit in source. */
  else {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Dotted`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `decode`

```
    while(!result && (from < end)) {
      char buf[4]; /* decode buffer */
      size_t charsize = 1;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `default`

```
    break;
  default:
    return CURLE_BAD_FUNCTION_ARGUMENT;  /* Conversion not supported. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `define`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
```

[↑ Back to docs](x509asn1_c_docs.md)

### `defined`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
```

[↑ Back to docs](x509asn1_c_docs.md)

### `delimiter`

```

      /* Encode delimiter.
         If attribute has a short uppercase name, delimiter is ", ". */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `description`

```
  { "2.5.4.12",                 "title" },
  { "2.5.4.13",                 "description" },
  { "2.5.4.17",                 "postalCode" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `detected`

```
  tzp = fracp;
  fracl = 0; /* no fractional seconds detected so far */
  if(fracp < end && (*fracp == '.' || *fracp == ',')) {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `determine`

```
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element unti...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `dhpublicnumber`

```
  { "1.2.840.10045.4.3.4",      "ecdsa-with-SHA512" },
  { "1.2.840.10046.2.1",        "dhpublicnumber" },
  { "1.2.840.113549.1.1.1",     "rsaEncrypt...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `digit`

```

  /* Get seconds digits. */
  sec1 = '0';
```

[↑ Back to docs](x509asn1_c_docs.md)

### `digits`

```

  /* Get seconds digits. */
  sec1 = '0';
```

[↑ Back to docs](x509asn1_c_docs.md)

### `distinguished`

```
/*
 * ASCII encode distinguished name at `dn' into the store dynbuf.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `do_pubkey`

```

static CURLcode do_pubkey_field(struct Curl_easy *data, int certnum,
                                const char *label,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `do_pubkey_field`

```

static CURLcode do_pubkey_field(struct Curl_easy *data, int certnum,
                                const char *label,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `does`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `done`

```
  if(result)
    goto done;
  if(data->set.ssl.certinfo) {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `dotted`

```
/*
 * Convert an ASN.1 OID into its dotted string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `dsa`

```
static const struct Curl_OID OIDtable[] = {
  { "1.2.840.10040.4.1",        "dsa" },
  { "1.2.840.10040.4.3",        "dsa-with-sha1" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `dynamically`

```
  /* Convert an ASN.1 Generalized time to a printable string.
     Return the dynamically allocated string, or NULL if an error occurs. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `dynbuf`

```
#include "x509asn1.h"
#include "dynbuf.h"

```

[↑ Back to docs](x509asn1_c_docs.md)


## E

### `ECC`

```
    /*
     * ECC public key is all the data, a value of type BIT STRING mapped to
     * OCTET STRING and should not be parsed as an ASN.1 value.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `END`

```
     .
     -----END CERTIFICATE-----\n
   */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Element`

```

static const char *getASN1Element(struct Curl_asn1Element *elem,
                                  const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Encode`

```

      /* Encode delimiter.
         If attribute has a short uppercase name, delimiter is ", ". */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Expire`

```

  /* Expire Date. */
  result = ASN1tostr(&out, &cert.notAfter, 0);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Extract`

```

  /* Extract the certificate ASN.1 elements. */
  if(Curl_parseX509(&cert, beg, end))
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ecdsa`

```
  { "1.2.840.10045.3.0.1",      "c2pnb163v1" },
  { "1.2.840.10045.4.1",        "ecdsa-with-SHA1" },
  { "1.2.840.10045.4.3.1",      "ecdsa-with-SHA22...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `effective`

```
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element until an end element is found....
```

[↑ Back to docs](x509asn1_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `elem`

```

static const char *getASN1Element(struct Curl_asn1Element *elem,
                                  const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `element`

```

  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `elements`

```
  if(elem->constructed)
    return result; /* No conversion of structured elements. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `else`

```
    len = b;
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
```

[↑ Back to docs](x509asn1_c_docs.md)

### `encode`

```
 */
static CURLcode encodeOID(struct dynbuf *store,
                          const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `encoding`

```
            if(wc >= 0x00200000) {
              /* Invalid char. size for target encoding. */
              return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `end`

```
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif

```

[↑ Back to docs](x509asn1_c_docs.md)

### `endif`

```
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif

```

[↑ Back to docs](x509asn1_c_docs.md)

### `ending`

```
  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
     Returns a pointer in source string after the parse...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `entry`

```
#ifdef WANT_EXTRACT_CERTINFO
/* ASN.1 OID table entry. */
struct Curl_OID {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `equal`

```

      /* Generate equal sign. */
      result = Curl_dyn_addn(store, "=", 1);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `error`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `errors`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `extensions`

```
    return -1;
  /* Get optional issuerUiqueID, subjectUniqueID and extensions. */
  cert->issuerUniqueID.tag = cert->subjectUniqueID.tag = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `extracting`

```
  if(result)
    failf(data, "Failed extracting certificate chain");
  Curl_dyn_free(&out);
```

[↑ Back to docs](x509asn1_c_docs.md)


## F

### `FALLTHROUGH`

```
        wc = (wc << 8) | *(const unsigned char *) from++;
        FALLTHROUGH();
      case 2:
```

[↑ Back to docs](x509asn1_c_docs.md)

### `FALSE`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
}
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Failed`

```
  if(result)
    failf(data, "Failed extracting certificate chain");
  Curl_dyn_free(&out);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Format`

```

  /* Generate the final output certificate string. Format is:
     -----BEGIN CERTIFICATE-----\n
```

[↑ Back to docs](x509asn1_c_docs.md)

### `failf`

```
  if(result)
    failf(data, "Failed extracting certificate chain");
  Curl_dyn_free(&out);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `far`

```
  tzp = fracp;
  fracl = 0; /* no fractional seconds detected so far */
  if(fracp < end && (*fracp == '.' || *fracp == ',')) {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fields`

```
 * that offer a mean to get certificates as a whole, but do not supply
 * entry points to get particular certificate sub-fields.
 * Please note there ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `final`

```

  /* Generate the final output certificate string. Format is:
     -----BEGIN CERTIFICATE-----\n
```

[↑ Back to docs](x509asn1_c_docs.md)

### `first`

```

  /* Process the first two numbers. */
  y = *(const unsigned char *) beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fit`

```
  else if((unsigned)b > (size_t)(end - beg))
    return NULL; /* Does not fit in source. */
  else {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fits`

```

  /* Version (always fits in less than 32 bits). */
  version = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `follows`

```

  /* timezone follows optional fractional seconds. */
  tzp = fracp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `for`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `forced`

```
  if(!type)
    type = elem->tag;   /* Type not forced: use element tag as type. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `found`

```
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element until an end element is found....
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fracl`

```
  char sec1, sec2;
  size_t fracl;
  size_t tzl;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fracp`

```
  const char *tzp;
  const char *fracp;
  char sec1, sec2;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `fractional`

```

  /* timezone follows optional fractional seconds. */
  tzp = fracp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `free`

```
          result = Curl_dyn_add(store, Curl_dyn_ptr(&buf));
        Curl_dyn_free(&buf);
      }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `from`

```
/*
 * Convert from an ASN.1 typed string to UTF8.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `full`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `function`

```
 * The result is stored in a dynbuf that is inited by the user of this
 * function.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)


## G

### `GMT`

```
    sep = " ";
    tzp = "GMT";
    tzl = 3;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `GTime2str`

```

static CURLcode GTime2str(struct dynbuf *store,
                          const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Generalized`

```

  /* Convert an ASN.1 Generalized time to a printable string.
     Return the dynamically allocated string, or NULL if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Generate`

```

      /* Generate equal sign. */
      result = Curl_dyn_addn(store, "=", 1);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Get`

```

  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `gathering`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `get`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `goto`

```
      result = CURLE_BAD_FUNCTION_ARGUMENT;
      goto error;
    }
```

[↑ Back to docs](x509asn1_c_docs.md)


## H

### `Have`

```
  if(fracp < end && (*fracp == '.' || *fracp == ',')) {
    /* Have fractional seconds, e.g. "[.,]\d+". How many? */
    fracp++; /* should be a digit...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `How`

```
  if(fracp < end && (*fracp == '.' || *fracp == ',')) {
    /* Have fractional seconds, e.g. "[.,]\d+". How many? */
    fracp++; /* should be a digit...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `has`

```
      /* Encode delimiter.
         If attribute has a short uppercase name, delimiter is ", ". */
      for(p3 = str; ISUPPER(*p3); p3++)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `header`

```

  /* Process header byte. */
  elem->header = beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `here`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `hostcheck`

```
#include "curl_ctype.h"
#include "hostcheck.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)


## I

### `ISDIGIT`

```

  for(fracp = beg; fracp < end && ISDIGIT(*fracp); fracp++)
    ;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ISUPPER`

```
         If attribute has a short uppercase name, delimiter is ", ". */
      for(p3 = str; ISUPPER(*p3); p3++)
        ;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Invalid`

```
            if(wc >= 0x00200000) {
              /* Invalid char. size for target encoding. */
              return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Issuer`

```

  /* Issuer. */
  result = DNtostr(&out, &cert.issuer);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `identifier`

```
/*
 * Search the null terminated OID or OID identifier in local table.
 * Return the table entry pointer or NULL if not found.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ifdef`

```

#ifdef WANT_EXTRACT_CERTINFO
/* ASN.1 OID table entry. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](x509asn1_c_docs.md)

### `inconsistent`

```
  if(inlength % size)
    /* Length inconsistent with character size. */
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `inet_pton`

```
#include "sendf.h"
#include "inet_pton.h"
#include "curl_base64.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `infof`

```
  if(!certnum && !result)
    infof(data, "   %s: %s", label, value);

```

[↑ Back to docs](x509asn1_c_docs.md)

### `information`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `inited`

```
 *
 * The result is stored in a dynbuf that is inited by the user of this
 * function.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `initials`

```
  { "2.5.4.42",                 "givenName" },
  { "2.5.4.43",                 "initials" },
  { "2.5.4.44",                 "generationQualifier" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `inlength`

```
{
  size_t inlength = end - from;
  int size = 1;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `int`

```
#include "vtls/vtls.h"
#include "vtls/vtls_int.h"
#include "sendf.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `int2str`

```
 */
static CURLcode int2str(struct dynbuf *store,
                        const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `integer`

```
/*
 * Convert an ASN.1 integer value into its string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `integers`

```

  /* Represent integers <= 32-bit as a single value. */
  if(*beg & 0x80)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `intended`

```
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information gathering for SSL backends
 * t...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `into`

```

  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `issuer`

```
  { "2.5.29.17",                "subjectAltName" },
  { "2.5.29.18",                "issuerAltName" },
  { "2.5.29.19",                "basicConstrain...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `its`

```
      if(len & 0xFF000000L)
        return NULL;  /* Lengths > 32 bits are not supported. */
      len = (len << 8) | (unsigned char) *beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)


## J

### `Just`

```
  if(type == CURL_ASN1_UTF8_STRING) {
    /* Just copy. */
    if(inlength)
```

[↑ Back to docs](x509asn1_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Key`

```
  { "1.2.840.10040.4.3",        "dsa-with-sha1" },
  { "1.2.840.10045.2.1",        "ecPublicKey" },
  { "1.2.840.10045.3.0.1",      "c2pnb163v1" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `key`

```

static CURLcode do_pubkey_field(struct Curl_easy *data, int certnum,
                                const char *label,
```

[↑ Back to docs](x509asn1_c_docs.md)


## L

### `Largest`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Length`

```
      if(len & 0xFF000000L)
        return NULL;  /* Lengths > 32 bits are not supported. */
      len = (len << 8) | (unsigned char) *beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Lengths`

```
      if(len & 0xFF000000L)
        return NULL;  /* Lengths > 32 bits are not supported. */
      len = (len << 8) | (unsigned char) *beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Lightweight`

```
/*
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Long`

```
  if(b == 0x1F)
    return NULL; /* Long tag values not supported here. */
  elem->tag = b;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `label`

```
                                  int certnum,
                                  const char *label,
                                  const char *valu...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `leading`

```
    if(len > 32)
      elem.beg = q;     /* Strip leading zero bytes. */
    if(!certnum)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `lelem`

```
  size_t len;
  struct Curl_asn1Element lelem;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `len`

```
  unsigned char b;
  size_t len;
  struct Curl_asn1Element lelem;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `length`

```

  /* Process length. */
  if(beg >= end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `less`

```

  /* Version (always fits in less than 32 bits). */
  version = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `lexical`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `library`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `likely`

```
  if(rc) {
    result = CURLE_OUT_OF_MEMORY; /* the most likely error */
    goto done;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `local`

```
/*
 * Search the null terminated OID or OID identifier in local table.
 * Return the table entry pointer or NULL if not found.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `long`

```
  else {
    /* Get long length. */
    len = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `looped`

```
      tzp++;
    if(tzp == fracp) /* never looped, no digit after [.,] */
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](x509asn1_c_docs.md)


## M

### `MAX_X509_CERT`

```
#define MAX_X509_STR  10000
#define MAX_X509_CERT 100000

```

[↑ Back to docs](x509asn1_c_docs.md)

### `MAX_X509_STR`

```

#define MAX_X509_STR  10000
#define MAX_X509_CERT 100000
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Max`

```

/* Max sixes */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `May`

```
    /* Strip trailing zeroes in fractional seconds.
     * May reduce fracl to 0 if only '0's are present. */
    while(fracl && fracp[fracl - 1] == '...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `many`

```
  if(fracp < end && (*fracp == '.' || *fracp == ',')) {
    /* Have fractional seconds, e.g. "[.,]\d+". How many? */
    fracp++; /* should be a digit...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `mapped`

```
    /*
     * ECC public key is all the data, a value of type BIT STRING mapped to
     * OCTET STRING and should not be parsed as an ASN.1 value.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `max`

```
     -----BEGIN CERTIFICATE-----\n
     <max 64 base64 characters>\n
     .
```

[↑ Back to docs](x509asn1_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `md2`

```
  { "1.2.840.113549.1.1.1",     "rsaEncryption" },
  { "1.2.840.113549.1.1.2",     "md2WithRSAEncryption" },
  { "1.2.840.113549.1.1.4",     "md5WithR...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `md5`

```
  { "1.2.840.113549.1.1.2",     "md2WithRSAEncryption" },
  { "1.2.840.113549.1.1.4",     "md5WithRSAEncryption" },
  { "1.2.840.113549.1.1.5",     "s...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `mean`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](x509asn1_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `most`

```
  if(rc) {
    result = CURLE_OUT_OF_MEMORY; /* the most likely error */
    goto done;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `msnprintf`

```
      char q[sizeof(len) * 8 / 3 + 1];
      (void)msnprintf(q, sizeof(q), "%zu", len);
      if(ssl_push_certinfo(data, certnum, "ECC Public Key", q)...
```

[↑ Back to docs](x509asn1_c_docs.md)


## N

### `NULL`

```
#define CURL_ASN1_OCTET_STRING          4
#define CURL_ASN1_NULL                  5
#define CURL_ASN1_OBJECT_IDENTIFIER     6
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Number`

```
  { "2.5.4.4",                  "SN" },
  { "2.5.4.5",                  "serialNumber" },
  { "2.5.4.6",                  "C" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `name`

```
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
};
```

[↑ Back to docs](x509asn1_c_docs.md)

### `never`

```
      tzp++;
    if(tzp == fracp) /* never looped, no digit after [.,] */
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `next`

```
      Curl_dyn_reset(&temp);
      added = TRUE; /* use separator for next */
    }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `not`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `note`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `null`

```
/*
 * Search the null terminated OID or OID identifier in local table.
 * Return the table entry pointer or NULL if not found.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `number`

```
  { "1.2.840.10045.4.3.4",      "ecdsa-with-SHA512" },
  { "1.2.840.10046.2.1",        "dhpublicnumber" },
  { "1.2.840.113549.1.1.1",     "rsaEncrypt...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `numbers`

```

  /* Process the first two numbers. */
  y = *(const unsigned char *) beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `numeric`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `numoid`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)


## O

### `OCTET`

```
#define CURL_ASN1_BIT_STRING            3
#define CURL_ASN1_OCTET_STRING          4
#define CURL_ASN1_NULL                  5
```

[↑ Back to docs](x509asn1_c_docs.md)

### `OID`

```
#define CURL_ASN1_UTF8_STRING           12
#define CURL_ASN1_RELATIVE_OID          13
#define CURL_ASN1_SEQUENCE              16
```

[↑ Back to docs](x509asn1_c_docs.md)

### `OID2str`

```

static CURLcode OID2str(struct dynbuf *store,
                        const char *beg, const char *end, bool symbolic)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `OIDs`

```

/* ASN.1 OIDs. */
static const struct Curl_OID OIDtable[] = {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `OIDtable`

```
/* ASN.1 OIDs. */
static const struct Curl_OID OIDtable[] = {
  { "1.2.840.10040.4.1",        "dsa" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `occurs`

```
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
  if(!beg || !end || beg >= end || !*beg ||
```

[↑ Back to docs](x509asn1_c_docs.md)

### `octet`

```
/*
 * Convert an ASN.1 octet string to a printable string.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `octet2str`

```
 */
static CURLcode octet2str(struct dynbuf *store,
                          const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `offer`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `oid`

```
struct Curl_OID {
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `only`

```
    /* Strip trailing zeroes in fractional seconds.
     * May reduce fracl to 0 if only '0's are present. */
    while(fracl && fracp[fracl - 1] == '...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `optional`

```

  /* timezone follows optional fractional seconds. */
  tzp = fracp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `out`

```
 *
 * It also does the verbose output if !certnum.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `output`

```
 *
 * It also does the verbose output if !certnum.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)


## P

### `PEM`

```

  /* Generate PEM certificate. */
  result = Curl_base64_encode(cert.certificate.beg,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `PSS`

```
  { "1.2.840.113549.1.1.5",     "sha1WithRSAEncryption" },
  { "1.2.840.113549.1.1.10",    "RSASSA-PSS" },
  { "1.2.840.113549.1.1.14",    "sha224With...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Parse`

```

  /* Parse TBSCertificate. */
  beg = tbsCertificate.beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Please`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Prepare`

```
  Curl_dyn_init(&out, MAX_X509_STR);
  /* Prepare the certificate information for curl_easy_getinfo(). */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `Process`

```

  /* Process header byte. */
  elem->header = beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Public`

```
  { "1.2.840.10040.4.3",        "dsa-with-sha1" },
  { "1.2.840.10045.2.1",        "ecPublicKey" },
  { "1.2.840.10045.3.0.1",      "c2pnb163v1" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `param`

```
static CURLcode dumpAlgo(struct dynbuf *store,
                         struct Curl_asn1Element *param,
                         const char *beg, cons...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `parameters`

```

  /* Get algorithm parameters and return algorithm name. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `parse`

```
#if defined(USE_WOLFSSL) || defined(USE_SCHANNEL)
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif
```

[↑ Back to docs](x509asn1_c_docs.md)

### `parsed`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `parser`

```
/*
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `particular`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `pointer`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `points`

```
 * that offer a mean to get certificates as a whole, but do not supply
 * entry points to get particular certificate sub-fields.
 * Please note there ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `present`

```
/*
 * Convert an ASN.1 Boolean value into its string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `pretension`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `printable`

```
/*
 * Convert an ASN.1 octet string to a printable string.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `pseudonym`

```
  { "2.5.4.46",                 "dnQualifier" },
  { "2.5.4.65",                 "pseudonym" },
  { "1.2.840.113549.1.9.1",     "emailAddress" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ptr`

```
      if(!result) {
        const struct Curl_OID *op = searchOID(Curl_dyn_ptr(&buf));
        if(op)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `pub_key`

```
            return 1;
          if(do_pubkey_field(data, certnum, "dsa(pub_key)", &pk))
            return 1;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `pubkey`

```

static CURLcode do_pubkey_field(struct Curl_easy *data, int certnum,
                                const char *label,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `public`

```
  { "1.2.840.10045.4.3.4",      "ecdsa-with-SHA512" },
  { "1.2.840.10046.2.1",        "dhpublicnumber" },
  { "1.2.840.113549.1.1.1",     "rsaEncrypt...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `push_certinfo_len`

```
/*
 * This is a convenience function for push_certinfo_len that takes a zero
 * terminated value.
```

[↑ Back to docs](x509asn1_c_docs.md)


## R

### `RFC`

```
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `RSA`

```
/* ASN.1 classes. */
#define CURL_ASN1_UNIVERSAL             0
#define CURL_ASN1_APPLICATION           1
```

[↑ Back to docs](x509asn1_c_docs.md)

### `RSASSA`

```
  { "1.2.840.113549.1.1.5",     "sha1WithRSAEncryption" },
  { "1.2.840.113549.1.1.10",    "RSASSA-PSS" },
  { "1.2.840.113549.1.1.14",    "sha224With...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Represent`

```

  /* Represent integers <= 32-bit as a single value. */
  if(*beg & 0x80)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Return`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Returns`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `rdn`

```
{
  struct Curl_asn1Element rdn;
  struct Curl_asn1Element atv;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `record`

```

  /* Generate a certificate information record for the public key. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `records`

```

  /* Generate all information records for the public key. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `reduce`

```
    /* Strip trailing zeroes in fractional seconds.
     * May reduce fracl to 0 if only '0's are present. */
    while(fracl && fracp[fracl - 1] == '...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `representation`

```
/*
 * Convert an ASN.1 Boolean value into its string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `return`

```
     (size_t)(end - beg) > CURL_ASN1_MAX)
    return NULL;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `rewrite`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `role`

```
  { "1.2.840.113549.1.9.1",     "emailAddress" },
  { "2.5.4.72",                 "role" },
  { "2.5.29.17",                "subjectAltName" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `rsa`

```
  { "1.2.840.10046.2.1",        "dhpublicnumber" },
  { "1.2.840.113549.1.1.1",     "rsaEncryption" },
  { "1.2.840.113549.1.1.2",     "md2WithRSAEncr...
```

[↑ Back to docs](x509asn1_c_docs.md)


## S

### `SHA1`

```
  { "1.2.840.10045.3.0.1",      "c2pnb163v1" },
  { "1.2.840.10045.4.1",        "ecdsa-with-SHA1" },
  { "1.2.840.10045.4.3.1",      "ecdsa-with-SHA22...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SHA224`

```
  { "1.2.840.10045.4.1",        "ecdsa-with-SHA1" },
  { "1.2.840.10045.4.3.1",      "ecdsa-with-SHA224" },
  { "1.2.840.10045.4.3.2",      "ecdsa-wit...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SHA256`

```
  { "1.2.840.10045.4.3.1",      "ecdsa-with-SHA224" },
  { "1.2.840.10045.4.3.2",      "ecdsa-with-SHA256" },
  { "1.2.840.10045.4.3.3",      "ecdsa-w...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SHA384`

```
  { "1.2.840.10045.4.3.2",      "ecdsa-with-SHA256" },
  { "1.2.840.10045.4.3.3",      "ecdsa-with-SHA384" },
  { "1.2.840.10045.4.3.4",      "ecdsa-w...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SHA512`

```
  { "1.2.840.10045.4.3.3",      "ecdsa-with-SHA384" },
  { "1.2.840.10045.4.3.4",      "ecdsa-with-SHA512" },
  { "1.2.840.10046.2.1",        "dhpubli...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `SSL`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
```

[↑ Back to docs](x509asn1_c_docs.md)

### `STRING`

```
#define CURL_ASN1_INTEGER               2
#define CURL_ASN1_BIT_STRING            3
#define CURL_ASN1_OCTET_STRING          4
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Search`

```
/*
 * Search the null terminated OID or OID identifier in local table.
 * Return the table entry pointer or NULL if not found.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `See`

```
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Serial`

```

  /* Serial number. */
  result = ASN1tostr(&out, &cert.serialNumber, 0);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Signature`

```

  /* Signature algorithm .*/
  result = dumpAlgo(&out, &param, cert.signatureAlgorithm.beg,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Since`

```
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element unti...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Skip`

```
    return -1;
  /* Skip the signatureAlgorithm. */
  beg = getASN1Element(&cert->signatureAlgorithm, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Start`

```

  /* Start Date. */
  result = ASN1tostr(&out, &cert.notBefore, 0);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Strip`

```
    DEBUGASSERT(fracl > 0);
    /* Strip trailing zeroes in fractional seconds.
     * May reduce fracl to 0 if only '0's are present. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Subject`

```

  /* Subject. */
  result = DNtostr(&out, &cert.subject);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Syntax`

```
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
 * See RFC 5280.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sec`

```
  for(op = OIDtable; op->numoid; op++)
    if(!strcmp(op->numoid, oid) || strcasecompare(op->textoid, oid))
      return op;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sec1`

```
  const char *fracp;
  char sec1, sec2;
  size_t fracl;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sec2`

```
  const char *fracp;
  char sec1, sec2;
  size_t fracl;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `seconds`

```

  /* Get seconds digits. */
  sec1 = '0';
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sendf`

```
#include "vtls/vtls_int.h"
#include "sendf.h"
#include "inet_pton.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sep`

```
  size_t tzl;
  const char *sep = "";

```

[↑ Back to docs](x509asn1_c_docs.md)

### `separator`

```
      Curl_dyn_reset(&temp);
      added = TRUE; /* use separator for next */
    }
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sequence`

```

  /* Get the sequence content. */
  if(!getASN1Element(&elem, beg, end))
```

[↑ Back to docs](x509asn1_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](x509asn1_c_docs.md)

### `sha1`

```
  { "1.2.840.10040.4.1",        "dsa" },
  { "1.2.840.10040.4.3",        "dsa-with-sha1" },
  { "1.2.840.10045.2.1",        "ecPublicKey" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sha224`

```
  { "1.2.840.113549.1.1.10",    "RSASSA-PSS" },
  { "1.2.840.113549.1.1.14",    "sha224WithRSAEncryption" },
  { "1.2.840.113549.1.1.11",    "sha256Wi...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sha256`

```
  { "1.2.840.113549.1.1.14",    "sha224WithRSAEncryption" },
  { "1.2.840.113549.1.1.11",    "sha256WithRSAEncryption" },
  { "1.2.840.113549.1.1.12",...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sha384`

```
  { "1.2.840.113549.1.1.11",    "sha256WithRSAEncryption" },
  { "1.2.840.113549.1.1.12",    "sha384WithRSAEncryption" },
  { "1.2.840.113549.1.1.13",...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sha512`

```
  { "1.2.840.113549.1.1.12",    "sha384WithRSAEncryption" },
  { "1.2.840.113549.1.1.13",    "sha512WithRSAEncryption" },
  { "1.2.840.113549.2.2",   ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `short`

```
      /* Encode delimiter.
         If attribute has a short uppercase name, delimiter is ", ". */
      for(p3 = str; ISUPPER(*p3); p3++)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sign`

```
{
  unsigned char b;
  size_t len;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `signature`

```
    return -1;
  /* Skip the signatureAlgorithm. */
  beg = getASN1Element(&cert->signatureAlgorithm, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `single`

```

  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sixes`

```

/* Max sixes */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `size`

```
/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `size_t`

```
/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `sizeof`

```
  cert->version.beg = &defaultVersion;
  cert->version.end = &defaultVersion + sizeof(defaultVersion);
  beg = getASN1Element(&elem, beg, end);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `skipping`

```
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element until an end element is found....
```

[↑ Back to docs](x509asn1_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `source`

```
     ending at `end'.
     Returns a pointer in source string after the parsed element, or NULL
     if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ssl`

```
 */
static CURLcode ssl_push_certinfo(struct Curl_easy *data,
                                  int certnum,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ssl_push_certinfo`

```
 */
static CURLcode ssl_push_certinfo(struct Curl_easy *data,
                                  int certnum,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `ssl_push_certinfo_dyn`

```
 */
static CURLcode ssl_push_certinfo_dyn(struct Curl_easy *data,
                                      int certnum,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `static`

```
/* ASN.1 OIDs. */
static const struct Curl_OID OIDtable[] = {
  { "1.2.840.10040.4.1",        "dsa" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `store`

```

static CURLcode bool2str(struct dynbuf *store,
                         const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `stored`

```
 *
 * The result is stored in a dynbuf that is inited by the user of this
 * function.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `strcase`

```
#include "urldata.h"
#include "strcase.h"
#include "curl_ctype.h"
```

[↑ Back to docs](x509asn1_c_docs.md)

### `strcasecompare`

```
  for(op = OIDtable; op->numoid; op++)
    if(!strcmp(op->numoid, oid) || strcasecompare(op->textoid, oid))
      return op;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `strcmp`

```
  for(op = OIDtable; op->numoid; op++)
    if(!strcmp(op->numoid, oid) || strcasecompare(op->textoid, oid))
      return op;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `string`

```

  /* Get a single ASN.1 element into `elem', parse ASN.1 string at `beg'
     ending at `end'.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `strlen`

```
{
  size_t valuelen = strlen(value);

```

[↑ Back to docs](x509asn1_c_docs.md)

### `struct`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `structure`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `structured`

```
  { "2.16.840.1.101.3.4.2.3",   "sha512" },
  { "1.2.840.113549.1.9.2",     "unstructuredName" },
  { (const char *) NULL,        (const char *) NULL ...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `sub`

```
  { "2.5.4.72",                 "role" },
  { "2.5.29.17",                "subjectAltName" },
  { "2.5.29.18",                "issuerAltName" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `subfields`

```
/*
 * ASN.1 parse an X509 certificate into structure subfields.
 * Syntax is assumed to have already been checked by the SSL backend.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `subject`

```
  { "2.5.4.72",                 "role" },
  { "2.5.29.17",                "subjectAltName" },
  { "2.5.29.18",                "issuerAltName" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `success`

```

/* return 0 on success, 1 on error */
static int do_pubkey(struct Curl_easy *data, int certnum,
```

[↑ Back to docs](x509asn1_c_docs.md)

### `supply`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `support`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `supported`

```

/* Largest supported ASN.1 structure. */
#define CURL_ASN1_MAX                   ((size_t) 0x40000)      /* 256K */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `switch`

```

  switch(type) {
  case CURL_ASN1_BMP_STRING:
```

[↑ Back to docs](x509asn1_c_docs.md)

### `symbolic`

```
/*
 * Convert an ASN.1 OID into its dotted or symbolic string representation.
 *
```

[↑ Back to docs](x509asn1_c_docs.md)

### `syntactic`

```
 * Lightweight ASN.1 parser.
 * In particular, it does not check for syntactic/lexical errors.
 * It is intended to support certificate information ga...
```

[↑ Back to docs](x509asn1_c_docs.md)


## T

### `TBSCertificate`

```

  /* Parse TBSCertificate. */
  beg = tbsCertificate.beg;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `TRUE`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return Curl_dyn_add(store, *beg? "TRUE": "FALSE");
}
```

[↑ Back to docs](x509asn1_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Type`

```
  if(!type)
    type = elem->tag;   /* Type not forced: use element tag as type. */

```

[↑ Back to docs](x509asn1_c_docs.md)

### `table`

```
#ifdef WANT_EXTRACT_CERTINFO
/* ASN.1 OID table entry. */
struct Curl_OID {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `tag`

```
  if(b == 0x1F)
    return NULL; /* Long tag values not supported here. */
  elem->tag = b;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `takes`

```
/*
 * This is a convenience function for push_certinfo_len that takes a zero
 * terminated value.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `target`

```
            if(wc >= 0x00200000) {
              /* Invalid char. size for target encoding. */
              return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `temp`

```
  bool added = FALSE;
  struct dynbuf temp;
  Curl_dyn_init(&temp, MAX_X509_STR);
```

[↑ Back to docs](x509asn1_c_docs.md)

### `terminated`

```
/*
 * Search the null terminated OID or OID identifier in local table.
 * Return the table entry pointer or NULL if not found.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `textoid`

```
  const char *numoid;  /* Dotted-numeric OID. */
  const char *textoid; /* OID name. */
};
```

[↑ Back to docs](x509asn1_c_docs.md)

### `than`

```

  /* Version (always fits in less than 32 bits). */
  version = 0;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `that`

```
 * It is intended to support certificate information gathering for SSL backends
 * that offer a mean to get certificates as a whole, but do not supply...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_c_docs.md)

### `there`

```
 * entry points to get particular certificate sub-fields.
 * Please note there is no pretension here to rewrite a full SSL library.
 */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `time`

```

  /* Convert an ASN.1 Generalized time to a printable string.
     Return the dynamically allocated string, or NULL if an error occurs. */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `timezone`

```

  /* timezone follows optional fractional seconds. */
  tzp = fracp;
```

[↑ Back to docs](x509asn1_c_docs.md)

### `title`

```
  { "2.5.4.11",                 "OU" },
  { "2.5.4.12",                 "title" },
  { "2.5.4.13",                 "description" },
```

[↑ Back to docs](x509asn1_c_docs.md)

### `trailing`

```

  /* Process the trailing numbers. */
  while(beg < end) {
```

[↑ Back to docs](x509asn1_c_docs.md)

### `two`

```

  /* Process the first two numbers. */
  y = *(const unsigned char *) beg++;
```

[↑ Back to docs](x509asn1_c_docs.md)


## U

### `UNITTESTS`

```

#ifdef UNITTESTS
/* used by unit1656.c */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `USE_GNUTLS`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
```

[↑ Back to docs](x509asn1_c_docs.md)

### `USE_MBEDTLS`

```
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
  defined(USE_MBEDTLS)

```

[↑ Back to docs](x509asn1_c_docs.md)

### `USE_SCHANNEL`

```
#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
  defined(USE_MBEDTLS)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `USE_SECTRANSP`

```
#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
  defined(USE_MBEDTLS)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `USE_WOLFSSL`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) ||      \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) ||    \
```

[↑ Back to docs](x509asn1_c_docs.md)

### `UTC`

```
#define CURL_ASN1_IA5_STRING            22
#define CURL_ASN1_UTC_TIME              23
#define CURL_ASN1_GENERALIZED_TIME      24
```

[↑ Back to docs](x509asn1_c_docs.md)

### `UTF8`

```
#define CURL_ASN1_EMBEDDED              11
#define CURL_ASN1_UTF8_STRING           12
#define CURL_ASN1_RELATIVE_OID          13
```

[↑ Back to docs](x509asn1_c_docs.md)

### `UTime2str`

```
 */
static CURLcode UTime2str(struct dynbuf *store,
                             const char *beg, const char *end)
```

[↑ Back to docs](x509asn1_c_docs.md)

### `Unspecified`

```
  else if(!(b &= 0x7F)) {
    /* Unspecified length. Since we have all the data, we can determine the
       effective length by skipping element unti...
```

[↑ Back to docs](x509asn1_c_docs.md)


## V

### `Version`

```
  const char *ccp;
  static const char defaultVersion = 0;  /* v1. */

```

[↑ Back to docs](x509asn1_c_docs.md)


## W

### `WANT_EXTRACT_CERTINFO`

```
  defined(USE_MBEDTLS)
#define WANT_EXTRACT_CERTINFO /* uses Curl_extract_certinfo() */
#define WANT_PARSEX509 /* ... uses Curl_parseX509() */
```

[↑ Back to docs](x509asn1_c_docs.md)

### `WANT_PARSEX509`

```
#if defined(USE_WOLFSSL) || defined(USE_SCHANNEL)
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif
```

[↑ Back to docs](x509asn1_c_docs.md)

### `WARN_UNUSED_RESULT`

```
                                  const char *beg, const char *end)
  WARN_UNUSED_RESULT;

```

[↑ Back to docs](x509asn1_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_c_docs.md)


## X

### `X500UniqueIdentifier`

```
  { "2.5.4.44",                 "generationQualifier" },
  { "2.5.4.45",                 "X500UniqueIdentifier" },
  { "2.5.4.46",                 "dn...
```

[↑ Back to docs](x509asn1_c_docs.md)

### `X509`

```
#if defined(USE_WOLFSSL) || defined(USE_SCHANNEL)
#define WANT_PARSEX509 /* uses Curl_parseX509() */
#endif
```

[↑ Back to docs](x509asn1_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
