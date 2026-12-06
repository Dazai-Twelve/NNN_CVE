# NNN_CVE — Automated Pentest & CVE Classification Pipeline

ML-driven vulnerability analysis and pentest report generator combining **Nmap**, **Nikto**, and **Nessus** scan parsers with NLP-based CVE/CWE enrichment and multi-format report exports.

## Features
- **Scanner Parsers:** Normalizes outputs from Nmap, Nikto, and Nessus (`pentest_report_generator/parsers/`).
- **CVE Enrichment & NLP Mapping:** Maps scan findings to CVEs (`cve_enrichment.py`, `cve_nlp_mapper.py`, cached in `cve_cache/cve_database.pkl`).
- **Multi-Format Exports:** Generates **PDF**, **HTML**, **CSV**, **XML**, and **JSON** reports (`pentest_report_generator/reports/pdf_generator.py`, `export_formats.py`).

## Project Structure
```text
app.py
pentest_report_generator/
├── data/       # cve_data.json
├── parsers/    # nmap_parser.py, nikto_parser.py, nessus_parser.py
├── reports/    # pdf_generator.py
├── scanners/   # scanner_automation.py
└── utils/      # cve_enrichment.py, cve_nlp_mapper.py, normalizer.py, export_formats.py
```

## Usage
```bash
python app.py
```