# Keywords Index: sheet.tsx

**Source:** `gui/components/ui/sheet.tsx`
**Total Keywords:** 105

---


## A

### `absolute`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `animate`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `authority`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)


## B

### `background`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `black`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `border`

```
      side: {
        top: "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top",
        bottom:
```

[↑ Back to docs](sheet_tsx_docs.md)

### `bottom`

```
        top: "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top",
        bottom:
          "inset-x-0...
```

[↑ Back to docs](sheet_tsx_docs.md)


## C

### `Close`

```

const SheetClose = SheetPrimitive.Close

```

[↑ Back to docs](sheet_tsx_docs.md)

### `ComponentPropsWithoutRef`

```
  React.ElementRef<typeof SheetPrimitive.Overlay>,
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overlay>
>(({ className, ...props }, ref) =>...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `Content`

```

interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `center`

```
    className={cn(
      "flex flex-col space-y-2 text-center sm:text-left",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `children`

```
  SheetContentProps
>(({ side = "right", className, children, ...props }, ref) => (
  <SheetPortal>
```

[↑ Back to docs](sheet_tsx_docs.md)

### `class`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `client`

```
"use client"

```

[↑ Back to docs](sheet_tsx_docs.md)

### `closed`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `col`

```
    className={cn(
      "flex flex-col space-y-2 text-center sm:text-left",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `const`

```

const Sheet = SheetPrimitive.Root

```

[↑ Back to docs](sheet_tsx_docs.md)

### `cva`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)


## D

### `Description`

```

const SheetDescription = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Description>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `data`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `dialog`

```
import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authori...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `disabled`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `div`

```
}: React.HTMLAttributes<HTMLDivElement>) => (
  <div
    className={cn(
```

[↑ Back to docs](sheet_tsx_docs.md)

### `duration`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)


## E

### `ElementRef`

```
const SheetOverlay = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Overlay>,
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overl...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `ease`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `end`

```
interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
    VariantProps<typeof sheetVariants> {}
```

[↑ Back to docs](sheet_tsx_docs.md)

### `events`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `export`

```

export {
  Sheet,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `extends`

```
interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
    VariantProps<typeof sheetVariants> {}
```

[↑ Back to docs](sheet_tsx_docs.md)


## F

### `fade`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `fixed`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `flex`

```
    className={cn(
      "flex flex-col space-y-2 text-center sm:text-left",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `focus`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `font`

```
    ref={ref}
    className={cn("text-lg font-semibold text-foreground", className)}
    {...props}
```

[↑ Back to docs](sheet_tsx_docs.md)

### `foreground`

```
    ref={ref}
    className={cn("text-lg font-semibold text-foreground", className)}
    {...props}
```

[↑ Back to docs](sheet_tsx_docs.md)

### `from`

```

import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
```

[↑ Back to docs](sheet_tsx_docs.md)

### `full`

```
          "inset-x-0 bottom-0 border-t data-[state=closed]:slide-out-to-bottom data-[state=open]:slide-in-from-bottom",
        left: "inset-y-0 left-...
```

[↑ Back to docs](sheet_tsx_docs.md)


## G

### `gap`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)


## H

### `HTMLAttributes`

```
  ...props
}: React.HTMLAttributes<HTMLDivElement>) => (
  <div
```

[↑ Back to docs](sheet_tsx_docs.md)

### `HTMLDivElement`

```
  ...props
}: React.HTMLAttributes<HTMLDivElement>) => (
  <div
```

[↑ Back to docs](sheet_tsx_docs.md)

### `hover`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)


## I

### `import`

```

import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
```

[↑ Back to docs](sheet_tsx_docs.md)

### `inset`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `interface`

```

interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
```

[↑ Back to docs](sheet_tsx_docs.md)


## J

### `justify`

```
    className={cn(
      "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)


## L

### `left`

```
          "inset-x-0 bottom-0 border-t data-[state=closed]:slide-out-to-bottom data-[state=open]:slide-in-from-bottom",
        left: "inset-y-0 left-...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `lib`

```

import { cn } from "@/lib/utils"

```

[↑ Back to docs](sheet_tsx_docs.md)

### `lucide`

```
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-react"

```

[↑ Back to docs](sheet_tsx_docs.md)


## M

### `max`

```
          "inset-x-0 bottom-0 border-t data-[state=closed]:slide-out-to-bottom data-[state=open]:slide-in-from-bottom",
        left: "inset-y-0 left-...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `muted`

```
    ref={ref}
    className={cn("text-sm text-muted-foreground", className)}
    {...props}
```

[↑ Back to docs](sheet_tsx_docs.md)


## N

### `none`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)


## O

### `Overlay`

```

const SheetOverlay = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Overlay>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `offset`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `only`

```
        <X className="h-4 w-4" />
        <span className="sr-only">Close</span>
      </SheetPrimitive.Close>
```

[↑ Back to docs](sheet_tsx_docs.md)

### `opacity`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `open`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `out`

```
  React.ElementRef<typeof SheetPrimitive.Overlay>,
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overlay>
>(({ className, ...props }, ref) =>...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `outline`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)


## P

### `Portal`

```

const SheetPortal = SheetPrimitive.Portal

```

[↑ Back to docs](sheet_tsx_docs.md)

### `pointer`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `props`

```
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overlay>
>(({ className, ...props }, ref) => (
  <SheetPrimitive.Overlay
```

[↑ Back to docs](sheet_tsx_docs.md)


## R

### `React`

```

import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
```

[↑ Back to docs](sheet_tsx_docs.md)

### `Root`

```

const Sheet = SheetPrimitive.Root

```

[↑ Back to docs](sheet_tsx_docs.md)

### `radix`

```
import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authori...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `react`

```

import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
```

[↑ Back to docs](sheet_tsx_docs.md)

### `ref`

```
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overlay>
>(({ className, ...props }, ref) => (
  <SheetPrimitive.Overlay
```

[↑ Back to docs](sheet_tsx_docs.md)

### `reverse`

```
    className={cn(
      "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `right`

```
        left: "inset-y-0 left-0 h-full w-3/4 border-r data-[state=closed]:slide-out-to-left data-[state=open]:slide-in-from-left sm:max-w-sm",
       ...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `ring`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `rounded`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `row`

```
    className={cn(
      "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)


## S

### `Sheet`

```
import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authori...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetClose`

```

const SheetClose = SheetPrimitive.Close

```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetContent`

```

interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetContentProps`

```

interface SheetContentProps
  extends React.ComponentPropsWithoutRef<typeof SheetPrimitive.Content>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetDescription`

```

const SheetDescription = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Description>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetFooter`

```

const SheetFooter = ({
  className,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetHeader`

```

const SheetHeader = ({
  className,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetOverlay`

```

const SheetOverlay = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Overlay>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetPortal`

```

const SheetPortal = SheetPrimitive.Portal

```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetPrimitive`

```
import * as React from "react"
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authori...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetTitle`

```

const SheetTitle = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Title>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `SheetTrigger`

```

const SheetTrigger = SheetPrimitive.Trigger

```

[↑ Back to docs](sheet_tsx_docs.md)

### `secondary`

```
      {children}
      <SheetPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:o...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `semibold`

```
    ref={ref}
    className={cn("text-lg font-semibold text-foreground", className)}
    {...props}
```

[↑ Back to docs](sheet_tsx_docs.md)

### `shadow`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `sheetVariants`

```

const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:an...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `side`

```
    variants: {
      side: {
        top: "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top",
```

[↑ Back to docs](sheet_tsx_docs.md)

### `slide`

```
      side: {
        top: "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top",
        bottom:
```

[↑ Back to docs](sheet_tsx_docs.md)

### `space`

```
    className={cn(
      "flex flex-col space-y-2 text-center sm:text-left",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `span`

```
        <X className="h-4 w-4" />
        <span className="sr-only">Close</span>
      </SheetPrimitive.Close>
```

[↑ Back to docs](sheet_tsx_docs.md)

### `state`

```
    className={cn(
      "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 ...
```

[↑ Back to docs](sheet_tsx_docs.md)


## T

### `Title`

```

const SheetTitle = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Title>,
```

[↑ Back to docs](sheet_tsx_docs.md)

### `Trigger`

```

const SheetTrigger = SheetPrimitive.Trigger

```

[↑ Back to docs](sheet_tsx_docs.md)

### `text`

```
    className={cn(
      "flex flex-col space-y-2 text-center sm:text-left",
      className
```

[↑ Back to docs](sheet_tsx_docs.md)

### `top`

```
      side: {
        top: "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top",
        bottom:
```

[↑ Back to docs](sheet_tsx_docs.md)

### `transition`

```
const sheetVariants = cva(
  "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=open]:animate-in data-[state=closed]:ani...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `type`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `typeof`

```
const SheetOverlay = React.forwardRef<
  React.ElementRef<typeof SheetPrimitive.Overlay>,
  React.ComponentPropsWithoutRef<typeof SheetPrimitive.Overl...
```

[↑ Back to docs](sheet_tsx_docs.md)


## U

### `use`

```
"use client"

```

[↑ Back to docs](sheet_tsx_docs.md)

### `utils`

```

import { cn } from "@/lib/utils"

```

[↑ Back to docs](sheet_tsx_docs.md)


## V

### `VariantProps`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `variance`

```
import * as SheetPrimitive from "@radix-ui/react-dialog"
import { cva, type VariantProps } from "class-variance-authority"
import { X } from "lucide-r...
```

[↑ Back to docs](sheet_tsx_docs.md)

### `variants`

```
  {
    variants: {
      side: {
```

[↑ Back to docs](sheet_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
