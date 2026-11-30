# Portfolio cleanup and accessibility

Refine the existing portfolio so visitors can browse the work, play videos, read the résumé, and find contact information on phones, tablets, and desktops. Use the current desktop site as the visual reference. Preserve its palette, typography, imagery, page order, and composition wherever the available space allows. Keep the existing page URLs and portfolio content.

## Shared layout and navigation

- Use `portstyle.css` for spacing, page gutters, and content widths shared across the five pages. Align navigation, headings, and content consistently while honoring the existing visual hierarchy.
- Let navigation wrap on narrow screens and keep all destinations visible and reachable by touch and keyboard. Identify the current page visually and with `aria-current="page"`. Provide a skip link and a visible focus indicator that holds up against the site's backgrounds.
- Allow text and media to reflow with the viewport and browser zoom. Keep the existing desktop arrangement where it fits, and stack columns when the content needs more room. Use flexible widths and intrinsic media proportions to avoid clipping or horizontal scrolling.

## Page updates

| Page | Proposed changes |
| --- | --- |
| `index.html` | Preserve the home page composition and artwork. Align the introduction, media, and navigation to consistent gutters. Keep the introductory text readable when the layout stacks. |
| `projects.html` | Use consistent gaps and alignment for project entries. Keep project names and links visible on touch screens. Give informative images descriptive alt text and decorative images empty alt text. |
| `videography.html` | Keep film titles and ordering. Fit each player to its container, use native playback controls, and delay loading offscreen video. Provide accurate captions for speech and meaningful sounds, and make essential visual information available through an accessible alternative. |
| `resume.html` | Keep the résumé readable on narrow screens. If the page relies on an embedded document or image, provide a direct link to the résumé and an accessible text version. |
| `contact.html` | Keep the existing contact destinations. Use descriptive link labels, provide accessible names for icon links, and space controls so visitors can tap them comfortably. |

## Acceptance checks

- Compare desktop previews before and after the update for layout, typography, color, and media placement. Check all five pages at 320, 390, 768, and 1440 CSS pixels and at 200% browser zoom. Verify that content fits and links and controls remain usable.
- Navigate from the home page to each section using only the keyboard. Check the skip link, focus visibility, reading order, link names, current page announcement, and video controls. Check navigation, links, and playback with touch in portrait and landscape.
- Check text and control contrast against WCAG AA thresholds, including text over imagery. Keep any required color adjustments within the existing palette. If decorative motion is present, honor the visitor's reduced-motion preference.
- Verify that project images, video sources and captions, résumé access, and contact links work. On a throttled connection, confirm that visitors can read and navigate before the media finishes loading.

## Implementation

- All five pages use the shared stylesheet, semantic page headings, a skip link, and visible navigation with a current-page indicator. The home and contact layouts keep their desktop image columns and stack on narrow screens.
- Project captions are always visible. The film gallery keeps its three desktop columns and published order, with native controls and deferred metadata loading for offscreen videos. Video labels were derived from the existing file names.
- The site retains the published résumé PDF and provides a direct link and expandable text version.
- The video folder contains MP4 files without caption or transcript assets. Accurate captions and accessible descriptions remain pending.

The GitHub version uses `index.html` as its home page, retains the existing root image paths, and serves MP4 video files from `videos/`. Three of the video files use smaller web exports.

## Verification

Headless Chrome passed layout and navigation checks on all five pages at 320, 390, 768, and 1440 CSS pixels with fallback fonts. The checks covered horizontal overflow, page headings, the active navigation link, skip-link focus, and the presence of native video controls.
