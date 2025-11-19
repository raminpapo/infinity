# Keywords Index: preprocess_aol_search_log.py

**Source:** `python/benchmark/preprocess_aol_search_log.py`
**Total Keywords:** 90

---


## A

### `AOL_search_log_release`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `add`

```
            columns = line.split()
            data.add(columns[0])
    return data
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `alphabet`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `and`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `aol`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `aol_search_log_file`

```

def process_tsv(aol_search_log_file, enwiki_terms_file, output_aol_queries_file):
    terms = load_terms(enwiki_terms_file)
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `are`

```
            words = [x.lower() for x in words]
            # filter out words that are not in the terms file
            words = [x for x in words if ...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `argv`

```
if __name__ == "__main__":
    if len(sys.argv) != 4:
        print(
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## B

### `bin`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## C

### `can`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `collection`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `columns`

```
        for line in file:
            columns = line.split()
            data.add(columns[0])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `com`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `continue`

```
            if len(fields) <= 2:
                continue
            # find pure alphabet words and lowercase them
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## D

### `data`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `datasets`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `def`

```

def load_terms(enwiki_terms_file):
    data = set()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `dineshydv`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `downloaded`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## E

### `encoding`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `env`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `enwiki_terms_file`

```

def load_terms(enwiki_terms_file):
    data = set()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `errors`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `exit`

```
        )
        sys.exit(1)

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `extracts`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## F

### `field`

```
        for line in file:
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `fields`

```
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
            if len(fields) <= 2:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `file`

```

def load_terms(enwiki_terms_file):
    data = set()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `filter`

```
            words = [x.lower() for x in words]
            # filter out words that are not in the terms file
            words = [x for x in words if ...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `find`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `findall`

```
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
            words = [x.lower() f...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `for`

```
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
            columns = line.split()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `from`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## H

### `https`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## I

### `ignore`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `import`

```

import sys
import re
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## J

### `join`

```
            if words and len(words) <= 5:
                unique_queries.add(" ".join(words))
    sorted_queries = sorted(unique_queries)
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## K

### `kaggle`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## L

### `len`

```
            fields = line.strip().split("\t")
            if len(fields) <= 2:
                continue
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `line`

```
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
            columns = line.split()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `load_terms`

```

def load_terms(enwiki_terms_file):
    data = set()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `log`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `lower`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `lowercase`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## N

### `next`

```
    with open(aol_search_log_file, "r") as file:
        next(file)  # skip title line
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `not`

```
            words = [x.lower() for x in words]
            # filter out words that are not in the terms file
            words = [x for x in words if ...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## O

### `open`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `org`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `out`

```

def process_tsv(aol_search_log_file, enwiki_terms_file, output_aol_queries_file):
    terms = load_terms(enwiki_terms_file)
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `output_aol_queries_file`

```

def process_tsv(aol_search_log_file, enwiki_terms_file, output_aol_queries_file):
    terms = load_terms(enwiki_terms_file)
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## P

### `per`

```
        for line in file:
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `preprocess_aol_search_log`

```
        print(
            "Usage: python preprocess_aol_search_log.py <aol_search_log_file> <enwiki_terms_file> <output_aol_queries_file>"
        )
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `print`

```
    if len(sys.argv) != 4:
        print(
            "Usage: python preprocess_aol_search_log.py <aol_search_log_file> <enwiki_terms_file> <output_ao...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `process_tsv`

```

def process_tsv(aol_search_log_file, enwiki_terms_file, output_aol_queries_file):
    terms = load_terms(enwiki_terms_file)
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `pure`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `python`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `python3`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## Q

### `queries`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `query`

```
        for line in file:
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## R

### `return`

```
            data.add(columns[0])
    return data

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## S

### `script`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `search`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `second`

```
        for line in file:
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `session`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `set`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `skip`

```
    with open(aol_search_log_file, "r") as file:
        next(file)  # skip title line
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `sorted`

```
                unique_queries.add(" ".join(words))
    sorted_queries = sorted(unique_queries)
    with open(output_aol_queries_file, "w") as file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `sorted_queries`

```
                unique_queries.add(" ".join(words))
    sorted_queries = sorted(unique_queries)
    with open(output_aol_queries_file, "w") as file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `split`

```
        for line in file:
            columns = line.split()
            data.add(columns[0])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `strip`

```
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
            if len(fields) <= 2:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `sys`

```

import sys
import re
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## T

### `The`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `This`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `tab`

```
        for line in file:
            # split per tab, the second field is the query
            fields = line.strip().split("\t")
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `terms`

```

def load_terms(enwiki_terms_file):
    data = set()
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `that`

```
            words = [x.lower() for x in words]
            # filter out words that are not in the terms file
            words = [x for x in words if ...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `the`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `them`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `title`

```
    with open(aol_search_log_file, "r") as file:
        next(file)  # skip title line
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## U

### `Usage`

```
        print(
            "Usage: python preprocess_aol_search_log.py <aol_search_log_file> <enwiki_terms_file> <output_aol_queries_file>"
        )
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `unique_queries`

```
    terms = load_terms(enwiki_terms_file)
    unique_queries = set()
    with open(aol_search_log_file, "r") as file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `user`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `usr`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `utf`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


## W

### `wiki`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `wikipedia`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `with`

```
    data = set()
    with open(enwiki_terms_file, "r", encoding="utf-8", errors="ignore") as file:
        for line in file:
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `words`

```
                continue
            # find pure alphabet words and lowercase them
            words = re.findall(r"\b[a-zA-Z]+\b", fields[1])
```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `write`

```
        for query in sorted_queries:
            file.write(query + "\n")

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)

### `www`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_log_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
