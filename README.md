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
- An AI assistant that supports skills: Claude Code, Claude Desktop or Claude Cowork.
- Tenable Vulnerability Management API keys (read access) for the container you want to report on.
- Node.js 18 or later with the `docx` package (install command below).
- Optional, for the page render check: LibreOffice and poppler.
- Optional: a Tenable document helper skill for branded layout. Without it the skill builds a similar layout directly.

Install the `docx` package in the folder where your assistant runs its code:

```
npm install docx
```

Optional render check tools:

```
# macOS
brew install --cask libreoffice && brew install poppler
# Debian or Ubuntu
sudo apt install libreoffice poppler-utils
```

## Install

Get the skill folder first. The folder name must match the skill name, so clone it with its default name:

```
git clone https://github.com/jeremiahbatac/vuln-bod-26-04-report.git
```

### Claude Code
Copy the folder into your skills directory:

```
mkdir -p ~/.claude/skills
cp -r vuln-bod-26-04-report ~/.claude/skills/
```

The skill file ends up at `~/.claude/skills/vuln-bod-26-04-report/SKILL.md`. Start `claude` in any project and run `/skills` to confirm it is listed.

### Claude Desktop
1. Package the folder as a ZIP with the skill folder as the top level of the archive (a `SKILL.md` sitting at the root of the ZIP is not recognized):
   ```
   zip -r vuln-bod-26-04-report.zip vuln-bod-26-04-report -x "vuln-bod-26-04-report/.git/*"
   unzip -l vuln-bod-26-04-report.zip
   ```
   Every entry in the listing should start with `vuln-bod-26-04-report/`.
2. In Claude Desktop, open Customize, then Skills. Click `+`, choose Create skill, then Upload a skill, and select the ZIP. If your sidebar shows Plugins instead, click Plugins, then Add, then Upload plugin.
3. Turn the skill on in the Skills list.
4. Make sure code execution and file creation are enabled in your settings, since the skill builds a Word file.

### Claude Cowork
Cowork reads the same skills list under Customize. Upload the same ZIP as for Claude Desktop, turn the skill on, then start a Cowork task and ask for the report. Cowork runs code locally, so run `npm install docx` first as shown above.

## Use

**Claude Code:** run the skill directly with its slash command:

```
/vuln-bod-26-04-report php2shell
```

You can also ask in plain language and Claude will load the skill on its own.

**Claude Desktop and Claude Cowork:** name the skill in your request, for example: "Use the vuln-bod-26-04-report skill to find my most critical assets exposed to php2shell and map them to BOD 26-04."

Provide your API keys when prompted. Do not paste them into files.

## Network access
- `cloud.tenable.com`: read-only API calls to your own container with keys you supply.
- Public web pages for research (vendor advisories, Tenable blog, CISA directive coverage). No container data is sent to them.
- Nothing else. The output is a local .docx.

## Output
A Word document (about 9 pages for 15 assets). No sample output is bundled in this repo because real runs contain your own asset names and IP addresses. Run the skill against your own container to see the result.

## Known limitations
- Without a plugin finding, exposure is inferred from installed software, so hosts with no software inventory are missed.
- CISA's directive pages were not always retrievable, so BOD tier rules come from secondary sources. The report states this and asks you to confirm each asset's final tier against the directive text.
- Exposure for private-IP assets is unverified until you document it.
- Tested on one environment and one campaign. Version matching rules are written for PHP and need adapting for other products.

## License
MIT
