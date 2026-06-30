## 2024-04-13 - Skip to Content Links

**Learning:** Skip-to-content links provide critical keyboard accessibility but were missing from the application's layout. Keyboard-only and screen reader users would have had to tab through the navigation menu on every single page load before reaching the main content.
**Action:** Adding a `<main id="main-content">` landmark wrapping the primary content and a visually-hidden (until focused) skip link at the very top of the `<body>` is a clean way to implement this pattern across all pages globally via the `BaseLayout`. Added global focus-visible indicators for better navigation visibility as well.

## 2024-04-15 - Dynamic Theme Tooltips and Semantic Lists

**Learning:**
1. Icon-only buttons (like the theme toggle) benefit greatly from dynamic `aria-label` and `title` attributes that reflect the *action* they will perform rather than a static description.
2. Generating list items (`<li>`) dynamically from components requires ensuring the component outputs the `<li>` tag directly if it's placed inside a `<ul>` or `<ol>`. Wrapping headings in anchor tags inside a list creates invalid HTML structure and a poor screen reader experience.
**Action:** Implemented dynamic state updates for the theme toggle's `aria-label` and `title`. Refactored `BlogPost.astro` to properly wrap the anchor in an `<li>` tag, improving semantic structure and accessibility.

## 2024-04-16 - Safe External Links and Visual Polish

**Learning:** External links must explicitly open in new tabs (`target="_blank"`) to avoid navigating users away from the application mid-session. However, this introduces security risks (reverse tabnabbing) unless paired with `rel="noopener noreferrer"`. Additionally, conveying this context via `aria-label` is a critical accessibility step so screen reader users aren't caught off guard.
**Action:** Enhanced the `Social.astro` external links with `target="_blank"`, `rel="noopener noreferrer"`, and an `aria-label`. Added CSS transitions for interactive feedback and `text-transform: capitalize` to polish the UI presentation using the component-scoped style block.
