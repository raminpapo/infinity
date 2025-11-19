# Keywords Index: tool_formparse.h

**Source:** `third_party/curl/src/tool_formparse.h`
**Total Keywords:** 150

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Actual`

```
  /* Common fields. */
  char *data;                   /* Actual data or data filename. */
  char *name;                   /* Part name. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `access`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `arg`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream,...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `bool`

```
              struct tool_mime **mimecurrent,
              bool literal_value);
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **m...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `buffer`

```

size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
```

[↑ Back to docs](tool_formparse_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `CURL`

```
#ifndef HEADER_CURL_TOOL_FORMPARSE_H
#define HEADER_CURL_TOOL_FORMPARSE_H
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `CURLcode`

```
              bool literal_value);
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **mime);
void tool_mime_free(struct tool_mime *mi...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Common`

```
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
  char *data;                   /* Actual data or ...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `callback`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `char`

```
  /* Common fields. */
  char *data;                   /* Actual data or data filename. */
  char *name;                   /* Part name. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `config`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `const`

```
int formparse(struct OperationConfig *config,
              const char *input,
              struct tool_mime **mimeroot,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `curl_mime`

```
              bool literal_value);
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **mime);
void tool_mime_free(struct tool_mime *mi...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `curl_off_t`

```
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* S...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `curl_slist`

```
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;   /* User-defined headers. */
  /* TOOLMIME_PARTS field...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `curpos`

```
  curl_off_t size;              /* Stdin data size. */
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *confi...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `current`

```
  curl_off_t size;              /* Stdin data size. */
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *confi...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `data`

```
  /* Common fields. */
  char *data;                   /* Actual data or data filename. */
  char *name;                   /* Part name. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_FORMPARSE_H
#define HEADER_CURL_TOOL_FORMPARSE_H
/***************************************************************************
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `defined`

```
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;   /* User-defined headers. */
  /* TOOLMIME_PARTS field...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `encoder`

```
  char *type;                   /* Part's mime type. */
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `encoding`

```
  char *type;                   /* Part's mime type. */
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TOOL_FORMPARSE_H */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `enum`

```

typedef enum {
  TOOLMIME_NONE = 0,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)


## F

### `For`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `fields`

```
struct tool_mime {
  /* Structural fields. */
  toolmimekind kind;            /* Part kind. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `filename`

```
  /* Common fields. */
  char *data;                   /* Actual data or data filename. */
  char *name;                   /* Part name. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `for`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `formparse`

```

int formparse(struct OperationConfig *config,
              const char *input,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `from`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)


## G

### `GlobalConfig`

```
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *config;  /* For access from callback. */
};
```

[↑ Back to docs](tool_formparse_h_docs.md)


## H

### `HEADER_CURL_TOOL_FORMPARSE_H`

```
#ifndef HEADER_CURL_TOOL_FORMPARSE_H
#define HEADER_CURL_TOOL_FORMPARSE_H
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `headers`

```
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;   /* User-defined headers. */
  /* TOOLMIME_PARTS field...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_FORMPARSE_H
#define HEADER_CURL_TOOL_FORMPARSE_H
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `input`

```
int formparse(struct OperationConfig *config,
              const char *input,
              struct tool_mime **mimeroot,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `instream`

```
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence);

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `int`

```
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence);

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `item`

```
  toolmimekind kind;            /* Part kind. */
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous siblin...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `kind`

```
  TOOLMIME_STDINDATA
} toolmimekind;

```

[↑ Back to docs](tool_formparse_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `link`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `literal_value`

```
              struct tool_mime **mimecurrent,
              bool literal_value);
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **m...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `mime`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `mimecurrent`

```
              struct tool_mime **mimeroot,
              struct tool_mime **mimecurrent,
              bool literal_value);
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `mimeroot`

```
              const char *input,
              struct tool_mime **mimeroot,
              struct tool_mime **mimecurrent,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)


## N

### `name`

```
  /* Common fields. */
  char *data;                   /* Actual data or data filename. */
  char *name;                   /* Part name. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `nitems`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream,...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## O

### `OperationConfig`

```

int formparse(struct OperationConfig *config,
              const char *input,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `offset`

```
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* S...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `order`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `origin`

```
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* S...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## P

### `Parent`

```
  toolmimekind kind;            /* Part kind. */
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous siblin...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Part`

```
  /* Structural fields. */
  toolmimekind kind;            /* Part kind. */
  struct tool_mime *parent;     /* Parent item. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Previous`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Private`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `parent`

```
  toolmimekind kind;            /* Part kind. */
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous siblin...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `parts`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `position`

```
  curl_off_t size;              /* Stdin data size. */
  curl_off_t curpos;            /* Stdin current read position. */
  struct GlobalConfig *confi...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `prev`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)


## R

### `read`

```
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* S...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `requested`

```
  char *type;                   /* Part's mime type. */
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `reverse`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Stdin`

```
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* S...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `Structural`

```
struct tool_mime {
  /* Structural fields. */
  toolmimekind kind;            /* Part kind. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `sibling`

```
  struct tool_mime *parent;     /* Parent item. */
  struct tool_mime *prev;       /* Previous sibling (reverse order link). */
  /* Common fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `size`

```
  curl_off_t origin;            /* Stdin read origin offset. */
  curl_off_t size;              /* Stdin data size. */
  curl_off_t curpos;           ...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `size_t`

```

size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `struct`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `structure`

```

/* Private structure for mime/parts. */

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `subparts`

```
  /* TOOLMIME_PARTS fields. */
  struct tool_mime *subparts;   /* Part's subparts. */
  /* TOOLMIME_STDIN/TOOLMIME_STDINDATA fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)


## T

### `TOOLMIME_DATA`

```
  TOOLMIME_PARTS,
  TOOLMIME_DATA,
  TOOLMIME_FILE,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_FILE`

```
  TOOLMIME_DATA,
  TOOLMIME_FILE,
  TOOLMIME_FILEDATA,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_FILEDATA`

```
  TOOLMIME_FILE,
  TOOLMIME_FILEDATA,
  TOOLMIME_STDIN,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_NONE`

```
typedef enum {
  TOOLMIME_NONE = 0,
  TOOLMIME_PARTS,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_PARTS`

```
  TOOLMIME_NONE = 0,
  TOOLMIME_PARTS,
  TOOLMIME_DATA,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_STDIN`

```
  TOOLMIME_FILEDATA,
  TOOLMIME_STDIN,
  TOOLMIME_STDINDATA
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `TOOLMIME_STDINDATA`

```
  TOOLMIME_STDIN,
  TOOLMIME_STDINDATA
} toolmimekind;
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool2curlmime`

```
              bool literal_value);
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **mime);
void tool_mime_free(struct tool_mime *mi...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool_mime`

```

struct tool_mime {
  /* Structural fields. */
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool_mime_free`

```
CURLcode tool2curlmime(CURL *curl, struct tool_mime *m, curl_mime **mime);
void tool_mime_free(struct tool_mime *mime);

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool_mime_stdin_read`

```

size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool_mime_stdin_seek`

```
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence);

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `toolmimekind`

```
  TOOLMIME_STDINDATA
} toolmimekind;

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `type`

```

typedef enum {
  TOOLMIME_NONE = 0,
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `typedef`

```

typedef enum {
  TOOLMIME_NONE = 0,
```

[↑ Back to docs](tool_formparse_h_docs.md)


## U

### `User`

```
  char *encoder;                /* Part's requested encoding. */
  struct curl_slist *headers;   /* User-defined headers. */
  /* TOOLMIME_PARTS field...
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)


## V

### `void`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream,...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `whence`

```
                            size_t size, size_t nitems, void *arg);
int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence);

```

[↑ Back to docs](tool_formparse_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
