# ragebar

**The search bar that rages while it retrieves.**

Zero dependencies. No build step. No framework. Attach it to any `<input>` and
that input becomes a live retrieval surface: results as you type, and a meter
driven by the search itself.

The rage is not decoration — it is a readout of retrieval:

| signal | what drives it |
|---|---|
| meter climbs | your typing speed, while you are still asking |
| meter surges | how many results the corpus actually returned |
| meter goes red | the corpus returned nothing — *"nothing. the engine is furious."* |

Live on every page of [rage.pythai.net](https://rage.pythai.net) — press the
magnifier, top right.

---

## Where RAGE actually lives

Retrieval Augmented Generation is a pattern. **RAGE — the Retrieval Augmented
Generative Engine — is the engine that runs it**, and the most innovative
deployment of it is not in this repository or any other single one. It is inside
**[mindX](https://mindx.pythai.net)**, in the **pgvectorscale** store.

That deployment is worth stating precisely, because the numbers are measured
rather than claimed:

- **pgvectorscale 0.9.0** on PostgreSQL, with a **StreamingDiskANN** index over
  the cosine space — approximate nearest-neighbour search that stays fast as the
  corpus grows, which is the operation everything else depends on.
- **48,472 embedded chunks** across ~40,000 documents, embedded with
  **bge-m3 at 1024 dimensions** through local Ollama — no embedding provider, no
  per-token bill, and no third party sees the corpus.
- Retrieval that **excludes gated material in SQL, not after the fact**. Filter
  afterwards and private chunks still consume slots inside the top-k, silently
  displacing the public results that should have been returned. Nothing leaks,
  but the answer quietly gets worse and nothing logs it.
- The numbers and the meanings live in **separate databases on one cluster**: an
  append-heavy relational store for prices and time series, pgvectorscale for
  what those numbers mean. A price wants exactness; a chain wants proximity.
  ([the long version](https://rage.pythai.net/chainmarketcap-two-stores/))

A version of the engine also runs the board at
**[deltaverse.pythai.net/chainmarketcap.html](https://deltaverse.pythai.net/chainmarketcap.html)**,
where retrieval is the whole product: 2,510 chains reconciled across CoinGecko,
CoinMarketCap, `chainid.network` and the RPC endpoints themselves, with each
source allowed to disagree in the open rather than being averaged into a single
confident number. Its own documentation is embedded back into the pgvectorscale
store, so the board is both a retrieval surface and part of the corpus.

The ragebar is the smallest possible front door to that idea: *retrieval first,
generation second.* That is what the R and the G in RAGE are for.

---

## The GATERAGE lineage

**gaterage is the ragegate** — the way in. The org carries three kinds of
repository, and they should not be read as equals:

**The engine and its variants** — [RAGE](https://github.com/GATERAGE/RAGE)
(the engine itself, GPL-3.0) · [deeprage](https://github.com/GATERAGE/deeprage)
(multi-model MVP, local + API) ·
[deepragetemplate](https://github.com/GATERAGE/deepragetemplate) (the template
others start from) · [DeepSeekRAGE](https://github.com/GATERAGE/DeepSeekRAGE)
(DeepSeek + streaming) · [ragemini2](https://github.com/GATERAGE/ragemini2)
(Gemini) · [RAGEmini](https://github.com/GATERAGE/RAGEmini)

**The cognitive corners** — [aGLM](https://github.com/GATERAGE/aglm), the
Autonomous General Learning Model, extrapolated from `automindx` ·
[mastermind](https://github.com/GATERAGE/mastermind), strategic orchestration,
directive → plan → execute ·
[neuralnet](https://github.com/GATERAGE/neuralnet), RAGE integrated with a mini
production transformer · [RAGEnet](https://github.com/GATERAGE/RAGEnet) ·
[drage](https://github.com/GATERAGE/drage), dynamic self-prompting from
`agency.txt`

**The surfaces** — [rageminibar](https://github.com/GATERAGE/rageminibar)
(modular Streamlit menus) · [RAGE-ui](https://github.com/GATERAGE/RAGE-ui) ·
and this repository.

The rest of the org is forks, and they are honest about what they are: study
material. Of 73 repositories, 13 are original and another 17 are forked *within
our own orgs* (`pythaiml`, `augml`, `DeltaVML`, `UIUXt`) — so GitHub's fork
badge undercounts the work considerably. The remaining 43 are external.

The clearest map of how this came to be is
[github.com/professor-codephreak](https://github.com/professor-codephreak); the
narrative is told properly in the articles on
[rage.pythai.net](https://rage.pythai.net).

---

## Use it

```html
<link rel="stylesheet" href="src/ragebar.css">
<input id="q" class="ragebar-input" type="search" placeholder="search...">
<script src="src/ragebar.js"></script>
<script>Ragebar.attach(document.getElementById('q'));</script>
```

Corpus-agnostic — the WordPress REST search API is only the default:

```js
Ragebar.attach(input, {
  endpoint: '/my/search?q=',                 // ? or & terminated
  parse:    (json) => json.hits.map(h => ({ title: h.name, url: h.href })),
  total:    (headers) => headers.get('X-Total-Count'),
  minChars: 2, debounce: 260
});
```

`Ragebar.attach()` returns `{ input, search, el }`, or `null` if that input was
already attached.

### WordPress

`wordpress/ragebar-widget.html` is the deployed drop-in: paste it into a
**Custom HTML widget** in any always-rendered sidebar and it upgrades the
theme's existing header search in place. v1.1.0: the canvas sleeps when idle,
repeated queries answer from a 5-minute in-page cache, arrow keys walk the
results and Esc comes back, `/` opens the search from anywhere, and a link
reaches every result past the first eight. The search request is unchanged.

`wordpress/ragebar-atlas-widget.html` is the atlas (rage.pythai.net footer
widget `custom_html-7`). v2.0.0 has **no chooser**: instead of hiding behind
a "rage" item in the header menu, the atlas is docked at the top of the
content, open on the home page and folded to its head elsewhere; the header
menu's links move into its foot. Data: `deltaverse.pythai.net/audio/atlas.json`.

Both are tested offline in a DOM against recorded search answers:
`JSDOM=/path/to/node_modules/jsdom node --test tests/wordpress-widgets.test.mjs`
(jsdom is not a dependency; without it the suite skips). `tools/verify-rage-live.sh`
checks the live site with curl after a deploy.

Two traps, learned the hard way:

- **`wpautop` destroys `<script>` in post/page content.** Blank lines inside a
  script become `</p><p>` — a syntax error — and HTML inside JS strings gets
  rewritten. Custom HTML *widgets* are not filtered this way. That is why the
  library builds every node with `createElement` and never with `innerHTML`.
- **`POST /wp/v2/widgets` ignores the `sidebar` field**, leaving the widget in
  `wp_inactive_widgets`. Assign it with `POST /wp/v2/sidebars/<id>` — which
  *blanks the content* — then write the content again. Three calls, in that order.

## RAGE search: the standard, the menu, the plugin

RAGE searches with several optimized algorithms at once and fuses them by rank. That is now written down as a
standard, **[RAGESEARCH.md](RAGESEARCH.md)** (ragesearch/1), with a stdlib reference implementation,
[`python/ragesearch.py`](python/ragesearch.py), and conformance tests (`python3 tests/ragesearch.test.py [copy]`).

| leg | algorithm |
|---|---|
| `bm25` | words: BM25 over full text (k1 1.2, b 0.75, the Savante/browseML formula) |
| `dense` | meaning: the store's own embedding model, nearest neighbours by cosine (mindX: pgvectorscale StreamingDiskANN) |
| `atlas` | the phrase in a title, excerpt or tag of the site's atlas |
| `wp` | WordPress's own search, fused in the visitor's browser |
| `es` | Elasticsearch's BM25 over the service's own index (sAGI) |

Reciprocal rank fusion, k = 60. Every leg reports `ok`, `ms`, `n` or why not; a slow leg (meaning, while the query
is embedded) says `pending` and folds in when it lands.

- **On rage.pythai.net**: the header menu's first item, **rage**, has two modes, remembered per visitor:
  **atlas** (the default, the menu as it was) and **ragebar** (RAGE search). Source:
  [`wordpress/rage-menu-widget.html`](wordpress/rage-menu-widget.html) (footer widget `custom_html-7`, v1.1.0).
  The service behind it is mindX's `ragesearch` (`https://deltaverse.pythai.net/ragesearch/search`, `/health`).
- **RAGE retrieves RAGE**: `corpus=self` searches RAGE's own docs ([`docs/`](docs/README.md)) and its own code and
  standard; `corpus=all` adds them to the articles ("+ RAGE's own docs" in the menu).
- **The WordPress plugin**: [`wordpress/plugin/rage/`](wordpress/plugin/rage/) — the same menu with Settings → RAGE
  (opening mode, search service, atlas). Built from the widget by `node tools/build-plugin.mjs` (assets + `rage.zip`
  + sha256), tested by `tests/plugin_test.php` (docker php) and `tests/rage-menu-widget.test.mjs` (jsdom).
- **bankML** searches itself the same way: `sAGI/selfsearch.py` over its code, logs, personas, `.memory`,
  `.history` and gitmind ledgers.

- **Any ragesearch/1 service** (immersive field 1.4.0, `wordpress/ragebar-immersive.html`): the field reads the
  service's `/health` and offers what it says: its corpora (`documents`), its legs (`legs`, an Elasticsearch leg
  `es` among them) and its modes (`modes`). With `agent` it shows a **search · agent** switch; agent mode asks once
  with `mode=agent` and shows the agent's answer (as text, never markup) and its steps above the results. A service
  that does not say (mindX's) keeps the classic corpora and legs. `RAGEBAR.atlas=false` and `deltaverse=false` stop
  the field fetching the atlas and the DeltaVerse count, so it talks to its own service only. First host:
  [sAGI](https://github.com/AgenticPlace/sAGI-public) (`python -m rage serve`, or `/ragesearch` in sAGI's page). The
  WordPress plugin's bundled copy is still 1.3.7 until it is rebuilt with `tools/build-plugin.mjs`.
- **Sealed** (1.4.1, `RAGEBAR.sealed=true`): the field reaches no host but its page's origin and its own service.
  Every remote import (faicey, faice, three.js, voaicey), the DeltaVerse count and checks, LUVping, the built-in
  personas fetched from GitHub, the atlas, WordPress and the browser's dictation are off, and each control says
  so when clicked. Result links are kept only when they are http(s) or on the same site.
- **Skins** (1.4.2): `RAGEBAR.skin`, `brand` and `placeholder`. The field's colours are CSS variables
  (`--ri-g-rgb`, `--ri-soft`, `--ri-glass-rgb` and others), so a skin is a small stylesheet loaded after the field's own
  style. With no skin the default look is unchanged (its resolved colours were checked equal to 1.4.1's).
  [`skins/sagi.css`](skins/sagi.css) dresses the field as sAGI's console: indigo, cyan, near-black glass.
- **The deep palette** (1.4.3, the menu too): navy-teal glass (`#091d2d`), bright jade (`#45f0a6`), gold (`#ffc857`) and
  a 3px border (`--ri-edge`, `--ri-edge-rgb`) with a dark ring (`--ri-ring-rgb`) and a hairline outside it. The border's
  contrast on the panel went from 1.6:1 to 6.6:1. The bar at rest (`#ragebar-input`, `#head-search-input`) is styled the
  same. Colours only: no behaviour changed.
- **The microphone moves the ground** (1.4.4): while 👂 is on, the field announces the sound as `dv:sound`
  `{level, peak, bands[4], active}` about 30 times a second (numbers only; the sound stays in the browser). DeltaVerse's
  RAGE substrate (deltaverse.pythai.net/rage) answers it: the star field breathes with the bass, each retrieval arm
  glows with its band, a ring opens at the centre with the voice, and loud peaks throw sparks.

`wordpress/ragebar-atlas-widget.html` (v2.0.0, the atlas docked into the page) is a design that was never deployed.

## Watch a model: ragewatch

The same meter, pointed at a leaderboard instead of a corpus. It follows
[MiMo-V2.6-Pro](https://benchlm.ai/models/mimo-v2-6-pro), at the time of writing
the top open-weight model on [BenchLM.ai](https://benchlm.ai) (75.5/100, #11 of
208 overall). It also follows two repos on the Hub:
[XiaomiMiMo/MiMo-V2.6-Pro-RL](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL)
and a pointer fork,
[Gregory-L/MiMo-V2.6-Pro-RL](https://huggingface.co/Gregory-L/MiMo-V2.6-Pro-RL), which
carries the config, code and tokenizer at a pinned upstream commit, without the
~600 GB of weights.

| signal | what drives it |
|---|---|
| meter width | the BenchLM score out of 100, with its 90% interval shaded behind it |
| card surges | the snapshot moved since this viewer last looked |
| card goes red | the last move was a loss (score down, rank number up), or a watched repo is missing from the Hub |

It comes in two parts, because benchlm.ai publishes its rankings as open JSON
but sends no CORS headers, so a browser cannot read them from another origin:

- **`tools/benchwatch.mjs`** (Node 18+, zero dependencies) reads
  `benchlm.ai/data/models.json` with `If-None-Match` and the Hub API, then writes
  `data/benchwatch.json` plus one line per moved field to
  `data/benchwatch-history.jsonl`. When nothing moved it writes nothing.
  `.github/workflows/benchwatch.yml` runs it every six hours and commits only
  when something changed.
- **`src/ragewatch.js`** renders the snapshot. By default it reads the committed
  copy from `raw.githubusercontent.com`, which serves it with CORS open.

```html
<link rel="stylesheet" href="src/ragebar.css">
<div id="watch"></div>
<script src="src/ragewatch.js"></script>
<script>Ragebar.watch(document.getElementById('watch'), { slug: 'mimo-v2-6-pro' });</script>
```

To follow another model, add it to `benchwatch.json`. The `benchlm` value is the
slug from the model's URL on benchlm.ai, and `hf` lists any repos to track with
it. `watch.html` is the demo.

The BenchLM data is **CC BY-NC 4.0, not Apache-2.0**: non-commercial use with the
credit *Data from BenchLM.ai* and a link. The card prints that credit, and
`data/README.md` says the same.

## Design notes

- **30fps cap, `requestAnimationFrame`, rage decays** — the canvas is cheap and
  idles at nothing: the frame loop stops when the rage has decayed (v1.1.0).
- **Stale answers lose.** Every search takes a sequence number and aborts the
  previous request; a slow reply for an old query can never overwrite a fast one.
- **`prefers-reduced-motion`** removes the canvas entirely; the bar stays fully
  functional.
- **Accessible**: `role="status"` + `aria-live="polite"` on the readout, the
  canvas is `aria-hidden`, results are real links.

## Licence

Apache-2.0.
