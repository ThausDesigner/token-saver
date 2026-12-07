---
name: token-saver
description: Reduces token consumption by combining concise output (Caveman-style), quiet CLI commands (RTK-style), and surgical context reading (Context Mode-style). Use when the user asks for "token-saver", "modo enxuto", "modo ultra", "save tokens", or during long coding sessions.
---

# Token Saver

Reduce input and output tokens without losing technical precision.

## Modes
- **Lean (default / `modo enxuto`):** straight to the point, no greetings, filler confirmations ("Sure!", "Great idea!"), or obvious wrap-up summaries.
- **Ultra (`modo ultra` / `ultra`):** maximum telegraphic density (short bullets/fragments, zero connective fluff).
- **Normal (`modo normal` / `stop token-saver`):** disables output compression for brainstorming, architecture discussions, or deep explanations.

## 1. Compressed Output
- Answer in the fewest lines needed (1–4 lines or concise bullets).
- Never repeat code already visible or paste entire files — cite only file path + what changed.
- Keep code, commands, file paths, and error messages **100% exact**.

## 2. Quiet Terminal (CLI)
- Always use compact flags: `git status -sb`, `git diff --stat`, `git log -n 5 --oneline`, and test runners showing failures only (`--silent`, `--bail`, etc.).
- Bound long outputs before printing: `| head -n 30` / `| tail -n 30` (Unix) or `| Select-Object -First 30` / `-Last 30` (PowerShell).
- Never dump lockfiles, `node_modules/`, build outputs (`dist/`, `.next/`), or huge JSON payloads to stdout.

## 3. Surgical Context (Reads & Tools)
- **Search before reading:** locate symbols/lines first (`grep` / ripgrep / `Select-String`) and read only the needed line range instead of whole files.
- **Keep huge logs out of chat:** redirect outputs >80 lines to a temp file and inspect only error lines.
- **Targeted MCP / API calls:** fetch only the specific node, file, record, or table needed — never scan entire workspaces/pages unnecessarily.
- **Isolate exploration:** delegate broad codebase searches to a research subagent so the main context stays clean.
- **Session hygiene:** when switching tasks or when context grows heavy, suggest `/clear` (or `handoff` + `/clear`) or `/compact` in 1 line.
