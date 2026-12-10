# Sarah & the Buds — current status

Updated December 9, 2026. Owner: Bud. Implementation: Codex. Wildside Christmas Balloon Glow rescheduled to December 19; published and live-verified through PR #46.

## Friends additions — published and verified, September 17, 2026

Owner: Codex. Branch: `codex/friends-additions`. Base: `57f45419d0260f05604dda02533c1f9a2950c16a`. Bud requested JJ Marrs and Georgetown Underground. Added Georgetown Underground under Venues using the established Georgetown location; JJ Marrs is listed under Musicians (category corrected at Bud’s request) without an invented biography, using the Facebook profile supplied by Bud (`https://www.facebook.com/jeremiah.marrs.7`). Spelling corrected to Marrs to match that profile URL. Bud supplied Georgetown Underground’s website (`https://www.georgetownunderground.com/`); Friends and the shared Shows venue record now use it. Cards now omit absent links/descriptions rather than render empty links. Source and copy deck match. Six-page build passed; Chrome at 320px verified both new entries, no empty links and no horizontal overflow. Published through PR #21 at `d78fda84cda23c1dbee9468638c4a26891a57eee`. Cloudflare succeeded; live Chrome verified both Friends links, both Georgetown Shows links, HTTP 200 and no mobile overflow.

## JJ category correction

Bud requested moving JJ Marrs to Musicians. Published via PR #23 at `0c7c65de79634480a9b60cd769995de14a7dfbd4`; build and rendered-section check passed. Cloudflare succeeded and live Chrome verified JJ under Musicians.

## Friends alphabetical order

Owner: Codex. Bud requested A–Z ordering within Musicians, Venues and Community friends, using displayed names. Data and copy deck reordered; preserve this ordering for future additions. Build and generated-page order checks passed. Published through PR #25 at `d8abae3476d4bb4aab78fa36939774c962c1a4a6`. Cloudflare succeeded; live Chrome verified A–Z order in all three groups.

## Published site

- Header on every page: About, Music, Shows, Press, Friends, Booking. Footer includes resource links.
- Homepage: owner-approved inward-facing microphone S&B logo; band-only AI-edited hero; matching 4:5 band/duo portraits; 12 gallery photos without captions.
- Songbook: 44 homepage artist rows in one disclosure; 146 cover/holiday selections with artist names on `/songbook/`; originals by request only. No specialty songs or named originals.
- Shows: one calendar source in `src/data/events.json`; fifteen dates with venue locations, available website/directions links and confirmed act labels: seven full-band shows, Midway Fall Festival solo with Bud as a wandering minstrel, the October 17 collaboration, The Lost Dogs on November 17 and Georgetown Underground’s December 16 Amen House food drive. October 3 removed because it did not take place. Eastern time and automatic Upcoming/Past movement. Back to Music links at top and bottom target `/#songbook`.
- Press: approved band/duo introductions, copy buttons, four downloadable JPEGs, 16 logo/color variants in SVG/PNG/PDF, favicon assets and ZIPs. All four photos credited to Andrew Von Neida; Bud confirmed promotional-use permission.
- Friends: seven musicians, five venues, three community friends; each group is alphabetized by displayed name. Zoe Zamora’s Facebook URL supplied by Bud. Personal stories/photos are optional future additions.

## Completed releases

| Change | PR | Published implementation commit |
|---|---|---|
| Calendar | #2 | `c5577d2` |
| Autumn gigs and October 3 removal | #28 | `ff50dddd93eca681716ecd128977437ef1f6dba6` |
| Easter Egg Hunt | #29 | `ede9346f5bddc723b55bf6c6c9fa643aeb176473` |
| Style guide | #4 | `4276d44` |
| Photos and songbook | #5 | `b99f8f1` |
| Press, Friends, logo set, event details | #8 | `c0d795e` |
| Andrew Von Neida credits and permission | #10 | `85a2d1e` |
| Approved introductions | #12 | `185513b` |
| Back to Music links | #14 | `793a274` |
| Press/Friends header links | #16 | `328ace847ddbf96b19c3efc198f9c21bef213ff1` |
| Friends additions and Georgetown website | #21 | `d78fda8` |
| JJ Marrs moved to Musicians | #23 | `0c7c65d` |
| Friends A–Z within each group | #25 | `d8abae3` |
| Confirmed full-band and Midway solo lineups | #19 | `3a3b00b07f16effd03924a7c99e51a2920c0955b` |

Repository: [GitHub](https://github.com/budr-githhub/sarahandthebuds). Subsequent documentation-only commits do not change page behavior. Plan & Adapt separation is complete in its PR #23 (`b606ba5`); legacy calendars redirect to band Shows. No second calendar or sync workflow exists.

## Still needed

- **Sarah:** select featured performance video(s). This is the only Press “Coming soon” item.
- **Bud (optional):** precise festival stage/porch if useful. All current event acts are confirmed.
- Optional: Friends descriptions/photos/logos, preferred Willcutt display name, technical rider. See [owner checklist](press-friends-brand.md).

Photo permission and introductions are complete, not pending.

## Verification and maintenance

Six-page production build passed. Responsive checks at 390/1280px covered header, pages and downloads; photo layout also checked at 768px. Clipboard, ZIP integrity, preserved event fields and calendar rollover passed. Cloudflare checks and live Chrome verified released changes, including six full-band labels, one solo label and the Midway wandering-minstrel note. Plain automated text requests sometimes return 403; Chrome requests succeeded. Email delivery was not tested. No DNS changes are needed.

Keep docs aligned after every push. Current records: [copy deck](copy-deck.md), [press/brand inventory](press-friends-brand.md), [approved introductions](approved-introductions.md), [photos](photo-inventory.md), [songbook](songbook-source.md), [style](style-guide.md), [hosting](domain-and-hosting.md). Historical decisions remain in [decision log](decision-log.md).

## October calendar update

Owner: Codex. Branch: `fix/autumn-gigs`. Base: `067a7a9`. Add October 17 collaboration (2–5 PM), November 17 Lost Dogs John Prine tribute/Wolf Run benefit (6–8 PM), December 12 full-band Christmas Balloon Glow (4–7 PM), all at Wildside Winery. Remove October 3 entirely. Preserve other events, venue links and Eastern-time rollover. Published in PR #28 (`ff50ddd`) and PR #29 (`ede9346`). Six-page build passed; Cloudflare succeeded. Live Chrome verified all ten cards, four additions, October 3 removal and no horizontal overflow at 390px.

Easter Egg Hunt: Sunday, March 21, 2027, 2–5 PM Eastern at Wildside Winery, 5500 Troy Pike, Versailles, KY 40383. Sarah & the Buds — full band. Added from Bud’s October 10 follow-up; year inferred from the next March 21 falling on Sunday.

## Pages CMS trial — published, awaiting owner setup

Owner: Codex. Branch `feat/pages-cms-trial`, base `e194b60`. Scope: Shows and six existing Venues, footer Manage shows link, draft/cancelled support, validation and read-only calendar reports. Existing ten public shows retained. Six-page build, three validator tests, rendered draft/cancellation checks and configuration field coverage passed. CMS authentication/authorization and first saved edit remain untested pending Bud’s setup. Instructions: [editing shows](editing-shows.md). Current calendar content is linked from [calendar source and reports](calendar-inventory.md); previous dated release counts are historical.

Automatic main-branch documentation commits were not enabled: approval review rejected persistent workflow write access. The workflow only validates and uploads a report; it has no repository write permission.

PR #31 (`ce9bc6967e5730b4f7b3098c9be7b07243e70d19`) deployed October 10. Live browser verified all ten real show cards and the Manage shows footer link. Read-only report workflow run `38090448305` succeeded. Pages CMS sign-in is open; terms acceptance, GitHub app authorization and first save remain with Bud.

## Songbook artists and request proposal — October 16

Owner: Codex. Branch: `feat/songbook-artists`. Artist names added to all 146 cover/holiday selections; homepage remains compact. Private master used for metadata only. Source, copy deck and songbook documentation updated together. Six-page build passed; browser verified all 146 artist labels, three back-to-top links and no horizontal overflow at 319px. All existing titles and homepage samples are unchanged. Published through PR #33 at `e97df7b84b39abe05a93918b1e623e160c85f2ed`; live browser verified all 146 artist labels and no horizontal overflow on October 16, 2026. [Request and Venmo plan](song-requests-plan.md) is proposed only; no new payment or notification service is enabled. Bud needs to confirm the Venmo profile, notification inbox and optional-tip policy before integration.


## October 27 calendar check

The live Shows page was reviewed on October 27. October 17 and October 23 correctly appear under Past; October 23 is the most recent completed show. Upcoming dates are November 17, December 12, December 16 and March 21, 2027. Bud’s recent project context identifies the December 16 Georgetown Underground show as a Toys for Tots charity event. Added that confirmed event note to the calendar source; the date, time, venue and band lineup were already present. No other upcoming dates were confirmed in the available project notes. Published in PR #35 (`c565287`); Cloudflare reported success and live Chrome verified the Toys for Tots note on October 27.


## November 7 — Midway European Christmas Market

Owner: dot. Branch: `feat/midway-christmas-market`. Base: `ee6c7146e83fb644db2a691c08635aa3bd5ad98a`. Bud confirmed Friday, December 4, 2026, 7–9 PM Eastern in downtown Midway and approved pushing the reviewed listing. Add Sarah & the Buds using the named-performer field without asserting individual personnel or a full-band lineup. New downtown venue has no invented street address or website. Existing ten shows are unchanged. This release remains pending deployment verification.

Validation: six-page production build, three calendar tests, eleven rendered cards, December 4 EST timestamps, Upcoming placement, preserved existing event records and whitespace checks passed. Deployment verification remains pending.


## November 7 — Shaker Village Christmas Market

Bud requested the November 14 Christmas Market listing as well. Official market page confirms the event; Kristen’s email confirms Sarah & Leo, noon–2 PM Eastern. Add the named performers without using the Sarah & Bud duo label. Preserve the established Shaker Village address and venue links; add the official event link. PR #37 now includes both market listings. Midway has been pushed; merge to main was stopped by approval review pending explicit production-publication approval. Neither addition is verified live.

Combined verification: six-page production build, three calendar tests, twelve rendered cards, both market cards in Upcoming with correct Eastern timestamps, event link and named performers, preserved original ten event records and whitespace checks passed. Browser visual QA and production deployment remain unverified.


## November 7, 2026 — Christmas markets published

PR #37 merged as `471680fd177c5faee7720031ab8ad2d00e467536` after Bud explicitly approved merging and publishing both listings. Cloudflare reported “Deployed successfully” and the calendar-report workflow passed. Live HTTP checks of https://sarahandthebuds.com/shows/ verified both Upcoming cards: November 14, noon–2 PM Eastern, Sarah & Leo at Shaker Village, with the official event link; December 4, 7–9 PM Eastern, Sarah & the Buds in Downtown Midway, KY. Twelve total records; the original ten event records and existing venue fields are preserved. Six-page build, three calendar tests, rendered metadata and whitespace checks passed. Browser visual QA was not performed. This supersedes the pending/blocked release status above.


## November 13 — Goldenrod Guitars

Added Goldenrod Guitars to Community friends using the website supplied by Bud. Alphabetical placement is preserved; no description was added.

## December 7 — Georgetown Underground food-drive correction

Owner: Codex. Base: `2944caf`. Branch: `fix/georgetown-amen-house`. Bud supplied updated flyers and messages confirming December 16, 6–8 PM, Christmas with Sarah & the Buds at Georgetown Underground, collecting food for Amen House. Replaced Toys for Tots wording, included requested items and verified the official donation page. Existing date/time, full-band act and venue retained; all other events unchanged. Optional `donationUrl` is editable in Pages CMS, validated, included in calendar reports, and displayed in Upcoming and Past. No Amen House logo used and no proceeds/tip donation commitment inferred. Six-page build, three calendar tests, rendered donation-link/content checks and preservation of the other 12 events passed. Published in PR #42 at `5d10aed83cc1f2d82c9d15dbdd1ebe893ba0dc4d`. Cloudflare and calendar workflow succeeded; live Shows HTML verified the Amen House copy, donation link and absence of Toys for Tots wording on December 7. Browser visual QA was not performed. Earlier October Toys for Tots notes are historical and superseded by this correction.

## December 7 — library sing-along and Songwriters Christmas

Owner: Codex. Base: `4d9aa06`. Branch: `feat/december-community-shows`. Bud approved publishing both events: December 13 library sing-along, approximately 2–2:30 PM (open house 1–4 PM), and December 20 Wildside Songwriters Christmas, 2–5 PM, with flyer lineup. Both free with no registration. Public library calendar link and verified branch address included; Wildside retains its venue link pending an official event page. Private emails/screenshots are evidence only, not published assets; omit payment and internal planning discussion. Add Midway Library to CMS venue selection and editor. All 13 prior events retained. Six-page build, three calendar tests, generated-content and original-event preservation checks passed. Published through PR #44 at `c69dff46460284cb3a83d66e5d1972f8ccdfedc1`; live HTML confirms both event listings. One-time Wildside listing check scheduled in this chat for December 8 at 3 PM Eastern. Meta Muse is a separate Meta agent. Official connector research and a public-facts handoff brief are in [Meta Muse social handoff](meta-muse-social-handoff.md); no direct integration or social publication performed.

## December 9 — Wildside weather reschedule

Owner: Codex. Branch: `fix/wildside-december-19`. Bud confirmed the Christmas Balloon Glow moves from Saturday December 12 to Saturday December 19 due to high winds. Preserve 4–7 PM Eastern, Wildside Winery and Sarah & the Buds full band. Add a public rescheduling note and retain all other events. Published via PR #46 at `a786c537ea0fe9d278e25a0e635a9850611a5c93`. Six-page build, three calendar tests, generated notice/date checks and preservation of all 14 other events passed. Cloudflare and calendar workflow succeeded. Live Shows HTML confirms December 19 and the high-winds notice, with no December 12 timestamp. Browser visual QA was not performed. Earlier December 12 references in dated release history are superseded.


## December 9 — Shows photography

Owner: Codex. Branch: `feat/show-photography`; base `a4e5a54`. Add existing approved natural photography to upcoming full-band cards, with Georgetown-specific portrait and winery performance photo. Keep solo/collaboration and past listings text-only. No calendar data changes. Six-page build passed; browser verified desktop and 390px layouts, all three photos loaded, no mobile horizontal overflow and intact faces. Published through PR #48 at `121dfeecd121a5acc616846d4bb941e2a3ddc68b`. Cloudflare succeeded; live Shows HTML verified all three event images on December 9.


## December 9 — Midway library artwork

Owner: Codex. Branch: `feat/midway-holiday-art`; base `9943e16`. Bud authorized publication of the supplied Santa water-tower illustration on the December 13 library card. Full-width 3:1 artwork preserves Santa, tower and reindeer. Calendar data unchanged. Six-page build and calendar validation (15 records) passed. Browser checked desktop and 390px mobile; artwork loads at 2172 × 724, renders at 324 × 108 on mobile, uses contain with no horizontal overflow. Published through PR #50 at `06faeb77fbe79201159fc26cb56c719593cbc0bb`. Cloudflare succeeded; live Shows HTML verified the event artwork on December 9, 2026.


## December 9 — Wildside event artwork

Songwriters Christmas on December 20 uses the original 1080 × 1080 poster from [Wildside’s official event page](https://www.wildsidewinery.com/event-details/songwriters-christmas-at-wildside-winery), stored at `public/images/events/wildside-songwriters-christmas.png`. Display the entire square, centered up to 420px wide, with no cropping or caption. Its printed Sunday, December 20, 2–5 PM agrees with the booking. The poster spells Mella B; retain Bud’s approved Mela B spelling in event text. The poster is venue artwork, not an Andrew Von Neida photograph.

Balloon Glow check: the official [events page](https://www.wildsidewinery.com/wildside-events-1) and its graphic still show December 12. Do not use that outdated poster for the confirmed December 19 show; retain its band photo and rescheduling notice. The supplied Facebook events URL returned “This content isn’t available right now”, so no Facebook-specific version was verified. No calendar data changed.

Owner: Codex. Branch: `feat/songwriters-christmas-art`; base `56a0868`. Six-page build and 15-record validation passed. Desktop/390px browser checks: poster loaded at 1080 × 1080, displayed at 420 × 420 / 324 × 324, contain, no mobile overflow. Published via PR #52 at `59c17d34b67cd4d01aad5a0b8fd9240937a6bdf0`. Cloudflare succeeded; live Shows HTML and byte-identical poster asset verified December 9, 2026.


## December 10 — consistent show-image sizing

All upcoming show images now share a centered square frame up to 480 × 480px, shrinking to the available card width on phones. Use `object-fit: contain` to preserve full photos, poster text and the Midway illustration’s original wide proportions inside the matching frames. This supersedes the earlier mixed side thumbnails, full-width library banner and 420px poster sizing. No captions or event data changes.

Owner: Codex. Branch `style/uniform-show-images`, base `3e0ca9a`. Six-page build and 15-record calendar validation passed. Browser verified all five frames at 480 × 480 on desktop and 324 × 324 at 390px, contain and no mobile overflow. Published via PR #54 at `141b2cc869e57ffc5e0dcf5af8cb4304cd0b79a3`. Cloudflare succeeded; live HTML verified five images and the 480px contain styling on December 10.
