# Data sources

This folder is a snapshot of two upstream lists. `scripts/update-data.mjs` refreshes it every week and rewrites this file only when the data changes.

## Disposable email domains

| | |
| --- | --- |
| Source | [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains), `disposable_email_blocklist.conf` |
| License | CC0 1.0 Universal, see [disposable/LICENSE.txt](disposable/LICENSE.txt) |
| Commit | [`c08bf2d289b4`](https://github.com/disposable-email-domains/disposable-email-domains/commit/c08bf2d289b45ef756e28f47f25d0b4ebc0dffe4) |
| Updated | 2026-12-21T06:39:21Z |
| Domains | 11752 |

Entries are registrable domains (or the third level under a public suffix). A listed domain also matches its subdomains. Upstream notes that it cannot guarantee every entry is still disposable, so keep your own allow list.

## IP ranges

| | |
| --- | --- |
| Source | [moonetix/datacenter-ip-ranges](https://github.com/moonetix/datacenter-ip-ranges), `data/providers/*.txt` |
| License | MIT for the repository; feed terms per provider in ip/providers.json |
| Commit | [`ed1282c5c086`](https://github.com/moonetix/datacenter-ip-ranges/commit/ed1282c5c0860453f7396913da1fc27368b7599a) |
| Updated | 2026-12-21T06:39:21Z |
| Ranges | 12207 IPv4, 14684 IPv6 |

| Provider | File | Category | IPv4 | IPv6 | Terms |
| --- | --- | --- | ---: | ---: | --- |
| Amazon Web Services | `aws` | cloud | 1770 | 2368 | Published by AWS for allow lists and filtering. No license is stated. |
| Google Cloud | `google-cloud` | cloud | 473 | 28 | Published by Google for allow lists and filtering. No license is stated. |
| Google services (excluding Google Cloud) | `google-services` | services | 299 | 98 | Published by Google for allow lists and filtering. No license is stated. |
| Oracle Cloud Infrastructure | `oracle-cloud` | cloud | 812 | 0 | Published by Oracle in its public documentation. No license is stated. |
| DigitalOcean | `digitalocean` | cloud | 190 | 54 | Self-published RFC 8805 geofeed, linked from the DigitalOcean docs. No license is stated. |
| Akamai Cloud (Linode) | `linode` | cloud | 241 | 42 | Self-published RFC 8805 geofeed, referenced in the Linode network records at ARIN. No license is stated. |
| Vultr | `vultr` | cloud | 124 | 21 | Self-published RFC 8805 geofeed of AS20473, referenced in the Vultr network records at ARIN. No license is stated. |
| Cloudflare | `cloudflare` | cdn | 15 | 7 | Published by Cloudflare for allow lists. No license is stated. |
| Fastly | `fastly` | cdn | 21 | 3 | Public, unauthenticated Fastly API endpoint. No license is stated. |
| GitHub (incl. Actions runners) | `github` | services | 4141 | 1481 | GitHub REST API, covered by the GitHub Terms of Service (API Terms). |
| iCloud Private Relay egress | `icloud-private-relay` | privacy-relay | 3381 | 10582 | Published by Apple for geolocation and server operators. No license is stated. |
| Tor exit nodes | `tor` | tor | 740 | 0 | Tor Project data, CC0 1.0 (no copyright). |
