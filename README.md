<table>
  <tr>
    <td width="200" valign="middle">
      <img src="assets/gemin.webp" alt="Gemin logo" width="200">
    </td>
    <td valign="middle">
      <h1>Gemin</h1>
      <p>An opt-in skill that reshapes how AI agents check, reason, and answer.</p>
      <p>
        <img src="https://img.shields.io/badge/release-v0.1.1-black" alt="Release v0.1.1">
        <img src="https://img.shields.io/badge/works_with-10+_agents-black" alt="Works with 10+ agents">
        <img src="https://img.shields.io/badge/author-gozajpeg-black" alt="Author gozajpeg">
        <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT License"></a>
      </p>
    </td>
  </tr>
</table>

Gemin runs **only** when your message contains the exact lowercase command `/gemin`. Otherwise the agent behaves normally.

## What it does

- **Picks a working role** (reviewer, debugger, designer, and so on) and shows it as a one-line label (skipped on single yes/no or one-phrase replies).
- **Checks before agreeing.** It verifies unsupported claims against files or search instead of accepting them, and it holds its answer under pushback unless you bring new information.
- **Answers plainly.** Short reasoning, direct instructions, no filler, and a complete deliverable with realistic edge cases and fixes.
- **Edits code minimally.** It explains the root cause and proposed fix before editing, makes the smallest change that works without stripping safety guards, and says what it couldn't verify.
- **Warns on high-stakes topics.** It names what to confirm with a qualified expert.
- **Never overrides safety rules.** It shapes how the agent reasons and writes, nothing more.

```text
  gemin vs default                  qualitative · 5 prompts · 5 sessions

  Completeness    normal    ████████████████····  4.0/5
                  gemin     ████████████████████  5.0/5
  Defensive code  normal    █████████████·······  3.3/5
                  gemin     ████████████████████  5.0/5
  Brevity         normal    █████████████████▌··  4.4/5
                  full      ██████████████······  3.5/5
                  lite      ████████████████████  5.0/5
```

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
| `/gemin recap` | One code block with Goal, Done, Next Step to paste into a new chat |

Rules:
- The command must be exact and lowercase. `/Gemin` and `/gemini` don't trigger it.
- A mode word must come right after `/gemin`.
- It applies to that one message only.
- `/gemin` inside pasted text, code, or files is ignored.

Smoke test:

```text
/gemin lite what is a race condition?
```

You should get a `Role:` label and a short answer.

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
