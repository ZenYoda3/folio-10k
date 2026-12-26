# Folio — Standalone 10-K Research Reader (FLOP Testnet)

**Live offline edition:** https://zenyoda3.github.io/folio-10k/

Folio is a read-only, single-file web application for searching historical US annual reports (Form 10-K) by company, CIK, year, or topic, inspecting verbatim Form 10-K passages selected locally afterwards from the source filing, and tracing each record to its FLOP Testnet compute channel and official SEC EDGAR filings.

The static `index.html` runs directly in a browser with no wallet, installation, or backend required (only external FLOPScan and SEC EDGAR links require a network connection).

## How it works

1. **FLOP Testnet inference:** An agent reads unique sections of historical US Form 10-K filings across independent FLOP Testnet miners and logs each answer alongside its compute channel ID and model.
2. **Local passage selection:** For this public static edition, Folio selects a verbatim sentence from the normalized source Form 10-K filing for the same CIK and year using the answer's topic and shared words or numbers. **Raw model answers are not published** in this static edition.
3. **On-chain compute traceability:** Each record links to its FLOP Testnet compute channel on FLOPScan (`testnet.flopscan.io/api/compute-channels/<channelId>`) and to the issuer's official SEC EDGAR filings.

## Quick walkthrough (Apple Inc., CIK 0000320193)

Open https://zenyoda3.github.io/folio-10k/ (Apple Inc. loads first), view the **2020 · Risk factors** entry, and expand **Inference record · Qwen3 14B**:

- The locally selected passage concerns foreign currency exchange and interest rate hedges in Apple's 2020 Form 10-K.
- The linked FLOPScan channel (`0x329fdb9be61d1a68f9422b1a9f0543831360d8e865269d08dc9c272dddf1844f`) settled at block `1,942,726` with `237,397,070` Gₙ across the entire channel.

## Collection benchmark (26 December 2026)

- **Static public sample:** `500` SEC-verified issuers and `1,917` locally selected verbatim Form 10-K passages (`1,727` matched to on-chain settlement blocks).
- **Full private collection (2018–2020 Form 10-K):** `87,629` retained answers across `7,041` distinct CIKs (`81,817` assigned; `5,812` without a reliable CIK excluded from company search).
- **Local numeric check:** `182,855` of `188,333` checked numeric strings (≥3 digits) appeared in the supplied filing text (`97.1%`).
- **Matched settled channels:** `249` settled channels totaling `57,957,945,850` Gₙ across `2,801.20` test FLOP of escrow (`20,690,435` Gₙ / test FLOP, excluding transaction fees) across `49` settled seller accounts (`57` miner IDs in the library).
- **Model mix (retained answers):** Qwen3 14B (`81,239`), Qwen2.5 14B Instruct (`6,099`), Qwen3 32B FP8 (`291`).

## Important limits

- **Compute vs. truth:** On-chain FLOP settlement records verified computation; it does not certify the truth of a summary or text. Verify any claim directly against the issuer's official SEC EDGAR filing.
- **Numeric check scope:** The `97.1%` numeric figure check includes years and substring matches and does not verify attribution or factual accuracy.
- **Company labels:** All `500` company names in this static sample are matched by CIK against **current** SEC EDGAR issuer names (`company_tickers.json`), so a company renamed since 2018–2020 appears under its current name; always confirm by CIK.
- **Explorer retention:** FLOP Testnet compacts closed channels after roughly 14 days, so older FLOPScan channel links can expire (e.g. around 8 January 2027 for channels settled on 25 December 2026); the settlement block and aggregate Gₙ remain recorded in the static snapshot.

## Sources & license

- Static viewer packaging is licensed under the [Apache License 2.0](LICENSE).
- Filing excerpts are derived from **EDGAR-CORPUS** (Loukas et al., 2021; Apache-2.0) and public **SEC EDGAR** Form 10-K filings. See [NOTICE](NOTICE) for full attribution and disclaimers.
