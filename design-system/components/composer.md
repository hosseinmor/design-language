---
id: design-system.component.composer
collection: design-system
type: component
title: Composer
summary: Composer captures conversational messages and keeps reply context separate from editable quoted content.
knowledge_state: verified
document_maturity: draft
design_status: draft
design_maturity: usable-for-product-testing
related:
  - design-system.component.textarea
  - design-system.component.rich-text-editor
  - design-system.component.icon-button
  - design-system.component.chip
  - design-system.component.file-uploader
  - design-system.component.menu
---

# Composer

## Scope and maturity

Composer is the product-independent message composition surface for human
conversation, team communication, and AI-assisted conversation. It is not a
variant of Textarea or Rich Text Editor. The Reply/Quote split below was
approved for the design direction on 2026-12-17. This draft records that
decision and its current Figma representation; it does not certify the
complete Composer contract, publication readiness, or runtime parity.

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
- Provide RTL and LTR authoring masters so the marker remains at logical
  Start (right in RTL, left in LTR). Direction controls marker placement;
  it does not dictate the quoted text's direction or alignment. Set text
  direction/alignment according to the quoted content, independently of
  the surrounding message or Composer direction.
- Keep the two direction-specific masters visually equivalent: same
  typography, marker geometry, spacing, color roles, and editable Text
  property. Do not add a global Composer Direction variant solely for this
  internal composition.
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
and behavior are not finalized by this document. Reply navigation, when
provided, is a product-level composition of the sent Reply Preview and the
owning conversation flow, not a Composer component behavior or variant.
Source lookup, permissions, history loading and context restoration remain
product-owned.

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

## Figma representation — draft, verified 2026-12-17

Source: [Composer / Documentation](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25691-2175) on the `Composer` page.
[Curated Playground](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25691-2221).
[Original Reply & Quote exploration specimens (archive)](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25682-3020).

| Editable source | Representation |
| --- | --- |
| [Composer](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25578-137) | Original `Composer` set and all six interaction states preserved; prepared for Figma design-asset publication. |
| [Reply Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25652-1660) | Original approved Detached master, now standalone as `Composer / Reply Preview`, with three authoring properties: `Show remove`, `Context label`, `Message excerpt`. The previous appearance set retains the three superseded variants in the archive; no Appearance axis remains on the active source. |
| [Attachment Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25635-863) | `Composer / Attachment Preview`; Selected, Uploading, Ready, Error. |
| [Quote Block · RTL](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25682-1669) | `Composer / Quote Block`, editable text property; existing master identity preserved. |\n| [Quote Block · LTR](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25824-13138) | `Composer / Quote Block · LTR`, separate discoverable companion with the same editable Text property and logical Start marker on the left. |

The selected Reply specimen uses a neutral outlined default surface, no
elevation, 48px height, existing Large radius, compact 12/16 typography,
and the existing Ghost XS close Icon Button. The current composition has
6px separation from the Composer surface. These are current editable
specimen values, not a new token family. Quote uses the existing
Body/Compact/SM text style (14/20), secondary foreground, a 2px neutral
marker, and 8px spacing; text grows vertically with available width.
The RTL and LTR masters differ only in marker placement and default text
alignment for their respective content direction; text alignment remains
independently overridable when the quote language differs from the layout.
The LTR companion is also demonstrated in the Conversation Message Quote-only
specimen; this confirms composition use without changing the Message variants.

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
Reply Preview (25652:1660), and RTL Quote Block (25682:1669) plus its LTR
companion (25824:13138) are physically inside Section 03. All four active master node IDs and keys are unchanged.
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

## Message Input behavior — reviewed component contract

The following defaults define the reusable Composer interaction contract.
They describe design-system behavior, not a runtime API. A consuming product
may choose a different submission policy only when its workflow requires it
and the alternative remains keyboard- and assistive-technology-operable.

### Growth and overflow

- Preserve the existing one-line minimum (20px text line height), 12px
  Surface padding, 8px gap and 32px Primary Action specimen.
- Message Input auto-grows with content up to a maximum 120px content
  viewport (six 20px lines). Beyond that limit, the editable message body
  scrolls internally.
- The scroll viewport owns only the editable message body. Quote content
  inserted into the draft scrolls with that body. Attachment and Reference
  regions, detached Reply Preview, Action Area and Bottom Accessory remain
  outside that scroll viewport.
- The consuming conversation layout must provide a usable available height,
  especially in constrained panels and with a mobile keyboard. The Composer
  must not cover the active caret or focused controls; the surrounding
  layout owns viewport/panel resizing and overall overflow when contextual
  regions exhaust available space.
- No global height token, size axis or resize handle is introduced.

### Keyboard and editing

- Preserve native text-editing behavior and the platform's standard Tab
  navigation. The editor is one stop in the sequential focus order; nested
  actions remain independently focusable in DOM/logical reading order.
- On desktop, Enter submits only when the editor owns the key event, the
  draft is eligible, no composition session is active, and no editor
  suggestion/command surface consumes the key. Shift+Enter inserts a
  newline.
- During IME composition, Enter MUST commit the composition and MUST NOT
  submit the message. Implementations must use the platform composition
  state (for example `isComposing` / equivalent), not timing heuristics.
- When a Mention, Reference suggestion, or other editor-owned popup is open,
  its documented keyboard model owns the relevant keys (including Enter,
  Escape and arrow keys). Enter selects/accepts the active suggestion where
  appropriate; it does not also submit. Escape dismisses the active popup
  before any higher-level dismissal behavior.
- Outside an active popup, Escape does not clear the draft, remove context,
  or cancel generation by default.
- The visible Primary Action remains an explicit submission route. On
  touch/mobile, do not assume a hardware Enter shortcut; use the platform
  keyboard's action affordance only when its behavior is clear and does not
  remove access to newline insertion. Preserve an explicit way to insert
  newlines on mobile.
- Do not introduce Composer-specific arrow-key navigation between toolbar
  controls. Native Tab/Shift+Tab and each nested component's own interaction
  contract remain authoritative.

### Focus order and restoration

- Keep visual order, DOM order and logical RTL/LTR order aligned. The
  recommended sequence is editable Message Input, visible Start Actions,
  visible End Actions (including Primary Action), then any subsequent
  controls in the consuming composition. Hidden optional regions contribute
  no focus stops.
- Reply Preview, attachment/reference previews and Bottom Accessory are
  not focusable as containers unless their own content contains an actual
  interactive control. Every nested remove/retry/action control retains its
  own accessible name and focus behavior.
- When an item is removed while focus is on its remove action, move focus
  deliberately to the next logical item action; if there is no next item,
  move to the previous item action; if the collection becomes empty, return
  focus to the control that opened/added the collection or to the editor
  when that trigger no longer exists. Do not leave focus on a removed node
  or send it to the document body.
- When a popup closes, return focus to its invoking control unless the
  user's action intentionally moved focus to a newly created context.
- When Reply/Quote context is removed, preserve editor focus and draft
  selection if focus was in the editor. Do not steal focus for passive
  context updates.

### Submission eligibility and states

- A non-whitespace message body is the default minimum condition for enabling
  Send, provided submission is permitted and required content is ready.
- Reply, Quote, Reference or other context alone does not make an empty
  message eligible. Quote-only and ready-attachment-only submissions are
  consuming-product policies; Composer does not assume they are allowed.
- If a selected attachment must finish uploading before submission, Send
  remains unavailable until it is ready. A failed required attachment
  prevents submission until it is retried successfully or removed.
- Preserve the draft and all context on failure. Never silently drop an
  attachment or clear user-entered text after a failed submission.
- Disabled/unavailable reasons must be available as persistent explanatory
  text or a programmatic description where needed; a tooltip alone is not
  sufficient.
- Filled, Composer State and nested Primary Action State remain independent
  Figma properties. The consuming implementation owns the actual eligibility
  logic and configures the nested Icon Button accordingly.

### Generation and cancellation

- For a single-response-at-a-time AI conversation, the consuming composition
  may replace Send with Stop in the same Primary Action position while a
  response is being generated.
- Stop is available only when the underlying operation can actually be
  cancelled. It is a distinct action with an accessible name such as
  “Stop generating”; it is not a disabled Send button.
- Stopping generation must not clear a subsequently prepared draft. Preserve
  the draft and its selection.
- Whether generation is interruptible, concurrent submissions or queues are
  supported, and whether partial results persist belongs to the consuming
  product/runtime. Composer does not prescribe those business rules.

### Semantics and accessible naming

- Implement Message Input with a native multiline text-entry control
  (textarea or an equivalent platform-native editor where rich text is
  required). Do not use a generic container with simulated textbox behavior.
- Provide a persistent accessible label for the editor. Placeholder text is
  supplementary and MUST NOT be its only accessible name. The consuming
  product supplies the actual localized label and placeholder.
- Icon-only actions use the shared Icon Button contract and have meaningful,
  localized accessible names. Tooltip text supplements, but does not replace,
  the accessible name.
- Non-interactive Reply/Quote summaries, attachment metadata, References and
  Bottom Accessory content remain ordinary content in reading order; do not
  assign interactive roles to their containers.
- Each attachment exposes its filename and meaningful type/status
  information. Remove and Retry are separate named actions. Reference chips
  use the canonical Chip semantics; Composer must not redefine them.
- Validation/error text is programmatically associated with the editor or
  relevant control. Expose invalid state only while the corresponding
  validation error is active.
- Expose upload progress/failure, submission success/failure and generation
  status through the least interruptive appropriate status mechanism.
  Routine progress/status updates must not repeatedly interrupt typing.
  Do not move focus to a spinner or status message. Use an assertive alert
  only for genuinely urgent information.
- Do not add `role="application"`, custom toolbar roles, or live regions
  to the entire Composer by default.

### Pointer, touch and responsive operation

- Every nested interactive action meets the shared 24×24 CSS px minimum
  target-size requirement or a documented WCAG exception. Frequent touch
  actions should use the larger shared JV target guidance where practical.
- All actions must work without hover. Drag-and-drop attachment support, if
  offered, must have an equivalent file-picker action; dragging cannot be
  the only way to attach a file.
- Narrow layouts may wrap or reflow action groups according to their Slots,
  but must preserve logical order, access to Primary Action and visible
  focus. Do not solve overflow by clipping focusable controls.
- RTL/LTR changes visual/logical ordering, not the underlying keyboard
  sequence or semantic relationships.

### Testing required before accessibility sign-off

- Keyboard-only: Tab/Shift+Tab order, Enter, Shift+Enter, Escape, open
  suggestion navigation, popup ownership, and focus restoration after
  remove/retry/close actions.
- IME: verify Enter commits composition without submitting for representative
  Persian and other supported input methods.
- Screen reader: inspect editor name/role/value, action names, error
  descriptions, attachment status, and async status feedback in the
  supported browser/assistive-technology matrix.
- Pointer/touch: verify target dimensions, no hover-only actions, file-picker
  alternative to drag-and-drop, and operation with the on-screen keyboard.
- Responsive/RTL: verify narrow widths, zoom/reflow, caret visibility,
  scrollable draft behavior and logical focus order.
- Failure paths: upload failure/retry/removal, submission failure, generation
  cancellation, and preservation of draft/context.

These are the approved design-system defaults. Runtime implementation,
browser/assistive-technology testing and Storybook parity remain separate
implementation/release gates and are not claimed by this design contract.

## Remaining publication and implementation gates

- Actual Figma Library publication and external consumer regression remain
  unperformed; the Composer asset remains unpublished pending owner review.
- Live LTR authoring support is not established by the static direction
  reference. The reviewed contract requires logical RTL/LTR behavior, but
  automatic Figma mirroring is not claimed.
- Runtime implementation, exact editor API, storage/serialization,
  Storybook parity and executable tests remain outside this design task.
- The keyboard, semantics, focus, pointer and status contracts above are
  design requirements. They are not evidence that runtime behavior has been
  implemented or tested.

The design-system interaction and accessibility defaults are now defined.
The component remains Draft until the outstanding design publication gates
and required visual/owner review are complete. Do not infer runtime parity
or accessibility certification from this documentation.
