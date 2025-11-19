# Keywords Index: form.tsx

**Source:** `gui/components/ui/form.tsx`
**Total Keywords:** 83

---


## A

### `aria`

```
      id={formItemId}
      aria-describedby={
        !error
```

[↑ Back to docs](form_tsx_docs.md)


## B

### `body`

```
  const { error, formMessageId } = useFormField()
  const body = error ? String(error?.message) : children

```

[↑ Back to docs](form_tsx_docs.md)


## C

### `ComponentPropsWithoutRef`

```
  React.ElementRef<typeof LabelPrimitive.Root>,
  React.ComponentPropsWithoutRef<typeof LabelPrimitive.Root>
>(({ className, ...props }, ref) => {
```

[↑ Back to docs](form_tsx_docs.md)

### `Controller`

```
import {
  Controller,
  ControllerProps,
```

[↑ Back to docs](form_tsx_docs.md)

### `ControllerProps`

```
  Controller,
  ControllerProps,
  FieldPath,
```

[↑ Back to docs](form_tsx_docs.md)

### `children`

```
  React.HTMLAttributes<HTMLParagraphElement>
>(({ className, children, ...props }, ref) => {
  const { error, formMessageId } = useFormField()
```

[↑ Back to docs](form_tsx_docs.md)

### `client`

```
"use client"

```

[↑ Back to docs](form_tsx_docs.md)

### `components`

```
import { cn } from "@/lib/utils"
import { Label } from "@/components/ui/label"

```

[↑ Back to docs](form_tsx_docs.md)

### `const`

```

const Form = FormProvider

```

[↑ Back to docs](form_tsx_docs.md)


## D

### `describedby`

```
      id={formItemId}
      aria-describedby={
        !error
```

[↑ Back to docs](form_tsx_docs.md)

### `description`

```
    formItemId: `${id}-form-item`,
    formDescriptionId: `${id}-form-item-description`,
    formMessageId: `${id}-form-item-message`,
```

[↑ Back to docs](form_tsx_docs.md)

### `destructive`

```
      ref={ref}
      className={cn(error && "text-destructive", className)}
      htmlFor={formItemId}
```

[↑ Back to docs](form_tsx_docs.md)

### `div`

```
    <FormItemContext.Provider value={{ id }}>
      <div ref={ref} className={cn("space-y-2", className)} {...props} />
    </FormItemContext.Provider...
```

[↑ Back to docs](form_tsx_docs.md)


## E

### `ElementRef`

```
const FormLabel = React.forwardRef<
  React.ElementRef<typeof LabelPrimitive.Root>,
  React.ComponentPropsWithoutRef<typeof LabelPrimitive.Root>
```

[↑ Back to docs](form_tsx_docs.md)

### `Error`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)

### `error`

```
>(({ className, ...props }, ref) => {
  const { error, formItemId } = useFormField()

```

[↑ Back to docs](form_tsx_docs.md)

### `export`

```

export {
  useFormField,
```

[↑ Back to docs](form_tsx_docs.md)

### `extends`

```
type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
  TName extends FieldPath<TFieldValues> = FieldPath<TFieldValues>
```

[↑ Back to docs](form_tsx_docs.md)


## F

### `FieldPath`

```
  ControllerProps,
  FieldPath,
  FieldValues,
```

[↑ Back to docs](form_tsx_docs.md)

### `FieldValues`

```
  FieldPath,
  FieldValues,
  FormProvider,
```

[↑ Back to docs](form_tsx_docs.md)

### `Form`

```
  FieldValues,
  FormProvider,
  useFormContext,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormControl`

```

const FormControl = React.forwardRef<
  React.ElementRef<typeof Slot>,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormDescription`

```

const FormDescription = React.forwardRef<
  HTMLParagraphElement,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormField`

```

type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormFieldContext`

```

type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormFieldContextValue`

```

type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormItem`

```
  const fieldContext = React.useContext(FormFieldContext)
  const itemContext = React.useContext(FormItemContext)
  const { getFieldState, formState }...
```

[↑ Back to docs](form_tsx_docs.md)

### `FormItemContext`

```
  const fieldContext = React.useContext(FormFieldContext)
  const itemContext = React.useContext(FormItemContext)
  const { getFieldState, formState }...
```

[↑ Back to docs](form_tsx_docs.md)

### `FormItemContextValue`

```

type FormItemContextValue = {
  id: string
```

[↑ Back to docs](form_tsx_docs.md)

### `FormLabel`

```

const FormLabel = React.forwardRef<
  React.ElementRef<typeof LabelPrimitive.Root>,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormMessage`

```

const FormMessage = React.forwardRef<
  HTMLParagraphElement,
```

[↑ Back to docs](form_tsx_docs.md)

### `FormProvider`

```
  FieldValues,
  FormProvider,
  useFormContext,
```

[↑ Back to docs](form_tsx_docs.md)

### `fieldContext`

```
const useFormField = () => {
  const fieldContext = React.useContext(FormFieldContext)
  const itemContext = React.useContext(FormItemContext)
```

[↑ Back to docs](form_tsx_docs.md)

### `fieldState`

```

  const fieldState = getFieldState(fieldContext.name, formState)

```

[↑ Back to docs](form_tsx_docs.md)

### `font`

```
      id={formMessageId}
      className={cn("text-sm font-medium text-destructive", className)}
      {...props}
```

[↑ Back to docs](form_tsx_docs.md)

### `foreground`

```
      id={formDescriptionId}
      className={cn("text-sm text-muted-foreground", className)}
      {...props}
```

[↑ Back to docs](form_tsx_docs.md)

### `form`

```
  useFormContext,
} from "react-hook-form"

```

[↑ Back to docs](form_tsx_docs.md)

### `from`

```

import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
```

[↑ Back to docs](form_tsx_docs.md)


## H

### `HTMLAttributes`

```
  HTMLDivElement,
  React.HTMLAttributes<HTMLDivElement>
>(({ className, ...props }, ref) => {
```

[↑ Back to docs](form_tsx_docs.md)

### `HTMLDivElement`

```
const FormItem = React.forwardRef<
  HTMLDivElement,
  React.HTMLAttributes<HTMLDivElement>
```

[↑ Back to docs](form_tsx_docs.md)

### `HTMLParagraphElement`

```
const FormDescription = React.forwardRef<
  HTMLParagraphElement,
  React.HTMLAttributes<HTMLParagraphElement>
```

[↑ Back to docs](form_tsx_docs.md)

### `hook`

```
  useFormContext,
} from "react-hook-form"

```

[↑ Back to docs](form_tsx_docs.md)


## I

### `id`

```
  FieldValues,
  FormProvider,
  useFormContext,
```

[↑ Back to docs](form_tsx_docs.md)

### `import`

```

import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
```

[↑ Back to docs](form_tsx_docs.md)

### `invalid`

```
      }
      aria-invalid={!!error}
      {...props}
```

[↑ Back to docs](form_tsx_docs.md)

### `item`

```
  const fieldContext = React.useContext(FormFieldContext)
  const itemContext = React.useContext(FormItemContext)
  const { getFieldState, formState }...
```

[↑ Back to docs](form_tsx_docs.md)

### `itemContext`

```
  const fieldContext = React.useContext(FormFieldContext)
  const itemContext = React.useContext(FormItemContext)
  const { getFieldState, formState }...
```

[↑ Back to docs](form_tsx_docs.md)


## L

### `Label`

```
import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
```

[↑ Back to docs](form_tsx_docs.md)

### `LabelPrimitive`

```
import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
```

[↑ Back to docs](form_tsx_docs.md)

### `label`

```
import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
```

[↑ Back to docs](form_tsx_docs.md)

### `lib`

```

import { cn } from "@/lib/utils"
import { Label } from "@/components/ui/label"
```

[↑ Back to docs](form_tsx_docs.md)


## M

### `medium`

```
      id={formMessageId}
      className={cn("text-sm font-medium text-destructive", className)}
      {...props}
```

[↑ Back to docs](form_tsx_docs.md)

### `message`

```
    formDescriptionId: `${id}-form-item-description`,
    formMessageId: `${id}-form-item-message`,
    ...fieldState,
```

[↑ Back to docs](form_tsx_docs.md)

### `muted`

```
      id={formDescriptionId}
      className={cn("text-sm text-muted-foreground", className)}
      {...props}
```

[↑ Back to docs](form_tsx_docs.md)


## N

### `name`

```
> = {
  name: TName
}
```

[↑ Back to docs](form_tsx_docs.md)

### `new`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)

### `null`

```
  if (!body) {
    return null
  }
```

[↑ Back to docs](form_tsx_docs.md)


## P

### `Provider`

```
  FieldValues,
  FormProvider,
  useFormContext,
```

[↑ Back to docs](form_tsx_docs.md)

### `props`

```
>({
  ...props
}: ControllerProps<TFieldValues, TName>) => {
```

[↑ Back to docs](form_tsx_docs.md)


## R

### `React`

```

import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
```

[↑ Back to docs](form_tsx_docs.md)

### `Root`

```
const FormLabel = React.forwardRef<
  React.ElementRef<typeof LabelPrimitive.Root>,
  React.ComponentPropsWithoutRef<typeof LabelPrimitive.Root>
```

[↑ Back to docs](form_tsx_docs.md)

### `radix`

```
import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
```

[↑ Back to docs](form_tsx_docs.md)

### `react`

```

import * as React from "react"
import * as LabelPrimitive from "@radix-ui/react-label"
```

[↑ Back to docs](form_tsx_docs.md)

### `ref`

```
  React.HTMLAttributes<HTMLDivElement>
>(({ className, ...props }, ref) => {
  const id = React.useId()
```

[↑ Back to docs](form_tsx_docs.md)

### `return`

```
}: ControllerProps<TFieldValues, TName>) => {
  return (
    <FormFieldContext.Provider value={{ name: props.name }}>
```

[↑ Back to docs](form_tsx_docs.md)


## S

### `Slot`

```
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
import {
```

[↑ Back to docs](form_tsx_docs.md)

### `String`

```
  const { error, formMessageId } = useFormField()
  const body = error ? String(error?.message) : children

```

[↑ Back to docs](form_tsx_docs.md)

### `should`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)

### `slot`

```
import * as LabelPrimitive from "@radix-ui/react-label"
import { Slot } from "@radix-ui/react-slot"
import {
```

[↑ Back to docs](form_tsx_docs.md)

### `space`

```
    <FormItemContext.Provider value={{ id }}>
      <div ref={ref} className={cn("space-y-2", className)} {...props} />
    </FormItemContext.Provider...
```

[↑ Back to docs](form_tsx_docs.md)

### `string`

```
type FormItemContextValue = {
  id: string
}
```

[↑ Back to docs](form_tsx_docs.md)


## T

### `TFieldValues`

```
type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
  TName extends FieldPath<TFieldValues> = FieldPath<TFieldValues>
```

[↑ Back to docs](form_tsx_docs.md)

### `TName`

```
  TFieldValues extends FieldValues = FieldValues,
  TName extends FieldPath<TFieldValues> = FieldPath<TFieldValues>
> = {
```

[↑ Back to docs](form_tsx_docs.md)

### `text`

```
  FormProvider,
  useFormContext,
} from "react-hook-form"
```

[↑ Back to docs](form_tsx_docs.md)

### `throw`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)

### `type`

```

type FormFieldContextValue<
  TFieldValues extends FieldValues = FieldValues,
```

[↑ Back to docs](form_tsx_docs.md)

### `typeof`

```
const FormLabel = React.forwardRef<
  React.ElementRef<typeof LabelPrimitive.Root>,
  React.ComponentPropsWithoutRef<typeof LabelPrimitive.Root>
```

[↑ Back to docs](form_tsx_docs.md)


## U

### `use`

```
"use client"

```

[↑ Back to docs](form_tsx_docs.md)

### `useFormField`

```

const useFormField = () => {
  const fieldContext = React.useContext(FormFieldContext)
```

[↑ Back to docs](form_tsx_docs.md)

### `used`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)

### `utils`

```

import { cn } from "@/lib/utils"
import { Label } from "@/components/ui/label"
```

[↑ Back to docs](form_tsx_docs.md)


## V

### `value`

```
  return (
    <FormFieldContext.Provider value={{ name: props.name }}>
      <Controller {...props} />
```

[↑ Back to docs](form_tsx_docs.md)


## W

### `within`

```
  if (!fieldContext) {
    throw new Error("useFormField should be used within <FormField>")
  }
```

[↑ Back to docs](form_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
