# Keywords Index: test_select.py

**Source:** `python/test_pysdk/test_select.py`
**Total Keywords:** 319

---


## A

### `ABC`

```
            [{"c1": 'a', "c2": 'A'}, {"c1": 'b', "c2": 'B'}, {"c1": 'c', "c2": 'C'}, {"c1": 'd', "c2": 'D'},
             {"c1": 'abc', "c2": 'ABC'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `ABCDEFGHIJKLMN`

```
        table_obj.insert(
            [{"c1": 'abc', "c2": 'ABC'}, {"c1": 'a123', "c2": 'a123'}, {"c1": 'c', "c2": 'C'}, {"c1": 'abcdefghijklmn', "c2"...
```

[↑ Back to docs](test_select_py_docs.md)

### `ABS`

```
        pd.testing.assert_frame_equal(res,
                                      pd.DataFrame({"(-(ABS(num)) - 1)": (-2.0, -3.0)}))
        res = db_o...
```

[↑ Back to docs](test_select_py_docs.md)

### `Asc`

```

        res, extra_res = table_obj.output(["c1", "c2"]).sort([["c2", SortType.Asc], ["c1", SortType.Desc]]).to_df()
        pd.testing.assert_frame_e...
```

[↑ Back to docs](test_select_py_docs.md)

### `a123`

```
        table_obj.insert(
            [{"c1": 'abc', "c2": 'ABC'}, {"c1": 'a123', "c2": 'a123'}, {"c1": 'c', "c2": 'C'}, {"c1": 'abcdefghijklmn', "c2"...
```

[↑ Back to docs](test_select_py_docs.md)

### `abc`

```
            [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
             {"c1": 'abc', "c2": 'abc'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `abcdefghijklmn`

```
        table_obj.insert(
            [{"c1": 'abc', "c2": 'ABC'}, {"c1": 'a123', "c2": 'a123'}, {"c1": 'c', "c2": 'C'}, {"c1": 'abcdefghijklmn', "c2"...
```

[↑ Back to docs](test_select_py_docs.md)

### `abs`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `add`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        res, extra_result = table_obj.output(["*"]).filte...
```

[↑ Back to docs](test_select_py_docs.md)

### `all`

```
            - 'test_select'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `and`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_select_py_docs.md)

### `apis`

```
        """
        target: test table select apis
        method:
```

[↑ Back to docs](test_select_py_docs.md)

### `append`

```

        d_list.append("2024-09-23")
        t_list.append("20:45:11")
```

[↑ Back to docs](test_select_py_docs.md)

### `assert`

```

        assert table_obj is not None

```

[↑ Back to docs](test_select_py_docs.md)

### `assert_frame_equal`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -8...
```

[↑ Back to docs](test_select_py_docs.md)

### `astype`

```
                                                         'c2': (-3, -2, -1, 0, 1, 2, 3, -8, -7, -6, 7, 8, 9)})
                                      ....
```

[↑ Back to docs](test_select_py_docs.md)

### `avg`

```
                - -203.3
            - select avg(c2) from test_select_aggregate
                - 2.387692308
```

[↑ Back to docs](test_select_py_docs.md)


## B

### `bbc`

```
            [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
             {"c1": 'abc', "c2": 'abc'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `bbcc`

```
            [{"c1": 'a', "c2": 'A'}, {"c1": 'b', "c2": 'B'}, {"c1": 'c', "c2": 'C'}, {"c1": 'd', "c2": 'D'},
             {"c1": 'abc', "c2": 'ABC'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `bcc`

```
            [{"c1": 'a', "c2": 'A'}, {"c1": 'b', "c2": 'B'}, {"c1": 'c', "c2": 'C'}, {"c1": 'd', "c2": 'D'},
             {"c1": 'abc', "c2": 'ABC'}, ...
```

[↑ Back to docs](test_select_py_docs.md)


## C

### `CBA`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'reverse(c1)': ('cba', '321a', 'c', 'nmlkjihgfedcba'),
                                      ...
```

[↑ Back to docs](test_select_py_docs.md)

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_select_py_docs.md)

### `Consistent`

```
            - select * from test_select
                - Consistent with 2. Insert
            - select c1, c2 from test_select
```

[↑ Back to docs](test_select_py_docs.md)

### `c1_2`

```
        res, extra_result = table_obj.output(["c1", "c1"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (), 'c1_2': ()}).ast...
```

[↑ Back to docs](test_select_py_docs.md)

### `cba`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'reverse(c1)': ('cba', '321a', 'c', 'nmlkjihgfedcba'),
                   ...
```

[↑ Back to docs](test_select_py_docs.md)

### `cbc`

```
            [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
             {"c1": 'abc', "c2": 'abc'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `cbcc`

```
            [{"c1": 'a', "c2": 'A'}, {"c1": 'b', "c2": 'B'}, {"c1": 'c', "c2": 'C'}, {"c1": 'd', "c2": 'D'},
             {"c1": 'abc', "c2": 'ABC'}, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `ceil`

```

        res, extra_res = table_obj.output(["c1", "ceil(c2)"]).to_df()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `century`

```

    def test_select_century(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `char_length`

```

    def test_select_varchar_length(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `char_position`

```

        res, extra_res = table_obj.output(["*"]).filter("char_position(c1, c2) <> 0").to_df()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `check_data`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_select_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_select_py_docs.md)

### `column`

```
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, imports the data into...
```

[↑ Back to docs](test_select_py_docs.md)

### `common`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_select_py_docs.md)

### `common_values`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_select_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_select_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_select_py_docs.md)

### `constraints`

```
            "test_select" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type"...
```

[↑ Back to docs](test_select_py_docs.md)

### `copy_data`

```
from infinity_http import infinity_http
from common.utils import copy_data

```

[↑ Back to docs](test_select_py_docs.md)

### `count`

```
        3. select
            - select count(*) from test_select_aggregate
                - 13
```

[↑ Back to docs](test_select_py_docs.md)

### `create`

```
        method:
        1. create tables
            - 'test_select'
```

[↑ Back to docs](test_select_py_docs.md)

### `create_index`

```
                          {"num": 3, "doc": "third text many words"}])
        table_obj.create_index("my_ft_index", index.IndexInfo("doc", index.Inde...
```

[↑ Back to docs](test_select_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_select" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_select" + suffix, {
```

[↑ Back to docs](test_select_py_docs.md)

### `creates`

```
        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `csv`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_select_py_docs.md)


## D

### `DATE`

```
            - select * from test_select_datetime
            - select c1, c2 from test_select_datetime where c1=DATE '2024-09-23'
            - select...
```

[↑ Back to docs](test_select_py_docs.md)

### `DATETIME`

```
            - select * from test_select_datetime where c2=TIME '21:44:33'
            - select * from test_select_datetime where c3=DATETIME '2021-03-...
```

[↑ Back to docs](test_select_py_docs.md)

### `DataFrame`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -8...
```

[↑ Back to docs](test_select_py_docs.md)

### `Desc`

```

        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table,...
```

[↑ Back to docs](test_select_py_docs.md)

### `Description`

```

        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table,...
```

[↑ Back to docs](test_select_py_docs.md)

### `d_list`

```

        d_list = list()
        t_list = list()
```

[↑ Back to docs](test_select_py_docs.md)

### `data`

```
from infinity_http import infinity_http
from common.utils import copy_data

```

[↑ Back to docs](test_select_py_docs.md)

### `data_dir`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_select_py_docs.md)

### `database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `date`

```

    def test_select_datetime(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `datepart`

```

        res, extra_res = table_obj.output(["datepart(c4, c1)", "datepart(c4, c2)", "datepart(c5, c3)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `datetime`

```

    def test_select_datetime(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `day`

```

    def test_select_day(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `day_of_month`

```

    def test_select_day_of_month(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `day_of_monthc2`

```
        assert res['dayofmonth(c1)'][0] == 23, "The value of day_of_month(c1) should be 23"
        assert res['dayofmonth(c2)'][0] == 26, "The value ...
```

[↑ Back to docs](test_select_py_docs.md)

### `day_of_week`

```

    def test_select_day_of_week(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `day_of_year`

```

    def test_select_day_of_year(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `day_of_yearc2`

```
        assert res['dayofyear(c1)'][0] == 267, "The value of day_of_year(c1) should be 267"
        assert res['dayofyear(c2)'][0] == 146, "The value ...
```

[↑ Back to docs](test_select_py_docs.md)

### `dayofmonth`

```

        res, extra_res = table_obj.output(["dayofmonth(c1)", "dayofmonth(c2)", "dayofmonth(c3)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `dayofweek`

```

        res, extra_res = table_obj.output(["dayofweek(c1)", "dayofweek(c2)", "dayofweek(c3)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `dayofyear`

```

        res, extra_res = table_obj.output(["dayofyear(c1)", "dayofyear(c2)", "dayofyear(c3)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `dbc`

```
             {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc', "c2": 'bbc'}, {"c1": 'cbc', "c2": 'cbc'},
             {"c1": 'dbc', "c2": 'dbc'}])

```

[↑ Back to docs](test_select_py_docs.md)

### `dbcc`

```
             {"c1": 'abc', "c2": 'ABC'}, {"c1": 'bbcc', "c2": 'bbc'}, {"c1": 'cbcc', "c2": 'cbc'},
             {"c1": 'dbcc', "c2": 'dbc'}, ])

```

[↑ Back to docs](test_select_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_select_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `default_field`

```
            res, extra_result = table_obj.output(["*"]).filter(
                "filter_text('', 'first second', 'default_field=doc;minimum_should_mat...
```

[↑ Back to docs](test_select_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_select_py_docs.md)

### `doc`

```
        table_obj = db_obj.create_table("test_filter_fulltext" + suffix,
                                        {"num": {"type": "int"}, "doc": {"typ...
```

[↑ Back to docs](test_select_py_docs.md)

### `double`

```
                            {"c1": {"type": "integer"},
                             "c2": {"type": "double"}}, ConflictType.Error)
        table_obj ...
```

[↑ Back to docs](test_select_py_docs.md)

### `drop`

```
            - select * from test_select where ((-c1) in (1, 2, 3))
        4. drop tables
            - 'test_select'
```

[↑ Back to docs](test_select_py_docs.md)

### `drop_table`

```
        # infinity
        db_obj.drop_table("test_select" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_select_py_docs.md)

### `dt_list`

```
        t_list = list()
        dt_list = list()
        ts_list = list()
```

[↑ Back to docs](test_select_py_docs.md)

### `dtype`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_select_py_docs.md)


## E

### `Error`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_select_py_docs.md)

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_select_py_docs.md)

### `Example`

```

        Example Usage:
        test_obj = TestSelect()
```

[↑ Back to docs](test_select_py_docs.md)

### `Exception`

```
        # TODO add more filter function
        with pytest.raises(Exception):
            res, extra_result = table_obj.output(["*"]).filter(filter_l...
```

[↑ Back to docs](test_select_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_select_py_docs.md)

### `embedding`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `embedding_float_dim4`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_float_dim4.csv",
                                             "data_dir": common...
```

[↑ Back to docs](test_select_py_docs.md)

### `embedding_int_dim3`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `embeddings`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `epoch`

```

    def test_select_epoch(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `era`

```
            - 'test_select'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `error_code`

```
             {"c1": 2, "c2": 2}, {"c1": 3, "c2": 3}])
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_select_py_docs.md)

### `errors`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](test_select_py_docs.md)

### `exists`

```
        test_csv_dir = test_dir + "embedding_int_dim3.csv"
        assert os.path.exists(test_csv_dir)

```

[↑ Back to docs](test_select_py_docs.md)

### `expect`

```
            - 'test_select'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `expect_result`

```
        def test_func():
            expect_result = pd.DataFrame({'num': (1,), "doc": "first text"}).astype({'num': dtype('int32')})
            res,...
```

[↑ Back to docs](test_select_py_docs.md)

### `extra_res`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -...
```

[↑ Back to docs](test_select_py_docs.md)

### `extra_result`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -...
```

[↑ Back to docs](test_select_py_docs.md)


## F

### `FILTER_FULLTEXT`

```
            pd.testing.assert_frame_equal(pd.DataFrame({
                "(FILTER_FULLTEXT('doc', 'second') OR (num > 2))": (False, True, True),
     ...
```

[↑ Back to docs](test_select_py_docs.md)

### `False`

```
            pd.testing.assert_frame_equal(pd.DataFrame({
                "(FILTER_FULLTEXT('doc', 'second') OR (num > 2))": (False, True, True),
     ...
```

[↑ Back to docs](test_select_py_docs.md)

### `FullText`

```
                          {"num": 3, "doc": "third text many words"}])
        table_obj.create_index("my_ft_index", index.IndexInfo("doc", index.Inde...
```

[↑ Back to docs](test_select_py_docs.md)

### `file_name`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `filter`

```
        res, extra_result = table_obj.output(
            ["c1 + c2"]).filter("c1 = 3").to_df()
        pd.testing.assert_frame_equal(res, pd.DataFram...
```

[↑ Back to docs](test_select_py_docs.md)

### `filter_fulltext`

```

    def test_filter_fulltext(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `filter_list`

```

    @pytest.mark.parametrize("filter_list", [
        "c1 > 10",
```

[↑ Back to docs](test_select_py_docs.md)

### `filter_text`

```
            res, extra_result = table_obj.output(["*"]).filter(
                "filter_text('doc', 'first text', 'minimum_should_match=100%')").to_df...
```

[↑ Back to docs](test_select_py_docs.md)

### `first`

```
                                        {"num": {"type": "int"}, "doc": {"type": "varchar"}}, ConflictType.Error)
        table_obj.insert([{"num": 1,...
```

[↑ Back to docs](test_select_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_select_py_docs.md)

### `float`

```
                - c1 int primary key
                - c2 float not null
        2. insert
```

[↑ Back to docs](test_select_py_docs.md)

### `float32`

```
                                          [0.3, 0.2, 0.1, 0.4], [0.4, 0.3, 0.2, 0.1])})
                                      .astype({'c1': dtype('fl...
```

[↑ Back to docs](test_select_py_docs.md)

### `float64`

```
        db_obj.drop_table("test_neg_func" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table("test_neg_func" + suffix, {"num": {"t...
```

[↑ Back to docs](test_select_py_docs.md)

### `floor`

```

        res, extra_res = table_obj.output(["c1", "floor(c2)"]).to_df()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `for`

```
        res, extra_result = table_obj.output(["*"]).to_pl()
        for i in range(3):
            assert res.item(i, 0) == d_list[i] and res.item(i, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `from`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_select_py_docs.md)

### `function`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `functionality`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)


## G

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")

```

[↑ Back to docs](test_select_py_docs.md)

### `get_table`

```
                             "c2": {"type": "varchar", "constraints": ["not null"]}}, ConflictType.Error)
        table_obj = db_obj.get_table("test_s...
```

[↑ Back to docs](test_select_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_select_py_docs.md)


## H

### `height`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 13
        ...
```

[↑ Back to docs](test_select_py_docs.md)

### `hour`

```
    
    def test_select_hour(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_select_py_docs.md)


## I

### `Ignore`

```
        # infinity
        db_obj.drop_table("test_select" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_select_py_docs.md)

### `IndexInfo`

```
                          {"num": 3, "doc": "third text many words"}])
        table_obj.create_index("my_ft_index", index.IndexInfo("doc", index.Inde...
```

[↑ Back to docs](test_select_py_docs.md)

### `IndexType`

```
                          {"num": 3, "doc": "third text many words"}])
        table_obj.create_index("my_ft_index", index.IndexInfo("doc", index.Inde...
```

[↑ Back to docs](test_select_py_docs.md)

### `Infinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    # def test_version(self):
```

[↑ Back to docs](test_select_py_docs.md)

### `Insert`

```
            - select * from test_select
                - Consistent with 2. Insert
            - select c1, c2 from test_select
```

[↑ Back to docs](test_select_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_select_py_docs.md)

### `import_data`

```

        res = table_obj.import_data(test_csv_dir, None)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_select_py_docs.md)

### `imports`

```
        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](test_select_py_docs.md)

### `indirect`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
from common.utils import copy_data
```

[↑ Back to docs](test_select_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_select_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_select_py_docs.md)

### `int`

```
            - 'test_select'
                - c1 int primary key
                - c2 int not null
```

[↑ Back to docs](test_select_py_docs.md)

### `int32`

```
                                                         'c2': (-3, -2, -1, 0, 1, 2, 3, -8, -7, -6, 7, 8, 9)})
                                      ....
```

[↑ Back to docs](test_select_py_docs.md)

### `int64`

```
        # pd.testing.assert_frame_equal(res, pd.DataFrame({'ROW_ID': (12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0)})
        #                           ...
```

[↑ Back to docs](test_select_py_docs.md)

### `integer`

```
        db_obj.create_table("test_select_sqrt" + suffix,
                            {"c1": {"type": "integer"},
                             "c2": {"...
```

[↑ Back to docs](test_select_py_docs.md)

### `into`

```
        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `item`

```
        for i in range(3):
            assert res.item(i, 0) == d_list[i] and res.item(i, 1) == t_list[i] and res.item(i, 2) == dt_list[
             ...
```

[↑ Back to docs](test_select_py_docs.md)


## K

### `key`

```
            - 'test_select'
                - c1 int primary key
                - c2 int not null
```

[↑ Back to docs](test_select_py_docs.md)


## L

### `large`

```
        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `list`

```

        d_list = list()
        t_list = list()
```

[↑ Back to docs](test_select_py_docs.md)

### `ltrim`

```

        res, extra_res = table_obj.output(["*"]).filter("ltrim(c1) = c2").to_df()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)


## M

### `Method`

```
        """
        Method: test_select_embedding_float
        This method performs a series of tests on the `test_select_embedding_float` table in t...
```

[↑ Back to docs](test_select_py_docs.md)

### `many`

```
        table_obj.insert([{"num": 1, "doc": "first text"}, {"num": 2, "doc": "second text multiple"},
                          {"num": 3, "doc": "thi...
```

[↑ Back to docs](test_select_py_docs.md)

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_select_py_docs.md)

### `max`

```
                - 13
            - select max(c1) from test_select_aggregate
                - 90
```

[↑ Back to docs](test_select_py_docs.md)

### `method`

```
        target: test table select apis
        method:
        1. create tables
```

[↑ Back to docs](test_select_py_docs.md)

### `methods`

```
        target: test table select apis
        methods:
        1. create tables
```

[↑ Back to docs](test_select_py_docs.md)

### `min`

```
                - 90
            - select min(c2) from test_select_aggregate
                - -19
```

[↑ Back to docs](test_select_py_docs.md)

### `minimum_should_match`

```
            res, extra_result = table_obj.output(["*"]).filter(
                "filter_text('doc', 'first text', 'minimum_should_match=100%')").to_df...
```

[↑ Back to docs](test_select_py_docs.md)

### `minute`

```
    
    def test_select_minute(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `month`

```

    def test_select_month(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `more`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        res, extra_result = table_obj.output(["*"]).filte...
```

[↑ Back to docs](test_select_py_docs.md)

### `multiple`

```
                                        {"num": {"type": "int"}, "doc": {"type": "varchar"}}, ConflictType.Error)
        table_obj.insert([{"num": 1,...
```

[↑ Back to docs](test_select_py_docs.md)

### `my_ft_index`

```
                          {"num": 3, "doc": "third text many words"}])
        table_obj.create_index("my_ft_index", index.IndexInfo("doc", index.Inde...
```

[↑ Back to docs](test_select_py_docs.md)

### `my_sc_index`

```
        test_func()
        table_obj.create_index("my_sc_index", index.IndexInfo("num", index.IndexType.Secondary), ConflictType.Error)
        test_...
```

[↑ Back to docs](test_select_py_docs.md)


## N

### `NMLKJIHGFEDCBA`

```
        pd.testing.assert_frame_equal(res, pd.DataFrame({'reverse(c1)': ('cba', '321a', 'c', 'nmlkjihgfedcba'),
                                      ...
```

[↑ Back to docs](test_select_py_docs.md)

### `None`

```

        assert table_obj is not None

```

[↑ Back to docs](test_select_py_docs.md)

### `nmlkjihgfedcba`

```
        print(res)
        pd.testing.assert_frame_equal(res, pd.DataFrame({'reverse(c1)': ('cba', '321a', 'c', 'nmlkjihgfedcba'),
                   ...
```

[↑ Back to docs](test_select_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `null`

```
                - c1 int primary key
                - c2 int not null
        2. insert
```

[↑ Back to docs](test_select_py_docs.md)

### `num`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_select_py_docs.md)

### `numpy`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_select_py_docs.md)


## O

### `object`

```
                                                         })
                                      .astype({'(c1 trunc 14)': dtype('object'), '(c2 trun...
```

[↑ Back to docs](test_select_py_docs.md)

### `operations`

```
            - 'test_select'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `output`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -...
```

[↑ Back to docs](test_select_py_docs.md)


## P

### `Parameters`

```

        Parameters:
        None
```

[↑ Back to docs](test_select_py_docs.md)

### `pandas`

```
import os
import pandas as pd
import pytest
```

[↑ Back to docs](test_select_py_docs.md)

### `param`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_v...
```

[↑ Back to docs](test_select_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_select_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `performs`

```
        Method: test_select_embedding_float
        This method performs a series of tests on the `test_select_embedding_float` table in the Infinity ...
```

[↑ Back to docs](test_select_py_docs.md)

### `primary`

```
            - 'test_select'
                - c1 int primary key
                - c2 int not null
```

[↑ Back to docs](test_select_py_docs.md)

### `print`

```
        res, extra_result = table_obj.output(["min(c1) + max(c2)"]).to_pl()
        print(res)
        res, extra_result = table_obj.output(["sum(c1)"...
```

[↑ Back to docs](test_select_py_docs.md)

### `pytest`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_select_py_docs.md)


## Q

### `quarter`

```

    def test_select_quarter(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)


## R

### `ROW_ID`

```
        res, extra_res = table_obj.output(["_row_id"]).sort([["_row_id", SortType.Desc]]).to_df()
        # pd.testing.assert_frame_equal(res, pd.Data...
```

[↑ Back to docs](test_select_py_docs.md)

### `Return`

```

        Return Type:
        None
```

[↑ Back to docs](test_select_py_docs.md)

### `Returns`

```

        Returns:
        None
```

[↑ Back to docs](test_select_py_docs.md)

### `raises`

```
        # TODO add more filter function
        with pytest.raises(Exception):
            res, extra_result = table_obj.output(["*"]).filter(filter_l...
```

[↑ Back to docs](test_select_py_docs.md)

### `range`

```
        res, extra_result = table_obj.output(["*"]).to_pl()
        for i in range(3):
            assert res.item(i, 0) == d_list[i] and res.item(i, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `regex`

```

    def test_select_regex(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_select_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_select_py_docs.md)

### `retrieves`

```
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, imports the data into...
```

[↑ Back to docs](test_select_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_select_py_docs.md)

### `reverse`

```

    def test_select_reverse(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `round`

```

    def test_select_round(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `rtrim`

```

        res, extra_res = table_obj.output(["*"]).filter("rtrim(c1) = c2").to_df()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)


## S

### `Secondary`

```
        test_func()
        table_obj.create_index("my_sc_index", index.IndexInfo("num", index.IndexType.Secondary), ConflictType.Error)
        test_...
```

[↑ Back to docs](test_select_py_docs.md)

### `SortType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_select_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_select_py_docs.md)

### `searches`

```
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, imports the data into...
```

[↑ Back to docs](test_select_py_docs.md)

### `second`

```
                                        {"num": {"type": "int"}, "doc": {"type": "varchar"}}, ConflictType.Error)
        table_obj.insert([{"num": 1,...
```

[↑ Back to docs](test_select_py_docs.md)

### `select`

```
    #     self.test_infinity_obj._test_version()
    def test_select(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `selecting`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `selection`

```
        Description:
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, ...
```

[↑ Back to docs](test_select_py_docs.md)

### `self`

```
class TestInfinity:
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
```

[↑ Back to docs](test_select_py_docs.md)

### `series`

```
        Method: test_select_embedding_float
        This method performs a series of tests on the `test_select_embedding_float` table in the Infinity ...
```

[↑ Back to docs](test_select_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_select_py_docs.md)

### `should`

```
            res, extra_result = table_obj.output(["*"]).filter(
                "filter_text('doc', 'first text', 'minimum_should_match=100%')").to_df...
```

[↑ Back to docs](test_select_py_docs.md)

### `skip_if_http`

```

    @pytest.mark.usefixtures("skip_if_http")
    def test_select_same_output(self, suffix):
```

[↑ Back to docs](test_select_py_docs.md)

### `sort`

```

    def test_sort(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `specific`

```
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, imports the data into...
```

[↑ Back to docs](test_select_py_docs.md)

### `sqrt`

```

    def test_select_sqrt(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `str`

```
            "test_select" + suffix, {
                "c1": {"type": "int", "constraints": ["primary key", "not null"]},
                "c2": {"type"...
```

[↑ Back to docs](test_select_py_docs.md)

### `str_`

```
                                                         'reverse(c2)': ('CBA', '321a', 'C', 'NMLKJIHGFEDCBA')})
                                     ...
```

[↑ Back to docs](test_select_py_docs.md)

### `substring`

```

    def test_select_substring(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `successfully`

```
            - 'test_select'
        expect: all operations successfully
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_select_py_docs.md)

### `sum`

```
                - 32'
            - select sum(c1) from test_select_aggregate
                - -203.3
```

[↑ Back to docs](test_select_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_select_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_select_py_docs.md)

### `TEST_TMP_DIR`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_select_py_docs.md)

### `TIME`

```
            - select c1, c2 from test_select_datetime where c1=DATE '2024-09-23'
            - select * from test_select_datetime where c2=TIME '21:44...
```

[↑ Back to docs](test_select_py_docs.md)

### `TODO`

```
                          {"c1": 10000, "c2": 2.0}])
        # TODO add more filter function
        res, extra_result = table_obj.output(["*"]).filte...
```

[↑ Back to docs](test_select_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    # def test_version(self):
```

[↑ Back to docs](test_select_py_docs.md)

### `TestSelect`

```
        """
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the databas...
```

[↑ Back to docs](test_select_py_docs.md)

### `The`

```
        print(res)
        assert res['year(c1)'][0] == 2024, "The value of year(c1) should be 2024"
        assert res['year(c2)'][0] == 2022, "The v...
```

[↑ Back to docs](test_select_py_docs.md)

### `This`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `True`

```
    @pytest.mark.parametrize("check_data", [{"file_name": "embedding_int_dim3.csv",
                                             "data_dir": common_va...
```

[↑ Back to docs](test_select_py_docs.md)

### `Type`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType

```

[↑ Back to docs](test_select_py_docs.md)

### `t_list`

```
        d_list = list()
        t_list = list()
        dt_list = list()
```

[↑ Back to docs](test_select_py_docs.md)

### `table`

```
        """
        target: test table select apis
        method:
```

[↑ Back to docs](test_select_py_docs.md)

### `table_obj`

```
        db_obj.drop_table("test_select" + suffix, ConflictType.Ignore)
        table_obj = db_obj.create_table(
            "test_select" + suffix, {
```

[↑ Back to docs](test_select_py_docs.md)

### `tables`

```
        method:
        1. create tables
            - 'test_select'
```

[↑ Back to docs](test_select_py_docs.md)

### `target`

```
        """
        target: test table select apis
        method:
```

[↑ Back to docs](test_select_py_docs.md)

### `test`

```
import pandas as pd
import pytest
from common import common_values
```

[↑ Back to docs](test_select_py_docs.md)

### `test_csv_dir`

```
        test_dir = "/var/infinity/test_data/"
        test_csv_dir = test_dir + "embedding_int_dim3.csv"
        assert os.path.exists(test_csv_dir)
```

[↑ Back to docs](test_select_py_docs.md)

### `test_data`

```
            copy_data("embedding_int_dim3.csv")
        test_dir = "/var/infinity/test_data/"
        test_csv_dir = test_dir + "embedding_int_dim3.cs...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_dir`

```
            copy_data("embedding_int_dim3.csv")
        test_dir = "/var/infinity/test_data/"
        test_csv_dir = test_dir + "embedding_int_dim3.cs...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_empty_table`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_empty_table(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_filter_fulltext`

```

    def test_filter_fulltext(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_func`

```

        def test_func():
            expect_result = pd.DataFrame({'num': (1,), "doc": "first text"}).astype({'num': dtype('int32')})
```

[↑ Back to docs](test_select_py_docs.md)

### `test_infinity_obj`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_select(self, suffix):
```

[↑ Back to docs](test_select_py_docs.md)

### `test_invalid_filter_expression`

```
    ])
    def test_invalid_filter_expression(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_select_py_docs.md)

### `test_neg_func`

```

    def test_neg_func(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_obj`

```
        Example Usage:
        test_obj = TestSelect()
        test_obj.test_select_embedding()
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select`

```
    #     self.test_infinity_obj._test_version()
    def test_select(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_aggregate`

```

    def test_select_aggregate(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_big`

```

    def test_select_big(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_big_embedding`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_select_big_embedding(self, check_da...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_century`

```

    def test_select_century(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_date_part`

```

    def test_select_date_part(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_datetime`

```

    def test_select_datetime(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_day`

```

    def test_select_day(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_day_of_month`

```

    def test_select_day_of_month(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_day_of_week`

```

    def test_select_day_of_week(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_day_of_year`

```

    def test_select_day_of_year(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_embedding`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_select_embedding_int32(self, check_...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_embedding_float`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_select_embedding_float(self, check_...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_embedding_int32`

```
                                             "data_dir": common_values.TEST_TMP_DIR}], indirect=True)
    def test_select_embedding_int32(self, check_...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_epoch`

```

    def test_select_epoch(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_era`

```

    def test_select_era(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_hour`

```
    
    def test_select_hour(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_minute`

```
    
    def test_select_minute(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_month`

```

    def test_select_month(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_position`

```

    def test_select_position(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_quarter`

```

    def test_select_quarter(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_regex`

```

    def test_select_regex(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_reverse`

```

    def test_select_reverse(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_round`

```

    def test_select_round(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_same_output`

```
    @pytest.mark.usefixtures("skip_if_http")
    def test_select_same_output(self, suffix):
        db_obj = self.infinity_obj.get_database("default_d...
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_second`

```
    
    def test_select_second(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_sqrt`

```

    def test_select_sqrt(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_substring`

```

    def test_select_substring(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_trim`

```

    def test_select_trim(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_truncate`

```
    
    def test_select_truncate(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_upper_lower`

```

    def test_select_upper_lower(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_varchar`

```

    def test_select_varchar(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_varchar_length`

```

    def test_select_varchar_length(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_week_of_year`

```

    def test_select_week_of_year(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_weekday`

```

    def test_select_weekday(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_select_year`

```

    def test_select_year(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_sort`

```

    def test_sort(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `test_valid_filter_expression`

```
    ])
    def test_valid_filter_expression(self, filter_list, suffix):
        # connect
```

[↑ Back to docs](test_select_py_docs.md)

### `test_version`

```
class TestInfinity:
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
```

[↑ Back to docs](test_select_py_docs.md)

### `testing`

```
        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -8...
```

[↑ Back to docs](test_select_py_docs.md)

### `tests`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `text`

```

    def test_filter_fulltext(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `the`

```
        TestSelect.test_select_embedding()
        This method tests the functionality of selecting embeddings from a table in the database.

```

[↑ Back to docs](test_select_py_docs.md)

### `then`

```
        This method performs a series of operations to test the selection of a large embedding from a table. It creates a table, imports the data into...
```

[↑ Back to docs](test_select_py_docs.md)

### `third`

```
        table_obj.insert([{"num": 1, "doc": "first text"}, {"num": 2, "doc": "second text multiple"},
                          {"num": 3, "doc": "thi...
```

[↑ Back to docs](test_select_py_docs.md)

### `time`

```

    def test_select_datetime(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `timestamp`

```
                "c3": {"type": "datetime"},
                "c4": {"type": "timestamp"}},
            ConflictType.Error)
```

[↑ Back to docs](test_select_py_docs.md)

### `to_df`

```

        res, extra_result = table_obj.output(["*"]).to_df()
        pd.testing.assert_frame_equal(res, pd.DataFrame({'c1': (-3, -2, -1, 0, 1, 2, 3, -...
```

[↑ Back to docs](test_select_py_docs.md)

### `to_pl`

```

        res, extra_result = table_obj.output(["*"]).to_pl()
        for i in range(3):
```

[↑ Back to docs](test_select_py_docs.md)

### `trim`

```

    def test_select_trim(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `trunc`

```
    
    def test_select_truncate(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `ts_list`

```
        dt_list = list()
        ts_list = list()

```

[↑ Back to docs](test_select_py_docs.md)

### `type`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_select_py_docs.md)


## U

### `Usage`

```

        Example Usage:
        test_obj = TestSelect()
```

[↑ Back to docs](test_select_py_docs.md)

### `upper`

```

    def test_select_upper_lower(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_select_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_select_py_docs.md)

### `utils`

```
from infinity_http import infinity_http
from common.utils import copy_data

```

[↑ Back to docs](test_select_py_docs.md)


## V

### `value`

```
import pytest
from common import common_values
import infinity
```

[↑ Back to docs](test_select_py_docs.md)

### `var`

```

    def test_select_varchar(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `varchar`

```

    def test_select_varchar(self, suffix):
        """
```

[↑ Back to docs](test_select_py_docs.md)

### `vector`

```
        res = db_obj.create_table("test_select_embedding" + suffix, {
            "c1": {"type": "int"}, "c2": {"type": "vector,3,int"}}, ConflictType...
```

[↑ Back to docs](test_select_py_docs.md)


## W

### `weekday`

```

    def test_select_weekday(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `weekofyear`

```

        res, extra_res = table_obj.output(["weekofyear(c1)", "weekofyear(c2)", "weekofyear(c3)"]).to_pl()
        print(res)
```

[↑ Back to docs](test_select_py_docs.md)

### `where`

```
                - Consistent with 2. Insert
            - select c1 + c2 from test_select where (c1 = 3)
                - 6
```

[↑ Back to docs](test_select_py_docs.md)

### `width`

```
        res, extra_result = table_obj.output(["count(*)"]).to_pl()
        assert res.height == 1 and res.width == 1 and res.item(0, 0) == 13
        ...
```

[↑ Back to docs](test_select_py_docs.md)

### `with`

```
            - select * from test_select
                - Consistent with 2. Insert
            - select c1, c2 from test_select
```

[↑ Back to docs](test_select_py_docs.md)

### `words`

```
        table_obj.insert([{"num": 1, "doc": "first text"}, {"num": 2, "doc": "second text multiple"},
                          {"num": 3, "doc": "thi...
```

[↑ Back to docs](test_select_py_docs.md)


## Y

### `year`

```

    def test_select_year(self, suffix):
        db_obj = self.infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_select_py_docs.md)

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_select_py_docs.md)


## _

### `_row_id`

```
        pytest.param("c1"),
        pytest.param("_row_id"),
        pytest.param("*"),
```

[↑ Back to docs](test_select_py_docs.md)

### `_test_version`

```
    # def test_version(self):
    #     self.test_infinity_obj._test_version()
    def test_select(self, suffix):
```

[↑ Back to docs](test_select_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
