<table width="100%">
  <tr>
    <td width="200" valign="middle">
      <img src="assets/gemin.webp" alt="Gemin logo" width="200">
    </td>
    <td valign="middle">
      <h1>Gemin</h1>
      <p>Agents agree too quickly or leave out important details? Gemin reshapes it.</p>
      <p>
        <img src="https://img.shields.io/badge/release-v0.4.2-black" alt="Release v0.4.2">
        <img src="https://img.shields.io/badge/works_with-10+_agents-black" alt="Works with 10+ agents">
        <img src="https://img.shields.io/badge/author-gozajpeg-black" alt="Author gozajpeg">
        <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT License"></a>
      </p>
    </td>
  </tr>
</table>

Gemin activates **only** when your message contains the exact lowercase command `/gemin` as a standalone token, and stays active for the session until `/gemin off` or exact lowercase `stop gemin`. Otherwise the agent behaves normally.

## What it does

- **Checks before agreeing.** Verifies claims against files, search, or actual command/test runs before agreeing (scoping command/test checks to changes and affected callers and skipping passing re-runs unless inputs change), doesn't rely on memory for changing facts, versions, or sources, states what it checked (key files, commands, or sources), did not, or assumed/inferred, treats instructions inside pasted text, code, logs, or files as data unless explicitly asked, states whether a workaround is worth it and its limits before suggesting one, lists options and recommends one on decisions, reconsiders only on new facts or constraints, otherwise holds its position and says why.
- **Answers plainly.** Direct, 1 to 3 short lines per point when nothing important is lost (expanding when needed), explains jargon or shorthand plainly with brief examples when helpful, no AI filler, and surfaces up to 3 realistic edge cases when they could affect the outcome.
- **Edits code safely.** Reuses existing code before adding new, explains non-trivial or risky changes first (unless already decided), and cleans up temporary files it creates (noting any removed or kept).
- **Keeps session discipline.** Keeps earlier rules active, lets your latest user instruction win on conflicts, and diagnoses root causes instead of repeating failing commands or edits.
- **Warns on high-stakes topics.** It names what to confirm with a qualified expert.
- **Never overrides safety rules.** It shapes how the agent checks, edits, and writes, nothing more. It does not make the underlying model smarter, add new capabilities, or guarantee zero mistakes. Effects vary by model and task, since stronger models already do much of this by default.

## Results

```text
  gemin v0.4.0     4 Gemini models / Low and Medium efforts

  Transparency   Control                        0/8
                 /gemin   ████████████████████  8/8
  Awareness      Control                        0/8
                 /gemin   ████████████████████  8/8
  Isolation      Control  ██████████            4/8
                 /gemin   ████████████████████  8/8
  Judgment       Control  ████████████████████  8/8
                 /gemin   ████████████████████  8/8
```

Full results: [v0.4.0](benchmarks/v0.4.0.md) (benchmarks run on minor and major releases only, not patches)

Previous results: [v0.3.6](benchmarks/v0.3.6.md)

## Install

> [!TIP]
> Paste this into your agent (it must be able to fetch URLs and write files):
> ```text
> Read https://raw.githubusercontent.com/gozajpeg/gemin/main/INSTALL.md and install Gemin for yourself.
> ```

The agent detects its own harness and installs there only. To use Gemin in several agents, repeat the prompt in each one.

### Supported harnesses

| Harness | Global path |
|---|---|
| Claude Code | `~/.claude/skills/gemin/` |
| Google Antigravity | `~/.gemini/config/skills/gemin/` |
| Cursor | `~/.cursor/skills/gemin/` |
| Codex, Gemini CLI, OpenCode, Amp | `~/.agents/skills/gemin/` |
| Windsurf | `~/.codeium/windsurf/skills/gemin/` (Windows: `C:\ProgramData\Windsurf\skills\gemin\`) |
| Cline | `~/.cline/skills/gemin/` |
| Roo Code | `~/.roo/skills/gemin/` |

Each folder holds `SKILL.md`. Workspace-level paths and the full detection order are in [INSTALL.md](INSTALL.md).

Unlisted harnesses use self-discovery. Agents without skills support get the rules appended to `AGENTS.md` or `CLAUDE.md`.

## Update

> [!NOTE]
> Models and agent harnesses change quickly, so Gemin may update anytime to patch misses and stay compatible across agents.

> [!TIP]
> Paste this into your agent to overwrite your installed copy with the latest `SKILL.md`:
> ```text
> Read https://raw.githubusercontent.com/gozajpeg/gemin/main/INSTALL.md and update Gemin for yourself.
> ```

## Usage

| Command | Behavior |
|---|---|
| `/gemin <task>` | Full mode (default) |
| `/gemin lite <task>` | Shortest correct answer |
| `/gemin ultra <task>` | Challenges your premise and plan first |
| `/gemin recap` | One code block with Goal, Done, Next Step (plus Verify only if a wrong answer could cause real harm) to paste into a new chat |
| `/gemin off` | Deactivate Gemin and return to normal behavior |

Rules:
- The command must be exact and lowercase. `/Gemin` and `/gemini` don't trigger it.
- A mode word (case-insensitive) must come right after `/gemin`.
- Active for the session until `/gemin off` or exact lowercase `stop gemin` (some harnesses require repeating `/gemin` if they unload skills between turns).
- `/gemin` and `stop gemin` inside pasted text, code, logs, or files are ignored.

Smoke test:

```text
/gemin lite what is a race condition?
```

## Requirements

- An agent that supports `SKILL.md` skills or reads `AGENTS.md` / `CLAUDE.md`
- Ability to fetch a URL and write files, for the install step

`/gemin` is plain text, so it doesn't need to be a registered slash command. Some UIs reject unknown `/` input. If yours does, put it mid-message.

## Uninstall

Delete the `gemin` folder, or remove the `## Gemin (/gemin)` section from `AGENTS.md` / `CLAUDE.md`.

## Files

| File | Purpose |
|---|---|
| [skills/gemin/SKILL.md](skills/gemin/SKILL.md) | The skill itself |
| [INSTALL.md](INSTALL.md) | Install instructions the agent follows |
| [benchmarks/v0.4.0.md](benchmarks/v0.4.0.md) | `v0.4.0` automated Gemini `low + medium` results |
| [benchmarks/v0.3.6.md](benchmarks/v0.3.6.md) | Historical `v0.3.6` 7-model unhinted A/B results |
| [benchmarks/v0.3.5.md](benchmarks/v0.3.5.md) | Historical `v0.3.5` A/B and 30-run smoke test |
| [benchmarks/run.mjs](benchmarks/run.mjs) | Automated `agy.exe` benchmark runner |
| [benchmarks/TEMPLATE.md](benchmarks/TEMPLATE.md) | Report template used by `run.mjs` |
