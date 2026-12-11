# Michael Knowles | Real Estate Website

Static site (HTML, CSS, JS, no build step) for Michael Knowles, Keller Williams Memorial, Houston.
Design and content are modeled on his client presentations: the blue "A guide" header band, red name tag, the pricing pyramid, the 12-point marketing plan, and his own wording.

## Files
- `index.html`: the whole site (styles and script inline). Settings are in the `CONFIG` block near the end of the file.
- `guides.js`: generic guide content (seller + buyer slides, testimonials) used by the in-page reader.
- `guides/Guide-to-Selling-Your-Home.pdf`, `guides/Guide-to-Buying-Your-Home.pdf`: downloadable PDFs of the same content.
- `assets/`: headshot, KW Memorial logo, Michael Knowles logo.

## CONFIG (in index.html)
- `leadEndpoint`: URL that receives lead JSON (POST). Empty = leads are only kept in the visitor's browser, so **set this before launch** (Formspree, Zapier webhook, Resend function, etc.).
- `mlsUrl`: where the MLS gate sends visitors (https://michaelknowles.kw.com).
- `pdfBase`: folder for the PDFs (`guides/`). Set to `""` to hide the Download PDF buttons.
- `social`: Facebook, Instagram, LinkedIn and Google Reviews URLs. Empty links do nothing.

## Lead capture
Guides (name, email, phone, intent), the MLS gate, and the contact form all call `save()`, which stores the lead and POSTs it to `leadEndpoint`. Guide content is unlocked in the visitor's browser after the form is submitted.

## Before launch
- Set `leadEndpoint` and the `social` URLs.
- Confirm the IABS link and TREC Consumer Protection Notice text with the brokerage; swap in the official Equal Housing logo.
- Confirm career stats ($84M+, 327 properties) and awards wording with Michael (his two decks differ).
- Confirm client testimonial permissions (first names only are shown).
- Update the guide content in `build` source if numbers or rates change; rates and fee examples are illustrative.

## Publishing (GitHub Pages + GoDaddy domain)
1. Repo Settings > Pages > Deploy from branch `main`, folder `/ (root)`.
2. Pages > Custom domain: enter Michael's domain; enable Enforce HTTPS.
3. In GoDaddy DNS: add four `A` records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a `CNAME` for `www` pointing to `soldbymichaelknowles.github.io`.
