# Keywords Index: table-creating-form.tsx

**Source:** `gui/app/(dashboard)/tables/table-creating-form.tsx`
**Total Keywords:** 87

---


## A

### `actions`

```
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';

```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `array`

```
    .trim(),
  // fields: z.array(),
  create_option: z.nativeEnum(CreateOption)
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `async`

```

  async function onSubmit(data: z.infer<typeof FormSchema>) {
    const ret = await createDatabase(data);
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `await`

```
  async function onSubmit(data: z.infer<typeof FormSchema>) {
    const ret = await createDatabase(data);
    console.log('🚀 ~ onSubmit ~ ret:', ret);
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## C

### `Create`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `CreateOption`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `common`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `components`

```

import { toast } from '@/components/hooks/use-toast';
import {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `console`

```
    const ret = await createDatabase(data);
    console.log('🚀 ~ onSubmit ~ ret:', ret);
    if (ret.error_code === 0) {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `const`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `constant`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `control`

```
        <FormField
          control={form.control}
          name="database_name"
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `create_option`

```
  // fields: z.array(),
  create_option: z.nativeEnum(CreateOption)
});
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `creating`

```
        className="w-2/3 space-y-6"
        id="database-creating"
      >
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## D

### `data`

```
export const FormSchema = z.object({
  database_name: z
    .string({
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `database`

```
export const FormSchema = z.object({
  database_name: z
    .string({
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `database_name`

```
export const FormSchema = z.object({
  database_name: z
    .string({
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `description`

```
        title: 'Create Success',
        description: ''
      });
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `display`

```
                  <SelectTrigger>
                    <SelectValue placeholder="Select a verified email to display" />
                  </SelectTrigg...
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## E

### `Error`

```
    defaultValues: {
      create_option: CreateOption.Error
    }
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `email`

```
                  <SelectTrigger>
                    <SelectValue placeholder="Select a verified email to display" />
                  </SelectTrigg...
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `error`

```
    .string({
      required_error: 'Please input name'
    })
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `error_code`

```
    console.log('🚀 ~ onSubmit ~ ret:', ret);
    if (ret.error_code === 0) {
      router.refresh();
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `export`

```

export const FormSchema = z.object({
  database_name: z
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## F

### `Form`

```
import { useRouter } from 'next/navigation';
import { useForm } from 'react-hook-form';
import { z } from 'zod';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormControl`

```
  Form,
  FormControl,
  FormField,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormField`

```
  FormControl,
  FormField,
  FormItem,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormItem`

```
  FormField,
  FormItem,
  FormLabel,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormLabel`

```
  FormItem,
  FormLabel,
  FormMessage
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormMessage`

```
  FormLabel,
  FormMessage
} from '@/components/ui/form';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `FormSchema`

```

export const FormSchema = z.object({
  database_name: z
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `field`

```
    .trim(),
  // fields: z.array(),
  create_option: z.nativeEnum(CreateOption)
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `fields`

```
    .trim(),
  // fields: z.array(),
  create_option: z.nativeEnum(CreateOption)
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `form`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `from`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `function`

```

export function TableCreatingForm({ hide }: IProps) {
  const router = useRouter();
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## H

### `hide`

```
interface IProps {
  hide(): void;
}
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `hook`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `hookform`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `hooks`

```

import { toast } from '@/components/hooks/use-toast';
import {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## I

### `IProps`

```

interface IProps {
  hide(): void;
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `Input`

```
} from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `ignore_if_exists`

```
                  <SelectItem value="error">error</SelectItem>
                  <SelectItem value="ignore_if_exists">
                    ignore_if_e...
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `import`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `infer`

```
  const router = useRouter();
  const form = useForm<z.infer<typeof FormSchema>>({
    resolver: zodResolver(FormSchema),
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `input`

```
} from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `interface`

```

interface IProps {
  hide(): void;
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## L

### `lib`

```
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
import { createDatabase } from '../actions';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `log`

```
    const ret = await createDatabase(data);
    console.log('🚀 ~ onSubmit ~ ret:', ret);
    if (ret.error_code === 0) {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## N

### `Name`

```
        onSubmit={form.handleSubmit(onSubmit)}
        className="w-2/3 space-y-6"
        id="database-creating"
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `name`

```
export const FormSchema = z.object({
  database_name: z
    .string({
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `navigation`

```
import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
import { useForm } from 'react-hook-form';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `next`

```
import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
import { useForm } from 'react-hook-form';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## O

### `object`

```

export const FormSchema = z.object({
  database_name: z
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `onSubmit`

```

  async function onSubmit(data: z.infer<typeof FormSchema>) {
    const ret = await createDatabase(data);
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `option`

```
  // fields: z.array(),
  create_option: z.nativeEnum(CreateOption)
});
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## P

### `Please`

```
    .string({
      required_error: 'Please input name'
    })
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `placeholder`

```
              <FormControl>
                <Input placeholder="name" {...field} />
              </FormControl>
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## R

### `react`

```
import { useRouter } from 'next/navigation';
import { useForm } from 'react-hook-form';
import { z } from 'zod';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `refresh`

```
    if (ret.error_code === 0) {
      router.refresh();
      hide();
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `render`

```
          name="database_name"
          render={({ field }) => (
            <FormItem>
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `required_error`

```
    .string({
      required_error: 'Please input name'
    })
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `resolver`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `resolvers`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `ret`

```
  async function onSubmit(data: z.infer<typeof FormSchema>) {
    const ret = await createDatabase(data);
    console.log('🚀 ~ onSubmit ~ ret:', ret);
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `return`

```

  return (
    <Form {...form}>
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `router`

```
export function TableCreatingForm({ hide }: IProps) {
  const router = useRouter();
  const form = useForm<z.infer<typeof FormSchema>>({
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## S

### `Select`

```
import {
  Select,
  SelectContent,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `SelectContent`

```
  Select,
  SelectContent,
  SelectItem,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `SelectItem`

```
  SelectContent,
  SelectItem,
  SelectTrigger,
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `SelectTrigger`

```
  SelectItem,
  SelectTrigger,
  SelectValue
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `SelectValue`

```
  SelectTrigger,
  SelectValue
} from '@/components/ui/select';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `Success`

```
      toast({
        title: 'Create Success',
        description: ''
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `select`

```
  SelectValue
} from '@/components/ui/select';
import { CreateOption } from '@/lib/constant/common';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `space`

```
        onSubmit={form.handleSubmit(onSubmit)}
        className="w-2/3 space-y-6"
        id="database-creating"
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `string`

```
  database_name: z
    .string({
      required_error: 'Please input name'
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## T

### `TableCreatingForm`

```

export function TableCreatingForm({ hide }: IProps) {
  const router = useRouter();
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `title`

```
      toast({
        title: 'Create Success',
        description: ''
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `toast`

```

import { toast } from '@/components/hooks/use-toast';
import {
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `trim`

```
    })
    .trim(),
  // fields: z.array(),
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `typeof`

```
  const router = useRouter();
  const form = useForm<z.infer<typeof FormSchema>>({
    resolver: zodResolver(FormSchema),
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## U

### `use`

```
'use client';

```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## V

### `value`

```
              <FormLabel>Create option</FormLabel>
              <Select onValueChange={field.onChange} defaultValue={field.value}>
                <F...
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `verified`

```
                  <SelectTrigger>
                    <SelectValue placeholder="Select a verified email to display" />
                  </SelectTrigg...
```

[↑ Back to docs](table-creating-form_tsx_docs.md)

### `void`

```
interface IProps {
  hide(): void;
}
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


## Z

### `zod`

```

import { zodResolver } from '@hookform/resolvers/zod';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](table-creating-form_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
