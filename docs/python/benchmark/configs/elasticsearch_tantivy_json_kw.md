# Keywords Index: elasticsearch_tantivy.json

**Source:** `python/benchmark/configs/elasticsearch_tantivy.json`
**Total Keywords:** 44

---


## A

### `app`

```
  "name": "elasticsearch_tantivy",
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `app_path`

```
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `articles`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## B

### `body`

```
        },
        "body": {
          "type": "text"
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## C

### `cache`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `connection_url`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## D

### `data_path`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `datasets`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `dynamic`

```
      },
      "dynamic": "strict",
      "properties": {
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## E

### `elasticsearch`

```
{
  "name": "elasticsearch_tantivy",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `elasticsearch_result`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `elasticsearch_tantivy`

```
{
  "name": "elasticsearch_tantivy",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `enable`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `enabled`

```
      "_source": {
        "enabled": true
      },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## F

### `false`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `fulltext`

```
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## H

### `http`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## I

### `index`

```
  "topK": 10,
  "index": {
    "settings": {
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `insert_batch_size`

```
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## J

### `json`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `jsonl`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## L

### `localhost`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## M

### `mappings`

```
    },
    "mappings": {
      "_source": {
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `mode`

```
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## N

### `name`

```
{
  "name": "elasticsearch_tantivy",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `number_of_replicas`

```
      "index.number_of_shards": 5,
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `number_of_shards`

```
    "settings": {
      "index.number_of_shards": 5,
      "index.number_of_replicas": 0,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## O

### `operations`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## P

### `properties`

```
      "dynamic": "strict",
      "properties": {
        "url": {
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## Q

### `query_path`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## R

### `requests`

```
      "index.number_of_replicas": 0,
      "index.requests.cache.enable": false
    },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `result_path`

```
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## S

### `servers`

```
  "app": "elasticsearch",
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `settings`

```
  "index": {
    "settings": {
      "index.number_of_shards": 5,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `strict`

```
      },
      "dynamic": "strict",
      "properties": {
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## T

### `tantivy`

```
{
  "name": "elasticsearch_tantivy",
  "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `text`

```
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
  "mode": "fulltext",
  "topK": 10,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `title`

```
        },
        "title": {
          "type": "text"
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `true`

```
      "_source": {
        "enabled": true
      },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `txt`

```
  "insert_batch_size": 8192,
  "query_path": "datasets/tantivy/operations.txt",
  "result_path": "datasets/tantivy/elasticsearch_result.jsonl",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)

### `type`

```
        "url": {
          "type": "text"
        },
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## U

### `url`

```
  "app_path": "servers/elasticsearch/",
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## W

### `wiki`

```
  "connection_url": "http://localhost:9200",
  "data_path": "datasets/tantivy/wiki-articles.json",
  "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


## _

### `_source`

```
    "mappings": {
      "_source": {
        "enabled": true
```

[↑ Back to docs](elasticsearch_tantivy_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
