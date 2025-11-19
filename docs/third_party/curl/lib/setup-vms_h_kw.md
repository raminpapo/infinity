# Keywords Index: setup-vms.h

**Source:** `third_party/curl/lib/setup-vms.h`
**Total Keywords:** 500

---


## A

### `AI_NUMERICHOST`

```

/* AI_NUMERICHOST needed for IP V6 support in Curl */
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_INTEGER_GET`

```

#define ASN1_INTEGER_get ASN1_INTEGER_GET
#define ASN1_STRING_data ASN1_STRING_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_INTEGER_get`

```

#define ASN1_INTEGER_get ASN1_INTEGER_GET
#define ASN1_STRING_data ASN1_STRING_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_DATA`

```
#define ASN1_INTEGER_get ASN1_INTEGER_GET
#define ASN1_STRING_data ASN1_STRING_DATA
#define ASN1_STRING_length ASN1_STRING_LENGTH
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_LENGTH`

```
#define ASN1_STRING_data ASN1_STRING_DATA
#define ASN1_STRING_length ASN1_STRING_LENGTH
#define ASN1_STRING_print ASN1_STRING_PRINT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_PRINT`

```
#define ASN1_STRING_length ASN1_STRING_LENGTH
#define ASN1_STRING_print ASN1_STRING_PRINT
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_TO_UTF8`

```
#define ASN1_STRING_print ASN1_STRING_PRINT
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
#define ASN1_STRING_type ASN1_STRING_TYPE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_TYPE`

```
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
#define ASN1_STRING_type ASN1_STRING_TYPE
#define BIO_ctrl BIO_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_data`

```
#define ASN1_INTEGER_get ASN1_INTEGER_GET
#define ASN1_STRING_data ASN1_STRING_DATA
#define ASN1_STRING_length ASN1_STRING_LENGTH
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_length`

```
#define ASN1_STRING_data ASN1_STRING_DATA
#define ASN1_STRING_length ASN1_STRING_LENGTH
#define ASN1_STRING_print ASN1_STRING_PRINT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_print`

```
#define ASN1_STRING_length ASN1_STRING_LENGTH
#define ASN1_STRING_print ASN1_STRING_PRINT
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_to_UTF8`

```
#define ASN1_STRING_print ASN1_STRING_PRINT
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
#define ASN1_STRING_type ASN1_STRING_TYPE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASN1_STRING_type`

```
#define ASN1_STRING_to_UTF8 ASN1_STRING_TO_UTF8
#define ASN1_STRING_type ASN1_STRING_TYPE
#define BIO_ctrl BIO_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ASSIGN`

```
/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
#define sys$dassgn SYS$DASSGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Also`

```
/*                getenv(), getpwuid() and provide is_vms_shell()          */
/*                Also need upper case symbols for system services, and ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Ancient`

```
#  ifdef VMS_OLD_SSL
  /* Ancient OpenSSL on VAX/VMS missing this constant */
#    define CONF_MFLAGS_IGNORE_MISSING_FILE 0x10
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Assume`

```
  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
  test_str = strpbrk(path, ":[<...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `actually`

```
#   else
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settin...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `add`

```
  /* may do a malloc(2048) for each call to getenv(), so you will need   */
  /* to add a free(vms_path) */
  /* Do not do a free() for DEC C RTL buil...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `always`

```

/* VAX symbols are always in uppercase */
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `appname`

```
     static int CONF_modules_load_file(const char *filename,
                                       const char *appname,
                             ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `assign`

```
/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
#define sys$dassgn SYS$DASSGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)


## B

### `BIO_CTRL`

```
#define ASN1_STRING_type ASN1_STRING_TYPE
#define BIO_ctrl BIO_CTRL
#define BIO_free BIO_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_FREE`

```
#define BIO_ctrl BIO_CTRL
#define BIO_free BIO_FREE
#define BIO_new BIO_NEW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_NEW`

```
#define BIO_free BIO_FREE
#define BIO_new BIO_NEW
#define BIO_s_mem BIO_S_MEM
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_S_MEM`

```
#define BIO_new BIO_NEW
#define BIO_s_mem BIO_S_MEM
#define BN_bn2bin BN_BN2BIN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_ctrl`

```
#define ASN1_STRING_type ASN1_STRING_TYPE
#define BIO_ctrl BIO_CTRL
#define BIO_free BIO_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_free`

```
#define BIO_ctrl BIO_CTRL
#define BIO_free BIO_FREE
#define BIO_new BIO_NEW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_new`

```
#define BIO_free BIO_FREE
#define BIO_new BIO_NEW
#define BIO_s_mem BIO_S_MEM
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BIO_s_mem`

```
#define BIO_new BIO_NEW
#define BIO_s_mem BIO_S_MEM
#define BN_bn2bin BN_BN2BIN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BN_BN2BIN`

```
#define BIO_s_mem BIO_S_MEM
#define BN_bn2bin BN_BN2BIN
#define BN_num_bits BN_NUM_BITS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BN_NUM_BITS`

```
#define BN_bn2bin BN_BN2BIN
#define BN_num_bits BN_NUM_BITS
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BN_bn2bin`

```
#define BIO_s_mem BIO_S_MEM
#define BN_bn2bin BN_BN2BIN
#define BN_num_bits BN_NUM_BITS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `BN_num_bits`

```
#define BN_bn2bin BN_BN2BIN
#define BN_num_bits BN_NUM_BITS
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Bash`

```
  /* Since curl is only using pw_dir, no need to fix up */
  /* the pw_shell when running under Bash */
  vms_passwd_cache.pw_name = my_passwd->pw_nam...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Bug`

```

/* Bug - VMS OpenSSL and Kerberos universal symbols are in uppercase only */
/* VMS libraries should have universal symbols in exact and uppercase */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `backport`

```

  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-vms_h_docs.md)

### `bit`

```
#   else
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settin...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `builds`

```
  /* to add a free(vms_path) */
  /* Do not do a free() for DEC C RTL builds, which should be used for */
  /* VMS 5.5-2 and later, even if using GCC ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-vms_h_docs.md)


## C

### `CONF_MFLAGS_IGNORE_MISSING_FILE`

```
  /* Ancient OpenSSL on VAX/VMS missing this constant */
#    define CONF_MFLAGS_IGNORE_MISSING_FILE 0x10
#    undef CONF_modules_load_file
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CONF_MODULES_LOAD_FILE`

```
#define CRYPTO_malloc CRYPTO_MALLOC
#define CONF_modules_load_file CONF_MODULES_LOAD_FILE
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CONF_modules_load_file`

```
#define CRYPTO_malloc CRYPTO_MALLOC
#define CONF_modules_load_file CONF_MODULES_LOAD_FILE
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_CLEANUP_ALL_EX_DATA`

```
#define BN_num_bits BN_NUM_BITS
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
#define CRYPTO_free CRYPTO_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_FREE`

```
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
#define CRYPTO_free CRYPTO_FREE
#define CRYPTO_malloc CRYPTO_MALLOC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_MALLOC`

```
#define CRYPTO_free CRYPTO_FREE
#define CRYPTO_malloc CRYPTO_MALLOC
#define CONF_modules_load_file CONF_MODULES_LOAD_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_cleanup_all_ex_data`

```
#define BN_num_bits BN_NUM_BITS
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
#define CRYPTO_free CRYPTO_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_free`

```
#define CRYPTO_cleanup_all_ex_data CRYPTO_CLEANUP_ALL_EX_DATA
#define CRYPTO_free CRYPTO_FREE
#define CRYPTO_malloc CRYPTO_MALLOC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `CRYPTO_malloc`

```
#define CRYPTO_free CRYPTO_FREE
#define CRYPTO_malloc CRYPTO_MALLOC
#define CONF_modules_load_file CONF_MODULES_LOAD_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Change`

```
    /* VMS platforms, so instead of figuring out the pointer settings */
    /* Change it to a noop */
#   define vms_translate_path(__path) __path
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Curl`

```

/* AI_NUMERICHOST needed for IP V6 support in Curl */
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Curl_nop_stmt`

```
#       undef X509_STORE_set_flags
#       define X509_STORE_set_flags(x,y) Curl_nop_stmt
#   endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `call`

```
  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   *...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `can`

```
  if((int)unix_path <= 0) {
    /* We can not translate it, so return the original string */
    return (char *)path;
```

[↑ Back to docs](setup-vms_h_docs.md)

### `case`

```
/*                getenv(), getpwuid() and provide is_vms_shell()          */
/*                Also need upper case symbols for system services, and ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `changes`

```

  /* If no changes needed just return it */
  if(unix_path == my_passwd->pw_dir) {
```

[↑ Back to docs](setup-vms_h_docs.md)

### `char`

```
#include <stdlib.h>
char *decc$getenv(const char *__name);
#include <pwd.h>
```

[↑ Back to docs](setup-vms_h_docs.md)

### `compiling`

```

/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `config`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `const`

```
#include <stdlib.h>
char *decc$getenv(const char *__name);
#include <pwd.h>
```

[↑ Back to docs](setup-vms_h_docs.md)

### `const_des_cblock`

```

        static int des_set_key(const_des_cblock *key,
                               des_key_schedule schedule) {
```

[↑ Back to docs](setup-vms_h_docs.md)

### `constant`

```
#  ifdef VMS_OLD_SSL
  /* Ancient OpenSSL on VAX/VMS missing this constant */
#    define CONF_MFLAGS_IGNORE_MISSING_FILE 0x10
```

[↑ Back to docs](setup-vms_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `current`

```
#   else
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settin...
```

[↑ Back to docs](setup-vms_h_docs.md)


## D

### `D2I_PKCS12_FP`

```
#define X509_verify_cert_error_string X509_VERIFY_CERT_ERROR_STRING
#define d2i_PKCS12_fp D2I_PKCS12_FP
#define i2t_ASN1_OBJECT I2T_ASN1_OBJECT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DASSGN`

```
#define sys$assign SYS$ASSIGN
#define sys$dassgn SYS$DASSGN
#define sys$qiow SYS$QIOW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DEC`

```

#ifdef __DECC
#pragma message save
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DECC`

```

#ifdef __DECC
#pragma message save
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_ECB_ENCRYPT`

```
#endif
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_SET_KEY`

```
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
#define DES_set_odd_parity DES_SET_ODD_PARITY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_SET_ODD_PARITY`

```
#define DES_set_key DES_SET_KEY
#define DES_set_odd_parity DES_SET_ODD_PARITY
#define ENGINE_ctrl ENGINE_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_ecb_encrypt`

```
#endif
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_set_key`

```
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
#define DES_set_odd_parity DES_SET_ODD_PARITY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `DES_set_odd_parity`

```
#define DES_set_key DES_SET_KEY
#define DES_set_odd_parity DES_SET_ODD_PARITY
#define ENGINE_ctrl ENGINE_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `dassgn`

```
#define sys$assign SYS$ASSIGN
#define sys$dassgn SYS$DASSGN
#define sys$qiow SYS$QIOW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `data`

```
  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
  test_str = strpbrk(path, ":[<...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `decc`

```
/* Hide the stuff we are overriding */
#define getenv decc_getenv
#ifdef __DECC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `decc_getenv`

```
/* Hide the stuff we are overriding */
#define getenv decc_getenv
#ifdef __DECC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `decc_getpwnam`

```

/* Hack needed to support 64-bit builds, decc_getpwnam is 32-bit only */
#ifdef __DECC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `decc_getpwuid`

```
#   if __INITIAL_POINTER_SIZE != 64
#       define getpwuid decc_getpwuid
#   endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SETUP_VMS_H
#define HEADER_CURL_SETUP_VMS_H
/***************************************************************************
```

[↑ Back to docs](setup-vms_h_docs.md)

### `defines`

```

/* Older VAX OpenSSL port defines these as Macros */
/* Need to include the headers first and then redefine */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `des_cblock`

```

        static void des_set_odd_parity(des_cblock *key) {
            DES_SET_ODD_PARITY(key);
```

[↑ Back to docs](setup-vms_h_docs.md)

### `des_ecb_encrypt`

```
#       define des_set_key DES_SET_KEY
#       define des_ecb_encrypt DES_ECB_ENCRYPT

```

[↑ Back to docs](setup-vms_h_docs.md)

### `des_key_schedule`

```
        static int des_set_key(const_des_cblock *key,
                               des_key_schedule schedule) {
            return DES_SET_KEY(key, ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `des_set_key`

```
#       define des_set_odd_parity DES_SET_ODD_PARITY
#       define des_set_key DES_SET_KEY
#       define des_ecb_encrypt DES_ECB_ENCRYPT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `des_set_odd_parity`

```
#   if (OPENSSL_VERSION_NUMBER < 0x00907001L)
#       define des_set_odd_parity DES_SET_ODD_PARITY
#       define des_set_key DES_SET_KEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `disable`

```
#pragma message save
#pragma message disable dollarid
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-vms_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `dollarid`

```
#pragma message save
#pragma message disable dollarid
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `done`

```

  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
```

[↑ Back to docs](setup-vms_h_docs.md)


## E

### `ENGINE_CTRL`

```
#define DES_set_odd_parity DES_SET_ODD_PARITY
#define ENGINE_ctrl ENGINE_CTRL
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_CTRL_CMD`

```
#define ENGINE_ctrl ENGINE_CTRL
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
#define ENGINE_finish ENGINE_FINISH
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_FINISH`

```
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
#define ENGINE_finish ENGINE_FINISH
#define ENGINE_free ENGINE_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_FREE`

```
#define ENGINE_finish ENGINE_FINISH
#define ENGINE_free ENGINE_FREE
#define ENGINE_get_first ENGINE_GET_FIRST
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_GET_FIRST`

```
#define ENGINE_free ENGINE_FREE
#define ENGINE_get_first ENGINE_GET_FIRST
#define ENGINE_get_id ENGINE_GET_ID
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_GET_ID`

```
#define ENGINE_get_first ENGINE_GET_FIRST
#define ENGINE_get_id ENGINE_GET_ID
#define ENGINE_get_next ENGINE_GET_NEXT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_GET_NEXT`

```
#define ENGINE_get_id ENGINE_GET_ID
#define ENGINE_get_next ENGINE_GET_NEXT
#define ENGINE_init ENGINE_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_INIT`

```
#define ENGINE_get_next ENGINE_GET_NEXT
#define ENGINE_init ENGINE_INIT
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_LOAD_BUILTIN_ENGINES`

```
#define ENGINE_init ENGINE_INIT
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KE...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_LOAD_PRIVATE_KEY`

```
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KEY
#define ENGINE_set_default ENG...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_SET_DEFAULT`

```
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KEY
#define ENGINE_set_default ENGINE_SET_DEFAULT
#define ERR_clear_error ERR_CLEAR_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_ctrl`

```
#define DES_set_odd_parity DES_SET_ODD_PARITY
#define ENGINE_ctrl ENGINE_CTRL
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_ctrl_cmd`

```
#define ENGINE_ctrl ENGINE_CTRL
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
#define ENGINE_finish ENGINE_FINISH
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_finish`

```
#define ENGINE_ctrl_cmd ENGINE_CTRL_CMD
#define ENGINE_finish ENGINE_FINISH
#define ENGINE_free ENGINE_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_free`

```
#define ENGINE_finish ENGINE_FINISH
#define ENGINE_free ENGINE_FREE
#define ENGINE_get_first ENGINE_GET_FIRST
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_get_first`

```
#define ENGINE_free ENGINE_FREE
#define ENGINE_get_first ENGINE_GET_FIRST
#define ENGINE_get_id ENGINE_GET_ID
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_get_id`

```
#define ENGINE_get_first ENGINE_GET_FIRST
#define ENGINE_get_id ENGINE_GET_ID
#define ENGINE_get_next ENGINE_GET_NEXT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_get_next`

```
#define ENGINE_get_id ENGINE_GET_ID
#define ENGINE_get_next ENGINE_GET_NEXT
#define ENGINE_init ENGINE_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_init`

```
#define ENGINE_get_next ENGINE_GET_NEXT
#define ENGINE_init ENGINE_INIT
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_load_builtin_engines`

```
#define ENGINE_init ENGINE_INIT
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KE...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_load_private_key`

```
#define ENGINE_load_builtin_engines ENGINE_LOAD_BUILTIN_ENGINES
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KEY
#define ENGINE_set_default ENG...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ENGINE_set_default`

```
#define ENGINE_load_private_key ENGINE_LOAD_PRIVATE_KEY
#define ENGINE_set_default ENGINE_SET_DEFAULT
#define ERR_clear_error ERR_CLEAR_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_CLEAR_ERROR`

```
#define ENGINE_set_default ENGINE_SET_DEFAULT
#define ERR_clear_error ERR_CLEAR_ERROR
#define ERR_error_string ERR_ERROR_STRING
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_ERROR_STRING`

```
#define ERR_clear_error ERR_CLEAR_ERROR
#define ERR_error_string ERR_ERROR_STRING
#define ERR_error_string_n ERR_ERROR_STRING_N
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_ERROR_STRING_N`

```
#define ERR_error_string ERR_ERROR_STRING
#define ERR_error_string_n ERR_ERROR_STRING_N
#define ERR_free_strings ERR_FREE_STRINGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_FREE_STRINGS`

```
#define ERR_error_string_n ERR_ERROR_STRING_N
#define ERR_free_strings ERR_FREE_STRINGS
#define ERR_get_error ERR_GET_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_GET_ERROR`

```
#define ERR_free_strings ERR_FREE_STRINGS
#define ERR_get_error ERR_GET_ERROR
#define ERR_peek_error ERR_PEEK_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_PEEK_ERROR`

```
#define ERR_get_error ERR_GET_ERROR
#define ERR_peek_error ERR_PEEK_ERROR
#define ERR_remove_state ERR_REMOVE_STATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_REMOVE_STATE`

```
#define ERR_peek_error ERR_PEEK_ERROR
#define ERR_remove_state ERR_REMOVE_STATE
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_clear_error`

```
#define ENGINE_set_default ENGINE_SET_DEFAULT
#define ERR_clear_error ERR_CLEAR_ERROR
#define ERR_error_string ERR_ERROR_STRING
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_error_string`

```
#define ERR_clear_error ERR_CLEAR_ERROR
#define ERR_error_string ERR_ERROR_STRING
#define ERR_error_string_n ERR_ERROR_STRING_N
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_error_string_n`

```
#define ERR_error_string ERR_ERROR_STRING
#define ERR_error_string_n ERR_ERROR_STRING_N
#define ERR_free_strings ERR_FREE_STRINGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_free_strings`

```
#define ERR_error_string_n ERR_ERROR_STRING_N
#define ERR_free_strings ERR_FREE_STRINGS
#define ERR_get_error ERR_GET_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_get_error`

```
#define ERR_free_strings ERR_FREE_STRINGS
#define ERR_get_error ERR_GET_ERROR
#define ERR_peek_error ERR_PEEK_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_peek_error`

```
#define ERR_get_error ERR_GET_ERROR
#define ERR_peek_error ERR_PEEK_ERROR
#define ERR_remove_state ERR_REMOVE_STATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ERR_remove_state`

```
#define ERR_peek_error ERR_PEEK_ERROR
#define ERR_remove_state ERR_REMOVE_STATE
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_CLEANUP`

```
#define EVP_PKEY_free EVP_PKEY_FREE
#define EVP_cleanup EVP_CLEANUP
#define GENERAL_NAMES_free GENERAL_NAMES_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_PKEY_COPY_PARAMETERS`

```
#define ERR_remove_state ERR_REMOVE_STATE
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
#define EVP_PKEY_free EVP_PKEY_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_PKEY_FREE`

```
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
#define EVP_PKEY_free EVP_PKEY_FREE
#define EVP_cleanup EVP_CLEANUP
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_PKEY_copy_parameters`

```
#define ERR_remove_state ERR_REMOVE_STATE
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
#define EVP_PKEY_free EVP_PKEY_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_PKEY_free`

```
#define EVP_PKEY_copy_parameters EVP_PKEY_COPY_PARAMETERS
#define EVP_PKEY_free EVP_PKEY_FREE
#define EVP_cleanup EVP_CLEANUP
```

[↑ Back to docs](setup-vms_h_docs.md)

### `EVP_cleanup`

```
#define EVP_PKEY_free EVP_PKEY_FREE
#define EVP_cleanup EVP_CLEANUP
#define GENERAL_NAMES_free GENERAL_NAMES_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `each`

```
  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   *...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `else`

```
#   define decc_getpwuid DECC$__LONG_GID_GETPWUID
#else
#   if __INITIAL_POINTER_SIZE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `enc`

```
#endif
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `endif`

```
#pragma message disable dollarid
#endif

```

[↑ Back to docs](setup-vms_h_docs.md)

### `envvar`

```

static char *vms_getenv(const char *envvar)
{
```

[↑ Back to docs](setup-vms_h_docs.md)

### `error`

```
#define ENGINE_set_default ENGINE_SET_DEFAULT
#define ERR_clear_error ERR_CLEAR_ERROR
#define ERR_error_string ERR_ERROR_STRING
```

[↑ Back to docs](setup-vms_h_docs.md)

### `even`

```
  /* Do not do a free() for DEC C RTL builds, which should be used for */
  /* VMS 5.5-2 and later, even if using GCC */

```

[↑ Back to docs](setup-vms_h_docs.md)

### `evp`

```
#   endif
#   include <openssl/evp.h>
#   ifndef OpenSSL_add_all_algorithms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `exact`

```

/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)


## F

### `figuring`

```
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settings */
   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `filename`

```
#    undef CONF_modules_load_file
     static int CONF_modules_load_file(const char *filename,
                                       const char *appn...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `first`

```

  /* first use the DECC getenv() function */
  result = decc$getenv(envvar);
```

[↑ Back to docs](setup-vms_h_docs.md)

### `fix`

```
  /* Need to copy the structure returned */
  /* Since curl is only using pw_dir, no need to fix up */
  /* the pw_shell when running under Bash */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `flags`

```
                                       const char *appname,
                                       unsigned long flags) {
             return 1;
```

[↑ Back to docs](setup-vms_h_docs.md)

### `for`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `format`

```

  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `free`

```
  /* may do a malloc(2048) for each call to getenv(), so you will need   */
  /* to add a free(vms_path) */
  /* Do not do a free() for DEC C RTL buil...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `function`

```

  /* first use the DECC getenv() function */
  result = decc$getenv(envvar);
```

[↑ Back to docs](setup-vms_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)


## G

### `GCC`

```
  /* Do not do a free() for DEC C RTL builds, which should be used for */
  /* VMS 5.5-2 and later, even if using GCC */

```

[↑ Back to docs](setup-vms_h_docs.md)

### `GENERAL_NAMES_FREE`

```
#define EVP_cleanup EVP_CLEANUP
#define GENERAL_NAMES_free GENERAL_NAMES_FREE
#define i2d_X509_PUBKEY I2D_X509_PUBKEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `GENERAL_NAMES_free`

```
#define EVP_cleanup EVP_CLEANUP
#define GENERAL_NAMES_free GENERAL_NAMES_FREE
#define i2d_X509_PUBKEY I2D_X509_PUBKEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `GSS_SEAL`

```
#define USE_UPPERCASE_GSSAPI 1
#define gss_seal GSS_SEAL
#define gss_unseal GSS_UNSEAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `GSS_UNSEAL`

```
#define gss_seal GSS_SEAL
#define gss_unseal GSS_UNSEAL

```

[↑ Back to docs](setup-vms_h_docs.md)

### `generates`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `getenv`

```
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers for  */
/*                getenv(), getpwuid() and provide is_vms_shell()       ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `getpwuid`

```
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers for  */
/*                getenv(), getpwuid() and provide is_vms_shell()       ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `gss_seal`

```
#define USE_UPPERCASE_GSSAPI 1
#define gss_seal GSS_SEAL
#define gss_unseal GSS_UNSEAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `gss_unseal`

```
#define gss_seal GSS_SEAL
#define gss_unseal GSS_UNSEAL

```

[↑ Back to docs](setup-vms_h_docs.md)


## H

### `HAVE_NETDB_H`

```
/* AI_NUMERICHOST needed for IP V6 support in Curl */
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](setup-vms_h_docs.md)

### `HEADER_CURL_SETUP_VMS_H`

```
#ifndef HEADER_CURL_SETUP_VMS_H
#define HEADER_CURL_SETUP_VMS_H
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Hack`

```

/* Hack needed to support 64-bit builds, decc_getpwnam is 32-bit only */
#ifdef __DECC
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Hide`

```

/* Hide the stuff we are overriding */
#define getenv decc_getenv
```

[↑ Back to docs](setup-vms_h_docs.md)

### `has`

```
/* Need to include the headers first and then redefine */
/* that way a newer port will also work if some one has one */
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `headers`

```
/* Older VAX OpenSSL port defines these as Macros */
/* Need to include the headers first and then redefine */
/* that way a newer port will also work...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)


## I

### `I2D_X509_PUBKEY`

```
#define GENERAL_NAMES_free GENERAL_NAMES_FREE
#define i2d_X509_PUBKEY I2D_X509_PUBKEY
#define MD4_Final MD4_FINAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `I2T_ASN1_OBJECT`

```
#define d2i_PKCS12_fp D2I_PKCS12_FP
#define i2t_ASN1_OBJECT I2T_ASN1_OBJECT
#define sk_num SK_NUM
```

[↑ Back to docs](setup-vms_h_docs.md)

### `INFLATE`

```
#ifdef __VAX
#define inflate INFLATE
#define inflateEnd INFLATEEND
```

[↑ Back to docs](setup-vms_h_docs.md)

### `INFLATEEND`

```
#define inflate INFLATE
#define inflateEnd INFLATEEND
#define inflateInit2_ INFLATEINIT2_
```

[↑ Back to docs](setup-vms_h_docs.md)

### `INFLATEINIT2_`

```
#define inflateEnd INFLATEEND
#define inflateInit2_ INFLATEINIT2_
#define inflateInit_ INFLATEINIT_
```

[↑ Back to docs](setup-vms_h_docs.md)

### `INFLATEINIT_`

```
#define inflateInit2_ INFLATEINIT2_
#define inflateInit_ INFLATEINIT_
#define zlibVersion ZLIBVERSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ifdef`

```

#ifdef __DECC
#pragma message save
```

[↑ Back to docs](setup-vms_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SETUP_VMS_H
#define HEADER_CURL_SETUP_VMS_H
```

[↑ Back to docs](setup-vms_h_docs.md)

### `image`

```
/*                Also need upper case symbols for system services, and    */
/*                OpenSSL, and some Kerberos image                      ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `include`

```
#endif
#include <stdlib.h>
char *decc$getenv(const char *__name);
```

[↑ Back to docs](setup-vms_h_docs.md)

### `inflate`

```
#ifdef __VAX
#define inflate INFLATE
#define inflateEnd INFLATEEND
```

[↑ Back to docs](setup-vms_h_docs.md)

### `input`

```
#define UI_get0_user_data UI_GET0_USER_DATA
#define UI_get_input_flags UI_GET_INPUT_FLAGS
#define UI_get_string_type UI_GET_STRING_TYPE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `instead`

```
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settings */
   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `int`

```
#   if __INITIAL_POINTER_SIZE
#       pragma __pointer_size __save
#   endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `is_vms_shell`

```
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers for  */
/*                getenv(), getpwuid() and provide is_vms_shell()       ...
```

[↑ Back to docs](setup-vms_h_docs.md)


## J

### `JEM`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `just`

```
  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
  test_str = strpbrk(path, ":[<...
```

[↑ Back to docs](setup-vms_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Kerberos`

```
/*                Also need upper case symbols for system services, and    */
/*                OpenSSL, and some Kerberos image                      ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `key`

```
#define DES_ecb_encrypt DES_ECB_ENCRYPT
#define DES_set_key DES_SET_KEY
#define DES_set_odd_parity DES_SET_ODD_PARITY
```

[↑ Back to docs](setup-vms_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `later`

```
  /* Do not do a free() for DEC C RTL builds, which should be used for */
  /* VMS 5.5-2 and later, even if using GCC */

```

[↑ Back to docs](setup-vms_h_docs.md)

### `libraries`

```
/* Bug - VMS OpenSSL and Kerberos universal symbols are in uppercase only */
/* VMS libraries should have universal symbols in exact and uppercase */

```

[↑ Back to docs](setup-vms_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `long`

```

  if((long)unix_path <= 0) {
    /* We can not translate it, so return the original string */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `lower`

```

    /* Curl defines these to lower case and VAX needs them in upper case */
    /* So we need static routines */
```

[↑ Back to docs](setup-vms_h_docs.md)


## M

### `MD4_FINAL`

```
#define i2d_X509_PUBKEY I2D_X509_PUBKEY
#define MD4_Final MD4_FINAL
#define MD4_Init MD4_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD4_Final`

```
#define i2d_X509_PUBKEY I2D_X509_PUBKEY
#define MD4_Final MD4_FINAL
#define MD4_Init MD4_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD4_INIT`

```
#define MD4_Final MD4_FINAL
#define MD4_Init MD4_INIT
#define MD4_Update MD4_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD4_Init`

```
#define MD4_Final MD4_FINAL
#define MD4_Init MD4_INIT
#define MD4_Update MD4_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD4_UPDATE`

```
#define MD4_Init MD4_INIT
#define MD4_Update MD4_UPDATE
#define MD5_Final MD5_FINAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD4_Update`

```
#define MD4_Init MD4_INIT
#define MD4_Update MD4_UPDATE
#define MD5_Final MD5_FINAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_FINAL`

```
#define MD4_Update MD4_UPDATE
#define MD5_Final MD5_FINAL
#define MD5_Init MD5_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_Final`

```
#define MD4_Update MD4_UPDATE
#define MD5_Final MD5_FINAL
#define MD5_Init MD5_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_INIT`

```
#define MD5_Final MD5_FINAL
#define MD5_Init MD5_INIT
#define MD5_Update MD5_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_Init`

```
#define MD5_Final MD5_FINAL
#define MD5_Init MD5_INIT
#define MD5_Update MD5_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_UPDATE`

```
#define MD5_Init MD5_INIT
#define MD5_Update MD5_UPDATE
#define OPENSSL_add_all_algo_noconf OPENSSL_ADD_ALL_ALGO_NOCONF
```

[↑ Back to docs](setup-vms_h_docs.md)

### `MD5_Update`

```
#define MD5_Init MD5_INIT
#define MD5_Update MD5_UPDATE
#define OPENSSL_add_all_algo_noconf OPENSSL_ADD_ALL_ALGO_NOCONF
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Macros`

```

/* Older VAX OpenSSL port defines these as Macros */
/* Need to include the headers first and then redefine */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `macro`

```
#endif
/* Need this to stop a macro redefinition error */
#if OPENSSL_VERSION_NUMBER < 0x00907000L
```

[↑ Back to docs](setup-vms_h_docs.md)

### `malloc`

```
  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   *...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `message`

```
#ifdef __DECC
#pragma message save
#pragma message disable dollarid
```

[↑ Back to docs](setup-vms_h_docs.md)

### `missing`

```
#  ifdef VMS_OLD_SSL
  /* Ancient OpenSSL on VAX/VMS missing this constant */
#    define CONF_MFLAGS_IGNORE_MISSING_FILE 0x10
```

[↑ Back to docs](setup-vms_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `my_passwd`

```
{
  struct passwd *my_passwd;

```

[↑ Back to docs](setup-vms_h_docs.md)


## N

### `Need`

```

  /* Need to copy the structure returned */
  /* Since curl is only using pw_dir, no need to fix up */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `need`

```
/*                getenv(), getpwuid() and provide is_vms_shell()          */
/*                Also need upper case symbols for system services, and ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `needed`

```
/* Translate the path, but only if the path is a VMS file specification */
/* The translation is usually only needed for older versions of VMS */
stat...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `needs`

```

/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#ifndef AI_NUMERICHOST
```

[↑ Back to docs](setup-vms_h_docs.md)

### `newer`

```
/* Need to include the headers first and then redefine */
/* that way a newer port will also work if some one has one */
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `noop`

```
    /* VMS platforms, so instead of figuring out the pointer settings */
    /* Change it to a noop */
#   define vms_translate_path(__path) __path
```

[↑ Back to docs](setup-vms_h_docs.md)

### `not`

```

  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `note`

```

  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `now`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)


## O

### `OPENSSL_ADD_ALL_ALGORITHMS`

```
#   ifndef OpenSSL_add_all_algorithms
#       define OpenSSL_add_all_algorithms OPENSSL_ADD_ALL_ALGORITHMS
        void OPENSSL_ADD_ALL_ALGORITHMS(voi...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_ADD_ALL_ALGO_NOCONF`

```
#define MD5_Update MD5_UPDATE
#define OPENSSL_add_all_algo_noconf OPENSSL_ADD_ALL_ALGO_NOCONF
#ifndef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_LOAD_BUILTIN_MODULES`

```
#ifndef __VAX
#define OPENSSL_load_builtin_modules OPENSSL_LOAD_BUILTIN_MODULES
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_NO_SHA256`

```
#ifdef __VAX
#define OPENSSL_NO_SHA256
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_VERSION_NUMBER`

```

#   if (OPENSSL_VERSION_NUMBER < 0x00907001L)
#       define des_set_odd_parity DES_SET_ODD_PARITY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_add_all_algo_noconf`

```
#define MD5_Update MD5_UPDATE
#define OPENSSL_add_all_algo_noconf OPENSSL_ADD_ALL_ALGO_NOCONF
#ifndef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OPENSSL_load_builtin_modules`

```
#ifndef __VAX
#define OPENSSL_load_builtin_modules OPENSSL_LOAD_BUILTIN_MODULES
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Older`

```

/* Older VAX OpenSSL port defines these as Macros */
/* Need to include the headers first and then redefine */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OpenSSL`

```
/*                Also need upper case symbols for system services, and    */
/*                OpenSSL, and some Kerberos image                      ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `OpenSSL_add_all_algorithms`

```
#   include <openssl/evp.h>
#   ifndef OpenSSL_add_all_algorithms
#       define OpenSSL_add_all_algorithms OPENSSL_ADD_ALL_ALGORITHMS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `older`

```
/* Translate the path, but only if the path is a VMS file specification */
/* The translation is usually only needed for older versions of VMS */
stat...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `one`

```

  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `only`

```
/*                                                                         */
/* JEM, 12/30/12, VMS now generates config.h, so only define wrappers fo...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `openssl`

```
#   endif
#   include <openssl/evp.h>
#   ifndef OpenSSL_add_all_algorithms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)

### `original`

```
  if((int)unix_path <= 0) {
    /* We can not translate it, so return the original string */
    return (char *)path;
```

[↑ Back to docs](setup-vms_h_docs.md)

### `out`

```
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settings */
   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `output`

```
        static void des_ecb_encrypt(const_des_cblock *input,
                                    des_cblock *output,
                                 ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `overriding`

```

/* Hide the stuff we are overriding */
#define getenv decc_getenv
```

[↑ Back to docs](setup-vms_h_docs.md)


## P

### `PATH`

```
  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
  test_str = strpbrk(path, ":[<...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PEM_READ_X509`

```
#endif
#define PEM_read_X509 PEM_READ_X509
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PEM_WRITE_BIO_X509`

```
#define PEM_read_X509 PEM_READ_X509
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
#define PKCS12_PBE_add PKCS12_PBE_ADD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PEM_read_X509`

```
#endif
#define PEM_read_X509 PEM_READ_X509
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PEM_write_bio_X509`

```
#define PEM_read_X509 PEM_READ_X509
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
#define PKCS12_PBE_add PKCS12_PBE_ADD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_FREE`

```
#define PKCS12_PBE_add PKCS12_PBE_ADD
#define PKCS12_free PKCS12_FREE
#define PKCS12_parse PKCS12_PARSE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_PARSE`

```
#define PKCS12_free PKCS12_FREE
#define PKCS12_parse PKCS12_PARSE
#define RAND_add RAND_ADD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_PBE_ADD`

```
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
#define PKCS12_PBE_add PKCS12_PBE_ADD
#define PKCS12_free PKCS12_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_PBE_add`

```
#define PEM_write_bio_X509 PEM_WRITE_BIO_X509
#define PKCS12_PBE_add PKCS12_PBE_ADD
#define PKCS12_free PKCS12_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_free`

```
#define PKCS12_PBE_add PKCS12_PBE_ADD
#define PKCS12_free PKCS12_FREE
#define PKCS12_parse PKCS12_PARSE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `PKCS12_parse`

```
#define PKCS12_free PKCS12_FREE
#define PKCS12_parse PKCS12_PARSE
#define RAND_add RAND_ADD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `passwd`

```

    struct passwd *decc_getpwuid(uid_t uid);

```

[↑ Back to docs](setup-vms_h_docs.md)

### `path`

```
#   if __INITIAL_POINTER_SIZE == 32
/* Translate the path, but only if the path is a VMS file specification */
/* The translation is usually only need...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `platforms`

```
    /* VMS translate path is actually not needed on the current 64 bit */
    /* VMS platforms, so instead of figuring out the pointer settings */
   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `pointer`

```
#   if __INITIAL_POINTER_SIZE
#       pragma __pointer_size __save
#   endif
```

[↑ Back to docs](setup-vms_h_docs.md)

### `port`

```

  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   ...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `pragma`

```
#ifdef __DECC
#pragma message save
#pragma message disable dollarid
```

[↑ Back to docs](setup-vms_h_docs.md)


## Q

### `QIOW`

```
#define sys$dassgn SYS$DASSGN
#define sys$qiow SYS$QIOW

```

[↑ Back to docs](setup-vms_h_docs.md)


## R

### `RAND_ADD`

```
#define PKCS12_parse PKCS12_PARSE
#define RAND_add RAND_ADD
#define RAND_bytes RAND_BYTES
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_BYTES`

```
#define RAND_add RAND_ADD
#define RAND_bytes RAND_BYTES
#define RAND_file_name RAND_FILE_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_FILE_NAME`

```
#define RAND_bytes RAND_BYTES
#define RAND_file_name RAND_FILE_NAME
#define RAND_load_file RAND_LOAD_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_LOAD_FILE`

```
#define RAND_file_name RAND_FILE_NAME
#define RAND_load_file RAND_LOAD_FILE
#define RAND_status RAND_STATUS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_STATUS`

```
#define RAND_load_file RAND_LOAD_FILE
#define RAND_status RAND_STATUS
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_add`

```
#define PKCS12_parse PKCS12_PARSE
#define RAND_add RAND_ADD
#define RAND_bytes RAND_BYTES
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_bytes`

```
#define RAND_add RAND_ADD
#define RAND_bytes RAND_BYTES
#define RAND_file_name RAND_FILE_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_file_name`

```
#define RAND_bytes RAND_BYTES
#define RAND_file_name RAND_FILE_NAME
#define RAND_load_file RAND_LOAD_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_load_file`

```
#define RAND_file_name RAND_FILE_NAME
#define RAND_load_file RAND_LOAD_FILE
#define RAND_status RAND_STATUS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RAND_status`

```
#define RAND_load_file RAND_LOAD_FILE
#define RAND_status RAND_STATUS
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `RTL`

```

  /* note that if you backport this to use VAX C RTL, that the VAX C RTL */
  /* may do a malloc(2048) for each call to getenv(), so you will need   ...
```

[↑ Back to docs](setup-vms_h_docs.md)


## S

### `SHA256_FINAL`

```
#endif
#define SHA256_Final SHA256_FINAL
#define SHA256_Init SHA256_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SHA256_Final`

```
#endif
#define SHA256_Final SHA256_FINAL
#define SHA256_Init SHA256_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SHA256_INIT`

```
#define SHA256_Final SHA256_FINAL
#define SHA256_Init SHA256_INIT
#define SHA256_Update SHA256_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SHA256_Init`

```
#define SHA256_Final SHA256_FINAL
#define SHA256_Init SHA256_INIT
#define SHA256_Update SHA256_UPDATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SHA256_UPDATE`

```
#define SHA256_Init SHA256_INIT
#define SHA256_Update SHA256_UPDATE

```

[↑ Back to docs](setup-vms_h_docs.md)

### `SHA256_Update`

```
#define SHA256_Init SHA256_INIT
#define SHA256_Update SHA256_UPDATE

```

[↑ Back to docs](setup-vms_h_docs.md)

### `SK_NUM`

```
#define i2t_ASN1_OBJECT I2T_ASN1_OBJECT
#define sk_num SK_NUM
#define sk_pop SK_POP
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SK_POP`

```
#define sk_num SK_NUM
#define sk_pop SK_POP
#define sk_pop_free SK_POP_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SK_POP_FREE`

```
#define sk_pop SK_POP
#define sk_pop_free SK_POP_FREE
#define sk_value SK_VALUE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SK_VALUE`

```
#define sk_pop_free SK_POP_FREE
#define sk_value SK_VALUE
#ifdef __VAX
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLEAY`

```
#define SSL_write SSL_WRITE
#define SSLeay SSLEAY
#define SSLv23_client_method SSLV23_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLV23_CLIENT_METHOD`

```
#define SSLeay SSLEAY
#define SSLv23_client_method SSLV23_CLIENT_METHOD
#define SSLv3_client_method SSLV3_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLV3_CLIENT_METHOD`

```
#define SSLv23_client_method SSLV23_CLIENT_METHOD
#define SSLv3_client_method SSLV3_CLIENT_METHOD
#define TLSv1_client_method TLSV1_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CIPHER_GET_NAME`

```
#define RAND_status RAND_STATUS
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CIPHER_get_name`

```
#define RAND_status RAND_STATUS
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CONNECT`

```
#define SSL_SESSION_free SSL_SESSION_FREE
#define SSL_connect SSL_CONNECT
#define SSL_free SSL_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_ADD_CLIENT_CA`

```
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTR...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_CALLBACK_CTRL`

```
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTRL
#define SSL_CTX_check_private_key SSL_CTX_CHEC...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_CHECK_PRIVATE_KEY`

```
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTRL
#define SSL_CTX_check_private_key SSL_CTX_CHECK_PRIVATE_KEY
#define SSL_CTX_ctrl SSL_CTX_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_CTRL`

```
#define SSL_CTX_check_private_key SSL_CTX_CHECK_PRIVATE_KEY
#define SSL_CTX_ctrl SSL_CTX_CTRL
#define SSL_CTX_free SSL_CTX_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_FREE`

```
#define SSL_CTX_ctrl SSL_CTX_CTRL
#define SSL_CTX_free SSL_CTX_FREE
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_GET_CERT_STORE`

```
#define SSL_CTX_free SSL_CTX_FREE
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCA...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_LOAD_VERIFY_LOCATIONS`

```
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCATIONS
#define SSL_CTX_new SSL_CTX_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_NEW`

```
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCATIONS
#define SSL_CTX_new SSL_CTX_NEW
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_SET_CIPHER_LIST`

```
#define SSL_CTX_new SSL_CTX_NEW
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER_LIST
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_SET_DEFAULT_PASSWD_CB`

```
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB_UD
#define SSL_CTX_set_default_passwd_cb SSL_CTX_SET_DEFAULT_PASSWD_CB
#define SSL_CTX_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_SET_DEF_PASSWD_CB_UD`

```
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER_LIST
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB_UD
#define SSL_CTX_set_default_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_SET_MSG_CALLBACK`

```
#define SSL_CTX_set_default_passwd_cb SSL_CTX_SET_DEFAULT_PASSWD_CB
#define SSL_CTX_set_msg_callback SSL_CTX_SET_MSG_CALLBACK
#define SSL_CTX_set_veri...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_SET_VERIFY`

```
#define SSL_CTX_set_msg_callback SSL_CTX_SET_MSG_CALLBACK
#define SSL_CTX_set_verify SSL_CTX_SET_VERIFY
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_USE_CERTIFICATE`

```
#define SSL_CTX_use_cert_chain_file SSL_CTX_USE_CERT_CHAIN_FILE
#define SSL_CTX_use_certificate SSL_CTX_USE_CERTIFICATE
#define SSL_CTX_use_certificat...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_USE_CERTIFICATE_FILE`

```
#define SSL_CTX_use_certificate SSL_CTX_USE_CERTIFICATE
#define SSL_CTX_use_certificate_file SSL_CTX_USE_CERTIFICATE_FILE
#define SSL_SESSION_free SSL...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_USE_CERT_CHAIN_FILE`

```
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PRIVATEKEY_FILE
#define SSL_CTX_use_cert_chain_file SSL_CTX_USE_CERT_CHAIN_FILE
#define SSL_CTX_use_ce...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_USE_PRIVATEKEY`

```
#define SSL_CTX_set_verify SSL_CTX_SET_VERIFY
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRIVATEKEY
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PR...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_USE_PRIVATEKEY_FILE`

```
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRIVATEKEY
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PRIVATEKEY_FILE
#define SSL_CTX_use_cert_chain_f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_add_client_CA`

```
#define SSL_CIPHER_get_name SSL_CIPHER_GET_NAME
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTR...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_callback_ctrl`

```
#define SSL_CTX_add_client_CA SSL_CTX_ADD_CLIENT_CA
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTRL
#define SSL_CTX_check_private_key SSL_CTX_CHEC...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_check_private_key`

```
#define SSL_CTX_callback_ctrl SSL_CTX_CALLBACK_CTRL
#define SSL_CTX_check_private_key SSL_CTX_CHECK_PRIVATE_KEY
#define SSL_CTX_ctrl SSL_CTX_CTRL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_ctrl`

```
#define SSL_CTX_check_private_key SSL_CTX_CHECK_PRIVATE_KEY
#define SSL_CTX_ctrl SSL_CTX_CTRL
#define SSL_CTX_free SSL_CTX_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_free`

```
#define SSL_CTX_ctrl SSL_CTX_CTRL
#define SSL_CTX_free SSL_CTX_FREE
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_get_cert_store`

```
#define SSL_CTX_free SSL_CTX_FREE
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCA...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_load_verify_locations`

```
#define SSL_CTX_get_cert_store SSL_CTX_GET_CERT_STORE
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCATIONS
#define SSL_CTX_new SSL_CTX_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_new`

```
#define SSL_CTX_load_verify_locations SSL_CTX_LOAD_VERIFY_LOCATIONS
#define SSL_CTX_new SSL_CTX_NEW
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_set_cipher_list`

```
#define SSL_CTX_new SSL_CTX_NEW
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER_LIST
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_set_def_passwd_cb_ud`

```
#define SSL_CTX_set_cipher_list SSL_CTX_SET_CIPHER_LIST
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB_UD
#define SSL_CTX_set_default_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_set_default_passwd_cb`

```
#define SSL_CTX_set_def_passwd_cb_ud SSL_CTX_SET_DEF_PASSWD_CB_UD
#define SSL_CTX_set_default_passwd_cb SSL_CTX_SET_DEFAULT_PASSWD_CB
#define SSL_CTX_...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_set_msg_callback`

```
#define SSL_CTX_set_default_passwd_cb SSL_CTX_SET_DEFAULT_PASSWD_CB
#define SSL_CTX_set_msg_callback SSL_CTX_SET_MSG_CALLBACK
#define SSL_CTX_set_veri...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_set_verify`

```
#define SSL_CTX_set_msg_callback SSL_CTX_SET_MSG_CALLBACK
#define SSL_CTX_set_verify SSL_CTX_SET_VERIFY
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_use_PrivateKey`

```
#define SSL_CTX_set_verify SSL_CTX_SET_VERIFY
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRIVATEKEY
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PR...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_use_PrivateKey_file`

```
#define SSL_CTX_use_PrivateKey SSL_CTX_USE_PRIVATEKEY
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PRIVATEKEY_FILE
#define SSL_CTX_use_cert_chain_f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_use_cert_chain_file`

```
#define SSL_CTX_use_PrivateKey_file SSL_CTX_USE_PRIVATEKEY_FILE
#define SSL_CTX_use_cert_chain_file SSL_CTX_USE_CERT_CHAIN_FILE
#define SSL_CTX_use_ce...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_use_certificate`

```
#define SSL_CTX_use_cert_chain_file SSL_CTX_USE_CERT_CHAIN_FILE
#define SSL_CTX_use_certificate SSL_CTX_USE_CERTIFICATE
#define SSL_CTX_use_certificat...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_CTX_use_certificate_file`

```
#define SSL_CTX_use_certificate SSL_CTX_USE_CERTIFICATE
#define SSL_CTX_use_certificate_file SSL_CTX_USE_CERTIFICATE_FILE
#define SSL_SESSION_free SSL...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_FREE`

```
#define SSL_connect SSL_CONNECT
#define SSL_free SSL_FREE
#define SSL_get1_session SSL_GET1_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET1_SESSION`

```
#define SSL_free SSL_FREE
#define SSL_get1_session SSL_GET1_SESSION
#define SSL_get_certificate SSL_GET_CERTIFICATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_CERTIFICATE`

```
#define SSL_get1_session SSL_GET1_SESSION
#define SSL_get_certificate SSL_GET_CERTIFICATE
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_CURRENT_CIPHER`

```
#define SSL_get_certificate SSL_GET_CERTIFICATE
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
#define SSL_get_error SSL_GET_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_ERROR`

```
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
#define SSL_get_error SSL_GET_ERROR
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_PEER_CERTIFICATE`

```
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
#define SSL_get_privatekey SSL_GET_P...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_PEER_CERT_CHAIN`

```
#define SSL_get_error SSL_GET_ERROR
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_PRIVATEKEY`

```
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
#define SSL_get_privatekey SSL_GET_PRIVATEKEY
#define SSL_get_session SSL_GET_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_SESSION`

```
#define SSL_get_privatekey SSL_GET_PRIVATEKEY
#define SSL_get_session SSL_GET_SESSION
#define SSL_get_shutdown SSL_GET_SHUTDOWN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_SHUTDOWN`

```
#define SSL_get_session SSL_GET_SESSION
#define SSL_get_shutdown SSL_GET_SHUTDOWN
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_GET_VERIFY_RESULT`

```
#define SSL_get_shutdown SSL_GET_SHUTDOWN
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
#define SSL_library_init SSL_LIBRARY_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_LIBRARY_INIT`

```
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
#define SSL_library_init SSL_LIBRARY_INIT
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_LOAD_ERROR_STRINGS`

```
#define SSL_library_init SSL_LIBRARY_INIT
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
#define SSL_new SSL_NEW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_NEW`

```
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
#define SSL_new SSL_NEW
#define SSL_peek SSL_PEEK
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_PEEK`

```
#define SSL_new SSL_NEW
#define SSL_peek SSL_PEEK
#define SSL_pending SSL_PENDING
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_PENDING`

```
#define SSL_peek SSL_PEEK
#define SSL_pending SSL_PENDING
#define SSL_read SSL_READ
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_READ`

```
#define SSL_pending SSL_PENDING
#define SSL_read SSL_READ
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SESSION_FREE`

```
#define SSL_CTX_use_certificate_file SSL_CTX_USE_CERTIFICATE_FILE
#define SSL_SESSION_free SSL_SESSION_FREE
#define SSL_connect SSL_CONNECT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SESSION_free`

```
#define SSL_CTX_use_certificate_file SSL_CTX_USE_CERTIFICATE_FILE
#define SSL_SESSION_free SSL_SESSION_FREE
#define SSL_connect SSL_CONNECT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SET_CONNECT_STATE`

```
#define SSL_read SSL_READ
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
#define SSL_set_fd SSL_SET_FD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SET_FD`

```
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
#define SSL_set_fd SSL_SET_FD
#define SSL_set_session SSL_SET_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SET_SESSION`

```
#define SSL_set_fd SSL_SET_FD
#define SSL_set_session SSL_SET_SESSION
#define SSL_shutdown SSL_SHUTDOWN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_SHUTDOWN`

```
#define SSL_set_session SSL_SET_SESSION
#define SSL_shutdown SSL_SHUTDOWN
#define SSL_version SSL_VERSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_VERSION`

```
#define SSL_shutdown SSL_SHUTDOWN
#define SSL_version SSL_VERSION
#define SSL_write SSL_WRITE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_WRITE`

```
#define SSL_version SSL_VERSION
#define SSL_write SSL_WRITE
#define SSLeay SSLEAY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_connect`

```
#define SSL_SESSION_free SSL_SESSION_FREE
#define SSL_connect SSL_CONNECT
#define SSL_free SSL_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_free`

```
#define SSL_connect SSL_CONNECT
#define SSL_free SSL_FREE
#define SSL_get1_session SSL_GET1_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get1_session`

```
#define SSL_free SSL_FREE
#define SSL_get1_session SSL_GET1_SESSION
#define SSL_get_certificate SSL_GET_CERTIFICATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_certificate`

```
#define SSL_get1_session SSL_GET1_SESSION
#define SSL_get_certificate SSL_GET_CERTIFICATE
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_current_cipher`

```
#define SSL_get_certificate SSL_GET_CERTIFICATE
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
#define SSL_get_error SSL_GET_ERROR
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_error`

```
#define SSL_get_current_cipher SSL_GET_CURRENT_CIPHER
#define SSL_get_error SSL_GET_ERROR
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_peer_cert_chain`

```
#define SSL_get_error SSL_GET_ERROR
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_peer_certificate`

```
#define SSL_get_peer_cert_chain SSL_GET_PEER_CERT_CHAIN
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
#define SSL_get_privatekey SSL_GET_P...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_privatekey`

```
#define SSL_get_peer_certificate SSL_GET_PEER_CERTIFICATE
#define SSL_get_privatekey SSL_GET_PRIVATEKEY
#define SSL_get_session SSL_GET_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_session`

```
#define SSL_get_privatekey SSL_GET_PRIVATEKEY
#define SSL_get_session SSL_GET_SESSION
#define SSL_get_shutdown SSL_GET_SHUTDOWN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_shutdown`

```
#define SSL_get_session SSL_GET_SESSION
#define SSL_get_shutdown SSL_GET_SHUTDOWN
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_get_verify_result`

```
#define SSL_get_shutdown SSL_GET_SHUTDOWN
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
#define SSL_library_init SSL_LIBRARY_INIT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_library_init`

```
#define SSL_get_verify_result SSL_GET_VERIFY_RESULT
#define SSL_library_init SSL_LIBRARY_INIT
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_load_error_strings`

```
#define SSL_library_init SSL_LIBRARY_INIT
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
#define SSL_new SSL_NEW
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_new`

```
#define SSL_load_error_strings SSL_LOAD_ERROR_STRINGS
#define SSL_new SSL_NEW
#define SSL_peek SSL_PEEK
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_peek`

```
#define SSL_new SSL_NEW
#define SSL_peek SSL_PEEK
#define SSL_pending SSL_PENDING
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_pending`

```
#define SSL_peek SSL_PEEK
#define SSL_pending SSL_PENDING
#define SSL_read SSL_READ
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_read`

```
#define SSL_pending SSL_PENDING
#define SSL_read SSL_READ
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_set_connect_state`

```
#define SSL_read SSL_READ
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
#define SSL_set_fd SSL_SET_FD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_set_fd`

```
#define SSL_set_connect_state SSL_SET_CONNECT_STATE
#define SSL_set_fd SSL_SET_FD
#define SSL_set_session SSL_SET_SESSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_set_session`

```
#define SSL_set_fd SSL_SET_FD
#define SSL_set_session SSL_SET_SESSION
#define SSL_shutdown SSL_SHUTDOWN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_shutdown`

```
#define SSL_set_session SSL_SET_SESSION
#define SSL_shutdown SSL_SHUTDOWN
#define SSL_version SSL_VERSION
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_version`

```
#define SSL_shutdown SSL_SHUTDOWN
#define SSL_version SSL_VERSION
#define SSL_write SSL_WRITE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSL_write`

```
#define SSL_version SSL_VERSION
#define SSL_write SSL_WRITE
#define SSLeay SSLEAY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLeay`

```
#define SSL_write SSL_WRITE
#define SSLeay SSLEAY
#define SSLv23_client_method SSLV23_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLv23_client_method`

```
#define SSLeay SSLEAY
#define SSLv23_client_method SSLV23_CLIENT_METHOD
#define SSLv3_client_method SSLV3_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SSLv3_client_method`

```
#define SSLv23_client_method SSLV23_CLIENT_METHOD
#define SSLv3_client_method SSLV3_CLIENT_METHOD
#define TLSv1_client_method TLSV1_CLIENT_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `SYS`

```
/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
#define sys$dassgn SYS$DASSGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `See`

```

  /* See if the result is in VMS format, if not, we are done */
  /* Assume that this is a PATH, not just some data */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Since`

```
  /* Need to copy the structure returned */
  /* Since curl is only using pw_dir, no need to fix up */
  /* the pw_shell when running under Bash */
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setup-vms_h_docs.md)


## T

### `TLSV1_CLIENT_METHOD`

```
#define SSLv3_client_method SSLV3_CLIENT_METHOD
#define TLSv1_client_method TLSV1_CLIENT_METHOD
#define UI_create_method UI_CREATE_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `TLSv1_client_method`

```
#define SSLv3_client_method SSLV3_CLIENT_METHOD
#define TLSv1_client_method TLSV1_CLIENT_METHOD
#define UI_create_method UI_CREATE_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setup-vms_h_docs.md)

### `Translate`

```
#   if __INITIAL_POINTER_SIZE == 32
/* Translate the path, but only if the path is a VMS file specification */
/* The translation is usually only need...
```

[↑ Back to docs](setup-vms_h_docs.md)


## U

### `UI_CREATE_METHOD`

```
#define TLSv1_client_method TLSV1_CLIENT_METHOD
#define UI_create_method UI_CREATE_METHOD
#define UI_destroy_method UI_DESTROY_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_DESTROY_METHOD`

```
#define UI_create_method UI_CREATE_METHOD
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_get0_user_data UI_GET0_USER_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_GET0_USER_DATA`

```
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_get0_user_data UI_GET0_USER_DATA
#define UI_get_input_flags UI_GET_INPUT_FLAGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_GET_INPUT_FLAGS`

```
#define UI_get0_user_data UI_GET0_USER_DATA
#define UI_get_input_flags UI_GET_INPUT_FLAGS
#define UI_get_string_type UI_GET_STRING_TYPE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_GET_STRING_TYPE`

```
#define UI_get_input_flags UI_GET_INPUT_FLAGS
#define UI_get_string_type UI_GET_STRING_TYPE
#define UI_create_method UI_CREATE_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_GET_CLOSER`

```
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_method_get_closer UI_METHOD_GET_CLOSER
#define UI_method_get_opener UI_METHOD_GET_OPENER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_GET_OPENER`

```
#define UI_method_get_closer UI_METHOD_GET_CLOSER
#define UI_method_get_opener UI_METHOD_GET_OPENER
#define UI_method_get_reader UI_METHOD_GET_READER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_GET_READER`

```
#define UI_method_get_opener UI_METHOD_GET_OPENER
#define UI_method_get_reader UI_METHOD_GET_READER
#define UI_method_get_writer UI_METHOD_GET_WRITER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_GET_WRITER`

```
#define UI_method_get_reader UI_METHOD_GET_READER
#define UI_method_get_writer UI_METHOD_GET_WRITER
#define UI_method_set_closer UI_METHOD_SET_CLOSER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_SET_CLOSER`

```
#define UI_method_get_writer UI_METHOD_GET_WRITER
#define UI_method_set_closer UI_METHOD_SET_CLOSER
#define UI_method_set_opener UI_METHOD_SET_OPENER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_SET_OPENER`

```
#define UI_method_set_closer UI_METHOD_SET_CLOSER
#define UI_method_set_opener UI_METHOD_SET_OPENER
#define UI_method_set_reader UI_METHOD_SET_READER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_SET_READER`

```
#define UI_method_set_opener UI_METHOD_SET_OPENER
#define UI_method_set_reader UI_METHOD_SET_READER
#define UI_method_set_writer UI_METHOD_SET_WRITER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_METHOD_SET_WRITER`

```
#define UI_method_set_reader UI_METHOD_SET_READER
#define UI_method_set_writer UI_METHOD_SET_WRITER
#define UI_OpenSSL UI_OPENSSL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_OPENSSL`

```
#define UI_method_set_writer UI_METHOD_SET_WRITER
#define UI_OpenSSL UI_OPENSSL
#define UI_set_result UI_SET_RESULT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_OpenSSL`

```
#define UI_method_set_writer UI_METHOD_SET_WRITER
#define UI_OpenSSL UI_OPENSSL
#define UI_set_result UI_SET_RESULT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_SET_RESULT`

```
#define UI_OpenSSL UI_OPENSSL
#define UI_set_result UI_SET_RESULT
#define X509V3_EXT_print X509V3_EXT_PRINT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_create_method`

```
#define TLSv1_client_method TLSV1_CLIENT_METHOD
#define UI_create_method UI_CREATE_METHOD
#define UI_destroy_method UI_DESTROY_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_destroy_method`

```
#define UI_create_method UI_CREATE_METHOD
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_get0_user_data UI_GET0_USER_DATA
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_get0_user_data`

```
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_get0_user_data UI_GET0_USER_DATA
#define UI_get_input_flags UI_GET_INPUT_FLAGS
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_get_input_flags`

```
#define UI_get0_user_data UI_GET0_USER_DATA
#define UI_get_input_flags UI_GET_INPUT_FLAGS
#define UI_get_string_type UI_GET_STRING_TYPE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_get_string_type`

```
#define UI_get_input_flags UI_GET_INPUT_FLAGS
#define UI_get_string_type UI_GET_STRING_TYPE
#define UI_create_method UI_CREATE_METHOD
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_get_closer`

```
#define UI_destroy_method UI_DESTROY_METHOD
#define UI_method_get_closer UI_METHOD_GET_CLOSER
#define UI_method_get_opener UI_METHOD_GET_OPENER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_get_opener`

```
#define UI_method_get_closer UI_METHOD_GET_CLOSER
#define UI_method_get_opener UI_METHOD_GET_OPENER
#define UI_method_get_reader UI_METHOD_GET_READER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_get_reader`

```
#define UI_method_get_opener UI_METHOD_GET_OPENER
#define UI_method_get_reader UI_METHOD_GET_READER
#define UI_method_get_writer UI_METHOD_GET_WRITER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_get_writer`

```
#define UI_method_get_reader UI_METHOD_GET_READER
#define UI_method_get_writer UI_METHOD_GET_WRITER
#define UI_method_set_closer UI_METHOD_SET_CLOSER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_set_closer`

```
#define UI_method_get_writer UI_METHOD_GET_WRITER
#define UI_method_set_closer UI_METHOD_SET_CLOSER
#define UI_method_set_opener UI_METHOD_SET_OPENER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_set_opener`

```
#define UI_method_set_closer UI_METHOD_SET_CLOSER
#define UI_method_set_opener UI_METHOD_SET_OPENER
#define UI_method_set_reader UI_METHOD_SET_READER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_set_reader`

```
#define UI_method_set_opener UI_METHOD_SET_OPENER
#define UI_method_set_reader UI_METHOD_SET_READER
#define UI_method_set_writer UI_METHOD_SET_WRITER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_method_set_writer`

```
#define UI_method_set_reader UI_METHOD_SET_READER
#define UI_method_set_writer UI_METHOD_SET_WRITER
#define UI_OpenSSL UI_OPENSSL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `UI_set_result`

```
#define UI_OpenSSL UI_OPENSSL
#define UI_set_result UI_SET_RESULT
#define X509V3_EXT_print X509V3_EXT_PRINT
```

[↑ Back to docs](setup-vms_h_docs.md)

### `USE_IPV6`

```
#ifndef AI_NUMERICHOST
#ifdef USE_IPV6
#undef USE_IPV6
```

[↑ Back to docs](setup-vms_h_docs.md)

### `USE_UPPERCASE_GSSAPI`

```

#define USE_UPPERCASE_GSSAPI 1
#define gss_seal GSS_SEAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `USE_UPPERCASE_KRBAPI`

```

#define USE_UPPERCASE_KRBAPI 1

```

[↑ Back to docs](setup-vms_h_docs.md)


## V

### `VAX`

```

/* VAX needs these in upper case when compiling exact case */
#define sys$assign SYS$ASSIGN
```

[↑ Back to docs](setup-vms_h_docs.md)

### `VMS`

```
#ifndef HEADER_CURL_SETUP_VMS_H
#define HEADER_CURL_SETUP_VMS_H
```

[↑ Back to docs](setup-vms_h_docs.md)

### `VMS_OLD_SSL`

```
#ifdef __VAX
#  ifdef VMS_OLD_SSL
  /* Ancient OpenSSL on VAX/VMS missing this constant */
```

[↑ Back to docs](setup-vms_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-vms_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setup-vms_h_docs.md)


## X

### `X509V3_EXT_PRINT`

```
#define UI_set_result UI_SET_RESULT
#define X509V3_EXT_print X509V3_EXT_PRINT
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509V3_EXT_print`

```
#define UI_set_result UI_SET_RESULT
#define X509V3_EXT_print X509V3_EXT_PRINT
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_CHECK_ISSUED`

```
#define X509_STORE_set_flags X509_STORE_SET_FLAGS
#define X509_check_issued X509_CHECK_ISSUED
#define X509_free X509_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_GET_CRITICAL`

```
#define X509V3_EXT_print X509V3_EXT_PRINT
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
#define X509_EXTENSION_get_data X509_EXTENSI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_GET_DATA`

```
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
#define X509_EXTENSION_get_data X509_EXTENSION_GET_DATA
#define X509_EXTENSION_get_obj...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_GET_OBJECT`

```
#define X509_EXTENSION_get_data X509_EXTENSION_GET_DATA
#define X509_EXTENSION_get_object X509_EXTENSION_GET_OBJECT
#define X509_LOOKUP_file X509_LOOK...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_get_critical`

```
#define X509V3_EXT_print X509V3_EXT_PRINT
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
#define X509_EXTENSION_get_data X509_EXTENSI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_get_data`

```
#define X509_EXTENSION_get_critical X509_EXTENSION_GET_CRITICAL
#define X509_EXTENSION_get_data X509_EXTENSION_GET_DATA
#define X509_EXTENSION_get_obj...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_EXTENSION_get_object`

```
#define X509_EXTENSION_get_data X509_EXTENSION_GET_DATA
#define X509_EXTENSION_get_object X509_EXTENSION_GET_OBJECT
#define X509_LOOKUP_file X509_LOOK...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_FREE`

```
#define X509_check_issued X509_CHECK_ISSUED
#define X509_free X509_FREE
#define X509_get_ext_d2i X509_GET_EXT_D2I
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_GET_EXT_D2I`

```
#define X509_free X509_FREE
#define X509_get_ext_d2i X509_GET_EXT_D2I
#define X509_get_issuer_name X509_GET_ISSUER_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_GET_ISSUER_NAME`

```
#define X509_get_ext_d2i X509_GET_EXT_D2I
#define X509_get_issuer_name X509_GET_ISSUER_NAME
#define X509_get_pubkey X509_GET_PUBKEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_GET_PUBKEY`

```
#define X509_get_issuer_name X509_GET_ISSUER_NAME
#define X509_get_pubkey X509_GET_PUBKEY
#define X509_get_serialNumber X509_GET_SERIALNUMBER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_GET_SERIALNUMBER`

```
#define X509_get_pubkey X509_GET_PUBKEY
#define X509_get_serialNumber X509_GET_SERIALNUMBER
#define X509_get_subject_name X509_GET_SUBJECT_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_GET_SUBJECT_NAME`

```
#define X509_get_serialNumber X509_GET_SERIALNUMBER
#define X509_get_subject_name X509_GET_SUBJECT_NAME
#define X509_load_crl_file X509_LOAD_CRL_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_LOAD_CRL_FILE`

```
#define X509_get_subject_name X509_GET_SUBJECT_NAME
#define X509_load_crl_file X509_LOAD_CRL_FILE
#define X509_verify_cert_error_string X509_VERIFY_CE...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_LOOKUP_FILE`

```
#define X509_EXTENSION_get_object X509_EXTENSION_GET_OBJECT
#define X509_LOOKUP_file X509_LOOKUP_FILE
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_LOOKUP_file`

```
#define X509_EXTENSION_get_object X509_EXTENSION_GET_OBJECT
#define X509_LOOKUP_file X509_LOOKUP_FILE
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_ENTRY_GET_DATA`

```
#define X509_LOOKUP_file X509_LOOKUP_FILE
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY_GET_DATA
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_ENTRY_get_data`

```
#define X509_LOOKUP_file X509_LOOKUP_FILE
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY_GET_DATA
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_GET_ENTRY`

```
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY_GET_DATA
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
#define X509_NAME_get_index_by_NID X509_NAME...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_GET_INDEX_BY_NID`

```
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
#define X509_NAME_get_index_by_NID X509_NAME_GET_INDEX_BY_NID
#define X509_NAME_print_ex X509_NAME_PRI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_PRINT_EX`

```
#define X509_NAME_get_index_by_NID X509_NAME_GET_INDEX_BY_NID
#define X509_NAME_print_ex X509_NAME_PRINT_EX
#define X509_STORE_CTX_get_current_cert X5...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_get_entry`

```
#define X509_NAME_ENTRY_get_data X509_NAME_ENTRY_GET_DATA
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
#define X509_NAME_get_index_by_NID X509_NAME...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_get_index_by_NID`

```
#define X509_NAME_get_entry X509_NAME_GET_ENTRY
#define X509_NAME_get_index_by_NID X509_NAME_GET_INDEX_BY_NID
#define X509_NAME_print_ex X509_NAME_PRI...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_NAME_print_ex`

```
#define X509_NAME_get_index_by_NID X509_NAME_GET_INDEX_BY_NID
#define X509_NAME_print_ex X509_NAME_PRINT_EX
#define X509_STORE_CTX_get_current_cert X5...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_ADD_LOOKUP`

```
#define X509_STORE_CTX_get_current_cert X509_STORE_CTX_GET_CURRENT_CERT
#define X509_STORE_add_lookup X509_STORE_ADD_LOOKUP
#define X509_STORE_set_fla...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_CTX_GET_CURRENT_CERT`

```
#define X509_NAME_print_ex X509_NAME_PRINT_EX
#define X509_STORE_CTX_get_current_cert X509_STORE_CTX_GET_CURRENT_CERT
#define X509_STORE_add_lookup X5...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_CTX_get_current_cert`

```
#define X509_NAME_print_ex X509_NAME_PRINT_EX
#define X509_STORE_CTX_get_current_cert X509_STORE_CTX_GET_CURRENT_CERT
#define X509_STORE_add_lookup X5...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_SET_FLAGS`

```
#define X509_STORE_add_lookup X509_STORE_ADD_LOOKUP
#define X509_STORE_set_flags X509_STORE_SET_FLAGS
#define X509_check_issued X509_CHECK_ISSUED
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_add_lookup`

```
#define X509_STORE_CTX_get_current_cert X509_STORE_CTX_GET_CURRENT_CERT
#define X509_STORE_add_lookup X509_STORE_ADD_LOOKUP
#define X509_STORE_set_fla...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_STORE_set_flags`

```
#define X509_STORE_add_lookup X509_STORE_ADD_LOOKUP
#define X509_STORE_set_flags X509_STORE_SET_FLAGS
#define X509_check_issued X509_CHECK_ISSUED
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_VERIFY_CERT_ERROR_STRING`

```
#define X509_load_crl_file X509_LOAD_CRL_FILE
#define X509_verify_cert_error_string X509_VERIFY_CERT_ERROR_STRING
#define d2i_PKCS12_fp D2I_PKCS12_FP
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_check_issued`

```
#define X509_STORE_set_flags X509_STORE_SET_FLAGS
#define X509_check_issued X509_CHECK_ISSUED
#define X509_free X509_FREE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_free`

```
#define X509_check_issued X509_CHECK_ISSUED
#define X509_free X509_FREE
#define X509_get_ext_d2i X509_GET_EXT_D2I
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_get_ext_d2i`

```
#define X509_free X509_FREE
#define X509_get_ext_d2i X509_GET_EXT_D2I
#define X509_get_issuer_name X509_GET_ISSUER_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_get_issuer_name`

```
#define X509_get_ext_d2i X509_GET_EXT_D2I
#define X509_get_issuer_name X509_GET_ISSUER_NAME
#define X509_get_pubkey X509_GET_PUBKEY
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_get_pubkey`

```
#define X509_get_issuer_name X509_GET_ISSUER_NAME
#define X509_get_pubkey X509_GET_PUBKEY
#define X509_get_serialNumber X509_GET_SERIALNUMBER
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_get_serialNumber`

```
#define X509_get_pubkey X509_GET_PUBKEY
#define X509_get_serialNumber X509_GET_SERIALNUMBER
#define X509_get_subject_name X509_GET_SUBJECT_NAME
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_get_subject_name`

```
#define X509_get_serialNumber X509_GET_SERIALNUMBER
#define X509_get_subject_name X509_GET_SUBJECT_NAME
#define X509_load_crl_file X509_LOAD_CRL_FILE
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_load_crl_file`

```
#define X509_get_subject_name X509_GET_SUBJECT_NAME
#define X509_load_crl_file X509_LOAD_CRL_FILE
#define X509_verify_cert_error_string X509_VERIFY_CE...
```

[↑ Back to docs](setup-vms_h_docs.md)

### `X509_verify_cert_error_string`

```
#define X509_load_crl_file X509_LOAD_CRL_FILE
#define X509_verify_cert_error_string X509_VERIFY_CERT_ERROR_STRING
#define d2i_PKCS12_fp D2I_PKCS12_FP
```

[↑ Back to docs](setup-vms_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](setup-vms_h_docs.md)


## Z

### `ZLIBVERSION`

```
#define inflateInit_ INFLATEINIT_
#define zlibVersion ZLIBVERSION
#endif
```

[↑ Back to docs](setup-vms_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
