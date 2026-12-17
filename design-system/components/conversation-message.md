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
---

# Conversation Message

## Purpose and scope

Conversation Message is a product-independent container for authored or generated conversation content. Bubble is a presentation, not a message type. Ownership, sender role, logical alignment, and presentation are independent. Permissions, delivery/generation state, and product-specific content are supplied by the consuming product.

This draft records design intent and the current Figma authoring contract. It does not assert runtime parity or readiness for publication.

## Anatomy and composition

- Message container: logical alignment and width policy.
- Optional author identity: name, avatar or icon.
- Message Surface: optional Reply, Content and Attachments slots.
- Optional Metadata and Actions outside the Surface.

Absent regions collapse without reserved whitespace, except explicitly reserved action placement under an approved interaction pattern. Content accepts text or composed content. Do not introduce sender-role or product-specific content variants.

## Presentation and direction

The main Message has Presentation (Bubble / Plain), Alignment (Start / End) and Direction (RTL / LTR) axes. RTL is the canonical authoring direction. Start is right in RTL and left in LTR; End is the opposite. Text direction and alignment within Content remain independent from container placement.

For AI conversations, the proposed default composition is a neutral user Bubble and full-width Plain assistant response. Human conversations can use two-sided bubbles; team threads can use Plain messages with identity and metadata.

Use existing typography, semantic surface, foreground, spacing and radius foundations; no new token is introduced. Use Body/SM for ordinary message text. Current Bubble padding is 12px horizontal and 8px vertical, radius Large (12px), and background surface/muted.

## Responsive design intent

- Short Bubble content hugs its content; do not make every message fill its lane.
- For ordinary human chat, use a maximum Bubble width of 80% of the available conversation lane, capped at 480px.
- Where narrow space or attachments require additional room, the Bubble may expand up to available lane width, subject to the same 480px cap. This is a content/available-space consideration, not a new breakpoint or token. The precise conditions for that exception remain open.
- Plain uses the available assigned width. The surrounding conversation pattern owns any broader readable-column constraint.
- Avoid horizontal overflow of ordinary message content; genuinely two-dimensional content may use a local overflow region according to the existing accessibility contract.

### Figma authoring gap

The standalone Bubble Surface master has a 480px maximum; complete Message masters retain the 360px lane / 288px nested Surface authoring default. The default Bubble text retains its 264px maximum to preserve ordinary Hug behavior. The redundant Content Slot maximum has been removed. For explicitly sized direct Surface instances, replace the default text with a Fill text node in the Content Slot; the 384px and 480px surfaces were measured with 360px and 456px content respectively. The default complete Message was checked after this change: no new overflow was observed in the existing 320px, 480px and 720px long-text specimens, but the complete Message at 240px still has a 288px Surface and overflows. Do not treat explicit direct-Surface composition as automatic nested-instance reflow. Do not introduce a width variant or token merely to hide this gap. A further temporary complete-Message test (RTL/LTR, 240px/360px, text, attachment-only and reply) checked Hug reply/attachment slots with replacement content. It did not resolve the 288px Surface at 240px and introduced content-fit failures in the test. All experimental master changes were reverted.

**Additional parent-driven reflow diagnostic (2026-12-17):** In an actual Auto Layout parent, a Message instance set to Fill becomes 240px wide, but its nested Bubble Surface remains 288px when that Surface is Hug. A diagnostic clone configured with Surface Fill, Content/Reply/Attachments slots Fill, and the nested Reply Preview and Attachment instances Fill reflowed to a 240px Surface and 216px inner slots, with no measured overflow. The same Fill configuration expands short content from a 52px Hug Surface to the 288px cap in a 360px lane. A five-column 80% Grid track also does not constrain a 228px Hug Surface to its 192px cell. The live Plain Surface masters also have Reply and Attachments slots fixed at 360px (Content alone is Fill); these require correction in any Fill architecture. These tests establish the trade-off: the tested native Figma layouts do not combine content-hugging with automatic parent-relative width clamping. The unresolved owner choices are (a) use Fill as the default Bubble width and accept full-width short messages, or (b) approve a Message-level Width mode (Hug / Fill), implemented as a variant axis or separate responsive wrapper, preserving the current default but requiring designers to select Fill for narrow or attachment-heavy contexts. No width property, variant, token, breakpoint, or master change is approved by this diagnostic. See the non-normative [Master reflow architecture exploration](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25754-2183). Use direct Surface authoring with explicit lane constraints for narrow compositions; the complete nested Message reflow remains an explicit authoring gap, not an approved width exception. The [240px full-composition specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25725-6309) combine direct Identity, Bubble Surface, Metadata and Actions instances in RTL and LTR. Both lanes measure 240px, with 216px Content and Attachment slots and no measured horizontal overflow. This is an explicit authoring workaround, not automatic resizing of the nested Message master.

Plain Surface Content slots are FILL in both RTL and LTR masters, but Reply and Attachments slots remain FIXED at 360px; their nested Reply Preview and Attachment instances are Fill. The earlier direct Surface specimens at 240px, 320px and 480px did not establish parent-driven reflow of those fixed slot containers. If the Fill architecture is approved, both slots must become FILL in both Plain directions as well as in Bubble. This is a live Figma authoring contract gap, not runtime evidence.

## Reply versus Quote

A Reply Preview references a prior message. It carries the source identity and a compact excerpt; both are visually truncated where necessary, while full source information must remain accessible. The Message Surface Reply slot prefers the sent RTL/LTR variants. Sent previews do not include draft dismissal.

The Composer owns the detached draft Reply Preview and its remove action. Preserve that approved authoring composition. The Message-side historical Draft variants are retained for existing exploratory instances, not recommended insertion targets.

Quote Block is authored message content, not a reference preview. Reuse the existing Composer Quote Block in the Message Content slot; it wraps to the available width rather than applying the one-line Reply truncation contract. Reply and Quote can coexist. Source navigation and unavailable-source treatment are proposed below for owner review. Shared Reply internals remain open; do not infer them from visual similarity.

## Attachments

Persisted file and image content uses the Attachments slot. Upload, progress, retry and draft removal belong to the authoring flow. Sent attachment operations are supplied by the consuming product. Attachment-only and multiple-attachment composition are supported in the design. Essential truncated filenames require a usable full-information path.

### Figma attachment authoring and Composer boundary

Live Composer Attachment Preview (node 25635:863) uses Selected / Uploading / Ready / Error, a 168px default width, 32px media slot and muted surface. Persisted Message Attachment (node 25592:836) uses File / Image, a 264px default width, 48px image preview and outlined default surface. Both use 8px padding and 6px radius. Keep the contextual geometry and lifecycle separate; do not merge them merely because they represent the same file. Draft remove/upload retry belong to Composer; persisted operations such as open/download belong to the consuming message product. No change was made to Composer.

The existing Preview slot property on Image was disconnected from its editable visual node. It is now connected to a real 48×48 Slot with the original placeholder retained inside it. The property ID is preserved. Fresh thumbnail replacement and existing image-instance preservation were checked in Figma.

### Figma authoring discoverability

The main Message exposes its existing Identity, Surface, Metadata and Actions nested instances in all eight variants. Designers can configure Name/Visual, Reply/Content/Attachments and visibility, Timestamp/Edited/Status, and Actions Slot from the exposed instance groups. Keep nested Presentation and Direction aligned with the parent axes; their independent exposure is an authoring caveat, not a new design axis. No component key, variant count, or default visibility changed.

## Metadata, actions and lifecycle

Metadata and Actions are optional compositions, not lifecycle axes. The consuming product supplies permitted actions and status. Reuse Icon Button for one-time actions. Persistent feedback selection must not be represented as an ordinary Icon Button state; the shared Toggle Button contract is still draft. Preserve partial content for interrupted or failed generation where permitted by the product.

### Action placement — proposal for owner review

- AI responses: persistent footer for relevant permitted actions, in logical order Copy, Regenerate/Retry, Overflow. Do not expose unavailable or misleading actions. Partial content remains readable and copyable where permitted.
- Human chat: stable persistent Overflow near the bubble; optional quick actions appear in a side rail on hover/focus when available space permits. The Overflow position and message geometry must remain unchanged. All permitted quick actions remain available through the Menu, whether the duplicates are visible or not. Do not reserve an empty vertical toolbar row. In narrow layouts, use persistent footer Overflow rather than overlapping adjacent messages. The side-rail composition is a pattern, not a new Message variant.
- Touch: persistent Overflow, using Medium (40px) Icon Button in the specimen, and canonical Menu. No required command may depend on hover, long press, or swipe. Do not show an empty Overflow if no commands are available.
- Use permitted commands rather than sender role to decide visibility. Copy and Edit may be quick actions; Reply uses a text Menu command until a dedicated icon is available. Delete is a Danger Menu Item and an entry point, not final destructive confirmation. Confirmation and authorization are product-owned. Retry and Regenerate are distinct product actions even if they use the same icon.
- Keep keyboard access through the stable trigger. Keep any revealed controls visible while they have focus; Escape dismisses the Menu according to its contract and restores focus. Hover-only duplicates must not introduce hidden Tab stops or reorder the stable trigger. Use the existing Icon Button Tooltip, accessible-name, and shared focus contracts. The exact keyboard order for optional quick duplicates remains to be validated.

The Figma desktop two-message example measured 40px row heights in Rest, Hover and Focus; Overflow kept the same x position for each respective message. Clipping was disabled on the Actions Slot and Attachment Action Slot so they do not clip the canonical focus effect. The focus effect is present in the authored Icon Button Focus state, but it was not visible in the reviewed action specimen screenshot; visual/keyboard focus verification remains incomplete. No new variant or token was introduced.

### Scoped action emphasis

Owner-approved visual direction for Message Actions only: supporting neutral Copy, Edit, and optional Regenerate actions use `fg/secondary` for the icon in Enabled (rest). The persistent Overflow entry point and essential Retry retain the normal Ghost foreground, `fg/primary`. Distinguish optional Regenerate from essential recovery Retry by the action's purpose, not by its glyph.

This is an explicit, limited composition exception to the ordinary Ghost Icon Button enabled foreground mapping, not a new global Icon Button Style, Emphasis/Tone property, token, or permission to recolor arbitrary icons. Preserve the canonical Ghost backgrounds, size, hit target, Tooltip, accessible name, focus treatment and Hover / Focus / Active / Disabled state mappings. Apply the secondary foreground only in Enabled; do not carry the rest override across state swaps. In Figma the scoped binding is authored on the nested icon of the relevant Enabled instances and the default Copy actions in the Actions set; a direct-instance state-swap diagnostic verified that the nested `fg/secondary` override persists in Hover, Focus, Active and even Disabled. A state change alone is therefore not sufficient. Author non-Enabled specimens using fresh canonical Ghost instances with the intended icon, or explicitly restore and verify the canonical foreground for the destination state. Do not reset unrelated instance properties. Independent state specimens verify `fg/primary` for Hover, Focus and Active, `fg/disabled` for Disabled, `fg/secondary` for supporting Enabled and `fg/primary` for Overflow Enabled. The independent Focus specimen retains the two canonical focus effects. This is static Figma authoring evidence, not automatic prototype or runtime state behavior. Do not use manual opacity, `fg/tertiary` (auxiliary metadata), or `fg/disabled` for operable actions.

The existing semantic values in JobVision and Cando resolve to #515151 (Light) and #C1C1C1 (Dark) for `fg/secondary`. Calculated contrast on `surface/default` and `surface/muted` is respectively 7.94:1 / 7.41:1 (Light) and 8.84:1 / 5.85:1 (Dark), exceeding the 3:1 non-text identification threshold for enabled action icons. These are resolved-token contrast calculations, not runtime or interaction verification. Restrict this treatment to compatible surfaces and validate other placements separately. The general Icon Button contract and semantic token definitions are unchanged.

The [independent state specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25721-2006) document the required state mapping and authoring warning. The revised [Message Actions specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-4675) and [Actions master](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25593-350) show the distinction. Broader low-emphasis Icon Button support would require separate review of the owning Icon Button contract; do not infer a runtime prop from the Figma binding.

### Reply navigation — proposal for owner review

When the original is available and the viewer is authorized, the sent Reply Preview may act as one navigation target with a visible link cue on the source identity (for example “در پاسخ به مریم”). Expose a descriptive accessible name for the source-message destination; do not nest interactive controls inside the preview. Activating the preview reveals the original in context and provides an orientation/focus path for keyboard users. It must not select or edit that message. Use passive, noninteractive preview when navigation is not available, and a neutral unavailable placeholder when necessary. Never leak protected author, excerpt or attachment information. Source lookup, history loading, permissions, deletion, failure feedback and context restoration belong to the conversation/product flow. Quote Block is not a source-navigation control.

### Inline editing — proposal for owner review

For plain-text messages with editing permission, replace the read-only content at the message location with the existing Textarea and explicit Primary Save / Ghost Cancel. Focus the editor on entry and provide a descriptive accessible name even when its visible label is hidden. Retain the original until save succeeds. Prevent duplicate submission while saving; pending cancellation depends on product semantics. On save failure, preserve the draft, communicate the error without treating a network failure as invalid field input, and allow retry or cancellation. On successful save, restore the readable message and display Edited metadata; Cancel restores the original without sending another message. Return focus to the initiating action or stable Overflow when practical. Structured/rich content requires its owning editor rather than coercion to plain text. Attachment edit permissions, simultaneous edits, and AI regeneration/branching semantics remain product-owned or unresolved. Do not add a new lifecycle variant to Message for this composition.

The above are design specimens rather than wired interaction or runtime evidence. Selected feedback remains deferred until the shared Toggle Button contract is complete.

## Accessibility and known gaps

Follow the shared responsive and zoom, focus, keyboard and dynamic-content guidance. Preserve reading order, access to essential actions, and meaningful mixed-direction content; a hover-only tooltip cannot be the sole way to obtain essential truncated information. Do not announce every animation/streaming frame or move focus merely because status updates.

Remaining review: complete Message narrow/wide reflow; owner review of proposed action placement, source navigation and inline editing; verify keyboard/touch/focus access, selected feedback and rich-content editing; Quote Block LTR authoring; comprehensive visual regression and usage examples. Runtime and assistive-technology testing have not been performed.

## Figma documentation organization

The current 2528px documentation frame follows the reviewed presentation-width baseline, with the original eight-variant Message set and an adjacent labeled axes/properties panel, source-linked Playground examples, and the six original internal component sets in Anatomy & composition. Usage notes remain concise; supplementary experiments and superseded diagnostics are grouped separately. Master node IDs, component keys and existing variant counts were preserved. The main set retains its unpublished underscore name. This organization does not imply publication approval or a global change to the presentation standard.

## Live Figma references

- [Conversation Message / Documentation](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25709-1938)
- [Conversation Message page, including supplementary exploration and archive](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25583-36)
- [Message Surface](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25592-929)
- [Message Reply Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25599-499)
- [Reply and Quote composition](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25688-1479)
- [Responsive authoring examples](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25697-4109)
- [Action access specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-4675)
- [Reply navigation specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-5171)
- [Inline editing specimens](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25701-5263)
- [Composer Quote Block](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25682-1669)

No legacy ATS component or shared foundation is changed by this draft.
