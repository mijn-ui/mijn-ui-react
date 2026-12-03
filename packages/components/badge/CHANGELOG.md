# @mijn-ui-react/badge

## 0.7.0

### Minor Changes

- 7ffd7f3: Move to tailwind-variants v4, and use its class merging everywhere.
  
  - The `tailwind-variants` peer dependency is now `^4.0.0`.
  - `tailwind-merge` is no longer a peer dependency. `cn` now merges classes with tailwind-variants' own engine, so an app ships one merge engine instead of two. `cn` gives the same result for every class mijn-ui uses. One difference for arbitrary font values without a label: they now follow Tailwind 4, so `font-[Inter]` is a font family and `font-[700]` a weight.
  - Components now require `@mijn-ui/react-core` `^0.7.0`.
  - `extendVariants` no longer accepts `twMergeConfig`, and throws if it is given one.
  
  **Migration**
  
  1. Run `pnpm add tailwind-variants@^4`. Until you do, pnpm warns about an unmet peer dependency.
  2. If your app doesn't import `tailwind-merge` itself, you can remove it. If it does, either keep it (your app then ships two merge engines) or alias it to `tailwind-variants` as the upstream guide describes.
  3. If your app has its own `tv()` recipes, check them against the [tailwind-variants v3 → v4 guide](https://github.com/heroui-inc/tailwind-variants/blob/main/.docs/migrations/v3-to-v4.md). The changes most likely to matter:
     - `twMergeConfig` must be imported from `tailwind-variants/config`. Passing it through the default import throws when the recipe is defined.
     - Unknown keys in `variants`, `compoundVariants`, `defaultVariants` and slot names are now compile errors.
     - An empty class list returns `""` instead of `undefined`. This applies to `tv()`, `cn()`, `cx()` and mijn-ui's exported `*Styles` recipes.
     - `cn("a", 0)` from tailwind-variants now returns `"a"`.

## 0.6.1

### Patch Changes

- e7050f8: Republished through npm trusted publishing from the GitHub `npm` environment. No code changes. This first publish validates the new trusted-publisher setting on every package.

## 0.6.0

### Minor Changes

- 4538a8a: Badge renders inline, gains `asChild`, and loses its button-like states.
  - **`asChild`** (new): renders the badge's styling onto its only child instead
    of its own element — `<Badge asChild><a href="…">INV-42</a></Badge>`.
  - **Inline by default.** The badge is now a `<span>` with `inline-flex`
    instead of a `<div>` with `flex`, so it can sit inside a sentence, a `<p>`
    or a `<button>` without invalid nesting. Inside a flex or grid container
    the browser blockifies `inline-flex` to `flex`, so badges in a row look
    exactly as before. What changes: **a badge on its own in a block container
    no longer stretches to the full width** — it shrinks to its content. Add
    `className="flex"` (or `w-full`) where the old stretch was wanted.
  - **No hover, press or disabled states.** Every variant carried button-style
    `hover:` and `active:` colour changes (some swapped to the solid colour on
    hover), so a static label looked clickable. They are gone; the
    `focus-visible` ring stays, for `asChild` links.
  - `BadgeProps` is now based on `ComponentPropsWithRef<"span">` (it was
    `HTMLAttributes<HTMLDivElement>`), so a `ref` is accepted and typed.

### Patch Changes

- 7978b2c: Components that draw a border now name its colour (`border-outline-default`)
  instead of relying on the `* { border-color }` rule in `theme.css`'s base
  layer: Button (`default` variant, `filled` + `default`, `outlined` +
  `default`), Badge (the same three plus `modern` + `default`), Input
  (`default` and `underline`), Textarea, Tabs (trigger underline), Pagination
  (current page), Calendar (previous / next month buttons) and Accordion
  (`outline` items, `solid` frame and dividers; the `solid` divider class was
  misspelt `divide-y-outline-default` and generated nothing).

  With `theme.css`'s base rule in place nothing looks different. Apps that
  load the components without that rule used to get Tailwind v4's
  `currentColor` borders (dark text-coloured outlines) on these components,
  and apps whose own base rule sets a different border colour used to have it
  show through on them; both now get the theme's `outline-default`.

- c17e9a0: The focus ring no longer leaves a dark band around controls on raised
  surfaces in dark mode.

  It was a box-shadow ring with a 2px `ring-offset-bg-default` gap: a band
  painted in the page background colour, so a focused button or input inside a
  card, popover or dialog (`bg-default-alt`) got a near-black ring between
  itself and the brand ring. The ring is now an outline from a new
  `mijn-focus-ring` utility in `theme.css`: same geometry (2px wide, 2px away
  from the control), same colours, but the gap is transparent and shows
  whatever surface the control is on.

  Used by Button, Badge, Input, Textarea, Select (trigger), Slider (thumb),
  Radio Group (item), Pagination, Calendar (navigation and day buttons), and the
  close / action buttons of Dialog, Alert Dialog and Popover.

  What you may notice:
  - **Dark mode, raised surfaces**: the black band around focused controls is
    gone. On the page background nothing changes.
  - **Light mode on a tinted surface** (e.g. `bg-bg-secondary`): the gap shows
    the tint instead of a white band.
  - **Forced-colours / Windows High Contrast**: the ring is now visible (browsers
    drop box-shadow there, not outlines).
  - **className overrides**: the ring colour still follows `focus-visible:ring-*`
    colour classes. `focus-visible:ring-offset-*` and `focus-visible:ring-0` no
    longer affect these components; use `focus-visible:outline-none` to remove
    the ring.

  Use `focus-visible:mijn-focus-ring` on your own controls to match.

- b948a13: Require `@mijn-ui/react-core` `^0.6.0` (was `^0.5.0`). The components now
  read the `--mijn-radius-*` / `--mijn-shadow-*` tokens and the
  `mijn-focus-ring` utility, which only `theme.css` from 0.6 defines; with an
  older `theme.css` they would lose their corner radius, shadow and focus ring.
- 1025439: `theme.css` no longer redefines Tailwind's own radius and shadow scales.
  Importing it used to change `rounded-xs` … `rounded-2xl` and `shadow-xs` …
  `shadow-2xl` across your whole app, not just inside Mijn UI components.

  Mijn UI's scale now lives under its own names, `--mijn-radius-{2xs,xs,sm,base,lg,xl,2xl}`
  and `--mijn-shadow-{xs,sm,md,lg,xl,2xl,3xl}`, with the same values as before.
  Components use them as `rounded-(--mijn-radius-lg)` /
  `shadow-(--mijn-shadow-sm)`, a form tailwind-merge resolves against a
  `rounded-*` / `shadow-*` you pass in `className`, so **Mijn UI components look
  exactly as they did**. Override the `--mijn-*` tokens in your `@theme` to
  re-shape every component at once.

  **What changes in your own code** (classes you write yourself, which now get
  Tailwind's defaults again):

  | Class         | Before (Mijn UI)                             | Now (Tailwind default)                                    |
  | ------------- | -------------------------------------------- | --------------------------------------------------------- |
  | `rounded-xs`  | 4px                                          | 2px                                                       |
  | `rounded-sm`  | 6px                                          | 4px                                                       |
  | `rounded-lg`  | 12px                                         | 8px                                                       |
  | `rounded-xl`  | 16px                                         | 12px                                                      |
  | `rounded-2xl` | 20px                                         | 16px                                                      |
  | `shadow-xs`   | `0 1px 2px` slate 5%                         | `0 1px 2px 0` black 5% (same shape)                       |
  | `shadow-sm`   | `0 1px 3px` slate 10%, `0 1px 2px` slate 6%  | `0 1px 3px 0` black 10%, `0 1px 2px -1px` black 10%       |
  | `shadow-md`   | `0 4px 8px` slate 10%, `0 2px 4px` slate 6%  | `0 4px 6px -1px` black 10%, `0 2px 4px -2px` black 10%    |
  | `shadow-lg`   | `0 12px 16px` slate 8%, `0 4px 6px` slate 3% | `0 10px 15px -3px` black 10%, `0 4px 6px -4px` black 10%  |
  | `shadow-xl`   | `0 20px 24px` slate 8%, `0 8px 8px` slate 3% | `0 20px 25px -5px` black 10%, `0 8px 10px -6px` black 10% |
  | `shadow-2xl`  | `0 24px 48px` slate 18%                      | `0 25px 50px -12px` black 25%                             |

  Unchanged: `rounded-md`, `rounded-3xl` and bare `rounded` / `shadow`, which
  Mijn UI never redefined, and `rounded-2xs`, `rounded-base` and `shadow-3xl`,
  which Tailwind does not have and `theme.css` still adds. `rounded-full` is
  Tailwind's own again (`calc(infinity * 1px)` instead of `9999px`; still fully
  round).

  To keep the old values in your own code, put them back in your `@theme`
  (Mijn UI components are not affected either way):

  ```css
  @theme {
    --radius-xs: 0.25rem;
    --radius-sm: 0.375rem;
    --radius-lg: 0.75rem;
    --radius-xl: 1rem;
    --radius-2xl: 1.25rem;
    --shadow-xs: 0 1px 2px rgba(16, 24, 40, 0.05);
    --shadow-sm:
      0 1px 3px rgba(16, 24, 40, 0.1), 0 1px 2px rgba(16, 24, 40, 0.06);
    --shadow-md:
      0 4px 8px rgba(16, 24, 40, 0.1), 0 2px 4px rgba(16, 24, 40, 0.06);
    --shadow-lg:
      0 12px 16px rgba(16, 24, 40, 0.08), 0 4px 6px rgba(16, 24, 40, 0.03);
    --shadow-xl:
      0 20px 24px rgba(16, 24, 40, 0.08), 0 8px 8px rgba(16, 24, 40, 0.03);
    --shadow-2xl: 0 24px 48px rgba(16, 24, 40, 0.18);
  }
  ```

  To match a Mijn UI component in your own markup, use the namespaced tokens:
  `rounded-(--mijn-radius-lg) shadow-(--mijn-shadow-sm)`.

## 0.5.0

### Minor Changes

- 19ac9d1: Align components with Figma design system and add new components
  - **accordion**: add `size` variant (sm/md/lg); rename `default` → `outline`, `contained` → `solid`/`plain`
  - **badge**: add Figma-aligned variants (`solid`, `tonal`, `modern`); add `pill` radius
  - **button**: add Figma-aligned composite variants (`default`, `brand`, `error` and their `-plain`/`-outline` forms); add `default` size
  - **input**: add `size` variant (`default`/`lg`); add `aria-invalid` border/ring styling
  - **breadcrumb**: new component
  - **toast**: new component

## 0.4.5

### Patch Changes

- 58a2391: Add badge size variants

## 0.4.4

### Patch Changes

- 87cddd9: Add default color variant

## 0.4.3

### Patch Changes

- c3692d0: Modify and more variants

## 0.4.2

### Patch Changes

- feb210a: add data slot prop

## 0.4.1

### Patch Changes

- 910e03f: update dependencies

## 0.4.0

### Minor Changes

- 3cb12cf: Fix class merging issuing

## 0.3.0

### Minor Changes

- a9b1337: Tailwind v4 integration and reorganize packages theme structure

## 0.2.0

### Minor Changes

- 30f66d5: Integrate new design

## 0.1.0

### Minor Changes

- 284b531: Beta Release

## 0.0.17

### Patch Changes

- Updated dependencies [1bcaa59]
  - @mijn-ui/react-theme@0.0.13
  - @mijn-ui/react-core@0.0.8

## 0.0.16

### Patch Changes

- b9b775f: Export types and hooks

## 0.0.15

### Patch Changes

- Updated dependencies [562f35f]
  - @mijn-ui/react-theme@0.0.12
  - @mijn-ui/react-core@0.0.7

## 0.0.14

### Patch Changes

- Updated dependencies [32b1f0a]
  - @mijn-ui/react-theme@0.0.11
  - @mijn-ui/react-core@0.0.6

## 0.0.13

### Patch Changes

- Updated dependencies [a7594eb]
- Updated dependencies [6777e35]
  - @mijn-ui/react-core@0.0.5
  - @mijn-ui/react-theme@0.0.10

## 0.0.12

### Patch Changes

- 3a9d89e: Update peer dependencies

## 0.0.11

### Patch Changes

- 7b1ba9f: Update imports
- 9ffa4c1: Beta release.
- Updated dependencies [9ffa4c1]
- Updated dependencies [7b1ba9f]
- Updated dependencies [4256d76]
  - @mijn-ui/react-utilities@0.0.9
  - @mijn-ui/react-theme@0.0.9
  - @mijn-ui/react-core@0.0.4

## 0.0.10

### Patch Changes

- 696a2e3: Add classNames support.
- Updated dependencies [d32f792]
  - @mijn-ui/react-theme@0.0.8

## 0.0.9

### Patch Changes

- f524463: Update peer dependendicies.
- Updated dependencies [f524463]
  - @mijn-ui/react-core@0.0.3

## 0.0.8

### Patch Changes

- ab36c61: extract core functionalities from utils.
- Updated dependencies [d8a420b]
- Updated dependencies [ab36c61]
- Updated dependencies [82b681d]
  - @mijn-ui/react-core@0.0.2
  - @mijn-ui/react-utilities@0.0.8
  - @mijn-ui/react-theme@0.0.7

## 0.0.7

### Patch Changes

- f9ad1d5: Replace badge style with theme package's style
- Updated dependencies [9444ec9]
- Updated dependencies [add6e87]
- Updated dependencies [88d96e8]
- Updated dependencies [d961021]
- Updated dependencies [49f9bf7]
- Updated dependencies [fd30e1a]
- Updated dependencies [92be87c]
- Updated dependencies [2b64600]
- Updated dependencies [9fe766a]
- Updated dependencies [2595897]
- Updated dependencies [0131172]
  - @mijn-ui/react-utilities@0.0.7
  - @mijn-ui/react-theme@0.0.6

## 0.0.6

### Patch Changes

- 4ff5f86: Add ReadMeFile and keywords
- Updated dependencies [4ff5f86]
  - @mijn-ui/react-utilities@0.0.6

## 0.0.5

### Patch Changes

- 73a2336: Update theme variable name `neutral` to `muted` which is conflicting with the tailwind neutral color utilities
- Updated dependencies [73a2336]
  - @mijn-ui/react-utilities@0.0.5

## 0.0.4

### Patch Changes

- 4bc34e6: Fix release source files doesn't get included issues.
- Updated dependencies [4bc34e6]
  - @mijn-ui/react-utilities@0.0.4

## 0.0.3

### Patch Changes

- cbc483f: Rename packages
- Updated dependencies [cbc483f]
  - @mijn-ui/react-utilities@0.0.3

## 0.0.2

### Patch Changes

- Updated dependencies [62a87c2]
- Updated dependencies [6765e19]
  - @mijn-ui-react/utilities@0.0.2
