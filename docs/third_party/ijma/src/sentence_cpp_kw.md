# Keywords Index: sentence.cpp

**Source:** `third_party/ijma/src/sentence.cpp`
**Total Keywords:** 42

---


## A

### `algorithm`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sentence_cpp_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>

```

[↑ Back to docs](sentence_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_cpp_docs.md)


## B

### `back`

```
void Sentence::addList(MorphemeList &morphemeList, double score) {
    candidates_.push_back(MorphemeList());
    candidates_.back().swap(morphemeList...
```

[↑ Back to docs](sentence_cpp_docs.md)

### `begin`

```

    return std::max_element(scores_.begin(), scores_.end()) - scores_.begin();
}
```

[↑ Back to docs](sentence_cpp_docs.md)


## C

### `c_str`

```

const char *Sentence::getString(void) const { return raw_.c_str(); }

```

[↑ Back to docs](sentence_cpp_docs.md)

### `candidates_`

```
    raw_ = pString;
    candidates_.clear();
    scores_.clear();
```

[↑ Back to docs](sentence_cpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>

```

[↑ Back to docs](sentence_cpp_docs.md)

### `char`

```

Sentence::Sentence(const char *pString) { raw_ = pString; }

```

[↑ Back to docs](sentence_cpp_docs.md)

### `class`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
 *
```

[↑ Back to docs](sentence_cpp_docs.md)

### `clear`

```
    raw_ = pString;
    candidates_.clear();
    scores_.clear();
```

[↑ Back to docs](sentence_cpp_docs.md)

### `const`

```

Morpheme::Morpheme(const std::string &lexicon,
                   int posCode,
```

[↑ Back to docs](sentence_cpp_docs.md)

### `cpp`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
```

[↑ Back to docs](sentence_cpp_docs.md)


## D

### `double`

```

double Sentence::getScore(int nPos) const { return scores_[nPos]; }

```

[↑ Back to docs](sentence_cpp_docs.md)


## E

### `empty`

```
int Sentence::getOneBestIndex(void) const {
    if (scores_.empty())
        return -1;
```

[↑ Back to docs](sentence_cpp_docs.md)

### `end`

```

    return std::max_element(scores_.begin(), scores_.end()) - scores_.begin();
}
```

[↑ Back to docs](sentence_cpp_docs.md)


## F

### `file`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
```

[↑ Back to docs](sentence_cpp_docs.md)


## I

### `Implementation`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
 *
```

[↑ Back to docs](sentence_cpp_docs.md)

### `include`

```

#include "sentence.h"

```

[↑ Back to docs](sentence_cpp_docs.md)

### `int`

```
Morpheme::Morpheme(const std::string &lexicon,
                   int posCode,
                   const std::string &posStr,
```

[↑ Back to docs](sentence_cpp_docs.md)


## J

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_cpp_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](sentence_cpp_docs.md)


## L

### `lexicon`

```

Morpheme::Morpheme(const std::string &lexicon,
                   int posCode,
```

[↑ Back to docs](sentence_cpp_docs.md)

### `lexicon_`

```
                   const std::string &normForm)
    : lexicon_(lexicon), posCode_(posCode), posStr_(posStr), baseForm_(baseForm), readForm_(readForm),...
```

[↑ Back to docs](sentence_cpp_docs.md)


## M

### `Morpheme`

```

Morpheme::Morpheme() : posCode_(-1) {}

```

[↑ Back to docs](sentence_cpp_docs.md)

### `MorphemeList`

```

const MorphemeList *Sentence::getMorphemeList(int nPos) const { return &candidates_[nPos]; }

```

[↑ Back to docs](sentence_cpp_docs.md)

### `max_element`

```

    return std::max_element(scores_.begin(), scores_.end()) - scores_.begin();
}
```

[↑ Back to docs](sentence_cpp_docs.md)


## N

### `namespace`

```

namespace jma {

```

[↑ Back to docs](sentence_cpp_docs.md)


## P

### `push_back`

```
void Sentence::addList(MorphemeList &morphemeList, double score) {
    candidates_.push_back(MorphemeList());
    candidates_.back().swap(morphemeList...
```

[↑ Back to docs](sentence_cpp_docs.md)


## R

### `raw_`

```

Sentence::Sentence(const char *pString) { raw_ = pString; }

```

[↑ Back to docs](sentence_cpp_docs.md)

### `return`

```

const char *Sentence::getString(void) const { return raw_.c_str(); }

```

[↑ Back to docs](sentence_cpp_docs.md)


## S

### `Sentence`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
 *
```

[↑ Back to docs](sentence_cpp_docs.md)

### `score`

```
    candidates_.clear();
    scores_.clear();
}
```

[↑ Back to docs](sentence_cpp_docs.md)

### `scores_`

```
    candidates_.clear();
    scores_.clear();
}
```

[↑ Back to docs](sentence_cpp_docs.md)

### `sentence`

```
/** \file sentence.cpp
 * Implementation of class Sentence.
```

[↑ Back to docs](sentence_cpp_docs.md)

### `size`

```

int Sentence::getListSize(void) const { return candidates_.size(); }

```

[↑ Back to docs](sentence_cpp_docs.md)

### `std`

```

Morpheme::Morpheme(const std::string &lexicon,
                   int posCode,
```

[↑ Back to docs](sentence_cpp_docs.md)

### `string`

```

Morpheme::Morpheme(const std::string &lexicon,
                   int posCode,
```

[↑ Back to docs](sentence_cpp_docs.md)

### `swap`

```
    candidates_.push_back(MorphemeList());
    candidates_.back().swap(morphemeList);
    scores_.push_back(score);
```

[↑ Back to docs](sentence_cpp_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](sentence_cpp_docs.md)

### `void`

```

void Sentence::setString(const char *pString) {
    raw_ = pString;
```

[↑ Back to docs](sentence_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
