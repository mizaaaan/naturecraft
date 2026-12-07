# Nature Craft

A small bilingual landscape-design website for Nature Craft in Doha. The project is plain HTML, CSS, and JavaScript: it has no build step or package dependencies.

## Project map

| File or folder      | What it contains                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| `index.html`        | Page structure, navigation, and clearly labeled sections in display order.                            |
| `styles.css`        | Design tokens, shared layout, component styles, responsive rules, and reduced-motion handling.        |
| `app.js`            | Bilingual copy and site data, garden-scene illustration helpers, section rendering, and interactions. |
| `media/`            | Local CC0 garden photographs used in the garden-style selector.                                       |
| `media/work/`       | Nature Craft's own media, in landscape: hero background loop, 30 s showreel, before/after and job photos. |
| `MEDIA-LICENSES.md` | Photo sources and licensing notes.                                                                    |

## Page sections

The matching HTML comments and section IDs make each section easy to find in `index.html`:

1. `#top` — hero and introduction
2. `#services` — service cards
3. `#work` — 30-second showreel, before/after photos and job-site gallery
4. `#styles` — garden-style photo selector and morning / dusk / night controls
5. `#plants` — plant selector and care facts
6. `#process` — project timeline
7. `#year` — seasonal garden calendar
8. `#plans` — care-plan cards
9. `#contact` — enquiry form

The site header and footer sit outside `<main>` and have their own labels.

## Where to edit content

- **English and Arabic wording:** edit the `en` and `ar` values in the data groups near the top of `app.js`.
- **Garden selector photos and alt text:** edit `SCENE_MEDIA` in `app.js`; keep the photo file and its credit in `media/` and `MEDIA-LICENSES.md` in sync.
- **Videos and work photos:** the hero background video and the `#work` section are in `index.html`; files live in `media/work/`. Both videos are landscape 16:9 with no sound, each with a matching `.jpg` poster frame. They play muted only while on screen (reduced-motion visitors see the poster; the showreel keeps its controls). Use 16:9 for any replacement: 1280×720 for the showreel, 960×540 for the darkened hero loop, H.264 with `+faststart`. Photos are 16:9 too.
- **Plants and care information:** edit `PLANTS` in `app.js`.
- **Business phone, email, and WhatsApp:** set the real values in `CONFIG` in `app.js` before launch. Contact rows stay hidden while blank. The green **Prepare my enquiry** button opens WhatsApp straight away with the enquiry addressed to the configured business number (the customer still taps Send in WhatsApp); the confirmation panel below the form keeps a **Send via WhatsApp** button in case the browser blocks the new tab. With no number set, otherwise it opens WhatsApp's recipient picker with the enquiry text ready. Use the international country code without `+` or spaces for WhatsApp (for example, `974...`). The WhatsApp number also shows as its own row in the contact section.
- **Social links (Facebook, Instagram, TikTok, WhatsApp):** edit the `social` lists in the contact section and footer of `index.html`. Their icons are the `ic-*` symbols at the top of `index.html` (from Simple Icons, CC0).
- **Care-plan enquiries:** each plan card carries its selected plan into the contact message automatically.
- **Colors and fonts:** edit the custom properties at the top of `styles.css`.
- **Layout and appearance:** use the named component groups in `styles.css` (navigation, hero, garden designer, plants, process, calendar, plans, contact, footer).
- **Page structure:** edit the named section in `index.html`; keep its `id` if navigation links depend on it.

## Run locally

From this folder, start any static file server. If Python is installed, run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. The site loads its scripts, stylesheet, and photos from this folder. Google Fonts are loaded from the web.

## Before handover or launch

- Add the business phone, email, and WhatsApp number to `CONFIG` in `app.js`.
- Confirm the contact section's service areas and the callback wording in `index.html` match the business.
- Check the photo credits in `MEDIA-LICENSES.md` if media files are replaced.
- Open the page in a browser and check both English and Arabic, desktop and mobile layouts, each garden-style/time-of-day control, the plant selector, seasonal tabs, and an enquiry from every care plan.

## How the JavaScript is organized

`app.js` is wrapped in a private function so its helpers do not create global variables. Its labeled groups are:

1. Scene color palettes, SVG primitives, and four garden compositions
2. Bilingual website content and configuration
3. Shared selections and section renderers
4. Language switching, contact-message helpers, and event bindings
5. Initialization

The photo-based garden selector is separate from the hero's animated concept illustration. The illustration engine remains available for the hero scene; the selector photo changes with the chosen garden and time of day.
