# 5min BTC Polymarket Skill

Open-source OpenClaw skill for **BTC 5-minute Up/Down** markets on Polymarket.

Repository: https://github.com/Novals83/5min-btc-polymarket

## Strategy (TWAP Fair-Value Trading)
This skill uses Chainlink BTC/USD 60s TWAP (the series Polymarket pays for settlement) to estimate fair value and trade when the market is mispriced:

### Settlement Rule
Polymarket BTC 5m Up/Down markets resolve as:
- **Up wins** if Chainlink BTC/USD 60s TWAP at window end ≥ TWAP at window open
- **Down wins** otherwise

### Entry Logic
1. Pin the Chainlink 60s TWAP at window open
2. Track the live 60s TWAP path during the 5-minute window
3. Calculate fair P(Up) from the **projected final 60s TWAP** (incomplete path + remaining settle window). Spot momentum is ignored.
4. Default entry window T-240 to T-45 when |fair-0.5| and net edge are clear. Soft-skip the first ~20s of the bucket. Hard-skip the last ~15-20s unless a polarized ask is still <= hold-EV minus buffer and depth is OK.
5. **Trade the cheap side vs fair** when net edge > minimum threshold:
   - Net edge = (fair value - book price) - costs
   - Costs = crypto taker fee (7% × p × (1-p)) + half-spread
   - Default min edge: 5 bps (conservative) or 3 bps (aggressive)

### Exit Logic
- **Hold to redeem** (EV = fair_p × $1.00) unless selling at current bid yields higher EV after fees
- No legacy % stop-loss on mid prices
- No panic sells at $0.01
- Exit early only when bid ≥ hold-EV or time-based safety exit triggers

### Risk Controls
- **One ticket per 5m bucket** — enforced by state tracker
- **Daily loss limit** — hard stop at $50 loss (configurable)
- **Max trades per day** — 12 (conservative) or 20 (aggressive)
- **Kill switch** — presence of `runtime/.kill` stops the runner immediately. `action: flatten` or `action: hold` is **recorded** on the report (`kill_switch_flatten` / `kill_switch_hold`). This runner does **not** cancel CLOB orders or flatten/hold positions.
- **Spread/liquidity gates** — skip wide spreads or thin books
- **W1/W2/W5 win-more gates** — mid-band taker skip/raise, ~250ms delay buffer, depth+Kelly sizing, no second clip on decay
- **W6 maker pilot** — off by default; `--maker-pilot` is shadow-only and **replaces** the TWAP taker entry path (no live maker posts)

### Legacy Mode
Pass `--legacy-threshold-mode` to use old threshold-only entry logic (for comparison/debug only). Not recommended for live trading.

## Repository Structure
- `SKILL.md` — skill definition and operating rules
- `config/` — profiles and risk parameters
- `scripts/` — runners/wrappers/hot commands
- `examples/` — practical command examples

## Deploy / Run
### Prerequisites
- OpenClaw environment
- Polymarket execution stack available at:
  - `<your-workspace>/pm-hl-conservative-plus-repo`
- Python virtual env for runner scripts
- Valid API credentials configured outside this repository

### Quick Start
```bash
git clone https://github.com/Novals83/5min-btc-polymarket.git
cd 5min-btc-polymarket
```

Read:
- `SKILL.md`
- `config/btc_5m_profiles.yaml`

Run a conservative real test (example):
```bash
.venv/bin/python scripts/test_btc_5m_session_exit_sl.py --profile conservative --execute
```

Run aggressive profile:
```bash
.venv/bin/python scripts/test_btc_5m_session_exit_sl.py --profile aggressive --execute
```

Unified skill control (recommended):
```bash
scripts/btc5m_ctl.sh start --profile conservative
scripts/btc5m_ctl.sh status
scripts/btc5m_ctl.sh report --limit 20
scripts/btc5m_ctl.sh stop
```

Runtime isolation:
- skill runtime dir: `./runtime`
- auth/env source (default): `<your-workspace>/pm-hl-conservative-plus-repo/.env`
- overrides: `BTC5M_REPO`, `BTC5M_ENV_FILE`, `BTC5M_RUNNER`
- completion auto-report cron (topic 184): `btc5m-completion-autoreport-topic184`

Optional Docker isolation:
```bash
scripts/btc5m_docker.sh up
scripts/btc5m_docker.sh status
scripts/btc5m_docker.sh down
scripts/btc5m_docker.sh run python3 scripts/verify_twap_fair_dryrun.py
```

## Process control (ctl / hot / docker / latest-report)

These scripts are the operator surface. They are **not** the strategy. Canonical strategy is still `scripts/test_btc_5m_session_exit_sl.py`.

### `btc5m_ctl.sh`

Verbs: `start | status | stop | report | logs`. Unknown verb or unknown start/report flag → usage, exit 2.

**Python and cwd.** `start` / `report` invoke `$BTC5M_REPO/.venv/bin/python` (default repo: two directories above this skill root, then `pm-hl-conservative-plus-repo`). After sourcing `$BTC5M_ENV_FILE` (`set -a`), `start` `cd`s into `$BTC5M_REPO` and `nohup`s the skill runner (`$BTC5M_RUNNER`, default `scripts/test_btc_5m_session_exit_sl.py` under this repo). Logs still land in **this** skill's `./runtime`. If this clone is not at `…/skills/btc-5m-live`, set `BTC5M_REPO` / `BTC5M_ENV_FILE` or start dies on a missing venv.

**`start` is idempotent.** Live pid in `runtime/btc5m.pid` → prints `already_running pid=N` and exits 0. Stale pidfile (process gone) is treated as stopped and a new run starts. Defaults: `--profile conservative`, `--entry-timeout-min 35`, `--poll-sec 2`, `--close-retry-max 30`, `--close-retry-delay-sec 2`. Optional: `--stake-usd`, `--threshold`, `--execute`. Does **not** forward `--maker-pilot` or `--legacy-threshold-mode`. After spawn, waits 1s; dead pid → `failed_to_start (check $log)` exit 1.

Writes `runtime/btc5m_<profile>_<UTC>.log`, `runtime/latest.log` (symlink), `runtime/btc5m.meta.json`.

**`status` is read-only.** `running pid=N` + `ps` line, or `stopped`. Always prints `meta=` / `latest_log=` when those files exist. Does not start or kill anything.

**`stop` ladder.** Not running → `already_stopped` (0). Else SIGTERM, wait up to **10s**, then SIGKILL + 1s, then delete the pidfile. Prints `stopped gracefully` or `force stopped`. Does not touch CLOB orders.

**`logs`.** `tail -n 120` of `runtime/latest.log`, or `no_logs` if the symlink is missing.

**`report`.** Delegates to `btc5m_report.py --runtime-dir ./runtime --limit N` (default 20). JSON only.

### `btc5m_hot.sh`

```bash
scripts/btc5m_hot.sh              # conservative
scripts/btc5m_hot.sh aggressive
```

`exec`s `btc5m_ctl.sh start --profile <conservative|aggressive>`. **Never passes `--execute`.** Anything other than those two profile names → usage, exit 2.

### `btc5m_docker.sh`

Wraps `docker compose -f docker-compose.yml`. Service `btc5m` is `python:3.12-slim`, `sleep infinity`, bind-mount `${WORKSPACE_DIR:-../..}` → `/workspace`, `env_file` `${TRADING_ENV_FILE:-../../pm-hl-conservative-plus-repo/.env}`.

| verb | compose |
|------|---------|
| `up` | `up -d` (idle container; does not start the runner) |
| `down` | `down` |
| `status` | `ps` |
| `run <cmd…>` | `run --rm btc5m <cmd…>` (one-shot, overrides `sleep infinity`) |
| other | usage, exit 2 |

`up` alone does not trade. Use `run` for a command inside the mount, or `ctl start` on the host.

### Latest-run vs history report

`btc5m_latest_report.py` (completion cron / `--mark`) vs `btc5m_report.py` (ctl `report`) do **not** use the same glob.

| | `btc5m_latest_report.py` | `btc5m_report.py` |
|--|--------------------------|-------------------|
| glob | `runtime/btc5m_*.log` (newest mtime only) | `btc5m_one_trade*.log`, `btc5m_live_until_*.log`, `btc5m_*_*.log` (newest `--limit`) |
| output | text summary or `NO_REPORT:*` | JSON (`logs_scanned`, `runs`, PnL) |
| maker lines | ignored (same as report; grep `[MAKER_PILOT]` or JSON `maker_pilot*`) | ignored |

`ctl start` names files `btc5m_<profile>_<UTC>.log`, which both globs see. A one-trade log that does not match `btc5m_*_*.log` can show up in latest-report and miss history.

**`NO_REPORT:` stdout** (exactly one line, then exit 0):

| token | when |
|-------|------|
| `NO_REPORT:no_logs` | no `btc5m_*.log` |
| `NO_REPORT:already_reported` | `<latest>.reported` sidecar exists |
| `NO_REPORT:running` | `runtime/btc5m.pid` exists **and** `os.kill(pid, 0)` succeeds |
| `NO_REPORT:parse_error:…` | tail JSON `json.loads` threw |
| `NO_REPORT:no_json` | no `\n{` blob, or parsed value is not a dict |

Stale pidfile (kill fails) is ignored; latest-report continues. `--mark` writes `<log>.reported` **only after** a successful print. Pidfile-alive short-circuits before parse, so a finished JSON sitting under a live/stale-wrong pid will not report until `ctl stop` (or the pid dies).

```bash
python3 scripts/btc5m_latest_report.py --mark
```

## Execution Checklist (Before Live Trade)
Use this pre-flight before any `--execute` order. The yaml `strategy_reference` block (T-120 / $70–$100 impulse / skew-follow) is **legacy** and is not used by the default TWAP path.

1. **Market validity**
   - Confirm the BTC 5m market is active (`btc-updown-5m-<bucket>`).
2. **W4 entry window**
   - Default window is **T-240 to T-45**. Soft-skip the first ~20s of the bucket. Hard-skip the last ~20s unless a polarized ask still clears hold-EV minus buffer and depth is OK. Do **not** target T-120.
3. **RTDS (required for `--execute`)**
   - `CHAINLINK_RTDS_ENDPOINT` + `CHAINLINK_RTDS_API_KEY` set. Logs must show `windowSeconds=60` and **no** `[TWAP_FALLBACK]`. See `BLOCKERS.md` and `RTDS_INTEGRATION.md`.
4. **Fair vs book (not impulse)**
   - Direction comes from W3 projected-final-TWAP vs the cheap side of the book. Spot momentum / $70–$100 impulse is ignored.
5. **W1–W5 gates**
   - Mid-band taker skip/raise (`[0.40, 0.60]`), delay buffer, depth-within-3-ticks + fractional Kelly vs remaining daily loss budget. Runner uses `winmore.min_edge_pp`, **not** yaml `twap_fair_value.min_edge_bps`.
6. **Liquidity / spread**
   - Runner spread skip is **0.03** abs (hardcoded in the session runner; yaml `execution_safety.skip_if_spread_gt` is unused). Thin books fail the W5 depth cap.
7. **Sizing**
   - Profile stake, `daily_max_loss_usd` ($50 default), max trades/day (12 conservative / 20 aggressive).
8. **Exit**
   - Default is **hold-to-redeem EV**. Profile `stop_loss.enabled` is **false**. Early exit only when bid ≥ hold-EV after fees, or `exit_before_sec` time safety.
9. **Kill switch**
   - `cp runtime/.kill.example runtime/.kill` stops **this runner**. It does not flatten the CLOB book.
10. **Execution mode**
    - Dry-run first. `--execute` refuses to trade without RTDS. Do not enable `--execute` until W1–W5 paper numbers are re-validated.

## W4 / W1 skip reasons (log `reason`)

Exact strings from `evaluate_entry_timing()` (`scripts/btc_5m_entry_timing.py`) and `evaluate_side()` (`scripts/btc_5m_winmore_gates.py`). If no side passes W4, the attempt status is `skip_entry_timing`.

### W4 timing (`evaluate_entry_timing`)

| reason | When |
|--------|------|
| `skip_soft_bucket_open` | zone `soft_open` (first ~20s) |
| `skip_before_entry_window` | zone `before_window` (before T-240) |
| `skip_past_default_window` | zone `after_window` (after T-45, before hard last) |
| `skip_hard_last_seconds_not_polarized` | last ~20s, `\|fair-0.5\|` below polarized bar |
| `skip_hard_last_seconds_thin_depth` | last ~20s, top ask notional below config |
| `skip_hard_last_seconds_ask_above_hold_ev_buffer` | last ~20s, ask > hold-EV − buffer |
| `skip_hard_last_seconds_no_edge` | last ~20s exception OK but net edge below min |
| `skip_fair_too_close_to_half` | default window, `\|fair-0.5\|` below `min_abs_fair_dev` |
| `skip_net_edge_not_clear` | default window, edge below min |
| `timing_disabled` | yaml `entry_timing.enabled: false` (allow) |
| `allow_default_entry_window` | default window passes |
| `allow_late_polarized` | hard-last exception passes |

W4 compares `net_edge_bps` to **`required_min_edge_pp * 10000`** from W1/W2, not `twap_fair_value.min_edge_bps`. Fair-value path does **not** use `--min-entry-seconds-left`; W4 owns timing. Legacy / maker-late paths still do.

### W1 + W2 + W5 (`evaluate_side`)

| reason | When |
|--------|------|
| `skip_no_ask` | missing/nonpositive ask |
| `skip_midband_taker_ban` | ask in `[0.40, 0.60]` and policy `skip` (conservative) |
| `skip_net_edge_below_fee_aware_min` | net edge < required (fee + half-spread + depth + W2 delay) |
| `skip_second_clip_edge_decayed` | W5 second clip blocked |
| `skip_invalid_size_inputs` | `cap_size_usd` |
| `skip_no_depth_within_ticks` | W5 depth |
| `skip_kelly_cap_zero` | W5 Kelly vs remaining daily loss |
| `skip_size_below_min_stake` | W5 min stake |
| `enter` | side allowed |

W2 is not a separate skip string; it folds into `required_min_edge_pp` via `taker_delay_buffer_pp()`. Default order type is **GTD** when `prefer_post_only`. Aggressive mid-band policy is `raise_min_edge` (no skip string).

Other runner statuses (outside W1/W4): `skip_state_check_failed`, `skip_clob_unavailable`, `skip_spread_too_wide`, `skip_fair_value_unavailable`, `skip_too_late_to_enter` (legacy/maker-late only), `skip_price_below_threshold` (legacy).

## W6 maker / post-only shadow pilot

Shadow-first GTD + post-only quotes vs the CLOB book. **Never sends maker orders.** Live posting is stubbed even if yaml `live_execute: true` and `--execute` are set (`live_maker_path_stubbed_until_rtds_and_creds_ready`). `creds_ready` is always `False` in `run_maker_pilot_tick()`.

Enable for one session (forces `enabled=true`, `shadow=true`, `live_execute=false`):

```bash
.venv/bin/python scripts/test_btc_5m_session_exit_sl.py \
  --profile conservative \
  --maker-pilot \
  --entry-timeout-min 35
```

Offline sanity (includes W6):

```bash
python3 scripts/verify_twap_fair_dryrun.py
```

**Constraints**

- `--maker-pilot` **skips the TWAP taker `run_open()` path**. Result is `maker_pilot_shadow_complete`, not a fill.
- `btc5m_ctl.sh` does **not** pass `--maker-pilot` or `--legacy-threshold-mode`. Enable via the runner CLI or `profiles.*.maker_pilot.enabled: true` in `config/btc_5m_profiles.yaml`.
- Neutral TWAP `edge_signal` does not quote. Cancel on `fair_flip`, `spread_widen` (>0.03), `gtd_expired` (15s conservative / 12s aggressive), `bucket_roll`.
- Max 4 shadow quotes per bucket. Default join best bid (`quote_improve_ticks: 0`).
- `paper_window_required` is stored on config and summaries; it is **not** a runtime gate.
- `btc5m_report.py` / `btc5m_latest_report.py` ignore `[MAKER_PILOT]` stdout lines. Grep logs, or read JSON fields `maker_pilot` / `maker_pilot_events` on the report tail:

```bash
grep 'MAKER_PILOT' runtime/btc5m_*.log
```

Events: `shadow_post`, `would_fill`, `would_cancel`, `post_skip`. All JSON after `[MAKER_PILOT]`.

## Legacy watch script (do not use for TWAP ops)

`scripts/watch_btc_5m_threshold_and_enter.sh` is **not** the canonical TWAP path. It loops `run_btc_5m_threshold_test.py` with **`--execute` hardcoded**, default `--threshold 0.75`, `--stake-usd 4`, and writes logs to `$BTC5M_REPO/runtime/btc_5m_threshold_watch.log` (the **external** Polymarket runner repo, not `./runtime`).

```bash
# args: THRESHOLD STAKE SLEEP_SEC MAX_MIN
# default: 0.75 4 20 180 — always --execute
scripts/watch_btc_5m_threshold_and_enter.sh
```

Use `btc5m_ctl.sh` + `scripts/test_btc_5m_session_exit_sl.py` instead. `config/btc_5m_profiles.yaml` `runner_mapping.script` still uses the OpenClaw path `skills/btc-5m-live/scripts/...`; this clone's runner is `scripts/test_btc_5m_session_exit_sl.py`.

## Risk Controls Template
Suggested baseline controls (adapt to your risk profile):

- **Per-trade risk cap**: 1%-15% of account equity (profile dependent)
- **Daily max loss**: hard stop at 10%-15%
- **Max trades/day**: fixed ceiling to avoid overtrading
- **Max notional/trade**: strict upper bound
- **Quote staleness guard**: skip if market data is stale
- **Spread guard**: skip when spread exceeds threshold
- **Liquidity guard**: skip when top ask/bid notional is too thin
- **Extreme skew hedge**: optional small opposite hedge in 95/5-type scenarios
- **Operational kill switch**: immediate stop on repeated API/DNS/execution failures

## Risk Notice
This repository is educational/operational infrastructure, not financial advice.
Use your own risk limits, daily loss caps, and capital controls.

## Contributing
- Fork the repository
- Create a feature branch
- Commit changes
- Open a PR to `main`

PRs are welcome.
