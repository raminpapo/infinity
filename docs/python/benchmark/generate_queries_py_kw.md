# Keywords Index: generate_queries.py

**Source:** `python/benchmark/generate_queries.py`
**Total Keywords:** 72

---


## A

### `alphabet`

```
        for line in file:
            # find pure alphabet words
            words = re.findall(r'\b[a-zA-Z]+\b', line)
```

[↑ Back to docs](generate_queries_py_docs.md)

### `append`

```
            columns = line.split()
            data.append(columns[0])
    return data
```

[↑ Back to docs](generate_queries_py_docs.md)

### `are`

```
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very very rare
    loggin...
```

[↑ Back to docs](generate_queries_py_docs.md)


## C

### `Counter`

```
import re
from collections import Counter
import logging
```

[↑ Back to docs](generate_queries_py_docs.md)

### `choices`

```
            terms_count = 1 + \
                random.choices(population=range(
                    len(probabilities)), weights=probabilities, k=1)[...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `collections`

```
import re
from collections import Counter
import logging
```

[↑ Back to docs](generate_queries_py_docs.md)

### `columns`

```
        for line in file:
            columns = line.split()
            data.append(columns[0])
```

[↑ Back to docs](generate_queries_py_docs.md)

### `count`

```
def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
    i = 0
```

[↑ Back to docs](generate_queries_py_docs.md)


## D

### `data`

```
def load_terms(terms_path):
    data = []
    with open(terms_path, 'r', encoding='utf-8', errors='ignore') as file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `dataset_path`

```

def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
```

[↑ Back to docs](generate_queries_py_docs.md)

### `def`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)

### `descending`

```
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.most_common()        ...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `dst_fp`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)


## E

### `encoding`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `errors`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `exists`

```
def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
        generate_terms_txt(data...
```

[↑ Back to docs](generate_queries_py_docs.md)


## F

### `file`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `find`

```
        for line in file:
            # find pure alphabet words
            words = re.findall(r'\b[a-zA-Z]+\b', line)
```

[↑ Back to docs](generate_queries_py_docs.md)

### `findall`

```
            # find pure alphabet words
            words = re.findall(r'\b[a-zA-Z]+\b', line)
            words = [x.lower() for x in words]
```

[↑ Back to docs](generate_queries_py_docs.md)

### `for`

```
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
            # find pure alphabet words
```

[↑ Back to docs](generate_queries_py_docs.md)

### `from`

```
import re
from collections import Counter
import logging
```

[↑ Back to docs](generate_queries_py_docs.md)


## G

### `generate`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)

### `generate_query_txt`

```

def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
```

[↑ Back to docs](generate_queries_py_docs.md)

### `generate_terms_txt`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)


## I

### `ignore`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `import`

```
import random
import os
```

[↑ Back to docs](generate_queries_py_docs.md)

### `info`

```
    ) if value >= 100})  # remove words which are very very rare
    logging.info(
        f"read {i} lines {len(word_counts)} words from {src_fp} to ...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `items`

```
            i += 1
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very v...
```

[↑ Back to docs](generate_queries_py_docs.md)


## J

### `join`

```
            query_terms = random.sample(terms, terms_count)
            query = " ".join(query_terms)
            file.write(query + '\n')
```

[↑ Back to docs](generate_queries_py_docs.md)


## K

### `key`

```
            i += 1
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very v...
```

[↑ Back to docs](generate_queries_py_docs.md)


## L

### `len`

```
    logging.info(
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.mos...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `line`

```
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
            # find pure alphabet words
```

[↑ Back to docs](generate_queries_py_docs.md)

### `lines`

```
    logging.info(
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.mos...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `load_terms`

```

def load_terms(terms_path):
    data = []
```

[↑ Back to docs](generate_queries_py_docs.md)

### `logging`

```
from collections import Counter
import logging

```

[↑ Back to docs](generate_queries_py_docs.md)

### `lower`

```
            words = re.findall(r'\b[a-zA-Z]+\b', line)
            words = [x.lower() for x in words]
            word_counts.update(words)
```

[↑ Back to docs](generate_queries_py_docs.md)


## M

### `most_common`

```
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.most_common()        ...
```

[↑ Back to docs](generate_queries_py_docs.md)


## N

### `not`

```
def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
        generate_terms_txt(data...
```

[↑ Back to docs](generate_queries_py_docs.md)


## O

### `open`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `order`

```
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.most_common()        ...
```

[↑ Back to docs](generate_queries_py_docs.md)


## P

### `path`

```

def load_terms(terms_path):
    data = []
```

[↑ Back to docs](generate_queries_py_docs.md)

### `population`

```
            terms_count = 1 + \
                random.choices(population=range(
                    len(probabilities)), weights=probabilities, k=1)[...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `probabilities`

```
    terms = load_terms(terms_path)
    probabilities = [0.03, 0.15, 0.25, 0.25, 0.15, 0.08, 0.04, 0.03, 0.02]
    with open(query_path, 'w') as file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `pure`

```
        for line in file:
            # find pure alphabet words
            words = re.findall(r'\b[a-zA-Z]+\b', line)
```

[↑ Back to docs](generate_queries_py_docs.md)


## Q

### `query`

```

def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
```

[↑ Back to docs](generate_queries_py_docs.md)

### `query_cnt`

```

def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
```

[↑ Back to docs](generate_queries_py_docs.md)

### `query_path`

```

def generate_query_txt(dataset_path, terms_path, query_path, query_cnt=100000):
    if not os.path.exists(terms_path):
```

[↑ Back to docs](generate_queries_py_docs.md)

### `query_terms`

```
                    len(probabilities)), weights=probabilities, k=1)[0]
            query_terms = random.sample(terms, terms_count)
            query ...
```

[↑ Back to docs](generate_queries_py_docs.md)


## R

### `random`

```
import random
import os
```

[↑ Back to docs](generate_queries_py_docs.md)

### `range`

```
    with open(query_path, 'w') as file:
        for i in range(query_cnt):
            terms_count = 1 + \
```

[↑ Back to docs](generate_queries_py_docs.md)

### `rare`

```
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very very rare
    loggin...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `read`

```
    logging.info(
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.mos...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `remove`

```
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very very rare
    loggin...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `return`

```
            data.append(columns[0])
    return data

```

[↑ Back to docs](generate_queries_py_docs.md)


## S

### `sample`

```
                    len(probabilities)), weights=probabilities, k=1)[0]
            query_terms = random.sample(terms, terms_count)
            query ...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `sorted_words`

```
        f"read {i} lines {len(word_counts)} words from {src_fp} to generate terms file {dst_fp}")
    sorted_words = word_counts.most_common()        ...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `split`

```
        for line in file:
            columns = line.split()
            data.append(columns[0])
```

[↑ Back to docs](generate_queries_py_docs.md)

### `src_fp`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)


## T

### `terms`

```

def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
```

[↑ Back to docs](generate_queries_py_docs.md)

### `terms_count`

```
        for i in range(query_cnt):
            terms_count = 1 + \
                random.choices(population=range(
```

[↑ Back to docs](generate_queries_py_docs.md)

### `terms_path`

```

def load_terms(terms_path):
    data = []
```

[↑ Back to docs](generate_queries_py_docs.md)


## U

### `update`

```
            words = [x.lower() for x in words]
            word_counts.update(words)
            i += 1
```

[↑ Back to docs](generate_queries_py_docs.md)

### `utf`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)


## V

### `value`

```
            i += 1
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very v...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `very`

```
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very very rare
    loggin...
```

[↑ Back to docs](generate_queries_py_docs.md)


## W

### `weights`

```
                random.choices(population=range(
                    len(probabilities)), weights=probabilities, k=1)[0]
            query_terms = ran...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `which`

```
    word_counts = Counter({key: value for key, value in word_counts.items(
    ) if value >= 100})  # remove words which are very very rare
    loggin...
```

[↑ Back to docs](generate_queries_py_docs.md)

### `with`

```
    i = 0
    with open(src_fp, 'r', encoding='utf-8', errors='ignore') as file:
        for line in file:
```

[↑ Back to docs](generate_queries_py_docs.md)

### `word`

```
def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
    i = 0
```

[↑ Back to docs](generate_queries_py_docs.md)

### `word_counts`

```
def generate_terms_txt(src_fp, dst_fp):
    word_counts = Counter()
    i = 0
```

[↑ Back to docs](generate_queries_py_docs.md)

### `words`

```
        for line in file:
            # find pure alphabet words
            words = re.findall(r'\b[a-zA-Z]+\b', line)
```

[↑ Back to docs](generate_queries_py_docs.md)

### `write`

```
        for word, count in sorted_words:
            file.write(f'{word} {count}\n')

```

[↑ Back to docs](generate_queries_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
