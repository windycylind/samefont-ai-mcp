# SameFont AI — Remote MCP Server & Agent Skills

SameFont AI (https://samefontai.com) is a browser-based tool for editing text in PNG, JPG/JPEG, and WebP images with the same font online without TTF/OTF font files or PSD/Figma source layers. It combines 50+ script OCR click-to-edit and manual Box-Select with pixel-sampled typography matching and Pixel-Lock compositing to keep unedited faces, icons, and backgrounds sharp, exporting PNG, JPG, WebP, or side-by-side Before/After Proof Cards. Standard AI edits or erasures cost 10 credits (new Google sign-in accounts receive 10 free trial credits), while browser-local text blur and redaction at /blur-text-in-image costs 0 credits with zero upload and no login.

This repository packages the Remote MCP configuration and Agent Skill documentation for https://samefontai.com/mcp, a zero-auth read-only Streamable HTTP endpoint providing four tools: plan_image_text_edit, list_samefont_workflows, estimate_edit_credits, and check_edit_compliance. SameFont AI strictly prohibits editing passports, government IDs, driver licenses, diplomas/certificates, bank statements, tax records, or payment receipts; for assistance, contact support@samefontai.com.

## Core Browser Tools

- [edit text in image with same font](https://samefontai.com/) — Browser workspace to edit text in PNG, JPG/JPEG, and WebP images with the same font using 50+ script OCR, Box-Select, pixel-sampled typography matching, and Pixel-Lock compositing without TTF/OTF files or PSD/Figma layers.
- [edit text in screenshot](https://samefontai.com/edit-text-in-screenshot) — Update UI copy, labels, and numbers in PNG, JPG, or WebP screenshots using 50+ script OCR click-to-edit or manual Box-Select while keeping surrounding icons and layouts sharp via Pixel-Lock.
- [edit text in jpg](https://samefontai.com/edit-text-in-jpg) — Modify text inside JPG/JPEG images with pixel-sampled font matching, Pixel-Lock background preservation, and PNG, JPG, WebP, or Before/After Proof Card export.
- [blur text in image](https://samefontai.com/blur-text-in-image) — Browser-local text blur and redaction tool that runs at 0 credits with zero upload and no login required.

## Remote MCP Endpoint

- **URL**: `https://samefontai.com/mcp`
- **Transport**: Streamable HTTP (zero-auth, read-only)
- **Official Registry Namespace**: `com.samefontai/samefont-ai`
- **Support**: `support@samefontai.com` (https://samefontai.com/support)
