# n8n Workflow Template for SameFont AI Remote MCP

Import [`n8n-samefont-ai-mcp.json`](./n8n-samefont-ai-mcp.json) directly into n8n (v1.88+ with the built-in **MCP Client Tool** node) to connect any n8n AI Agent to [SameFont AI](https://samefontai.com/) (`https://samefontai.com/mcp`) with zero API keys or authentication.

## What this n8n workflow does

1. Runs `check_edit_compliance` to block prohibited official documents (passports, government IDs, bank statements, diplomas, receipts) and suggest browser-local redaction at [blur text in image](https://samefontai.com/blur-text-in-image) instead.
2. Calls `plan_image_text_edit` to pick the matching browser route ([edit text in image with same font](https://samefontai.com/), [edit text in screenshot](https://samefontai.com/edit-text-in-screenshot), or [edit text in jpg](https://samefontai.com/edit-text-in-jpg)), OCR vs manual Box-Select strategy, and recommended export format.
3. Calls `estimate_edit_credits` to estimate credit needs (`0` credits for local blur; `10` credits per standard AI edit with `10` free trial credits on new Google sign-in).
