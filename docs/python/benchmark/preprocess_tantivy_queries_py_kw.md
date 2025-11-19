# Keywords Index: preprocess_tantivy_queries.py

**Source:** `python/benchmark/preprocess_tantivy_queries.py`
**Total Keywords:** 50

---


## A

### `append`

```
        if "union" in obj["tags"]:
            queries.append(obj["query"])
    sorted_queries = sorted(queries)
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `argv`

```
if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## B

### `benchmark`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `bin`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `blob`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## C

### `com`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## D

### `def`

```

def process_queries(tantivy_queries_file, output_queries_file):
    queries = []
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## E

### `env`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `exit`

```
        )
        sys.exit(1)

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `extracts`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## F

### `file`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `for`

```
    queries = []
    for line in open(tantivy_queries_file, "r"):
        obj = json.loads(line)
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `from`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## G

### `game`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `github`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## H

### `https`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## I

### `import`

```

import sys
import json
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## J

### `json`

```
import sys
import json

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## L

### `len`

```
if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `line`

```
    queries = []
    for line in open(tantivy_queries_file, "r"):
        obj = json.loads(line)
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `loads`

```
    for line in open(tantivy_queries_file, "r"):
        obj = json.loads(line)
        if "union" in obj["tags"]:
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## M

### `master`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## O

### `obj`

```
    for line in open(tantivy_queries_file, "r"):
        obj = json.loads(line)
        if "union" in obj["tags"]:
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `open`

```
    queries = []
    for line in open(tantivy_queries_file, "r"):
        obj = json.loads(line)
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `oss`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `output_queries_file`

```

def process_queries(tantivy_queries_file, output_queries_file):
    queries = []
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## P

### `preprocess_tantivy_queries`

```
        print(
            "Usage: python preprocess_tantivy_queries <tantivy_queries_file> <output_queries_file>"
        )
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `print`

```
    if len(sys.argv) != 3:
        print(
            "Usage: python preprocess_tantivy_queries <tantivy_queries_file> <output_queries_file>"
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `process_queries`

```

def process_queries(tantivy_queries_file, output_queries_file):
    queries = []
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `python`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `python3`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## Q

### `queries`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `query`

```
        if "union" in obj["tags"]:
            queries.append(obj["query"])
    sorted_queries = sorted(queries)
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `quickwit`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## S

### `script`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `search`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `sorted`

```
            queries.append(obj["query"])
    sorted_queries = sorted(queries)
    with open(output_queries_file, "w") as file:
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `sorted_queries`

```
            queries.append(obj["query"])
    sorted_queries = sorted(queries)
    with open(output_queries_file, "w") as file:
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `sys`

```

import sys
import json
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## T

### `This`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `tags`

```
        obj = json.loads(line)
        if "union" in obj["tags"]:
            queries.append(obj["query"])
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `tantivy`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `tantivy_queries_file`

```

def process_queries(tantivy_queries_file, output_queries_file):
    queries = []
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `the`

```

# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `txt`

```
# This script extracts queries from the tantivy queries file:
# https://github.com/quickwit-oss/search-benchmark-game/blob/master/queries.txt

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## U

### `Usage`

```
        print(
            "Usage: python preprocess_tantivy_queries <tantivy_queries_file> <output_queries_file>"
        )
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `union`

```
        obj = json.loads(line)
        if "union" in obj["tags"]:
            queries.append(obj["query"])
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `usr`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


## W

### `with`

```
    sorted_queries = sorted(queries)
    with open(output_queries_file, "w") as file:
        for query in sorted_queries:
```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)

### `write`

```
        for query in sorted_queries:
            file.write(query + "\n")

```

[↑ Back to docs](preprocess_tantivy_queries_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
