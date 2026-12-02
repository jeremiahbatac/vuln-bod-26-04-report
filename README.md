# vuln-bod-26-04-report

A skill for AI coding assistants that finds assets exposed to a named CVE or campaign in a Tenable Vulnerability Management container, ranks them by criticality, and produces a Word report that maps each asset to CISA BOD 26-04 remediation deadlines, with a platform-grouped remediation runbook.

Built from a real run against the php2shell vulnerabilities (CVE-2026-109618 and CVE-2026-109619).

## What it does
- Confirms which Tenable container your API keys belong to.
- Finds exposed assets by plugin findings, or by matching installed software against the affected version ranges when the plugin has not run.
- Ranks by Asset Criticality Rating, then Asset Exposure Score.
- Maps each asset to a BOD 26-04 tier and due date, with the forensic triage targets.
- Writes a .docx with an at-a-glance severity tile block, asset tables, a Linux, Windows, appliance and public-facing runbook, and clickable citations.

## Prerequisites
- An AI assistant that supports skills (Claude Code, Claude Desktop, Claude Cowork and similar).
- Tenable Vulnerability Management API keys (read access) for the container you want to report on.
- Node.js with the `docx` package, and LibreOffice plus poppler if you want the page render check.
- Optional: a Tenable document helper skill for branded layout. Without it the skill builds a similar layout directly.

## Install
Copy `SKILL.md` into your assistant's skills folder, for example `~/.claude/skills/vuln-bod-26-04-report/SKILL.md`.

## Use
Ask your assistant, for example: "Find my most critical assets exposed to php2shell and map them to BOD 26-04." Provide your API keys when prompted. Do not paste them into files.

## Network access
- `cloud.tenable.com`: read-only API calls to your own container with keys you supply.
- Public web pages for research (vendor advisories, Tenable blog, CISA directive coverage). No container data is sent to them.
- Nothing else. The output is a local .docx.

## Output
A Word document (about 9 pages for 15 assets).

## Known limitations
- Without a plugin finding, exposure is inferred from installed software, so hosts with no software inventory are missed.
- CISA's directive pages were not always retrievable, so BOD tier rules come from secondary sources. The report states this and asks you to confirm each asset's final tier against the directive text.
- Exposure for private-IP assets is unverified until you document it.
- Tested on one environment and one campaign. Version matching rules are written for PHP and need adapting for other products.

## License
MIT
