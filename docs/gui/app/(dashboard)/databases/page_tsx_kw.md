# Keywords Index: page.tsx

**Source:** `gui/app/(dashboard)/databases/page.tsx`
**Total Keywords:** 42

---


## A

### `AddIcon`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';

```

[↑ Back to docs](page_tsx_docs.md)

### `actions`

```

import { listDatabase } from '../actions';
import { DatabaseCard } from '../database-card';
```

[↑ Back to docs](page_tsx_docs.md)

### `add`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';

```

[↑ Back to docs](page_tsx_docs.md)

### `async`

```

export default async function HomePage() {
  const ret = await listDatabase();
```

[↑ Back to docs](page_tsx_docs.md)

### `await`

```
export default async function HomePage() {
  const ret = await listDatabase();

```

[↑ Back to docs](page_tsx_docs.md)


## C

### `Card`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `CardHeader`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `CardTitle`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `Create`

```
            <AddIcon className="w-10 h-10"></AddIcon>
            <CardTitle className="text-1xl">Create Database</CardTitle>
          </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)

### `card`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `cols`

```
  return (
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
```

[↑ Back to docs](page_tsx_docs.md)

### `components`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `const`

```
export default async function HomePage() {
  const ret = await listDatabase();

```

[↑ Back to docs](page_tsx_docs.md)

### `creating`

```
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creating-dialog';

```

[↑ Back to docs](page_tsx_docs.md)


## D

### `Database`

```

import { listDatabase } from '../actions';
import { DatabaseCard } from '../database-card';
```

[↑ Back to docs](page_tsx_docs.md)

### `DatabaseCard`

```
import { listDatabase } from '../actions';
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creati...
```

[↑ Back to docs](page_tsx_docs.md)

### `DatabaseCreatingDialog`

```
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creating-dialog';

```

[↑ Back to docs](page_tsx_docs.md)

### `data`

```
import { listDatabase } from '../actions';
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creati...
```

[↑ Back to docs](page_tsx_docs.md)

### `database`

```
import { listDatabase } from '../actions';
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creati...
```

[↑ Back to docs](page_tsx_docs.md)

### `databases`

```
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></Datab...
```

[↑ Back to docs](page_tsx_docs.md)

### `default`

```

export default async function HomePage() {
  const ret = await listDatabase();
```

[↑ Back to docs](page_tsx_docs.md)

### `dialog`

```
import { DatabaseCard } from '../database-card';
import { DatabaseCreatingDialog } from '../database-creating-dialog';

```

[↑ Back to docs](page_tsx_docs.md)

### `div`

```
  return (
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
```

[↑ Back to docs](page_tsx_docs.md)


## E

### `export`

```

export default async function HomePage() {
  const ret = await listDatabase();
```

[↑ Back to docs](page_tsx_docs.md)


## F

### `from`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)

### `full`

```
      ))}
      <Card className="w-full max-w-sm">
        <DatabaseCreatingDialog>
```

[↑ Back to docs](page_tsx_docs.md)

### `function`

```

export default async function HomePage() {
  const ret = await listDatabase();
```

[↑ Back to docs](page_tsx_docs.md)


## G

### `gap`

```
  return (
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
```

[↑ Back to docs](page_tsx_docs.md)

### `grid`

```
  return (
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
```

[↑ Back to docs](page_tsx_docs.md)


## H

### `HomePage`

```

export default async function HomePage() {
  const ret = await listDatabase();
```

[↑ Back to docs](page_tsx_docs.md)


## I

### `idx`

```
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></Datab...
```

[↑ Back to docs](page_tsx_docs.md)

### `import`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';
```

[↑ Back to docs](page_tsx_docs.md)


## K

### `key`

```
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></DatabaseCard>
      ))}
```

[↑ Back to docs](page_tsx_docs.md)


## M

### `map`

```
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></Datab...
```

[↑ Back to docs](page_tsx_docs.md)

### `max`

```
      ))}
      <Card className="w-full max-w-sm">
        <DatabaseCreatingDialog>
```

[↑ Back to docs](page_tsx_docs.md)


## N

### `number`

```
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></Datab...
```

[↑ Back to docs](page_tsx_docs.md)


## P

### `public`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';

```

[↑ Back to docs](page_tsx_docs.md)


## R

### `ret`

```
export default async function HomePage() {
  const ret = await listDatabase();

```

[↑ Back to docs](page_tsx_docs.md)

### `return`

```

  return (
    <div className="grid grid-cols-4 gap-4">
```

[↑ Back to docs](page_tsx_docs.md)


## S

### `string`

```
    <div className="grid grid-cols-4 gap-4">
      {ret?.databases?.map((x: string, idx: number) => (
        <DatabaseCard key={idx} data={x}></Datab...
```

[↑ Back to docs](page_tsx_docs.md)

### `svg`

```
import { Card, CardHeader, CardTitle } from '@/components/ui/card';
import AddIcon from '/public/add.svg';

```

[↑ Back to docs](page_tsx_docs.md)


## T

### `text`

```
            <AddIcon className="w-10 h-10"></AddIcon>
            <CardTitle className="text-1xl">Create Database</CardTitle>
          </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
