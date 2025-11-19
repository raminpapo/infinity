# Keywords Index: curl-config.in

**Source:** `third_party/curl/curl-config.in`
**Total Keywords:** 186

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_in_docs.md)

### `Available`

```

Available values for OPTION include:

```

[↑ Back to docs](curl-config_in_docs.md)

### `after`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `arguments`

```
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           the arguments given to configure when building curl
  --f...
```

[↑ Back to docs](curl-config_in_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)


## B

### `backends`

```
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL backends libcurl was built to support
  --s...
```

[↑ Back to docs](curl-config_in_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_in_docs.md)

### `bin`

```
#!/bin/sh
#***************************************************************************
```

[↑ Back to docs](curl-config_in_docs.md)

### `building`

```
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           the arguments given to configure when building curl
  --f...
```

[↑ Back to docs](curl-config_in_docs.md)

### `built`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `bundle`

```
  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
  --cc                  compiler
```

[↑ Back to docs](curl-config_in_docs.md)


## C

### `CONFIGURE_OPTIONS`

```
  --configure)
    echo @CONFIGURE_OPTIONS@
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `CPPFLAG_CURL_STATICLIB`

```
includedir=@includedir@
cppflag_curl_staticlib=@CPPFLAG_CURL_STATICLIB@

```

[↑ Back to docs](curl-config_in_docs.md)

### `CURLLIBDIR`

```
    if test "X@libdir@" != "X/usr/lib" -a "X@libdir@" != "X/usr/lib64"; then
      CURLLIBDIR="-L@libdir@ "
    else
```

[↑ Back to docs](curl-config_in_docs.md)

### `CURLVERSION`

```
  --version)
    echo 'libcurl @CURLVERSION@'
    exit 0
```

[↑ Back to docs](curl-config_in_docs.md)

### `CURL_CA_BUNDLE`

```
  --ca)
    echo '@CURL_CA_BUNDLE@'
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `case`

```
while test "$#" -gt 0; do
  case "$1" in
  --built-shared)
```

[↑ Back to docs](curl-config_in_docs.md)

### `cat`

```
{
  cat <<EOF
Usage: curl-config [OPTION]
```

[↑ Back to docs](curl-config_in_docs.md)

### `cflags`

```
  --cc                  compiler
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `check`

```

# shellcheck disable=SC2006

```

[↑ Back to docs](curl-config_in_docs.md)

### `checkfor`

```
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           t...
```

[↑ Back to docs](curl-config_in_docs.md)

### `cmajor`

```
    checkfor=$2
    cmajor=`echo "$checkfor" | cut -d. -f1`
    cminor=`echo "$checkfor" | cut -d. -f2`
```

[↑ Back to docs](curl-config_in_docs.md)

### `cminor`

```
    cmajor=`echo "$checkfor" | cut -d. -f1`
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything a...
```

[↑ Back to docs](curl-config_in_docs.md)

### `compiler`

```
  --ca                  CA bundle install path
  --cc                  compiler
  --cflags              preprocessor and compiler flags
```

[↑ Back to docs](curl-config_in_docs.md)

### `config`

```
  cat <<EOF
Usage: curl-config [OPTION]

```

[↑ Back to docs](curl-config_in_docs.md)

### `configure`

```
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           the arguments given to configure when building curl
  --f...
```

[↑ Back to docs](curl-config_in_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_in_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `cpatch`

```
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$checkfor" | cut -d. -f3 | cut -d- -f1`

```

[↑ Back to docs](curl-config_in_docs.md)

### `cppflag_curl_staticlib`

```
includedir=@includedir@
cppflag_curl_staticlib=@CPPFLAG_CURL_STATICLIB@

```

[↑ Back to docs](curl-config_in_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `cut`

```
    checkfor=$2
    cmajor=`echo "$checkfor" | cut -d. -f1`
    cminor=`echo "$checkfor" | cut -d. -f2`
```

[↑ Back to docs](curl-config_in_docs.md)


## D

### `DCURL_STATICLIB`

```
  --cflags)
    if test "X$cppflag_curl_staticlib" = "X-DCURL_STATICLIB"; then
      CPPFLAG_CURL_STATICLIB="-DCURL_STATICLIB "
```

[↑ Back to docs](curl-config_in_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `dash`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `disable`

```

# shellcheck disable=SC2006

```

[↑ Back to docs](curl-config_in_docs.md)

### `disabled`

```
    else
      echo 'curl was built with static libraries disabled' >&2
      exit 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `display`

```
  --features            newline separated list of enabled features
  --help                display this help and exit
  --libs                library ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_in_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `done`

```
      test -n "$feature" && echo "$feature"
    done
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)


## E

### `ENABLE_SHARED`

```
  --built-shared)
    echo '@ENABLE_SHARED@'
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)

### `ENABLE_STATIC`

```
  --static-libs)
    if test "X@ENABLE_STATIC@" != "Xno" ; then
      echo "@libdir@/libcurl.@libext@" @LDFLAGS@ @LIBCURL_LIBS@
```

[↑ Back to docs](curl-config_in_docs.md)

### `EOF`

```
{
  cat <<EOF
Usage: curl-config [OPTION]
```

[↑ Back to docs](curl-config_in_docs.md)

### `echo`

```
  --built-shared)
    echo '@ENABLE_SHARED@'
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `else`

```
      CPPFLAG_CURL_STATICLIB="-DCURL_STATICLIB "
    else
      CPPFLAG_CURL_STATICLIB=""
```

[↑ Back to docs](curl-config_in_docs.md)

### `enabled`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)

### `esac`

```
    ;;
  esac
  shift
```

[↑ Back to docs](curl-config_in_docs.md)

### `everything`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `exec_prefix`

```
# shellcheck disable=SC2034
exec_prefix=@exec_prefix@
# shellcheck disable=SC2034
```

[↑ Back to docs](curl-config_in_docs.md)

### `existing`

```

    echo "requested version $checkfor is newer than existing @CURLVERSION@"
    exit 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `exit`

```
  --features            newline separated list of enabled features
  --help                display this help and exit
  --libs                library ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `extracting`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)


## F

### `feature`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)

### `features`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `flags`

```
  --cc                  compiler
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `for`

```

Available values for OPTION include:

```

[↑ Back to docs](curl-config_in_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](curl-config_in_docs.md)


## G

### `given`

```
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           the arguments given to configure when building curl
  --f...
```

[↑ Back to docs](curl-config_in_docs.md)


## H

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `help`

```
  --features            newline separated list of enabled features
  --help                display this help and exit
  --libs                library ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `hexadecimal`

```
  --version             output version information
  --vernum              output version as a hexadecimal number
EOF
```

[↑ Back to docs](curl-config_in_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_in_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `include`

```
# shellcheck disable=SC2034
includedir=@includedir@
cppflag_curl_staticlib=@CPPFLAG_CURL_STATICLIB@
```

[↑ Back to docs](curl-config_in_docs.md)

### `includedir`

```
# shellcheck disable=SC2034
includedir=@includedir@
cppflag_curl_staticlib=@CPPFLAG_CURL_STATICLIB@
```

[↑ Back to docs](curl-config_in_docs.md)

### `information`

```
  --help                display this help and exit
  --libs                library linking information
  --prefix              curl install prefix
```

[↑ Back to docs](curl-config_in_docs.md)

### `install`

```
  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
  --cc                  compiler
```

[↑ Back to docs](curl-config_in_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_in_docs.md)


## L

### `LDFLAGS`

```
    if test "X@ENABLE_STATIC@" != "Xno" ; then
      echo "@libdir@/libcurl.@libext@" @LDFLAGS@ @LIBCURL_LIBS@
    else
```

[↑ Back to docs](curl-config_in_docs.md)

### `LIBCURL_LIBS`

```
    if test "X@ENABLE_SHARED@" = "Xno"; then
      echo "${CURLLIBDIR}-lcurl @LIBCURL_LIBS@"
    else
```

[↑ Back to docs](curl-config_in_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `lcurl`

```
    if test "X@ENABLE_SHARED@" = "Xno"; then
      echo "${CURLLIBDIR}-lcurl @LIBCURL_LIBS@"
    else
```

[↑ Back to docs](curl-config_in_docs.md)

### `lib`

```
prefix="@prefix@"
# Used in @libdir@
# shellcheck disable=SC2034
```

[↑ Back to docs](curl-config_in_docs.md)

### `lib64`

```
  --libs)
    if test "X@libdir@" != "X/usr/lib" -a "X@libdir@" != "X/usr/lib64"; then
      CURLLIBDIR="-L@libdir@ "
```

[↑ Back to docs](curl-config_in_docs.md)

### `libcurl`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `libdir`

```
prefix="@prefix@"
# Used in @libdir@
# shellcheck disable=SC2034
```

[↑ Back to docs](curl-config_in_docs.md)

### `libext`

```
    if test "X@ENABLE_STATIC@" != "Xno" ; then
      echo "@libdir@/libcurl.@libext@" @LDFLAGS@ @LIBCURL_LIBS@
    else
```

[↑ Back to docs](curl-config_in_docs.md)

### `libraries`

```
    else
      echo 'curl was built with static libraries disabled' >&2
      exit 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `library`

```
  --help                display this help and exit
  --libs                library linking information
  --prefix              curl install prefix
```

[↑ Back to docs](curl-config_in_docs.md)

### `libs`

```
  --help                display this help and exit
  --libs                library linking information
  --prefix              curl install prefix
```

[↑ Back to docs](curl-config_in_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `like`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `linking`

```
  --help                display this help and exit
  --libs                library linking information
  --prefix              curl install prefix
```

[↑ Back to docs](curl-config_in_docs.md)

### `list`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)


## M

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)


## N

### `newer`

```

    echo "requested version $checkfor is newer than existing @CURLVERSION@"
    exit 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `newline`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)

### `number`

```
  --version             output version information
  --vernum              output version as a hexadecimal number
EOF
```

[↑ Back to docs](curl-config_in_docs.md)


## O

### `OPTION`

```
  cat <<EOF
Usage: curl-config [OPTION]

```

[↑ Back to docs](curl-config_in_docs.md)

### `off`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `option`

```
  *)
    echo "unknown option: $1"
    usage 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `output`

```
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL backends libcurl was built to support
  --s...
```

[↑ Back to docs](curl-config_in_docs.md)


## P

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](curl-config_in_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `patch`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `path`

```
  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
  --cc                  compiler
```

[↑ Back to docs](curl-config_in_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_in_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_in_docs.md)

### `pre1`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `prefix`

```

prefix="@prefix@"
# Used in @libdir@
```

[↑ Back to docs](curl-config_in_docs.md)

### `preprocessor`

```
  --cc                  compiler
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `protocol`

```
  --prefix              curl install prefix
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL...
```

[↑ Back to docs](curl-config_in_docs.md)

### `protocols`

```
  --prefix              curl install prefix
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL...
```

[↑ Back to docs](curl-config_in_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)


## R

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `requested`

```

    echo "requested version $checkfor is newer than existing @CURLVERSION@"
    exit 1
```

[↑ Back to docs](curl-config_in_docs.md)


## S

### `SC2006`

```

# shellcheck disable=SC2006

```

[↑ Back to docs](curl-config_in_docs.md)

### `SC2034`

```
# Used in @libdir@
# shellcheck disable=SC2034
exec_prefix=@exec_prefix@
```

[↑ Back to docs](curl-config_in_docs.md)

### `SC2043`

```
  --protocols)
    # shellcheck disable=SC2043
    for protocol in @SUPPORT_PROTOCOLS@; do
```

[↑ Back to docs](curl-config_in_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `SSL`

```
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL backends libcurl was built to support
  --s...
```

[↑ Back to docs](curl-config_in_docs.md)

### `SSL_BACKENDS`

```
  --ssl-backends)
    echo '@SSL_BACKENDS@'
    ;;
```

[↑ Back to docs](curl-config_in_docs.md)

### `SUPPORT_FEATURES`

```
  --feature|--features)
    for feature in @SUPPORT_FEATURES@ ""; do
      test -n "$feature" && echo "$feature"
```

[↑ Back to docs](curl-config_in_docs.md)

### `SUPPORT_PROTOCOLS`

```
    # shellcheck disable=SC2043
    for protocol in @SUPPORT_PROTOCOLS@; do
      echo "$protocol"
```

[↑ Back to docs](curl-config_in_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_in_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `says`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `separated`

```
  --configure           the arguments given to configure when building curl
  --features            newline separated list of enabled features
  --hel...
```

[↑ Back to docs](curl-config_in_docs.md)

### `shared`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `shellcheck`

```

# shellcheck disable=SC2006

```

[↑ Back to docs](curl-config_in_docs.md)

### `shift`

```
  esac
  shift
done
```

[↑ Back to docs](curl-config_in_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `specified`

```
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           t...
```

[↑ Back to docs](curl-config_in_docs.md)

### `ssl`

```
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL backends libcurl was built to support
  --s...
```

[↑ Back to docs](curl-config_in_docs.md)

### `static`

```
includedir=@includedir@
cppflag_curl_staticlib=@CPPFLAG_CURL_STATICLIB@

```

[↑ Back to docs](curl-config_in_docs.md)

### `strip`

```
    cminor=`echo "$checkfor" | cut -d. -f2`
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things ...
```

[↑ Back to docs](curl-config_in_docs.md)

### `support`

```
  --protocols           newline separated list of enabled protocols
  --ssl-backends        output the SSL backends libcurl was built to support
  --s...
```

[↑ Back to docs](curl-config_in_docs.md)


## T

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)

### `test`

```

if test "$#" -eq 0; then
  usage 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `than`

```

    echo "requested version $checkfor is newer than existing @CURLVERSION@"
    exit 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `that`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `then`

```

if test "$#" -eq 0; then
  usage 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `things`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)


## U

### `Usage`

```
  cat <<EOF
Usage: curl-config [OPTION]

```

[↑ Back to docs](curl-config_in_docs.md)

### `Used`

```
prefix="@prefix@"
# Used in @libdir@
# shellcheck disable=SC2034
```

[↑ Back to docs](curl-config_in_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](curl-config_in_docs.md)

### `unknown`

```
  *)
    echo "unknown option: $1"
    usage 1
```

[↑ Back to docs](curl-config_in_docs.md)

### `usage`

```

usage()
{
```

[↑ Back to docs](curl-config_in_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `used`

```
    # when extracting the patch part we strip off everything after a
    # dash as that's used for things like version 1.2.3-pre1
    cpatch=`echo "$c...
```

[↑ Back to docs](curl-config_in_docs.md)

### `usr`

```
    fi
    if test "X@includedir@" = "X/usr/include"; then
      echo "${CPPFLAG_CURL_STATICLIB}"
```

[↑ Back to docs](curl-config_in_docs.md)


## V

### `VERSIONNUM`

```
  --vernum)
    echo '@VERSIONNUM@'
    exit 0
```

[↑ Back to docs](curl-config_in_docs.md)

### `values`

```

Available values for OPTION include:

```

[↑ Back to docs](curl-config_in_docs.md)

### `vernum`

```
  --version             output version information
  --vernum              output version as a hexadecimal number
EOF
```

[↑ Back to docs](curl-config_in_docs.md)

### `version`

```
  --cflags              preprocessor and compiler flags
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           t...
```

[↑ Back to docs](curl-config_in_docs.md)

### `vmajor`

```

    vmajor=`echo '@CURLVERSION@' | cut -d. -f1`
    vminor=`echo '@CURLVERSION@' | cut -d. -f2`
```

[↑ Back to docs](curl-config_in_docs.md)

### `vminor`

```
    vmajor=`echo '@CURLVERSION@' | cut -d. -f1`
    vminor=`echo '@CURLVERSION@' | cut -d. -f2`
    # when extracting the patch part we strip off ever...
```

[↑ Back to docs](curl-config_in_docs.md)

### `vpatch`

```
    # dash as that's used for things like version 1.2.3-pre1
    vpatch=`echo '@CURLVERSION@' | cut -d. -f3 | cut -d- -f1`

```

[↑ Back to docs](curl-config_in_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_in_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_in_docs.md)

### `was`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `when`

```
  --checkfor [version]  check for (lib)curl of the specified version
  --configure           the arguments given to configure when building curl
  --f...
```

[↑ Back to docs](curl-config_in_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_in_docs.md)

### `while`

```

while test "$#" -gt 0; do
  case "$1" in
```

[↑ Back to docs](curl-config_in_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_in_docs.md)

### `with`

```
    else
      echo 'curl was built with static libraries disabled' >&2
      exit 1
```

[↑ Back to docs](curl-config_in_docs.md)


## X

### `Xno`

```
    fi
    if test "X@ENABLE_SHARED@" = "Xno"; then
      echo "${CURLLIBDIR}-lcurl @LIBCURL_LIBS@"
```

[↑ Back to docs](curl-config_in_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_in_docs.md)

### `yes`

```

  --built-shared says 'yes' if libcurl was built shared
  --ca                  CA bundle install path
```

[↑ Back to docs](curl-config_in_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_in_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
