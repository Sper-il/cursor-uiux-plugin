---
name: ant-design
description: Use when building UI with Ant Design (antd) - components, theme tokens, ConfigProvider, layout, tables, forms, and dark theme.
---

# Ant Design (antd) guidance

Use this skill when the user asks for UI work involving Ant Design / antd.

## Setup
- React project: `npm install antd`
- Import styles are automatic for antd v5 CSS-in-JS; do not manually import `antd/dist/antd.css` on v5.
- Use `ConfigProvider` at the app root for theme and locale.

## Theme tokens
```tsx
import { ConfigProvider, theme } from 'antd';

<ConfigProvider
  theme={{
    algorithm: theme.darkAlgorithm,
    token: { colorPrimary: '#1f4e79', borderRadius: 8, fontSize: 14 },
    components: { Table: { headerBg: '#18222c' } },
  }}
>
  <App />
</ConfigProvider>
```

## Conventions
- Prefer semantic components: `Table`, `Form`, `Statistic`, `Card`, `Tag`, `Badge`, `Segmented`.
- Use `theme.useToken()` to read tokens instead of hardcoding colors.
- For data-heavy screens, use `Table` with `columns`, `rowKey`, `pagination`, and `scroll`.
- For status colors, use `Tag color="success" | "warning" | "error"` and `Badge status`.
- Keep layout responsive with `Row`/`Col` (`xs`, `sm`, `md`, `lg`).

## References
- https://ant.design/docs/react/introduce
- https://ant.design/docs/react/customize-theme
