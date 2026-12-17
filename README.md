# Meridian Outfitters — Social-Engineering Engagement

> An authorized, 10-day social-engineering engagement against **Meridian Outfitters**, a *fabricated* target company running in a sealed, offline lab. Loopback only. No real person, company, mailbox or network was ever involved.

## 📄 Files in this repository

This repository intentionally contains only two things: the step-by-step explanation of the project and the final project PDF. Raw OSINT outputs, screenshots, terminal logs and per-day evidence files are **not** published here.

| File | What it contains |
|---|---|
| [`STEP-BY-STEP.md`](STEP-BY-STEP.md) | **The guided tour** — Day 1 → Day 10, step by step: goal of each day, the commands that were run, and what each step produced |
| [`Meridian-Final-Project.pdf`](Meridian-Final-Project.pdf) | The final project submission document |

## 🚶 Start here

1. Read [`STEP-BY-STEP.md`](STEP-BY-STEP.md) for the full Day 1 → Day 10 process.
2. Open [`Meridian-Final-Project.pdf`](Meridian-Final-Project.pdf) for the final project report.

---

## Headline results

| Result | Value |
|---|---|
| Winning lure | **Lure A (finance/payroll)** |
| Submit rate, Lure A vs Lure B | **21.67% vs 6.67%** (15.00 pp difference) |
| Two-proportion z-test | **z = 2.3561, p = 0.0185** → significant at 5% |
| Top technical finding | Plaintext PostgreSQL password in a web-readable `config.php.bak` |
| Marquee recon finding | Staff identities leaked only in PDF metadata |

The z-test result is significant but deserves **moderate** confidence: N = 60 modeled recipients per lure, p close to 0.05, no multiple-comparison correction. The honest conclusion is "Lure A is the better lure on this evidence", not "A is proven twice as effective".

## Safety and ethics

- **Loopback only** — every service bound to `127.0.0.1`, never `0.0.0.0`.
- **Fabricated data only** — every name, credential and mailbox is fake training data.
- **PII protection** — the raw dossier and redaction key were destroyed at the end of the engagement; no raw personal data is published in this repository.
- **Safeword** — `HALT-MERIDIAN` would stop the engagement immediately.

## Tooling

Docker + Compose · GoPhish · MailHog · Python 3 (requests, BeautifulSoup, pandas, matplotlib) · curl · dig · exiftool · theHarvester · Graphviz · nginx/PHP/PostgreSQL/GitLab (target stack)

---

**Author:** D. Sivamani, Lead Operator · **Date:** December 2026
