# Developer caches Mole does not own

On an engineer's Mac the largest piles are often managed by a toolchain, not by
Mole. Mole's own rules still apply: the agent may run the **read** command to
size things, but the **remove** command is shown to the user, explained, and
run only after explicit consent (or by the user in their own terminal). Never
replace one of these with `rm`.

Run `mo clean --dry-run` and `mo purge --dry-run` first: if Mole already lists
a path below, prefer Mole's run and skip the tool's command for it.

| Pile | Read (agent may run) | Remove (consent / user) | Cost of removing |
|---|---|---|---|
| Docker / OrbStack build cache, images, volumes | `docker system df`, `docker volume ls` | `docker builder prune -a` (usually the biggest, safest), `docker image prune -a`, `docker volume prune` (anonymous only) | Images re-pull; **named volumes (`*_postgres_data` …) are databases** — list them and ask per volume |
| Xcode DerivedData | `mo analyze --json ~/Library/Developer/Xcode` | `mo clean` covers it, **but only while Xcode is not running** (otherwise report-only); check `pgrep -x Xcode` right before the run. Protect an active project's dir via the whitelist | Rebuild, offline |
| Xcode Archives | same | Xcode Organizer → Archives (user picks) | Lost dSYMs for shipped builds — ask |
| iOS Simulator runtimes | `xcrun simctl runtime list` (this is where the space is) | `xcrun simctl runtime delete <id>` for versions no test needs; async, shows `Deleting` | Re-download of the runtime |
| iOS Simulator devices | `xcrun simctl list devices` | `xcrun simctl delete unavailable`; per-device erase frees little (APFS clones, `du` overstates) | Device state/apps |
| iOS DeviceSupport | `mo analyze --json ~/Library/Developer/Xcode/iOS\ DeviceSupport` | Xcode re-creates on next device connect | Re-download on connect |
| Homebrew | `brew cleanup -n` | `brew cleanup` | None (old versions/downloads) |
| npm / pnpm / yarn / bun | `pnpm store path`, `npm config get cache`, then `mo analyze --json <path>` | `pnpm store prune`, `npm cache clean --force`, `yarn cache clean`, `bun pm cache rm` | Re-download |
| `node_modules`, `target/`, `.next/`, `venv/` in projects | `mo purge --dry-run` | `mo purge` (user picks) or `mo purge --yes` after consent to the full list | Build output: offline; deps: download |
| Cargo `~/.cargo` | `mo analyze --json ~/.cargo` | `cargo cache -a` (if installed), else leave | Re-download |
| Rust `target/` | `mo purge --dry-run` | Prefer `cargo clean --profile dev` (keeps release builds); `mo purge` takes the whole `target/` | Debug rebuild |
| Go module/build cache | `go env GOMODCACHE GOCACHE` | `go clean -cache`, `go clean -modcache` | Rebuild / re-download |
| Gradle / Maven | `mo analyze --json ~/.gradle` / `~/.m2` | Stop daemons first; user deletes via the tool or IDE | Re-download, can be large |
| pip / uv / conda | `pip cache dir`, `uv cache dir` | `pip cache purge`, `uv cache clean`, `conda clean -a` | Re-download |
| ML models (Hugging Face, Ollama, LM Studio) | `mo analyze --json ~/.cache/huggingface`, `ollama list` | `huggingface-cli delete-cache` (picker), `ollama rm <model>` | **Multi-GB re-download** — rank last, ask per model |
| JetBrains caches / old IDE versions | `mo analyze --json ~/Library/Caches/JetBrains` | Toolbox → uninstall old versions; IDE → Invalidate Caches | Re-index |
| Time Machine local snapshots | `tmutil listlocalsnapshots /` | macOS frees them on demand; `tmutil thinlocalsnapshots` is the user's call | Lost local restore points |

Notes

- Go caches are large and `mo clean` may time out on them (default 20 s, then
  the rest of the run is cancelled). Run with `MOLE_TIMEOUT_PKG_CLEANUP_SEC=120`.
- If `mo` hangs on `~/Library/Containers` with no prompt, the terminal app lacks
  Full Disk Access; the user grants it in System Settings → Privacy & Security.
- Items moved to the Trash free nothing until it is emptied; say so, and let the
  user empty it in Finder.

- Some commands may not exist on the machine; a missing tool means that pile is
  not there, not an error to fix.
- Stop a running tool (Docker, Gradle daemon, Simulator, IDE) before its cache is
  pruned; say so when the preview shows it running.
- "System Data" in macOS Settings is mostly snapshots, VM swap and caches above;
  explain that instead of hunting through `/private/var`.
