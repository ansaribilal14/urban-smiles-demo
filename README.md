# Urban Smiles Dental Care

A complete dental-practice website in one file: 1,276 lines of HTML, CSS and JavaScript, no build step, no framework, no dependency beyond two Google Fonts.

Live: https://ansaribilal14.github.io/urban-smiles-demo/

## What it is

A single-page site for a dental practice in Chembur, Mumbai, built as a working demo of what a clinic site looks like when it is done properly: real treatment copy, a price estimator, reviews, a doctor profile, an FAQ, and a booking path that ends in a WhatsApp message.

Everything is in `index.html`. There is no `package.json`, no bundler, no server, no database.

## What is in the page

- **Hero** with the practice name, the promise, and the two actions a patient actually wants: book, or call.
- **Why this clinic**, the trust points a patient checks before booking.
- **Treatments**: seven categories - implants, clear aligners and braces, root canal, cosmetic and smile design, general and family, kids dentistry, and consultation. Each has a starting price and variants with a price range.
- **Cost estimator**: pick a treatment and a quantity, get a rupee range for the visit. The data lives in the `TREATMENTS` array at the top of the script.
- **Booking**: the form assembles a prefilled WhatsApp message to the clinic number and opens `wa.me`.
- **Reviews**, **doctor profile**, **FAQ**, **contact**.
- **Structured data**: a schema.org `Dentist` JSON-LD block in the head - address, hours, rating, founder - so search engines and map products can read the practice.

## Design and behaviour

- Inline CSS with custom properties, one palette, and a dark theme via `prefers-color-scheme`.
- Mobile first, safe-area aware (`viewport-fit=cover`).
- Icons are inline SVG paths, no icon font.
- Vanilla JavaScript only: it renders the treatment cards, runs the estimator, drives the FAQ accordion and builds the booking link. Nothing is fetched at runtime.

## Run it

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser. That works because the page loads nothing from disk.

## Reuse it for another clinic

1. Replace the practice details in the head: `<title>`, the meta description, and the JSON-LD block.
2. Replace the phone number. It appears in the JSON-LD, in the `tel:` links and in the `wa.me` links, so search for the digits.
3. Replace the `TREATMENTS` array with that clinic's treatments and price ranges.
4. Replace the reviews, the doctor section and the FAQ.
5. Change the colour tokens at the top of the `<style>` block if the clinic has a brand.

## What it does not do

- No backend. The booking form stores nothing; it hands the patient to WhatsApp with the message written.
- No analytics, no cookie banner, no tracking pixels.
- The prices are indicative ranges typed into the page. They are not a quote engine and they go stale.
- The practice details, the doctor's credentials, the review count and the prices are demo content written for the build. Nothing in this repo verifies them, so confirm them with the clinic before this is used for real.
- No tests, no accessibility audit, and no license file. With no license, the default is all rights reserved.
