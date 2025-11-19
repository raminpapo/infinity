# Keywords Index: actions.ts

**Source:** `gui/app/(dashboard)/actions.ts`
**Total Keywords:** 73

---


## A

### `ApiUrl`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `Array`

```
  table_name: string;
  fields: Array<{ name: string; type: string; default?: string }>;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)

### `api`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `async`

```

export const listDatabase = async () => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `await`

```
  try {
    const x = await get(`${ApiUrl.databases}`);
    console.log('🚀 ~ x:', x);
```

[↑ Back to docs](actions_ts_docs.md)


## C

### `CreateOption`

```
import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
import {
```

[↑ Back to docs](actions_ts_docs.md)

### `catch`

```
    return x;
  } catch (error) {
    unstable_rethrow(error);
```

[↑ Back to docs](actions_ts_docs.md)

### `columns`

```
    const x = await get(
      `${ApiUrl.databases}/${database_name}/${ApiUrl.tables}/${table_name}/${ApiUrl.columns}`
    );
```

[↑ Back to docs](actions_ts_docs.md)

### `common`

```
import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
import {
```

[↑ Back to docs](actions_ts_docs.md)

### `configs`

```
  try {
    const x = await get(`${ApiUrl.configs}`);
    return x;
```

[↑ Back to docs](actions_ts_docs.md)

### `console`

```
    const x = await get(`${ApiUrl.databases}`);
    console.log('🚀 ~ x:', x);
    return x;
```

[↑ Back to docs](actions_ts_docs.md)

### `const`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `constant`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `createDatabase`

```

export const createDatabase = async (params: {
  database_name: string;
```

[↑ Back to docs](actions_ts_docs.md)

### `createTable`

```

export const createTable = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `create_option`

```
  database_name: string;
  create_option: CreateOption;
}) => {
```

[↑ Back to docs](actions_ts_docs.md)


## D

### `DropOption`

```
import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
import {
```

[↑ Back to docs](actions_ts_docs.md)

### `database`

```
  try {
    const x = await get(`${ApiUrl.databases}`);
    console.log('🚀 ~ x:', x);
```

[↑ Back to docs](actions_ts_docs.md)

### `database_name`

```
export const createDatabase = async (params: {
  database_name: string;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)

### `databases`

```
  try {
    const x = await get(`${ApiUrl.databases}`);
    console.log('🚀 ~ x:', x);
```

[↑ Back to docs](actions_ts_docs.md)

### `databse`

```
  ITableSegment
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
```

[↑ Back to docs](actions_ts_docs.md)

### `default`

```
  table_name: string;
  fields: Array<{ name: string; type: string; default?: string }>;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)

### `drop`

```
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
import { isResponseListExist } from '@/lib/utils';
```

[↑ Back to docs](actions_ts_docs.md)

### `dropDatabase`

```

export const dropDatabase = async (params: {
  database_name: string;
```

[↑ Back to docs](actions_ts_docs.md)

### `dropTable`

```

export const dropTable = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `drop_option`

```
  database_name: string;
  drop_option: DropOption;
}) => {
```

[↑ Back to docs](actions_ts_docs.md)


## E

### `endregion`

```
};
//#endregion

```

[↑ Back to docs](actions_ts_docs.md)

### `error`

```
    return x;
  } catch (error) {
    unstable_rethrow(error);
```

[↑ Back to docs](actions_ts_docs.md)

### `export`

```

export const listDatabase = async () => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)


## F

### `fields`

```
  create_option,
  fields
}: {
```

[↑ Back to docs](actions_ts_docs.md)

### `from`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)


## G

### `get`

```
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
import { isResponseListExist } from '@/lib/utils';
```

[↑ Back to docs](actions_ts_docs.md)

### `global`

```
  try {
    const x = await get(`${ApiUrl.variables}/global`);
    return x;
```

[↑ Back to docs](actions_ts_docs.md)


## I

### `ITableColumns`

```
import {
  ITableColumns,
  ITableIndex,
```

[↑ Back to docs](actions_ts_docs.md)

### `ITableIndex`

```
  ITableColumns,
  ITableIndex,
  ITableSegment
```

[↑ Back to docs](actions_ts_docs.md)

### `ITableSegment`

```
  ITableIndex,
  ITableSegment
} from '@/lib/databse-interface';
```

[↑ Back to docs](actions_ts_docs.md)

### `import`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `indexes`

```
    const x = await get(
      `${ApiUrl.databases}/${database_name}/${ApiUrl.tables}/${table_name}/${ApiUrl.indexes}`
    );
```

[↑ Back to docs](actions_ts_docs.md)

### `interface`

```
  ITableSegment
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
```

[↑ Back to docs](actions_ts_docs.md)


## L

### `lib`

```

import { ApiUrl } from '@/lib/constant/api';
import { CreateOption, DropOption } from '@/lib/constant/common';
```

[↑ Back to docs](actions_ts_docs.md)

### `listDatabase`

```

export const listDatabase = async () => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `listTable`

```

export const listTable = async (database_name: string) => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `log`

```
    const x = await get(`${ApiUrl.databases}`);
    console.log('🚀 ~ x:', x);
    return x;
```

[↑ Back to docs](actions_ts_docs.md)


## N

### `name`

```
export const createDatabase = async (params: {
  database_name: string;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)

### `navigation`

```
import { isResponseListExist } from '@/lib/utils';
import { unstable_rethrow } from 'next/navigation';

```

[↑ Back to docs](actions_ts_docs.md)

### `next`

```
import { isResponseListExist } from '@/lib/utils';
import { unstable_rethrow } from 'next/navigation';

```

[↑ Back to docs](actions_ts_docs.md)


## P

### `Promise`

```
  table_name: string;
}): Promise<ITableColumns[]> => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `params`

```

export const createDatabase = async (params: {
  database_name: string;
```

[↑ Back to docs](actions_ts_docs.md)

### `post`

```
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
import { isResponseListExist } from '@/lib/utils';
```

[↑ Back to docs](actions_ts_docs.md)


## R

### `region`

```

//#region table

```

[↑ Back to docs](actions_ts_docs.md)

### `request`

```
} from '@/lib/databse-interface';
import { drop, get, post } from '@/lib/request';
import { isResponseListExist } from '@/lib/utils';
```

[↑ Back to docs](actions_ts_docs.md)

### `return`

```
    console.log('🚀 ~ x:', x);
    return x;
  } catch (error) {
```

[↑ Back to docs](actions_ts_docs.md)


## S

### `segments`

```
    const x = await get(
      `${ApiUrl.databases}/${database_name}/${ApiUrl.tables}/${table_name}/${ApiUrl.segments}`
    );
```

[↑ Back to docs](actions_ts_docs.md)

### `server`

```
'use server';

```

[↑ Back to docs](actions_ts_docs.md)

### `showConfigs`

```

export const showConfigs = async () => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `showDatabase`

```

export const showDatabase = async (params: { database_name: string }) => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `showTable`

```

export const showTable = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `showTableColumns`

```

export const showTableColumns = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `showTableIndexes`

```

export const showTableIndexes = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `showTableSegments`

```

export const showTableSegments = async ({
  database_name,
```

[↑ Back to docs](actions_ts_docs.md)

### `showVariables`

```

export const showVariables = async () => {
  try {
```

[↑ Back to docs](actions_ts_docs.md)

### `string`

```
export const createDatabase = async (params: {
  database_name: string;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)


## T

### `table`

```
import { isResponseListExist } from '@/lib/utils';
import { unstable_rethrow } from 'next/navigation';

```

[↑ Back to docs](actions_ts_docs.md)

### `table_name`

```
  database_name,
  table_name,
  create_option,
```

[↑ Back to docs](actions_ts_docs.md)

### `tables`

```
    const x = await get(
      `${ApiUrl.databases}/${database_name}/${ApiUrl.tables}`
    );
```

[↑ Back to docs](actions_ts_docs.md)

### `try`

```
export const listDatabase = async () => {
  try {
    const x = await get(`${ApiUrl.databases}`);
```

[↑ Back to docs](actions_ts_docs.md)

### `type`

```
  table_name: string;
  fields: Array<{ name: string; type: string; default?: string }>;
  create_option: CreateOption;
```

[↑ Back to docs](actions_ts_docs.md)


## U

### `unknown`

```
    return [];
  } catch (error: unknown) {
    console.log('🚀 ~ error:', error);
```

[↑ Back to docs](actions_ts_docs.md)

### `unstable_rethrow`

```
import { isResponseListExist } from '@/lib/utils';
import { unstable_rethrow } from 'next/navigation';

```

[↑ Back to docs](actions_ts_docs.md)

### `use`

```
'use server';

```

[↑ Back to docs](actions_ts_docs.md)

### `utils`

```
import { drop, get, post } from '@/lib/request';
import { isResponseListExist } from '@/lib/utils';
import { unstable_rethrow } from 'next/navigation'...
```

[↑ Back to docs](actions_ts_docs.md)


## V

### `variables`

```
  try {
    const x = await get(`${ApiUrl.variables}/global`);
    return x;
```

[↑ Back to docs](actions_ts_docs.md)


## X

### `x`

```
  ITableColumns,
  ITableIndex,
  ITableSegment
```

[↑ Back to docs](actions_ts_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
