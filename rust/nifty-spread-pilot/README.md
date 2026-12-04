# nifty-spread-pilot

Broker-agnostic NIFTY 50 options credit-spread scanner, OCO guardian, and durable paper-trading daemon in Rust.

## Build & Test

```bash
cargo build --release
cargo test
cargo clippy --all-targets -- -D warnings
```

## Configuration

Copy `.env.example` to a local `.env` (never commit `.env`) and set `SHOONYA_CONFIG_FILE=/path/to/.env`.

Key optional environment variables:
- `NIFTY_EXECUTION_MODE`: `paper` (default) or `live`
- `NIFTY_PRODUCT`: `M` (NRML overnight swing, squares off at 15:15 IST on expiry day) or `I` (MIS intraday, squares off at 15:15 IST daily)
- `NIFTY_PAPER_CAPITAL_RUPEES`: virtual paper capital (default `200000`)
- `NIFTY_LOTS`: lots per spread (default `1`)
- `NIFTY_POLL_INTERVAL_SECONDS`: market-hours poll interval (default `15`; closed-market sleeps at least `60s`)
- `NIFTY_REENTRY_COOLDOWN_SECS`: flat cooldown after normal/profit exit (default `300`, `0..=14400`)
- `NIFTY_STOP_COOLDOWN_SECS`: flat cooldown after adverse stop exit (default `1200`, `0..=14400`)
- `NIFTY_SAME_SIDE_STOP_BLOCK_SECS`: block re-entering the stopped `CE`/`PE` side after an adverse stop (default `2700`, `0..=28800`)
- `NIFTY_MAX_ENTRIES_PER_DAY`: daily spread entry cap per IST date (default `4`, `1..=50`)
- `NIFTY_AUDIT_DIR`: directory for state & logs (default `logs` relative to current working directory)

## CLI Usage

Run from `rust/nifty-spread-pilot/` (or set `NIFTY_AUDIT_DIR=/path/to/rust/nifty-spread-pilot/logs`):

```bash
# Connectivity & option chain checks (read-only)
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --login-check
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --contracts-check
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --scan

# Read-only paper status (safe while daemon is running; never mutates paper state)
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --status --paper

# Run one paper cycle or continuous paper loop
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --once --paper
SHOONYA_CONFIG_FILE=/path/to/.env ./target/release/nifty-spread-pilot --paper
```

## Continuous Paper Daemon (`systemd --user`)

Example unit at `~/.config/systemd/user/nifty-spread-pilot-paper.service`:

```ini
[Unit]
Description=NIFTY Spread Pilot (Paper)
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/path/to/rust/nifty-spread-pilot
Environment=SHOONYA_CONFIG_FILE=/path/to/.env
Environment=NIFTY_EXECUTION_MODE=paper
Environment=NIFTY_PRODUCT=M
Environment=NIFTY_PAPER_CAPITAL_RUPEES=200000
ExecStart=/path/to/rust/nifty-spread-pilot/target/release/nifty-spread-pilot --paper
Restart=on-failure
RestartSec=15
StandardOutput=append:/path/to/rust/nifty-spread-pilot/logs/paper-daemon.log
StandardError=append:/path/to/rust/nifty-spread-pilot/logs/paper-daemon.log

[Install]
WantedBy=default.target
```

Enable auto-start on boot and manage the service:

```bash
loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user enable --now nifty-spread-pilot-paper.service
systemctl --user status|stop|restart nifty-spread-pilot-paper.service
```

## Checking Logs & Performance

Always run `--status --paper` from `rust/nifty-spread-pilot/` or pass `NIFTY_AUDIT_DIR` so it reads the daemon's `logs/` directory:

```bash
# Live position, Greeks, net P&L, and virtual cash (Cash - initial capital = realized P&L)
NIFTY_AUDIT_DIR=/path/to/rust/nifty-spread-pilot/logs \
SHOONYA_CONFIG_FILE=/path/to/.env \
/path/to/rust/nifty-spread-pilot/target/release/nifty-spread-pilot --status --paper

# Follow compact daemon log (15m active / 1h closed heartbeat; trades & >= Rs 250 moves log immediately)
tail -f logs/paper-daemon.log

# List all entries and exits
grep -E 'ENTERED|CLOSED' logs/paper-daemon.log

# Inspect durable virtual ledger (cash, positions, order history)
cat logs/nifty-spread-pilot.paper-state.json
```

### Files in `logs/` (git-ignored)
- `paper-daemon.log`: compact stdout/stderr loop log
- `nifty-spread-pilot-<pid>-<ts>.jsonl`: structured JSONL audit trail of scans, fills, evaluations, and exits
- `nifty-spread-pilot.paper-state.json`: atomic virtual cash, open positions, and order history (`0600`)
- `nifty-spread-pilot.guardian.json`: persisted armed OCO/profit-lock state (`0600`)
- `nifty-spread-pilot.cooldown.json`: persisted entry cooldown, same-side stop block, and daily entry count (`0600`)
- `nifty-spread-pilot.lock`: single-instance process lock
