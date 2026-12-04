# polaris-fund-data

Daily NAVs for every growth-option mutual fund scheme AMFI has ever published,
served as static gzipped JSON at **https://data.polarisfinserv.com**.

This exists only to feed one page:
**https://polarisfinserv.com/tools/what-if/**, which computes SIP, lumpsum and
SWP outcomes in real funds over real date ranges. It is a separate repository
because the website repo is shallow-cloned by an automated blog job three
times a day, and 74 MB of NAV history has no business being in that clone.

| | |
|---|---|
| Schemes | 15,064 (growth option only) |
| Daily NAV points | 14,349,012 |
| Range | 2006-04-01 to the last rebuild (7,545 dates as of 2026-12-03) |
| Size | 74 MB across 15,065 files |
| Hosting | Cloudflare **Worker** with static assets, no build step |

## Layout

```
wrangler.jsonc    tells the Worker that public/ is what it serves
public/
  _headers               CORS and cache policy — read as config, not served
  _index.json.gz         {"dates":["2006-04-01",…], "funds":[[code,name,direct,first,last,count],…]}
  <schemecode>.json.gz   {"n":name,"p":plan,"d":[date indices],"v":[NAVs]}
```

Everything published lives under `public/`, so this README and the config are
not served alongside the data. Cloudflare's "connect a repo" flow now creates
a Worker rather than a Pages project; a Worker that serves only files still
runs no code, but it does need `wrangler.jsonc` to say which directory holds
them. Without it the deploy fails complaining about static files, which reads
like a problem with the data and is not.

**Free-tier ceiling: 20,000 files per Worker version.** This is at 15,066.
AMFI adds a few hundred growth schemes a year, so there is roughly five years
of headroom. When it runs out, the fix is to shard by scheme-code prefix or
pack cold funds into grouped files — not to start deleting history.

`d` holds **positions in the index's `dates` array**, not dates. That is what
keeps a fund file at a median 3.4 KB instead of carrying 5,000 date strings.
It also means the two files must come from the same rebuild — see the
cache note in `_headers`.

Files are gzipped on disk and served as-is; the page inflates them with
`DecompressionStream`. That is the whole reason this is 74 MB rather than
226 MB, and it needs no server configuration. The page sniffs the gzip magic
number before inflating, so a host that decides to serve these with
`Content-Encoding: gzip` does not break it.

Only growth options are included. IDCW NAVs drop when a payout is made, so a
what-if built on them understates returns unless dividends are reinvested, and
AMFI's export carries no payout record.

## Rebuilding

The generator lives in the website repo, not here, because that is where its
tests and its freshness assertion run:

```bash
git clone --depth 1 https://github.com/captn3m0/historical-mf-data /tmp/mf
python3 tools/build-fund-data.py /tmp/mf /tmp/out      # ~10 min
cp /tmp/out/*.json.gz public/
git add -- 'public/*.json.gz'
git commit && git push                                 # Cloudflare deploys on push
```

Read the docstring at the top of `tools/build-fund-data.py` first. The one
thing that matters: **AMFI changed their CSV column order in August 2025** and
a positional parser does not crash on the new files — it silently stops every
fund's history at July 2025 while still producing entirely plausible returns.
The generator parses by header name and refuses to emit anything unless at
least 2,500 schemes carry a NAV on the newest date in the archive. Do not
remove that assertion.

Source data: [captn3m0/historical-mf-data](https://github.com/captn3m0/historical-mf-data)
(MIT), an archive of AMFI's own daily NAV exports.
