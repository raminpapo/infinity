# Keywords Index: simple_example.sh

**Source:** `example/http/simple_example.sh`
**Total Keywords:** 80

---


## A

### `accept`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `and`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `application`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](simple_example_sh_docs.md)


## B

### `BASE_URL`

```
# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
DATABASE_NAME="default_db"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Bloom`

```
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Blooms`

```
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Burton`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `base`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `bash`

```
#!/bin/bash

```

[↑ Back to docs](simple_example_sh_docs.md)

### `bin`

```
#!/bin/bash

```

[↑ Back to docs](simple_example_sh_docs.md)

### `body`

```
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"},
             {"name...
```

[↑ Back to docs](simple_example_sh_docs.md)


## C

### `Create`

```

# Create table 'my_table'
echo -e '\n-- Create table my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `conceived`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `constraints`

```
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"}...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `content`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `create_option`

```
     --data '{
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](simple_example_sh_docs.md)

### `curl`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](simple_example_sh_docs.md)


## D

### `DATABASE_NAME`

```
BASE_URL="http://127.0.0.1:23820"
DATABASE_NAME="default_db"
TABLE_NAME="my_table"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `DELETE`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Define`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Drop`

```

# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `data`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `database`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `databases`

```
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `default_db`

```
BASE_URL="http://127.0.0.1:23820"
DATABASE_NAME="default_db"
TABLE_NAME="my_table"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `docs`

```
curl --request POST \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}/docs" \
     --header 'accept: application/json' \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `done`

```

echo -e '\n-- Test done'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `drop_option`

```
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
echo ""
```

[↑ Back to docs](simple_example_sh_docs.md)


## E

### `echo`

```
# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `efficient`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `element`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `exists`

```

# Drop table 'my_table' if it exists
echo -e '-- Drop table my_table if exists'
```

[↑ Back to docs](simple_example_sh_docs.md)


## F

### `fields`

```
         "create_option": "ignore_if_exists",
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
```

[↑ Back to docs](simple_example_sh_docs.md)

### `filter`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `float`

```
             {"name": "body", "type": "varchar"},
             {"name": "vec", "type": "vector,4,float"}
         ]
```

[↑ Back to docs](simple_example_sh_docs.md)

### `for`

```
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `from`

```

# Query data from 'my_table'
echo -e '\n-- Query data from my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)


## G

### `GET`

```
echo -e '\n-- Query data from my_table'
curl --request GET \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}/docs" \
```

[↑ Back to docs](simple_example_sh_docs.md)


## H

### `Harmful`

```
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `Howard`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `harmful`

```
     --data '[
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Bl...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `header`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `http`

```
# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
DATABASE_NAME="default_db"
```

[↑ Back to docs](simple_example_sh_docs.md)


## I

### `Insert`

```

# Insert 3 rows of data into 'my_table'
echo -e '\n-- Insert 3 rows into my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `ignore_if_exists`

```
     --data '{
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](simple_example_sh_docs.md)

### `ignore_if_not_exists`

```
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
echo ""
```

[↑ Back to docs](simple_example_sh_docs.md)

### `integer`

```
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"}...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `into`

```

# Insert 3 rows of data into 'my_table'
echo -e '\n-- Insert 3 rows into my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)


## J

### `json`

```
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
     --header 'content-type: app...
```

[↑ Back to docs](simple_example_sh_docs.md)


## K

### `KEY`

```
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"}...
```

[↑ Back to docs](simple_example_sh_docs.md)


## M

### `member`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `my_table`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](simple_example_sh_docs.md)


## N

### `name`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `num`

```
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"}...
```

[↑ Back to docs](simple_example_sh_docs.md)


## O

### `Office`

```
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `output`

```
     --data '{
         "output": ["num", "body", "vec"]
     }'
```

[↑ Back to docs](simple_example_sh_docs.md)


## P

### `POST`

```
echo -e '\n-- Create table my_table'
curl --request POST \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `PRIMARY`

```
         "fields": [
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"}...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `probabilistic`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)


## Q

### `Query`

```

# Query data from 'my_table'
echo -e '\n-- Query data from my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)


## R

### `request`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `rows`

```

# Insert 3 rows of data into 'my_table'
echo -e '\n-- Insert 3 rows into my_table'
```

[↑ Back to docs](simple_example_sh_docs.md)


## S

### `set`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `space`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `structure`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)


## T

### `TABLE_NAME`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](simple_example_sh_docs.md)

### `Test`

```

echo -e '\n-- Test done'
```

[↑ Back to docs](simple_example_sh_docs.md)

### `table`

```
DATABASE_NAME="default_db"
TABLE_NAME="my_table"

```

[↑ Back to docs](simple_example_sh_docs.md)

### `tables`

```
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
     --header 'accept: application/json' \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `test`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `that`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `type`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data '{"drop_option": "ignore_if_not_exists"}'
```

[↑ Back to docs](simple_example_sh_docs.md)


## U

### `URL`

```

# Define base URL and database name
BASE_URL="http://127.0.0.1:23820"
```

[↑ Back to docs](simple_example_sh_docs.md)

### `unnecessary`

```
     --data '[
         {"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]},
         {"num": 2, "body": "Office for Harmful Bl...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `url`

```
echo -e '-- Drop table my_table if exists'
curl --request DELETE \
     --url "${BASE_URL}/databases/${DATABASE_NAME}/tables/${TABLE_NAME}" \
```

[↑ Back to docs](simple_example_sh_docs.md)

### `used`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)


## V

### `varchar`

```
             {"name": "num", "type": "integer", "constraints": ["PRIMARY KEY"]},
             {"name": "body", "type": "varchar"},
             {"name...
```

[↑ Back to docs](simple_example_sh_docs.md)

### `vec`

```
             {"name": "body", "type": "varchar"},
             {"name": "vec", "type": "vector,4,float"}
         ]
```

[↑ Back to docs](simple_example_sh_docs.md)

### `vector`

```
             {"name": "body", "type": "varchar"},
             {"name": "vec", "type": "vector,4,float"}
         ]
```

[↑ Back to docs](simple_example_sh_docs.md)


## W

### `whether`

```
         {"num": 2, "body": "Office for Harmful Blooms", "vec": [4.0, 4.2, 4.3, 4.5]},
         {"num": 3, "body": "A Bloom filter is a space-efficien...
```

[↑ Back to docs](simple_example_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
