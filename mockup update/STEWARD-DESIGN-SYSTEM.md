# Steward design system for Affiliate Platform

Use this guide to match the supplied Steward references when building Affiliate Platform screens. [The working mockup](../index.html) is the implementation reference for exact CSS, markup, and interaction states. Open it, choose **Sign in with Steward**, and use the role selector to see the available navigation.

## Visual direction

Use an off-white canvas and dark text in light mode. In dark mode, use a warm charcoal canvas, off-white text, and a brighter orange accent. Use warm hairline rules in both themes. Build the page around its heading, controls, and content. Use a border or divider to show where a list, section, or panel begins. Keep ordinary workspace surfaces flat. Reserve the overlay and shadow for dialogs and transient feedback. Use headings, labels, badges, and supporting text where they help someone identify content, navigate, or act.

## Design tokens

Reuse the CSS custom properties from [the mockup](index.html). Map them to the host application's theme when implementing outside the prototype.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--canvas` | `#fdfdfc` | `#161412` | Page, navigation, inputs, dropdowns, and dialogs |
| `--subtle` | `#faf8f5` | `#1d1915` | Light row hover |
| `--hover` | `#f6f2ed` | `#29231e` | Hover feedback on buttons, navigation, and dropdown choices |
| `--line` | `#e6ded4` | `#4b4239` | Hairline dividers and panel borders |
| `--line-strong` | `#cfc3b5` | `#76695d` | Outline buttons and neutral badges |
| `--control-line` | `#938373` | `#7a6d60` | Field and file picker boundaries |
| `--ink` | `#1d1915` | `#f3ede5` | Headings and primary text |
| `--muted` | `#60584f` | `#b8ad9f` | Secondary text and neutral icons |
| `--accent` | `#af3210` | `#ff7d53` | Primary outlines, active markers, and selected text |
| `--accent-hover` | `#922a0d` | `#ffa080` | Hover foreground on the primary action |
| `--accent-tint` | `#fcf2eb` | `#2e211b` | Warm hover or selected background |
| `--success` / `--success-line` | `#2e634c` / `#a6c2b1` | `#77d297` / `#4b9969` | Positive status text and outline |
| `--danger` / `--danger-line` | `#923731` / `#d9aaa2` | `#ff9b8a` / `#a35b50` | Destructive actions, error text, and outlines |
| `--overlay` | `rgb(39 30 23 / 32%)` | `rgb(0 0 0 / 58%)` | Scrim behind the mobile drawer or a dialog |
| `--shadow` | `0 10px 28px rgb(39 30 23 / 10%)` | `0 10px 28px rgb(0 0 0 / 42%)` | Dialog and toast elevation |

| Scale | Value |
| --- | --- |
| Body font | Inter with a system sans-serif fallback, 15 px at 1.45 line height |
| Display font | Instrument Serif with a Georgia and serif fallback, regular weight |
| Page titles | `--title-size: clamp(30px, 3vw, 38px)` with 1.08 line height |
| Section and dialog titles | `--section-title-size: 23px` with 1.15 line height |
| Control and table text | 14 px for primary text, 12–13 px for secondary labels and metadata |
| Gutters | `--gutter: clamp(18px, 2vw, 32px)` |
| Typical gaps | 4–8 px inside controls, 8–16 px between controls, 16–24 px between blocks |
| Corners | 5 px for fields and row hover, 10 px for dropdown panels, 12 px for the auth card and dialogs |
| Pills and avatars | Fully rounded pills and circular avatars |
| Icons | 17 px for sidebar items and 16 px for most action and navigation controls |
| Workspace shell | 52 px header, 224 px expanded sidebar, 88 px collapsed rail |

## Light and dark themes

Scope colour overrides to `:root[data-theme="dark"]` and use the same semantic tokens in every screen and component. Pair the theme switch with the corresponding CSS `color-scheme` so native fields and the fallback select picker follow the selected theme. Check text, icons, borders, selected states, and validation in both palettes.

The mockup defaults to light. The sun and moon control is available in both the sign-in and workspace headers. It remembers the last selection for this browser when local storage is available.

## Workspace layout

### Header and sidebar

Keep the header compact and separated by a 1 px rule. Show the module identity once in the visible workspace chrome. In Affiliate Platform, the expanded sidebar carries the module name. The header carries it when the sidebar is collapsed and when primary navigation is at the bottom. Use the existing search, role picker, theme switch, and profile actions as the header pattern.

- **Expanded sidebar.** Use about 41 px per navigation row. Align the icon and label on the left and the count badge on the right. Group destinations with a hairline divider. Indicate the current page with rust text and a 3 px leading marker. The expanded row also has a light rust tint.
- **Collapsed rail.** Center the icon with the visible label below it. Allow long labels to wrap at word boundaries. Place the count badge at the icon's upper right. Use the rust marker and rust text for the current destination. Keep the chevron usable at either width and give it an accessible label that reflects the action.
- **Tablet and phone.** At 800 px and below, use a fixed bottom navigation bar with icons, visible labels, and count badges. Include the main destinations available to the current role. Use Forms as the short label for Questionnaires. Use More to open the full role-specific menu above the bar. Allow dismissal with Close, the backdrop, or Escape, and return focus to More. Keep space under the content and above notifications for the bar and the device safe area.

### Page hierarchy

Use a compact view bar when a page has meaningful alternate views. Show the active filter or view as a rust-outlined pill, with an outlined count badge when the count has meaning. Place the title at the start of the content area. Put the most relevant search and actions alongside it on wide screens, then wrap them onto their own line as space narrows. Use section rules and shared borders to connect content panels. Use one page heading with section headings beneath it.

## Component patterns

| Component | Pattern to reuse |
| --- | --- |
| Primary action | `.mbtn.mbtn-primary` uses rust text and a rust outline on the canvas. Lead with an action verb. |
| Secondary and quiet actions | `.mbtn-outline` uses a neutral outline. `.mbtn-ghost` uses a transparent resting state. The compact variant uses a 32 px minimum height. |
| Form fields | Use `.input`, a visible label, and a warm border with a 5 px corner radius. Standard height is 42 px. A compact filter in the list toolbar is 34 px. Use helper and error text where it helps someone complete the form. |
| Status and counts | Use thin outlined pills for short text status. Use rust for emphasis, neutral for routine status, green for success, and muted red for destructive or disqualified states. Keep the status word visible alongside the color. Count badges show actual counts. |
| Avatars | Use an outlined circle with initials when the record or account has no image. Prospect list avatars are 42 px on desktop and 34 px on phones. |
| Tables | Use left-aligned column labels, horizontal row rules, and a clear record action. Keep the company name clickable and put the record ID and website beneath it in muted text. Use tabular numerals for dates and counts where aligned. Include useful result counts and a clear empty state. |
| Detail views | Keep a consistent back action and active navigation state. Place the record title, identifier, and status together. Group actions below the title. Use ruled sections for company information, address, and history. Stack the sections on narrow displays. |
| Sign-in | Use the compact module header and a centered, bordered panel with one clear sign-in action and short supporting text. |
| Dialogs | Use a canvas surface, 12 px corners, a ruled header and footer, and an independently scrollable body. Keep the confirm and cancel controls visible. Give the dialog a title, move focus inside when it opens, and restore focus when it closes. |
| Feedback | Place errors next to the field, link them with `aria-describedby`, and focus the first invalid control. Use a success check or a danger exclamation on transient status messages and expose them to assistive technology. |

### Dropdowns

Follow the Steward **More** menu reference. Use a pill trigger for a command menu and a rectangular field for a form choice. Use a rust outline on the open trigger. Anchor a flat canvas panel close to it with a 1 px warm border, a 10 px radius, 5 px inner padding, and about 4 px of separation.

- Use compact text rows with a 35 px minimum height and 10 px horizontal padding. Align labels to the left and meaningful count badges to the right. Use secondary text only when it clarifies a choice, as in the role picker.
- Use warm hover or focus feedback. Use rust and stronger type for a selected choice. Keep the native checkmark or an equivalent selected-state indicator where applicable. Use the danger tone for destructive commands.
- Reuse `.dropdown-trigger`, `.dropdown-panel`, and `.dropdown-option` for command disclosures. Use a button with `aria-expanded` and `aria-controls`. Keep the panel in the viewport and open it above the trigger when there is insufficient room below. Keep Tab, activation, outside dismissal, and Escape working. Return focus to the trigger on Escape.
- Use a labeled `<select class="input">` for a single form value or filter. The mockup progressively styles the option panel with `appearance: base-select` and `::picker(select)`. Browsers without support use their native picker and preserve normal form and keyboard behavior. [Chrome's customizable select reference](https://developer.chrome.com/blog/a-customizable-select)
- Give a picker inside a dialog first use of Escape so someone can dismiss the list and continue editing. Check nested overlays and narrow viewports when introducing a new dropdown.

## Lists and workflow screens

- **Conflicts.** Use the Steward Out-Tray pattern for a review queue. Keep a grouped list with a count on the left and a detail panel with the match and review actions on the right. Use a rust marker alongside the current record. On tablets and phones, move between the queue and a full-width detail screen, and return focus to the record after going back.
- **Prospects, Leads, and Questionnaires.** Use tables on desktop where comparison matters. At 600 px and below, show the record title, one line of context, and status in a single clickable row. Keep the record button keyboard accessible and bring focus back to it after returning from the detail.
- **Lead progress.** Use a ruled checklist with numbered steps, checks for completed steps, a visible progress count, and one primary action beside the current step. Keep management actions available above the checklist.
- **Questionnaire builder.** Use three panes when space allows. At 940 px and below, show one pane at a time in the order Sections, Questions, then Question editor. Keep delete actions available on touch. Use native buttons for selection, move focus to the editor on entry, and restore focus to the question after saving or cancelling.

## Uploads, loading, and retry

- **File questions.** Offer a keyboard-accessible Choose files button and allow dropping files into the same control. State the limit and allowed type before selection. Show accepted files in a list with a named Remove button for each file. Announce changes and show rejected files next to the picker. Focus the next remove control or return to Choose files after the last removal. The mockup keeps selected files in memory and records filenames when the client submits.
- **Loading.** Show a brief status message in the area that is loading and mark that area busy for assistive technology. Keep the status announcement outside the busy area. Keep loading clear with text when animations are reduced.
- **Retry.** Put the error and Try again action near the affected content. Keep the user's answers, files, and filters during a failed request. Prevent repeat submissions while a request is pending. Update data only after a successful response.
- **Preview a failure.** Open `index.html?preview=leads-error` and visit Leads, or open `index.html?preview=submission-error` and submit a questionnaire as the Client. Combine the two with `?preview=leads-error,submission-error`. Each scenario fails once per page load and succeeds on retry.

## Responsive behavior and accessibility

- At 800 px and below, use the bottom navigation, stack record details, and show one view at a time in the Conflicts queue. On phones, put page search above the actions and keep the essential company, status, and row controls reachable. The detail view exposes secondary record fields on small screens.
- Preserve visible keyboard focus and meaningful accessible names for icon-only buttons. Expose active navigation with `aria-current` and the state of toggles and disclosures with the appropriate ARIA attribute. Use semantic tables and native form controls.
- Check text, essential control boundaries, and focus indicators against their surrounding colours in both themes. Check that layouts and controls remain usable at 200% browser zoom. [W3C guidance on text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · [Control contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) · [Resize text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)
- Test long labels, two-digit counts, empty results, and dialogs with scrollable content. Check accessible names, relationships, live announcements, and focus order with a screen reader as part of the manual pass.
- Use the text label as well as color for selected or status states. Mark decorative SVGs as hidden from assistive technology. Respect reduced motion for navigation and progress indicators.

## Instructions for AI agents

1. **Read the prototype first.** Open [index.html](../index.html) and inspect its `:root` tokens plus the existing HTML, styles, and handlers for the closest component. Use Prospects for lists and filters, a prospect record for detail sections, and the role selector and row actions for dropdowns.
2. **Reuse primitives and behavior.** Apply shared variables and styles to the requested view. Keep the appropriate native elements and preserve existing inputs, actions, status values, role visibility, and navigation. In another codebase, map these primitives to its component library and theme.
3. **Build the layout before adding decoration.** Start with the existing shell, one clear page title, only the controls the workflow needs, and a ruled content area. Use the documented scale and palette. Keep labels aligned and use counts or tertiary text where the data supports them.
4. **Check visible states.** Preview the new screen alongside the closest existing view. Compare headings, borders, spacing, focus, and hover in light and dark themes. Check desktop at about 1440 px and phone at about 390 px. For navigation changes, inspect both desktop sidebar widths and the mobile bottom bar and More menu. For dropdown changes, inspect both open and closed states, the selected option, and the placement near a viewport edge.
5. **Exercise the actual interaction.** Use pointer and keyboard to open, select, dismiss, and recover focus. Confirm the resulting filter, navigation, or form value. Check one empty or validation state where relevant. Report the browsers and states you verified.
