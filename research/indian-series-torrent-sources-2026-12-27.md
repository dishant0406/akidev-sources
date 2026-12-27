# Indian series torrent sources

Date: 2026-12-27

## Result

`sources.json` version 56 adds eight indexers for series and movies. The live document (version 54) returned 0 releases for India's Got Latent S02E02, Comicstaan S01E01 and S02E01, and Koffee with Karan S02E01 and S04E01. With version 56, a local release search from the same network returns releases for all of those except Koffee S02E01.

Local release search (try-local.sh, same network that blocks Torrentio and Knaben):

| Title and episode | Live version 54 | Version 56 | Sources |
| --- | --- | --- | --- |
| India's Got Latent S02E02 | 0 | 1 | bitmagnet |
| India's Got Latent S01E01 | 1 | 8 | apibay, comet, mediafusion, meteor |
| India's Got Latent S02E01 | 2 | 1 (plus live 2 from Torrentio) | bitmagnet |
| Comicstaan S01E01 | 0 | 8 | bitmagnet, comet, meteor |
| Koffee with Karan S01E01 | 1 | 4 | bitmagnet, comet, mediafusion, meteor |
| Koffee with Karan S04E01 | 0 | 20 | apibay, bitmagnet, comet, meteor, torrentclaw |
| Koffee with Karan S06E01 | 1 (zilean) | 12 | bitmagnet, comet, meteor, torrentclaw, torrentgalaxy, zilean |
| Koffee with Karan S06E15 | 1 (zilean) | 8 | bitmagnet, comet, therarbg, torrentclaw, zilean |
| Koffee with Karan S02E01 | 0 | 0 | no S02-only release in any index checked |

## Indexers added (version 56)

| Id | Type | Request | Notes |
| --- | --- | --- | --- |
| `bitmagnet` | Public Torznab, MidnightIgnite | `/torznab/api?t=search&q={term}&cat=5000&limit=100` (`cat=2000` for movies) | Operator announced it public: https://www.reddit.com/r/StremioAddons/comments/1p0ro1b/fortheweebs_bitmagnet_public_torznab_endpoint/ . Software: Bitmagnet (MIT). `per-title`, `must_contain_term`. |
| `torrentclaw` | Stremio addon, torrentclaw.com | `/api/stremio/stream/series/{imdb}:{season}:{episode}.json` | Public addon, no account. Needs a descriptive User-Agent. `once`. |
| `meteor` | Stremio addon, MidnightIgnite | `/stream/series/{imdb}:{season}:{episode}.json` | Public addon. `once`. |
| `comet` | Stremio addon, three public instances | `/stream/series/{imdb}:{season}:{episode}.json` | Hosts: comet.feels.legal, cometfortheweebs.midnightignite.me, comet.forthewizards.uk. `once`. |
| `mediafusion` | Stremio addon, MidnightIgnite | `/stream/series/{imdb}:{season}:{episode}.json` | `once`. |
| `stremthru-torz` | Public Torznab, MidnightIgnite | `/v0/torznab/api?t=tvsearch&imdbid={imdb}&season={season}&ep={episode}` | Fallback. Series rows carry the show title only. |
| `torrentgalaxy` | RSS search, torrentgalaxy.one | `/api/rss/search/?q={term}` | The HTML search needs a cookie; the RSS search works without one. `per-title`. |
| `therarbg` | RSS search, therarbg.to | `/api/rss/search/?q={term}` | Same RSS shape as TorrentGalaxy. `per-title`. |
| `bt4g` | RSS search, bt4gprx.com, bt4g.com, bt4g.org | `/search?q={term}&page=rss` | The HTML search has a Cloudflare challenge; the RSS search answers without one. `per-title`, `must_contain_term`. No seeder count. |

Notes:

- TorrentGalaxy and TheRARBG serve the same catalogue; they are listed as two hosts so one failing does not stop the other.
- TorrentClaw, Meteor, Comet and MediaFusion are added at the maintainer's request; the maintainer will ask their operators for permission separately. Their terms currently limit automated use or copying results into another service (see below).
- BT4G is not reachable from the local test network (the network blocks the domain). Its RSS was fetched through a read-only reader and parsed against a saved real answer; the release search could not reach it.
- The local test network blocks Torrentio, Knaben and 1337x, so the live numbers for those sources come from `https://api.akidev.live/v1/releases`.

## Terms recorded

- Meteor (https://meteorfortheweebs.midnightignite.me/terms): "Don't: ... scrape Meteor or copy its results into another service".
- TorrentClaw (https://torrentclaw.com/terms, section 9): the API is provided for personal, non-commercial use; using its data to power another product or service needs a commercial agreement.
- Comet and MediaFusion: the 2026-11-24 research recorded that public-instance terms do not permit automated bulk use. ElfHosted's public instance policy says automated, bulk or commercial use is not permitted.
- Bitmagnet: MidnightIgnite announced the endpoint as public for people to use.

## Not added

| Source | Reason |
| --- | --- |
| 1337x | Cloudflare challenge on every page and no search RSS/JSON. Covered indirectly by Torrentio, Bitmagnet, TorrentClaw, Comet and Meteor. |
| EXT.to | Cloudflare challenge. No RSS search endpoint answers. |
| UIndex | Cloudflare challenge on search and RSS; its Torznab ("RSS Pro") needs a paid key. |
| DesiTorrents | Private tracker. Root redirects to `/login`; the login form has a captcha and encrypted fields; the register page is invite-only. Cannot be automated without an account and solving the captcha. |
| BwTorrents | Private tracker (`login.php`, Cloudflare front). Needs an account. |
| Comet/MediaFusion Comet-ElfHosted instance | Not added; the three public Comet instances used instead. |

If the user has a DesiTorrents or BwTorrents account and the site offers a personal RSS link with a passkey, that link can go in a per-user plugin (with the passkey in the plugin file, never in `sources.json`). No such feed could be checked without an account.

## Tests

- Source checker: `version 56: 37 indexers, 4 providers`.
- Code repo tests: 440 passed, including parser tests with saved real answers in `crates/core/tests/fixtures/indexers/`:
  `bitmagnet.xml`, `torrentclaw.json`, `meteor.json`, `comet.json`, `mediafusion.json`, `stremthru-torz.xml`, `torrentgalaxy.xml`, `therarbg.xml`, `bt4g.xml`.
- Local release search: `try-local.sh sources.json` for series-tt33094114-s1e1, series-tt33094114-s2e2, series-tt7336778-s1e1, series-tt0445883-s1e1, series-tt0445883-s4e1, series-tt0445883-s6e1, series-tt0445883-s6e15.

## Limits

- One sample per endpoint. Uptime is not measured.
- The season pack results depend on the torrent file list being available at play time.
- Koffee with Karan season 2 has no single-season release in the indexes checked; the multi-season pack (S01-S06) is refused by the engine on purpose.
