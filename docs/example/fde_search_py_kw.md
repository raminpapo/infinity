# Keywords Index: fde_search.py

**Source:** `example/fde_search.py`
**Total Keywords:** 258

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Add`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)

### `Additional`

```
    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `additional`

```

    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `all`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `allows`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `are`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `automatically`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fde_search_py_docs.md)

### `based`

```

    # Example 4: FDE-based dense vector search (NEW FEATURE)
    print("\n=== FDE-based Dense Vector Search ===")
```

[↑ Back to docs](fde_search_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Cleanup`

```

    # Cleanup
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `Complete`

```

    print("\n=== FDE Example Complete ===")
    print("✓ Successfully demonstrated FDE functionality")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Configurations`

```
    # Example 5: Different FDE configurations
    print("\n=== Different FDE Configurations ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `ConflictType`

```
    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fde_search_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `Create`

```

    # Create table with embedding column
    table_instance = db_instance.create_table("fde_example_table", {
```

[↑ Back to docs](fde_search_py_docs.md)

### `Created`

```

    print("Created table with embedding column")

```

[↑ Back to docs](fde_search_py_docs.md)

### `call`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `can`

```
    print("✓ FDE allows using 2D tensor input for search instead of pre-computed embeddings")
    print("✓ Target dimension can be specified dynamical...
```

[↑ Back to docs](fde_search_py_docs.md)

### `class`

```

    # Import FDE class for insert operations
    from infinity.common import FDE
```

[↑ Back to docs](fde_search_py_docs.md)

### `column`

```

    # Create table with embedding column
    table_instance = db_instance.create_table("fde_example_table", {
```

[↑ Back to docs](fde_search_py_docs.md)

### `common`

```
    # Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](fde_search_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `computed`

```
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
    print("✓ FDE allows using 2D tensor input for s...
```

[↑ Back to docs](fde_search_py_docs.md)

### `configurations`

```

    # Example 5: Different FDE configurations
    print("\n=== Different FDE Configurations ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `connect`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](fde_search_py_docs.md)

### `converted`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `cosine`

```
                           .output(["id", "name", "_similarity"])
                           .match_dense("embedding_col", query_vector, "float", "cos...
```

[↑ Back to docs](fde_search_py_docs.md)

### `could`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `create`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `create_table`

```
    # Create table with embedding column
    table_instance = db_instance.create_table("fde_example_table", {
        "id": {"type": "int"},
```

[↑ Back to docs](fde_search_py_docs.md)


## D

### `Data`

```
    # Example 2: Insert data using FDE function (NEW FEATURE)
    print("\n=== Inserting Data with FDE Function ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `Define`

```

    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
```

[↑ Back to docs](fde_search_py_docs.md)

### `Dense`

```
    # Example 3: Traditional dense vector search
    print("\n=== Traditional Dense Vector Search ===")
    query_vector = np.random.rand(64).tolist()
```

[↑ Back to docs](fde_search_py_docs.md)

### `Different`

```

    # Example 5: Different FDE configurations
    print("\n=== Different FDE Configurations ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Dimension`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Distance`

```
    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `Drop`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `data`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fde_search_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fde_search_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](fde_search_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fde_search_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fde_search_py_docs.md)

### `demonstrated`

```
    print("\n=== FDE Example Complete ===")
    print("✓ Successfully demonstrated FDE functionality")
    print("✓ FDE allows inserting 2D tensor dat...
```

[↑ Back to docs](fde_search_py_docs.md)

### `demonstrates`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `dense`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `development`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)

### `different`

```

    # Smaller tensor, different target dimension
    small_tensor = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `dimension`

```

    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `dimensional`

```

    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fde_search_py_docs.md)

### `dirname`

```
# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `disconnect`

```
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
    infinity_instance.disconnect()

```

[↑ Back to docs](fde_search_py_docs.md)

### `distance`

```

    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fde_search_py_docs.md)

### `document1`

```
    table_instance.insert([
        {"id": 1, "name": "document1", "embedding_col": sample_embeddings[0]},
        {"id": 2, "name": "document2", "emb...
```

[↑ Back to docs](fde_search_py_docs.md)

### `document2`

```
        {"id": 1, "name": "document1", "embedding_col": sample_embeddings[0]},
        {"id": 2, "name": "document2", "embedding_col": sample_embeddin...
```

[↑ Back to docs](fde_search_py_docs.md)

### `document3_fde`

```
            "id": 3,
            "name": "document3_fde",
            "embedding_col": FDE(tensor_data_1, 64)  # FDE with target dimension 64
```

[↑ Back to docs](fde_search_py_docs.md)

### `document4_fde`

```
            "id": 4,
            "name": "document4_fde",
            "embedding_col": FDE(tensor_data_2, 64)  # FDE with target dimension 64
```

[↑ Back to docs](fde_search_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](fde_search_py_docs.md)

### `drop_table`

```
    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fde_search_py_docs.md)

### `dynamically`

```
    print("✓ FDE allows using 2D tensor input for search instead of pre-computed embeddings")
    print("✓ Target dimension can be specified dynamical...
```

[↑ Back to docs](fde_search_py_docs.md)


## E

### `Embeddings`

```
    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `Example`

```

    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](fde_search_py_docs.md)

### `Expansion`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `each`

```
    for metric in ["cosine", "ip"]:  # L2 has restrictions with _similarity
        # Create FDE object for each metric test
        fde_metric = FDE(...
```

[↑ Back to docs](fde_search_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `embedding`

```

    # Create table with embedding column
    table_instance = db_instance.create_table("fde_example_table", {
```

[↑ Back to docs](fde_search_py_docs.md)

### `embedding_col`

```
        "name": {"type": "varchar"},
        "embedding_col": {"type": "vector,64,float"}
    })
```

[↑ Back to docs](fde_search_py_docs.md)

### `embeddings`

```

    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `etc`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `example`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `existing`

```
    print("✓ Target dimension can be specified dynamically")
    print("✓ All existing distance metrics and parameters are supported")
    print("✓ FD...
```

[↑ Back to docs](fde_search_py_docs.md)

### `exists`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](fde_search_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `extra_result`

```

    result, extra_result = (table_instance
                           .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `extra_result_fde`

```

    result_fde, extra_result_fde = (table_instance
                                   .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `extracted`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)


## F

### `FDE`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `FEATURE`

```

    # Example 2: Insert data using FDE function (NEW FEATURE)
    print("\n=== Inserting Data with FDE Function ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Feature`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Function`

```
    # Example 2: Insert data using FDE function (NEW FEATURE)
    print("\n=== Inserting Data with FDE Function ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `fde_example_table`

```
    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fde_search_py_docs.md)

### `fde_metric`

```
        # Create FDE object for each metric test
        fde_metric = FDE(query_tensor, 64)

```

[↑ Back to docs](fde_search_py_docs.md)

### `fde_params`

```
    # Create FDE object for parameter test
    fde_params = FDE(query_tensor, 64)

```

[↑ Back to docs](fde_search_py_docs.md)

### `fde_query`

```
    # Create FDE object for search
    fde_query = FDE(query_tensor, target_dimension)

```

[↑ Back to docs](fde_search_py_docs.md)

### `fde_small`

```
    # Create FDE object for small tensor search
    fde_small = FDE(small_tensor, 64)

```

[↑ Back to docs](fde_search_py_docs.md)

### `features`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `float`

```
        "name": {"type": "varchar"},
        "embedding_col": {"type": "vector,64,float"}
    })
```

[↑ Back to docs](fde_search_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `from`

```
    # Import FDE class for insert operations
    from infinity.common import FDE
    import numpy as np
```

[↑ Back to docs](fde_search_py_docs.md)

### `function`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `functionality`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)


## G

### `Generate`

```

    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `generated`

```

    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
```

[↑ Back to docs](fde_search_py_docs.md)

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](fde_search_py_docs.md)

### `gets`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)


## H

### `HNSW`

```
                       .match_dense("embedding_col", fde_params, "float", "cosine", 3,
                                       {"ef": "50"})  # HNSW pa...
```

[↑ Back to docs](fde_search_py_docs.md)

### `has`

```

    for metric in ["cosine", "ip"]:  # L2 has restrictions with _similarity
        # Create FDE object for each metric test
```

[↑ Back to docs](fde_search_py_docs.md)

### `how`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)


## I

### `Ignore`

```
    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fde_search_py_docs.md)

### `Import`

```

    # Import FDE class for insert operations
    from infinity.common import FDE
```

[↑ Back to docs](fde_search_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `Insert`

```

    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Inserted`

```

    print("Inserted traditional embedding data")

```

[↑ Back to docs](fde_search_py_docs.md)

### `Inserting`

```
    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `images`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `import`

```

import sys
import os
```

[↑ Back to docs](fde_search_py_docs.md)

### `including`

```

    print("Traditional search results (searches all data including FDE-inserted):")
    print(result)
```

[↑ Back to docs](fde_search_py_docs.md)

### `infinity`

```
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python',...
```

[↑ Back to docs](fde_search_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fde_search_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](fde_search_py_docs.md)

### `infinity_sdk`

```
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python',...
```

[↑ Back to docs](fde_search_py_docs.md)

### `input`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `insert`

```
# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `inserted`

```

    print("Traditional search results (searches all data including FDE-inserted):")
    print(result)
```

[↑ Back to docs](fde_search_py_docs.md)

### `inserting`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `instead`

```
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
    print("✓ FDE allows using 2D tensor input for s...
```

[↑ Back to docs](fde_search_py_docs.md)

### `int`

```
    table_instance = db_instance.create_table("fde_example_table", {
        "id": {"type": "int"},
        "name": {"type": "varchar"},
```

[↑ Back to docs](fde_search_py_docs.md)


## J

### `join`

```
# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, ...
```

[↑ Back to docs](fde_search_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](fde_search_py_docs.md)

### `local`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)


## M

### `Metrics`

```
    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `match_dense`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `method`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `metric`

```

    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `metrics`

```

    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fde_search_py_docs.md)


## N

### `NEW`

```

    # Example 2: Insert data using FDE function (NEW FEATURE)
    print("\n=== Inserting Data with FDE Function ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `NetworkAddress`

```
    # Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](fde_search_py_docs.md)

### `name`

```
# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `new`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `numpy`

```
    from infinity.common import FDE
    import numpy as np

```

[↑ Back to docs](fde_search_py_docs.md)


## O

### `object`

```

    # Create FDE object for search
    fde_query = FDE(query_tensor, target_dimension)
```

[↑ Back to docs](fde_search_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `one`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fde_search_py_docs.md)

### `operations`

```

    # Import FDE class for insert operations
    from infinity.common import FDE
```

[↑ Back to docs](fde_search_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `output`

```
    result, extra_result = (table_instance
                           .output(["id", "name", "_similarity"])
                           .match_dense("...
```

[↑ Back to docs](fde_search_py_docs.md)


## P

### `Parameters`

```
    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `Python`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)

### `parameter`

```

    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `parameters`

```

    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `path`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `pre`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `print`

```

    print("Created table with embedding column")

```

[↑ Back to docs](fde_search_py_docs.md)

### `python`

```
# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
sys.path.insert(0, ...
```

[↑ Back to docs](fde_search_py_docs.md)


## Q

### `query`

```
    print("\n=== Traditional Dense Vector Search ===")
    query_vector = np.random.rand(64).tolist()

```

[↑ Back to docs](fde_search_py_docs.md)

### `query_tensor`

```
    # This could represent features extracted from text, images, etc.
    query_tensor = [
        [1.0, 2.0, 3.0, 4.0],      # Feature vector 1
```

[↑ Back to docs](fde_search_py_docs.md)

### `query_vector`

```
    print("\n=== Traditional Dense Vector Search ===")
    query_vector = np.random.rand(64).tolist()

```

[↑ Back to docs](fde_search_py_docs.md)


## R

### `rand`

```
    sample_embeddings = [
        np.random.rand(64).tolist(),
        np.random.rand(64).tolist(),
```

[↑ Back to docs](fde_search_py_docs.md)

### `random`

```
    sample_embeddings = [
        np.random.rand(64).tolist(),
        np.random.rand(64).tolist(),
```

[↑ Back to docs](fde_search_py_docs.md)

### `remote`

```

    # Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](fde_search_py_docs.md)

### `represent`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `restrictions`

```

    for metric in ["cosine", "ip"]:  # L2 has restrictions with _similarity
        # Create FDE object for each metric test
```

[↑ Back to docs](fde_search_py_docs.md)

### `result`

```

    result, extra_result = (table_instance
                           .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `result_fde`

```

    result_fde, extra_result_fde = (table_instance
                                   .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `result_metric`

```

        result_metric, _ = (table_instance
                           .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `result_params`

```

    result_params, _ = (table_instance
                       .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `result_small`

```

    result_small, _ = (table_instance
                      .output(["id", "name", "_similarity"])
```

[↑ Back to docs](fde_search_py_docs.md)

### `results`

```

    print("Traditional search results (searches all data including FDE-inserted):")
    print(result)
```

[↑ Back to docs](fde_search_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fde_search_py_docs.md)


## S

### `SDK`

```

# Add the local Python SDK to the path for development
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'python'))
```

[↑ Back to docs](fde_search_py_docs.md)

### `Search`

```
    # Example 3: Traditional dense vector search
    print("\n=== Traditional Dense Vector Search ===")
    query_vector = np.random.rand(64).tolist()
```

[↑ Back to docs](fde_search_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Small`

```

    # Smaller tensor, different target dimension
    small_tensor = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `Smaller`

```

    # Smaller tensor, different target dimension
    small_tensor = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `Successfully`

```
    print("\n=== FDE Example Complete ===")
    print("✓ Successfully demonstrated FDE functionality")
    print("✓ FDE allows inserting 2D tensor dat...
```

[↑ Back to docs](fde_search_py_docs.md)

### `same`

```
    print("✓ All existing distance metrics and parameters are supported")
    print("✓ FDE works seamlessly with traditional embeddings in the same ta...
```

[↑ Back to docs](fde_search_py_docs.md)

### `sample`

```

    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `sample_embeddings`

```
    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
        np.random.rand(64).tolist(),
```

[↑ Back to docs](fde_search_py_docs.md)

### `seamlessly`

```
    print("✓ All existing distance metrics and parameters are supported")
    print("✓ FDE works seamlessly with traditional embeddings in the same ta...
```

[↑ Back to docs](fde_search_py_docs.md)

### `search`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `searches`

```

    print("Traditional search results (searches all data including FDE-inserted):")
    print(result)
```

[↑ Back to docs](fde_search_py_docs.md)

### `server`

```

    # Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](fde_search_py_docs.md)

### `shows`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `small`

```
    # Smaller tensor, different target dimension
    small_tensor = [
        [1.0, 0.5],
```

[↑ Back to docs](fde_search_py_docs.md)

### `small_tensor`

```
    # Smaller tensor, different target dimension
    small_tensor = [
        [1.0, 0.5],
```

[↑ Back to docs](fde_search_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `some`

```

    # Generate some sample 64-dimensional embeddings
    sample_embeddings = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fde_search_py_docs.md)

### `specified`

```
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
    print("✓ Target dimension (64) is specified in ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fde_search_py_docs.md)

### `supported`

```
    print("✓ Target dimension can be specified dynamically")
    print("✓ All existing distance metrics and parameters are supported")
    print("✓ FD...
```

[↑ Back to docs](fde_search_py_docs.md)

### `sys`

```

import sys
import os
```

[↑ Back to docs](fde_search_py_docs.md)


## T

### `Target`

```
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
    print("✓ Target dimension (64) is specified in ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `These`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `This`

```
'''
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tenso...
```

[↑ Back to docs](fde_search_py_docs.md)

### `Traditional`

```
    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")

```

[↑ Back to docs](fde_search_py_docs.md)

### `table`

```

    # Drop table if exists and create new one
    db_instance.drop_table("fde_example_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fde_search_py_docs.md)

### `table_instance`

```
    # Create table with embedding column
    table_instance = db_instance.create_table("fde_example_table", {
        "id": {"type": "int"},
```

[↑ Back to docs](fde_search_py_docs.md)

### `target`

```
            "name": "document3_fde",
            "embedding_col": FDE(tensor_data_1, 64)  # FDE with target dimension 64
        },
```

[↑ Back to docs](fde_search_py_docs.md)

### `target_dimension`

```

    target_dimension = 64  # Target embedding dimension

```

[↑ Back to docs](fde_search_py_docs.md)

### `tensor`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)

### `tensor_data_1`

```
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
        [1.0, 2.0, 3.0, 4.0],      # Feature vector 1
```

[↑ Back to docs](fde_search_py_docs.md)

### `tensor_data_2`

```

    tensor_data_2 = [
        [2.5, 1.5, 3.5, 2.5],      # Feature vector 1
```

[↑ Back to docs](fde_search_py_docs.md)

### `tensors`

```

    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
```

[↑ Back to docs](fde_search_py_docs.md)

### `test`

```
    for metric in ["cosine", "ip"]:  # L2 has restrictions with _similarity
        # Create FDE object for each metric test
        fde_metric = FDE(...
```

[↑ Back to docs](fde_search_py_docs.md)

### `text`

```
    # Define 2D tensors as input to FDE function
    # These could represent features extracted from text, images, etc.
    tensor_data_1 = [
```

[↑ Back to docs](fde_search_py_docs.md)

### `that`

```
    print("Inserted FDE-generated embedding data")
    print("✓ FDE allows inserting 2D tensor data that gets automatically converted to embeddings")
...
```

[↑ Back to docs](fde_search_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `to_pl`

```
                           .match_dense("embedding_col", query_vector, "float", "cosine", 4)
                           .to_pl())

```

[↑ Back to docs](fde_search_py_docs.md)

### `tolist`

```
    sample_embeddings = [
        np.random.rand(64).tolist(),
        np.random.rand(64).tolist(),
```

[↑ Back to docs](fde_search_py_docs.md)

### `traditional`

```

    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](fde_search_py_docs.md)

### `type`

```
    table_instance = db_instance.create_table("fde_example_table", {
        "id": {"type": "int"},
        "name": {"type": "varchar"},
```

[↑ Back to docs](fde_search_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fde_search_py_docs.md)

### `Using`

```

    # Example 6: Using different distance metrics
    print("\n=== Different Distance Metrics ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `upper`

```

        print(f"{metric.upper()} distance results:")
        print(result_metric)
```

[↑ Back to docs](fde_search_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `using`

```

    # Example 1: Insert data using traditional embeddings
    print("\n=== Inserting Traditional Embeddings ===")
```

[↑ Back to docs](fde_search_py_docs.md)


## V

### `Vector`

```
    # Example 3: Traditional dense vector search
    print("\n=== Traditional Dense Vector Search ===")
    query_vector = np.random.rand(64).tolist()
```

[↑ Back to docs](fde_search_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fde_search_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](fde_search_py_docs.md)

### `varchar`

```
        "id": {"type": "int"},
        "name": {"type": "varchar"},
        "embedding_col": {"type": "vector,64,float"}
```

[↑ Back to docs](fde_search_py_docs.md)

### `vector`

```
This example demonstrates FDE (Feature Dimension Expansion) functionality.
It shows how to use the match_dense method for vector search with tensor in...
```

[↑ Back to docs](fde_search_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fde_search_py_docs.md)

### `With`

```

    # Example 7: With additional parameters
    print("\n=== FDE with Additional Parameters ===")
```

[↑ Back to docs](fde_search_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)

### `works`

```
    print("✓ All existing distance metrics and parameters are supported")
    print("✓ FDE works seamlessly with traditional embeddings in the same ta...
```

[↑ Back to docs](fde_search_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fde_search_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fde_search_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fde_search_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fde_search_py_docs.md)


## _

### `_similarity`

```
    result, extra_result = (table_instance
                           .output(["id", "name", "_similarity"])
                           .match_dense("...
```

[↑ Back to docs](fde_search_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
