# Keywords Index: tree.tsx

**Source:** `gui/app/(dashboard)/database/tree.tsx`
**Total Keywords:** 128

---


## A

### `AiOutlineLoading`

```
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
import { IoMdArrowDropright } from 'react-icons/io';
```

[↑ Back to docs](tree_tsx_docs.md)

### `ArrowIcon`

```

const ArrowIcon = ({
  isOpen,
```

[↑ Back to docs](tree_tsx_docs.md)

### `AsyncTree`

```

function AsyncTree() {
  const {
```

[↑ Back to docs](tree_tsx_docs.md)

### `accessible`

```
  INodeRendererProps
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
```

[↑ Back to docs](tree_tsx_docs.md)

### `actions`

```
import { useRef } from 'react';
import { dropDatabase } from '../actions';
import { DeleteDropdown } from '../database-card';
```

[↑ Back to docs](tree_tsx_docs.md)

### `ahooks`

```

import { useHover } from 'ahooks';
import cx from 'classnames';
```

[↑ Back to docs](tree_tsx_docs.md)

### `alert`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `aria`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `arrow`

```
}) => {
  const baseClass = 'arrow';
  const classes = cx(
```

[↑ Back to docs](tree_tsx_docs.md)

### `assertive`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `async`

```
} & TreeDataProps) => {
  const handleDelete = async () => {
    const ret = await dropDatabase({
```

[↑ Back to docs](tree_tsx_docs.md)

### `await`

```
  const handleDelete = async () => {
    const ret = await dropDatabase({
      database_name: element.name,
```

[↑ Back to docs](tree_tsx_docs.md)


## B

### `Button`

```
import { toast } from '@/components/hooks/use-toast';
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinne...
```

[↑ Back to docs](tree_tsx_docs.md)

### `baseClass`

```
}) => {
  const baseClass = 'arrow';
  const classes = cx(
```

[↑ Back to docs](tree_tsx_docs.md)

### `between`

```
  });
  nodeProps.className = nodeProps.className + 'flex justify-between pr-2';

```

[↑ Back to docs](tree_tsx_docs.md)

### `block`

```
    <DeleteDropdown deleteItem={handleDelete}>
      {/* <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon> */}
      {isHovering &...
```

[↑ Back to docs](tree_tsx_docs.md)

### `boolean`

```
}: {
  isOpen: boolean;
  className?: string;
```

[↑ Back to docs](tree_tsx_docs.md)

### `branchNode`

```

  const branchNode = (isExpanded: boolean, element: INode) => {
    return isExpanded &&
```

[↑ Back to docs](tree_tsx_docs.md)

### `button`

```
import { toast } from '@/components/hooks/use-toast';
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinne...
```

[↑ Back to docs](tree_tsx_docs.md)


## C

### `Create`

```
          <PlusIcon></PlusIcon>
          Create Database
        </Button>
```

[↑ Back to docs](tree_tsx_docs.md)

### `card`

```
import { dropDatabase } from '../actions';
import { DeleteDropdown } from '../database-card';
import {
```

[↑ Back to docs](tree_tsx_docs.md)

### `center`

```
    <div style={{ marginLeft: 40 * (level - 1) }} {...nodeProps} ref={ref}>
      <section className="flex items-center">
        {isBranch && branchN...
```

[↑ Back to docs](tree_tsx_docs.md)

### `children`

```
      !element.metadata?.isEmpty &&
      element.children?.length === 0 ? (
      <>
```

[↑ Back to docs](tree_tsx_docs.md)

### `classes`

```
  const baseClass = 'arrow';
  const classes = cx(
    baseClass,
```

[↑ Back to docs](tree_tsx_docs.md)

### `classnames`

```
import { useHover } from 'ahooks';
import cx from 'classnames';
import TreeView, {
```

[↑ Back to docs](tree_tsx_docs.md)

### `client`

```
'use client';

```

[↑ Back to docs](tree_tsx_docs.md)

### `closed`

```
    baseClass,
    { [`${baseClass}--closed`]: !isOpen },
    { [`${baseClass}--open`]: isOpen },
```

[↑ Back to docs](tree_tsx_docs.md)

### `common`

```
import { Spinner } from '@/components/ui/spinner';
import { DropOption } from '@/lib/constant/common';
import { MoreHorizontal } from 'lucide-react';
```

[↑ Back to docs](tree_tsx_docs.md)

### `components`

```

import { toast } from '@/components/hooks/use-toast';
import { Button } from '@/components/ui/button';
```

[↑ Back to docs](tree_tsx_docs.md)

### `const`

```
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `constant`

```
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `constants`

```
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `creating`

```
import { PlusIcon } from '@radix-ui/react-icons';
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';
```

[↑ Back to docs](tree_tsx_docs.md)

### `css`

```
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';

```

[↑ Back to docs](tree_tsx_docs.md)

### `cursor`

```
    <DeleteDropdown deleteItem={handleDelete}>
      {/* <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon> */}
      {isHovering &...
```

[↑ Back to docs](tree_tsx_docs.md)


## D

### `Database`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `DatabaseCreatingDialog`

```
import { PlusIcon } from '@radix-ui/react-icons';
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';
```

[↑ Back to docs](tree_tsx_docs.md)

### `DatabaseDropdownMenu`

```

const DatabaseDropdownMenu = ({
  isHovering,
```

[↑ Back to docs](tree_tsx_docs.md)

### `DatabaseIcon`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `DeleteDropdown`

```
import { dropDatabase } from '../actions';
import { DeleteDropdown } from '../database-card';
import {
```

[↑ Back to docs](tree_tsx_docs.md)

### `Drop`

```
import { AiOutlineLoading } from 'react-icons/ai';
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants...
```

[↑ Back to docs](tree_tsx_docs.md)

### `DropOption`

```
import { Spinner } from '@/components/ui/spinner';
import { DropOption } from '@/lib/constant/common';
import { MoreHorizontal } from 'lucide-react';
```

[↑ Back to docs](tree_tsx_docs.md)

### `data`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `database`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `database_name`

```
    const ret = await dropDatabase({
      database_name: element.name,
      drop_option: DropOption.IgnoreIfNotExists
```

[↑ Back to docs](tree_tsx_docs.md)

### `default`

```

export default AsyncTree;

```

[↑ Back to docs](tree_tsx_docs.md)

### `description`

```
        title: 'Drop Success',
        description: ''
      });
```

[↑ Back to docs](tree_tsx_docs.md)

### `dialog`

```
import { PlusIcon } from '@radix-ui/react-icons';
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';
```

[↑ Back to docs](tree_tsx_docs.md)

### `directory`

```
        data={data}
        aria-label="directory tree"
        onLoadData={wrappedOnLoadData}
```

[↑ Back to docs](tree_tsx_docs.md)

### `div`

```
  return (
    <div style={{ marginLeft: 40 * (level - 1) }} {...nodeProps} ref={ref}>
      <section className="flex items-center">
```

[↑ Back to docs](tree_tsx_docs.md)

### `drop_option`

```
      database_name: element.name,
      drop_option: DropOption.IgnoreIfNotExists
    });
```

[↑ Back to docs](tree_tsx_docs.md)


## E

### `EventCallback`

```
import TreeView, {
  EventCallback,
  INode,
```

[↑ Back to docs](tree_tsx_docs.md)

### `element`

```
  isHovering,
  element,
  fetchDatabases
```

[↑ Back to docs](tree_tsx_docs.md)

### `else`

```
    return <DatabaseIcon className="h-4 w-4"></DatabaseIcon>;
  } else if (level === 2) {
    return <TableIcon className="h-4 w-4" />;
```

[↑ Back to docs](tree_tsx_docs.md)

### `error_code`

```
    });
    if (ret.error_code === 0) {
      fetchDatabases?.();
```

[↑ Back to docs](tree_tsx_docs.md)

### `export`

```

export default AsyncTree;

```

[↑ Back to docs](tree_tsx_docs.md)


## F

### `flex`

```
  });
  nodeProps.className = nodeProps.className + 'flex justify-between pr-2';

```

[↑ Back to docs](tree_tsx_docs.md)

### `from`

```

import { useHover } from 'ahooks';
import cx from 'classnames';
```

[↑ Back to docs](tree_tsx_docs.md)

### `full`

```
      <DatabaseCreatingDialog fetchDatabases={fetchDatabases}>
        <Button className="flex w-full mb-2 gap-2">
          <PlusIcon></PlusIcon>
```

[↑ Back to docs](tree_tsx_docs.md)

### `function`

```

function AsyncTree() {
  const {
```

[↑ Back to docs](tree_tsx_docs.md)


## G

### `gap`

```
      <DatabaseCreatingDialog fetchDatabases={fetchDatabases}>
        <Button className="flex w-full mb-2 gap-2">
          <PlusIcon></PlusIcon>
```

[↑ Back to docs](tree_tsx_docs.md)


## H

### `handleDelete`

```
} & TreeDataProps) => {
  const handleDelete = async () => {
    const ret = await dropDatabase({
```

[↑ Back to docs](tree_tsx_docs.md)

### `handleNodeClick`

```

  const handleNodeClick: EventCallback = (e) => {
    handleSelect(e);
```

[↑ Back to docs](tree_tsx_docs.md)

### `hidden`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `hooks`

```

import { useHover } from 'ahooks';
import cx from 'classnames';
```

[↑ Back to docs](tree_tsx_docs.md)


## I

### `INode`

```
  EventCallback,
  INode,
  INodeRendererProps
```

[↑ Back to docs](tree_tsx_docs.md)

### `INodeRendererProps`

```
  INode,
  INodeRendererProps
} from 'react-accessible-treeview';
```

[↑ Back to docs](tree_tsx_docs.md)

### `IgnoreIfNotExists`

```
      database_name: element.name,
      drop_option: DropOption.IgnoreIfNotExists
    });
```

[↑ Back to docs](tree_tsx_docs.md)

### `IoMdArrowDropright`

```
import { AiOutlineLoading } from 'react-icons/ai';
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants...
```

[↑ Back to docs](tree_tsx_docs.md)

### `icon`

```
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
import { IoMdArrowDropright } from 'react-icons/io';
```

[↑ Back to docs](tree_tsx_docs.md)

### `icons`

```
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
import { IoMdArrowDropright } from 'react-icons/io';
```

[↑ Back to docs](tree_tsx_docs.md)

### `import`

```

import { useHover } from 'ahooks';
import cx from 'classnames';
```

[↑ Back to docs](tree_tsx_docs.md)

### `inline`

```
    <DeleteDropdown deleteItem={handleDelete}>
      {/* <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon> */}
      {isHovering &...
```

[↑ Back to docs](tree_tsx_docs.md)

### `isHovering`

```
const DatabaseDropdownMenu = ({
  isHovering,
  element,
```

[↑ Back to docs](tree_tsx_docs.md)

### `items`

```
    <div style={{ marginLeft: 40 * (level - 1) }} {...nodeProps} ref={ref}>
      <section className="flex items-center">
        {isBranch && branchN...
```

[↑ Back to docs](tree_tsx_docs.md)


## J

### `justify`

```
  });
  nodeProps.className = nodeProps.className + 'flex justify-between pr-2';

```

[↑ Back to docs](tree_tsx_docs.md)


## L

### `Leaf`

```
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `LeafIconMap`

```
import { IoMdArrowDropright } from 'react-icons/io';
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
```

[↑ Back to docs](tree_tsx_docs.md)

### `label`

```
        data={data}
        aria-label="directory tree"
        onLoadData={wrappedOnLoadData}
```

[↑ Back to docs](tree_tsx_docs.md)

### `length`

```
      !element.metadata?.isEmpty &&
      element.children?.length === 0 ? (
      <>
```

[↑ Back to docs](tree_tsx_docs.md)

### `level`

```

const renderIcon = (level: number, name: string) => {
  if (level === 1) {
```

[↑ Back to docs](tree_tsx_docs.md)

### `lib`

```
import { Spinner } from '@/components/ui/spinner';
import { DropOption } from '@/lib/constant/common';
import { MoreHorizontal } from 'lucide-react';
```

[↑ Back to docs](tree_tsx_docs.md)

### `live`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `loading`

```
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
        </span>
```

[↑ Back to docs](tree_tsx_docs.md)

### `lucide`

```
import { DropOption } from '@/lib/constant/common';
import { MoreHorizontal } from 'lucide-react';
import { useRef } from 'react';
```

[↑ Back to docs](tree_tsx_docs.md)


## M

### `MoreHorizontal`

```
import { DropOption } from '@/lib/constant/common';
import { MoreHorizontal } from 'lucide-react';
import { useRef } from 'react';
```

[↑ Back to docs](tree_tsx_docs.md)

### `MoreIcon`

```
    <DeleteDropdown deleteItem={handleDelete}>
      {/* <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon> */}
      {isHovering &...
```

[↑ Back to docs](tree_tsx_docs.md)

### `metadata`

```
    return isExpanded &&
      !element.metadata?.isEmpty &&
      element.children?.length === 0 ? (
```

[↑ Back to docs](tree_tsx_docs.md)


## N

### `name`

```
import { useHover } from 'ahooks';
import cx from 'classnames';
import TreeView, {
```

[↑ Back to docs](tree_tsx_docs.md)

### `nodeProps`

```
  };
  const nodeProps = getNodeProps({
    onClick: handleNodeClick
```

[↑ Back to docs](tree_tsx_docs.md)

### `null`

```
  const { handleClickTreeName } = useHandleClickTreeName();
  const ref = useRef(null);
  const isHovering = useHover(ref);
```

[↑ Back to docs](tree_tsx_docs.md)

### `number`

```

const renderIcon = (level: number, name: string) => {
  if (level === 1) {
```

[↑ Back to docs](tree_tsx_docs.md)


## O

### `open`

```
    { [`${baseClass}--closed`]: !isOpen },
    { [`${baseClass}--open`]: isOpen },
    className
```

[↑ Back to docs](tree_tsx_docs.md)


## P

### `PlusIcon`

```

import { PlusIcon } from '@radix-ui/react-icons';
import { DatabaseCreatingDialog } from '../database-creating-dialog';
```

[↑ Back to docs](tree_tsx_docs.md)

### `parent`

```
        name: element.name,
        parent: element.parent,
        data
```

[↑ Back to docs](tree_tsx_docs.md)

### `pointer`

```
    <DeleteDropdown deleteItem={handleDelete}>
      {/* <MoreIcon className="h-5 w-5 inline-block cursor-pointer"></MoreIcon> */}
      {isHovering &...
```

[↑ Back to docs](tree_tsx_docs.md)

### `polite`

```
        role="alert"
        aria-live="polite"
      ></div>
```

[↑ Back to docs](tree_tsx_docs.md)

### `props`

```
        onLoadData={wrappedOnLoadData}
        nodeRenderer={(props) => {
          return (
```

[↑ Back to docs](tree_tsx_docs.md)

### `public`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)


## R

### `radix`

```

import { PlusIcon } from '@radix-ui/react-icons';
import { DatabaseCreatingDialog } from '../database-creating-dialog';
```

[↑ Back to docs](tree_tsx_docs.md)

### `react`

```
  INodeRendererProps
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
```

[↑ Back to docs](tree_tsx_docs.md)

### `ref`

```
  const { handleClickTreeName } = useHandleClickTreeName();
  const ref = useRef(null);
  const isHovering = useHover(ref);
```

[↑ Back to docs](tree_tsx_docs.md)

### `renderIcon`

```

const renderIcon = (level: number, name: string) => {
  if (level === 1) {
```

[↑ Back to docs](tree_tsx_docs.md)

### `ret`

```
  if (level === 1) {
    return <DatabaseIcon className="h-4 w-4"></DatabaseIcon>;
  } else if (level === 2) {
```

[↑ Back to docs](tree_tsx_docs.md)

### `return`

```
  if (level === 1) {
    return <DatabaseIcon className="h-4 w-4"></DatabaseIcon>;
  } else if (level === 2) {
```

[↑ Back to docs](tree_tsx_docs.md)

### `role`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)


## S

### `Spinner`

```
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinner';
import { DropOption } from '@/lib/constant/common'...
```

[↑ Back to docs](tree_tsx_docs.md)

### `Success`

```
      toast({
        title: 'Drop Success',
        description: ''
```

[↑ Back to docs](tree_tsx_docs.md)

### `section`

```
    <div style={{ marginLeft: 40 * (level - 1) }} {...nodeProps} ref={ref}>
      <section className="flex items-center">
        {isBranch && branchN...
```

[↑ Back to docs](tree_tsx_docs.md)

### `span`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)

### `spinner`

```
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinner';
import { DropOption } from '@/lib/constant/common'...
```

[↑ Back to docs](tree_tsx_docs.md)

### `string`

```

const renderIcon = (level: number, name: string) => {
  if (level === 1) {
```

[↑ Back to docs](tree_tsx_docs.md)

### `style`

```
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';

```

[↑ Back to docs](tree_tsx_docs.md)

### `styles`

```
import { DatabaseCreatingDialog } from '../database-creating-dialog';
import './styles.css';

```

[↑ Back to docs](tree_tsx_docs.md)

### `svg`

```
import { Leaf, LeafIconMap } from './constants';
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';
```

[↑ Back to docs](tree_tsx_docs.md)


## T

### `TableIcon`

```
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';

```

[↑ Back to docs](tree_tsx_docs.md)

### `TreeDataProps`

```
import {
  TreeDataProps,
  useBuildTreeData,
```

[↑ Back to docs](tree_tsx_docs.md)

### `TreeNode`

```

const TreeNode = ({
  handleSelect,
```

[↑ Back to docs](tree_tsx_docs.md)

### `TreeView`

```
import cx from 'classnames';
import TreeView, {
  EventCallback,
```

[↑ Back to docs](tree_tsx_docs.md)

### `table`

```
import DatabaseIcon from '/public/database.svg';
import TableIcon from '/public/table.svg';

```

[↑ Back to docs](tree_tsx_docs.md)

### `text`

```
          {renderIcon(level, element.name)}
          <span className="name text-lg">{element.name}</span>
        </div>
```

[↑ Back to docs](tree_tsx_docs.md)

### `title`

```
      toast({
        title: 'Drop Success',
        description: ''
```

[↑ Back to docs](tree_tsx_docs.md)

### `toast`

```

import { toast } from '@/components/hooks/use-toast';
import { Button } from '@/components/ui/button';
```

[↑ Back to docs](tree_tsx_docs.md)

### `tree`

```
  INodeRendererProps
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
```

[↑ Back to docs](tree_tsx_docs.md)

### `treeview`

```
  INodeRendererProps
} from 'react-accessible-treeview';
import { AiOutlineLoading } from 'react-icons/ai';
```

[↑ Back to docs](tree_tsx_docs.md)

### `true`

```
        </span>
        <AiOutlineLoading aria-hidden={true} className="loading-icon" />
      </>
```

[↑ Back to docs](tree_tsx_docs.md)


## U

### `use`

```
'use client';

```

[↑ Back to docs](tree_tsx_docs.md)


## V

### `visually`

```
      <>
        <span role="alert" aria-live="assertive" className="visually-hidden">
          loading {element.name}
```

[↑ Back to docs](tree_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
