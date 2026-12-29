<p align="center">
  <a href="https://ag.tavardt.com/au/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# DMARC, SPF & DKIM Auditor (ACSC ISM Email)

[![CI](https://github.com/TAVARDT-Australia/dmarc-spf-acsc-email-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Australia/dmarc-spf-acsc-email-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/au/dmarc-checker/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

ACSC Information Security Manual (ISM) email authentication controls (DMARC p=reject, SPF, DKIM) for Australian organisations.

***

## 1. Technical & Anti-Spoofing Scope

Audits `v=DMARC1` (`p=reject`/`quarantine`/`rua`), `v=spf1` (`-all`), and public `DKIM` keys over DNS-over-HTTPS with zero external dependencies.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python guardian.py your-domain.com.au
python guardian.py your-domain.com.au --selector google --markdown --strict
```

```text
============================================================================
  TAVARDT: DMARC, SPF & DKIM Auditor (ACSC ISM Email)
============================================================================
  Domain: your-domain.com.au
  Score:  [####################] 100/100 (Grade A+)
  Status: PROTECTED (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: DMARC & SPF Audit
on: [push, pull_request]

jobs:
  email-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Australia/dmarc-spf-acsc-email-auditor@v1
        with:
          target: your-domain.com.au
          selector: "google"
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this align with ACSC ISM email hardening?

ACSC ISM recommends implementing SPF (`-all`), DKIM, and DMARC (`p=reject`) to prevent domain spoofing and business email compromise.

### 2. Why is `rua=` checked inside the DMARC record?

Aggregate reports (`rua=`) give security teams visibility into legitimate senders vs spoofing attempts.

### 3. Does it require `dnspython`?

No. It uses Python standard library DNS-over-HTTPS with zero external dependencies.

### 4. How do I test Microsoft 365 or Google Workspace DKIM?

Pass `--selector selector1` or `--selector google` to `guardian.py`.

### 5. Can Australian teams fail CI/CD if DMARC is misconfigured?

Yes, with `strict: "true"` in the GitHub Action.

***

## Useful Links

* **Free Web Checker:** https://tools.tavardt.com/au/dmarc-checker/
* **Corporate Portal:** https://ag.tavardt.com/au/
* **Technical Contact:** https://ag.tavardt.com/au/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2026 TAVARDT.
