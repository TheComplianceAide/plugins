# ComplianceAide

ComplianceAide lets Codex work with a licensed ComplianceAide workspace through the production ComplianceAide MCP service.

Use it to:

- Verify that the workspace is connected and licensed.
- Confirm Shared Evidence Sync is ready.
- Import evidence from a customer-owned shared folder.
- Run evidence-backed compliance assessments.
- Fetch and discuss completed assessment results.
- Create policies, reports, and other compliance artifacts.
- Return clear output references instead of dumping large evidence packs into chat.

## Setup

1. Sign in to ComplianceAide.
2. Open the workspace you want Codex to use.
3. Open **Connect AI Agent**.
4. Follow the setup flow to connect this plugin.
5. Open **Shared Evidence Sync** and connect the customer-owned evidence folder.
6. Run a sync test before asking Codex to run an evidence-backed assessment.

If Shared Evidence Sync is not verified, Codex should not run an evidence-backed assessment. Ask the user to connect or repair Shared Evidence Sync first, or explicitly confirm that they want a no-evidence baseline assessment.

## MCP endpoint

Production MCP endpoint:

```text
https://tca-msp-mcp-agent-2171.azurewebsites.net/mcp
```

The MCP service handles workspace authorization through ComplianceAide. Do not paste raw workspace cookies, browser-local storage, or one-off Share Agent Task links into prompts.
