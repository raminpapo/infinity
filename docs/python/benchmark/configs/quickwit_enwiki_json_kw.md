# Keywords Index: quickwit_enwiki.json

**Source:** `python/benchmark/configs/quickwit_enwiki.json`
**Total Keywords:** 37

---


## A

### `app`

```
  "name": "quickwit_enwiki",
  "app": "quickwit",
  "app_path": "servers/quickwit/",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `app_path`

```
  "app": "quickwit",
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## B

### `body`

```
        { "name": "docdate", "type": "text" },
        { "name": "body", "type": "text" }
      ]
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## C

### `configs`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_enwiki_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `connection_url`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `csv`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## D

### `data_path`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `datasets`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `doc_mapping`

```
    "index_id": "quickwit_enwiki",
    "doc_mapping": {
      "mode": "lenient",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `docdate`

```
        { "name": "doctitle", "type": "text" },
        { "name": "docdate", "type": "text" },
        { "name": "body", "type": "text" }
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `doctitle`

```
      "field_mappings": [
        { "name": "doctitle", "type": "text" },
        { "name": "docdate", "type": "text" },
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## E

### `enwiki`

```
{
  "name": "quickwit_enwiki",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## F

### `field_mappings`

```
      "mode": "lenient",
      "field_mappings": [
        { "name": "doctitle", "type": "text" },
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `fulltext`

```
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## H

### `http`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## I

### `index`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_enwiki_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `index_config_path`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_enwiki_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `index_id`

```
    "version": "0.8",
    "index_id": "quickwit_enwiki",
    "doc_mapping": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `insert_batch_size`

```
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## J

### `jsonl`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## L

### `lenient`

```
    "doc_mapping": {
      "mode": "lenient",
      "field_mappings": [
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `localhost`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## M

### `mode`

```
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## N

### `name`

```
{
  "name": "quickwit_enwiki",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## O

### `operations`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## Q

### `query_path`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `quickwit`

```
{
  "name": "quickwit_enwiki",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `quickwit_enwiki`

```
{
  "name": "quickwit_enwiki",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `quickwit_enwiki_index`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_enwiki_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `quickwit_result`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## R

### `result_path`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## S

### `servers`

```
  "app": "quickwit",
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## T

### `text`

```
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `txt`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)

### `type`

```
      "field_mappings": [
        { "name": "doctitle", "type": "text" },
        { "name": "docdate", "type": "text" },
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## V

### `version`

```
  "index": {
    "version": "0.8",
    "index_id": "quickwit_enwiki",
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


## Y

### `yaml`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_enwiki_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_enwiki_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
