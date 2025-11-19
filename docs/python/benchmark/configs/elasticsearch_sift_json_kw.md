# Keywords Index: elasticsearch_sift.json

**Source:** `python/benchmark/configs/elasticsearch_sift.json`
**Total Keywords:** 46

---


## A

### `ann`

```
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/sift-128-euclidean.hdf5",
    "insert_batch_size...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `app`

```
    "name": "elasticsearch_sift_1m",
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `app_path`

```
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## B

### `benchmarks`

```
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/sift-128-euclidean.hdf5",
    "insert_batch_size...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## C

### `com`

```
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/sift-128-euclidean.hdf5",
    "insert_batch_size...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `connection_url`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## D

### `data_link`

```
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/sift-128-euclidean.hdf5",
    "insert_batch_size...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `data_path`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/s...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `datasets`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/s...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `dense_vector`

```
          "embeddings": {
            "type": "dense_vector",
            "element_type": "float",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `dims`

```
            "element_type": "float",
            "dims" : 128,
            "index" : true,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## E

### `elasticsearch`

```
{
    "name": "elasticsearch_sift_1m",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `elasticsearch_sift_1m`

```
{
    "name": "elasticsearch_sift_1m",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `element_type`

```
            "type": "dense_vector",
            "element_type": "float",
            "dims" : 128,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `embeddings`

```
    "insert_batch_size": 8192,
    "vector_name": "embeddings", 
    "query_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `euclidean`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/s...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## F

### `float`

```
            "type": "dense_vector",
            "element_type": "float",
            "dims" : 128,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## G

### `ground_truth_path`

```
    },
    "ground_truth_path": "datasets/sift/sift-128-euclidean.hdf5"
}
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## H

### `hdf5`

```
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
    "data_link": "http://ann-benchmarks.com/s...
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `hnsw`

```
            "index_options": {
              "type": "hnsw"
            }
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `http`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## I

### `index`

```
    "mode": "vector",
    "index": {
      "settings": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `index_options`

```
            "similarity": "l2_norm",
            "index_options": {
              "type": "hnsw"
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `insert_batch_size`

```
    "data_link": "http://ann-benchmarks.com/sift-128-euclidean.hdf5",
    "insert_batch_size": 8192,
    "vector_name": "embeddings", 
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## L

### `l2_norm`

```
            "index" : true,
            "similarity": "l2_norm",
            "index_options": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `localhost`

```
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
    "data_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## M

### `mappings`

```
      },
      "mappings": {
        "properties": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `mode`

```
    "topK": 100,
    "mode": "vector",
    "index": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## N

### `name`

```
{
    "name": "elasticsearch_sift_1m",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `number_of_replicas`

```
          "index.number_of_shards": 1,
          "index.number_of_replicas": 0
      },
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `number_of_shards`

```
          "index.store.preload": [ "vec", "vex", "vem"],
          "index.number_of_shards": 1,
          "index.number_of_replicas": 0
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## P

### `preload`

```
      "settings": {
          "index.store.preload": [ "vec", "vex", "vem"],
          "index.number_of_shards": 1,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `properties`

```
      "mappings": {
        "properties": {
          "embeddings": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## Q

### `query_path`

```
    "vector_name": "embeddings", 
    "query_path": "datasets/sift/sift-128-euclidean.hdf5",
    "topK": 100,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## S

### `servers`

```
    "app": "elasticsearch",
    "app_path": "servers/elasticsearch/",
    "connection_url": "http://localhost:9200",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `settings`

```
    "index": {
      "settings": {
          "index.store.preload": [ "vec", "vex", "vem"],
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `sift`

```
{
    "name": "elasticsearch_sift_1m",
    "app": "elasticsearch",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `similarity`

```
            "index" : true,
            "similarity": "l2_norm",
            "index_options": {
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `store`

```
      "settings": {
          "index.store.preload": [ "vec", "vex", "vem"],
          "index.number_of_shards": 1,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## T

### `true`

```
            "dims" : 128,
            "index" : true,
            "similarity": "l2_norm",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `type`

```
          "embeddings": {
            "type": "dense_vector",
            "element_type": "float",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


## V

### `vec`

```
    "insert_batch_size": 8192,
    "vector_name": "embeddings", 
    "query_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `vector`

```
    "insert_batch_size": 8192,
    "vector_name": "embeddings", 
    "query_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `vector_name`

```
    "insert_batch_size": 8192,
    "vector_name": "embeddings", 
    "query_path": "datasets/sift/sift-128-euclidean.hdf5",
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `vem`

```
      "settings": {
          "index.store.preload": [ "vec", "vex", "vem"],
          "index.number_of_shards": 1,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)

### `vex`

```
      "settings": {
          "index.store.preload": [ "vec", "vex", "vem"],
          "index.number_of_shards": 1,
```

[↑ Back to docs](elasticsearch_sift_json_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
