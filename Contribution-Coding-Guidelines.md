This document is directed at people that are developing **for** onyx.
It gives tips and guidelines on what should or must be considered when working with onyx.

https://github.com/SchwarzIT/onyx/blob/5557bafb8261d652c323af2761f6ff0bd02aa0a7/package.json#L3


## Contribution Guide

When contributing to onyx, please respect the [Schwarz IT Code of Conduct](https://github.com/SchwarzIT/.github/blob/main/CODE_OF_CONDUCT.md) and our [technical vision/guidelines](https://github.com/SchwarzIT/onyx/wiki/Technical-Vision-&-Guidelines).

### 1. Prerequisites / Technical setup

- Use Node.js with version as defined in the [`.node-version`](https://github.com/SchwarzIT/onyx/blob/main/.node-version) file. We recommend using [fnm](https://github.com/Schniz/fnm) for managing your node versions
- Use pnpm with version as defined in the `packageManager` field of the [`package.json`](https://github.com/SchwarzIT/onyx/blob/main/package.json#L3)

### 2. Recommended IDE Setup

[VSCode](https://code.visualstudio.com) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar).

### 3. Creating a Pull Request

Pull Requests are very welcome!
Please consider our [Technical Guidelines](https://github.com/SchwarzIT/onyx/wiki/Technical-Vision-&-Guidelines) when contributing to onyx.

1. You will need to [create a fork](https://github.com/SchwarzIT/onyx/fork) to commit and push your changes to.
2. When your changes affect the user, you need to [add a changeset](https://github.com/SchwarzIT/onyx/blob/main/.changeset/README.md).
3. Then [create a PR](https://github.com/SchwarzIT/onyx/compare) to merge your changes back into our repository.

When your PR gets accepted, you can expect an alpha release immediately after it is merged. Production releases are planned to be published every 2 weeks after the release of 1.0.0.

### 4. Scripts

#### 4.1 Monorepo root

The following scripts are available inside the monorepo root:

- **Install dependencies**
  ```sh
  pnpm install
  ```
- **Lint with [ESLint](https://eslint.org)**
  ```sh
  pnpm run lint:fix:all
  ```
- **Format with [Prettier](https://prettier.io)**
  ```sh
  pnpm run format:all
  ```

---

#### 4.2 onyx

The following scripts are available inside [`https://github.com/SchwarzIT/onyx/tree/main/packages/sit-onyx`](packages/sit-onyx):

- **Type-Check, Compile and Minify for Production**
  ```sh
  pnpm run build
  ```
- **Run Storybook in dev mode**
  ```sh
  pnpm run dev
  ```
- **Build Storybook**
  ```sh
  pnpm run build:storybook
  ```
- **Preview Storybook (prod mode)**
  The Storybook build command needs to be run first.
  ```sh
  pnpm run preview
  ```
- **Run Unit Tests with [Vitest](https://vitest.dev)**
  ```sh
  pnpm run test
  ## Runs unit tests with coverage
  pnpm run test:coverage
  ```
- **Run component tests with [Playwright](https://playwright.dev)**
  ```sh
  ## Runs the component tests
  pnpm run test:components
  ## Runs the tests only on Chromium
  pnpm run test:components --project=chromium
  ## Runs the tests of a specific file
  pnpm run test:components tests/example.ct.ts
  ## Runs the tests in debug mode
  pnpm run test:components --debug
  ```

> _Info: Screenshot tests will only be performed in our Workflows to ensure consistency of the resulting images which vary on different operating systems. You can use [this Workflow](https://github.com/SchwarzIT/onyx/actions/workflows/playwright-screenshots.yml) to update the screenshots._

---

#### 4.3 Documentation

The following scripts are available inside [`https://github.com/SchwarzIT/onyx/tree/main/apps/docs`](apps/docs):

- **Build**
  ```sh
  pnpm run build
  ```
- **Run in dev mode**
  ```sh
  pnpm run dev
  ```
- **Preview (prod mode)**
  The build command needs to be run first.
  ```sh
  pnpm run preview
  ```

---

## Developing Components

### Include Density

Density defines the amount of vertical white-space.

Components that support density, offer three density levels:

- `compact`: 2rem
- `default`: 2.5rem
- `cozy`: 3rem

#### Usage

The density is set by the user for the whole app, part of the app or a single component using the following CSS classes:

- `onyx-density-compact`
- `onyx-density-default`
- `onyx-density-cozy`

`onyx-density-default` is the implicit default for all components.

For convenience, the respective components also allow setting the density level via a `density` property.
This will set the density class on the component accordingly:

```html
<OnyxComponent density="compact" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-compact" />

<OnyxComponent density="default" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-default" />

<OnyxComponent density="cozy" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-cozy" />
```

#### Implementing

All density levels must be implemented.
They must be implemented only using CSS (_SASS_).
You should make use of [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) to avoid redefining selectors.

Make use of the provided `--onyx-density` custom property and the _density_ mixins:

```scss
@use "@/styles/density.scss";

// component root class(es)
.onyx-component,
.onyx-component-skeleton {
  // `--onyx-density` is set by the density classes to the appropriate density height of 2, 2.5 or 3rem.
  --onyx-component-height: var(--onyx-density);

  @include density.compact {
    // define the compact values as required
    --onyx-component-margin: var(--onyx-spacing-sm) 0;
  }

  @include density.default {
    // define the default values as required
    // these will be the defaults, even when no density is set
    --onyx-component-margin: var(--onyx-spacing-md) 0;
  }

  @include density.cozy {
    // define the cozy values as required
    --onyx-component-margin: var(--onyx-spacing-lg) 0;
  }
}

.onyx-component {
  height: var(--onyx-component-height);
  margin: var(--onyx-component-margin);
}
```

See also: [`packages/sit-onyx/src/styles/density.scss`](https://github.com/SchwarzIT/onyx/blob/main/packages/sit-onyx/src/styles/density.scss)

Components which support density must also support setting the density via a prop.
Extend your prop type with the `DensityProp`:

```ts
import type { DensityProp } from "../../styles/density";

export type ComponentProps = DensityProp & {
  // ... your props
};
```

And set the density class on your component root(s) using the available composable:

```html
<script>
  import { useDensity } from "../../composables/density";

  const props = defineProps</** ... */>()

  const { densityClass } = useDensity(props);
</script>
<template>
  <div v-if="!props.skeleton" :class="['onyx-component', densityClass]">
    <!-- your component code... -->
  </div>
  <!-- Some components might have multiple potential roots -->
  <div v-else class="onyx-component-skeleton" :class="densityClass">
    <OnyxSkeleton />
  </div>
</template>
```

### Include CSS Layers

We make use of [Cascade Layers](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Cascade_layers) to simplify how different style sources cascade.
By putting all our styles into layers they can also be easily overwritten by users.

You must make use of the `layers.component` mixin.
The mixin will normalize styles for this class and it's children.
The scoped rules will be applied in the `onyx.component` layer.

```scss
@use "../../styles/mixins/layers.scss";

.onyx-component {
  @include layers.component() {
    /** styles will be normalized for the parent and it's children */
    /** your component styles, which will be in the "onyx.component" layer */
  }
}
```