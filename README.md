# abdullah-mohamed-da.github.io/portfolio

My portfolio, as a small static site. No build step, no framework, no
dependencies: open `index.html` and it runs.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home: hero, the project carousel, about, contact, all as anchored sections |
| `project-retail-platform.html` | The Azure retail platform, in depth |
| `project-daily-pipeline.html` | The scheduled daily pipeline |
| `project-student-performance.html` | The student performance training project |
| `about.html` | The longer story, skills, education, languages |
| `contact.html` | Email, phone, LinkedIn, GitHub |

The home page is one page with four anchored sections: `#top` (hero),
`#projects`, `#about`, `#contact`. The nav links scroll to them. Each project
card opens its own detail page.

## Files

- `styles.css` - one stylesheet for every page
- `avatar.jpg` - the portrait on the home page
- `contour.svg` - the background contour texture

## Editing

Every page shares the same header, navigation and footer; the current page is
marked with `aria-current="page"`. Links are relative file names, so the site
works from any folder, including GitHub Pages.

The script on the home page runs the project carousel (drag, arrows, keyboard,
snap to the centred card) and reveals sections as they scroll into view. Other
pages only reveal. Both do nothing when the visitor prefers reduced motion, and
every page is fully readable with JavaScript turned off.

## Accent

One custom property, `--acid`, drives every accent on every page: the dot, the
handwritten lines, the buttons, the arrows, the meta lines and the highlights.
On the home page it is an `oklch()` colour whose hue animates through the full
circle over 16 seconds, so the accent drifts on its own. Lightness and chroma
are fixed, which keeps every colour in the cycle the same weight and readable
on the black. `prefers-reduced-motion` freezes it on one hue. To pin a colour,
override `--acid` (and `--acid-hover`) on the body, as `index-blue.html`,
`index-red.html` and `index-neutral.html` do.

## Fonts

Poppins and Manrope are loaded from Google Fonts. Offline they fall back to the
system sans stack.
