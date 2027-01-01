![owasp-scan — Scan your code against the OWASP Top 10:2025](assets/owasp-scan-banner.svg)

[한국어](README.md) | [English](README.en.md) | 中文

# owasp-scan

[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-d97757)](https://code.claude.com/docs/en/skills)
[![OWASP Top 10:2025](https://img.shields.io/badge/OWASP_Top_10-2025-3b6cff)](https://top10.owasp.org/2025/)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ksthink/OWASP_scan?style=flat&color=dfb317)](https://github.com/ksthink/OWASP_scan)
[![Last commit](https://img.shields.io/github/last-commit/ksthink/OWASP_scan)](https://github.com/ksthink/OWASP_scan/commits/main)

> **依赖信息可能会发送到外部。** 如果已安装 osv-scanner、npm audit 或 pip-audit，它们会将依赖的名称和版本发送到外部服务器。如不希望如此，请要求离线扫描。

> **无法发现所有漏洞。** 这是不运行应用的静态检查，不能替代专业的安全评估。

**依据 [OWASP Top 10:2025](https://top10.owasp.org/2025/) 检查代码、配置和依赖的 Claude Code 技能。**

*不只是罗列疑点，而是先在代码中确认攻击路径，再进行报告。*

[安装](#安装) • [使用](#使用) • [注意事项](#注意事项) • [来源](#来源) • [许可证](#许可证)

---

## 安装

如需在所有项目中使用，请复制到个人技能文件夹。

```bash
git clone https://github.com/ksthink/OWASP_scan.git
mkdir -p ~/.claude/skills
cp -R OWASP_scan/.claude/skills/owasp-scan ~/.claude/skills/
```

如只在某个项目中使用，请复制到该项目的 `.claude/skills/`。

## 使用

在 Claude Code 中输入 `/owasp-scan`，或直接要求进行安全扫描。

| 请求 | 范围 |
|---|---|
| `/owasp-scan` | 整个仓库 |
| `/owasp-scan src/api` | 指定路径 |
| `/owasp-scan 仅变更部分` | 尚未提交的变更 |

如果已安装 gitleaks、semgrep、osv-scanner、trivy、npm 或 pip-audit，会一并使用；未安装则跳过。

## 注意事项

- 未经批准不会修改代码。查看报告后，由您选择要修复的项目。
- 已确认的漏洞、可疑项和未能检查的范围会分开报告。
- 不会输出发现的密钥内容，只说明其位置和类型。
- 技能的说明文件使用韩语编写。

## 来源

检查项目以 OWASP Top 10 Team 的 [OWASP Top 10:2025](https://top10.owasp.org/2025/)
（[CC BY 3.0](http://creativecommons.org/licenses/by/3.0/deed.en_US)）为基础，用韩语概括并改编为代码检查用途。
本项目不是 OWASP 官方项目。

## 许可证

[MIT](LICENSE)。如果再利用基于 OWASP 文档的检查项目（`references/owasp-2025.md`），须保留上述来源和 CC BY 3.0 声明。
