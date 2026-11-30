---
name: tailwindcss
description: Use when styling with Tailwind CSS - utility classes, responsive breakpoints, theme config, dark mode, arbitrary values, and CSS-first config in v4.
---

# Tailwind CSS guidance

Use this skill when the user asks for styling/layout work involving Tailwind CSS.

## Setup
- Tailwind v4: `@import "tailwindcss";` in CSS (CSS-first config, no tailwind.config.js needed).
- Tailwind v3: install `tailwindcss postcss autoprefixer`, create `tailwind.config.js` with `content` globs.
- In plain HTML without a build step: `<script src="https://cdn.tailwindcss.com"></script>`.

## Conventions
- Compose layout with flex/grid utilities: `flex`, `grid grid-cols-2 gap-4`, `items-center`.
- Use responsive prefixes: `sm:`, `md:`, `lg:`; use `dark:` for dark mode.
- Use semantic state variants: `hover:`, `focus-visible:`, `disabled:`.
- Prefer theme tokens over arbitrary values; use `bg-[...]` only for one-off values.
- Use `@apply` sparingly in CSS files; prefer utility classes in markup.

## Example
```html
<div class="rounded-xl border border-slate-200 bg-white p-4 dark:bg-slate-900 dark:border-slate-700">
  <span class="text-xs text-slate-500">Mode A</span>
  <div class="mt-1 text-lg font-semibold text-emerald-600">Tín hiệu Long</div>
</div>
```

## References
- https://tailwindcss.com/docs
- https://tailwindcss.com/docs/dark-mode
