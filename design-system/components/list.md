---
id: design-system.component.list
collection: design-system
type: component
title: List
summary: List Group composes full-width List Items for static content, actions, or visible selection.
knowledge_state: verified
document_maturity: draft
owner: Design System team
source_figma: https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26243-670
source_node: 26243:670
related:
  - design-system.component.choice-group
  - design-system.component.radio
  - design-system.component.checkbox
  - design-system.component.select
  - design-system.reference.component-mapping
  - design-system.accessibility.keyboard-navigation
  - design-system.accessibility.forms
---

# List

> **Design handoff for review.** The live Figma masters establish the visual model below. Owner approval of this document, library distribution and runtime implementation remain unverified.

## Purpose

List Group arranges variable-length, full-width List Items vertically. Use it for readable rows with optional supporting content, including question-by-question answers. Each item owns its visual state; the group owns layout and group-level feedback.

## Use / Avoid

- Use **Default** for information that has no row action.
- Use **Action** for an explicit row action or navigation. A trailing icon can communicate the destination or affordance.
- Use **Selectable** for persistent choices that should remain visible. Choose single or multiple selection in the consuming product contract.
- Use [Choice Group](choice-group.md) for compact, horizontally arranged Selectable Chips. Use [Radio](radio.md) or [Checkbox](checkbox.md) groups when conventional control anatomy is the primary interaction. Use [Select](select.md) when a collapsed option picker is appropriate.
- Use [Menu](menu.md) for a temporary command surface and [Data Table](table.md) for structured records requiring tabular comparison.

## Composition and content

- Three item families share a required Label and optional supporting text and leading icon. Default and Action also allow trailing icon and trailing info. Selectable uses a selection indicator on the logical trailing edge of the RTL presentation (visual left).
- List Group is a shared container with an editable Items slot. Add, remove and reorder items manually in Figma. Keep the item family and selection semantics consistent within a group.
- Use concise, meaningful labels. Allow labels and supporting text to wrap and the row to grow; preserve the full answer at narrow widths. Do not truncate screening answers.
- The item fills the available width. The live design uses a 48 px minimum row height and token-based spacing. The group controls vertical spacing and the label/feedback relationship.
- The Figma design is RTL-first. Follow logical start/end for text and icons in other directions; preserve the logical item and reading order.

## Item behavior and visual states

| Family | Contract |
|---|---|
| Default | Static; no hover, press, focus or selected behavior. |
| Action | Default, Hover, Active, Focus and Disabled visuals. The consuming product supplies the action or destination. |
| Selectable | Selected is independent of interaction State. Default, Hover, Active, Focus and Disabled visuals exist for selected and unselected items. |

- Selectable supports Check, Radio and Checkbox indicators through the nested indicator source. Check appears only when selected; Radio and Checkbox also show their unselected affordance. An indicator's appearance does not determine the selection cardinality.
- The selected design uses accent-muted surface, accent line and foreground, a 2 px border and 12 px radius. The unselected design uses the muted surface and 6 px radius. Selected is distinguishable by the indicator and border as well as color.
- Leading icon color follows the existing semantic foreground for the state, including accent for selected and disabled for disabled. Use shared semantic tokens and spacing/radius variables.
- Focus is independent of Selected and uses the shared `Focus/Default` effect. Disabled items do not activate.
- The Figma Selectable prototype toggles Selected on click and demonstrates hover. It does not enforce group cardinality, keyboard focus or product navigation. Active and Focus are available as authored states.

## Group feedback and selection

List Group has Default, Error and Warning presentation. The optional group label and Required marker follow the shared field-label treatment. Default may show Helper; Error and Warning replace Helper with the corresponding group message. A visual Required marker does not enforce validation.

- **Single:** at most one item is selected. Whether empty is allowed and when a required value is validated belong to the product. A selected radio value does not toggle off simply because the Figma demo does.
- **Multiple:** items can be selected independently. Changing one item does not clear others.
- The product owns selection persistence, validation timing and any transition to the next screening question. If activation changes context, inform the user beforehand and manage focus and announcements predictably.

## Accessibility

Use native semantics where possible. Default rows remain readable content and do not enter the tab order. Action rows use an appropriate button or link according to the operation. Selectable groups need an accessible group name and individual labels, with radio-like semantics for single choice and checkbox-like semantics for multiple choice. The visual Check indicator alone does not establish a role.

- Keep keyboard operation and visible focus available. Use the native radio/checkbox keyboard behavior when applicable; if a custom composite is necessary, specify and test its keyboard/focus model.
- Expose selected/checked, disabled and required state programmatically. Associate helper and validation text with the group and announce relevant changes without relying on color.
- Treat decorative icons as redundant to the label. Verify touch targets, text wrapping, RTL/mixed-script order and screen-reader output in the actual consuming flow.
- Test focus after any automatic advance and announce the new question. Follow [Accessible Forms](../../accessibility/forms.md), [Keyboard Navigation](../../accessibility/keyboard-navigation.md) and [Focus Management](../../accessibility/focus-management.md).

## Live references

- [List documentation and Playground](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26243-670) — `26243:670`.
- [List Item / Default](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26228-4419) — `26228:4419`.
- [List Item / Action](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26228-4420) — `26228:4420`.
- [List Item / Selectable](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26228-411) — `26228:411`.
- [List Group](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=26228-36) — `26228:36`.

## Known gaps

The owning runtime package, API, Storybook story, Code Connect mapping and implementation tests are unregistered or unverified. Figma properties and prototype links do not establish runtime semantics or test conformance. Verify single/multiple behavior, keyboard operation, touch, focus, validation and screen-reader announcements in the implemented flow. Library publication and independent consumer insertion remain unverified.
