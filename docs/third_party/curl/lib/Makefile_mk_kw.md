# Keywords Index: Makefile.mk

**Source:** `third_party/curl/lib/Makefile.mk`
**Total Keywords:** 308

---


## A

### `AMIGA`

```
  # Cross-tools: https://github.com/bebbo/amiga-gcc
  AMIGA := 1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Always`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `about`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `accepted`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `aead`

```
    ifneq ($(findstring -ssl,$(CFG)),)
      ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/aead.h),)
        NGTCP2_LIBS := -lngtcp2_crypto_boringssl
```

[↑ Back to docs](Makefile_mk_docs.md)

### `afv`

```
DEL   = rm -f $1
COPY  = -cp -afv $1 $2
MKDIR = mkdir -p $1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `all`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `amiga`

```
  BIN_EXT := .exe
else ifneq ($(findstring amigaos,$(TRIPLET)),)
  # Cross-tools: https://github.com/bebbo/amiga-gcc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `amigaos`

```
  BIN_EXT := .exe
else ifneq ($(findstring amigaos,$(TRIPLET)),)
  # Cross-tools: https://github.com/bebbo/amiga-gcc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `andrewwutw`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `anyway`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ares`

```
  CPPFLAGS += -DUSE_SYNC_DNS
else ifneq ($(findstring -ares,$(CFG)),)
  LIBCARES_PATH ?= $(PROOT)/../c-ares
```

[↑ Back to docs](Makefile_mk_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## B

### `BIN_EXT`

```

BIN_EXT :=

```

[↑ Back to docs](Makefile_mk_docs.md)

### `BROTLI_LIBS`

```
  LDFLAGS += -L"$(BROTLI_PATH)/lib"
  BROTLI_LIBS ?= -lbrotlidec -lbrotlicommon
  LIBS += $(BROTLI_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `BROTLI_PATH`

```
ifneq ($(findstring -brotli,$(CFG)),)
  BROTLI_PATH ?= $(PROOT)/../brotli
  CPPFLAGS += -DHAVE_BROTLI
```

[↑ Back to docs](Makefile_mk_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `bebbo`

```
else ifneq ($(findstring amigaos,$(TRIPLET)),)
  # Cross-tools: https://github.com/bebbo/amiga-gcc
  AMIGA := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `behavior`

```
# comments below about exceptions). Always include them anyway to match
# behavior of other build systems.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `below`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `brotli`

```
endif
ifneq ($(findstring -brotli,$(CFG)),)
  BROTLI_PATH ?= $(PROOT)/../brotli
```

[↑ Back to docs](Makefile_mk_docs.md)

### `build`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `building`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)


## C

### `CFG`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CFLAGS`

```

CFLAGS ?=
CPPFLAGS ?=
```

[↑ Back to docs](Makefile_mk_docs.md)

### `COPY`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CPPFLAGS`

```
CFLAGS ?=
CPPFLAGS ?=
LDFLAGS ?=
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CROSSPREFIX`

```

CROSSPREFIX ?=

```

[↑ Back to docs](Makefile_mk_docs.md)

### `CSOURCES`

```

# Provides CSOURCES, HHEADERS
include Makefile.inc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Common`

```

### Common

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Cross`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `call`

```
$(OBJ_DIR):
	-$(call MKDIR, $(OBJ_DIR))

```

[↑ Back to docs](Makefile_mk_docs.md)

### `clean`

```

clean:
	@$(call DEL, $(TOCLEAN))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `com`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `command`

```
RMDIR = rm -fr $1
WHICH = $(SHELL) -c "command -v $1"
else
```

[↑ Back to docs](Makefile_mk_docs.md)

### `comments`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `compatibility`

```

### Deprecated settings. For compatibility.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `compiling`

```
  ZLIB_PATH ?= $(PROOT)/../zlib
  # These CPPFLAGS are also required when compiling the curl tool via 'src'.
  CPPFLAGS += -DHAVE_LIBZ
```

[↑ Back to docs](Makefile_mk_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `customization`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)


## D

### `DBUILDING_LIBCURL`

```

CPPFLAGS += -DBUILDING_LIBCURL

```

[↑ Back to docs](Makefile_mk_docs.md)

### `DCURLDEBUG`

```
ifneq ($(findstring -trackmem,$(CFG)),)
  CPPFLAGS += -DCURLDEBUG
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DCURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG`

```
  CPPFLAGS += -DUSE_OPENSSL
  CPPFLAGS += -DCURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
  OPENSSL_INCLUDE ?= $(OPENSSL_PATH)/include
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DCURL_WITH_MULTI_SSL`

```
ifneq ($(findstring 11,$(subst $(subst ,, ),,$(SSLLIBS))),)
  CPPFLAGS += -DCURL_WITH_MULTI_SSL
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DDEBUGBUILD`

```
  CFLAGS += -g
  CPPFLAGS += -DDEBUGBUILD
else
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DEL`

```
ifneq ($(findstring /sh,$(SHELL)),)
DEL   = rm -f $1
COPY  = -cp -afv $1 $2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DHAVE_BROTLI`

```
  BROTLI_PATH ?= $(PROOT)/../brotli
  CPPFLAGS += -DHAVE_BROTLI
  CPPFLAGS += -I"$(BROTLI_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DHAVE_LIBZ`

```
  # These CPPFLAGS are also required when compiling the curl tool via 'src'.
  CPPFLAGS += -DHAVE_LIBZ
  CPPFLAGS += -I"$(ZLIB_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DHAVE_OPENSSL_SRP`

```
      # OpenSSL 1.0.1 and later.
      CPPFLAGS += -DHAVE_OPENSSL_SRP -DUSE_TLS_SRP
    endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DHAVE_ZSTD`

```
  ZSTD_PATH ?= $(PROOT)/../zstd
  CPPFLAGS += -DHAVE_ZSTD
  CPPFLAGS += -I"$(ZSTD_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DNDEBUG`

```
else
  CPPFLAGS += -DNDEBUG
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DSIZEOF_LONG_LONG`

```
  CPPFLAGS += -DUSE_WOLFSSL
  CPPFLAGS += -DSIZEOF_LONG_LONG=8
  CPPFLAGS += -I"$(WOLFSSL_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_ARES`

```
  LIBCARES_PATH ?= $(PROOT)/../c-ares
  CPPFLAGS += -DUSE_ARES
  CPPFLAGS += -I"$(LIBCARES_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_GSASL`

```
  LIBGSASL_PATH ?= $(PROOT)/../gsasl
  CPPFLAGS += -DUSE_GSASL
  CPPFLAGS += -I"$(LIBGSASL_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_IPV6`

```
ifneq ($(findstring -ipv6,$(CFG)),)
  CPPFLAGS += -DUSE_IPV6
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_LIBIDN2`

```
  LIBIDN2_PATH ?= $(PROOT)/../libidn2
  CPPFLAGS += -DUSE_LIBIDN2
  CPPFLAGS += -I"$(LIBIDN2_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_LIBPSL`

```
  LIBPSL_PATH ?= $(PROOT)/../libpsl
  CPPFLAGS += -DUSE_LIBPSL
  CPPFLAGS += -I"$(LIBPSL_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_LIBRTMP`

```
  LIBRTMP_PATH ?= $(PROOT)/../librtmp
  CPPFLAGS += -DUSE_LIBRTMP
  CPPFLAGS += -I"$(LIBRTMP_PATH)"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_LIBSSH`

```
  LIBSSH2_PATH ?= $(PROOT)/../libssh2
  CPPFLAGS += -DUSE_LIBSSH2
  CPPFLAGS += -I"$(LIBSSH2_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_LIBSSH2`

```
  LIBSSH2_PATH ?= $(PROOT)/../libssh2
  CPPFLAGS += -DUSE_LIBSSH2
  CPPFLAGS += -I"$(LIBSSH2_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_MBEDTLS`

```
  MBEDTLS_PATH ?= $(PROOT)/../mbedtls
  CPPFLAGS += -DUSE_MBEDTLS
  CPPFLAGS += -I"$(MBEDTLS_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_NGHTTP2`

```
  NGHTTP2_PATH ?= $(PROOT)/../nghttp2
  CPPFLAGS += -DUSE_NGHTTP2
  CPPFLAGS += -I"$(NGHTTP2_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_NGHTTP3`

```
  NGHTTP3_PATH ?= $(PROOT)/../nghttp3
  CPPFLAGS += -DUSE_NGHTTP3
  CPPFLAGS += -I"$(NGHTTP3_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_NGTCP2`

```
  NGTCP2_PATH ?= $(PROOT)/../ngtcp2
  CPPFLAGS += -DUSE_NGTCP2
  CPPFLAGS += -I"$(NGTCP2_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_OPENSSL`

```
  OPENSSL_PATH ?= $(PROOT)/../openssl
  CPPFLAGS += -DUSE_OPENSSL
  CPPFLAGS += -DCURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_SYNC_DNS`

```
ifneq ($(findstring -sync,$(CFG)),)
  CPPFLAGS += -DUSE_SYNC_DNS
else ifneq ($(findstring -ares,$(CFG)),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_TLS_SRP`

```
      # OpenSSL 1.0.1 and later.
      CPPFLAGS += -DHAVE_OPENSSL_SRP -DUSE_TLS_SRP
    endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_WOLFSSH`

```
  WOLFSSH_PATH ?= $(PROOT)/../wolfssh
  CPPFLAGS += -DUSE_WOLFSSH
  CPPFLAGS += -I"$(WOLFSSH_PATH)/include"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `DUSE_WOLFSSL`

```
  WOLFSSL_PATH ?= $(PROOT)/../wolfssl
  CPPFLAGS += -DUSE_WOLFSSL
  CPPFLAGS += -DSIZEOF_LONG_LONG=8
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Deprecated`

```

### Deprecated settings. For compatibility.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `debug`

```

ifneq ($(findstring -debug,$(CFG)),)
  CFLAGS += -g
```

[↑ Back to docs](Makefile_mk_docs.md)

### `del`

```
else
DEL   = -del 2>NUL /q /f $(subst /,\,$1)
COPY  = -copy 2>NUL /y $(subst /,\,$1) $(subst /,\,$2)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `distclean`

```

distclean vclean: clean
	@$(call DEL, $(TARGETS) $(TOVCLEAN))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `djgpp`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `dumpmachine`

```

TRIPLET ?= $(shell $(CC) -dumpmachine)

```

[↑ Back to docs](Makefile_mk_docs.md)


## E

### `Example`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `else`

```
  BIN_EXT := .exe
else ifneq ($(findstring amigaos,$(TRIPLET)),)
  # Cross-tools: https://github.com/bebbo/amiga-gcc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `endif`

```
  LOCAL := 1
endif

```

[↑ Back to docs](Makefile_mk_docs.md)

### `examples`

```

# This script is reused by 'src' and 'docs/examples' Makefile.mk scripts.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `exceptions`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `exe`

```
  MSDOS := 1
  BIN_EXT := .exe
else ifneq ($(findstring amigaos,$(TRIPLET)),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## F

### `For`

```

### Deprecated settings. For compatibility.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `feat1`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `feat2`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `feat3`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `features`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `find`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `findstring`

```

ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
```

[↑ Back to docs](Makefile_mk_docs.md)

### `for`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## G

### `GCC`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `gcc`

```
ifeq ($(CC),cc)
  CC := gcc
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `github`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `gsasl`

```
endif
ifneq ($(findstring -gsasl,$(CFG)),)
  LIBGSASL_PATH ?= $(PROOT)/../gsasl
```

[↑ Back to docs](Makefile_mk_docs.md)


## H

### `HHEADERS`

```

# Provides CSOURCES, HHEADERS
include Makefile.inc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `idn2`

```

ifneq ($(findstring -idn2,$(CFG)),)
  LIBIDN2_PATH ?= $(PROOT)/../libidn2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ifdef`

```

ifdef WATT_ROOT
  WATT_PATH := $(realpath $(WATT_ROOT))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ifeq`

```

ifeq ($(CC),cc)
  CC := gcc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ifndef`

```

ifndef PROOT
  PROOT := ..
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ifneq`

```

ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
```

[↑ Back to docs](Makefile_mk_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `inc`

```

CPPFLAGS += -I. -I$(PROOT)/include

```

[↑ Back to docs](Makefile_mk_docs.md)

### `include`

```

CPPFLAGS += -I. -I$(PROOT)/include

```

[↑ Back to docs](Makefile_mk_docs.md)

### `including`

```
        NGTCP2_LIBS := -lngtcp2_crypto_boringssl
      else  # including libressl
        NGTCP2_LIBS := -lngtcp2_crypto_quictls
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ipv6`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## L

### `LDFLAGS`

```
CPPFLAGS ?=
LDFLAGS ?=
LIBS ?=
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBCARES_PATH`

```
else ifneq ($(findstring -ares,$(CFG)),)
  LIBCARES_PATH ?= $(PROOT)/../c-ares
  CPPFLAGS += -DUSE_ARES
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBGSASL_PATH`

```
ifneq ($(findstring -gsasl,$(CFG)),)
  LIBGSASL_PATH ?= $(PROOT)/../gsasl
  CPPFLAGS += -DUSE_GSASL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBIDN2_PATH`

```
ifneq ($(findstring -idn2,$(CFG)),)
  LIBIDN2_PATH ?= $(PROOT)/../libidn2
  CPPFLAGS += -DUSE_LIBIDN2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBPSL_PATH`

```
ifneq ($(findstring -psl,$(CFG)),)
  LIBPSL_PATH ?= $(PROOT)/../libpsl
  CPPFLAGS += -DUSE_LIBPSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBRTMP_PATH`

```
ifneq ($(findstring -rtmp,$(CFG)),)
  LIBRTMP_PATH ?= $(PROOT)/../librtmp
  CPPFLAGS += -DUSE_LIBRTMP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBS`

```
LDFLAGS ?=
LIBS ?=

```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBSSH2_PATH`

```
ifneq ($(findstring -ssh2,$(CFG)),)
  LIBSSH2_PATH ?= $(PROOT)/../libssh2
  CPPFLAGS += -DUSE_LIBSSH2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBSSH_PATH`

```
else ifneq ($(findstring -libssh,$(CFG)),)
  LIBSSH_PATH ?= $(PROOT)/../libssh
  CPPFLAGS += -DUSE_LIBSSH
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LOCAL`

```
  PROOT := ..
  LOCAL := 1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Local`

```

### Local

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Look`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `later`

```
    ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/srp.h),)
      # OpenSSL 1.0.1 and later.
      CPPFLAGS += -DHAVE_OPENSSL_SRP -DUSE_TLS_SRP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lbrotlicommon`

```
  LDFLAGS += -L"$(BROTLI_PATH)/lib"
  BROTLI_LIBS ?= -lbrotlidec -lbrotlicommon
  LIBS += $(BROTLI_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lbrotlidec`

```
  LDFLAGS += -L"$(BROTLI_PATH)/lib"
  BROTLI_LIBS ?= -lbrotlidec -lbrotlicommon
  LIBS += $(BROTLI_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lcares`

```
  LDFLAGS += -L"$(LIBCARES_PATH)/lib"
  LIBS += -lcares
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lcrypto`

```
  LDFLAGS += -L"$(OPENSSL_LIBPATH)"
  OPENSSL_LIBS ?= -lssl -lcrypto
  LIBS += $(OPENSSL_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lgsasl`

```
  LDFLAGS += -L"$(LIBGSASL_PATH)/lib"
  LIBS += -lgsasl
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lib`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libcurl`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libidn2`

```
ifneq ($(findstring -idn2,$(CFG)),)
  LIBIDN2_PATH ?= $(PROOT)/../libidn2
  CPPFLAGS += -DUSE_LIBIDN2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libpsl`

```
ifneq ($(findstring -psl,$(CFG)),)
  LIBPSL_PATH ?= $(PROOT)/../libpsl
  CPPFLAGS += -DUSE_LIBPSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libressl`

```
        NGTCP2_LIBS := -lngtcp2_crypto_boringssl
      else  # including libressl
        NGTCP2_LIBS := -lngtcp2_crypto_quictls
```

[↑ Back to docs](Makefile_mk_docs.md)

### `librtmp`

```
ifneq ($(findstring -rtmp,$(CFG)),)
  LIBRTMP_PATH ?= $(PROOT)/../librtmp
  CPPFLAGS += -DUSE_LIBRTMP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libssh`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `libssh2`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lidn2`

```
  LDFLAGS += -L"$(LIBIDN2_PATH)/lib"
  LIBS += -lidn2

```

[↑ Back to docs](Makefile_mk_docs.md)

### `like`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lmbedcrypto`

```
  LDFLAGS += -L"$(MBEDTLS_PATH)/lib"
  LIBS += -lmbedtls -lmbedx509 -lmbedcrypto
  SSLLIBS += 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lmbedtls`

```
  LDFLAGS += -L"$(MBEDTLS_PATH)/lib"
  LIBS += -lmbedtls -lmbedx509 -lmbedcrypto
  SSLLIBS += 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lmbedx509`

```
  LDFLAGS += -L"$(MBEDTLS_PATH)/lib"
  LIBS += -lmbedtls -lmbedx509 -lmbedcrypto
  SSLLIBS += 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lnghttp2`

```
  LDFLAGS += -L"$(NGHTTP2_PATH)/lib"
  LIBS += -lnghttp2
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lnghttp3`

```
  LDFLAGS += -L"$(NGHTTP3_PATH)/lib"
  LIBS += -lnghttp3

```

[↑ Back to docs](Makefile_mk_docs.md)

### `lngtcp2`

```
      ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/aead.h),)
        NGTCP2_LIBS := -lngtcp2_crypto_boringssl
      else  # including libressl
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lngtcp2_crypto_boringssl`

```
      ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/aead.h),)
        NGTCP2_LIBS := -lngtcp2_crypto_boringssl
      else  # including libressl
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lngtcp2_crypto_quictls`

```
      else  # including libressl
        NGTCP2_LIBS := -lngtcp2_crypto_quictls
      endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lngtcp2_crypto_wolfssl`

```
    else ifneq ($(findstring -wolfssl,$(CFG)),)
      NGTCP2_LIBS := -lngtcp2_crypto_wolfssl
    endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lpsl`

```
  LDFLAGS += -L"$(LIBPSL_PATH)/lib"
  LIBS += -lpsl
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lrtmp`

```
  LDFLAGS += -L"$(LIBRTMP_PATH)/librtmp"
  LIBS += -lrtmp
  ZLIB := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lssh`

```
  LDFLAGS += -L"$(LIBSSH2_PATH)/lib"
  LIBS += -lssh2
else ifneq ($(findstring -libssh,$(CFG)),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lssh2`

```
  LDFLAGS += -L"$(LIBSSH2_PATH)/lib"
  LIBS += -lssh2
else ifneq ($(findstring -libssh,$(CFG)),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lssl`

```
  LDFLAGS += -L"$(OPENSSL_LIBPATH)"
  OPENSSL_LIBS ?= -lssl -lcrypto
  LIBS += $(OPENSSL_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lwatt`

```
  LDFLAGS += -L"$(WATT_PATH)/lib"
  LIBS += -lwatt
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lwolfssh`

```
  LDFLAGS += -L"$(WOLFSSH_PATH)/lib"
  LIBS += -lwolfssh
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lwolfssl`

```
  LDFLAGS += -L"$(WOLFSSL_PATH)/lib"
  LIBS += -lwolfssl
  SSLLIBS += 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `lzstd`

```
  LDFLAGS += -L"$(ZSTD_PATH)/lib"
  ZSTD_LIBS ?= -lzstd
  LIBS += $(ZSTD_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)


## M

### `MAP`

```
ifneq ($(findstring -map,$(CFG)),)
  MAP := 1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `MBEDTLS_PATH`

```
ifneq ($(findstring -mbedtls,$(CFG)),)
  MBEDTLS_PATH ?= $(PROOT)/../mbedtls
  CPPFLAGS += -DUSE_MBEDTLS
```

[↑ Back to docs](Makefile_mk_docs.md)

### `MKDIR`

```
COPY  = -cp -afv $1 $2
MKDIR = mkdir -p $1
RMDIR = rm -fr $1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `MSDOS`

```
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
  BIN_EXT := .exe
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Makefile`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `make`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `map`

```
endif
ifneq ($(findstring -map,$(CFG)),)
  MAP := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `match`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `mbedtls`

```
endif
ifneq ($(findstring -mbedtls,$(CFG)),)
  MBEDTLS_PATH ?= $(PROOT)/../mbedtls
```

[↑ Back to docs](Makefile_mk_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `mkdir`

```
COPY  = -cp -afv $1 $2
MKDIR = mkdir -p $1
RMDIR = rm -fr $1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `msdos`

```

ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
```

[↑ Back to docs](Makefile_mk_docs.md)


## N

### `NGHTTP2_PATH`

```
ifneq ($(findstring -nghttp2,$(CFG)),)
  NGHTTP2_PATH ?= $(PROOT)/../nghttp2
  CPPFLAGS += -DUSE_NGHTTP2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `NGHTTP3_PATH`

```
ifeq ($(findstring -nghttp3,$(CFG))$(findstring -ngtcp2,$(CFG)),-nghttp3-ngtcp2)
  NGHTTP3_PATH ?= $(PROOT)/../nghttp3
  CPPFLAGS += -DUSE_NGHTTP3
```

[↑ Back to docs](Makefile_mk_docs.md)

### `NGTCP2_LIBS`

```

  NGTCP2_LIBS ?=
  ifeq ($(NGTCP2_LIBS),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `NGTCP2_PATH`

```

  NGTCP2_PATH ?= $(PROOT)/../ngtcp2
  CPPFLAGS += -DUSE_NGTCP2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `NUL`

```
else
DEL   = -del 2>NUL /q /f $(subst /,\,$1)
COPY  = -copy 2>NUL /y $(subst /,\,$1) $(subst /,\,$2)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `necessary`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `nghttp2`

```

ifneq ($(findstring -nghttp2,$(CFG)),)
  NGHTTP2_PATH ?= $(PROOT)/../nghttp2
```

[↑ Back to docs](Makefile_mk_docs.md)

### `nghttp3`

```

ifeq ($(findstring -nghttp3,$(CFG))$(findstring -ngtcp2,$(CFG)),-nghttp3-ngtcp2)
  NGHTTP3_PATH ?= $(PROOT)/../nghttp3
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ngtcp2`

```

ifeq ($(findstring -nghttp3,$(CFG))$(findstring -ngtcp2,$(CFG)),-nghttp3-ngtcp2)
  NGHTTP3_PATH ?= $(PROOT)/../nghttp3
```

[↑ Back to docs](Makefile_mk_docs.md)

### `notdir`

```

libcurl_a_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(notdir $(strip $(CSOURCES))))
libcurl_a_DEPENDENCIES := $(strip $(CSOURCES) $(HHEADERS))
```

[↑ Back to docs](Makefile_mk_docs.md)


## O

### `OBJ_DIR`

```

OBJ_DIR := $(TRIPLET)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `OPENSSL_INCLUDE`

```
  CPPFLAGS += -DCURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG
  OPENSSL_INCLUDE ?= $(OPENSSL_PATH)/include
  OPENSSL_LIBPATH ?= $(OPENSSL_PATH)/lib
```

[↑ Back to docs](Makefile_mk_docs.md)

### `OPENSSL_LIBPATH`

```
  OPENSSL_INCLUDE ?= $(OPENSSL_PATH)/include
  OPENSSL_LIBPATH ?= $(OPENSSL_PATH)/lib
  CPPFLAGS += -I"$(OPENSSL_INCLUDE)"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `OPENSSL_LIBS`

```
  LDFLAGS += -L"$(OPENSSL_LIBPATH)"
  OPENSSL_LIBS ?= -lssl -lcrypto
  LIBS += $(OPENSSL_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `OPENSSL_PATH`

```
ifneq ($(findstring -ssl,$(CFG)),)
  OPENSSL_PATH ?= $(PROOT)/../openssl
  CPPFLAGS += -DUSE_OPENSSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `OpenSSL`

```
    ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/srp.h),)
      # OpenSSL 1.0.1 and later.
      CPPFLAGS += -DHAVE_OPENSSL_SRP -DUSE_TLS_SRP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Optional`

```

### Optional features

```

[↑ Back to docs](Makefile_mk_docs.md)

### `only`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `openssl`

```
ifneq ($(findstring -ssl,$(CFG)),)
  OPENSSL_PATH ?= $(PROOT)/../openssl
  CPPFLAGS += -DUSE_OPENSSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `optional`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `other`

```
# comments below about exceptions). Always include them anyway to match
# behavior of other build systems.

```

[↑ Back to docs](Makefile_mk_docs.md)


## P

### `PROOT`

```

ifndef PROOT
  PROOT := ..
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Provides`

```

# Provides CSOURCES, HHEADERS
include Makefile.inc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `parts`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `patsubst`

```

libcurl_a_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(notdir $(strip $(CSOURCES))))
libcurl_a_DEPENDENCIES := $(strip $(CSOURCES) $(HHEADERS))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `psl`

```

ifneq ($(findstring -psl,$(CFG)),)
  LIBPSL_PATH ?= $(PROOT)/../libpsl
```

[↑ Back to docs](Makefile_mk_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)


## R

### `RMDIR`

```
MKDIR = mkdir -p $1
RMDIR = rm -fr $1
WHICH = $(SHELL) -c "command -v $1"
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Rules`

```

### Rules

```

[↑ Back to docs](Makefile_mk_docs.md)

### `rcs`

```
	@$(call DEL, $@)
	$(AR) rcs $@ $(libcurl_a_OBJECTS)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `realpath`

```
ifdef WATT_ROOT
  WATT_PATH := $(realpath $(WATT_ROOT))
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `required`

```
  ZLIB_PATH ?= $(PROOT)/../zlib
  # These CPPFLAGS are also required when compiling the curl tool via 'src'.
  CPPFLAGS += -DHAVE_LIBZ
```

[↑ Back to docs](Makefile_mk_docs.md)

### `reused`

```

# This script is reused by 'src' and 'docs/examples' Makefile.mk scripts.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `rtmp`

```

ifneq ($(findstring -rtmp,$(CFG)),)
  LIBRTMP_PATH ?= $(PROOT)/../librtmp
```

[↑ Back to docs](Makefile_mk_docs.md)

### `rules`

```

### Common rules

```

[↑ Back to docs](Makefile_mk_docs.md)


## S

### `SHELL`

```

ifneq ($(findstring /sh,$(SHELL)),)
DEL   = rm -f $1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `SSLLIBS`

```
  endif
  SSLLIBS += 1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Sources`

```

### Sources and targets

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `script`

```

# This script is reused by 'src' and 'docs/examples' Makefile.mk scripts.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `scripts`

```

# This script is reused by 'src' and 'docs/examples' Makefile.mk scripts.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `see`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `settings`

```

### Deprecated settings. For compatibility.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `shell`

```

TRIPLET ?= $(shell $(CC) -dumpmachine)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `src`

```

# This script is reused by 'src' and 'docs/examples' Makefile.mk scripts.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `srp`

```

  ifneq ($(findstring -srp,$(CFG)),)
    ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/srp.h),)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ssh2`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ssl`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `strip`

```

libcurl_a_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(notdir $(strip $(CSOURCES))))
libcurl_a_DEPENDENCIES := $(strip $(CSOURCES) $(HHEADERS))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `subst`

```

ifneq ($(findstring 11,$(subst $(subst ,, ),,$(SSLLIBS))),)
  CPPFLAGS += -DCURL_WITH_MULTI_SSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `sync`

```

ifneq ($(findstring -sync,$(CFG)),)
  CPPFLAGS += -DUSE_SYNC_DNS
```

[↑ Back to docs](Makefile_mk_docs.md)

### `systems`

```
# comments below about exceptions). Always include them anyway to match
# behavior of other build systems.

```

[↑ Back to docs](Makefile_mk_docs.md)


## T

### `TARGETS`

```

all: $(TARGETS)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `TOCLEAN`

```
clean:
	@$(call DEL, $(TOCLEAN))
	@$(RMDIR) $(OBJ_DIR)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `TOVCLEAN`

```
distclean vclean: clean
	@$(call DEL, $(TARGETS) $(TOVCLEAN))

```

[↑ Back to docs](Makefile_mk_docs.md)

### `TRIPLET`

```

TRIPLET ?= $(shell $(CC) -dumpmachine)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `These`

```
  ZLIB_PATH ?= $(PROOT)/../zlib
  # These CPPFLAGS are also required when compiling the curl tool via 'src'.
  CPPFLAGS += -DHAVE_LIBZ
```

[↑ Back to docs](Makefile_mk_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `targets`

```

### Sources and targets

```

[↑ Back to docs](Makefile_mk_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `them`

```
# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
# beh...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `tool`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `toolchains`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `tools`

```
ifneq ($(findstring msdos,$(TRIPLET)),)
  # Cross-tools: https://github.com/andrewwutw/build-djgpp
  MSDOS := 1
```

[↑ Back to docs](Makefile_mk_docs.md)

### `trackmem`

```
endif
ifneq ($(findstring -trackmem,$(CFG)),)
  CPPFLAGS += -DCURLDEBUG
```

[↑ Back to docs](Makefile_mk_docs.md)


## U

### `Usage`

```
#
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
```

[↑ Back to docs](Makefile_mk_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)


## V

### `variables`

```
#
# Look for ' ?=' to find all accepted customization variables.

```

[↑ Back to docs](Makefile_mk_docs.md)

### `vauth`

```

vpath %.c vauth vquic vssh vtls

```

[↑ Back to docs](Makefile_mk_docs.md)

### `vclean`

```

distclean vclean: clean
	@$(call DEL, $(TARGETS) $(TOVCLEAN))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `via`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `vpath`

```

vpath %.c vauth vquic vssh vtls

```

[↑ Back to docs](Makefile_mk_docs.md)

### `vquic`

```

vpath %.c vauth vquic vssh vtls

```

[↑ Back to docs](Makefile_mk_docs.md)

### `vssh`

```

vpath %.c vauth vquic vssh vtls

```

[↑ Back to docs](Makefile_mk_docs.md)

### `vtls`

```

vpath %.c vauth vquic vssh vtls

```

[↑ Back to docs](Makefile_mk_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WATT_PATH`

```
ifdef WATT_ROOT
  WATT_PATH := $(realpath $(WATT_ROOT))
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WATT_ROOT`

```

ifdef WATT_ROOT
  WATT_PATH := $(realpath $(WATT_ROOT))
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WHICH`

```
RMDIR = rm -fr $1
WHICH = $(SHELL) -c "command -v $1"
else
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WOLFSSH_PATH`

```
else ifneq ($(findstring -wolfssh,$(CFG)),)
  WOLFSSH_PATH ?= $(PROOT)/../wolfssh
  CPPFLAGS += -DUSE_WOLFSSH
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WOLFSSL_PATH`

```
ifneq ($(findstring -wolfssl,$(CFG)),)
  WOLFSSL_PATH ?= $(PROOT)/../wolfssl
  CPPFLAGS += -DUSE_WOLFSSL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Wall`

```
$(OBJ_DIR)/%.o: %.c
	$(CC) -W -Wall $(CFLAGS) $(CPPFLAGS) -c $< -o $@

```

[↑ Back to docs](Makefile_mk_docs.md)

### `watt`

```

ifneq ($(findstring -watt,$(CFG))$(MSDOS),)
  WATT_PATH ?= $(PROOT)/../watt
```

[↑ Back to docs](Makefile_mk_docs.md)

### `when`

```

# CPPFLAGS below are only necessary when building libcurl via 'lib' (see
# comments below about exceptions). Always include them anyway to match
```

[↑ Back to docs](Makefile_mk_docs.md)

### `where`

```
RMDIR = -rd 2>NUL /q /s $(subst /,\,$1)
WHICH = where $1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `wildcard`

```
  ifneq ($(findstring -srp,$(CFG)),)
    ifneq ($(wildcard $(OPENSSL_INCLUDE)/openssl/srp.h),)
      # OpenSSL 1.0.1 and later.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `with`

```

# Makefile to build curl parts with GCC-like toolchains and optional features.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `wolfssh`

```
  LIBS += -lssh
else ifneq ($(findstring -wolfssh,$(CFG)),)
  WOLFSSH_PATH ?= $(PROOT)/../wolfssh
```

[↑ Back to docs](Makefile_mk_docs.md)

### `wolfssl`

```
endif
ifneq ($(findstring -wolfssl,$(CFG)),)
  WOLFSSL_PATH ?= $(PROOT)/../wolfssl
```

[↑ Back to docs](Makefile_mk_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)


## Z

### `ZLIB`

```
  LIBS += -lrtmp
  ZLIB := 1
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ZLIB_LIBS`

```
  LDFLAGS += -L"$(ZLIB_PATH)/lib"
  ZLIB_LIBS ?= -lz
  LIBS += $(ZLIB_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ZLIB_PATH`

```
ifneq ($(findstring -zlib,$(CFG))$(ZLIB),)
  ZLIB_PATH ?= $(PROOT)/../zlib
  # These CPPFLAGS are also required when compiling the curl tool via 'src'...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ZSTD_LIBS`

```
  LDFLAGS += -L"$(ZSTD_PATH)/lib"
  ZSTD_LIBS ?= -lzstd
  LIBS += $(ZSTD_LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ZSTD_PATH`

```
ifneq ($(findstring -zstd,$(CFG)),)
  ZSTD_PATH ?= $(PROOT)/../zstd
  CPPFLAGS += -DHAVE_ZSTD
```

[↑ Back to docs](Makefile_mk_docs.md)

### `zlib`

```
# Usage:   make -f Makefile.mk CFG=-feat1[-feat2][-feat3][...]
# Example: make -f Makefile.mk CFG=-zlib-ssl-libssh2-ipv6
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `zstd`

```
endif
ifneq ($(findstring -zstd,$(CFG)),)
  ZSTD_PATH ?= $(PROOT)/../zstd
```

[↑ Back to docs](Makefile_mk_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
