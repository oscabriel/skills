---
name: replicant
description: Source-first external repository research using durable local clones. Use when inspecting an open-source repo, GitHub/GitLab URL, library internals, framework behavior, or git history where real source beats docs or web snippets.
---

# Replicant

Use durable local clones of external repositories as primary source context. Prefer real code, tests, and git history over docs, web snippets, or generated summaries.

## Config & layout

Check `~/.config/replicant.toml` if present (`clone_root`, optional `transport` = `ssh` | `https`). Otherwise use `~/Developer/clones` if it exists, else `~/clones`, and default transport to `https`. Never store config inside `SKILL.md`.

```text
<clone_root>/<host>/<owner>/<repo>
```

Normalize `<owner>/<repo>` to lowercase for new clones (avoids case-sensitivity duplicates on Linux). The directory tree is the inventory — do not maintain a `README.md` catalog.

## Lookup flow

1. **Resolve locally first:** strip URL suffixes (`/tree/...`, `/blob/...`, `/issues/...`, `/pull/...`) to `host/owner/repo` and check `<clone_root>` case-insensitively (`find <clone_root> -mindepth 3 -maxdepth 3 -type d | grep -i ...`) before searching the web.
2. **Avoid hoarding drive-bys:** for a quick single-file check or one-off curiosity, prefer `gh api` or a scratch clone in `/tmp` instead of adding it to `<clone_root>`.
3. **Clone missing shelf repos lean:**
   ```bash
   mkdir -p "$(dirname "$DEST")"
   git clone --filter=blob:none --depth=1 "$URL" "$DEST"
   ```
   Unshallow or fetch tags only when history/archaeology requires it (`git -C "$DEST" fetch --unshallow` or `git -C "$DEST" fetch --tags`).
4. **Refresh safely:**
   - If the clone is clean and on a tracking branch, `git -C "$DEST" pull --ff-only` (if that fails on non-FF history, fall back to `fetch` + `git show`).
   - If dirty, detached, sparse, or pinned to a version, do **not** pull or reset — run `git -C "$DEST" fetch` and inspect via `git -C "$DEST" show <ref>:<path>` / `git -C "$DEST" grep ... <ref>`.
5. **Inspect and cite:** prefer source and tests over README claims. Report the local path (or ref), short commit SHA (`git -C "$DEST" rev-parse --short HEAD`), and file paths with line ranges.

## Rules

- Treat clones in `<clone_root>` as **read-only**. Never commit, push, reset, `git clean`, delete files, or install dependencies/builds unless explicitly asked.
- Never silently switch branches or leave a clone on a detached tag without saying so (prefer `git show <tag>:<path>` over `git checkout <tag>`).
