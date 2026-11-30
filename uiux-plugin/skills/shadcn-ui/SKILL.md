---
name: shadcn-ui
description: Use when building React UI with shadcn/ui - copy-in components, Tailwind variants, Radix primitives, cn() utility, and theming via CSS variables.
---

# shadcn/ui guidance

Use this skill when the user asks for UI work involving shadcn/ui.

## Setup
- Requires a React project with Tailwind CSS configured.
- Initialize: `npx shadcn@latest init`
- Add components: `npx shadcn@latest add button card dialog table badge`

## Key ideas
- Components are copied into `components/ui/`, not installed as one big package.
- Uses Radix UI primitives for accessibility plus Tailwind for styling.
- `cn()` helper (clsx + tailwind-merge) merges class names safely.
- Theme colors are CSS variables in `globals.css` (e.g. `--primary`, `--background`, `--muted`).

## Usage pattern
```tsx
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';

<Card>
  <CardHeader><CardTitle>Tín hiệu</CardTitle></CardHeader>
  <CardContent>
    <Badge variant="secondary">Mode A</Badge>
    <Button size="sm">Chạy backtest</Button>
  </CardContent>
</Card>
```

## Conventions
- Prefer `variant`/`size` props over custom inline styles.
- Extend with `class-variance-authority` variants; keep reusable pieces in `components/ui/`.
- Dark mode via `next-themes` or a `dark` class on `<html>`.
- Keep CSS variables as the single source of truth for colors.

## Custom registries (MagicUI, etc.)
Khai báo trong `components.json` của project (không phải `.cursor/`):
```json
{
  "registries": {
    "@magicui": "https://magicui.design/r/{name}.json"
  }
}
```
Dùng: `npx shadcn@latest add @magicui/marquee` · `npx shadcn@latest list @magicui`.
`@acme` trong ví dụ docs là namespace mẫu — chỉ dùng khi bạn có registry thật.

## References
- https://ui.shadcn.com/docs
- https://ui.shadcn.com/docs/installation
- https://ui.shadcn.com/docs/registry/namespace
- https://magicui.design/docs
