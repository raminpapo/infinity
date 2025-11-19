# Keywords Index: page.tsx

**Source:** `gui/app/(dashboard)/tables/page.tsx`
**Total Keywords:** 53

---


## A

### `actions`

```
} from '@/components/ui/table';
import { listDatabase, listTable } from '../actions';
import { InfinityContextMenuContent } from './context-menu';
```

[↑ Back to docs](page_tsx_docs.md)

### `async`

```

async function InfinityTable() {
  const tables = await listTable('default_db');
```

[↑ Back to docs](page_tsx_docs.md)

### `await`

```
async function InfinityTable() {
  const tables = await listTable('default_db');
  return (
```

[↑ Back to docs](page_tsx_docs.md)


## C

### `center`

```
        <TableRow>
          <TableHead className="text-center">Name</TableHead>
        </TableRow>
```

[↑ Back to docs](page_tsx_docs.md)

### `children`

```
      label: 'Navigation',
      children: [
        {
```

[↑ Back to docs](page_tsx_docs.md)

### `components`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `console`

```
    const tables = await listTable(latestDatabase);
    console.log('🚀 ~ ret:', tables);
    items.push({
```

[↑ Back to docs](page_tsx_docs.md)

### `const`

```
async function InfinityTable() {
  const tables = await listTable('default_db');
  return (
```

[↑ Back to docs](page_tsx_docs.md)

### `context`

```
import { listDatabase, listTable } from '../actions';
import { InfinityContextMenuContent } from './context-menu';

```

[↑ Back to docs](page_tsx_docs.md)


## D

### `DatabasePage`

```

export default async function DatabasePage() {
  const items: MenuItem[] = [
```

[↑ Back to docs](page_tsx_docs.md)

### `databases`

```
  const ret = await listDatabase();
  if (ret.databases?.length > 1) {
    const latestDatabase = ret.databases?.at(-1);
```

[↑ Back to docs](page_tsx_docs.md)

### `default`

```
async function InfinityTable() {
  const tables = await listTable('default_db');
  return (
```

[↑ Back to docs](page_tsx_docs.md)

### `default_db`

```
async function InfinityTable() {
  const tables = await listTable('default_db');
  return (
```

[↑ Back to docs](page_tsx_docs.md)

### `div`

```
  return (
    <div className="flex divide-x ">
      <section className="w-40">
```

[↑ Back to docs](page_tsx_docs.md)

### `divide`

```
  return (
    <div className="flex divide-x ">
      <section className="w-40">
```

[↑ Back to docs](page_tsx_docs.md)


## E

### `export`

```

export default async function DatabasePage() {
  const items: MenuItem[] = [
```

[↑ Back to docs](page_tsx_docs.md)


## F

### `flex`

```
  return (
    <div className="flex divide-x ">
      <section className="w-40">
```

[↑ Back to docs](page_tsx_docs.md)

### `font`

```
          <TableRow key={table}>
            <TableCell className="font-medium">{table}</TableCell>
          </TableRow>
```

[↑ Back to docs](page_tsx_docs.md)

### `from`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `function`

```

async function InfinityTable() {
  const tables = await listTable('default_db');
```

[↑ Back to docs](page_tsx_docs.md)


## I

### `InfinityContextMenuContent`

```
import { listDatabase, listTable } from '../actions';
import { InfinityContextMenuContent } from './context-menu';

```

[↑ Back to docs](page_tsx_docs.md)

### `InfinityTable`

```

async function InfinityTable() {
  const tables = await listTable('default_db');
```

[↑ Back to docs](page_tsx_docs.md)

### `Item`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `import`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `items`

```
export default async function DatabasePage() {
  const items: MenuItem[] = [
    {
```

[↑ Back to docs](page_tsx_docs.md)


## K

### `key`

```
        {tables.tables?.map((table: string) => (
          <TableRow key={table}>
            <TableCell className="font-medium">{table}</TableCell>
```

[↑ Back to docs](page_tsx_docs.md)


## L

### `label`

```
      key: 'sub1',
      label: 'Navigation',
      children: [
```

[↑ Back to docs](page_tsx_docs.md)

### `latestDatabase`

```
  if (ret.databases?.length > 1) {
    const latestDatabase = ret.databases?.at(-1);
    const tables = await listTable(latestDatabase);
```

[↑ Back to docs](page_tsx_docs.md)

### `length`

```
  const ret = await listDatabase();
  if (ret.databases?.length > 1) {
    const latestDatabase = ret.databases?.at(-1);
```

[↑ Back to docs](page_tsx_docs.md)

### `log`

```
    const tables = await listTable(latestDatabase);
    console.log('🚀 ~ ret:', tables);
    items.push({
```

[↑ Back to docs](page_tsx_docs.md)


## M

### `MenuItem`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `map`

```
      <TableBody>
        {tables.tables?.map((table: string) => (
          <TableRow key={table}>
```

[↑ Back to docs](page_tsx_docs.md)

### `medium`

```
          <TableRow key={table}>
            <TableCell className="font-medium">{table}</TableCell>
          </TableRow>
```

[↑ Back to docs](page_tsx_docs.md)

### `menu`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)


## N

### `Name`

```
        <TableRow>
          <TableHead className="text-center">Name</TableHead>
        </TableRow>
```

[↑ Back to docs](page_tsx_docs.md)

### `Navigation`

```
      key: 'sub1',
      label: 'Navigation',
      children: [
```

[↑ Back to docs](page_tsx_docs.md)


## P

### `push`

```
    console.log('🚀 ~ ret:', tables);
    items.push({
      key: latestDatabase,
```

[↑ Back to docs](page_tsx_docs.md)


## R

### `ret`

```
  const tables = await listTable('default_db');
  return (
    <Table>
```

[↑ Back to docs](page_tsx_docs.md)

### `return`

```
  const tables = await listTable('default_db');
  return (
    <Table>
```

[↑ Back to docs](page_tsx_docs.md)


## S

### `SideMenu`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `section`

```
    <div className="flex divide-x ">
      <section className="w-40">
        <SideMenu
```

[↑ Back to docs](page_tsx_docs.md)

### `side`

```
import SideMenu, { MenuItem } from '@/components/ui/side-menu';
import {
```

[↑ Back to docs](page_tsx_docs.md)

### `string`

```
      <TableBody>
        {tables.tables?.map((table: string) => (
          <TableRow key={table}>
```

[↑ Back to docs](page_tsx_docs.md)

### `sub1`

```
    {
      key: 'sub1',
      label: 'Navigation',
```

[↑ Back to docs](page_tsx_docs.md)


## T

### `Table`

```
import {
  Table,
  TableBody,
```

[↑ Back to docs](page_tsx_docs.md)

### `TableBody`

```
  Table,
  TableBody,
  TableCell,
```

[↑ Back to docs](page_tsx_docs.md)

### `TableCell`

```
  TableBody,
  TableCell,
  TableHead,
```

[↑ Back to docs](page_tsx_docs.md)

### `TableHead`

```
  TableCell,
  TableHead,
  TableHeader,
```

[↑ Back to docs](page_tsx_docs.md)

### `TableHeader`

```
  TableHead,
  TableHeader,
  TableRow
```

[↑ Back to docs](page_tsx_docs.md)

### `TableRow`

```
  TableHeader,
  TableRow
} from '@/components/ui/table';
```

[↑ Back to docs](page_tsx_docs.md)

### `table`

```
  TableRow
} from '@/components/ui/table';
import { listDatabase, listTable } from '../actions';
```

[↑ Back to docs](page_tsx_docs.md)

### `tables`

```
async function InfinityTable() {
  const tables = await listTable('default_db');
  return (
```

[↑ Back to docs](page_tsx_docs.md)

### `text`

```
import { listDatabase, listTable } from '../actions';
import { InfinityContextMenuContent } from './context-menu';

```

[↑ Back to docs](page_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
