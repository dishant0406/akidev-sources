# Indian series torrent sources

Date: 2026-12-27

## Result (sources.json version 58)

`sources.json` now has 39 indexers. Eleven came from this research: `bitmagnet`, `torrentclaw`, `meteor`, `comet`, `comet-midnight`, `comet-wizards`, `mediafusion`, `stremthru-torz`, `torrentgalaxy`, `therarbg`, `bt4g`.

What the three asked shows look like from the local test network (try-local.sh, version 58). This network blocks Torrentio, Knaben and BT4G; where those matter the result was read through a read-only reader.

| Show and season | Episodes | Covered | Missing |
| --- | --- | --- | --- |
| India's Got Latent S2 | 9 (E1-E9) | 9 | none |
| Koffee with Karan S9 | 11 (E1-E11) | 9 | E7, E10 |
| Bigg Boss S20 | 106 (E1-E106) | 5 | E1, E3, E62, E63, E64 present; the other 101 are missing |

Details:

- Koffee S9 E1-E6: Comet, Comet (Midnight), Comet (Wizards), Meteor, Zilean, Bitmagnet. E8: Comet (needed the ranking fix below). E9: Comet (Midnight) only (the row comes from Comet's TorBox text-search scraper). E11: Comet + Comet (Midnight).
- India's Got Latent S2 E1-E9: Bitmagnet, Meteor, Comet, TorrentClaw, Zilean, apibay (at least two per episode).
- Bigg Boss S20: E1 (Comet, Meteor), E3 (official StremThru, "Bigg.Boss.S20E03.BBHin.Day.02.Sanchalan.Gone.Wrong.1080p.JHS.WEB.DL.AAC2.0.H.264-DTR.mkv"; not reachable from this network, read through a reader), E62-E64 (Comet, Comet Midnight, Meteor, official StremThru).

## Indexers added and why

| Id | Type | Request | Why it was added |
| --- | --- | --- | --- |
| `bitmagnet` | Public Torznab, MidnightIgnite | `/torznab/api?t=search&q={term}&cat=5000` (`2000` for movies) | DHT index; covers IGL S1/S2 packs, Koffee S1-S8, Comicstaan. `per-title`. |
| `torrentclaw` | Stremio addon, torrentclaw.com | `/api/stremio/stream/series/{imdb}:{season}:{episode}.json` | IGL S2 per-episode rows, Koffee S4/S6. Needs a descriptive User-Agent. |
| `meteor` | Stremio addon, MidnightIgnite | `/stream/series/{imdb}:{season}:{episode}.json` | IGL S1/S2, Koffee S1-S6/S9E1, Bigg Boss S20E1. |
| `comet` | Stremio addon, comet.feels.legal | `/stream/series/...` | Koffee S9 E1-E6, E8, E11; IGL S1/S2. |
| `comet-midnight` | Stremio addon, cometfortheweebs.midnightignite.me | same | Different rows from the same software: Koffee S9E9, IGL S2, Bigg Boss S20E62-E64. The engine uses only the first host that answers, so each Comet instance is its own indexer. |
| `comet-wizards` | Stremio addon, comet.forthewizards.uk | same | Comet instance; adds rows on some episodes. |
| `mediafusion` | Stremio addon, MidnightIgnite | same | Koffee S1E1, IGL S2E1/E2/E4. |
| `stremthru-torz` | Public Torznab, official + Midnight | `/v0/torznab/api?t=search&imdbid={imdb}` | Fallback. Fixed this run: `t=tvsearch&season&ep` returns 0 on both instances; `t=search&imdbid` returns all torrents for the show. The official instance (stremthru.13377001.xyz) has 121 Koffee items, 564 Bigg Boss items and 24 IGL items; Bigg Boss S20 rows are E3, E62, E63, E64. |
| `torrentgalaxy` | RSS search, torrentgalaxy.one | `/api/rss/search/?q={term}` | The HTML search needs a cookie; the RSS search does not. Koffee S6. |
| `therarbg` | RSS search, therarbg.to | `/api/rss/search/?q={term}` | Same catalogue as TorrentGalaxy, separate domain. |
| `bt4g` | RSS search, bt4gprx.com (mirrors bt4g.com, bt4g.org) | `/search?q={term}&page=rss` | DHT index; IGL S1/S2 packs. No seeders. |

## Fixes made along the way

- **Comet instances split.** One entry with three hosts only ever asked the first one (`comet.feels.legal`). Koffee S9E09 and Bigg Boss S20E63/E64 were only on the Midnight instance. Now there are three entries: `comet`, `comet-midnight`, `comet-wizards`.
- **StremThru Torz query.** The old `t=tvsearch&imdbid=...&season=...&ep=...` request returns an empty feed on both instances even when the torrent exists. Changed to `t=search&imdbid={imdb}` (what Comet itself uses) and added the official host first.
- **Episode ranking (`crates/core/src/releases.rs`, code repo).** `rank_series_releases_by` dropped Koffee S9E08 because the file name carries `(2026)` (the air year) and the catalogue year is 2004 (the first season). A release that names the requested season and episode is no longer rejected by the year guard; packs without episode markers still must match the year. Test: `a_named_episode_keeps_the_year_of_its_season`.
- **Parser tests.** Real saved answers in `crates/core/tests/fixtures/indexers/`: bitmagnet, torrentclaw, meteor, comet, mediafusion, stremthru-torz, torrentgalaxy, therarbg, bt4g.

## Where the missing episodes exist (and why they cannot be added as torrents)

The missing episodes were found as direct-download HTTP links, not torrents:

- **HdHub** Stremio addon (`https://hdhub.thevolecitor.qzz.io/...`): HTTP streams (PixelDrain / FSL / Cloudflare R2) for Koffee S9E07 (1080p + 720p), S9E09, S9E10, S9E11 and many Bigg Boss S20 episodes. Example file names: `Koffee.With.Karan.S09E07.1080p.JHS.WEB-DL.English.DDP5.1.H.264-HDHub4u.Ag.mkv`, `Bigg.Boss.S20E02.1080p.JHS.WEB-DL.Hindi.2.0.x264-HDHub4u.Ms`.
- **DesiFlix** Stremio addon (`https://manifest.desitvhub.eu.org`): HTTP streams for Koffee S09E07 (3), Bigg Boss S20E02 (1), IGL S2E09 (2).

Akidev indexers only accept an info hash (`title`, `hash`, `magnet`, `size`, `file_idx`, `seeders`); a row with only a direct `url` is dropped. So these addons cannot go into `sources.json` without an engine change that adds an HTTP stream source.

Checked and found not to have the missing episodes (as torrents):

- Torrentio (default and with every provider: 0 for Koffee S09E07/E09/E10, Bigg Boss S20E02/E03/E10/E50)
- TorrentClaw (S09E07/E09/E10, Bigg Boss S20E02+), Comet (all 3 instances), Meteor, MediaFusion (Midnight and Wizards), StremThru (official and Midnight), Zilean, TorrentsDB, Knaben, Bitmagnet, BT4G, TorrentGalaxy, TheRARBG, apibay, Bitsearch, Torrents-CSV.
- 1TamilMV: phrase search for "Bigg Boss 2026" gives 0; 1TamilBlasters has the 2026 Tamil Bigg Boss only; 5MovieRulz is direct download.
- ~25 other Stremio torrent addons from stremio-addons.net (cinetorrent, filtorrent, addtorr, magnetio, magnetar, viptorrent, torrinapp, orion, debrid-search, supreme, pleiadesstream-torrents, seedoca, watcho, pipe, indtorrents, desiflix, bharat-binge, indiastreams, raghav-sources, access-bollywood, indian-cinema, muft, watchnest): 0 torrent rows for the gaps. IndTorrents is movies only. VipTorrent/DesiFlix return HTTP only.
- 1337x, EXT.to, UIndex: Cloudflare challenge. EXT.to supplied the Bigg Boss S20E01 and Koffee S09E02 rows that Torrentio carries; no other S20 rows came through Torrentio.

## Not added: private trackers

- **DesiTorrents** (UNIT3D): API `GET https://desitorrents.tv/api/v1/torrents/filter` with `Authorization: Bearer <API key>` (API key from the account's Settings page; register is invite-only). Search accepts `name`, `seasonNumber`, `episodeNumber`, `perPage`. The filter response carries `magnet_link` only when the site enables magnet links; otherwise `download_link` is a .torrent file (a data indexer cannot hash it).
  A plugin template is in `plugins/desitorrents.json` with the placeholder `PUT-YOUR-DESITORRENTS-API-KEY-HERE`. **It has not been tested: no account was available.** The API answered `401 Unauthenticated` without a key, so the endpoint exists.
- **BwTorrents**: PHP tracker behind login (`takelogin.php`; signup page goes through Cloudflare from this network). No API; a login-scraping code plugin would need a user account.

## If all episodes are wanted

1. Get a DesiTorrents API key and put it in a personal copy of `plugins/desitorrents.json` (the file is plain text; never put the key in `sources.json`). This is the most likely place that has the daily Hindi episodes as torrents.
2. A BwTorrents account for a login-based code plugin (not built; needs an account to test).
3. Add HTTP-stream support to Akidev (`crates/core`), then add hdhub / DesiFlix as sources. Those two already return Koffee S09E07/E09/E10 and Bigg Boss S20E02+ as HTTP links.
4. Wait for public torrents: the JHS/HDHub4u files have only trickled into StremThru/Comet/TorBox (a few episodes). They may appear for the rest later.

## Tests

- Source checker: `version 58: 39 indexers, 4 providers`.
- Code repo: `cargo test -p akidev-core` — 441 passed.
- Plugin checker: `PLUGIN OK: desitorrents (1 indexers, 0 catalogues, 0 services, module checked: false)`.
- try-local.sh results are listed in the table above.

## Limits

- One day's sample (2026-12-27). Torrent availability changes daily.
- This network blocks Torrentio, Knaben, BT4G, 1337x and the official StremThru host; those answers were read through a read-only reader (`r.jina.ai`) where noted.
- Bigg Boss S20 episodes after E64 were only sampled (E100, E106); the full 106-episode check was not run because 101 episodes have no public torrent in any index checked.
