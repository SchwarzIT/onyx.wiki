The definitions described in this document are guidelines for working with tickets in the onyx team.

**Legend:**

| Name | Description                                                                 |
| ---- | --------------------------------------------------------------------------- |
| DoR  | Describes when a ticket has enough information so the work on it can start. |
| DoD  | Describes when a ticket is considered to be completed.                      |

## Definition of Ready (DoR)

For a **component** ticket to be considered **ready**, it must fulfill the following aspects:

- The design is linked
- The acceptance criteria are defined <br>
  _=> AC has specific steps/interactions defined_
- Dependencies are defined and completed
- Implementation details are noted
- Comparable implementations are linked
- Matching ARIA patterns are linked, if applicable
- No open questions and ToDos
- Ticket was estimated

## Definition of Done (DoD)

For a **component** ticket to be considered **done**, it must fulfill the following aspects:

- The acceptance criteria are fulfilled
- The features are covered by component tests <br>
  _=> Screenshot tests are updated_
- Known open points are either fixed or a ticket was created
- The onyx version was updated and the documentation is deployed <br>
  _=> Docs were approved by a Dev_
- StoryBook can show the feature <br>
  _=> SB was approved by a Designer_
- Our [guidelines](https://github.com/SchwarzIT/onyx/wiki/Technical-Vision-&-Guidelines) were followed
