<h1 align="center">
  <strong>Communication & Rhetoric Research</strong>
</h1>
<h3 align="center">Rhetoric, argumentation, discourse, and communication research — browsable, reported, and tooled</h3>

### 🔗 Links

- **License**: https://github.com/tobias-weiss-ai-xr/communication-rethorik-research/blob/main/LICENSE
- **CI**: https://github.com/tobias-weiss-ai-xr/communication-rethorik-research/actions/workflows/validate.yml
- **GitHub Pages**: https://tobias-weiss-ai-xr.github.io/communication-rethorik-research/
- **Paper list**: [docs/paper_list.md](docs/paper_list.md) (auto-generated, grouped by taxonomy)

> 🎓 **Topic:** This corpus tracks research on rhetoric and communication:
> rhetorical theory and history, argumentation and persuasion, discourse and
> conversation analysis, political and digital communication, media framing,
> multimodal rhetoric, computational rhetoric, and intercultural, organizational,
> and health communication.

## What you get

| Capability | How |
|------------|-----|
| 📄 **Curated corpus** | `papers.yaml` is the source of truth — one structured entry per paper |
| ✅ **Auto-validation** | `scripts/validate_papers.py` checks schema, duplicates, URL normalization, LaTeX artifacts |
| 🧾 **Auto-generated paper list** | `scripts/generate_readme.py` renders `docs/paper_list.md` grouped by your taxonomy |
| 📊 **Statistics & trends** | `scripts/standard_stats.py` → `statistics.json` (momentum, gaps, bursts, venues, authors) |
| 🔍 **Literature review report** | `scripts/analysis/generate_reports.py` → `docs/research/literature_review.md` + `trends.md` |
| 🧭 **Topic planning** | `tools/topic_planner.py`, `tools/trend_scanner.py`, `tools/landscape_analyzer.py`, `tools/brief_generator.py` |
| 🔎 **New paper discovery** | `scripts/fetch/fetch_new_papers.py` (arXiv), `fetch_other_sources.py` (dblp/crossref/europepmc), `fetch_openalex_bulk.py` |
| 🐙 **GitHub repos discovery** | `scripts/fetch/fetch_github_repos.py` (optional, config-driven via `github_queries` in taxonomy.yaml) |
| 🦊 **GitLab projects discovery** | `scripts/fetch/fetch_gitlab_repos.py` (optional, config-driven via `gitlab_queries` in taxonomy.yaml) |
| 🏠 **Codeberg repos discovery** | `scripts/fetch/fetch_codeberg_repos.py` (optional, config-driven via `codeberg_queries` in taxonomy.yaml) |
| 📰 **News / intelligence digest** | `run_pipeline.py` — RSS/Atom + arXiv + GitHub releases + catalogs (e.g. CISA KEV) → scored, de-duplicated daily digest (`data/latest.md`/`.html`/`.json`) |
| 🖥️ **GitHub Pages site** | `docs/index.html` — searchable, filterable paper browser |
| 🤖 **Agentic workflow** | `AGENTS.md` + `config/taxonomy.yaml` make this repo agent-friendly by design |

## 🚀 Jump-start (5 steps)

```bash
# 0. Easiest: one-command topic bootstrap
export PY=python3.12   # use python3.12 if the default python3 is broken

python3 scripts/setup_new_topic.py --name "Your Research Topic" \
    --short your-topic --desc "Short description" \
    --email research@example.com
#   1. rewrites config/taxonomy.yaml (topic name/short/description/email)
#   2. runs `make bootstrap` to re-stamp README/HTML/CITATION identity
#   3. prints next steps (repo repoint, taxonomy queries, seed corpus)

# ── or manually: ──
# 1. Clone and rename
git clone https://github.com/tobias-weiss-ai-xr/communication-rethorik-research.git my-topic-research
cd my-topic-research
git remote set-url origin https://github.com/tobias-weiss-ai-xr/my-topic-research.git  # repoint to your fork
cd my-topic-research

# 2. Define your topic & taxonomy
#    Edit config/taxonomy.yaml: topic name, categories, subcategories, queries
vim config/taxonomy.yaml
make bootstrap   # rewrite README/HTML/CITATION identity tokens from the topic

# 3. Seed your corpus (start small — 5-10 papers is fine)
#    Either hand-curate papers.yaml, or auto-discover:
python3 scripts/fetch/fetch_new_papers.py --months 12 --dry-run   # preview arXiv hits
python3 scripts/fetch/fetch_new_papers.py --local                 # append to papers.yaml

# 4. Validate + generate
python3 scripts/validate_papers.py
python3 scripts/generate_readme.py
python3 scripts/standard_stats.py
python3 scripts/analysis/generate_reports.py

# 5. Commit & let CI keep it healthy
git add -A && git commit -m "bootstrap corpus for <YOUR TOPIC>"
git push
```

## 📖 How it works

```
config/taxonomy.yaml ──► papers.yaml ──► validate_papers.py
                          │   ▲              │
                          ▼   └── fetch_* ───┘
                   generate_readme.py ──► docs/paper_list.md (auto)
                          │
                          ▼
                  standard_stats.py ──► statistics.json, docs/papers.json,
                                        README.md corpus statistics (auto)
                          │
                          ▼
              analysis/generate_reports.py ──► docs/research/*.md
```

The generated README section (corpus statistics) and the paper list document are
**marker-delimited** (`<!-- BEGIN … -->` … `<!-- END … -->`) and are owned by
the pipeline: `generate_readme.py` regenerates `docs/paper_list.md`
and `standard_stats.py` regenerates the corpus-statistics section on every run. Everything else in the README is user-owned prose
and is left untouched. The paper list now lives in `docs/paper_list.md`; the README only links to it.

- **Never edit the generated README sections by hand** — run the pipeline.
- The **taxonomy lives in one place** (`config/taxonomy.yaml`); every script reads it via `scripts/research_config.py`, which now validates the config up front so mistakes fail loudly.
- **CI (validate.yml)** runs on every push/PR and weekly to discover new papers. The `validate` job re-checks that all generated outputs are fresh (README, statistics, reports), and a `test` job runs the pytest suite.

## 🧪 Local pipeline (all in one)

```bash
make all          # validate → check freshness → generate → test
# …or run the raw steps:
python3 scripts/validate_papers.py && \
python3 scripts/generate_readme.py && \
python3 scripts/standard_stats.py && \
python3 scripts/analysis/generate_reports.py

# Freshness checks (non-destructive; exit 1 if stale) — used by CI
python3 scripts/generate_readme.py --check
python3 scripts/standard_stats.py --check
python3 scripts/analysis/generate_reports.py --check

# Unit tests
python3 -m pytest
```

## 📰 News / Intelligence Digest (`run_pipeline.py`)

A complementary pipeline that ingests **RSS/Atom feeds**, **arXiv queries**,
**GitHub release feeds**, and **structured catalogs** (e.g. CISA KEV), then
classifies + scores each item, de-duplicates against a seen-history, and renders
a daily digest (`data/latest.md`, `data/latest.html`, `data/raw.json`).

```bash
python3 run_pipeline.py --dry-run   # ingest + score only (no writes)
python3 run_pipeline.py              # full run → writes digest + marks seen
python3 run_pipeline.py --top 30     # smaller digest
```

Sources, weights and keyword classification live in `config/sources.yml`.

### Anti-saturation controls

Without guards, static catalogs (CISA KEV's 1,600+ entry list) and full-archive
feeds (Snyk's 1,600+ post history) recycle old items every run, and one
high-volume feed (e.g. a project blog) can crowd out everything else. Three
config knobs in `config/sources.yml` prevent this:

| Knob | Effect |
|------|--------|
| `recent_days` (per source) / `default_recent_days` | Drop items published/added older than N days. Applied to RSS + catalog sources; **opt in only on archive/catalog feeds** — normal blogs already return recent items, so leave the default at `0` to avoid starving low-frequency, high-signal feeds. |
| `max_items` (per source) | Hard cap on raw items kept from one source (e.g. 15 for an archive feed). |
| `max_source_share` (global) | Hard ceiling on how many digest slots a single source may occupy (default `0.40` → no source takes >40% of the digest). |

> Why `default_recent_days: 0`? Only archive/catalog feeds recycle. A blanket
> window would silently drop infrequent but high-signal feeds (e.g. Project
> Zero, which posts monthly). Set `recent_days` explicitly on the feeds that
> need it.

## 🔎 Discovery & utility scripts

Beyond the core pipeline, several scripts remain available for manual / scheduled use:

| Script | What it does |
|---|---|
| `scripts/setup_new_topic.py` | **ONE-COMMAND BOOTSTRAP** — set topic name/short/desc in config/taxonomy.yaml, run make bootstrap, print next steps |
| `scripts/fetch/fetch_new_papers.py` | arXiv discovery; `--create-pr` opens a weekly PR (used by CI) |
| `scripts/fetch/fetch_openalex_bulk.py` | OpenAlex bulk discovery per category (`--months`, `--local`) |
| `scripts/fetch/fetch_other_sources.py` | dblp / crossref / Europe PMC / Semantic Scholar discovery |
| `scripts/fetch/fetch_metadata.py` | backfill authors/abstracts/venues for existing arXiv papers |
| `scripts/fetch/saturate_papers.py` | expand queries & loop arXiv until corpus saturates |
| `scripts/fetch/fetch_github_repos.py` / `fetch_gitlab_repos.py` / `fetch_codeberg_repos.py` | discover topic-relevant code repos → `repos.yaml` |
| `scripts/fetch/search_arxiv_html.py` / `search_arxiv_offline.py` | alternate/ad-hoc arXiv search helpers |
| `scripts/export_bibtex.py` | write `paper/references.bib` from `papers.yaml` |
| `scripts/visualize_statistics.py` | visualise `statistics.json` |

The repo-discovery fetchers share rate-limit/backoff + relevance logic in `scripts/fetch/repos_common.py`.

## 🤖 Agentic workflow (AGENTS.md)

This repo is designed to be driven by coding agents (OpenCode, Claude Code, …):

- **Spec-style guardrails** in `AGENTS.md` — agents know the pipeline, never edit README, always re-validate.
- **One config file** to change → one re-run to verify (low context cost for agents).
- **Auto-validation** gives agents an objective pass/fail signal.
- **Weekly discovery** keeps the corpus fresh without human babysitting.

## 🧰 Agent skills (for literature research)

This repo ships a set of **agent skills** under [`skills/`](skills/) that pack
the hard-won operational knowledge from production `*-research` repos. Coding
agents load the relevant skill before the corresponding task:

| Skill | Path | Covers |
|-------|------|--------|
| **Corpus ingestion** | [`skills/research-corpus-ingestion/SKILL.md`](skills/research-corpus-ingestion/SKILL.md) | Fetch pipeline (arXiv/OpenAlex/other), preview→ingest→validate→regenerate, production gotchas (python3.12, arXiv caps, DBLP failures) |
| **Junk-scan** | [`skills/research-corpus-junk-scan/SKILL.md`](skills/research-corpus-junk-scan/SKILL.md) | Why keyword queries pull off-topic papers, junk categories to drop, safe removal procedure, borderline keep/drop rules |
| **Classification** | [`skills/research-corpus-classify/SKILL.md`](skills/research-corpus-classify/SKILL.md) | Assigning valid category/subcategory from the taxonomy, common traps, verification |

To instantiate a new topic: `python3 scripts/setup_new_topic.py --name "Your Topic"` — see the jump-start above.

<!-- BEGIN CORPUS STATISTICS -->

## 📊 Corpus Statistics

**2106 papers** across **10 categories**.  
Sources: **arXiv** 570 (27%).  
Full paper list: [GitHub Pages site](https://tobias-weiss-ai-xr.github.io/communication-rethorik-research/).

### Top categories

| Category | Papers | Recent | |
|----------|--------|--------|-|
| political-communication | **455** | 274 | ████████████ |
| rhetorical-theory | **372** | 232 | ██████████░░ |
| argumentation | **355** | 236 | █████████░░░ |
| media-communication | **274** | 177 | ███████░░░░░ |
| discourse-analysis | **221** | 109 | ██████░░░░░░ |
| digital-rhetoric | **217** | 134 | ██████░░░░░░ |
| survey | **95** | 54 | ███░░░░░░░░░ |
| multimodal | **88** | 87 | ██░░░░░░░░░░ |
| intercultural | **26** | 16 | █░░░░░░░░░░░ |
| computational | **3** | 1 | █░░░░░░░░░░░ |

### By year

| Year | Papers | |
|------|--------|-|
| 1963 | 1 | █░░░░░░░░░░░ |
| 1980 | 1 | █░░░░░░░░░░░ |
| 1987 | 1 | █░░░░░░░░░░░ |
| 1997 | 3 | █░░░░░░░░░░░ |
| 1999 | 1 | █░░░░░░░░░░░ |
| 2000 | 1 | █░░░░░░░░░░░ |
| 2002 | 2 | █░░░░░░░░░░░ |
| 2004 | 2 | █░░░░░░░░░░░ |
| 2005 | 3 | █░░░░░░░░░░░ |
| 2006 | 2 | █░░░░░░░░░░░ |
| 2008 | 8 | █░░░░░░░░░░░ |
| 2009 | 1 | █░░░░░░░░░░░ |
| 2010 | 1 | █░░░░░░░░░░░ |
| 2011 | 8 | █░░░░░░░░░░░ |
| 2012 | 2 | █░░░░░░░░░░░ |
| 2013 | 1 | █░░░░░░░░░░░ |
| 2014 | 2 | █░░░░░░░░░░░ |
| 2015 | 1 | █░░░░░░░░░░░ |
| 2016 | 2 | █░░░░░░░░░░░ |
| 2017 | 6 | █░░░░░░░░░░░ |
| 2018 | 4 | █░░░░░░░░░░░ |
| 2019 | 3 | █░░░░░░░░░░░ |
| 2020 | 5 | █░░░░░░░░░░░ |
| 2021 | 1 | █░░░░░░░░░░░ |
| 2022 | 1 | █░░░░░░░░░░░ |
| 2023 | 19 | █░░░░░░░░░░░ |
| 2024 | 275 | ███░░░░░░░░░ |
| 2025 | 501 | █████░░░░░░░ |
| 2026 | 1248 | ████████████ |

### Momentum (hottest categories)

| Category | Total | Rate | Recent | Score |
|----------|-------|------|--------|-------|
| Multimodal | 88 | 7.2/mo | 99% | 8699 |
| Argumentation | 355 | 19.7/mo | 66% | 347 |
| Media Communication | 274 | 14.8/mo | 65% | 281 |
| Rhetorical Theory | 372 | 19.3/mo | 62% | 276 |
| Digital Rhetoric | 217 | 11.2/mo | 62% | 273 |
| Political Communication | 455 | 22.8/mo | 60% | 185 |
| Survey | 95 | 4.5/mo | 57% | 182 |
| Discourse Analysis | 221 | 9.1/mo | 49% | 117 |
| Intercultural | 26 | 1.3/mo | 62% | 62 |
| Computational | 3 | 0.1/mo | 33% | 33 |

### Trending keywords

| Keyword | Papers | Burst |
|---------|--------|-------|
| propaganda | 32 | 1.19 |
| misinformation | 62 | 1.18 |
| framing | 235 | 1.11 |
| stance | 160 | 1.1 |
| public sphere | 41 | 1.06 |
| multimodal | 80 | 1.05 |
| narrative | 264 | 1.04 |
| metaphor | 94 | 1.01 |

### Top venues

| Venue | Papers |
|-------|--------|
| Routledge eBooks | 66 |
| Zenodo (CERN European Organization for Nuclear Research) | 48 |
| SSRN Electronic Journal | 31 |
| Oxford University Press eBooks | 14 |
| Springer eBooks | 14 |
| arXiv | 12 |
| MED | 10 |
| Digital Repository (National Repository of Grey Literature) | 10 |
| Intercultural Rhetoric and Professional Communication | 8 |
| Scholarship at UWindsor (University of Windsor) | 8 |

### Research gaps (thinnest cells)

| Cell | Papers |
|------|--------|
| `rhetorical-theory/empirical` | 1 |
| `multimodal/review` | 1 |
| `survey/historical` | 1 |
| `digital-rhetoric/case-study` | 2 |
| `media-communication/case-study` | 3 |

*Generated 2026-12 by `scripts/standard_stats.py`.*

<!-- END CORPUS STATISTICS -->

## 📖 Citation

If you use this corpus in your research, please cite:

```bibtex
@misc{communication-rethorik-research,
  author = {Weiß, Tobias},
  title = {Communication \& Rhetoric Research: Data-Driven Agentic Literature Review},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/tobias-weiss-ai-xr/communication-rethorik-research}
}
```

## 📄 License

MIT — see [LICENSE](LICENSE).
