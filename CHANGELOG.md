# Changelog

Notable changes to Vex. Versions follow [semantic versioning](https://semver.org/); below 1.0, a minor version may include breaking changes, marked **Breaking**.

## 0.3.3

- README: points to Vex Admin, the admin theme in the same look

## 0.3.2

- Components: five example blocks without a title are plain `div`s instead of `section`s, which clears the HTML checker's "Section lacks heading" warnings

## 0.3.1

Fixes for what the benchmarks of the first public release found.

- The showcase band also carries a plain background colour: it is painted with `border-image`, which contrast checkers do not read, so they reported light text on the page colour
- Links in the footer's credit line are underlined, so colour is not the only sign of a link
- Green and red status colours are deeper, so success and error text, badges, buttons and progress bars pass AA contrast (the brighter Bootstrap defaults gave 2.8:1 to 4.4:1)
- Carousel dots sit 12px apart, which gives each one the room a touch target needs
- Components: the hidden loading skeleton no longer repeats `aria-hidden`

## 0.3.0

- **Breaking, new look:** Vex now has page structures of its own instead of the ones shared with the other themes
  - Timber band across the top and in the footer, drawn in CSS, with one accent tab (feed, LinkedIn, contact, log in)
  - Sage showcase band with white text, the photo on the left, arrows at the band's edges on wide screens
  - Features panel with stitched seams, a tapered shadow and an italic note beside the features
  - Paper tabs on the home page (What we do, The team, How we work)
  - Flat sidebar: blocks sit on the page, split by dashed seams, with arrow-marked link lists
  - Blog and article: date ribbons, tilted post pictures and a sunk info bar (new classes `gb-dated`, `gb-ribbon`, `gb-postfoot`, `gb-post-thumb`, `gb-side`)
  - Block titles are mixed case and larger; `gb-utility` now wraps one `gb-utility-tab`
  - About, careers, case study and contact: flat side columns; archive with date ribbons; result and category titles in the heading colour
  - Login, register, profile and the reset pages: a stitched card with a tapered shadow
  - Sub-menu, footer, info-bar and previous/next links are at least 24 px tall
- Titles, menus and buttons are set in Yanone Kaffeesatz, one 27 kB font file in `assets/fonts`; before, they used whichever narrow font the device had, so Vex looked different from one device to the next
- **Breaking:** `typography.html`, `blocks.html` and `states.html` are merged into a new Components page (`components.html`: `#type`, `#boxes`, `#presets`, `#states`), which also shows every Bootstrap 6 element live, with the code to copy and motion examples.
- **Breaking:** the three hero animations and `assets/media/` are gone; the hero shows still pictures, and its pause button went with them.
- New logo mark, drawn by hand: a bold V with a diamond between its arms. Favicon and home-screen icon follow.
- New pages: newsletter, blog page 2, RSS feed; every link in the demo now leads somewhere
- Demo notice in the corner (`<html data-gb-demo>`; remove the attribute on a real site) and the cookie banner switched on
- Footer headings follow the page's heading order; the credit line links to the source on GitHub
- "Read more", "Learn more" and "Tell me more" links name their subject for screen readers and search engines
- Smaller photo copies for small screens and small slots (640 px)
- Archive and search no longer show page numbers that led nowhere
- **Breaking:** the unused `assets/images/members/member-09.svg` to `member-14.svg` drawings are removed

## 0.2.2

- Motion: reading bar, button and picture motion, staggered reveals; off for people who ask for less
- Photos, hero loops with a pause button, a new logo mark and a brand page
- Legal, team, careers and case-study pages; euros and German number format by default

## 0.2.1

- Favicons, search and sharing tags
- Colour-mode switch moved to a strip on the right edge
- Theme-neutral CSS moved into the shared `gb-base.css`

## 0.2.0

- **Breaking:** Vex became a company site: services, about and contact pages replace the community page

## 0.1.0

- First release
