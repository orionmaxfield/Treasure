# Treasure Valley go-live: where things stand (Dec 10, 2026, 1:05 PM MT) and the exact sequence

Done today (nothing visible to visitors changed):
- treasurevalleymentalhealth.com added to Orion's Cloudflare account (Free plan). Status: pending nameserver change. Nameservers assigned: marek.ns.cloudflare.com and rihana.ns.cloudflare.com (same pair as the Nov notes).
- The 4 records Wix uses (3 A to 185.230.63.x, www CNAME cdn3.wixdns.net) were imported and set to DNS only. No MX/TXT exist on the domain (no email on it).

Blocker found: Wix will not accept custom nameservers while the domain is assigned to the Wix site. It must be unassigned first, and Wix says that takes the Wix site offline at once. So the moment the nameservers move, Cloudflare must already be serving the new site, or visitors get a Wix "not connected" page.

Go-live sequence (Orion says "go live" and the live session runs steps 1-4 in order, 20-30 minutes):
1. Merge claude/overnight-dec9 into main (push). Remove the 27 noindex lines (one command in LAUNCH-CHECKLIST.md), run build_sitemap.py, commit, push. Pages redeploys main (~1 min).
2. Cloudflare Pages > treasure-valley-mental-health > Custom domains: add www.treasurevalleymentalhealth.com and treasurevalleymentalhealth.com. Cloudflare writes the CNAME records in the zone (replacing the Wix A/CNAME records: delete the 3 A records and the www CNAME to Wix first). Add the bare-domain -> www redirect rule.
3. Wix: Domains > the domain > "..." > Unassign from this site, then Nameservers > Use custom nameservers > marek/rihana. (Jennifer's Wix session is signed in on this Mac today.)
4. Wait for "Active" in Cloudflare (minutes to a few hours), then the tests in LAUNCH-CHECKLIST.md step 5, then Search Console (step 6).
Gap during propagation: resolvers still on Wix nameservers may show the Wix "not connected" page for up to a few hours. Doing it in the evening reduces who sees it.
If "not today": nothing else to undo. The Cloudflare zone just sits pending (Cloudflare deletes an unactivated zone after about 28 days, which is why the Nov zone vanished).
