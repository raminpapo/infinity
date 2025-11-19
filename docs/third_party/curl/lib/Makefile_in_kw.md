# Keywords Index: Makefile.in

**Source:** `third_party/curl/lib/Makefile.in`
**Total Keywords:** 500

---


## A

### `ABI`

```
# but WITHOUT ANY WARRANTY, to the extent permitted by law; without
# even the implied warranty of MERCHANTABILITY or FITNESS FOR A
# PARTICULAR PURPO...
```

[↑ Back to docs](Makefile_in_docs.md)

### `ACLOCAL`

```
subdir = lib
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `ACLOCAL_M4`

```
subdir = lib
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

@AMDEP_TRUE@@am__include@ @am__quote@./$(DEPDIR)/libcurl_la-altsvc.Plo@am__quote@ # am--include-marker
@AMDEP_TRUE@@am__include@ @am__quote@./$(DEPDI...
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
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
	$(CPPFLAGS) $(AM_CFLAGS) $(CFLAGS)
LTCOMPILE = $(LIBTOOL) $(AM_V_lt) --tag=C...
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
am__v_lt_1 = 
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `AM_MAKEFLAGS`

```
all: curl_config.h
	$(MAKE) $(AM_MAKEFLAGS) all-am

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
libcurl_la_OBJECTS = $(am_libcurl_la_OBJECTS)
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
@BUILD_UNITTESTS_TRUE@am_libcurlu_la_rpath =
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
libcurl_la_OBJECTS = $(am_libcurl_la_OBJECTS)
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
###########################################################################
AUTOMAKE_OPTIONS = foreign nostdinc
CMAKE_DIST = CMakeLists.txt curl_confi...
```

[↑ Back to docs](Makefile_in_docs.md)

### `AWK`

```
  sed "s| $$srcdirstrip/| |;"' / .*\//!s/ .*/ ./; s,\( .*\)/[^/]*$$,\1,' | \
  $(AWK) 'BEGIN { files["."] = "" } { files[$$2] = files[$$2] " " $$1; \
...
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

### `accepts`

```

# This flag accepts an argument of the form current[:revision[:age]]. So,
# passing -version-info 3:12:1 sets current to 3, revision to 12, and age t...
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
subdir = lib
ACLOCAL_M4 = $(top_srcdir)/aclocal.m4
am__aclocal_m4_deps = $(top_srcdir)/m4/curl-amissl.m4 \
```

[↑ Back to docs](Makefile_in_docs.md)

### `added`

```
# 1. if there are only source changes, use C:R+1:A
# 2. if interfaces were added use C+1:0:A+1
# 3. if interfaces were removed, then use C+1:0:0
```

[↑ Back to docs](Makefile_in_docs.md)

### `age`

```

# This flag accepts an argument of the form current[:revision[:age]]. So,
# passing -version-info 3:12:1 sets current to 3, revision to 12, and age t...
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

### `altsvc`

```
libcurl_la_LIBADD =
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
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
host_triplet = @host@
@CURL_LT_SHLIB_USE_VERSION_INFO_TRUE@am__append_1 = $(VERSIONINFO)
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undef...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_2`

```
@CURL_LT_SHLIB_USE_VERSION_INFO_TRUE@am__append_1 = $(VERSIONINFO)
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undefined
@CURL_LT_SHLIB_US...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_3`

```
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undefined
@CURL_LT_SHLIB_USE_MIMPURE_TEXT_TRUE@am__append_3 = -mimpure-text
@CURL_LT_SHLIB_USE...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_4`

```
@CURL_LT_SHLIB_USE_MIMPURE_TEXT_TRUE@am__append_3 = -mimpure-text
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_TRUE@am__append_4 = -Wl,--version-script=libcur...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_5`

```
# if symbol-hiding is enabled, hide them!
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-reg...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_6`

```
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-regex '^curl_.*'
@USE_CPPFLAG_CURL_STATICLIB_...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_7`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_6 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@D...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_8`

```
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_8 = -DCURL_HIDDEN_SYMBOLS...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__append_9`

```
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_8 = -DCURL_HIDDEN_SYMBOLS
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_9 = $(CFLAG_CURL_SYMBOL_HIDING)
subdir =...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__base_list`

```
    END { for (dir in files) print dir, files[dir] }'
am__base_list = \
  sed '$$!N;$$!N;$$!N;$$!N;$$!N;$$!N;$$!N;s/\n/ /g' | \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__can_run_installinfo`

```
DIST_SOURCES = $(am__libcurl_la_SOURCES_DIST) $(libcurlu_la_SOURCES)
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
am__depfiles_remade = ./$(DEPDIR)/libcurl_la-altsvc.Plo \
	./$(DEPDIR)/libcurl_la-amigaos.Plo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__dirstamp`

```
	libcurl_la-ws.lo
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = vauth/libcurl_la-cleartext.lo vauth/libcurl_la-cram.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__empty`

```
	esac;
$(srcdir)/Makefile.soname $(srcdir)/Makefile.inc $(am__empty):

```

[↑ Back to docs](Makefile_in_docs.md)

### `am__include`

```
ac_ct_DUMPBIN = @ac_ct_DUMPBIN@
am__include = @am__include@
am__leading_dot = @am__leading_dot@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__install_max`

```
am__strip_dir = f=`echo $$p | sed -e 's|^.*/||'`;
am__install_max = 40
am__nobase_strip_setup = \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__installdirs`

```
  }
am__installdirs = "$(DESTDIR)$(libdir)"
LTLIBRARIES = $(lib_LTLIBRARIES) $(noinst_LTLIBRARIES)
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
	libcurl_la-ws.lo
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = vauth/libcurl_la-cleartext.lo vauth/libcurl_la-cram.lo \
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
am__depfiles_remade = ./$(DEPDIR)/libcurl_la-altsvc.Plo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__mv`

```
	vtls/$(DEPDIR)/libcurlu_la-x509asn1.Plo
am__mv = mv -f
COMPILE = $(CC) $(DEFS) $(DEFAULT_INCLUDES) $(INCLUDES) $(AM_CPPFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__nobase_list`

```
  for p in $$list; do echo "$$p"; done | sed -e "s|$$srcdirstrip/||"
am__nobase_list = $(am__nobase_strip_setup); \
  for p in $$list; do echo "$$p $$...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__nobase_strip`

```
am__install_max = 40
am__nobase_strip_setup = \
  srcdirstrip=`echo "$(srcdir)" | sed 's/[].[^$$\\*|]/\\\\&/g'`
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__nobase_strip_setup`

```
am__install_max = 40
am__nobase_strip_setup = \
  srcdirstrip=`echo "$(srcdir)" | sed 's/[].[^$$\\*|]/\\\\&/g'`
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
	vquic/vquic_int.h vquic/vquic-tls.h vssh/ssh.h libcurl.rc
am__objects_1 = libcurl_la-altsvc.lo libcurl_la-amigaos.lo \
	libcurl_la-asyn-ares.lo libcu...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_10`

```
am__objects_9 = libcurl.lo
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__objects_10 = $(am__objects_9)
am_libcurl_la_OBJECTS = $(am__object...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_11`

```
libcurlu_la_LIBADD =
am__objects_11 = libcurlu_la-altsvc.lo libcurlu_la-amigaos.lo \
	libcurlu_la-asyn-ares.lo libcurlu_la-asyn-thread.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_12`

```
	libcurlu_la-warnless.lo libcurlu_la-ws.lo
am__objects_12 = vauth/libcurlu_la-cleartext.lo \
	vauth/libcurlu_la-cram.lo vauth/libcurlu_la-digest.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_13`

```
	vauth/libcurlu_la-spnego_sspi.lo vauth/libcurlu_la-vauth.lo
am__objects_13 = vtls/libcurlu_la-bearssl.lo \
	vtls/libcurlu_la-cipher_suite.lo vtls/lib...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_14`

```
	vtls/libcurlu_la-wolfssl.lo vtls/libcurlu_la-x509asn1.lo
am__objects_14 = vquic/libcurlu_la-curl_msh3.lo \
	vquic/libcurlu_la-curl_ngtcp2.lo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_15`

```
	vquic/libcurlu_la-vquic-tls.lo
am__objects_15 = vssh/libcurlu_la-libssh.lo \
	vssh/libcurlu_la-libssh2.lo vssh/libcurlu_la-wolfssh.lo
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_16`

```
	vssh/libcurlu_la-libssh2.lo vssh/libcurlu_la-wolfssh.lo
am__objects_16 = $(am__objects_11) $(am__objects_12) $(am__objects_13) \
	$(am__objects_14) $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_2`

```
am__dirstamp = $(am__leading_dot)dirstamp
am__objects_2 = vauth/libcurl_la-cleartext.lo vauth/libcurl_la-cram.lo \
	vauth/libcurl_la-digest.lo vauth/l...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_3`

```
	vauth/libcurl_la-spnego_sspi.lo vauth/libcurl_la-vauth.lo
am__objects_3 = vtls/libcurl_la-bearssl.lo \
	vtls/libcurl_la-cipher_suite.lo vtls/libcurl_...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_4`

```
	vtls/libcurl_la-wolfssl.lo vtls/libcurl_la-x509asn1.lo
am__objects_4 = vquic/libcurl_la-curl_msh3.lo \
	vquic/libcurl_la-curl_ngtcp2.lo vquic/libcurl...
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_5`

```
	vquic/libcurl_la-vquic-tls.lo
am__objects_5 = vssh/libcurl_la-libssh.lo vssh/libcurl_la-libssh2.lo \
	vssh/libcurl_la-wolfssh.lo
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_6`

```
	vssh/libcurl_la-wolfssh.lo
am__objects_6 = $(am__objects_1) $(am__objects_2) $(am__objects_3) \
	$(am__objects_4) $(am__objects_5)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_7`

```
	$(am__objects_4) $(am__objects_5)
am__objects_7 =
am__objects_8 = $(am__objects_7) $(am__objects_7) $(am__objects_7) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_8`

```
am__objects_7 =
am__objects_8 = $(am__objects_7) $(am__objects_7) $(am__objects_7) \
	$(am__objects_7) $(am__objects_7)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__objects_9`

```
	$(am__objects_7) $(am__objects_7)
am__objects_9 = libcurl.lo
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__objects_10 = $(am__objects_9)
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__quote`

```
am__leading_dot = @am__leading_dot@
am__quote = @am__quote@
am__tar = @am__tar@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__strip_dir`

```
  esac;
am__strip_dir = f=`echo $$p | sed -e 's|^.*/||'`;
am__install_max = 40
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__tagged_files`

```
  esac
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP) \
	curl_config.h.in
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__tar`

```
am__quote = @am__quote@
am__tar = @am__tar@
am__untar = @am__untar@
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__uninstall_files_from_dir`

```
  sed '$$!N;$$!N;$$!N;$$!N;s/\n/ /g'
am__uninstall_files_from_dir = { \
  test -z "$$files" \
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
libcurl_la_OBJECTS = $(am_libcurl_la_OBJECTS)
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
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__vpath_adj`

```
CONFIG_CLEAN_VPATH_FILES =
am__vpath_adj_setup = srcdirstrip=`echo "$(srcdir)" | sed 's|.|.|g'`;
am__vpath_adj = case $$p in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am__vpath_adj_setup`

```
CONFIG_CLEAN_VPATH_FILES =
am__vpath_adj_setup = srcdirstrip=`echo "$(srcdir)" | sed 's|.|.|g'`;
am__vpath_adj = case $$p in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `am_libcurlu_la_rpath`

```
	$(CFLAGS) $(libcurlu_la_LDFLAGS) $(LDFLAGS) -o $@
@BUILD_UNITTESTS_TRUE@am_libcurlu_la_rpath =
AM_V_P = $(am__v_P_@AM_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `amigaos`

```
libcurl_la_LIBADD =
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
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

### `are`

```

# Copyright (C) 1994-2021 Free Software Foundation, Inc.

```

[↑ Back to docs](Makefile_in_docs.md)

### `ares`

```
libcurl_la_LIBADD =
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
```

[↑ Back to docs](Makefile_in_docs.md)

### `argument`

```

# This flag accepts an argument of the form current[:revision[:age]]. So,
# passing -version-info 3:12:1 sets current to 3, revision to 12, and age t...
```

[↑ Back to docs](Makefile_in_docs.md)

### `arpa_telnet`

```
	vssh/libssh.c vssh/libssh2.c vssh/wolfssh.c altsvc.h amigaos.h \
	arpa_telnet.h asyn.h bufq.h bufref.h c-hyper.h cf-h1-proxy.h \
	cf-h2-proxy.h cf-ha...
```

[↑ Back to docs](Makefile_in_docs.md)

### `asyn`

```
libcurl_la_LIBADD =
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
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
  sed "s| $$srcdirstrip/| |;"' / .*\//!s/ .*/ ./; s,\( .*\)/[^/]*$$,\1,' | \
  $(AWK) 'BEGIN { files["."] = "" } { files[$$2] = files[$$2] " " $$1; \
...
```

[↑ Back to docs](Makefile_in_docs.md)

### `BLANK_AT_MAKETIME`

```
AWK = @AWK@
BLANK_AT_MAKETIME = @BLANK_AT_MAKETIME@
CADDY = @CADDY@
```

[↑ Back to docs](Makefile_in_docs.md)

### `BUILD_UNITTESTS_FALSE`

```
lib_LTLIBRARIES = libcurl.la
@BUILD_UNITTESTS_FALSE@noinst_LTLIBRARIES = 
@BUILD_UNITTESTS_TRUE@noinst_LTLIBRARIES = libcurlu.la
```

[↑ Back to docs](Makefile_in_docs.md)

### `BUILD_UNITTESTS_TRUE`

```
	$(CFLAGS) $(libcurlu_la_LDFLAGS) $(LDFLAGS) -o $@
@BUILD_UNITTESTS_TRUE@am_libcurlu_la_rpath =
AM_V_P = $(am__v_P_@AM_V@)
```

[↑ Back to docs](Makefile_in_docs.md)

### `BUILT_SOURCES`

```
	-rm -f TAGS ID GTAGS GRTAGS GSYMS GPATH tags
distdir: $(BUILT_SOURCES)
	$(MAKE) $(AM_MAKEFLAGS) distdir-am
```

[↑ Back to docs](Makefile_in_docs.md)

### `base64`

```
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
	cf-h2-proxy.c cf-hap...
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

### `bufq`

```
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
	cf-h2-proxy.c cf-hap...
```

[↑ Back to docs](Makefile_in_docs.md)

### `bufref`

```
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
	cf-h2-proxy.c cf-hap...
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
ZSH_FUNCTIONS_DIR = @ZSH_FUNCTIONS_DIR@
abs_builddir = @abs_builddir@
abs_srcdir = @abs_srcdir@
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
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
	$(CFLAGS) $(libcurl...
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
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
	$(CFLAGS) $(libcurl...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CFLAG_CURL_SYMBOL_HIDING`

```
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_8 = -DCURL_HIDDEN_SYMBOLS
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_9 = $(CFLAG_CURL_SYMBOL_HIDING)
subdir =...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CHECKSRC`

```
libcurlu_la_CFLAGS = $(AM_CFLAGS)
CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_in_docs.md)

### `CMAKE_DIST`

```
AUTOMAKE_OPTIONS = foreign nostdinc
CMAKE_DIST = CMakeLists.txt curl_config.h.cmake
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-pl...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CMakeLists`

```
AUTOMAKE_OPTIONS = foreign nostdinc
CMAKE_DIST = CMakeLists.txt curl_config.h.cmake
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-pl...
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
CONFIG_HEADER = curl_config.h
CONFIG_CLEAN_FILES = libcurl.vers
CONFIG_CLEAN_VPATH_FILES =
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_CLEAN_VPATH_FILES`

```
CONFIG_CLEAN_FILES = libcurl.vers
CONFIG_CLEAN_VPATH_FILES =
am__vpath_adj_setup = srcdirstrip=`echo "$(srcdir)" | sed 's|.|.|g'`;
```

[↑ Back to docs](Makefile_in_docs.md)

### `CONFIG_HEADER`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = curl_config.h
CONFIG_CLEAN_FILES = libcurl.vers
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
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-regex '^curl_.*'
@USE_CPPFLAG_CURL_STATICLIB_...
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
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-regex '^curl_.*'
@USE_CPPFLAG_CURL_STATICLIB_...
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
LIB_RCFILES = libcurl.rc
CSOURCES = $(LIB_CFILES) $(LIB_VAUTH_CFILES) $(LIB_VTLS_CFILES) \
  $(LIB_VQUIC_CFILES) $(LIB_VSSH_CFILES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `CS_`

```
libcurlu_la_CFLAGS = $(AM_CFLAGS)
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

### `CURL_LDFLAGS_LIB`

```
libcurl_la_CPPFLAGS = $(AM_CPPFLAGS) $(libcurl_la_CPPFLAGS_EXTRA)
libcurl_la_LDFLAGS = $(AM_LDFLAGS) $(libcurl_la_LDFLAGS_EXTRA) $(CURL_LDFLAGS_LIB) $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_USE_MIMPURE_TEXT_TRUE`

```
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undefined
@CURL_LT_SHLIB_USE_MIMPURE_TEXT_TRUE@am__append_3 = -mimpure-text
@CURL_LT_SHLIB_USE...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE`

```
@CURL_LT_SHLIB_USE_VERSION_INFO_TRUE@am__append_1 = $(VERSIONINFO)
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undefined
@CURL_LT_SHLIB_US...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE`

```
# if symbol-hiding is enabled, hide them!
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-reg...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_TRUE`

```
@CURL_LT_SHLIB_USE_MIMPURE_TEXT_TRUE@am__append_3 = -mimpure-text
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_TRUE@am__append_4 = -Wl,--version-script=libcur...
```

[↑ Back to docs](Makefile_in_docs.md)

### `CURL_LT_SHLIB_USE_VERSION_INFO_TRUE`

```
host_triplet = @host@
@CURL_LT_SHLIB_USE_VERSION_INFO_TRUE@am__append_1 = $(VERSIONINFO)
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undef...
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

### `cfilters`

```
	cf-h2-proxy.c cf-haproxy.c cf-https-connect.c cf-socket.c \
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des...
```

[↑ Back to docs](Makefile_in_docs.md)

### `change`

```
#
# Here's the simplified rule guide on how to change -version-info:
# (current version is C:R:A)
```

[↑ Back to docs](Makefile_in_docs.md)

### `changes`

```
#
# 1. if there are only source changes, use C:R+1:A
# 2. if interfaces were added use C+1:0:A+1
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
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $(CMAKE_DIST) setup-win32.h .checksrc Makefile.soname

```

[↑ Back to docs](Makefile_in_docs.md)

### `checksrc`

```
 config-amigaos.h config-win32ce.h config-os400.h setup-os400.h         \
 $(CMAKE_DIST) setup-win32.h .checksrc Makefile.soname

```

[↑ Back to docs](Makefile_in_docs.md)

### `chmod`

```
	    if test -d "$(distdir)/$$file"; then \
	      find "$(distdir)/$$file" -type d ! -perm -700 -exec chmod u+rwx {} \;; \
	    fi; \
```

[↑ Back to docs](Makefile_in_docs.md)

### `cipher_suite`

```
	vauth/spnego_sspi.c vauth/vauth.c vtls/bearssl.c \
	vtls/cipher_suite.c vtls/gtls.c vtls/hostcheck.c vtls/keylog.c \
	vtls/mbedtls.c vtls/mbedtls_thr...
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

distclean-hdr:
	-rm -f curl_config.h stamp-h1
```

[↑ Back to docs](Makefile_in_docs.md)

### `cleartext`

```
	telnet.c tftp.c timediff.c timeval.c transfer.c url.c urlapi.c \
	version.c version_win32.c warnless.c ws.c vauth/cleartext.c \
	vauth/cram.c vauth/d...
```

[↑ Back to docs](Makefile_in_docs.md)

### `cmake`

```
AUTOMAKE_OPTIONS = foreign nostdinc
CMAKE_DIST = CMakeLists.txt curl_config.h.cmake
EXTRA_DIST = Makefile.mk config-win32.h config-win32ce.h config-pl...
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

### `conncache`

```
	cf-h2-proxy.c cf-haproxy.c cf-https-connect.c cf-socket.c \
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des...
```

[↑ Back to docs](Makefile_in_docs.md)

### `connect`

```
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
	cf-h2-proxy.c cf-haproxy.c cf-https-connect.c cf-socket.c \
	cfilters.c conncache.c...
```

[↑ Back to docs](Makefile_in_docs.md)

### `content_encoding`

```
	cf-h2-proxy.c cf-haproxy.c cf-https-connect.c cf-socket.c \
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des...
```

[↑ Back to docs](Makefile_in_docs.md)

### `continue`

```
  for flg in $$sane_makeflags; do \
    test $$skip_next = yes && { skip_next=no; continue; }; \
    case $$flg in \
```

[↑ Back to docs](Makefile_in_docs.md)

### `cookie`

```
	cf-h2-proxy.c cf-haproxy.c cf-https-connect.c cf-socket.c \
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des...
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
	curl_get_line.c curl_gethostname.c curl_gssapi.c \
	curl_memrchr.c curl_multibyte.c curl_ntlm_core.c curl_path.c \
	curl_range.c curl_rtmp.c curl_sas...
```

[↑ Back to docs](Makefile_in_docs.md)

### `cram`

```
	version.c version_win32.c warnless.c ws.c vauth/cleartext.c \
	vauth/cram.c vauth/digest.c vauth/digest_sspi.c vauth/gsasl.c \
	vauth/krb5_gssapi.c v...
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

### `curl_`

```
# if symbol-hiding is enabled, hide them!
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-reg...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_addrinfo`

```
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_getho...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_base64`

```
	cfilters.h conncache.h connect.h content_encoding.h cookie.h \
	curl_addrinfo.h curl_base64.h curl_ctype.h curl_des.h \
	curl_endian.h curl_fnmatch.h...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_config`

```
mkinstalldirs = $(install_sh) -d
CONFIG_HEADER = curl_config.h
CONFIG_CLEAN_FILES = libcurl.vers
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_ctype`

```
	cfilters.h conncache.h connect.h content_encoding.h cookie.h \
	curl_addrinfo.h curl_base64.h curl_ctype.h curl_des.h \
	curl_endian.h curl_fnmatch.h...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_des`

```
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_getho...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_endian`

```
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_getho...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_fnmatch`

```
	cfilters.c conncache.c connect.c content_encoding.c cookie.c \
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_getho...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_get_line`

```
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_gethostname.c curl_gssapi.c \
	curl_memrchr.c curl_multibyte.c curl_n...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_gethostname`

```
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_gethostname.c curl_gssapi.c \
	curl_memrchr.c curl_multibyte.c curl_n...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_gssapi`

```
	curl_addrinfo.c curl_des.c curl_endian.c curl_fnmatch.c \
	curl_get_line.c curl_gethostname.c curl_gssapi.c \
	curl_memrchr.c curl_multibyte.c curl_n...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_hmac`

```
	curl_endian.h curl_fnmatch.h curl_get_line.h \
	curl_gethostname.h curl_gssapi.h curl_hmac.h curl_krb5.h \
	curl_ldap.h curl_md4.h curl_md5.h curl_me...
```

[↑ Back to docs](Makefile_in_docs.md)

### `curl_krb5`

```
	curl_endian.h curl_fnmatch.h curl_get_line.h \
	curl_gethostname.h curl_gssapi.h curl_hmac.h curl_krb5.h \
	curl_ldap.h curl_md4.h curl_md5.h curl_me...
```

[↑ Back to docs](Makefile_in_docs.md)


## D

### `DBUILDING_LIBCURL`

```
AM_CPPFLAGS = -I$(top_srcdir)/include -I$(top_builddir)/lib \
	-I$(top_srcdir)/lib -DBUILDING_LIBCURL
VERSIONCHANGE = 12
```

[↑ Back to docs](Makefile_in_docs.md)

### `DCURL_HIDDEN_SYMBOLS`

```
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_8 = -DCURL_HIDDEN_SYMBOLS...
```

[↑ Back to docs](Makefile_in_docs.md)

### `DCURL_STATICLIB`

```
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-regex '^curl_.*'
@USE_CPPFLAG_CURL_STATICLIB_...
```

[↑ Back to docs](Makefile_in_docs.md)

### `DEBUGBUILD_FALSE`

```
check: check-am
@DEBUGBUILD_FALSE@all-local:
all-am: Makefile $(LTLIBRARIES) curl_config.h all-local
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

### `DEPDIR`

```
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ./$(DEPDIR)/libcurl_la-altsvc.Plo \
	./$(DEPDIR)/libcurl_la-amigaos.Plo \
```

[↑ Back to docs](Makefile_in_docs.md)

### `DESTDIR`

```
  }
am__installdirs = "$(DESTDIR)$(libdir)"
LTLIBRARIES = $(lib_LTLIBRARIES) $(noinst_LTLIBRARIES)
```

[↑ Back to docs](Makefile_in_docs.md)

### `DHAVE_CONFIG_H`

```
tidy:
	$(TIDY) $(CSOURCES) $(TIDYFLAGS) -- $(AM_CPPFLAGS) $(CPPFLAGS) -DHAVE_CONFIG_H

```

[↑ Back to docs](Makefile_in_docs.md)

### `DISTFILES`

```
	$(srcdir)/libcurl.vers.in $(top_srcdir)/depcomp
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
SOURCES = $(libcurl_la_SOURCES) $(libcurlu_la_SOURCES)
DIST_SOURCES = $(am__libcurl_la_SOURCES_DIST) $(libcurlu_la_SOURCES)
am__can_run_installinfo = ...
```

[↑ Back to docs](Makefile_in_docs.md)

### `DLLTOOL`

```
DEPDIR = @DEPDIR@
DLLTOOL = @DLLTOOL@
DSYMUTIL = @DSYMUTIL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `DOING_CURL_SYMBOL_HIDING_TRUE`

```
# if symbol-hiding is enabled, hide them!
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-reg...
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
libcurl_la_CFLAGS = $(AM_CFLAGS) $(libcurl_la_CFLAGS_EXTRA)
libcurlu_la_CPPFLAGS = $(AM_CPPFLAGS) -DCURL_STATICLIB -DUNITTESTS
libcurlu_la_LDFLAGS = $...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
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
	$(srcdir)/libcurl.vers.in $(top_srcdir)/depcomp
DISTFILES = $(DIST_COMMON) $(DIST_SOURCES) $(TEXINFOS) $(EXTRA_DIST)
ACLOCAL = @ACLOCAL@
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_libcurl_la_DEPENDENCIES`

```

libcurl.la: $(libcurl_la_OBJECTS) $(libcurl_la_DEPENDENCIES) $(EXTRA_libcurl_la_DEPENDENCIES) 
	$(AM_V_CCLD)$(libcurl_la_LINK) -rpath $(libdir) $(lib...
```

[↑ Back to docs](Makefile_in_docs.md)

### `EXTRA_libcurlu_la_DEPENDENCIES`

```

libcurlu.la: $(libcurlu_la_OBJECTS) $(libcurlu_la_DEPENDENCIES) $(EXTRA_libcurlu_la_DEPENDENCIES) 
	$(AM_V_CCLD)$(libcurlu_la_LINK) $(am_libcurlu_la_...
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

### `For`

```
#
# For the full guide on libcurl ABI rules, see docs/libcurl/ABI
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@$(LIB_RCFILES): $(top_srcdir)/i...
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
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_6 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@D...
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
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP) \
	curl_config.h.in
```

[↑ Back to docs](Makefile_in_docs.md)

### `HHEADERS`

```

HHEADERS = $(LIB_HFILES) $(LIB_VAUTH_HFILES) $(LIB_VTLS_HFILES) \
  $(LIB_VQUIC_HFILES) $(LIB_VSSH_HFILES)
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

### `Here`

```
#
# Here's the simplified rule guide on how to change -version-info:
# (current version is C:R:A)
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
	  $(MKDIR_P) "$(DESTDIR)$(libdir)" || exit 1; \
	  echo " $(LIBTOOL) $(AM_LIBTOOLFLAGS) $(LIBTOOLFLAGS) --mode=install $(INSTALL) $(INSTALL_STRIP_FLA...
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

### `LDFLAGS`

```
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
	$(CFLAGS) $(libcurl_la_LDFLAGS) $(LDFLAGS) -o $@
libcurlu_la_LIBADD =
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
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIBTOOLFLAGS`

```
am__v_lt_1 = 
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_CFILES`

```

LIB_CFILES = \
  altsvc.c           \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_HFILES`

```

LIB_HFILES = \
  altsvc.h           \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_RCFILES`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_6 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@D...
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VAUTH_CFILES`

```
AM_CFLAGS = 
LIB_VAUTH_CFILES = \
  vauth/cleartext.c     \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VAUTH_HFILES`

```

LIB_VAUTH_HFILES = \
  vauth/digest.h        \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VQUIC_CFILES`

```

LIB_VQUIC_CFILES = \
  vquic/curl_msh3.c   \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VQUIC_HFILES`

```

LIB_VQUIC_HFILES = \
  vquic/curl_msh3.h   \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VSSH_CFILES`

```

LIB_VSSH_CFILES = \
  vssh/libssh.c    \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VSSH_HFILES`

```

LIB_VSSH_HFILES = \
  vssh/ssh.h
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VTLS_CFILES`

```

LIB_VTLS_CFILES = \
  vtls/bearssl.c            \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LIB_VTLS_HFILES`

```

LIB_VTLS_HFILES = \
  vtls/bearssl.h            \
```

[↑ Back to docs](Makefile_in_docs.md)

### `LINK`

```
am__v_lt_1 = 
libcurl_la_LINK = $(LIBTOOL) $(AM_V_lt) --tag=CC $(AM_LIBTOOLFLAGS) \
	$(LIBTOOLFLAGS) --mode=link $(CCLD) $(libcurl_la_CFLAGS) \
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
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP) \
	curl_config.h.in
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
am__installdirs = "$(DESTDIR)$(libdir)"
LTLIBRARIES = $(lib_LTLIBRARIES) $(noinst_LTLIBRARIES)
libcurl_la_LIBADD =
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
$(srcdir)/Makefile.in: @MAINTAINER_MODE_TRUE@ $(srcdir)/Makefile.am $(srcdir)/Makefile.soname $(srcdir)/Makefile.inc $(a...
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
	check-am clean clean-generic clean-libLTLIBRARIES \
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

### `Padding`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
```

[↑ Back to docs](Makefile_in_docs.md)

### `Plo`

```
am__maybe_remake_depfiles = depfiles
am__depfiles_remade = ./$(DEPDIR)/libcurl_la-altsvc.Plo \
	./$(DEPDIR)/libcurl_la-amigaos.Plo \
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
@HAVE_WINDRES_TRUE@.rc.lo:
@HAVE_WINDRES_TRUE@	$(LIBTOOL) --tag=RC --mode=compile $(RC) -I$(top_srcdir)/include $(RCFLAGS) -i $< -o $@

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
	curl_config.h.in
# Read a list of newline-separated strings from the standard input,
# and print each of them once, without duplicates.  Input order ...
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
libcurl_la_LIBADD =
am__libcurl_la_SOURCES_DIST = altsvc.c amigaos.c asyn-ares.c \
	asyn-thread.c base64.c bufq.c bufref.c c-hyper.c cf-h1-proxy.c \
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
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP) \
	curl_config.h.in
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
am__tagged_files = $(HEADERS) $(SOURCES) $(TAGS_FILES) $(LISP) \
	curl_config.h.in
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
	$(srcdir)/libcurl.vers.in $(top_srcdir)/depcomp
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

### `USE_CPPFLAG_CURL_STATICLIB_FALSE`

```
@USE_CPPFLAG_CURL_STATICLIB_TRUE@am__append_6 = -DCURL_STATICLIB
@HAVE_WINDRES_TRUE@@USE_CPPFLAG_CURL_STATICLIB_FALSE@am__append_7 = $(LIB_RCFILES)
@D...
```

[↑ Back to docs](Makefile_in_docs.md)

### `USE_CPPFLAG_CURL_STATICLIB_TRUE`

```
@CURL_LT_SHLIB_USE_VERSIONED_SYMBOLS_FALSE@@DOING_CURL_SYMBOL_HIDING_TRUE@am__append_5 = -export-symbols-regex '^curl_.*'
@USE_CPPFLAG_CURL_STATICLIB_...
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

### `Uninitialized`

```
# disable the tests that are mostly causing false positives
TIDYFLAGS = -checks=-clang-analyzer-security.insecureAPI.strcpy,-clang-analyzer-optin.perf...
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

### `VERSIONADD`

```
VERSIONCHANGE = 12
VERSIONADD = 0
VERSIONDEL = 8
```

[↑ Back to docs](Makefile_in_docs.md)

### `VERSIONCHANGE`

```
	-I$(top_srcdir)/lib -DBUILDING_LIBCURL
VERSIONCHANGE = 12
VERSIONADD = 0
```

[↑ Back to docs](Makefile_in_docs.md)

### `VERSIONDEL`

```
VERSIONADD = 0
VERSIONDEL = 8

```

[↑ Back to docs](Makefile_in_docs.md)

### `VERSIONINFO`

```
host_triplet = @host@
@CURL_LT_SHLIB_USE_VERSION_INFO_TRUE@am__append_1 = $(VERSIONINFO)
@CURL_LT_SHLIB_USE_NO_UNDEFINED_TRUE@am__append_2 = -no-undef...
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
	-rm -rf vauth/.libs vauth/_libs
```

[↑ Back to docs](Makefile_in_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
