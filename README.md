# UAE / Time

An interactive UAE timeline from 2018 to 2026, carrying through to the 2071 centennial.

**Live site:** https://uae-time-2071.vercel.app

**Silent walkthrough:** https://github.com/maazkhan-spec/uae-time-2071/releases/download/walkthrough-v1/uae-time-2071-walkthrough.mp4

## The experience

- The entry gate opens with four dates, so the first screen is already a story: VAT, the first Emirati in space, Hope, and the 2071 horizon.
- Scroll the timeline as a time machine. A compact chronometer follows the scroll, shows the live year, and opens into the rail and tour controls only when you ask it to.
- Follow the **60-second tour** from the entry screen, or press **T**.
- Every year ends with a **Seed / 2071** line and a primary source link.
- Build your own 2071 from three choices, then **download or share a QR-coded card**.
- Collect all nine year stamps in the Class 6A passport.
- Use the custom cursor, tilt cards, and era-aware interactions on desktop.
- On mobile, swipe between years or use the year controls.

Content is visible as soon as it enters the viewport, so fast scrolling never leaves a blank card waiting for an animation.

## A research trail, not a black box

The site makes three different kinds of claim visible:

- **Recorded history / 2018–2026** — each chapter links to a source.
- **Official plan / UAE Centennial 2071** — presented as policy, not prediction.
- **Speculative / Build your 2071** — student design fiction, labelled in the builder.

The sources panel at the bottom collects the main references, and every chapter carries its own link. Dates and figures are checked against public announcements available as of November 2026.

## Presenter mode

Add `?present=1` to the URL for a filled nine-stamp passport during a live demo. It writes nothing to storage; the real passport still starts empty.

Press **P** to open the passport normally. Finish all nine years to unlock the ending.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 4180
```

Then visit http://127.0.0.1:4180. The page is a single self-contained file and works offline once the web fonts have loaded.

## One project, five formats

The overture includes a five-cell handoff — **Short film / opening**, **Portrait wall / people**, **Data story / evidence**, **Physical model / future**, and **Interactive web / this timeline** — that places this site inside the class's five ways of telling the same story. This site is the date spine: the years, sources, and 2071 horizon the other four formats build on. The medium labels are working names and can be swapped for final team titles without changing the structure.

## The field guide

Between the timeline and the 2071 horizon, three reference pieces add context without turning the page into a textbook:

- **Between the chapters** — six cards for the moments the nine-year spine leaves out, from the 2016 Ministry of Happiness to the stories that never made headlines. The note on the section separates recorded context from reflective questions.
- **The country, annotated** — a UAE outline from Natural Earth's 1:50m countries data, with the national passenger network shown as a schematic and colour-keyed markers for ports, energy and oil sites. The map is a reading aid, not a navigation tool; the east-coast connector is deliberately simplified.
- **Every date, in one place** — a searchable, sortable register of every dated moment in the nine chapters, with links back to the chapter and its sources.

The coastline is real; the rail line and its east-coast connector are deliberately simplified and labelled as schematic. The register is generated from the same chapter data, so it cannot drift out of sync with the story above.

## Credits

Made by Maaz, Steve, Ilan, Akshay, and Joash — Class 6A.

The offline QR encoder is `qrcode-generator` v1.4.4 by Kazuhiko Arase, inlined under the MIT licence.
