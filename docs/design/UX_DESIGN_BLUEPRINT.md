# Vedic AI — UI Design Blueprint

> Status: design proposal for owner review. This document is not a Figma file and does not claim that a Figma prototype has been created. The Figma artifact/link should be added after the design is reproduced and reviewed in Figma.

## Goal

Create a coherent, premium, chat-first Vedic astrology experience across desktop and mobile web while preserving the existing product capabilities. This is a design-only handoff: no application code, API, authentication, Supabase, calculation-engine, environment, or deployment changes are included in this branch.

## Product and UX principles

1. **Chat is the primary workspace.** Users should be able to ask a general Jyotish question immediately and add a birth profile when they want chart-grounded answers.
2. **Chart data must be distinguishable from interpretation.** Never use decorative sample values as if they were a real calculated chart.
3. **Birth details are sensitive.** Explain why date, exact local time, and birthplace are requested; show the selected timezone and location for confirmation.
4. **Calm, premium, readable.** Avoid dense dashboards, excessive gradients, visual noise, and unnecessary animation.
5. **Hindi and English both belong in the layout.** Long Devanagari text, mixed-script content, and narrow mobile widths must remain readable.
6. **Accessible by default.** Keyboard navigation, visible focus, semantic controls, sufficient contrast, reduced motion, and clear error messaging are part of the design.

## Visual direction

The current codebase already establishes a dark celestial palette with warm gold accents and serif display typography. Refine that direction rather than introducing a second visual identity.

### Design tokens

| Token | Proposed value | Use |
| --- | --- | --- |
| Canvas | `#080A10` | Main app background |
| Sidebar | `#10120F` | Navigation surface |
| Surface | `#151711` | Cards and panels |
| Raised surface | `#1C1E18` | Menus, dialogs, elevated cards |
| Primary text | `#F0EEE7` | Main copy |
| Secondary text | `#B9B5A8` | Supporting copy |
| Muted text | `#8B887D` | Metadata and hints |
| Antique gold | `#D4B77A` | Primary accent and selected states |
| Gold highlight | `#F0D99B` | High-emphasis accent |
| Sage | `#91B48C` | Positive status only |
| Border | `rgba(255,255,255,.09)` | Dividers and card edges |
| Danger | `#D97770` | Destructive/error state |

Typography:
- Display: Playfair Display or existing serif display family, used sparingly for page titles.
- UI and body: Plus Jakarta Sans / system sans-serif.
- Body copy: 14–16 px with comfortable line height.
- Metadata: never below 11 px; do not rely on tiny uppercase text for essential instructions.

Shape and motion:
- Cards: 12–16 px radius; dialogs: 18–22 px.
- Borders should define hierarchy more often than shadows.
- Use short, restrained transitions. Respect `prefers-reduced-motion`.
- Avoid decorative motion behind text or interactive controls.

## Screen inventory and layout requirements

### 1. Marketing / landing page

- Keep a clear headline, short explanation, and one primary action to enter the product.
- Navigation: Experience, How it works, Our approach, Sign in.
- Feature and process sections should explain the product without promising predictive certainty.
- Privacy and terms remain reachable from the footer.
- Mobile: collapse navigation into an accessible menu; stack hero content and artwork without horizontal overflow.

### 2. Main chat workspace

Desktop (1440 px reference):
- Left sidebar: brand, New chat, conversation history, links to Kundli / reports / palm reading / settings where those routes exist, and account area.
- Main column: top bar, conversation or welcome state, message history, suggested prompts, and composer anchored near the bottom.
- Keep message width readable (roughly 680–760 px); do not stretch long paragraphs across the full viewport.
- Top-bar actions should not compete with the message composer.

Mobile (390 px reference):
- Replace the persistent sidebar with a compact header and accessible navigation drawer or bottom navigation, based on existing route structure.
- Keep the composer visible without covering the last message or keyboard focus.
- Ensure the message area accounts for safe-area insets and the on-screen keyboard.
- Do not place essential actions only in hover states.

### 3. Welcome / empty chat state

- Brief greeting and one-sentence explanation.
- 3–4 suggested prompts grouped by intent: learn a concept, understand a chart placement, explore a nakshatra, or ask a general question.
- Clear distinction between general answers and chart-grounded answers.
- No fake conversation history, chart values, or live status claims.

### 4. Conversation state

- Visually distinguish user and assistant messages without relying on colour alone.
- Support markdown, lists, tables, long Hindi/English responses, and copy actions.
- Provide a clear loading/streaming state and a retryable error state.
- Keep the selected language and current chart context visible when relevant.
- Preserve focus and announce new assistant responses accessibly.

### 5. Birth profile dialog / page

Fields:
- Optional name.
- Date of birth.
- Exact local time of birth, with explicit local-time label.
- Birthplace search and candidate selection.

States:
- Initial form, validation errors, searching, no results, multiple candidates, selected candidate, and submission.
- Display selected city/region, coordinates where useful, and resolved IANA timezone before calculation.
- Include a concise privacy explanation near the form.
- Never imply a chart exists before a successful calculation response.

### 6. Kundli / chart result

- Summary header: profile label, confirmed birth details, calculation status, and engine/version metadata when available.
- D1 chart and planetary placements should be the primary content.
- Planet table: graha, sign, degree, house, nakshatra/pada, and retrograde status only when supplied by the calculation payload.
- Dasha and divisional-chart sections must be clearly labelled experimental or unavailable unless supported by validated data.
- Provide expandable explanations instead of showing every technical detail at once.
- Empty/error states must explain what is missing; never substitute fabricated chart values.

### 7. Reports / saved library

- List only reports returned for the authenticated user.
- Each item: title/profile label, date saved, and clear open/delete actions.
- Include loading, empty, error, and delete-confirmation states.
- Do not show private report details in unauthenticated UI.

### 8. Login / authentication

- Minimal passwordless email sign-in flow.
- Explain the next step after email submission.
- Include invalid email, sending, rate-limited, expired-link, and callback-error states.
- Do not imply Google OAuth is available unless it is actually configured.

### 9. Settings / account

- Separate appearance, language, account, and privacy actions.
- Clearly label destructive account/data actions and require confirmation.
- Do not imply settings are persisted unless the existing implementation confirms it.

### 10. Palm reading

- Preserve the current capture/upload workflow and its guidance overlays.
- Prioritize camera permission, framing guidance, preview, retake, and confirm states.
- On mobile, camera controls must remain reachable with one hand and respect safe areas.
- Make clear that any interpretation is traditional/reflective and not a factual diagnosis or guarantee.

## Responsive breakpoints

| Name | Width | Layout intent |
| --- | ---: | --- |
| Small mobile | 360 px | Single column; compact navigation; no horizontal scroll |
| Mobile | 390 px | Primary mobile reference |
| Tablet | 768 px | Collapsible navigation; flexible content width |
| Desktop | 1366–1440 px | Sidebar plus centered content workspace |
| Wide desktop | 1920 px | Preserve readable content max-width; do not over-expand text |

Use content-driven breakpoints where possible. Test at 360×800, 390×844, 768×1024, 1366×768, 1440×900, and 1920×1080.

## Component inventory

- Brand mark and wordmark
- Desktop sidebar and mobile navigation
- New-chat button and conversation item
- Top bar and status/context pill
- Suggested prompt card
- User message and assistant message
- Markdown response renderer
- Chat composer, send button, and attachment/voice affordances only where already supported
- Birth profile fields and location candidate card
- Chart summary, planetary table, dasha timeline, expandable explanation
- Report list item and delete confirmation
- Dialog, dropdown, tooltip, toast, skeleton, empty state, error state
- Accessible button, input, select, and focus styles

## Figma deliverables required before implementation

Create a Figma file containing:
- Desktop frames at 1440 px for landing, chat empty, active conversation, birth profile, chart result, report library, login, and settings.
- Mobile frames at 390 px for landing, chat, navigation, birth profile, chart result, reports, and login.
- Tablet adaptations at 768 px for chat, birth profile, and chart result.
- Reusable components and variants for navigation, buttons, fields, cards, messages, dialogs, loading, empty, and error states.
- Colour, typography, spacing, radius, and breakpoint tokens.
- Prototype links for the main flow: landing → chat → birth profile → location confirmation → chart result → follow-up chat.
- Figma URL and exported frame previews added to this document after creation.

## Implementation boundary

When this design is approved, implementation must remain UI-only:
- Allowed: React components, layout, CSS/Tailwind, responsive behavior, visual states, accessibility, and UI-level tests.
- Not allowed without separate owner approval: API routes, server actions, auth behavior, Supabase schema/RLS, secrets or environment variables, AI provider integration, astrology calculations, external service configuration, and deployment settings.

## Review checklist

- [ ] Owner approves the visual direction and screen inventory.
- [ ] Figma file and prototype URL are added.
- [ ] Desktop, tablet, and mobile frames are complete.
- [ ] Hindi/English long-content layouts are checked.
- [ ] Empty, loading, validation, and error states are represented.
- [ ] Chart UI does not present mock values as real calculations.
- [ ] Owner approves the Figma handoff before any UI implementation starts.
