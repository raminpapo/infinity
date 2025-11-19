# Keywords Index: run.py

**Source:** `python/benchmark/run.py`
**Total Keywords:** 134

---


## A

### `ArgumentDefaultsHelpFormatter`

```
        description="RAG Database Benchmark",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
```

[↑ Back to docs](run_py_docs.md)

### `ArgumentParser`

```
def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
```

[↑ Back to docs](run_py_docs.md)

### `abspath`

```
    conf_path = os.path.join(
        os.path.dirname(os.path.abspath(__file__)),
        "configs",
```

[↑ Back to docs](run_py_docs.md)

### `action`

```
        "--generate",
        action="store_true",
        dest="generate_queries",
```

[↑ Back to docs](run_py_docs.md)

### `add_argument`

```
    )
    parser.add_argument(
        "--generate",
```

[↑ Back to docs](run_py_docs.md)

### `analysis`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `and`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](run_py_docs.md)

### `args`

```

def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
```

[↑ Back to docs](run_py_docs.md)

### `asctime`

```
        level=logging.INFO,
        format="%(asctime)-15s %(levelname)-8s (%(process)d) %(message)s",
    )
```

[↑ Back to docs](run_py_docs.md)


## B

### `Benchmark`

```
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
        formatter_class=argparse.Argument...
```

[↑ Back to docs](run_py_docs.md)

### `based`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)

### `benchmark`

```
        dest="engine",
        help="Choose database engine to benchmark, one of: " + ", ".join(ENGINES),
    )
```

[↑ Back to docs](run_py_docs.md)


## C

### `Choose`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)

### `client`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `clients`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `concurrency`

```
    parser.add_argument(
        "--concurrency",
        type=str,
```

[↑ Back to docs](run_py_docs.md)

### `conf_path`

```

def get_client(engine: str, conf_path: str):
    if engine == "qdrant":
```

[↑ Back to docs](run_py_docs.md)

### `config`

```
        os.path.dirname(os.path.abspath(__file__)),
        "configs",
        f"{args.engine}_{args.dataset}.json",
```

[↑ Back to docs](run_py_docs.md)

### `configs`

```
        os.path.dirname(os.path.abspath(__file__)),
        "configs",
        f"{args.engine}_{args.dataset}.json",
```

[↑ Back to docs](run_py_docs.md)

### `csv`

```
        generate_query_txt(
            "datasets/enwiki/enwiki.csv",
            "datasets/enwiki/enwiki-terms.txt",
```

[↑ Back to docs](run_py_docs.md)


## D

### `DATA_SETS`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `Database`

```
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
        formatter_class=argparse.Argument...
```

[↑ Back to docs](run_py_docs.md)

### `Done`

```
    logging.info(
        f"Done engine {args.engine}, dataset {args.dataset}, config file {conf_path}"
    )
```

[↑ Back to docs](run_py_docs.md)

### `database`

```
        dest="import_data",
        help="Import dataset into database engine",
    )
```

[↑ Back to docs](run_py_docs.md)

### `dataset`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)

### `datasets`

```
        generate_query_txt(
            "datasets/enwiki/enwiki.csv",
            "datasets/enwiki/enwiki-terms.txt",
```

[↑ Back to docs](run_py_docs.md)

### `def`

```

def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
```

[↑ Back to docs](run_py_docs.md)

### `default`

```
        type=int,
        default=0,
        dest="query",
```

[↑ Back to docs](run_py_docs.md)

### `description`

```
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
        formatter_class=argparse.Argument...
```

[↑ Back to docs](run_py_docs.md)

### `dest`

```
        action="store_true",
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
```

[↑ Back to docs](run_py_docs.md)

### `dirname`

```
    conf_path = os.path.join(
        os.path.dirname(os.path.abspath(__file__)),
        "configs",
```

[↑ Back to docs](run_py_docs.md)

### `doesn`

```
    if not os.path.exists(conf_path):
        logging.error(f"config file doesn't exist: {conf_path}")
        return
```

[↑ Back to docs](run_py_docs.md)


## E

### `ENGINES`

```

ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]
```

[↑ Back to docs](run_py_docs.md)

### `ElasticsearchClient`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `elasticsearch`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `elasticsearch_client`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `elif`

```
        return QdrantClient(conf_path)
    elif engine == "elasticsearch":
        return ElasticsearchClient(conf_path)
```

[↑ Back to docs](run_py_docs.md)

### `else`

```
        return QuickwitClient(conf_path)
    else:
        raise ValueError(f"Unknown engine: {engine}")
```

[↑ Back to docs](run_py_docs.md)

### `engine`

```
        dest="import_data",
        help="Import dataset into database engine",
    )
```

[↑ Back to docs](run_py_docs.md)

### `enwiki`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `error`

```
    if not os.path.exists(conf_path):
        logging.error(f"config file doesn't exist: {conf_path}")
        return
```

[↑ Back to docs](run_py_docs.md)

### `exist`

```

    if not os.path.exists(conf_path):
        logging.error(f"config file doesn't exist: {conf_path}")
```

[↑ Back to docs](run_py_docs.md)

### `exists`

```

    if not os.path.exists(conf_path):
        logging.error(f"config file doesn't exist: {conf_path}")
```

[↑ Back to docs](run_py_docs.md)

### `exit`

```
        )
        sys.exit(0)

```

[↑ Back to docs](run_py_docs.md)

### `express`

```
    parser.add_argument(
        "--query-express",
        type=int,
```

[↑ Back to docs](run_py_docs.md)


## F

### `file`

```
    conf_path = os.path.join(
        os.path.dirname(os.path.abspath(__file__)),
        "configs",
```

[↑ Back to docs](run_py_docs.md)

### `fixed`

```
    if args.generate_queries:
        # TODO: Write a fixed path for the fulltext benchmark
        generate_query_txt(
```

[↑ Back to docs](run_py_docs.md)

### `for`

```
        description="RAG Database Benchmark",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
```

[↑ Back to docs](run_py_docs.md)

### `format`

```
        description="RAG Database Benchmark",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
```

[↑ Back to docs](run_py_docs.md)

### `formatter_class`

```
        description="RAG Database Benchmark",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
```

[↑ Back to docs](run_py_docs.md)

### `from`

```

from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
```

[↑ Back to docs](run_py_docs.md)

### `fulltext`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)


## G

### `Generate`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)

### `generate`

```
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt

```

[↑ Back to docs](run_py_docs.md)

### `generate_queries`

```
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt

```

[↑ Back to docs](run_py_docs.md)

### `generate_query_txt`

```
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt

```

[↑ Back to docs](run_py_docs.md)

### `geonames`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `get_client`

```

def get_client(engine: str, conf_path: str):
    if engine == "qdrant":
```

[↑ Back to docs](run_py_docs.md)

### `gist`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `given`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)


## H

### `help`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)


## I

### `INFO`

```
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)-15s %(levelname)-8s (%(process)d) %(message)s",
```

[↑ Back to docs](run_py_docs.md)

### `Import`

```
        dest="import_data",
        help="Import dataset into database engine",
    )
```

[↑ Back to docs](run_py_docs.md)

### `InfinityClient`

```
from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
from clients.qdrant_client import Qdra...
```

[↑ Back to docs](run_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](run_py_docs.md)

### `import_data`

```
        action="store_true",
        dest="import_data",
        help="Import dataset into database engine",
```

[↑ Back to docs](run_py_docs.md)

### `infinity`

```
from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
from clients.qdrant_client import Qdra...
```

[↑ Back to docs](run_py_docs.md)

### `infinity_client`

```
from clients.elasticsearch_client import ElasticsearchClient
from clients.infinity_client import InfinityClient
from clients.qdrant_client import Qdra...
```

[↑ Back to docs](run_py_docs.md)

### `info`

```
        return
    logging.info(
        f"Running engine {args.engine}, dataset {args.dataset}, config file {conf_path}"
```

[↑ Back to docs](run_py_docs.md)

### `int`

```
        dest="import_data",
        help="Import dataset into database engine",
    )
```

[↑ Back to docs](run_py_docs.md)

### `into`

```
        dest="import_data",
        help="Import dataset into database engine",
    )
```

[↑ Back to docs](run_py_docs.md)


## J

### `join`

```
        dest="engine",
        help="Choose database engine to benchmark, one of: " + ", ".join(ENGINES),
    )
```

[↑ Back to docs](run_py_docs.md)

### `json`

```
        "configs",
        f"{args.engine}_{args.dataset}.json",
    )
```

[↑ Back to docs](run_py_docs.md)


## L

### `latency`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `level`

```
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)-15s %(levelname)-8s (%(process)d) %(message)s",
```

[↑ Back to docs](run_py_docs.md)

### `levelname`

```
        level=logging.INFO,
        format="%(asctime)-15s %(levelname)-8s (%(process)d) %(message)s",
    )
```

[↑ Back to docs](run_py_docs.md)

### `logging`

```
import os
import logging
import sys
```

[↑ Back to docs](run_py_docs.md)


## M

### `main`

```

def main():
    logging.basicConfig(
```

[↑ Back to docs](run_py_docs.md)

### `measurement`

```
        dest="query_express",
        help="Run the query set randomly using given number of clients without recording the result and latency. This is...
```

[↑ Back to docs](run_py_docs.md)

### `mechanism`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)

### `message`

```
        level=logging.INFO,
        format="%(asctime)-15s %(levelname)-8s (%(process)d) %(message)s",
    )
```

[↑ Back to docs](run_py_docs.md)

### `multiprocessing`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)

### `multithreading`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)


## N

### `Namespace`

```

def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
```

[↑ Back to docs](run_py_docs.md)

### `not`

```

    if not os.path.exists(conf_path):
        logging.error(f"config file doesn't exist: {conf_path}")
```

[↑ Back to docs](run_py_docs.md)

### `number`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)


## O

### `once`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `one`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)

### `only`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `operations`

```
            "datasets/enwiki/enwiki-terms.txt",
            "datasets/enwiki/operations.txt",
        )
```

[↑ Back to docs](run_py_docs.md)


## P

### `parse_args`

```

def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
```

[↑ Back to docs](run_py_docs.md)

### `parser`

```
def parse_args() -> argparse.Namespace:
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
```

[↑ Back to docs](run_py_docs.md)

### `path`

```

def get_client(engine: str, conf_path: str):
    if engine == "qdrant":
```

[↑ Back to docs](run_py_docs.md)

### `process`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)


## Q

### `QPS`

```
        dest="query_express",
        help="Run the query set randomly using given number of clients without recording the result and latency. This is...
```

[↑ Back to docs](run_py_docs.md)

### `QdrantClient`

```
from clients.infinity_client import InfinityClient
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
```

[↑ Back to docs](run_py_docs.md)

### `QuickwitClient`

```
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt
```

[↑ Back to docs](run_py_docs.md)

### `qdrant`

```
from clients.infinity_client import InfinityClient
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
```

[↑ Back to docs](run_py_docs.md)

### `qdrant_client`

```
from clients.infinity_client import InfinityClient
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
```

[↑ Back to docs](run_py_docs.md)

### `query`

```
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt

```

[↑ Back to docs](run_py_docs.md)

### `query_express`

```
        default=0,
        dest="query_express",
        help="Run the query set randomly using given number of clients without recording the result a...
```

[↑ Back to docs](run_py_docs.md)

### `quickwit`

```
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt
```

[↑ Back to docs](run_py_docs.md)

### `quickwit_client`

```
from clients.qdrant_client import QdrantClient
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt
```

[↑ Back to docs](run_py_docs.md)


## R

### `RAG`

```
    parser: argparse.ArgumentParser = argparse.ArgumentParser(
        description="RAG Database Benchmark",
        formatter_class=argparse.Argument...
```

[↑ Back to docs](run_py_docs.md)

### `Run`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `Running`

```
    logging.info(
        f"Running engine {args.engine}, dataset {args.dataset}, config file {conf_path}"
    )
```

[↑ Back to docs](run_py_docs.md)

### `raise`

```
    else:
        raise ValueError(f"Unknown engine: {engine}")

```

[↑ Back to docs](run_py_docs.md)

### `randomly`

```
        dest="query_express",
        help="Run the query set randomly using given number of clients without recording the result and latency. This is...
```

[↑ Back to docs](run_py_docs.md)

### `recommended`

```
        dest="concurrency",
        help="Choose concurrency mechanism, one of: mp - multiprocessing(recommended), mt - multithreading.",
    )
```

[↑ Back to docs](run_py_docs.md)

### `recording`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `result`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `return`

```
    )
    return parser.parse_args()

```

[↑ Back to docs](run_py_docs.md)

### `run_experiment`

```
    client = get_client(args.engine, conf_path)
    client.run_experiment(args)
    logging.info(
```

[↑ Back to docs](run_py_docs.md)


## S

### `set`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)

### `sift`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `splade`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `store_true`

```
        "--generate",
        action="store_true",
        dest="generate_queries",
```

[↑ Back to docs](run_py_docs.md)

### `str`

```
        "--concurrency",
        type=str,
        default="mp",
```

[↑ Back to docs](run_py_docs.md)

### `sys`

```
import logging
import sys

```

[↑ Back to docs](run_py_docs.md)


## T

### `TODO`

```
    if args.generate_queries:
        # TODO: Write a fixed path for the fulltext benchmark
        generate_query_txt(
```

[↑ Back to docs](run_py_docs.md)

### `This`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `tantivy`

```
ENGINES = ["infinity", "qdrant", "elasticsearch", "quickwit"]
DATA_SETS = ["gist", "sift", "geonames", "enwiki", "tantivy", "splade"]

```

[↑ Back to docs](run_py_docs.md)

### `terms`

```
            "datasets/enwiki/enwiki.csv",
            "datasets/enwiki/enwiki-terms.txt",
            "datasets/enwiki/operations.txt",
```

[↑ Back to docs](run_py_docs.md)

### `the`

```
        dest="generate_queries",
        help="Generate fulltext query set based on the dataset",
    )
```

[↑ Back to docs](run_py_docs.md)

### `txt`

```
from clients.quickwit_client import QuickwitClient
from generate_queries import generate_query_txt

```

[↑ Back to docs](run_py_docs.md)

### `type`

```
        "--query",
        type=int,
        default=0,
```

[↑ Back to docs](run_py_docs.md)


## U

### `Unknown`

```
    else:
        raise ValueError(f"Unknown engine: {engine}")

```

[↑ Back to docs](run_py_docs.md)

### `using`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)


## V

### `ValueError`

```
    else:
        raise ValueError(f"Unknown engine: {engine}")

```

[↑ Back to docs](run_py_docs.md)

### `validation`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)


## W

### `Write`

```
    if args.generate_queries:
        # TODO: Write a fixed path for the fulltext benchmark
        generate_query_txt(
```

[↑ Back to docs](run_py_docs.md)

### `with`

```
        dest="query",
        help="Run the query set only once using given number of clients with recording the result and latency. This is for resul...
```

[↑ Back to docs](run_py_docs.md)

### `without`

```
        dest="query_express",
        help="Run the query set randomly using given number of clients without recording the result and latency. This is...
```

[↑ Back to docs](run_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
