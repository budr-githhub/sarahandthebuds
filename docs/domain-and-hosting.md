# Domain & Hosting Notes

Last verified: September 12, 2026. Functional release: `c5577d2f48be025863ef3ec835dece2c9c2022ab` ([PR #2](https://github.com/budr-githhub/sarahandthebuds/pull/2)).

## Current configuration

| Item | Verified state |
|---|---|
| Registrar | IONOS |
| Host / project | Cloudflare Pages / sarahandthebuds |
| Repository / production branch | budr-githhub/sarahandthebuds / main |
| Source / output | Repository root / dist |
| Build command | pnpm build |
| Runtime requirement | Node >=22.12.0; actual successful build runtime versions not retained |
| Public domain | https://sarahandthebuds.com |
| www | Active with SSL; permanent redirect to apex |
| Pages hostname | sarahandthebuds.pages.dev |
| Nameservers | dax.ns.cloudflare.com; samara.ns.cloudflare.com |
| Apex and www DNS | Proxied CNAME to sarahandthebuds.pages.dev |
| Booking email | booksarahandbud@gmail.com |

Git integration is connected. Merges to main trigger production builds, including documentation-only changes. PR branches create previews. Do not recreate this project or repeat the original nameserver cutover.

## Routing and indexing

The active Single Redirect rule is named “Redirect www to main band site”. It matches `https://www.sarahandthebuds.com/*`, targets `https://sarahandthebuds.com/${1}`, returns 301 and preserves query strings. This was implemented as a Single Redirect, not the earlier proposed Bulk Redirect. HTTP www first upgrades to HTTPS. Both custom domains are associated with the Pages project and show active SSL.

Static `public/_headers` applies `X-Robots-Tag: noindex, nofollow` to pages.dev. The production domain does not receive that header. Canonical URLs, robots and sitemap use the band domain. No Pages Functions are used by the band site.

## Preserved IONOS service records

| Type/name | Target/value | Proxy |
|---|---|---|
| CNAME autodiscover | adsredir.ionos.info | DNS only |
| CNAME _dmarc | dmarc.ionos.com | DNS only |
| CNAME _domainconnect | _domainconnect.ionos.com | DNS only |
| MX @, priority 10 | mx00.ionos.com | DNS only |
| MX @, priority 10 | mx01.ionos.com | DNS only |
| TXT @ | v=spf1 include:_spf-us.ionos.com ~all | DNS only |

Email delivery has not been tested. This is a record of the supplied DNS screenshot, not a complete backup or instruction to replace current DNS.

## Setup history and verification

Initial attempts built README-only commit `4df54ae` and failed because pnpm was unavailable. The Cloudflare project also reported disconnected Git access. After access was restored, Bud approved trigger commit `1a17f24`; the initial site deployed successfully. PR #1 had merged at `3656ddf`.

IONOS nameservers were changed from ns1052.ui-dns.com, ns1053.ui-dns.org, ns1061.ui-dns.de and ns1103.ui-dns.biz to the assigned Cloudflare pair. Pages domain setup replaced the old apex/www A and AAAA website records. A temporary 522 was observed during setup; subsequent site loading and active SSL were verified.

PR #2 deployed the real calendar. Live `/shows` contained all seven event cards at 16:45 UTC, with no old-calendar backlink. The www `/shows?source=test` request returned 301 to the matching apex URL. Plan & Adapt PR #23 subsequently deployed its redirect at 16:47 UTC. See [dashboard](dashboard.md).

## Future releases and rollback

Use a reviewed branch/PR, run `pnpm build`, merge only with release authorization, and verify the Cloudflare check plus actual production content. Keep the deployed commit in the dashboard. For a bad release, restore a known-good Pages deployment and reconcile Git through a corrective PR. Restoring the old pre-calendar `/shows` after Plan & Adapt redirects are live would create a loop: coordinate that rollback across both sites. Do not modify Plan & Adapt DNS as part of band rollback.

No database or new hosting service was added. IONOS domain renewal remains separate. Recheck provider pricing before adding services.

## Published implementation and verification

The latest page behavior is PR #19, `3a3b00b07f16effd03924a7c99e51a2920c0955b`: confirmed show lineups. Cloudflare reported success; live Chrome returned 200 and verified six full-band labels, one solo label and the Midway wandering-minstrel note. Earlier releases added Press/Friends, logos/favicon, photo attribution/permission, approved introductions and Music return links; see [dashboard](dashboard.md) for the release table and [decision log](decision-log.md) for history.

Live pages: [Home](https://sarahandthebuds.com/), [Shows](https://sarahandthebuds.com/shows/), [Songbook](https://sarahandthebuds.com/songbook/), [Press](https://sarahandthebuds.com/press/), [Friends](https://sarahandthebuds.com/friends/). All released page changes were verified in Chrome. Plain automated text requests sometimes return 403; browser requests succeeded. Documentation-only merges may create later deployments with identical site behavior.

All publication and copy/photo approvals for these releases are complete. Sarah’s video and optional venue/Friends details are remaining content inputs, not failed deployments. No DNS changes or email tests accompanied these releases.

## October 10 calendar release

Latest implementation: PR #29, `ede9346f5bddc723b55bf6c6c9fa643aeb176473`, includes the autumn changes from PR #28 (`ff50dddd93eca681716ecd128977437ef1f6dba6`). Cloudflare succeeded. Live `/shows/` returned HTTP 200; Chrome verified ten events, all four additions, removal of October 3 and no horizontal overflow at 390px. This supersedes prior latest-implementation statements above. No DNS changes.

## Pages CMS trial release — October 10

PR #31 (`ce9bc6967e5730b4f7b3098c9be7b07243e70d19`) adds calendar editor configuration, status handling and a Manage shows footer link. Six-page build and draft/cancellation checks passed; live browser verified ten real shows and editor link. Read-only GitHub calendar report workflow succeeded. Owner sign-in/app authorization and first CMS save are pending, so end-to-end CMS editing has not yet been verified. No new hosting service for the website or DNS changes.

## October 16, 2026 — songbook artist labels

PR #33 merged at `e97df7b84b39abe05a93918b1e623e160c85f2ed`. Production browser at https://sarahandthebuds.com/songbook/ verified 146 artist labels and no horizontal overflow. Six-page build passed before release. Request notifications and Venmo remain proposed only; no service, DNS or payment settings changed. See `song-requests-plan.md`.


## October 27 calendar detail update

Added the confirmed Toys for Tots charity note to the existing December 16, 2026 Georgetown Underground show. The live Shows page was checked before the change: it already displayed the correct event date, 6–8 PM time, venue, full-band lineup and venue links. October 17 and October 23 were correctly in Past. The change was published in PR #35, merged as `c565287ebd66bdc0fc63679365523f5fda66f4d6`. Cloudflare reported “Deployed successfully”; live Chrome verified the Toys for Tots note, the existing date/time/venue/band details, and correct Upcoming/Past placement on October 27. No build or data validation failure was reported.


## November 7, 2026 — Christmas markets published

PR #37 merged as `471680fd177c5faee7720031ab8ad2d00e467536` after Bud explicitly approved merging and publishing both listings. Cloudflare reported “Deployed successfully” and the calendar-report workflow passed. Live HTTP checks of https://sarahandthebuds.com/shows/ verified both Upcoming cards: November 14, noon–2 PM Eastern, Sarah & Leo at Shaker Village, with the official event link; December 4, 7–9 PM Eastern, Sarah & the Buds in Downtown Midway, KY. Twelve total records; the original ten event records and existing venue fields are preserved. Six-page build, three calendar tests, rendered metadata and whitespace checks passed. Browser visual QA was not performed. This supersedes the pending/blocked release status above.

## December 7, 2026 — Amen House correction published

PR #42, commit `5d10aed83cc1f2d82c9d15dbdd1ebe893ba0dc4d`, corrects the December 16 Georgetown Underground show to Christmas with Sarah & the Buds, collecting food for Amen House. This supersedes the October Toys for Tots description. Cloudflare and calendar workflow succeeded. Live Shows HTML verified Amen House, its donation link and removal of the old wording. Date/time and all 12 other events preserved. Six-page build and three calendar tests passed; browser visual QA was not performed.

## December 7 — holiday community events published

PR #44 (`c69dff46460284cb3a83d66e5d1972f8ccdfedc1`) adds the December 13 library sing-along and December 20 Wildside Songwriters Christmas. Live Shows HTML confirmed both listings. Six-page build, three calendar tests and preservation of all prior records passed. No browser visual QA performed. Fifteen calendar records.

## December 9 — Wildside reschedule published

PR #46 (`a786c537ea0fe9d278e25a0e635a9850611a5c93`) moves Christmas Balloon Glow to December 19, 2026, 4–7 PM Eastern. Cloudflare Pages and the calendar workflow succeeded. Live https://sarahandthebuds.com/shows/ HTML verified the new date and weather-reschedule notice, with no December 12 timestamp. All 14 other events preserved. Six-page build and three calendar tests passed. No visual browser QA; no layout changes.

## December 9 — Shows photography published

PR #48 (`121dfeecd121a5acc616846d4bb941e2a3ddc68b`) adds three upcoming full-band thumbnails using existing approved photos. Cloudflare succeeded and live Shows HTML verified three event images. Local desktop and 390px browser checks confirmed loaded photos, intact faces and no mobile overflow. Six-page build passed; calendar data unchanged.


## December 9 — Midway library artwork published

PR #50 (`06faeb77fbe79201159fc26cb56c719593cbc0bb`) adds Bud’s supplied Santa water-tower illustration to the December 13 library card. Cloudflare Pages completed successfully; live Shows HTML verified the image path. Desktop and 390px browser checks confirmed loaded artwork, full 3:1 proportions and no mobile overflow. Six-page build and 15-record calendar validation passed. Calendar data unchanged.


## December 9 — Songwriters Christmas artwork published

PR #52 (`59c17d34b67cd4d01aad5a0b8fd9240937a6bdf0`) adds the verified December 20 venue poster. Cloudflare succeeded; live Shows HTML and byte-identical PNG verified. Six-page build, 15-record validation and desktop/390px checks passed; complete square poster, no mobile overflow. Balloon Glow retains its band photo because the available official graphic still says December 12. Facebook events were inaccessible; official Wildside website used as the poster source. Calendar data unchanged.


## December 10 — uniform show images published

PR #54 (`141b2cc869e57ffc5e0dcf5af8cb4304cd0b79a3`) normalizes all five upcoming show images to responsive 480px square frames with contain. Cloudflare succeeded; live Shows HTML verified all five images and the new styling. Browser measurements matched at 480 × 480 desktop and 324 × 324 mobile with no horizontal overflow. Six-page build and calendar validation passed. Calendar data unchanged.
