---
name: The Record
description: >
  Editorial broadsheet portfolio for Sukalyan Roy, backend engineer.
  Ink on newsprint, monospace for data, no cards and no shadows.
version: 0.1.0

colors:
  # Light theme - "Paper". This is the primary, fully-designed theme.
  paper:            '#F4F1EA'   # warm newsprint ground
  paper-deep:       '#EAE5DA'   # standfirst bands, pull quotes, table stripes
  paper-edge:       '#FBF9F5'   # the one lighter tone; masthead only
  ink:              '#17140F'   # warm near-black; body text
  ink-muted:        '#5A5348'   # secondary copy, datelines
  ink-faint:        '#8A8274'   # captions, disabled, metadata
  rule:             '#D5CEC0'   # hairline rules - the primary structural device
  rule-strong:      '#17140F'   # heavy section rules
  signal:           '#C4351F'   # printer's red. THE only accent. Used sparingly.
  signal-hover:     '#9E2915'
  signal-wash:      '#F7E4DF'   # tint behind live/updated markers

  # Dark theme - "Press". A warm dark, never pure black.
  dark-paper:       '#14120E'
  dark-paper-deep:  '#1C1915'
  dark-paper-edge:  '#100E0B'
  dark-ink:         '#E9E3D6'
  dark-ink-muted:   '#A39B8B'
  dark-ink-faint:   '#786F60'
  dark-rule:        '#332E26'
  dark-rule-strong: '#E9E3D6'
  dark-signal:      '#E8624A'
  dark-signal-hover: '#F2795F'
  dark-signal-wash: '#2A1A15'

typography:
  masthead:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: 'clamp(3.2rem, 12vw, 8.5rem)'
    fontWeight: 900
    lineHeight: 0.86
    letterSpacing: '-0.03em'
    fontVariation: "'SOFT' 0, 'WONK' 1, 'opsz' 144"
  headline:
    fontFamily: "'Newsreader', Georgia, serif"
    fontSize: 'clamp(1.5rem, 3.2vw, 2.1rem)'
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: '-0.015em'
    fontVariation: "'opsz' 36"
  standfirst:
    fontFamily: "'Newsreader', Georgia, serif"
    fontSize: 'clamp(1.25rem, 2.4vw, 1.6rem)'
    fontWeight: 400
    lineHeight: 1.42
    fontFeature: "'ital' 1"
  body:
    fontFamily: "'Newsreader', Georgia, serif"
    fontSize: '1.075rem'
    fontWeight: 400
    lineHeight: 1.66
    letterSpacing: '0'
    fontFeature: "'onum' 1, 'kern' 1, 'liga' 1"
  data:
    fontFamily: "'IBM Plex Mono', ui-monospace, monospace"
    fontSize: '0.82rem'
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: '0.02em'
    fontFeature: "'tnum' 1"
  label:
    fontFamily: "'IBM Plex Mono', ui-monospace, monospace"
    fontSize: '0.7rem'
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: '0.12em'
    textTransform: 'uppercase'
  numeral:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: '0.95rem'
    fontWeight: 700
    fontFeature: "'tnum' 1"

rounded:
  none: '0'
  # There is no other radius token. See Shapes.

spacing:
  baseline: '28px'   # vertical rhythm unit; all block spacing is a multiple
  xs:  '4px'
  sm:  '8px'
  md:  '14px'
  lg:  '28px'
  xl:  '56px'
  xxl: '84px'
  section: '112px'
  measure: '66ch'    # maximum line length for body copy
  gutter: '32px'

components:
  masthead:
    typography: masthead
    color: ink
    borderBottom: '3px solid rule-strong'
    paddingBottom: md
  dateline:
    typography: label
    color: ink-muted
    borderTop: '1px solid rule'
  section-head:
    typography: headline
    numeralColor: signal
    borderBottom: '2px solid rule-strong'
    paddingBottom: sm
    marginBottom: lg
  article-entry:
    typography: body
    borderTop: '1px solid rule'
    paddingTop: lg
    paddingBottom: lg
  metric:
    typography: data
    color: signal
  tag:
    typography: label
    color: ink-muted
    border: '1px solid rule'
    padding: '3px 7px'
  portrait:
    filter: 'halftone'
    hover: 'full-colour crossfade, 320ms'
    border: '1px solid rule'
  link:
    color: ink
    textDecoration: 'underline'
    textDecorationThickness: '1px'
    textUnderlineOffset: '0.18em'
    hoverColor: signal
  theme-toggle:
    typography: label
    border: '1px solid rule'
---

# The Record - design.md

## Overview

A single-page portfolio built as a **broadsheet newspaper**. The organising idea comes
straight from the subject's own stated engineering belief:

> Overcommunicating is essential. I'd rather speak more and have things on record than
> assume everyone knows everything implicitly.

That is the same principle as *models propose, deterministic code decides* - **nothing
implicit, nothing hidden**. A newspaper of record is that principle in physical form, so
the medium argues the thesis rather than merely decorating it. The subject's primary
hobby is reading, which makes editorial form native rather than a costume.

**Goal, in priority order.** A hiring manager should finish the page believing the
projects were meaningfully impressive and that they should make contact. Everything
below serves scanning first and depth second.

**What this deliberately is not.** Not a terminal emulator. Not an interactive toy. The
subject lives in a terminal all day and finds portfolio interactivity annoying. Nothing
on this page requires a click to read, and nothing requires JavaScript to render.

## Colors

Ink on newsprint with exactly one accent, the way a two-colour press works: black plate
plus a red plate, and the red is expensive so you use it only where it earns its place.

**Ground.** `paper` `#F4F1EA` is warm and slightly grey - newsprint, not copier paper. A
pure white ground would read as "default web page" and lose the whole premise. `paper-edge`
`#FBF9F5` appears only behind the masthead so the nameplate sits fractionally forward.

**Text.** `ink` `#17140F` is a warm near-black. True `#000` is never used; ink soaks into
paper and never reads as pure black. `ink-muted` carries datelines and secondary copy;
`ink-faint` carries captions and metadata only, never anything load-bearing.

**Accent.** `signal` `#C4351F` is a printer's red. It is permitted in exactly seven places:

1. Section numerals (`01`, `02`, …)
2. Metric values in an article's evidence rail (`783ms p50`)
3. Link hover
4. The "updated" marker on the auto-synced Dispatches section
5. The masthead's single rule accent
6. Evidence figures in the standing head (`5 services`, `783 ms p50 first chunk`)
7. Metric labels inside a technical diagram (`95.8 MB → 0.39 MB`)

The last two were added with the standing head and the diagrams. Both are the
evidence rail in another form - a measured number, stated once - which is the
rule the accent has always followed. They are not licence to widen it further.

It is **forbidden** everywhere else - no red buttons, no red headings, no red borders.
The scarcity is what makes it read as editorial rather than decorative.

**Dark theme - "Press".** A warm dark (`#14120E`), never pure black, so it reads as ink
under low light rather than as a code editor. `dark-signal` `#E8624A` is lightened
because `#C4351F` fails contrast on a dark ground, and `dark-signal-hover` `#F2795F`
lightens further still, since on a dark ground hover must brighten rather than deepen.

**Contrast.** Measured, not estimated. All ten foreground/background pairs pass WCAG AA:
`ink` on `paper` 16.28:1, `ink-muted` 6.73:1, `signal` 4.80:1, `signal-hover` 6.69:1;
in Press, `dark-ink` 14.63:1, `dark-ink-muted` 6.79:1, `dark-signal` 5.59:1,
`dark-signal-hover` 6.84:1. `ink-faint` (3.37:1) and `dark-ink-faint` (3.78:1) clear the
3:1 non-text threshold only, and are therefore restricted to decorative metadata that is
never the sole carrier of information. Note that `signal` at 4.80:1 has little headroom -
if the red is ever darkened or the paper lightened, re-measure before shipping.

## Typography

Three families, which is justified here because print genuinely distinguishes nameplate,
body, and caption - but each has one job and never borrows another's.

**Fraunces - the nameplate.** Variable, with `SOFT` and `WONK` axes that give it real
idiosyncrasy. Used for the masthead and section numerals *only*. Because it renders
roughly twenty glyphs on the page, it is subset aggressively.

**Newsreader - reading.** A variable serif actually designed for news, with an optical
size axis so headlines tighten and body copy stays open. Carries headlines, standfirsts,
and all body copy. Old-style figures (`onum`) in running text, because lining figures in
a serif paragraph look like a spreadsheet.

**IBM Plex Mono - data.** Every number, label, tag, stack item, date, and metric. This
is the "console" quality retained from the original direction, demoted from an interface
to a *voice*: monospace means *this is measured*, serif means *this is argued*. Tabular
figures (`tnum`) so metric columns align down the rail.

**Measure.** Body copy is capped at `66ch`. This is the single most important typographic
rule on the page; full-width paragraphs are the fastest way to make an editorial layout
look like a generic template.

**Loading.** All three are self-hosted `woff2` variable subsets committed to the repo -
no Google Fonts request, no third-party dependency, no layout shift. `font-display: swap`
with Georgia and `ui-monospace` as metric-adjacent fallbacks. Only Newsreader body and
Fraunces masthead are preloaded.

## Layout

A **12-column grid used asymmetrically**. Symmetry is the tell; a real broadsheet is
always off-balance because the content decides the column widths.

```
┌─────────────────────────────────────────────────────────────┐
│  SUKALYAN ROY                                    [halftone] │  masthead: cols 1-8,
│  ═══════════════════════════════════════════════  [portrait]│  portrait 9-12
│  KOLKATA · BACKEND ENGINEER · OPEN TO REMOTE                 │  dateline rule
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  01  THE BRIEF                                              │  section head + numeral
│  ───────────────────────────────────────────────────────    │
│      Nothing implicit. Everything on the       │ standfirst  │  body cols 1-7,
│      record. ...                               │ pulled out  │  aside cols 9-12
│                                                             │
│  02  SELECTED WORK                                          │
│  ───────────────────────────────────────────────────────    │
│  Cloud EEG Ingestion & Analysis Platform    │ PRODUCTION    │  headline 1-8,
│  ────────────────────────────────────────── │ 5 services    │  evidence rail 9-12
│  Problem   Medical EEG workflows needed …   │ 50+ APIs      │
│  Tradeoff  Moved heavy analysis out of …    │ 783ms p50 ◆   │  ◆ = signal red
│  Evidence  Bounded streaming with stale-…   │ 12ms send     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Structure.** Masthead → standing head → contents strip → 01 The Brief → 02 Selected Work
→ 03 Also Built → 04 Dispatches → 05 The Record (experience + education) → 06 Credentials
→ Contact.

**The standing head** sits directly under the nameplate and answers the ten-second
question before the essay starts: role, stack, evidence, and the four links a recruiter
actually clicks (résumé, work, GitHub, LinkedIn). It is set in the masthead's own voice -
mono, tracked, hairline-separated, square-bordered actions - so it reads as a newspaper's
standing information block rather than a hero section with buttons. The narrative in
The Brief is unchanged and follows it; nothing was cut to make room.

**The contents strip** is the running head: a sticky mono index of the sections, one line,
1px rule under, no background panel. It exists because the page is long and a reader who
will not read the essay still needs to reach Work and Contact. JavaScript marks the current
section; without JavaScript it is still six working anchors.

**The evidence rail** is the layout's signature. Every case study puts its prose in the
wide left column and its *numbers* in a narrow monospace right rail. A skimmer reads only
the rails and still gets `783ms p50`, `145 tests`, `6.46ms p95`, `leakage audit`. A depth
reader gets the argument. This is how the design serves a hiring manager and a research
reader at once, which the audience answer requires.

**Rules, not boxes.** Structure is expressed with 1px hairlines and whitespace. There are
no cards. A "card" - a rounded rectangle with a drop shadow floating on a tinted ground -
is the single most recognisable generated-portfolio artefact, and this design has none.

**Responsive.** Below 900px the rails collapse *underneath* their headlines as a
horizontal monospace strip, never into a card. Body measure holds at `66ch` throughout.
The grid is CSS Grid with explicit `grid-template-columns`; a bare `display: grid` is a
known past bug and is prohibited.

## Diagrams

Four case studies carry one inline SVG each: the EEG platform's data flow, the benchmark's
measured latency against its budget, the retrieval fan-out and fusion, and the ownership
boundary around the MediPredict service. They exist so a technical reader has something to
inspect, not to decorate the page.

They are drawn in the page's own materials - hairline strokes, square boxes, mono labels,
`signal` only on a measured number - so they read as printed schematics rather than as
screenshots. There are no fills except the one scale bar, no shadows, and no rounded corners.

**Every component in a diagram must exist in the system it describes.** The service names,
the queue, the storage split and the stages of the inference path are taken from the
repositories, not invented to balance a drawing. If a component would make a diagram look
better and is not in the code, it does not go in.

Below roughly 700px a diagram scrolls sideways inside `.diagram__scroll` rather than shrinking
its labels into illegibility. Diagrams are the only element on the page permitted to do this.

## Elevation & Depth

**There is none.** Print has no z-axis.

No `box-shadow`. No `filter: drop-shadow`. No layered translucency, no `backdrop-filter`,
no glassmorphism. Depth is communicated by exactly three means:

1. **Rule weight** - 1px hairline for entries, 2px for section heads, 3px under the masthead.
2. **Type scale and weight** - the masthead is 8.5rem; a tag is 0.7rem.
3. **Whitespace** - `section` spacing (112px) separates movements; `lg` (28px) separates entries.

The one permitted exception is the theme toggle's focus ring, which is an accessibility
requirement, not decoration.

## Shapes

**Radius is `0` everywhere.** There is one radius token and its value is zero. Buttons,
tags, images, the toggle, and input affordances are all square. Print has no rounded
corners; a `border-radius: 12px` card is the second-most recognisable generated-portfolio
artefact after the drop shadow.

The **halftone portrait** is the only image treatment: greyscale → contrast-boosted →
`h4x4a` ordered dither → duotone-mapped to `ink`/`paper`, so the photo is literally
printed in the page's own two colours. On hover (and on focus, and on tap) it crossfades
to full colour over 320ms. This is the page's one moment of delight and it is earned:
halftone dots are how photographs are actually reproduced in newsprint, so the effect is
the medium revealing itself rather than an arbitrary animation.

## Components

| Component | Role | Notes |
|---|---|---|
| `masthead` | Nameplate | Fraunces 900, `WONK 1`. Full-bleed, 3px rule under. |
| `dateline` | Standing metadata | `KOLKATA · BACKEND ENGINEER · OPEN TO REMOTE`. Mono, tracked, uppercase. |
| `section-head` | `01 THE BRIEF` | Numeral in `signal`, title in `ink`, 2px rule under. |
| `standfirst` | Section lede | Newsreader italic, larger, sits above body. |
| `article-entry` | One case study | Headline + prose columns + evidence rail. 1px top rule. |
| `evidence-rail` | Metrics column | Mono, tabular figures, one metric per line, values in `signal`. |
| `tag` | Stack item | Mono uppercase, 1px box, square. Never a pill. |
| `portrait` | Halftone photo | Crossfade to colour on hover/focus/tap. |
| `dispatch` | Blog post entry | Title, dateline, feed excerpt, topic tags. Auto-synced. |
| `theme-toggle` | Paper / Press | Text control (`PAPER` / `PRESS`), not an icon or a switch. |
| `standing` | Role, stack, evidence | Mono, under the nameplate. Evidence figures in `signal`. |
| `action` | Résumé / Work / GitHub / LinkedIn | Square 1px box, mono uppercase. Never a filled button. |
| `contents` | Running head | Sticky mono index strip, 1px rule. Current section underlined in `signal`. |
| `diagram` | Inline SVG schematic | Hairlines and mono labels only. Scrolls sideways on narrow screens. |

## Do's and Don'ts

**Do**

- Keep body copy at or under `66ch`.
- Use hairline rules and whitespace for all structure.
- Put every number in the evidence rail, in monospace, with tabular figures.
- Preserve the honest limitation lines from the existing site verbatim
  (*"this is not a general quality benchmark"*, *"the interface still needs usability work"*).
  They are the strongest character evidence on the page.
- Keep every external link from the existing site working.
- Ship a page that renders completely with JavaScript disabled.
- Declare `grid-template-columns` on every grid.
- Respect `prefers-reduced-motion` - it disables the portrait crossfade.

**Don't**

- No drop shadows, no `backdrop-filter`, no glassmorphism.
- No border radius. Anywhere.
- No gradient text, and no purple-to-blue gradient of any kind.
- No emoji in headings, no decorative sparkle or star glyphs, no decorative icon set.
- No auto-typing or typewriter animation. A static block cursor is permitted after the
  masthead; a looping typing effect is not.
- No symmetric three-column "feature" grid of equal cards.
- No Inter, no Poppins, no Montserrat.
- No centred body text, and no `text-align: justify`.
- No scroll-triggered fade-and-rise on every section.
- No stock photography, no illustrations, no 3D blobs.
- No fake metrics, no invented testimonials, no "years of experience" counters.
- No diagram component that does not exist in the repository it describes.
- Never claim a repository link that 404s. Private work is described, not linked.

## Content rules

- **Framing the EEG work.** The subject arrived at neurotech by circumstance, not mission,
  and does not want it written as destiny. The honest and stronger framing is that the
  domain's constraints - medical data, memory limits, silent correctness failures - are
  what shaped his engineering, and that is why he stayed. Write the discipline, not a
  calling.
- **Positioning.** Graduated July 2026. Fully professional register. The word "student"
  does not appear.
- **Location.** `Kolkata` and `open to remote` may be stated. Relocation terms and salary
  conditions are private and must not appear.
- **Overengineering.** The subject's stated tendency to overengineer, and his active work
  to curb it, belongs in The Brief. Self-knowledge stated plainly reads as senior.
- **Books.** Reading is his primary hobby and is the reason this form fits. It earns one
  sentence in The Brief and is the reason the editorial form fits. It does not get a "bookshelf"
  widget.
- **Java and Spring Boot.** Java is a language he used before and is currently relearning;
  Spring Boot is not yet a personal strength. Neither belongs in the stack line or in a
  skills position that implies working depth. "Relearning" is the honest placement.
- **Ownership.** MediPredict is the case that needs care. The `ml-microservice` repository
  is entirely his; the Spring Boot backend and React frontend of the surrounding application
  were written by the rest of the project team, and the git history of that repository shows
  no commits from him. The page must say which side of that line each piece falls on, and
  must never let "integrated with" drift into "built". The same rule applies to any future
  project with a shared repository.
