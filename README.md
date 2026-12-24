# Agent Skills

Personal skills for coding, technical documentation, and communication.

| Skill | Purpose |
|---|---|
| [concise-code](skills/concise-code/SKILL.md) | Write clear code with minimal unnecessary complexity. |
| [technical-docs](skills/technical-docs/SKILL.md) | Write compact documentation using bullets, tables, formulas, and diagrams where useful. |
| [adhd-friendly](skills/adhd-friendly/SKILL.md) | Use Chinese by default, lead with the answer, make steps actionable, and preserve necessary technical depth. |

## Claude Code on Linux / Jetson

These skills are Markdown instructions and have no CUDA or GPU dependencies. Run the setup as the same Linux user that runs Claude Code, without sudo. Claude Code must already be installed and working.

### 1. Clone the repository

```bash
git clone https://github.com/Hongyi-Sam-Dong/agent-skills.git "$HOME/agent-skills"
```

If that directory is already this repository, update it with `git -C "$HOME/agent-skills" pull --ff-only` instead. Do not replace an unrelated directory.

### 2. Register the three personal skills

Paste this entire block into Bash. It uses symlinks so future pulls update the installed skills. It checks for conflicting destinations before creating links and never replaces an existing skill.

```bash
(
  set -eu
  repo="$HOME/agent-skills"
  config_dir="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
  names=(concise-code technical-docs adhd-friendly)

  for name in "${names[@]}"; do
    test -f "$repo/skills/$name/SKILL.md"
    target="$config_dir/skills/$name"
    if [ -e "$target" ] || [ -L "$target" ]; then
      if [ "$(readlink -f "$target")" != "$(readlink -f "$repo/skills/$name")" ]; then
        printf 'Existing skill needs manual review: %s\n' "$target" >&2
        exit 1
      fi
    fi
  done

  mkdir -p "$config_dir/skills"
  for name in "${names[@]}"; do
    target="$config_dir/skills/$name"
    if [ ! -e "$target" ] && [ ! -L "$target" ]; then
      ln -s "$repo/skills/$name" "$target"
    fi
  done
)
```

### 3. Enable the communication preference by default

A discoverable skill is not guaranteed to load on every turn. Import the ADHD skill from your user-level `CLAUDE.md` to make it available at session start across projects. The following appends the import once and preserves existing instructions. Run it after step 2 succeeds.

```bash
(
  set -eu
  config_dir="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
  test -f "$config_dir/skills/adhd-friendly/SKILL.md"
  instructions="$config_dir/CLAUDE.md"
  import='@skills/adhd-friendly/SKILL.md'
  touch "$instructions"
  if ! grep -Fxq "$import" "$instructions"; then
    printf '\n%s\n' "$import" >> "$instructions"
  fi
)
```

The two coding/documentation skills remain available on demand. If you also want their complete instructions loaded at every session start, add these lines to the same user-level `CLAUDE.md`:

```text
@skills/concise-code/SKILL.md
@skills/technical-docs/SKILL.md
```

### 4. Verify in Claude Code

Start a new Claude Code session from a project directory.

- Use `/memory` to inspect loaded instruction files. If Claude asks for approval to load an external import, approve the intended skill file.
- Type `/` and check that `adhd-friendly`, `concise-code`, and `technical-docs` are available.
- Try `/adhd-friendly` or ask for a short explanation with numbered steps.
- Say `normal mode`, `普通模式`, or `stop adhd mode` to suspend the communication style for that conversation.
- Say `ADHD mode` or `开启 ADHD 模式` to resume.

Instructions guide model behavior; they are not deterministic enforcement.

### Future updates

```bash
git -C "$HOME/agent-skills" pull --ff-only
```

The existing symlinks continue to point to the updated files. Start a new session to verify updated default instructions. If a future update introduces additional skill folders, register those separately.

References: [Claude Code skills](https://code.claude.com/docs/en/skills), [Claude Code memory and imports](https://code.claude.com/docs/en/memory).

## Other agents

- Install the relevant skill folder through your tool's supported skill mechanism.
- Keep `SKILL.md` and any supporting resources together.
- Ask the agent to use the skill explicitly when needed.
- Follow the user's requested output language and the project's conventions.
- Hosting these files on GitHub does not automatically install or update them in an AI tool.

## Maintenance

- Treat this repository as the source of truth.
- Refine rules using real outputs and user feedback.
- Separate reusable preferences from project-specific requirements.
- Merge overlapping rules and remove obsolete guidance.
- Add short examples when a rule alone leaves room for misunderstanding.
- Use Git history to track changes.
