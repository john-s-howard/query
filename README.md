# TanStack Query

> Powerful asynchronous state management for TS/JS, React, Vue, Solid, Svelte and Angular

[![npm version](https://img.shields.io/npm/v/@tanstack/react-query.svg)](https://www.npmjs.com/package/@tanstack/react-query)
[![npm downloads](https://img.shields.io/npm/dm/@tanstack/react-query.svg)](https://www.npmjs.com/package/@tanstack/react-query)

## What is TanStack Query?

TanStack Query (formerly React Query) is a powerful data synchronization library for web applications. It makes fetching, caching, synchronizing and updating server state in your applications a breeze.

## Features

- 🚀 **Declarative & Automatic** - Fetch, cache and update data with zero configuration
- 🔄 **Background Refetching** - Automatically refetch stale data in the background
- 💾 **Intelligent Caching** - Powerful caching and deduplication out of the box
- 🔁 **Real-time Updates** - Keep your UI in sync with server state
- 🎯 **TypeScript Support** - Built with TypeScript for excellent developer experience
- 🎨 **Framework Agnostic Core** - Works with React, Vue, Svelte, Solid and more
- 🛠️ **Devtools** - Powerful debugging tools for React and Vue
- 📦 **Small Bundle Size** - Minimal overhead with tree-shaking support

## Installation

### React

```bash
npm install @tanstack/react-query
# or
pnpm add @tanstack/react-query
# or
yarn add @tanstack/react-query
```

### Vue

```bash
npm install @tanstack/vue-query
# or
pnpm add @tanstack/vue-query
# or
yarn add @tanstack/vue-query
```

### Svelte

```bash
npm install @tanstack/svelte-query
# or
pnpm add @tanstack/svelte-query
# or
yarn add @tanstack/svelte-query
```

### Solid

```bash
npm install @tanstack/solid-query
# or
pnpm add @tanstack/solid-query
# or
yarn add @tanstack/solid-query
```

## Quick Start

### React Example

```tsx
import { useQuery } from '@tanstack/react-query'

function App() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos
  })

  if (isLoading) return 'Loading...'
  if (error) return 'An error has occurred: ' + error.message

  return (
    <div>
      {data.map(todo => (
        <div key={todo.id}>{todo.title}</div>
      ))}
    </div>
  )
}
```

### Vue Example

```vue
<script setup>
import { useQuery } from '@tanstack/vue-query'

const { data, isLoading, error } = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos
})
</script>

<template>
  <div v-if="isLoading">Loading...</div>
  <div v-else-if="error">An error has occurred: {{ error.message }}</div>
  <div v-else>
    <div v-for="todo in data" :key="todo.id">{{ todo.title }}</div>
  </div>
</template>
```

## Documentation

Visit [tanstack.com/query](https://tanstack.com/query) for docs, guides, API references and more.

- [React Documentation](https://tanstack.com/query/latest/docs/react/overview)
- [Vue Documentation](https://tanstack.com/query/latest/docs/vue/overview)
- [Svelte Documentation](https://tanstack.com/query/latest/docs/svelte/overview)
- [Solid Documentation](https://tanstack.com/query/latest/docs/solid/overview)

## Examples

Check out the [examples directory](./examples) for framework-specific examples and use cases.

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/tanstack/query/blob/main/CONTRIBUTING.md) for details.

## License

MIT

## Sponsors

This project is sponsored by [TanStack](https://tanstack.com). If you find TanStack Query useful, please consider [sponsoring the project](https://github.com/sponsors/tannerlinsley).
