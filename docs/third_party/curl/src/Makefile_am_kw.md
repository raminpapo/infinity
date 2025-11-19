# Keywords Index: Makefile.am

**Source:** `third_party/curl/src/Makefile.am`
**Total Keywords:** 255

---


## A

### `AM_CPPFLAGS`

```

AM_CPPFLAGS = -I$(top_srcdir)/include        \
              -I$(top_builddir)/lib          \
```

[↑ Back to docs](Makefile_am_docs.md)

### `AM_LDFLAGS`

```

curl_LDFLAGS = $(AM_LDFLAGS) $(CURL_LDFLAGS_BIN)

```

[↑ Back to docs](Makefile_am_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `ASCII`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)

### `ASCIIPAGE`

```
# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP=$(top_srcdir)/src/mkhelp.pl
```

[↑ Back to docs](Makefile_am_docs.md)

### `AUTOMAKE_OPTIONS`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `absolute`

```

# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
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

### `appear`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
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
# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
noinst_LTLIBRARIES = libcurltool.la
```

[↑ Back to docs](Makefile_am_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `been`

```
else # USE_MANUAL
# built-in manual has been disabled, make a blank file
$(HUGE):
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

### `blank`

```
else # USE_MANUAL
# built-in manual has been disabled, make a blank file
$(HUGE):
```

[↑ Back to docs](Makefile_am_docs.md)

### `borrowed`

```
# $(top_builddir)/src is for curl's generated src/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `both`

```
if HAVE_LIBZ
# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_am_docs.md)

### `build`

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

### `CHECKSRC`

```

CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `CLEANFILES`

```

CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
```

[↑ Back to docs](Makefile_am_docs.md)

### `CMakeLists`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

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

### `CURL_CFILES`

```
tidy:
	$(TIDY) $(CURL_CFILES) $(TIDYFLAGS) -- $(curl_CPPFLAGS) $(CPPFLAGS) -DHAVE_CONFIG_H

```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_CFLAG_EXTRAS`

```
# This might hold -Werror
CFLAGS += @CURL_CFLAG_EXTRAS@

```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_FILES`

```

# CURL_FILES comes from Makefile.inc
curl_SOURCES = $(CURL_FILES)
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_LDFLAGS_BIN`

```

curl_LDFLAGS = $(AM_LDFLAGS) $(CURL_LDFLAGS_BIN)

```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_NETWORK_AND_TIME_LIBS`

```
else
curl_LDADD = $(top_builddir)/lib/libcurl.la @SSL_LIBS@ @ZLIB_LIBS@ @CURL_NETWORK_AND_TIME_LIBS@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `CURL_RCFILES`

```
if HAVE_WINDRES
curl_SOURCES += $(CURL_RCFILES)
$(CURL_RCFILES): tool_version.h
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

### `characters`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)

### `checks`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_am_docs.md)

### `checksrc`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_am_docs.md)

### `clang`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `cmdline`

```
# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP=$(top_srcdir)/src/mkhelp.pl
```

[↑ Back to docs](Makefile_am_docs.md)

### `code`

```

# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
```

[↑ Back to docs](Makefile_am_docs.md)

### `comes`

```

# CURL_FILES comes from Makefile.inc
curl_SOURCES = $(CURL_FILES)
```

[↑ Back to docs](Makefile_am_docs.md)

### `command`

```

# remove targets if the command fails
.DELETE_ON_ERROR:
```

[↑ Back to docs](Makefile_am_docs.md)

### `compressed`

```
if HAVE_LIBZ
# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_am_docs.md)

### `configure`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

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

### `create`

```
if USE_MANUAL
# Here are the stuff to create a built-in manual

```

[↑ Back to docs](Makefile_am_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `curl_config`

```
# $(top_srcdir)/include is for libcurl's external include files
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
# $(top_buildd...
```

[↑ Back to docs](Makefile_am_docs.md)

### `curl_setup`

```
# $(top_builddir)/src is for curl's generated src/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $...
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

### `DBUILDING_CURL`

```
endif
AM_CPPFLAGS += -DBUILDING_CURL

```

[↑ Back to docs](Makefile_am_docs.md)

### `DCURL_EMBED_MANIFEST`

```
.rc.o:
	$(RC) -I$(top_srcdir)/include -DCURL_EMBED_MANIFEST $(RCFLAGS) -i $< -o $@
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `DCURL_STATICLIB`

```
if USE_CPPFLAG_CURL_STATICLIB
AM_CPPFLAGS += -DCURL_STATICLIB
endif
```

[↑ Back to docs](Makefile_am_docs.md)

### `DEBUGBUILD`

```

if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
```

[↑ Back to docs](Makefile_am_docs.md)

### `DELETE_ON_ERROR`

```
# remove targets if the command fails
.DELETE_ON_ERROR:

```

[↑ Back to docs](Makefile_am_docs.md)

### `DHAVE_CONFIG_H`

```
tidy:
	$(TIDY) $(CURL_CFILES) $(TIDYFLAGS) -- $(curl_CPPFLAGS) $(CPPFLAGS) -DHAVE_CONFIG_H

```

[↑ Back to docs](Makefile_am_docs.md)

### `DUNITTESTS`

```
libcurltool_la_CPPFLAGS = $(AM_CPPFLAGS) \
                          -DCURL_STATICLIB -DUNITTESTS
libcurltool_la_CFLAGS =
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

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `dev`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)

### `different`

```
# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
checksrc:
```

[↑ Back to docs](Makefile_am_docs.md)

### `directory`

```

# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_am_docs.md)

### `disable`

```

# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_am_docs.md)

### `disabled`

```
else # USE_MANUAL
# built-in manual has been disabled, make a blank file
$(HUGE):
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


## E

### `EXTRA_DIST`

```

EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `echo`

```
HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
HUGEIT_1 =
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
curl_LDADD = $(top_builddir)/lib/libcurl.la @LIBCURL_LIBS@
else
curl_LDADD = $(top_builddir)/lib/libcurl.la @SSL_LIBS@ @ZLIB_LIBS@ @CURL_NETWORK_AND_T...
```

[↑ Back to docs](Makefile_am_docs.md)

### `embedded`

```
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out b...
```

[↑ Back to docs](Makefile_am_docs.md)

### `enabled`

```

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
```

[↑ Back to docs](Makefile_am_docs.md)

### `endif`

```
AM_CPPFLAGS += -DCURL_STATICLIB
endif
AM_CPPFLAGS += -DBUILDING_CURL
```

[↑ Back to docs](Makefile_am_docs.md)

### `ensure`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `env`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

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

### `fails`

```

# remove targets if the command fails
.DELETE_ON_ERROR:
```

[↑ Back to docs](Makefile_am_docs.md)

### `false`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfo...
```

[↑ Back to docs](Makefile_am_docs.md)

### `figured`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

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

### `formats`

```
# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
$(HUGE): $(ASCIIPAGE) $(MKHELP)
```

[↑ Back to docs](Makefile_am_docs.md)

### `from`

```

# CURL_FILES comes from Makefile.inc
curl_SOURCES = $(CURL_FILES)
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
# $(top_buildd...
```

[↑ Back to docs](Makefile_am_docs.md)

### `generates`

```
if HAVE_LIBZ
# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_am_docs.md)


## H

### `HAVE_LIBZ`

```

if HAVE_LIBZ
# This generates the tool_hugehelp.c file in both uncompressed and
```

[↑ Back to docs](Makefile_am_docs.md)

### `HAVE_WINDRES`

```
curl_SOURCES = $(CURL_FILES)
if HAVE_WINDRES
curl_SOURCES += $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_am_docs.md)

### `HUGE`

```
MKHELP=$(top_srcdir)/src/mkhelp.pl
HUGE=tool_hugehelp.c

```

[↑ Back to docs](Makefile_am_docs.md)

### `HUGECMD`

```

HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `HUGEIT_`

```

HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `HUGEIT_0`

```
HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
HUGEIT_1 =
```

[↑ Back to docs](Makefile_am_docs.md)

### `HUGEIT_1`

```
HUGEIT_0 = @echo "  HUGE    " $@;
HUGEIT_1 =
HUGEIT_ = $(HUGEIT_0)
```

[↑ Back to docs](Makefile_am_docs.md)

### `Here`

```
if USE_MANUAL
# Here are the stuff to create a built-in manual

```

[↑ Back to docs](Makefile_am_docs.md)

### `has`

```
else # USE_MANUAL
# built-in manual has been disabled, make a blank file
$(HUGE):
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

### `ifndef`

```
	$(HUGECMD) (echo '#include "tool_setup.h"' > $(HUGE);   \
	echo '#ifndef HAVE_LIBZ' >> $(HUGE);                    \
	$(PERL) $(MKHELP) < $(ASCIIPAGE...
```

[↑ Back to docs](Makefile_am_docs.md)

### `ignore`

```

# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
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

### `LC_ALL`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)

### `LIBCURL_LIBS`

```
if USE_EXPLICIT_LIB_DEPS
curl_LDADD = $(top_builddir)/lib/libcurl.la @LIBCURL_LIBS@
else
```

[↑ Back to docs](Makefile_am_docs.md)

### `LIBS`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_am_docs.md)

### `LINKFLAGS`

```
libcurltool_la_CFLAGS =
libcurltool_la_LDFLAGS = -static $(LINKFLAGS)
libcurltool_la_SOURCES = $(CURL_FILES)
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
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_am_docs.md)

### `libcurl`

```
#
# $(top_srcdir)/include is for libcurl's external include files
# $(top_builddir)/lib is for libcurl's generated lib/curl_config.h file
```

[↑ Back to docs](Makefile_am_docs.md)

### `libcurltool`

```
if BUILD_UNITTESTS
noinst_LTLIBRARIES = libcurltool.la
libcurltool_la_CPPFLAGS = $(AM_CPPFLAGS) \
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

### `listhelp`

```

listhelp:
	(cd $(top_srcdir)/docs/cmdline-opts && make listhelp)
```

[↑ Back to docs](Makefile_am_docs.md)

### `local`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)

### `locale`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)


## M

### `MAKE`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_am_docs.md)

### `MANOPT`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)

### `MKHELP`

```
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP=$(top_srcdir)/src/mkhelp.pl
HUGE=tool_hugehelp.c
```

[↑ Back to docs](Makefile_am_docs.md)

### `Makefile`

```

include Makefile.inc

```

[↑ Back to docs](Makefile_am_docs.md)

### `make`

```
else # USE_MANUAL
# built-in manual has been disabled, make a blank file
$(HUGE):
```

[↑ Back to docs](Makefile_am_docs.md)

### `manual`

```
if USE_MANUAL
# Here are the stuff to create a built-in manual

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
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `mkhelp`

```

EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc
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

### `NROFF`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)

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

### `null`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)


## O

### `only`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)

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

### `opts`

```
# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP=$(top_srcdir)/src/mkhelp.pl
```

[↑ Back to docs](Makefile_am_docs.md)

### `other`

```
# $(top_builddir)/src is for curl's generated src/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $...
```

[↑ Back to docs](Makefile_am_docs.md)

### `our`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_am_docs.md)

### `out`

```
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)


## P

### `PERL`

```
	echo '#ifndef HAVE_LIBZ' >> $(HUGE);                    \
	$(PERL) $(MKHELP) < $(ASCIIPAGE) >> $(HUGE);     \
	echo '#else' >> $(HUGE);              ...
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

### `plays`

```

# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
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
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $(top_srcdir)/src is for curl's src/tool_setup.h and "curl-private" fi...
```

[↑ Back to docs](Makefile_am_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)


## R

### `RCFLAGS`

```
.rc.o:
	$(RC) -I$(top_srcdir)/include -DCURL_EMBED_MANIFEST $(RCFLAGS) -i $< -o $@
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

### `remove`

```

# remove targets if the command fails
.DELETE_ON_ERROR:
```

[↑ Back to docs](Makefile_am_docs.md)

### `rules`

```
# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
checksrc:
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

### `SSL_LIBS`

```
else
curl_LDADD = $(top_builddir)/lib/libcurl.la @SSL_LIBS@ @ZLIB_LIBS@ @CURL_NETWORK_AND_TIME_LIBS@
endif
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
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script

```

[↑ Back to docs](Makefile_am_docs.md)

### `scripts`

```
checksrc:
	$(CHECKSRC)(@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(srcdir) \
	-W$(srcdir)/tool_hugehelp.c $(srcdir)/*.[ch])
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

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `since`

```

# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
```

[↑ Back to docs](Makefile_am_docs.md)

### `slightly`

```
# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
checksrc:
```

[↑ Back to docs](Makefile_am_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `source`

```

# ignore tool_hugehelp.c since it is generated source code and it plays
# by slightly different rules!
```

[↑ Back to docs](Makefile_am_docs.md)

### `sources`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `src`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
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

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
```

[↑ Back to docs](Makefile_am_docs.md)

### `strcpy`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `stuff`

```
if USE_MANUAL
# Here are the stuff to create a built-in manual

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

### `targets`

```

# remove targets if the command fails
.DELETE_ON_ERROR:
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

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
```

[↑ Back to docs](Makefile_am_docs.md)

### `text`

```
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
NROFF=env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out b...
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

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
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

### `tool_hugehelp`

```

CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
```

[↑ Back to docs](Makefile_am_docs.md)

### `tool_setup`

```
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $(top_srcdir)/src is for curl's src/tool_setup.h and "curl-private" fi...
```

[↑ Back to docs](Makefile_am_docs.md)

### `tool_version`

```
curl_SOURCES += $(CURL_RCFILES)
$(CURL_RCFILES): tool_version.h
endif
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
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_am_docs.md)


## U

### `USE_CPPFLAG_CURL_STATICLIB`

```

if USE_CPPFLAG_CURL_STATICLIB
AM_CPPFLAGS += -DCURL_STATICLIB
```

[↑ Back to docs](Makefile_am_docs.md)

### `USE_EXPLICIT_LIB_DEPS`

```

if USE_EXPLICIT_LIB_DEPS
curl_LDADD = $(top_builddir)/lib/libcurl.la @LIBCURL_LIBS@
```

[↑ Back to docs](Makefile_am_docs.md)

### `USE_MANUAL`

```

if USE_MANUAL
# Here are the stuff to create a built-in manual
```

[↑ Back to docs](Makefile_am_docs.md)

### `Uninitialized`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
```

[↑ Back to docs](Makefile_am_docs.md)

### `Use`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_am_docs.md)

### `uncompressed`

```
if HAVE_LIBZ
# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_am_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `unit`

```

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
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

### `VPATH`

```

# Use absolute directory to disable VPATH
ASCIIPAGE=$(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_am_docs.md)

### `valist`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS=-checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perfor...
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

### `with`

```

# if unit tests are enabled, build a static library to link them with
if BUILD_UNITTESTS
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


## Z

### `ZLIB_LIBS`

```
else
curl_LDADD = $(top_builddir)/lib/libcurl.la @SSL_LIBS@ @ZLIB_LIBS@ @CURL_NETWORK_AND_TIME_LIBS@
endif
```

[↑ Back to docs](Makefile_am_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
