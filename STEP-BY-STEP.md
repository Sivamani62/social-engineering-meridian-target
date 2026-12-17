# Step-by-step project process — Day 1 to Day 10

**What this is:** the full engagement, day by day. Each day lists the goal, the commands that were run, and what it produced. If you only have 5 minutes, read the [README](README.md) first, then the final project document: [`Meridian-Final-Project.pdf`](Meridian-Final-Project.pdf).

> **Everything ran in a sealed offline lab against a fabricated target** (`127.0.0.1` only, MailHog mail sink). The safeword for the engagement was `HALT-MERIDIAN`.
>
> Raw OSINT outputs, screenshots and per-day evidence files are intentionally **not** published in this repository. This document is the explanation of how the project was done, and the PDF linked above is the final project document.

---

## Day 1 — Workstation bootstrap, Rules of Engagement, threat model

**Goal:** a verified attacker workstation, a scaffolded project, a signed RoE and a pre-recon threat model. The target is not touched today.

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git curl dnsutils \
  libimage-exiftool-perl python3 python3-venv python3-pip graphviz

# verify the toolchain
docker --version && docker compose version
git --version && python3 --version && pip3 --version
curl --version | head -1 ; dig -v ; exiftool -ver ; dot -V
theHarvester -h | head -3

# project scaffold
mkdir -p ~/se-engagement && cd ~/se-engagement
python3 -m venv .venv && source .venv/bin/activate
pip install requests beautifulsoup4 pandas matplotlib
pip freeze > tooling-pip-freeze.txt
mkdir -p roe osint pretexts infra campaign analysis vishing report evidence
```

**Governance written today:**

- Rules of Engagement — 8 mandatory clauses, signed by the Lead Operator
- Threat model — hypothesis with 6 role archetypes and predicted lure themes
- Attack scope — every objective mapped to a real MITRE ATT&CK technique

---

## Day 2 — Sealed lab stand-up

**Goal:** GoPhish + MailHog + the Meridian target running on loopback only, with the mail sink proven.

```bash
# start the sealed stack (every port explicitly bound to 127.0.0.1)
docker compose -f infra/docker-compose.yml up -d
docker compose -f infra/docker-compose.yml ps

# GoPhish first-boot password, then rotate it in the UI (https://127.0.0.1:3333)
docker logs se-gophish 2>&1 | grep -i password

# prove the MailHog sink captures mail (test message, never leaves the machine)
# run the local sink-test script and confirm the test mail appears in MailHog
```

**What it produced:** the sealed stack running (`docker compose ps` verified), GoPhish dashboard reachable with rotated credentials, and MailHog capturing a test message locally.

> **Critical:** GoPhish speaks to MailHog by container name (`mailhog:1025`), never `localhost`.

---

## Day 3 — OSINT pass 1: reconnaissance and automation

**Goal:** fingerprint the stack, mine hidden paths, read document metadata, run theHarvester and automate target discovery.

```bash
curl -sI http://127.0.0.1:8081/                       # planted headers -> PHP/nginx/Okta/M365/PostgreSQL
curl -s  http://127.0.0.1:8081/robots.txt             # disallowed paths
curl -s  http://127.0.0.1:8081/sitemap.xml            # URL inventory
curl -s -o report.pdf http://127.0.0.1:8081/osint/report.pdf
exiftool report.pdf                                   # Author / Creator / Producer identities
theHarvester -d target.se-lab.test -b duckduckgo      # expected empty result (no public DNS)
python3 recon.py                                      # de-obfuscate emails, drop decoys, infer convention
```

**What it produced:** the target stack fingerprint, a hidden-path inventory, document metadata findings, and an automated recon script. The raw recon outputs are not published in this repository.

**Key finding:** the email convention `first.last@target.se-lab.test` and identities that exist *only* in PDF metadata.

---

## Day 4 — OSINT pass 2: dossier and PII redaction

**Goal:** build a private per-persona dossier, tokenize every name and email, and prove the redaction with a leak check.

```bash
# raw dossier + key are private (chmod 600, never published)
python3 redact.py          # 11 identities -> SHA-256 PERSONA_XXXXXXXX tokens (47 replacements)
# leak check: grep for any surviving name/handle/email in the redacted file
# -> prints: clean
```

**What it produced:** a tokenized (redacted) dossier and a clean leak-check result. The raw dossier itself is not published in this repository.

> The raw dossier and the redaction key were **destroyed** on Day 10. Only the tokenized version was ever kept, and no raw dossier is published here.

---

## Day 5 — Pretext engineering and influence modeling

**Goal:** map an influence principle to each persona, draft 3+ pretexts anchored in recon findings, score them and pick the top two.

**What it produced:** an influence map, a pretext catalog, a scoring sheet for the candidate pretexts, and the final selection of the top two lures carried into Day 6.

---

## Day 6 — Phishing assets in GoPhish

**Goal:** sending profile → recipient group → two templates → two landing pages.

1. **Sending profile:** SMTP, host `mailhog:1025`, from `no-reply@updates.target.se-lab.test`; *Send Test Email* → check MailHog `http://127.0.0.1:8025`.
2. **Group `meridian-personas`:** bulk-import the CSV built from the recon target list.
3. **Templates (Lure A / Lure B):** HTML body from the Day-5 pretexts with `{{.URL}}` and `{{.Tracker}}`.
4. **Landing pages:** the yellow **LAB SIMULATION** banner is the first visible element; capture submitted data enabled (fake values only).

**What it produced:** a working sending profile, the imported recipient group, the two lure templates, and the two landing pages with the lab banner.

---

## Day 7 — Campaign execution and telemetry

**Goal:** generate the behavior plan, launch both campaigns, act out the plan, export live telemetry.

```bash
# the target application and its generators are kept in the sealed lab, not in this repo
python3 generate-behavior.py     # -> behavior-plan.csv, modeled-events-A.csv, modeled-events-B.csv

# launch Campaign-A (Lure A) and Campaign-B (Lure B) in GoPhish, then for each
# behavior-plan row: open / click / submit in MailHog + landing page (fake values only)
# export the live telemetry from GoPhish for each campaign
```

**What it produced:** both campaigns launched in GoPhish, the modeled behavior acted out against the local MailHog sink and landing pages (fake values only), and exported telemetry for analysis. The target build code is intentionally not published.

---

## Day 8 — Funnel and A/B susceptibility analytics

**Goal:** open/click/submit rates per lure, a two-proportion z-test on submit rates, a chart and a calibrated verdict.

```python
# funnel.py (essential logic)
import pandas as pd, json, math
a = pd.read_csv('modeled-events-A.csv')
b = pd.read_csv('modeled-events-B.csv')

def rates(df):
    n = len(df)
    return {s: round(df[s].sum()/n*100, 1) for s in ('open', 'click', 'submit')}

def z_test(p1, n1, p2, n2):
    p = (p1*n1 + p2*n2) / (n1 + n2)
    se = math.sqrt(p * (1-p) * (1/n1 + 1/n2))
    return (p1 - p2) / se if se else 0
```

```bash
python funnel.py     # computes the funnel rates and the z-test
```

**Result:**

| Stage | Lure A (finance) | Lure B (GitLab) |
|---|---:|---:|
| Sent | 60 | 60 |
| Opened | 52 (86.67%) | 38 (63.33%) |
| Clicked | 35 (58.33%) | 16 (26.67%) |
| Submitted | 13 (21.67%) | 4 (6.67%) |

`z = 2.3561`, `p = 0.0185` → significant at α = 0.05.

**What it produced:** the per-lure funnel rates above, the z-test result, and the calibrated verdict that Lure A was the stronger lure on this evidence, with moderate confidence.

---

## Day 9 — Vishing design and kill chain

**Goal:** a six-section voice pretext, a four-branch decision tree (including the safeword abort), and a kill-chain diagram tagged with ATT&CK IDs.

```bash
dot -Tpng killchain.dot -o killchain.png
```

**What it produced:** the voice pretext playbook, the call-flow decision tree, and the kill-chain diagram.

> A vishing script that asks for a password would be unethical and naive: the information goal is narrow (e.g. confirming a username), never a credential.

---

## Day 10 — Report, remediation, teardown

**Goal:** the report is the product.

```bash
cd infra
docker compose down -v          # lab + volumes removed
docker ps -a                    # nothing left

shred -u dossier-raw.md redaction-key.csv   # raw PII + key destroyed
ls dossier-raw.md redaction-key.csv         # both gone
```

**Deliverables:**

- Executive report — 7 sections (included in the final project PDF)
- Remediation matrix — every finding → risk → priority-rated control
- Data-destruction log — timestamped teardown/destruction log
- Final project document: [`Meridian-Final-Project.pdf`](Meridian-Final-Project.pdf)

---

## Progress tracker

| Day | Phase | Status |
|---|---|---|
| 1 | Environment | ✅ |
| 2 | Sealed lab | ✅ |
| 3 | OSINT + automation | ✅ |
| 4 | Dossier + redaction | ✅ |
| 5 | Pretext engineering | ✅ |
| 6 | Campaign assets | ✅ |
| 7 | Execution | ✅ |
| 8 | Analytics | ✅ |
| 9 | Vishing + kill chain | ✅ |
| 10 | Report + teardown | ✅ |
