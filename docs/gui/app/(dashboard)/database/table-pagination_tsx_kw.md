# Keywords Index: table-pagination.tsx

**Source:** `gui/app/(dashboard)/database/table-pagination.tsx`
**Total Keywords:** 67

---


## B

### `Button`

```

import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `between`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `button`

```

import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## C

### `ChevronLeftIcon`

```
import {
  ChevronLeftIcon,
  ChevronRightIcon,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `ChevronRightIcon`

```
  ChevronLeftIcon,
  ChevronRightIcon,
  DoubleArrowLeftIcon,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `center`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `components`

```

import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## D

### `DataTablePagination`

```

interface DataTablePaginationProps<TData> {
  table: Table<TData>;
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `DataTablePaginationProps`

```

interface DataTablePaginationProps<TData> {
  table: Table<TData>;
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `DoubleArrowLeftIcon`

```
  ChevronRightIcon,
  DoubleArrowLeftIcon,
  DoubleArrowRightIcon
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `DoubleArrowRightIcon`

```
  DoubleArrowLeftIcon,
  DoubleArrowRightIcon
} from '@radix-ui/react-icons';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `disabled`

```
            onClick={() => table.setPageIndex(0)}
            disabled={!table.getCanPreviousPage()}
          >
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `div`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## E

### `export`

```

export function DataTablePagination<TData>({
  table
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## F

### `first`

```
          >
            <span className="sr-only">Go to first page</span>
            <DoubleArrowLeftIcon className="h-4 w-4" />
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `flex`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `font`

```
        <div className="flex items-center space-x-2">
          <p className="text-sm font-medium">Rows per page</p>
          <Select
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `foreground`

```
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
        {table.getFilteredSe...
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `from`

```
  DoubleArrowRightIcon
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `function`

```

export function DataTablePagination<TData>({
  table
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## H

### `hidden`

```
            variant="outline"
            className="hidden h-8 w-8 p-0 lg:flex"
            onClick={() => table.setPageIndex(0)}
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## I

### `icons`

```
  DoubleArrowRightIcon
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `import`

```
import {
  ChevronLeftIcon,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `interface`

```

interface DataTablePaginationProps<TData> {
  table: Table<TData>;
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `items`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## J

### `justify`

```
  return (
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## K

### `key`

```
              {[10, 20, 30, 40, 50].map((pageSize) => (
                <SelectItem key={pageSize} value={`${pageSize}`}>
                  {pageSize}
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## L

### `last`

```
          >
            <span className="sr-only">Go to last page</span>
            <DoubleArrowRightIcon className="h-4 w-4" />
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `length`

```
      <div className="flex-1 text-sm text-muted-foreground">
        {table.getFilteredSelectedRowModel().rows.length} of{' '}
        {table.getFilte...
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## M

### `map`

```
            <SelectContent side="top">
              {[10, 20, 30, 40, 50].map((pageSize) => (
                <SelectItem key={pageSize} value={`${pa...
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `medium`

```
        <div className="flex items-center space-x-2">
          <p className="text-sm font-medium">Rows per page</p>
          <Select
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `muted`

```
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
        {table.getFilteredSe...
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## N

### `Number`

```
            onValueChange={(value: string) => {
              table.setPageSize(Number(value));
            }}
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `next`

```
            className="h-8 w-8 p-0"
            onClick={() => table.nextPage()}
            disabled={!table.getCanNextPage()}
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## O

### `only`

```
          >
            <span className="sr-only">Go to first page</span>
            <DoubleArrowLeftIcon className="h-4 w-4" />
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `outline`

```
          <Button
            variant="outline"
            className="hidden h-8 w-8 p-0 lg:flex"
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## P

### `Page`

```
            onValueChange={(value: string) => {
              table.setPageSize(Number(value));
            }}
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `page`

```
        <div className="flex items-center space-x-2">
          <p className="text-sm font-medium">Rows per page</p>
          <Select
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `pagination`

```
          <Select
            value={`${table.getState().pagination.pageSize}`}
            onValueChange={(value: string) => {
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `per`

```
        <div className="flex items-center space-x-2">
          <p className="text-sm font-medium">Rows per page</p>
          <Select
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `placeholder`

```
            <SelectTrigger className="h-8 w-[70px]">
              <SelectValue placeholder={table.getState().pagination.pageSize} />
            </Se...
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `previous`

```
            className="h-8 w-8 p-0"
            onClick={() => table.previousPage()}
            disabled={!table.getCanPreviousPage()}
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## R

### `Rows`

```
        <div className="flex items-center space-x-2">
          <p className="text-sm font-medium">Rows per page</p>
          <Select
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `radix`

```
  DoubleArrowRightIcon
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `react`

```
  DoubleArrowRightIcon
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `return`

```
}: DataTablePaginationProps<TData>) {
  return (
    <div className="flex items-center justify-between px-2">
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `row`

```
  ChevronRightIcon,
  DoubleArrowLeftIcon,
  DoubleArrowRightIcon
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `rows`

```
      <div className="flex-1 text-sm text-muted-foreground">
        {table.getFilteredSelectedRowModel().rows.length} of{' '}
        {table.getFilte...
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## S

### `Select`

```
import {
  Select,
  SelectContent,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `SelectContent`

```
  Select,
  SelectContent,
  SelectItem,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `SelectItem`

```
  SelectContent,
  SelectItem,
  SelectTrigger,
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `SelectTrigger`

```
  SelectItem,
  SelectTrigger,
  SelectValue
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `SelectValue`

```
  SelectTrigger,
  SelectValue
} from '@/components/ui/select';
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `select`

```
  SelectValue
} from '@/components/ui/select';

```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `selected`

```
        {table.getFilteredSelectedRowModel().rows.length} of{' '}
        {table.getFilteredRowModel().rows.length} row(s) selected.
      </div>
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `side`

```
            </SelectTrigger>
            <SelectContent side="top">
              {[10, 20, 30, 40, 50].map((pageSize) => (
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `space`

```
      </div>
      <div className="flex items-center space-x-6 lg:space-x-8">
        <div className="flex items-center space-x-2">
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `span`

```
          >
            <span className="sr-only">Go to first page</span>
            <DoubleArrowLeftIcon className="h-4 w-4" />
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `string`

```
            value={`${table.getState().pagination.pageSize}`}
            onValueChange={(value: string) => {
              table.setPageSize(Number(v...
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## T

### `TData`

```

interface DataTablePaginationProps<TData> {
  table: Table<TData>;
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `Table`

```
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';

```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `table`

```
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';

```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `tanstack`

```
} from '@radix-ui/react-icons';
import { Table } from '@tanstack/react-table';

```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `text`

```
    <div className="flex items-center justify-between px-2">
      <div className="flex-1 text-sm text-muted-foreground">
        {table.getFilteredSe...
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `top`

```
            </SelectTrigger>
            <SelectContent side="top">
              {[10, 20, 30, 40, 50].map((pageSize) => (
```

[↑ Back to docs](table-pagination_tsx_docs.md)


## V

### `value`

```
          <Select
            value={`${table.getState().pagination.pageSize}`}
            onValueChange={(value: string) => {
```

[↑ Back to docs](table-pagination_tsx_docs.md)

### `variant`

```
          <Button
            variant="outline"
            className="hidden h-8 w-8 p-0 lg:flex"
```

[↑ Back to docs](table-pagination_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
