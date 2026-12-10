# Current photo inventory

Released in PR #5 (`b99f8f1`). Bud approved selection and publication.

- Hero: `sarah-and-the-buds-band-only-hero.webp`, AI-edited from photo 4 (barn portrait), dark background.
- Band introduction: photo 10, `sarah-and-the-buds-georgetown-underground-portrait.webp`.
- Duo introduction: `sarah-and-bud-portrait-with-guitar-and-microphone.webp`.
- Both introduction frames are 4:5. Photo 11 is excluded.
- Gallery: six original Facebook photos, former Georgetown hero, duo performance, full-band performance, original barn portrait, outdoor crowd selfie and storefront/show-sign photo: 12 total.

All assets are in `public/images/music/`; source references are in `src/pages/index.astro`. No visible captions; natural aspect ratios in responsive gallery columns, descriptive alt text and lazy loading. The former hero and storefront photo are distinct poses. Show signs are historical, not event-calendar data.

The 15-photo local archive contains full-size JPEGs, WebPs, comparisons, source hashes and descriptive filename mapping. Raw originals remain unchanged outside GitHub. Only selected site assets are committed. The hero is AI-edited; other new photos were processed locally without generative face changes. Follow the supplied style guide.


## Published press downloads

Four JPEGs in `public/downloads/photos/`: original barn group portrait, photo 10 Georgetown Underground portrait, duo guitar/microphone portrait, and full-band wine-barrel performance. Existing prepared edits are reused; AI hero excluded. Photo 11 remains excluded.

**Photographer for all four: Andrew Von Neida.** Bud confirmed promotional-use permission. Attribution and permission guidance appear on `/press/`, in photo metadata and both downloadable ZIP read-mes. This confirmation applies to these four press photos, not automatically to every historical gallery image.

See [press inventory](press-friends-brand.md) for formats and maintenance. Introductions are approved and published; Sarah will choose the featured video.


## Shows photography — December 9, 2026

Upcoming full-band cards reuse the approved Andrew Von Neida Georgetown portrait (Georgetown bookings) and wine-barrel performance WebP (other full-band bookings). Natural color, 4:3 thumbnail frames with faces prioritized, descriptive alt text, lazy loading, no captions or overlays. These are promotional photos, not images of future events. Other solo/collaboration cards remain text-only; archive cards remain compact, including client-side rollover. No generated images or new photo assets. Selection lives in `photoFor` in `src/pages/shows.astro`.


## Midway holiday artwork — December 9, 2026

The December 13 Midway library sing-along uses `public/images/events/midway-santa-water-tower.png`, extracted unchanged from Bud’s supplied holiday handout (2172 × 724). Preserve its complete 3:1 proportions in a full-width row above the event details; no cropping, captions or overlays. Alt text: “Santa and his reindeer circling the Midway water tower”. This is owner-approved event artwork, not an Andrew Von Neida press photograph. Other event imagery and all calendar data are unchanged; past listings remain compact.


## December 9 — Wildside event artwork

Songwriters Christmas on December 20 uses the original 1080 × 1080 poster from [Wildside’s official event page](https://www.wildsidewinery.com/event-details/songwriters-christmas-at-wildside-winery), stored at `public/images/events/wildside-songwriters-christmas.png`. Display the entire square, centered up to 420px wide, with no cropping or caption. Its printed Sunday, December 20, 2–5 PM agrees with the booking. The poster spells Mella B; retain Bud’s approved Mela B spelling in event text. The poster is venue artwork, not an Andrew Von Neida photograph.

Balloon Glow check: the official [events page](https://www.wildsidewinery.com/wildside-events-1) and its graphic still show December 12. Do not use that outdated poster for the confirmed December 19 show; retain its band photo and rescheduling notice. The supplied Facebook events URL returned “This content isn’t available right now”, so no Facebook-specific version was verified. No calendar data changed.


## December 10 — consistent show-image sizing

All upcoming show images now share a centered square frame up to 480 × 480px, shrinking to the available card width on phones. Use `object-fit: contain` to preserve full photos, poster text and the Midway illustration’s original wide proportions inside the matching frames. This supersedes the earlier mixed side thumbnails, full-width library banner and 420px poster sizing. No captions or event data changes.
