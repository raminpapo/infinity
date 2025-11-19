# Keywords Index: infinity-table.tsx

**Source:** `gui/app/(dashboard)/database/infinity-table.tsx`
**Total Keywords:** 49

---


## A

### `app`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)


## B

### `border`

```
    <div>
      <div className="rounded-md border">
        <Table>
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## C

### `ColumnDef`

```
import {
  ColumnDef,
  flexRender,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `cell`

```
                >
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `center`

```
                  return (
                    <TableHead key={header.id} className="text-center">
                      {header.isPlaceholder
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `column`

```
interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
  data: TData[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `columns`

```
interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
  data: TData[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `components`

```
  TableRow
} from '@/components/ui/table';
import {
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `const`

```
}: DataTableProps<TData, TValue>) {
  const table = useReactTable({
    data,
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## D

### `DataTable`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `DataTablePagination`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `DataTableProps`

```

interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `dashboard`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `data`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `database`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `div`

```
  return (
    <div>
      <div className="rounded-md border">
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## E

### `export`

```

export function DataTable<TData, TValue>({
  columns,
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## F

### `from`

```
  TableRow
} from '@/components/ui/table';
import {
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `function`

```

export function DataTable<TData, TValue>({
  columns,
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## H

### `header`

```
          <TableHeader>
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `headers`

```
              <TableRow key={headerGroup.id}>
                {headerGroup.headers.map((header) => {
                  return (
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## I

### `import`

```

import {
  Table,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `interface`

```

interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## K

### `key`

```
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
                {headerGroup.headers.map((he...
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## L

### `length`

```
          <TableBody>
            {table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row) => (
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## M

### `map`

```
          <TableHeader>
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## N

### `null`

```
                      {header.isPlaceholder
                        ? null
                        : flexRender(
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## P

### `pagination`

```
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';

```

[↑ Back to docs](infinity-table_tsx_docs.md)


## R

### `react`

```
  useReactTable
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `results`

```
                >
                  No results.
                </TableCell>
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `return`

```

  return (
    <div>
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `rounded`

```
    <div>
      <div className="rounded-md border">
        <Table>
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `row`

```
          <TableBody>
            {table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row) => (
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `rows`

```
          <TableBody>
            {table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row) => (
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## S

### `selected`

```
                  key={row.id}
                  data-state={row.getIsSelected() && 'selected'}
                >
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `state`

```
                  key={row.id}
                  data-state={row.getIsSelected() && 'selected'}
                >
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## T

### `TData`

```

interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TValue`

```

interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `Table`

```
import {
  Table,
  TableBody,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TableBody`

```
  Table,
  TableBody,
  TableCell,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TableCell`

```
  TableBody,
  TableCell,
  TableHead,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TableHead`

```
  TableCell,
  TableHead,
  TableHeader,
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TableHeader`

```
  TableHead,
  TableHeader,
  TableRow
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `TableRow`

```
  TableHeader,
  TableRow
} from '@/components/ui/table';
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `table`

```
  TableRow
} from '@/components/ui/table';
import {
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `tanstack`

```
  useReactTable
} from '@tanstack/react-table';
import { DataTablePagination } from 'app/(dashboard)/database/table-pagination';
```

[↑ Back to docs](infinity-table_tsx_docs.md)

### `text`

```
                  return (
                    <TableHead key={header.id} className="text-center">
                      {header.isPlaceholder
```

[↑ Back to docs](infinity-table_tsx_docs.md)


## U

### `use`

```
'use client';

```

[↑ Back to docs](infinity-table_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
