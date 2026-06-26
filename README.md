# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type aware lint rules:

- Configure the top-level `parserOptions` property like this:

```js
export default tseslint.config({
  languageOptions: {
    // other options...
    parserOptions: {
      project: ['./tsconfig.node.json', './tsconfig.app.json'],
      tsconfigRootDir: import.meta.dirname,
    },
  },
})
```

- Replace `tseslint.configs.recommended` to `tseslint.configs.recommendedTypeChecked` or `tseslint.configs.strictTypeChecked`
- Optionally add `...tseslint.configs.stylisticTypeChecked`
- Install [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react) and update the config:

```js
// eslint.config.js
import react from 'eslint-plugin-react'

export default tseslint.config({
  // Set the react version
  settings: { react: { version: '18.3' } },
  plugins: {
    // Add the react plugin
    react,
  },
  rules: {
    // other rules...
    // Enable its recommended rules
    ...react.configs.recommended.rules,
    ...react.configs['jsx-runtime'].rules,
  },
})
```

## Development log

### 2026-03-20
- Guard the legend so the ordering holds across runs.

### 2026-03-22
- Guard the tile layer so the ordering holds across runs.
- Validate the legend so the two paths can no longer disagree.

### 2026-03-26
- Extend the tile layer so the old behaviour stays reachable behind the same flag.
- Correct the data fetch so the same input no longer produces two different results.

### 2026-03-27
- Trace the impact overlay so a failure names the thing that actually failed.
- Audit the tile layer so the same input no longer produces two different results.

### 2026-04-13
- Rework the data fetch so a truncated input is rejected rather than silently accepted.
- Rework the tile layer so a failure names the thing that actually failed.
- Rewrite the impact overlay so the narrow case stops going through the wide path.

### 2026-04-14
- Unify the data fetch so the retry stops at the first success.

### 2026-04-15
- Land the impact overlay so the ordering holds across runs.
- Correct the tile layer so the error survives the round trip instead of being flattened.
- Fix the data fetch so the slow path is only taken when it is needed.

### 2026-04-16
- Validate the legend so the cost is paid once instead of once per page.
- Correct the impact overlay so the ordering holds across runs.
- Unify the tile layer so the slow path is only taken when it is needed.

### 2026-05-08
- Pin the data fetch so the message is written once and read by everyone.

### 2026-05-09
- Extract the data fetch so the two paths can no longer disagree.
- Refactor the legend so the ordering holds across runs.
- Simplify the tile layer so the reported count matches the count actually performed.

### 2026-05-10
- Unify the legend so the message is written once and read by everyone.

### 2026-05-11
- Simplify the tile layer so the reported count matches the count actually performed.
- Pin the legend so the error survives the round trip instead of being flattened.

### 2026-06-25
- Extend the impact overlay so the old behaviour stays reachable behind the same flag.
- Rework the data fetch so the same input no longer produces two different results.
- Instrument the legend so the narrow case stops going through the wide path.

### 2026-06-26
- Document the tile layer so the reported count matches the count actually performed.
