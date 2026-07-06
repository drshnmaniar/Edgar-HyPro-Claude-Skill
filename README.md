# Edgar HyPro Skill

A Claude [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns Claude into an expert assistant and troubleshooter for **Edgar HyPro** — the hydrogen process chain simulation and optimization software by [FI Freiberg Institut](https://go-edgar.de) — with the **Edgar HyPro 2.12 handout** bundled as structured reference knowledge, so answers are grounded in the official documentation instead of guesswork.

## What it can help with

- **How-to workflows** — creating projects, plant-configuration templates, using the Data Manager, running an LCOH optimization vs. an individual simulation, reading the KPI dashboard, energy balance, progression charts and economic results, and comparing variants.
- **Component configuration** — settings, valid ranges, and Edgar's recommended values for every system component: power generation (on-site / off-site / grid), battery storage, electrolyzer, LP/HP gas storage, fuel cell, compressor, H2 consumers, trailer/MEGC filling stations, electricity consumers, pipes, and economic data.
- **Troubleshooting** — symptom → cause → fix for common issues: yellow warning sign on the LCOH result, optimization not converging, a fuel cell with 0 operating hours or a missing on/off button, unmet coverage ratios, CSV/decimal problems in Excel, and more. Many "bugs" are intended behavior — the skill knows which.
- **Concepts & formulas** — LCOH, TOTEX/CAPEX/OPEX, coverage ratios, C-rate, Woehler diagram, load behavior and preferred load point, compressor characteristic diagram, operating modes, discount/inflation rates.
- **Escalation** — official support contacts and Edgar's live web resources (FAQ, release notes, tutorials), and when to search them instead of the handout.

## Repository contents

```
Edgar skill/
├── edgar-hypro/                          # The skill (source folder)
│   ├── SKILL.md                          # Entry point: metadata + instructions for Claude
│   └── references/
│       ├── workflows.md                  # End-to-end how-tos: projects, Data Manager, optimization, results
│       ├── components.md                 # Every component's settings and recommendations
│       ├── troubleshooting.md            # Symptom → cause → fix
│       ├── concepts.md                   # Glossary and formulas
│       ├── official-resources.md         # Support contacts and go-edgar.de resources
│       └── handout-fulltext.txt          # Full extracted text of the 2.12 handout
├── edgar-hypro.skill                     # Packaged skill (zip of the folder above)
└── HyPro_Handout_R212_eng_*.pdf          # Original handout PDF (source material, not part of the skill)
```

Claude reads `SKILL.md` first, then loads only the reference file that matches the question — this keeps context small while staying accurate.

## Installation

### Claude.ai / Claude Desktop

1. Go to **Settings → Capabilities → Skills** (requires a plan with skills enabled).
2. Upload `Edgar skill/edgar-hypro.skill`.
3. Start a new conversation — the skill activates automatically on Edgar HyPro questions.

### Claude Code

Copy the skill folder into your skills directory:

- **Personal** (all projects): `~/.claude/skills/edgar-hypro/`
- **Project** (this repo only): `.claude/skills/edgar-hypro/`

```powershell
# Personal install on Windows
Copy-Item -Recurse "Edgar skill\edgar-hypro" "$HOME\.claude\skills\edgar-hypro"
```

Restart Claude Code; the skill is picked up automatically.

## Usage

Just ask — the skill triggers whenever the question is about Edgar HyPro, even if you only name an Edgar concept (LCOH, electrolysis cascade, Woehler diagram, C-rate). Examples:

- *"How do I set up an LCOH optimization in Edgar HyPro?"*
- *"My fuel cell shows 0 operating hours — why?"*
- *"There's a yellow warning sign on my optimization result. What does it mean?"*
- *"What initial fill level should the LP storage have during optimization, and why?"*
- *"What does a 0.5 C-rate mean for my battery?"*
- *"Exported CSV shows the decimals wrong in Excel."*

By default Claude answers from the bundled 2.12 handout. Ask explicitly for online info ("check the release notes", "what's new in the latest version") to have it search go-edgar.de.

## Scope & limitations

- The bundled knowledge covers **Edgar HyPro version 2.12** (handout dated 2026). Newer releases may differ — ask Claude to check the release notes for post-2.12 changes.
- Claude cannot run Edgar HyPro or see your project; answers are based on what you describe plus the handout.
- Plant-safety and investment decisions should be validated by qualified engineers and your own data.

## Updating the skill

1. Edit the files under `Edgar skill/edgar-hypro/` (keep `SKILL.md` frontmatter valid: `name` lowercase-hyphenated, `description` ≤ 1024 characters).
2. Repackage — the `.skill` file is a zip of the folder with the `edgar-hypro/` directory as its root:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
Remove-Item "Edgar skill\edgar-hypro.skill" -Force
[System.IO.Compression.ZipFile]::CreateFromDirectory(
  "Edgar skill\edgar-hypro",
  "Edgar skill\edgar-hypro.skill",
  [System.IO.Compression.CompressionLevel]::Optimal,
  $true)
```

3. Re-upload the new `.skill` file (Claude.ai) or re-copy the folder (Claude Code).

## Support

For Edgar HyPro itself (not this skill): use the in-app support button, or email `h2_support@edgar.energy`. Full contacts are in `references/official-resources.md`.
