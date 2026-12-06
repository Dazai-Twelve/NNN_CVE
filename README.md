# 🛡️ NNN_CVE — Automated Pentest, NLP CVE Mapping & Reporting Engine

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

Enterprise penetration testing automation dashboard (`app.py`, v3.0) that orchestrates **Nmap**, **Nikto**, and **Nessus** scans (or ingests existing scan exports), deduplicates and normalizes findings, maps unlinked findings to CVEs via **TF-IDF + cosine similarity**, enriches vulnerabilities against the **NIST NVD v2.0 API**, and exports **PDF / HTML / CSV / XML / JSON** reports.

---

## 🏗️ System Architecture & Data Pipeline

```mermaid
flowchart LR
    subgraph Input["1. Scan Execution or Upload"]
        S1["Nmap (quick / fast / balanced / cve)"]
        S2["Nikto (fast / balanced / thorough)"]
        S3["Nessus (.nessus XML / policy)"]
    end

    subgraph Parse["2. Parsing & Normalization"]
        P["NmapParser / NiktoParser / NessusParser"]
        N["DataNormalizer (dedup by host:port:title)"]
    end

    subgraph Intel["3. CVE Intelligence"]
        NLP["CVENLPMapper (TF-IDF 5k features + Cosine Sim)"]
        NVD["CVEEnrichment (NIST NVD REST v2.0 + CVSS v3.1/v2)"]
        CACHE[("Local NVD JSON / cve_database.pkl")]
    end

    subgraph Output["4. Analytics & Reporting"]
        UI["Streamlit + Plotly Charts"]
        PDF["PDFReportGenerator (ReportLab)"]
        EXP["ExportFormats (HTML / CSV / XML / JSON)"]
        NOTIF["NotificationSystem (Slack / Email)"]
    end

    S1 & S2 & S3 --> P --> N
    N --> NLP
    CACHE --> NLP
    NLP --> NVD
    NVD --> UI & PDF & EXP & NOTIF
```

---

## 🔍 Core Modules (Analyzed from Source)

| Module | File | Implementation Details |
| :--- | :--- | :--- |
| **Web Dashboard** | `app.py` | Streamlit wide-layout UI (`Scan Target` & `Upload Reports` modes), Plotly metrics, real-time command/log streaming |
| **Scanner Runner** | `scanners/scanner_automation.py` | Runs `nmap` (`-F -T5`, `-sV --top-ports 1000`, `-sC`, `--script=vuln` with `vulners.mincvss=5.0`), Nikto, and Nessus |
| **Parsers** | `parsers/{nmap,nikto,nessus}_parser.py` | Extracts host, port, severity, title, description, remediation, and existing CVE IDs |
| **Normalizer** | `utils/normalizer.py` | Sorts by severity (`Critical → Informational`), merges duplicate findings by `host:port:title[:50]`, unions CVE sets |
| **NLP CVE Mapper** | `utils/cve_nlp_mapper.py` | `TfidfVectorizer(max_features=5000, stop_words='english')` + `cosine_similarity` + NLTK `punkt`/`stopwords`; loads `data/cve_data.json` or falls back to NVD API |
| **NVD Enrichment** | `utils/cve_enrichment.py` | Queries `services.nvd.nist.gov/rest/json/cves/2.0` with rate limiting (`0.6s` with API key / `6s` without), extracts CVSS v3.1/v3.0/v2 scores, vectors, and CPE matches |
| **PDF & Exports** | `reports/pdf_generator.py`, `utils/export_formats.py` | ReportLab PDF (Cover, Executive Summary, Summary Table, Findings, Recommendations) + CSV/HTML/JSON/XML |

---

## 📁 Project Structure

```text
NNN_CVE/
├── app.py
├── cve_cache/
│   └── cve_database.pkl
└── pentest_report_generator/
    ├── data/cve_data.json
    ├── parsers/          # nmap_parser.py, nikto_parser.py, nessus_parser.py
    ├── reports/          # pdf_generator.py
    ├── scanners/         # scanner_automation.py
    └── utils/            # normalizer.py, cve_enrichment.py, cve_nlp_mapper.py, export_formats.py, report_summary.py, notification_system.py
```

---

## 🚀 Quick Start

```bash
streamlit run app.py
```

> ⚠️ **Authorized Use Only:** Built for authorized security assessments and lab targets (`scanme.nmap.org`, `testphp.vulnweb.com`).