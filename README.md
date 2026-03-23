# nuxt-ui-star-rating

> **The missing star rating component for [NuxtUI](https://ui.nuxt.com).**

NuxtUI doesn't ship a rating/stars component. This fills that gap — fractional display, interactive v-model, five sizes, fully Tailwind-customizable.

---

## Features

- **Fractional values** — renders 3.7 out of 5 stars with pixel-accurate clipping
- **Interactive mode** — hover + click with `v-model` support
- **Read-only mode** — pass a static `:value` for display
- **5 sizes** — `xs`, `sm`, `md`, `lg`, `xl`
- **Tailwind-friendly** — override colors via class props
- **Accessible** — ARIA roles and keyboard navigation (Enter / Space)
- **Zero extra dependencies** — uses only `UIcon` from NuxtUI (`heroicons:star-20-solid`)

---

## Requirements

- Nuxt 3 / Nuxt 4
- [@nuxt/ui](https://ui.nuxt.com) installed and configured
- Heroicons available (included with NuxtUI by default)

---

## Installation

### Option A — Nuxt Layer (recommended)

Clone or add the repo as a submodule, then extend it in your `nuxt.config.ts`:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
    extends: [
        'path/to/nuxt-ui-star-rating',
    ],
})
```

`<StarRating>` is then auto-imported — no import statement needed.

---

### Option B — Copy the component

Copy [`components/StarRating.vue`](./components/StarRating.vue) directly into your project's `components/` folder. It will be auto-imported by Nuxt.

---

## Usage

### Read-only (display a rating)

```vue
<StarRating :value="3.7" />
```

```vue
<!-- With max stars and size -->
<StarRating :value="4.5" :max="5" size="lg" />
```

---

### Interactive (v-model)

```vue
<script setup lang="ts">
const rating = ref(0)
</script>

<template>
    <StarRating v-model="rating" :interactive="true" />
    <p>You rated: {{ rating }} / 5</p>
</template>
```

---

### Custom colors

```vue
<StarRating
    :value="4"
    filledColor="text-orange-400 dark:text-orange-300"
    emptyColor="text-slate-200 dark:text-slate-700"
/>
```

---

### All sizes

```vue
<StarRating :value="4" size="xs" />
<StarRating :value="4" size="sm" />
<StarRating :value="4" size="md" />  <!-- default -->
<StarRating :value="4" size="lg" />
<StarRating :value="4" size="xl" />
```

---

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `value` | `number` | `0` | Rating to display (read-only mode). Supports decimals. |
| `modelValue` | `number` | `0` | Bound value for interactive / v-model mode. |
| `max` | `number` | `5` | Maximum number of stars. |
| `size` | `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Star size. |
| `interactive` | `boolean` | `false` | Enables click and hover input. |
| `filledColor` | `string` | `'text-yellow-400 dark:text-yellow-500'` | TailwindCSS class for filled stars. |
| `emptyColor` | `string` | `'text-gray-200 dark:text-gray-600'` | TailwindCSS class for empty stars. |
| `ariaLabel` | `string` | `'Star rating'` | Accessible label for the star group. |

---

## Events

| Event | Payload | Description |
|---|---|---|
| `update:modelValue` | `number` | Emitted on star click (interactive mode). |

---

## How fractional rendering works

Each star is a fixed-size container. An empty star is always rendered as the background. A filled star is layered on top and its container is clipped to exactly `(fraction * 100)%` width. No SVG manipulation or gradients required.

```
star i = 4, value = 3.7
  filled clip width = (3.7 - 3) * 100% = 70%
```

---

## License

[MIT](./LICENSE) © [Chahine Brini](https://chahine-brini.com)
