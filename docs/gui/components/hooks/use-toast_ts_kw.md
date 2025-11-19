# Keywords Index: use-toast.ts

**Source:** `gui/components/hooks/use-toast.ts`
**Total Keywords:** 97

---


## A

### `ADD_TOAST`

```
const actionTypes = {
  ADD_TOAST: 'ADD_TOAST',
  UPDATE_TOAST: 'UPDATE_TOAST',
```

[↑ Back to docs](use-toast_ts_docs.md)

### `Action`

```

import type { ToastActionElement, ToastProps } from '../ui/toast';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `ActionType`

```

type ActionType = typeof actionTypes;

```

[↑ Back to docs](use-toast_ts_docs.md)

### `Array`

```

const listeners: Array<(state: State) => void> = [];

```

[↑ Back to docs](use-toast_ts_docs.md)

### `action`

```
  description?: React.ReactNode;
  action?: ToastActionElement;
};
```

[↑ Back to docs](use-toast_ts_docs.md)

### `actionTypes`

```
// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
  ADD_TOAST: 'ADD_TOAST',
```

[↑ Back to docs](use-toast_ts_docs.md)

### `addToRemoveQueue`

```

const addToRemoveQueue = (toastId: string) => {
  if (toastTimeouts.has(toastId)) {
```

[↑ Back to docs](use-toast_ts_docs.md)


## B

### `but`

```
      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
```

[↑ Back to docs](use-toast_ts_docs.md)


## C

### `case`

```
  switch (action.type) {
    case 'ADD_TOAST':
      return {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `const`

```

const TOAST_LIMIT = 1;
const TOAST_REMOVE_DELAY = 1000000;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `could`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)

### `count`

```

let count = 0;

```

[↑ Back to docs](use-toast_ts_docs.md)


## D

### `DISMISS_TOAST`

```
  UPDATE_TOAST: 'UPDATE_TOAST',
  DISMISS_TOAST: 'DISMISS_TOAST',
  REMOVE_TOAST: 'REMOVE_TOAST'
```

[↑ Back to docs](use-toast_ts_docs.md)

### `delete`

```
  const timeout = setTimeout(() => {
    toastTimeouts.delete(toastId);
    dispatch({
```

[↑ Back to docs](use-toast_ts_docs.md)

### `description`

```
  title?: React.ReactNode;
  description?: React.ReactNode;
  action?: ToastActionElement;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `disable`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `dismiss`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)

### `dispatch`

```
    toastTimeouts.delete(toastId);
    dispatch({
      type: 'REMOVE_TOAST',
```

[↑ Back to docs](use-toast_ts_docs.md)


## E

### `effects`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)

### `else`

```
        addToRemoveQueue(toastId);
      } else {
        state.toasts.forEach((toast) => {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `eslint`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `export`

```

export const reducer = (state: State, action: Action): State => {
  switch (action.type) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `extracted`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)


## F

### `false`

```
                ...t,
                open: false
              }
```

[↑ Back to docs](use-toast_ts_docs.md)

### `filter`

```
        ...state,
        toasts: state.toasts.filter((t) => t.id !== action.toastId)
      };
```

[↑ Back to docs](use-toast_ts_docs.md)

### `for`

```
      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `from`

```
// Inspired by react-hot-toast library
import * as React from 'react';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `function`

```

function genId() {
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
```

[↑ Back to docs](use-toast_ts_docs.md)


## G

### `genId`

```

function genId() {
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
```

[↑ Back to docs](use-toast_ts_docs.md)


## H

### `has`

```
const addToRemoveQueue = (toastId: string) => {
  if (toastTimeouts.has(toastId)) {
    return;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `here`

```
      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `hot`

```

// Inspired by react-hot-toast library
import * as React from 'react';
```

[↑ Back to docs](use-toast_ts_docs.md)


## I

### `Inspired`

```

// Inspired by react-hot-toast library
import * as React from 'react';
```

[↑ Back to docs](use-toast_ts_docs.md)

### `id`

```
type ToasterToast = ToastProps & {
  id: string;
  title?: React.ReactNode;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `import`

```
// Inspired by react-hot-toast library
import * as React from 'react';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `index`

```
    return () => {
      const index = listeners.indexOf(setState);
      if (index > -1) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `interface`

```

interface State {
  toasts: ToasterToast[];
```

[↑ Back to docs](use-toast_ts_docs.md)

### `into`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)


## K

### `keep`

```
      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
```

[↑ Back to docs](use-toast_ts_docs.md)


## L

### `let`

```

let count = 0;

```

[↑ Back to docs](use-toast_ts_docs.md)

### `library`

```

// Inspired by react-hot-toast library
import * as React from 'react';
```

[↑ Back to docs](use-toast_ts_docs.md)

### `line`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `listener`

```

const listeners: Array<(state: State) => void> = [];

```

[↑ Back to docs](use-toast_ts_docs.md)

### `listeners`

```

const listeners: Array<(state: State) => void> = [];

```

[↑ Back to docs](use-toast_ts_docs.md)


## M

### `MAX_SAFE_INTEGER`

```
function genId() {
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
  return count.toString();
```

[↑ Back to docs](use-toast_ts_docs.md)

### `Map`

```

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

```

[↑ Back to docs](use-toast_ts_docs.md)

### `map`

```
        ...state,
        toasts: state.toasts.map((t) =>
          t.id === action.toast.id ? { ...t, ...action.toast } : t
```

[↑ Back to docs](use-toast_ts_docs.md)

### `memoryState`

```

let memoryState: State = { toasts: [] };

```

[↑ Back to docs](use-toast_ts_docs.md)


## N

### `Number`

```
function genId() {
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
  return count.toString();
```

[↑ Back to docs](use-toast_ts_docs.md)

### `new`

```

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

```

[↑ Back to docs](use-toast_ts_docs.md)

### `next`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)


## O

### `Omit`

```

type Toast = Omit<ToasterToast, 'id'>;

```

[↑ Back to docs](use-toast_ts_docs.md)

### `open`

```
                ...t,
                open: false
              }
```

[↑ Back to docs](use-toast_ts_docs.md)


## P

### `Partial`

```
      type: ActionType['UPDATE_TOAST'];
      toast: Partial<ToasterToast>;
    }
```

[↑ Back to docs](use-toast_ts_docs.md)

### `props`

```

function toast({ ...props }: Toast) {
  const id = genId();
```

[↑ Back to docs](use-toast_ts_docs.md)

### `push`

```
  React.useEffect(() => {
    listeners.push(setState);
    return () => {
```

[↑ Back to docs](use-toast_ts_docs.md)


## R

### `REMOVE_TOAST`

```
  DISMISS_TOAST: 'DISMISS_TOAST',
  REMOVE_TOAST: 'REMOVE_TOAST'
} as const;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `React`

```
// Inspired by react-hot-toast library
import * as React from 'react';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `ReactNode`

```
  id: string;
  title?: React.ReactNode;
  description?: React.ReactNode;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `ReturnType`

```

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

```

[↑ Back to docs](use-toast_ts_docs.md)

### `react`

```

// Inspired by react-hot-toast library
import * as React from 'react';
```

[↑ Back to docs](use-toast_ts_docs.md)

### `reducer`

```

export const reducer = (state: State, action: Action): State => {
  switch (action.type) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `return`

```
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
  return count.toString();
}
```

[↑ Back to docs](use-toast_ts_docs.md)


## S

### `Side`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)

### `State`

```

interface State {
  toasts: ToasterToast[];
```

[↑ Back to docs](use-toast_ts_docs.md)

### `set`

```

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

```

[↑ Back to docs](use-toast_ts_docs.md)

### `simplicity`

```
      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `slice`

```
        ...state,
        toasts: [action.toast, ...state.toasts].slice(0, TOAST_LIMIT)
      };
```

[↑ Back to docs](use-toast_ts_docs.md)

### `splice`

```
      if (index > -1) {
        listeners.splice(index, 1);
      }
```

[↑ Back to docs](use-toast_ts_docs.md)

### `state`

```

export const reducer = (state: State, action: Action): State => {
  switch (action.type) {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `string`

```
type ToasterToast = ToastProps & {
  id: string;
  title?: React.ReactNode;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `switch`

```
export const reducer = (state: State, action: Action): State => {
  switch (action.type) {
    case 'ADD_TOAST':
```

[↑ Back to docs](use-toast_ts_docs.md)


## T

### `TOAST_LIMIT`

```

const TOAST_LIMIT = 1;
const TOAST_REMOVE_DELAY = 1000000;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `TOAST_REMOVE_DELAY`

```
const TOAST_LIMIT = 1;
const TOAST_REMOVE_DELAY = 1000000;

```

[↑ Back to docs](use-toast_ts_docs.md)

### `This`

```

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
```

[↑ Back to docs](use-toast_ts_docs.md)

### `Toast`

```

import type { ToastActionElement, ToastProps } from '../ui/toast';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `ToastActionElement`

```

import type { ToastActionElement, ToastProps } from '../ui/toast';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `ToastProps`

```

import type { ToastActionElement, ToastProps } from '../ui/toast';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `ToasterToast`

```

type ToasterToast = ToastProps & {
  id: string;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `timeout`

```

  const timeout = setTimeout(() => {
    toastTimeouts.delete(toastId);
```

[↑ Back to docs](use-toast_ts_docs.md)

### `title`

```
  id: string;
  title?: React.ReactNode;
  description?: React.ReactNode;
```

[↑ Back to docs](use-toast_ts_docs.md)

### `toast`

```

// Inspired by react-hot-toast library
import * as React from 'react';
```

[↑ Back to docs](use-toast_ts_docs.md)

### `toastTimeouts`

```

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

```

[↑ Back to docs](use-toast_ts_docs.md)

### `toasts`

```
interface State {
  toasts: ToasterToast[];
}
```

[↑ Back to docs](use-toast_ts_docs.md)

### `true`

```
      id,
      open: true,
      onOpenChange: (open) => {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `type`

```

import type { ToastActionElement, ToastProps } from '../ui/toast';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `typeof`

```

type ActionType = typeof actionTypes;

```

[↑ Back to docs](use-toast_ts_docs.md)

### `typescript`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)


## U

### `UPDATE_TOAST`

```
  ADD_TOAST: 'ADD_TOAST',
  UPDATE_TOAST: 'UPDATE_TOAST',
  DISMISS_TOAST: 'DISMISS_TOAST',
```

[↑ Back to docs](use-toast_ts_docs.md)

### `undefined`

```
        toasts: state.toasts.map((t) =>
          t.id === toastId || toastId === undefined
            ? {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `unused`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `update`

```

  const update = (props: ToasterToast) =>
    dispatch({
```

[↑ Back to docs](use-toast_ts_docs.md)

### `use`

```
'use client';

```

[↑ Back to docs](use-toast_ts_docs.md)

### `useToast`

```

function useToast() {
  const [state, setState] = React.useState<State>(memoryState);
```

[↑ Back to docs](use-toast_ts_docs.md)


## V

### `vars`

```

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
```

[↑ Back to docs](use-toast_ts_docs.md)

### `void`

```

const listeners: Array<(state: State) => void> = [];

```

[↑ Back to docs](use-toast_ts_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
