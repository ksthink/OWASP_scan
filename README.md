![owasp-scan — Scan your code against the OWASP Top 10:2025](assets/owasp-scan-banner.svg)

한국어 | [English](README.en.md) | [中文](README.zh.md)

# owasp-scan

[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-d97757)](https://code.claude.com/docs/en/skills)
[![OWASP Top 10:2025](https://img.shields.io/badge/OWASP_Top_10-2025-3b6cff)](https://top10.owasp.org/2025/)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ksthink/OWASP_scan?style=flat&color=dfb317)](https://github.com/ksthink/OWASP_scan)
[![Last commit](https://img.shields.io/github/last-commit/ksthink/OWASP_scan)](https://github.com/ksthink/OWASP_scan/commits/main)

> **의존성 정보가 외부로 전송될 수 있습니다.** osv-scanner, npm audit, pip-audit이 설치되어 있으면 의존성 이름과 버전을 외부 서버로 보냅니다. 원하지 않으면 "오프라인으로 스캔해줘"라고 요청하세요.

> **모든 취약점을 찾지는 못합니다.** 앱을 실행하지 않는 정적 점검이며, 전문 보안 진단을 대신하지 않습니다.

**[OWASP Top 10:2025](https://top10.owasp.org/2025/)를 기준으로 코드, 설정, 의존성을 점검하는 Claude Code 스킬.**

*의심만 늘어놓지 않습니다. 공격 경로를 코드에서 확인하고 보고합니다.*

[설치](#설치) • [사용](#사용) • [알아둘 점](#알아둘-점) • [출처](#출처) • [라이선스](#라이선스)

---

## 설치

모든 프로젝트에서 쓰려면 개인 스킬 폴더에 복사합니다.

```bash
git clone https://github.com/ksthink/OWASP_scan.git
mkdir -p ~/.claude/skills
cp -R OWASP_scan/.claude/skills/owasp-scan ~/.claude/skills/
```

한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 복사합니다.

## 사용

Claude Code에서 `/owasp-scan`을 입력하거나 "보안 스캔해줘"라고 말합니다.

| 요청 | 범위 |
|---|---|
| `/owasp-scan` | 저장소 전체 |
| `/owasp-scan src/api` | 지정한 경로 |
| `/owasp-scan 변경분만` | 작업 중인 변경 |

gitleaks, semgrep, osv-scanner, trivy, npm, pip-audit이 설치되어 있으면 함께 쓰고, 없으면 건너뜁니다.

## 알아둘 점

- 승인하기 전에는 코드를 고치지 않습니다. 보고를 본 뒤 고칠 항목을 직접 고릅니다.
- 확인된 취약점, 의심 항목, 확인하지 못한 범위를 나눠서 보고합니다.
- 발견한 비밀 값은 출력하지 않고 위치와 종류만 알려 줍니다.

## 출처

점검 항목은 OWASP Top 10 Team의 [OWASP Top 10:2025](https://top10.owasp.org/2025/)
([CC BY 3.0](http://creativecommons.org/licenses/by/3.0/deed.en_US))를 한국어로 요약하고 코드 점검용으로 바꾼 것입니다.
OWASP의 공식 프로젝트가 아닙니다.

## 라이선스

[MIT](LICENSE). 단, OWASP 문서를 바탕으로 한 점검 항목(`references/owasp-2025.md`)을 재사용할 때는 위 출처와 CC BY 3.0 표시를 유지해야 합니다.
