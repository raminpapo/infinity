# Keywords Index: button.tsx

**Source:** `gui/components/ui/button.tsx`
**Total Keywords:** 75

---


## A

### `accent`

```
        outline:
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary:
```

[↑ Back to docs](button_tsx_docs.md)

### `authority`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)


## B

### `Button`

```

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
```

[↑ Back to docs](button_tsx_docs.md)

### `ButtonHTMLAttributes`

```
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
```

[↑ Back to docs](button_tsx_docs.md)

### `ButtonProps`

```

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
```

[↑ Back to docs](button_tsx_docs.md)

### `background`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `boolean`

```
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}
```

[↑ Back to docs](button_tsx_docs.md)

### `border`

```
        outline:
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary:
```

[↑ Back to docs](button_tsx_docs.md)

### `button`

```

const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background ...
```

[↑ Back to docs](button_tsx_docs.md)

### `buttonVariants`

```

const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background ...
```

[↑ Back to docs](button_tsx_docs.md)


## C

### `Comp`

```
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
```

[↑ Back to docs](button_tsx_docs.md)

### `center`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `class`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)

### `colors`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `const`

```

const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background ...
```

[↑ Back to docs](button_tsx_docs.md)

### `cva`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)


## D

### `default`

```
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
```

[↑ Back to docs](button_tsx_docs.md)

### `destructive`

```
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-destructive-foreground ...
```

[↑ Back to docs](button_tsx_docs.md)

### `disabled`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## E

### `events`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `export`

```

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
```

[↑ Back to docs](button_tsx_docs.md)

### `extends`

```
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
```

[↑ Back to docs](button_tsx_docs.md)


## F

### `false`

```
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp ...
```

[↑ Back to docs](button_tsx_docs.md)

### `flex`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `focus`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `font`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `foreground`

```
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
```

[↑ Back to docs](button_tsx_docs.md)

### `from`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)


## G

### `gap`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `ghost`

```
          'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link:...
```

[↑ Back to docs](button_tsx_docs.md)


## H

### `HTMLButtonElement`

```
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
```

[↑ Back to docs](button_tsx_docs.md)

### `hover`

```
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
```

[↑ Back to docs](button_tsx_docs.md)


## I

### `icon`

```
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10'
      }
```

[↑ Back to docs](button_tsx_docs.md)

### `import`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)

### `inline`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `input`

```
        outline:
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary:
```

[↑ Back to docs](button_tsx_docs.md)

### `interface`

```

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
```

[↑ Back to docs](button_tsx_docs.md)

### `items`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## J

### `justify`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## L

### `lib`

```

import { cn } from '@/lib/utils';

```

[↑ Back to docs](button_tsx_docs.md)

### `link`

```
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline'
      },
```

[↑ Back to docs](button_tsx_docs.md)


## M

### `medium`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## N

### `none`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `nowrap`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## O

### `offset`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `opacity`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `outline`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## P

### `pointer`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `primary`

```
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
```

[↑ Back to docs](button_tsx_docs.md)

### `props`

```
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp ...
```

[↑ Back to docs](button_tsx_docs.md)


## R

### `React`

```
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';

```

[↑ Back to docs](button_tsx_docs.md)

### `radix`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)

### `react`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)

### `ref`

```
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp ...
```

[↑ Back to docs](button_tsx_docs.md)

### `return`

```
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
```

[↑ Back to docs](button_tsx_docs.md)

### `ring`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `rounded`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## S

### `Slot`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)

### `secondary`

```
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary:
          'bg-secondary text-secondary-...
```

[↑ Back to docs](button_tsx_docs.md)

### `shrink`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `size`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `slot`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
```

[↑ Back to docs](button_tsx_docs.md)


## T

### `text`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `transition`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)

### `type`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)

### `typeof`

```
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
```

[↑ Back to docs](button_tsx_docs.md)


## U

### `underline`

```
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline'
      },
```

[↑ Back to docs](button_tsx_docs.md)

### `utils`

```

import { cn } from '@/lib/utils';

```

[↑ Back to docs](button_tsx_docs.md)


## V

### `VariantProps`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)

### `variance`

```
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import * as React from 'react';
```

[↑ Back to docs](button_tsx_docs.md)

### `variant`

```
  {
    variants: {
      variant: {
```

[↑ Back to docs](button_tsx_docs.md)

### `variants`

```
  {
    variants: {
      variant: {
```

[↑ Back to docs](button_tsx_docs.md)

### `visible`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## W

### `whitespace`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


## _

### `_svg`

```
const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background t...
```

[↑ Back to docs](button_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
