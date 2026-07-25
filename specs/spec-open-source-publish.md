# Spec: Publish interview-me as Open Source

## Overview / Problem Statement

**interview-me** is a Claude Code skill that acts as a collaborative architect — it reads a file or verbal requirement, analyzes it against your codebase, then conducts a rigorous 1-on-1 interview to produce a comprehensive, opinionated specification document.

The skill currently exists as a single file (`SKILL.md`) in a local Claude Code skills directory. The goal is to publish it as an open-source project on GitHub at [Sorbh/interview-me](https://github.com/Sorbh/interview-me.git), modeled after the presentation style of [ussumant/cache-audit](https://github.com/ussumant/cache-audit).

**Core value proposition (for README):** "When you're building alone, there's no one to challenge your assumptions. interview-me is the senior architect you wish you had on the team."

## Goals & Non-Goals

### Goals
- Publish a clean, minimal open-source repo that matches cache-audit's structure
- Make the project discoverable and understandable by developers who may not know what Claude Code skills are
- Provide clear installation instructions (curl + git clone)
- Include a speed-run GIF demo and abbreviated sample output to showcase the tool

### Non-Goals
- No examples/ or docs/ folders — keep it minimal (relaxed by D13: `specs/` holds the skill's own output as worked examples)
- No CI/CD, no build system, no dependencies
- No contribution workflow initially (no CONTRIBUTING.md)
- Not building a website or landing page

## Repository Structure

```
interview-me/
├── .claude-plugin/
│   ├── plugin.json              # Plugin manifest — name, version, description
│   └── marketplace.json         # Marketplace listing for `/plugin marketplace add`
├── skills/
│   └── interview-me/
│       ├── SKILL.md             # Interview protocol (Phases 1–6) + dispatch
│       ├── VERIFY.md            # Drift-detection protocol (`--verify`)
│       └── STYLE_PRESETS.md     # HTML/CSS template for the Artifact preview
├── specs/
│   ├── README.md                # Frames these as worked examples, not internal docs
│   ├── spec-*.md                # Specs this skill wrote for its own development
│   └── .spec-*.interview.json   # Tracked baseline + accepted-drift ledger per spec
├── assets/
│   └── interview-me-preview.gif # Speed-run GIF of a full interview session
├── .gitignore                   # Ignores the regenerable scan cache and local previews
├── README.md                    # Primary documentation and pitch
└── LICENSE                      # MIT License
```

**Structural principle.** The repo is still minimal, but "minimal" now means *no directory without a consumer* rather than *one file*. `.claude-plugin/` exists because Claude Code's plugin installer reads it; `skills/interview-me/` exists because the plugin loader requires that path. Neither is organizational preference — remove either and installation breaks. There is still no CI and no build step.

**`specs/` is the one exception, and it is a documentation choice.** No loader reads it — it fails the consumer test above. It exists because the specs have to be tracked for `--verify` to have a baseline that survives a clone (D17 in `spec-verify-mode.md`), and tracked-in-root reads as internal clutter in a public repo. Grouping them under a directory with a README turns "why is this design doc in my clone" into "this is sample output." That is worth one directory. It does not license a second one.

**Resource-file budget.** A skill may split into resource files when a section is read *on demand* rather than every invocation. `VERIFY.md` (only read when `--verify` is passed) and `STYLE_PRESETS.md` (only read when the user opts into a preview) both qualify. Content read on every invocation stays in `SKILL.md`. This is the test for any future split — not file length.

## README Structure

The README is the **entire pitch** — no other docs exist. It must do heavy lifting.

### Section Order

1. **Title + Badge + One-liner**
   - Title: `interview-me`
   - Tagline: "A Claude Code skill that turns vague requirements into production-grade specs — by interviewing you like a senior architect would."
   - Badge: A shield.io badge reading "Claude Code Skill" linking to Claude Code docs
   - One-liner context: "Claude Code skills are reusable, prompt-based tools that extend Claude Code's CLI capabilities."

2. **GIF Demo**
   - Embedded GIF (`assets/interview-me-preview.gif`) showing a speed-run (2-4x) of a complete interview session
   - Caption: brief description of what's happening

3. **Why This Exists**
   - Hook: Solo devs need a sparring partner
   - 2-3 sentences on the problem: specs are incomplete, edge cases get missed, security concerns are afterthoughts
   - Position interview-me as the opinionated architect that pushes back before code is written

4. **Key Behaviors** (Table)

   | Behavior | What It Does |
   |----------|-------------|
   | Codebase-Aware Pre-Analysis | Forks an agent to scan your project before asking a single question |
   | One Question at a Time | Deep, focused interview — never batches questions |
   | Active Pushback | Challenges contradictions, over-engineering, and missing edge cases |
   | Security Hard Blocks | Refuses to generate a spec until security concerns are addressed |
   | Coverage Tracking | Visual progress map showing which areas are explored vs. pending |
   | Resume Support | Saves interview state to JSON; pick up where you left off |
   | Auto-Split Detection | Proposes breaking large specs into linked sub-specs |
   | Task Breakdown | Generates implementation tasks (GitHub Issues, checklist, or Claude Code tasks) |

5. **Installation**

   Two installation methods:

   **Method 1: curl (recommended)**
   ```bash
   # Global (available in all projects)
   mkdir -p ~/.claude/skills/interview-me
   curl -o ~/.claude/skills/interview-me/SKILL.md \
     https://raw.githubusercontent.com/Sorbh/interview-me/main/skills/interview-me/SKILL.md

   # Per-project
   mkdir -p .claude/skills/interview-me
   curl -o .claude/skills/interview-me/SKILL.md \
     https://raw.githubusercontent.com/Sorbh/interview-me/main/skills/interview-me/SKILL.md
   ```

   **Method 2: git clone (for customization)**
   ```bash
   git clone https://github.com/Sorbh/interview-me.git
   cp interview-me/skills/interview-me/SKILL.md ~/.claude/skills/interview-me/SKILL.md
   ```

   Note: Restart your Claude Code session after installation.

6. **Usage**
   ```
   /interview-me path/to/requirements.md
   /interview-me "I want to build a user authentication system"
   ```
   Or just say: "interview me about this feature"

7. **Example Output** (Abbreviated)
   - A truncated spec output block (~15-20 lines) showing key sections: Overview, Goals, Security Considerations, Decisions Log
   - Truncated with `...` to suggest depth

8. **Requirements**
   - Claude Code CLI
   - That's it (no other dependencies)

9. **License**
   - MIT

## GitHub Repository Metadata

- **Description**: "A Claude Code skill that turns vague requirements into production-grade specs — by interviewing you like a senior architect would."
- **Topics/Tags**: `claude-code`, `claude`, `ai-tools`, `llm`, `prompt-engineering`, `specification`, `developer-tools`
- **Website**: (none)

## GIF Demo Specification

- **Content**: A real interview session recorded at normal speed, then sped up 2-4x
- **Should show**: Pre-analysis brief appearing → Coverage tracker → 2-3 interview questions with AskUserQuestion → A pushback moment → Final spec output
- **Format**: GIF, placed in `assets/interview-me-preview.gif`
- **Size**: Keep under 5MB for fast loading
- **Recording tool**: Suggestion — use a terminal recording tool like `vhs`, `asciinema`, or screen recording + gifski

## License

MIT License with copyright holder: Saurabh Kumar (or preferred name from GitHub profile).

## Dependency Graph & Implementation Order

```
1. Initialize git repo in project directory
   └── 2. Copy SKILL.md into interview-me/ subdirectory
       └── 3. Create LICENSE file (MIT)
           └── 4. Write README.md (all sections except GIF — use placeholder)
               └── 5. Create assets/ directory with GIF placeholder note
                   └── 6. Push to GitHub (Sorbh/interview-me)
                       └── 7. Set GitHub repo description and topics
                           └── 8. Record and add GIF demo (separate task)
```

Steps 1-7 can be done in this session. Step 8 requires the user to record the GIF separately.

## Decisions Log

| ID | Topic | Decision | Rationale | Source | Date |
|---|-------|----------|-----------|--------|------|
| D1 | Target audience | Broad dev community | Maximize reach; explains Claude Code skills for newcomers | Interview | 2026-02-21 |
| D2 | Showcase format | GIF/video demo (speed-run) | Interactive nature of the skill is best shown visually | Interview | 2026-02-21 |
| D3 | Repo structure | Minimal (match cache-audit) | Single-file skill doesn't warrant complexity; README carries the pitch. **Superseded by D11.** | Interview | 2026-02-21 |
| D4 | Pain point hook | "Solo devs need a sparring partner" | Personal, relatable, immediately communicates value | Interview | 2026-02-21 |
| D5 | Feature presentation | Key behaviors table | Scannable, punchy, matches cache-audit style | Interview | 2026-02-21 |
| D6 | Claude Code context | Badge + one-liner | Non-intrusive; curious readers can click through | Interview | 2026-02-21 |
| D7 | Installation | curl one-liners + git clone | Proven pattern from cache-audit, plus clone for tinkerers | Interview | 2026-02-21 |
| D8 | Sample output | Abbreviated in README | Gives instant "aha" for skimmers; GIF shows full experience | Interview | 2026-02-21 |
| D9 | License | MIT | Most permissive; matches cache-audit and ecosystem norms | Interview | 2026-02-21 |
| D10 | GitHub tags | AI-focused | claude-code, claude, ai-tools, llm, prompt-engineering, specification, developer-tools | Interview | 2026-02-21 |
| D11 | Repo structure | Plugin layout, minimal by consumer | Plugin distribution requires `.claude-plugin/` and `skills/<name>/`; "minimal" is redefined as no directory without a consumer, superseding D3 | Drift Accepted | 2026-07-25 |
| D12 | Skill file splitting | On-demand reads only | `VERIFY.md` and `STYLE_PRESETS.md` load only when their mode is triggered; always-read content stays in `SKILL.md` | Drift Accepted | 2026-07-25 |
| D13 | Spec placement | `specs/` with a framing README | Specs must be tracked so `--verify` has a baseline surviving a clone (D17, spec-verify-mode), but tracked-in-root reads as internal clutter in a public repo. Knowingly fails D11's consumer test — a documentation choice, not a structural one. Relaxes the examples/docs non-goal | Interview | 2026-07-26 |
