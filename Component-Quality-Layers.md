This document describes which facets are to be considered when creating components in onyx.

**Legend:**

|     | Name | Description     |
| --- | ---- | --------------- |
| 🧑‍🎨  | UX   | UX perspective  |
| 🧑‍💻  | DEV  | Dev perspective |

## 📝 Essential for concept handover

- 🧑‍🎨 Defined responsive behavior for all breakpoints
- 🧑‍🎨 Defined architectural structure of component
- 🧑‍🎨 Neutral color theme is used
- 🧑‍🎨 Defined density behavior: compact, default, cozy
- 🧑‍🎨🧑‍💻 Defined slots and functions
- 🧑‍🎨🧑‍💻 Defined states: hover / disabled / active /...
- 🧑‍🎨🧑‍💻 Component design fits our principles
- 🧑‍🎨🧑‍💻 Design tokens are used
- 🧑‍💻 Considers darkmode / lightmode
- 🧑‍💻 Defined basic layout in figma design
- 🧑‍💻 Market research / internal experience exchange was performed
- 🧑‍💻 Component API fits our [technical guidelines](https://github.com/SchwarzIT/onyx/wiki/Technical-Vision-&-Guidelines)

## 🌱 Essential for MVP component release

- 🧑‍🎨 Defined keyboard interactivity
- 🧑‍🎨 Other light + dark color themes are applied
- 🧑‍🎨 Provided textual documentation + property description (in Storybook)
- 🧑‍🎨 Classification into component groups
- 🧑‍🎨 Functional figma component is created in Library
- 🧑‍🎨 UX approval of coded component
- 🧑‍🎨🧑‍💻 A11y level A / barrier free
- 🧑‍🎨🧑‍💻 DEV + UX aligned the naming
- 🧑‍💻 Verify keyboard interactivity
- 🧑‍💻 Prime behavior covered by playwright
- 🧑‍💻 Screenshot tests (dark + light) were created
- 🧑‍💻 Component is fully documented (props, slots, ...) in Storybook
- 🧑‍💻 Used clean SCSS naming (BEM)
- 🧑‍💻 Verified HTML standards (tag names, prop names, behavior, ...)
- 🧑‍💻 Used clean code

## 🌳 Final expansion stage of a component

- 🧑‍🎨 Figma library clean-up + sorting
- 🧑‍🎨 Provided images and visualization inside documentation
- 🧑‍🎨 Created tags for components
- 🧑‍🎨 Special packages for special use-cases (e.g. gloves optimized)
- 🧑‍🎨 Documentation of patterns (cooperation between multiple components)
- 🧑‍🎨 All variations of a component are defined
- 🧑‍🎨🧑‍💻 Component fulfills least a11y level AA
- 🧑‍💻 Provide touchscreen support (tested in dev-tools)
- 🧑‍💻 Mobile breakpoint optimized
- 🧑‍💻 Verified behavior for the WAWI
- 🧑‍💻 Implemented all density specialties _(e.g. cozy for glove usage or compact for very small screens)_
