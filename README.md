# Webmotors Scraper — Car and Motorcycle Listings in Python

[![release](https://img.shields.io/github/v/release/2scraper/webmotors-scraper)](https://github.com/2scraper/webmotors-scraper/releases)
[![tests](https://github.com/2scraper/webmotors-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/webmotors-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/webmotors-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/webmotors-scraper/actions/workflows/canary.yml)
![python](https://img.shields.io/badge/python-3.9%20%7C%203.12-blue)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
![engines](https://img.shields.io/badge/engines-playwright%20%7C%20selenium%20%7C%20pyppeteer-lightgrey)
![needs a residential exit](https://img.shields.io/badge/needs-a%20residential%20exit-orange)

**Webmotors scraper** — an open-source (MIT) Python tool that reads webmotors.com.br car and motorcycle searches and individual adverts and writes prices, mileage, the FIPE comparison, seller type and city to JSON or CSV. It needs a residential exit or the Scraping Browser API: measured 2026-09-28, every datacentre client got a CloudFront 403, and on a rotating residential gateway a `-region-br` login was served 5 of 12 times and a `-region-us` login 9 of 12, which is why the engines retry a refused page from a fresh browser. Use it for a vehicle-listing dataset, price monitoring, or comparing two runs with `diff_runs.py`.

Scrapes [webmotors.com.br](https://www.webmotors.com.br), Brazil's largest
car and motorcycle marketplace, into JSON and CSV:

| Mode | One row per | What you get |
|---|---|---|
| `--mode search` (default) | listing on a search page | price, make / model / version, year built and model year, mileage, transmission, body, colour, doors, engine, horsepower, armoured, the seller's ticked facts ("IPVA pago", "Único dono"), the price against the FIPE table in percent, the "Bom negócio" badge, photo, seller type and kind, city and state |
| `--mode ad` | advert | all of the above **except a car's engine size, horsepower and traction**: the advert endpoint does not return them, so `engine_litres`, `horsepower_cv` and `traction` are null (5 of 5 car adverts, 2026-11-18; a motorcycle advert keeps `engine_cc`). Take them from a search run. Plus fuel, plate's final digit, optionals, a dealer's description, when the advert was created, the FIPE code and value, and the site's own market-price range (lowest / average / highest) for that version and year |

Cars and motorcycles, any search the site builds: a state or a city, a make
and model, a price or year range — pass the site's own address with `--url`
and the site's own API reads the filters out of it.

## Example output

A dealer's search row from `sample_output.json`:

```json
{
  "source": "webmotors.com.br",
  "scraped_at": "2026-09-28T09:36:37.696484+00:00",
  "url": "https://www.webmotors.com.br/comprar/volkswagen/gol/10-12v-mpi-totalflex-4p-manual/4-portas/2022-2023/69474521",
  "sku": "69474521",
  "title": "VOLKSWAGEN GOL 1.0 12V MPI TOTALFLEX 4P MANUAL",
  "price": 58700.0,
  "currency": "BRL",
  "vehicle": "car",
  "condition": "used",
  "make": "VOLKSWAGEN",
  "model": "GOL",
  "version": "1.0 12V MPI TOTALFLEX 4P MANUAL",
  "year_fabrication": 2022,
  "year_model": 2023,
  "odometer_km": 69583,
  "transmission": "Manual",
  "body_type": "Hatchback",
  "color": "Branco",
  "doors": 4,
  "engine_litres": 1.0,
  "engine_cc": null,
  "horsepower_cv": 84,
  "traction": "Dianteira",
  "armored": false,
  "attributes": [
    "Aceita troca",
    "IPVA pago"
  ],
  "fipe_pct": 107,
  "good_deal": false,
  "photo_count": 8,
  "image_url": "https://image.webmotors.com.br/_fotos/anunciousados/gigante/2026/202605/20260515/volkswagen-gol-1.0-12v-mpi-totalflex-4p-manual-wmimagem02350470939.jpg",
  "auction": false,
  "seller_id": "3962585",
  "seller_type": "dealer",
  "seller_kind": "Concessionária",
  "seller_name": "Seminovos Movida São Bernardo do Campo",
  "city": "São Bernardo do Campo",
  "state": "SP",
  "page": 1,
  "position": 4,
  "mode": "search",
  "sort": "relevance",
  "data_source": "api-search"
}
```

Full sample: [sample_output.json](sample_output.json) · 12 search rows, 41 columns, and [sample_output_ad.json](sample_output_ad.json) · 3 advert rows, 50 columns, collected 2026-09-28 (`--make volkswagen --model gol`, through a residential exit). A private seller's row has `seller_name` set to `null`; see [Private sellers are people](#6-private-sellers-are-people).

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (primary); pyppeteer or Selenium as alternatives — one engine per virtualenv |
| Coverage | webmotors.com.br (Brazil, prices in BRL): car and motorcycle searches — any search the site builds, passed with `--url` — and individual adverts (`--mode ad`) with the FIPE value and the site's market-price range. The site serves about 10,000 results per search. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **A residential exit**: your own home connection, a 2Captcha residential proxy in `WEBMOTORS_PROXY`, or the Scraping Browser API. Every datacentre client got a CloudFront 403 (2026-09-28, and again from a Hetzner server on 2026-12-02) |
| On a rotating residential proxy | CloudFront accepts only some exits: a `-region-br` login was served 5 of 12 times, a `-region-us` login 9 of 12 (2026-09-28), so the engines retry a refused page three times from a fresh browser. A run through a proxy stops at `--proxy-budget-mb` (10 MB by default) |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint` (`WEBMOTORS_CDP_ENDPOINT`): a remote browser on a residential exit, nothing to install; served on every attempt measured. One live connection per profile, so no `--concurrency` through it |
| Optional: 2Captcha Scraper API | `scraper_api_client.py`: no local browser; its own exits were refused, so it works here only with `--cdp-url` (a Scraping Browser session), measured at $0.0005 a page |
| Optional: fingerprint | `--fingerprint` — not needed here: the engines' own identity was served |
| Captcha solving | Buys nothing on this site. No client this repo drives was shown PerimeterX's Press & Hold challenge once the engines send a plain Chrome identity, and this repo does not implement solving it |
| Measured | 2026-09-28, all engines live through a residential proxy and the Scraping Browser; the weekly canary through `WEBMOTORS_PROXY`, last green 2026-11-30; a datacentre refusal on 2026-12-02 at commit `a499b11`. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/webmotors-scraper
cd webmotors-scraper
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
.venv/bin/playwright install chromium
cp .env.example .env      # then put your residential proxy in WEBMOTORS_PROXY

.venv/bin/python playwright_scraper.py --make volkswagen --model gol --pages 1
```

From your own home connection, leave `WEBMOTORS_PROXY` empty. One page is
47 listings.

It writes three files to the current directory (`--out` names them):

* `webmotors_rows.json` and `webmotors_rows.csv` — one row per listing;
* `webmotors_rows.meta.json` — status, pages, the site's own total, whether
  its cap bit, the ordering and the currency.

If the run does not end with exit 0:

* **exit 3, blocked** — CloudFront refused the address (a datacentre one:
  use a residential exit) or PerimeterX refused the client; the engines have
  already retried from a fresh browser. A misspelt make or model is exit 2,
  not an empty result — see
  [A misspelt model gives you MORE results](#1-a-misspelt-model-gives-you-more-results-not-none).
* **exit 4, nothing matched** — the search matched nothing; nothing is
  written.
* **exit 5 or 6, not obtained or partial** — 5: the data never arrived (a
  timeout, a dead proxy, a proxy that refused the credential or ran out of
  balance — `stop_reason: proxy_auth_failed` / `proxy_balance_exhausted` —
  or the proxy budget spent before any row); 6: some pages came back and a
  later one did not, or `--proxy-budget-mb` stopped the run. See
  [Exit codes](#exit-codes).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **About 10,000 results per search.** A run that fetches every page is
  complete as a request and still a sample; the sidecar says
  `capped_by_site: true`. Narrow the search to reach the rest.
- **`--sort` decides which listings are in the file.** Under the site's
  default ordering the first 47 cars were 31 franchise dealers and 16
  used-car lots, no private seller; under "lowest price" 44 of 47 were
  private sellers.
- **The listing moves while you read it**: a row that crosses a page
  boundary during a run is fetched twice (dropped) or not at all.
- **Advert mode has no engine size, horsepower or traction for a car**: the
  advert endpoint does not return them. Take them from a search run.
- **No private seller's name, postal code or description** is written.
- **Brazil only**: webmotors.com.br.

Each of these is measured under
[Six things about Webmotors that will look like bugs](#six-things-about-webmotors-that-will-look-like-bugs).

## Examples

- [How to scrape Webmotors: step-by-step guide](https://2captcha.com/h/how-to-scrape-webmotors)
- [Webmotors scraper on 2scraper.com](https://2scraper.com/scrapers/webmotors-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.

Commands for a filtered search, sorting, motorcycles and advert mode are
under [Run](#run).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-02, `a499b11` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.3) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-02, `a499b11` | Quick start through a residential exit | — | not re-run in this pass: the documented scenario needs a residential exit (a paid proxy from a server) |
| 2026-12-02, `a499b11` | The Quick start command with no proxy | a Hetzner datacentre address, no `.env` | CloudFront refused page 1 on every attempt, each from a fresh browser: **exit 3**, nothing written — the documented refusal, not an empty result |
| 2026-12-02, `a499b11` | Offline suite | `smoke_test.py` and `.github/ci_checks.py`, core requirements only | passed |
| 2026-09-28 | All engines, live | a residential proxy (BR and US exits) and the Scraping Browser | Playwright: search, 3 pages, and ad mode; pyppeteer: search, 3 pages; Selenium: search, 3 pages through a local forwarding proxy; Scraper API: search, 2 pages with `--cdp-url`. See [Engines](#engines) |
| 2026-10-21 to 2026-11-30 | [Canary](https://github.com/2scraper/webmotors-scraper/actions/workflows/canary.yml), weekly | a GitHub runner through the `WEBMOTORS_PROXY` secret: a car search with ad mode, and a motorcycle search | green on 2026-11-30: 141 cars, 141 motorcycles and 3 adverts, each `complete`. On 2026-11-23 PerimeterX refused both searches (`blocked_perimeterx`); a run dispatched by hand the same day was green. From 2026-10-26 to 2026-11-16 the proxy answered HTTP 407 to the stored credential (`proxy_auth_failed`), so those runs tested nothing about the site |

## Start with the part most scrapers bury: you need a residential exit

Measured 2026-09-28, and this is the whole access story:

| Client | Address | Answer |
|---|---|---|
| anything — curl, headless or headful Chromium | datacentre (a VPS) | **CloudFront 403**, before the site sees the request |
| the 2Captcha Scraper API on its own exits | its own | refused (CloudFront, then PerimeterX on a retry) |
| curl | residential | **PerimeterX 403**, its Press & Hold page |
| headless Chromium, default user agent | residential | PerimeterX 403, **0 of 3** |
| headless Chromium, user agent without `HeadlessChrome` | residential | **served, 3 of 3** |
| headful Chromium | residential (BR and US) | served, 2 of 2 each |
| the Scraping Browser API | its own | served |

So two things are needed, and the engines take care of the second:

1. **A residential address**, or the Scraping Browser. Your own home
   connection is one; a 2Captcha residential proxy is another. On a rotating
   residential gateway CloudFront accepts only some exits: twelve fresh
   browsers each, a `-region-br` login was served **5 of 12** times and a
   `-region-us` login **9 of 12** (2026-09-28). The engines therefore retry a
   refused page three times, each from a fresh browser, which a rotating
   gateway answers with a fresh exit. The country does not matter to the
   site; a US exit simply did better that day.
2. **A browser that does not announce itself.** PerimeterX refuses headless
   Chromium's own user agent (it says `HeadlessChrome`), and it refuses a
   user-agent override that drops the matching client hints — pyppeteer's
   `setUserAgent` does exactly that, and was refused 2 of 2 on an exit that
   served Playwright. The engines send a plain Chrome user agent naming the
   browser's own version, with its client hints, and nothing else.

Even so, PerimeterX refused a correctly-configured browser now and then
during the live runs (a fresh browser was then served). That is what the
retry is for, and it is why a refusal on one attempt is not a finding.

**This repo does not implement solving PerimeterX's Press & Hold
challenge.** No client this repo drives was shown it once the two fixes
above were in, so there was nothing to solve.

## Install

```bash
git clone https://github.com/2scraper/webmotors-scraper
cd webmotors-scraper
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
.venv/bin/playwright install chromium
cp .env.example .env      # then put your residential proxy in WEBMOTORS_PROXY
```

Python 3.9 or newer. **Install one engine per virtualenv** — the three
engine libraries pin mutually unsatisfiable versions of their dependencies.

## Run

```bash
# every Volkswagen Gol in Brazil, three pages of 47
.venv/bin/python playwright_scraper.py --make volkswagen --model gol --pages 3

# the cheapest Corollas from 2020 on in the state of São Paulo
.venv/bin/python playwright_scraper.py \
  --url "https://www.webmotors.com.br/carros/sp/toyota/corolla?anode=2020" \
  --sort price-asc --pages 5

# Honda motorcycles, newest model year first
.venv/bin/python playwright_scraper.py --category motos --make honda --sort year-desc

# then every advert that search found, with FIPE and market prices
.venv/bin/python playwright_scraper.py --mode ad --ads-file webmotors_rows.json --out adverts
```

Output: `webmotors_rows.json`, `webmotors_rows.csv` and
`webmotors_rows.meta.json`, the last describing the run (status, pages, the
site's own total, whether its cap bit, the ordering, the currency). See
[`sample_output.json`](sample_output.json) and
[`sample_output_ad.json`](sample_output_ad.json), cut from real runs.

A search row has 41 columns and an advert row 50; both start with the
family's `source, scraped_at, url, sku, title, price, currency`.

## Six things about Webmotors that will look like bugs

### 1. A misspelt model gives you MORE results, not none

`/carros/estoque/volkswagen/gool` is answered with HTTP 200 and every
Volkswagen on the site (48,983, and 49,140 an hour later, on 2026-09-28); `/carros/estoque/zzzz` with the
whole catalogue; `/carros/xx` with the whole country. So after page 1 the run
reads back what the site says it applied, and refuses (exit 2) when it is not
what you asked for:

```
The site did not recognise the model 'gool' (the site applied every
VOLKSWAGEN model), and answered with HTTP 200 and 49,140 listing(s) anyway.
```

Spell makes and models as the site's own addresses do (`onix-plus`,
`mercedes-benz`, `hb20`).

### 2. The site serves at most ~10,000 results per search

348,317 cars matched the unfiltered search, and the site stated 213 pages of
47 (10,011). A run that fetches every page is complete as a request and
still a sample; the sidecar says `capped_by_site: true`. Narrow the search
to reach the rest.

### 3. `--sort` decides WHICH listings are in the file

Under the site's own default, "Mais relevantes", the first 47 cars of the
whole catalogue were 31 franchise dealers, 16 used-car lots and **no private
sellers**; under "Menor preço" they were 44 private sellers. On a capped
search that is two different samples, so `sort` is a column, the sidecar
records it, and `diff_runs.py` refuses to compare runs sorted differently.
An `o=` in the address is ignored by the site; only `--sort` orders.

### 4. A page past the end is page 1 again

Page 500 of a 40-page search came back with HTTP 200, ten rows of page 1 and
`PageCurrent: 500` echoed back. The run plans its pages from the page count
the site states on page 1. A page holding only rows already fetched ends the
run only beyond that count, or when the site stated none; inside it, such a
page means the listing moved (below), and the run carries on.

### 5. The listing moves while you read it

"Mais relevantes" reorders itself within minutes: two runs of the same
search 20 minutes apart shared 89 of their first 94 listings. A row that
moves across a page boundary during a run is fetched twice (dropped, and the
log says so) or not at all.

### 6. Private sellers are people

A private seller's search record carries their postal code and their own
description of the car, and the advert adds their first name. None of it is
written: `seller_name` is null for every private seller, and `description`
is kept for dealers only. City and state are kept. A dealer's trading name is
a business's public name and is kept.

## Engines

| Engine | Proxy with a password | Scraping Browser (`--cdp-endpoint`) | Live on 2026-09-28 |
|---|---|---|---|
| `playwright_scraper.py` (primary) | yes | yes | search 3 pages, ad mode, both through a residential proxy and the Scraping Browser |
| `puppeteer_scraper.py` | yes, over CDP's Fetch domain | yes | search 3 pages through a residential proxy; search through the Scraping Browser |
| `selenium_scraper.py` | **no** — Chrome's `--proxy-server` takes no credentials | **no** — chromedriver cannot authenticate one | search 3 pages through a local forwarding proxy that needed no password |
| `scraper_api_client.py` | — | with `--cdp-url` | search 2 pages with `--cdp-url`; refused without it |

All three browser engines share one fetch loop (`page_flow.run_pages`), so
they agree on exit codes, run status and retries by construction; the rows
Playwright and pyppeteer produced for one search were identical, column for
column. Selenium from a server needs a proxy that authorises by source
address, since it cannot send a password.

pyppeteer is effectively unmaintained. Its bundled Chromium may not start on
a current system; point `--chromium-path` at Playwright's.

### Proxy traffic savers

A residential proxy is billed by traffic, so a run through `--proxy` /
`--proxy-file` / `WEBMOTORS_PROXY` saves what it can:

- **One pre-check before any browser starts**, in all three engines: a
  CONNECT through the proxy and a `HEAD /robots.txt` on
  `www.webmotors.com.br`. Chromium reports a proxy's HTTP 407 as a
  navigation timeout, so a wrong or exhausted credential used to spend
  every retry and end in exit 5 with nothing naming the cause. Now a
  **407** (the gateway refused the credential, or the traffic balance is
  exhausted) or a **402** (proxy traffic/balance exhausted) ends the run in
  seconds: **exit 5**, and `<out>.latest_attempt.meta.json` with
  `status: failed`, `stop_reason: proxy_auth_failed` (or
  `proxy_balance_exhausted`). A previous run's output and its `.meta.json`
  are left alone. The message names `WEBMOTORS_PROXY` and never prints the
  credential. A proxy that does not answer at all keeps the old behaviour:
  the browser makes its own attempt. Nothing is checked without a proxy or
  with `--cdp-endpoint`.
- **Media blocking is opt-in here: `--block-media`.** It aborts image,
  video/audio and font requests (Playwright by resource type, pyppeteer
  through CDP's Fetch domain, Selenium by file extension through CDP
  `Network.setBlockedURLs`). The rows come from the site's JSON API, which
  needs none of them, but the landing page runs PerimeterX, which refused
  this scraper for smaller inconsistencies than missing resources. Whether
  it reacts to them could not be measured: on 2026-10-20, CloudFront
  refused the only address a free comparison could run from (a datacentre),
  both with and without blocking. So media **loads by default**. Measure
  `--block-media` on your own exit before relying on it.
  `--load-media` (or `WEBMOTORS_LOAD_MEDIA=1`) states the default
  explicitly. Neither flag does anything over `--cdp-endpoint`.
- **Every run through a local proxy is metered and capped.**
  `--proxy-budget-mb` (default **10**, `0` = no cap, also
  `WEBMOTORS_PROXY_BUDGET_MB`). Once more than that has gone through the
  proxy:
  - further requests are refused;
  - the shared page loop stops before its next request, and with
    `--concurrency` every worker stops at its next one. Pages not yet
    fetched are recorded as unattempted, and an advert's optional
    market-price request is skipped with those columns left null;
  - the run keeps the rows it has and exits **6** (or **5** with no rows),
    with `stop_reason: proxy_budget_exceeded`. It never carries on past the
    cap.

  The sidecars record `proxy_bytes`, `proxy_budget_bytes` (`null` with no
  cap) and `proxy_budget_exceeded`: in `<out>.meta.json`, and in
  `<out>.latest_attempt.meta.json`, which every metered run writes. The log
  ends with `Proxy traffic: X.X MB of Y MB budget`.

  How the bytes are counted, per engine:
  - **Playwright** sums `request.sizes()` of every finished or failed
    request: request headers + body, response headers + body.
  - **pyppeteer** reads CDP `Network.loadingFinished.encodedDataLength`
    (bytes received, headers included), plus each request's line, headers
    and body from `Network.requestWillBeSent`.
  - **Selenium** reads the same CDP events from chromedriver's performance
    log, after every navigation and API fetch. Only `http(s)` requests and responses that came over the network are counted: Chrome's own `chrome://`, `data:` and `blob:` loads, cache hits and Chrome's error page count nothing.

  The figure is an **estimate of the payload through the tunnel**. TLS, the
  CONNECT exchange and connections the browser opens for itself are not
  visible to any engine, and add a few percent. Measured 2026-10-21 against
  a local stub proxy that counted every byte it carried (a 60 kB page, a
  30 kB stylesheet and a 90 kB script):
  - Playwright was within 0.2%.
  - pyppeteer was within 0.6%.
  - Selenium was within 0.7%.

  A megabyte here is 10^6 bytes. Nothing is metered without a proxy or over
  `--cdp-endpoint`.

## What the 2Captcha products buy here, and when

One key, four separately-billed products:

- **Residential proxies** (`--proxy`) — the thing this site actually needs,
  unless you run from a residential connection of your own. See the table at
  the top for the acceptance rates measured.
- **The Scraping Browser API** (`--cdp-endpoint`) — a remote browser on a
  residential exit, nothing to install; served on every attempt measured.
  One live connection per profile, so no `--concurrency` through it.
- **The Scraper API** (`scraper_api_client.py`) — no local browser at all,
  but its own exits were refused, so on this site it works only with
  `--cdp-url` (a Scraping Browser session), measured at $0.0005 a page.
- **Fingerprints** (`--fingerprint`) — not needed here: the engines' own
  identity was served. Kept for parity with the family.

Captcha solving buys nothing on this site: see the end of the first section.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | done |
| 1 | crash — a bug here |
| 2 | bad usage, including a make, model or state the site did not recognise |
| 3 | blocked: CloudFront (the address) or PerimeterX (the client) |
| 4 | the search matched nothing (nothing is written) |
| 5 | the data never arrived: a timeout, a dead proxy, a proxy that refused the credential or the balance before the run began (`stop_reason: proxy_auth_failed` / `proxy_balance_exhausted`), the proxy budget spent before any row (`proxy_budget_exceeded`), the API gateway refusing a path, the Scraping Browser refusing the connection |
| 6 | partial: some pages came back, a later one did not, or `--proxy-budget-mb` stopped the run (`stop_reason: proxy_budget_exceeded`) |

An advert that is gone (sold, withdrawn) is not a failure: it is listed in
the sidecar's `ads_gone` and the run goes on. See
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Configuration

Credentials go in `.env`, never on a command line (`ps` and your shell
history both see argv). `python3 env_config.py` prints what was picked up
without printing a secret. The variables are `TWOCAPTCHA_KEY`,
`WEBMOTORS_PROXY`, `WEBMOTORS_CDP_ENDPOINT`, `WEBMOTORS_URL` and
`WEBMOTORS_LOAD_MEDIA`; see
[`.env.example`](.env.example).

## Tests

```bash
python3 smoke_test.py
```

Offline, no network, no key, a few seconds. The fixtures are real responses
captured on 2026-09-28 (`tools/capture.py`), cut and scrubbed by
`make_fixtures.py`, which proves each one parses exactly as its original.
CI runs the suite on Python 3.9 and 3.12, once per engine in its own
virtualenv, builds the Docker image, and scans for committed credentials.
The canary runs a car search, a motorcycle search and ad mode weekly (Mondays)
through a residential exit: the `WEBMOTORS_PROXY` or
`WEBMOTORS_CDP_ENDPOINT` secret, because the site refuses the runner's
datacentre address. Without either secret the canary **fails** and names
the missing secret, rather than reporting green for a run that never
contacted the site. A red canary badge may therefore mean that no secret is
set; its summary page says which. Measure the scraper yourself with the
commands under "Run".

## Legal

This reads public pages the site shows every anonymous visitor, at a pace
you set (`--delay`). It sends no lead, message or proposal to anyone, logs
into nothing, and writes no private seller's name or contact details. Check
the site's terms and your local law before you use the data.

## FAQ

### Does Webmotors have a public API?

This repository does not use an official one. It reads the JSON API that
webmotors.com.br's own search and advert pages call, from inside a real
browser: the API reads the filters out of the site's own listing address,
so any search the site builds can be passed with `--url`.

### Is there a Webmotors scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Is it legal to scrape webmotors.com.br?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but webmotors.com.br's terms of use, copyright and
data-protection law differ between countries. The
tool reads pages the site shows every anonymous visitor, logs into nothing,
sends no lead or message to anyone, and writes no private seller's name or
contact details. Keep the request rate low (`--delay`) and do not collect
personal data without a lawful basis.

### Why does Webmotors block headless browsers or datacenter IPs?

Two layers, measured on 2026-09-28. CloudFront refuses every datacentre
address before the site sees the request — curl, headless and headful
Chromium alike — so the address decides. PerimeterX then refuses headless
Chromium's own user agent, which says `HeadlessChrome`, and a user-agent
override that drops the matching client hints; the engines send a plain
Chrome identity with its hints and were served. A refusal is exit 3, never
an empty result.

### How do I run the Webmotors scraper on a server?

Give it a residential exit: a 2Captcha residential proxy in
`WEBMOTORS_PROXY` (Playwright or pyppeteer; Selenium needs a proxy that
authorises by source address), or a Scraping Browser API endpoint in
`WEBMOTORS_CDP_ENDPOINT`. Headless is the default, so no display is needed;
the weekly canary runs that way on a GitHub runner through a proxy. A proxy
run stops at `--proxy-budget-mb` (10 MB by default). Branch on the exit code
and on `status` in the `.meta.json`.

### What fields does the scraper return?

A search row has 41 columns, an advert row 50, both starting with `source`,
`scraped_at`, `url`, `sku`, `title`, `price` and `currency`. A search row
adds make, model, version, both years, `odometer_km`, transmission, body,
colour, doors, engine, horsepower, `attributes` (the seller's ticked
facts), `fipe_pct` (the price against the FIPE table), `good_deal`, seller
type and kind, city and state; an advert adds fuel, optionals, the FIPE code
and value and the site's market-price range. See
[Example output](#example-output).

### How often does it break when webmotors.com.br changes?

A weekly canary runs a car search, a motorcycle search and ad mode through a
residential proxy. It was green on 2026-11-30; on 2026-11-23 PerimeterX
refused the scheduled run and a run by hand the same day was green; from
2026-10-26 to 2026-11-16 it was red because the stored proxy credential was
refused, not because of the site. Fixes are recorded in
[CHANGELOG.md](CHANGELOG.md).

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Zimmo scraper](https://github.com/2scraper/zimmo-scraper) — Zimmo.be sale and rent listings
- [Autotrader scraper](https://github.com/2scraper/autotrader-scraper) — US car listings with VIN, fee-inclusive price, KBB fair…
- [Avito scraper](https://github.com/2scraper/avito-scraper) — Category and search listings, item pages and seller profiles…
- [Craigslist scraper](https://github.com/2scraper/craigslist-scraper) — Result lists and adverts from all 714 areas
- [dubizzle scraper](https://github.com/2scraper/dubizzle-scraper) — UAE classifieds — motors, property, electronics, jobs…
- [Facebook Marketplace scraper](https://github.com/2scraper/facebook-marketplace-scraper) — Marketplace listings by keyword, category, location…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)
