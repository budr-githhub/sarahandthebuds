> Historical record: dated pending/draft statements describe the state at that time. Use [dashboard](dashboard.md) for current status; introductions and photo permissions are approved and published.

# Decision Log

Append dated entries using Date, Decision, Reason, Alternatives considered, and Impact. Preserve previous decisions as history; explicitly mark superseded choices when needed.

## Independent band site

**Date:** 2026-09-12

**Decision:** Use a separate `sarahandthebuds` GitHub repository and Cloudflare Pages project, with the domain registered at IONOS. Retain Astro and pnpm; site source is at repository root. Keep band and acoustic-duo detail here; Plan & Adapt will retain a brief band feature, radio show, and solo work.

**Reason:** Give the band its own destination while keeping updates understandable and independent from Bud's other work.

**Alternatives considered:** Keeping all details on Plan & Adapt; maintaining two sites in one repository; another hosting provider. Bud selected Cloudflare and a separate repository.

**Impact:** Initial implementation is in PR #1. Static hosting requires no database or Pages Functions. Source, photos and contact links were adapted from Plan & Adapt. Production deployment and domain verification remain pending.

## Interim show calendar (superseded)

**Date:** 2026-09-12

**Decision:** Link the band site's Shows page to the existing Plan & Adapt calendar until performer assignments are confirmed.

**Reason:** Existing entries do not distinguish solo, duo and full-band shows, despite the page describing all three.

**Alternatives considered:** Copying every event and assuming it is a band show, or redirecting the entire mixed calendar. Both could misclassify shows or create a redirect loop.

**Impact:** Confirm assignments before moving events. Preserve the original calendar during preparation; coordinate subsequent changes in both repositories.

## Shared documentation and agent coordination

**Date:** 2026-09-12

**Decision:** Follow Plan & Adapt's conventions: canonical AGENTS.md, a short CLAUDE.md importing it, a dashboard for status, dated decisions, an AI playbook and handoff template, a copy deck, and domain/hosting notes.

**Reason:** Bud requested clear, maintained documentation so Codex and Claude can collaborate without relying on chat history.

**Alternatives considered:** Copying every Plan & Adapt planning document, or keeping instructions only in README. The former brings unrelated content and stale assumptions; the latter obscures ownership and deployment status.

**Impact:** Documentation uses actual root-level paths and distinguishes tested local code from unverified hosting. This documentation-only follow-up stays in initial PR #1. No new dependencies, deployment, DNS, or Plan & Adapt changes are included.

## Calendar implementation and release order

**Date:** 2026-09-12

**Decision:** Keep one combined calendar in the band repository, with all seven existing events preserved. Unknown performers are omitted from structured data as well as visible copy; do not assume every date is the full band. No synchronization service or second event dataset.

**Reason:** Bud selected the band as the source of truth. This supersedes the interim calendar backlink and the earlier performer-tagging prerequisite for moving the combined list.

**Impact:** Publish and verify band `/shows` first, then release the Plan & Adapt Music cleanup and permanent redirect. Implementation is prepared on separate branches; no release is implied by this record. Plan & Adapt retains radio and solo work. A simple solo introduction/contact link is used until listening links are supplied.

## Separation and calendar release completed

**Date:** 2026-09-12

**Decision and outcome:** Bud approved both releases. Band PR #2 deployed at `c5577d2`; Plan & Adapt PR #23 deployed afterward at `b606ba5`. Live contents and redirects verified. Earlier pending-domain, unimplemented-cleanup and performer-tagging prerequisites are historical and superseded. See the dashboard for the completed sequence and maintenance ownership. No new dependency, sync service or DNS change was needed for the calendar release.

## Apply supplied S&B visual identity

Bud supplied Sarah-and-the-Buds-Style-Guide.docx version 1.0 (September 2026) and requested it be retained as project memory and applied to the site. It replaces the inherited green/cream serif design with Stage Black/Warm White and Avenir Next/Montserrat. Preserve the original logo as artwork, keep existing events and natural photos, and use uppercase AM/PM. Source document and text transcription are archived in docs; release remains subject to review.

## Add approved natural photography

**Date:** 2026-09-12

**Decision:** Add seven prepared photos while keeping existing images. Use photo 10 instead of photo 11. Two introduction portraits distinguish the full band and acoustic duo; five gallery additions show performances, community and a past venue appearance.

**Reason:** Bud approved these selections and requested additions to the existing site.

**Alternatives considered:** Replacing existing photos or displaying all 15; neither matches the selected scope.

**Impact:** WebP assets and descriptive captions added; no dependency, calendar or DNS change. Release pending review.

## Hero and caption revision — 2026-09-12

Bud requested pictures without visible captions and a band-only version of photo 4 at the top. Move the former hero into the gallery; preserve the original barn portrait in the introduction. A dark-background AI-edited hero is prepared for likeness review. Accessible alt text remains. This supersedes the earlier visible-caption plan; release remains pending.

## Symmetric portraits and continuous gallery — 2026-09-12

Bud requested matching band/duo image dimensions and removal of empty gallery spaces. Photo 10 now pairs with the duo in matching 4:5 frames, retaining all four band members. The original barn portrait moves into the gallery. All 12 gallery photos flow in responsive columns (three desktop, two tablet, one phone) at natural aspect ratios, eliminating separate grids and tall-row gaps. No captions; hero unchanged. Supersedes earlier placement notes.

## Expanded collapsible songbook — 2026-09-12

Bud requested more songs from artists with multiple entries. Expanded to 70 songs / 44 artists using the August master song list. Whole-songbook and multi-song artist disclosures use native details/summary without JavaScript. See [source inventory](songbook-source.md). Prepared in PR #5; not released.

## Full songbook reference and compact rows — 2026-09-12

Bud requested no artist disclosures, compact multi-song rows inside the overall collapsible songbook, a full reference page and section back-to-top links. `/songbook` now lists 184 deduplicated entries from the August master TOC: 137 covers, 41 originals, five holiday entries and one specialty song. Covers are title-only because the source does not consistently identify artists. The future-suggestions section is excluded. `src/data/songbook.json` holds metadata only. Homepage links to the full reference; both pages have section return links. This supersedes nested artist disclosures. Release pending in PR #5.

## Artist examples and owner additions — 2026-09-12

Bud requested exactly one homepage row per artist: roughly two examples, with a third for short titles and natural wrapping. Added owner-supplied With or Without You, One and Acrobat (U2); Into the Mystic (Van Morrison); Falling Slowly and Song of Good Hope (Glen Hansard & Markéta Irglová). Newly requested examples are prioritized. The full reference now contains 189 unique entries (Into the Mystic was already present); these additions are authorized by Bud beyond the August document. A second full-list link follows the collapsible section. Supersedes earlier row/count notes; release pending in PR #5.

## Original songs by request — 2026-09-12

Bud requested removal of the specialty section and no named originals yet. Both public pages now say “Original songs available by request” with a contact link. Removed original/specialty arrays from public songbook metadata and removed Merry Mary from the holiday listing and homepage copy. The source document remains unchanged. The reference displays 146 covers/seasonal entries (142 covers, four holiday selections), plus the request-only originals section. This supersedes earlier public counts and original-title lists. PR #5 remains pending release.

## Inline spacing correction — 2026-09-12

Reviewed rendered paragraph/heading text on the homepage, songbook and shows pages. Astro removed source newline whitespace on both sides of the homepage inline full-song-list link. Explicit spaces now separate the surrounding sentences and link. Other reviewed prose boundaries render correctly. No wording changes.

## Current release — September 12, 2026

Bud approved publication. [PR #5](https://github.com/budr-githhub/sarahandthebuds/pull/5) merged as `b99f8f14fa54306b6f864a4cdce9365f35decd2f`; Cloudflare reported a successful production deployment. Fresh production responses verified the band-only hero and its image asset, full songbook with 146 cover/holiday entries, request-only originals, and corrected inline spacing. Earlier pending-release notes below are historical and superseded. Initial cached songbook requests returned 404 immediately after deployment; fresh requests succeeded.

Live pages: [Homepage](https://sarahandthebuds.com/) and [Songbook](https://sarahandthebuds.com/songbook).


## Press, Friends, logo set and events — September 13, 2026

**Decision:** Bud approved implementation of the reviewed framework, with placeholders for missing owner information. Musicians precede venues and community friends. Zoe’s preferred Facebook page was supplied during implementation. Prepare inward-facing side microphones around S&B on a portrait canvas, with no name underneath, plus full logo family.

**Reason:** Give venues practical promotional materials and improve visitor show information without inventing performer assignments or relationships.

**Alternatives considered:** Retyping the logo or claiming a vector original; rejected. Automatically assigning acts; rejected.

**Impact:** New Press/Friends routes, static downloads, vector traces and icons, venue directory and optional act enum. Existing dates, times, photography and songbook retained. Release pending owner review; see [checklist](press-friends-brand.md).


## Publication approval — September 13, 2026

Bud requested publication of the prepared work, replacing preview-material notes with a public “Coming soon” list. Bud will ask Sarah to help complete descriptions, credits/usage and featured videos. Internal review language is removed from pages and ZIP read-me. Event assignments remain unknown.


## Press and Friends release — September 13, 2026

Bud authorized publication with Coming soon notices. PR #8 merged as `c0d795eaad3179b22715b964b803e445bcb7b6c3`; Cloudflare Pages production check succeeded. Chrome returned HTTP 200 for `/`, `/press/`, `/friends/` and `/shows/`; Press/Friends contain Coming soon text and no internal preview notes. Shows retain unknown act labels. Plain automated text requests returned 403, while Chrome succeeded. Remaining materials for Bud and Sarah are tracked in [the checklist](press-friends-brand.md). No DNS changes.


## Press credits confirmed — September 13, 2026

Bud confirmed Andrew Von Neida as photographer for all four press JPEGs and confirmed promotional-use permission. Press photo metadata, visible credits and both ZIP read-mes now reflect this. Credit/permission is removed from Coming soon. Sarah owns featured-video selection. Revised promotional introductions are drafts for review, not substituted into the published copy yet.


September 13 photo-credit release: PR #10 merged as `85a2d1e7028a67097d19a885eb1e9e7ad414820a`; Cloudflare succeeded. Live `/press/` returned 200 in Chrome with four Andrew Von Neida credits and promotional-use guidance, without the old credit placeholder. Introduction drafts remain for review; Sarah will select video.


## Introductions approved — September 13, 2026

Bud approved the full-band and acoustic-duo drafts. The exact approved text is in [approved introductions](approved-introductions.md) and `src/data/press.json`; press downloads are regenerated. Expanded descriptions are removed from Coming soon. Sarah’s featured-video selection remains pending.


September 13: approved introductions published through PR #12, merge `185513b639d9c4c7b594c04f58c71f1e6ad56d71`. Cloudflare succeeded; live Chrome verification returned 200 and found both approved introductions with the expanded-description Coming soon item removed. Press downloads were regenerated. Sarah’s video selection remains pending.


September 13: Bud requested a Music return link on Upcoming Shows. Added “← Back to Music” above the heading and at the bottom, pointing to `/#songbook`, the same destination as the site’s existing Music navigation.


Shows navigation published September 13 via PR #14 (`793a274`). Live Chrome verified two Back to Music links and successful navigation to `/#songbook`.


September 13: Bud requested Press and Friends in the shared top navigation. Header order: About, Music, Shows, Press, Friends, Booking. Existing footer links remain.


Header links released September 13 through PR #16 (`328ace8`); Cloudflare succeeded and the live six-link navigation was verified in Chrome.


## Documentation reconciliation — September 13, 2026

Audited all repository Markdown against current source and completed releases through PR #16. Consolidated dashboard, handoff, copy deck, hosting and photo inventory; removed stale pending-copy/credit/logo notes. Renamed the approved-introduction document and updated references. Preserved historical decisions. Remaining inputs are Sarah’s video, Bud’s event acts/details and optional Friends material. No site behavior changes.


## Current show acts confirmed — September 14, 2026

Bud confirmed that all seven listed shows are Sarah & the Buds full band except Midway Fall Festival (September 20), which is Bud Ratliff solo as a wandering minstrel. Updated act values and the festival note; dates/times/venues remain unchanged. Notes also render on Past cards so the description remains after rollover. This supersedes earlier unknown-lineup statements for these seven dates only.


September 14: published confirmed lineups through PR #19 (`3a3b00b07f16effd03924a7c99e51a2920c0955b`). Six-page build and preserved event-field checks passed. Cloudflare succeeded; live Chrome returned 200 with six full-band labels, one solo label and the Midway wandering-minstrel note. Release documentation reconciled after publication.


## Friends additions — September 17, 2026

**Decision:** Bud requested JJ Marss and Georgetown Underground on Friends. Add their names without inventing links, endorsements or biographies; use the existing Georgetown venue location.

**Reason:** Extend the owner-selected community list.

**Alternatives considered:** Guessing social URLs or JJ’s biography; rejected.

**Impact:** Friends data, conditional optional fields and matching copy updated locally. JJ’s supplied spelling and placement in Community friends await confirmation; preferred links remain pending. Not published.


**Follow-up:** Bud supplied JJ’s Facebook profile: https://www.facebook.com/jeremiah.marrs.7. Linked the Friends entry and corrected the display spelling to JJ Marrs to match the supplied URL. No biography inferred. Georgetown Underground’s preferred link remains pending; changes remain local and unpublished.


**Follow-up:** Bud supplied https://www.georgetownunderground.com/. Added to Friends and the shared Georgetown Underground venue record so its Shows entries link to the same website. This resolves the earlier pending-link notes. Event dates, times, acts and address are unchanged. Build and rendered-link checks passed; changes remain local and unpublished.


**Release completed:** PR #21 merged at `d78fda84cda23c1dbee9468638c4a26891a57eee`. Cloudflare deployment succeeded. Live Chrome verified JJ Marrs and Georgetown Underground links on Friends, both Georgetown venue links on Shows, HTTP 200 and no horizontal overflow at 390px. This supersedes local/unpublished status above.


## JJ Marrs category correction — September 17, 2026

Bud confirmed JJ belongs under Musicians. Moved the existing entry from Community friends, preserving his supplied Facebook link and leaving biography blank. Updated copy and category counts. Build and rendered-section check passed.

Published through PR #23 (`0c7c65d`); Cloudflare succeeded and live Chrome verified JJ Marrs under Musicians.


## Friends alphabetical order — September 17, 2026

At Bud’s request, alphabetize entries by displayed name within Musicians, Venues and Community friends. Keep section order, names, descriptions and links unchanged. Maintain A–Z order when adding future entries. Source data and matching copy updated together.

PR #25 published at `d8abae3`; Cloudflare succeeded and live Chrome verified alphabetical ordering in all three groups.


## Documentation reconciliation — September 18, 2026

Updated completed-release table through PR #25, current Friends counts and A–Z maintenance rule, and owner-supplied JJ/Georgetown link references. Removed an unverified statement about whether a separate Claude project exists. No website behavior changed.

## October calendar changes — October 10, 2026

Decision: add the supplied October 17 and December 12 Wildside gigs and The Lost Dogs on Tuesday November 17, 6–8 PM (Bud confirmed correction from November 14). Remove October 3 because the band did not play it. Use named performer labels for collaborations, preserving band/duo/solo meanings. Reason: owner-supplied posters and explicit date confirmation. Alternative rejected: retaining an unplayed show in Past or labeling guest acts as Sarah & the Buds. Impact: nine records; existing venue links and other dates retained.

October 10 follow-up: add Easter Egg Hunt at Wildside, Sunday March 21, 2027, 2–5 PM Eastern, Sarah & the Buds full band. Next March 21 is Sunday in 2027; “we” follows the established full-band Wildside context. Calendar now has ten records.

October 10 release verification: PR #28 (`ff50ddd`) published autumn changes; PR #29 (`ede9346`) added Easter. Six-page builds passed; ten cards and DST offsets checked. Cloudflare succeeded and live Chrome verified four additions, removed October 3, HTTP 200 and no mobile overflow. GitHub release records reconciled after publication.

## Pages CMS trial — October 10, 2026

Bud selected the recommended GitHub-backed CMS. Keep existing JSON sources and Cloudflare hosting; expose Shows and six existing Venues through `.pages.yml`. Add explicit published status to existing shows and “other” act to the two named collaborations without changing public content. New entries default to draft. Cancelled entries retain their notice. Validate calendar before builds; automatically generate a downloadable report after main data changes. Hosted account authorization and first real save are owner setup steps, not completed by code deployment. Avoid a database migration or custom authentication service for this trial.

Approval review rejected a proposed contents-write documentation workflow. Replaced it with read-only validation/report uploads; no automated commit or push permission is granted. Checked-in calendar documentation links directly to current source and reports to avoid stale copies.

PR #31 (`ce9bc69`) published the CMS trial configuration and website support; live ten-card calendar and Manage shows link verified. Read-only report workflow succeeded. Hosted CMS authorization and a first trial save remain pending with Bud.

## October 16, 2026 — songbook artists and request proposal

**Decision:** Display title and artist/recording labels for the full public songbook; keep existing homepage grouping and by-request-only originals. Propose email notifications plus optional Venmo tips, without activating external services.

**Reason:** Fans can identify songs and cover versions more easily. Optional tips permit a simple request flow without implying guaranteed performance or verified payment.

**Alternatives:** Title-only list; SMS-first notifications; mandatory merchant checkout. The latter two add setup and need owner decisions.

**Impact:** Song records now contain title and artist. No private song text published. Request integration remains proposed in `docs/song-requests-plan.md`.


## October 27, 2026 — December 16 charity detail

**Decision:** Add “Toys for Tots charity event” to the existing December 16 Georgetown Underground show.

**Reason:** Bud’s recent project context identified the date as a charity event for Toys for Tots; the date, venue and 6–8 PM time were already in the calendar.

**Alternatives considered:** Leave the listing without the charity detail; rejected because the confirmed purpose helps visitors understand the event.

**Impact:** Added a concise note to the December 16 event record. No date, time, venue or performer changes. Other upcoming dates were checked against available notes; no additional confirmed bookings were found.


**Release completed:** PR #35 merged as `c565287ebd66bdc0fc63679365523f5fda66f4d6`. Cloudflare reported a successful deployment; live Shows verified the Toys for Tots detail on October 27. Existing date, time, venue, lineup and automatic Past handling remain correct.


## November 7, 2026 — Midway European Christmas Market

**Decision:** Add the owner-confirmed December 4, 2026 market performance, 7–9 PM Eastern, Sarah & the Buds, Downtown Midway, KY.

**Reason:** Bud confirmed the booking and approved pushing the reviewed Shows listing.

**Alternatives considered:** Guessing a full-band lineup, street address, admission or event link; rejected because those details were not supplied.

**Impact:** Add one event and one reusable venue; preserve the existing ten shows and automatic Upcoming/Past handling. Use the named-performer label rather than asserting individual personnel.


## November 7, 2026 — Shaker Village Christmas Market

**Decision:** Add November 14, 2026, noon–2 PM Eastern, Sarah & Leo at Shaker Village’s Christmas Market.

**Reason:** Bud requested the website addition; Kristen’s email confirms the named performers and performance time. Official event source: https://shakervillageky.org/events/christmas-market-2026/.

**Alternatives considered:** Labeling the act Sarah & Bud or the full band; rejected because Sarah & Leo are the confirmed performers.

**Impact:** One additional event using the existing Shaker Village venue. Both November 14 and December 4 market additions await production merge approval in PR #37.


## November 7, 2026 — Christmas markets published

PR #37 merged as `471680fd177c5faee7720031ab8ad2d00e467536` after Bud explicitly approved merging and publishing both listings. Cloudflare reported “Deployed successfully” and the calendar-report workflow passed. Live HTTP checks of https://sarahandthebuds.com/shows/ verified both Upcoming cards: November 14, noon–2 PM Eastern, Sarah & Leo at Shaker Village, with the official event link; December 4, 7–9 PM Eastern, Sarah & the Buds in Downtown Midway, KY. Twelve total records; the original ten event records and existing venue fields are preserved. Six-page build, three calendar tests, rendered metadata and whitespace checks passed. Browser visual QA was not performed. This supersedes the pending/blocked release status above.

## December 7, 2026 — Georgetown Underground supports Amen House

**Decision:** Replace the December 16 Toys for Tots note with the owner-supplied Christmas show and Amen House food-drive details, most-wanted foods and official donation link.

**Reason:** Bud’s updated flyers and messages supersede the October description. December 16, 6–8 PM Eastern and the full-band act remain confirmed.

**Alternatives:** Publishing the Amen House logo or promising donated tips/proceeds; not chosen because the supplied discussion leaves these unconfirmed.

**Impact:** Only the December 16 event content changes. Add an optional donation URL field supported by Pages CMS, validation, reports and both calendar sections. The venue website remains separate.

## December 7, 2026 — two approved holiday appearances

**Decision:** Publish the December 13 Midway Branch Library holiday sing-along (Bud solo, approximately 2–2:30 PM) and December 20 Wildside Songwriters Christmas (2–5 PM event window, flyer lineup). Bud approved wording and confirmed free admission/no registration.

**Reason:** Owner email confirms the library performance slot versus the broader 1–4 PM open house. Wildside flyer confirms the event window, not Bud’s individual slot.

**Impact:** Add two records and the verified library venue/CMS fields; preserve prior events. Use the public library event link; keep Wildside’s venue link until its dedicated page exists. Private messages and compensation arrangements remain private. A one-time next-afternoon listing check is scheduled.

## Wildside Christmas Balloon Glow weather reschedule

**Date:** 2026-12-09

**Decision:** Move the existing December 12 show to December 19, retaining 4–7 PM Eastern, venue and full-band act. Add a visible high-winds rescheduling note.

**Reason:** Bud confirmed the weather-related postponement and unchanged time/place.

**Alternatives considered:** Keeping a duplicate December 12 listing would suggest two performances.

**Impact:** Fifteen event records retained; all other shows unchanged. Supersedes the original December 12 date in historical records.


## Add restrained Shows photography

**Date:** 2026-12-09

**Decision:** Reuse approved natural band photography in upcoming full-band listings, with small desktop thumbnails and stacked mobile images.

**Reason:** Bud requested fitting, tasteful show images.

**Alternatives considered:** Generated seasonal art and generic full-band photos on solo/collaboration events were omitted in favor of authentic performer photos.

**Impact:** No new assets, dependencies, captions or calendar changes; past listings stay compact.


## Midway library holiday artwork

**Date:** 2026-12-09

**Decision:** Use the original Santa water-tower illustration extracted from Bud’s supplied Midway holiday handout on the December 13 library card.

**Reason:** Bud explicitly requested this artwork and publication, preserving its wide proportions.

**Alternatives considered:** A 4:3 thumbnail would crop the illustration; use a full-width 3:1 row instead.

**Impact:** One new PNG and event-specific presentation; no date, time, performer, or calendar changes. The original PDF and lyrics are not published. Past cards remain compact.


## December 9, 2026 — Wildside poster selection

**Decision:** Add the verified December 20 Songwriters Christmas poster; retain the existing Balloon Glow photo because its available official artwork still says December 12.

**Reason:** Bud requested checking both graphics and using Balloon Glow artwork only with the corrected December 19 date. Facebook events were unavailable; Wildside’s official website supplied the verified Songwriters poster.

**Alternatives considered:** Editing the outdated Balloon Glow date was outside the conditional request. Cropping Songwriters artwork would lose event text.

**Impact:** One venue poster displayed completely at 1:1; no calendar or other event changes. Source and access limitation recorded in the photo inventory.


## December 10, 2026 — uniform show-image frames

**Decision:** Normalize all show images to centered, responsive square frames up to 480px, preserving original proportions with contain.

**Reason:** Bud requested matching picture sizes and allowed a modest increase for legibility.

**Alternatives considered:** Cropping or stretching would lose poster text or distort the wide library illustration. Matched frames retain all content.

**Impact:** One consistent layout for all upcoming images; archive and calendar content unchanged. Supersedes earlier mixed sizing.
