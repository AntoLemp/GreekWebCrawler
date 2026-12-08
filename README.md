# Greek Website Crawl — Assignment 2 (Part A)

A unified, reproducible pipeline to discover, verify, normalize, and evaluate Greek-language websites across the web.

## Results Summary (`Greek_Website_Crawl.ipynb`)

| Metric | Symbol | Value |
| --- | --- | ---: |
| Random Sample Seed | `seed` | `42` |
| Crawled Unique Root Domains | `N` | **171,068** |
| Random Sample Size | `n` | **300** |
| Verified Passing Sample | `k` | **296** |
| Sample Accuracy | `k / n` | **98.67%** (`0.9867`) |
| Projected Really Greek Domains | `P = N × (k / n)` | **168,787.09** |
| Final Assignment Score | `Score = (0.75 × N + 0.25 × P) × (k / n)` | **168,224.47** |

---

## Repository Structure

```text
GreekWeb/
├── Greek_Website_Crawl.ipynb              # Unified notebook (discovery, checking, crawling, normalization, sampling, plots & report)
├── report.tex                             # LaTeX source for the <= 3-page PDF report
├── report.pdf                             # Compiled PDF report
├── README.md                              # Project documentation and results summary
├── requirements.txt                       # Python package dependencies
├── .gitignore                             # Excludes virtual environments & >50 MB raw intermediate logs
├── figures/                               # Generated analysis figures (Section 7A)
│   ├── fig1_pipeline_yield.png
│   ├── fig2_tld_distribution.png
│   ├── fig3_greek_share_distribution.png
│   ├── fig4_sample_verification.png
│   └── fig5_gr_low_greek_share.png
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
    ├── crux/                              # Pipeline B: Combined Chrome CrUX (142,530) + GitHub RTP-LX (435,989)
    │   ├── status_sites.csv               # 578,519 combined candidate domains
    │   ├── checkpoint_all_results_crux.csv # Complete homepage evaluation log (578,519 rows)
    │   └── okay_domains_details_crux.csv  # 174,756 verified Greek hostnames
    ├── crawler/                           # Pipeline C: Focused multi-threaded seed & hub crawler
    │   ├── seeds.txt                      # 36 starter Greek seed URLs
    │   ├── hubs.txt                       # 3 directory hubs (Curlie Greece, Curlie /el/, EKT)
    │   └── crawl_out/
    │       ├── greek_sites.csv            # 67,099 accepted sites (65,298 main + 1,801 Greek version)
    │       ├── hubs_done.jsonl            # Hub crawl summaries
    │       └── frontier.txt               # Resumable frontier queue
    ├── final/                             # Stage D: Normalized unique root domains (one domain per line)
    │   ├── greek_domains_final.txt        # Final N = 171,068 unique root domains
    │   └── greek_domains_final_metadata.csv
    └── sample/                            # Stage E: Reproducible random sample & live Section 1 texts
        ├── sample_results.csv             # Verification results for n = 300 sampled domains (seed = 42)
        └── sample_homepage_texts.jsonl    # Extracted visible homepage text for all 300 sampled domains
```

> **Note on Large Raw Logs**: Local intermediate files exceeding 50 MB (`data/common_crawl/greek_urls.csv` at 1.92 GB and `data/crawler/crawl_out/results.jsonl` at 61 MB) are listed in `.gitignore` so the repository stays lightweight on GitHub.

---

## Methodology Overview

1. **Common Crawl & Certificate Transparency Discovery (Pipeline A)**:
   - Queried **300** `CC-MAIN-2026-47` WARC Parquet index shards using DuckDB (`fetch_status = 200` and `.gr`/`.ελ` TLD or `ell`/`grc` content languages) and merged with `crt.sh` Certificate Transparency logs (`%.gr`, `%.xn--qxam`, `%.cy`).
   - Probed **372,262** candidate hostnames asynchronously, identifying **209,044** live hosts containing Greek text.
2. **Homepage Greek Verification (Pipeline B — Common Crawl & Chrome CrUX + GitHub RTP-LX)**:
   - Checked DNS resolution (`A`/`AAAA` + OS fallback) and downloaded each candidate's homepage to strip `<script>`, `<style>`, and `<noscript>`, extract letter-only words, and check Unicode Greek ranges (`U+0370–03FF` and `U+1F00–1FFF`).
   - **Combined CrUX + RTP-LX Input**: `data/crux/status_sites.csv` (`578,519` sites) combines **Chrome CrUX (`142,530`)** and **GitHub RTP-LX (`435,989`)** prior to homepage verification; therefore, `174,756` `OK_GREEK` represents their combined verified total rather than separate per-source pass counts.
   - **Link-Count Filter Note (`>= 1` vs. `>= 3` links)**: Our batch homepage checker required `total_words > 15`, `link_count >= 1`, and `greek_share >= 0.50`:
     - **Common Crawl** (`209,044` checked): **111,222** (`>= 1` link) vs. **108,888** (`>= 3` links) — a difference of **2,334** hostnames.
     - **Chrome CrUX + GitHub RTP-LX** (`578,519` checked): **174,756** (`>= 1` link) vs. **170,517** (`>= 3` links) — a difference of **4,239** hostnames.
     - Under Section 1 of the assignment, any non-blank (`>= 1` word) homepage with `>= 50%` Greek share qualifies, so all verified `OK_GREEK` domains remain eligible.
   - **Excluded `.gr`/`.ελ` Domains**: Out of `459,574` `.gr`/`.xn--qxam` sites in the CrUX + RTP-LX checkpoint (`243,288` live non-empty), **80,229** (`33.0%` of live non-empty `.gr`) failed due to `< 50%` Greek share—including `52,978` with `0%` Greek words and `5,094` borderline sites (`40–50%` Greek).
3. **Focused Seed & Hub Crawler (Pipeline C)**:
   - Crawled outward from **36** starter seeds (`seeds.txt`) and **3** Greek directory hubs (`hubs.txt`), respecting `robots.txt` and per-host politeness, probing **170,363** sites and accepting **67,099** hostnames (`65,298` native Greek + `1,801` Greek `/el/` versions).
4. **Root-Domain Normalization & Deduplication (Stage D)**:
   - Applied offline `tldextract` to strip `www.` and all subdomains, remove bare IP addresses, and retain only registered root domains whose own root homepage (`ext.subdomain in ("", "www")`, `match == "main"`) was verified Greek:
     - **Common Crawl**: `89,454` unique root domains (`30,561` CC-only)
     - **Chrome CrUX + GitHub RTP-LX**: `134,580` unique root domains (`72,288` CrUX+RTP-LX-only)
     - **Focused Crawler**: `21,713` unique root domains (`3,072` Crawler-only)
     - **Multi-Source Overlap**: `65,147` in 2+ sources (`9,532` in all 3) -> **171,068** total unique root domains (`N`).
5. **Reproducible Sampling & Live Verification (Stage E)**:
   - Sampled `n = 300` domains using `random.Random(42).sample(final_domains, 300)`, checked `robots.txt` and live homepages at `<= 1 request/sec` per domain, saved all extracted homepage visible texts to `data/sample/sample_homepage_texts.jsonl`, and verified **296 / 300** (`98.67%`) passing Section 1 rules.

---

## Analysis Figures

| Pipeline Funnel & Source Composition | Top 10 TLDs |
| :---: | :---: |
| ![Pipeline Yield](figures/fig1_pipeline_yield.png) | ![TLD Distribution](figures/fig2_tld_distribution.png) |

| Homepage Greek Word Share Distribution | Live Sample Verification (`n = 300`, `seed = 42`) |
| :---: | :---: |
| ![Greek Share Distribution](figures/fig3_greek_share_distribution.png) | ![Sample Verification](figures/fig4_sample_verification.png) |

| Excluded `.gr` / `.ελ` Domains (`FAIL (low greek share)`) |
| :---: |
| ![Excluded .gr Domains](figures/fig5_gr_low_greek_share.png) |

---

## Running the Notebook

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run `Greek_Website_Crawl.ipynb` (cells default to loading cached crawl/checker artifacts via `RUN_* = False` toggles so normalization, sampling, and plotting run cleanly; set any `RUN_*` toggle to `True` to resume or re-crawl from scratch).
