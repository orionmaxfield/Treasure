# Launch checklist: treasurevalleymentalhealth.com (Wix -> Cloudflare Pages)

Prepared Nov 21, 2026 on branch `launch-checklist` (built on the approved `jennifer-v5-final`). **Nothing here is live.** Go-live needs Orion's OK and Jennifer's nameserver change.

## Already in this branch
- `_redirects`: every URL in the live Wix sitemap (checked Nov 21) has a 301 to its new page. Map below.
- `404.html`: a real not-found page (Cloudflare Pages serves it with a 404 status; without it any made-up URL answers 200 with the home page).
- `llms.txt`: plain-text summary of the practice and every page for AI search tools (the Wix one disappears at the switch). Built from each page's own title and description.
- The staging `noindex, nofollow` tag is STILL ON all 27 pages, on purpose, until launch day.

## Launch day, in order
1. Merge `jennifer-v5-final` and this branch into `main` (Cloudflare Pages project `treasure-valley-mental-health`, production branch `main`).
2. Remove the staging noindex tag from the 27 pages listed below (leave `404.html` alone, it stays noindex):
   - Mac: `grep -rl 'STAGING ONLY' --include=index.html . | xargs sed -i '' '/STAGING ONLY/d'`
   - Linux: `grep -rl 'STAGING ONLY' --include=index.html . | xargs sed -i '/STAGING ONLY/d'`
   - Check: `grep -rl 'noindex' .` should list only `404.html` (and this file and the README).
3. Run `python3 build_sitemap.py` (refreshes dates), commit, push `main`.
4. Cloudflare Pages > Custom domains: add `www.treasurevalleymentalhealth.com` and `treasurevalleymentalhealth.com`. Add a redirect rule so the bare domain 301s to `www` (canonicals and the sitemap use `www`).
5. Jennifer changes the nameservers at Wix (or points DNS at Cloudflare). Wait for the certificate.
6. Test on the real domain:
   - Home loads over https, and `http://` and the bare domain both land on `https://www.`
   - View source on 3 pages: no `noindex`.
   - Each old URL in the map below answers 301 to the right page (`curl -sI https://www.treasurevalleymentalhealth.com/about-5-4`).
   - A made-up URL answers 404 and shows the not-found page.
   - `/sitemap.xml`, `/robots.txt`, `/llms.txt` load.
   - Send one test request through the contact form.
7. Google Search Console: verify the domain, submit `https://www.treasurevalleymentalhealth.com/sitemap.xml`, ask for indexing of the home page.
8. Update the website link on the Google Business Profile and each Psychology Today profile.
9. Keep the Wix site (unpublished) for 30 days as a fallback. Recheck Search Console for 404s after one week.

## Redirect map (old Wix URL -> new page)
| Old Wix URL | What it was | New page |
|---|---|---|
| /team-3 | Meet Our Staff | /team/ |
| /about-5-4 | Joe Arzola | /joe-arzola/ |
| /about-5-3 | Jennifer Arzola | /jennifer-arzola/ |
| /about-5-2 | Charlene Holloway | /charlene-holloway/ |
| /about-5 | Catherine Millward | /cathy-millward/ |
| /about-5-1 | Leann Vaterlaus | /leann-vaterlaus/ |
| /copy-of-joe-arzola | Katie Aston | /katie-aston/ |
| /copy-of-charlene-holloway | Kaisa Nalewajko | /kaisa/ |
| /couples-therapy | Couples therapy | /couples-therapy-boise/ |
| /individual-therapy | Individual therapy | /services/ |
| /family-therapy-1 | Family therapy | /services/ |
| /specialized-learning | Specialized Learning | /services/ |
| /faq-s | FAQ | /faq/ |
| /insurance | Insurance | /fees/ |
| /book-online, /booking-calendar/*, /service-page/* | Wix booking | /contact/ |
| /blog, /post/* | Empty Wix blog (one template post) | / |
| /reading-materials | Reading Materials | / |
| /profile/* | Wix member profiles (about 30, auto-made) | / |

No new page for: Cathy Adolph (new, no old URL). Old pages with no close match go to /services/ or home.

## Noindex removal list (27 pages)
- adhd-therapy-boise/index.html
- anger-management-boise/index.html
- anxiety-therapy-boise/index.html
- cathy-adolph/index.html
- cathy-millward/index.html
- cbrs-boise/index.html
- charlene-holloway/index.html
- child-therapy-boise/index.html
- contact/index.html
- couples-therapy-boise/index.html
- depression-therapy-boise/index.html
- faith-based-counseling-boise/index.html
- faq/index.html
- fees/index.html
- grief-counseling-boise/index.html
- index.html
- jennifer-arzola/index.html
- joe-arzola/index.html
- kaisa/index.html
- katie-aston/index.html
- leann-vaterlaus/index.html
- online-therapy-idaho/index.html
- privacy/index.html
- reunification-therapy-boise/index.html
- services/index.html
- team/index.html
- trauma-therapy-boise/index.html
