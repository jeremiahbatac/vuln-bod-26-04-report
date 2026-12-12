---
name: vuln-bod-26-04-report
description: Find assets in a Tenable Vulnerability Management container that are exposed to a named CVE or campaign, rank them by criticality, and build a Word report that maps them to CISA BOD 26-04 deadlines with a remediation runbook.
---

# Vulnerability exposure and BOD 26-04 report

Use when someone asks which assets are exposed to a named vulnerability or campaign (example: php2shell, CVE-2026-109618 and CVE-2026-109619), wants the most critical ones ranked, wants remediation steps, or wants the findings mapped to CISA BOD 26-04 timelines. Purpose: hand over a finished document, not more research or commands to paste.

## Invocation
In Claude Code, run `/vuln-bod-26-04-report <CVE or campaign name>`. In Claude Desktop and Claude Cowork, name the skill in the request. Claude also loads it automatically when a request matches the description above.

## Standing rules
- Do the work through tools. Do not ask the user to copy and paste JSON or run commands one at a time.
- Never use em dashes or en dashes in the output. Scan the extracted text before delivering.
- Every sourced claim gets a clickable inline citation, plus a References section. Cite only URLs you actually fetched.
- No creation date in the document. Fixed event dates (KEV added, due dates) are fine.
- Never write API keys into documents, scripts or logs. If keys appear in a file the user shares, tell them to rotate them.
- Read-only against Tenable. This skill never launches scans, edits assets or changes tags.

## Network access (everything this skill contacts)
- cloud.tenable.com (the user's own Tenable Vulnerability Management container, read-only API calls, using keys the user supplies at run time).
- Public web pages for research: the vendor advisory, Tenable blog posts, CISA and news or vendor write-ups of the directive. Nothing from the container is sent to these sites.
- No other outbound calls. Output is a local .docx file.

## Step 1: Data access
1. Prefer the Tenable MCP tools if present. Otherwise call the REST API with curl. Auth header: `X-ApiKeys: accessKey=...;secretKey=...`. If curl fails with an SSL error on a machine that has conda, use /usr/bin/curl.
2. Confirm the container before trusting results: GET /session returns username and container_name. Keys from the wrong container, or a container with AI or MCP features off, return 403 Insufficient scope on the /mcp endpoint while /session still returns 200.
3. Keep keys in the shell environment or a prompt. Do not save them in files.

## Step 2: Find exposed assets
- Plugin names are version based, not the campaign nickname, so searching the nickname finds nothing. Get the CVEs and affected version ranges from the vendor advisory first, then search by plugin ID or installed software.
- /vulns/export filtered by plugin_id returns confirmed findings. If the plugin never ran it returns zero. Then fall back to /assets/export (chunked) and match installed_software CPE strings (example `cpe:/a:php:php:7.2.34`) against the affected ranges. Label this as inferred from installed software, not scan confirmed.
- acr_score (1 to 10) and exposure_score (AES, 0 to 1000) arrive as strings. Convert to numbers. Rank by ACR, then AES.
- Classify each version: end of life (no fix), backport only, or fixed release available. Keep the three categories mutually exclusive when a host runs two versions.
- Treat an asset as publicly exposed only if it has a routable IP. A private IP means exposure is unverified, not proven internal.

## Step 3: Research
Collect the advisory and affected ranges, KEV date and federal due date, first exploitation date, fixed versions, vendor and LTS options, indicators of compromise, and Tenable plugin IDs for rescanning. If CISA pages will not load, use secondary sources and say so in a Limits section.

## Step 4: BOD 26-04 mapping (CISA, issued June 10, 2026)
- Applies to federal civilian agencies. Replaces BOD 19-02 and 22-01. Four variables: publicly exposed, in KEV, automatable, technical impact (total or partial).
- Tiers: 3 days with forensic triage (KEV plus total control, per Tenable), 3 days (exposed, automatable, total control even if not KEV), 14 days (most other KEV items), 60 days (lower risk), fix on next upgrade (no criteria met). Windows shift when exposure changes or a flaw is added to KEV.
- State the clock start as an assumption (KEV addition date). Give the 14 day fallback date for assets later proven internal.
- Treat every asset as top tier until its exposure is documented.
- Forensic triage targets from KEV listing: scope 2 hours, preserve evidence 2 to 24 hours, patch or stabilize 2 to 24 hours after collection, contain 6 to 24 hours, analysis 24 to 48 hours, escalate and report 48 to 72 hours.
- Unsupported software: CISA guidance for php2shell says take PHP 8.1 and earlier systems offline until patched, or document formal risk acceptance.
- Milestones: policy update immediately, 60 days for process and asset tagging, 180 days for full Table 1. Biweekly status to CISA without automated reporting.
- Always include a Limits callout: Table 1 not reproduced cell by cell, sources disagree on whether exposure matters for the 3 day tier, clock start and end of life handling are undefined in the sources.

## Step 5: Build the Word document
Use docx-js (`require("docx")`, one shared instance). If a Tenable document helper skill is available (title block, section headings, callouts, comparison tables, references), use it. Otherwise build the same layout directly: dark title block, lime accent headings, dark header tables.

Section order:
1. Title block
2. At a glance: colored stat tiles on the government severity scale (Critical C00000, High E8590C, Medium F2C200, Low 2E9E4F, neutral 1E2426), one row for key numbers and one for BOD tier counts
3. Overview and a BOTTOM LINE callout
4. How BOD 26-04 works, and how the vulnerability scores on the four variables
5. Assets that must be addressed (asset, ACR, version, fix status, exposure, tier and due date)
6. Required action per asset
7. Forensic triage targets
8. Remediation runbook, grouped by platform, every asset in exactly one group:
   - Step 0 for all: record per asset, exposure answer, block attacker IPs, preserve evidence before patching
   - Group A Linux, Group B Windows (PowerShell), Group C appliances (restrict access, vendor firmware), Group D public facing (contain in hours)
   - Per group: confirm version, preserve evidence, hunt back to first exploitation date, interim hardening, fix in order of preference, verify
   - Close out: rescan with Tenable plugins, per asset record, report, re-run
9. What to verify first, compliance milestones, Limits callout, References, Disclaimer

Put commands in shaded monospace blocks. Use page breaks before major headings to avoid orphaned headings and split callouts.

## Step 6: Verify and deliver
1. Convert to PDF and look at every page for split tables, wrapped columns and orphaned headings.
2. Scan for em and en dashes (must be zero).
3. Confirm the group counts add up to the total asset count.
4. Deliver the file with a one sentence summary, the key limits, and a reminder to rotate any exposed keys.

## Known pitfalls
- "String cannot be negated" in jq: scores are strings.
- Blank docx: mixed docx module instances.
- Narrow ACR or IP columns wrap. Widen them.
- Zero results for the nickname does not mean nothing is affected.
