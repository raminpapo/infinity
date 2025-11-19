# Keywords Index: preprocess_aol_search_result.py

**Source:** `python/benchmark/preprocess_aol_search_result.py`
**Total Keywords:** 64

---


## A

### `AOL_search_log_release`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `aol`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `aol_queries_file`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `aol_results_file`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `append`

```
            result = json.loads(line)
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `argv`

```
if __name__ == "__main__":
    if len(sys.argv) != 4:
        print(
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## B

### `bin`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `break`

```
        if i >= 100000:
            break
    open(output_file, "w").writelines(selected_queries)
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## C

### `can`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `collection`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `com`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `continue`

```
        if len(terms) > 5:
            continue
        selected_queries.append(query)
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## D

### `datasets`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `dineshydv`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `downloaded`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## E

### `env`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `exit`

```
        )
        sys.exit(1)

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `extracts`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## F

### `for`

```
    with open(aol_results_file, "r") as f:
        for line in f:
            result = json.loads(line)
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `from`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## H

### `https`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## I

### `import`

```

import sys
import json
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## J

### `json`

```
import sys
import json

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## K

### `kaggle`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `key`

```
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
    i = 0
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## L

### `lambda`

```
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
    i = 0
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `len`

```
if __name__ == "__main__":
    if len(sys.argv) != 4:
        print(
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `line`

```
    output_file = sys.argv[3]
    queries = open(aol_queries_file, "r").readlines()
    selected_queries = []
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `loads`

```
        for line in f:
            result = json.loads(line)
            results.append(result)
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `log`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## O

### `open`

```
    output_file = sys.argv[3]
    queries = open(aol_queries_file, "r").readlines()
    selected_queries = []
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `org`

```
# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log_...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `output_file`

```
    aol_results_file = sys.argv[2]
    output_file = sys.argv[3]
    queries = open(aol_queries_file, "r").readlines()
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `output_select_aol_queries_file`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## P

### `preprocess_aol_search_result`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `print`

```
    if len(sys.argv) != 4:
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_sel...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `python`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `python3`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## Q

### `queries`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `query`

```
    for result in results:
        query = queries[result[0][0]]
        terms = query.split()
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## R

### `readlines`

```
    output_file = sys.argv[3]
    queries = open(aol_queries_file, "r").readlines()
    selected_queries = []
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `result`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `results`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `reverse`

```
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
    i = 0
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## S

### `script`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `search`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `selected_queries`

```
    queries = open(aol_queries_file, "r").readlines()
    selected_queries = []
    results = []
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `session`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `sort`

```
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
    i = 0
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `split`

```
        query = queries[result[0][0]]
        terms = query.split()
        if len(terms) > 5:
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `sys`

```

import sys
import json
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## T

### `The`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `This`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `True`

```
            results.append(result)
    results.sort(key=lambda x: x[-1][1], reverse=True)
    i = 0
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `terms`

```
        query = queries[result[0][0]]
        terms = query.split()
        if len(terms) > 5:
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `the`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## U

### `Usage`

```
        print(
            "Usage: python preprocess_aol_search_result.py <aol_queries_file> <aol_results_file> <output_select_aol_queries_file>"
    ...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `user`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `usr`

```
#!/usr/bin/env python3

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


## W

### `wiki`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `wikipedia`

```

# This script extracts queries from the wikipedia search log. The search log can be downloaded from:
# - https://en.wikipedia.org/wiki/AOL_search_log...
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `with`

```
    results = []
    with open(aol_results_file, "r") as f:
        for line in f:
```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `writelines`

```
            break
    open(output_file, "w").writelines(selected_queries)

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)

### `www`

```
# - https://en.wikipedia.org/wiki/AOL_search_log_release
# - https://www.kaggle.com/datasets/dineshydv/aol-user-session-collection-500k

```

[↑ Back to docs](preprocess_aol_search_result_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
