# Keywords Index: Makefile.in

**Source:** `third_party/curl/src/Makefile.in`
**Total Keywords:** 500

---


## A

### `ACLOCAL`

```
subdir = src
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `ACLOCAL_M4`

```
subdir = src
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AMDEPBACKSLASH`

```
@am__fastdepCC_TRUE@	$(am__mv) $$depbase.Tpo $$depbase.Po
@AMDEP_TRUE@@am__fastdepCC_FALSE@	$(AM_V_CC)source='$<' object='$@' libtool=no @AMDEPBACKSLA...
```

[↑ Back to docs](Makefile_in_docs.md)

### `AMDEP_TRUE`

```

@AMDEP_TRUE@@am__include@ @am__quote@../lib/$(DEPDIR)/base64.Po@am__quote@ # am--include-marker
@AMDEP_TRUE@@am__include@ @am__quote@../lib/$(DEPDIR)...
```

[↑ Back to docs](Makefile_in_docs.md)

### `AMTAR`

```
ACLOCAL = @ACLOCAL@
AMTAR = @AMTAR@
AM_DEFAULT_VERBOSITY = @AM_DEFAULT_VERBOSITY@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_CFLAGS`

```
curl_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(AM_CFLAGS) $(CFLAGS) \
	$(curl_LDFLAGS) $(LDFLA...
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_CPPFLAGS`

```
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_CTAGSFLAGS`

```
	test -z "$(CTAGS_ARGS)$$unique" \
	  || $(CTAGS) $(CTAGSFLAGS) $(AM_CTAGSFLAGS) $(CTAGS_ARGS) \
	     $$unique
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_DEFAULT_V`

```
AM_V_lt = $(am__v_lt_@AM_V@)
am__v_lt_ = $(am__v_lt_@AM_DEFAULT_V@)
am__v_lt_0 = --silent
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_DEFAULT_VERBOSITY`

```
AMTAR = @AMTAR@
AM_DEFAULT_VERBOSITY = @AM_DEFAULT_VERBOSITY@
APACHECTL = @APACHECTL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_ETAGSFLAGS`

```
	  if test $$# -gt 0; then \
	    $(ETAGS) $(ETAGSFLAGS) $(AM_ETAGSFLAGS) $(ETAGS_ARGS) \
	      "$$@" $$unique; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_LDFLAGS`

```
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(AM_CFLAGS) $(CFLAGS) \
	$(AM_LDFLAGS) $(LDFLAGS) -o $@
AM_V_CCLD = $(am__v_CCLD_@AM_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_LIBTOOLFLAGS`

```
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
	$(libcurltool_la_CFLAGS) $(CFLAGS) $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_MAKEFLAGS`

```
	    *$$dep*) \
	      ( cd $(top_builddir) && $(MAKE) $(AM_MAKEFLAGS) am--refresh ) \
	        && { if test -f $@; then exit 0; else break; fi; }; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_UPDATE_INFO_DIR`

```
am__can_run_installinfo = \
  case $$AM_UPDATE_INFO_DIR in \
    n|no|NO) false;; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V`

```
libcurltool_la_OBJECTS = $(am_libcurltool_la_OBJECTS)
AM_V_lt = $(am__v_lt_@AM_V@)
am__v_lt_ = $(am__v_lt_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_CC`

```
	$(AM_CFLAGS) $(CFLAGS)
AM_V_CC = $(am__v_CC_@AM_V@)
am__v_CC_ = $(am__v_CC_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_CCLD`

```
	$(AM_LDFLAGS) $(LDFLAGS) -o $@
AM_V_CCLD = $(am__v_CCLD_@AM_V@)
am__v_CCLD_ = $(am__v_CCLD_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_GEN`

```
am__v_P_1 = :
AM_V_GEN = $(am__v_GEN_@AM_V@)
am__v_GEN_ = $(am__v_GEN_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_P`

```
	$(curl_LDFLAGS) $(LDFLAGS) -o $@
AM_V_P = $(am__v_P_@AM_V@)
am__v_P_ = $(am__v_P_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_at`

```
am__v_GEN_1 = 
AM_V_at = $(am__v_at_@AM_V@)
am__v_at_ = $(am__v_at_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_V_lt`

```
libcurltool_la_OBJECTS = $(am_libcurltool_la_OBJECTS)
AM_V_lt = $(am__v_lt_@AM_V@)
am__v_lt_ = $(am__v_lt_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `ANY`

```
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the impli...
```

[↑ Back to docs](Makefile_in_docs.md)

### `APACHECTL`

```
AM_DEFAULT_VERBOSITY = @AM_DEFAULT_VERBOSITY@
APACHECTL = @APACHECTL@
APXS = @APXS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `API`

```
# libcurl has sources that provide functions named curlx_* that are not part of
# the official API, but we reuse the code here to avoid duplication.
C...
```

[↑ Back to docs](Makefile_in_docs.md)

### `APXS`

```
APACHECTL = @APACHECTL@
APXS = @APXS@
AR = @AR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AR_FLAGS`

```
AR = @AR@
AR_FLAGS = @AR_FLAGS@
AS = @AS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ASCII`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_in_docs.md)

### `ASCIIPAGE`

```
# Use absolute directory to disable VPATH
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP = $(top_srcdir)/src/mkhelp.pl
```

[↑ Back to docs](Makefile_in_docs.md)

### `AUTOCONF`

```
AS = @AS@
AUTOCONF = @AUTOCONF@
AUTOHEADER = @AUTOHEADER@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AUTOHEADER`

```
AUTOCONF = @AUTOCONF@
AUTOHEADER = @AUTOHEADER@
AUTOMAKE = @AUTOMAKE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AUTOMAKE`

```
AUTOHEADER = @AUTOHEADER@
AUTOMAKE = @AUTOMAKE@
AWK = @AWK@
```

[↑ Back to docs](Makefile_in_docs.md)

### `AUTOMAKE_OPTIONS`

```
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc

```

[↑ Back to docs](Makefile_in_docs.md)

### `AWK`

```
# *not* preserved.
am__uniquify_input = $(AWK) '\
  BEGIN { nonempty = 0; } \
```

[↑ Back to docs](Makefile_in_docs.md)

### `abs_builddir`

```
ZSH_FUNCTIONS_DIR = @ZSH_FUNCTIONS_DIR@
abs_builddir = @abs_builddir@
abs_srcdir = @abs_srcdir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `abs_srcdir`

```
abs_builddir = @abs_builddir@
abs_srcdir = @abs_srcdir@
abs_top_builddir = @abs_top_builddir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `abs_top_builddir`

```
abs_srcdir = @abs_srcdir@
abs_top_builddir = @abs_top_builddir@
abs_top_srcdir = @abs_top_srcdir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `abs_top_srcdir`

```
abs_top_builddir = @abs_top_builddir@
abs_top_srcdir = @abs_top_srcdir@
ac_ct_AR = @ac_ct_AR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `absolute`

```

# Use absolute directory to disable VPATH
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_in_docs.md)

### `acinclude`

```
	$(top_srcdir)/m4/zz50-xc-ovr.m4 \
	$(top_srcdir)/m4/zz60-xc-ovr.m4 $(top_srcdir)/acinclude.m4 \
	$(top_srcdir)/configure.ac
```

[↑ Back to docs](Makefile_in_docs.md)

### `aclocal`

```
subdir = src
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `all`

```
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
install_sh_PROGRAM = $(install_sh) -c
```

[↑ Back to docs](Makefile_in_docs.md)

### `already`

```
# being currently built and tested are searched before the library which
# might possibly already be installed in the system.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__aclocal_m4_deps`

```
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_1`

```
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_2`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
subdir = src
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__can_run_installinfo`

```
	$(am__curl_SOURCES_DIST)
am__can_run_installinfo = \
  case $$AM_UPDATE_INFO_DIR in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__cd`

```
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__configure_deps`

```
	$(top_srcdir)/configure.ac
am__configure_deps = $(am__aclocal_m4_deps) $(CONFIGURE_DEPENDENCIES) \
	$(ACLOCAL_M4)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__define_uniq_tagged_files`

```
# for different programs/libraries.
am__define_uniq_tagged_files = \
  list='$(am__tagged_files)'; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__depfiles_remade`

```
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ../lib/$(DEPDIR)/base64.Po \
	../lib/$(DEPDIR)/curl_multibyte.Po ../lib/$(DEPDIR)/dynbuf.Po...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__dirstamp`

```
	libcurltool_la-tool_xattr.lo libcurltool_la-var.lo
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = ../lib/libcurltool_la-base64.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__empty`

```
	esac;
$(srcdir)/Makefile.inc $(am__empty):

```

[↑ Back to docs](Makefile_in_docs.md)

### `am__include`

```
ac_ct_DUMPBIN = @ac_ct_DUMPBIN@
am__include = @am__include@
am__leading_dot = @am__leading_dot@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__installdirs`

```
CONFIG_CLEAN_VPATH_FILES =
am__installdirs = "$(DESTDIR)$(bindir)"
PROGRAMS = $(bin_PROGRAMS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__is_gnu_make`

```
VPATH = @srcdir@
am__is_gnu_make = { \
  if test -z '$(MAKELEVEL)'; then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__leading_dot`

```
	libcurltool_la-tool_xattr.lo libcurltool_la-var.lo
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = ../lib/libcurltool_la-base64.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__make_dryrun`

```
  test $$has_opt = yes
am__make_dryrun = (target_option=n; $(am__make_running_with_option))
am__make_keepgoing = (target_option=k; $(am__make_running_...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__make_keepgoing`

```
am__make_dryrun = (target_option=n; $(am__make_running_with_option))
am__make_keepgoing = (target_option=k; $(am__make_running_with_option))
pkgdatadi...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__make_running_with_option`

```
}
am__make_running_with_option = \
  case $${target_option-} in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__maybe_remake_depfiles`

```
depcomp = $(SHELL) $(top_srcdir)/depcomp
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ../lib/$(DEPDIR)/base64.Po \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__mv`

```
	./$(DEPDIR)/var.Po
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__nodep`

```
@AMDEP_TRUE@@am__fastdepCC_FALSE@	DEPDIR=$(DEPDIR) $(CCDEPMODE) $(depcomp) @AMDEPBACKSLASH@
@am__fastdepCC_FALSE@	$(AM_V_CC@am__nodep@)$(COMPILE) -c -...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_1`

```
	tool_writeout_json.h tool_xattr.h var.h
am__objects_1 = libcurltool_la-slist_wc.lo libcurltool_la-terminal.lo \
	libcurltool_la-tool_binmode.lo libcu...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_2`

```
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = ../lib/libcurltool_la-base64.lo \
	../lib/libcurltool_la-curl_multibyte.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_3`

```
	../lib/libcurltool_la-warnless.lo
am__objects_3 =
am__objects_4 = $(am__objects_1) $(am__objects_2) $(am__objects_3)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_4`

```
am__objects_3 =
am__objects_4 = $(am__objects_1) $(am__objects_2) $(am__objects_3)
@BUILD_UNITTESTS_TRUE@am_libcurltool_la_OBJECTS = $(am__objects_4)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_5`

```
	tool_writeout_json.h tool_xattr.h var.h curl.rc
am__objects_5 = slist_wc.$(OBJEXT) terminal.$(OBJEXT) \
	tool_binmode.$(OBJEXT) tool_bname.$(OBJEXT) ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_6`

```
	tool_xattr.$(OBJEXT) var.$(OBJEXT)
am__objects_6 = ../lib/base64.$(OBJEXT) \
	../lib/curl_multibyte.$(OBJEXT) ../lib/dynbuf.$(OBJEXT) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_7`

```
	../lib/warnless.$(OBJEXT)
am__objects_7 = $(am__objects_5) $(am__objects_6) $(am__objects_3)
am__objects_8 = curl.$(OBJEXT)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_8`

```
am__objects_7 = $(am__objects_5) $(am__objects_6) $(am__objects_3)
am__objects_8 = curl.$(OBJEXT)
@HAVE_WINDRES_TRUE@am__objects_9 = $(am__objects_8)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_9`

```
am__objects_8 = curl.$(OBJEXT)
@HAVE_WINDRES_TRUE@am__objects_9 = $(am__objects_8)
am_curl_OBJECTS = $(am__objects_7) $(am__objects_9)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__quote`

```
am__leading_dot = @am__leading_dot@
am__quote = @am__quote@
am__tar = @am__tar@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__tagged_files`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__tar`

```
am__quote = @am__quote@
am__tar = @am__tar@
am__untar = @am__untar@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__uniquify_input`

```
# *not* preserved.
am__uniquify_input = $(AWK) '\
  BEGIN { nonempty = 0; } \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__untar`

```
am__tar = @am__tar@
am__untar = @am__untar@
bindir = @bindir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_at_`

```
am__v_GEN_1 = 
AM_V_at = $(am__v_at_@AM_V@)
am__v_at_ = $(am__v_at_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_at_0`

```
am__v_at_ = $(am__v_at_@AM_DEFAULT_V@)
am__v_at_0 = @
am__v_at_1 = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_at_1`

```
am__v_at_0 = @
am__v_at_1 = 
DEFAULT_INCLUDES = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_lt_`

```
libcurltool_la_OBJECTS = $(am_libcurltool_la_OBJECTS)
AM_V_lt = $(am__v_lt_@AM_V@)
am__v_lt_ = $(am__v_lt_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_lt_0`

```
am__v_lt_ = $(am__v_lt_@AM_DEFAULT_V@)
am__v_lt_0 = --silent
am__v_lt_1 = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__v_lt_1`

```
am__v_lt_0 = --silent
am__v_lt_1 = 
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am_libcurltool_la_rpath`

```
	$(LDFLAGS) -o $@
@BUILD_UNITTESTS_TRUE@am_libcurltool_la_rpath =
am__curl_SOURCES_DIST = slist_wc.c terminal.c tool_binmode.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `amissl`

```
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `among`

```
# Make sure the list of sources is unique.  This is necessary because,
# e.g., the same source file might be shared among _SOURCES variables
# for dif...
```

[↑ Back to docs](Makefile_in_docs.md)

### `analyzer`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `and`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `appear`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_in_docs.md)

### `are`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `assigned`

```

# curl_SOURCES is special and gets assigned in src/Makefile.am
CURL_FILES = $(CURL_CFILES) $(CURLX_CFILES) $(CURL_HFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `automake`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `avoid`

```
# libcurl has sources that provide functions named curlx_* that are not part of
# the official API, but we reuse the code here to avoid duplication.
C...
```

[↑ Back to docs](Makefile_in_docs.md)


## B

### `BEGIN`

```
am__uniquify_input = $(AWK) '\
  BEGIN { nonempty = 0; } \
  { items[$$0] = 1; nonempty = 1; } \
```

[↑ Back to docs](Makefile_in_docs.md)

### `BLANK_AT_MAKETIME`

```
AWK = @AWK@
BLANK_AT_MAKETIME = @BLANK_AT_MAKETIME@
CADDY = @CADDY@
```

[↑ Back to docs](Makefile_in_docs.md)

### `BUILD_UNITTESTS_TRUE`

```
am__objects_4 = $(am__objects_1) $(am__objects_2) $(am__objects_3)
@BUILD_UNITTESTS_TRUE@am_libcurltool_la_OBJECTS = $(am__objects_4)
libcurltool_la_O...
```

[↑ Back to docs](Makefile_in_docs.md)

### `BUILT_SOURCES`

```
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
	$(MAKE) $(AM_MAKEFLAGS) distdir-am
```

[↑ Back to docs](Makefile_in_docs.md)

### `backslash`

```
# ./src/Makefile.inc
# Using the backslash as line continuation character might be problematic with
# some make flavours. If we ever want to change th...
```

[↑ Back to docs](Makefile_in_docs.md)

### `base64`

```
	tool_util.c tool_vms.c tool_writeout.c tool_writeout_json.c \
	tool_xattr.c var.c ../lib/base64.c ../lib/curl_multibyte.c \
	../lib/dynbuf.c ../lib/n...
```

[↑ Back to docs](Makefile_in_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_in_docs.md)

### `bearssl`

```
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
	$(top_srcdir)/m4/curl-compilers.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `because`

```
'
# Make sure the list of sources is unique.  This is necessary because,
# e.g., the same source file might be shared among _SOURCES variables
```

[↑ Back to docs](Makefile_in_docs.md)

### `been`

```

# built-in manual has been disabled, make a blank file
@USE_MANUAL_FALSE@$(HUGE):
```

[↑ Back to docs](Makefile_in_docs.md)

### `before`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_in_docs.md)

### `being`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_in_docs.md)

### `belong`

```
# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
# ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `binaries`

```

# libcurl sources to include in curltool lib we use for test binaries
CURLTOOL_LIBCURL_CFILES = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `bindir`

```
CONFIG_CLEAN_VPATH_FILES =
am__installdirs = "$(DESTDIR)$(bindir)"
PROGRAMS = $(bin_PROGRAMS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `blank`

```

# built-in manual has been disabled, make a blank file
@USE_MANUAL_FALSE@$(HUGE):
```

[↑ Back to docs](Makefile_in_docs.md)

### `borrowed`

```
# $(top_builddir)/src is for curl's generated src/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `both`

```

# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_in_docs.md)

### `break`

```
    case $$flg in \
      *$$target_option*) has_opt=yes; break;; \
    esac; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `build`

```
POST_UNINSTALL = :
build_triplet = @build@
host_triplet = @host@
```

[↑ Back to docs](Makefile_in_docs.md)

### `build_alias`

```
build = @build@
build_alias = @build_alias@
build_cpu = @build_cpu@
```

[↑ Back to docs](Makefile_in_docs.md)

### `build_cpu`

```
build_alias = @build_alias@
build_cpu = @build_cpu@
build_os = @build_os@
```

[↑ Back to docs](Makefile_in_docs.md)

### `build_os`

```
build_cpu = @build_cpu@
build_os = @build_os@
build_vendor = @build_vendor@
```

[↑ Back to docs](Makefile_in_docs.md)

### `build_triplet`

```
POST_UNINSTALL = :
build_triplet = @build@
host_triplet = @host@
```

[↑ Back to docs](Makefile_in_docs.md)

### `build_vendor`

```
build_os = @build_os@
build_vendor = @build_vendor@
builddir = @builddir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `builddir`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
CONFIG_CLEAN_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `builds`

```

# for debug builds, we scan the sources on all regular make invokes
@DEBUGBUILD_TRUE@all-local: checksrc
```

[↑ Back to docs](Makefile_in_docs.md)

### `built`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_in_docs.md)

### `but`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)


## C

### `CADDY`

```
BLANK_AT_MAKETIME = @BLANK_AT_MAKETIME@
CADDY = @CADDY@
CC = @CC@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CCDEPMODE`

```
CC = @CC@
CCDEPMODE = @CCDEPMODE@

```

[↑ Back to docs](Makefile_in_docs.md)

### `CCLD`

```
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
	$(libcurltool_la_CFLAGS) $(CFLAGS) $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CDPATH`

```
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
```

[↑ Back to docs](Makefile_in_docs.md)

### `CFLAGS`

```
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
	$(libcurltool_la_CFLAGS) $(CFLAGS) $(libcurltool_la_LDFLAGS) \
	$(LDFLAGS) -o $@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CFLAG_CURL_SYMBOL_HIDING`

```
CFLAGS = @CFLAGS@ @CURL_CFLAG_EXTRAS@
CFLAG_CURL_SYMBOL_HIDING = @CFLAG_CURL_SYMBOL_HIDING@
CONFIGURE_OPTIONS = @CONFIGURE_OPTIONS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CHECKSRC`

```
HUGEIT_ = $(HUGEIT_0)
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_in_docs.md)

### `CLEANFILES`

```
@BUILD_UNITTESTS_TRUE@libcurltool_la_SOURCES = $(CURL_FILES)
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appe...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CMakeLists`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_in_docs.md)

### `COMPILE`

```
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIGURE_DEPENDENCIES`

```
	$(top_srcdir)/configure.ac
am__configure_deps = $(am__aclocal_m4_deps) $(CONFIGURE_DEPENDENCIES) \
	$(ACLOCAL_M4)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIGURE_OPTIONS`

```
CFLAG_CURL_SYMBOL_HIDING = @CFLAG_CURL_SYMBOL_HIDING@
CONFIGURE_OPTIONS = @CONFIGURE_OPTIONS@
CPP = @CPP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_CLEAN_FILES`

```
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
CONFIG_CLEAN_FILES =
CONFIG_CLEAN_VPATH_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_CLEAN_VPATH_FILES`

```
CONFIG_CLEAN_FILES =
CONFIG_CLEAN_VPATH_FILES =
am__installdirs = "$(DESTDIR)$(bindir)"
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_HEADER`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
CONFIG_CLEAN_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_STATUS_DEPENDENCIES`

```

$(top_builddir)/config.status: $(top_srcdir)/configure $(CONFIG_STATUS_DEPENDENCIES)
	cd $(top_builddir) && $(MAKE) $(AM_MAKEFLAGS) am--refresh
```

[↑ Back to docs](Makefile_in_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_in_docs.md)

### `CPP`

```
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CPPFLAGS`

```
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CPPFLAG_CURL_STATICLIB`

```
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CSCOPE`

```
CPPFLAG_CURL_STATICLIB = @CPPFLAG_CURL_STATICLIB@
CSCOPE = @CSCOPE@
CTAGS = @CTAGS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CSOURCES`

```
# CSRC2 = file4.c file5.c file6.c
# CSOURCES = $(CSRC1) $(CSRC2)

```

[↑ Back to docs](Makefile_in_docs.md)

### `CSRC1`

```
# we should consider this idea :
# CSRC1 = file1.c file2.c file3.c
# CSRC2 = file4.c file5.c file6.c
```

[↑ Back to docs](Makefile_in_docs.md)

### `CSRC2`

```
# CSRC1 = file1.c file2.c file3.c
# CSRC2 = file4.c file5.c file6.c
# CSOURCES = $(CSRC1) $(CSRC2)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CS_`

```
HUGEIT_ = $(HUGEIT_0)
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_in_docs.md)

### `CS_0`

```
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
CS_1 = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `CS_1`

```
CS_0 = @echo "  RUN     " $@;
CS_1 = 
CS_ = $(CS_0)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CTAGS`

```
CSCOPE = @CSCOPE@
CTAGS = @CTAGS@
CURLVERSION = @CURLVERSION@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CTAGSFLAGS`

```
	test -z "$(CTAGS_ARGS)$$unique" \
	  || $(CTAGS) $(CTAGSFLAGS) $(AM_CTAGSFLAGS) $(CTAGS_ARGS) \
	     $$unique
```

[↑ Back to docs](Makefile_in_docs.md)

### `CTAGS_ARGS`

```
	$(am__define_uniq_tagged_files); \
	test -z "$(CTAGS_ARGS)$$unique" \
	  || $(CTAGS) $(CTAGSFLAGS) $(AM_CTAGSFLAGS) $(CTAGS_ARGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURDIR`

```
    true; \
  elif test -n '$(MAKE_VERSION)' && test -n '$(CURDIR)'; then \
    true; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURLTOOL_LIBCURL_CFILES`

```
# libcurl sources to include in curltool lib we use for test binaries
CURLTOOL_LIBCURL_CFILES = \
  ../lib/base64.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURLVERSION`

```
CTAGS = @CTAGS@
CURLVERSION = @CURLVERSION@
CURL_CA_BUNDLE = @CURL_CA_BUNDLE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURLX_CFILES`

```
# the official API, but we reuse the code here to avoid duplication.
CURLX_CFILES = \
  ../lib/base64.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURLX_HFILES`

```

CURLX_HFILES = \
  ../lib/curl_ctype.h \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_CA_BUNDLE`

```
CURLVERSION = @CURLVERSION@
CURL_CA_BUNDLE = @CURL_CA_BUNDLE@
CURL_CFLAG_EXTRAS = @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_CFILES`

```
# libcurl sources to include in curltool lib we use for test binaries
CURLTOOL_LIBCURL_CFILES = \
  ../lib/base64.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_CFLAG_EXTRAS`

```
# This might hold -Werror
CFLAGS = @CFLAGS@ @CURL_CFLAG_EXTRAS@
CFLAG_CURL_SYMBOL_HIDING = @CFLAG_CURL_SYMBOL_HIDING@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_DICT`

```
CURL_CFLAG_EXTRAS = @CURL_CFLAG_EXTRAS@
CURL_DISABLE_DICT = @CURL_DISABLE_DICT@
CURL_DISABLE_FILE = @CURL_DISABLE_FILE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_FILE`

```
CURL_DISABLE_DICT = @CURL_DISABLE_DICT@
CURL_DISABLE_FILE = @CURL_DISABLE_FILE@
CURL_DISABLE_FTP = @CURL_DISABLE_FTP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_FTP`

```
CURL_DISABLE_FILE = @CURL_DISABLE_FILE@
CURL_DISABLE_FTP = @CURL_DISABLE_FTP@
CURL_DISABLE_GOPHER = @CURL_DISABLE_GOPHER@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_GOPHER`

```
CURL_DISABLE_FTP = @CURL_DISABLE_FTP@
CURL_DISABLE_GOPHER = @CURL_DISABLE_GOPHER@
CURL_DISABLE_HTTP = @CURL_DISABLE_HTTP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_HTTP`

```
CURL_DISABLE_GOPHER = @CURL_DISABLE_GOPHER@
CURL_DISABLE_HTTP = @CURL_DISABLE_HTTP@
CURL_DISABLE_IMAP = @CURL_DISABLE_IMAP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_IMAP`

```
CURL_DISABLE_HTTP = @CURL_DISABLE_HTTP@
CURL_DISABLE_IMAP = @CURL_DISABLE_IMAP@
CURL_DISABLE_LDAP = @CURL_DISABLE_LDAP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_LDAP`

```
CURL_DISABLE_IMAP = @CURL_DISABLE_IMAP@
CURL_DISABLE_LDAP = @CURL_DISABLE_LDAP@
CURL_DISABLE_LDAPS = @CURL_DISABLE_LDAPS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_LDAPS`

```
CURL_DISABLE_LDAP = @CURL_DISABLE_LDAP@
CURL_DISABLE_LDAPS = @CURL_DISABLE_LDAPS@
CURL_DISABLE_MQTT = @CURL_DISABLE_MQTT@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_MQTT`

```
CURL_DISABLE_LDAPS = @CURL_DISABLE_LDAPS@
CURL_DISABLE_MQTT = @CURL_DISABLE_MQTT@
CURL_DISABLE_POP3 = @CURL_DISABLE_POP3@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_POP3`

```
CURL_DISABLE_MQTT = @CURL_DISABLE_MQTT@
CURL_DISABLE_POP3 = @CURL_DISABLE_POP3@
CURL_DISABLE_PROXY = @CURL_DISABLE_PROXY@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_PROXY`

```
CURL_DISABLE_POP3 = @CURL_DISABLE_POP3@
CURL_DISABLE_PROXY = @CURL_DISABLE_PROXY@
CURL_DISABLE_RTSP = @CURL_DISABLE_RTSP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_RTSP`

```
CURL_DISABLE_PROXY = @CURL_DISABLE_PROXY@
CURL_DISABLE_RTSP = @CURL_DISABLE_RTSP@
CURL_DISABLE_SMB = @CURL_DISABLE_SMB@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_SMB`

```
CURL_DISABLE_RTSP = @CURL_DISABLE_RTSP@
CURL_DISABLE_SMB = @CURL_DISABLE_SMB@
CURL_DISABLE_SMTP = @CURL_DISABLE_SMTP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_SMTP`

```
CURL_DISABLE_SMB = @CURL_DISABLE_SMB@
CURL_DISABLE_SMTP = @CURL_DISABLE_SMTP@
CURL_DISABLE_TELNET = @CURL_DISABLE_TELNET@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_TELNET`

```
CURL_DISABLE_SMTP = @CURL_DISABLE_SMTP@
CURL_DISABLE_TELNET = @CURL_DISABLE_TELNET@
CURL_DISABLE_TFTP = @CURL_DISABLE_TFTP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_DISABLE_TFTP`

```
CURL_DISABLE_TELNET = @CURL_DISABLE_TELNET@
CURL_DISABLE_TFTP = @CURL_DISABLE_TFTP@
CURL_LT_SHLIB_VERSIONED_FLAVOUR = @CURL_LT_SHLIB_VERSIONED_FLAVOUR...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_FILES`

```
# curl_SOURCES is special and gets assigned in src/Makefile.am
CURL_FILES = $(CURL_CFILES) $(CURLX_CFILES) $(CURL_HFILES)

```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_HFILES`

```

CURL_HFILES = \
  slist_wc.h \
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LDFLAGS_BIN`

```
curl_SOURCES = $(CURL_FILES) $(am__append_2)
curl_LDFLAGS = $(AM_LDFLAGS) $(CURL_LDFLAGS_BIN)
@USE_EXPLICIT_LIB_DEPS_FALSE@curl_LDADD = $(top_builddir...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_VERSIONED_FLAVOUR`

```
CURL_DISABLE_TFTP = @CURL_DISABLE_TFTP@
CURL_LT_SHLIB_VERSIONED_FLAVOUR = @CURL_LT_SHLIB_VERSIONED_FLAVOUR@
CURL_NETWORK_AND_TIME_LIBS = @CURL_NETWORK...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_NETWORK_AND_TIME_LIBS`

```
CURL_LT_SHLIB_VERSIONED_FLAVOUR = @CURL_LT_SHLIB_VERSIONED_FLAVOUR@
CURL_NETWORK_AND_TIME_LIBS = @CURL_NETWORK_AND_TIME_LIBS@
CURL_NETWORK_LIBS = @CUR...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_NETWORK_LIBS`

```
CURL_NETWORK_AND_TIME_LIBS = @CURL_NETWORK_AND_TIME_LIBS@
CURL_NETWORK_LIBS = @CURL_NETWORK_LIBS@
CURL_WITH_MULTI_SSL = @CURL_WITH_MULTI_SSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_RCFILES`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
subdir = src
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_WITH_MULTI_SSL`

```
CURL_NETWORK_LIBS = @CURL_NETWORK_LIBS@
CURL_WITH_MULTI_SSL = @CURL_WITH_MULTI_SSL@
CYGPATH_W = @CYGPATH_W@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CYGPATH_W`

```
CURL_WITH_MULTI_SSL = @CURL_WITH_MULTI_SSL@
CYGPATH_W = @CYGPATH_W@
DEFAULT_SSL_BACKEND = @DEFAULT_SSL_BACKEND@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Copyright`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `case`

```
am__make_running_with_option = \
  case $${target_option-} in \
      ?) ;; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `causing`

```

# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.per...
```

[↑ Back to docs](Makefile_in_docs.md)

### `change`

```
# Using the backslash as line continuation character might be problematic with
# some make flavours. If we ever want to change this in a portable mann...
```

[↑ Back to docs](Makefile_in_docs.md)

### `character`

```
# ./src/Makefile.inc
# Using the backslash as line continuation character might be problematic with
# some make flavours. If we ever want to change th...
```

[↑ Back to docs](Makefile_in_docs.md)

### `characters`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_in_docs.md)

### `check`

```
	$(top_srcdir)/m4/xc-am-iface.m4 \
	$(top_srcdir)/m4/xc-cc-check.m4 \
	$(top_srcdir)/m4/xc-lt-iface.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `checks`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_in_docs.md)

### `checksrc`

```
EXTRA_DIST = mkhelp.pl \
 Makefile.mk curl.rc Makefile.inc CMakeLists.txt .checksrc

```

[↑ Back to docs](Makefile_in_docs.md)

### `chmod`

```
	    if test -d "$(distdir)/$$file"; then \
	      find "$(distdir)/$$file" -type d ! -perm -700 -exec chmod u+rwx {} \;; \
	    fi; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `clang`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `clean`

```

clean-binPROGRAMS:
	@list='$(bin_PROGRAMS)'; test -n "$$list" || exit 0; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `cmdline`

```
# Use absolute directory to disable VPATH
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP = $(top_srcdir)/src/mkhelp.pl
```

[↑ Back to docs](Makefile_in_docs.md)

### `code`

```
# libcurl has sources that provide functions named curlx_* that are not part of
# the official API, but we reuse the code here to avoid duplication.
C...
```

[↑ Back to docs](Makefile_in_docs.md)

### `comes`

```

# CURL_FILES comes from Makefile.inc
curl_SOURCES = $(CURL_FILES) $(am__append_2)
```

[↑ Back to docs](Makefile_in_docs.md)

### `command`

```
maintainer-clean-generic:
	@echo "This command is intended for maintainers to use"
	@echo "it deletes files that may require special tools to rebuild....
```

[↑ Back to docs](Makefile_in_docs.md)

### `compile`

```
	$(top_srcdir)/m4/curl-bearssl.m4 \
	$(top_srcdir)/m4/curl-compilers.m4 \
	$(top_srcdir)/m4/curl-confopts.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `compilers`

```
	$(top_srcdir)/m4/curl-bearssl.m4 \
	$(top_srcdir)/m4/curl-compilers.m4 \
	$(top_srcdir)/m4/curl-confopts.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `compressed`

```

# This generates the tool_hugehelp.c file in both uncompressed and
# compressed formats.
```

[↑ Back to docs](Makefile_in_docs.md)

### `config`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@

```

[↑ Back to docs](Makefile_in_docs.md)

### `configure`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@

```

[↑ Back to docs](Makefile_in_docs.md)

### `configure_input`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@

```

[↑ Back to docs](Makefile_in_docs.md)

### `confopts`

```
	$(top_srcdir)/m4/curl-compilers.m4 \
	$(top_srcdir)/m4/curl-confopts.m4 \
	$(top_srcdir)/m4/curl-functions.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `consider`

```
# some make flavours. If we ever want to change this in a portable manner then
# we should consider this idea :
# CSRC1 = file1.c file2.c file3.c
```

[↑ Back to docs](Makefile_in_docs.md)

### `continuation`

```
# ./src/Makefile.inc
# Using the backslash as line continuation character might be problematic with
# some make flavours. If we ever want to change th...
```

[↑ Back to docs](Makefile_in_docs.md)

### `continue`

```
  for flg in $$sane_makeflags; do \
    test $$skip_next = yes && { skip_next=no; continue; }; \
    case $$flg in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Makefile_in_docs.md)

### `copy`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `core`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `create`

```

# Here are the stuff to create a built-in manual

```

[↑ Back to docs](Makefile_in_docs.md)

### `cscope`

```
	  && gtags -i $(GTAGS_ARGS) "$$here"
cscopelist: cscopelist-am

```

[↑ Back to docs](Makefile_in_docs.md)

### `cscopelist`

```
	  && gtags -i $(GTAGS_ARGS) "$$here"
cscopelist: cscopelist-am

```

[↑ Back to docs](Makefile_in_docs.md)

### `ctags`

```
	fi
ctags: ctags-am

```

[↑ Back to docs](Makefile_in_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_config`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
CONFIG_CLEAN_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_ctype`

```
CURLX_HFILES = \
  ../lib/curl_ctype.h \
  ../lib/curl_multibyte.h \
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_multibyte`

```
	tool_util.c tool_vms.c tool_writeout.c tool_writeout_json.c \
	tool_xattr.c var.c ../lib/base64.c ../lib/curl_multibyte.c \
	../lib/dynbuf.c ../lib/n...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_setup`

```
# $(top_builddir)/src is for curl's generated src/curl_config.h file
# $(top_srcdir)/lib for libcurl's lib/curl_setup.h and other "borrowed" files
# $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curltool`

```
LTLIBRARIES = $(noinst_LTLIBRARIES)
libcurltool_la_LIBADD =
am__libcurltool_la_SOURCES_DIST = slist_wc.c terminal.c tool_binmode.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `curlx_`

```

# libcurl has sources that provide functions named curlx_* that are not part of
# the official API, but we reuse the code here to avoid duplication.
```

[↑ Back to docs](Makefile_in_docs.md)

### `currently`

```
# $(top_builddir), to ensure that these paths which belong to the library
# being currently built and tested are searched before the library which
# m...
```

[↑ Back to docs](Makefile_in_docs.md)


## D

### `DBUILDING_CURL`

```
	-I$(top_builddir)/src -I$(top_srcdir)/lib -I$(top_srcdir)/src \
	$(am__append_1) -DBUILDING_CURL

```

[↑ Back to docs](Makefile_in_docs.md)

### `DCURL_EMBED_MANIFEST`

```
@HAVE_WINDRES_TRUE@.rc.o:
@HAVE_WINDRES_TRUE@	$(RC) -I$(top_srcdir)/include -DCURL_EMBED_MANIFEST $(RCFLAGS) -i $< -o $@

```

[↑ Back to docs](Makefile_in_docs.md)

### `DCURL_STATICLIB`

```
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEBUGBUILD_FALSE`

```
check: check-am
@DEBUGBUILD_FALSE@all-local:
all-am: Makefile $(PROGRAMS) $(LTLIBRARIES) all-local
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEBUGBUILD_TRUE`

```
# for debug builds, we scan the sources on all regular make invokes
@DEBUGBUILD_TRUE@all-local: checksrc

```

[↑ Back to docs](Makefile_in_docs.md)

### `DEFAULT_INCLUDES`

```
am__v_at_1 = 
DEFAULT_INCLUDES = 
depcomp = $(SHELL) $(top_srcdir)/depcomp
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEFAULT_SSL_BACKEND`

```
CYGPATH_W = @CYGPATH_W@
DEFAULT_SSL_BACKEND = @DEFAULT_SSL_BACKEND@
DEFS = @DEFS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEFS`

```
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `DELETE_ON_ERROR`

```
# remove targets if the command fails
.DELETE_ON_ERROR:
@HAVE_WINDRES_TRUE@$(CURL_RCFILES): tool_version.h
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEPDIR`

```
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ../lib/$(DEPDIR)/base64.Po \
	../lib/$(DEPDIR)/curl_multibyte.Po ../lib/$(DEPDIR)/dynbuf.Po...
```

[↑ Back to docs](Makefile_in_docs.md)

### `DESTDIR`

```
CONFIG_CLEAN_VPATH_FILES =
am__installdirs = "$(DESTDIR)$(bindir)"
PROGRAMS = $(bin_PROGRAMS)
```

[↑ Back to docs](Makefile_in_docs.md)

### `DHAVE_CONFIG_H`

```
tidy:
	$(TIDY) $(CURL_CFILES) $(TIDYFLAGS) -- $(curl_CPPFLAGS) $(CPPFLAGS) -DHAVE_CONFIG_H

```

[↑ Back to docs](Makefile_in_docs.md)

### `DISTFILES`

```
	$(top_srcdir)/depcomp
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
ACLOCAL = @ACLOCAL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DIST_COMMON`

```
	$(ACLOCAL_M4)
DIST_COMMON = $(srcdir)/Makefile.am $(am__DIST_COMMON)
mkinstalldirs = $(install_sh) -d
```

[↑ Back to docs](Makefile_in_docs.md)

### `DIST_SOURCES`

```
SOURCES = $(libcurltool_la_SOURCES) $(curl_SOURCES)
DIST_SOURCES = $(am__libcurltool_la_SOURCES_DIST) \
	$(am__curl_SOURCES_DIST)
```

[↑ Back to docs](Makefile_in_docs.md)

### `DLLTOOL`

```
DEPDIR = @DEPDIR@
DLLTOOL = @DLLTOOL@
DSYMUTIL = @DSYMUTIL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DSYMUTIL`

```
DLLTOOL = @DLLTOOL@
DSYMUTIL = @DSYMUTIL@
DUMPBIN = @DUMPBIN@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DUMPBIN`

```
DSYMUTIL = @DSYMUTIL@
DUMPBIN = @DUMPBIN@
ECHO_C = @ECHO_C@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DUNITTESTS`

```
@BUILD_UNITTESTS_TRUE@libcurltool_la_CPPFLAGS = $(AM_CPPFLAGS) \
@BUILD_UNITTESTS_TRUE@                          -DCURL_STATICLIB -DUNITTESTS

```

[↑ Back to docs](Makefile_in_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `data`

```
am__make_keepgoing = (target_option=k; $(am__make_running_with_option))
pkgdatadir = $(datadir)/@PACKAGE@
pkgincludedir = $(includedir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `datadir`

```
am__make_keepgoing = (target_option=k; $(am__make_running_with_option))
pkgdatadir = $(datadir)/@PACKAGE@
pkgincludedir = $(includedir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `datarootdir`

```
datadir = @datadir@
datarootdir = @datarootdir@
docdir = @docdir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `debug`

```

# for debug builds, we scan the sources on all regular make invokes
@DEBUGBUILD_TRUE@all-local: checksrc
```

[↑ Back to docs](Makefile_in_docs.md)

### `deletes`

```
	@echo "This command is intended for maintainers to use"
	@echo "it deletes files that may require special tools to rebuild."
clean: clean-am
```

[↑ Back to docs](Makefile_in_docs.md)

### `dep`

```
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `depbase`

```
.c.o:
@am__fastdepCC_TRUE@	$(AM_V_CC)depbase=`echo $@ | sed 's|[^/]*$$|$(DEPDIR)/&|;s|\.o$$||'`;\
@am__fastdepCC_TRUE@	$(COMPILE) -MT $@ -MD -MP -MF $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `depcomp`

```
DEFAULT_INCLUDES = 
depcomp = $(SHELL) $(top_srcdir)/depcomp
am__maybe_remake_depfiles = depfiles
```

[↑ Back to docs](Makefile_in_docs.md)

### `depfiles`

```
depcomp = $(SHELL) $(top_srcdir)/depcomp
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ../lib/$(DEPDIR)/base64.Po \
```

[↑ Back to docs](Makefile_in_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_in_docs.md)

### `dev`

```
    n|no|NO) false;; \
    *) (install-info --version) >/dev/null 2>&1;; \
  esac
```

[↑ Back to docs](Makefile_in_docs.md)

### `different`

```
# e.g., the same source file might be shared among _SOURCES variables
# for different programs/libraries.
am__define_uniq_tagged_files = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `dir`

```

VPATH = @srcdir@
am__is_gnu_make = { \
```

[↑ Back to docs](Makefile_in_docs.md)

### `directory`

```

# Use absolute directory to disable VPATH
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_in_docs.md)

### `dirs`

```
DIST_COMMON = $(srcdir)/Makefile.am $(am__DIST_COMMON)
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
```

[↑ Back to docs](Makefile_in_docs.md)

### `dirstamp`

```
	libcurltool_la-tool_xattr.lo libcurltool_la-var.lo
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = ../lib/libcurltool_la-base64.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `disable`

```

# Use absolute directory to disable VPATH
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
```

[↑ Back to docs](Makefile_in_docs.md)

### `disabled`

```

# built-in manual has been disabled, make a blank file
@USE_MANUAL_FALSE@$(HUGE):
```

[↑ Back to docs](Makefile_in_docs.md)

### `dist_files`

```
	list='$(DISTFILES)'; \
	  dist_files=`for file in $$list; do echo $$file; done | \
	  sed -e "s|^$$srcdirstrip/||;t" \
```

[↑ Back to docs](Makefile_in_docs.md)

### `distclean`

```

distclean-compile:
	-rm -f *.tab.c
```

[↑ Back to docs](Makefile_in_docs.md)

### `distdir`

```
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
	$(MAKE) $(AM_MAKEFLAGS) distdir-am
```

[↑ Back to docs](Makefile_in_docs.md)

### `distribute`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `distributed`

```

# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
```

[↑ Back to docs](Makefile_in_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_in_docs.md)


## E

### `ECHO_C`

```
DUMPBIN = @DUMPBIN@
ECHO_C = @ECHO_C@
ECHO_N = @ECHO_N@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ECHO_N`

```
ECHO_C = @ECHO_C@
ECHO_N = @ECHO_N@
ECHO_T = @ECHO_T@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ECHO_T`

```
ECHO_N = @ECHO_N@
ECHO_T = @ECHO_T@
EGREP = @EGREP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `EGREP`

```
ECHO_T = @ECHO_T@
EGREP = @EGREP@
ENABLE_SHARED = @ENABLE_SHARED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ENABLE_SHARED`

```
EGREP = @EGREP@
ENABLE_SHARED = @ENABLE_SHARED@
ENABLE_STATIC = @ENABLE_STATIC@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ENABLE_STATIC`

```
ENABLE_SHARED = @ENABLE_SHARED@
ENABLE_STATIC = @ENABLE_STATIC@
ETAGS = @ETAGS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `END`

```
	$(top_srcdir)/configure.ac
am__configure_deps = $(am__aclocal_m4_deps) $(CONFIGURE_DEPENDENCIES) \
	$(ACLOCAL_M4)
```

[↑ Back to docs](Makefile_in_docs.md)

### `ETAGS`

```
ENABLE_STATIC = @ENABLE_STATIC@
ETAGS = @ETAGS@
EXEEXT = @EXEEXT@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ETAGSFLAGS`

```
	  if test $$# -gt 0; then \
	    $(ETAGS) $(ETAGSFLAGS) $(AM_ETAGSFLAGS) $(ETAGS_ARGS) \
	      "$$@" $$unique; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `ETAGS_ARGS`

```
	shift; \
	if test -z "$(ETAGS_ARGS)$$*$$unique"; then :; else \
	  test -n "$$unique" || unique=$$empty_fix; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXEEXT`

```
host_triplet = @host@
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_DIST`

```
	$(top_srcdir)/depcomp
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
ACLOCAL = @ACLOCAL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_curl_DEPENDENCIES`

```

curl$(EXEEXT): $(curl_OBJECTS) $(curl_DEPENDENCIES) $(EXTRA_curl_DEPENDENCIES) 
	@rm -f curl$(EXEEXT)
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_libcurltool_la_DEPENDENCIES`

```

libcurltool.la: $(libcurltool_la_OBJECTS) $(libcurltool_la_DEPENDENCIES) $(EXTRA_libcurltool_la_DEPENDENCIES) 
	$(AM_V_CCLD)$(libcurltool_la_LINK) $(...
```

[↑ Back to docs](Makefile_in_docs.md)


## F

### `FGREP`

```
EXEEXT = @EXEEXT@
FGREP = @FGREP@
FILECMD = @FILECMD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `FILECMD`

```
FGREP = @FGREP@
FILECMD = @FILECMD@
FISH_FUNCTIONS_DIR = @FISH_FUNCTIONS_DIR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `FISH_FUNCTIONS_DIR`

```
FILECMD = @FILECMD@
FISH_FUNCTIONS_DIR = @FISH_FUNCTIONS_DIR@
GCOV = @GCOV@
```

[↑ Back to docs](Makefile_in_docs.md)

### `FITNESS`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `FOR`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Foundation`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `Free`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)


## G

### `GCOV`

```
FISH_FUNCTIONS_DIR = @FISH_FUNCTIONS_DIR@
GCOV = @GCOV@
GREP = @GREP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `GEN`

```
am__v_P_1 = :
AM_V_GEN = $(am__v_GEN_@AM_V@)
am__v_GEN_ = $(am__v_GEN_@AM_DEFAULT_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `GNU`

```
HAVE_BROTLI = @HAVE_BROTLI@
HAVE_GNUTLS_SRP = @HAVE_GNUTLS_SRP@
HAVE_LDAP_SSL = @HAVE_LDAP_SSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `GPATH`

```
CURL_WITH_MULTI_SSL = @CURL_WITH_MULTI_SSL@
CYGPATH_W = @CYGPATH_W@
DEFAULT_SSL_BACKEND = @DEFAULT_SSL_BACKEND@
```

[↑ Back to docs](Makefile_in_docs.md)

### `GREP`

```
ECHO_T = @ECHO_T@
EGREP = @EGREP@
ENABLE_SHARED = @ENABLE_SHARED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `GRTAGS`

```
distclean-tags:
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `GSYMS`

```
distclean-tags:
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `GTAGS`

```

GTAGS:
	here=`$(am__cd) $(top_builddir) && pwd` \
```

[↑ Back to docs](Makefile_in_docs.md)

### `GTAGS_ARGS`

```
	  && $(am__cd) $(top_srcdir) \
	  && gtags -i $(GTAGS_ARGS) "$$here"
cscopelist: cscopelist-am
```

[↑ Back to docs](Makefile_in_docs.md)


## H

### `HAVE_BROTLI`

```
GREP = @GREP@
HAVE_BROTLI = @HAVE_BROTLI@
HAVE_GNUTLS_SRP = @HAVE_GNUTLS_SRP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_GNUTLS_SRP`

```
HAVE_BROTLI = @HAVE_BROTLI@
HAVE_GNUTLS_SRP = @HAVE_GNUTLS_SRP@
HAVE_LDAP_SSL = @HAVE_LDAP_SSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_LDAP_SSL`

```
HAVE_GNUTLS_SRP = @HAVE_GNUTLS_SRP@
HAVE_LDAP_SSL = @HAVE_LDAP_SSL@
HAVE_LIBZ = @HAVE_LIBZ@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_LIBZ`

```
HAVE_LDAP_SSL = @HAVE_LDAP_SSL@
HAVE_LIBZ = @HAVE_LIBZ@
HAVE_OPENSSL_QUIC = @HAVE_OPENSSL_QUIC@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_LIBZ_FALSE`

```
# This generates the tool_hugehelp.c file uncompressed only
@HAVE_LIBZ_FALSE@@USE_MANUAL_TRUE@$(HUGE): $(ASCIIPAGE) $(MKHELP)
@HAVE_LIBZ_FALSE@@USE_MA...
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_LIBZ_TRUE`

```
# compressed formats.
@HAVE_LIBZ_TRUE@@USE_MANUAL_TRUE@$(HUGE): $(ASCIIPAGE) $(MKHELP)
@HAVE_LIBZ_TRUE@@USE_MANUAL_TRUE@	$(HUGECMD) (echo '#include "t...
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_OPENSSL_QUIC`

```
HAVE_LIBZ = @HAVE_LIBZ@
HAVE_OPENSSL_QUIC = @HAVE_OPENSSL_QUIC@
HAVE_OPENSSL_SRP = @HAVE_OPENSSL_SRP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_OPENSSL_SRP`

```
HAVE_OPENSSL_QUIC = @HAVE_OPENSSL_QUIC@
HAVE_OPENSSL_SRP = @HAVE_OPENSSL_SRP@
HAVE_PROTO_BSDSOCKET_H = @HAVE_PROTO_BSDSOCKET_H@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_PROTO_BSDSOCKET_H`

```
HAVE_OPENSSL_SRP = @HAVE_OPENSSL_SRP@
HAVE_PROTO_BSDSOCKET_H = @HAVE_PROTO_BSDSOCKET_H@
HAVE_ZSTD = @HAVE_ZSTD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_WINDRES_TRUE`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
subdir = src
```

[↑ Back to docs](Makefile_in_docs.md)

### `HAVE_ZSTD`

```
HAVE_PROTO_BSDSOCKET_H = @HAVE_PROTO_BSDSOCKET_H@
HAVE_ZSTD = @HAVE_ZSTD@
HTTPD = @HTTPD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HEADERS`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
```

[↑ Back to docs](Makefile_in_docs.md)

### `HTTPD`

```
HAVE_ZSTD = @HAVE_ZSTD@
HTTPD = @HTTPD@
HTTPD_NGHTTPX = @HTTPD_NGHTTPX@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HTTPD_NGHTTPX`

```
HTTPD = @HTTPD@
HTTPD_NGHTTPX = @HTTPD_NGHTTPX@
IDN_ENABLED = @IDN_ENABLED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HUGE`

```
MKHELP = $(top_srcdir)/src/mkhelp.pl
HUGE = tool_hugehelp.c
HUGECMD = $(HUGEIT_$(V))
```

[↑ Back to docs](Makefile_in_docs.md)

### `HUGECMD`

```
HUGE = tool_hugehelp.c
HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
```

[↑ Back to docs](Makefile_in_docs.md)

### `HUGEIT_`

```
HUGE = tool_hugehelp.c
HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
```

[↑ Back to docs](Makefile_in_docs.md)

### `HUGEIT_0`

```
HUGECMD = $(HUGEIT_$(V))
HUGEIT_0 = @echo "  HUGE    " $@;
HUGEIT_1 = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `HUGEIT_1`

```
HUGEIT_0 = @echo "  HUGE    " $@;
HUGEIT_1 = 
HUGEIT_ = $(HUGEIT_0)
```

[↑ Back to docs](Makefile_in_docs.md)

### `Here`

```

# Here are the stuff to create a built-in manual

```

[↑ Back to docs](Makefile_in_docs.md)


## I

### `IDN_ENABLED`

```
HTTPD_NGHTTPX = @HTTPD_NGHTTPX@
IDN_ENABLED = @IDN_ENABLED@
INSTALL = @INSTALL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `INCLUDES`

```
am__v_at_1 = 
DEFAULT_INCLUDES = 
depcomp = $(SHELL) $(top_srcdir)/depcomp
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL`

```
install_sh_SCRIPT = $(install_sh) -c
INSTALL_HEADER = $(INSTALL_DATA)
transform = $(program_transform_name)
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_DATA`

```
install_sh_SCRIPT = $(install_sh) -c
INSTALL_HEADER = $(INSTALL_DATA)
transform = $(program_transform_name)
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_HEADER`

```
install_sh_SCRIPT = $(install_sh) -c
INSTALL_HEADER = $(INSTALL_DATA)
transform = $(program_transform_name)
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_PROGRAM`

```
INSTALL_DATA = @INSTALL_DATA@
INSTALL_PROGRAM = @INSTALL_PROGRAM@
INSTALL_SCRIPT = @INSTALL_SCRIPT@
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_PROGRAM_ENV`

```
	    test -z "$$files" || { \
	    echo " $(INSTALL_PROGRAM_ENV) $(LIBTOOL) $(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=install $(INSTALL_PROGRAM) $$fil...
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_SCRIPT`

```
INSTALL_PROGRAM = @INSTALL_PROGRAM@
INSTALL_SCRIPT = @INSTALL_SCRIPT@
INSTALL_STRIP_PROGRAM = @INSTALL_STRIP_PROGRAM@
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_STRIP_FLAG`

```
	  $(MAKE) $(AM_MAKEFLAGS) INSTALL_PROGRAM="$(INSTALL_STRIP_PROGRAM)" \
	    install_sh_PROGRAM="$(INSTALL_STRIP_PROGRAM)" INSTALL_STRIP_FLAG=-s \
	  ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `INSTALL_STRIP_PROGRAM`

```
INSTALL_SCRIPT = @INSTALL_SCRIPT@
INSTALL_STRIP_PROGRAM = @INSTALL_STRIP_PROGRAM@
IPV6_ENABLED = @IPV6_ENABLED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `IPV6_ENABLED`

```
INSTALL_STRIP_PROGRAM = @INSTALL_STRIP_PROGRAM@
IPV6_ENABLED = @IPV6_ENABLED@
LCOV = @LCOV@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `Inc`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `Input`

```
# Read a list of newline-separated strings from the standard input,
# and print each of them once, without duplicates.  Input order is
# *not* preserv...
```

[↑ Back to docs](Makefile_in_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_in_docs.md)


## L

### `LCOV`

```
IPV6_ENABLED = @IPV6_ENABLED@
LCOV = @LCOV@
LD = @LD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LC_ALL`

```
# embedded text.
NROFF = env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script
EXTRA_DIST = mkhelp.pl \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LDFLAGS`

```
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
	$(libcurltool_la_CFLAGS) $(CFLAGS) $(libcurltool_la_LDFLAGS) \
	$(LDFLAGS) -o $@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBCURL_LIBS`

```
LDFLAGS = @LDFLAGS@
LIBCURL_LIBS = @LIBCURL_LIBS@
LIBCURL_NO_SHARED = @LIBCURL_NO_SHARED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBCURL_NO_SHARED`

```
LIBCURL_LIBS = @LIBCURL_LIBS@
LIBCURL_NO_SHARED = @LIBCURL_NO_SHARED@
LIBCURL_PC_REQUIRES = @LIBCURL_PC_REQUIRES@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBCURL_PC_REQUIRES`

```
LIBCURL_NO_SHARED = @LIBCURL_NO_SHARED@
LIBCURL_PC_REQUIRES = @LIBCURL_PC_REQUIRES@
LIBCURL_PC_REQUIRES_PRIVATE = @LIBCURL_PC_REQUIRES_PRIVATE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBCURL_PC_REQUIRES_PRIVATE`

```
LIBCURL_PC_REQUIRES = @LIBCURL_PC_REQUIRES@
LIBCURL_PC_REQUIRES_PRIVATE = @LIBCURL_PC_REQUIRES_PRIVATE@
LIBOBJS = @LIBOBJS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBOBJS`

```
LIBCURL_PC_REQUIRES_PRIVATE = @LIBCURL_PC_REQUIRES_PRIVATE@
LIBOBJS = @LIBOBJS@

```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBS`

```
CURL_LT_SHLIB_VERSIONED_FLAVOUR = @CURL_LT_SHLIB_VERSIONED_FLAVOUR@
CURL_NETWORK_AND_TIME_LIBS = @CURL_NETWORK_AND_TIME_LIBS@
CURL_NETWORK_LIBS = @CUR...
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBTOOL`

```
am__v_lt_1 = 
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBTOOLFLAGS`

```
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
	$(libcurltool_la_CFLAGS) $(CFLAGS) $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `LINK`

```
am__v_lt_1 = 
libcurltool_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC \
	$(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=link $(CCLD) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LINKFLAGS`

```
@BUILD_UNITTESTS_TRUE@libcurltool_la_CFLAGS = 
@BUILD_UNITTESTS_TRUE@libcurltool_la_LDFLAGS = -static $(LINKFLAGS)
@BUILD_UNITTESTS_TRUE@libcurltool_l...
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIPO`

```
LIBTOOL = @LIBTOOL@
LIPO = @LIPO@
LN_S = @LN_S@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LISP`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
```

[↑ Back to docs](Makefile_in_docs.md)

### `LN_S`

```
LIPO = @LIPO@
LN_S = @LN_S@
LTLIBOBJS = @LTLIBOBJS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LTCOMPILE`

```
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
LTCOMPILE = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=compile $(CC) $(DEFS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LTLIBOBJS`

```
LN_S = @LN_S@
LTLIBOBJS = @LTLIBOBJS@
LT_SYS_LIBRARY_PATH = @LT_SYS_LIBRARY_PATH@
```

[↑ Back to docs](Makefile_in_docs.md)

### `LTLIBRARIES`

```
PROGRAMS = $(bin_PROGRAMS)
LTLIBRARIES = $(noinst_LTLIBRARIES)
libcurltool_la_LIBADD =
```

[↑ Back to docs](Makefile_in_docs.md)

### `LT_SYS_LIBRARY_PATH`

```
LTLIBOBJS = @LTLIBOBJS@
LT_SYS_LIBRARY_PATH = @LT_SYS_LIBRARY_PATH@
MAINT = @MAINT@
```

[↑ Back to docs](Makefile_in_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_in_docs.md)


## M

### `MAINT`

```
LT_SYS_LIBRARY_PATH = @LT_SYS_LIBRARY_PATH@
MAINT = @MAINT@
MAKEINFO = @MAKEINFO@
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAINTAINER_MODE_TRUE`

```
.SUFFIXES: .c .lo .o .obj .rc
$(srcdir)/Makefile.in: @MAINTAINER_MODE_TRUE@ $(srcdir)/Makefile.am $(srcdir)/Makefile.inc $(am__configure_deps)
	@for d...
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKE`

```

@SET_MAKE@

```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKEFLAGS`

```
  has_opt=no; \
  sane_makeflags=$$MAKEFLAGS; \
  if $(am__is_gnu_make); then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKEINFO`

```
MAINT = @MAINT@
MAKEINFO = @MAKEINFO@
MANIFEST_TOOL = @MANIFEST_TOOL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKELEVEL`

```
am__is_gnu_make = { \
  if test -z '$(MAKELEVEL)'; then \
    false; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKE_HOST`

```
    false; \
  elif test -n '$(MAKE_HOST)'; then \
    true; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKE_VERSION`

```
    true; \
  elif test -n '$(MAKE_VERSION)' && test -n '$(CURDIR)'; then \
    true; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MANIFEST_TOOL`

```
MAKEINFO = @MAKEINFO@
MANIFEST_TOOL = @MANIFEST_TOOL@
MKDIR_P = @MKDIR_P@
```

[↑ Back to docs](Makefile_in_docs.md)

### `MANOPT`

```
# embedded text.
NROFF = env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script
EXTRA_DIST = mkhelp.pl \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MERCHANTABILITY`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `MFLAGS`

```
  if $(am__is_gnu_make); then \
    sane_makeflags=$$MFLAGS; \
  else \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MKDIR_P`

```
MANIFEST_TOOL = @MANIFEST_TOOL@
MKDIR_P = @MKDIR_P@
NM = @NM@
```

[↑ Back to docs](Makefile_in_docs.md)

### `MKHELP`

```
ASCIIPAGE = $(top_builddir)/docs/cmdline-opts/curl.txt
MKHELP = $(top_srcdir)/src/mkhelp.pl
HUGE = tool_hugehelp.c
```

[↑ Back to docs](Makefile_in_docs.md)

### `Make`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Makefile`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)


## N

### `NMEDIT`

```
NM = @NM@
NMEDIT = @NMEDIT@
OBJDUMP = @OBJDUMP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `NOEXPORT`

```
# Otherwise a system limit (for SysV at least) may be exceeded.
.NOEXPORT:

```

[↑ Back to docs](Makefile_in_docs.md)

### `NORMAL_INSTALL`

```
transform = $(program_transform_name)
NORMAL_INSTALL = :
PRE_INSTALL = :
```

[↑ Back to docs](Makefile_in_docs.md)

### `NORMAL_UNINSTALL`

```
POST_INSTALL = :
NORMAL_UNINSTALL = :
PRE_UNINSTALL = :
```

[↑ Back to docs](Makefile_in_docs.md)

### `NROFF`

```
# embedded text.
NROFF = env LC_ALL=C @NROFF@ @MANOPT@ 2>/dev/null # figured out by the configure script
EXTRA_DIST = mkhelp.pl \
```

[↑ Back to docs](Makefile_in_docs.md)

### `NonNullParamChecker`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `NullDereference`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)


## O

### `OBJDUMP`

```
NMEDIT = @NMEDIT@
OBJDUMP = @OBJDUMP@
OBJEXT = @OBJEXT@
```

[↑ Back to docs](Makefile_in_docs.md)

### `OBJEXT`

```
	tool_writeout_json.h tool_xattr.h var.h curl.rc
am__objects_5 = slist_wc.$(OBJEXT) terminal.$(OBJEXT) \
	tool_binmode.$(OBJEXT) tool_bname.$(OBJEXT) ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `OTOOL`

```
OBJEXT = @OBJEXT@
OTOOL = @OTOOL@
OTOOL64 = @OTOOL64@
```

[↑ Back to docs](Makefile_in_docs.md)

### `OTOOL64`

```
OTOOL = @OTOOL@
OTOOL64 = @OTOOL64@
PACKAGE = @PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Otherwise`

```
# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
.NOEXPORT:
```

[↑ Back to docs](Makefile_in_docs.md)


## P

### `PACKAGE`

```
am__make_keepgoing = (target_option=k; $(am__make_running_with_option))
pkgdatadir = $(datadir)/@PACKAGE@
pkgincludedir = $(includedir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_BUGREPORT`

```
PACKAGE = @PACKAGE@
PACKAGE_BUGREPORT = @PACKAGE_BUGREPORT@
PACKAGE_NAME = @PACKAGE_NAME@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_NAME`

```
PACKAGE_BUGREPORT = @PACKAGE_BUGREPORT@
PACKAGE_NAME = @PACKAGE_NAME@
PACKAGE_STRING = @PACKAGE_STRING@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_STRING`

```
PACKAGE_NAME = @PACKAGE_NAME@
PACKAGE_STRING = @PACKAGE_STRING@
PACKAGE_TARNAME = @PACKAGE_TARNAME@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_TARNAME`

```
PACKAGE_STRING = @PACKAGE_STRING@
PACKAGE_TARNAME = @PACKAGE_TARNAME@
PACKAGE_URL = @PACKAGE_URL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_URL`

```
PACKAGE_TARNAME = @PACKAGE_TARNAME@
PACKAGE_URL = @PACKAGE_URL@
PACKAGE_VERSION = @PACKAGE_VERSION@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PACKAGE_VERSION`

```
PACKAGE_URL = @PACKAGE_URL@
PACKAGE_VERSION = @PACKAGE_VERSION@
PATH_SEPARATOR = @PATH_SEPARATOR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PARTICULAR`

```
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPOSE.

```

[↑ Back to docs](Makefile_in_docs.md)

### `PATH_SEPARATOR`

```
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
```

[↑ Back to docs](Makefile_in_docs.md)

### `PERL`

```
PATH_SEPARATOR = @PATH_SEPARATOR@
PERL = @PERL@
PKGADD_NAME = @PKGADD_NAME@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PHONY`

```

.PHONY: CTAGS GTAGS TAGS all all-am all-local am--depfiles check \
	check-am clean clean-binPROGRAMS clean-generic clean-libtool \
```

[↑ Back to docs](Makefile_in_docs.md)

### `PKGADD_NAME`

```
PERL = @PERL@
PKGADD_NAME = @PKGADD_NAME@
PKGADD_PKG = @PKGADD_PKG@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PKGADD_PKG`

```
PKGADD_NAME = @PKGADD_NAME@
PKGADD_PKG = @PKGADD_PKG@
PKGADD_VENDOR = @PKGADD_VENDOR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PKGADD_VENDOR`

```
PKGADD_PKG = @PKGADD_PKG@
PKGADD_VENDOR = @PKGADD_VENDOR@
PKGCONFIG = @PKGCONFIG@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PKGCONFIG`

```
PKGADD_VENDOR = @PKGADD_VENDOR@
PKGCONFIG = @PKGCONFIG@
RANDOM_FILE = @RANDOM_FILE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `POST_INSTALL`

```
PRE_INSTALL = :
POST_INSTALL = :
NORMAL_UNINSTALL = :
```

[↑ Back to docs](Makefile_in_docs.md)

### `POST_UNINSTALL`

```
PRE_UNINSTALL = :
POST_UNINSTALL = :
build_triplet = @build@
```

[↑ Back to docs](Makefile_in_docs.md)

### `PRECIOUS`

```

.PRECIOUS: Makefile

```

[↑ Back to docs](Makefile_in_docs.md)

### `PRE_INSTALL`

```
NORMAL_INSTALL = :
PRE_INSTALL = :
POST_INSTALL = :
```

[↑ Back to docs](Makefile_in_docs.md)

### `PRE_UNINSTALL`

```
NORMAL_UNINSTALL = :
PRE_UNINSTALL = :
POST_UNINSTALL = :
```

[↑ Back to docs](Makefile_in_docs.md)

### `PROGRAMS`

```
host_triplet = @host@
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
```

[↑ Back to docs](Makefile_in_docs.md)

### `PURPOSE`

```
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPOSE.

```

[↑ Back to docs](Makefile_in_docs.md)

### `Padding`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Plo`

```
	../lib/$(DEPDIR)/curl_multibyte.Po ../lib/$(DEPDIR)/dynbuf.Po \
	../lib/$(DEPDIR)/libcurltool_la-base64.Plo \
	../lib/$(DEPDIR)/libcurltool_la-curl_m...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Prevent`

```

# Prevent LIBS from being used for all link targets
LIBS = $(BLANK_AT_MAKETIME)
```

[↑ Back to docs](Makefile_in_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](Makefile_in_docs.md)


## R

### `RANDOM_FILE`

```
PKGCONFIG = @PKGCONFIG@
RANDOM_FILE = @RANDOM_FILE@
RANLIB = @RANLIB@
```

[↑ Back to docs](Makefile_in_docs.md)

### `RANLIB`

```
RANDOM_FILE = @RANDOM_FILE@
RANLIB = @RANLIB@
RC = @RC@
```

[↑ Back to docs](Makefile_in_docs.md)

### `RCFLAGS`

```
@HAVE_WINDRES_TRUE@.rc.o:
@HAVE_WINDRES_TRUE@	$(RC) -I$(top_srcdir)/include -DCURL_EMBED_MANIFEST $(RCFLAGS) -i $< -o $@

```

[↑ Back to docs](Makefile_in_docs.md)

### `REQUIRE_LIB_DEPS`

```
RC = @RC@
REQUIRE_LIB_DEPS = @REQUIRE_LIB_DEPS@
SED = @SED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `RUN`

```
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
CS_1 = 
```

[↑ Back to docs](Makefile_in_docs.md)

### `Read`

```
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
# and print each of...
```

[↑ Back to docs](Makefile_in_docs.md)


## S

### `SED`

```
REQUIRE_LIB_DEPS = @REQUIRE_LIB_DEPS@
SED = @SED@
SET_MAKE = @SET_MAKE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SET_MAKE`

```

@SET_MAKE@

```

[↑ Back to docs](Makefile_in_docs.md)

### `SHELL`

```
DEFAULT_INCLUDES = 
depcomp = $(SHELL) $(top_srcdir)/depcomp
am__maybe_remake_depfiles = depfiles
```

[↑ Back to docs](Makefile_in_docs.md)

### `SOURCES`

```
# CSRC2 = file4.c file5.c file6.c
# CSOURCES = $(CSRC1) $(CSRC2)

```

[↑ Back to docs](Makefile_in_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `SSL_BACKENDS`

```
SHELL = @SHELL@
SSL_BACKENDS = @SSL_BACKENDS@
SSL_ENABLED = @SSL_ENABLED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SSL_ENABLED`

```
SSL_BACKENDS = @SSL_BACKENDS@
SSL_ENABLED = @SSL_ENABLED@
SSL_LIBS = @SSL_LIBS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SSL_LIBS`

```
SSL_ENABLED = @SSL_ENABLED@
SSL_LIBS = @SSL_LIBS@
STRIP = @STRIP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `STRIP`

```
INSTALL_SCRIPT = @INSTALL_SCRIPT@
INSTALL_STRIP_PROGRAM = @INSTALL_STRIP_PROGRAM@
IPV6_ENABLED = @IPV6_ENABLED@
```

[↑ Back to docs](Makefile_in_docs.md)

### `STRIPPROG`

```
	    install_sh_PROGRAM="$(INSTALL_STRIP_PROGRAM)" INSTALL_STRIP_FLAG=-s \
	    "INSTALL_PROGRAM_ENV=STRIPPROG='$(STRIP)'" install; \
	fi
```

[↑ Back to docs](Makefile_in_docs.md)

### `SUFFIXES`

```

.SUFFIXES:
.SUFFIXES: .c .lo .o .obj .rc
```

[↑ Back to docs](Makefile_in_docs.md)

### `SUPPORT_FEATURES`

```
STRIP = @STRIP@
SUPPORT_FEATURES = @SUPPORT_FEATURES@
SUPPORT_PROTOCOLS = @SUPPORT_PROTOCOLS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SUPPORT_PROTOCOLS`

```
SUPPORT_FEATURES = @SUPPORT_FEATURES@
SUPPORT_PROTOCOLS = @SUPPORT_PROTOCOLS@
TEST_NGHTTPX = @TEST_NGHTTPX@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Software`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `Specify`

```

# Specify our include paths here, and do it relative to $(top_srcdir) and
# $(top_builddir), to ensure that these paths which belong to the library
```

[↑ Back to docs](Makefile_in_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `SysV`

```
# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
.NOEXPORT:
```

[↑ Back to docs](Makefile_in_docs.md)


## T

### `TAGS`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
```

[↑ Back to docs](Makefile_in_docs.md)

### `TAGS_DEPENDENCIES`

```

tags-am: $(TAGS_DEPENDENCIES) $(am__tagged_files)
	set x; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `TAGS_FILES`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
```

[↑ Back to docs](Makefile_in_docs.md)

### `TEST_NGHTTPX`

```
SUPPORT_PROTOCOLS = @SUPPORT_PROTOCOLS@
TEST_NGHTTPX = @TEST_NGHTTPX@
USE_ARES = @USE_ARES@
```

[↑ Back to docs](Makefile_in_docs.md)

### `TEXINFOS`

```
	$(top_srcdir)/depcomp
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
ACLOCAL = @ACLOCAL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `TIDY`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `TIDYFLAGS`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Tell`

```

# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
```

[↑ Back to docs](Makefile_in_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_in_docs.md)

### `This`

```

# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
```

[↑ Back to docs](Makefile_in_docs.md)

### `Tpo`

```
@am__fastdepCC_TRUE@	$(AM_V_CC)depbase=`echo $@ | sed 's|[^/]*$$|$(DEPDIR)/&|;s|\.o$$||'`;\
@am__fastdepCC_TRUE@	$(COMPILE) -MT $@ -MD -MP -MF $$depba...
```

[↑ Back to docs](Makefile_in_docs.md)


## U

### `USE_ARES`

```
TEST_NGHTTPX = @TEST_NGHTTPX@
USE_ARES = @USE_ARES@
USE_BEARSSL = @USE_BEARSSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_BEARSSL`

```
USE_ARES = @USE_ARES@
USE_BEARSSL = @USE_BEARSSL@
USE_GNUTLS = @USE_GNUTLS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_CPPFLAG_CURL_STATICLIB_TRUE`

```
bin_PROGRAMS = curl$(EXEEXT)
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_1 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@am__append_2 = $(CURL_RCFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_EXPLICIT_LIB_DEPS_FALSE`

```
curl_OBJECTS = $(am_curl_OBJECTS)
@USE_EXPLICIT_LIB_DEPS_FALSE@curl_DEPENDENCIES =  \
@USE_EXPLICIT_LIB_DEPS_FALSE@	$(top_builddir)/lib/libcurl.la
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_EXPLICIT_LIB_DEPS_TRUE`

```
@USE_EXPLICIT_LIB_DEPS_FALSE@	$(top_builddir)/lib/libcurl.la
@USE_EXPLICIT_LIB_DEPS_TRUE@curl_DEPENDENCIES =  \
@USE_EXPLICIT_LIB_DEPS_TRUE@	$(top_bui...
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_GNUTLS`

```
USE_BEARSSL = @USE_BEARSSL@
USE_GNUTLS = @USE_GNUTLS@
USE_HYPER = @USE_HYPER@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_HYPER`

```
USE_GNUTLS = @USE_GNUTLS@
USE_HYPER = @USE_HYPER@
USE_LIBPSL = @USE_LIBPSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_LIBPSL`

```
USE_HYPER = @USE_HYPER@
USE_LIBPSL = @USE_LIBPSL@
USE_LIBRTMP = @USE_LIBRTMP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_LIBRTMP`

```
USE_LIBPSL = @USE_LIBPSL@
USE_LIBRTMP = @USE_LIBRTMP@
USE_LIBSSH = @USE_LIBSSH@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_LIBSSH`

```
USE_LIBRTMP = @USE_LIBRTMP@
USE_LIBSSH = @USE_LIBSSH@
USE_LIBSSH2 = @USE_LIBSSH2@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_LIBSSH2`

```
USE_LIBSSH = @USE_LIBSSH@
USE_LIBSSH2 = @USE_LIBSSH2@
USE_MBEDTLS = @USE_MBEDTLS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_MANUAL_FALSE`

```
# built-in manual has been disabled, make a blank file
@USE_MANUAL_FALSE@$(HUGE):
@USE_MANUAL_FALSE@	echo '#include "tool_hugehelp.h"' >> $(HUGE)
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_MANUAL_TRUE`

```

@USE_MANUAL_TRUE@$(ASCIIPAGE):
@USE_MANUAL_TRUE@	cd $(top_builddir)/docs && $(MAKE)
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_MBEDTLS`

```
USE_LIBSSH2 = @USE_LIBSSH2@
USE_MBEDTLS = @USE_MBEDTLS@
USE_MSH3 = @USE_MSH3@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_MSH3`

```
USE_MBEDTLS = @USE_MBEDTLS@
USE_MSH3 = @USE_MSH3@
USE_NGHTTP2 = @USE_NGHTTP2@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGHTTP2`

```
USE_MSH3 = @USE_MSH3@
USE_NGHTTP2 = @USE_NGHTTP2@
USE_NGHTTP3 = @USE_NGHTTP3@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGHTTP3`

```
USE_NGHTTP2 = @USE_NGHTTP2@
USE_NGHTTP3 = @USE_NGHTTP3@
USE_NGTCP2 = @USE_NGTCP2@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2`

```
USE_NGHTTP3 = @USE_NGHTTP3@
USE_NGTCP2 = @USE_NGTCP2@
USE_NGTCP2_CRYPTO_BORINGSSL = @USE_NGTCP2_CRYPTO_BORINGSSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2_CRYPTO_BORINGSSL`

```
USE_NGTCP2 = @USE_NGTCP2@
USE_NGTCP2_CRYPTO_BORINGSSL = @USE_NGTCP2_CRYPTO_BORINGSSL@
USE_NGTCP2_CRYPTO_GNUTLS = @USE_NGTCP2_CRYPTO_GNUTLS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2_CRYPTO_GNUTLS`

```
USE_NGTCP2_CRYPTO_BORINGSSL = @USE_NGTCP2_CRYPTO_BORINGSSL@
USE_NGTCP2_CRYPTO_GNUTLS = @USE_NGTCP2_CRYPTO_GNUTLS@
USE_NGTCP2_CRYPTO_QUICTLS = @USE_NGT...
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2_CRYPTO_QUICTLS`

```
USE_NGTCP2_CRYPTO_GNUTLS = @USE_NGTCP2_CRYPTO_GNUTLS@
USE_NGTCP2_CRYPTO_QUICTLS = @USE_NGTCP2_CRYPTO_QUICTLS@
USE_NGTCP2_CRYPTO_WOLFSSL = @USE_NGTCP2_...
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2_CRYPTO_WOLFSSL`

```
USE_NGTCP2_CRYPTO_QUICTLS = @USE_NGTCP2_CRYPTO_QUICTLS@
USE_NGTCP2_CRYPTO_WOLFSSL = @USE_NGTCP2_CRYPTO_WOLFSSL@
USE_NGTCP2_H3 = @USE_NGTCP2_H3@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_NGTCP2_H3`

```
USE_NGTCP2_CRYPTO_WOLFSSL = @USE_NGTCP2_CRYPTO_WOLFSSL@
USE_NGTCP2_H3 = @USE_NGTCP2_H3@
USE_OPENLDAP = @USE_OPENLDAP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_OPENLDAP`

```
USE_NGTCP2_H3 = @USE_NGTCP2_H3@
USE_OPENLDAP = @USE_OPENLDAP@
USE_OPENSSL_H3 = @USE_OPENSSL_H3@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_OPENSSL_H3`

```
USE_OPENLDAP = @USE_OPENLDAP@
USE_OPENSSL_H3 = @USE_OPENSSL_H3@
USE_OPENSSL_QUIC = @USE_OPENSSL_QUIC@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_OPENSSL_QUIC`

```
USE_OPENSSL_H3 = @USE_OPENSSL_H3@
USE_OPENSSL_QUIC = @USE_OPENSSL_QUIC@
USE_QUICHE = @USE_QUICHE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_QUICHE`

```
USE_OPENSSL_QUIC = @USE_OPENSSL_QUIC@
USE_QUICHE = @USE_QUICHE@
USE_RUSTLS = @USE_RUSTLS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_RUSTLS`

```
USE_QUICHE = @USE_QUICHE@
USE_RUSTLS = @USE_RUSTLS@
USE_SCHANNEL = @USE_SCHANNEL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_SCHANNEL`

```
USE_RUSTLS = @USE_RUSTLS@
USE_SCHANNEL = @USE_SCHANNEL@
USE_SECTRANSP = @USE_SECTRANSP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_SECTRANSP`

```
USE_SCHANNEL = @USE_SCHANNEL@
USE_SECTRANSP = @USE_SECTRANSP@
USE_UNIX_SOCKETS = @USE_UNIX_SOCKETS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_UNIX_SOCKETS`

```
USE_SECTRANSP = @USE_SECTRANSP@
USE_UNIX_SOCKETS = @USE_UNIX_SOCKETS@
USE_WIN32_CRYPTO = @USE_WIN32_CRYPTO@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WIN32_CRYPTO`

```
USE_UNIX_SOCKETS = @USE_UNIX_SOCKETS@
USE_WIN32_CRYPTO = @USE_WIN32_CRYPTO@
USE_WIN32_LARGE_FILES = @USE_WIN32_LARGE_FILES@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WIN32_LARGE_FILES`

```
USE_WIN32_CRYPTO = @USE_WIN32_CRYPTO@
USE_WIN32_LARGE_FILES = @USE_WIN32_LARGE_FILES@
USE_WIN32_SMALL_FILES = @USE_WIN32_SMALL_FILES@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WIN32_SMALL_FILES`

```
USE_WIN32_LARGE_FILES = @USE_WIN32_LARGE_FILES@
USE_WIN32_SMALL_FILES = @USE_WIN32_SMALL_FILES@
USE_WINDOWS_SSPI = @USE_WINDOWS_SSPI@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WINDOWS_SSPI`

```
USE_WIN32_SMALL_FILES = @USE_WIN32_SMALL_FILES@
USE_WINDOWS_SSPI = @USE_WINDOWS_SSPI@
USE_WOLFSSH = @USE_WOLFSSH@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WOLFSSH`

```
USE_WINDOWS_SSPI = @USE_WINDOWS_SSPI@
USE_WOLFSSH = @USE_WOLFSSH@
USE_WOLFSSL = @USE_WOLFSSL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_WOLFSSL`

```
USE_WOLFSSH = @USE_WOLFSSH@
USE_WOLFSSL = @USE_WOLFSSL@
VERSION = @VERSION@
```

[↑ Back to docs](Makefile_in_docs.md)

### `Uninitialized`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Use`

```
CLEANFILES = tool_hugehelp.c
# Use the C locale to ensure that only ASCII characters appear in the
# embedded text.
```

[↑ Back to docs](Makefile_in_docs.md)

### `Using`

```
# ./src/Makefile.inc
# Using the backslash as line continuation character might be problematic with
# some make flavours. If we ever want to change th...
```

[↑ Back to docs](Makefile_in_docs.md)


## V

### `VERSION`

```
    true; \
  elif test -n '$(MAKE_VERSION)' && test -n '$(CURDIR)'; then \
    true; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `VERSIONNUM`

```
VERSION = @VERSION@
VERSIONNUM = @VERSIONNUM@
VSFTPD = @VSFTPD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `VPATH`

```

VPATH = @srcdir@
am__is_gnu_make = { \
```

[↑ Back to docs](Makefile_in_docs.md)

### `VSFTPD`

```
VERSIONNUM = @VERSIONNUM@
VSFTPD = @VSFTPD@
ZLIB_LIBS = @ZLIB_LIBS@
```

[↑ Back to docs](Makefile_in_docs.md)


## W

### `WARRANTY`

```
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the impli...
```

[↑ Back to docs](Makefile_in_docs.md)

### `WITHOUT`

```
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the impli...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Werror`

```

# This might hold -Werror
CFLAGS = @CFLAGS@ @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_in_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_in_docs.md)


## Z

### `ZLIB_LIBS`

```
VSFTPD = @VSFTPD@
ZLIB_LIBS = @ZLIB_LIBS@
ZSH_FUNCTIONS_DIR = @ZSH_FUNCTIONS_DIR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ZSH_FUNCTIONS_DIR`

```
ZLIB_LIBS = @ZLIB_LIBS@
ZSH_FUNCTIONS_DIR = @ZSH_FUNCTIONS_DIR@
abs_builddir = @abs_builddir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `ZSH_VERSION`

```
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
```

[↑ Back to docs](Makefile_in_docs.md)


## _

### `_libs`

```
clean-libtool:
	-rm -rf .libs _libs
	-rm -rf ../lib/.libs ../lib/_libs
```

[↑ Back to docs](Makefile_in_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
