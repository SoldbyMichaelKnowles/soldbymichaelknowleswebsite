# Sold by Michael Knowles

Real estate website for Michael Knowles, Keller Williams Memorial (Houston, TX).
A static site: plain HTML, CSS and JavaScript, with no build step.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: styles, sections, forms, and the settings block |
| `guides.js` | Text of the Seller and Buyer playbooks, shown in the in-page reader |
| `guides/` | The two downloadable guide PDFs |
| `assets/` | Headshot, Michael Knowles logo, Keller Williams Memorial logo |

## Settings

Open `index.html` and search for `var CONFIG`. It sits near the bottom of the file.

| Setting | What to put there |
| --- | --- |
| `leadEndpoint` | URL that receives form submissions as JSON (see "Capturing leads" below). Empty means leads are not sent anywhere. |
| `mlsUrl` | Listings site opened after the search gate. Currently `https://michaelknowles.kw.com`. |
| `pdf` | Paths to the guide PDFs. Already set to the files in `guides/`. |
| `social` | Full URLs for `facebook`, `instagram`, `linkedin`, `google`. Empty ones stay inactive. |

## Capturing leads

Four forms use the same settings: the MLS gate, the search bar, the guide gate and the contact form.
Each sends a JSON POST to `leadEndpoint` with a `type` of `mls_search`, `guide_download` or `contact`, plus the fields entered.
Until `leadEndpoint` is set, submissions are only stored in the visitor's own browser.
Use any form service, CRM webhook or Google Apps Script web app that accepts a JSON POST.

## Still to confirm before launch

- Footer legal text: IABS link, TREC Consumer Protection Notice wording, official Equal Housing Opportunity logo. Confirm with the brokerage.
- Social media URLs.
- Company name in the copyright line.
- Stat tiles under the hero (20+ years, 5.0 reviews) and the guide text, reviewed by Michael.

## Publishing with GitHub and GoDaddy

Simplest path when the domain is registered at GoDaddy:

1. In this repository, open Settings, then Pages, and publish from the `main` branch, root folder.
2. In the Pages settings, enter the custom domain.
3. In GoDaddy DNS for the domain, add the records GitHub lists on its custom domain help page (four `A` records for the root domain and a `CNAME` for `www` pointing to `soldbymichaelknowles.github.io`).
4. Turn on "Enforce HTTPS" in Pages once the domain is verified.

If the domain comes with GoDaddy hosting, upload the contents of this repository to the hosting account's web root instead.
Either way, every change committed to `main` is the source of truth for the site.

## Working together

Make changes on a branch and open a pull request into `main` so both of you can review before anything goes live.
