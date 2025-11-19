# Keywords Index: database-card.tsx

**Source:** `gui/app/(dashboard)/database-card.tsx`
**Total Keywords:** 78

---


## A

### `AlertDialog`

```
import {
  AlertDialog,
  AlertDialogAction,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogAction`

```
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogCancel`

```
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogContent`

```
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogDescription`

```
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogFooter`

```
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogHeader`

```
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogTitle`

```
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger
```

[↑ Back to docs](database-card_tsx_docs.md)

### `AlertDialogTrigger`

```
  AlertDialogTitle,
  AlertDialogTrigger
} from '@/components/ui/alert-dialog';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `Are`

```
        <AlertDialogHeader>
          <AlertDialogTitle>Are you sure you want to delete?</AlertDialogTitle>
          <AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `action`

```
          <AlertDialogDescription>
            This action cannot be undone.
          </AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `alert`

```
  AlertDialogTrigger
} from '@/components/ui/alert-dialog';
import {
```

[↑ Back to docs](database-card_tsx_docs.md)


## B

### `between`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `block`

```
          <DeleteDropdown deleteItem={() => {}}>
            <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon>
          </DeleteD...
```

[↑ Back to docs](database-card_tsx_docs.md)


## C

### `Cancel`

```
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `Card`

```
import {
  Card,
  CardDescription,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `CardDescription`

```
  Card,
  CardDescription,
  CardHeader,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `CardHeader`

```
  CardDescription,
  CardHeader,
  CardTitle
```

[↑ Back to docs](database-card_tsx_docs.md)

### `CardTitle`

```
  CardHeader,
  CardTitle
} from '@/components/ui/card';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `Continue`

```
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction onClick={deleteItem}>Continue</AlertDialogAction>
        </Alert...
```

[↑ Back to docs](database-card_tsx_docs.md)

### `cannot`

```
          <AlertDialogDescription>
            This action cannot be undone.
          </AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `card`

```
  CardTitle
} from '@/components/ui/card';
import {
```

[↑ Back to docs](database-card_tsx_docs.md)

### `center`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `children`

```
const DeleteConfirm = ({
  children,
  deleteItem
```

[↑ Back to docs](database-card_tsx_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](database-card_tsx_docs.md)

### `components`

```
  AlertDialogTrigger
} from '@/components/ui/alert-dialog';
import {
```

[↑ Back to docs](database-card_tsx_docs.md)

### `const`

```

const DeleteConfirm = ({
  children,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `cursor`

```
          <DropdownMenuItem
            className="cursor-pointer"
            onSelect={(e) => e.preventDefault()}
```

[↑ Back to docs](database-card_tsx_docs.md)


## D

### `DatabaseCard`

```

export function DatabaseCard({ data }: { data: string }) {
  return (
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DeleteConfirm`

```

const DeleteConfirm = ({
  children,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DeleteDropdown`

```

export const DeleteDropdown = ({
  children,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DeleteIcon`

```
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `Drop`

```
import {
  DropdownMenu,
  DropdownMenuContent,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DropdownMenu`

```
import {
  DropdownMenu,
  DropdownMenuContent,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DropdownMenuContent`

```
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DropdownMenuItem`

```
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger
```

[↑ Back to docs](database-card_tsx_docs.md)

### `DropdownMenuTrigger`

```
  DropdownMenuItem,
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `data`

```

export function DatabaseCard({ data }: { data: string }) {
  return (
```

[↑ Back to docs](database-card_tsx_docs.md)

### `delete`

```
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `description`

```
        <CardTitle className="text-1xl">{data}</CardTitle>
        <CardDescription>db description</CardDescription>
      </CardHeader>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `dialog`

```
  AlertDialogTrigger
} from '@/components/ui/alert-dialog';
import {
```

[↑ Back to docs](database-card_tsx_docs.md)

### `div`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `dropdown`

```
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
import { PropsWithChildren } from 'react';
```

[↑ Back to docs](database-card_tsx_docs.md)


## E

### `export`

```

export const DeleteDropdown = ({
  children,
```

[↑ Back to docs](database-card_tsx_docs.md)


## F

### `false`

```
  return (
    <DropdownMenu modal={false}>
      <DropdownMenuTrigger>{children}</DropdownMenuTrigger>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `flex`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `from`

```
  AlertDialogTrigger
} from '@/components/ui/alert-dialog';
import {
```

[↑ Back to docs](database-card_tsx_docs.md)

### `full`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `function`

```

export function DatabaseCard({ data }: { data: string }) {
  return (
```

[↑ Back to docs](database-card_tsx_docs.md)


## I

### `IProps`

```

interface IProps {
  deleteItem?: () => void;
```

[↑ Back to docs](database-card_tsx_docs.md)

### `import`

```

import {
  AlertDialog,
```

[↑ Back to docs](database-card_tsx_docs.md)

### `inline`

```
          <DeleteDropdown deleteItem={() => {}}>
            <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon>
          </DeleteD...
```

[↑ Back to docs](database-card_tsx_docs.md)

### `interface`

```

interface IProps {
  deleteItem?: () => void;
```

[↑ Back to docs](database-card_tsx_docs.md)

### `items`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)


## J

### `justify`

```
          >
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
```

[↑ Back to docs](database-card_tsx_docs.md)


## M

### `MoreIcon`

```
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';

```

[↑ Back to docs](database-card_tsx_docs.md)

### `max`

```
  return (
    <Card className="w-full max-w-sm ">
      <CardHeader className="pt-3">
```

[↑ Back to docs](database-card_tsx_docs.md)

### `menu`

```
  DropdownMenuTrigger
} from '@/components/ui/dropdown-menu';
import { PropsWithChildren } from 'react';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `modal`

```
  return (
    <DropdownMenu modal={false}>
      <DropdownMenuTrigger>{children}</DropdownMenuTrigger>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `more`

```
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';

```

[↑ Back to docs](database-card_tsx_docs.md)


## P

### `PropsWithChildren`

```
} from '@/components/ui/dropdown-menu';
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `pointer`

```
          <DropdownMenuItem
            className="cursor-pointer"
            onSelect={(e) => e.preventDefault()}
```

[↑ Back to docs](database-card_tsx_docs.md)

### `public`

```
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)


## R

### `React`

```
  deleteItem
}: React.PropsWithChildren<{ deleteItem?: () => void }>) => {
  return (
```

[↑ Back to docs](database-card_tsx_docs.md)

### `react`

```
} from '@/components/ui/dropdown-menu';
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)

### `return`

```
}: PropsWithChildren & IProps) => {
  return (
    <AlertDialog>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `right`

```
      <CardHeader className="pt-3">
        <div className="text-right">
          <DeleteDropdown deleteItem={() => {}}>
```

[↑ Back to docs](database-card_tsx_docs.md)


## S

### `span`

```
            <div className="flex items-center justify-between w-full">
              <span>Drop</span>
              <DeleteIcon className="h-4 w-4"><...
```

[↑ Back to docs](database-card_tsx_docs.md)

### `string`

```

export function DatabaseCard({ data }: { data: string }) {
  return (
```

[↑ Back to docs](database-card_tsx_docs.md)

### `sure`

```
        <AlertDialogHeader>
          <AlertDialogTitle>Are you sure you want to delete?</AlertDialogTitle>
          <AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `svg`

```
import { PropsWithChildren } from 'react';
import DeleteIcon from '/public/delete.svg';
import MoreIcon from '/public/more.svg';
```

[↑ Back to docs](database-card_tsx_docs.md)


## T

### `This`

```
          <AlertDialogDescription>
            This action cannot be undone.
          </AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `text`

```
      <CardHeader className="pt-3">
        <div className="text-right">
          <DeleteDropdown deleteItem={() => {}}>
```

[↑ Back to docs](database-card_tsx_docs.md)


## U

### `undone`

```
          <AlertDialogDescription>
            This action cannot be undone.
          </AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)

### `use`

```
'use client';

```

[↑ Back to docs](database-card_tsx_docs.md)


## V

### `void`

```
interface IProps {
  deleteItem?: () => void;
}
```

[↑ Back to docs](database-card_tsx_docs.md)


## W

### `want`

```
        <AlertDialogHeader>
          <AlertDialogTitle>Are you sure you want to delete?</AlertDialogTitle>
          <AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)


## Y

### `you`

```
        <AlertDialogHeader>
          <AlertDialogTitle>Are you sure you want to delete?</AlertDialogTitle>
          <AlertDialogDescription>
```

[↑ Back to docs](database-card_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
