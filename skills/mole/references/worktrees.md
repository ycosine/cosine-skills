# Git worktrees and agent workspaces

On machines that run many coding agents (Claude Code, Codex, `wt`, Conductor,
heartbeat/autofix bots), stale git worktrees are usually the biggest pile after
`mo clean`, and **`mo purge` does not reach them** when they live outside its
scan roots (`~/worktrees`, `~/conductor`, `.claude/worktrees`, …). Mole has no
command for them: the agent audits read-only, presents a table, and removes only
what the user approved, with `git worktree remove` (never `rm`).

## Order of a full cleanup

1. Audit and remove worktrees **first**, then `mo clean`: deleting worktrees
   drops references into the pnpm/npm store, so the following clean can prune
   it too (seen: clean freed ~28 GB instead of the ~21 GB it previewed).
2. `mo clean --dry-run` → consent → `mo clean`.
3. Leftovers from [dev-caches.md](dev-caches.md).

## Audit (read-only, safe to run)

For every repo the user works in: `git worktree list --porcelain`, then per
worktree collect:

| Check | Command |
|---|---|
| Uncommitted changes | `git -C <wt> status --porcelain \| wc -l` |
| Unpushed commits | `git -C <wt> rev-list --count HEAD --not --remotes` |
| PR state | `gh pr list --head <branch> --state all --json number,state,headRefOid` |
| PR head equals local HEAD | compare `headRefOid` with `git -C <wt> rev-parse HEAD` |
| Detached HEAD already upstream | `git -C <wt> branch -r --contains HEAD` (lists e.g. `origin/main`, `origin/mobile/staging`) |
| Live process inside | `lsof -a -d cwd +D <wt>` or `lsof -a -d cwd -c node -c claude` (Metro, dev servers, agents) |
| Locked | `git worktree list --porcelain` shows `locked` |
| Last activity | last commit date + newest mtime |

**Squash-merge repos** (Reah repos use squash merge): `git merge-base
--is-ancestor` reports every branch as unmerged. Judge by the PR instead:
MERGED **and** `headRefOid == HEAD` means nothing local is lost.

Classify, then show the user a table:

- **Safe** — PR MERGED at the same head, or detached on a commit a remote
  branch contains; clean tree; no live process.
- **Gray** — PR CLOSED, no PR, extra local commits, a few dirty files. List the
  reason per row; the user decides row by row.
- **Keep, never propose** — PR OPEN, locked by a live agent, a process has its
  cwd there, touched in the last few days, or unpushed commits (unless the user
  explicitly asks).

## Removing (after consent)

- `git -C <main-repo> worktree remove <wt>`; keep the branch (`branch -D` only
  if asked) so unpushed commits survive in the ref.
- Dirty but approved: first save `git -C <wt> diff > ~/<name>-uncommitted.patch`
  (plus a tar of untracked files), tell the user where, then
  `worktree remove --force`.
- Copy ignored secrets the user may want (`.env`, `apps/*/.env`) to a backup dir
  before removing.
- Dozens of removals take 10+ minutes: run them in the background, then
  `git worktree prune` for entries whose folder is already gone.
- A folder that `worktree remove` refuses as "not a working tree" may be a
  standalone clone; check its PR the same way and move it to the Trash only with
  consent.
- Conductor-style tools keep their own state DB; only remove workspaces the tool
  itself marks archived, re-checked right before removal.

## Size estimates lie

- Summing `du` per worktree **overstates ~4-6x** (shared pnpm store hardlinks,
  APFS clones). 51 worktrees at 87 GB nominal freed 15 GB. Quote the nominal
  number as "up to", and report the real gain from `mo status --json` / `df`
  before vs after.
- `df -h` prints GiB, Mole prints GB (78 GB ≈ 72.8 GiB). Compare in one unit.
