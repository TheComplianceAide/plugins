---
name: complianceaide
description: Use ComplianceAide MCP to connect licensed workspaces, verify Shared Evidence Sync, import evidence, run assessments, fetch assessment results, create policies or reports, and maintain a cybersecurity compliance program from Codex.
---

# ComplianceAide

Use this skill when the user wants Codex to operate ComplianceAide through the ComplianceAide MCP service.

## Operating Rules

- Treat ComplianceAide as a production compliance workspace, not a demo.
- Keep responses human-readable. Do not expose raw API payloads unless the user asks for debugging detail.
- Never ask the user for workspace cookies, browser local storage, raw session headers, or internal scoped tokens.
- Do not use one-off Share Agent Task links as the normal login path.
- Evidence-backed work requires verified Shared Evidence Sync. If sync is not ready, explain that the agent needs the shared folder connection before it can assess evidence.
- A no-evidence baseline assessment is allowed only when the user explicitly asks for it.
- Prefer short status checks and artifact references over returning full evidence packs or large reports into chat.
- After starting async work, poll or fetch the result before claiming it is complete.

## Setup Flow

1. Ask the user to sign in to ComplianceAide and open the target workspace.
2. Ask the user to open **Connect AI Agent** in the workspace.
3. Follow the plugin or MCP connection flow shown by ComplianceAide.
4. Ask the user to open **Shared Evidence Sync** and connect a customer-owned evidence folder.
5. Verify the sync state before running an assessment.

Plain-language setup copy:

> Connect AI Agent lets Codex use your ComplianceAide workspace. Shared Evidence Sync is required when you want Codex to assess your actual evidence. Without it, Codex can only run a no-evidence baseline.

## Common User Workflows

### Run an Evidence-Backed Assessment

1. Confirm the workspace is connected.
2. Confirm Shared Evidence Sync is verified.
3. Refresh or import the shared evidence context.
4. Ask which framework to use if the user has not selected one.
5. Run the assessment.
6. Poll until the assessment is ready.
7. Fetch the assessment.
8. Summarize findings, priorities, and next steps in plain English.

### Create or Update Policies

1. Confirm the workspace and Shared Evidence Sync state.
2. Identify the selected framework and existing policy evidence.
3. Create only missing or stale policy documents unless the user asks for a specific policy.
4. Prefer writing outputs back to the connected customer-owned shared folder when available.
5. Return a concise output reference and tell the user where to find the file.

### Maintain a Security Program

1. Check framework, shared evidence status, and quarterly program state.
2. Verify whether assessments or policies are due.
3. Run only the needed assessment or policy generation jobs.
4. Fetch results before making recommendations.
5. Explain what changed and what the user should review next.

## Failure Handling

- If the tool says Shared Evidence Sync is missing, tell the user exactly where to enable it.
- If a job is queued or running, wait and poll before calling it failed.
- If an assessment fails because the upstream LLM provider is unavailable, retry according to the tool response and report the failure plainly if retries are exhausted.
- If an output reference is missing, fetch the job or artifact status before asking the user to rerun it.

## What Good Looks Like

A successful session should sound like:

> I found your workspace, verified Shared Evidence Sync, imported the latest evidence, ran the CMMC Level 1 assessment, fetched the completed HTML report, and created the missing Asset Management Policy in your shared folder.
