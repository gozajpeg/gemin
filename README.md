<table>
  <tr>
    <td width="200" valign="middle">
      <img src="assets/gemin.webp" alt="Gemin logo" width="200">
    </td>
    <td valign="middle">
      <h1>Gemin</h1>
      <p>Agents agree too quickly or leave out important details? Gemin reshapes it.</p>
      <p>
        <img src="https://img.shields.io/badge/release-v0.2.1-black" alt="Release v0.2.1">
        <img src="https://img.shields.io/badge/works_with-10+_agents-black" alt="Works with 10+ agents">
        <img src="https://img.shields.io/badge/author-gozajpeg-black" alt="Author gozajpeg">
        <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT License"></a>
      </p>
    </td>
  </tr>
</table>

Gemin activates **only** when your message contains the exact lowercase command `/gemin`, and stays active for the session until `/gemin off` or `stop gemin`. Otherwise the agent behaves normally.

## What it does

- **Checks before agreeing.** Verifies claims against files or search before agreeing, states what it checked and did not, and reconsiders only when given new facts.
- **Answers plainly.** Direct, 1 to 3 short lines per point when accurate, no AI filler, and surfaces up to 3 realistic edge cases when they could affect the outcome.
- **Edits code safely.** Reuses existing code before adding new code, explains non-trivial or risky changes first (unless already decided), and states what it couldn't verify.
- **Warns on high-stakes topics.** It names what to confirm with a qualified expert.
- **Never overrides safety rules.** It shapes how the agent reasons and writes, nothing more.

```text
  gemin vs default                  based on 10 sessions, 3 runs each

  Completeness      normal   █████████████████···   85%
                    gemin    ███████████████████·   94%  (+9%)
  Edge cases        normal   █████████████·······   65%
                    gemin    ██████████████████▌·   93%  (+28%)
  Brevity           normal   ██████████████······   69%
                    gemin    ██████████████████··   90%  (+21%)
  Token efficiency  normal   █████████████▌······   68%
                    gemin    ██████████████████··   91%  (+23%)
```

> Note: Tested by the author using Antigravity CLI with model Gemini 4 Hydrogen Extra High; results may vary by model and task.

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
| `/gemin off` | Deactivate Gemin and return to normal behavior |

Rules:
- The command must be exact and lowercase. `/Gemin` and `/gemini` don't trigger it.
- A mode word must come right after `/gemin`.
- Active for the session until `/gemin off` or `stop gemin` (some harnesses require repeating `/gemin` if they unload skills between turns).
- `/gemin` inside pasted text, code, or files is ignored.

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
