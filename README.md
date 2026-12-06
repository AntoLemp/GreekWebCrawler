# Greek Website Crawl — Assignment 2 (Part A)

A unified, reproducible pipeline to discover, verify, normalize, and evaluate Greek-language websites across the web.

## Results Summary (`Greek_Website_Crawl.ipynb`)

| Metric | Symbol | Value |
| --- | --- | ---: |
| Random Sample Seed | `seed` | `42` |
| Crawled Unique Root Domains | `N` | **98,780** |
| Random Sample Size | `n` | **300** |
| Verified Passing Sample | `k` | **292** |
| Sample Accuracy | `k / n` | **97.33%** (`0.9733`) |
| Projected Really Greek Domains | `P = N × (k / n)` | **96,145.87** |
| Final Assignment Score | `Score = (0.75 × N + 0.25 × P) × (k / n)` | **95,504.89** |

---

## Repository Structure

```text
GreekWeb/
├── Greek_Website_Crawl.ipynb              # Unified notebook (discovery, checking, crawling, normalization, sampling, plots & report)
├── README.md                              # Project documentation and results summary
├── requirements.txt                       # Python package dependencies
├── .gitignore                             # Excludes virtual environments & >50 MB raw intermediate logs
├── figures/                               # Generated analysis figures (Section 7A)
│   ├── fig1_pipeline_yield.png
│   ├── fig2_tld_distribution.png
│   ├── fig3_greek_share_distribution.png
│   └── fig4_sample_verification.png
└── data/
    ├── common_crawl/                      # Pipeline A: Common Crawl (CC-MAIN-2026-47) + Certificate Transparency
    │   ├── done_shards.txt                # 300 scanned Common Crawl Parquet shards
    │   ├── gr_domains_ct.txt              # 4,227 cached .gr domains from crt.sh
    │   ├── done_domains.txt               # 372,262 probed candidate hostnames & HTTP status logs
    │   └── greek_domains.txt              # 209,044 live hosts with Greek content
    ├── checker/                           # Pipeline B: Strict DNS + HTTP homepage verification (Common Crawl)
    │   ├── domains.csv                    # 209,044 candidate domains
    │   ├── checkpoint_all_results.csv     # Resumable homepage evaluation log (209,044 rows)
    │   └── okay_domains_details.csv       # 111,222 verified Greek hostnames
    ├── crux/                              # Pipeline B: Chrome CrUX database input (optional extension)
    │   └── status_sites.csv               # 578,519 candidate domains from Chrome CrUX
    ├── crawler/                           # Pipeline C: Focused multi-threaded seed & hub crawler
    │   ├── seeds.txt                      # 36 starter Greek seed URLs
    │   ├── hubs.txt                       # 3 directory hubs (Curlie Greece, Curlie /el/, EKT)
    │   └── crawl_out/
    │       ├── greek_sites.csv            # 67,099 accepted sites (65,298 main + 1,801 Greek version)
    │       ├── hubs_done.jsonl            # Hub crawl summaries
    │       └── frontier.txt               # Resumable frontier queue
    ├── final/                             # Stage D: Normalized unique root domains (one domain per line)
    │   ├── greek_domains_final.txt        # Final N = 98,780 unique root domains
    │   └── greek_domains_final_metadata.csv
    └── sample/                            # Stage E: Reproducible random sample & live Section 1 texts
        ├── sample_results.csv             # Verification results for n = 300 sampled domains (seed = 42)
        └── sample_homepage_texts.jsonl    # Extracted visible homepage text for all 300 sampled domains
```

> **Note on Large Raw Logs**: Local intermediate files exceeding 50 MB (`greek_urls.csv` at 1.92 GB and `data/crawler/crawl_out/results.jsonl` at 61 MB) are listed in `.gitignore` so the repository stays lightweight on GitHub.

---

## Methodology Overview

1. **Common Crawl & Certificate Transparency Discovery (Pipeline A)**:
   - Queried **300** `CC-MAIN-2026-47` WARC Parquet index shards using DuckDB (`fetch_status = 200` and `.gr`/`.ελ` TLD or `ell`/`grc` content languages) and merged with `crt.sh` Certificate Transparency logs (`%.gr`, `%.xn--qxam`, `%.cy`).
   - Probed **372,262** candidate hostnames asynchronously, identifying **209,044** live hosts containing Greek text.
2. **Homepage Greek Verification (Pipeline B)**:
   - Checked DNS resolution (`A`/`AAAA` + OS fallback) and downloaded each candidate's homepage to strip `<script>`, `<style>`, and `<noscript>`, extract letter-only words, and check Unicode Greek ranges (`U+0370–03FF` and `U+1F00–1FFF`).
   - **Link-Count Filter Note**: Our batch homepage checker required `total_words > 15`, `link_count >= 1`, and `greek_share >= 0.50`, yielding **111,222** hostnames (**108,888** of which also satisfy the stricter `link_count >= 3` threshold used in the crawler, a difference of **2,334** hostnames). Under Section 1 of the assignment, any non-blank (`>= 1` word) homepage with `>= 50%` Greek share qualifies.
   - The same reusable checker supports Chrome CrUX candidates (`data/crux/status_sites.csv`), and any `data/crux/okay_domains_details_crux.csv` output placed in `data/crux/` is automatically merged when re-running the notebook.
3. **Focused Seed & Hub Crawler (Pipeline C)**:
   - Crawled outward from **36** starter seeds (`seeds.txt`) and **3** Greek directory hubs (`hubs.txt`), respecting `robots.txt` and per-host politeness, probing **170,363** sites and accepting **67,099** hostnames (`65,298` native Greek + `1,801` Greek `/el/` versions).
4. **Root-Domain Normalization & Deduplication (Stage D)**:
   - Applied offline `tldextract` to strip `www.` and all subdomains, remove bare IP addresses, and retain only registered root domains whose own root homepage (`ext.subdomain in ("", "www")`, `match == "main"`) was verified Greek (`95,702` from Common Crawl + `21,731` from Crawler -> **98,780** unique root domains: `77,067` CC-only, `9,326` Crawler-only, `12,387` overlap).
5. **Reproducible Sampling & Live Verification (Stage E)**:
   - Sampled `n = 300` domains using `random.Random(42).sample(final_domains, 300)`, checked `robots.txt` and live homepages at `<= 1 request/sec` per domain, saved all extracted homepage visible texts to `data/sample/sample_homepage_texts.jsonl`, and verified **292 / 300** (`97.33%`) passing Section 1 rules.

---

## Analysis Figures

| Pipeline Funnel & Source Composition | Top 10 TLDs |
| :---: | :---: |
| ![Pipeline Yield](figures/fig1_pipeline_yield.png) | ![TLD Distribution](figures/fig2_tld_distribution.png) |

| Homepage Greek Word Share Distribution | Live Sample Verification (`n = 300`, `seed = 42`) |
| :---: | :---: |
| ![Greek Share Distribution](figures/fig3_greek_share_distribution.png) | ![Sample Verification](figures/fig4_sample_verification.png) |

---

## Running the Notebook

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run `Greek_Website_Crawl.ipynb` (cells default to loading cached crawl/checker artifacts via `RUN_* = False` toggles so normalization, sampling, and plotting run in under a minute; set any `RUN_*` toggle to `True` to resume/re-crawl from scratch).
3. **Updating with Chrome CrUX results**: Place `okay_domains_details_crux.csv` inside `data/crux/` (or set `RUN_CRUX_HOMEPAGE_CHECKER = True` in Section 2) and re-run Sections 4–6 to automatically merge CrUX domains into `data/final/greek_domains_final.txt` and recompute `N`, `P`, and `Score`.
