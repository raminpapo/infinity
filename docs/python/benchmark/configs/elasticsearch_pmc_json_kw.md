# Keywords Index: elasticsearch_pmc.json

**Source:** `python/benchmark/configs/elasticsearch_pmc.json`
**Total Keywords:** 48

---


## A

### `accession`

```
                },
                "accession": {
                    "type": "keyword"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `app`

```
    "name": "elasticsearch_pmc",
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `app_path`

```
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## B

### `body`

```
                },
                "body": {
                    "type": "text"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## C

### `cache`

```
            "index.number_of_replicas": 0,
            "index.requests.cache.enable": false
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `connection_url`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## D

### `data_path`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
    "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `datasets`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
    "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `date`

```
                },
                "date": {
                    "type": "text"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `documents`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
    "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `dynamic`

```
            },
            "dynamic": "strict",
            "properties": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## E

### `elasticsearch`

```
{
    "name": "elasticsearch_pmc",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `elasticsearch_pmc`

```
{
    "name": "elasticsearch_pmc",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `enable`

```
            "index.number_of_replicas": 0,
            "index.requests.cache.enable": false
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `enabled`

```
            "_source": {
                "enabled": true
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## F

### `false`

```
            "index.number_of_replicas": 0,
            "index.requests.cache.enable": false
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `format`

```
                    "type": "date",
                    "format": "yyyy-MM-dd HH:mm:ss"
                },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `fulltext`

```
    "query_path": "datasets/pmc/operations.json",
    "mode": "fulltext",
    "index": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## H

### `http`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## I

### `index`

```
    "mode": "fulltext",
    "index": {
        "settings": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `insert_batch_size`

```
    "data_path": "datasets/pmc/documents.json",
    "insert_batch_size": 8192,
    "query_path": "datasets/pmc/operations.json",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `integer`

```
                "pmid": {
                    "type": "integer"
                },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `issue`

```
                },
                "issue": {
                    "type": "text"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## J

### `journal`

```
                },
                "journal": {
                    "type": "text"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `json`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
    "insert_batch_size": 8192,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## K

### `keyword`

```
                "name": {
                    "type": "keyword"
                },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## L

### `localhost`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/pmc/documents.json",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## M

### `mappings`

```
            },
            "mappings": {
            "_source": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `mode`

```
    "query_path": "datasets/pmc/operations.json",
    "mode": "fulltext",
    "index": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## N

### `name`

```
{
    "name": "elasticsearch_pmc",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `number_of_replicas`

```
            "index.number_of_shards": 5,
            "index.number_of_replicas": 0,
            "index.requests.cache.enable": false
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `number_of_shards`

```
        "settings": {
            "index.number_of_shards": 5,
            "index.number_of_replicas": 0,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## O

### `operations`

```
    "insert_batch_size": 8192,
    "query_path": "datasets/pmc/operations.json",
    "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## P

### `pmc`

```
{
    "name": "elasticsearch_pmc",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `pmid`

```
                },
                "pmid": {
                    "type": "integer"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `properties`

```
            "dynamic": "strict",
            "properties": {
                "name": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## Q

### `query_path`

```
    "insert_batch_size": 8192,
    "query_path": "datasets/pmc/operations.json",
    "mode": "fulltext",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## R

### `requests`

```
            "index.number_of_replicas": 0,
            "index.requests.cache.enable": false
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## S

### `servers`

```
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `settings`

```
    "index": {
        "settings": {
            "index.number_of_shards": 5,
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `strict`

```
            },
            "dynamic": "strict",
            "properties": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## T

### `text`

```
    "query_path": "datasets/pmc/operations.json",
    "mode": "fulltext",
    "index": {
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `timestamp`

```
                },
                "timestamp": {
                    "type": "date",
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `true`

```
            "_source": {
                "enabled": true
            },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)

### `type`

```
                "name": {
                    "type": "keyword"
                },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## V

### `volume`

```
                },
                "volume": {
                    "type": "text"
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## Y

### `yyyy`

```
                    "type": "date",
                    "format": "yyyy-MM-dd HH:mm:ss"
                },
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


## _

### `_source`

```
            "mappings": {
            "_source": {
                "enabled": true
```

[↑ Back to docs](elasticsearch_pmc_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
