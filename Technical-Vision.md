Our technical vision describes the goals that we as the development team of onyx want to achieve as well as the boundaries we want to respect when developing onyx.

**Legend:**
- 🔮 vision
- 📜 rule

## Makro Architecture

- 📜 onyx is dependency free, except for a limited amount of peer- and dev-dependencies.
  - For peer-dependencies, we allow a wide range of versions
  - We use third-party dependencies sparingly. The need for each dependency must be well justified and documented in this wiki.
- 📜 We use native features as much as possibles. we accept some drawbacks this decision might bring.
- 📜 Frequently needed features are extracted into utils / composables

## Deliverables

- 🔮 onyx: the component library
  - Uses two release channels:
    - alpha: automatically released on each main merge
    - prod: after a sprint ends, needs manual approval.
- 🔮 onyx stylesheets (css files):
  1. Component styles: those will never change the style of global tags
  2. An the future, we may offer a global importable stylesheet with recommended styles, e.g. background color, a tag style etc.  
     Alternatively, a layout component (e.g. OnyxSpace) might be provided for this.
- 🔮 We provide custom linting rules for principles and best practices where needed.

## Way of working

- 📜 Every PR that affects the usage of our library must include a [changeset](https://github.com/changesets/changesets)
- 🔮 Every main merge is an alpha release

## Documentation

- 🔮 Everything we publish (features, packages, ...) must be documented
- 🔮 We provide an overview page which shows previews of all of our components on one page.
- 🔮 The docs explain everything the users need to know and do not expect implicit knowledge. E.g. all variants that components offer are described and when they are used.
- 🔮 We have a well understandable changelog which includes all relevant information on the usage of our packages.
- 🔮 Our docs support fuzzy/keyword search for finding components

## Component Interface

- 🔮 We provide translations for standard text inside components, e.g. OK / Cancel and allow to override them.
  - the languages we offer will start with EN/DE, adding further languages in the future via the community is a possibility.
- 🔮 We support common navigation patterns, e.g. keyboard shortcuts

## Typescript topics

- 📜 We always use types (not interfaces, not enums)
- 📜 We use strict undefined/null checks when implementing the onyx ecosystem

## Things the future might hold

The following points might be discussed when their use-case gets more concrete.
- Offer package with test-utils
- Measure the performance of components which contain a lot of content
