# @cmu-sei/sds-base

A Nuxt 4 layer that provides a one-line installation of the [SEI Design System](https://designsystem.sei.cmu.edu/) (SDS) for any Nuxt application. It handles global component registration, CSS setup (including Open Sans and Tailwind CSS), theming, and build transpilation.

## What's Included

- **Global SDS component registration** via a Nuxt plugin — every SDS component is available in templates without explicit imports
- **Volar type support** for SDS components in your IDE
- **CSS configuration** — Open Sans font, the SDS Tailwind CSS source, and SDS component styles
- **Theme class** — `sds-theme-forge` (default) or `sds-theme-plaid` applied to `<html>`
- **Build transpilation** for `@cmu-sei/sei-design-system`

## Requirements

- Nuxt 4+
- Node 22+ (see `.nvmrc`)
- Access to the `@cmu-sei` packages on GitHub Packages

## Registry Configuration

`@cmu-sei/sds-base` is published to [GitHub Packages](https://github.com/cmu-sei/sds-base/pkgs/npm/sds-base), the same registry as `@cmu-sei/sei-design-system`. Use the same registry setup you use for SDS.

GitHub Packages requires authentication for npm installs, even for public packages. Create a GitHub personal access token (classic) with only the `read:packages` scope, then add it to your **global** `~/.npmrc` so it is never committed:

```bash
echo "//npm.pkg.github.com/:_authToken=YOUR_GITHUB_PAT" >> ~/.npmrc
```

Point the `@cmu-sei` scope at GitHub Packages in your project's `.npmrc`:

```ini
@cmu-sei:registry=https://npm.pkg.github.com/
```

If you are on a network that uses SSL inspection, point Node.js at your organization's CA bundle:

```bash
export NODE_EXTRA_CA_CERTS="/path/to/your/corporate-ca.pem"
```

SEI staff can find full registry guidance, including internal options, in the [SDS User Documentation](https://wiki-int.sei.cmu.edu/confluence/x/tI7iKQ).

## Quick Start

```bash
npm install @cmu-sei/sds-base
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@cmu-sei/sds-base'],
})
```

That's it. All SDS components and styles are now available in your application.

## Choosing a Theme

`sds-base` applies the `forge` theme by default. To switch to `plaid`, create an `app/app.config.ts` in your consuming app:

```ts
// app/app.config.ts
export default defineAppConfig({
  sdsBase: {
    theme: 'plaid', // 'forge' | 'plaid'
  },
})
```

The layer reads `sdsBase.theme` from `useAppConfig()` and applies the corresponding `sds-theme-*` class to the `<html>` element.

## Setting Up a New Project from Scratch

### 1. Create the project directory

```bash
mkdir my-sds-app && cd my-sds-app
```

### 2. Set the Node version

Create an `.nvmrc` file that pins the same Node version as this layer:

```
22.23.4
```

Then switch to that version:

```bash
nvm use
```

### 3. Configure the registry

Create an `.npmrc` file in the project root and confirm your token is set up, as described in [Registry Configuration](#registry-configuration):

```ini
@cmu-sei:registry=https://npm.pkg.github.com/
```

### 4. Create `package.json`

```json
{
  "name": "my-sds-app",
  "type": "module",
  "private": true,
  "scripts": {
    "dev": "npx nuxi dev",
    "build": "npx nuxt build"
  },
  "dependencies": {
    "@cmu-sei/sds-base": "^0.1.0"
  },
  "devDependencies": {
    "nuxt": "^4.5.2",
    "typescript": "^5.9.3",
    "vue": "latest"
  }
}
```

### 5. Create `nuxt.config.ts`

```ts
export default defineNuxtConfig({
  extends: ['@cmu-sei/sds-base'],
  compatibilityDate: '2025-01-22',
  devtools: { enabled: true },
})
```

### 6. Install dependencies and run

```bash
npm install
npm run dev
```

The dev server starts on `http://localhost:3000` by default. The default Nuxt welcome page confirms the project is running.

### 7. Add your own `app.vue`

Create `app/app.vue` to start building your application with SDS components:

```vue
<template>
  <div class="p-8">
    <h1 class="text-2xl font-bold mb-4">My SDS App</h1>
    <SdsActionButton kind="primary" variant="default">
      Hello SDS
    </SdsActionButton>
  </div>
</template>
```

Every SDS component is available in templates without imports. The `sds-theme-forge` theme is applied automatically. To switch to `plaid`, see [Choosing a Theme](#choosing-a-theme).

## Using with Other Layers

When combining `sds-base` with other Nuxt layers, list it first in the `extends` array so that higher-level layers can build on the SDS foundation it provides:

```ts
export default defineNuxtConfig({
  extends: [
    '@cmu-sei/sds-base',
    // additional layers here
  ],
})
```

## What This Layer Does NOT Include

This layer provides only the SDS foundation. It does not include:

- Pages, layouts, or content
- Nuxt Content module or markdown processing
- Search functionality
- Sitemap generation
- Documentation-specific components or templates

For a full documentation site setup, use [`@cmu-sei/sds-documentation-site`](https://github.com/cmu-sei/sds-documentation-site), which provides all of the above.

## How the CSS Is Loaded

The layer registers three stylesheets, in order:

| Stylesheet | Purpose |
|---|---|
| `@cmu-sei/sei-design-system/open-sans/index.css` | Open Sans `@font-face` rules |
| `app/assets/css/main.css` | Compiles the SDS Tailwind CSS source (tokens, themes, variants, utilities) and scans your project with `@source` |
| `@cmu-sei/sei-design-system/dist/style.css` | Prebuilt `<style>` blocks extracted from SDS Vue components |

`main.css` and `dist/style.css` are complementary, not duplicates. Tailwind generates the utility classes used by SDS and your app, while `dist/style.css` carries the component-specific styles that Tailwind cannot generate.

## Versioning

`sds-base` follows its own semantic version and is released automatically when SDS publishes. Each release applies the same patch, minor, or major increment as the upstream SDS release. See [RELEASE.md](./RELEASE.md) for details.

## File Structure

```
sds-base/
  nuxt.config.ts                              # Layer config (CSS, transpile, Tailwind)
  package.json                                # @cmu-sei/sds-base
  app/
    app.config.ts                             # Default theme config (forge|plaid)
    plugins/
      sei-design-system.ts                    # Global SDS registration, Volar types, theme class
    assets/
      css/
        main.css                              # Tailwind CSS entry point
```

## Dependencies

| Package | Purpose |
|---|---|
| `@cmu-sei/sei-design-system` | SDS component library and Tailwind CSS source |
| `tailwindcss` | Utility-first CSS framework |
| `@tailwindcss/vite` | Tailwind CSS Vite plugin |
