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
| Docker / OrbStack images, volumes, build cache | `docker system df` | `docker builder prune` (cache only), `docker image prune -a`, `docker system prune` | Images re-pull; **volumes hold data** — never suggest `--volumes` unless the user names them as disposable |
| Xcode DerivedData | `mo analyze --json ~/Library/Developer/Xcode` | `mo clean` usually covers it; otherwise Xcode → Settings → Locations | Rebuild, offline |
| Xcode Archives | same | Xcode Organizer → Archives (user picks) | Lost dSYMs for shipped builds — ask |
| iOS Simulators | `xcrun simctl list devices` | `xcrun simctl delete unavailable` | None for unavailable ones |
| iOS DeviceSupport | `mo analyze --json ~/Library/Developer/Xcode/iOS\ DeviceSupport` | Xcode re-creates on next device connect | Re-download on connect |
| Homebrew | `brew cleanup -n` | `brew cleanup` | None (old versions/downloads) |
| npm / pnpm / yarn / bun | `pnpm store path`, `npm config get cache`, then `mo analyze --json <path>` | `pnpm store prune`, `npm cache clean --force`, `yarn cache clean`, `bun pm cache rm` | Re-download |
| `node_modules`, `target/`, `.next/`, `venv/` in projects | `mo purge --dry-run` | `mo purge` (user picks) or `mo purge --yes` after consent to the full list | Build output: offline; deps: download |
| Cargo | `mo analyze --json ~/.cargo` | `cargo cache -a` (if installed), else leave | Re-download |
| Go module/build cache | `go env GOMODCACHE GOCACHE` | `go clean -cache`, `go clean -modcache` | Rebuild / re-download |
| Gradle / Maven | `mo analyze --json ~/.gradle` / `~/.m2` | Stop daemons first; user deletes via the tool or IDE | Re-download, can be large |
| pip / uv / conda | `pip cache dir`, `uv cache dir` | `pip cache purge`, `uv cache clean`, `conda clean -a` | Re-download |
| ML models (Hugging Face, Ollama, LM Studio) | `mo analyze --json ~/.cache/huggingface`, `ollama list` | `huggingface-cli delete-cache` (picker), `ollama rm <model>` | **Multi-GB re-download** — rank last, ask per model |
| JetBrains caches / old IDE versions | `mo analyze --json ~/Library/Caches/JetBrains` | Toolbox → uninstall old versions; IDE → Invalidate Caches | Re-index |
| Time Machine local snapshots | `tmutil listlocalsnapshots /` | macOS frees them on demand; `tmutil thinlocalsnapshots` is the user's call | Lost local restore points |

Notes

- Some commands may not exist on the machine; a missing tool means that pile is
  not there, not an error to fix.
- Stop a running tool (Docker, Gradle daemon, Simulator, IDE) before its cache is
  pruned; say so when the preview shows it running.
- "System Data" in macOS Settings is mostly snapshots, VM swap and caches above;
  explain that instead of hunting through `/private/var`.
