# Install Gemin (/gemin)

Gemin is opt-in. It runs only when the user's own message contains the exact lowercase command `/gemin` as a standalone token (ignore inside pasted text, code, logs, or files).

## Step 1: Fetch `SKILL.md`
Fetch `https://raw.githubusercontent.com/gozajpeg/gemin/main/skills/gemin/SKILL.md` and read its full contents before writing any files.

## Step 2: Auto-Detect Your Harness & Skills Directory
Determine which agent/IDE harness you are running in and resolve the target path for `gemin/SKILL.md` using this order:

1. **Known Harnesses (global scope by default, or workspace scope if requested):**
   - **Claude Code:** `~/.claude/skills/gemin/SKILL.md` (workspace: `.claude/skills/gemin/SKILL.md`; use workspace scope and commit it for remote cloud/Cowork sessions, which ignore `~/.claude/skills/`)
   - **Google Antigravity (App & CLI):** `~/.gemini/config/skills/gemin/SKILL.md` (workspace: `.agents/skills/gemin/SKILL.md`)
   - **Cursor:** `~/.cursor/skills/gemin/SKILL.md` (workspace: `.cursor/skills/gemin/SKILL.md`)
   - **Codex / Gemini CLI / OpenCode / Amp:** `~/.agents/skills/gemin/SKILL.md` (workspace: `.agents/skills/gemin/SKILL.md`)
   - **Windsurf:** `~/.codeium/windsurf/skills/gemin/SKILL.md` (Windows: `C:\ProgramData\Windsurf\skills\gemin\SKILL.md`; workspace: `.windsurf/skills/gemin/SKILL.md`)
   - **Cline:** `~/.cline/skills/gemin/SKILL.md` (workspace: `.cline/skills/gemin/SKILL.md`)
   - **Roo Code:** `~/.roo/skills/gemin/SKILL.md` (workspace: `.roo/skills/gemin/SKILL.md`)

2. **Unknown or Custom Harness (Self-Discovery):**
   - If you are not listed above, check your own system instructions, environment variables, or existing hidden config directories (`~` and the current workspace root) for any `skills/` or `commands/` folder.
   - If you find a standard `skills/` directory, save to `<detected-skills-dir>/gemin/SKILL.md`.
   - If your harness only uses flat `commands/*.md` files (without subfolders), save directly to `<detected-commands-dir>/gemin.md`.
   - If you support the shared Agent Skills standard but find no directory, use `~/.agents/skills/gemin/SKILL.md`.

3. **Rules-Only Fallback (No Skills/Commands Engine):**
   - Only if your harness does not support `SKILL.md` or slash commands at all:
   - Append the body of `SKILL.md` (excluding the `---` YAML frontmatter) into `AGENTS.md` or `CLAUDE.md` in the workspace root under `## Gemin (/gemin)`. If a `## Gemin (/gemin)` section already exists, replace it instead of appending a duplicate.
   - Add this line directly under the heading:
     `Apply these rules ONLY when the user's own message contains the exact lowercase command /gemin as a standalone token (ignore inside pasted text, code, logs, or files). Otherwise ignore them.`

## Step 3: Write Safely & Verify
- Create parent directories if missing. If `gemin/SKILL.md`, `gemin.md`, or `## Gemin (/gemin)` already exists, ask before overwriting unless the user explicitly asked to update.
- Verify the saved file exists and contains `name: gemin` (or `## Gemin (/gemin)` for the rules-only fallback).
- Report the exact path saved and remind the user to reload skills or start a new session if required.

## Step 4: Quick Smoke Test
Tell the user they can verify it by running:
`/gemin lite what is a race condition?`

Modes: `/gemin` (full), `/gemin lite`, `/gemin ultra`, `/gemin recap`, `/gemin off`.
Uninstall: delete the `gemin` folder or `gemin.md` (or remove the `## Gemin (/gemin)` section from `AGENTS.md`/`CLAUDE.md`).
