# ikno — Agent Surface

ikno is a local CLI tool that reconstructs your workday from git, Markdown, Obsidian, and Claude Code sessions.

## Running

```bash
go run ./main.go <command>
# or after build:
ikno <command>
```

## CLI Surface

**Setup & Configuration**
- `ikno init [--yes] [--scan-depth N]` — Interactive setup wizard; discovers git repos, Obsidian vaults
- `ikno config [set <key> <value>]` — View or edit config file at `~/.config/ikno/config.yaml`
- `ikno config path` — Print path to config file
- `ikno source add [type] [path]` — Add a tracked source (git, obsidian, markdown, claude)
- `ikno source list` — List all registered sources
- `ikno source remove <type> <path>` — Remove a source

**Main Feature**
- `ikno recap [timespec] [--style <style>] [--lang <lang>] [--raw] [--json]` — Generate activity summary for a time range
  - Timespec: `today`, `thisweek`, `yesterday`, `lastweek`, `2025-01-01..31`, `april 2025`, etc.
  - Styles: `brief`, `digest` (default), `status`, `report`, `retro`, custom `.md` templates
  - Output: AI-generated summary (default), `--raw` (plain entries), `--json` (structured)
  - Config: set `ai_backend`, `ai_cli_command`, `ai_language`, `ai_default_style`

**Info**
- `ikno --version` — Print version, commit, build date
- `ikno recap --styles [--verbose]` — List available output styles

## Structured State

State is stored as YAML in `~/.config/ikno/`:
- **sources.yaml** — Registered source configs (paths, types, metadata)
  ```bash
  cat ~/.config/ikno/sources.yaml | grep -E "^  - type:|    path:" | head -10
  ```
- **config.yaml** — User configuration (email, AI backend, language, week start)

No database or runtime API — all state is file-based.

## Testing

```bash
# Run all tests
go test ./...

# Test a specific package
go test ./internal/recap -v
```

All tests pass; project has 16 test files covering sources, config, AI integration, and time parsing.

## Design Notes

**Extensible source model:** Adding new sources (Jira, Slack, etc.) requires implementing the `Source` interface in `internal/sources/source.go` — no core changes needed.

**Multilingual time parsing:** The time range parser (`internal/timerange`) is locale-aware; supports English, Deutsch, and others via `locales/` subdirectory.

**AI backend abstraction:** Can use CLI tool (`claude -p`), OpenAI API, Anthropic API, or local Ollama — configured at runtime.

**No background agents:** Fully synchronous; all I/O happens during `recap` command execution. Safe to run offline or on untrusted machines.

## Safety & Limitations

- **Data privacy:** Sources are read-only; no modifications to upstream repos or notes.
- **Off-network capable:** Can recap from cached git history and local files when offline.
- **AI backend required for summaries:** Use `--raw` or `--json` output modes to avoid AI backend dependency.
- **Timezone-aware:** Respects system timezone and TZDATA; set `TZ` env var if needed.

**Known gaps:**
- No support for Jira, Slack, calendar yet (planned in blockers).
- Project is paused since 2026-06-26; superseded by smriti for Bryan's personal use.
- Patterns worth porting to smriti documented in commissioning notes.
