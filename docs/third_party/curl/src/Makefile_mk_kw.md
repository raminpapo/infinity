# Keywords Index: Makefile.mk

**Source:** `third_party/curl/src/Makefile.mk`
**Total Keywords:** 126

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)

### `all`

```

ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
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

TARGETS := curl$(BIN_EXT)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Makefile_mk_docs.md)


## C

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

CPPFLAGS += -I$(PROOT)/lib
LDFLAGS  += -L$(PROOT)/lib
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CURLX_CFILES`

```

# Provides CURL_CFILES, CURLX_CFILES
include Makefile.inc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CURL_CFILES`

```

# Provides CURL_CFILES, CURLX_CFILES
include Makefile.inc
```

[↑ Back to docs](Makefile_mk_docs.md)

### `CURL_MAP`

```
ifdef MAP
CURL_MAP := curl.map
LDFLAGS += -Wl,-Map,$(CURL_MAP)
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

### `Creating`

```
tool_hugehelp.c:
	@echo Creating $@
	@$(call COPY, $@.cvs, $@)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `call`

```

ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `cmdline`

```
ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
	cd $(PROOT)/docs/cmdline-opts && \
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

### `cvs`

```

ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
```

[↑ Back to docs](Makefile_mk_docs.md)


## D

### `DUSE_MANUAL`

```
# Necessary for the generated tools_hugehelp.c
CPPFLAGS += -DUSE_MANUAL

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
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

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Makefile_mk_docs.md)


## E

### `echo`

```
tool_hugehelp.c:
	@echo Creating $@
	@$(call COPY, $@.cvs, $@)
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
	$(PERL) mkhelp.pl $(_MKHELPOPT) $< > $@
else
tool_hugehelp.c:
```

[↑ Back to docs](Makefile_mk_docs.md)

### `endif`

```
TOVCLEAN := $(CURL_MAP)
endif
vpath %.c $(PROOT)/lib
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

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)

### `for`

```

# Necessary for the generated tools_hugehelp.c
CPPFLAGS += -DUSE_MANUAL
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

### `gen`

```
	cd $(PROOT)/docs/cmdline-opts && \
	$(PERL) gen.pl mainpage $(notdir $^) > ../curl.1

```

[↑ Back to docs](Makefile_mk_docs.md)

### `generated`

```

# Necessary for the generated tools_hugehelp.c
CPPFLAGS += -DUSE_MANUAL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `groff`

```
PERL  ?= perl
NROFF ?= groff

```

[↑ Back to docs](Makefile_mk_docs.md)


## H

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

### `ifdef`

```
curl_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(strip $(CURL_CFILES)))
ifdef MAP
CURL_MAP := curl.map
```

[↑ Back to docs](Makefile_mk_docs.md)

### `ifneq`

```

ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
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

include $(PROOT)/lib/Makefile.mk

```

[↑ Back to docs](Makefile_mk_docs.md)

### `include`

```

include $(PROOT)/lib/Makefile.mk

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
CPPFLAGS += -I$(PROOT)/lib
LDFLAGS  += -L$(PROOT)/lib
LIBS     := -lcurl $(LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `LIBS`

```
LDFLAGS  += -L$(PROOT)/lib
LIBS     := -lcurl $(LIBS)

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

### `lcurl`

```
LDFLAGS  += -L$(PROOT)/lib
LIBS     := -lcurl $(LIBS)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `lib`

```

# See usage in lib/Makefile.mk

```

[↑ Back to docs](Makefile_mk_docs.md)

### `libcurl`

```

$(TARGETS): $(curl_OBJECTS) $(PROOT)/lib/libcurl.a
	$(CC) $(LDFLAGS) -o $@ $(curl_OBJECTS) $(LIBS)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Makefile_mk_docs.md)


## M

### `MANOPT`

```
tool_hugehelp.c: $(PROOT)/docs/curl.1 mkhelp.pl
	$(NROFF) -man -Tascii $(MANOPT) $< | \
	$(PERL) mkhelp.pl $(_MKHELPOPT) $< > $@
```

[↑ Back to docs](Makefile_mk_docs.md)

### `MAP`

```
curl_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(strip $(CURL_CFILES)))
ifdef MAP
CURL_MAP := curl.map
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Makefile`

```

# See usage in lib/Makefile.mk

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Map`

```
CURL_MAP := curl.map
LDFLAGS += -Wl,-Map,$(CURL_MAP)
TOVCLEAN := $(CURL_MAP)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `mainpage`

```
	cd $(PROOT)/docs/cmdline-opts && \
	$(PERL) gen.pl mainpage $(notdir $^) > ../curl.1

```

[↑ Back to docs](Makefile_mk_docs.md)

### `man`

```
tool_hugehelp.c: $(PROOT)/docs/curl.1 mkhelp.pl
	$(NROFF) -man -Tascii $(MANOPT) $< | \
	$(PERL) mkhelp.pl $(_MKHELPOPT) $< > $@
```

[↑ Back to docs](Makefile_mk_docs.md)

### `map`

```
ifdef MAP
CURL_MAP := curl.map
LDFLAGS += -Wl,-Map,$(CURL_MAP)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `mkhelp`

```
endif
tool_hugehelp.c: $(PROOT)/docs/curl.1 mkhelp.pl
	$(NROFF) -man -Tascii $(MANOPT) $< | \
```

[↑ Back to docs](Makefile_mk_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)


## N

### `NROFF`

```
PERL  ?= perl
NROFF ?= groff

```

[↑ Back to docs](Makefile_mk_docs.md)

### `Necessary`

```

# Necessary for the generated tools_hugehelp.c
CPPFLAGS += -DUSE_MANUAL
```

[↑ Back to docs](Makefile_mk_docs.md)

### `notdir`

```

CURL_CFILES += $(notdir $(CURLX_CFILES))

```

[↑ Back to docs](Makefile_mk_docs.md)


## O

### `OBJ_DIR`

```

curl_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(strip $(CURL_CFILES)))
ifdef MAP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `opts`

```
ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
	cd $(PROOT)/docs/cmdline-opts && \
```

[↑ Back to docs](Makefile_mk_docs.md)


## P

### `PERL`

```
ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
NROFF ?= groff
```

[↑ Back to docs](Makefile_mk_docs.md)

### `PROOT`

```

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

# Provides CURL_CFILES, CURLX_CFILES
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

### `patsubst`

```

curl_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(strip $(CURL_CFILES)))
ifdef MAP
```

[↑ Back to docs](Makefile_mk_docs.md)

### `perl`

```
ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
NROFF ?= groff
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

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)


## R

### `Rules`

```

### Rules

```

[↑ Back to docs](Makefile_mk_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `See`

```

# See usage in lib/Makefile.mk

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

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Makefile_mk_docs.md)

### `shell`

```

ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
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

### `strip`

```

curl_OBJECTS := $(patsubst %.c,$(OBJ_DIR)/%.o,$(strip $(CURL_CFILES)))
ifdef MAP
```

[↑ Back to docs](Makefile_mk_docs.md)


## T

### `TARGETS`

```

TARGETS := curl$(BIN_EXT)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `TOCLEAN`

```

TOCLEAN := $(curl_OBJECTS)

```

[↑ Back to docs](Makefile_mk_docs.md)

### `TOVCLEAN`

```
LDFLAGS += -Wl,-Map,$(CURL_MAP)
TOVCLEAN := $(CURL_MAP)
endif
```

[↑ Back to docs](Makefile_mk_docs.md)

### `Tascii`

```
tool_hugehelp.c: $(PROOT)/docs/curl.1 mkhelp.pl
	$(NROFF) -man -Tascii $(MANOPT) $< | \
	$(PERL) mkhelp.pl $(_MKHELPOPT) $< > $@
```

[↑ Back to docs](Makefile_mk_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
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

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Makefile_mk_docs.md)

### `tool_hugehelp`

```

ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
```

[↑ Back to docs](Makefile_mk_docs.md)

### `tools_hugehelp`

```

# Necessary for the generated tools_hugehelp.c
CPPFLAGS += -DUSE_MANUAL
```

[↑ Back to docs](Makefile_mk_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Makefile_mk_docs.md)

### `usage`

```

# See usage in lib/Makefile.mk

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

### `vpath`

```
endif
vpath %.c $(PROOT)/lib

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

### `WHICH`

```

ifneq ($(shell $(call WHICH, $(NROFF))),)
$(PROOT)/docs/curl.1: $(wildcard $(PROOT)/docs/cmdline-opts/*.d)
```

[↑ Back to docs](Makefile_mk_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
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

ifneq ($(wildcard tool_hugehelp.c.cvs),)
PERL  ?= perl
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

ifdef ZLIB
_MKHELPOPT += -c
```

[↑ Back to docs](Makefile_mk_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
