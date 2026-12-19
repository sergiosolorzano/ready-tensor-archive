# Archive report: Computer Vision Projects Expo 2024 add-on

Unofficial archival copy of two public Ready Tensor pages, made for personal archiving. It is not the live site and is not endorsed by Ready Tensor.

- Competition home: `competition/index.html`
- Winners announcement: `competition/winners/index.html`
- Entries listing: `competition/entries/index.html`

Capture date: **19 December 2026** (Europe/London; GMT on that date, so the times below are also UTC).

Ready Tensor's [shutdown notice](https://www.readytensor.ai/shutdown/) says the site, including competition pages and results, goes offline on 30 December 2026 and that account data is deleted on 31 January 2027. Links in these pages that still point to Ready Tensor will stop working after that.

## Sources

| Page | Source URL | Time (GMT) | Method |
|---|---|---|---|
| Winners announcement | https://www.readytensor.ai/cv-expo-2024/ | 13:40 (page); 13:45:01 (evidence screenshot) | Static recreation of the rendered page |
| Entries listing | https://app.readytensor.ai/competitions/cv_projects_expo_2024 | 13:41:06 to 13:54:38 | Static recreation of all 26 listing pages |

## Counts

| Measure | Value |
|---|---|
| Winners announcement text | "516 submissions" |
| Listing heading, as displayed on all 26 pages | "Competition Entries (506)" |
| Listing pages captured | 26 of 26 (25 pages of 20 cards, then 6 cards on page 26; 25 × 20 + 6 = 506) |
| Cards captured and verified | **506** |
| Cards showing an entry image on the listing | 315: 302 archived as thumbnails, 13 failed to load on the live listing |
| Cards showing the "No image provided" placeholder | 191 |
| Cards without tags | 159 |
| Author avatars | 595: 485 letter avatars (drawn in CSS), 99 Ready Tensor default avatar images, 11 uploaded photos |

The two Ready Tensor figures, 516 and 506, come from different pages. Both are kept as published, and this archive does not try to reconcile them.

How the 506 was verified:

- Every listing page showed the heading "Competition Entries (506)".
- The 26 pages held 506 cards in total, and page 26 had no "Next" link.
- Each page's card titles were read twice, about half a second apart, and matched both times.
- All 506 cards pointed to distinct entry addresses. The addresses were used only for this check and are not stored in the archive.

All 506 cards are in `entries/index.html` in listing order (cards 001 to 506).

Two cards share the title "Raytracing" (cards 402 and 405, same author and date). They are separate listing entries: one shows 12 reads and no tags, the other 9 reads and the tag "image generation".

Dates and read counts are a snapshot of what the listing displayed between 13:41 and 13:54 on 19 December 2026. Read counts ranged from 3 to 307 at that time.

## Method

### Winners announcement

1. Opened the public page read-only and signed out, in headless Chromium (Playwright) at 1694 × 1000 px, locale en-GB, time zone Europe/London. Two analytics requests were blocked.
2. Copied the rendered text verbatim into a static HTML page, keeping the original section order and wording. Styles were rebuilt from the page's computed CSS. The copy has no scripts.
3. Copied the hero image byte for byte: `winners/assets/object_detection.jpeg`, 800 × 533 px, 81,676 bytes, from https://www.readytensor.ai/images/competition/object_detection.jpeg. The Ready Tensor logos were not needed because the site header and footer are not reproduced.
4. Fonts: the live page requests Roboto Flex 300/400/500 and Roboto Condensed 400/500 from Google Fonts. On the capture date only Roboto Flex 400 and Roboto Condensed 400 and 500 were served, so the live text renders at weight 400 and heavier headings use browser-synthesised bold. The copy declares the same faces from local files so it renders the same way.
5. Evidence: `winners/assets/evidence-most-engaging-presentation-winner-3.png` (2320 × 836 px, 2× scale) is a screenshot of the award block on the live page, taken at 13:45:01.

### Entries listing

1. Opened the public listing read-only and signed out, in headless Chromium (Playwright) at 1694 × 1000 px.
2. Moved from page 1 to page 26 with the listing's own "Next" control. On each page the capture:
   - scrolled through the cards and waited for images to finish loading, with an extra 20 s wait where an image was still loading;
   - read the text and attributes of every card, then read the card titles again to confirm the page was stable.
3. Blocked 564 automatic background prefetches of entry and profile routes (`/publications…`, `/users…`, `/u/…`) that the site's framework issues for visible cards, plus 1 analytics request. No entry page, author profile or tag page was opened.
4. Saved only the image responses the listing itself loaded, into a temporary folder. These were reduced to thumbnails, and the temporary full-size files (about 211 MB) were deleted once the thumbnails had been checked.
5. Earlier, before the capture, the listing had been viewed once in an ordinary signed-in browser session to learn its structure. During that visit the site's framework automatically prefetched route data for about 10 visible entries. Nothing from that visit was saved.

### Thumbnails

- Raster images: EXIF orientation applied. Images taller than the card's image frame at the capture width (246 × 148 px) were centre-cropped to that ratio, which is what the listing showed at that width: it centres each image and crops it to fill the frame. Wider images keep their full width. Each image was then reduced, never enlarged, until it just covers 492 × 296 px (twice the card frame), and saved as WebP at quality 80.
- Animated GIFs (cards 047, 254, 333 and 498): re-encoded as animated WebP with all frames and frame timings.
- SVG images (cards 119, 131, 242, 273, 292, 316, 375, 433 and 480): copied unchanged.
- Uploaded avatar photos: reduced to 56 × 56 px WebP, twice the 28 px avatar size. Ready Tensor's default avatar SVGs and the "No image provided" placeholder were copied unchanged.
- File names are card numbers (`NNN.webp`, `NNN.svg`) or content hashes (`avatars/u-….webp`). Query strings, including signed CDN parameters, were never stored.
- 26 listing images passed through redirects (25 from github.com, 1 from blogs.gwu.edu). Each was matched to its final response (18 by GitHub attachment ID, 7 by raw.githubusercontent.com path, 1 by file name), and every match was confirmed by pixel dimensions.

## Thumbnails and bundled files

`entries/thumbnails/`: 340 files, 8,843,641 bytes.

- 302 entry-image thumbnails: 289 still WebP, 4 animated WebP, 9 SVG.
- `card-placeholder.jpg`, the "No image provided" placeholder (250 × 150 px), shared by 191 cards.
- `avatars/`: 27 Ready Tensor default avatar SVGs (99 uses) and 10 uploaded profile photos (11 uses).

`winners/assets/`:

- `object_detection.jpeg`, the page's hero image.
- The award evidence PNG.
- `fonts/`: Roboto Flex and Roboto Condensed variable fonts, Latin and Latin Extended subsets, copied unchanged from Fontsource (`@fontsource-variable/roboto-flex` 5.3.2 and `@fontsource-variable/roboto-condensed` 5.3.1). The two SIL Open Font License 1.1 texts are included, and all three pages share these fonts.

Where the 302 entry images were hosted (number of thumbnails):

- `app-cdn.readytensor.ai`: 240
- `github.com` (via redirects): 25
- `raw.githubusercontent.com`: 14
- `img.shields.io`: 5
- `miro.medium.com`: 3
- One each: `ars.els-cdn.com`, `blogs.gwu.edu`, `fegemo.github.io`, `gist.githubusercontent.com`, `hackster.imgix.net`, `i.imgur.com`, `images.pexels.com`, `img.newzone.top`, `machinethink.net`, `paddyzz.github.io`, `res.cloudinary.com`, `thepythoncode.com`, `user-images.githubusercontent.com`, `www.verywellhealth.com`, `zenodo.org`

## Missing images

These 13 images did not load on the live listing itself; the browser showed its broken-image alt text, "Publication hero image". They were not fetched any other way. In the archive, each of these cards shows a recreated broken-image label and an archive note.

| Card | Listing page | Title | Image host | What the live listing got |
|---|---|---|---|---|
| 058 | 3 | ASL Alphabet Recognition | `github.com` | no image rendered |
| 069 | 4 | Advanced Defect Detection in Integrated Circuit (IC) Leads Using Deep learning and Computer Vision | `www.cpcwiki.eu` | no image rendered |
| 156 | 8 | Advanced Image Captioning Transformer with Reinforcement Learning Optimization | `media.licdn.com` | HTTP 400 |
| 232 | 12 | Image-detection-software-for-gara | `github.com` | no image rendered |
| 245 | 13 | Sanjeevan - video calling web application for people with speaking disability | `media.licdn.com` | no image rendered |
| 248 | 13 | Advanced Image Captioning of Recipes using Multimodal Transformers | `github.com` | no image rendered |
| 260 | 13 | Developer | `github.com` | no image rendered |
| 325 | 17 | American Sign Language Recognition to Speech System for Medical Communication | `www.researchgate.net` | no image rendered |
| 371 | 19 | Car Object Detection Using Ultralytics YOLOv8 | `www.researchgate.net` | no image rendered |
| 437 | 22 | Visionary Text: AI-Powered Image Creation | `www.startpage.com` | HTTP 302 redirect, no image |
| 456 | 23 | Image segmentation | `github.com` | no image rendered |
| 474 | 24 | pose-estimation | `user-images.githubusercontent.com` | HTTP 502 |
| 503 | 26 | Smart Plant Care: Multimodal AI for Diagnosis and Solutions | `media.licdn.com` | HTTP 502 |

"No image rendered" means no usable image reached the page: the browser reported zero image width, and either no response was recorded or the response was not an image.

## Inaccessible or deliberately not captured

- The 13 images listed above.
- Individual entry pages, author profiles and tag pages were not opened, as instructed. Entry content, full author names and hidden tags (the "+N" chips) are therefore not archived; the "+N" chips are kept as displayed.
- Content visible only when signed in was not captured.
- The listing's dark-theme placeholder image was hidden in the light theme, never loaded, and is not archived.
- No access restriction was met on either page. Both loaded publicly without signing in, and nothing was bypassed.

## Differences from the live pages

### Both pages

- Added: an amber "Unofficial archival copy" bar with the source URL, capture date and navigation, and an archive footer.
- Not reproduced: the Ready Tensor site header (logo, navigation, sign-in), the shutdown banner, the cookie notice, scripts, analytics and tracking.
- Fonts are stored locally. Characters outside the Latin and Latin Extended subsets, such as the emoji in "Bobcat! - Your Singing AI Companion 🎵🤖", use the viewer's system fonts.

### Winners announcement

- Not reproduced: the animated particle background and the site footer. The buttons' animated gradient is static.
- Links:
  - The three listing buttons ("View Competition Entries", "Browse All Submissions", "View All Projects") open the archived listing at `../entries/index.html`.
  - Both links on "We Ask AI To Generate Images From A Podcasts' Audio" open the locally archived publication at `../../ai-images-from-podcast-audio/index.html`. The original link was https://app.readytensor.ai/publications/KXvlYJgFryRJ.
  - The other 64 links still go to winners' publication pages on app.readytensor.ai and will stop working when the platform goes offline.
- Added: a jump link to the Most Engaging Presentation award in the archive bar, and an amber outline on the award entry. Archive notes follow the Most Engaging Presentation summary and sit inside the award entry; the latter gives the original address and links the evidence screenshot. On screens narrower than 600 px the outlined entry has inner padding so the text does not touch the outline.
- Prize wording: the award entry keeps its final prize wording: "Prize: $300 cash for the team; digital certificates and a 1-year Pro Plan subscription for each team member." The page's original overview sections still show the pre-competition schedule. For this category that is "$250 for team + 6-month Pro Plan subscription for all team members", with a "$2,000" prize pool. Those sections are reproduced unchanged as part of the original page, but they are not the award's prize.

### Entries listing

- All cards are on one page instead of 26, in listing order, with a marker where each listing page began. There is no pagination control. An "End of the captured listing" note follows card 506.
- "Back to Competitions" (originally https://app.readytensor.ai/competitions) is replaced by "← Back to the competition archive home".
- "Click here for more details" opens the archived winners page in the same tab; the live link opened the live winners page in a new tab. The new-window icon is kept as on the original.
- Cards, avatars and tags are not links. The hover shadow and image zoom are not reproduced. Avatar tooltips (usernames) are kept.
- Images are reduced thumbnails, so on very large or high-density screens, or when zoomed in, they are softer than the live originals.
- At some window widths, for example just above each change in the number of columns, the grid makes cards narrower than at capture, and the image frame can shrink to 222 × 148 px. There the live listing would show a little more of the top and bottom of tall images, while the copy trims up to about 10% of the frame width from their sides instead. At the capture width, and on phones and tablets where the frame is wider, the crop matches.
- The 13 missing images are shown as described under "Missing images".

## Tests run

All tests below were run on 19 December 2026 on fresh extractions of this ZIP. They used Playwright's headless Chromium with the machine's networking switched off: a Linux network namespace with no network interfaces, where only the loopback interface was enabled for the HTTP test. Any request other than for local files, or for the local test server, would have been blocked and recorded. None was made.

1. ZIP layout: 359 entries under a single top-level folder, `competition/`. There are no empty folders, the ZIP integrity test (`unzip -t`) passed, and the extracted files are identical to the build output.
2. Static scan of the three HTML pages, including their inline CSS:
   - 647 local references and 8 in-page fragments resolve to existing files and ids, with exact file-name case.
   - All 618 resource references (images and fonts) are local and document-relative.
   - There are no root-relative, protocol-relative or directory links, no query strings, and no scripts, inline event handlers, iframes, forms, `<base>` tags or external stylesheets.
   - 73 ordinary links point to Ready Tensor pages (`app.readytensor.ai` and `www.readytensor.ai`).
   - Two links leave `competition/`: `../index.html` (home to the publications archive) and `../../ai-images-from-podcast-audio/index.html` (winners page to the publication).
3. Offline browser test of the add-on on its own (file://):
   - All three pages loaded with no scripts, no failed or blocked requests and no console errors.
   - Every image loaded: 1 on the winners page, and 603 on the entries page (302 thumbnails, 191 placeholders and 110 avatar images).
   - The fonts loaded from local files. There were no duplicate ids and no horizontal scrolling at 1440 px.
   - Navigation:
     - Home to winners and back, and home to entries and back, through the archive bar, the footer and "Back to the competition archive home".
     - "Click here for more details" opens the archived winners page, and "View Competition Entries" opens the archived listing.
     - The evidence PNG opens (2320 × 836 px).
   - Award:
     - "Jump to the award" on the home page, and the jump link at the top of the winners page (114 px from the top), both land on `#most-engaging-presentation-winner-3`, 16 px below the top of the window.
     - The entry's heading is "Most Engaging Presentation - Winner 3". It contains the title, "Sergio Solorzano and Maurizio Raffone" and the final prize wording.
     - The "Most Engaging Presentation - 3 winners" summary lists the entry and its authors.
     - Both title links point to `../../ai-images-from-podcast-audio/index.html`.
   - Entries:
     - 506 cards in order (card-001 to card-506) under the heading "Competition Entries (506)", with 26 page markers (25 × 20 + 6).
     - No links or link-like elements inside cards.
     - 191 placeholders, 302 thumbnails and 13 missing-image notes.
     - After scrolling to the end, the last row (cards 505 and 506) is fully visible. It is not clipped by any container, has no inner overflow, appears once, and sits above the end-of-listing note.
     - "Jump to listing page 26" and "Jump to the end of the listing" work.
4. Combined archive test:
   - The publications archive ZIP was extracted fresh to a temporary folder, and its contents were identical to the existing `Ready-Tensor-Archive` folder.
   - The add-on was extracted into it, beside `index.html` and `README.md`, and tests 2 and 3 were repeated.
   - Both links that leave `competition/` resolve. The home page opens the publications archive ("Ready Tensor Archive"), and the award's title link opens the archived publication "We Ask AI To Generate Images From A Podcasts' Audio".
   - The archive's `SHA256SUMS.txt` still verifies.
5. Project subpath over HTTP:
   - The combined copy was served by a local Python HTTP server so that the site lived under `/Ready-Tensor-Archive/`, as GitHub Pages project sites do.
   - Tests 3 and 4 passed again. All 350 local link and image targets returned HTTP 200, and the server logged only 200 responses.
   - The directory URL `/Ready-Tensor-Archive/competition/` worked with the same relative links.
   - When the test clicked away from the entries page before all its lazy-loaded images had arrived, the browser cancelled the remaining loads. The number varies from run to run. These are not missing files: every image was confirmed separately, and every local target returned HTTP 200.
6. Visual checks of screenshots:
   - The desktop rendering (1694 px) was compared side by side with the live pages on the capture date. This covered the headers, ordinary cards and special cards (SVG badges, an animated image and missing images).
   - Narrow screens were checked at 390 px and 820 px.
7. The existing publications archive was not modified. Its ZIP still has SHA-256 `e9e467cbf23262f0ec8c8e481a06f117adf8c7a235683f46636012714e3946dd` (50,602,288 bytes).

## Tests not run

- No live GitHub Pages deployment, because no repository, push or deployment was made, as instructed. The project-subpath behaviour was tested only with a local HTTP server.
- Only Chromium (Playwright's headless build) was used. Firefox, Safari and real phones or tablets were not tested; narrow screens were emulated at 390 px and 820 px.
- No screen-reader test or full accessibility audit.
- No test on a case-insensitive file system (Windows or macOS). The checks matched file names case-sensitively, which is the stricter test.
- Whether a browser shows or downloads `ARCHIVE-REPORT.md` depends on the browser and server. This was not tested beyond confirming that the file exists and is served.
- The 64 external links to app.readytensor.ai were not checked. They work only until the platform goes offline.

## Third-party material to review before publishing

GitHub Pages makes everything below publicly accessible. Before publishing, you may want to check the reuse terms for:

- Entry images: 302 thumbnails derived from images chosen by entrants. Copyright belongs to the entrants or to third parties. Some came from other publishers' sites, including `ars.els-cdn.com` (Elsevier), `www.verywellhealth.com`, `images.pexels.com`, `miro.medium.com` and `hackster.imgix.net`; the full host list is above.
- Personal data:
  - 10 uploaded profile photos (11 uses).
  - The usernames shown as avatar tooltips (595 avatars).
  - Entrants' names in the winners announcement text.
- Ready Tensor material: page text and design, award wording, the hero image, the default avatars, the "No image provided" placeholder and the evidence screenshot.
- Fonts: SIL Open Font License 1.1, which allows redistribution with the licence included. The licence texts are in `winners/assets/fonts/`.

GitHub's [Pages limits page](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) says a copy of an existing website made as a learning exercise is not prohibited, but must carry a prominent disclaimer that it is not associated with the original. Each page here carries an "Unofficial archival copy … not endorsed by Ready Tensor" notice. Whether that, and the republication of entrants' images, is appropriate is for you to decide.

## Unusually large files

| File | Bytes | Note |
|---|---|---|
| `entries/thumbnails/avatars/avatar_36.svg` | 966,302 | Ready Tensor default avatar (Adobe Illustrator SVG export), copied unchanged; 1 use, shown at 28 px |
| `entries/thumbnails/avatars/avatar_41.svg` | 877,912 | Same kind of file; 1 use |
| `entries/thumbnails/333.webp` | 614,310 | Animated, 93 frames |
| `entries/thumbnails/254.webp` | 591,554 | Animated, 260 frames, 53.2 s |
| `entries/index.html` | 409,113 | All 506 cards on one page |
| `entries/thumbnails/047.webp` | 216,258 | Animated, 45 frames |
| `winners/assets/evidence-most-engaging-presentation-winner-3.png` | 165,287 | Award evidence screenshot |

Every other file is under 135 KB. The whole add-on is 352 files, about 9.8 MB uncompressed, and the ZIP is about 8.6 MB. These sizes are far below the limits on [GitHub's large-files page](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github): a warning above 50 MiB, a block above 100 MiB, and 25 MiB per file when uploading in a browser. The [Pages limits page](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) caps a published site at 1 GB.

## Installing the add-on

Extract the ZIP and place the `competition/` folder beside `index.html` and `README.md` at the root of the existing `Ready-Tensor-Archive/`. Nothing in the existing archive needs to change. The archive's root `SHA256SUMS.txt`, `inventory.csv` and `inventory.json` describe the publications only and do not list the add-on; `SHA256SUMS.txt` still verifies once the add-on is added. To link to the add-on from the archive's own pages, use:

- HTML: `<a href="competition/index.html">Computer Vision Projects Expo 2024 – winners and entries (archived)</a>`
- Markdown: `[Computer Vision Projects Expo 2024 – winners and entries (archived)](competition/index.html)`

The add-on contains no copy of the three publications, no root `index.html` or `README.md`, and no scripts.
