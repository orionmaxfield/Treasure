# Treasure Valley go-live: where things stand (Dec 10, 2026, 1:05 PM MT) and the exact sequence

Done today (nothing visible to visitors changed):
- treasurevalleymentalhealth.com added to Orion's Cloudflare account (Free plan). Status: pending nameserver change. Nameservers assigned: marek.ns.cloudflare.com and rihana.ns.cloudflare.com (same pair as the Nov notes).
- The 4 records Wix uses (3 A to 185.230.63.x, www CNAME cdn3.wixdns.net) were imported and set to DNS only. No MX/TXT exist on the domain (no email on it).

Blocker found: Wix will not accept custom nameservers while the domain is assigned to the Wix site. It must be unassigned first, and Wix says that takes the Wix site offline at once. So the moment the nameservers move, Cloudflare must already be serving the new site, or visitors get a Wix "not connected" page.

UPDATE 1:25 PM: Pages refuses to attach a custom domain while the zone is pending ("Transfer your DNS to Cloudflare" first), so the custom domain step must come AFTER activation. Done since noon: analytics beacon on every page (commit 5e117f7, branch pushed, preview verified: 200, beacon, real 404, old-URL 301s), Jennifer emailed (launch ~7:30 PM), launch-week kit being written.

Go-live sequence (Orion approved 12:50 PM; one-shot cron fires 7:26 PM; 20-40 minutes):
1. Merge claude/overnight-dec9 into main (push). Remove the 27 noindex lines (one command in LAUNCH-CHECKLIST.md), run build_sitemap.py, commit, push. Pages redeploys main (~1 min). Verify treasure-valley-mental-health.pages.dev shows the new site with no noindex.
2. Wix (Jennifer's session, tab open): Domains > the domain > "..." > Unassign from this site; then Manage DNS records > Nameservers > Use custom nameservers > marek.ns.cloudflare.com + rihana.ns.cloudflare.com > save.
3. Cloudflare > the domain > Overview > "Check nameservers" every few minutes until Active (usually under an hour).
4. The moment it is Active: Pages > Custom domains > add www.treasurevalleymentalhealth.com (accept replacing the Wix CNAME) and treasurevalleymentalhealth.com (accept replacing the 3 A records); then Rules > Redirect Rules: bare domain -> https://www.treasurevalleymentalhealth.com/$1 (301). SSL/TLS stays Full.
5. Tests in LAUNCH-CHECKLIST.md step 5; Search Console + Bing (client-kit/treasure/launch-week/search-console.md); Email Routing (email-routing.md) can wait for morning.
6. "We're live" note to Jennifer (in the Arzola updates thread), one FYI line in #client-websites, LAUNCH-LOG.md.
Gap: between the Wix unassign (step 2) and step 4, visitors get a Wix "not connected" page; expected 15-60 minutes.
Gap during propagation: resolvers still on Wix nameservers may show the Wix "not connected" page for up to a few hours. Doing it in the evening reduces who sees it.
If "not today": nothing else to undo. The Cloudflare zone just sits pending (Cloudflare deletes an unactivated zone after about 28 days, which is why the Nov zone vanished).
