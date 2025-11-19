# Keywords Index: hooks.ts

**Source:** `gui/app/(dashboard)/database/hooks.ts`
**Total Keywords:** 97

---


## A

### `accessible`

```
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProps } from 'react-accessible-treeview';
import ...
```

[↑ Back to docs](hooks_ts_docs.md)

### `actions`

```
  showTableSegments
} from '../actions';
import { PureDatabaseRouteParams, TreeParentId } from './interface';
```

[↑ Back to docs](hooks_ts_docs.md)

### `alerts`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `appear`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `aria`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `async`

```

  const fetchDatabases = useCallback(async () => {
    try {
```

[↑ Back to docs](hooks_ts_docs.md)

### `await`

```
      setLoading(true);
      const ret = await listDatabase();
      if (ret.databases?.length > 0) {
```

[↑ Back to docs](hooks_ts_docs.md)


## B

### `boolean`

```
  const [nodesAlreadyLoaded, setNodesAlreadyLoaded] = useState<INode[]>([]);
  const [loading, setLoading] = useState<boolean>(true);

```

[↑ Back to docs](hooks_ts_docs.md)


## C

### `Clearing`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `catch`

```
      setLoading(false);
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
```

[↑ Back to docs](hooks_ts_docs.md)

### `children`

```
                id: 0,
                children: [],
                parent: null
```

[↑ Back to docs](hooks_ts_docs.md)

### `console`

```
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
      setLoading(false);
```

[↑ Back to docs](hooks_ts_docs.md)

### `const`

```

export const useHandleClickTreeName = () => {
  const router = useRouter();
```

[↑ Back to docs](hooks_ts_docs.md)

### `current`

```
    if (nodeHasNoChildData && !nodeHasAlreadyBeenLoaded) {
      const el = loadedAlertElement.current;
      setNodesAlreadyLoaded([...nodesAlreadyLo...
```

[↑ Back to docs](hooks_ts_docs.md)


## D

### `DOM`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `data`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)

### `database`

```
      if (level === 3) {
        const databaseId = getParentIdById(data, parent);
        if (databaseId) {
```

[↑ Back to docs](hooks_ts_docs.md)

### `databaseId`

```
      if (level === 3) {
        const databaseId = getParentIdById(data, parent);
        if (databaseId) {
```

[↑ Back to docs](hooks_ts_docs.md)

### `database_name`

```
    const data = await showTableColumns({
      database_name: databaseId,
      table_name: tableId
```

[↑ Back to docs](hooks_ts_docs.md)

### `databases`

```
      const ret = await listDatabase();
      if (ret.databases?.length > 0) {
        setData(
```

[↑ Back to docs](hooks_ts_docs.md)

### `databse`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)


## E

### `el`

```
    ({
      level,
      name,
```

[↑ Back to docs](hooks_ts_docs.md)

### `element`

```

  const onLoadData = async ({ element }: { element: INode }) => {
    if (element?.children?.length > 0) {
```

[↑ Back to docs](hooks_ts_docs.md)

### `else`

```
      });
    } else {
      setData((value) =>
```

[↑ Back to docs](hooks_ts_docs.md)

### `err`

```
      setLoading(false);
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
```

[↑ Back to docs](hooks_ts_docs.md)

### `export`

```

export const useHandleClickTreeName = () => {
  const router = useRouter();
```

[↑ Back to docs](hooks_ts_docs.md)


## F

### `false`

```
      }
      setLoading(false);
    } catch (err: unknown) {
```

[↑ Back to docs](hooks_ts_docs.md)

### `fetchDatabases`

```
export interface TreeDataProps {
  fetchDatabases?: () => Promise<void>;
}
```

[↑ Back to docs](hooks_ts_docs.md)

### `fetchTableColumns`

```

  const fetchTableColumns = useCallback(async () => {
    const data = await showTableColumns({
```

[↑ Back to docs](hooks_ts_docs.md)

### `fetchTableIndexes`

```

  const fetchTableIndexes = useCallback(async () => {
    const data = await showTableIndexes({
```

[↑ Back to docs](hooks_ts_docs.md)

### `fetchTableSegments`

```

  const fetchTableSegments = useCallback(async () => {
    const data = await showTableSegments({
```

[↑ Back to docs](hooks_ts_docs.md)

### `fetchTables`

```

  const fetchTables = useCallback(async (databaseName: string) => {
    const ret = await listTable(databaseName);
```

[↑ Back to docs](hooks_ts_docs.md)

### `find`

```
    const nodeHasNoChildData = props.element.children?.length === 0;
    const nodeHasAlreadyBeenLoaded = nodesAlreadyLoaded.find(
      (e) => e.id =...
```

[↑ Back to docs](hooks_ts_docs.md)

### `from`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)


## H

### `HTMLDivElement`

```
export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
  const [data, setData] = useState<INode[]>([]);
```

[↑ Back to docs](hooks_ts_docs.md)

### `handleClickTreeName`

```

  const handleClickTreeName = useCallback(
    ({
```

[↑ Back to docs](hooks_ts_docs.md)


## I

### `INode`

```
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProps } from 'react-accessible-treeview';
import ...
```

[↑ Back to docs](hooks_ts_docs.md)

### `ITableColumns`

```
import {
  ITableColumns,
  ITableIndex,
```

[↑ Back to docs](hooks_ts_docs.md)

### `ITableIndex`

```
  ITableColumns,
  ITableIndex,
  ITableSegment
```

[↑ Back to docs](hooks_ts_docs.md)

### `ITableSegment`

```
  ITableIndex,
  ITableSegment
} from '@/lib/databse-interface';
```

[↑ Back to docs](hooks_ts_docs.md)

### `ITreeViewOnLoadDataProps`

```
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProps } from 'react-accessible-treeview';
import ...
```

[↑ Back to docs](hooks_ts_docs.md)

### `import`

```
import {
  ITableColumns,
```

[↑ Back to docs](hooks_ts_docs.md)

### `interface`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)


## L

### `leafs`

```
        const tableList = ret.tables.map((x: string) => {
          const leafs = buildLeafData(x);
          tablePropertyList.push(...leafs);
```

[↑ Back to docs](hooks_ts_docs.md)

### `length`

```
      const ret = await listDatabase();
      if (ret.databases?.length > 0) {
        setData(
```

[↑ Back to docs](hooks_ts_docs.md)

### `level`

```
    ({
      level,
      name,
```

[↑ Back to docs](hooks_ts_docs.md)

### `lib`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)

### `live`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `loaded`

```
export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
  const [data, setData] = useState<INode[]>([]);
```

[↑ Back to docs](hooks_ts_docs.md)

### `loadedAlertElement`

```
export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
  const [data, setData] = useState<INode[]>([]);
```

[↑ Back to docs](hooks_ts_docs.md)

### `loading`

```
  const [nodesAlreadyLoaded, setNodesAlreadyLoaded] = useState<INode[]>([]);
  const [loading, setLoading] = useState<boolean>(true);

```

[↑ Back to docs](hooks_ts_docs.md)

### `log`

```
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
      setLoading(false);
```

[↑ Back to docs](hooks_ts_docs.md)

### `longer`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)


## M

### `map`

```
            0,
            ret.databases.map((x: string) => ({
              name: x,
```

[↑ Back to docs](hooks_ts_docs.md)

### `metadata`

```
        value.map((x) => {
          const metadata = x.metadata ?? {};
          if (x.id === databaseName) {
```

[↑ Back to docs](hooks_ts_docs.md)


## N

### `name`

```
      level,
      name,
      parent,
```

[↑ Back to docs](hooks_ts_docs.md)

### `navigation`

```
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
import { useCallback, useEffect, useRef, useState } from 'react';
```

[↑ Back to docs](hooks_ts_docs.md)

### `next`

```
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
import { useCallback, useEffect, useRef, useState } from 'react';
```

[↑ Back to docs](hooks_ts_docs.md)

### `node`

```
  const [data, setData] = useState<INode[]>([]);
  const [nodesAlreadyLoaded, setNodesAlreadyLoaded] = useState<INode[]>([]);
  const [loading, setLoa...
```

[↑ Back to docs](hooks_ts_docs.md)

### `nodeHasAlreadyBeenLoaded`

```
    const nodeHasNoChildData = props.element.children?.length === 0;
    const nodeHasAlreadyBeenLoaded = nodesAlreadyLoaded.find(
      (e) => e.id =...
```

[↑ Back to docs](hooks_ts_docs.md)

### `nodeHasNoChildData`

```
  const wrappedOnLoadData = async (props: ITreeViewOnLoadDataProps) => {
    const nodeHasNoChildData = props.element.children?.length === 0;
    cons...
```

[↑ Back to docs](hooks_ts_docs.md)

### `null`

```
export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
  const [data, setData] = useState<INode[]>([]);
```

[↑ Back to docs](hooks_ts_docs.md)

### `number`

```
    }: {
      level: number;
      name: string;
```

[↑ Back to docs](hooks_ts_docs.md)


## O

### `onLoadData`

```

  const onLoadData = async ({ element }: { element: INode }) => {
    if (element?.children?.length > 0) {
```

[↑ Back to docs](hooks_ts_docs.md)


## P

### `Promise`

```
export interface TreeDataProps {
  fetchDatabases?: () => Promise<void>;
}
```

[↑ Back to docs](hooks_ts_docs.md)

### `PureDatabaseRouteParams`

```
} from '../actions';
import { PureDatabaseRouteParams, TreeParentId } from './interface';
import { buildLeafData, getParentIdById, updateTreeData } fr...
```

[↑ Back to docs](hooks_ts_docs.md)

### `parent`

```
      name,
      parent,
      data
```

[↑ Back to docs](hooks_ts_docs.md)

### `props`

```

  const wrappedOnLoadData = async (props: ITreeViewOnLoadDataProps) => {
    const nodeHasNoChildData = props.element.children?.length === 0;
```

[↑ Back to docs](hooks_ts_docs.md)

### `push`

```
        if (databaseId) {
          router.push(`/database/${databaseId}/table/${parent}?tab=${name}`);
        }
```

[↑ Back to docs](hooks_ts_docs.md)


## R

### `react`

```
import { useRouter } from 'next/navigation';
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProp...
```

[↑ Back to docs](hooks_ts_docs.md)

### `region`

```

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `ret`

```

  return { handleClickTreeName };
};
```

[↑ Back to docs](hooks_ts_docs.md)

### `return`

```

  return { handleClickTreeName };
};
```

[↑ Back to docs](hooks_ts_docs.md)

### `router`

```
export const useHandleClickTreeName = () => {
  const router = useRouter();

```

[↑ Back to docs](hooks_ts_docs.md)


## S

### `string`

```
      level: number;
      name: string;
      parent: TreeParentId;
```

[↑ Back to docs](hooks_ts_docs.md)


## T

### `TreeDataProps`

```

export interface TreeDataProps {
  fetchDatabases?: () => Promise<void>;
```

[↑ Back to docs](hooks_ts_docs.md)

### `TreeParentId`

```
} from '../actions';
import { PureDatabaseRouteParams, TreeParentId } from './interface';
import { buildLeafData, getParentIdById, updateTreeData } fr...
```

[↑ Back to docs](hooks_ts_docs.md)

### `tab`

```
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
```

[↑ Back to docs](hooks_ts_docs.md)

### `table`

```
        if (databaseId) {
          router.push(`/database/${databaseId}/table/${parent}?tab=${name}`);
        }
```

[↑ Back to docs](hooks_ts_docs.md)

### `tableList`

```
        const tablePropertyList: INode[] = [];
        const tableList = ret.tables.map((x: string) => {
          const leafs = buildLeafData(x);
```

[↑ Back to docs](hooks_ts_docs.md)

### `tablePropertyList`

```
      setData((value) => {
        const tablePropertyList: INode[] = [];
        const tableList = ret.tables.map((x: string) => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `table_name`

```
      database_name: databaseId,
      table_name: tableId
    });
```

[↑ Back to docs](hooks_ts_docs.md)

### `tables`

```
    const ret = await listTable(databaseName);
    if (ret?.tables?.length > 0) {
      setData((value) => {
```

[↑ Back to docs](hooks_ts_docs.md)

### `treeview`

```
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProps } from 'react-accessible-treeview';
import ...
```

[↑ Back to docs](hooks_ts_docs.md)

### `true`

```
  const [nodesAlreadyLoaded, setNodesAlreadyLoaded] = useState<INode[]>([]);
  const [loading, setLoading] = useState<boolean>(true);

```

[↑ Back to docs](hooks_ts_docs.md)

### `try`

```
  const fetchDatabases = useCallback(async () => {
    try {
      setLoading(true);
```

[↑ Back to docs](hooks_ts_docs.md)


## U

### `undefined`

```

    return undefined;
  };
```

[↑ Back to docs](hooks_ts_docs.md)

### `unknown`

```
      setLoading(false);
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
```

[↑ Back to docs](hooks_ts_docs.md)

### `useBuildTreeData`

```

export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
```

[↑ Back to docs](hooks_ts_docs.md)

### `useFetchTableColumns`

```

export const useFetchTableColumns = ({
  databaseId,
```

[↑ Back to docs](hooks_ts_docs.md)

### `useFetchTableIndexes`

```

export const useFetchTableIndexes = ({
  databaseId,
```

[↑ Back to docs](hooks_ts_docs.md)

### `useFetchTableSegments`

```

export const useFetchTableSegments = ({
  databaseId,
```

[↑ Back to docs](hooks_ts_docs.md)

### `useHandleClickTreeName`

```

export const useHandleClickTreeName = () => {
  const router = useRouter();
```

[↑ Back to docs](hooks_ts_docs.md)

### `utils`

```
import { PureDatabaseRouteParams, TreeParentId } from './interface';
import { buildLeafData, getParentIdById, updateTreeData } from './utils';

```

[↑ Back to docs](hooks_ts_docs.md)


## V

### `value`

```
    if (ret?.tables?.length > 0) {
      setData((value) => {
        const tablePropertyList: INode[] = [];
```

[↑ Back to docs](hooks_ts_docs.md)

### `void`

```
export interface TreeDataProps {
  fetchDatabases?: () => Promise<void>;
}
```

[↑ Back to docs](hooks_ts_docs.md)


## W

### `wrappedOnLoadData`

```

  const wrappedOnLoadData = async (props: ITreeViewOnLoadDataProps) => {
    const nodeHasNoChildData = props.element.children?.length === 0;
```

[↑ Back to docs](hooks_ts_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
