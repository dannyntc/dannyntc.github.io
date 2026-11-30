# Design direction

## Surface

Personal portfolio in Experience mode with a strong Read mode for case studies and essays. The site should read as a measured account of work: practical questions, documented contributions, and specific outcomes before interpretation.

## Visual world

The site follows the original profile layout: a warm off-white page, a fixed left sidebar on desktop, compact responsive navigation on smaller screens, thin neutral rules, and quiet blue/olive accents. Cards and borders organize information without creating colored section panels.

## Typography

- Headings and body text use Source Sans Pro when available, with Helvetica and system sans-serif fallbacks.
- Homepage and article headings use a compact scale and cap at approximately 26px.
- Work, project, timeline, and essay titles stay around 18–20px.
- Reading text stays around 65–75 characters per line.
- Headings use normal tracking and weight to create hierarchy without oversized display type.

## Colour roles

- `--paper`: warm beige page surface (`#f6f2ea`) used consistently across the site.
- `--ink`: charcoal primary text.
- `--muted`: readable secondary text.
- `--blue`: ink-blue links and selected emphasis.
- `--olive`: muted green for navigation and secondary links.
- `--line`: low-contrast rules.

## Composition

- A fixed 246px desktop sidebar contains the portrait, identity, primary navigation, contact icons, and top link.
- Below 1025px the sidebar becomes a compact sticky header with wrapped horizontal navigation.
- The introduction uses a compact sans-serif headline, a muted pipe-separated specialization line, and a 32px desktop separation between those roles.
- Section headings begin with the heading itself; small blue eyebrow and article-kicker labels are not used as section markers.
- The transition from the introduction to Work uses a tighter first-section rhythm while later sections retain their established spacing.
- The homepage uses a moderate shared reading column so section headings, summaries, and links follow one stable left edge.
- Work uses a single-column reading flow with stacked metadata, context summary, contribution, narrative, and documented result.
- Projects and About Me use single-column bordered lists, with Contact following the same vertical sequence.
- Writing is a rule-separated reading list for essays on tools, judgment, and usable processes.
- Work and Writing detail pages use a moderately wide shared reading column, stacked summaries and outcomes, and justified body text.
- About Me combines bordered experience and education cards, community notes, and contact links without tinted backgrounds.

## Interaction

- Sidebar and responsive-header navigation use normal anchors and work without JavaScript.
- Detail pages provide a home link and a parent-section return link.
- Project detail uses native `<details>` disclosures.
- Content is visible by default; no scroll reveal is required.
- Motion is limited to a subtle page-load title reveal and is disabled for reduced-motion users.

## Accessibility

- Use semantic section headings and a skip link.
- Maintain visible keyboard focus.
- Preserve readable contrast and comfortable touch targets.
- Keep all substantive content available without JavaScript or remote fonts.
