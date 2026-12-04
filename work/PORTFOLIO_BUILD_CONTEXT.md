# Portfolio Build Context — Claude Project Bundle (Week 04)

Upload this single file (or the source folders below) into your **Claude Project** so build week has your Identity Kit, Content Map, and Case Studies in one place.

---

## 1. Visual Identity Kit (`identity-kit/`)
- **Archetype:** Swiss Industrial Precision & Rigorous Restraint
- **Typography:** `Space Grotesk` (Headings, weight 600) + `Inter` (Body, weights 400/500)
- **Color Palette:**
  - `#F8F9FA` — Near-White Background
  - `#111215` — Near-Black Text (16.5:1 contrast)
  - `#2B2F38` — Main Structure / Borders / Metadata
  - `#0D52D6` — Calm Accent (Signal Cobalt Blue)
- **Two-Line Style Note:**
  > Fonts: Space Grotesk (headings, 600) & Inter (body, 400/500). Palette: `#F8F9FA` (bg), `#111215` (text), `#2B2F38` (structure), `#0D52D6` (accent).
  > Mood: Swiss industrial precision and rigorous restraint — unadorned structural clarity where the case studies and data stand out without visual competition.
- **Favicon:** `docs/favicon.svg` (monogram "AD" with `#0D52D6` focus node)

---

## 2. The Through-Line & Content Map (`the-through-line/`)
- **One-Line Claim:**
  > "I build decision-support ranking models that turn noisy search telemetry into prioritized content refresh queues for enterprise teams."
- **Primary Conversion Goal:**
  Review the reproducible GitHub codebase (`ameydongre10/flyrank-ml-internship`) and schedule a technical interview/walkthrough.
- **Site Map & Ordered Sections:**
  1. **Home (`/index.html`):** Hero (One-Line Claim) → Lead Case Highlight (Lane 2 Priority Scoring) → Secondary Proof (DuckDB 79M-Row Engine) → Three Engineering Rules → Global CTA Footer.
  2. **Lead Case Study (`/case-studies/content-refresh-scoring.html`):** Problem Frame → Data Contract (`month=2026-03`) → Leakage Trap (`trend_pct`) → Baseline Rule & Clean ML Yield → Ladder CTA.
  3. **Secondary Case Study (`/case-studies/duckdb-warehouse-engine.html`):** Memory Constraints → Partition Pruning & DuckDB SQL Benchmarks → Ladder CTA.
  4. **About & Principles (`/about.html`):** Real Portrait → Applied ML Philosophy → Technical Walkthrough CTA.

---

## 3. Case Study Proof & Curated Assets (`work/` & `curate-images/`)
- **Lead Case Study (Lane 2 — Content Refresh Priority Scoring):**
  - **Dataset:** 30,000 anonymized content items across 32 clients (starter slice) + 79M-row Hugging Face warehouse contract (`month=2026-03` mid-panel window, `month=2026-06` sealed test window).
  - **Leakage Guard (`w03_data_contract.ipynb`):** Excluded `trend_pct`, `trend_direction`, `suggested_action_baseline` so models cannot cheat off label-derived fields.
  - **Week 04 Signal Audit & Baseline (`w04_baseline_score.ipynb`):**
    - Signal 1 (Staleness `freshness_tier`): **MIXED** (`181+` drops to `47.1%` overall at `n=174`, `n=22` on visible pages) — saved the rule from a bad `>=180` cliff.
    - Signal 2 (CTR vs Position `ctr` on visible pages `0 < avg_position <= 20`, `impressions_90d >= 300`): **CONFIRMED** (`72.4%` in Q1 down monotonically to `50.3%` in Q4, `n=13,205`).
    - Single Rule (`visible_low_ctr_opportunity` → `refresh_and_review_ctr`): `Precision@50 = 0.740` full slice (`base = 0.542`), `Precision@50 = 0.700` client-holdout (`base = 0.391`).
  - **Reference ML Pipeline (`outputs/model_report.md`):** Random Forest `Precision@50 = 0.680`, ROC AUC `0.747` on client-holdout.
- **Curated Proof Visuals Ready in Repo:**
  - `work/figures/w04_signal_buckets.png`
  - `curate-images/assets/top_feature_importance.svg`
  - `curate-images/assets/duckdb_terminal_capture.svg`
  - `curate-images/assets/action_mix.svg`
  - `curate-images/assets/architectural_mesh_texture.svg`
  - `curate-images/assets/system_topology_icons.svg`
