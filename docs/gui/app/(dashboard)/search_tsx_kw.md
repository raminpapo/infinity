# Keywords Index: search.tsx

**Source:** `gui/app/(dashboard)/search.tsx`
**Total Keywords:** 48

---


## A

### `absolute`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)

### `action`

```
  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 ...
```

[↑ Back to docs](search_tsx_docs.md)

### `auto`

```
  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 ...
```

[↑ Back to docs](search_tsx_docs.md)


## B

### `background`

```
        placeholder="Search..."
        className="w-full rounded-lg bg-background pl-8 md:w-[200px] lg:w-[336px]"
      />
```

[↑ Back to docs](search_tsx_docs.md)


## C

### `client`

```
'use client';

```

[↑ Back to docs](search_tsx_docs.md)

### `components`

```

import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
```

[↑ Back to docs](search_tsx_docs.md)

### `const`

```
export function SearchInput() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();
```

[↑ Back to docs](search_tsx_docs.md)


## E

### `export`

```

export function SearchInput() {
  const router = useRouter();
```

[↑ Back to docs](search_tsx_docs.md)


## F

### `FormData`

```

  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
```

[↑ Back to docs](search_tsx_docs.md)

### `flex`

```
  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 ...
```

[↑ Back to docs](search_tsx_docs.md)

### `foreground`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)

### `form`

```

  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
```

[↑ Back to docs](search_tsx_docs.md)

### `from`

```

import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
```

[↑ Back to docs](search_tsx_docs.md)

### `full`

```
        placeholder="Search..."
        className="w-full rounded-lg bg-background pl-8 md:w-[200px] lg:w-[336px]"
      />
```

[↑ Back to docs](search_tsx_docs.md)

### `function`

```

export function SearchInput() {
  const router = useRouter();
```

[↑ Back to docs](search_tsx_docs.md)


## G

### `get`

```
  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
```

[↑ Back to docs](search_tsx_docs.md)

### `grow`

```
  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 ...
```

[↑ Back to docs](search_tsx_docs.md)


## I

### `Input`

```
import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
import { Search } from 'lucide-react';
```

[↑ Back to docs](search_tsx_docs.md)

### `icons`

```

import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
```

[↑ Back to docs](search_tsx_docs.md)

### `import`

```

import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
```

[↑ Back to docs](search_tsx_docs.md)

### `input`

```
import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
import { Search } from 'lucide-react';
```

[↑ Back to docs](search_tsx_docs.md)


## L

### `left`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)

### `lucide`

```
import { Input } from '@/components/ui/input';
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](search_tsx_docs.md)


## M

### `muted`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)


## N

### `name`

```
      <Input
        name="q"
        type="search"
```

[↑ Back to docs](search_tsx_docs.md)

### `navigation`

```
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
import { useTransition } from 'react';
```

[↑ Back to docs](search_tsx_docs.md)

### `new`

```
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
    startTransition(() => {
```

[↑ Back to docs](search_tsx_docs.md)

### `next`

```
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
import { useTransition } from 'react';
```

[↑ Back to docs](search_tsx_docs.md)


## P

### `params`

```
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
    startTransition(() => {
```

[↑ Back to docs](search_tsx_docs.md)

### `placeholder`

```
        type="search"
        placeholder="Search..."
        className="w-full rounded-lg bg-background pl-8 md:w-[200px] lg:w-[336px]"
```

[↑ Back to docs](search_tsx_docs.md)


## R

### `react`

```
import { Input } from '@/components/ui/input';
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](search_tsx_docs.md)

### `relative`

```
  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 ...
```

[↑ Back to docs](search_tsx_docs.md)

### `replace`

```
    startTransition(() => {
      router.replace(`/?${params.toString()}`);
    });
```

[↑ Back to docs](search_tsx_docs.md)

### `return`

```

  return (
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
```

[↑ Back to docs](search_tsx_docs.md)

### `rounded`

```
        placeholder="Search..."
        className="w-full rounded-lg bg-background pl-8 md:w-[200px] lg:w-[336px]"
      />
```

[↑ Back to docs](search_tsx_docs.md)

### `router`

```
export function SearchInput() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();
```

[↑ Back to docs](search_tsx_docs.md)


## S

### `Search`

```
import { Input } from '@/components/ui/input';
import { Search } from 'lucide-react';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](search_tsx_docs.md)

### `SearchInput`

```

export function SearchInput() {
  const router = useRouter();
```

[↑ Back to docs](search_tsx_docs.md)

### `Spinner`

```

import { Spinner } from '@/components/icons';
import { Input } from '@/components/ui/input';
```

[↑ Back to docs](search_tsx_docs.md)

### `search`

```

  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
```

[↑ Back to docs](search_tsx_docs.md)

### `searchAction`

```

  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
```

[↑ Back to docs](search_tsx_docs.md)

### `string`

```
  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
```

[↑ Back to docs](search_tsx_docs.md)


## T

### `text`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)

### `top`

```
    <form action={searchAction} className="relative ml-auto flex-1 md:grow-0">
      <Search className="absolute left-2.5 top-[.75rem] h-4 w-4 text-mu...
```

[↑ Back to docs](search_tsx_docs.md)

### `type`

```
        name="q"
        type="search"
        placeholder="Search..."
```

[↑ Back to docs](search_tsx_docs.md)


## U

### `URLSearchParams`

```
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
    startTransition(() => {
```

[↑ Back to docs](search_tsx_docs.md)

### `use`

```
'use client';

```

[↑ Back to docs](search_tsx_docs.md)


## V

### `value`

```
  function searchAction(formData: FormData) {
    const value = formData.get('q') as string;
    const params = new URLSearchParams({ q: value });
```

[↑ Back to docs](search_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
