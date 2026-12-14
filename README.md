# DNS and WHOIS Information Gathering

Cyber Analytics Project 1 by Priyanshu Gupta, ABES Engineering College.

This project examines the public DNS and registration records of `priyanshugupta.com`. The report organizes the observed records, compares DNS and registry nameservers, and explains which queries returned no answer. The investigation was recorded on 15 December 2026 IST.

## Files

- `report/Project_1_DNS_WHOIS_Submission_Priyanshu_Gupta.pdf` — the project report with results and screenshots.
- `evidence/manifest.json` — DNS questions, source URLs, observation times, and saved filenames.
- `evidence/*.json` — raw DNS and Verisign registry RDAP responses.
- `evidence/*.jpg` — five screenshots of lookup responses used in the report.
- `src/investigate.py` — a standard-library script to collect a new set of responses or summarize saved evidence.

The report's registration details come from the Verisign `.com` registry RDAP response. The screenshots and JSON files preserve the observed results; current DNS responses may differ.

## Reproduce the analysis

Python 3 is sufficient; no package installation is required.

```bash
python3 src/investigate.py analyze --evidence evidence
```

To make a new, separately timestamped collection for the same domain:

```bash
python3 src/investigate.py collect --domain priyanshugupta.com --out evidence/local-run
python3 src/investigate.py analyze --evidence evidence/local-run
```

The collection command also attempts installed `dig` and `whois` utilities and saves their exit codes and output. The submitted observations use the DNS and RDAP JSON in `evidence/`; direct utility attempts did not return usable responses.

## Sources

- [Google Public DNS JSON API](https://developers.google.com/speed/public-dns/docs/doh/json)
- [Verisign registry RDAP response](https://rdap.verisign.com/com/v1/domain/priyanshugupta.com)
- [ICANN registration lookup](https://lookup.icann.org/en)
