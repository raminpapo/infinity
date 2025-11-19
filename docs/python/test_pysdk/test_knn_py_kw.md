# Keywords Index: test_knn.py

**Source:** `python/test_pysdk/test_knn.py`
**Total Keywords:** 480

---


## A

### `ANALYZER`

```
                                               index.IndexType.FullText,
                                               {"ANALYZER": "standard"}),
   ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `AND`

```
                                          {'SCORE': dtype('float32')}))
        print('Test fulltext operator AND for query "TO BE OR NOT":')

```

[↑ Back to docs](test_knn_py_docs.md)

### `abs`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `alias`

```
            ).with_columns([
                (pl.col("SIMILARITY") - pl.col("SIMILARITY_right")).alias("diff")
            ]).filter(
```

[↑ Back to docs](test_knn_py_docs.md)

### `alpha`

```
                                           "ip", 3,
                                           {"alpha": "1.0", "beta": "1.0"})
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `alter_index`

```

        table_obj.alter_index("idx1", {"topk": "3", "bp_reorder": ""})

```

[↑ Back to docs](test_knn_py_docs.md)

### `analyzer`

```
    # create table test_with_various_fulltext_match_http(doctitle varchar, docdate varchar, body varchar, num int, vec embedding(float, 4));
    # cre...
```

[↑ Back to docs](test_knn_py_docs.md)

### `and`

```
from common.utils import copy_data, generate_commas_enwiki
import pandas as pd
import polars as pl
```

[↑ Back to docs](test_knn_py_docs.md)

### `args`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_knn_py_docs.md)

### `assert`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_ass...
```

[↑ Back to docs](test_knn_py_docs.md)

### `assert_frame_equal`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_ass...
```

[↑ Back to docs](test_knn_py_docs.md)

### `assert_frame_not_equal`

```
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
...
```

[↑ Back to docs](test_knn_py_docs.md)

### `astype`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (1, 5, 9, 11), 'c2': ([2, 3, 4], [6, 7, 8], [10, 11, 12], [127, 128, 255])...
```

[↑ Back to docs](test_knn_py_docs.md)

### `axis`

```
            x = np.random.randn(*shape).astype(dtype)
            x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
            return x
```

[↑ Back to docs](test_knn_py_docs.md)


## B

### `BMP`

```
                               index.IndexInfo("c2",
                                               index.IndexType.BMP,
                             ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `back`

```
        ["", "(body:black OR body:black)^5 AND (body:white OR body:white)"],
        # ["", "doc\*:back"] not support
    ])
```

[↑ Back to docs](test_knn_py_docs.md)

### `basic`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `beta`

```
                                           "ip", 3,
                                           {"alpha": "1.0", "beta": "1.0"})
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `between`

```

        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](test_knn_py_docs.md)

### `bfloat16`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("save_elem_t", ["fl...
```

[↑ Back to docs](test_knn_py_docs.md)

### `big_vector`

```
        table_obj = db_obj.create_table("test_big_dimension_vector" + suffix, {
            "big_vector": {"type": f"vector,{dim},float"},
        }, ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `bit`

```
                                                             index.IndexType.EMVB,
                                                             {"pq_s...
```

[↑ Back to docs](test_knn_py_docs.md)

### `bit_array`

```
            x = np.random.randint(0, 2, size=shape, dtype=dtype)
            bit_array = [[1 if x > 0.0 else 0 for x in one_list] for one_list in x]
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `black`

```
                             .match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "ip", 1)
                             .match_text(match_param_1, "blac...
```

[↑ Back to docs](test_knn_py_docs.md)

### `block_size`

```
                                               index.IndexType.BMP,
                                               {"block_size": "8", "compress_type"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `body`

```
                                        {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"},
                                         "bo...
```

[↑ Back to docs](test_knn_py_docs.md)

### `bp_reorder`

```

        table_obj.alter_index("idx1", {"topk": "3", "bp_reorder": ""})

```

[↑ Back to docs](test_knn_py_docs.md)

### `brute_force_res`

```

        brute_force_res, extra_result = table_obj.output(["page_no", "SIMILARITY()"]).match_dense(
            "page_multivec", query_multivector.fla...
```

[↑ Back to docs](test_knn_py_docs.md)


## C

### `Cast`

```
            {"page_no": [item[0] for item in topK_maxsims], "SIMILARITY": [item[1] for item in topK_maxsims]})
        # Cast SIMILARITY column to flo...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Code`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_knn_py_docs.md)

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Convert`

```
        topK_maxsims = maxsims[:topK]
        # Convert list of tuples to dictionary format for Polars DataFrame
        topK_res = pl.DataFrame(
```

[↑ Back to docs](test_knn_py_docs.md)

### `calculate`

```

        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](test_knn_py_docs.md)

### `cast`

```
        adjusted_topK = int(topK * 0.6)
        topK_res = topK_res.with_columns(pl.col("SIMILARITY").cast(pl.Float32))

```

[↑ Back to docs](test_knn_py_docs.md)

### `category_vector`

```
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `check_data`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `chemical`

```

        # filter_fulltext = "num!=98 AND num != 12 AND filter_fulltext('body', 'harmful chemical')"
        # filter_fulltext = """num!=98 AND num !=...
```

[↑ Back to docs](test_knn_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_knn_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_knn_py_docs.md)

### `col`

```
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `color_vector`

```
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `column`

```

    def test_insert_multi_column(self, suffix):
        with pytest.raises(Exception, match=r".*No default value found*"):
```

[↑ Back to docs](test_knn_py_docs.md)

### `column_name`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("column_name", ["ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `commom_rows`

```

        def commom_rows(df1: pl.DataFrame, df2: pl.DataFrame):
            tolerance = 1e-5
```

[↑ Back to docs](test_knn_py_docs.md)

### `common`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_knn_py_docs.md)

### `common_index`

```
from common import common_values
from common import common_index
import infinity
```

[↑ Back to docs](test_knn_py_docs.md)

### `common_rows`

```
            )
            common_rows = joined.shape[0]
            return common_rows
```

[↑ Back to docs](test_knn_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_knn_py_docs.md)

### `compress`

```
                                               index.IndexType.BMP,
                                               {"block_size": "8", "compress_type"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `compress_type`

```
                                               index.IndexType.BMP,
                                               {"block_size": "8", "compress_type"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_knn_py_docs.md)

### `conflict_type`

```
        db_obj.drop_table("fix_tmp_20240116" + suffix,
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_...
```

[↑ Back to docs](test_knn_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_knn_py_docs.md)

### `copy`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `copy_data`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `cos`

```
        ("l2", True),
        ("cosine", True),
        ("cos", True),
```

[↑ Back to docs](test_knn_py_docs.md)

### `cosine`

```
        ("l2", True),
        ("cosine", True),
        ("cos", True),
```

[↑ Back to docs](test_knn_py_docs.md)

### `create`

```
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "varia...
```

[↑ Back to docs](test_knn_py_docs.md)

### `create_index`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `create_table`

```
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "varia...
```

[↑ Back to docs](test_knn_py_docs.md)

### `csv`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `current`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)


## D

### `DATA_TYPE_MISMATCH`

```
                                     .to_pl())
            assert e.value.args[0] == ErrorCode.DATA_TYPE_MISMATCH

```

[↑ Back to docs](test_knn_py_docs.md)

### `DISTANCE`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (1, 5, 9, 11), 'DISTANCE': (29.0, 149.0, 365.0, 97538.0)}).astype(
       ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `DataFrame`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame(
            {'c1': (1, 5, 9, 11), 'c2': ([2, 3, 4], [6, 7, 8], [10, 11, 12...
```

[↑ Back to docs](test_knn_py_docs.md)

### `data`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `data_dir`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_dir": common_values.T...
```

[↑ Back to docs](test_knn_py_docs.md)

### `data_multivec`

```
        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
            ma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `data_multivector`

```
        query_multivector = generate_normalized_multivector((2, embedding_dimension))
        data_multivector = [generate_normalized_multivector((128...
```

[↑ Back to docs](test_knn_py_docs.md)

### `data_type`

```
    ])
    @pytest.mark.parametrize("embedding_data_type", [
        ("float", True),
```

[↑ Back to docs](test_knn_py_docs.md)

### `data_vec`

```

        def hamming_distance(query_vec: list[int], data_vec: list[int]) -> int:
            distance = 0
```

[↑ Back to docs](test_knn_py_docs.md)

### `db_obj`

```
        #
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_knn_py_docs.md)

### `default`

```
        #
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `default_db`

```
        #
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `delimiter`

```
        test_csv_dir = common_values.TEST_TMP_DIR + "enwiki_99.csv"
        table_obj.import_data(test_csv_dir, import_options={"delimiter": "\t"})
  ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `df1`

```

        def commom_rows(df1: pl.DataFrame, df2: pl.DataFrame):
            tolerance = 1e-5
```

[↑ Back to docs](test_knn_py_docs.md)

### `df2`

```

        def commom_rows(df1: pl.DataFrame, df2: pl.DataFrame):
            tolerance = 1e-5
```

[↑ Back to docs](test_knn_py_docs.md)

### `dictionary`

```
        topK_maxsims = maxsims[:topK]
        # Convert list of tuples to dictionary format for Polars DataFrame
        topK_res = pl.DataFrame(
```

[↑ Back to docs](test_knn_py_docs.md)

### `diff`

```
            ).with_columns([
                (pl.col("SIMILARITY") - pl.col("SIMILARITY_right")).alias("diff")
            ]).filter(
```

[↑ Back to docs](test_knn_py_docs.md)

### `dim`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `dimension`

```
    @pytest.mark.parametrize("dim", [1000, 16384])
    def test_big_dimension_vector(self, dim, suffix):
        db_obj = self.infinity_obj.get_databa...
```

[↑ Back to docs](test_knn_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_knn_py_docs.md)

### `disorder`

```
        "sparse,100,float,float",
        "int8,float,100,sparse",  # disorder
    ])
```

[↑ Back to docs](test_knn_py_docs.md)

### `distance`

```
            {'c1': dtype('int32')}))
        res, extra_result = table_obj.output(["c1", "_distance"]).match_dense('c2', [0, 0, 0], "uint8", "l2",
   ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `distance_type`

```
    ])
    @pytest.mark.parametrize("distance_type", [
        ("l2", True),
```

[↑ Back to docs](test_knn_py_docs.md)

### `doc`

```
        table_obj = db_obj.create_table("test_fulltext_operator_option" + suffix,
                                        {"doctitle": {"type": "varch...
```

[↑ Back to docs](test_knn_py_docs.md)

### `docdate`

```
        table_obj = db_obj.create_table("test_fulltext_operator_option" + suffix,
                                        {"doctitle": {"type": "varch...
```

[↑ Back to docs](test_knn_py_docs.md)

### `doctitle`

```
        table_obj = db_obj.create_table("test_fulltext_operator_option" + suffix,
                                        {"doctitle": {"type": "varch...
```

[↑ Back to docs](test_knn_py_docs.md)

### `dot`

```
                for j in range(data_multivec.shape[0]):
                    sim = float(np.dot(query_multivec[i], data_multivec[j]))
                 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `drop_index`

```

        res = table_obj.drop_index("my_index", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_knn_py_docs.md)

### `drop_table`

```

        db_obj.drop_table("fix_tmp_20240116" + suffix,
                          conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_knn_py_docs.md)

### `dsl`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `dtype`

```
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
from numpy import dtype

```

[↑ Back to docs](test_knn_py_docs.md)

### `dtypes`

```
                                                                             3).to_df()
        print(res.dtypes)
        print(res)
```

[↑ Back to docs](test_knn_py_docs.md)


## E

### `EMVB`

```
                                            common_index.IndexType.Hnsw,
                                            common_index.IndexType.EMVB,
    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Error`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_knn_py_docs.md)

### `ErrorCode`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_knn_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `e_info`

```
        print('No operator option for query "TO BE OR NOT", expect throw:')
        with pytest.raises(InfinityException) as e_info:
            table...
```

[↑ Back to docs](test_knn_py_docs.md)

### `ef_construction`

```
                                                                      "M": "16",
                                                                     ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `elastic`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `elasticsearch`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `element_type`

```
                             .fusion(method='match_tensor', topn=2,
                                     fusion_params={'field': 't', 'element_type': ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `elif`

```
            assert res.error_code == ErrorCode.OK
        elif index_type == common_index.IndexType.IVF:
            res = table_obj.create_index("my_...
```

[↑ Back to docs](test_knn_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding_bits`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_bits.csv",
                                             "data_dir": common_value...
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding_data`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("embedding_data", [...
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding_data_type`

```
    ])
    @pytest.mark.parametrize("embedding_data_type", [
        ("float", True),
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding_dimension`

```

    @pytest.mark.parametrize("embedding_dimension", [8, 16])
    def test_multivector_f32(self, embedding_dimension, suffix):
```

[↑ Back to docs](test_knn_py_docs.md)

### `embedding_int_dim3`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `encode`

```
                                                                      "metric": "l2",
                                                                ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `enwiki_99`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_99.csv", "data_dir": common_values.TEST_TMP_DIR}],
                             ind...
```

[↑ Back to docs](test_knn_py_docs.md)

### `enwiki_embedding_99_commas`

```
    @pytest.mark.parametrize("match_param_1", ["body^5"])
    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_embedding_99_commas.csv",
...
```

[↑ Back to docs](test_knn_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table("fix_tmp_20240116" + suffix, ConflictType.Error)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_knn_py_docs.md)

### `error_msg`

```
            table_obj.output(["*", "_row_id", "_score"]).match_text("body^5", "TO BE OR NOT", 5).to_pl()
        print(e_info.value.error_msg)
       ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `errors`

```
import infinity.index as index
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
```

[↑ Back to docs](test_knn_py_docs.md)

### `exception`

```

    @pytest.mark.skip(reason="invalid alpha and beta do not raise exception")
    @pytest.mark.parametrize("alpha", ["-1.0", "2.0"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `existent`

```

        # non-existent index
        with pytest.raises(InfinityException) as e:
```

[↑ Back to docs](test_knn_py_docs.md)

### `expect`

```
                                          {'SCORE': dtype('float32')}))
        # expect throw
        print('No operator option for query "TO BE OR N...
```

[↑ Back to docs](test_knn_py_docs.md)

### `extra_option`

```

    @pytest.mark.parametrize("extra_option", ['topn=-1',
                                              'topn=0',
```

[↑ Back to docs](test_knn_py_docs.md)

### `extra_result`

```
        # true
        res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float",
              ...
```

[↑ Back to docs](test_knn_py_docs.md)


## F

### `FIXME`

```

        # FIXME
        # res = table_obj.output(["variant_id", "query_is_recommend", "query_gender", "query_color", "query_price"]).match_dense(
```

[↑ Back to docs](test_knn_py_docs.md)

### `False`

```
    @pytest.mark.parametrize("embedding_data_type", [
        ("int", False),
        pytest.param(1),
```

[↑ Back to docs](test_knn_py_docs.md)

### `Float32`

```
        adjusted_topK = int(topK * 0.6)
        topK_res = topK_res.with_columns(pl.col("SIMILARITY").cast(pl.Float32))

```

[↑ Back to docs](test_knn_py_docs.md)

### `FullText`

```
                               index.IndexInfo("body",
                                               index.IndexType.FullText,
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `false`

```
            "gender_vector", [1.0] * 4, "float", knn_distance_type, 5,
            {"index_name": "my_index_l2", "ignore_index": "false"}).to_pl()
   ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `field`

```
                             .fusion(method='match_tensor', topn=2,
                                     fusion_params={'field': 't', 'element_type': ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `fields_and_matching_text`

```
    # select * from test_with_various_fulltext_match_http search match text('body','"black white"', 'topn=1'),match vector(vec,[3.0,2.8,2.7,3.1],'floa...
```

[↑ Back to docs](test_knn_py_docs.md)

### `file_name`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `filter`

```
        print(res)
        res_filter_1, extra_result = (table_obj
                                      .output(["*"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `filter_fulltext`

```

        # filter_fulltext = "num!=98 AND num != 12 AND filter_fulltext('body', 'harmful chemical')"
        # filter_fulltext = """num!=98 AND num !=...
```

[↑ Back to docs](test_knn_py_docs.md)

### `fix_tmp_20240116`

```

        db_obj.drop_table("fix_tmp_20240116" + suffix,
                          conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_knn_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_knn_py_docs.md)

### `flatten`

```
        brute_force_res, extra_result = table_obj.output(["page_no", "SIMILARITY()"]).match_dense(
            "page_multivec", query_multivector.flat...
```

[↑ Back to docs](test_knn_py_docs.md)

### `flatten_bit_multivector`

```

        def flatten_bit_multivector(data_multivec: list[list[int]]) -> list[int]:
            return [item for sublist in data_multivec for item in s...
```

[↑ Back to docs](test_knn_py_docs.md)

### `float`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `float16`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("save_elem_t", ["fl...
```

[↑ Back to docs](test_knn_py_docs.md)

### `float32`

```
            {'c1': (1, 5, 9, 11), 'DISTANCE': (29.0, 149.0, 365.0, 97538.0)}).astype(
            {'c1': dtype('int32'), 'DISTANCE': dtype('float32')}...
```

[↑ Back to docs](test_knn_py_docs.md)

### `for`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_with_index_before(self, check_data, index_column_name, knn_column_name,
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `format`

```
    # create index my_index on test_with_various_fulltext_match_http(body) using fulltext with(analyzer=standard);
    # copy test_with_various_fullte...
```

[↑ Back to docs](test_knn_py_docs.md)

### `found`

```
    def test_insert_multi_column(self, suffix):
        with pytest.raises(Exception, match=r".*No default value found*"):
            db_obj = self.i...
```

[↑ Back to docs](test_knn_py_docs.md)

### `from`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_knn_py_docs.md)

### `ft_index`

```
                                         "body": {"type": "varchar"}})
        table_obj.create_index("ft_index",
                               index...
```

[↑ Back to docs](test_knn_py_docs.md)

### `fulltext`

```
                             indirect=True)
    def test_fulltext_operator_option(self, check_data, suffix):
        db_obj = self.infinity_obj.get_da...
```

[↑ Back to docs](test_knn_py_docs.md)

### `fusion`

```
                             .match_text(match_param_1, "black", 1)
                             .fusion(method='rrf', topn=10)
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `fusion_params`

```
                             .fusion(method='match_tensor', topn=2,
                                     fusion_params={'field': 't', 'element_type': ...
```

[↑ Back to docs](test_knn_py_docs.md)


## G

### `Greek`

```
    @pytest.mark.parametrize("match_param_2", ["a word a segment",
                                               "body=Greek"])
    @pytest.mark.para...
```

[↑ Back to docs](test_knn_py_docs.md)

### `gender_vector`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `generate`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `generate_bit_multivector`

```
        # generate a bit-vector
        def generate_bit_multivector(shape, dtype=np.int8):
            x = np.random.randint(0, 2, size=shape, dtype=...
```

[↑ Back to docs](test_knn_py_docs.md)

### `generate_commas_enwiki`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `generate_normalized_multivector`

```

        def generate_normalized_multivector(shape, dtype=np.float32):
            x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](test_knn_py_docs.md)

### `get`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_knn_py_docs.md)

### `get_database`

```
        #
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_knn_py_docs.md)

### `get_table`

```
        # search
        # table_obj = db_obj.get_table("fix_tmp_20240116")
        # res = table_obj.output(["variant_id"]).to_df()
```

[↑ Back to docs](test_knn_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_knn_py_docs.md)

### `greater`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `guide`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)


## H

### `Hnsw`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `hamming`

```
        ("ip", True),
        ("hamming", False),
    ])
```

[↑ Back to docs](test_knn_py_docs.md)

### `hamming_distance`

```
    @pytest.mark.parametrize("knn_distance_type", ["hamming"])
    def test_binary_embedding_hamming_distance(self, check_data, knn_distance_type, suf...
```

[↑ Back to docs](test_knn_py_docs.md)

### `harmful`

```

        # filter_fulltext = "num!=98 AND num != 12 AND filter_fulltext('body', 'harmful chemical')"
        # filter_fulltext = """num!=98 AND num !=...
```

[↑ Back to docs](test_knn_py_docs.md)

### `has`

```
            assert res.error_code == ErrorCode.OK
            # for IVFFlat, index_distance_type has to match knn_distance_type?
            # res = t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `hnsw_res`

```

        hnsw_res, extra_result = table_obj.output(["page_no", "SIMILARITY()"]).match_dense(
            "page_multivec", query_multivector.flatten()....
```

[↑ Back to docs](test_knn_py_docs.md)

### `home`

```
    # create index my_index on test_with_various_fulltext_match_http(body) using fulltext with(analyzer=standard);
    # copy test_with_various_fullte...
```

[↑ Back to docs](test_knn_py_docs.md)

### `how`

```
                on="page_no",
                how="inner",
                suffix="_right"
```

[↑ Back to docs](test_knn_py_docs.md)

### `html`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_knn_py_docs.md)

### `https`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `huikong`

```
    # create index my_index on test_with_various_fulltext_match_http(body) using fulltext with(analyzer=standard);
    # copy test_with_various_fullte...
```

[↑ Back to docs](test_knn_py_docs.md)


## I

### `INDEX_NOT_EXIST`

```
                "gender_vector", [1.0] * 4, "float", knn_distance_type, 5, {"index_name": "my_index_ip"}).to_pl()
        assert e.value.args[0] == Er...
```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_DATA_TYPE`

```
                                                ConflictType.Error)
            # assert e.value.args[0] == ErrorCode.INVALID_DATA_TYPE
        elif p...
```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_EMBEDDING_DATA_TYPE`

```
                                                ConflictType.Error)
            assert e.value.args[0] == ErrorCode.INVALID_EMBEDDING_DATA_TYPE

```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_INDEX_DEFINITION`

```
                                             ConflictType.Error)
        assert e.value.args[0] == ErrorCode.INVALID_INDEX_DEFINITION

```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_INDEX_PARAM`

```
                                   ConflictType.Error)
        assert e.value.args[0] == ErrorCode.INVALID_INDEX_PARAM

```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_PARAMETER_VALUE`

```
        (10, True),
        (0, False, ErrorCode.INVALID_PARAMETER_VALUE),
        (-1, False, ErrorCode.INVALID_PARAMETER_VALUE),
```

[↑ Back to docs](test_knn_py_docs.md)

### `INVALID_TOPK_TYPE`

```
        (-1, False, ErrorCode.INVALID_PARAMETER_VALUE),
        (1.1, False, ErrorCode.INVALID_TOPK_TYPE),
        ("test", False, ErrorCode.INVALID_T...
```

[↑ Back to docs](test_knn_py_docs.md)

### `IVF`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip", "cosine", "cos"])
    @pytest.mark.parametrize("index_type", [common_index.IndexType.Hn...
```

[↑ Back to docs](test_knn_py_docs.md)

### `IVFFlat`

```
            assert res.error_code == ErrorCode.OK
            # for IVFFlat, index_distance_type has to match knn_distance_type?
            # res = t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Ignore`

```
        db_obj.drop_table("fix_tmp_20240116" + suffix,
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_...
```

[↑ Back to docs](test_knn_py_docs.md)

### `IndexError`

```
                                        {"t": {"type": "tensor, 0, float"}})
        with pytest.raises(IndexError):
            table_obj.insert([{"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `IndexInfo`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `IndexType`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `idx1`

```
        table_obj.import_data(test_csv_dir, import_options={"delimiter": ","})
        table_obj.create_index("idx1",
                               i...
```

[↑ Back to docs](test_knn_py_docs.md)

### `idx2`

```
                                               {"block_size": "8", "compress_type": "compress"}), ConflictType.Error)
        table_obj.create_index("...
```

[↑ Back to docs](test_knn_py_docs.md)

### `idx8`

```
                                                                                      "threshold": "10",
                                             ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `ignore_index`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_ignore_index(self, check_data, knn_distance_type, suffix):
     ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_knn_py_docs.md)

### `import_data`

```
        print("import:", test_csv_dir, " start!")
        table_obj.import_data(test_csv_dir, None)

```

[↑ Back to docs](test_knn_py_docs.md)

### `import_options`

```
        test_csv_dir = common_values.TEST_TMP_DIR + "enwiki_99.csv"
        table_obj.import_data(test_csv_dir, import_options={"delimiter": "\t"})
  ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index`

```
from common import common_values
from common import common_index
import infinity
```

[↑ Back to docs](test_knn_py_docs.md)

### `index1`

```
                                      .match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "ip", 1)
                                      .match_text(ma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_column_name`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("index_column_name"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_distance_type`

```
                                                 "other_vector"])
    @pytest.mark.parametrize("index_distance_type", ["l2", "ip"])
    @pytest.mark.p...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_name`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_given_index_name(self, check_data, knn_distance_type, suffix):
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_names`

```
                             .match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "ip", 1)
                             .match_text(match_param_1, "blac...
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_params`

```

    @pytest.mark.parametrize("index_params", [["0", "compress"],
                                              ["257", "compress"],
```

[↑ Back to docs](test_knn_py_docs.md)

### `index_type`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip", "cosine", "cos"])
    @pytest.mark.parametrize("index_type", [common_index.IndexType.Hn...
```

[↑ Back to docs](test_knn_py_docs.md)

### `indexes`

```
        # filter_fulltext = """(num!=98 AND num != 12) AND filter_fulltext('body', '(("harmful" OR "chemical"))')"""
        filter_fulltext = """(num...
```

[↑ Back to docs](test_knn_py_docs.md)

### `indicates`

```

    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsea...
```

[↑ Back to docs](test_knn_py_docs.md)

### `indices`

```
        res, extra_result = (table_obj.output(["*", "_row_id", "_similarity"])
                             .match_sparse("c2", SparseVector(**{"indic...
```

[↑ Back to docs](test_knn_py_docs.md)

### `indirect`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_dir": common_values.T...
```

[↑ Back to docs](test_knn_py_docs.md)

### `inf`

```
from common import common_index
import infinity
import infinity.index as index
```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity`

```
from common import common_index
import infinity
import infinity.index as index
```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_knn_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_knn_py_docs.md)

### `inner`

```
                on="page_no",
                how="inner",
                suffix="_right"
```

[↑ Back to docs](test_knn_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_knn_py_docs.md)

### `int`

```
            copy_data("tmp_20240116.csv")
        print("import:", test_csv_dir, " start!")
        table_obj.import_data(test_csv_dir, None)
```

[↑ Back to docs](test_knn_py_docs.md)

### `int32`

```
            {'c1': (1, 5, 9, 11), 'c2': ([2, 3, 4], [6, 7, 8], [10, 11, 12], [127, 128, 255])}).astype(
            {'c1': dtype('int32')}))
        r...
```

[↑ Back to docs](test_knn_py_docs.md)

### `int8`

```
            "c1": {"type": "int"},
            "c2": {"type": "vector,3,uint8"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_knn_py_docs.md)

### `invalid`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `invalid_lvq`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `item`

```
        topK_res = pl.DataFrame(
            {"page_no": [item[0] for item in topK_maxsims], "SIMILARITY": [item[1] for item in topK_maxsims]})
      ...
```

[↑ Back to docs](test_knn_py_docs.md)


## J

### `join`

```
            tolerance = 1e-5
            joined = df1.join(
                df2,
```

[↑ Back to docs](test_knn_py_docs.md)

### `joined`

```
            tolerance = 1e-5
            joined = df1.join(
                df2,
```

[↑ Back to docs](test_knn_py_docs.md)


## K

### `keepdims`

```
            x = np.random.randn(*shape).astype(dtype)
            x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
            return x
```

[↑ Back to docs](test_knn_py_docs.md)

### `key`

```
        maxsims = [(f"page_{i}", maxsim(query_multivector, data_multivector[i])) for i in range(row_count)]
        maxsims.sort(key=lambda x: x[1], r...
```

[↑ Back to docs](test_knn_py_docs.md)

### `knn_column_name`

```
                                                   "other_vector"])
    @pytest.mark.parametrize("knn_column_name", ["gender_vector",
                ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `knn_distance_type`

```
    @pytest.mark.parametrize("index_distance_type", ["l2", "ip"])
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_with_in...
```

[↑ Back to docs](test_knn_py_docs.md)


## L

### `lambda`

```
        maxsims = [(f"page_{i}", maxsim(query_multivector, data_multivector[i])) for i in range(row_count)]
        maxsims.sort(key=lambda x: x[1], r...
```

[↑ Back to docs](test_knn_py_docs.md)

### `len`

```
            distance = 0
            assert len(query_vec) == len(data_vec)
            for i in range(len(query_vec)):
```

[↑ Back to docs](test_knn_py_docs.md)

### `linalg`

```
            x = np.random.randn(*shape).astype(dtype)
            x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
            return x
```

[↑ Back to docs](test_knn_py_docs.md)

### `list`

```
        topK_maxsims = maxsims[:topK]
        # Convert list of tuples to dictionary format for Polars DataFrame
        topK_res = pl.DataFrame(
```

[↑ Back to docs](test_knn_py_docs.md)

### `lvq`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_knn_py_docs.md)

### `marks`

```
                                             pytest.param("query_price"),
                                             # pytest.param(1, marks=pytest....
```

[↑ Back to docs](test_knn_py_docs.md)

### `match`

```
        # true
        # res = table_obj.output(["variant_id", "query_price"]).match_dense('gender_vector', [1.0] * 768, "float", "ip",
        #     ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_dense`

```
        # true
        # res = table_obj.output(["variant_id", "query_price"]).match_dense('gender_vector', [1.0] * 768, "float", "ip",
        #     ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_param_1`

```

    @pytest.mark.parametrize("match_param_1", ["body^5"])
    @pytest.mark.parametrize("check_data", [{"file_name": "enwiki_embedding_99_commas.csv",
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_param_2`

```

    @pytest.mark.parametrize("match_param_2", ["a word a segment",
                                               "body=Greek"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_sparse`

```
        res, extra_result = (table_obj.output(["*", "_row_id", "_similarity"])
                             .match_sparse("c2", SparseVector(**{"indic...
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_tensor`

```
                             .output(["*", "_row_id", "_score"])
                             .match_tensor('t', [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `match_text`

```
        print('Test fulltext operator OR for query "TO BE OR NOT":')
        print(table_obj.output(["*", "_row_id", "_score"]).match_text("body^5", "...
```

[↑ Back to docs](test_knn_py_docs.md)

### `maxsim`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "tensor_maxsim.csv",
                                             "data_dir": common_values...
```

[↑ Back to docs](test_knn_py_docs.md)

### `maxsim_sum`

```
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
            maxsim_sum = 0.0
            for i in range(query_mult...
```

[↑ Back to docs](test_knn_py_docs.md)

### `maxsims`

```
        data_multivector = [generate_normalized_multivector((128, embedding_dimension)) for i in range(row_count)]
        maxsims = [(f"page_{i}", ma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `method`

```
                             .match_text(match_param_1, "black", 1)
                             .fusion(method='rrf', topn=10)
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `metric`

```
                                                                      "ef_construction": "50",
                                                       ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `min_distance`

```
        def maxsim(query_multivec: list[list[int]], data_multivec: list[list[int]]) -> float:
            min_distance_sum = 0.0
            for i in ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `min_distance_sum`

```
        def maxsim(query_multivec: list[list[int]], data_multivec: list[list[int]]) -> float:
            min_distance_sum = 0.0
            for i in ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `mismatch`

```

    @pytest.mark.skip(reason="UnrecoverableException Sparse data size mismatch")
    @pytest.mark.parametrize("check_data", [{"file_name": "sparse_kn...
```

[↑ Back to docs](test_knn_py_docs.md)

### `multipy`

```

    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsea...
```

[↑ Back to docs](test_knn_py_docs.md)

### `multivector`

```
    @pytest.mark.parametrize("embedding_dimension", [8, 16])
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate norma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `multivectors`

```

        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](test_knn_py_docs.md)

### `my_index`

```
        table_obj.import_data(test_csv_dir, None)
        res = table_obj.create_index("my_index",
                                     index.IndexInf...
```

[↑ Back to docs](test_knn_py_docs.md)

### `my_index_ip`

```

        res = table_obj.create_index("my_index_ip",
                                     index.IndexInfo("gender_vector",
```

[↑ Back to docs](test_knn_py_docs.md)

### `my_index_l2`

```
        table_obj.import_data(test_csv_dir, None)
        res = table_obj.create_index("my_index_l2",
                                     index.Index...
```

[↑ Back to docs](test_knn_py_docs.md)


## N

### `NOT`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.NOT_SUPPORTED

```

[↑ Back to docs](test_knn_py_docs.md)

### `NOT_SUPPORTED`

```
            assert e.type == InfinityException
            assert e.value.args[0] == ErrorCode.NOT_SUPPORTED

```

[↑ Back to docs](test_knn_py_docs.md)

### `None`

```
        print("import:", test_csv_dir, " start!")
        table_obj.import_data(test_csv_dir, None)

```

[↑ Back to docs](test_knn_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `ndarray`

```
        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
            ma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `non`

```
                                             ])
    def test_knn_on_non_vector_column(self, check_data, column_name, suffix):
        db_obj = self.in...
```

[↑ Back to docs](test_knn_py_docs.md)

### `norm`

```
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate normalized vectors
        import numpy as np
```

[↑ Back to docs](test_knn_py_docs.md)

### `normalize`

```
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate normalized vectors
        import numpy as np
```

[↑ Back to docs](test_knn_py_docs.md)

### `normalized`

```
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate normalized vectors
        import numpy as np
```

[↑ Back to docs](test_knn_py_docs.md)

### `not`

```
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
...
```

[↑ Back to docs](test_knn_py_docs.md)

### `num`

```
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
from numpy import dtype

```

[↑ Back to docs](test_knn_py_docs.md)

### `numpy`

```
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
from numpy import dtype

```

[↑ Back to docs](test_knn_py_docs.md)


## O

### `off`

```
                             .output(["*", "_row_id", "_score"])
                             .match_text('body', 'off', 4)
                          ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `one_list`

```
            x = np.random.randint(0, 2, size=shape, dtype=dtype)
            bit_array = [[1 if x > 0.0 else 0 for x in one_list] for one_list in x]
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `operator`

```
                             indirect=True)
    def test_fulltext_operator_option(self, check_data, suffix):
        db_obj = self.infinity_obj.get_da...
```

[↑ Back to docs](test_knn_py_docs.md)

### `option`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_knn_py_docs.md)

### `other_vector`

```
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `output`

```
        # table_obj = db_obj.get_table("fix_tmp_20240116")
        # res = table_obj.output(["variant_id"]).to_df()

```

[↑ Back to docs](test_knn_py_docs.md)


## P

### `PARSER_ERROR`

```
                table_obj.import_data(test_csv_dir, import_options={"delimiter": ","})
            assert e.value.args[0] == ErrorCode.PARSER_ERROR
  ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Polars`

```
        topK_maxsims = maxsims[:topK]
        # Convert list of tuples to dictionary format for Polars DataFrame
        topK_res = pl.DataFrame(
```

[↑ Back to docs](test_knn_py_docs.md)

### `page_`

```
                df2,
                on="page_no",
                how="inner",
```

[↑ Back to docs](test_knn_py_docs.md)

### `page_multivec`

```
            "page_no": {"type": "varchar"},
            "page_multivec": {"type": f"multivector,{embedding_dimension},float"},
        }, ConflictType...
```

[↑ Back to docs](test_knn_py_docs.md)

### `page_no`

```
                df2,
                on="page_no",
                how="inner",
```

[↑ Back to docs](test_knn_py_docs.md)

### `pandas`

```
from common.utils import copy_data, generate_commas_enwiki
import pandas as pd
import polars as pl
```

[↑ Back to docs](test_knn_py_docs.md)

### `param`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `parametrize`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `params`

```
                             .fusion(method='match_tensor', topn=2,
                                     fusion_params={'field': 't', 'element_type': ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_knn_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_knn_py_docs.md)

### `pl_assert_frame_equal`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_ass...
```

[↑ Back to docs](test_knn_py_docs.md)

### `pl_assert_frame_not_equal`

```
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
...
```

[↑ Back to docs](test_knn_py_docs.md)

### `point`

```

    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsea...
```

[↑ Back to docs](test_knn_py_docs.md)

### `polars`

```
import pandas as pd
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
```

[↑ Back to docs](test_knn_py_docs.md)

### `pq_subspace_bits`

```
                                                             index.IndexType.EMVB,
                                                             {"pq_s...
```

[↑ Back to docs](test_knn_py_docs.md)

### `pq_subspace_num`

```
                                                             index.IndexType.EMVB,
                                                             {"pq_s...
```

[↑ Back to docs](test_knn_py_docs.md)

### `print`

```
            copy_data("tmp_20240116.csv")
        print("import:", test_csv_dir, " start!")
        table_obj.import_data(test_csv_dir, None)
```

[↑ Back to docs](test_knn_py_docs.md)

### `pysdk_test_knn`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "pysdk_test_knn.csv",
                                             "data_dir": common_value...
```

[↑ Back to docs](test_knn_py_docs.md)

### `pytest`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_knn_py_docs.md)


## Q

### `quantized`

```

        # calculate maxsim between two bit-quantized multivectors
        def maxsim(query_multivec: list[list[int]], data_multivec: list[list[int]])...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query`

```
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_color`

```
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_elem_t`

```
    @pytest.mark.parametrize("save_elem_type", ["float"])
    @pytest.mark.parametrize("query_elem_type", ["float"])
    def test_knn_fp16_bf16(self, ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_elem_type`

```
    @pytest.mark.parametrize("save_elem_type", ["float"])
    @pytest.mark.parametrize("query_elem_type", ["float"])
    def test_knn_fp16_bf16(self, ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_gender`

```
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"}...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_is_recommend`

```
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "v...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_multivec`

```
        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
            ma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_multivector`

```
        topK = 5
        query_multivector = generate_normalized_multivector((2, embedding_dimension))
        data_multivector = [generate_normalized...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_price`

```
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_tensor`

```
                                     fusion_params={'field': 't', 'element_type': 'float',
                                                    'query_...
```

[↑ Back to docs](test_knn_py_docs.md)

### `query_vec`

```

        def hamming_distance(query_vec: list[int], data_vec: list[int]) -> int:
            distance = 0
```

[↑ Back to docs](test_knn_py_docs.md)


## R

### `raise`

```
            {'c1': dtype('int32'), 'DISTANCE': dtype('float32')}))
        with pytest.raises(InfinityException):
            table_obj.create_index("...
```

[↑ Back to docs](test_knn_py_docs.md)

### `raises`

```
            {'c1': dtype('int32'), 'DISTANCE': dtype('float32')}))
        with pytest.raises(InfinityException):
            table_obj.create_index("...
```

[↑ Back to docs](test_knn_py_docs.md)

### `randint`

```
        def generate_bit_multivector(shape, dtype=np.int8):
            x = np.random.randint(0, 2, size=shape, dtype=dtype)
            bit_array = [...
```

[↑ Back to docs](test_knn_py_docs.md)

### `randn`

```
        def generate_normalized_multivector(shape, dtype=np.float32):
            x = np.random.randn(*shape).astype(dtype)
            x /= np.linalg...
```

[↑ Back to docs](test_knn_py_docs.md)

### `random`

```
        import numpy as np
        np.random.seed(42)

```

[↑ Back to docs](test_knn_py_docs.md)

### `range`

```
            maxsim_sum = 0.0
            for i in range(query_multivec.shape[0]):
                maxsim = -float('inf')
```

[↑ Back to docs](test_knn_py_docs.md)

### `raww`

```
                                               index.IndexType.BMP,
                                               {"block_size": "8", "compress_type"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `reason`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `red`

```
                           "query_gender": "varchar",
                           # "query_color": "red",
                           "query_price": 1.0
```

[↑ Back to docs](test_knn_py_docs.md)

### `refer`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `reference`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_knn_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_knn_py_docs.md)

### `res_filter_1`

```
        print(res)
        res_filter_1, extra_result = (table_obj
                                      .output(["*"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `res_filter_2`

```
        pl_assert_frame_not_equal(res, res_filter_1)
        res_filter_2, extra_result = (table_obj
                                      .output(["*...
```

[↑ Back to docs](test_knn_py_docs.md)

### `res_filter_3`

```
        with pytest.raises(InfinityException) as e_info:
            res_filter_3, extra_result = (table_obj
                                         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_knn_py_docs.md)

### `reverse`

```
        maxsims = [(f"page_{i}", maxsim(query_multivector, data_multivector[i])) for i in range(row_count)]
        maxsims.sort(key=lambda x: x[1], r...
```

[↑ Back to docs](test_knn_py_docs.md)

### `row_count`

```

        row_count = 20
        topK = 5
```

[↑ Back to docs](test_knn_py_docs.md)

### `rrf`

```
                             .match_text(match_param_1, "black", 1)
                             .fusion(method='rrf', topn=10)
                      ...
```

[↑ Back to docs](test_knn_py_docs.md)


## S

### `SCORE`

```
                                      pd.DataFrame(
                                          {'SCORE': [26.354809, 26.176298, 24.788311, 17.842297, 1...
```

[↑ Back to docs](test_knn_py_docs.md)

### `SDasdf3`

```
                                               pytest.param(()),
                                               pytest.param("@#$!#@$SDasdf3!@#$")])
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `SIMILARITY`

```
                                                                                 "ip", 3).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFr...
```

[↑ Back to docs](test_knn_py_docs.md)

### `SIMILARITY_right`

```
            ).with_columns([
                (pl.col("SIMILARITY") - pl.col("SIMILARITY_right")).alias("diff")
            ]).filter(
```

[↑ Back to docs](test_knn_py_docs.md)

### `STANDARD`

```
                                                             index.IndexType.FullText,
                                                             {"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `SYNTAX_ERROR`

```
        assert e.type == InfinityException
        assert e.value.args[0] == ErrorCode.SYNTAX_ERROR

```

[↑ Back to docs](test_knn_py_docs.md)

### `Secondary`

```
                                            common_index.IndexType.FullText,
                                            common_index.IndexType.Second...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Sparse`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `SparseVector`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, ge...
```

[↑ Back to docs](test_knn_py_docs.md)

### `save_elem_t`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("save_elem_type", [...
```

[↑ Back to docs](test_knn_py_docs.md)

### `save_elem_type`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("save_elem_type", [...
```

[↑ Back to docs](test_knn_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_knn_py_docs.md)

### `search`

```
        # true
        # search
        # table_obj = db_obj.get_table("fix_tmp_20240116")
```

[↑ Back to docs](test_knn_py_docs.md)

### `seed`

```
        import numpy as np
        np.random.seed(42)

```

[↑ Back to docs](test_knn_py_docs.md)

### `segment`

```

    @pytest.mark.parametrize("match_param_2", ["a word a segment",
                                               "body=Greek"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `select`

```
    # copy test_with_various_fulltext_match_http from '/home/huikong/Code/work/infinity/test/data/csv/enwiki_embedding_99_commas.csv' with(delimiter '...
```

[↑ Back to docs](test_knn_py_docs.md)

### `self`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_knn(self, check_data, suffix):
    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_knn_py_docs.md)

### `shape`

```

        def generate_normalized_multivector(shape, dtype=np.float32):
            x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](test_knn_py_docs.md)

### `should`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `sim`

```
        table_obj.import_data(test_csv_dir, None)
        res, extra_result = table_obj.output(["variant_id", "_row_id", "_similarity"]).match_dense(
...
```

[↑ Back to docs](test_knn_py_docs.md)

### `size`

```
                                               index.IndexType.BMP,
                                               {"block_size": "8", "compress_type"...
```

[↑ Back to docs](test_knn_py_docs.md)

### `skip`

```

    @pytest.mark.usefixtures("skip_if_http")
    @pytest.mark.skip(
```

[↑ Back to docs](test_knn_py_docs.md)

### `skip_if_http`

```

    @pytest.mark.usefixtures("skip_if_http")
    @pytest.mark.skip(
```

[↑ Back to docs](test_knn_py_docs.md)

### `some_option`

```
                                                                      [[0.0, -10.0, 0.0, 0.7], [9.2, 45.6, -55.8, 3.5]],
                             ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `sort`

```
        maxsims = [(f"page_{i}", maxsim(query_multivector, data_multivector[i])) for i in range(row_count)]
        maxsims.sort(key=lambda x: x[1], r...
```

[↑ Back to docs](test_knn_py_docs.md)

### `sparse`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "sparse_knn.csv",
                                             "data_dir": common_values.TE...
```

[↑ Back to docs](test_knn_py_docs.md)

### `sparse_knn`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "sparse_knn.csv",
                                             "data_dir": common_values.TE...
```

[↑ Back to docs](test_knn_py_docs.md)

### `split`

```
        db_obj.drop_table("test_sparse_scan" + suffix, ConflictType.Ignore)
        params = table_params.split(",")
        if not check_data:
```

[↑ Back to docs](test_knn_py_docs.md)

### `sql`

```

    # sql:
    # create table test_with_various_fulltext_match_http(doctitle varchar, docdate varchar, body varchar, num int, vec embedding(float, 4)...
```

[↑ Back to docs](test_knn_py_docs.md)

### `standard`

```
                                               index.IndexType.FullText,
                                               {"ANALYZER": "standard"}),
   ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `start`

```
            copy_data("tmp_20240116.csv")
        print("import:", test_csv_dir, " start!")
        table_obj.import_data(test_csv_dir, None)
```

[↑ Back to docs](test_knn_py_docs.md)

### `string`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)

### `sublist`

```
        def flatten_bit_multivector(data_multivec: list[list[int]]) -> list[int]:
            return [item for sublist in data_multivec for item in su...
```

[↑ Back to docs](test_knn_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_knn_py_docs.md)

### `support`

```
        ["", "(body:black OR body:black)^5 AND (body:white OR body:white)"],
        # ["", "doc\*:back"] not support
    ])
```

[↑ Back to docs](test_knn_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_knn_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_knn_py_docs.md)

### `TEST_SPARSE_KNN_WITH_INDEX`

```
        db_obj.drop_table("test_sparse_knn_with_index" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("TEST_SPARSE_KNN_WITH_IN...
```

[↑ Back to docs](test_knn_py_docs.md)

### `TEST_TMP_DIR`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_dir": common_values.T...
```

[↑ Back to docs](test_knn_py_docs.md)

### `Test`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
```

[↑ Back to docs](test_knn_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
```

[↑ Back to docs](test_knn_py_docs.md)

### `The`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `True`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_dir": common_values.T...
```

[↑ Back to docs](test_knn_py_docs.md)

### `table`

```

        db_obj.drop_table("fix_tmp_20240116" + suffix,
                          conflict_type=ConflictType.Ignore)
```

[↑ Back to docs](test_knn_py_docs.md)

### `table_name`

```

        table_name = "test_multivector_f32" + suffix
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_knn_py_docs.md)

### `table_obj`

```
                          conflict_type=ConflictType.Ignore)
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "varia...
```

[↑ Back to docs](test_knn_py_docs.md)

### `table_params`

```

    @pytest.mark.parametrize("table_params", [
        "vector,100,float",
```

[↑ Back to docs](test_knn_py_docs.md)

### `tag_vector`

```
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tensor`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "tensor_maxsim.csv",
                                             "data_dir": common_values...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tensor_maxsim`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "tensor_maxsim.csv",
                                             "data_dir": common_values...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tensorarray`

```
        table_obj = db_obj.create_table("test_tensor_scan" + suffix,
                                        {"t": {"type": f"tensorarray, {dim}, floa...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test`

```
import os
import pytest
from common import common_values
```

[↑ Back to docs](test_knn_py_docs.md)

### `test22`

```
        pd.testing.assert_frame_equal(res,
                                      pd.DataFrame({'title': ["test22", "test55", "test66"]}))

```

[↑ Back to docs](test_knn_py_docs.md)

### `test55`

```
        pd.testing.assert_frame_equal(res,
                                      pd.DataFrame({'title': ["test22", "test55", "test66"]}))

```

[↑ Back to docs](test_knn_py_docs.md)

### `test66`

```
        pd.testing.assert_frame_equal(res,
                                      pd.DataFrame({'title': ["test22", "test55", "test66"]}))

```

[↑ Back to docs](test_knn_py_docs.md)

### `test_big_dimension_tensor_scan`

```
    @pytest.mark.parametrize("dim", [1, 10, 100])  # 1^3, 10^3, 100^3
    def test_big_dimension_tensor_scan(self, dim, suffix):
        db_obj = self...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_big_dimension_vector`

```
    @pytest.mark.parametrize("dim", [1000, 16384])
    def test_big_dimension_vector(self, dim, suffix):
        db_obj = self.infinity_obj.get_databa...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_binary_embedding_hamming_distance`

```
    @pytest.mark.parametrize("knn_distance_type", ["hamming"])
    def test_binary_embedding_hamming_distance(self, check_data, knn_distance_type, suf...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_binary_knn_hamming_distance`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_binary_knn_hamming_distance" + suffix, ConflictType.Igno...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_csv_dir`

```

        test_csv_dir = "/var/infinity/test_data/tmp_20240116.csv"
        if not check_data:
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_data`

```

        test_csv_dir = "/var/infinity/test_data/tmp_20240116.csv"
        if not check_data:
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_fulltext_operator_option`

```
                             indirect=True)
    def test_fulltext_operator_option(self, check_data, suffix):
        db_obj = self.infinity_obj.get_da...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_insert_multi_column`

```

    def test_insert_multi_column(self, suffix):
        with pytest.raises(Exception, match=r".*No default value found*"):
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_invalid_embedding_data`

```
    ])
    def test_invalid_embedding_data(self, check_data, embedding_data, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_invalid_embedding_data_type`

```
    ])
    def test_invalid_embedding_data_type(self, check_data, embedding_data, embedding_data_type, suffix):
        db_obj = self.infinity_obj.get...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_knn(self, check_data, suffix):
    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_fp16_bf16`

```
    @pytest.mark.parametrize("query_elem_type", ["float"])
    def test_knn_fp16_bf16(self, check_data, save_elem_type, query_elem_type, suffix):
    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_on_non_vector_column`

```
                                             ])
    def test_knn_on_non_vector_column(self, check_data, column_name, suffix):
        db_obj = self.in...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_on_vector_column`

```
                                             "color_vector"])
    def test_knn_on_vector_column(self, check_data, column_name, suffix):
        db_obj...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_u8`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_knn_u8(self, check_data, suffix):
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_with_given_index_name`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_given_index_name(self, check_data, knn_distance_type, suffix):
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_with_given_index_name_and_ignore_index`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_given_index_name_and_ignore_index(self, check_data, knn_distance...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_with_given_invalid_index_name`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_given_invalid_index_name(self, check_data, knn_distance_type, su...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_knn_with_ignore_index`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_knn_with_ignore_index(self, check_data, knn_distance_type, suffix):
     ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_match_sparse_index_hint`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_match_sparse_index_hint(self, check...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_match_text_index_hints`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_match_text_index_hints(self, check_...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_multivector_bit`

```
    @pytest.mark.parametrize("embedding_dimension", [8, 16])
    def test_multivector_bit(self, embedding_dimension, suffix):
        assert embedding...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_multivector_f32`

```
    @pytest.mark.parametrize("embedding_dimension", [8, 16])
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate norma...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn(self, check_data, suffix...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_index`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_index(self, check_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_indices_values_mismatch`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_indices_values_mism...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_invalid_alpha_beta`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_invalid_alpha_beta(...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_invalid_distance_type`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_invalid_distance_ty...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_invalid_index_params`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_invalid_index_param...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_knn_with_invalid_index_type`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_knn_with_invalid_index_type(...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_scan`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_sparse_scan" + suffix, ConflictType.Ignore)
        tabl...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_sparse_with_invalid_table_params`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_sparse_with_invalid_table_params(se...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_tensor_scan`

```
    @pytest.mark.parametrize("query_elem_t", ["float32", "float16", "bfloat16"])
    def test_tensor_scan(self, check_data, save_elem_t, query_elem_t,...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_tensor_scan_with_invalid_data_type`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_tensor_scan_with_invalid_data_type(...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_tensor_scan_with_invalid_extra_option`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_tensor_scan_with_invalid_extra_opti...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_valid_embedding_data`

```
    ])
    def test_valid_embedding_data(self, check_data, embedding_data, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_valid_embedding_data_type`

```
    ])
    def test_valid_embedding_data_type(self, check_data, embedding_data, embedding_data_type, suffix):
        db_obj = self.infinity_obj.get_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_various_distance_type`

```
    ])
    def test_various_distance_type(self, check_data, embedding_data, embedding_data_type,
                                   distance_type, suf...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_various_topn`

```
    ])
    def test_various_topn(self, check_data, topn, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_fulltext_match_with_invalid_columns`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_with_fulltext_match_with_invalid_co...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_fulltext_match_with_invalid_words`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_with_fulltext_match_with_invalid_wo...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_fulltext_match_with_valid_columns`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_with_fulltext_match_with_valid_colu...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_fulltext_match_with_valid_words`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_with_fulltext_match_with_valid_word...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_index`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_with_index_before(self, check_data, index_column_name, knn_column_name,
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_index_after`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_with_index_after(self, check_data,
                              index_co...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_index_before`

```
    @pytest.mark.parametrize("knn_distance_type", ["l2", "ip"])
    def test_with_index_before(self, check_data, index_column_name, knn_column_name,
 ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_multiple_fusion`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_with_multiple_fusion(self, check_da...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_various_fulltext_match`

```
    # sql:
    # create table test_with_various_fulltext_match_http(doctitle varchar, docdate varchar, body varchar, num int, vec embedding(float, 4))...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_various_fulltext_match_http`

```
    # sql:
    # create table test_with_various_fulltext_match_http(doctitle varchar, docdate varchar, body varchar, num int, vec embedding(float, 4))...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_with_various_index_knn_distance_combination`

```
    @pytest.mark.parametrize("index_type", [common_index.IndexType.Hnsw, common_index.IndexType.IVF])
    def test_with_various_index_knn_distance_com...
```

[↑ Back to docs](test_knn_py_docs.md)

### `test_zero_dimension_tensor_scan`

```
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero_dimension_tensor_scan(...
```

[↑ Back to docs](test_knn_py_docs.md)

### `testing`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
from polars.testing import assert_frame_not_equal as pl_ass...
```

[↑ Back to docs](test_knn_py_docs.md)

### `text`

```
                             indirect=True)
    def test_fulltext_operator_option(self, check_data, suffix):
        db_obj = self.infinity_obj.get_da...
```

[↑ Back to docs](test_knn_py_docs.md)

### `than`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `that`

```

    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsea...
```

[↑ Back to docs](test_knn_py_docs.md)

### `the`

```
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type...
```

[↑ Back to docs](test_knn_py_docs.md)

### `threshold`

```
        res, extra_result = table_obj.output(["c1", "_distance"]).match_dense('c2', [0, 0, 0], "uint8", "l2", 10,
                                    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `throw`

```
                                          {'SCORE': dtype('float32')}))
        # expect throw
        print('No operator option for query "TO BE OR N...
```

[↑ Back to docs](test_knn_py_docs.md)

### `title`

```
        table_obj = db_obj.create_table("test_fulltext_operator_option" + suffix,
                                        {"doctitle": {"type": "varch...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tmp_20240116`

```
class TestInfinity:
    @pytest.mark.parametrize("check_data", [{"file_name": "tmp_20240116.csv",
                                             "data_d...
```

[↑ Back to docs](test_knn_py_docs.md)

### `to_df`

```
        # table_obj = db_obj.get_table("fix_tmp_20240116")
        # res = table_obj.output(["variant_id"]).to_df()

```

[↑ Back to docs](test_knn_py_docs.md)

### `to_pl`

```
        # res = table_obj.output(["variant_id", "query_price"]).match_dense('gender_vector', [1.0] * 768, "float", "ip",
        #                    ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `to_result`

```
        with pytest.raises(InfinityException):
            table_obj.output(["c1", "_distance"]).match_dense('c2', [0, 0, 0], "int8", "l2", 10).to_res...
```

[↑ Back to docs](test_knn_py_docs.md)

### `tolerance`

```
        def commom_rows(df1: pl.DataFrame, df2: pl.DataFrame):
            tolerance = 1e-5
            joined = df1.join(
```

[↑ Back to docs](test_knn_py_docs.md)

### `tolist`

```
        brute_force_res, extra_result = table_obj.output(["page_no", "SIMILARITY()"]).match_dense(
            "page_multivec", query_multivector.flat...
```

[↑ Back to docs](test_knn_py_docs.md)

### `topk`

```

        table_obj.alter_index("idx1", {"topk": "3", "bp_reorder": ""})

```

[↑ Back to docs](test_knn_py_docs.md)

### `topn`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    @pytest.mark.parametrize("topn", [
        (...
```

[↑ Back to docs](test_knn_py_docs.md)

### `true`

```

        # true
        # search
```

[↑ Back to docs](test_knn_py_docs.md)

### `tuples`

```
        topK_maxsims = maxsims[:topK]
        # Convert list of tuples to dictionary format for Polars DataFrame
        topK_res = pl.DataFrame(
```

[↑ Back to docs](test_knn_py_docs.md)

### `two`

```

        # calculate maxsim between two multivectors
        def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](test_knn_py_docs.md)

### `type`

```
from polars.testing import assert_frame_not_equal as pl_assert_frame_not_equal
from numpy import dtype

```

[↑ Back to docs](test_knn_py_docs.md)


## U

### `UnrecoverableException`

```
    @pytest.mark.skip(
        reason="UnrecoverableException The tensor column basic embedding dimension should be greater than 0")
    def test_zero...
```

[↑ Back to docs](test_knn_py_docs.md)

### `uint8`

```
            "c1": {"type": "int"},
            "c2": {"type": "vector,3,uint8"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_knn_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_knn_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_knn_py_docs.md)

### `using`

```
    # create table test_with_various_fulltext_match_http(doctitle varchar, docdate varchar, body varchar, num int, vec embedding(float, 4));
    # cre...
```

[↑ Back to docs](test_knn_py_docs.md)

### `utils`

```
from infinity.common import ConflictType, InfinityException, SparseVector
from common.utils import copy_data, generate_commas_enwiki
import pandas as ...
```

[↑ Back to docs](test_knn_py_docs.md)


## V

### `valid_lvq`

```
        with pytest.raises(InfinityException):
            table_obj.create_index("invalid_lvq", index.IndexInfo("c2", index.IndexType.Hnsw,
         ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `value`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_knn_py_docs.md)

### `values`

```
import pytest
from common import common_values
from common import common_index
```

[↑ Back to docs](test_knn_py_docs.md)

### `var`

```
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `varchar`

```
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `variant_id`

```
        table_obj = db_obj.create_table("fix_tmp_20240116" + suffix, {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"t...
```

[↑ Back to docs](test_knn_py_docs.md)

### `vec`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `vector`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_knn_py_docs.md)

### `vectors`

```
    def test_multivector_f32(self, embedding_dimension, suffix):
        # generate normalized vectors
        import numpy as np
```

[↑ Back to docs](test_knn_py_docs.md)


## W

### `white`

```
    # copy test_with_various_fulltext_match_http from '/home/huikong/Code/work/infinity/test/data/csv/enwiki_embedding_99_commas.csv' with(delimiter '...
```

[↑ Back to docs](test_knn_py_docs.md)

### `with`

```
            {'c1': dtype('int32'), 'DISTANCE': dtype('float32')}))
        with pytest.raises(InfinityException):
            table_obj.create_index("...
```

[↑ Back to docs](test_knn_py_docs.md)

### `with_columns`

```
                suffix="_right"
            ).with_columns([
                (pl.col("SIMILARITY") - pl.col("SIMILARITY_right")).alias("diff")
```

[↑ Back to docs](test_knn_py_docs.md)

### `word`

```

    @pytest.mark.parametrize("match_param_2", ["a word a segment",
                                               "body=Greek"])
```

[↑ Back to docs](test_knn_py_docs.md)

### `work`

```
    # create index my_index on test_with_various_fulltext_match_http(body) using fulltext with(analyzer=standard);
    # copy test_with_various_fullte...
```

[↑ Back to docs](test_knn_py_docs.md)

### `www`

```
    # "^5" indicates the point that column "body" get multipy by 5, default is multipy by 1
    # refer to https://www.elastic.co/guide/en/elasticsear...
```

[↑ Back to docs](test_knn_py_docs.md)


## X

### `xfail`

```
                                             pytest.param("query_price"),
                                             # pytest.param(1, marks=pytest....
```

[↑ Back to docs](test_knn_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_knn_py_docs.md)


## _

### `_distance`

```
            {'c1': dtype('int32')}))
        res, extra_result = table_obj.output(["c1", "_distance"]).match_dense('c2', [0, 0, 0], "uint8", "l2",
   ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_knn_py_docs.md)

### `_right`

```
                how="inner",
                suffix="_right"
            ).with_columns([
```

[↑ Back to docs](test_knn_py_docs.md)

### `_row_id`

```
        # true
        res, extra_result = table_obj.output(["variant_id", "_row_id"]).match_dense("gender_vector", [1.0] * 4, "float",
              ...
```

[↑ Back to docs](test_knn_py_docs.md)

### `_score`

```
        print('Test fulltext operator OR for query "TO BE OR NOT":')
        print(table_obj.output(["*", "_row_id", "_score"]).match_text("body^5", "...
```

[↑ Back to docs](test_knn_py_docs.md)

### `_similarity`

```
        table_obj.import_data(test_csv_dir, None)
        res, extra_result = table_obj.output(["variant_id", "_row_id", "_similarity"]).match_dense(
...
```

[↑ Back to docs](test_knn_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
