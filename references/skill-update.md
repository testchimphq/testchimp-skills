# Updating this skill from Git

Moved from `SKILL.md`. Use `/testchimp skill upgrade` / `/testchimp update`.

## Updating this skill from Git

This skill is published at **`https://github.com/testchimphq/testchimp-skills`** (branch **`main`**). Prefer installing with **`git clone … <skills-parent>/testchimp`** so **`.git`** remains and updates are trivial.

**Cursor plugin install:** If **`SKILL_DIR`** is under **`~/.cursor/plugins`** or **`~/.cursor/extensions`** (a Cursor plugin or marketplace install), tell the user to update TestChimp from Cursor's Plugins panel, or from the marketplace listing once it is listed. Do not run **`git pull origin main`** and do not replace the plugin cache with a git clone. Then skip the git steps below. **Antigravity plugin install:** If **`SKILL_DIR`** is under **`~/.gemini/config/plugins`**, update with `agy plugin install https://github.com/testchimphq/testchimp-skills` (or Marketplace once listed), not `git pull`.

1. Find **`SKILL_DIR`**: the directory containing this **`SKILL.md`** and (when git-installed) **`.git`**. Typical paths include `~/.claude/skills/testchimp`, `~/.cursor/skills/testchimp`, `~/.kiro/skills/testchimp`, `~/.agents/skills/testchimp`, `~/.gemini/config/skills/testchimp` or `~/.gemini/config/plugins/testchimp` (Antigravity), or the same names under **`.claude/skills`**, **`.cursor/skills`**, **`.kiro/skills`**, **`.agents/skills`**, **`.github/skills`** inside a project.
2. If **`.git`** exists in **`SKILL_DIR`**:

   ```bash
   git -C "$SKILL_DIR" pull origin main
   ```

   (or `git fetch origin && git merge origin/main`).

3. If **`.git`** is missing, reinstall with **`git clone`** per **[README.md](../README.md)** (or the copy-only fallback there).
4. Tell the user to **restart** the IDE or agent host if the skill does not reload automatically.

