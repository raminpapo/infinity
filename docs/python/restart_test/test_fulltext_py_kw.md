# Keywords Index: test_fulltext.py

**Source:** `python/restart_test/test_fulltext.py`
**Total Keywords:** 240

---


## A

### `American`

```
        gt_table_name = "test_fulltext_gt"
        matching_text = "American"
        search_after_insert = 2
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Anarchism`

```
                (1, "Chemical safety and social customs"),
                (2, "Anarchism theory"),
            ]
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `add`

```
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
        enwiki_path = "test/d...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `advance`

```
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
        enwiki_path = "test/d...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `anarchism`

```
            sample = [
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `and`

```
            assert res.error_code == ErrorCode.OK
            logging.info(f"part1 inserted {enwiki_size} rows and created index")
            res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `append`

```
                gt_data_dict, _, _ = gt_res
                gt_res_list.append(gt_data_dict)

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `assert`

```
            )
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_fulltext_py_docs.md)


## B

### `Boost`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `benchmark`

```
        # should add symbolic link in advance
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `body`

```
                    "date": {"type": "varchar"},
                    "body": {"type": "varchar"},
                },
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `bound`

```
            for i in range(test_num):
                bound = enwiki_size // test_num * (i + 1)
                gt_res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `break`

```
                            qu.put((None, None, time.time()))
                            break
                        title, date, body = res
```

[↑ Back to docs](test_fulltext_py_docs.md)


## C

### `Chemical`

```
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
                (2, "Anarchism ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `ConflictType`

```
from common import common_values
from infinity.common import ConflictType
from infinity import index
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Create`

```

            # Create two fulltext indexes on same column
            res1 = table_obj.create_index(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `chemical`

```
            sample = [
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `class`

```

class TestFullText:
    @pytest.mark.slow
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `cleanup`

```
            infinity_obj.flush_data()
            # infinity_obj.cleanup()
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `column`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `common`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import common_values
fro...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `common_values`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import common_values
fro...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `config`

```
    @pytest.mark.parametrize(
        "config",
        [
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `continue`

```
                except queue.Empty:
                    continue
                while time.time() < search_time:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `create_index`

```

            res = gt_table_obj.create_index(
                "ft_index",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `create_table`

```
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
                gt_table_name,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `created`

```
            assert res.error_code == ErrorCode.OK
            logging.info(f"part1 inserted {enwiki_size} rows and created index")
            res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `csv`

```
        # should add symbolic link in advance
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `cur_insert_n`

```

        cur_insert_n = 0
        enwiki_gen2 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `customs`

```
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
                (2, "Anarchism ...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## D

### `Demonstrate`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `data`

```
        [
            "test/data/config/restart_test/test_fulltext/1.toml",
            "test/data/config/restart_test/test_fulltext/2.toml",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `data_dict`

```
            )
            gt_data_dict, _, _ = gt_res
            logging.info(f"part1 insert_n: {insert_n}, gt_data_dict: {gt_data_dict}")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `date`

```
                    "title": {"type": "varchar"},
                    "date": {"type": "varchar"},
                    "body": {"type": "varchar"},
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `db_obj`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `db_obj2`

```
            infinity_obj2 = infinity_pool.get_conn()
            db_obj2 = infinity_obj2.get_database("default_db")
            table_obj2 = db_obj2.g...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `decorator`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `decorator2`

```
        decorator = infinity_runner_decorator_factory(config, uri, infinity_runner)
        decorator2 = infinity_runner_decorator_factory2(
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `def`

```
    )
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `default_db`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `dict`

```
            )
            gt_data_dict, _, _ = gt_res
            logging.info(f"part1 insert_n: {insert_n}, gt_data_dict: {gt_data_dict}")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `diff`

```
                            if data_dict != gt_data_dict:
                                logging.info(f"diff: {data_dict} {gt_data_dict}")
          ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `different`

```

            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `differently`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `done`

```
                            )
                            logging.info(f"search at {cur_insert_n} done")

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `drop_index`

```
            )
            # table_obj.drop_index("ft_index")
            table_obj.create_index(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `drop_table`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(table_name, ConflictType.Error)
            db_obj.drop_tab...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `dump`

```
            with open(gt_filename, "wb") as f:
                pickle.dump(gt_res_list, f)

```

[↑ Back to docs](test_fulltext_py_docs.md)


## E

### `Empty`

```
                    (f, gt_data_dict, search_time) = qu.get(timeout=1)
                except queue.Empty:
                    continue
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `EnwikiGenerator`

```
            )
            enwiki_gen1 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
            insert_n = 0
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Error`

```
from infinity import index
from infinity.errors import ErrorCode
from restart_util import *
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `ErrorCode`

```
from infinity import index
from infinity.errors import ErrorCode
from restart_util import *
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Exception`

```

                except Exception:
                    logging.exception("work_func exception, cur_insert_n: {cur_insert_n}")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `else`

```
                        cur_insert_n += 1
                    else:
                        gt_res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `end`

```
                        if res is None:
                            logging.info("enwiki_gen2 end")
                            # Put a special item t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enumerate`

```
            insert_n = 0
            for id, (title, date, body) in enumerate(enwiki_gen1):
                insert_n += 1
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki`

```
        # should add symbolic link in advance
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki_9999`

```
    def test_fulltext_realtime(self, infinity_runner: InfinityRunner):
        enwiki_path = "test/data/csv/enwiki_9999.csv"
        enwiki_size = 100...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki_gen1`

```
            )
            enwiki_gen1 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
            insert_n = 0
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki_gen2`

```
        cur_insert_n = 0
        enwiki_gen2 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
        qu = queue.Queue()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki_path`

```
        # should add symbolic link in advance
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `enwiki_size`

```
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `error_code`

```
            )
            assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `errors`

```
from infinity import index
from infinity.errors import ErrorCode
from restart_util import *
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `except`

```
        qu = queue.Queue()
        got_exception = False

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `exception`

```
        qu = queue.Queue()
        got_exception = False

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `exercise`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `exists`

```
        pickle_dir = "tmp"
        if not os.path.exists(pickle_dir):
            os.makedirs(pickle_dir)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `extra_options`

```
                    topn=10,
                    extra_options=None,
                )
```

[↑ Back to docs](test_fulltext_py_docs.md)


## F

### `False`

```
        qu = queue.Queue()
        got_exception = False

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `FullText`

```

class TestFullText:
    @pytest.mark.slow
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `field`

```
                    .match_text(
                    fields="body",
                    matching_text=matching_text,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `fields`

```
                    .match_text(
                    fields="body",
                    matching_text=matching_text,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `filter`

```
                            )
                            .filter("id<{}".format(cur_insert_n))
                            .to_result()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `finally`

```
                raise
            finally:
                infinity_pool.release_conn(infinity_obj)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `flush_data`

```
            db_obj.drop_table(table_name, ConflictType.Ignore)
            infinity_obj.flush_data()
            # infinity_obj.cleanup()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `for`

```
            insert_n = 0
            for id, (title, date, body) in enumerate(enwiki_gen1):
                insert_n += 1
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `format`

```
                            )
                            .filter("id<{}".format(cur_insert_n))
                            .to_result()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `from`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `ft_index`

```
            res = gt_table_obj.create_index(
                "ft_index",
                index.IndexInfo("body", index.IndexType.FullText),
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `ft_index2`

```
            res2 = table_obj.create_index(
                "ft_index2",
                index.IndexInfo("body", index.IndexType.FullText),
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `fulltext`

```
        [
            "test/data/config/restart_test/test_fulltext/1.toml",
            "test/data/config/restart_test/test_fulltext/2.toml",
```

[↑ Back to docs](test_fulltext_py_docs.md)


## G

### `gen_factory`

```
            )
            enwiki_gen1 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
            insert_n = 0
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `get`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `get_conn`

```
            nonlocal got_exception
            infinity_obj = infinity_pool.get_conn()
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `get_database`

```
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `get_gt_list`

```
        @decorator
        def get_gt_list(infinity_obj):
            gt_res_list = []
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table(table_name)
            gt_table_obj = db_obj.ge...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `got`

```
        qu = queue.Queue()
        got_exception = False

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `got_exception`

```
        qu = queue.Queue()
        got_exception = False

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_data_dict`

```
            )
            gt_data_dict, _, _ = gt_res
            logging.info(f"part1 insert_n: {insert_n}, gt_data_dict: {gt_data_dict}")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_filename`

```
            os.makedirs(pickle_dir)
        gt_filename = f"{pickle_dir}/gt_res_list_{enwiki_size}.pkl"
        if os.path.exists(gt_filename):
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_i`

```
                if (id + 1) % (enwiki_size // test_num) == 0 or query_everytime:
                    gt_i = (id + 1) // (enwiki_size // test_num) - 1
...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_res`

```

            gt_res = (
                gt_table_obj.output(["id"])
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_res_list`

```
        def get_gt_list(infinity_obj):
            gt_res_list = []
            gt_table_name = "test_fulltext_gt"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_res_list_`

```
            os.makedirs(pickle_dir)
        gt_filename = f"{pickle_dir}/gt_res_list_{enwiki_size}.pkl"
        if os.path.exists(gt_filename):
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_table_name`

```
        table_name = "test_fulltext"
        gt_table_name = "test_fulltext_gt"
        matching_text = "American"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `gt_table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
                gt_table_name,
```

[↑ Back to docs](test_fulltext_py_docs.md)


## H

### `harmful`

```
            sample = [
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `hints`

```

            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently ...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## I

### `Ignore`

```
            db_obj = infinity_obj.get_database("default_db")
            db_obj.drop_table(gt_table_name, ConflictType.Ignore)

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `IndexInfo`

```
                "ft_index",
                index.IndexInfo("body", index.IndexType.FullText),
                ConflictType.Error,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `IndexType`

```
                "ft_index",
                index.IndexInfo("body", index.IndexType.FullText),
                ConflictType.Error,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `InfinityRunner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Insert`

```
            )
            # Insert small sample
            sample = [
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `import`

```
import queue
import time
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `index`

```
from infinity.common import ConflictType
from infinity import index
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `indexes`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_obj2`

```
            gt_table_obj = db_obj.get_table(gt_table_name)
            infinity_obj2 = infinity_pool.get_conn()
            db_obj2 = infinity_obj2.ge...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_pool`

```
        @decorator2
        def part2(infinity_pool):
            nonlocal got_exception
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_runner`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_runner_decorator_factory`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `infinity_runner_decorator_factory2`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `info`

```
            gt_data_dict, _, _ = gt_res
            logging.info(f"part1 insert_n: {insert_n}, gt_data_dict: {gt_data_dict}")

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `insert`

```
        matching_text = "American"
        search_after_insert = 2

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `insert_n`

```
            enwiki_gen1 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
            insert_n = 0
            for id, (title, date, body) in en...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `inserted`

```
            assert res.error_code == ErrorCode.OK
            logging.info(f"part1 inserted {enwiki_size} rows and created index")
            res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `int`

```
                {
                    "id": {"type": "int"},
                    "title": {"type": "varchar"},
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `isinstance`

```
            # Just assert we got some results and no exception.
            assert isinstance(data_dict, dict)

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `item`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## J

### `Just`

```
            data_dict, _, _ = res
            # Just assert we got some results and no exception.
            assert isinstance(data_dict, dict)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `join`

```

                t2.join()
            except Exception:
```

[↑ Back to docs](test_fulltext_py_docs.md)


## L

### `link`

```
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
        enwiki_path = "test/d...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `load`

```
            with open(gt_filename, "rb") as f:
                gt_res_list = pickle.load(f)
        else:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `logging`

```
import pickle
import logging

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `logic`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## M

### `makedirs`

```
        if not os.path.exists(pickle_dir):
            os.makedirs(pickle_dir)
        gt_filename = f"{pickle_dir}/gt_res_list_{enwiki_size}.pkl"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `mark`

```
class TestFullText:
    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `match_text`

```
                gt_table_obj.output(["id"])
                    .match_text(
                    fields="body",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `matching_text`

```
        gt_table_name = "test_fulltext_gt"
        matching_text = "American"
        search_after_insert = 2
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `multiple`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## N

### `None`

```
                    topn=10,
                    extra_options=None,
                )
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `new`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `next`

```
                    if it % 500 != 0:
                        res = next(enwiki_gen2, None)
                        if res is None:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `nonlocal`

```
        def work_func(table_obj, table_obj2, gt_table_obj):
            nonlocal cur_insert_n, qu, got_exception
            it = 0
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `not`

```
            it = 0
            while not got_exception:
                try:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `notify`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## O

### `open`

```
        if os.path.exists(gt_filename):
            with open(gt_filename, "rb") as f:
                gt_res_list = pickle.load(f)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `output`

```
            gt_res = (
                gt_table_obj.output(["id"])
                    .match_text(
```

[↑ Back to docs](test_fulltext_py_docs.md)


## P

### `Put`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `parametrize`

```
    @pytest.mark.slow
    @pytest.mark.parametrize(
        "config",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `parsing`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `part1_data_dict`

```
        matching_text = "American"
        part1_data_dict = None

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `part2`

```
        @decorator2
        def part2(infinity_pool):
            nonlocal got_exception
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `part2_data_dict`

```
            )
            part2_data_dict, _, _ = res
            logging.info(f"part2 data_dict: {part2_data_dict}")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `part3`

```
        @decorator
        def part3(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `pass`

```
if __name__ == "__main__":
    pass

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `path`

```
        # should add symbolic link in advance
        enwiki_path = "test/data/benchmark/enwiki/enwiki-10w.csv"
        enwiki_size = 10000
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `per`

```

            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `pickle`

```
from util import RtnThread
import pickle
import logging
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `pickle_dir`

```

        pickle_dir = "tmp"
        if not os.path.exists(pickle_dir):
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `pkl`

```
            os.makedirs(pickle_dir)
        gt_filename = f"{pickle_dir}/gt_res_list_{enwiki_size}.pkl"
        if os.path.exists(gt_filename):
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `put`

```
            gt_res = (
                gt_table_obj.output(["id"])
                    .match_text(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `pytest`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
```

[↑ Back to docs](test_fulltext_py_docs.md)


## Q

### `Query`

```

            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `Queue`

```
        enwiki_gen2 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
        qu = queue.Queue()
        got_exception = False
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `query_everytime`

```
            enwiki_gen2 = EnwikiGenerator.gen_factory(enwiki_path)(enwiki_size)
            query_everytime = False
            for id, (title, date, ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `querying`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `queue`

```
import queue
import time
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `quit`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## R

### `RtnThread`

```
from restart_util import *
from util import RtnThread
import pickle
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `raise`

```
                t2.join()
                raise
            finally:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `range`

```

            for i in range(test_num):
                bound = enwiki_size // test_num * (i + 1)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `realtime`

```

    def test_fulltext_realtime(self, infinity_runner: InfinityRunner):
        enwiki_path = "test/data/csv/enwiki_9999.csv"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `release_conn`

```
            finally:
                infinity_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `res`

```
from infinity.errors import ErrorCode
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `res1`

```
            # Create two fulltext indexes on same column
            res1 = table_obj.create_index(
                "ft_index",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `res2`

```
            assert res1.error_code == ErrorCode.OK
            res2 = table_obj.create_index(
                "ft_index2",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `restart_test`

```
        [
            "test/data/config/restart_test/test_fulltext/1.toml",
            "test/data/config/restart_test/test_fulltext/2.toml",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `restart_util`

```
from infinity.errors import ErrorCode
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `results`

```
            data_dict, _, _ = res
            # Just assert we got some results and no exception.
            assert isinstance(data_dict, dict)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `return`

```
            db_obj.drop_table(gt_table_name, ConflictType.Error)
            return gt_res_list

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `rid`

```
            ]
            for rid, body in sample:
                table_obj.insert([
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `rows`

```
            assert res.error_code == ErrorCode.OK
            logging.info(f"part1 inserted {enwiki_size} rows and created index")
            res = (
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `run`

```
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
from common import com...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## S

### `safety`

```
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
                (2, "Anarchism ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `same`

```
                            else:
                                logging.info("same")

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `sample`

```
            )
            # Insert small sample
            sample = [
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `search`

```
        matching_text = "American"
        search_after_insert = 2

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `search_after_insert`

```
        matching_text = "American"
        search_after_insert = 2

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `search_thread`

```

        def search_thread():
            nonlocal qu, got_exception
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `search_time`

```

                        search_time = time.time() + search_after_insert
                        qu.put((t1, gt_data_dict, search_time))
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `second`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `self`

```
    )
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `should`

```
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
        enwiki_path = "test/d...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `shutdown`

```
        decorator2 = infinity_runner_decorator_factory2(
            config, uri, infinity_runner, shutdown_out=True
        )
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `shutdown_out`

```
        decorator2 = infinity_runner_decorator_factory2(
            config, uri, infinity_runner, shutdown_out=True
        )
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `sleep`

```
                while time.time() < search_time:
                    time.sleep(0.1)
                if f is None:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `slow`

```
class TestFullText:
    @pytest.mark.slow
    @pytest.mark.parametrize(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `small`

```
            )
            # Insert small sample
            sample = [
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `social`

```
                (0, "American anarchism harmful chemical"),
                (1, "Chemical safety and social customs"),
                (2, "Anarchism ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `some`

```
            data_dict, _, _ = res
            # Just assert we got some results and no exception.
            assert isinstance(data_dict, dict)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `special`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `start`

```
from infinity.errors import ErrorCode
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `str`

```
    )
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `symbolic`

```
    def test_fulltext(self, infinity_runner: InfinityRunner, config: str):
        # should add symbolic link in advance
        enwiki_path = "test/d...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `syntax`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```

        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `TestFullText`

```

class TestFullText:
    @pytest.mark.slow
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `True`

```
        decorator2 = infinity_runner_decorator_factory2(
            config, uri, infinity_runner, shutdown_out=True
        )
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `t1`

```
        @decorator
        def part1(infinity_obj):
            db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `table_name`

```

        table_name = "test_fulltext"
        gt_table_name = "test_fulltext_gt"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            gt_table_obj = db_obj.create_table(
                gt_table_name,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `table_obj2`

```

        def work_func(table_obj, table_obj2, gt_table_obj):
            nonlocal cur_insert_n, qu, got_exception
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `target`

```

            t2 = RtnThread(target=search_thread)
            try:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test`

```
import time
import pytest
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory, infinity_runner_decorator_factory2
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_fulltext`

```
        [
            "test/data/config/restart_test/test_fulltext/1.toml",
            "test/data/config/restart_test/test_fulltext/2.toml",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_fulltext_gt`

```
        table_name = "test_fulltext"
        gt_table_name = "test_fulltext_gt"
        matching_text = "American"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_fulltext_multi_index`

```

    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same colum...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_fulltext_offline`

```

    def test_fulltext_offline(self, infinity_runner: InfinityRunner):
        # should add symbolic link in advance
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_fulltext_realtime`

```

    def test_fulltext_realtime(self, infinity_runner: InfinityRunner):
        enwiki_path = "test/data/csv/enwiki_9999.csv"
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `test_num`

```
        matching_text = "American"
        test_num = 100

```

[↑ Back to docs](test_fulltext_py_docs.md)

### `the`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `theory`

```
                (1, "Chemical safety and social customs"),
                (2, "Anarchism theory"),
            ]
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `thread`

```
                            logging.info("enwiki_gen2 end")
                            # Put a special item to notify search thread to quit
         ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `time`

```
import queue
import time
import pytest
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `timeout`

```
                try:
                    (f, gt_data_dict, search_time) = qu.get(timeout=1)
                except queue.Empty:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `title`

```
                    "id": {"type": "int"},
                    "title": {"type": "varchar"},
                    "date": {"type": "varchar"},
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `tmp`

```

        pickle_dir = "tmp"
        if not os.path.exists(pickle_dir):
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `to_result`

```
                )
                .to_result()
            )
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `toml`

```
        [
            "test/data/config/restart_test/test_fulltext/1.toml",
            "test/data/config/restart_test/test_fulltext/2.toml",
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `topn`

```
                    matching_text=matching_text,
                    topn=10,
                    extra_options=None,
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `true`

```
                "ft_index",
                index.IndexInfo("body", index.IndexType.FullText, {"realtime": "true"}),
                ConflictType.Erro...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `try`

```
            while not got_exception:
                try:
                    it += 1
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `twice`

```

            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently ...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `two`

```

            # Create two fulltext indexes on same column
            res1 = table_obj.create_index(
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `type`

```
                {
                    "id": {"type": "int"},
                    "title": {"type": "varchar"},
```

[↑ Back to docs](test_fulltext_py_docs.md)


## U

### `uninit`

```
                if f is None:
                    infinity_runner.uninit()
                    logging.info(f"shutdown infinity cur_insert_n: {cur_ins...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `uri`

```

        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `using`

```
    def test_fulltext_multi_index(self, infinity_runner: InfinityRunner):
        """Demonstrate querying multiple fulltext indexes on the same column...
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `util`

```
from infinity.errors import ErrorCode
from restart_util import *
from util import RtnThread
```

[↑ Back to docs](test_fulltext_py_docs.md)


## V

### `varchar`

```
                    "id": {"type": "int"},
                    "title": {"type": "varchar"},
                    "date": {"type": "varchar"},
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `variant`

```
            # Query using per-field index syntax (same column twice with different index hints)
            # Boost second index variant differently t...
```

[↑ Back to docs](test_fulltext_py_docs.md)


## W

### `while`

```
            it = 0
            while not got_exception:
                try:
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `with`

```
        if os.path.exists(gt_filename):
            with open(gt_filename, "rb") as f:
                gt_res_list = pickle.load(f)
```

[↑ Back to docs](test_fulltext_py_docs.md)

### `work_func`

```

        def work_func(table_obj, table_obj2, gt_table_obj):
            nonlocal cur_insert_n, qu, got_exception
```

[↑ Back to docs](test_fulltext_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
