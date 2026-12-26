# Changelog

## 0.8.1 — 2026-12-27
- **Fix: on Windows, reading or saving the vault passphrase failed when the shell was started from PowerShell 7 (#8).** (PowerShell 7에서 띄운 셸에서 볼트 암호를 못 읽던 문제) Both `powershell.exe` calls now drop the inherited `PSModulePath`. The passphrase still travels only through the environment, never through argv.
- **Fix: on Windows the vault could not be opened after first-time setup.** The saved passphrase ends with a line break, and Windows PowerShell refused it in our test. `tkt` now removes it when reading, so vaults set up with an earlier version open too. Checked on a GitHub-hosted Windows machine from first setup to `tkt sync` and `tkt doctor`, in Git Bash started normally, from PowerShell 7 and from Windows PowerShell 5.1.
- **Fix: `tkt sync` did not work on Windows and Linux.** It read the permissions of each `.env` file with a macOS-only `stat` option, so on GNU systems it stopped before writing any key. The times shown by `tkt where` and `tkt doctor` were garbled there for the same reason.
- Fix: `tkt init` without a terminal (for example from an AI tool's shell) created the vault but ended with exit code 1 and skipped the reminder to keep the passphrase. It now ends with 0 and prints the reminder with the exact command to run.
- Fix: on Windows `tkt requires` printed a stray carriage return after each link, and an empty link for keys that have none.
- First-run setup and `tkt requires` no longer load Python files from your working folder (`python3 -I -X utf8`).
- `tkt init` in a terminal now offers to show the vault passphrase again when the vault is already set up. The reminder printed after an AI-run setup told you to do this, but it only said "already set up". Nothing is shown without a terminal.
- Fix: `tkt setp` without a terminal now prints its own guidance instead of a system error.

## 0.8.0 — 2026-11-23
- Runs on Codex too with the same skills (Codex에서도 같은 스킬로 동작). The `/tikeytaka` router procedure moved from the command into `skills/tikeytaka/SKILL.md`; the command is now a thin wrapper (first-run setup + hand-off). Every skill carries a one-line note for reading `${CLAUDE_PLUGIN_ROOT}` on Codex. The first-run setup script does nothing on Codex.

## 0.7.1 — 2026-11-22
- On 401, re-check header and endpoint first
- Delete a key only after user approval

## 0.7.0 — 2026-10-28
- **Security fix: decrypted vault copies no longer left in `$TMPDIR` (#2, PR #4).** Up to 0.6.3, `mktmp()` registered temp files inside a `$(...)` subshell, so the parent's cleanup list was always empty and every `get`/`list`/`sync`/`set` left a plaintext copy of the whole vault behind — even on a clean exit (one real machine had 186 such files). Every run now works in a private 0700 folder removed on exit; temp files that must live elsewhere (ciphertext in the vault folder, the `.env` rewrite file) are registered in a file inside it, which survives subshells (the reporter's proposed fix). HUP/INT/TERM now also trigger cleanup. Thanks to @jun10920 for the report, reproduction and fix. **After updating, run `tkt doctor` — files left by older versions are not removed automatically.**
- **`tkt doctor` hygiene block**: reports leftover `tkt.*` files in `$TMPDIR` and the vault folder, group/world-readable `map.tsv` and synced `.env` files, secrets exported globally through `shell.env`, npm `ignore-scripts`, and pnpm `minimum-release-age`, each with a copy-paste fix. Read-only; warnings do not change the exit code.
- **verify skill**: keys go to `curl` only through `printf … | curl --config -` (never argv); Gemini now uses the `x-goog-api-key` header instead of a `?key=` query; services that only accept keys in the URL are handled explicitly.
- **README threat model**: what the vault protects against and what no local vault can (malicious code running as you — e.g. npm `postinstall`), with the mitigations.
- Regression suite: 84 cases (18 new — leak checks after normal/failed/HUP/INT/TERM exits across 20 iterations, a `ps` canary with a positive control, doctor hygiene). Tests no longer write to the real `$TMPDIR` and keep `map.tsv` permissions.

## 0.6.3 — 2026-10-14
- **gptaku-core routing tuned.** Adjusted keywords and exclusions in `routing.json` against false matches found in real conversations. Takes effect together with gptaku-core 0.1.1.

## 0.6.2 — 2026-10-13
- **Routed through gptaku-core.** Declares `gptaku-core` as a dependency and adds `routing.json`, so requests that match this plugin's skills are pointed to them before Claude handles the work itself or reaches for native tools. Existing users: run `/reload-plugins` after updating, or reinstall the plugin, so gptaku-core gets installed. Opt out with `GPTAKU_ROUTER=off`.

## 0.6.1 — 2026-09-08

- **Per-project memory note on setup**: `setup/setup.sh` now writes `tikeytaka-usage.md` (+ a `MEMORY.md` index line) into the current project's Claude Code auto-memory (`~/.claude/projects/<slug>/memory/`) the first time the plugin runs in that project. The note records the vault→`map-add`→`sync` flow, the "values only in shell variables" rule, `tkt doctor` as the diagnosis authority, and — motivated by a 2026-09-08 misdiagnosis where a valid admin-only key sent as `Bearer` returned 401 and was reported as "broken, needs rotation" — a reminder to check header name, duplicated base-URL paths and key purpose before rotating anything. Language follows the same ko/ja/en detection as the star prompt. Idempotent: never overwrites an existing note, never duplicates the index line, skips when no Claude project dir exists for the cwd, and contains no secret values.

## 0.6.0 — 2026-09-06

- **Local encrypted mirror + read-only fallback**: every successful read of the cloud vault refreshes a byte-identical ciphertext copy under `~/.config/tikeytaka/mirror/<vault-path-hash>.enc` (0600, opens only with the same passphrase, one file per vault path so different vaults never overwrite each other). When the canonical vault folder is unreachable — Claude Code Bash sandbox, macOS TCC denial, iCloud dataless placeholder — `get` / `list` / `sync` / `requires` now fall back to the mirror (with a stderr notice carrying the mirror timestamp) instead of failing. This is what actually fixes the recurring MCP/sandbox "vault unreachable" incidents; v0.4.0 only diagnosed them.
- **Writes are fenced**: `set` / `del` / `init` refuse to run when the canonical vault is unreachable ("mirror is read-only"), so a sandboxed process can no longer create a divergent second vault. Previously `init` in that state would happily create one.
- **Fix: "vault missing — run tkt init" false report**: under sandbox denial `[ -f vault ]` is false, so `get`/`list`/`sync` claimed the vault did not exist (the 2026-08-27 misdiagnosis). Presence is now resolved by a single `vault_locate` (ok / mirror / missing / denied) shared by every command **and** by `doctor` — doctor no longer keeps its own divergent folder check (it reported "folder not created" when only the parent was listable).
- `doctor` shows mirror state (identical to canonical / in use with timestamp / absent); `where` prints the mirror path.
- Regression suite: 66 cases (13 new), including 8 that run under a real `sandbox-exec` deny profile on macOS. Lesson recorded in the tests: deny paths must be real paths — `/var/...` never matches `/private/var/...`.

## 0.5.0 — 2026-09-01

- **New `tkt requires`**: plugins declare the API keys they need in a `keys.json` at their root; `requires` scans installed plugins (marketplace clones + cache, or explicit paths) and diffs those declarations against the vault. Reports `ok` / `MISSING` (required, exit 4, with the issuing URL) / `opt` (optional, no exit impact). Read-only — never registers keys or touches `.env`. Removes the manual "which keys does this plugin need again?" step. New **requires skill** documents the `keys.json` schema; declarations live beside `plugin.json`, never inside it (unknown keys there fail `claude plugin validate`).
- Implementation note: `IFS=$'\t' read` collapses consecutive tabs because tab is IFS whitespace, so an omitted optional field shifted every later field. Optional fields are emitted with a `-` sentinel and restored in bash.
- Regression suite: 53 cases (11 new — declaration diffing, exit codes, malformed/incomplete `keys.json`, read-only guarantee).

## 0.4.0 — 2026-08-31

- **New `tkt doctor`**: staged self-diagnosis (passphrase source → vault folder/file reachability → `Salted__` magic → decrypt + TKT2 integrity → mappings) with per-stage FAIL guidance and exit code. Motivated by a real misdiagnosis loop: sandbox/TCC denial of the iCloud vault folder was reported as "passphrase mismatch", sending two sessions down a wrong "LibreSSL vs OpenSSL 3 KDF difference" theory (cross-implementation decryption was re-verified compatible on 2026-08-31).
- **Failure causes are now distinguished instead of collapsed into one message**: unreadable vault (sandbox·TCC·permissions) / iCloud dataless placeholder (auto `brctl download` + wait, then retry) / non-ciphertext file (missing `Salted__` magic — conflict copy/truncation) / genuine passphrase mismatch (openssl stderr now captured and shown). Passphrase-lookup failure message no longer blindly suggests `tkt init` when the secret store itself is unreachable.
- Regression suite: 42 cases (7 new — cause-separation reporting and doctor exit codes).

## 0.3.0 — 2026-08-24

- New **verify skill**: live-checks keys against no-cost official endpoints before they enter the vault (dead keys are never registered) and on demand for the whole vault. Ships probe recipes for Gemini/OpenAI/Anthropic/OpenRouter/Perplexity/Telegram/data.go.kr/DashScope plus HTTP-code interpretation rules (401=dead, 403=valid-but-unentitled, 000=retry without proxy) and two real misjudgment traps (proxy-blocked 000, `$(command)` reference values in rc files). Unknown providers get their probe designed from official docs via the docs-guide skill (web-search fallback).
- add/scan now require the verify pass before `set-stdin`; commands router and READMEs updated.

## 0.2.3 — 2026-08-24

- scan skill now also sweeps shell rc files (`~/.zshrc`, `~/.zprofile`, `~/.bashrc`, `~/.bash_profile`) for plaintext `export *_KEY/*_TOKEN/*_SECRET=` lines — a classic leak path the `.env`-only sweep missed (real case: a dead Perplexity key sat in `.zshrc` untouched by the first scan). Keys found in rc files are vaulted and the rc line is removed, not propagated.


## 0.2.2 — 2026-08-24

- **Fix: first-run setup could wipe `settings.json`** — if the file was corrupted or contained comments (JSONC), the shared update-notifier installer re-wrote it as an empty object plus the hook, silently destroying all user settings. It now refuses to write when parsing fails and writes atomically (tmp + rename). Marketplace-wide propagation of the fix found in the ddiring v0.1.1 external review; reproduction-verified.

## 0.2.1 — 2026-08-23

- Fix: `init` wrote an empty `vault.path` (shell self-referential redirect — the redirection created the empty file before `vault_dir` read it back), which made every later command resolve the vault to `/secrets.enc`. Path is now computed into a variable before writing, and empty `vault.path` files are ignored on read. Caught in the first real-environment run right after v0.2.0.
- Regression suite now covers the `vault.path` pinning path without `TIKEYTAKA_DIR` (35 cases).

## 0.2.0 — 2026-08-23

- **Vault engine rewritten (TKT2)** after an internal audit + GPT-5.6 Sol (Pro) review found the v0.1.0 streaming pipeline could overwrite the vault with empty content on a corrupted/half-synced file or a malformed service name. Writes are now transactional: decrypt → integrity-verify → edit → re-encrypt → round-trip compare → conflict check → keep a `.bak` generation → atomic rename. The original vault is never touched until every step succeeds.
- Encryption parameters made explicit and cross-platform: AES-256-CBC + PBKDF2 (600k iterations, SHA-256), verified round-trip between LibreSSL (macOS) and OpenSSL 3.
- Vault plaintext now carries a `#TKT2` magic + SHA-256 integrity hash — corruption and tampering are detected instead of silently accepted.
- Secrets no longer pass through process argv: openssl passphrase via stdin, new `set-stdin` command for automation, `setp` no longer re-executes a child process, `.env` rewriting moved from awk to pure bash.
- Input validation before any write: service/variable whitelists, tab/newline/quote rejection.
- `init` verifies the passphrase **before** storing it; the chosen cloud path is pinned in `vault.path`.
- `sync` preserves original `.env` permissions (0600 stays 0600), normalizes duplicate variable definitions, and distinguishes "vault unreadable" from "0 keys".
- New **`use` skill**: when a task needs an API key, the vault is checked first and the key is wired + live-tested automatically — the user is only asked if the vault doesn't have it. Official docs (via docs-guide, web-search fallback) are consulted for env var names and current model ids.
- Platform branches: Windows (Git Bash + DPAPI passphrase store, OneDrive/Google Drive/iCloud path detection incl. WSL `/mnt/c`), Linux (secret-tool). macOS verified; Windows/Linux provisional.
- Regression suite `tests/regression.sh` (31 cases) covering vault-destruction scenarios, ps exposure, permission preservation, and cross-implementation decryption.

## 0.1.0 — 2026-08-23

- Initial release: encrypted cloud-synced API key vault (`bin/tkt`) with scan / add / list / sync skills, zero-signup design (existing cloud folder + OS secret store).
