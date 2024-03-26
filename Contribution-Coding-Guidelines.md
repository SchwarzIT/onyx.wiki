This document is directed at people that are developing **for** onyx.
It gives tips and guidelines on what should or must be considered when working with onyx.

## Components

### Density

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
  <div
    v-if="!props.skeleton"
    :class="['onyx-component', densityClass]"
  >
    <!-- your component code... -->
  </div>
  <!-- Some components might have multiple potential roots -->
  <div
    v-else
    class="onyx-component-skeleton"
    :class="densityClass"
  >
    <OnyxSkeleton />
  </div>
</template>
```

### CSS Layers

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