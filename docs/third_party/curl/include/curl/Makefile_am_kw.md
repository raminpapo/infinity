# Keywords Index: Makefile.am

**Source:** `third_party/curl/include/curl/Makefile.am`
**Total Keywords:** 98

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `all`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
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

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_am_docs.md)

### `builds`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)


## C

### `CHECKSRC`

```

CHECKSRC = $(CS_$(V))
CS_0 = @echo "  RUN     " $@;
```

[↑ Back to docs](Makefile_am_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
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

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `checksrc`

```

checksrc:
	$(CHECKSRC)@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(top_srcdir)/include/curl $(pkginclude_HEADERS)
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

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `curlver`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
```

[↑ Back to docs](Makefile_am_docs.md)


## D

### `DEBUGBUILD`

```

if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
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

### `easy`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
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

### `endif`

```
all-local: checksrc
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


## F

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `for`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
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

### `gcc`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

```

[↑ Back to docs](Makefile_am_docs.md)


## H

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

### `header`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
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

### `include`

```
###########################################################################
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h m...
```

[↑ Back to docs](Makefile_am_docs.md)

### `includedir`

```

pkgincludedir= $(includedir)/curl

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

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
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

### `make`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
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

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_am_docs.md)

### `mprintf`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
```

[↑ Back to docs](Makefile_am_docs.md)

### `multi`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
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

### `options`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

```

[↑ Back to docs](Makefile_am_docs.md)


## P

### `PERL`

```
checksrc:
	$(CHECKSRC)@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(top_srcdir)/include/curl $(pkginclude_HEADERS)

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

### `pkgincludedir`

```

pkgincludedir= $(includedir)/curl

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

### `scripts`

```
checksrc:
	$(CHECKSRC)@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(top_srcdir)/include/curl $(pkginclude_HEADERS)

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

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `sources`

```
if DEBUGBUILD
# for debug builds, we scan the sources on all regular make invokes
all-local: checksrc
```

[↑ Back to docs](Makefile_am_docs.md)

### `stdcheaders`

```
pkginclude_HEADERS = \
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h
```

[↑ Back to docs](Makefile_am_docs.md)

### `system`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

```

[↑ Back to docs](Makefile_am_docs.md)


## T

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

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_am_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_am_docs.md)

### `top_srcdir`

```
checksrc:
	$(CHECKSRC)@PERL@ $(top_srcdir)/scripts/checksrc.pl -D$(top_srcdir)/include/curl $(pkginclude_HEADERS)

```

[↑ Back to docs](Makefile_am_docs.md)

### `typecheck`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

```

[↑ Back to docs](Makefile_am_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_am_docs.md)

### `urlapi`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

```

[↑ Back to docs](Makefile_am_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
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

### `websockets`

```
  curl.h curlver.h easy.h mprintf.h stdcheaders.h multi.h \
  typecheck-gcc.h system.h urlapi.h options.h header.h websockets.h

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
