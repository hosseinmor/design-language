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

The standalone Bubble Surface master has a 480px maximum; complete Message masters retain the 360px lane / 288px nested Surface authoring default. The inner Bubble text limit remains 264px to prevent a verified default-instance regression. Direct Surface instances can be explicitly sized and their content can fill in narrow compositions; this is not evidence that the full nested Message instance automatically reflows to a percentage of its lane. Wide text utilization and full-Message reflow remain unresolved. Do not introduce a width variant or token merely to hide this gap.

## Reply versus Quote

A Reply Preview references a prior message. It carries the source identity and a compact excerpt; both are visually truncated where necessary, while full source information must remain accessible. The Message Surface Reply slot prefers the sent RTL/LTR variants. Sent previews do not include draft dismissal.

The Composer owns the detached draft Reply Preview and its remove action. Preserve that approved authoring composition. The Message-side historical Draft variants are retained for existing exploratory instances, not recommended insertion targets.

Quote Block is authored message content, not a reference preview. Reuse the existing Composer Quote Block in the Message Content slot; it wraps to the available width rather than applying the one-line Reply truncation contract. Reply and Quote can coexist. The exact source-message navigation behavior, unavailable-source treatment, and shared Reply internals remain open; do not infer them from visual similarity.

## Attachments

Persisted file and image content uses the Attachments slot. Upload, progress, retry and draft removal belong to the authoring flow. Sent attachment operations are supplied by the consuming product. Attachment-only and multiple-attachment composition are supported in the design. Essential truncated filenames require a usable full-information path.

## Metadata, actions and lifecycle

Metadata and Actions are optional compositions, not lifecycle axes. The consuming product supplies permitted actions and status. Reuse Icon Button for one-time actions. Persistent feedback selection must not be represented as an ordinary Icon Button state; the shared Toggle Button contract is still draft. Preserve partial content for interrupted or failed generation where permitted by the product.

Persistent AI footer, desktop hover/focus toolbar, and touch overflow have exploratory examples; their final placement, discoverability, focus behavior, selected feedback, retry and editing contracts remain open.

## Accessibility and known gaps

Follow the shared responsive and zoom, focus, keyboard and dynamic-content guidance. Preserve reading order, access to essential actions, and meaningful mixed-direction content; a hover-only tooltip cannot be the sole way to obtain essential truncated information. Do not announce every animation/streaming frame or move focus merely because status updates.

Remaining review: complete Message narrow/wide reflow; Reply source navigation and accessibility; final toolbar placement and keyboard/touch access; editing and selected feedback; Quote Block LTR authoring; comprehensive visual regression and usage examples. Runtime and assistive-technology testing have not been performed.

## Live Figma references

- [Conversation Message exploration](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25583-36)
- [Message Surface](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25592-929)
- [Message Reply Preview](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25599-499)
- [Reply and Quote composition](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25688-1479)
- [Responsive authoring examples](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25697-4109)
- [Composer Quote Block](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe?node-id=25682-1669)

No legacy ATS component or shared foundation is changed by this draft.
