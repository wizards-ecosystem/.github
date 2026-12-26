# The Wizard's Ecosystem brand

Status: the original twelve identities were approved and released on 2026-09-08.
Bedrock and Realm names and artwork were approved on 2026-10-07; their production
provenance is in the [branding cutover](brand/bedrock-realm-transition.md). The original
calligraphy and watercolor board defines the direction.

This document is the authority for naming, visual identity, voice, and status language
across The Wizard's Ecosystem. The distributable artwork, semantic tokens, build tools,
and production guidance live in [`brand/`](brand/).

> What would computing look like if we could design the entire relationship between humans,
> intelligence, software and hardware from the beginning?

## Brand idea

The Wizard's Ecosystem is a singular toolsmith studio of free, local-first software. It
should feel human before it feels technical, then reveal rigor on inspection. The useful
tensions are old-world soul with modern execution, warmth with precision, and distinct
projects made by one recognizable hand.

The wizard identity lives in names, calligraphy, tangible tools, material cues, and a
little wit. It does not require fantasy scenery, occult symbols, glowing effects, or a
purple-everything palette.

Permanent brand truths:

- Free and open source by design. The behavior should feel inspectable and user-owned.
- Local-first by design. Prefer tangible instruments over cloud or network metaphors.
- Bring your own intelligence. Aim to work with whatever assistant, model or provider
  account a person already has, and name the ones that work today.
- Evidence-bound. Public claims never outrun retained evidence.
- Serious work without a serious face. Personality is welcome; safety and status stay
  unmistakable.

## Naming

Write the organization name exactly as **The Wizard's Ecosystem**. After first mention,
use **the ecosystem** in running prose.

| Display name | Repository or package | Note |
| --- | --- | --- |
| **The Wizard's Ink** | `wizards-ink` | The project and home of the Wizzy language |
| **The Wizard's Bedrock** | `wizards-bedrock` | The Rust kernel; renamed from wizards-os |
| **The Wizard's Realm** | `wizards-realm` | The Linux distribution with a desktop written in Wizzy |
| **Wizards Helm** | `wizards-helm` | The interface for managing AI sessions; it has no drawn identity |
| **The Wizard's Lyre** | `wizards-lyre` | The music studio |
| **The Wizard's Brush** | `wizards-brush` | The image and video studio |
| **The Wizard's Pick** | `wizards-pick` | The security tool |
| **The Wizard's Familiar** | `wizards-familiar` | The local coding agent |

Use the full display name in a title, heading, or first prose mention. Afterwards, use the
project word: Ink, Bedrock, Realm, Helm, Lyre, Brush, Pick, or Familiar. Slugs, commands,
package names, binary names, and file paths do not take apostrophes.

The collection also keeps approved artwork for Conclave, Courier, Herald, Press and
Charter. Their artwork is an identity record. It does not make them products of the
ecosystem or say that they are maintained.

Wizzy is the language. The Wizard's Ink is its project and repository. Do not replace
language-context uses of `Wizzy` with the project name.

The Wizard's OS and wizards-os are historical identities. The kernel is now
wizards-bedrock; Realm has its own repository and artwork. Compatibility ABI
identifiers and historical qualifications retain their versions.

## Identity architecture

The original [approved board](brand/source/approved-sheet.png) establishes the direction:
option 1's `The Wizard's` signature with option 2's expressive project lettering,
recognizable drawings, watercolor pigment, and ink flourishes. Project names need their
own drawn character and a recognizable instrument or landscape.

Keep the existing signature master. Integrate each project's drawing with its lettering,
and let the illustration remain part of the logo. Production logos must have real
transparency, without a paper rectangle, frame, shadow, or enclosing card. Native vector
and transparent watercolor raster assets are both appropriate.

The owner approved the new organization composition on 2026-09-08: calligraphy above a
charcoal and sage mountain ridge, joined by a sweeping ink flourish, with a small spaced
`ECOSYSTEM` caption. The finished [organization exports](brand/ecosystem/) are released
and used in the public and private README headers. They retain the exact existing
signature and pair the illustration with a compact mountain-and-ink favicon. The
original RGB proof remains a source reference; its baked checkerboard is removed by
the production extraction recipe.

The owner approved the complete twelve-identity collection on 2026-09-08. The
[identity collection](brand/index.html) contains the released illustrated logos, compact
application headers, and instrument marks. Future redesigns should be reviewed with
the owner at actual sizes before distribution. Artwork says nothing about readiness.

## Color

The foundation is warm and neutral:

| Role | Light | Dark |
| --- | --- | --- |
| Canvas | `#F7F6F2` | `#232522` |
| Surface | `#FFFFFF` | `#2D302C` |
| Muted surface | `#ECE8DF` | `#383B36` |
| Text | `#272522` | `#F7F6F2` |
| Muted text | `#625F59` | `#C9C4BA` |
| Line | `#D8D3C9` | `#4A4D47` |
| Focus | `#285E63` | `#E3C477` |

Project accents:

| Project | Light canvas | Dark canvas |
| --- | --- | --- |
| Ecosystem | `#3F5F56` | `#ADC6BA` |
| Ink | `#7A303B` | `#E2A3AC` |
| Bedrock | `#73523C` | `#D8AD83` |
| Realm | `#285F56` | `#AFD2C3` |
| OS (historical family) | `#485F79` | `#A9C0D8` |
| Conclave | `#65516D` | `#C9B0D3` |
| Courier | `#85621D` | `#E3C477` |
| Lyre | `#456348` | `#AFC9AE` |
| Brush | `#994D34` | `#E5AD99` |
| Pick | `#285E63` | `#95C6CA` |
| Familiar | `#52634A` | `#BACBAD` |
| Herald | `#824631` | `#E4B098` |
| Press | `#4D596D` | `#BAC6DD` |
| Charter | `#70582E` | `#D9C297` |

These are semantic pairs, not interchangeable decoration. The light values meet or
exceed 4.5:1 against the light canvas; the dark companions do the same against the dark
canvas. Color never carries status alone. Exact machine-readable values live in
[`brand/tokens.json`](brand/tokens.json) and [`brand/tokens.css`](brand/tokens.css).

## Type and material

- Newsreader is the editorial face; it is not a substitute for drawn logo lettering.
- Instrument Sans is the interface face.
- Product code and terminal content retain an established monospace stack.

Use the supplied local font files where a product needs self-contained web assets. A
system-serif fallback is acceptable in repository prose and generated documents.

Texture should be visible but refined: watercolor pigment, ink tooth, subtle paper fiber,
and controlled dry-brush edges. Do not bake paper texture into the vector signature or
compact marks. Avoid parchment aging, distress, burned edges, heavy glow, and fantasy
effects.

## Interface application

Interfaces are capable instruments, not branded posters. Apply the palette, typography,
focus treatment, compact mark, and small material details while preserving established
behavior and information density.

- Decorative artwork stays outside dense controls and generated-media overlays.
- Center repository logo headings and their introductory header groups. The logo replaces
  the title heading; do not add a duplicate title below it.
- Application logos sit in the existing header, normally 44-56 CSS pixels high. Use a
  compact mark in a narrow rail. Keep page titles as real text.
- Select light or dark artwork from the actual application theme. Automatic SVGs are
  for browser favicons; a manually selected application theme takes precedence in UI.
- Never put a pale card behind a logo. Social previews and avatar uploads have their own
  opaque exports because those surfaces require a complete image.
- Focus is obvious, keyboard-reachable, and not encoded by color alone.
- Corners are modest. Prefer fine rules and clear grouping to pill-shaped decoration.
- Motion is calm and functional. Reduced-motion preferences always win.

## Voice

Public wording never outruns the strongest retained evidence.

- Name what is built and what is only planned. Keep the ambition and the shipped behavior
  in separate sentences.
- Prefer a concrete number or artifact over an impression.
- Avoid hype: revolutionary, seamless, magical, blazing, effortless.
- Write plainly for an engineer who will check.
- Use sentence case in headings.
- Keep humor away from safety, authorization, status, and failure messages.

Projects with ASCII-only rules keep straight punctuation and ASCII separators. Other
surfaces may use typographic punctuation when their local style allows it.

## Status vocabulary

| Word | Meaning |
| --- | --- |
| **Experimental** | It runs, and anything about it may change. Not for production use. |
| **Working** | It runs and is used; it is not finished. |
| **Maintained** | It does what it set out to do. It gets fixes, not new scope. |
| **Specified** | It is designed; no implementation exists. |
| **Shelved** | Work has stopped. What exists is kept for reference. |

Pair status with visibility when relevant: Working, private. Maintained, public. Version
numbers do not replace these words.

## Governance and production

The artwork manifest identifies exact outputs. The production build and asset validator
are pinned under `brand/tooling/`. Source and generation history are in
[`brand/PROVENANCE.md`](brand/PROVENANCE.md).

Preserve approved masters. Record the source and approval for each revised identity,
inspect its light/dark and small-size rendering, then distribute the approved scope.
The current complete collection is approved for distribution. Tests should
protect behavior, working links, licenses, and usable files; do not pin banner names,
lettering, decorative punctuation, palette hex values, or layout choices in product tests.
A standalone trademark/artwork policy is still an explicit maintainer decision; do not
imply that a software license makes derivative branding official.
