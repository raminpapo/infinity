# Keywords Index: indexes.tsx

**Source:** `gui/app/(dashboard)/database/[databaseId]/table/[tableId]/indexes.tsx`
**Total Keywords:** 36

---


## A

### `app`

```
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'a...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `auto`

```
  return (
    <div className="container mx-auto py-10">
      <DataTable columns={columns} data={tableIndexes} />
```

[↑ Back to docs](indexes_tsx_docs.md)


## C

### `ColumnDef`

```
import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(d...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `Columns`

```
    accessorKey: 'columns',
    header: 'Columns'
  },
```

[↑ Back to docs](indexes_tsx_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](indexes_tsx_docs.md)

### `columns`

```

export const columns: ColumnDef<ITableIndex>[] = [
  {
```

[↑ Back to docs](indexes_tsx_docs.md)

### `const`

```

export const columns: ColumnDef<ITableIndex>[] = [
  {
```

[↑ Back to docs](indexes_tsx_docs.md)

### `container`

```
  return (
    <div className="container mx-auto py-10">
      <DataTable columns={columns} data={tableIndexes} />
```

[↑ Back to docs](indexes_tsx_docs.md)


## D

### `DataTable`

```
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'app/(dashboard)/database/infinity-table';
import { P...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `dashboard`

```
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'a...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `data`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `database`

```
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'a...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `databse`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `div`

```
  return (
    <div className="container mx-auto py-10">
      <DataTable columns={columns} data={tableIndexes} />
```

[↑ Back to docs](indexes_tsx_docs.md)


## E

### `export`

```

export const columns: ColumnDef<ITableIndex>[] = [
  {
```

[↑ Back to docs](indexes_tsx_docs.md)


## F

### `from`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `function`

```

export function TableIndexes({ tableId, databaseId }: PureDatabaseRouteParams) {
  const { tableIndexes } = useFetchTableIndexes({ tableId, databaseI...
```

[↑ Back to docs](indexes_tsx_docs.md)


## H

### `header`

```
    accessorKey: 'columns',
    header: 'Columns'
  },
```

[↑ Back to docs](indexes_tsx_docs.md)

### `hooks`

```
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'a...
```

[↑ Back to docs](indexes_tsx_docs.md)


## I

### `ITableIndex`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `Index`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `import`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)

### `index_name`

```
  {
    accessorKey: 'index_name',
    header: 'Index Name'
```

[↑ Back to docs](indexes_tsx_docs.md)

### `index_type`

```
  {
    accessorKey: 'index_type',
    header: 'Index Type'
```

[↑ Back to docs](indexes_tsx_docs.md)

### `infinity`

```
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'app/(dashboard)/database/infinity-table';
import { P...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `interface`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)


## L

### `lib`

```

import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
```

[↑ Back to docs](indexes_tsx_docs.md)


## N

### `Name`

```
    accessorKey: 'index_name',
    header: 'Index Name'
  },
```

[↑ Back to docs](indexes_tsx_docs.md)


## P

### `PureDatabaseRouteParams`

```
import { DataTable } from 'app/(dashboard)/database/infinity-table';
import { PureDatabaseRouteParams } from 'app/(dashboard)/database/interface';

```

[↑ Back to docs](indexes_tsx_docs.md)


## R

### `react`

```
import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(d...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `return`

```

  return (
    <div className="container mx-auto py-10">
```

[↑ Back to docs](indexes_tsx_docs.md)


## T

### `TableIndexes`

```
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(dashboard)/database/hooks';
import { DataTable } from 'a...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `Type`

```
    accessorKey: 'index_type',
    header: 'Index Type'
  }
```

[↑ Back to docs](indexes_tsx_docs.md)

### `table`

```
import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(d...
```

[↑ Back to docs](indexes_tsx_docs.md)

### `tanstack`

```
import { ITableIndex } from '@/lib/databse-interface';
import { ColumnDef } from '@tanstack/react-table';
import { useFetchTableIndexes } from 'app/(d...
```

[↑ Back to docs](indexes_tsx_docs.md)


## U

### `use`

```
'use client';

```

[↑ Back to docs](indexes_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
