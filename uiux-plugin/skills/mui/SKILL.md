---
name: mui
description: Use when building React UI with MUI (@mui/material) - theme, sx prop, components, styling, dark mode, and DataGrid basics.
---

# MUI (Material UI) guidance

Use this skill when the user asks for UI work involving MUI / Material UI.

## Setup
- `npm install @mui/material @emotion/react @emotion/styled`
- Optional icons: `npm install @mui/icons-material`
- Wrap the app with `ThemeProvider` + `CssBaseline`.

## Theme
```tsx
import { createTheme, ThemeProvider, CssBaseline } from '@mui/material';

const theme = createTheme({
  palette: { mode: 'dark', primary: { main: '#7db4e6' } },
  shape: { borderRadius: 10 },
  typography: { fontFamily: 'Be Vietnam Pro, system-ui, sans-serif' },
});

<ThemeProvider theme={theme}><CssBaseline /><App /></ThemeProvider>
```

## Conventions
- Use the `sx` prop for one-off styles; use `styled()` for reusable components.
- Prefer MUI components: `Card`, `Chip`, `Tabs`, `Table`, `Alert`, `ToggleButtonGroup`.
- Use theme palette (`primary`, `success`, `error`, `warning`) instead of hardcoded colors.
- For dense trading dashboards, set `size="small"` and `density="compact"` where available.
- Use `useTheme()` to read theme values in JS.

## References
- https://mui.com/material-ui/getting-started/
- https://mui.com/material-ui/customization/theming/
