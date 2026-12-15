# Orion Clinic Miami (US, EN/ES)

Demo site for a fictional clinic. Static site, no build step. Deploy this folder as is.

## Pages

| File | Page |
|---|---|
| index.html | Home (planner, before & after, contact form) |
| aesthetic-medicine.html, plastic-surgery.html, hair-restoration.html | Specialties |
| hair-transplant.html, beard-and-brows.html, eyelid-surgery.html, rhinoplasty.html, breast-augmentation.html, liposuction.html, botox-and-fillers.html, hifu.html | Treatments |
| prices.html, about.html, contact.html | Prices, About us, Contact |
| my-plan.html | My plan: sample plan without a code, real plan with `?kod=OR-XXXX` |

Every page is pre-rendered HTML and shows instantly. The interactive part (planner, forms, EN/ES, sliders, animations) loads from `dc-runtime.js` on the first scroll, tap or key press. `US-*.dc.html` files and the `dct/` folder are used by that script. Do not delete them.

## Backend

Paste the US Google Apps Script Web app URL into `config.js` (`window.ORION_US_API`). Empty = the current backend is used.

## Vercel

Import the repository, Framework Preset: **Other**, Build Command: empty, Output Directory: `.` (root). `vercel.json` sets clean URLs and `noindex` headers. Search indexing is off (robots.txt, meta robots, X-Robots-Tag).
