# Keywords Index: writer.h

**Source:** `third_party/ijma/src/libmecab/writer.h`
**Total Keywords:** 57

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)


## B

### `bool`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)

### `bos_format_`

```
  scoped_string  node_format_;
  scoped_string  bos_format_;
  scoped_string  eos_format_;
```

[↑ Back to docs](writer_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](writer_h_docs.md)

### `char`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_h_docs.md)

### `class`

```

class Param;

```

[↑ Back to docs](writer_h_docs.md)

### `close`

```
  bool open(const Param &);
  void close();
  bool writeNode(StringBuffer *os, const char *fmt,
```

[↑ Back to docs](writer_h_docs.md)

### `const`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)


## E

### `eon_format_`

```
  scoped_string  unk_format_;
  scoped_string  eon_format_;
  whatlog what_;
```

[↑ Back to docs](writer_h_docs.md)

### `eos_format_`

```
  scoped_string  bos_format_;
  scoped_string  eos_format_;
  scoped_string  unk_format_;
```

[↑ Back to docs](writer_h_docs.md)

### `explicit`

```
 public:
  explicit Writer() {}
  virtual ~Writer() {}
```

[↑ Back to docs](writer_h_docs.md)


## F

### `fmt`

```
  void close();
  bool writeNode(StringBuffer *os, const char *fmt,
                 const char *sent, const Node* node);
```

[↑ Back to docs](writer_h_docs.md)


## I

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
#include "mecab.h"
```

[↑ Back to docs](writer_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_h_docs.md)


## M

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `mecab`

```
#include <string>
#include "mecab.h"
#include "utils.h"
```

[↑ Back to docs](writer_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](writer_h_docs.md)

### `Node`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](writer_h_docs.md)

### `node`

```
 private:
  scoped_string  node_format_;
  scoped_string  bos_format_;
```

[↑ Back to docs](writer_h_docs.md)

### `node_format_`

```
 private:
  scoped_string  node_format_;
  scoped_string  bos_format_;
```

[↑ Back to docs](writer_h_docs.md)


## O

### `open`

```
  virtual ~Writer() {}
  bool open(const Param &);
  void close();
```

[↑ Back to docs](writer_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_h_docs.md)


## P

### `Param`

```

class Param;

```

[↑ Back to docs](writer_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `private`

```
class Writer {
 private:
  scoped_string  node_format_;
```

[↑ Back to docs](writer_h_docs.md)

### `public`

```

 public:
  explicit Writer() {}
```

[↑ Back to docs](writer_h_docs.md)


## R

### `return`

```
  bool write(StringBuffer *os, const char *sent, const Node *node);
  const char *what() { return what_.str(); }
};
```

[↑ Back to docs](writer_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)

### `StringBuffer`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)

### `scoped_ptr`

```
#include "utils.h"
#include "scoped_ptr.h"
#include "string_buffer.h"
```

[↑ Back to docs](writer_h_docs.md)

### `scoped_string`

```
 private:
  scoped_string  node_format_;
  scoped_string  bos_format_;
```

[↑ Back to docs](writer_h_docs.md)

### `sent`

```

  bool writeLattice(StringBuffer *s, const char *sent, const Node *node);
  bool writeWakati(StringBuffer *s, const char *sent, const Node *node);
```

[↑ Back to docs](writer_h_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
#include "mecab.h"
```

[↑ Back to docs](writer_h_docs.md)

### `string`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
#include "mecab.h"
```

[↑ Back to docs](writer_h_docs.md)

### `string_buffer`

```
#include "scoped_ptr.h"
#include "string_buffer.h"

```

[↑ Back to docs](writer_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](writer_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](writer_h_docs.md)

### `taku`

```
//
//  $Id: writer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_h_docs.md)


## U

### `unk_format_`

```
  scoped_string  eos_format_;
  scoped_string  unk_format_;
  scoped_string  eon_format_;
```

[↑ Back to docs](writer_h_docs.md)

### `utils`

```
#include "mecab.h"
#include "utils.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](writer_h_docs.md)


## V

### `virtual`

```
  explicit Writer() {}
  virtual ~Writer() {}
  bool open(const Param &);
```

[↑ Back to docs](writer_h_docs.md)

### `void`

```
  bool open(const Param &);
  void close();
  bool writeNode(StringBuffer *os, const char *fmt,
```

[↑ Back to docs](writer_h_docs.md)


## W

### `Writer`

```

class Writer {
 private:
```

[↑ Back to docs](writer_h_docs.md)

### `what`

```
  scoped_string  eon_format_;
  whatlog what_;

```

[↑ Back to docs](writer_h_docs.md)

### `what_`

```
  scoped_string  eon_format_;
  whatlog what_;

```

[↑ Back to docs](writer_h_docs.md)

### `whatlog`

```
  scoped_string  eon_format_;
  whatlog what_;

```

[↑ Back to docs](writer_h_docs.md)

### `write`

```
//
//  $Id: writer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_h_docs.md)

### `writer`

```
//
//  $Id: writer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_h_docs.md)


## _

### `_write`

```

  bool (Writer::*_write)(StringBuffer *os, const char *sent, const Node *node);

```

[↑ Back to docs](writer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
