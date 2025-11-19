# Keywords Index: Makefile.am

**Source:** `third_party/curl/lib/Makefile.am`
**Total Keywords:** 228

---


## A

### `AM_CFLAGS`

```
AM_LDFLAGS =
AM_CFLAGS =

```

[↑ Back to docs](Makefile_am_docs.md)

### `AM_CPPFLAGS`

```

AM_CPPFLAGS = -I$(top_srcdir)/include        \
              -I$(top_builddir)/lib          \
```

[↑ Back to docs](Makefile_am_docs.md)

### `AM_LDFLAGS`

```
AM_CPPFLAGS += -DBUILDING_LIBCURL
AM_LDFLAGS =
AM_CFLAGS =
```

[↑ Back to docs](Makefile_am_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `AUTOMAKE_OPTIONS`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `all`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `already`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `amigaos`

```
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `analyzer`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)


## B

### `BLANK_AT_MAKETIME`

```
# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)

```

[↑ Back to docs](Makefile_am_docs.md)

### `BUILD_UNITTESTS`

```

if BUILD_UNITTESTS
noinst_LTLIBRARIES = libcurlu.la
```

[↑ Back to docs](Makefile_am_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `before`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)

### `being`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)

### `belong`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `builds`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `built`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)


## C

### `CFLAGS`

```
# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@

```

[↑ Back to docs](Makefile_am_docs.md)

### `CFLAG_CURL_SYMBOL_HIDING`

```
libcurl_la_CPPFLAGS_EXTRA += -DCURL_HIDDEN_SYMBOLS
libcurl_la_CFLAGS_EXTRA += $(CFLAG_CURL_SYMBOL_HIDING)
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `CHECKSRC`

```

CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `CMAKE_DIST`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `CMakeLists`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `CPPFLAGS`

```

AM_CPPFLAGS = -I$(top_srcdir)/include        \
              -I$(top_builddir)/lib          \
```

[↑ Back to docs](Makefile_am_docs.md)

### `CSOURCES`

```

# Makefile.inc provides the CSOURCES and HHEADERS defines
include Makefile.inc
```

[↑ Back to docs](Makefile_am_docs.md)

### `CS_`

```

CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `CS_0`

```
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
CS_1 =
```

[↑ Back to docs](Makefile_am_docs.md)

### `CS_1`

```
CS_0 = @echo "  RUN     " $@;
CS_1 =
CS_ = $(CS_0)
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_CFLAG_EXTRAS`

```
# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@

```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LDFLAGS_LIB`

```
libcurl_la_CPPFLAGS = $(AM_CPPFLAGS) $(libcurl_la_CPPFLAGS_EXTRA)
libcurl_la_LDFLAGS = $(AM_LDFLAGS) $(libcurl_la_LDFLAGS_EXTRA) $(CURL_LDFLAGS_LIB) $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LT_SHLIB_USE_MIMPURE_TEXT`

```

if CURL_LT_SHLIB_USE_MIMPURE_TEXT
libcurl_la_LDFLAGS_EXTRA += -mimpure-text
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LT_SHLIB_USE_NO_UNDEFINED`

```

if CURL_LT_SHLIB_USE_NO_UNDEFINED
libcurl_la_LDFLAGS_EXTRA += -no-undefined
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS`

```

if CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS
libcurl_la_LDFLAGS_EXTRA += -Wl,--version-script=libcurl.vers
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LT_SHLIB_USE_VERSION_INFO`

```

if CURL_LT_SHLIB_USE_VERSION_INFO
libcurl_la_LDFLAGS_EXTRA += $(VERSIONINFO)
```

[↑ Back to docs](Makefile_am_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `causing`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `checks`

```
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $(CMAKE_DIST) setup-win32.h .checksrc Makefile.soname

```

[↑ Back to docs](Makefile_am_docs.md)

### `checksrc`

```
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $(CMAKE_DIST) setup-win32.h .checksrc Makefile.soname

```

[↑ Back to docs](Makefile_am_docs.md)

### `clang`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `cmake`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `compile`

```
.rc.lo:
	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `config`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_am_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `core`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `curl_`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `curl_config`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `curl_setup`

```
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "private" files

```

[↑ Back to docs](Makefile_am_docs.md)

### `curlver`

```
libcurl_la_SOURCES += $(LIB_RCFILES)
$(LIB_RCFILES): $(top_srcdir)/include/curl/curlver.h
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `currently`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)


## D

### `DBUILDING_LIBCURL`

```

AM_CPPFLAGS += -DBUILDING_LIBCURL
AM_LDFLAGS =
```

[↑ Back to docs](Makefile_am_docs.md)

### `DCURL_HIDDEN_SYMBOLS`

```
if DOING_CURL_SYMBOL_HIDING
libcurl_la_CPPFLAGS_EXTRA += -DCURL_HIDDEN_SYMBOLS
libcurl_la_CFLAGS_EXTRA += $(CFLAG_CURL_SYMBOL_HIDING)
```

[↑ Back to docs](Makefile_am_docs.md)

### `DCURL_STATICLIB`

```
if USE_CPPFLAG_CURL_STATICLIB
libcurl_la_CPPFLAGS_EXTRA += -DCURL_STATICLIB
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `DEBUGBUILD`

```

if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
```

[↑ Back to docs](Makefile_am_docs.md)

### `DHAVE_CONFIG_H`

```
tidy:
	$(TIDY) $(CSOURCES) $(TIDYFLAGS) -- $(AM_CPPFLAGS) $(CPPFLAGS) -DHAVE_CONFIG_H

```

[↑ Back to docs](Makefile_am_docs.md)

### `DOING_CURL_SYMBOL_HIDING`

```
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
libcurl_la_LDFLAGS_EXTRA += -export-symbols-regex '^curl_.*'
```

[↑ Back to docs](Makefile_am_docs.md)

### `DUNITTESTS`

```

libcurlu_la_CPPFLAGS = $(AM_CPPFLAGS) -DCURL_STATICLIB -DUNITTESTS
libcurlu_la_LDFLAGS = $(AM_LDFLAGS) -static $(LIBCURL_LIBS)
```

[↑ Back to docs](Makefile_am_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `debug`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `defines`

```

# Makefile.inc provides the CSOURCES and HHEADERS defines
include Makefile.inc
```

[↑ Back to docs](Makefile_am_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `disable`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `dos`

```
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 c...
```

[↑ Back to docs](Makefile_am_docs.md)


## E

### `EXTRA_DIST`

```

EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
```

[↑ Back to docs](Makefile_am_docs.md)

### `easyoptions`

```
optiontable:
	perl optiontable.pl < $(top_srcdir)/include/curl/curl.h > easyoptions.c

```

[↑ Back to docs](Makefile_am_docs.md)

### `echo`

```
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
CS_1 =
```

[↑ Back to docs](Makefile_am_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `else`

```
noinst_LTLIBRARIES = libcurlu.la
else
noinst_LTLIBRARIES =
```

[↑ Back to docs](Makefile_am_docs.md)

### `enabled`

```
else
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
```

[↑ Back to docs](Makefile_am_docs.md)

### `endif`

```
noinst_LTLIBRARIES =
endif

```

[↑ Back to docs](Makefile_am_docs.md)

### `ensure`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `export`

```
if DOING_CURL_SYMBOL_HIDING
libcurl_la_LDFLAGS_EXTRA += -export-symbols-regex '^curl_.*'
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `external`

```
#
# $(top_srcdir)/include is for libcurl's external include files
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
```

[↑ Back to docs](Makefile_am_docs.md)


## F

### `false`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `files`

```
#
# $(top_srcdir)/include is for libcurl's external include files
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
```

[↑ Back to docs](Makefile_am_docs.md)

### `for`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `foreign`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `from`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_am_docs.md)


## G

### `generated`

```
# $(top_srcdir)/include is for libcurl's external include files
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
# $(top_srcdir...
```

[↑ Back to docs](Makefile_am_docs.md)


## H

### `HAVE_WINDRES`

```
else
if HAVE_WINDRES
libcurl_la_SOURCES += $(LIB_RCFILES)
```

[↑ Back to docs](Makefile_am_docs.md)

### `HHEADERS`

```

# Makefile.inc provides the CSOURCES and HHEADERS defines
include Makefile.inc
```

[↑ Back to docs](Makefile_am_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `here`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `hide`

```
else
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
```

[↑ Back to docs](Makefile_am_docs.md)

### `hiding`

```
else
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
```

[↑ Back to docs](Makefile_am_docs.md)

### `hold`

```

# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_am_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `inc`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `include`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `installed`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `invokes`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_am_docs.md)


## L

### `LIBCURL_LIBS`

```
libcurl_la_CPPFLAGS = $(AM_CPPFLAGS) $(libcurl_la_CPPFLAGS_EXTRA)
libcurl_la_LDFLAGS = $(AM_LDFLAGS) $(libcurl_la_LDFLAGS_EXTRA) $(CURL_LDFLAGS_LIB) $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `LIBS`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `LIBTOOL`

```
.rc.lo:
	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `LIB_RCFILES`

```
if HAVE_WINDRES
libcurl_la_SOURCES += $(LIB_RCFILES)
$(LIB_RCFILES): $(top_srcdir)/include/curl/curlver.h
```

[↑ Back to docs](Makefile_am_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `lib`

```
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 c...
```

[↑ Back to docs](Makefile_am_docs.md)

### `libcurl`

```
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 c...
```

[↑ Back to docs](Makefile_am_docs.md)

### `libcurlu`

```
if BUILD_UNITTESTS
noinst_LTLIBRARIES = libcurlu.la
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `library`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `link`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `local`

```
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
endif
```

[↑ Back to docs](Makefile_am_docs.md)


## M

### `Makefile`

```

EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
```

[↑ Back to docs](Makefile_am_docs.md)

### `mac`

```
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 c...
```

[↑ Back to docs](Makefile_am_docs.md)

### `make`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `might`

```

# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_am_docs.md)

### `mimpure`

```
if CURL_LT_SHLIB_USE_MIMPURE_TEXT
libcurl_la_LDFLAGS_EXTRA += -mimpure-text
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `mode`

```
.rc.lo:
	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `mostly`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)


## N

### `NonNullParamChecker`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `NullDereference`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `nostdinc`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)


## O

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `optin`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `optiontable`

```

optiontable:
	perl optiontable.pl < $(top_srcdir)/include/curl/curl.h > easyoptions.c
```

[↑ Back to docs](Makefile_am_docs.md)

### `os400`

```
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `other`

```
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "private" files

```

[↑ Back to docs](Makefile_am_docs.md)

### `our`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)


## P

### `PERL`

```
checksrc:
	$(CHECKSRC)(@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(srcdir)    \
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `Padding`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `Prevent`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](Makefile_am_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `paths`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `performance`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `perl`

```
optiontable:
	perl optiontable.pl < $(top_srcdir)/include/curl/curl.h > easyoptions.c

```

[↑ Back to docs](Makefile_am_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_am_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_am_docs.md)

### `plan9`

```

EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
```

[↑ Back to docs](Makefile_am_docs.md)

### `positives`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `possibly`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `private`

```
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "private" files

```

[↑ Back to docs](Makefile_am_docs.md)

### `provides`

```

# Makefile.inc provides the CSOURCES and HHEADERS defines
include Makefile.inc
```

[↑ Back to docs](Makefile_am_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)


## Q

### `quiet`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)


## R

### `RCFLAGS`

```
.rc.lo:
	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `RUN`

```
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
CS_1 =
```

[↑ Back to docs](Makefile_am_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `regex`

```
if DOING_CURL_SYMBOL_HIDING
libcurl_la_LDFLAGS_EXTRA += -export-symbols-regex '^curl_.*'
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `regular`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `relative`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `riscos`

```
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 c...
```

[↑ Back to docs](Makefile_am_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_am_docs.md)

### `Specify`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `scan`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `script`

```
if CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS
libcurl_la_LDFLAGS_EXTRA += -Wl,--version-script=libcurl.vers
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `scripts`

```
checksrc:
	$(CHECKSRC)(@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(srcdir)    \
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `searched`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)

### `security`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `setup`

```
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `soname`

```
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $(CMAKE_DIST) setup-win32.h .checksrc Makefile.soname

```

[↑ Back to docs](Makefile_am_docs.md)

### `sources`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `srcdir`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `static`

```
libcurlu_la_CPPFLAGS = $(AM_CPPFLAGS) -DCURL_STATICLIB -DUNITTESTS
libcurlu_la_LDFLAGS = $(AM_LDFLAGS) -static $(LIBCURL_LIBS)
libcurlu_la_CFLAGS = $(...
```

[↑ Back to docs](Makefile_am_docs.md)

### `strcpy`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `symbol`

```
else
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
```

[↑ Back to docs](Makefile_am_docs.md)

### `symbols`

```
if DOING_CURL_SYMBOL_HIDING
libcurl_la_LDFLAGS_EXTRA += -export-symbols-regex '^curl_.*'
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `system`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)


## T

### `TIDY`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `TIDYFLAGS`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `tag`

```
.rc.lo:
	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `targets`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `tested`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_am_docs.md)

### `tests`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `text`

```
if CURL_LT_SHLIB_USE_MIMPURE_TEXT
libcurl_la_LDFLAGS_EXTRA += -mimpure-text
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `that`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `them`

```
else
# if symbol-hiding is enabled, hide them!
if DOING_CURL_SYMBOL_HIDING
```

[↑ Back to docs](Makefile_am_docs.md)

### `these`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `tidy`

```

TIDY:=clang-tidy

```

[↑ Back to docs](Makefile_am_docs.md)

### `top_builddir`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `top_srcdir`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `txt`

```

CMAKE_DIST = CMakeLists.txt curl_config.h.cmake

```

[↑ Back to docs](Makefile_am_docs.md)


## U

### `USE_CPPFLAG_CURL_STATICLIB`

```

if USE_CPPFLAG_CURL_STATICLIB
libcurl_la_CPPFLAGS_EXTRA += -DCURL_STATICLIB
```

[↑ Back to docs](Makefile_am_docs.md)

### `Uninitialized`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `undefined`

```
if CURL_LT_SHLIB_USE_NO_UNDEFINED
libcurl_la_LDFLAGS_EXTRA += -no-undefined
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `used`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)


## V

### `VERSIONINFO`

```
if CURL_LT_SHLIB_USE_VERSION_INFO
libcurl_la_LDFLAGS_EXTRA += $(VERSIONINFO)
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `valist`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `vauth`

```
	$(CHECKSRC)(@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(srcdir)    \
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   \
	$(srcdi...
```

[↑ Back to docs](Makefile_am_docs.md)

### `vers`

```
if CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS
libcurl_la_LDFLAGS_EXTRA += -Wl,--version-script=libcurl.vers
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `version`

```
if CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS
libcurl_la_LDFLAGS_EXTRA += -Wl,--version-script=libcurl.vers
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `vquic`

```
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   \
	$(srcdir)/vtls/*.[ch] $(srcdir)/vquic/*.[ch] $(srcdir)/vssh/*.[ch])

```

[↑ Back to docs](Makefile_am_docs.md)

### `vssh`

```
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   \
	$(srcdir)/vtls/*.[ch] $(srcdir)/vquic/*.[ch] $(srcdir)/vssh/*.[ch])

```

[↑ Back to docs](Makefile_am_docs.md)

### `vtls`

```
	-W$(srcdir)/curl_config.h $(srcdir)/*.[ch] $(srcdir)/vauth/*.[ch]   \
	$(srcdir)/vtls/*.[ch] $(srcdir)/vquic/*.[ch] $(srcdir)/vssh/*.[ch])

```

[↑ Back to docs](Makefile_am_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `Werror`

```

# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_am_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_am_docs.md)

### `win32`

```

EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
```

[↑ Back to docs](Makefile_am_docs.md)

### `win32ce`

```

EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-plan9.h \
 config-riscos.h config-mac.h curl_config.h.in config-dos.h libcurl.rc  \
```

[↑ Back to docs](Makefile_am_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
