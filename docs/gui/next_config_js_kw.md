# Keywords Index: next.config.js

**Source:** `gui/next.config.js`
**Total Keywords:** 69

---


## A

### `all`

```
      },
      // Convert all other *.svg imports to React components
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `avatars`

```
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
      },
```

[↑ Back to docs](next_config_js_docs.md)


## B

### `blob`

```
        protocol: 'https',
        hostname: '*.public.blob.vercel-storage.com'
      }
```

[↑ Back to docs](next_config_js_docs.md)

### `bundler`

```

    config.plugins.push(codeInspectorPlugin({ bundler: 'webpack' }));
    return config;
```

[↑ Back to docs](next_config_js_docs.md)

### `but`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)


## C

### `Convert`

```
      },
      // Convert all other *.svg imports to React components
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `code`

```
const { codeInspectorPlugin } = require('code-inspector-plugin');

```

[↑ Back to docs](next_config_js_docs.md)

### `com`

```
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
      },
```

[↑ Back to docs](next_config_js_docs.md)

### `components`

```
      },
      // Convert all other *.svg imports to React components
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `config`

```
  },
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
```

[↑ Back to docs](next_config_js_docs.md)

### `const`

```
const { codeInspectorPlugin } = require('code-inspector-plugin');

```

[↑ Back to docs](next_config_js_docs.md)


## D

### `dev`

```
  },
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
```

[↑ Back to docs](next_config_js_docs.md)


## E

### `ending`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `exclude`

```
        issuer: fileLoaderRule.issuer,
        resourceQuery: { not: [...fileLoaderRule.resourceQuery.not, /url/] }, // exclude if *.svg?url
        u...
```

[↑ Back to docs](next_config_js_docs.md)

### `existing`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `exports`

```

module.exports = nextConfig;

```

[↑ Back to docs](next_config_js_docs.md)


## F

### `file`

```
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
```

[↑ Back to docs](next_config_js_docs.md)

### `fileLoaderRule`

```
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
```

[↑ Back to docs](next_config_js_docs.md)

### `find`

```
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
```

[↑ Back to docs](next_config_js_docs.md)

### `for`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)


## G

### `Grab`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `githubusercontent`

```
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
      },
```

[↑ Back to docs](next_config_js_docs.md)


## H

### `handled`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)

### `handles`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `have`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)

### `hostname`

```
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
      },
```

[↑ Back to docs](next_config_js_docs.md)

### `https`

```
      {
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
```

[↑ Back to docs](next_config_js_docs.md)


## I

### `ignore`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)

### `images`

```

  images: {
    remotePatterns: [
```

[↑ Back to docs](next_config_js_docs.md)

### `import`

```

/** @type {import('next').NextConfig} */
const nextConfig = {
```

[↑ Back to docs](next_config_js_docs.md)

### `imports`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `inspector`

```
const { codeInspectorPlugin } = require('code-inspector-plugin');

```

[↑ Back to docs](next_config_js_docs.md)

### `issuer`

```
        test: /\.svg$/i,
        issuer: fileLoaderRule.issuer,
        resourceQuery: { not: [...fileLoaderRule.resourceQuery.not, /url/] }, // exclu...
```

[↑ Back to docs](next_config_js_docs.md)


## L

### `loader`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)


## M

### `Modify`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)

### `module`

```
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
```

[↑ Back to docs](next_config_js_docs.md)


## N

### `NextConfig`

```

/** @type {import('next').NextConfig} */
const nextConfig = {
```

[↑ Back to docs](next_config_js_docs.md)

### `next`

```

/** @type {import('next').NextConfig} */
const nextConfig = {
```

[↑ Back to docs](next_config_js_docs.md)

### `nextConfig`

```
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
```

[↑ Back to docs](next_config_js_docs.md)

### `not`

```
        issuer: fileLoaderRule.issuer,
        resourceQuery: { not: [...fileLoaderRule.resourceQuery.not, /url/] }, // exclude if *.svg?url
        u...
```

[↑ Back to docs](next_config_js_docs.md)

### `now`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)


## O

### `only`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `other`

```
      },
      // Convert all other *.svg imports to React components
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `output`

```
const nextConfig = {
  output: 'standalone',

```

[↑ Back to docs](next_config_js_docs.md)


## P

### `plugin`

```
const { codeInspectorPlugin } = require('code-inspector-plugin');

```

[↑ Back to docs](next_config_js_docs.md)

### `plugins`

```

    config.plugins.push(codeInspectorPlugin({ bundler: 'webpack' }));
    return config;
```

[↑ Back to docs](next_config_js_docs.md)

### `protocol`

```
      {
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
```

[↑ Back to docs](next_config_js_docs.md)

### `public`

```
        protocol: 'https',
        hostname: '*.public.blob.vercel-storage.com'
      }
```

[↑ Back to docs](next_config_js_docs.md)

### `push`

```

    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
```

[↑ Back to docs](next_config_js_docs.md)


## R

### `React`

```
      },
      // Convert all other *.svg imports to React components
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `Reapply`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `require`

```
const { codeInspectorPlugin } = require('code-inspector-plugin');

```

[↑ Back to docs](next_config_js_docs.md)

### `return`

```
    config.plugins.push(codeInspectorPlugin({ bundler: 'webpack' }));
    return config;
  }
```

[↑ Back to docs](next_config_js_docs.md)

### `rule`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `rules`

```
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
```

[↑ Back to docs](next_config_js_docs.md)


## S

### `SVG`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `since`

```

    // Modify the file loader rule to ignore *.svg, since we have it handled now.
    fileLoaderRule.exclude = /\.svg$/i;
```

[↑ Back to docs](next_config_js_docs.md)

### `standalone`

```
const nextConfig = {
  output: 'standalone',

```

[↑ Back to docs](next_config_js_docs.md)

### `storage`

```
        protocol: 'https',
        hostname: '*.public.blob.vercel-storage.com'
      }
```

[↑ Back to docs](next_config_js_docs.md)

### `svg`

```
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
    );
```

[↑ Back to docs](next_config_js_docs.md)

### `svgr`

```
        resourceQuery: { not: [...fileLoaderRule.resourceQuery.not, /url/] }, // exclude if *.svg?url
        use: ['@svgr/webpack']
      }
```

[↑ Back to docs](next_config_js_docs.md)


## T

### `test`

```
    const fileLoaderRule = config.module.rules.find((rule) =>
      rule.test?.test?.('.svg')
    );
```

[↑ Back to docs](next_config_js_docs.md)

### `that`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `the`

```
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
    const fileLoaderRule = config.module.rules.find...
```

[↑ Back to docs](next_config_js_docs.md)

### `type`

```

/** @type {import('next').NextConfig} */
const nextConfig = {
```

[↑ Back to docs](next_config_js_docs.md)


## U

### `url`

```
    config.module.rules.push(
      // Reapply the existing rule, but only for svg imports ending in ?url
      {
```

[↑ Back to docs](next_config_js_docs.md)

### `use`

```
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com'
      },
```

[↑ Back to docs](next_config_js_docs.md)


## V

### `vercel`

```
        protocol: 'https',
        hostname: '*.public.blob.vercel-storage.com'
      }
```

[↑ Back to docs](next_config_js_docs.md)


## W

### `webpack`

```
  },
  webpack: (config, { dev, isServer }) => {
    // Grab the existing rule that handles SVG imports
```

[↑ Back to docs](next_config_js_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
