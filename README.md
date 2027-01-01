# owasp-scan

[OWASP Top 10:2025](https://top10.owasp.org/2025/)를 기준으로 코드, 설정, 의존성을 점검하는 Claude Code 스킬입니다.
후보를 찾는 데서 끝내지 않고 공격 경로를 코드에서 확인한 뒤 보고하며, 고칠 항목은 사용자가 고릅니다.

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

- 승인하기 전에는 코드를 고치지 않습니다.
- 대상 앱을 실행하지 않는 정적 점검입니다. 모든 취약점을 찾지는 못하며, 전문 보안 진단을 대신하지 않습니다.
- osv-scanner, npm audit, pip-audit은 의존성 이름과 버전을 외부 서버로 보냅니다.

## 출처

점검 항목은 OWASP Top 10 Team의 [OWASP Top 10:2025](https://top10.owasp.org/2025/)
([CC BY 3.0](http://creativecommons.org/licenses/by/3.0/deed.en_US))를 한국어로 요약하고 코드 점검용으로 바꾼 것입니다.
OWASP의 공식 프로젝트가 아닙니다.
