# CLAUDE.md — utils repo

This repository is a personal collection of small, focused shell utilities.
Each script is standalone, self-documenting, and follows a consistent style.

---

## Scripts

| Script | Purpose |
|--------|---------|
| `git-co` | Fuzzy-matching git branch checkout |
| `git-branch-clean` | Delete local branches whose upstream is gone, or that have no upstream and are merged into the integration branch |
| `git-branch-close` | FF-merge current branch into default, push, delete |
| `git-commit-msg` | Generate a commit message from staged changes using Claude |
| `git-autocommit` | Split all working-tree changes into atomic commits using Claude (review plan, then commit) |
| `git-changelog` | Draft the next CHANGELOG entry + version bump (patch/minor) using Claude; optionally commit, tag, and push the release |
| `git-ai-rebase` | Rebase a branch onto another; Claude resolves the conflicts of each stopped commit |
| `git-released-in` | Report which release tag a commit was first shipped in |
| `neon2json` | Convert NEON (Nette Object Notation) to JSON, from file or stdin |
| `dpush` | Push files/dirs to a remote host at the same absolute path, or into one fixed directory with `--to`; doubles as a Nautilus script |
| `install.sh` | Install all scripts to ~/.local/bin via symlinks |

---

## Script conventions

Every script must follow these conventions:

### Header comment block

Lines 2–N are `#`-prefixed comments that serve as both source documentation and
the output of `--help`. The `_print_help` function extracts them verbatim, so
they must be complete and accurate.

Required sections (in order):

```
#!/bin/bash
# <script-name> — <one-line description>
#
# <paragraph describing what it does and how>
#
# Usage:
#   <script-name> [options]
#
# Examples:
#   <script-name> <args>    # comment
```

Add optional sections as needed: `Requirements:`, `Configuration:`, etc.

### Help flag

Every script must support `-h` and `--help` and print the header block:

```bash
_print_help() {
  awk 'NR==1{next} /^#/{sub(/^# ?/,""); print; next} {exit}' "$0"
}

case "$1" in
  -h|--help) _print_help; exit 0 ;;
esac
```

### Error messages

Use `fatal:` prefix for fatal errors (mirrors git style):

```bash
echo "fatal: not a git repository"
exit 1
```

### Git commands

Prefer `git switch` over `git checkout` for branch operations.

---

## Adding a new script

1. **Write the script** following the conventions above (header, `_print_help`, `-h`/`--help`, `fatal:` errors).
2. **Make it executable:** `chmod +x <script-name>`
3. **Update `README.md`:**
   - Add a row to the index table at the top.
   - Add a full section (`##`) with description, usage, example output, and install one-liner.
4. **Update `CLAUDE.md`:** add a row to the Scripts table above.
5. **Add a symlink entry to `install.sh`:** append the script name to the `SCRIPTS` array.
6. **Add it to `.github/workflows/shellcheck.yml`:** append the script name to `additional_files`, so CI lints it (extensionless scripts are not picked up automatically).
