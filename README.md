# 05-design-system

Design system built during Rocketseat's Ignite React course: design tokens, a React component library and its Storybook docs, in one monorepo.

[Storybook docs](https://wendeljuliao.github.io/05-design-system/?path=/docs/home--page)

![Button docs page in Storybook](docs/preview.png)

## Packages

| Folder | npm package | What's in it |
|---|---|---|
| `packages/tokens` | [`@wendel-ignite-ui/tokens`](https://www.npmjs.com/package/@wendel-ignite-ui/tokens) | colors, spacing, radii, font families, sizes, weights and line heights |
| `packages/react` | [`@wendel-ignite-ui/react`](https://www.npmjs.com/package/@wendel-ignite-ui/react) | Box, Text, Heading, Avatar, Button, TextInput, TextArea, Checkbox, MultiStep, Toast, Tooltip |
| `packages/docs` | (not published) | Storybook 6 running on Vite |
| `packages/eslint-config`, `packages/ts-config` | (internal) | shared lint and TypeScript settings |

Components are styled with Stitches. Avatar, Checkbox, Toast and Tooltip are built on Radix primitives.

## How it's put together

- npm workspaces and Turborepo run the scripts across packages.
- tsup builds each package to ESM, CommonJS and type declarations.
- Changesets handles versions and npm releases through a GitHub Action on `main`. A second Action deploys Storybook to GitHub Pages.

## Running locally

```bash
npm install
npm run dev     # Storybook on port 6006, packages rebuilt on change
npm run build
```

To use the components in another project:

```bash
npm install @wendel-ignite-ui/react
```

```tsx
import { Button } from '@wendel-ignite-ui/react'

export function App() {
  return <Button variant="secondary">Send</Button>
}
```
