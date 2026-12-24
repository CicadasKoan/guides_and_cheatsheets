# Resources — Staying Current

Where to track new CVEs, zero-days, breaches, and general infosec news. Most people wire the key ones into an RSS reader (see the bottom) so it's one dashboard instead of ten tabs.

---

## Vulnerabilities / new CVEs
- **NVD** — nvd.nist.gov — the official US vuln database; every CVE with CVSS scores.
- **CVE.org** (MITRE) — the registry that issues CVE IDs.
- **CVE Trends** — cvetrends.com — which CVEs are spiking on social media *right now*. Best "what matters today" view.
- **OpenCVE** — opencve.io — subscribe to specific vendors/products and get alerted on new CVEs for them.
- **CVEDetails** / **VulDB** — searchable databases with history and stats.

## Actively exploited & zero-days (the "used in the wild *now*" list)
- **CISA KEV** — cisa.gov/known-exploited-vulnerabilities-catalog — **the one to watch.** On KEV = being exploited in the wild. US agencies must patch these.
- **Google Project Zero** — the "0day In the Wild" tracker (googleprojectzero.blogspot.com) — real zero-days caught being used.
- **Zero Day Initiative (ZDI)** — zerodayinitiative.com — advisories and upcoming disclosures.
- **Exploit-DB** — exploit-db.com — public PoCs/exploits as they drop.

## Data leaks & breaches
- **Have I Been Pwned** — haveibeenpwned.com — check an email/password against known breaches (has a free API).
- **DataBreaches.net** — breach news coverage.
- **Ransomware.live** / **ransomwatch** — track ransomware gangs' leak sites and victim postings.

## News & daily reading
- **BleepingComputer** — bleepingcomputer.com
- **The Hacker News** — thehackernews.com
- **Krebs on Security** — krebsonsecurity.com
- **Dark Reading** — darkreading.com
- **The Record** — therecord.media
- **SANS Internet Storm Center** — isc.sans.edu — a daily analyst diary of what's happening.

## Communities
- **r/netsec** and **r/cybersecurity** (Reddit)
- **Infosec Mastodon** (infosec.exchange) and the X/Twitter infosec crowd — fastest for breaking news.
- Tool-specific Discords (Flipper, Marauder, Bruce, etc.).

## CTF / practice
- **CTFtime** — ctftime.org — calendar of upcoming CTF competitions + team rankings + past challenges.
- **TryHackMe**, **Hack The Box** (+ HTB Academy), **PortSwigger Web Security Academy**, **PicoCTF**, **OverTheWire**.

---

## RSS feeds (plug these into any reader)
Grab the feed URL from each site (look for the RSS icon), or start with these:

| Source | Feed |
|---|---|
| BleepingComputer | `https://www.bleepingcomputer.com/feed/` |
| The Hacker News | `https://feeds.feedburner.com/TheHackersNews` |
| Krebs on Security | `https://krebsonsecurity.com/feed/` |
| Dark Reading | `https://www.darkreading.com/rss.xml` |
| SANS ISC Diary | `https://isc.sans.edu/rssfeed.xml` |
| The Record | `https://therecord.media/feed/` |
| Exploit-DB | `https://www.exploit-db.com/rss.xml` |
| Google Project Zero | `https://googleprojectzero.blogspot.com/feeds/posts/default` |
| CISA Alerts | `https://www.cisa.gov/cybersecurity-advisories/all.xml` |

> Feed URLs change occasionally — if one 404s, visit the site and grab the current RSS link.

**Readers:** Feedly (hosted, easy), or self-host one. Or build your own page on GitHub — see below.

---

## Build your own feed page on GitHub
You can host a self-updating news dashboard on GitHub for free using **GitHub Pages + GitHub Actions**:

- **osmosfeed** (`github.com/osmoscraft/osmosfeed`) — purpose-built for exactly this. You list your feed URLs in a YAML file, a GitHub Action runs on a schedule (e.g. hourly), fetches all the feeds, and publishes a static reader page to GitHub Pages. No server, no cost.
- The flow: fork/clone the template → add the feed URLs above to its config → enable GitHub Pages → the Action keeps the page fresh on a cron schedule.

That gives you a personal, always-updated security-news page living in your own repo.

*For situational awareness and learning. Reading about a breach or CVE is research; acting on it against systems you don't own is not.*
