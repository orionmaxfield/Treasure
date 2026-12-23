# Treasure Valley Mental Health: website

Plain HTML site, no build step. Live at https://www.treasurevalleymentalhealth.com since December 10, 2026 (moved from Wix).

**Never put private notes, passwords, or client details in this folder.** Cloudflare Pages publishes every file here. `_redirects` sends the addresses of this file, `images/README.md`, and `build_sitemap.py` to the home page, but treat them as public anyway.

**URL structure:** every page except the home page lives in its own folder as `index.html`, so the public address has no `.html` on the end (`/team/`, `/anxiety-therapy-boise/`). Link between pages with `../name/` from inside a folder, or `name/` from the home page.

## Hosting
- Cloudflare Pages project `treasure-valley-mental-health`. Production branch is `main`. **Pushing `main` publishes the site within about a minute.** Other pushed branches get a preview address only.
- The domain sits in the same Cloudflare account. Nameservers: `marek.ns.cloudflare.com` and `rihana.ns.cloudflare.com`. A Cloudflare redirect rule sends the bare domain to `www`. Canonicals, `sitemap.xml`, `robots.txt`, and `llms.txt` all use `www`.
- Visitor counts come from the Cloudflare Web Analytics line in every page's head.
- `404.html` is the not-found page. It keeps its own `noindex` tag on purpose. No other page should have one.

## Pages
- `index.html`: home, with the appointment form and a short questions section
- `services/`: what we treat
- `team/`: therapist bios
- `joe-arzola/`, `jennifer-arzola/`, `charlene-holloway/`, `cathy-millward/`, `katie-aston/`, `kaisa/`, `cathy-adolph/`: one page per person (these are the links to put on Psychology Today and social profiles)
- `anxiety-therapy-boise/`, `depression-therapy-boise/`, `trauma-therapy-boise/`, `couples-therapy-boise/`, `child-therapy-boise/`, `grief-counseling-boise/`, `anger-management-boise/`, `adhd-therapy-boise/`, `faith-based-counseling-boise/`, `online-therapy-idaho/`, `cbrs-boise/`, `reunification-therapy-boise/`: one page per service
- `faq/`, `fees/`, `contact/` (form, map, crisis resources, short questions section), `privacy/`
- `_redirects`: old Wix addresses to new pages, a former clinician's pages to `/team/`, and internal files to `/`
- `llms.txt`: plain-text summary for AI search tools. Update it when a page's description changes.
- `sitemap.xml`, `robots.txt`: for search engines. Run `python3 build_sitemap.py` after any change to pages, and on the day a change goes live.
- `styles.css`, `site.js`: shared

## The form
Both forms (home and contact) post to Formspree form `mjykvdzr`. Submissions go to the recipient set in the Formspree dashboard. To change who receives them, change it there, not in the HTML.
- `site.js` puts the chosen therapist's name in the email subject ("Appointment request for Katie Aston (website)"), so the inbox can filter or forward by name.
- Formspree's free plan sends to one inbox and allows 50 submissions a month.

## Photos
See `images/README.md` for names, sizes, and credits. `images/kaisa.jpg` and `images/cathy-millward.jpg` are still missing, so those two show initials. When a photo file is missing, `site.js` shows an old Wix photo, initials, or nothing.

## Rules for the words
- Name a concern or approach only if someone on the current team offers it. When a person leaves, search the whole site for what only that person offered, not just the name.
- Do not ask clients for reviews. Counseling ethics codes limit it. The footer says "Find us on Google".
- Keep every 988 line.

## Common edits
- **Add or remove a person:** one `<div class="bio">` block and jump link in `team/`, one `<a class="person">` block and one `employee` entry in `index.html`, the cards on service pages and other bios, `llms.txt`, and (therapists only, not CBRS staff) one `<option>` in the "Who would you like to see?" list in `index.html` and `contact/`. For someone leaving, delete the folder and add two lines to `_redirects`.
- **Hide "Now accepting new clients":** delete the single `<div class="accepting">` line in `index.html`.
- **Hours, address, phone:** in the header, footer, and hidden business facts (JSON-LD) in `index.html`. Keep them identical to the Google Business Profile.
- **Insurance list:** `fees/`, plus the questions section on home and contact (visible words and the hidden copy above them).
- **Crisis bar:** the `<div class="crisis">` at the top of every page.
- **Colors:** the `:root` variables at the top of `styles.css`.

## Checks after publishing
- An old address such as `/about-5-4` lands on the right page, and a made-up address shows the not-found page.
- `/sitemap.xml`, `/robots.txt`, and `/llms.txt` open. `/README.md` goes to the home page.
- Google Search Console: submit `https://www.treasurevalleymentalhealth.com/sitemap.xml` (`www`). Any "Not found" address that isn't in `_redirects` gets a new line there.

## Ideas, not built
- Google Ads landing page: copy `contact/`, strip the menu, keep the form.
- Spanish-language page if a bilingual clinician is confirmed.
