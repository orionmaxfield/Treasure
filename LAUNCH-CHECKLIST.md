# Launch checklist: treasurevalleymentalhealth.com (Wix -> Cloudflare Pages)

Branch `claude/overnight-dec9` (built on `launch-checklist`, which sits on the approved `jennifer-v5-final`). Updated Dec 9 2026.

**Nothing in this branch is live.** The preview at treasure-valley-mental-health.pages.dev deploys `main`, which has none of these files yet. Every step below that changes something visible is marked **ORION** (needs Orion to run it) or **JENNIFER** (needs Jennifer).

## What this branch already contains
- `_redirects`: a 301 for every URL in the live Wix sitemap index (re-crawled Dec 9 2026: 18 pages, 1 booking service, 1 blog post, the blog feed, ~30 member profiles) and every home-page menu link. Map at the bottom of this file.
- `404.html`: a real not-found page in the site's style. Cloudflare Pages serves it with a 404 status. Without it, any made-up URL returns the home page with a 200 (that is what the preview does today).
- `llms.txt`: plain-text summary of the practice and all 26 public pages (privacy left out on purpose) for AI search tools. The Wix llms.txt disappears at the switch.
- `sitemap.xml`: 27 URLs (the 26 public pages + privacy). `robots.txt` points at it.
- The staging `noindex, nofollow` tag is **still on all 27 pages**, on purpose. See the exact lines below.

## The noindex lines (DO NOT remove until launch day)

Every page has the same line as **line 6** of its `index.html`:

```html
  <meta name="robots" content="noindex, nofollow"><!-- STAGING ONLY: delete this line at domain cutover -->
```

The 27 files (all `line 6`):

| File | File |
|---|---|
| `index.html` | `jennifer-arzola/index.html` |
| `adhd-therapy-boise/index.html` | `joe-arzola/index.html` |
| `anger-management-boise/index.html` | `kaisa/index.html` |
| `anxiety-therapy-boise/index.html` | `katie-aston/index.html` |
| `cathy-adolph/index.html` | `leann-vaterlaus/index.html` |
| `cathy-millward/index.html` | `online-therapy-idaho/index.html` |
| `cbrs-boise/index.html` | `privacy/index.html` |
| `charlene-holloway/index.html` | `reunification-therapy-boise/index.html` |
| `child-therapy-boise/index.html` | `services/index.html` |
| `contact/index.html` | `team/index.html` |
| `couples-therapy-boise/index.html` | `trauma-therapy-boise/index.html` |
| `depression-therapy-boise/index.html` | |
| `faith-based-counseling-boise/index.html` | |
| `faq/index.html` | |
| `fees/index.html` | |
| `grief-counseling-boise/index.html` | |

`404.html` line 6 is a different tag (`<meta name="robots" content="noindex">` with a "Keep" comment). **Leave it.** A not-found page should never be indexed.

One command removes all 27 at once (run from the repo root, on launch day only):

```sh
# Mac
grep -rl 'STAGING ONLY' --include=index.html . | xargs sed -i '' '/STAGING ONLY/d'
# Linux
grep -rl 'STAGING ONLY' --include=index.html . | xargs sed -i '/STAGING ONLY/d'
# Check: should print only ./404.html, ./LAUNCH-CHECKLIST.md and ./README.md
grep -rl 'noindex' .
```

## Launch day, in order

1. **ORION: merge to `main`.** Merge `claude/overnight-dec9` (it contains `jennifer-v5-final` and `launch-checklist`) into `main`. Cloudflare Pages project `treasure-valley-mental-health`, production branch `main`, redeploys on push. At this point the preview gets the redirects, 404 page and llms.txt, but is still noindex, so nothing is exposed to Google yet.
2. **ORION: remove the 27 noindex lines** with the command above. Run `python3 build_sitemap.py` (refreshes `lastmod` dates; it does not add or remove pages). Commit, push `main`.
3. **ORION: Cloudflare Pages > Custom domains.** Add `www.treasurevalleymentalhealth.com` and `treasurevalleymentalhealth.com` to the Pages project. Add one redirect rule (Rules > Redirect Rules, or a Bulk Redirect) so the bare domain 301s to `https://www.treasurevalleymentalhealth.com/$1`. The canonicals, `sitemap.xml`, `robots.txt` and `llms.txt` all use `www`.
4. **JENNIFER: nameserver change at Wix.** She signs in to Wix > Domains > treasurevalleymentalhealth.com > Advanced > Name servers, chooses "Use custom name servers", and replaces Wix's two with:
   - `marek.ns.cloudflare.com`
   - `rihana.ns.cloudflare.com`
   (These are the two Cloudflare assigned when the zone was added; confirm them in Cloudflare > the domain > Overview > Nameservers before sending her the email.) Propagation is usually under an hour, up to 24 h. Cloudflare issues the certificate once it sees the nameservers. **Do not cancel the Wix plan yet** (step 9).
5. **ORION: test on the real domain** once the certificate is active:
   - `https://www.treasurevalleymentalhealth.com/` loads; `http://` and the bare domain both 301 to `https://www.`
   - View source on 3 pages: no `noindex`.
   - Each old URL in the map 301s to the right page, e.g. `curl -sI https://www.treasurevalleymentalhealth.com/about-5-4 | head -3` shows `301` and `location: /joe-arzola/`.
   - A made-up URL (`/no-such-page/`) answers **404** and shows the not-found page.
   - `/sitemap.xml`, `/robots.txt`, `/llms.txt` load.
   - Send one test request through the contact form (Formspree form `mjykvdzr`); confirm it arrives.
6. **ORION: Google Search Console.**
   1. search.google.com/search-console > Add property > **Domain** property `treasurevalleymentalhealth.com` (covers www, non-www, http, https).
   2. Verify with the DNS TXT record Google shows: add it in Cloudflare > DNS > Records (Type TXT, Name `@`, Content = the `google-site-verification=...` string). Click Verify.
   3. If Jennifer already has a URL-prefix property for the Wix site (`https://www.treasurevalleymentalhealth.com/`), ask her to add Orion as an owner so the history and the old sitemap submissions stay visible; otherwise the domain property is enough.
   4. Sitemaps > enter `https://www.treasurevalleymentalhealth.com/sitemap.xml` > Submit. If the old Wix sitemap URLs are still listed (`pages-sitemap.xml` etc.), delete them; they now 301 to the new sitemap anyway.
   5. URL Inspection > the home page > Request indexing. Repeat for `/services/`, `/team/`, `/contact/`.
   6. Settings > Change of address is **not** needed (same domain).
   7. One week later: Indexing > Pages, look for "Not found (404)" and "Page with redirect"; both should only list old Wix URLs. Fix any 404 that is not in the redirect map by adding a line to `_redirects`.
7. **ORION: update the website link** on the Google Business Profile and on each Psychology Today profile (use each therapist's own page URL, e.g. `/jennifer-arzola/`).
8. **ORION: Bing Webmaster Tools** (optional, 5 minutes): import the Search Console property, submit the same sitemap.
9. **Keep the Wix site for 30 days** as a fallback (unpublished or left as is; with the nameservers moved nobody reaches it). Then Jennifer can cancel the Wix premium plan. Keep the domain registration where it is unless she wants to transfer it.

## Known gaps to decide before or right after launch (not blockers)
- Headshots: `images/kaisa.jpg` and `images/cathy-millward.jpg` do not exist, so Kaisa and Cathy Millward show an initials block (the site's planned fallback). Kaisa's page `og:image` points at the missing file. Ask Jennifer for the two photos.
- `/team/` shows six phone numbers (therapists' direct lines plus the main 208-479-1116). Fine if intended; confirm with Jennifer, since six numbers on one page dilute the business's NAP signal for Google.
- `/specialized-learning` is redirected to `/cbrs-boise/` because the Wix home page's "Care Coordination & C.B.R.S. - Learn More" button points at it. If that page was something else, change the one line in `_redirects` to `/services/`.

## Redirect map (old Wix URL -> new page), verified Dec 9 2026 by opening each old URL
| Old Wix URL | Its title on Wix | New page |
|---|---|---|
| /team-3 | Meet Our Staff | /team/ |
| /about-5-4 | Joe Arzola | /joe-arzola/ |
| /about-5-3 | Jennifer Arzola | /jennifer-arzola/ |
| /about-5-2 | Charlene Holloway | /charlene-holloway/ |
| /about-5 | Catherine Millward | /cathy-millward/ |
| /about-5-1 | Leann Vaterlaus | /leann-vaterlaus/ |
| /copy-of-joe-arzola | Katie Aston | /katie-aston/ |
| /copy-of-charlene-holloway | Kaisa Nalewajko | /kaisa/ |
| /individual-therapy | Individual Therapy | /services/ |
| /couples-therapy | Couples Therapy | /couples-therapy-boise/ |
| /family-therapy-1 | Family Therapy | /services/ |
| /specialized-learning | Specialized Learning (CBRS button target) | /cbrs-boise/ |
| /faq-s | FAQ's | /faq/ |
| /insurance | Insurance | /fees/ |
| /reading-materials | Reading Materials | / |
| /book-online, /booking-calendar/*, /service-page/* (one service: counseling-session) | Wix booking | /contact/ |
| /blog, /blog/*, /post/* (one template post), /blog-feed.xml | Empty Wix blog | / |
| /profile/* (~30 auto-made member profiles, /profile and /followers) | Wix members | / |
| /pages-sitemap.xml and the 4 other Wix sitemap files | Wix sitemaps | /sitemap.xml |

The Wix menu's "Contact" is an on-page anchor on the home page (no URL), and `/contact` on Wix is already a 404, so the new `/contact/` has no old URL to inherit. Cathy Adolph is new (no old URL).
