# Indian series torrent sources

Date: 2026-12-27

## Result

One new indexer is added to `sources.json` (version 55): **Bitmagnet**, a public Torznab endpoint run by MidnightIgnite. It returns series and movie torrents from a DHT index and fills the main Indian TV gaps.

Local release search after the change (same network that blocks Torrentio and Knaben):

| Title and episode | Live sources before (api.akidev.live, 2026-12-27) | With Bitmagnet |
| --- | --- | --- |
| India's Got Latent S02E02 | 0 | 1 (S02 1080p FK99 pack) |
| India's Got Latent S01E01 | 1 (torrentio) | 2 (S01 1080p and 2160p FK99 packs) plus apibay |
| India's Got Latent S02E01 | 2 (torrentio) | 1 (S02 1080p FK99 pack) |
| Comicstaan S01E01 | 0 | 2 (S01 packs) |
| Koffee with Karan S04E01 | 0 | 14 (apibay 7, Bitmagnet 7) |
| Koffee with Karan S01E01 | 1 (torrentio) | 1 in this network; Torrentio is blocked here |
| Koffee with Karan S02E01 | 0 | 0 (no S02-only release found in any public index checked) |

## Source

- Endpoint: `https://bitmagnetfortheweebs.midnightignite.me/torznab/api`
- Operator: MidnightIgnite. Announced public for people to use: https://www.reddit.com/r/StremioAddons/comments/1p0ro1b/fortheweebs_bitmagnet_public_torznab_endpoint/
- Software: Bitmagnet (MIT), https://github.com/bitmagnet-io/bitmagnet and https://bitmagnet.io
- Request: `GET /torznab/api?t=search&q={term}&cat=5000&limit=100` for series, `cat=2000` for movies.
- Read: `title`, `torznab:attr@infohash`, `torznab:attr@size`, `torznab:attr@seeders`.
- `fanout: per-title`, `must_contain_term: true`, `min_interval_secs: 1`.
- Live samples: "Koffee with Karan" 39 items; "India's Got Latent" 3 items; "Comicstaan" 13 items; "Panchayat S01" 24 items; "Mirzapur S01" 29 items; "The Kapil Sharma Show" 28 items; "Bigg Boss S01" 30 items.
- A saved real response is the fixture `crates/core/tests/fixtures/indexers/bitmagnet.xml` in the code repo, with the test `bitmagnet_reads_its_public_torznab_feed`.

## Candidates evaluated but not added

- **TorrentClaw Stremio addon** (`https://torrentclaw.com/api/stremio/...`): very good coverage (Koffee S04E01 11 rows, India's Got Latent S02E02 2, Comicstaan 4). Its Terms of Service say the API is for personal, non-commercial use only and that using its data to power another product or service needs a commercial agreement. Not added to the public document.
- **Meteor** (`https://meteorfortheweebs.midnightignite.me`): good coverage (India's Got Latent S01E01 5 rows, Comicstaan 4, Koffee S01E01 1). Its Terms of Service say: "Don't: ... scrape Meteor or copy its results into another service". Not added to the public document.
- **Comet and MediaFusion public instances**: good coverage, same decision as the 2026-11-24 research: public-instance terms do not permit automated bulk use. A self-hosted instance is the permitted route.
- **StremThru Torz** (Midnight public Torznab): works, but for series it returns the show title as the release name with no season or episode text (for example "India's Got Latent (2024)"), so the ranking cannot match an episode. Not useful for series.
- **Zilean Torznab** (Midnight): same data as the existing `zilean` and `zilean-anime` indexers, which are already in the document.
- **1337x, EXT.to, UIndex, BT4G, TorrentGalaxy, TheRARBG**: Cloudflare challenge or cookie/HTML pages; the document format reads JSON or RSS only. Torrentio and Bitmagnet already carry many of their releases.
- **TorrentClaw REST API / Torznab**: magnets and hashes need a free API key, which cannot go in the public document.
- **DesiTorrents and BwTorrents**: private trackers that need an account. They need a code plugin (or a server key), not a public source.
- **Desi direct-download sites** (DownloadHub, Movies Counter, Vegamovies, HDMovieHub, Zeefliz and others): no magnets or info hashes. Not a torrent source.

## If more coverage is wanted

1. Self-host Bitmagnet or Comet/MediaFusion on the Akidev server and add that instance as a host. These are open-source and self-hosting is allowed by their licences.
2. Ask TorrentClaw or the Meteor operator for permission to use their endpoint from the app.
3. Ship the addon as an optional plugin for users who choose to install it on their own.

## Limits

- Tested from the local network, where Torrentio, Knaben and 1337x are blocked by the network filter. Results for those sources were taken from `https://api.akidev.live/v1/releases` (live document version 54) on the same day.
- One sample per endpoint. Uptime is not measured.
- Koffee with Karan season 2 has no single-season release in the public indexes checked; the only multi-season pack (S01-S06) is refused by the engine on purpose.
