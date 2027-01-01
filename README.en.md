![owasp-scan — Scan your code against the OWASP Top 10:2025](assets/owasp-scan-banner.svg)

[한국어](README.md) | English | [中文](README.zh.md)

# owasp-scan

[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-d97757)](https://code.claude.com/docs/en/skills)
[![OWASP Top 10:2025](https://img.shields.io/badge/OWASP_Top_10-2025-3b6cff)](https://top10.owasp.org/2025/)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ksthink/OWASP_scan?style=flat&color=dfb317)](https://github.com/ksthink/OWASP_scan)
[![Last commit](https://img.shields.io/github/last-commit/ksthink/OWASP_scan)](https://github.com/ksthink/OWASP_scan/commits/main)

> **Dependency data may leave your machine.** If osv-scanner, npm audit, or pip-audit is installed, it sends dependency names and versions to external servers. Ask for an offline scan to avoid this.

> **It will not find every vulnerability.** This is a static review that never runs your app. It does not replace a professional security assessment.

**A Claude Code skill that checks your code, configuration, and dependencies against the [OWASP Top 10:2025](https://top10.owasp.org/2025/).**

*Not just a list of suspicions. It confirms the attack path in your code before reporting.*

[Install](#install) • [Usage](#usage) • [Good to know](#good-to-know) • [Source](#source) • [License](#license)

---

## Install

To use it in every project, copy it into your personal skills folder.

```bash
git clone https://github.com/ksthink/OWASP_scan.git
mkdir -p ~/.claude/skills
cp -R OWASP_scan/.claude/skills/owasp-scan ~/.claude/skills/
```

To use it in one project only, copy it into that project's `.claude/skills/`.

## Usage

In Claude Code, type `/owasp-scan` or ask for a security scan.

| Request | Scope |
|---|---|
| `/owasp-scan` | The whole repository |
| `/owasp-scan src/api` | A specific path |
| `/owasp-scan changes only` | Your uncommitted changes |

If gitleaks, semgrep, osv-scanner, trivy, npm, or pip-audit is installed, the skill uses it. Otherwise it is skipped.

## Good to know

- Nothing is changed without your approval. You read the report, then choose what to fix.
- Confirmed vulnerabilities, suspicions, and unchecked areas are reported separately.
- Secret values are never printed, only their location and type.
- The skill's instructions are written in Korean.

## Source

The checks are a Korean summary of the [OWASP Top 10:2025](https://top10.owasp.org/2025/) by the OWASP Top 10 Team
([CC BY 3.0](http://creativecommons.org/licenses/by/3.0/deed.en_US)), adapted for code review.
This is not an official OWASP project.

## License

[MIT](LICENSE). If you reuse the checks based on the OWASP document (`references/owasp-2025.md`), keep the attribution above and the CC BY 3.0 notice.
