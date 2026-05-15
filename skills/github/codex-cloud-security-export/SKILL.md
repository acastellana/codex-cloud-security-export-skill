---
name: codex-cloud-security-export
description: Use when exporting ChatGPT Codex Cloud Security findings into a durable local report, especially when the UI only shows a filtered subset and the user wants every finding across all severities copied into Markdown/JSON.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [codex, security, findings, export, markdown, cdp, github]
    related_skills: [github-code-review, requesting-code-review]
---

# Codex Cloud Security Findings Export

## Overview

Use this workflow to export ChatGPT Codex Cloud Security findings from an authenticated browser session into a local file tree with:

- One Markdown file per finding
- One raw JSON file per finding
- A full raw JSON export
- Global and per-severity indexes
- Verification counts that reconcile API totals, raw records, Markdown files, and index links

This skill exists because the Codex Cloud Security UI may retain severity filters or only show a page of results. For complete exports, prefer backend API pagination from inside the authenticated browser context rather than screenshots or manual copying.

## When to Use

Use this skill when:

- The user asks to copy/export/download Codex Cloud Security findings.
- The user asks for all findings, all severities, all details, evidence, validation, or metadata.
- The visible UI count is filtered, for example `sev=critical,high` or `1-20 of N findings`.
- Browser automation can see the user’s logged-in ChatGPT session but normal unauthenticated HTTP requests fail.
- You need a repeatable Markdown/JSON structure for later review, triage, audit, or sharing.

Do not use this skill for:

- General GitHub code review without Codex Cloud Security.
- Exporting unrelated ChatGPT conversations.
- Bypassing access controls. Only use the user’s existing authenticated session and only for data the user is authorized to access.

## Safety Rules

1. Never preserve or print credentials, API keys, access tokens, passwords, cookies, session tokens, device IDs, or connection strings.
2. If `/api/auth/session` or similar endpoints are queried, treat the response as password-equivalent. Do not log credential values. Redact as `[REDACTED]`.
3. Prefer running sensitive requests inside the authenticated browser context. Do not copy bearer tokens into chat, files, shell history, or summaries.
4. Remote debugging exposes the authenticated browser to local CDP clients. Close the browser or kill the background process when done.
5. Generated reports may contain private vulnerability data. Store in the user-approved project directory and do not publish or push without explicit approval.
6. If evidence contains secrets from the repository or findings, redact them before writing Markdown/JSON.

## Recommended Output Structure

Create a directory like:

```text
<project>/codex-security-export/
  raw_full/
    codex_security_findings_full.json
  raw_by_finding/
    critical/
    high/
    medium/
    low/
    informational/
  findings/
    README.md
    critical/
      README.md
      001-title-hid.md
    high/
      README.md
      019-title-hid.md
    medium/
      README.md
    low/
      README.md
    informational/
      README.md
```

Each finding Markdown file should include, when present:

- Title
- HID / ID
- Severity / criticality
- Status
- Repo URL
- Scan ID
- Created/updated timestamps
- Commit hash / head hash
- Commit message
- Author/committer metadata
- Summary / description
- Reason
- Validation string/report/artifact
- Relevant evidence lines with file paths and line ranges
- CVSS fields
- Proposed patch metadata
- Attack-path analysis
- Last fix check metadata
- Link/path to the raw per-finding JSON
- Embedded raw JSON if the user asked for all info and file size is acceptable

## Workflow

### 1. Establish browser access

If the normal browser tools can inspect the Codex page, use them. If they time out or cannot access the authenticated ChatGPT session, use the desktop Chromium profile with Chrome DevTools Protocol (CDP).

Find Chromium and start it with remote debugging if needed:

```bash
command -v google-chrome || command -v google-chrome-stable || command -v chromium || command -v chromium-browser
chromium --remote-debugging-port=9222 'https://chatgpt.com/codex/cloud/security'
```

In Hermes, start long-lived Chromium as a tracked background process, not with shell-level `&`:

```text
terminal(command="chromium --remote-debugging-port=9222 'https://chatgpt.com/codex/cloud/security'", background=true)
```

Verify CDP:

```bash
curl -s http://127.0.0.1:9222/json/version
curl -s http://127.0.0.1:9222/json/list
```

### 2. Identify API endpoint and filters

Use CDP network capture or page-context fetches to identify backend calls. The endpoint observed for Codex security findings was:

```text
/backend-api/aardvark/scan-findings
```

Common query parameters:

```text
limit=<page-size>
cursor=<offset-or-cursor>
repo=<repo-url repeated or comma-separated depending API behavior>
status=new%2Ctriaged%2Cin_progress
criticality=critical%2Chigh%2Cmedium%2Clow%2Cinformational
```

Important: `informational` is the observed correct severity value. `info` may omit informational findings.

Do not trust the UI count if the URL or filter chips include `sev=critical,high` or similar. Validate all-severity totals by querying with no `criticality` filter or with explicit:

```text
critical,high,medium,low,informational
```

### 3. Fetch from inside the authenticated page context

If direct HTTP returns `403`, run JavaScript inside the logged-in page through CDP. A page-context fetch can use the session already available to the browser.

A robust pattern is:

1. Evaluate JavaScript in the Codex page.
2. Fetch `/api/auth/session` only inside the page context if the backend requires a bearer token.
3. Use the token only in memory for same-origin backend requests.
4. Store the final sanitized export in `window.__codexSecurityExport`.
5. Pull the resulting JSON from CDP in chunks to avoid console/return-size limits.

Do not write credentials to disk. If you create helper scripts, keep them temporary and treat them as sensitive if they contain authenticated browser automation logic.

### 4. Pagination requirements

Fetch every page until the API indicates no next cursor/page remains.

For each page record:

- cursor used
- number of items returned
- next cursor
- reported total

Then fetch full detail for each unique finding if the list endpoint omits detail fields.

Verify:

- Reported total equals unique finding count.
- Detail count equals unique finding count.
- Error count is zero, or every error is documented and retried.
- Severity totals add up to total.

### 5. Markdown generation

Sort findings deterministically:

1. Severity order: critical, high, medium, low, informational
2. Created/updated/commit time or stable API ordering
3. Title
4. HID/ID

Use filenames like:

```text
001-short-slug-hidprefix.md
```

Slug rules:

- Lowercase
- Replace non-alphanumeric runs with `-`
- Trim to a practical length
- Add HID/ID prefix to prevent collisions

Recommended Markdown structure:

```markdown
---
title: "<finding title>"
severity: "critical"
status: "new"
repo: "https://github.com/org/repo"
hid: "..."
id: "..."
created_at: "..."
updated_at: "..."
---

# <finding title>

## Metadata

| Field | Value |
|---|---|
| Severity | Critical |
| Status | new |
| Repo | https://github.com/org/repo |
| HID | ... |

## Summary

...

## Reason

...

## Validation

...

## Evidence / Relevant Lines

### path/to/file.ext lines 10-20

```text
...
```

## CVSS

...

## Proposed Patch

...

## Attack Path

...

## Raw JSON

Raw file: ../../raw_by_finding/critical/<filename>.json

```json
{ ... }
```
```

Use `[REDACTED]` for any credential-like values discovered in evidence or metadata.

### 6. Index generation

Create:

- `findings/README.md` with total counts and links grouped by severity
- `findings/<severity>/README.md` for each severity

The global README should include:

```text
Total: N
Critical: N
High: N
Medium: N
Low: N
Informational: N
Raw full export: ../raw_full/codex_security_findings_full.json
```

### 7. Verification

Before reporting completion, run an independent verification script that checks:

- full raw JSON parses
- detail count equals expected API total
- Markdown finding file count equals detail count
- raw per-finding JSON file count equals detail count
- per-severity Markdown counts match raw severity counts
- all README links point to existing files
- no extraction errors remain

Report final results with paths and counts.

## One-Shot Implementation Sketch

Use this as a starting point, adapting to the current API schema.

```python
# Pseudocode only. Keep credentials in browser memory; do not print them.
async def page_context_export():
    session = await fetch('/api/auth/session').then(r => r.json())
    credential = session.accessToken  # placeholder; do not print/store real values
    headers = {
      'authorization': `Bearer ${credential}`,
      'content-type': 'application/json',
    }
    findings = []
    cursor = '0'
    pages = []
    while cursor is not None:
        url = `/backend-api/aardvark/scan-findings?limit=100&cursor=${cursor}&status=new%2Ctriaged%2Cin_progress`
        res = await fetch(url, {headers})
        data = await res.json()
        findings.extend(data.items or data.findings or [])
        pages.append({cursor, count: items.length, next: data.next_cursor, total: data.total})
        cursor = data.next_cursor
    window.__codexSecurityExport = {pages, findings}
```

For large exports, pull `JSON.stringify(window.__codexSecurityExport)` in chunks through CDP rather than returning it in one evaluate call.

## Common Pitfalls

1. Trusting the visible UI count. The page may be filtered to Critical/High, while the full all-severity total is larger.
2. Using `info` instead of `informational`. This can silently omit informational findings.
3. Using screenshots/OCR for full exports. Screenshots are useful for orientation, not complete evidence capture.
4. Copying browser cookies or bearer tokens into logs or summaries. Keep auth material in browser memory only.
5. Relying on browser downloads. Large Blob downloads may not land in the intended directory; CDP chunk extraction is more reliable.
6. Forgetting to close remote debugging Chromium. CDP on `127.0.0.1:9222` can access the authenticated session locally.
7. Generating Markdown without raw JSON. Raw files preserve fields that the renderer may miss and allow regeneration.
8. Failing to reconcile counts. Always compare API total, unique IDs, detail records, Markdown files, raw JSON files, and index links.

## Completion Message Template

```text
Done.

Export root:
  <absolute path>

Main markdown index:
  <absolute path>/findings/README.md

Raw full API export:
  <absolute path>/raw_full/codex_security_findings_full.json

Raw per-finding JSON:
  <absolute path>/raw_by_finding/

Verified:
  <N> total findings
  <N> markdown finding files
  <N> per-finding raw JSON files
  <E> extraction errors
  <M> missing index links

Severity counts:
  Critical: <N>
  High: <N>
  Medium: <N>
  Low: <N>
  Informational: <N>
```

## Verification Checklist

- [ ] Used an authenticated browser context the user is authorized to access
- [ ] Did not print or save credentials/cookies/passwords
- [ ] Queried all severities, including `informational`
- [ ] Exported every page until no next cursor remained
- [ ] Wrote full raw JSON
- [ ] Wrote one raw JSON file per finding
- [ ] Wrote one Markdown file per finding
- [ ] Created global and severity README indexes
- [ ] Reconciled API total, unique IDs, detail count, Markdown count, raw-by-finding count, and severity counts
- [ ] Verified README/index links
- [ ] Closed or asked to close any remote-debugging browser process when done
