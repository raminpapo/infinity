# Keywords Index: test_rank_features.py

**Source:** `python/test_pysdk/test_rank_features.py`
**Total Keywords:** 258

---


## A

### `All`

```
        basic_scores = res_basic['SCORE'].tolist()
        assert all(score > 0 for score in basic_scores), "All basic scores should be positive"
    ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `abs`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `actual_id`

```
        for i, expected in enumerate(expected_results):
            actual_id = res_rank_sorted.iloc[i]['id']
            actual_score = res_rank_sort...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `actual_score`

```
            actual_id = res_rank_sorted.iloc[i]['id']
            actual_score = res_rank_sorted.iloc[i]['SCORE']

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `affects`

```

        # Verify that feature1 boost affects scores differently based on feature1 values
        res1_sorted = res1.sort_values('id').reset_index(dro...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `all`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `analyzer`

```
            "tag_index",
            index.IndexInfo("tag", index.IndexType.FullText, {"analyzer": "rankfeatures"}),
            ConflictType.Error
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `and`

```

        # Third test: search with multiple features and different boosts
        res2, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `append`

```
        for i in range(10):
            test_data.append({
                "id": f"doc{i}",
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `are`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `ascending`

```
        # Verify that topn=3 results are subset of topn=5 results (top 3 should be same)
        res3_sorted = res3.sort_values('SCORE', ascending=Fal...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `assert`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_rank_features_py_docs.md)


## B

### `Basic`

```
        # Log basic search results
        logging.info("=== Basic fulltext search results (without rank_features) ===")
        for i, row in res_bas...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `based`

```

        # Verify that feature1 boost affects scores differently based on feature1 values
        res1_sorted = res1.sort_values('id').reset_index(dro...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `basic`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `basic_scores`

```
        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
 ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `basic_top3_scores`

```
        scores3 = res3['SCORE'].tolist()
        basic_top3_scores = sorted(basic_scores, reverse=True)[:3]
        assert scores3 != basic_top3_score...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `basic_top5_scores`

```
        scores5 = res5['SCORE'].tolist()
        basic_top5_scores = sorted(basic_scores, reverse=True)[:5]
        assert scores5 != basic_top5_score...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `benefit`

```

        # doc2 should benefit from high feature2 value (0.7) with 3x boost
        # doc1 has feature1=0.8, feature2=0.2, so score = 0.8*1.0 + 0.2*3....
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `boost`

```

        # Second test: search with feature1 boost
        res1, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `boosts`

```

        # Third test: search with multiple features and different boosts
        res2, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `both`

```

        # Should be different from both basic and feature1-only searches
        assert scores2 != basic_scores, "Multiple features should change sco...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## C

### `Clean`

```

        # Clean up
        res = table_obj.drop_index("content_index", ConflictType.Error)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Compare`

```

        # Compare IDs and scores
        for i in range(3):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `ConflictType`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Create`

```

        # Create table
        table_obj = db_obj.create_table(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `cases`

```

    def test_rank_features_error_cases(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `change`

```

        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `changed`

```

        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `cls`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `combinations`

```

        # Verify that different feature combinations produce different scores
        res2_sorted = res2.sort_values('id').reset_index(drop=True)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `common`

```
import logging
from common import common_values
import infinity
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `common_values`

```
import logging
from common import common_values
import infinity
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `compared`

```

        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `comparison`

```

        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `config`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `connect`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity.connect(uri)
    request.cls.uri = uri
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `consistent`

```

        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `content`

```
                "id": {"type": "varchar"},
                "content": {"type": "varchar"},
                "tag": {"type": "varchar"}
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `content_idx`

```
        res = table_obj.create_index(
            "content_idx",
            index.IndexInfo("content", index.IndexType.FullText),
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `content_index`

```
        res = table_obj.create_index(
            "content_index",
            index.IndexInfo("content", index.IndexType.FullText),
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `create_index`

```
        # Create fulltext index on content
        res = table_obj.create_index(
            "content_index",
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `create_table`

```
        # Create table
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)


## D

### `Different`

```
        assert scores2 != basic_scores, "Multiple features should change scores from basic search"
        assert scores2 != scores1, "Different featu...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Drop`

```

        # Drop table if exists
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `data`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `def`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `different`

```

    def test_rank_features_different_weights(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `differently`

```

        # Verify that feature1 boost affects scores differently based on feature1 values
        res1_sorted = res1.sort_values('id').reset_index(dro...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `disconnect`

```
    yield
    request.cls.infinity_obj.disconnect()

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc1`

```
        res = table_obj.insert([
            {"id": "doc1", "content": "test document", "features": '[{"feature1":0.8},{"feature2":0.2}]'},
          ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc1_score`

```
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
        doc1_score = res1_sorted[res1_sorted['id'] == 'doc1']['SCORE'].iloc[0]
 ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc1_score_multi`

```
        # doc2 should now have higher score than in feature1-only test
        doc1_score_multi = res2_sorted[res2_sorted['id'] == 'doc1']['SCORE'].il...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc2`

```
            {"id": "doc1", "content": "test document", "features": '[{"feature1":0.8},{"feature2":0.2}]'},
            {"id": "doc2", "content": "test...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc2_score`

```
        doc1_score = res1_sorted[res1_sorted['id'] == 'doc1']['SCORE'].iloc[0]
        doc2_score = res1_sorted[res1_sorted['id'] == 'doc2']['SCORE']....
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc2_score_multi`

```
        doc1_score_multi = res2_sorted[res2_sorted['id'] == 'doc1']['SCORE'].iloc[0]
        doc2_score_multi = res2_sorted[res2_sorted['id'] == 'doc2...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc3`

```
            {"id": "doc2", "content": "test document", "features": '[{"feature1":0.3},{"feature2":0.7}]'},
            {"id": "doc3", "content": "test...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc3_score`

```
        doc2_score = res1_sorted[res1_sorted['id'] == 'doc2']['SCORE'].iloc[0]
        doc3_score = res1_sorted[res1_sorted['id'] == 'doc3']['SCORE']....
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `doc3_score_multi`

```
        doc2_score_multi = res2_sorted[res2_sorted['id'] == 'doc2']['SCORE'].iloc[0]
        doc3_score_multi = res2_sorted[res2_sorted['id'] == 'doc3...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `document`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `documents`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `drop`

```
        # Drop table if exists
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `drop_index`

```
        # Clean up
        res = table_obj.drop_index("content_index", ConflictType.Error)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `drop_table`

```
        # Drop table if exists
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_rank_features_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Expected`

```

            assert actual_id == expected["id"], f"Expected ID {expected['id']}, got {actual_id}"
            assert abs(actual_score - expected["scor...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `else`

```
        request.cls.infinity_obj = infinity_http()
    else:
        uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `enumerate`

```

        for i, expected in enumerate(expected_results):
            actual_id = res_rank_sorted.iloc[i]['id']
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `error`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `error_code`

```
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `errors`

```
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `exact`

```

        # Verify exact results match expected values from SLT test
        expected_results = [
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `exists`

```

        # Drop table if exists
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `expected`

```

        # Verify exact results match expected values from SLT test
        expected_results = [
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `expected_results`

```
        # Verify exact results match expected values from SLT test
        expected_results = [
            {"id": "2024", "score": 5.267063},
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `extra_result`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## F

### `False`

```
        # Verify that topn=3 results are subset of topn=5 results (top 3 should be same)
        res3_sorted = res3.sort_values('SCORE', ascending=Fal...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Feature1`

```
        scores1 = res1_sorted['SCORE'].tolist()
        assert scores1 != basic_scores, "Feature1 boost should change scores from basic search"

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `First`

```

        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `FullText`

```
            "content_index",
            index.IndexInfo("content", index.IndexType.FullText),
            ConflictType.Error
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Fulltext`

```
        # Log rank_features search results
        logging.info("=== Fulltext search with rank_features results ===")
        for i, row in res_rank.i...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `feature`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `feature1`

```
        res = table_obj.insert([
            {"id": "doc1", "content": "test document", "features": '[{"feature1":0.8},{"feature2":0.2}]'},
          ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `feature2`

```
        res = table_obj.insert([
            {"id": "doc1", "content": "test document", "features": '[{"feature1":0.8},{"feature2":0.2}]'},
          ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `feature3`

```
            {"id": "doc2", "content": "test document", "features": '[{"feature1":0.3},{"feature2":0.7}]'},
            {"id": "doc3", "content": "test...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `features`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `features_idx`

```
        res = table_obj.create_index(
            "features_idx",
            index.IndexInfo("features", index.IndexType.FullText, {"analyzer": "rank...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `for`

```
        logging.info("=== Basic fulltext search results (without rank_features) ===")
        for i, row in res_basic.iterrows():
            logging....
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `from`

```
import logging
from common import common_values
import infinity
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `fulltext`

```

        # Create fulltext index on content
        res = table_obj.create_index(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `functionality`

```
        """
        Test basic rank_features functionality
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)


## G

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `getoption`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `got`

```

            assert actual_id == expected["id"], f"Expected ID {expected['id']}, got {actual_id}"
            assert abs(actual_score - expected["scor...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## H

### `has`

```

        # doc1 has highest feature1 value (0.8), so should have highest score
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `have`

```
        assert all(score > 0 for score in basic_scores), "All basic scores should be positive"
        # All documents have same content, so scores sh...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `having`

```

        # With feature2 having 3x boost and doc2 having highest feature2 value (0.7),
        # doc2 should now have higher score than in feature1-on...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `head`

```
        # Top 3 from topn=5 should match topn=3 results
        top3_from_5 = res5_sorted.head(3)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `hello`

```
        res = table_obj.insert([
            {"id": "2024", "content": "hello world", "tag": '[{"Tag1":1},{"Tag2":2}]'},
            {"id": "2025", "c...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `high`

```

        # doc1 has highest feature1 value (0.8), so should have highest score
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `higher`

```
        # With feature2 having 3x boost and doc2 having highest feature2 value (0.7),
        # doc2 should now have higher score than in feature1-onl...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `highest`

```

        # doc1 has highest feature1 value (0.8), so should have highest score
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_rank_features_py_docs.md)


## I

### `IDs`

```

        # Compare IDs and scores
        for i in range(3):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Ignore`

```
        # Drop table if exists
        res = db_obj.drop_table(table_name, ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `IndexInfo`

```
            "content_index",
            index.IndexInfo("content", index.IndexType.FullText),
            ConflictType.Error
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `IndexType`

```
            "content_index",
            index.IndexInfo("content", index.IndexType.FullText),
            ConflictType.Error
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `InfinityException`

```
import infinity.index as index
from infinity.common import ConflictType, InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Insert`

```

        # Insert test data
        res = table_obj.insert([
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `identical`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `iloc`

```
        for i, expected in enumerate(expected_results):
            actual_id = res_rank_sorted.iloc[i]['id']
            actual_score = res_rank_sort...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `import`

```
import sys
import os
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity.common import ConflictType, InfinityException
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `indexes`

```

        # Create indexes
        res = table_obj.create_index(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
import infinity.index as index
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `infinity_obj`

```
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
    else:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `info`

```
        # Log basic search results
        logging.info("=== Basic fulltext search results (without rank_features) ===")
        for i, row in res_bas...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `iterrows`

```
        logging.info("=== Basic fulltext search results (without rank_features) ===")
        for i, row in res_basic.iterrows():
            logging....
```

[↑ Back to docs](test_rank_features_py_docs.md)


## L

### `Log`

```

        # Log basic search results
        logging.info("=== Basic fulltext search results (without rank_features) ===")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `len`

```
        assert res_basic is not None
        assert len(res_basic) == 3

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `logging`

```
import pytest
import logging
from common import common_values
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `lowest`

```
        # doc1 has highest feature1 value (0.8), so should have highest score
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
  ...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## M

### `Multiple`

```
        # Should be different from both basic and feature1-only searches
        assert scores2 != basic_scores, "Multiple features should change scor...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `mark`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `match`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `match_text`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `middle`

```
        # doc1 has highest feature1 value (0.8), so should have highest score
        # doc3 has middle feature1 value (0.5), doc2 has lowest (0.3)
  ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `more`

```

        # Insert more test data
        test_data = []
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `multiple`

```

        # Third test: search with multiple features and different boosts
        res2, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)


## N

### `None`

```
        )
        assert table_obj is not None

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `now`

```
        # With feature2 having 3x boost and doc2 having highest feature2 value (0.7),
        # doc2 should now have higher score than in feature1-onl...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## O

### `only`

```

        # Should be different from both basic and feature1-only searches
        assert scores2 != basic_scores, "Multiple features should change sco...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `output`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## P

### `parameter`

```
        """
        Test rank_features with topn parameter
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `positive`

```
        basic_scores = res_basic['SCORE'].tolist()
        assert all(score > 0 for score in basic_scores), "All basic scores should be positive"
    ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `produce`

```

        # Verify that different feature combinations produce different scores
        res2_sorted = res2.sort_values('id').reset_index(drop=True)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `proper`

```

        # Test rank_features without proper index - should raise error
        with pytest.raises(InfinityException):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `pytest`

```
import os
import pytest
import logging
```

[↑ Back to docs](test_rank_features_py_docs.md)


## Q

### `query`

```
                "id": f"doc{i}",
                "content": "search query",
                "tags": f'[{{"tag{i % 3}":{0.1 + i * 0.1}}}]'
```

[↑ Back to docs](test_rank_features_py_docs.md)


## R

### `Rank`

```
@pytest.mark.usefixtures("suffix")
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `raise`

```

        # Test rank_features without proper index - should raise error
        with pytest.raises(InfinityException):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `raises`

```
        # Test rank_features without proper index - should raise error
        with pytest.raises(InfinityException):
            table_obj.output(["i...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `range`

```
        test_data = []
        for i in range(10):
            test_data.append({
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `rank_features`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `rank_scores`

```
        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
        assert basic_...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `rankfeatures`

```
            "tag_index",
            index.IndexInfo("tag", index.IndexType.FullText, {"analyzer": "rankfeatures"}),
            ConflictType.Error
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `request`

```
@pytest.fixture(scope="class")
def http(request):
    return request.config.getoption("--http")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res1`

```
        # Second test: search with feature1 boost
        res1, extra_result = table_obj.output(["id", "_score"]).match_text(
            "content",
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res1_sorted`

```
        # Verify that feature1 boost affects scores differently based on feature1 values
        res1_sorted = res1.sort_values('id').reset_index(drop...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res2`

```
        # Third test: search with multiple features and different boosts
        res2, extra_result = table_obj.output(["id", "_score"]).match_text(
 ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res2_sorted`

```
        # Verify that different feature combinations produce different scores
        res2_sorted = res2.sort_values('id').reset_index(drop=True)
    ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res3`

```
        # Second test: search with rank_features and topn=3
        res3, extra_result = table_obj.output(["id", "_score"]).match_text(
            "c...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res3_sorted`

```
        # Verify that topn=3 results are subset of topn=5 results (top 3 should be same)
        res3_sorted = res3.sort_values('SCORE', ascending=Fal...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res5`

```
        # Third test: search with rank_features and topn=5
        res5, extra_result = table_obj.output(["id", "_score"]).match_text(
            "co...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res5_sorted`

```
        res3_sorted = res3.sort_values('SCORE', ascending=False).reset_index(drop=True)
        res5_sorted = res5.sort_values('SCORE', ascending=Fals...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res_basic`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res_rank`

```
        # Second test: fulltext search with rank_features
        res_rank, extra_result = table_obj.output(["id", "_score"]).match_text(
            ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `res_rank_sorted`

```
        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `reset_index`

```
        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `result`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `results`

```

        # Log basic search results
        logging.info("=== Basic fulltext search results (without rank_features) ===")
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `return`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `returns`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `reverse`

```
        scores3 = res3['SCORE'].tolist()
        basic_top3_scores = sorted(basic_scores, reverse=True)[:3]
        assert scores3 != basic_top3_score...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `row`

```
        logging.info("=== Basic fulltext search results (without rank_features) ===")
        for i, row in res_basic.iterrows():
            logging....
```

[↑ Back to docs](test_rank_features_py_docs.md)


## S

### `SCORE`

```
        for i, row in res_basic.iterrows():
            logging.info(f"ID: {row['id']}, SCORE: {row['SCORE']}")
        logging.info("================...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `SLT`

```

        # Verify exact results match expected values from SLT test
        expected_results = [
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Search`

```
        # Log the results for feature1 boost
        logging.info("=== Search with feature1 boost results ===")
        for i, row in res1.iterrows():
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Second`

```

        # Second test: fulltext search with rank_features
        res_rank, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Should`

```

        # Should be different from both basic and feature1-only searches
        assert scores2 != basic_scores, "Multiple features should change sco...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Sort`

```

        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `same`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scope`

```

@pytest.fixture(scope="class")
def http(request):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `score`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scores`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scores1`

```
        res1_sorted = res1.sort_values('id').reset_index(drop=True)
        scores1 = res1_sorted['SCORE'].tolist()
        assert scores1 != basic_sc...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scores2`

```
        res2_sorted = res2.sort_values('id').reset_index(drop=True)
        scores2 = res2_sorted['SCORE'].tolist()

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scores3`

```
        # Verify rank_features changed the scores
        scores3 = res3['SCORE'].tolist()
        basic_top3_scores = sorted(basic_scores, reverse=Tr...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `scores5`

```
        # Verify rank_features changed the scores for topn=5 as well
        scores5 = res5['SCORE'].tolist()
        basic_top5_scores = sorted(basic...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `search`

```

        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `searches`

```

        # Should be different from both basic and feature1-only searches
        assert scores2 != basic_scores, "Multiple features should change sco...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `self`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `set`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `setup_class`

```
@pytest.fixture(scope="class")
def setup_class(request, http):
    if http:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `should`

```
        basic_scores = res_basic['SCORE'].tolist()
        assert all(score > 0 for score in basic_scores), "All basic scores should be positive"
    ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `since`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `sort_values`

```
        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `sorted`

```
        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `subset`

```

        # Verify that topn=3 results are subset of topn=5 results (top 3 should be same)
        res3_sorted = res3.sort_values('SCORE', ascending=Fa...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
class TestRankFeatures:
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `sys`

```
import sys
import os
```

[↑ Back to docs](test_rank_features_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Tag1`

```
        res = table_obj.insert([
            {"id": "2024", "content": "hello world", "tag": '[{"Tag1":1},{"Tag2":2}]'},
            {"id": "2025", "c...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Tag2`

```
        res = table_obj.insert([
            {"id": "2024", "content": "hello world", "tag": '[{"Tag1":1},{"Tag2":2}]'},
            {"id": "2025", "c...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Tag3`

```
            {"id": "2025", "content": "hello world", "tag": '[{"Tag1":2},{"Tag2":1}]'},
            {"id": "2026", "content": "hello world", "tag": '[...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Test`

```
@pytest.mark.usefixtures("suffix")
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `TestRankFeatures`

```
@pytest.mark.usefixtures("suffix")
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Third`

```

        # Third test: search with multiple features and different boosts
        res2, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `Top`

```

        # Top 3 from topn=5 should match topn=3 results
        top3_from_5 = res5_sorted.head(3)
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `True`

```
        # Sort results by ID for consistent comparison
        res_rank_sorted = res_rank.sort_values('id').reset_index(drop=True)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `table_name`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_basic" + suffix

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `table_obj`

```
        # Create table
        table_obj = db_obj.create_table(
            table_name,
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tag`

```
                "content": {"type": "varchar"},
                "tag": {"type": "varchar"}
            },
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tag0`

```
            3,
            {"rank_features": "tags^tag0^1.0,tags^tag1^1.0,tags^tag2^1.0"}
        ).to_df()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tag1`

```
            3,
            {"rank_features": "tags^tag0^1.0,tags^tag1^1.0,tags^tag2^1.0"}
        ).to_df()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tag2`

```
            3,
            {"rank_features": "tags^tag0^1.0,tags^tag1^1.0,tags^tag2^1.0"}
        ).to_df()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tag_index`

```
        res = table_obj.create_index(
            "tag_index",
            index.IndexInfo("tag", index.IndexType.FullText, {"analyzer": "rankfeatures...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tags`

```
                "content": {"type": "varchar"},
                "tags": {"type": "varchar"}
            },
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tags_idx`

```
        res = table_obj.create_index(
            "tags_idx",
            index.IndexInfo("tags", index.IndexType.FullText, {"analyzer": "rankfeatures...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test`

```
import os
import pytest
import logging
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test1`

```
        res = table_obj.insert([
            {"id": "test1", "content": "test content", "tags": '[{"tag1":0.5}]'}
        ])
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_data`

```
        # Insert more test data
        test_data = []
        for i in range(10):
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_basic`

```
class TestRankFeatures:
    def test_rank_features_basic(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_different_weights`

```

    def test_rank_features_different_weights(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_error_cases`

```

    def test_rank_features_error_cases(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_errors`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_errors" + suffix

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_topn`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_topn" + suffix

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_weights`

```
        db_obj = self.infinity_obj.get_database("default_db")
        table_name = "test_rank_features_weights" + suffix

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `test_rank_features_with_topn`

```

    def test_rank_features_with_topn(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `than`

```
        # With feature2 having 3x boost and doc2 having highest feature2 value (0.7),
        # doc2 should now have higher score than in feature1-onl...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `that`

```

        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `the`

```

        # Verify that rank_features changed the scores compared to basic search
        rank_scores = res_rank['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `to_df`

```
            10
        ).to_df()

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `tolist`

```
        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
 ...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `top`

```
def http(request):
    return request.config.getoption("--http")

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `top3_from_5`

```
        # Top 3 from topn=5 should match topn=3 results
        top3_from_5 = res5_sorted.head(3)

```

[↑ Back to docs](test_rank_features_py_docs.md)

### `topn`

```

    def test_rank_features_with_topn(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `type`

```
            {
                "id": {"type": "varchar"},
                "content": {"type": "varchar"},
```

[↑ Back to docs](test_rank_features_py_docs.md)


## U

### `uri`

```
    if http:
        uri = common_values.TEST_LOCAL_HOST
        request.cls.infinity_obj = infinity_http()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("setup_class")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_rank_features_py_docs.md)


## V

### `Verify`

```

        # Verify basic search returns all documents with same scores (since content is identical)
        basic_scores = res_basic['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `value`

```
import logging
from common import common_values
import infinity
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `values`

```
import logging
from common import common_values
import infinity
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `varchar`

```
            {
                "id": {"type": "varchar"},
                "content": {"type": "varchar"},
```

[↑ Back to docs](test_rank_features_py_docs.md)


## W

### `With`

```

        # With feature2 having 3x boost and doc2 having highest feature2 value (0.7),
        # doc2 should now have higher score than in feature1-on...
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `weights`

```

    def test_rank_features_different_weights(self, suffix):
        """
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `well`

```

        # Verify rank_features changed the scores for topn=5 as well
        scores5 = res5['SCORE'].tolist()
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `with`

```

        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `without`

```

        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
```

[↑ Back to docs](test_rank_features_py_docs.md)

### `world`

```
        res = table_obj.insert([
            {"id": "2024", "content": "hello world", "tag": '[{"Tag1":1},{"Tag2":2}]'},
            {"id": "2025", "c...
```

[↑ Back to docs](test_rank_features_py_docs.md)


## Y

### `yield`

```
    request.cls.uri = uri
    yield
    request.cls.infinity_obj.disconnect()
```

[↑ Back to docs](test_rank_features_py_docs.md)


## _

### `_score`

```
        # First test: basic fulltext search without rank_features
        res_basic, extra_result = table_obj.output(["id", "_score"]).match_text(
   ...
```

[↑ Back to docs](test_rank_features_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
