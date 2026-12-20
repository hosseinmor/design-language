---
id: design-system.component.conversation-message
collection: design-system
type: component
title: Conversation Message
summary: Defines the draft design contract for composable messages in human conversations, team notes, and AI assistants.
knowledge_state: unverified
document_maturity: draft
owner: Design System team
related:
  - design-system.component.icon-button
  - design-system.component.toggle-button
  - design-system.accessibility.responsive-and-zoom
  - design-system.accessibility.focus-management
  - design-system.accessibility.dynamic-content-and-feedback
---

# Conversation Message

## Purpose and scope

Conversation Message is a product-independent container for authored or generated conversation content. Bubble is a presentation, not a message type. Sender ownership determines Bubble placement; presentation and content direction remain independent of ownership. Permissions, delivery/generation state, and product-specific content are supplied by the consuming product.

This draft records design intent and the current Figma authoring contract. It does not assert runtime parity or readiness for publication.

## Anatomy and composition

- Message container: logical alignment and width policy.
- Optional author identity: name, avatar or icon.
- Message Surface: optional Reply, Content and Attachments slots.
- Optional Metadata and Actions outside the Surface.

Absent regions collapse without reserved whitespace, except explicitly reserved action placement under an approved interaction pattern. Content accepts text or composed content. Do not introduce product-specific sender-role or content variants.

## Presentation and direction

The main Message has Presentation (Bubble / Plain), Sender (Other / Me), Direction (RTL / LTR) and Width (Hug / Fill) axes. Bubble supports Hug and Fill; Plain uses Fill only. RTL is the canonical authoring direction. Bubble Sender=Other uses logical Start (right in RTL, left in LTR); Sender=Me uses logical End. Plain always uses logical Start and Sender=Other as its Figma authoring value; this does not assert actual authorship. Text direction and alignment within Content remain independent from container placement.

For AI and human conversations, user-authored Bubble messages use the neutral `surface/muted` token; the assistant response remains full-width Plain. Team threads can use Plain messages with identity and metadata.

Use existing typography, semantic surface, foreground, spacing and radius foundations; no new token is introduced. Use Body/SM for ordinary message text. Generic Bubble, human-chat Bubble and AI user-message Bubble use `surface/muted`. Keep the assistant Plain response unfilled.

## Responsive design intent

- Short Bubble content remains content-hugging; do not make every message fill its lane.
- The Message exposes `Width=Hug` and `Width=Fill`. Use Hug for short Bubble content. Use Fill when text must wrap or Reply / Attachments need the assigned lane.
- Ordinary Bubble messages use an assigned lane up to 80% of the conversation lane. When narrow space or attachment content requires more room, the parent may assign the full available lane. The Bubble Fill Surface is capped at 480px.
- The surrounding conversation layout owns the 80% / full-lane track and any broader readable-column constraint. Message adds no viewport breakpoint or new token.
- Plain uses `Width=Fill` only and occupies the width assigned by its parent.
- Avoid horizontal overflow of ordinary message content; genuinely two-dimensional content may use a local overflow region according to the existing accessibility contract.

### Figma authoring contract

The canonical Message set retains ten existing variant identities. Bubble uses Width=Hug / Fill across both Sender values and directions; Plain uses Width=Fill and Sender=Other only. Two unpublished Plain End variants were removed after checking local page dependencies. Width is a Message-level variant axis because it controls the nested Surface sizing as well as the message composition.

- **Width=Hug (Bubble):** preserves the existing content-hugging Surface and default text cap (264px) / nested Surface cap (288px at the 360px authoring default). Use for short content; do not rely on it to wrap long text or constrain Reply / Attachments in narrow lanes.
- **Width=Fill (Bubble):** uses the internal `_Conversation Message / Bubble Surface · Fill` dependency. The Surface and Reply / Content / Attachments slots reflow to the assigned lane. The Fill Surface maximum is 480px. The Reply slot is stretch-enabled; Content and Attachments retain stretchable insertion.
- **Plain:** remains Width=Fill. Reply and Attachments slot insertion is stretch-enabled in both directions; the 240px full-composition instance was measured with all three slots fitting the assigned width.
- In Figma, set the Message instance itself to Fill in its parent Auto Layout / Grid, then select Width=Hug or Width=Fill. The parent conversation lane assigns the 80% ordinary track or the full available track for expanded / attachment-heavy cases. Figma does not switch Hug / Fill automatically; the author chooses the mode explicitly.
- Measured Figma specimens: 240px lane → 192px Message / Surface at 80%, or 240px at full width (216px inner slots); 360px lane → 288px at 80% (264px inner content); 720px lane → 576px at 80%, with the Bubble Surface capped at 480px (456px inner content). Short Hug content measured 52px in a 240px lane.
- These are Figma authoring measurements, not runtime, browser reflow or assistive-technology parity evidence. The earlier direct-Surface workaround and its 240px overflow diagnostic are retained as historical evidence in the [Figma exploration](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25754-2183); they are superseded by the current Message-level Width contract.

Known Figma authoring limitation: switching Width between Hug and Fill may reset visible content and slot overrides because the nested Surface identities differ. Select Width before customizing content. The owner accepted retaining the current architecture after isolated shared-Surface experiments did not preserve the full slot-property contract. Sender swaps within each Bubble Width and Direction preserved a text override in fresh Figma instances; Reply and Attachment override retention has not been verified. Plain + Sender=Me is not a valid variant combination.

## Reply versus Quote

A Reply Preview references a prior message. It carries the source identity and a compact excerpt; both are visually truncated where necessary, while full source information must remain accessible. The Message Surface Reply slot prefers the sent RTL/LTR variants. Sent previews do not include draft dismissal.

The Composer owns the detached draft Reply Preview and its remove action. Preserve that approved authoring composition. The Message-side historical Draft variants are retained for existing exploratory instances, not recommended insertion targets.

Quote Block is authored message content, not a reference preview. Reuse the existing Composer Quote Block in the Message Content slot; select the RTL or LTR companion according to the layout direction so its marker stays at logical Start. The quote text direction/alignment remains independent and follows its content. It wraps to the available width rather than applying the one-line Reply truncation contract. Reply and Quote can coexist. Source navigation and unavailable-source treatment follow the approved interaction decision below. Shared Reply internals remain open; do not infer them from visual similarity.

## Attachments

Persisted file and image content uses the Attachments slot. Upload, progress, retry and draft removal belong to the authoring flow. Sent attachment operations are supplied by the consuming product. Attachment-only and multiple-attachment composition are supported in the design. Essential truncated filenames require a usable full-information path. In RTL compositions, filename and file metadata align to the right; in LTR compositions, they align to the left. The preview/document affordance, file information and available action follow the logical reading order.

### Figma attachment authoring and Composer boundary

Live Composer Attachment Preview (node 25635:863) uses Selected / Uploading / Ready / Error, a 168px default width, 32px media slot and muted surface. Persisted Message Attachment (node 25592:836) uses File / Image, a 264px default width, 48px image preview and outlined default surface. Both use 8px padding and 6px radius. Keep the contextual geometry and lifecycle separate; do not merge them merely because they represent the same file. Draft remove/upload retry belong to Composer; persisted operations such as open/download belong to the consuming message product. No change was made to Composer.

The existing Preview slot property on Image was disconnected from its editable visual node. It is now connected to a real 48×48 Slot with the original placeholder retained inside it. The property ID is preserved. Fresh thumbnail replacement and existing image-instance preservation were checked in Figma.

### Figma authoring discoverability

The main Message exposes its Identity, Surface, Metadata and Actions nested instances in all ten variants. Designers can configure Name/Visual, Reply/Content/Attachments and visibility, Timestamp/Edited/Status, and Actions Slot from the exposed instance groups. Width is selected on Message; keep nested Presentation and Direction aligned with the parent axes. The ten retained component identities and keys are preserved. Default visibility is unchanged.

## Metadata, actions and lifecycle

Metadata and Actions are optional compositions, not lifecycle axes. The consuming product supplies permitted actions and status. Reuse Icon Button for one-time actions. Persistent feedback selection must not be represented as an ordinary Icon Button state; the shared Toggle Button contract is still draft. Preserve partial content for interrupted or failed generation where permitted by the product.

### Action placement — owner-approved design decision

- AI responses: persistent footer for relevant permitted actions, in logical order Copy, Regenerate/Retry, Overflow. Do not expose unavailable or misleading actions. Partial content remains readable and copyable where permitted.
- Human Bubble on desktop: keep Overflow visible at rest. Pointer quick actions (for example Copy and Reply) appear in a side rail on Hover when space permits. When keyboard focus reaches the persistent Overflow, the quick-action rail may also appear as visual context, but those duplicates are not keyboard targets. Keep the Overflow position and message geometry unchanged; do not reserve an empty action row. All permitted commands remain available through the Menu. In narrow layouts, use persistent Overflow only rather than overlapping adjacent messages. The side-rail composition is a pattern, not a new Message variant.
- Touch: persistent Overflow, using Medium (40px) Icon Button in the specimen, and canonical Menu. No required command may depend on hover, long press, or swipe. Do not show an empty Overflow if no commands are available.
- Use permitted commands rather than sender role to decide visibility. Keep action order stable and predictable across messages. Copy and Reply are suitable frequent quick actions; Edit may be a quick action when permitted. Less frequent or destructive commands such as Delete belong in Overflow. Reply uses a text Menu command until a dedicated icon is available. Delete is a Danger Menu Item and an entry point, not final destructive confirmation. Confirmation and authorization are product-owned. Retry and Regenerate are distinct product actions even if they use the same icon.
- Keyboard model: the persistent Overflow is the single sequential Tab stop for the human message action area. Quick-action duplicates are pointer-operable conveniences only; they are not additional Tab stops or keyboard targets. When Overflow receives visible keyboard focus, the side rail may be revealed visually, while the Focus ring remains on Overflow. The Menu provides keyboard access to every permitted command using the existing Menu keyboard contract. Do not create hidden Tab stops or reorder Overflow. Escape dismisses the Menu and restores focus according to its contract. Use existing Icon Button accessible-name and shared focus contracts.

The Figma desktop two-message example keeps the Overflow position stable in Rest, Hover and Focus. The Focus specimen shows one focused Overflow target; revealed quick-action duplicates are visual only. Clipping was disabled on the Actions Slot and Attachment Action Slot so they do not clip the canonical focus effect. The shared Focus/Default effect now renders visibly in the authored Icon Button Focus state after correcting all 28 Focus masters with a Figma-only 1% `surface/default` geometry fill. The Message Actions and Actions Slot ancestors do not clip the effect. This is verified Figma rendering, not runtime `:focus-visible` or keyboard/assistive-technology verification. No new variant or token was introduced.

### Scoped action emphasis

**Owner-approved visual direction — revised:** Message Actions use a lower-emphasis icon foreground at rest without changing the shared Icon Button component or its `Ghost` Style.

- Enabled/rest low-emphasis actions use `fg/tertiary`: Copy, Edit, Regenerate, optional Feedback, and persistent Overflow.
- Essential recovery Retry uses `fg/secondary` so it remains distinguishable from routine supporting actions.
- Hover, Focus and Active use the canonical `fg/primary`; Disabled uses `fg/disabled`.
- This mapping applies only to the nested icon in the Message Actions composition. It does not change Icon Button's global foreground mapping, introduce a new Style/variant/property/token, or authorize arbitrary icon recoloring.

This is an explicit component-composition exception to the general Semantic meaning of `fg/tertiary` (auxiliary low-priority metadata). Here it is used only for low-priority, operable Message action icons whose affordance and hit target are already established by the canonical Icon Button. It is not a generic “make it lighter” rule. Preserve the canonical Ghost backgrounds, size, hit target, Tooltip, accessible name, focus treatment and Hover / Focus / Active / Disabled state mappings.

Bind the nested icon fill to the existing semantic `fg/tertiary` variable in Enabled/rest. Do not use manual opacity or hard-coded color. Figma retains nested fill overrides when State changes (including Disabled), so a state change alone is not sufficient: use fresh canonical Ghost instances for non-Enabled specimens, or explicitly restore and verify the matching state binding. Do not reset unrelated instance properties.

The supported contrast context is the Message's `surface/default` or `surface/muted` surface. The existing semantic mappings resolve identically for JobVision and Cando: Light `fg/tertiary` is #6C6C6C (5.25:1 on default, 4.90:1 on muted); Dark is #8C8C8C (4.73:1 on default, 3.13:1 on muted). These calculated ratios exceed the 3:1 non-text identification threshold for the tested surfaces. Other surfaces, inverse contexts and arbitrary product compositions are not covered and must be checked separately. These are token-resolution/contrast calculations, not runtime verification.

The [independent state specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25721-2006) document the state mapping and authoring warning. The revised [Message Actions specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-4675) and [Actions master](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25593-350) show the scoped treatment. This is static Figma authoring evidence, not automatic prototype or runtime state behavior. Broader low-emphasis Icon Button support would require separate review of the owning Icon Button contract; do not infer a runtime prop from the Figma binding.

### Reply navigation — product-level pattern decision

**Architecture decision — approved:** Reply Navigation is a product-level pattern that composes the sent Reply Preview with the owning conversation flow. It is not a Conversation Message variant, state, property, or component API.

**Interaction decision — approved:** Activating the sent Reply Preview navigates to the original message in the same conversation. If the original is outside the loaded history, the conversation flow loads the required history before revealing it. Once revealed, the destination message receives a temporary highlight to help the user locate it. Navigation must not select or edit the destination message. The preview remains visible if the source message has been deleted or is unavailable to the viewer; in those cases, do not navigate to the source. Never expose protected author, excerpt or attachment information. Do not nest interactive controls inside the preview; expose a descriptive accessible name for the navigation target and provide an appropriate focus/orientation path after navigation. Source lookup, history loading, permissions, deletion handling, failure feedback and context restoration remain owned by the conversation/product flow. Quote Block is not a source-navigation control.

### Inline editing — product-level pattern decision

**Architecture and interaction direction — approved:** Inline Editing is a product-level pattern that composes the Conversation Message with the existing Textarea (or the owning rich-content editor). It is not a Message variant, lifecycle state, property, or new editor component. The shared design direction below is approved; eligibility, permissions, save semantics and detailed product policy remain product-owned.

For plain-text messages with editing permission, replace the read-only content at the message location with the existing Textarea and explicit Primary Save / Ghost Cancel. Focus the editor on entry and provide a descriptive accessible name even when its visible label is hidden. Retain the original until save succeeds. Prevent duplicate submission while saving; pending cancellation depends on product semantics. On save failure, preserve the draft, communicate the error without treating a network failure as invalid field input, and allow retry or cancellation. On successful save, restore the readable message and display Edited metadata; Cancel restores the original without sending another message. Return focus to the initiating action or stable Overflow when practical. Structured/rich content requires its owning editor rather than coercion to plain text. Attachment edit permissions, simultaneous edits, and AI regeneration/branching semantics remain product-owned or unresolved. Do not add a new lifecycle variant to Message for this composition.

This is a product-level composition, not a component specification. The Figma specimens are not wired interaction or runtime evidence. Product Knowledge owns eligibility, permissions, source availability, save semantics, history loading and failure policy. Selected feedback remains deferred until the shared Toggle Button contract is complete.

## Related conversation patterns and composition boundaries

These decisions define reusable composition guidance only. They do not add Message variants or transfer product permissions, persistence, delivery, or feature policy into this component contract.

### Message grouping and timeline

- Group consecutive human messages from the same author as a conversation-level pattern. Show author identity at the start of a group rather than repeating it on every message; start a new group when the author changes or the conversation context requires a new group.
- Timestamp placement and repetition are owned by the conversation timeline. A grouped presentation may show time at the end of a group and repeat it when a new group or meaningful time interval begins. AI response metadata remains attached to its response.
- Date Separator is an independent timeline element, not a Message variant. Use a low-emphasis centered treatment and support localized absolute and relative dates (for example, Today / Yesterday).
- System Event is independent from authored messages. It has no ordinary sender Bubble; it may use a neutral icon, concise event text and timestamp. Its alignment and event semantics are selected by the owning conversation pattern.
- **Generating Indicator — approved composition:** an independent AI conversation element for the pre-content preparing state, not a Message variant, Metadata status, or action. Use the full assigned conversation lane, aligned to logical Start. Replace it with the Plain Message when streaming content begins; do not replace streaming content with a permanent spinner. Preserve partial content on interruption. Product owns the task label and the generation lifecycle; this component does not own execution or cancellation.
- **Visual / Figma authoring:** use the existing Karbon AI spark in a fixed 16px decorative icon, `fg/tertiary`, with a task-specific Body/SM label in `fg/secondary`, 8px gap, and no surface or border. Icon precedes the label in reading order (right in RTL, left in LTR). Keep the label readable and allow wrapping for longer task labels in constrained lanes; do not conceal essential status by truncation. The [Generating Indicator master](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=26079-2384) exposes only Direction (RTL/LTR) and Label (text). RTL is the authoring default; localize the label independently from Direction. Compose the instance as a sibling of Message in the timeline. Existing Message variants, delivery status and attachment loading remain unchanged.
- **Motion:** subtle repeating illumination on the decorative icon only; do not rotate, scale, or move the icon or label. Stop when preparing ends. Reduced-motion equivalent is a static icon and the same persistent text. The private Figma [Activity motion dependency](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=26080-2342) demonstrates a 2.4s illustrative loop (0.25s hold + 0.95s ease-in-out each way), with a static phase; exact production timing remains subject to the shared motion contract. Do not announce animation frames, repeatedly announce an unchanged status, or move focus on state changes. Native prototype connections were inspected; runtime playback and assistive-technology behavior are not verified. The older F02 comparison remains historical exploration, not a competing authoring variant.

### Message actions and editing compositions

- Action visibility is capability- and permission-based, never inferred solely from sender role. Keep destructive or infrequent commands in Overflow; use stable, predictable ordering for the visible quick actions. AI-only actions remain in the AI response footer.
- Delete is offered only when permitted. Do not require a confirmation for every deletion; use confirmation only when the operation is consequential and cannot be safely undone. Prefer an Undo affordance when the product supports reversible deletion.
- If a deleted message has replies or other references, preserve its timeline position with a neutral tombstone so the conversation remains understandable. The referenced-message preview uses the same generic unavailable treatment for deleted and inaccessible sources; do not reveal which condition applies. If no reference depends on the message, the owning product may remove it from the timeline. Retention, hard-delete and audit requirements remain product-owned.
- Plain-text Inline Editing composes the Message with the existing Textarea in place. Keep the original content until save succeeds, prevent duplicate submission, preserve the draft on failure, and restore the original on cancel. On success return to the read-only Message and show Edited metadata. Rich/structured content uses its owning editor; do not add an editor or editing variant to Message.
- Rich Content Editing remains a product-level composition and is intentionally not specified as part of this component. The Message Content Slot renders the saved content; it does not own the editor.

### Replies, protected content and references

- Reply Navigation composes a sent Reply Preview with the owning conversation flow. Activating an available, authorized preview navigates to the original message in context, loads it when needed, and briefly highlights the target. If the source is deleted or inaccessible, show the same non-interactive generic state (“پیام اصلی در دسترس نیست”). Navigation, history loading, access checks and failure policy remain product-owned.
- Protected messages use a compact, fixed-size neutral placeholder whose dimensions do not reveal the hidden content length. Preserve timeline order and timestamp. Show author identity only when authorized. Do not leak protected content through Reply, Quote, attachment thumbnails, link previews, search snippets or copied text; hide content-dependent actions when access is absent.
- Quote is authored content; Reply is a reference to another message. Their visual and semantic roles must remain distinct. RTL/LTR Quote Block selection follows layout direction; the quoted text direction/alignment follows its own content.
- Mentions are rendered as semantic inline content in the Message slot. Mention creation and selection belong to Composer; activation and profile visibility remain permission-aware product behavior.
- Link previews are optional product-level compositions, not a required Message anatomy part. A visible link itself follows the shared Link contract.

### Attachments and rich content

- Multiple image attachments may use a responsive thumbnail grid; file attachments use a vertical list. Mixed image/file sets are supported. Do not let intrinsic attachment dimensions expand the Message beyond its assigned lane. For larger image sets, a +N affordance may summarize undisplayed thumbnails.
- Image thumbnails may crop to a consistent grid cell while the original image remains available in a dedicated Image Viewer. Viewer navigation and mobile full-screen behavior belong to the shared Image Viewer / owning product pattern, not Message.
- Composer draft attachments and sent Message attachments are separate lifecycle responsibilities. Upload, remove, retry and pre-send validation stay in Composer; sent attachments are displayed in the Message Attachments slot.
- Copy on a Message copies its textual content, not binary attachments. Code blocks may expose a scoped Copy action; tables should retain a useful tabular clipboard representation when supported. Give brief, non-disruptive success feedback.
- Long-message collapsing is controlled by the conversation container/pattern, not by a Message height variant. If collapsed, preserve access to the complete content and keep independently useful Code/Table interactions available.
- Truncated Reply previews and filenames need a usable access path to the full value; hover-only Tooltip is insufficient. Quote content wraps rather than inheriting the one-line Reply truncation rule.

### Metadata

- Timestamp and Edited are auxiliary low-emphasis metadata: use `fg/tertiary` in both RTL and LTR. A routine delivered/sent confirmation (label and icon) also uses `fg/tertiary`. Keep meaningful ongoing, interrupted, and protected-status labels/icons at the existing `fg/secondary`; errors retain `fg/error`. Preserve the existing semantic loading indicator, action affordances and state behavior. Edited remains near the timestamp; edit history, if offered, is a separate product-level pattern.
- Delivery status, retry eligibility, author identity and other metadata are shown only when meaningful and permitted. Retry of a failed outgoing message must not create a duplicate; AI Regenerate is distinct from retrying user delivery. Preserve partial or failed content where available.
- Metadata slots remain generic. ATS-specific role, vacancy or workflow information must not become fixed Message anatomy.

## Accessibility and known gaps

Follow the shared responsive and zoom, focus, keyboard and dynamic-content guidance. Preserve reading order, access to essential actions, and meaningful mixed-direction content; a hover-only tooltip cannot be the sole way to obtain essential truncated information. Do not announce every animation/streaming frame or move focus merely because status updates.

Visual regression — Figma authoring review completed for the current ten master variants; AI / human / team compositions; lifecycle specimens; RTL/LTR logical alignment; Reply and Quote including the LTR Quote Block composition; action Rest / Hover / Keyboard Focus and touch; responsive 240px, 360px and 720px lanes; rich content; attachment handoff including attachment-only; truncation; and protected-content views. No blocking clipping, overlap or direction-placement defect was observed in the reviewed specimens. This is a Figma visual review, not browser or runtime regression.

Remaining gates: selected feedback after the shared Toggle Button contract; registry validation and Figma publication / external-library consumer regression. Product-specific implementation policy for Reply Navigation, Inline Editing, deletion/retention and rich-content editing remains with each owning product. Icon Button inverse-surface foreground remains unresolved. Runtime `:focus-visible`, keyboard behavior, screen-reader announcements and assistive-technology testing have not been performed.

## Figma documentation organization

The current 2528px documentation frame follows the reviewed presentation-width baseline, with the 10-variant Message set and an adjacent labeled axes/properties panel, source-linked Playground examples, and the six original internal component sets and independent Generating Indicator source in Anatomy & composition. Usage notes remain concise; supplementary experiments and superseded diagnostics are grouped separately. The ten retained variant component IDs and keys were preserved. Existing default visibility remains unchanged. The public asset is named `Conversation Message`; the independent `Generating Indicator` is also prepared as a public asset. Internal composition dependencies retain underscore-prefixed names. Both assets are staged for library publication but are not yet published; external-library consumer regression remains a release gate. This organization does not imply a global change to the presentation standard.

## Live Figma references

- [Conversation Message / Documentation](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25709-1938)
- [Conversation Message page, including supplementary exploration and archive](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25583-36)
- [Message Surface](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25592-929)
- [Message Reply Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25599-499)
- [Reply and Quote composition](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25688-1479)
- [Responsive behavior · Width=Hug / Width=Fill](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25784-2479)
- [Action access specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-4675)
- [Reply navigation specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-5171)
- [Inline editing specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-5263)
- [Composer Quote Block · RTL](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25682-1669)
- [Composer Quote Block · LTR](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25824-13138)

No legacy ATS component or shared foundation is changed by this draft.
