# Coding Guidelines 👩‍💻

This document is directed at people that are developing **for** Onyx.
It gives tips and guidelines on what should or must be considered when working with Onyx.

## Components

### Density

Density defines the amount of vertical white-space.

Components that support density, offer three density levels:
- `default`
- `compact`
- `cozy`

#### Usage

The density is set by the user for the whole app, part of the app or a single component using the following CSS classes:
- `onyx-density-compact`
- `onyx-density-default`
- `onyx-density-cozy`

`onyx-density-default` is the implicit default for all components.

For convenience, the respective components also allow setting the density level via a `density` property.
This will set the density class on the component accordingly:

```html
<OnyxComponent density="default" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-default" />

<OnyxComponent density="compact" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-compact" />

<OnyxComponent density="cozy" />
<!-- is equivalent to -->
<OnyxComponent class="onyx-density-cozy" />
```

#### Implementing

All density levels must be implemented.
They must be implemented only using CSS (*SASS*).
You should make use of [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties).

Make use of the _density_ mixins:

```scss
@use "../../styles/density.scss";

// component root class(es)
.onyx-component,
.onyx-component-skeleton {
  @include density.compact {
    // define the compact values as required
    --onyx-component-height: var(--onyx-spacing-sm);
  }

  @include density.default {
    // define the default values as required
    // these will be the defaults, even when no density is set
    --onyx-component-height: var(--onyx-spacing-md);
  }

  @include density.cozy {
    // define the cozy values as required
    --onyx-component-height: var(--onyx-spacing-lg);
  }
}

.onyx-component {
  height: var(--onyx-component-height)
}
```

See `packages/sit-onyx/src/styles/density.scss`.