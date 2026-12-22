---
id: design-system.component.tabs
collection: design-system
type: component
title: Tabs
summary: Tabs switch between peer content panels within the same context using one current tab.
knowledge_state: verified
document_maturity: reviewed
last_reviewed: '2026-10-14'
related:
  - design-system.component.content-switcher
  - design-system.reference.component-mapping
  - design-system.accessibility.keyboard-navigation
---

# Tabs

## Purpose

Tabs organize peer sections of related information within one product context. Activating a Tab reveals its associated panel while the other peer panels are hidden.

Use Tabs when the user is moving between **content sections at the same contextual level**.

A Tab may participate in deep linking or update the URL. URL change alone does not turn Tabs into Navigation. The deciding question is whether the user remains in the same contextual container and switches its peer panel, or moves to a different destination in the product information architecture.

## When to Use

Use Tabs when:

- several peer content panels belong to the same context;
- exactly one peer panel is current at a time;
- keeping the peer sections visible as choices improves orientation;
- changing the current Tab replaces the associated panel rather than filtering the same panel.

Examples include details / activity / settings sections of one entity, or peer subviews inside one product area.

## When Not to Use

Do not use Tabs when:

- the user is moving to another product destination or information-architecture branch; use Navigation;
- the user is switching the representation or mode of the **same content** such as List / Grid or Day / Week / Month; use Content Switcher / Segmented Control;
- the user is applying predicates to the same collection; use Filter controls;
- the controls reflect scroll position within one continuous page; use an in-page navigation / scrollspy pattern;
- the choices are form values; use Choice Group, Radio, Checkbox, Select, or another appropriate selection control.

## Boundary: Tabs vs Content Switcher

Tabs and Content Switcher are both single-current-choice controls, but they answer different questions.

| Pattern | User is changing |
|---|---|
| Tabs | Which peer content section is visible? |
| Content Switcher / Segmented Control | How is the same content represented or viewed? |

Jobvision's canonical Content Switcher owns the connected segmented / pill-like mode-switching treatment.

For this reason, canonical Tabs v1 intentionally supports **Line only**. The legacy Chip and Contained Tab appearances are not part of the public contract. A future pill-style Tab appearance requires a validated product use case that is semantically Tabs and cannot be served by Content Switcher.

## Anatomy

### Tabs

The public Tabs component contains:

1. an `Items` native Slot;
2. a shared subtle bottom line;
3. two or more `_Tab Item` instances in the complete logical collection;
4. an internal `_Tabs Overflow Trigger` at logical End for the menu-overflow composition;
5. an optional floating Menu, visually outside the strip, represented by an editable Slot in the Menu Figma variant.

The item count is composition, not a variant axis. Figma exposes an Overflow axis for authoring; it does not impose a fixed item count or define a runtime API.

### _Tab Item

A Tab Item supports three content modes:

1. `Text`;
2. `Text + Icon`;
3. `Icon only`.

All modes share the same selection indicator and interaction states.

Text and Text + Icon use zero inline padding so the first and last labels can align flush with surrounding content. Icon-only stays a fixed `40×40px` hit target.

The `Label` property remains required in every mode. In Icon-only mode it is not visually rendered, but it is the canonical authoring source for the runtime accessible name.

## Figma Property Model

### Tabs / Default

Tabs is a public Component Set with `Overflow = Default / Scroll / Menu`. The existing Default component identity and native Items Slot are preserved. This axis is for Figma authoring; the consuming layout still owns runtime overflow strategy. No appearance, size, count, alignment, or direction axes are added.

| Property | Type | Notes |
|---|---|---|
| `Items` | native Slot | variable Tab Item composition |
| `Overflow` | `Default / Scroll / Menu` | Figma authoring representation |
| `Overflow menu` | native Slot | Menu variant; defaults to the shared Menu Medium / Simple |
| `Show menu` | Boolean | shows the floating menu slot in the Menu variant |
| `_Tabs Overflow Trigger` | exposed nested instance | configure its State and Label |

The default authoring composition contains four Tab Items with exactly one Selected. Use Default when all tabs fit. Scroll provides a clipped horizontal prototype viewport without More. Menu includes the exposed More trigger outside Items and a floating `Overflow menu` Slot with a default shared Menu. For an open specimen, turn `Show menu` on and set the exposed trigger State to `Open` or `Open Focus`; these two authoring controls are independent and do not synchronize automatically. Edit or replace the Menu inside the Slot and populate it with the hidden tabs. Choose and configure each composition manually: Figma does not calculate which tabs overflow or switch modes automatically.

### _Tab Item

| Property | Values / type | Notes |
|---|---|---|
| `Content` | `Text / Text + Icon / Icon only` | presentation mode |
| `State` | `Default / Hover / Active / Focus / Selected / Selected Focus / Disabled` | compact visual state model |
| `Label` | Text | visible in Text modes; accessible-name source in Icon-only |
| `Icon` | Instance swap | shared icon-library source |

Variant count: **21 = 3 Content × 7 State**.

There is deliberately no Appearance, Size, Alignment, Selected Boolean, Skeleton, Direction, or item-count axis.

## Selection Model

Exactly one Tab in an active tablist is Selected.

Selection is represented directly by `State=Selected`; do not add a redundant `Selected=True/False` axis.

Because the current Tab remains keyboard-focusable, `Selected Focus` is an explicit authored state. This avoids multiplying every interaction state by a separate Selected Boolean while still representing the accessibility-critical selected + focus combination.

Selected does not need Hover or Active Cartesian variants in Figma.

## Size and Spacing

Canonical v1 uses one density:

- Tab height: **40px**
- Text / Text + Icon inline padding: **0px**
- Label: **Label/SM** — Vazirmatn **14/20 Medium (500)**
- Icon: **18px**
- Text + Icon internal gap: **8px**
- Icon-only item: **40×40px**
- inter-item gap owned by Tabs: **24px**

The selected label keeps the same Label/SM weight as every other state; selection must not create layout shift.

Tab Items hug their content by default.

Equal-width Tabs may be composed by a consuming layout when the product has a clear reason to distribute peer sections evenly, but equal width is not a Tabs variant axis.

## Visual Treatment

### Shared tablist line

Tabs owns a 1px bottom line using `line/default`.

### Default

- transparent surface;
- Label / Icon: `fg/secondary`; both must use the same semantic foreground token.

### Hover

- no background;
- Label / Icon: `fg/primary`; both must use the same semantic foreground token.

### Active

- no background;
- Label / Icon: `fg/primary`;
- 2px neutral bottom indicator: `line/emphasis`.

### Focus

- base content uses `fg/primary`;
- shared focus-visible treatment:
  - visible Focus follows the shared [Focus Management](../../accessibility/focus-management.md) contract;
  - Focus does not change Tab geometry or replace the selected indicator.

### Selected

- Label / Icon: `fg/primary`;
- 2px bottom indicator: `line/accent`;
- no font-weight change.

### Selected Focus

Preserve the Selected indicator and add the shared focus-visible ring.

### Disabled

- Label / Icon: `fg/disabled`; both must use the same semantic foreground token;
- no Hover / Active treatment.

## Content Modes

A single tablist should use one content mode consistently.

### Text

Default mode. Use concise, parallel labels.

### Text + Icon

Use when the icon materially improves recognition of every peer Tab. Do not add icons decoratively to only some Tabs in the same tablist.

### Icon only

Supported for compact contexts where every icon is familiar and unambiguous.

- Icon-only items remain `40×40px`.
- Every Icon-only Tab requires a programmatic accessible name; use the Tab Item `Label` authoring property as the source.
- Use the shared icon library; do not redraw icons inside Tabs.
- The consuming Tab Item must override the shared icon source color so the Icon exactly matches the Label semantic foreground in every state.
- If the icons are not immediately understandable in context, use Text instead.

Do not mix Text, Text + Icon, and Icon-only items within the same tablist.

## Counter / Badge

Legacy Tabs contained an optional Tag-based counter.

That implementation is not canonical because numeric count is not categorical Tag content.

Canonical Tabs does not hard-wire a counter until the shared Badge/count primitive and repeated Tabs use case are validated. Do not reuse Tag merely to preserve the legacy appearance. If a count is already part of the tab's textual label, preserve that complete label verbatim when the tab moves into Menu (for example, `Files (3)` / `فایل‌ها (۳)`). This is the only currently specified count treatment. If a product renders count as a separate visual object, its Menu equivalent remains **TBD** until the shared Badge/count primitive and first-class Tab counter anatomy are validated. Do not invent a standalone count treatment, move the count into Shortcut/trailing metadata, or substitute the number of hidden tabs. This overflow extension does not resolve the separate first-class Tab counter anatomy gap.

## Overflow and Long Labels

Tabs stay single-line. Keep labels concise, items Hug by default, and the existing 40px height and 24px gap. Never wrap the tablist. No canonical Previous/Next arrow component or fixed tab-count axis.

### Overflow modes

| Mode | Composition | Preferred responsive use |
|---|---|---|
| `Scroll` | Keep all Tab Items in original order inside a horizontally scrollable consuming viewport. No More trigger. | Prefer in the `narrow` viewport range. |
| `Menu` | Keep visible Tab Items on the strip; add More only when one or more tabs are hidden. The shared Menu floats outside the strip. | Prefer in `regular` and `wide` ranges when the tablist exceeds available width. |

Choose one mode per tablist; never combine horizontal scrolling and Menu overflow in the same instance. These are consuming-layout strategies; the Figma Overflow axis represents them for authoring and does not establish a runtime property.

Prefer `Scroll` in the `narrow` range because horizontal scrolling keeps the full tab sequence directly discoverable without an additional menu interaction. Prefer `Menu` in `regular` / `wide` when a compact strip with the current Tab persistently visible is more useful. These are responsive defaults, not device detection or assumptions about touch capability. A locally constrained container may still choose `Scroll` outside `narrow` if More plus the active Tab cannot fit or scrolling is the clearer interaction.

The consuming layout chooses the mode using the semantic ranges in the [Responsive Layout Specification](../../foundations/visual/responsive-layout/spec.md). Tabs does not automatically switch modes from its own fixed breakpoint. In Menu mode, the presence of the More trigger and the number of visible tabs are calculated from actual available container width and rendered item widths, not from a fixed item count or a new component breakpoint.

### Scroll mode — behavior

- Keep every Tab Item in the original logical order; do not move items into a Menu.
- The consuming layout provides a single-line horizontal scroll viewport. The Tabs component itself remains content-width / Hug; the viewport owns clipping and scroll behavior.
- Keep the selected Tab visible on initial render. When keyboard focus or selection moves to an off-screen Tab, scroll it into view without changing selection merely because the user scrolled.
- Pointer, touch, trackpad, and keyboard scrolling must not create a second selection model. Scrolling alone never activates a Tab or resets its panel.
- Preserve the 40px Tab height and 24px inter-item gap. Do not show More or Previous / Next overflow buttons.

### Menu overflow — behavior

- The complete ordered tab collection and stable selected tab identity are independent of their visible or hidden presentation.
- Measure the available inline space and actual rendered item widths, including icons, counts if supplied, gaps, and the localized trigger width. If all tabs fit, render their original order with no trigger or menu.
- Otherwise reserve room for the More trigger and the active tab, then keep as many leading tabs in original order as fit. Move excess inactive tabs from logical End into the menu. Do not silently skip earlier tabs just to pack later narrow ones.
- The menu contains only hidden tabs, in original collection order; it must not duplicate any visible tab. The current tab remains visible and is never a menu item.
- Activating a menu item closes the menu, selects that tab and reveals its associated panel. Promote the chosen tab immediately before More (logical End of the visible tabs), removing inactive tabs from the end as needed. Do not create a duplicate tab or a second selected state.
- While overflow persists, keep a promoted active tab adjacent to More and restore other tabs in original order as space permits. On a width change that would otherwise hide the active tab, promote it without changing selection. When all tabs fit, restore original order and remove More. Selecting a visible tab may return the strip to the normal original-order calculation, while retaining the current tab.
- A width change alone must never select a different tab, reset the active panel, or reset its content state. Re-evaluate after item text, counts, fonts, direction, or available width change. Preserve stable identities rather than using visual indices as selection keys.
- If the active Tab plus More and required spacing cannot fit, use `Scroll` mode for that consuming layout: keep the complete ordered tablist and bring the current Tab into view. Do not clip the active or focused control or combine Scroll and Menu. Exact treatment when an individual label is wider than the viewport remains **TBD**; do not allow clipping of the focused control without an accessible means to reach it.

### Overflow trigger

The trigger is a menu button semantically, not a Tab or a selected panel. It is an internal Tabs subcomponent because the current Menu Button composes a padded Button shell that does not match the flush Line Tabs treatment.

| Property | Contract |
|---|---|
| Label | Localized default: Persian «بیشتر», English More; overridable |
| Height / spacing | 40px, Hug, zero inline padding; the Tabs 24px item gap also separates the trigger from the last visible tab |
| Typography | Label/SM; 18px shared chevron, 8px internal gap |
| Default | Label and chevron use fg/secondary |
| Hover / Active | fg/primary, no background or underline |
| Open | fg/primary, chevron up; no background or underline |
| Focus | Shared Focus/Default; preserve open chevron when focused |
| Chevron | Logical End; down when closed, up when open; does not mirror horizontally |
| Excluded | Selected state, selected/active indicator, hidden-tab count, size/count/direction axes |

Use the canonical Menu (Medium / Simple) and Menu Item components. The floating surface is anchored with the shared 2px gap and logical positioning/collision behavior; it does not affect strip width or height. Preserve each hidden tab's full textual label, original order, and disabled state. If the count is already included in the source label, retain it as part of the Menu Item label. A separate count object has no approved Menu representation in v1 and remains TBD; do not use Menu Shortcut or trailing metadata for it. When the source tab is Icon-only, use its accessible label as visible menu text. No new Menu or Button style, token, or component-specific color is required.

### Figma representation

Preserve the existing Default component identity, Items Slot, and 21 Tab Item variants. The public Tabs Component Set exposes `Overflow = Default / Scroll / Menu`; choosing Menu places the internal More trigger outside the Items Slot at RTL logical End. The Items Slot's preferred value is `_Tab Item`. The trigger is an exposed nested instance, not a Tab Item: its internal set retains six authored states (Default, Hover, Active, Focus, Open, Open Focus) and one Label text property. Hover and Active share the same foreground-only appearance. The Menu variant includes a separately editable `Overflow menu` Slot, defaulting to the shared Menu Medium / Simple, positioned below the trigger with the shared 2px gap and outside strip geometry. `Show menu` controls Slot visibility independently of the exposed trigger State; set both for a matching open or closed specimen. The Slot is a Figma authoring construct, not a runtime API or a change to menu semantics. Scroll uses a clipped horizontal prototype viewport. Select variants and author visible/hidden tabs manually; Figma does not calculate overflow. The LTR Playground snapshot is a static composition specimen with the trigger's label before its chevron; it does not introduce a Direction variant or replace the RTL trigger master.

Playground snapshots show all-fit, Menu overflow closed/open, selection from the menu, active-tab retention in a tighter container, restoration at a wider container, LTR Menu overflow, and Narrow Scroll with no More trigger. They are static authoring examples, not executable responsive or keyboard tests.

### Keyboard and accessibility for menu overflow

- Preserve the tablist/tab/tabpanel relationship for visible tabs. More is a separate button outside the semantic tablist, even when visually composed into its strip. It has an accessible name, menu disclosure semantics (aria-haspopup="menu" and aria-expanded or equivalent), and no aria-selected.
- The tablist remains one composite stop; horizontal arrows move among visible enabled tabs in the resolved spatial direction. More is reachable by Tab after the tablist and by Shift+Tab in reverse. Home/End, when supported, apply to visible tabs; More does not participate in tablist arrows or selection.
- Enter/Space on More opens the Menu and moves focus into it. ArrowDown/ArrowUp may open at first/last item per Menu Button contract. Within the menu use the existing Menu keyboard contract, including disabled-item handling. Hidden tabs are represented only by menu commands while the menu is open, not duplicate focusable tabs or tab stops.
- Escape dismisses without changing the active tab and returns focus to More. Activating a hidden tab closes the menu and moves focus to the newly visible selected tab after the strip is updated. The selected panel remains programmatically associated with that tab. Do not restore focus to More after a successful selection.
- On resize, do not steal focus from the panel or elsewhere. Preserve a focused item if still available. If a focused inactive tab moves into the menu, move focus to More without selecting another tab. If More disappears while focused or while its menu is open, close the menu and restore focus to the visible active tab. If the focused menu item becomes visible while More remains, preserve context by closing the menu and focusing that visible tab without changing selection solely because of resizing; if the item is no longer available, focus More. Preserve focus visibility and prevent layout-induced focus restoration from triggering automatic selection.
- A closed menu or hidden tab must not leave inaccessible or duplicate focus targets. Screen-reader and keyboard verification belongs to implementation QA; these are design requirements, not verified runtime claims.

If the peer sections remain difficult to scan, reconsider information architecture rather than adding tab variants.

## Nested Tabs

A second Tabs level may be used only when a true peer-panel relationship exists inside the selected parent panel and the hierarchy remains obvious.

More than two visible Tabs levels should trigger an information-architecture review rather than another visual hierarchy variant.

Nested Tabs reuse the canonical Line component; canonical v1 does not add Primary / Secondary visual axes.

## Responsive Behavior

- Keep Tabs single-line and preserve the 40px control height. Let item widths hug their labels.
- Use the semantic viewport ranges in the [Responsive Layout Specification](../../foundations/visual/responsive-layout/spec.md); do not add a Tabs-specific global breakpoint or a device-named mode.
- In `narrow` (below `breakpoint/medium`), prefer `Scroll`: use a horizontal viewport, keep all Tab Items in original order, and do not show More.
- In `regular` and `wide`, prefer `Menu` when the tablist exceeds available width. If all tabs fit, show all in original order and omit More. If active Tab + More + required spacing cannot fit, choose `Scroll` for that consuming layout.
- These are defaults, not device detection. A local container constraint may justify `Scroll` in `regular` or `wide`; the consuming layout owns the choice. Never combine both modes in one tablist.
- In Menu mode, calculate fit from actual available inline size and each rendered item's intrinsic width, including localized labels, icons, text-embedded counts, the localized More label/chevron, and the 24px gaps. The same viewport can produce different outcomes when the container or content differs.
- Re-evaluate Menu fit when container width, label/count text, font, icon, language, or direction changes. The measurement/observation mechanism is runtime-owned; do not infer a particular API from Figma.
- Never wrap or use a fixed tab-count threshold to decide how many tabs remain visible. Exact treatment when an individual label is wider than available space remains **TBD**.
- Do not switch to Content Switcher solely because the viewport became narrow; the semantic role must stay correct.
- If the content model no longer fits a tablist even with the supported overflow strategies, the product may choose an alternate navigation pattern. That is a responsive product-pattern decision, not a hidden Tabs variant.

## Accessibility Contract

Tabs follow the WAI-ARIA Tabs pattern.

The owning runtime must provide the semantic relationship among:

- `tablist`;
- each `tab`;
- each associated `tabpanel`.

Exactly one peer panel is current in the normal single-select Tabs pattern.

Keyboard contract:

- `Tab` / `Shift+Tab` enters or leaves the composite; focus enters on the active Tab;
- horizontal Arrow keys move focus among Tabs according to the resolved runtime direction / platform behavior;
- `Home` moves to the first Tab and `End` to the last when those keys are supported by the owning implementation;
- in manual activation, `Enter` or `Space` activates the focused Tab;
- automatic activation is appropriate only when panel switching has no perceptible latency;
- keyboard focus remains visibly distinct from Selected state;
- in Scroll mode, horizontal scrolling does not create additional Tab stops; when keyboard focus moves to an off-screen Tab, the consuming viewport brings it into view without activating it in manual-activation mode.

The active Tab must expose its selected state programmatically, and each Tab / Tabpanel relationship must be programmatically determinable.

The exact DOM elements, framework props, routing integration, roving-tabindex implementation, and automatic-vs-manual activation policy remain unverified until the owning runtime source is registered.

## RTL

RTL/LTR is not a Figma variant axis.

- Compose Tabs in logical reading order for the product language.
- Persian/Arabic labels use RTL text direction.
- The selected indicator stays on the logical Tab Item itself and does not require mirroring.
- Runtime Arrow-key behavior must be verified in the owning implementation rather than inferred from Figma layer order.

## Loading

Skeleton is not a Tab interaction state.

If the tabbed region is loading, use the shared Skeleton/loading pattern at the appropriate content or composition level rather than multiplying the Tab Item state matrix.

## Migration from Legacy Tabs

The previous Figma model contained:

- `Type = Line / Contained / Chip`;
- `Size = Small / Medium / Large / Expressive`;
- `Alignment = Auto-width / Grid aware`;
- `State = Enabled / Hover / Focus / Selected / Disabled / Skeleton`;
- redundant `Selected = False / True`;
- Icon-only mode;
- fixed hidden item-count compositions;
- Previous / Next overflow-button variants.

These are retained only as legacy migration references in Figma.

Canonical replacements:

- Line only;
- one 40px size;
- Hug items by default;
- compact `Content × State` internal Tab Item;
- native Items Slot for variable count;
- no Skeleton interaction state;
- no overflow-arrow API;
- `Text / Text + Icon / Icon only` content modes;
- zero inline padding for text modes with 24px parent-owned inter-item gap;
- no Tag-based counter.

## Figma Reference

Canonical file: `[DS] Job Vision NEXT`

File key: `rROD8ctH9UfPGAMrRrOzHe`

### Tabs

- Component Set: `Tabs`, node `26140:443`, key `a01bd15b313e67052b3a5032e314809e74d2f494`
- Existing Default component node: `23486:300`; key `d79023ff7c2575d09ea714814c8d7e75fbac1662`
- Variant property: `Overflow = Default / Scroll / Menu`
- Content property: `Items` native Slot; preferred value `_Tab Item` Component Set (`883007580c6e232e8ca2ba70a64c90ed80b73067`)
- Menu variant contains an exposed `_Tabs Overflow Trigger` outside Items and an `Overflow menu` Slot with a default Menu; `Show menu` controls the Slot visibility independently of the trigger State
- Default height: `40px`

### _Tab Item

- Internal Component Set: `_Tab Item`
- Figma node ID: `23486:299`
- Component key: `883007580c6e232e8ca2ba70a64c90ed80b73067`
- Variant properties: `Content / State`
- Content: `Text / Text + Icon / Icon only`
- States: `Default / Hover / Active / Focus / Selected / Selected Focus / Disabled`
- Content properties: `Label / Icon`
- Variant count: `21`

### _Tabs Overflow Trigger

- Internal Component Set: `_Tabs Overflow Trigger`
- Figma node ID: `25555:222`
- Component key: `8ffbbcf92a24d3b1883850591d2e0c9c0e5c9c8d`
- Variant property: `State = Default / Hover / Active / Focus / Open / Open Focus`
- Content property: `Label`
- Variant count: `6`
- Overflow Playground: `25556:143` (includes Narrow Scroll specimen `25575:311` and LTR static Menu specimen `25570:278`; no Direction variant)

### Documentation

- Frame: `Tabs / Documentation`
- Node ID: `23488:286`

### Legacy identities

- `Legacy / Tabs` — node `3890:50605`
- `Legacy / _Tabs Item` — node `5658:278361`
- `Legacy / Tabs Overflow Button` — node `5662:278514`
- `Legacy / Tabs Skeleton Item` — node `5657:278356`

Do not use Legacy components for new design.

## TBD / Future Exploration

The following are deliberately **not part of the current developer contract** and must not be inferred as supported variants:

### Vertical Tabs

TBD. Explore only after a real product use case is validated. The future review must cover:

- whether the pattern is still semantically Tabs rather than local navigation;
- vertical keyboard behavior;
- selected-indicator placement;
- width, truncation, and overflow;
- RTL geometry.

### Pill-style Tabs

TBD. Explore only if a real use case is semantically Tabs and needs stronger visual differentiation — for example a validated second-level Tabs case — and cannot be served cleanly by Content Switcher / Segmented Control.

Until then:

- Level 1 Tabs use the canonical Line appearance.
- Level 2 Tabs, when genuinely needed, reuse the same Line appearance and rely on placement/context for hierarchy.
- Do not introduce a Pill appearance solely to distinguish hierarchy.

## Runtime / Storybook Boundary

Owning runtime Design System repository/package: **Unregistered**

Runtime component/API: **Unverified**

Storybook: **Unregistered**

Figma property → runtime prop mapping: **Unverified**

Do not infer exact DOM structure, event names, route behavior, activation mode, overflow implementation, or prop names from Figma.

## QA Checklist

Verify:

- public Tabs exposes Items and `Overflow menu` Slots, `Show menu`, and `Overflow = Default / Scroll / Menu`; switching variants preserves authored Slot contents;
- internal Tab Item exposes only Content / State / Label / Icon;
- exactly one item is Selected in normal usage;
- Selected Focus preserves both current indicator and focus-visible treatment;
- every state remains 40px high;
- changing Label content changes width without changing height;
- selected text keeps Label/SM and does not shift layout;
- Text and Text + Icon items use 0px inline padding and hug content;
- Tabs owns a 24px inter-item gap;
- Icon-only items stay 40×40px;
- each tablist uses one Content mode consistently;
- no tablist wraps;
- long-label and narrow-overflow examples remain single-line;
- Icon-only Tabs retain a Label value for the accessible-name source;
- Hover has no background; Active uses a 2px `line/emphasis` indicator; Selected uses a 2px `line/accent` indicator;
- Disabled content uses `fg/disabled`;
- RTL authoring remains visually correct;
- legacy Contained / Chip / Size / Grid-aware / Skeleton / overflow-arrow APIs do not appear in canonical components;
- Items Slot prefers the canonical `_Tab Item` set; Menu exposes the trigger and includes the shared Menu in a separately editable Slot outside strip geometry; `Show menu` and trigger State are set consistently;
- menu-overflow snapshots reuse the original Tabs, Tab Item, Menu and Menu Item sources; no trigger when all fit; only hidden tabs appear in the original-order menu; selected tab is promoted before More and retained on resize; original order returns when all fit;
- LTR Playground specimen reads left-to-right, places More at logical End, puts its chevron after the label, and aligns the menu to the trigger's logical End; it is static authoring composition, not a Direction variant;
- counts embedded in a Tab label are preserved verbatim in Menu Item labels; separate count objects remain TBD and are not represented by Shortcut/trailing metadata;
- trigger text/chevron match state foreground; no selected indicator or hidden-tab count; open menu does not change strip geometry;
- responsive strategy is consuming-layout-owned, uses measured container/item widths rather than viewport breakpoints, and never wraps; narrow fallback and individual overlong-label treatment remain explicit review/TBD items;
- runtime QA must cover actual width, localization, count updates, RTL/LTR, narrow fallback, keyboard focus transitions and panel state preservation.

## Benchmark Evidence

Canonical v1 is aligned to the stable cross-system pattern:

- WAI-ARIA APG defines Tabs as one visible panel selected from a tablist and establishes composite keyboard behavior.
- Carbon Tabs uses transparent unselected line tabs with secondary content color and an interactive selected bottom indicator.
- Spectrum Tabs treats the selection indicator as part of the Tabs anatomy for related sections in one context.
- Primer separates linked tab navigation from in-place tab panels while preserving the broader underline-tab visual family.

External systems are evidence, not runtime sources for JV.

## Related Documents

- `content-switcher.md`
- `../../foundations/interaction/selection.md`
- `../tokens/color/semantics.md`
- `../../accessibility/keyboard-navigation.md`
- `../../accessibility/focus-management.md`
- `../../integrations/component-mapping.md`
