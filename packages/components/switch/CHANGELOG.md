# @mijn-ui-react/switch

## 0.5.0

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

## 0.4.6

### Patch Changes

- e7050f8: Republished through npm trusted publishing from the GitHub `npm` environment. No code changes. This first publish validates the new trusted-publisher setting on every package.

## 0.4.5

### Patch Changes

- 071215f: Align every `@radix-ui/*` dependency on one release set (the 2026-10-12 set:
  Dialog 1.3.1, AlertDialog 1.2.1, Popover 1.3.1, Select 2.4.1, DropdownMenu
  2.2.1, Tooltip 1.4.1, Tabs 1.2.1, RadioGroup 1.5.1, ...).

  The packages declared floors from different Radix lines (`^1.1.x` for most,
  `^1.2.12` for Tooltip, `^1.3.8` for SegmentedControl's RadioGroup), and Radix
  pins its internal packages exactly. An app could therefore end up with
  `@radix-ui/react-alert-dialog@1.2.1` (which pins `react-dialog@1.3.1`) next
  to a locked `react-dialog@1.1.x`, i.e. two copies of DismissableLayer and
  FocusScope and two independent layer stacks: a Select or DropdownMenu opened
  inside a Dialog could close the Dialog. With every floor raised to the same
  set, `@mijn-ui/react` now installs exactly one copy of each Radix internal.

  If your app also depends on `@radix-ui/*` packages directly, update them to
  the same set (or run `npm dedupe` / `pnpm dedupe`), otherwise you can still
  end up with two copies.

- c7459f4: Fix the disabled switch swallowing hover, and the thumb disappearing in dark
  mode.
  - **Disabled**: `disabled:pointer-events-none` meant a disabled switch never
    received hover, so a `title` explaining why it is disabled never showed. It
    now uses `disabled:cursor-not-allowed` instead. **A disabled switch shows a
    not-allowed cursor and its `title` tooltip on hover**; it still cannot be
    toggled (the native `disabled` attribute does that).
  - **Dark mode**: the unchecked thumb was `bg-default`, which in dark mode is
    near-black — about the darkness of the unchecked track (contrast ~1.3:1),
    and the shadow that sets it off in light mode is invisible on a dark page.
    Under `.dark` the unchecked thumb is now `fg-default` (white), ~15:1 against
    the track. Light mode and the checked thumb are unchanged. The override keys
    off a `.dark` ancestor, the same class theme.css switches its tokens on.
  - The focus ring is now the theme's `mijn-focus-ring` (a 2px brand outline with
    a transparent gap, as every control in 0.8), and the thumb's shadow reads
    `--mijn-shadow-sm` (same value as before).

- b948a13: Require `@mijn-ui/react-core` `^0.6.0` (was `^0.5.0`). The components now
  read the `--mijn-radius-*` / `--mijn-shadow-*` tokens and the
  `mijn-focus-ring` utility, which only `theme.css` from 0.6 defines; with an
  older `theme.css` they would lose their corner radius, shadow and focus ring.

## 0.4.4

### Patch Changes

- 38a28af: Fix some styling issue

## 0.4.3

### Patch Changes

- feb210a: add data slot prop

## 0.4.2

### Patch Changes

- 2625e63: Fix switch component styling issue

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

- 2e00de6: Fix focus ring styles issues and refactor.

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

- 051449d: Replace styles with package's styles.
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

- 72c2762: Add switch package
- Updated dependencies [62a87c2]
- Updated dependencies [6765e19]
  - @mijn-ui-react/utilities@0.0.2
