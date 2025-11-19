# Keywords Index: request.ts

**Source:** `gui/lib/request.ts`
**Total Keywords:** 42

---


## A

### `accept`

```
    headers: {
      accept: 'application/json'
    },
```

[↑ Back to docs](request_ts_docs.md)

### `application`

```
    headers: {
      accept: 'application/json'
    },
```

[↑ Back to docs](request_ts_docs.md)

### `async`

```

export const request = async (
  url: string,
```

[↑ Back to docs](request_ts_docs.md)

### `await`

```
  try {
    const res = await fetch(nextUrl, options);
    const ret = await res.json();
```

[↑ Back to docs](request_ts_docs.md)


## B

### `baseUrl`

```
const baseUrl = 'http://127.0.0.1:23820/';

```

[↑ Back to docs](request_ts_docs.md)

### `body`

```
  } else {
    options.body = JSON.stringify(params);
  }
```

[↑ Back to docs](request_ts_docs.md)


## C

### `catch`

```
    return ret;
  } catch (error) {
    console.warn('request error:', error);
```

[↑ Back to docs](request_ts_docs.md)

### `console`

```
  } catch (error) {
    console.warn('request error:', error);
  }
```

[↑ Back to docs](request_ts_docs.md)

### `const`

```
const baseUrl = 'http://127.0.0.1:23820/';

```

[↑ Back to docs](request_ts_docs.md)


## D

### `DELETE`

```
export const drop = (url: string, params: Record<string, string>) =>
  request(url, params, 'DELETE');

```

[↑ Back to docs](request_ts_docs.md)

### `drop`

```

export const drop = (url: string, params: Record<string, string>) =>
  request(url, params, 'DELETE');
```

[↑ Back to docs](request_ts_docs.md)


## E

### `else`

```
      '?' + new URLSearchParams(params as Record<string, string>).toString();
  } else {
    options.body = JSON.stringify(params);
```

[↑ Back to docs](request_ts_docs.md)

### `error`

```
    return ret;
  } catch (error) {
    console.warn('request error:', error);
```

[↑ Back to docs](request_ts_docs.md)

### `export`

```

export const request = async (
  url: string,
```

[↑ Back to docs](request_ts_docs.md)


## F

### `fetch`

```
  try {
    const res = await fetch(nextUrl, options);
    const ret = await res.json();
```

[↑ Back to docs](request_ts_docs.md)


## G

### `GET`

```
  params: Record<string, unknown> = {},
  method: string = 'GET'
) => {
```

[↑ Back to docs](request_ts_docs.md)

### `get`

```

export const get = (url: string, params?: Record<string, string>) =>
  request(url, params, 'GET');
```

[↑ Back to docs](request_ts_docs.md)


## H

### `headers`

```
  const options: RequestInit = {
    headers: {
      accept: 'application/json'
```

[↑ Back to docs](request_ts_docs.md)

### `http`

```
const baseUrl = 'http://127.0.0.1:23820/';

```

[↑ Back to docs](request_ts_docs.md)


## J

### `JSON`

```
  } else {
    options.body = JSON.stringify(params);
  }
```

[↑ Back to docs](request_ts_docs.md)

### `json`

```
    headers: {
      accept: 'application/json'
    },
```

[↑ Back to docs](request_ts_docs.md)


## L

### `let`

```
) => {
  let nextUrl = `${baseUrl}${url}`;
  const options: RequestInit = {
```

[↑ Back to docs](request_ts_docs.md)


## M

### `method`

```
  params: Record<string, unknown> = {},
  method: string = 'GET'
) => {
```

[↑ Back to docs](request_ts_docs.md)


## N

### `new`

```
    nextUrl +=
      '?' + new URLSearchParams(params as Record<string, string>).toString();
  } else {
```

[↑ Back to docs](request_ts_docs.md)

### `nextUrl`

```
) => {
  let nextUrl = `${baseUrl}${url}`;
  const options: RequestInit = {
```

[↑ Back to docs](request_ts_docs.md)


## O

### `options`

```
  let nextUrl = `${baseUrl}${url}`;
  const options: RequestInit = {
    headers: {
```

[↑ Back to docs](request_ts_docs.md)


## P

### `POST`

```
export const post = (url: string, params: Record<string, unknown>) =>
  request(url, params, 'POST');

```

[↑ Back to docs](request_ts_docs.md)

### `params`

```
  url: string,
  params: Record<string, unknown> = {},
  method: string = 'GET'
```

[↑ Back to docs](request_ts_docs.md)

### `post`

```

export const post = (url: string, params: Record<string, unknown>) =>
  request(url, params, 'POST');
```

[↑ Back to docs](request_ts_docs.md)


## R

### `Record`

```
  url: string,
  params: Record<string, unknown> = {},
  method: string = 'GET'
```

[↑ Back to docs](request_ts_docs.md)

### `RequestInit`

```
  let nextUrl = `${baseUrl}${url}`;
  const options: RequestInit = {
    headers: {
```

[↑ Back to docs](request_ts_docs.md)

### `request`

```

export const request = async (
  url: string,
```

[↑ Back to docs](request_ts_docs.md)

### `res`

```
  try {
    const res = await fetch(nextUrl, options);
    const ret = await res.json();
```

[↑ Back to docs](request_ts_docs.md)

### `ret`

```
    const res = await fetch(nextUrl, options);
    const ret = await res.json();
    return ret;
```

[↑ Back to docs](request_ts_docs.md)

### `return`

```
    const ret = await res.json();
    return ret;
  } catch (error) {
```

[↑ Back to docs](request_ts_docs.md)


## S

### `string`

```
export const request = async (
  url: string,
  params: Record<string, unknown> = {},
```

[↑ Back to docs](request_ts_docs.md)

### `stringify`

```
  } else {
    options.body = JSON.stringify(params);
  }
```

[↑ Back to docs](request_ts_docs.md)


## T

### `try`

```

  try {
    const res = await fetch(nextUrl, options);
```

[↑ Back to docs](request_ts_docs.md)


## U

### `URLSearchParams`

```
    nextUrl +=
      '?' + new URLSearchParams(params as Record<string, string>).toString();
  } else {
```

[↑ Back to docs](request_ts_docs.md)

### `unknown`

```
  url: string,
  params: Record<string, unknown> = {},
  method: string = 'GET'
```

[↑ Back to docs](request_ts_docs.md)

### `url`

```
export const request = async (
  url: string,
  params: Record<string, unknown> = {},
```

[↑ Back to docs](request_ts_docs.md)


## W

### `warn`

```
  } catch (error) {
    console.warn('request error:', error);
  }
```

[↑ Back to docs](request_ts_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
