# Keywords Index: test_index.py

**Source:** `python/test_pysdk/test_index.py`
**Total Keywords:** 303

---


## A

### `ANALYZER`

```
                                                   index.IndexType.FullText,
                                                   {"ANALYZER": "segmenta...
```

[↑ Back to docs](test_index_py_docs.md)

### `ANALYZER_NOT_FOUND`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.ANALYZER_NOT_FOUND

```

[↑ Back to docs](test_index_py_docs.md)

### `Add`

```

    # TODO: Add ConflictType::Replace
    @pytest.mark.parametrize("conflict_type", [pytest.param(ConflictType.Error),
```

[↑ Back to docs](test_index_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_index_py_docs.md)

### `analyzer`

```
                             indirect=True)
    def test_fulltext_match_with_invalid_analyzer(self, check_data, suffix):
        db_obj = self.infinit...
```

[↑ Back to docs](test_index_py_docs.md)

### `and`

```
import infinity.index as index
import pandas
import pytest
```

[↑ Back to docs](test_index_py_docs.md)

### `append`

```
            for i in range(len(data["doctitle"])):
                value.append({"doctitle": data["doctitle"][i],
                              "docda...
```

[↑ Back to docs](test_index_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INDEX_NOT_EXIST

```

[↑ Back to docs](test_index_py_docs.md)

### `assert`

```
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_o...
```

[↑ Back to docs](test_index_py_docs.md)


## B

### `BLOCK_SIZE`

```
                                                         index.IndexType.BMP,
                                                         {"BLOCK_SIZE": ...
```

[↑ Back to docs](test_index_py_docs.md)

### `BMP`

```
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
    def test_create_index_BMP(self, block_size, compress_type, suffix):
        db...
```

[↑ Back to docs](test_index_py_docs.md)

### `BlockEntry`

```

        # Create 99*300/8192 = 3.6 BlockEntry to test MemIndexRecover and OptimizeIndex
        for it in range(300):
```

[↑ Back to docs](test_index_py_docs.md)

### `Bmp`

```

        # CREATE INDEX idx1 ON test_bmp (col2) USING Bmp WITH (block_size = 16, compress_type = compress);
        res = table_obj.create_index("idx1...
```

[↑ Back to docs](test_index_py_docs.md)

### `block_size`

```

    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
```

[↑ Back to docs](test_index_py_docs.md)

### `body`

```
    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
        db_obj = self.infinity_obj.g...
```

[↑ Back to docs](test_index_py_docs.md)

### `body2`

```
            "doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "varchar"},
            "body2": {"type": "varchar", "de...
```

[↑ Back to docs](test_index_py_docs.md)

### `body2_index`

```
            assert res.error_code == ErrorCode.OK
            res = table_obj.create_index("body2_index",
                                         ind...
```

[↑ Back to docs](test_index_py_docs.md)

### `body_index`

```
        }, ConflictType.Error)
        res = table_obj.create_index("body_index",
                                     index.IndexInfo("body",
```

[↑ Back to docs](test_index_py_docs.md)

### `bool`

```
                                       "float", "float32", "double", "float64",
                                       "varchar", "bool", "vector, 3, ...
```

[↑ Back to docs](test_index_py_docs.md)


## C

### `COMPRESS`

```
                                                         index.IndexType.BMP,
                                                         {"BLOCK_SIZE": ...
```

[↑ Back to docs](test_index_py_docs.md)

### `COMPRESS_TYPE`

```
                                                         index.IndexType.BMP,
                                                         {"BLOCK_SIZE": ...
```

[↑ Back to docs](test_index_py_docs.md)

### `CREATE`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `Check`

```

        # Check if highlight work
        res, extra_result = table_obj.output(["doctitle", "docdate", "body", "_row_id", "_score"]).highlight(
```

[↑ Back to docs](test_index_py_docs.md)

### `ConflictType`

```
from common import common_index
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_index_py_docs.md)

### `Create`

```

        # Create 99*300/8192 = 3.6 BlockEntry to test MemIndexRecover and OptimizeIndex
        for it in range(300):
```

[↑ Back to docs](test_index_py_docs.md)

### `centroids_count`

```
        (1, False), (2.2, False), ([1, 2], False), ("$#%dfva", False), ((1, 2), False), ({"1": 2}, False),
        ({"centroids_count": "128", "metric...
```

[↑ Back to docs](test_index_py_docs.md)

### `check_data`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_9.csv", "data_dir": common_values.TEST_TMP_DIR, }],
                             in...
```

[↑ Back to docs](test_index_py_docs.md)

### `chemical`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_index_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_index_py_docs.md)

### `col1`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `col2`

```
        table_obj = db_obj.create_table(
            "test_bmp" + suffix, {"col1": {"type": "int"}, "col2": {"type": "sparse,30000,float,int16"}},
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `column_name`

```

    @pytest.mark.parametrize("column_name",
                             [(1, False), (2.2, False), ((1, 2), False), ([1, 2, 3], False), ("c1", True)...
```

[↑ Back to docs](test_index_py_docs.md)

### `column_names`

```
        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + fi...
```

[↑ Back to docs](test_index_py_docs.md)

### `comment`

```
    ])
    def test_create_index_with_comment(self, index_type, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `common`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_index_py_docs.md)

### `common_index`

```
from common import common_values
from common import common_index
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_index_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_index_py_docs.md)

### `compress`

```
    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
    def test_create_index_BMP...
```

[↑ Back to docs](test_index_py_docs.md)

### `compress_type`

```
    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
    def test_create_index_BMP...
```

[↑ Back to docs](test_index_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_index_py_docs.md)

### `conflict_type`

```

    @pytest.mark.parametrize("conflict_type", [ConflictType.Ignore,
                                               ConflictType.Error,
```

[↑ Back to docs](test_index_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_index_py_docs.md)

### `convert`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)

### `create`

```

    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `create_index`

```

    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("test_index_ivf" + suffix, {
            "c1": {"type": "vector,...
```

[↑ Back to docs](test_index_py_docs.md)

### `created`

```
        assert table_obj is not None
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) a...
```

[↑ Back to docs](test_index_py_docs.md)

### `csv`

```
    ])
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_import_data_create_index(self, index_type, file_format, suffix):
```

[↑ Back to docs](test_index_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_index_py_docs.md)


## D

### `DUPLICATE_INDEX_NAME`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.DUPLICATE_INDEX_NAME

```

[↑ Back to docs](test_index_py_docs.md)

### `data`

```

TEST_DATA_DIR = "/test/data/"

```

[↑ Back to docs](test_index_py_docs.md)

### `data_dir`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_9.csv", "data_dir": common_values.TEST_TMP_DIR, }],
                             in...
```

[↑ Back to docs](test_index_py_docs.md)

### `db_obj`

```
    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index...
```

[↑ Back to docs](test_index_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_index_py_docs.md)

### `default`

```
    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index...
```

[↑ Back to docs](test_index_py_docs.md)

### `default_db`

```
    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index...
```

[↑ Back to docs](test_index_py_docs.md)

### `delete`

```

    def test_create_index_on_deleted_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `delimiter`

```
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + file_format + "/enwiki_99." + file_format,
                             delimiter="\t",
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `dfva`

```
        ([1, 2], False),
        ("$#%dfva", False),
        ((1, 2), False),
```

[↑ Back to docs](test_index_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_index_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_index_py_docs.md)

### `docdate`

```
            "test_index_fulltext" + suffix, {
                "doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "varch...
```

[↑ Back to docs](test_index_py_docs.md)

### `doctitle`

```
            "test_index_fulltext" + suffix, {
                "doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "varch...
```

[↑ Back to docs](test_index_py_docs.md)

### `double`

```
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "float32",...
```

[↑ Back to docs](test_index_py_docs.md)

### `drop`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `drop_index`

```

        res = table_obj.drop_index("my_index", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_index_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `dropped`

```
        assert res.error_code == ErrorCode.OK
        # fulltext search when index is dropped: expect error
        with pytest.raises(InfinityExcepti...
```

[↑ Back to docs](test_index_py_docs.md)

### `dump_index`

```

    def test_dump_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)


## E

### `EF_CONSTRUCTION`

```
                                                             "m": "16",
                                                             "EF_CONSTRUCTION"...
```

[↑ Back to docs](test_index_py_docs.md)

### `EMVB`

```
    def test_create_index_emvb(self, suffix):
        # CREATE INDEX idx_emvb ON t(c2) USING EMVB;
        db_obj = self.infinity_obj.get_database("de...
```

[↑ Back to docs](test_index_py_docs.md)

### `Embedding`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)

### `Error`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_py_docs.md)

### `Exception`

```
from common import common_index
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_index_py_docs.md)

### `ef_construction`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `elif`

```
            assert res.error_code == ErrorCode.OK
        elif index_type == common_index.IndexType.Hnsw:
            table_obj = db_obj.create_table(
```

[↑ Back to docs](test_index_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_index_py_docs.md)

### `embedding_data`

```
        # insert data
        embedding_data = [i for i in range(128)]
        value = [{"c1": embedding_data} for _ in range(1024)]
```

[↑ Back to docs](test_index_py_docs.md)

### `encode`

```
                                                       "metric": "l2",
                                                       "encode": "lvq"
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `enwiki`

```
    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
        db_obj = self.infinity_obj.g...
```

[↑ Back to docs](test_index_py_docs.md)

### `enwiki_9`

```
        column_names = ["doctitle", "docdate", "body"]
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + file_format + "/enwiki_99." + file_f...
```

[↑ Back to docs](test_index_py_docs.md)

### `enwiki_99`

```
        column_names = ["doctitle", "docdate", "body"]
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + file_format + "/enwiki_99." + file_f...
```

[↑ Back to docs](test_index_py_docs.md)

### `error`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_o...
```

[↑ Back to docs](test_index_py_docs.md)

### `errors`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_py_docs.md)

### `existent`

```

        # drop non-existent index

```

[↑ Back to docs](test_index_py_docs.md)

### `expect`

```
        assert table_obj is not None
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) a...
```

[↑ Back to docs](test_index_py_docs.md)

### `extra_result`

```
        # fulltext search when index is created: expect success
        res, extra_result = table_obj.output(["doctitle", "_score"]).match_text("body^...
```

[↑ Back to docs](test_index_py_docs.md)


## F

### `FULLTEXT`

```
    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
        db_obj = self.infinity_obj.g...
```

[↑ Back to docs](test_index_py_docs.md)

### `False`

```
    @pytest.mark.parametrize("column_name",
                             [(1, False), (2.2, False), ((1, 2), False), ([1, 2, 3], False), ("c1", True)]...
```

[↑ Back to docs](test_index_py_docs.md)

### `FullText`

```
                                     index.IndexInfo("body",
                                                     index.IndexType.FullText),
         ...
```

[↑ Back to docs](test_index_py_docs.md)

### `file_format`

```
    ])
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_import_data_create_index(self, index_type, file_format, suffix):
```

[↑ Back to docs](test_index_py_docs.md)

### `file_name`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_9.csv", "data_dir": common_values.TEST_TMP_DIR, }],
                             in...
```

[↑ Back to docs](test_index_py_docs.md)

### `find`

```
        for body in res["body"].to_list():
            assert body.find("<em>") != -1
        print(res)
```

[↑ Back to docs](test_index_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_index_py_docs.md)

### `float`

```
        table_obj = db_obj.create_table("test_index_ivf" + suffix, {
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        ass...
```

[↑ Back to docs](test_index_py_docs.md)

### `float32`

```
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "float32",...
```

[↑ Back to docs](test_index_py_docs.md)

### `float64`

```
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "float32",...
```

[↑ Back to docs](test_index_py_docs.md)

### `for`

```
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        values = [{"c1": [1.1 for _ in range(1024)]}]
        table_obj.insert(v...
```

[↑ Back to docs](test_index_py_docs.md)

### `from`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_index_py_docs.md)

### `ft_index`

```
    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
        db_obj = self.infinity_obj.g...
```

[↑ Back to docs](test_index_py_docs.md)

### `fulltext`

```

    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
```

[↑ Back to docs](test_index_py_docs.md)


## G

### `get_database`

```
    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index...
```

[↑ Back to docs](test_index_py_docs.md)

### `getcwd`

```

        table_obj.import_data(os.getcwd() + TEST_DATA_DIR +
                              file_format + "/pysdk_test." + file_format)
```

[↑ Back to docs](test_index_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_index_py_docs.md)


## H

### `Hnsw`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `hamming`

```

    @pytest.mark.parametrize("index_distance_type", ["hamming"])
    def test_unsupported_vector_index(self, index_distance_type, suffix):
```

[↑ Back to docs](test_index_py_docs.md)

### `harmful`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)

### `header`

```
                             delimiter="\t",
                             header=None,
                             names=column_names)
```

[↑ Back to docs](test_index_py_docs.md)

### `hello`

```
        assert res.error_code == ErrorCode.OK
        table_obj.insert([{"c1": 1, "body": "hello"}])
        res = table_obj.create_index("my_index_2"...
```

[↑ Back to docs](test_index_py_docs.md)

### `highlight`

```

        # Check if highlight work
        res, extra_result = table_obj.output(["doctitle", "docdate", "body", "_row_id", "_score"]).highlight(
```

[↑ Back to docs](test_index_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_index_py_docs.md)


## I

### `INDEX`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `INDEX_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INDEX_NOT_EXIST

```

[↑ Back to docs](test_index_py_docs.md)

### `INVALID_CONFLICT_TYPE`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[0] == ErrorCode.INVALID_C...
```

[↑ Back to docs](test_index_py_docs.md)

### `INVALID_CREATE_OPTION`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[0] == ErrorCode.INVALID_C...
```

[↑ Back to docs](test_index_py_docs.md)

### `INVALID_DROP_OPTION`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.INVALID_CONFLICT_TYPE or e.value.args[0] == ErrorCode.INVALID_D...
```

[↑ Back to docs](test_index_py_docs.md)

### `INVALID_INDEX_DEFINITION`

```
        # (index.IndexType.IVFFlat, True),
        (common_index.IndexType.FullText, False, ErrorCode.INVALID_INDEX_DEFINITION)
    ])
```

[↑ Back to docs](test_index_py_docs.md)

### `INVALID_INDEX_PARAM`

```
    @pytest.mark.parametrize("index_type", [
        (common_index.IndexType.Hnsw, False, ErrorCode.INVALID_INDEX_PARAM),
        # (index.IndexType.I...
```

[↑ Back to docs](test_index_py_docs.md)

### `IVF`

```

    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `IVFFlat`

```
        (common_index.IndexType.Hnsw, False),
        # (index.IndexType.IVFFlat, False)
    ])
```

[↑ Back to docs](test_index_py_docs.md)

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `IndexInfo`

```
        res = table_obj.create_index("my_index",
                                     index.IndexInfo("c1",
                                          ...
```

[↑ Back to docs](test_index_py_docs.md)

### `IndexType`

```
                                     index.IndexInfo("c1",
                                                     index.IndexType.IVF,
                 ...
```

[↑ Back to docs](test_index_py_docs.md)

### `InfinityException`

```
from common import common_index
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_index_py_docs.md)

### `idx1`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `idx_emvb`

```
    def test_create_index_emvb(self, suffix):
        # CREATE INDEX idx_emvb ON t(c2) USING EMVB;
        db_obj = self.infinity_obj.get_database("de...
```

[↑ Back to docs](test_index_py_docs.md)

### `idx_secondary`

```
    def test_create_index_secondary(self, suffix):
        # CREATE INDEX idx_secondary ON t(c1);
        db_obj = self.infinity_obj.get_database("def...
```

[↑ Back to docs](test_index_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_index_py_docs.md)

### `import_data`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_import_data_create_index(self, index_type, file_format, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_index_py_docs.md)

### `index`

```
import time
import infinity.index as index
import pandas
```

[↑ Back to docs](test_index_py_docs.md)

### `index_comment`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_comment" + suffix, ConflictType.Ignore)
    ...
```

[↑ Back to docs](test_index_py_docs.md)

### `index_distance_type`

```

    @pytest.mark.parametrize("index_distance_type",
                             ["l2", "ip"])
```

[↑ Back to docs](test_index_py_docs.md)

### `index_info`

```
            with pytest.raises(Exception):
                index_info = index.IndexInfo(column_name[0], index_type[0], params[0])
                tabl...
```

[↑ Back to docs](test_index_py_docs.md)

### `index_type`

```
                             [(1, False), (2.2, False), ((1, 2), False), ([1, 2, 3], False), ("c1", True)])
    @pytest.mark.parametrize("index_type",...
```

[↑ Back to docs](test_index_py_docs.md)

### `indirect`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_9.csv", "data_dir": common_values.TEST_TMP_DIR, }],
                             ind...
```

[↑ Back to docs](test_index_py_docs.md)

### `infinity`

```
import os
import infinity
import time
```

[↑ Back to docs](test_index_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_index_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_index_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_index_py_docs.md)

### `int`

```
        table_obj = db_obj.create_table(
            "test_bmp" + suffix, {"col1": {"type": "int"}, "col2": {"type": "sparse,30000,float,int16"}},
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `int16`

```
        table_obj = db_obj.create_table(
            "test_bmp" + suffix, {"col1": {"type": "int"}, "col2": {"type": "sparse,30000,float,int16"}},
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `int32`

```
    ])
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "fl...
```

[↑ Back to docs](test_index_py_docs.md)

### `int64`

```
    ])
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "fl...
```

[↑ Back to docs](test_index_py_docs.md)

### `int8`

```
    ])
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "fl...
```

[↑ Back to docs](test_index_py_docs.md)

### `integer`

```
    ])
    @pytest.mark.parametrize("types", ["int", "int8", "int16", "int32", "int64", "integer",
                                       "float", "fl...
```

[↑ Back to docs](test_index_py_docs.md)

### `is_empty`

```
            "body^5", "harmful chemical", 3).to_pl()
        assert not res.is_empty()
        print(res)
```

[↑ Back to docs](test_index_py_docs.md)

### `items`

```
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}

```

[↑ Back to docs](test_index_py_docs.md)


## K

### `key`

```
                             names=column_names)
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_index_py_docs.md)


## L

### `len`

```
            value = []
            for i in range(len(data["doctitle"])):
                value.append({"doctitle": data["doctitle"][i],
```

[↑ Back to docs](test_index_py_docs.md)

### `list`

```

        res = table_obj.list_indexes()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_index_py_docs.md)

### `list_indexes`

```

        res = table_obj.list_indexes()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_index_py_docs.md)

### `lower_name_index`

```
        upper_name_index = "MY_INDEX"
        lower_name_index = "my_index"
        res = table_obj.create_index(upper_name_index,
```

[↑ Back to docs](test_index_py_docs.md)

### `lvq`

```
                                                       "metric": "l2",
                                                       "encode": "lvq"
        ...
```

[↑ Back to docs](test_index_py_docs.md)


## M

### `METRIC`

```
                                                         index.IndexType.IVF,
                                                         {"METRIC": "l2"...
```

[↑ Back to docs](test_index_py_docs.md)

### `MY_INDEX`

```

        upper_name_index = "MY_INDEX"
        lower_name_index = "my_index"
```

[↑ Back to docs](test_index_py_docs.md)

### `MemIndexRecover`

```

        # Create 99*300/8192 = 3.6 BlockEntry to test MemIndexRecover and OptimizeIndex
        for it in range(300):
```

[↑ Back to docs](test_index_py_docs.md)

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_index_py_docs.md)

### `match_text`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)

### `metric`

```
                                                     index.IndexType.IVF,
                                                     {"metric": "l2"}),
    ...
```

[↑ Back to docs](test_index_py_docs.md)

### `my_index`

```

        res = table_obj.create_index("my_index",
                                     index.IndexInfo("c1",
```

[↑ Back to docs](test_index_py_docs.md)

### `my_index_1`

```
        assert table_obj is not None
        res = table_obj.create_index("my_index_1",
                                     index.IndexInfo("c1",
```

[↑ Back to docs](test_index_py_docs.md)

### `my_index_2`

```
        table_obj.insert([{"c1": 1, "body": "hello"}])
        res = table_obj.create_index("my_index_2",
                                     index.I...
```

[↑ Back to docs](test_index_py_docs.md)


## N

### `None`

```
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_index_py_docs.md)

### `Not`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)

### `names`

```
        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + fi...
```

[↑ Back to docs](test_index_py_docs.md)

### `non`

```

        # drop non-existent index

```

[↑ Back to docs](test_index_py_docs.md)

### `none`

```

        # drop none existent index
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_index_py_docs.md)

### `none_index`

```
        with pytest.raises(InfinityException) as e:
            table_obj.drop_index("none_index")

```

[↑ Back to docs](test_index_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_index_py_docs.md)


## O

### `OptimizeIndex`

```

        # Create 99*300/8192 = 3.6 BlockEntry to test MemIndexRecover and OptimizeIndex
        for it in range(300):
```

[↑ Back to docs](test_index_py_docs.md)

### `offline`

```
    @pytest.mark.slow
    @pytest.mark.parametrize("offline", [False, True])
    @pytest.mark.parametrize("file_format", ["csv"])
```

[↑ Back to docs](test_index_py_docs.md)

### `optimize`

```
        else:
            table_obj.optimize()
            table_obj.optimize()
```

[↑ Back to docs](test_index_py_docs.md)

### `output`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)


## P

### `PQ_SUBSPACE_BITS`

```
                                                         index.IndexType.EMVB,
                                                         {"PQ_SUBSPACE_...
```

[↑ Back to docs](test_index_py_docs.md)

### `PQ_SUBSPACE_NUM`

```
                                                         index.IndexType.EMVB,
                                                         {"PQ_SUBSPACE_...
```

[↑ Back to docs](test_index_py_docs.md)

### `pandas`

```
import infinity.index as index
import pandas
import pytest
```

[↑ Back to docs](test_index_py_docs.md)

### `param`

```

    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
```

[↑ Back to docs](test_index_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
```

[↑ Back to docs](test_index_py_docs.md)

### `params`

```
    ])
    @pytest.mark.parametrize("params", [
        (1, False), (2.2, False), ([1, 2], False), ("$#%dfva", False), ((1, 2), False), ({"1": 2}, Fal...
```

[↑ Back to docs](test_index_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_index_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_index_py_docs.md)

### `pq_subspace_bits`

```
                                                     index.IndexType.EMVB,
                                                     {"pq_subspace_num": "3...
```

[↑ Back to docs](test_index_py_docs.md)

### `pq_subspace_num`

```
                                                     index.IndexType.EMVB,
                                                     {"pq_subspace_num": "3...
```

[↑ Back to docs](test_index_py_docs.md)

### `prepare`

```
    def test_insert_data_fulltext_index_search(self, file_format, suffix):
        # prepare data for insert
        column_names = ["doctitle", "docd...
```

[↑ Back to docs](test_index_py_docs.md)

### `print`

```
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).to_pl()
        print(e)
        res = table_obj.crea...
```

[↑ Back to docs](test_index_py_docs.md)

### `pysdk_test`

```
        table_obj.import_data(os.getcwd() + TEST_DATA_DIR +
                              file_format + "/pysdk_test." + file_format)
        if (inde...
```

[↑ Back to docs](test_index_py_docs.md)

### `pytest`

```
import pandas
import pytest
from common import common_values
```

[↑ Back to docs](test_index_py_docs.md)


## R

### `Replace`

```
                                               ConflictType.Error,
                                               #    ConflictType.Replace,
         ...
```

[↑ Back to docs](test_index_py_docs.md)

### `raises`

```
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) as e:
            table_obj.output(["d...
```

[↑ Back to docs](test_index_py_docs.md)

### `range`

```
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        values = [{"c1": [1.1 for _ in range(1024)]}]
        table_obj.insert(v...
```

[↑ Back to docs](test_index_py_docs.md)

### `raww`

```
    @pytest.mark.parametrize("block_size", [8, 128])
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
    def test_create_index_BMP...
```

[↑ Back to docs](test_index_py_docs.md)

### `read_csv`

```
        column_names = ["doctitle", "docdate", "body"]
        df = pandas.read_csv(os.getcwd() + TEST_DATA_DIR + file_format + "/enwiki_99." + file_f...
```

[↑ Back to docs](test_index_py_docs.md)

### `reason`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_index_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_index_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_index_py_docs.md)


## S

### `STANDARD`

```
                                                         index.IndexType.FullText,
                                                         {"ANALYZER...
```

[↑ Back to docs](test_index_py_docs.md)

### `Secondary`

```
                                     index.IndexInfo("c1",
                                                     index.IndexType.Secondary),
          ...
```

[↑ Back to docs](test_index_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_index_py_docs.md)

### `search`

```
        assert table_obj is not None
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) a...
```

[↑ Back to docs](test_index_py_docs.md)

### `segmentation`

```
                                                   index.IndexType.FullText,
                                                   {"ANALYZER": "segmenta...
```

[↑ Back to docs](test_index_py_docs.md)

### `self`

```

    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_index_py_docs.md)

### `show_index`

```

    def test_create_index_show_index(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `skip`

```

    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
```

[↑ Back to docs](test_index_py_docs.md)

### `sleep`

```
            table_obj.insert(value)
        time.sleep(5)
        res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).m...
```

[↑ Back to docs](test_index_py_docs.md)

### `slow`

```

    @pytest.mark.slow
    @pytest.mark.parametrize("offline", [False, True])
```

[↑ Back to docs](test_index_py_docs.md)

### `sparse`

```
        table_obj = db_obj.create_table(
            "test_bmp" + suffix, {"col1": {"type": "int"}, "col2": {"type": "sparse,30000,float,int16"}},
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `standard`

```
                                                         index.IndexType.FullText,
                                                         {"analyzer...
```

[↑ Back to docs](test_index_py_docs.md)

### `str`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `string`

```
    @pytest.mark.parametrize("conflict_type", [pytest.param(1.1),
                                               pytest.param("#@$@!%string"),
       ...
```

[↑ Back to docs](test_index_py_docs.md)

### `success`

```
        assert res.error_code == ErrorCode.OK
        # fulltext search when index is created: expect success
        res, extra_result = table_obj.ou...
```

[↑ Back to docs](test_index_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_index_py_docs.md)

### `support`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_index_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.TABLE_NOT_EXIST

```

[↑ Back to docs](test_index_py_docs.md)

### `TEST_DATA_DIR`

```

TEST_DATA_DIR = "/test/data/"

```

[↑ Back to docs](test_index_py_docs.md)

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_index_py_docs.md)

### `TEST_TMP_DIR`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_9.csv", "data_dir": common_values.TEST_TMP_DIR, }],
                             in...
```

[↑ Back to docs](test_index_py_docs.md)

### `TODO`

```

    # TODO: Add ConflictType::Replace
    @pytest.mark.parametrize("conflict_type", [pytest.param(ConflictType.Error),
```

[↑ Back to docs](test_index_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:

```

[↑ Back to docs](test_index_py_docs.md)

### `True`

```
    @pytest.mark.parametrize("column_name",
                             [(1, False), (2.2, False), ((1, 2), False), ([1, 2, 3], False), ("c1", True)]...
```

[↑ Back to docs](test_index_py_docs.md)

### `table_obj`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("test_index_ivf" + suffix, {
            "c1": {"type": "vector,...
```

[↑ Back to docs](test_index_py_docs.md)

### `tensor`

```
            "test_index_emvb" + suffix, {
                "c1": {"type": "int"}, "c2": {"type": "tensor, 128, float"}
            }, ConflictType.Erro...
```

[↑ Back to docs](test_index_py_docs.md)

### `test`

```
import pandas
import pytest
from common import common_values
```

[↑ Back to docs](test_index_py_docs.md)

### `test_bmp`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_bmp" + suffix, ConflictType.Ignore)
        assert...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_created_index`

```

    def test_create_created_index(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_drop_different_fulltext_index_invalid_options`

```
                                       "varchar", "bool", "vector, 3, float"])
    def test_create_drop_different_fulltext_index_invalid_options(self,...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_drop_index_invalid_options`

```
        res = db_obj.drop_table(
            "test_create_drop_index_invalid_options" + suffix, ConflictType.Ignore)
        assert res.error_code == ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_drop_vector_index_invalid_options`

```
    @pytest.mark.parametrize("types", ["vector, 3, float"])
    def test_create_drop_vector_index_invalid_options(self, column_name, index_type, param...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_duplicated_index_with_invalid_options`

```
                                               ])
    def test_create_duplicated_index_with_invalid_options(self, conflict_type, suffix):
        db_o...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_duplicated_index_with_valid_error_options`

```
                                               ])
    def test_create_duplicated_index_with_valid_error_options(self, conflict_type, suffix):
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_duplicated_index_with_valid_options`

```
                                               0])
    def test_create_duplicated_index_with_valid_options(self, conflict_type, suffix):
        db_ob...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_BMP`

```
    @pytest.mark.parametrize("compress_type", ["compress", "raww"])
    def test_create_index_BMP(self, block_size, compress_type, suffix):
        db...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_HNSW`

```

    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50,...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_IVF`

```

    def test_create_index_IVF(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_emvb`

```

    def test_create_index_emvb(self, suffix):
        # CREATE INDEX idx_emvb ON t(c2) USING EMVB;
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_fulltext`

```

    def test_create_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_import_data`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_create_index_import_data(self, index_type, file_format, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_on_deleted_table`

```

    def test_create_index_on_deleted_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_on_different_type_of_column`

```
    ])
    def test_create_index_on_different_type_of_column(self, types, index_type, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_on_dropped_table`

```

    def test_create_index_on_dropped_table(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_on_update_table`

```
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, suffix):
        db_obj...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_secondary`

```

    def test_create_index_secondary(self, suffix):
        # CREATE INDEX idx_secondary ON t(c1);
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_show_index`

```

    def test_create_index_show_index(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_with_comment`

```
    ])
    def test_create_index_with_comment(self, index_type, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_with_converse_param_name`

```
    ])
    def test_create_index_with_converse_param_name(self, index_type, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_with_converse_param_value`

```
    ])
    def test_create_index_with_converse_param_value(self, index_type, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_with_invalid_options`

```
                                               ])
    def test_create_index_with_invalid_options(self, conflict_type, suffix):
        db_obj = self.i...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_index_with_valid_options`

```
                                               ])
    def test_create_index_with_valid_options(self, conflict_type, suffix):
        db_obj = self.inf...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_upper_name_index`

```

    def test_create_upper_name_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_create_vector_index_import_data`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_create_vector_index_import_data(self, index_type, file_format, suffix):
        # co...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_drop_index_fulltext`

```

    def test_drop_index_fulltext(self, suffix):
        # CREATE INDEX ft_index ON enwiki(body) USING FULLTEXT;
```

[↑ Back to docs](test_index_py_docs.md)

### `test_drop_index_show_index`

```

    def test_drop_index_show_index(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_drop_index_with_invalid_options`

```
                                               ])
    def test_drop_index_with_invalid_options(self, conflict_type, suffix):
        db_obj = self.inf...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_drop_index_with_valid_options`

```
                                               1])
    def test_drop_index_with_valid_options(self, conflict_type, suffix):
        db_obj = self.infi...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_drop_non_existent_index`

```

    def test_drop_non_existent_index(self, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_dump_index`

```

    def test_dump_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `test_empty_fulltext_index`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_empty_fulltext_index(self, file_format, suffix, offline):
        # prepare data for...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_fulltext_match_with_invalid_analyzer`

```
                             indirect=True)
    def test_fulltext_match_with_invalid_analyzer(self, check_data, suffix):
        db_obj = self.infinit...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_hnsw`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_import_data_create_index`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_import_data_create_index(self, index_type, file_format, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_comment`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_comment" + suffix, ConflictType.Ignore)
    ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_emvb`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_emvb" + suffix, ConflictType.Ignore)
       ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_fulltext`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_fulltext" + suffix, ConflictType.Ignore)
   ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_fulltext_drop`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_fulltext_drop" + suffix, ConflictType.Ignore...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_hnsw`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_hnsw" + suffix, ConflictType.Ignore)
       ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_ivf`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_ivf" + suffix, ConflictType.Ignore)
        ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_index_secondary`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_index_secondary" + suffix, ConflictType.Ignore)
  ...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_insert_data_create_index`

```
    ])
    def test_insert_data_create_index(self, index_type, suffix):
        # connect
```

[↑ Back to docs](test_index_py_docs.md)

### `test_insert_data_fulltext_index_search`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_insert_data_fulltext_index_search(self, file_format, suffix):
        # prepare data...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_supported_vector_index`

```
                             ["l2", "ip"])
    def test_supported_vector_index(self, index_distance_type, suffix):
        db_obj = self.infinity_obj....
```

[↑ Back to docs](test_index_py_docs.md)

### `test_unsupported_vector_index`

```
    @pytest.mark.parametrize("index_distance_type", ["hamming"])
    def test_unsupported_vector_index(self, index_distance_type, suffix):
        db_...
```

[↑ Back to docs](test_index_py_docs.md)

### `test_upper_name_index`

```
        db_obj = self.infinity_obj.get_database("default_db")
        res = db_obj.drop_table("test_upper_name_index" + suffix, ConflictType.Ignore)
 ...
```

[↑ Back to docs](test_index_py_docs.md)

### `time`

```
import infinity
import time
import infinity.index as index
```

[↑ Back to docs](test_index_py_docs.md)

### `to_dict`

```
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}

```

[↑ Back to docs](test_index_py_docs.md)

### `to_list`

```
        assert not res.is_empty()
        for body in res["body"].to_list():
            assert body.find("<em>") != -1
```

[↑ Back to docs](test_index_py_docs.md)

### `to_pl`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table("test_index_ivf" + suffix, {
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        ass...
```

[↑ Back to docs](test_index_py_docs.md)

### `types`

```
    ])
    @pytest.mark.parametrize("types", ["vector, 3, float"])
    def test_create_drop_vector_index_invalid_options(self, column_name, index_type...
```

[↑ Back to docs](test_index_py_docs.md)


## U

### `USING`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `update`

```
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, suffix):
        db_obj...
```

[↑ Back to docs](test_index_py_docs.md)

### `upper_name_index`

```

    def test_create_upper_name_index(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_index_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_index_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_index_py_docs.md)


## V

### `value`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_index_py_docs.md)

### `values`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_index_py_docs.md)

### `varchar`

```
            "test_index_fulltext" + suffix, {
                "doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "varch...
```

[↑ Back to docs](test_index_py_docs.md)

### `vector`

```
        table_obj = db_obj.create_table("test_index_ivf" + suffix, {
            "c1": {"type": "vector,1024,float"}}, ConflictType.Error)
        ass...
```

[↑ Back to docs](test_index_py_docs.md)


## W

### `WITH`

```
    def test_create_index_HNSW(self, suffix):
        # CREATE INDEX idx1 ON test_hnsw (col1) USING Hnsw WITH (M = 16, ef_construction = 50, ef = 50, ...
```

[↑ Back to docs](test_index_py_docs.md)

### `when`

```
        assert table_obj is not None
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) a...
```

[↑ Back to docs](test_index_py_docs.md)

### `with`

```
        # fulltext search when index is not created: expect error
        with pytest.raises(InfinityException) as e:
            table_obj.output(["d...
```

[↑ Back to docs](test_index_py_docs.md)

### `work`

```

        # Check if highlight work
        res, extra_result = table_obj.output(["doctitle", "docdate", "body", "_row_id", "_score"]).highlight(
```

[↑ Back to docs](test_index_py_docs.md)

### `world`

```
        assert res.error_code == ErrorCode.OK
        table_obj.insert([{"c1": 2, "body": "world"}])

```

[↑ Back to docs](test_index_py_docs.md)


## X

### `xfail`

```
    @pytest.mark.skip
    @pytest.mark.xfail(reason="Not support to convert Embedding to Embedding")
    def test_create_index_on_update_table(self, s...
```

[↑ Back to docs](test_index_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_index_py_docs.md)


## _

### `_row_id`

```
        time.sleep(5)
        res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_text(
            "body^5", "ha...
```

[↑ Back to docs](test_index_py_docs.md)

### `_score`

```
        with pytest.raises(InfinityException) as e:
            table_obj.output(["doctitle", "_score"]).match_text("body^5", "harmful chemical", 3).t...
```

[↑ Back to docs](test_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
