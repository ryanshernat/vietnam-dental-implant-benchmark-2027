# 2027 Vietnam Dental Implant Pricing, Law 15/2023 Clinic Vetting & Two-Trip Budget Open Benchmark

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25723392.svg)](https://doi.org/10.5281/zenodo.25723392) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

- **Interactive 15-Slide HTML5 Benchmark Deck (GitHub Pages):** https://ryanshernat.github.io/vietnam-dental-implant-benchmark-2027/
- **Permanent DataCite DOI Archive (Zenodo CC-BY-4.0):** https://doi.org/10.5281/zenodo.25723392 (https://zenodo.org/records/25723392)
- **Canonical 2027 Benchmark Report:** https://www.dentallinkvn.com/vietnam-dental-prices-2027-benchmark-report/
- **18-Point Vietnam Law 15/2023 Clinic Vetting Standard:** https://www.dentallinkvn.com/dental-clinic-vietnam-vetting/
- **Dental Link Vietnam (Free Independent Concierge):** https://www.dentallinkvn.com/
- **Ryan Shernat 2027 Research Hub:** https://sites.google.com/view/ryanshernat-dental-2027

# 2027 Vietnam Dental Implant Pricing, Law 15/2023 Clinic Vetting & Two-Trip Budget Benchmark Dataset

**Version:** `2027.1.0` (Q1 2027 Benchmark; data reviewed 25 December 2026; packaged 28 December 2026)  
**Geographic Scope:** Ho Chi Minh City and Hanoi, Vietnam (compared against published home-market benchmarks in Australia, New Zealand, the United States, the United Kingdom, and Canada)  
**Publisher:** Dental Link Vietnam (https://www.dentallinkvn.com/vietnam-dental-prices-2027-benchmark-report/)  
**License:** CC-BY-4.0 (Open for research, journalism, consumer protection, and reuse with attribution)

## 1. Purpose and Neutral Scope

International patients considering dental implants or full-arch restoration in Vietnam face wide price variation, inconsistent quote formats, and unclear statutory verification rules. This open benchmark separates **sourced vetted clinic starting prices** from **unverified market starting guides** and **3D CBCT scan-dependent procedures** so patients, journalists, and researchers do not confuse entry-level implant posts with all-inclusive surgical quotes.

No individual clinic names are listed in this public dataset.

## 2. Included Files

| File | Records | Description |
|---|---:|---|
| `vietnam_dental_prices_2027_global_benchmark.csv` | 7 | Cross-border 2027 price comparison (Vietnam vs AU, NZ, US, UK, CA) with explicit verification status labels. |
| `vietnam_clinic_vetting_18_checks_law15_2023.csv` | 18 | Structured 18-point clinic vetting protocol referencing Vietnam Law 15/2023/QH15, Decree 96/2023/ND-CP, and Circular 16/2018/TT-BYT (8 home-verifiable email checks: 1, 2, 6, 8, 10, 11, 12, 13; 10 local/record/ongoing checks: 3, 4, 5, 7, 9, 14 to 18). |
| `two_trip_implant_budget_components_2027.csv` | 10 | Line-item two-trip planning checklist (Trip 1, 3 to 9 month healing gap, Trip 2, flights, stays, and warranty rules). |
| `en_vn_chairside_dental_terminology_2027.csv` | 20 | Bilingual English-Vietnamese chairside dental terms (full UTF-8 diacritics + ASCII + phonetic guides + written-quote prompts). |
| `vietnam_dental_benchmark_2027_combined.json` | 4 tables | Combined machine-readable JSON bundle with provenance and limitations. |
| `dataset_jsonld.json` | 1 schema | Valid Schema.org `Dataset` JSON-LD (update `contentUrl` / add `identifier` DOI once published on GitHub and Zenodo). |
| `datapackage.json` | 1 manifest | Frictionless Data specification manifest covering all 4 CSVs and the combined JSON bundle. |

## 3. Methodology, Reference Sources & Conflict-of-Interest Disclosure

- **Primary & Reference Sources (reviewed 25 December 2026):**
  - Dental Link Vietnam 2027 Benchmark Hub & Check 14 audited walk-in fee lists: https://www.dentallinkvn.com/vietnam-dental-prices-2027-benchmark-report/
  - Dental Link Vietnam 18-Check Vetting Standard: https://www.dentallinkvn.com/dental-clinic-vietnam-vetting/
  - New Zealand Dental Association (NZDA) 2025 Fee Survey: https://www.nzda.org.nz/
  - Australian Dental Association (ADA) & consumer guidance: https://www.ada.org.au/ and https://www.teeth.org.au/
  - Australian Government Smartraveller overseas medical tourism advisory: https://www.smartraveller.gov.au/
  - Australian Taxation Office (ATO) compassionate release of super guidance: https://www.ato.gov.au/
  - Secondary published market guides referenced in the canonical 2027 benchmark report: Melbourne 2026 All-on-4 fee guide, Pearl US dental cost guide, Finder Australia, and published UK/Canadian private implant ranges.
  - Vietnam statutory references: Law on Medical Examination and Treatment No. 15/2023/QH15, Decree No. 96/2023/ND-CP, and Ministry of Health Circular No. 16/2018/TT-BYT (https://english.luatvietnam.vn/).
- **What is excluded:** Flat prices are intentionally NOT invented for All-on-6, extractions, bone grafting, sinus lifts, or routine cleaning/fillings because honest clinics quote those case by case after a 3D CBCT scan.
- **Commercial Conflict-of-Interest Disclosure:** Dental Link Vietnam operates as a free patient concierge (100% free for patients, same price as booking direct, zero deposits) funded by a fixed equal commission paid by partner clinics after completed treatment. Dental Link is not a dental clinic, provides no clinical diagnosis, and explicitly notes that malpractice/indemnity insurance is NOT part of its 18 checks (patients must request indemnity documentation directly from the treating clinic).

## 4. Suggested Citation

> Williams, J., & Dental Link Vietnam Research Team (2026). *2027 Vietnam Dental Implant Pricing, Law 15/2023 Clinic Vetting, Two-Trip Budget & Bilingual Terminology Benchmark Dataset (Version 2027.1.0)*. Dental Link Vietnam. https://www.dentallinkvn.com/vietnam-dental-prices-2027-benchmark-report/
