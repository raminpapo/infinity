# Keywords Index: Makefile.in

**Source:** `third_party/curl/include/Makefile.in`
**Total Keywords:** 500

---


## A

### `ACLOCAL`

```
subdir = include
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `ACLOCAL_M4`

```
subdir = include
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AMTAR`

```
ACLOCAL = @ACLOCAL@
AMTAR = @AMTAR@
AM_DEFAULT_VERBOSITY = @AM_DEFAULT_VERBOSITY@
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
AM_V_P = $(am__v_P_@AM_V@)
am__v_P_ = $(am__v_P_@AM_DEFAULT_V@)
am__v_P_0 = false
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

### `AM_MAKEFLAGS`

```
	    *$$dep*) \
	      ( cd $(top_builddir) && $(MAKE) $(AM_MAKEFLAGS) am--refresh ) \
	        && { if test -f $@; then exit 0; else break; fi; }; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_RECURSIVE_TARGETS`

```
  $(am__extra_recursive_targets)
AM_RECURSIVE_TARGETS = $(am__recursive_targets:-recursive=) TAGS CTAGS \
	distdir distdir-am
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
CONFIG_CLEAN_VPATH_FILES =
AM_V_P = $(am__v_P_@AM_V@)
am__v_P_ = $(am__v_P_@AM_DEFAULT_V@)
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
CONFIG_CLEAN_VPATH_FILES =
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
EXTRA_DIST = README.md
AUTOMAKE_OPTIONS = foreign no-dependencies
all: all-recursive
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

### `acinclude`

```
	$(top_srcdir)/m4/zz50-xc-ovr.m4 \
	$(top_srcdir)/m4/zz60-xc-ovr.m4 $(top_srcdir)/acinclude.m4 \
	$(top_srcdir)/configure.ac
```

[↑ Back to docs](Makefile_in_docs.md)

### `aclocal`

```
subdir = include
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

### `am__can_run_installinfo`

```
	tags-recursive uninstall-recursive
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

### `am__extra_recursive_targets`

```
  $(RECURSIVE_CLEAN_TARGETS) \
  $(am__extra_recursive_targets)
AM_RECURSIVE_TARGETS = $(am__recursive_targets:-recursive=) TAGS CTAGS \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__include`

```
ac_ct_DUMPBIN = @ac_ct_DUMPBIN@
am__include = @am__include@
am__leading_dot = @am__leading_dot@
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
am__include = @am__include@
am__leading_dot = @am__leading_dot@
am__quote = @am__quote@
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
depcomp =
am__maybe_remake_depfiles =
SOURCES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__quote`

```
am__leading_dot = @am__leading_dot@
am__quote = @am__quote@
am__tar = @am__tar@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__recursive_targets`

```
  distclean-recursive maintainer-clean-recursive
am__recursive_targets = \
  $(RECURSIVE_TARGETS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__relativize`

```
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
am__relativize = \
  dir0=`pwd`; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__remove_distdir`

```
	    echo " (cd $$subdir && $(MAKE) $(AM_MAKEFLAGS) top_distdir="$$new_top_distdir" distdir="$$new_distdir" \\"; \
	    echo "     am__remove_distdir=...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__skip_length_check`

```
	    echo " (cd $$subdir && $(MAKE) $(AM_MAKEFLAGS) top_distdir="$$new_top_distdir" distdir="$$new_distdir" \\"; \
	    echo "     am__remove_distdir=...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__skip_mode_fix`

```
	    echo " (cd $$subdir && $(MAKE) $(AM_MAKEFLAGS) top_distdir="$$new_top_distdir" distdir="$$new_distdir" \\"; \
	    echo "     am__remove_distdir=...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__tagged_files`

```
	distdir distdir-am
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
depcomp =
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

### `and`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `are`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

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

### `BUILT_SOURCES`

```
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
	$(MAKE) $(AM_MAKEFLAGS) distdir-am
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

### `bindir`

```
am__untar = @am__untar@
bindir = @bindir@
build = @build@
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
CFLAGS = @CFLAGS@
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
CCDEPMODE = @CCDEPMODE@
CFLAGS = @CFLAGS@
CFLAG_CURL_SYMBOL_HIDING = @CFLAG_CURL_SYMBOL_HIDING@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CFLAG_CURL_SYMBOL_HIDING`

```
CFLAGS = @CFLAGS@
CFLAG_CURL_SYMBOL_HIDING = @CFLAG_CURL_SYMBOL_HIDING@
CONFIGURE_OPTIONS = @CONFIGURE_OPTIONS@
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
AM_V_P = $(am__v_P_@AM_V@)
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
CONFIGURE_OPTIONS = @CONFIGURE_OPTIONS@
CPP = @CPP@
CPPFLAGS = @CPPFLAGS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CPPFLAGS`

```
CPP = @CPP@
CPPFLAGS = @CPPFLAGS@
CPPFLAG_CURL_STATICLIB = @CPPFLAG_CURL_STATICLIB@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CPPFLAG_CURL_STATICLIB`

```
CPPFLAGS = @CPPFLAGS@
CPPFLAG_CURL_STATICLIB = @CPPFLAG_CURL_STATICLIB@
CSCOPE = @CSCOPE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CSCOPE`

```
CPPFLAG_CURL_STATICLIB = @CPPFLAG_CURL_STATICLIB@
CSCOPE = @CSCOPE@
CTAGS = @CTAGS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CTAGS`

```
  $(am__extra_recursive_targets)
AM_RECURSIVE_TARGETS = $(am__recursive_targets:-recursive=) TAGS CTAGS \
	distdir distdir-am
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

### `CURLVERSION`

```
CTAGS = @CTAGS@
CURLVERSION = @CURLVERSION@
CURL_CA_BUNDLE = @CURL_CA_BUNDLE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_CA_BUNDLE`

```
CURLVERSION = @CURLVERSION@
CURL_CA_BUNDLE = @CURL_CA_BUNDLE@
CURL_CFLAG_EXTRAS = @CURL_CFLAG_EXTRAS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_CFLAG_EXTRAS`

```
CURL_CA_BUNDLE = @CURL_CA_BUNDLE@
CURL_CFLAG_EXTRAS = @CURL_CFLAG_EXTRAS@
CURL_DISABLE_DICT = @CURL_DISABLE_DICT@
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

### `can`

```
	tags-recursive uninstall-recursive
am__can_run_installinfo = \
  case $$AM_UPDATE_INFO_DIR in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `case`

```
am__make_running_with_option = \
  case $${target_option-} in \
      ?) ;; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `cause`

```
'
# Make sure the list of sources is unique.  This is necessary because,
# e.g., the same source file might be shared among _SOURCES variables
```

[↑ Back to docs](Makefile_in_docs.md)

### `change`

```
# into them and run 'make' without going through this Makefile.
# To change the values of 'make' variables: instead of editing Makefiles,
# (1) if the...
```

[↑ Back to docs](Makefile_in_docs.md)

### `check`

```
	$(top_srcdir)/m4/xc-am-iface.m4 \
	$(top_srcdir)/m4/xc-cc-check.m4 \
	$(top_srcdir)/m4/xc-lt-iface.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `chmod`

```
	    if test -d "$(distdir)/$$file"; then \
	      find "$(distdir)/$$file" -type d ! -perm -700 -exec chmod u+rwx {} \;; \
	    fi; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `clean`

```
  esac
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `command`

```
#     (which will cause the Makefiles to be regenerated when you run 'make');
# (2) otherwise, pass the desired values on the 'make' command line.
$(a...
```

[↑ Back to docs](Makefile_in_docs.md)

### `compilers`

```
	$(top_srcdir)/m4/curl-bearssl.m4 \
	$(top_srcdir)/m4/curl-compilers.m4 \
	$(top_srcdir)/m4/curl-confopts.m4 \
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

### `cscope`

```
DIST_SOURCES =
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
```

[↑ Back to docs](Makefile_in_docs.md)

### `cscopelist`

```
DIST_SOURCES =
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
```

[↑ Back to docs](Makefile_in_docs.md)

### `ctags`

```
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
	install-data-...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl`

```
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_config`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
CONFIG_CLEAN_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)


## D

### `DEFAULT_SSL_BACKEND`

```
CYGPATH_W = @CYGPATH_W@
DEFAULT_SSL_BACKEND = @DEFAULT_SSL_BACKEND@
DEFS = @DEFS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEFS`

```
DEFAULT_SSL_BACKEND = @DEFAULT_SSL_BACKEND@
DEFS = @DEFS@
DEPDIR = @DEPDIR@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEPDIR`

```
DEFS = @DEFS@
DEPDIR = @DEPDIR@
DLLTOOL = @DLLTOOL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DISTFILES`

```
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
am__relativize = \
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
SOURCES =
DIST_SOURCES =
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
```

[↑ Back to docs](Makefile_in_docs.md)

### `DIST_SUBDIRS`

```
  done | $(am__uniquify_input)`
DIST_SUBDIRS = $(SUBDIRS)
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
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

### `deletes`

```
	@echo "This command is intended for maintainers to use"
	@echo "it deletes files that may require special tools to rebuild."
clean: clean-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `dep`

```
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
	$(top_srcdir)/m4/curl-bearssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `depcomp`

```
am__v_at_1 = 
depcomp =
am__maybe_remake_depfiles =
```

[↑ Back to docs](Makefile_in_docs.md)

### `dependencies`

```
EXTRA_DIST = README.md
AUTOMAKE_OPTIONS = foreign no-dependencies
all: all-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_in_docs.md)

### `desired`

```
#     (which will cause the Makefiles to be regenerated when you run 'make');
# (2) otherwise, pass the desired values on the 'make' command line.
$(a...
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
@SET_MAKE@
VPATH = @srcdir@
am__is_gnu_make = { \
```

[↑ Back to docs](Makefile_in_docs.md)

### `dir0`

```
am__relativize = \
  dir0=`pwd`; \
  sed_first='s,^\([^/]*\)/.*$$,\1,'; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `dir1`

```
  sed_butlast='s,/*[^/]*$$,,'; \
  while test -n "$$dir1"; do \
    first=`echo "$$dir1" | sed -e "$$sed_first"`; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `dir2`

```
      if test "$$first" = ".."; then \
        dir2=`echo "$$dir0" | sed -e "$$sed_last"`/"$$dir2"; \
        dir0=`echo "$$dir0" | sed -e "$$sed_butl...
```

[↑ Back to docs](Makefile_in_docs.md)

### `directory`

```

# This directory's subdirectories are mostly independent; you can cd
# into them and run 'make' without going through this Makefile.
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
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
am__recursive_targets = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `distdir`

```
AM_RECURSIVE_TARGETS = $(am__recursive_targets:-recursive=) TAGS CTAGS \
	distdir distdir-am
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(...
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

### `docdir`

```
datarootdir = @datarootdir@
docdir = @docdir@
dvidir = @dvidir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `done`

```
    esac; \
  done; \
  test $$has_opt = yes
```

[↑ Back to docs](Makefile_in_docs.md)

### `dot_seen`

```
	fi; \
	dot_seen=no; \
	target=`echo $@ | sed s/-recursive//`; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `duplicates`

```
# Read a list of newline-separated strings from the standard input,
# and print each of them once, without duplicates.  Input order is
# *not* preserv...
```

[↑ Back to docs](Makefile_in_docs.md)

### `dvi`

```
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
	install-data-...
```

[↑ Back to docs](Makefile_in_docs.md)

### `dvidir`

```
docdir = @docdir@
dvidir = @dvidir@
exec_prefix = @exec_prefix@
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
ETAGS = @ETAGS@
EXEEXT = @EXEEXT@
FGREP = @FGREP@
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_DIST`

```
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
am__relativize = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `each`

```
# Read a list of newline-separated strings from the standard input,
# and print each of them once, without duplicates.  Input order is
# *not* preserv...
```

[↑ Back to docs](Makefile_in_docs.md)

### `echo`

```
      ?) ;; \
      *) echo "am__make_running_with_option: internal error: invalid" \
              "target option '$${target_option-}' specified" >&2...
```

[↑ Back to docs](Makefile_in_docs.md)

### `edit`

```
# into them and run 'make' without going through this Makefile.
# To change the values of 'make' variables: instead of editing Makefiles,
# (1) if the...
```

[↑ Back to docs](Makefile_in_docs.md)

### `editing`

```
# into them and run 'make' without going through this Makefile.
# To change the values of 'make' variables: instead of editing Makefiles,
# (1) if the...
```

[↑ Back to docs](Makefile_in_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `elif`

```
    false; \
  elif test -n '$(MAKE_HOST)'; then \
    true; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `else`

```
    true; \
  else \
    false; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `empty_fix`

```
	  include_option=--etags-include; \
	  empty_fix=.; \
	else \
```

[↑ Back to docs](Makefile_in_docs.md)

### `error`

```
      ?) ;; \
      *) echo "am__make_running_with_option: internal error: invalid" \
              "target option '$${target_option-}' specified" >&2...
```

[↑ Back to docs](Makefile_in_docs.md)

### `esac`

```
         exit 1;; \
  esac; \
  has_opt=no; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `etags`

```
	here=`pwd`; \
	if ($(ETAGS) --etags-include --version) >/dev/null 2>&1; then \
	  include_option=--etags-include; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `eval`

```
	  ($(am__cd) $$subdir && $(MAKE) $(AM_MAKEFLAGS) $$local_target) \
	  || eval $$failcom; \
	done; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `even`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `exceeded`

```
# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
.NOEXPORT:
```

[↑ Back to docs](Makefile_in_docs.md)

### `exec`

```
pkglibdir = $(libdir)/@PACKAGE@
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
```

[↑ Back to docs](Makefile_in_docs.md)

### `exec_prefix`

```
dvidir = @dvidir@
exec_prefix = @exec_prefix@
host = @host@
```

[↑ Back to docs](Makefile_in_docs.md)

### `exit`

```
              "target option '$${target_option-}' specified" >&2; \
         exit 1;; \
  esac; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `export`

```

# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
```

[↑ Back to docs](Makefile_in_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `extent`

```
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the impli...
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

### `fail`

```
$(am__recursive_targets):
	@fail=; \
	if $(am__make_keepgoing); then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `failcom`

```
	if $(am__make_keepgoing); then \
	  failcom='fail=yes'; \
	else \
```

[↑ Back to docs](Makefile_in_docs.md)

### `false`

```
  if test -z '$(MAKELEVEL)'; then \
    false; \
  elif test -n '$(MAKE_HOST)'; then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `file`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `files`

```
depcomp =
am__maybe_remake_depfiles =
SOURCES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `find`

```
	    if test -d "$(distdir)/$$file"; then \
	      find "$(distdir)/$$file" -type d ! -perm -700 -exec chmod u+rwx {} \;; \
	    fi; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `first`

```
  dir0=`pwd`; \
  sed_first='s,^\([^/]*\)/.*$$,\1,'; \
  sed_rest='s,^[^/]*/*,,'; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `first2`

```
      else \
        first2=`echo "$$dir2" | sed -e "$$sed_first"`; \
        if test "$$first2" = "$$first"; then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `flg`

```
  { \
    flg=`printf '%s\n' "$$flg" | sed "s/$$1.*$$//"`; \
  }; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `flgs`

```
	$(top_srcdir)/m4/xc-lt-iface.m4 \
	$(top_srcdir)/m4/xc-val-flgs.m4 \
	$(top_srcdir)/m4/zz40-xc-ovr.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `for`

```
  }; \
  for flg in $$sane_makeflags; do \
    test $$skip_next = yes && { skip_next=no; continue; }; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `foreign`

```
EXTRA_DIST = README.md
AUTOMAKE_OPTIONS = foreign no-dependencies
all: all-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `free`

```

# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
```

[↑ Back to docs](Makefile_in_docs.md)

### `from`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `functions`

```
	$(top_srcdir)/m4/curl-confopts.m4 \
	$(top_srcdir)/m4/curl-functions.m4 \
	$(top_srcdir)/m4/curl-gnutls.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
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
cscopelist: cscopelist-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `generated`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `generic`

```
	fi
mostlyclean-generic:

```

[↑ Back to docs](Makefile_in_docs.md)

### `gives`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `gnutls`

```
	$(top_srcdir)/m4/curl-functions.m4 \
	$(top_srcdir)/m4/curl-gnutls.m4 \
	$(top_srcdir)/m4/curl-mbedtls.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `going`

```
am__make_dryrun = (target_option=n; $(am__make_running_with_option))
am__make_keepgoing = (target_option=k; $(am__make_running_with_option))
pkgdatadi...
```

[↑ Back to docs](Makefile_in_docs.md)

### `gtags`

```
	  && $(am__cd) $(top_srcdir) \
	  && gtags -i $(GTAGS_ARGS) "$$here"
cscopelist: cscopelist-recursive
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

### `HAVE_ZSTD`

```
HAVE_PROTO_BSDSOCKET_H = @HAVE_PROTO_BSDSOCKET_H@
HAVE_ZSTD = @HAVE_ZSTD@
HTTPD = @HTTPD@
```

[↑ Back to docs](Makefile_in_docs.md)

### `HEADERS`

```
	distdir distdir-am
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

### `has_opt`

```
  esac; \
  has_opt=no; \
  sane_makeflags=$$MAKEFLAGS; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_in_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_in_docs.md)

### `here`

```
	set x; \
	here=`pwd`; \
	if ($(ETAGS) --etags-include --version) >/dev/null 2>&1; then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `hope`

```

# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
```

[↑ Back to docs](Makefile_in_docs.md)

### `host`

```
build_triplet = @build@
host_triplet = @host@
subdir = include
```

[↑ Back to docs](Makefile_in_docs.md)

### `host_alias`

```
host = @host@
host_alias = @host_alias@
host_cpu = @host_cpu@
```

[↑ Back to docs](Makefile_in_docs.md)

### `host_cpu`

```
host_alias = @host_alias@
host_cpu = @host_cpu@
host_os = @host_os@
```

[↑ Back to docs](Makefile_in_docs.md)

### `host_os`

```
host_cpu = @host_cpu@
host_os = @host_os@
host_vendor = @host_vendor@
```

[↑ Back to docs](Makefile_in_docs.md)

### `host_triplet`

```
build_triplet = @build@
host_triplet = @host@
subdir = include
```

[↑ Back to docs](Makefile_in_docs.md)

### `host_vendor`

```
host_os = @host_os@
host_vendor = @host_vendor@
htmldir = @htmldir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `html`

```
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
	install-data-...
```

[↑ Back to docs](Makefile_in_docs.md)

### `htmldir`

```
host_vendor = @host_vendor@
htmldir = @htmldir@
includedir = @includedir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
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
	    install_sh_PROGRAM="$(INSTALL_STRIP_PROGRAM)" INSTALL_STRIP_FLAG=-s \
	    "INSTALL_PROGRAM_ENV=STRIPPROG='$(STRIP)'" install; \
	fi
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

### `iface`

```
	$(top_srcdir)/m4/ltversion.m4 $(top_srcdir)/m4/lt~obsolete.m4 \
	$(top_srcdir)/m4/xc-am-iface.m4 \
	$(top_srcdir)/m4/xc-cc-check.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `implied`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `include`

```
pkgdatadir = $(datadir)/@PACKAGE@
pkgincludedir = $(includedir)/@PACKAGE@
pkglibdir = $(libdir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `include_option`

```
	if ($(ETAGS) --etags-include --version) >/dev/null 2>&1; then \
	  include_option=--etags-include; \
	  empty_fix=.; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `includedir`

```
pkgdatadir = $(datadir)/@PACKAGE@
pkgincludedir = $(includedir)/@PACKAGE@
pkglibdir = $(libdir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `independent`

```

# This directory's subdirectories are mostly independent; you can cd
# into them and run 'make' without going through this Makefile.
```

[↑ Back to docs](Makefile_in_docs.md)

### `info`

```
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
	install-data-...
```

[↑ Back to docs](Makefile_in_docs.md)

### `infodir`

```
includedir = @includedir@
infodir = @infodir@
install_sh = @install_sh@
```

[↑ Back to docs](Makefile_in_docs.md)

### `input`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@

```

[↑ Back to docs](Makefile_in_docs.md)

### `install`

```
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
install_sh_PROGRAM = $(install_sh) -c
```

[↑ Back to docs](Makefile_in_docs.md)

### `install_sh`

```
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
install_sh_DATA = $(install_sh) -c -m 644
install_sh_PROGRAM = $(install_sh) -c
```

[↑ Back to docs](Makefile_in_docs.md)

### `installcheck`

```
	install-info-recursive install-pdf-recursive \
	install-ps-recursive install-recursive installcheck-recursive \
	installdirs-recursive pdf-recursive ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `installdirs`

```
DIST_COMMON = $(srcdir)/Makefile.am $(am__DIST_COMMON)
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
```

[↑ Back to docs](Makefile_in_docs.md)

### `instead`

```
# into them and run 'make' without going through this Makefile.
# To change the values of 'make' variables: instead of editing Makefiles,
# (1) if the...
```

[↑ Back to docs](Makefile_in_docs.md)

### `intended`

```
maintainer-clean-generic:
	@echo "This command is intended for maintainers to use"
	@echo "it deletes files that may require special tools to rebuild....
```

[↑ Back to docs](Makefile_in_docs.md)

### `internal`

```
      ?) ;; \
      *) echo "am__make_running_with_option: internal error: invalid" \
              "target option '$${target_option-}' specified" >&2...
```

[↑ Back to docs](Makefile_in_docs.md)

### `into`

```
# This directory's subdirectories are mostly independent; you can cd
# into them and run 'make' without going through this Makefile.
# To change the v...
```

[↑ Back to docs](Makefile_in_docs.md)

### `invalid`

```
      ?) ;; \
      *) echo "am__make_running_with_option: internal error: invalid" \
              "target option '$${target_option-}' specified" >&2...
```

[↑ Back to docs](Makefile_in_docs.md)

### `items`

```
  BEGIN { nonempty = 0; } \
  { items[$$0] = 1; nonempty = 1; } \
  END { if (nonempty) { for (i in items) print i; }; } \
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

### `LDFLAGS`

```
LD = @LD@
LDFLAGS = @LDFLAGS@
LIBCURL_LIBS = @LIBCURL_LIBS@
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
LIBS = @LIBS@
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
LIBS = @LIBS@
LIBTOOL = @LIBTOOL@
LIPO = @LIPO@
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
	distdir distdir-am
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

### `LTLIBOBJS`

```
LN_S = @LN_S@
LTLIBOBJS = @LTLIBOBJS@
LT_SYS_LIBRARY_PATH = @LT_SYS_LIBRARY_PATH@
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

### `law`

```
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the impli...
```

[↑ Back to docs](Makefile_in_docs.md)

### `least`

```
# Tell versions [3.59,3.63) of GNU make to not export all variables.
# Otherwise a system limit (for SysV at least) may be exceeded.
.NOEXPORT:
```

[↑ Back to docs](Makefile_in_docs.md)

### `lib`

```
pkgincludedir = $(includedir)/@PACKAGE@
pkglibdir = $(libdir)/@PACKAGE@
pkglibexecdir = $(libexecdir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `libdir`

```
pkgincludedir = $(includedir)/@PACKAGE@
pkglibdir = $(libdir)/@PACKAGE@
pkglibexecdir = $(libexecdir)/@PACKAGE@
```

[↑ Back to docs](Makefile_in_docs.md)

### `libexecdir`

```
pkglibdir = $(libdir)/@PACKAGE@
pkglibexecdir = $(libexecdir)/@PACKAGE@
am__cd = CDPATH="$${ZSH_VERSION+.}$(PATH_SEPARATOR)" && cd
```

[↑ Back to docs](Makefile_in_docs.md)

### `libext`

```
libexecdir = @libexecdir@
libext = @libext@
localedir = @localedir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `libraries`

```
# e.g., the same source file might be shared among _SOURCES variables
# for different programs/libraries.
am__define_uniq_tagged_files = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `libs`

```
clean-libtool:
	-rm -rf .libs _libs

```

[↑ Back to docs](Makefile_in_docs.md)

### `libtool`

```
	$(top_srcdir)/m4/curl-sysconfig.m4 \
	$(top_srcdir)/m4/curl-wolfssl.m4 $(top_srcdir)/m4/libtool.m4 \
	$(top_srcdir)/m4/ltoptions.m4 $(top_srcdir)/m4/...
```

[↑ Back to docs](Makefile_in_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_in_docs.md)

### `limit`

```
# This Makefile.in is free software; the Free Software Foundation
# gives unlimited permission to copy and/or distribute it,
# with or without modific...
```

[↑ Back to docs](Makefile_in_docs.md)

### `line`

```
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
# and print each of...
```

[↑ Back to docs](Makefile_in_docs.md)

### `list`

```
DIST_SOURCES =
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
```

[↑ Back to docs](Makefile_in_docs.md)

### `local_target`

```
	    dot_seen=yes; \
	    local_target="$$target-am"; \
	  else \
```

[↑ Back to docs](Makefile_in_docs.md)

### `localedir`

```
libext = @libext@
localedir = @localedir@
localstatedir = @localstatedir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `localstatedir`

```
localedir = @localedir@
localstatedir = @localstatedir@
mandir = @mandir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `long`

```
# gives unlimited permission to copy and/or distribute it,
# with or without modifications, as long as this notice is preserved.

```

[↑ Back to docs](Makefile_in_docs.md)

### `ltoptions`

```
	$(top_srcdir)/m4/curl-wolfssl.m4 $(top_srcdir)/m4/libtool.m4 \
	$(top_srcdir)/m4/ltoptions.m4 $(top_srcdir)/m4/ltsugar.m4 \
	$(top_srcdir)/m4/ltversi...
```

[↑ Back to docs](Makefile_in_docs.md)

### `ltsugar`

```
	$(top_srcdir)/m4/curl-wolfssl.m4 $(top_srcdir)/m4/libtool.m4 \
	$(top_srcdir)/m4/ltoptions.m4 $(top_srcdir)/m4/ltsugar.m4 \
	$(top_srcdir)/m4/ltversi...
```

[↑ Back to docs](Makefile_in_docs.md)

### `ltversion`

```
	$(top_srcdir)/m4/ltoptions.m4 $(top_srcdir)/m4/ltsugar.m4 \
	$(top_srcdir)/m4/ltversion.m4 $(top_srcdir)/m4/lt~obsolete.m4 \
	$(top_srcdir)/m4/xc-am-...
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
.SUFFIXES:
$(srcdir)/Makefile.in: @MAINTAINER_MODE_TRUE@ $(srcdir)/Makefile.am  $(am__configure_deps)
	@for dep in $?; do \
```

[↑ Back to docs](Makefile_in_docs.md)

### `MAKE`

```

@SET_MAKE@
VPATH = @srcdir@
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

### `Makefiles`

```
# into them and run 'make' without going through this Makefile.
# To change the values of 'make' variables: instead of editing Makefiles,
# (1) if the...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Making`

```
	for subdir in $$list; do \
	  echo "Making $$target in $$subdir"; \
	  if test "$$subdir" = "."; then \
```

[↑ Back to docs](Makefile_in_docs.md)

### `maintainer`

```
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
am__recursive_targets = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `maintainers`

```
maintainer-clean-generic:
	@echo "This command is intended for maintainers to use"
	@echo "it deletes files that may require special tools to rebuild....
```

[↑ Back to docs](Makefile_in_docs.md)

### `make`

```
# Makefile.in generated by automake 1.16.5 from Makefile.am.
# @configure_input@
```

[↑ Back to docs](Makefile_in_docs.md)

### `man`

```
localstatedir = @localstatedir@
mandir = @mandir@
mkdir_p = @mkdir_p@
```

[↑ Back to docs](Makefile_in_docs.md)

### `mandir`

```
localstatedir = @localstatedir@
mandir = @mandir@
mkdir_p = @mkdir_p@
```

[↑ Back to docs](Makefile_in_docs.md)

### `may`

```
depcomp =
am__maybe_remake_depfiles =
SOURCES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `mbedtls`

```
	$(top_srcdir)/m4/curl-gnutls.m4 \
	$(top_srcdir)/m4/curl-mbedtls.m4 \
	$(top_srcdir)/m4/curl-openssl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_in_docs.md)

### `might`

```
# Make sure the list of sources is unique.  This is necessary because,
# e.g., the same source file might be shared among _SOURCES variables
# for dif...
```

[↑ Back to docs](Makefile_in_docs.md)

### `mkdir_p`

```
mandir = @mandir@
mkdir_p = @mkdir_p@
oldincludedir = @oldincludedir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `mkid`

```
ID: $(am__tagged_files)
	$(am__define_uniq_tagged_files); mkid -fID $$unique
tags: tags-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `mkinstalldirs`

```
DIST_COMMON = $(srcdir)/Makefile.am $(am__DIST_COMMON)
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = $(top_builddir)/lib/curl_config.h
```

[↑ Back to docs](Makefile_in_docs.md)

### `modifications`

```
# gives unlimited permission to copy and/or distribute it,
# with or without modifications, as long as this notice is preserved.

```

[↑ Back to docs](Makefile_in_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_in_docs.md)

### `mostly`

```
  esac
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `mostlyclean`

```
  esac
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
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

### `necessary`

```
'
# Make sure the list of sources is unique.  This is necessary because,
# e.g., the same source file might be shared among _SOURCES variables
```

[↑ Back to docs](Makefile_in_docs.md)

### `new_distdir`

```
	    $(am__relativize); \
	    new_distdir=$$reldir; \
	    dir1=$$subdir; dir2="$(top_distdir)"; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `new_top_distdir`

```
	    $(am__relativize); \
	    new_top_distdir=$$reldir; \
	    echo " (cd $$subdir && $(MAKE) $(AM_MAKEFLAGS) top_distdir="$$new_top_distdir" distdir...
```

[↑ Back to docs](Makefile_in_docs.md)

### `newline`

```
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP)
# Read a list of newline-separated strings from the standard input,
# and print each of...
```

[↑ Back to docs](Makefile_in_docs.md)

### `nonempty`

```
am__uniquify_input = $(AWK) '\
  BEGIN { nonempty = 0; } \
  { items[$$0] = 1; nonempty = 1; } \
```

[↑ Back to docs](Makefile_in_docs.md)

### `not`

```
# gives unlimited permission to copy and/or distribute it,
# with or without modifications, as long as this notice is preserved.

```

[↑ Back to docs](Makefile_in_docs.md)

### `notice`

```
# gives unlimited permission to copy and/or distribute it,
# with or without modifications, as long as this notice is preserved.

```

[↑ Back to docs](Makefile_in_docs.md)

### `null`

```
    n|no|NO) false;; \
    *) (install-info --version) >/dev/null 2>&1;; \
  esac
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
OBJDUMP = @OBJDUMP@
OBJEXT = @OBJEXT@
OTOOL = @OTOOL@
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

### `obsolete`

```
	$(top_srcdir)/m4/ltoptions.m4 $(top_srcdir)/m4/ltsugar.m4 \
	$(top_srcdir)/m4/ltversion.m4 $(top_srcdir)/m4/lt~obsolete.m4 \
	$(top_srcdir)/m4/xc-am-...
```

[↑ Back to docs](Makefile_in_docs.md)

### `oldincludedir`

```
mkdir_p = @mkdir_p@
oldincludedir = @oldincludedir@
pdfdir = @pdfdir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `once`

```
# Read a list of newline-separated strings from the standard input,
# and print each of them once, without duplicates.  Input order is
# *not* preserv...
```

[↑ Back to docs](Makefile_in_docs.md)

### `openssl`

```
	$(top_srcdir)/m4/curl-mbedtls.m4 \
	$(top_srcdir)/m4/curl-openssl.m4 \
	$(top_srcdir)/m4/curl-override.m4 \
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

.PHONY: $(am__recursive_targets) CTAGS GTAGS TAGS all all-am check \
	check-am clean clean-generic clean-libtool cscopelist-am ctags \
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

### `PURPOSE`

```
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPOSE.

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

### `README`

```
DIST_SUBDIRS = $(SUBDIRS)
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
```

[↑ Back to docs](Makefile_in_docs.md)

### `RECURSIVE_CLEAN_TARGETS`

```
  esac
RECURSIVE_CLEAN_TARGETS = mostlyclean-recursive clean-recursive	\
  distclean-recursive maintainer-clean-recursive
```

[↑ Back to docs](Makefile_in_docs.md)

### `RECURSIVE_TARGETS`

```
DIST_SOURCES =
RECURSIVE_TARGETS = all-recursive check-recursive cscopelist-recursive \
	ctags-recursive dvi-recursive html-recursive info-recursive \
```

[↑ Back to docs](Makefile_in_docs.md)

### `REQUIRE_LIB_DEPS`

```
RC = @RC@
REQUIRE_LIB_DEPS = @REQUIRE_LIB_DEPS@
SED = @SED@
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
VPATH = @srcdir@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SHELL`

```
SET_MAKE = @SET_MAKE@
SHELL = @SHELL@
SSL_BACKENDS = @SSL_BACKENDS@
```

[↑ Back to docs](Makefile_in_docs.md)

### `SOURCES`

```
am__maybe_remake_depfiles =
SOURCES =
DIST_SOURCES =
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

### `SUBDIRS`

```
  done | $(am__uniquify_input)`
DIST_SUBDIRS = $(SUBDIRS)
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
```

[↑ Back to docs](Makefile_in_docs.md)

### `SUFFIXES`

```

.SUFFIXES:
$(srcdir)/Makefile.in: @MAINTAINER_MODE_TRUE@ $(srcdir)/Makefile.am  $(am__configure_deps)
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
  $(am__extra_recursive_targets)
AM_RECURSIVE_TARGETS = $(am__recursive_targets:-recursive=) TAGS CTAGS \
	distdir distdir-am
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
	distdir distdir-am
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
am__DIST_COMMON = $(srcdir)/Makefile.in README.md
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
am__relativize = \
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
@SET_MAKE@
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

```

[↑ Back to docs](Makefile_in_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
