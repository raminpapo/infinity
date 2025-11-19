# Keywords Index: table-column-header.tsx

**Source:** `gui/app/(dashboard)/database/table-column-header.tsx`
**Total Keywords:** 65

---


## A

### `ArrowDownIcon`

```
import {
  ArrowDownIcon,
  ArrowUpIcon,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `ArrowUpIcon`

```
  ArrowDownIcon,
  ArrowUpIcon,
  CaretSortIcon,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `Asc`

```
            <ArrowUpIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70" />
            Asc
          </DropdownMenuItem>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `accent`

```
            size="sm"
            className="-ml-3 h-8 data-[state=open]:bg-accent"
          >
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `align`

```
        </DropdownMenuTrigger>
        <DropdownMenuContent align="start">
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `asc`

```
              <ArrowDownIcon className="ml-2 h-4 w-4" />
            ) : column.getIsSorted() === 'asc' ? (
              <ArrowUpIcon className="ml-2...
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## B

### `Button`

```
import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `button`

```
import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## C

### `CaretSortIcon`

```
  ArrowUpIcon,
  CaretSortIcon,
  EyeNoneIcon
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `Column`

```
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';

```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `center`

```
  return (
    <div className={cn('inline-flex items-center space-x-2', className)}>
      <DropdownMenu>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `column`

```
  extends React.HTMLAttributes<HTMLDivElement> {
  column: Column<TData, TValue>;
  title: string;
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `components`

```
import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## D

### `DataTableColumnHeader`

```

interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DataTableColumnHeaderProps`

```

interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `Desc`

```
            <ArrowDownIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70" />
            Desc
          </DropdownMenuItem>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DropdownMenu`

```
import {
  DropdownMenu,
  DropdownMenuContent,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DropdownMenuContent`

```
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DropdownMenuItem`

```
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuSeparator,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DropdownMenuSeparator`

```
  DropdownMenuItem,
  DropdownMenuSeparator,
  DropdownMenuTrigger
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `DropdownMenuTrigger`

```
  DropdownMenuSeparator,
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `data`

```
            size="sm"
            className="-ml-3 h-8 data-[state=open]:bg-accent"
          >
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `desc`

```
            <span>{title}</span>
            {column.getIsSorted() === 'desc' ? (
              <ArrowDownIcon className="ml-2 h-4 w-4" />
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `div`

```
  if (!column.getCanSort()) {
    return <div className={cn(className)}>{title}</div>;
  }
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `dropdown`

```
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
import { cn } from '@/lib/utils';
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## E

### `EyeNoneIcon`

```
  CaretSortIcon,
  EyeNoneIcon
} from '@radix-ui/react-icons';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `export`

```

export function DataTableColumnHeader<TData, TValue>({
  column,
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `extends`

```
interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
  column: Column<TData, TValue>;
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## F

### `false`

```
        <DropdownMenuContent align="start">
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
            <ArrowUpIcon classNam...
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `flex`

```
  return (
    <div className={cn('inline-flex items-center space-x-2', className)}>
      <DropdownMenu>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `foreground`

```
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
            <ArrowUpIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70...
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `from`

```
import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `function`

```

export function DataTableColumnHeader<TData, TValue>({
  column,
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## G

### `ghost`

```
          <Button
            variant="ghost"
            size="sm"
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## H

### `HTMLAttributes`

```
interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
  column: Column<TData, TValue>;
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `HTMLDivElement`

```
interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
  column: Column<TData, TValue>;
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `Hide`

```
            <EyeNoneIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70" />
            Hide
          </DropdownMenuItem>
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## I

### `icons`

```
  EyeNoneIcon
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `import`

```
import { Button } from '@/components/ui/button';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `inline`

```
  return (
    <div className={cn('inline-flex items-center space-x-2', className)}>
      <DropdownMenu>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `interface`

```

interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `items`

```
  return (
    <div className={cn('inline-flex items-center space-x-2', className)}>
      <DropdownMenu>
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## L

### `lib`

```
} from '@/components/ui/dropdown-menu';
import { cn } from '@/lib/utils';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## M

### `menu`

```
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
import { cn } from '@/lib/utils';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `muted`

```
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
            <ArrowUpIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70...
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## O

### `open`

```
            size="sm"
            className="-ml-3 h-8 data-[state=open]:bg-accent"
          >
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## R

### `React`

```
interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
  column: Column<TData, TValue>;
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `radix`

```
  EyeNoneIcon
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `react`

```
  EyeNoneIcon
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `return`

```
  if (!column.getCanSort()) {
    return <div className={cn(className)}>{title}</div>;
  }
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## S

### `size`

```
            variant="ghost"
            size="sm"
            className="-ml-3 h-8 data-[state=open]:bg-accent"
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `space`

```
  return (
    <div className={cn('inline-flex items-center space-x-2', className)}>
      <DropdownMenu>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `span`

```
          >
            <span>{title}</span>
            {column.getIsSorted() === 'desc' ? (
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `start`

```
        </DropdownMenuTrigger>
        <DropdownMenuContent align="start">
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `state`

```
            size="sm"
            className="-ml-3 h-8 data-[state=open]:bg-accent"
          >
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `string`

```
  column: Column<TData, TValue>;
  title: string;
}
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## T

### `TData`

```

interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `TValue`

```

interface DataTableColumnHeaderProps<TData, TValue>
  extends React.HTMLAttributes<HTMLDivElement> {
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `table`

```
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';

```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `tanstack`

```
} from '@radix-ui/react-icons';
import { Column } from '@tanstack/react-table';

```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `text`

```
          <DropdownMenuItem onClick={() => column.toggleSorting(false)}>
            <ArrowUpIcon className="mr-2 h-3.5 w-3.5 text-muted-foreground/70...
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `title`

```
  column: Column<TData, TValue>;
  title: string;
}
```

[↑ Back to docs](table-column-header_tsx_docs.md)

### `true`

```
          </DropdownMenuItem>
          <DropdownMenuItem onClick={() => column.toggleSorting(true)}>
            <ArrowDownIcon className="mr-2 h-3.5...
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## U

### `utils`

```
} from '@/components/ui/dropdown-menu';
import { cn } from '@/lib/utils';
import {
```

[↑ Back to docs](table-column-header_tsx_docs.md)


## V

### `variant`

```
          <Button
            variant="ghost"
            size="sm"
```

[↑ Back to docs](table-column-header_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
