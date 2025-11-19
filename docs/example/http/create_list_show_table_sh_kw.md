# Keywords Index: create_list_show_table.sh

**Source:** `example/http/create_list_show_table.sh`
**Total Keywords:** 112

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `All`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `accept`

```
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
     --header 'content-type: applicati...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `application`

```
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
     --header 'content-type: applicati...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `are`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `Copyright`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `column`

```
                  "type": "varchar",
                  "comment": "name column"
             },
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `columns`

```

# show table tb1 columns
echo -e '\n-- show tbl1 columns'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `comment`

```
                  "type": "varchar",
                  "comment": "name column"
             },
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `content`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data ' {
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `create`

```

# create table 'tbl1'
echo -e '-- create tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `create_option`

```
     --data ' {
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `curl`

```
echo -e '-- create tbl1'
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## D

### `DELETE`

```
echo -e '\n-- drop tbl1'
curl --request DELETE \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `data`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `databases`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `default`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `default_db`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `dense_column`

```
             {
                  "name": "dense_column",
                  "type": "vector,8,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `drop`

```

# drop tbl1
echo -e '\n-- drop tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `drop_option`

```
     --header 'content-type: application/json' \
     --data ' {"drop_option": "error"} '

```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `dropped`

```

# list tables, 'tbl1' is dropped.
echo -e '\n-- list tables, tbl1 is dropped'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## E

### `echo`

```
# create table 'tbl1'
echo -e '-- create tbl1'
curl --request POST \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `error`

```
     --header 'content-type: application/json' \
     --data ' {"drop_option": "error"} '

```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## F

### `fields`

```
         "create_option": "ignore_if_exists",
         "fields": [
             {
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `float`

```
                  "name": "score",
                  "type": "float",
                  "default": 3.0
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `fulltext_column`

```
             {
                  "name": "fulltext_column",
                  "type": "varchar",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## G

### `GET`

```
echo -e '\n-- list tables, tbl1 should be included'
curl --request GET \
     --url http://localhost:23820/databases/default_db/tables \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## H

### `header`

```
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
     --header 'content-type: applicati...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `http`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## I

### `Inc`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `ignore_if_exists`

```
     --data ' {
         "create_option": "ignore_if_exists",
         "fields": [
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `included`

```
# list tables, there are 'tbl1' at least.
echo -e '\n-- list tables, tbl1 should be included'
curl --request GET \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `int`

```
                  "name": "sparse_column",
                  "type": "sparse,128,float,int",
                  "default": {"10":1.1, "20":2.2, "30": 3...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## J

### `json`

```
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
     --header 'content-type: applicati...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `least`

```

# list tables, there are 'tbl1' at least.
echo -e '\n-- list tables, tbl1 should be included'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `list`

```

# list tables, there are 'tbl1' at least.
echo -e '\n-- list tables, tbl1 should be included'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `localhost`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `multivector`

```
             {
                  "name": "multivector_column",
                  "type": "multivector,4,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `multivector_column`

```
             {
                  "name": "multivector_column",
                  "type": "multivector,4,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## N

### `name`

```
             {
                  "name": "name",
                  "type": "varchar",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## P

### `POST`

```
echo -e '-- create tbl1'
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## R

### `request`

```
echo -e '-- create tbl1'
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `reserved`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `rights`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `score`

```
             {
                  "name": "score",
                  "type": "float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `should`

```
# list tables, there are 'tbl1' at least.
echo -e '\n-- list tables, tbl1 should be included'
curl --request GET \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `show`

```

# show table tb1
echo -e '\n-- show tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `sparse`

```
             {
                  "name": "sparse_column",
                  "type": "sparse,128,float,int",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `sparse_column`

```
             {
                  "name": "sparse_column",
                  "type": "sparse,128,float,int",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## T

### `table`

```

# create table 'tbl1'
echo -e '-- create tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tables`

```
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
     --header 'accept: application/json' \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tb1`

```

# show table tb1
echo -e '\n-- show tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tbl1`

```

# create table 'tbl1'
echo -e '-- create tbl1'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tensor`

```
             {
                  "name": "tensor_column",
                  "type": "tensor,4,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tensor_column`

```
             {
                  "name": "tensor_column",
                  "type": "tensor,4,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tensorarray`

```
             {
                  "name": "tensorarray_column",
                  "type": "tensorarray,2,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `tensorarray_column`

```
             {
                  "name": "tensorarray_column",
                  "type": "tensorarray,2,float",
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `there`

```

# list tables, there are 'tbl1' at least.
echo -e '\n-- list tables, tbl1 should be included'
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `type`

```
     --header 'accept: application/json' \
     --header 'content-type: application/json' \
     --data ' {
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `url`

```
echo -e '-- create tbl1'
curl --request POST \
     --url http://localhost:23820/databases/default_db/tables/tbl1 \
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `varchar`

```
                  "name": "name",
                  "type": "varchar",
                  "comment": "name column"
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `vector`

```
                  "name": "dense_column",
                  "type": "vector,8,float",
                  "default": [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7,...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](create_list_show_table_sh_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](create_list_show_table_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
