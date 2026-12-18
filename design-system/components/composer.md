---
id: design-system.component.composer
collection: design-system
type: component
title: Composer
summary: Composer captures conversational messages and keeps reply context separate from editable quoted content.
knowledge_state: verified
document_maturity: reviewed
design_status: draft
design_maturity: usable-for-product-testing
last_reviewed: '2026-12-18'
related:
  - design-system.component.textarea
  - design-system.component.rich-text-editor
  - design-system.component.icon-button
  - design-system.component.chip
  - design-system.component.file-uploader
  - design-system.component.menu
  - design-system.accessibility.component-authoring-contract
  - design-system.accessibility.core
  - design-system.accessibility.forms
  - design-system.accessibility.keyboard-navigation
  - design-system.accessibility.focus-management
  - design-system.accessibility.screen-reader-semantics
  - design-system.accessibility.dynamic-content-and-feedback
  - design-system.accessibility.pointer-touch-and-gestures
---

# Composer

## Scope and maturity

Composer is the product-independent message composition surface for human
conversation, team communication, and AI-assisted conversation. It is not a
variant of Textarea or Rich Text Editor.

**Reviewed design scope — 2026-12-17.** The `document_maturity: reviewed`
status applies to the bounded design contract recorded here: the generic
component boundary; Reply/Quote distinction and composition; the single
content-add entry and action placement; reuse of existing shared components;
and the current editable Figma structure and documented visual QA.

`design_status: draft` and `design_maturity: usable-for-product-testing`
remain intentional. The full interaction model and component-specific
accessibility contract are not complete. Reviewed document maturity does
not certify Figma Library publication, runtime implementation, Storybook
parity, or accessibility conformance.

Keep Textarea, Rich Text Editor, and File Uploader contracts unchanged. Reuse
the existing semantic color, typography, spacing, radius and Icon Button
foundations rather than creating component-specific tokens.

## Reply and Quote — approved design decision

A reply and a quotation have different meanings. Their visual treatment
must preserve that distinction.

| Concern | Reply context | Quote block |
| --- | --- | --- |
| Intent | Respond to a source message | Include selected content in a new message |
| Placement | Independent preview immediately above the editable Composer surface | Inside the editable message content |
| Content | Source attribution and a compact excerpt; not editable as draft text | Quoted text, editable as part of the draft |
| Removal | Explicit dismiss action removes the reply association only | Remove or edit the quotation through editing the draft |
| Sent meaning | Association with the original message remains distinct from the new message body | Quoted content remains part of the new message body |

### Reply Preview

- Compose the detached preview as a sibling of the editable Composer
  surface, directly above it in the same message-composition region.
- The preview has a source label, a compact excerpt, and a dismiss action.
  Dismissing it must preserve the draft text, quotes, attachments, and
  other unrelated context.
- A long excerpt may be visually truncated in the preview; truncation is
  not a modification of the original message.
- Its presence is optional; when absent it contributes no empty row.
- A reply is not a thread-navigation pattern and does not imply a
  separate conversation or product-specific business rule.

### Quote Block

- A quotation is part of the editable message body, not a removable
  attachment, external reply preview, or separate input field.
- Distinguish the quote from surrounding authored text with a neutral
  inline-start marker and secondary foreground, not an elevated card.
- Quoted text can wrap to available width. Editing or removing it must
  preserve surrounding draft content.
- Preserve the quote's distinction from newly authored text in the sent
  message. The exact editor data model, serialization and commands are
  runtime-owned and not prescribed here.
- Do not require a separate dismiss button for an editable quote block.

### Combined use

Reply Preview and Quote Block can coexist. Reply Preview stays outside
the editable surface; Quote Block stays within the message body. Neither
creates a new Composer interaction state or a variant axis. Existing
attachment, reference, action and text regions remain separate in the
authoring composition. The selection-triggered Reply/Quote action on a
source message belongs to conversation-message interaction; its placement
and behavior are not finalized by this document.

## Content entry and action placement — approved design decision

Composer supports one visible content-add entry point by default. Choose its
trigger according to the available content-add capabilities, not the
number of supported file types.

| Available content-add capabilities | Recommended entry |
| --- | --- |
| File attachment only | Direct paperclip Icon Button |
| Reference insertion only | A recognizable direct action for adding references |
| Multiple distinct content-add commands | Plus Icon Button opening the existing Menu |

When the file picker accepts images, do not add a redundant image command
solely because images are a distinct file format. Separate commands are
appropriate only when they represent genuinely different workflows, such
as capture versus file selection. The consuming product owns the supported
commands, labels, permissions, and actual pickers.

Keep content addition, voice input, and submission distinct:

- Start actions: content-add entry, and optional independent tools or
  context controls when justified by the consuming experience.
- End actions: optional voice input or other actions related to message
  submission.
- Primary Action: Send / Stop as appropriate to the existing composition.

The representative advanced toolbar is Plus + Mic + Send. Do not present
Plus, paperclip, and image together as redundant default entry points.
A voice input action is not a content-add menu item by default.

### Primary Action ownership

Primary Action is a nested instance of the shared Icon Button, not a
Composer-specific button implementation.

- Keep its Style fixed to Primary and Size fixed to Small.
- Configure its Icon and State on the nested Icon Button instance in the
  consuming Figma composition. Do not add duplicate Composer-level Icon,
  Style, Size or State properties.
- The master default is Disabled, representing an empty/non-submittable
  draft. A consumer specimen with a submittable draft configures the nested
  Icon Button as Enabled.
- Send and Stop are icon/command choices for the same action position.
  During AI generation, the consumer may swap Send for Stop and keep the
  action operable; the Composer does not prescribe the generation lifecycle
  or cancellation result.
- Composer Filled and Composer State are independent from the nested
  Icon Button's State. Figma authoring must configure the nested action
  explicitly; no automatic dependency is implied.

Do not expand the Composer variant matrix to represent Icon Button states.
The nested Icon Button retains ownership of its own focus, hover, active and
disabled treatments.

Use the existing [Icon Button](icon-button.md) and [Menu](menu.md)
components. The plus trigger is a low-emphasis icon-only menu trigger
with a meaningful accessible name and Tooltip (for example, Add content).
Follow the existing Menu disclosure, keyboard, focus and dismissal
contracts; the labeled Menu Button component is not required for this
icon-only composition. Menu commands remain commands, not a Select value.
The floating Menu must not change the Composer's editable surface size.
Popup placement, collision handling, and executable behavior remain
runtime responsibilities. The expanded Figma specimen illustrates the
Menu above the Composer, aligned to the logical Start add action.

**Figma reconciliation (2026-12-17):** the existing Start/End action
Slots, Primary Action, all six State variants, and master identity are
unchanged. The active Playground's advanced and reference specimens now
use one Add trigger; the attachment-only specimen uses a direct
paperclip. A source-linked [expanded Menu specimen](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25712-3683)
uses the canonical Menu and Menu Items for illustrative file and
reference commands. The prior multi-entry exploration remains in the
archive. Structural inspection of the active Playground found no
Composer with redundant Add/Attach/Image toolbar entries. The reference
Chip appearance update is tracked independently in [PR #72](https://github.com/hosseinmor/design-language/pull/72); see the reference composition verification below.

## Figma representation — approved design scope, verified 2026-12-17

Source: [Composer / Documentation](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25691-2175) on the `Composer` page.
[Curated Playground](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25691-2221).
[Original Reply & Quote exploration specimens (archive)](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25682-3020).

| Editable source | Representation |
| --- | --- |
| [Composer](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25578-137) | Original `Composer` set and all six interaction states preserved; prepared for Figma design-asset publication. |
| [Reply Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25652-1660) | Original approved Detached master, now standalone as `Composer / Reply Preview`, with three authoring properties: `Show remove`, `Context label`, `Message excerpt`. The previous appearance set retains the three superseded variants in the archive; no Appearance axis remains on the active source. |
| [Attachment Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25635-863) | `Composer / Attachment Preview`; Selected, Uploading, Ready, Error. |
| [Quote Block](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25682-1669) | `Composer / Quote Block`, editable text property; separately discoverable composition asset. |

The selected Reply specimen uses a neutral outlined default surface, no
elevation, 48px height, existing Large radius, compact 12/16 typography,
and the existing Ghost XS close Icon Button. The current composition has
6px separation from the Composer surface. These are current editable
specimen values, not a new token family. Quote uses the existing
Body/Compact/SM text style (14/20), secondary foreground, a 2px neutral
marker, and 8px spacing; text grows vertically with available width.

For Figma authoring, optional `Show quote` and `Quote blocks` Slot are
present across the existing six states, immediately before the existing
Message Input. This models inline quote content without replacing the
existing `Filled`, `Placeholder`, or `Value` properties. Converting
the existing input frame itself to a Slot was tested and did not preserve
the Value text override. The sibling slot is therefore an authoring
workaround inside the same editable surface; it does not define the
runtime document structure or restrict where a real editor can place
quotes within the message.

The legacy in-surface `Reply` Slot and `Show reply` property have been removed from all six active variants. Five dependent historical exploration instances were detached only in the archive to preserve their visual evidence and original height. All current examples use the detached Reply Preview outside the Composer surface.

Visual and structural instance QA: detached Reply, inline Quote, combined
Reply + Quote at 376px, and combined compositions at 320px and 640px.
The 320px specimen wraps a longer quotation to three lines without
truncating it; the reply excerpt truncates independently. No runtime
or accessibility execution test is claimed.

### Presentation cleanup and source identity — 2026-12-17

The [presentation guideline](../../integrations/figma-component-presentation.md)
distinguishes the reviewed 2528px baseline from the unapproved 1600px
migration proposal. Composer uses the reviewed width, Header, 01 Component
set and 02 Playground. Conditional 03 Anatomy & composition and 04 Usage
& handoff are used for this composite draft without asserting global approval
of the proposed 1600px layout.

The original Composer set (25578:137; six variants) is physically inside
Section 01 beside its Axes & properties panel. The original Attachment
Preview set (25635:863; four lifecycle variants), original selected
Reply Preview (25652:1660), and Quote Block (25682:1669) are physically
inside Section 03. All four active master node IDs and keys are unchanged.
The Reply master was extracted from the exploratory Appearance set; the
set itself (25652:1682) remains archived with the three alternatives.
The selected Reply's property keys changed from set-level to
component-level; a probe and post-migration inspection confirmed preservation
of the linked Reply instances and their overridden content.

The original curated Playground has 15 source-linked Composer instances grouped by
typical usage, alternate composition and edge cases, including 320px and
640px compositions. Structural inspection found no unlinked instances;
rendered visual review confirmed the wide example and the properties panel
are no longer clipped. Shared documentation utilities were reused without
changing their masters. The original exploratory frames and alternative
masters are preserved in [Archive — legacy & scratch](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25691-3158)
outside the active work area. No publication or runtime behavior is implied.

### Figma design-asset publication preparation — 2026-12-17

The four intended discoverable Library assets are `Composer`,
`Composer / Attachment Preview`, `Composer / Reply Preview`, and
`Composer / Quote Block`. Original main node IDs, keys and variant counts
remain unchanged. The superseded Reply Appearance set retains its
underscore-prefixed archive name; verify the actual exclusion list in the
Figma Publish dialog before distribution. Library publication itself and
external-file consumer regression have not been executed.

- Attachments and Quote blocks have the corresponding Composer asset as a
  preferred Slot value; References prefers the existing Chip family.
- Primary Action is an exposed Icon Button instance across all six states.
  Configure action icon and state according to the consuming composition.
  The exposure does not define automated Send eligibility.
- The standalone Reply master initially lost persisted property definitions
  following extraction from its Appearance set. Rebound the original text
  and remove layers to restored component properties; tested a fresh
  instance, repaired 12 existing instances, and restored the previously
  recorded long-excerpt overrides in the curated and archive samples.
- Repaired Hover's missing Placeholder, Filled and Value references.
  Fresh-instance tests retained draft, placeholder and Filled during
  transitions through all six states. A separate narrow-instance test
  preserved Quote and Attachment content through the state transitions;
  320px quote content wrapped to 60px without truncation. For manually
  inserted Quote blocks, use Fill width and Hug height. Figma's Disabled
  variant does not automatically disable independently inserted Slot content;
  consuming designers must configure those controls appropriately.
- Structural inspection of the Playground after the approved single-entry
  composition: 32 Composer instances (16 curated + 16 appearance),
  no unlinked instances, no redundant Add/Attach/Image entry points,
  and nine References linked to the canonical Removable Chip source
  with inherited neutral fills and no border.
- [Appearance-mode QA](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25698-2624):
  rendered JobVision/Cando × Light/Dark, with reply + quote, attachments,
  error + focus, and minimal disabled specimens. This is visual evidence,
  not measured contrast or assistive-technology certification.
- [LTR direction reference](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25699-4667):
  static anatomy snapshot with mirrored logical Start/End actions and
  markers, left-aligned text, and verified quote wrapping. The live master
  remains RTL-first. No additional Direction axis or automatic Figma
  mirroring is asserted.
- Official [Figma token-compliance audit](../../integrations/figma-token-compliance.md)
  scoped to the four active masters: 117 owned layers; 57 semantic color
  bindings, zero raw/wrong/unresolved colors; 26 styled text layers,
  zero unstyled; 76/76 nonzero spacing values bound after Quote gap
  reconciliation; 15/17 radii bound. The two remaining 1px marker
  radii are local optical geometry (2px-wide marker ends), not control
  radius roles. No new tokens were created.

The Figma design assets are prepared for **test-library distribution**
within the current design scope. This is not a maturity promotion,
approval of the outstanding behavior proposals, runtime or accessibility
certification, or a claim that the library has been published.

### Reference composition verification — 2026-12-17

The References Slot continues to consume the existing [Chip / Removable](chip.md)
component (set `23124:358`, key `193062043a2194024cc06c6d45f11b96b4a238b3`).
The approved direction of the separate Chip change is neutral filled,
borderless committed values, with no new Appearance axis or Reference
Chip. Chip owns the appearance and state mappings; Composer does not
redefine them. The change is present in the live Figma source and in the canonical
Chip contract on `main`, following merge of
[Chip PR #72](https://github.com/hosseinmor/design-language/pull/72).

Verified all nine Reference instances in the current active Composer
Playground: they remain linked to the original XS Removable source,
preserve labels and leading-icon selections, inherit the neutral
borderless surface, and retain the existing References preferred Slot
value. Monochrome leading icons have the shared secondary foreground
alias, including the dark specimens. The four Product/Appearance
specimens were rendered and visually reviewed. No Composer source,
variant, or token override was necessary.

This resolves the visual and Design Language dependency. It is not a
runtime or external Library-distribution verification.

## Bottom Accessory — design extension for review

**Status: implemented in the editable Figma source; awaiting visual review.**
This is a generic Composer extension, not a Page Context feature and not a
product-specific property.

### Component architecture

- Add a native **Bottom Accessory** Slot as a sibling of **Composer Surface**,
  after the Surface in the outer vertical Auto Layout.
- Expose the Slot through the Boolean **Show bottom accessory**, default
  `false`. When false, the Slot is hidden and contributes no layout space.
- Do not add a State variant, appearance axis, Page Context property, or
  product-specific content to the Composer master.
- The Slot accepts arbitrary consumer-owned content. The Page Context row is
  a Playground example only; it is not fixed master content.
- Keep the existing six State variants and all existing child component
  identities and property references.

The master uses an outer vertical assembly with two in-flow children and a
conditional assembly background behind them:

1. **Composer Surface** — contains the existing editable surface, including
   Attachments, References, Quote blocks, Message Input, Action Area and
   Error message where applicable. Preserve its existing fill, border,
   12px radius, 12px content inset and internal spacing. Its existing
   **Surface Background** retains the original border and all four 12px
   corners in both accessory states.
2. **Bottom Accessory Assembly Background** — an internal, absolute-positioned
   background rectangle at the outer assembly level, shown by the same
   `Show bottom accessory` Boolean. It sits behind Composer Surface and
   Bottom Accessory, stretches to the full width and complete height of the outer
   assembly, and uses structural `surface/muted` with 12px Large radius on
   all four corners. It provides passive backing visible around the Surface's
   rounded lower corners and behind the accessory row. It does not overlap,
   mask, or alter the Surface.
3. **Bottom Accessory** — a full-bleed native Slot after the Surface in the
   outer vertical Auto Layout, with zero gap. It is outside the Message Input
   scroll viewport. The Slot is transparent (no fill, stroke or independent
   corner treatment) and hugs its content; the assembly background shows
   through behind it.

The assembly background is not a public component or a second content Slot.
It is absolute-positioned and excluded from layout, so it adds no height.
The Slot has a fixed 28px height; its content must fit within that row. Existing child
nodes retain their identities and component-property references.

**Surface and spacing ownership in Figma:** the `Composer Surface` frame
itself is transparent. Its nested `Surface Background` is the sole owner of
the white `surface/default` fill, border, radius and shared Focus effect;
do not add a duplicate fill to the parent frame. Bind the Surface's 12px
padding and 8px gap, the Quote blocks 8px gap, and the Bottom Accessory's
6px vertical / 12px horizontal padding to the existing spacing variables.
The Start/End action Slots and Bottom Accessory Slot do not clip their
consumer content, preserving nested focus effects and other intended
overflow.

### Bottom Accessory layout and visual contract

- Width: Fill Container; track the Composer's available width.
- Height: fixed 28px. The Slot uses 6px top/bottom inset around a
  16px single-line content row. Long text truncates to one line; it must not
  wrap or increase the accessory height.
- Gap between Surface and Accessory: 0.
- Background: structural `surface/muted`, bound to the conditional assembly
  background behind Composer Surface and the Slot.
- The outer assembly background has `12px · Large` radius on all corners.
  The Surface keeps its own border and all four 12px corners; its rounded
  lower corners remain visible against the neutral backing.
- The Slot itself is transparent and has no independent corner treatment.
  The background visible behind it comes from the outer assembly.
- Bind the assembly background fill and its four radii to existing
  semantic/Figma variables. Do not create new tokens.
- When the accessory is hidden, the assembly background and Slot both
  collapse/hide; the original Surface remains visually unchanged.
- The optional row remains outside the Message Input's 120px scroll viewport.
  As Message Input grows, the accessory stays after the Surface at the
  bottom of the Composer assembly.
- The Slot must reflow with the available container width; do not add a
  breakpoint or fixed-width assumption.

### Page Context example — Playground only

The selected reference is [D2 · Attached bottom](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25835-9669),
based on the [Context / Attached Bar comparison](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25835-9432).

The example content is read-only and contains:
- a 16px Work icon;
- 12px `Body/Compact/XS` text;
- `fg/tertiary` for both icon and text;
- logical trailing alignment in RTL and logical leading alignment in LTR;
- no chevron, remove action, hover treatment, or interactive affordance.

The sample content must remain replaceable through the Slot. Do not expose
its label, icon, or Page Context meaning as Composer component properties.

### Compatibility and visual QA

The [Bottom Accessory Playground QA](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25842-3431)
contains five source-linked examples:
- Composer without the accessory;
- accessory enabled with RTL content;
- accessory enabled with LTR content;
- multiline message with a fixed 28px accessory to verify that the draft
  grows independently while the accessory stays fixed and long accessory
  labels truncate to one line; the assembly background still spans the
  complete composition while the Surface keeps its full border and corners;
- 320px narrow composition combining Attachment, Reference, Quote and
  secondary Action Area content with the accessory.

The six existing State variants remain unchanged. All 32 pre-existing
Composer instances in the original Playground were checked after the
structural update: the new Boolean resolves to false, and the hidden
background/Slot add no layout height. Five dedicated QA instances exercise
the enabled accessory states.

### Token semantics note for review

The requested D2 treatment is implemented with `surface/neutral-muted`.
The current [Color Semantics](../tokens/color/semantics.md) describes this
token as a visible neutral interactive treatment, while the Page Context
example is read-only metadata. Preserve the selected visual direction for
this review, but confirm whether this is an intentional use of that token
or a semantic-token reconciliation that needs owner approval. Do not
silently substitute `surface/muted` or redefine either token here.

### Figma review gates

Before publishing the component:
- inspect the six variants and verify the native Slot/Boolean property
  mapping;
- verify Fill Container and 28px specimen height at wide and narrow widths;
- verify the default-off state collapses with no reserved space;
- verify the Surface's existing border, fill and all four Large corners
  remain unchanged with the accessory both hidden and shown;
- verify the transparent Slot hugs content (including the 44px two-line QA
  case) and the conditional assembly background stretches to the full
  combined height and width;
- verify the assembly background stays behind Surface and Slot content and
  does not cover Message Input, Action Area or accessory content;
- verify Start/End action Slots do not clip the shared external Focus effect
  on nested Icon Buttons;
- verify the Composer Surface has no duplicate parent fill and all
  Composer-owned spacing values are bound to existing 6px, 8px and 12px
  variables;
- verify `surface/neutral-muted`, `fg/tertiary`, `0px · None` and
  `12px · Large` bindings;
- verify RTL/LTR content order and alignment;
- verify multiline growth and coexistence with Attachments, References,
  Quote blocks and Action Area;
- verify existing instances and property overrides before any Library
  publication.

This Figma work is design evidence only. Runtime max-height/scroll behavior,
runtime API, Storybook parity and implementation are not certified here.
Do not publish the Composer component until the visual review is complete.

## Message Input behavior — partially resolved; remaining proposals await owner review

The structural ownership of text overflow and the 120px Message Input cap
are reviewed. Keyboard, eligibility and generation behavior remain open
proposals, not approved system guidance. Do not derive a runtime API or
a new variant axis from the examples.

### Growth and overflow

**Reviewed structural decision**

- Apply any maximum-height constraint to the **Message Input** region, not
  to the overall Composer container.
- When the Message Input reaches its eventual cap, its text-editing viewport
  scrolls internally. Keep the Action Area outside that scroll region and
  available to the user.
- Keep References, Attachments and detached Reply Preview outside the
  Message Input scroll region. Quote blocks remain part of the editable
  message body and scroll with it.
- This boundary prevents long text from pushing the toolbar out of view;
  it does not establish a fixed maximum height for the overall Composer.

**Reviewed numeric cap**

- The Message Input auto-grows from its one-line minimum to a maximum
  content viewport of **120px (six 20px lines)**. Beyond this cap, the
  Message Input scrolls internally; the surrounding Composer does not
  become a fixed-height 120px container.
- Preserve the existing one-line minimum (20px text line height), 12px
  surface padding, 8px gap and 32px primary action specimen.
- The 80px and 160px Figma comparisons are retained as unselected historical
  alternatives, not supported sizing options or variants.
- The consuming conversation layout must be able to reduce the available
  height, especially in constrained panels and with a mobile keyboard.
  Do not assume a viewport breakpoint or globally fixed height. Overall
  overflow when context alone exhausts available space remains open.
- No new global height token, size axis or resize handle is proposed.
  Keep caret and focused controls visible; preserve normal text editing.

### Keyboard and send eligibility

Candidate desktop shortcut: Enter submits only when the editor owns
the event and the draft is eligible; Shift+Enter inserts a newline.
Do not send during IME composition or while Enter is consumed by another
control (for example a suggestion menu). Preserve ordinary editing and
keyboard navigation. Mobile soft-keyboard behavior, user preference and
alternative newline-first policies require owner/product review. The
visible Send action remains available as the explicit submission path.

Candidate default: a non-whitespace message body enables Send when
submission is permitted and the required content is ready. Empty or
whitespace-only input does not qualify. Reply or reference context alone
does not establish eligibility. Quote-only and ready-attachment-only
submission are open consuming-product decisions; the specimen shows
them disabled solely as one candidate, not an approved default.

If a selected attachment must finish uploading before submission, keep
Send disabled until ready. If a failed attachment would invalidate the
submission, preserve the draft and provide recovery or removal before
sending. Do not silently drop a file or assume upload timing. The
product decides whether a transfer is required before submission.
Follow the existing File Uploader lifecycle boundaries and Icon Button
contract: expose meaningful unavailable reasons through persistent
context, not only a disabled tooltip.

### Generation

For a single-response-at-a-time AI conversation, compare replacing Send
with a Stop action in the same position while generation is ongoing.
Permit preparation of a subsequent draft without sending it while the
request is active. Stopping must not clear that draft. Whether generation
is interruptible, concurrent submissions or queues are supported, and
whether partial results persist belongs to the consuming product and
runtime. No stop affordance without actual cancellation capability.
The same shared Icon Button focus/name/tooltip requirements apply.

### Figma exploration evidence

[Archived Message Input behavior exploration](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25685-3073).

Live Composer instances show actual 20px, 60px and 120px Message Input
heights with overall 84px, 124px and 184px heights. The capped specimens
are detached static viewport explorations, not the current Composer
master or verified runtime scrolling. With identical nine-line content,
the 80/120/160px viewports produce 144/184/224px base Composer heights.
Combined Reply, ready attachment, reference and quote specimens at 320px
and 376px demonstrate the proposed fixed-context/scrolling-body split.
The sample Send/Stop states are authoring examples, not automated
eligibility logic. No master change was made during this exploration.

Visual review: inspected rendered RTL examples. The mixed-quote viewport
can show a partial final line at the clip boundary; the scroll thumb
is illustrative. Actual caret, keyboard, focus, scroll and reflow
behavior remain untested. Further accessibility and appearance QA are
open. No proposal here supersedes the approved Reply/Quote split.

**Resolved authoring decisions — 2026-12-18.** The editable Surface owns
its visible Focus target; nested actions own their individual Focus targets.
Primary Action remains a nested Icon Button with its own Icon and State
configuration. The passive Bottom Accessory assembly backing uses
`surface/muted`, not an interactive neutral-control surface.

## Accessibility

### Status and retrieval boundary

Composer is a composite interactive component. Its visual authoring assets
and bounded design composition have been reviewed, but the component-specific
accessibility contract has not. **This document is not an accessibility
retrieval stop signal**, even though its bounded design documentation is
reviewed.

For Composer design, implementation, or accessibility review, follow the
[Accessibility Task Router](../../accessibility/router.md) and
[Component Accessibility Authoring Contract](../../accessibility/component-accessibility-authoring-contract.md).
Load the applicable specialized guidance, including [Accessibility Core](../../accessibility/core.md),
[Accessible Forms](../../accessibility/forms.md),
[Keyboard Navigation](../../accessibility/keyboard-navigation.md),
[Focus Management](../../accessibility/focus-management.md),
[Screen Reader Semantics](../../accessibility/screen-reader-semantics.md),
[Dynamic Content and Feedback](../../accessibility/dynamic-content-and-feedback.md),
and [Pointer, Touch, and Gestures](../../accessibility/pointer-touch-and-gestures.md).
The composed [Icon Button](icon-button.md), [Menu](menu.md), [Chip](chip.md),
and [File Uploader](file-uploader.md) retain ownership of their own
component contracts.

### Open accessibility decisions

### Resolved focus-target decision

The Composer contains independently perceived focus targets. Apply the
shared [Focus Management](../../accessibility/focus-management.md) contract
to the target that actually owns visible focus:

- When the editable message surface owns visible focus, show the shared
  Focus ring on the `Surface Background`, which is the perceived boundary
  of the editable control.
- When a nested action (including Primary Action, content-add, or voice
  input) owns visible focus, show the shared Focus ring on that Icon Button
  only. Do not also apply the Composer Surface Focus ring.
- The Composer `State=Focus` Figma variant represents visible focus on the
  editable message surface. It does not represent focus anywhere inside the
  Composer. A focused nested action uses its own Icon Button Focus state
  while the Composer remains in its non-focused Surface state.
- Error + Focus on the editable surface preserves the Error border and adds
  the shared external Focus ring. Action focus does not clear or replace an
  independently present Composer validation state.

This resolves only the visual focus-target ownership. Focus order,
movement, restoration, editing shortcuts, announcements and other
component-specific accessibility behavior remain open.

### Open accessibility decisions

- Native/platform semantics for the editable message surface and the
  accessible names and descriptions of the Composer, its action groups,
  and contextual content.
- Keyboard behavior for editing and composition actions, including
  submission shortcuts, newline insertion, IME composition, and conflicts
  with open menus or other controls.
- Focus order, visibility, and restoration when reply context, quotes,
  attachments, references, menus, and action states change.
- Programmatic state and status feedback for validation, attachment
  upload/error, submission, generation, and cancellation.
- Pointer/touch target sizing and operability for nested actions and
  removable references.

Do not infer Composer-specific roles, accessible names, state semantics,
keyboard shortcuts, focus movement, announcements, target sizing, or
cancellation behavior from the visual Figma specimens. Resolve and document
applicable behavior through owner review before promoting the accessibility
contract.

## Open decisions and publication gates

The following are unresolved and should not be inferred from the current
Figma samples:

- Complete Composer state, content, and action contracts, including
  disabled/validation behavior of optional quote and reply content,
  attachment/reference combinations, and generation/stop behavior.
- Exact editor content insertion/removal commands, quote-only submission,
  multiple quotes, source attribution and source-message availability.
- Long-draft growth, overflow, maximum height and narrow/mobile treatment.
- Actual library publication and external consumer regression, live LTR authoring support (static direction reference exists), and keyboard/accessibility behavior review. The RTL Figma asset preparation and representative four-mode visual review are complete.
- Runtime implementation, exact editor API, storage and serialization,
  Storybook parity, and executable tests remain outside this design task.

The approved design scope is the editable Figma assets, Reply/Quote
composition, single content-add entry, and reuse of the canonical
Removable Chip for References. The remaining behavior proposals are
not approved by this asset finalization.

The maturity fields describe separate dimensions: `document_maturity: reviewed`
records review of the bounded design documentation; `design_status: draft`
records that the full component design is still in progress; and
`design_maturity: usable-for-product-testing` describes the current asset's
product-testing readiness. None implies Library publication, runtime
implementation, or accessibility certification. Keep the accessibility
retrieval path open until the applicable component-specific contract is
defined, reviewed, and free of blocking known gaps.
