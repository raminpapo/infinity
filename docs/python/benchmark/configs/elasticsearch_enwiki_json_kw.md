# Keywords Index: elasticsearch_enwiki.json

**Source:** `python/benchmark/configs/elasticsearch_enwiki.json`
**Total Keywords:** 42

---


## A

### `app`

```
  "name": "elasticsearch_enwiki",
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `app_path`

```
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## B

### `body`

```
        },
        "body": {
          "type": "text"
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## C

### `cache`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `connection_url`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `csv`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## D

### `data_path`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `datasets`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `docdate`

```
        },
        "docdate": {
          "type": "text"
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `doctitle`

```
      "properties": {
        "doctitle": {
          "type": "text"
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `dynamic`

```
      },
      "dynamic": "strict",
      "properties": {
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## E

### `elasticsearch`

```
{
  "name": "elasticsearch_enwiki",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `elasticsearch_enwiki`

```
{
  "name": "elasticsearch_enwiki",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `elasticsearch_result`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `enable`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `enabled`

```
      "_source": {
        "enabled": true
      },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `enwiki`

```
{
  "name": "elasticsearch_enwiki",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## F

### `false`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `fulltext`

```
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## H

### `http`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## I

### `index`

```
  "topK": 10,
  "index": {
    "settings": {
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `insert_batch_size`

```
  "data_path": "datasets/enwiki/enwiki.csv",
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## J

### `jsonl`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## L

### `localhost`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/enwiki/enwiki.csv",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## M

### `mappings`

```
    },
    "mappings": {
      "_source": {
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `mode`

```
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## N

### `name`

```
{
  "name": "elasticsearch_enwiki",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `number_of_replicas`

```
      "index.number_of_shards": 5,
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `number_of_shards`

```
    "settings": {
      "index.number_of_shards": 5,
      "index.number_of_replicas": 0,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## O

### `operations`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## P

### `properties`

```
      "dynamic": "strict",
      "properties": {
        "doctitle": {
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## Q

### `query_path`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## R

### `requests`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `result_path`

```
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## S

### `servers`

```
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `settings`

```
  "index": {
    "settings": {
      "index.number_of_shards": 5,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `strict`

```
      },
      "dynamic": "strict",
      "properties": {
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## T

### `text`

```
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `true`

```
      "_source": {
        "enabled": true
      },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `txt`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/enwiki/operations.txt",
  "result_path": "datasets/enwiki/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)

### `type`

```
        "doctitle": {
          "type": "text"
        },
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


## _

### `_source`

```
    "mappings": {
      "_source": {
        "enabled": true
```

[↑ Back to docs](elasticsearch_enwiki_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
