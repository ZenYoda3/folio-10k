# Folio — Standalone 10-K Research Reader (FLOP Testnet)

**Live offline edition:** https://zenyoda3.github.io/folio-10k/

Folio is a read-only, single-file web application for searching US annual reports (Form 10-K across 2018–2020 and 2024–2025) by company, CIK, year, or topic, inspecting verbatim Form 10-K passages selected locally afterwards from the source filing, and tracing each record to its FLOP Testnet compute channel and official SEC EDGAR filings.

The static `index.html` runs directly in a browser with no wallet, installation, or backend required (only external FLOPScan and SEC EDGAR links require a network connection).

## How it works

1. **FLOP Testnet inference:** An agent reads unique sections of public US Form 10-K filings across independent FLOP Testnet miners and logs each answer alongside its compute channel ID and model.
2. **Local passage selection:** For this public static edition, Folio selects a verbatim sentence from the normalized source Form 10-K filing for the same CIK and year using the answer's topic and shared words or numbers. **Raw model answers are not published** in this static edition.
3. **On-chain compute traceability:** Each record links to its FLOP Testnet compute channel on FLOPScan (`testnet.flopscan.io/api/compute-channels/<channelId>`) and to the issuer's official SEC EDGAR filings.

## Quick walkthrough (Apple Inc., CIK 0000320193 · 2024 Form 10-K)

Open https://zenyoda3.github.io/folio-10k/ (Apple Inc. loads first), view the **2024 · Debt & cash** entry, and expand **Inference record · Qwen3 14B** (or filter the year dropdown to **2025** to browse 471 issuers including Microsoft, Amazon, Tesla, NVIDIA, Alphabet, and Meta):

- The locally selected passage covers cash equivalents policy in Apple's 2024 Form 10-K (Item 8).
- The linked FLOPScan channel (`0x81eeb4bab83ac6ebe2813d8a8bf12efe7595844936a435fdfd296f5cdb57a250`) settled at block `2,045,373` with `228,074,555` Gₙ across the entire channel.

## Collection benchmark (28 December 2026 — Folio v2)

- **Static public sample:** `500` SEC-verified issuers (`498` with 2024–2025 filings) and `2,112` locally selected verbatim Form 10-K passages (`1,649` from 2025, `333` from 2024, `130` from 2018–2020; `2,105` matched to on-chain settlement blocks).
- **Full collection (2018–2020 and 2024–2025 Form 10-K):** `187,567` retained answers across `8,560` distinct CIKs (`181,755` assigned; `5,812` without a reliable CIK excluded from company search), including `93,751` 2024–2025 answers (`48,345` in 2025 and `45,406` in 2024).
- **Local numeric check:** `421,875` of `445,483` checked numeric strings (≥3 digits) appeared in the supplied filing text (`94.7%`).
- **Matched settled channels:** `882` settled channels totaling `209,735,900,494` Gₙ across `10,084.00` test FLOP of escrow (`20,798,878` Gₙ / test FLOP, excluding transaction fees) across `143` settled seller accounts (`144` miner IDs in the library; `0` self-dealing matches).
- **Model mix (retained answers):** Qwen3 14B (`178,479`), Qwen2.5 14B Instruct (`7,252`), Qwen3 4B (`1,331`), Qwen3 32B FP8 (`505`).

## Important limits

- **Compute vs. truth:** On-chain FLOP settlement records verified computation; it does not certify the truth of a summary or text. Verify any claim directly against the issuer's official SEC EDGAR filing.
- **Numeric check scope:** The `94.7%` numeric figure check includes years and substring matches and does not verify attribution or factual accuracy.
- **Company labels:** All `500` company names in this static sample are matched by CIK against **current** SEC EDGAR issuer names (`company_tickers.json`), so a company renamed since 2018–2020 appears under its current name; always confirm by CIK.
- **Explorer retention:** FLOP Testnet compacts closed channels after roughly 14 days, so older FLOPScan channel links can expire (e.g. around 10 January 2027 for channels settled on 27 December 2026); the settlement block and aggregate Gₙ remain recorded in the static snapshot.

## Sources & license

- Static viewer packaging is licensed under the [Apache License 2.0](LICENSE).
- Filing excerpts are derived from **EDGAR-CORPUS** (Loukas et al., 2021; Apache-2.0, 2018–2020) and public **SEC EDGAR** Form 10-K filings (2024–2025). See [NOTICE](NOTICE) for full attribution and disclaimers.
