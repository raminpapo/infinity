# Keywords Index: quickwit_tantivy.json

**Source:** `python/benchmark/configs/quickwit_tantivy.json`
**Total Keywords:** 39

---


## A

### `app`

```
  "name": "quickwit_tantivy",
  "app": "quickwit",
  "app_path": "servers/quickwit/",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `app_path`

```
  "app": "quickwit",
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `articles`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## B

### `body`

```
        { "name": "title", "type": "text" },
        { "name": "body", "type": "text" }
      ]
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## C

### `configs`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_tantivy_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `connection_url`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## D

### `data_path`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `datasets`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `doc_mapping`

```
    "index_id": "quickwit_tantivy",
    "doc_mapping": {
      "mode": "lenient",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## F

### `field_mappings`

```
      "mode": "lenient",
      "field_mappings": [
        { "name": "url", "type": "text" },
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `fulltext`

```
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## H

### `http`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## I

### `index`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_tantivy_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `index_config_path`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_tantivy_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `index_id`

```
    "version": "0.8",
    "index_id": "quickwit_tantivy",
    "doc_mapping": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `insert_batch_size`

```
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## J

### `json`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `jsonl`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## L

### `lenient`

```
    "doc_mapping": {
      "mode": "lenient",
      "field_mappings": [
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `localhost`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## M

### `mode`

```
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## N

### `name`

```
{
  "name": "quickwit_tantivy",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## O

### `operations`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## Q

### `query_path`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `quickwit`

```
{
  "name": "quickwit_tantivy",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `quickwit_result`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `quickwit_tantivy`

```
{
  "name": "quickwit_tantivy",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `quickwit_tantivy_index`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_tantivy_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## R

### `result_path`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## S

### `servers`

```
  "app": "quickwit",
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## T

### `tantivy`

```
{
  "name": "quickwit_tantivy",
  "app": "quickwit",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `text`

```
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `title`

```
        { "name": "url", "type": "text" },
        { "name": "title", "type": "text" },
        { "name": "body", "type": "text" }
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `txt`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/quickwit_result.jsonl",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)

### `type`

```
      "field_mappings": [
        { "name": "url", "type": "text" },
        { "name": "title", "type": "text" },
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## U

### `url`

```
  "app_path": "servers/quickwit/",
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## V

### `version`

```
  "index": {
    "version": "0.8",
    "index_id": "quickwit_tantivy",
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## W

### `wiki`

```
  "connection_url": "http://localhost:7280",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


## Y

### `yaml`

```
  "topK": 10,
  "index_config_path": "configs/quickwit_tantivy_index.yaml",
  "index": {
```

[↑ Back to docs](quickwit_tantivy_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
