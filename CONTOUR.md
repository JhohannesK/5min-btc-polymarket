# BTC 5m Skill Contour (single source of truth)

## Canonical execution path
- Strategy runner (canonical):
  - `scripts/test_btc_5m_session_exit_sl.py`
- TWAP fair value (W3 projected-final-TWAP):
  - `scripts/btc_5m_twap_fair.py`
- Entry timing (W4):
  - `scripts/btc_5m_entry_timing.py`
- W1/W2/W5 win-more gates (fee-aware / delay buffer / depth-Kelly):
  - `scripts/btc_5m_winmore_gates.py`
- Unified control entrypoint:
  - `scripts/btc5m_ctl.sh` (`start|status|stop|report|logs`) — start no-ops if pid live; stop SIGTERM 10s then SIGKILL; Python from `$BTC5M_REPO/.venv`
- Compatibility wrapper (deprecated path, forwards to canonical):
  - `scripts/run_btc_5m_threshold_test.py`
- Chat/start helper:
  - `scripts/btc5m_hot.sh` — `ctl start --profile` only (no `--execute`)
- Watch helper (**legacy, do not use**):
  - `scripts/watch_btc_5m_threshold_and_enter.sh` — loops the deprecated threshold wrapper with `--execute` hardcoded; logs to `$BTC5M_REPO/runtime/`, not `./runtime`
- PnL/report utility:
  - `scripts/btc5m_report.py` (JSON tails only; does **not** parse `[MAKER_PILOT]` lines; globs `btc5m_one_trade*` / `btc5m_live_until_*` / `btc5m_*_*.log`)
- Latest-run completion reporter:
  - `scripts/btc5m_latest_report.py` — `btc5m_*.log` newest mtime; `NO_REPORT:no_logs|already_reported|running|parse_error|no_json`
- Settle log helper (wired from the canonical runner after a fill):
  - `scripts/log_twap_settle.py`
- W6 maker/post-only shadow helper:
  - `scripts/btc_5m_maker_pilot.py` (unit tests: `scripts/test_btc_5m_maker_pilot.py`)
- Optional docker control:
  - `scripts/btc5m_docker.sh` (`up|down|status|run <cmd…>`)

## External dependency boundary
- Order placement/close engine is delegated to:
  - `<your-workspace>/pm-hl-conservative-plus-repo/src/live/pm_live_trade_runner.py`
- Auth source:
  - `<your-workspace>/pm-hl-conservative-plus-repo/.env` (or `BTC5M_ENV_FILE`)

## Runtime artifacts
- Primary runtime dir (skill-isolated):
  - `./runtime` (resolved from this repo root; `btc5m_ctl.sh` uses `$SKILL_ROOT/runtime`)
- BTC 5m run logs follow `btc5m_*` naming.
- Kill switch file: `runtime/.kill` (see `runtime/.kill.example`). Stops the runner; does not flatten CLOB orders.
- Process files: `runtime/btc5m.pid`, `runtime/btc5m.meta.json`, `runtime/latest.log` (symlink).

## Isolation guidance
- Keep BTC 5m cron/checkers scoped to this skill naming (`btc5m-*`).
- Avoid creating generic watchers in unrelated topics/chats.
- Keep all new BTC 5m automation pointing to canonical runner only.
- Active completion cron in this contour:
  - `btc5m-completion-autoreport-topic184` (`36d3b9e6-4638-4e93-80f6-abb268ebbe57`)
