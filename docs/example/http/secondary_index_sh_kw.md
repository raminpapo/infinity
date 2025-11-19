# Keywords Index: secondary_index.sh

**Source:** `example/http/secondary_index.sh`
**Total Keywords:** 75

---


## A

### `accept`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `age`

```
             {"name": "name", "type": "varchar"},
             {"name": "age", "type": "integer"},
             {"name": "score", "type": "float"}
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `and`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `application`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](secondary_index_sh_docs.md)


## B

### `BASE_URL`

```
# Define base URL and database name
BASE_URL="http://localhost:23820"
DATABASE_NAME="default_db"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Bill`

```
         {"num": 7, "name": "Chris", "age": 21, "score": 88.0},
         {"num": 8, "name": "Bill", "age": 21, "score": 90.0},
         {"num": 9, "na...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `base`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `bash`

```
#!/bin/bash

```

[↑ Back to docs](secondary_index_sh_docs.md)

### `bin`

```
#!/bin/bash

```

[↑ Back to docs](secondary_index_sh_docs.md)


## C

### `Charlie`

```
         {"num": 5, "name": "Thomas", "age": 20, "score": 72.5},
         {"num": 6, "name": "Charlie", "age": 20, "score": 69.0},
         {"num": 7,...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Chris`

```
         {"num": 6, "name": "Charlie", "age": 20, "score": 69.0},
         {"num": 7, "name": "Chris", "age": 21, "score": 88.0},
         {"num": 8, ...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Create`

```

# Create table 'my_table'
echo -e '\n-- Create table my_table'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `content`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `create_option`

```
     --data '{
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `curl`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](secondary_index_sh_docs.md)


## D

### `DATABASE_NAME`

```
BASE_URL="http://localhost:23820"
DATABASE_NAME="default_db"
TABLE_NAME="my_table"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `DELETE`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Define`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Drop`

```

# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `data`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `database`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `databases`

```
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `default_db`

```
BASE_URL="http://localhost:23820"
DATABASE_NAME="default_db"
TABLE_NAME="my_table"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `docs`

```
curl --request POST \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}/docs" \
     --header 'accept: application/json' \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `done`

```

echo -e '\n-- Test done'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `drop_option`

```
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
echo ""
```

[↑ Back to docs](secondary_index_sh_docs.md)


## E

### `Export`

```

# Export data from 'my_table' to a JSONL file
echo -e '\n-- Export data from my_table to a JSONL file'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `echo`

```
# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `exists`

```

# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `export_data`

```
     --data '{
         "file_path": "'$(pwd)'/export_data.jsonl",
         "file_type": "jsonl",
```

[↑ Back to docs](secondary_index_sh_docs.md)


## F

### `fields`

```
         "create_option": "ignore_if_exists",
         "fields": [
             {"name": "num", "type": "integer"},
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `file`

```

# Export data from 'my_table' to a JSONL file
echo -e '\n-- Export data from my_table to a JSONL file'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `file_path`

```
     --data '{
         "file_path": "'$(pwd)'/export_data.jsonl",
         "file_type": "jsonl",
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `file_type`

```
         "file_path": "'$(pwd)'/export_data.jsonl",
         "file_type": "jsonl",
         "offset": 2,
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `float`

```
             {"name": "age", "type": "integer"},
             {"name": "score", "type": "float"}
         ]
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `from`

```

# Export data from 'my_table' to a JSONL file
echo -e '\n-- Export data from my_table to a JSONL file'
```

[↑ Back to docs](secondary_index_sh_docs.md)


## G

### `GET`

```
echo -e '\n-- Export data from my_table to a JSONL file'
curl --request GET \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}"...
```

[↑ Back to docs](secondary_index_sh_docs.md)


## H

### `Henry`

```
         {"num": 1, "name": "Tom", "age": 19, "score": 90.5},
         {"num": 2, "name": "Henry", "age": 20, "score": 70.0},
         {"num": 3, "nam...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `header`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `http`

```
# Define base URL and database name
BASE_URL="http://localhost:23820"
DATABASE_NAME="default_db"
```

[↑ Back to docs](secondary_index_sh_docs.md)


## I

### `Insert`

```

# Insert 10 rows into 'my_table'
echo -e '\n-- Insert 10 rows into my_table'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `ignore_if_exists`

```
     --data '{
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `ignore_if_not_exists`

```
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
echo ""
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `integer`

```
         "fields": [
             {"name": "num", "type": "integer"},
             {"name": "name", "type": "varchar"},
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `into`

```

# Insert 10 rows into 'my_table'
echo -e '\n-- Insert 10 rows into my_table'
```

[↑ Back to docs](secondary_index_sh_docs.md)


## J

### `JSONL`

```

# Export data from 'my_table' to a JSONL file
echo -e '\n-- Export data from my_table to a JSONL file'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `James`

```
         {"num": 2, "name": "Henry", "age": 20, "score": 70.0},
         {"num": 3, "name": "James", "age": 20, "score": 75.0},
         {"num": 4, "n...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `json`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `jsonl`

```
     --data '{
         "file_path": "'$(pwd)'/export_data.jsonl",
         "file_type": "jsonl",
```

[↑ Back to docs](secondary_index_sh_docs.md)


## L

### `limit`

```
         "offset": 2,
         "limit": 7,
         "row_limit": 2,
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `localhost`

```
# Define base URL and database name
BASE_URL="http://localhost:23820"
DATABASE_NAME="default_db"
```

[↑ Back to docs](secondary_index_sh_docs.md)


## M

### `my_table`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](secondary_index_sh_docs.md)


## N

### `name`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `num`

```
         "fields": [
             {"name": "num", "type": "integer"},
             {"name": "name", "type": "varchar"},
```

[↑ Back to docs](secondary_index_sh_docs.md)


## O

### `offset`

```
         "file_type": "jsonl",
         "offset": 2,
         "limit": 7,
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `output`

```
         "row_limit": 2,
         "output": ["num", "name", "score"]
     }'
```

[↑ Back to docs](secondary_index_sh_docs.md)


## P

### `POST`

```
echo -e '\n-- Create table my_table'
curl --request POST \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `pwd`

```
     --data '{
         "file_path": "'$(pwd)'/export_data.jsonl",
         "file_type": "jsonl",
```

[↑ Back to docs](secondary_index_sh_docs.md)


## R

### `request`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `row_limit`

```
         "limit": 7,
         "row_limit": 2,
         "output": ["num", "name", "score"]
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `rows`

```

# Insert 10 rows into 'my_table'
echo -e '\n-- Insert 10 rows into my_table'
```

[↑ Back to docs](secondary_index_sh_docs.md)


## S

### `Stefan`

```
         {"num": 8, "name": "Bill", "age": 21, "score": 90.0},
         {"num": 9, "name": "Stefan", "age": 25, "score": 86.5},
         {"num": 10, "...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Steve`

```
         {"num": 9, "name": "Stefan", "age": 25, "score": 86.5},
         {"num": 10, "name": "Steve", "age": 20, "score": 86.0}
     ]'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `score`

```
             {"name": "age", "type": "integer"},
             {"name": "score", "type": "float"}
         ]
```

[↑ Back to docs](secondary_index_sh_docs.md)


## T

### `TABLE_NAME`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Test`

```

echo -e '\n-- Test done'
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Thomas`

```
         {"num": 4, "name": "Toby", "age": 24, "score": 92.0},
         {"num": 5, "name": "Thomas", "age": 20, "score": 72.5},
         {"num": 6, "n...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Toby`

```
         {"num": 3, "name": "James", "age": 20, "score": 75.0},
         {"num": 4, "name": "Toby", "age": 24, "score": 92.0},
         {"num": 5, "na...
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `Tom`

```
     --data '[
         {"num": 1, "name": "Tom", "age": 19, "score": 90.5},
         {"num": 2, "name": "Henry", "age": 20, "score": 70.0},
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `table`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](secondary_index_sh_docs.md)

### `tables`

```
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `type`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
```

[↑ Back to docs](secondary_index_sh_docs.md)


## U

### `URL`

```

# Define base URL and database name
BASE_URL="http://localhost:23820"
```

[↑ Back to docs](secondary_index_sh_docs.md)

### `url`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](secondary_index_sh_docs.md)


## V

### `varchar`

```
             {"name": "num", "type": "integer"},
             {"name": "name", "type": "varchar"},
             {"name": "age", "type": "integer"},
```

[↑ Back to docs](secondary_index_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
