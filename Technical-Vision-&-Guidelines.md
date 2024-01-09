Our technical vision describes the goals that we as the development team of onyx want to achieve as well as the boundaries we want to respect when developing onyx.

**Legend:**

- 🔮 vision
- 📜 rule

## Makro Architecture

1. 📜 onyx is dependency free, except for a limited amount of peer- and dev-dependencies.  
   • For peer-dependencies, we allow a wide range of versions.  
   • We use third-party dependencies sparingly. The need for each dependency must be well justified and documented in this wiki.
1. 📜 We use native features as much as possibles. we accept some drawbacks this decision might bring.
1. 📜 Frequently needed features are extracted into utils / composables

## Deliverables

1. 🔮 onyx: the component library. Uses two release channels:  
   • alpha: automatically released on each main merge  
   • prod: after a sprint ends, release needs manual approval
1. 🔮 onyx stylesheets (css files):  
   • Component styles: those will never change the style of global tags.
   • An the future, we may offer a global importable stylesheet with recommended styles, e.g. background color, a tag style etc.  
    Alternatively, a layout component (e.g. OnyxSpace) might be provided for this.
1. 🔮 We provide custom linting rules for principles and best practices where needed.

## Way of Working

1. 📜 Every PR that affects the usage of our library must include a [changeset](https://github.com/changesets/changesets)
1. 🔮 Every main merge is an alpha release

## Documentation

1. 🔮 Everything we publish (features, packages, ...) must be documented
1. 🔮 We provide an overview page which shows previews of all of our components on one page.
1. 🔮 The docs explain everything the users need to know and do not expect implicit knowledge. E.g. all variants that components offer are described and when they are used.
1. 🔮 We have a well understandable changelog which includes all relevant information on the usage of our packages.
1. 🔮 Our docs support fuzzy/keyword search for finding components

## Usability

1. 🔮 The DX _(Developer Experience)_ of our users is our top priority
1. 🔮 We offer excellent typing support
1. 🔮 We only support modern technologies [(ES202x)](https://tc39.es/ecma262/)
1. 🔮 We only use Web APIs that have a ["Can I Use"](https://caniuse.com/) score of >X%
1. 📜 Onyx components work in all of the three big browsers: Chrome, Firefox and Safari

## Component Interface

1. 🔮 We provide translations for standard text inside components, e.g. OK / Cancel and allow to override them.
   • the languages we offer will start with EN/DE, adding further languages in the future via the community is a possibility.
1. 🔮 We support common navigation patterns, e.g. keyboard shortcuts

## A11y (Accessibility) Topics

1. 📜 We use [semantic HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
1. 📜 We keep the DOM tree as flat as possible
1. 📜 We follow [A11y best practices](https://www.w3.org/WAI/fundamentals/accessibility-principles/) (level AA)
1. 📜 We define aria relevant attributes as required  
   • e.g. an image component would have a required `alt` prop  
   • We offer an alternative `inaccessible` or `no-a11y` prop, e.g. for declaring decorative images

## Typescript Topics

1. 📜 We always use types (not interfaces, not enums)
1. 📜 We use strict undefined/null checks when implementing the onyx ecosystem

## CSS Topics

1. 📜 All class names are prefixed with `onyx-`
1. 📜 All CSS variables are prefixed with `--onyx-`
1. 📜 Instead of using `scoped`/`module` for `<style>`, we rely on meaningful class structures
   • we use [BEM](https://getbem.com/naming/) to provide semantic and structured class names
   • all styles related to a component are bundled inside one component class,  
   e.g. the component `OnyxInput` has one class `onyx-input` which bundles all styles of that component.
1. 📜 We don't use CSS `!important`
1. 📜 We define only as little style as needed.
   • Instead of copying figma styles, we evaluate what is needed.
1. 📜 Component styles are limited to the component internals.
   • We don't set opinionated margins on the components that define how they are spaced in the page layout.
1. 📜 We use flex for 1 dimensional layouts and grid for 2 dimensional layouts
1. 📜 We avoid to write styles on a parent component that decide on the style of children that will be placed in a slot.  
   **Exception: When the alternative would overcomplicate the interface, e.g. by requiring extra props.**
1. 📜 We prefer pseudo-classes over class names we set ourselves
1. 📜 We prefer styles that don't rely on `:not()`
1. 📜 We can use `::before` and `::after` for styling
1. 📜 We use `rem` for **everything**. This includes borders, font-sizes, ...
1. 📜 We don't infer the device type by the window width.
1. 📜 We don't use shadow-dom

## Things the future might hold

The following points might be discussed when their use-case gets more concrete.

- Offer package with test-utils
- Measure the performance of components which contain a lot of content
- We provide SSR support / compatibility (nice to have)
- We use [progressive enhancement](https://developer.mozilla.org/de/docs/Glossary/Progressive_Enhancement) where possible
