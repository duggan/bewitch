+++
title = "Changelog"
description = "What changed, version by version."
weight = 100

[extra]
group = "Reference"
+++

All notable changes to bewitch are documented here. See the full [CHANGELOG.md](https://github.com/duggan/bewitch/blob/main/CHANGELOG.md) on GitHub.

## 0.12.0

2026-12-14

### Changed

- **DuckDB 2.0** (`duckdb-go` 2.20001.0). Compaction and snapshots still write files in DuckDB 1.5's storage format, so you can downgrade to 0.11.x after upgrading
- **Intel GPU monitoring no longer needs `intel_gpu_top`** — utilization now comes from DRM fdinfo (kernel 5.19+, i915 and xe), clock and RC6 from sysfs, and power from the card's energy counter or the RAPL uncore zone. `intel_gpu_top` reads the i915 perf PMU, which Debian's kernel limits to `CAP_SYS_ADMIN`, so the packaged daemon reported no Intel GPU data on stock Debian. `intel-gpu-tools` is no longer suggested
- Dependency updates: `charmbracelet` bubbles 1.0.1, bubbletea 1.3.11, huh 1.0.1, lipgloss 1.1.1, log 1.0.1, `x/ansi` 0.12.0; `tidwall/gjson` 1.21.3; `golang.org/x/image` 0.49.0, `x/sys` 0.51.0, `x/term` 0.49.0

### Fixed

- **Go 1.26.12** — fixes standard-library vulnerabilities in `net/http` (GO-2026-6859, GO-2026-7049, GO-2026-7051, GO-2026-7052) reachable from the API server and clients
- **`klauspost/compress` 1.20.2** — fixes a zstd crash on crafted input (GHSA-fpmh-frq8-7rj8), pulled in through DuckDB's Arrow support
- **SMART reads through the `smart.go` library no longer risk memory corruption** — `anatol/smart.go` now passes ioctl buffers safely, so a Go stack move during a SMART read can no longer leave the kernel writing into stale memory (only the fallback path used when `smartctl` is unavailable or fails)
- **Archiving no longer skips rows stamped exactly at midnight** — they fell between two days' ranges and were never exported

## 0.11.0

2026-10-29

### Added

- **`[daemon] db_threads`** — caps DuckDB's worker threads; when unset it's the number of cores, up to 4. DuckDB's default of one per core raised peak memory during archiving and compaction on many-core hosts (on a 16-core host the peak fell from about 1 GB to about 860 MB)

### Fixed

- **Power monitoring on Debian** — the packaged service recorded no power data on Debian 12/13. Debian's kernel requires `CAP_SYS_ADMIN` for perf events at its default `perf_event_paranoid = 3`, so the `CAP_PERFMON` route added in 0.9.0 only worked on Ubuntu and on hosts with a lowered setting. The service now runs `bewitchd rapl-access` as root before starting, which lets the `bewitch` group read the RAPL energy counters; the daemon itself gains no capability
- **Development packages sort after the release they follow** — after a release, dev-channel builds were versioned below it, so apt wouldn't upgrade dev-channel hosts to them

## 0.10.1

2026-10-27

### Changed

- Dependency updates: `prometheus/procfs` 0.23.0, `golang.org/x/sys` 0.49.0, `golang.org/x/term` 0.47.0, `golang.org/x/image` 0.47.0, `charmbracelet/x/ansi` 0.11.9

### Fixed

- **`klauspost/compress` 1.18.7** — fixes an out-of-bounds read in `s2.NewDict` (bewitch doesn't call the affected code)

## 0.10.0

2026-10-26

### Added

- **Notification retries and reminders** — a failed delivery is retried after 15s and 1m, and `notify_failures` counts only deliveries that failed every attempt. `[alerts] repeat_interval` (off by default) re-sends a still-firing, unacknowledged alert as a STILL FIRING reminder with the current reading
- **Alerts on new SMART and ECC errors** — counter metrics (`smart.reallocated`, `smart.pending`, `smart.uncorrectable`, `ecc.*`) accept the aggregate `increase`, which fires on errors that appeared in the window rather than on any error a drive has ever had. The TUI form offers "new errors" (the default) or "total count"; existing rules keep comparing the total
- **Alert messages name their subject** — the SMART device, the failing devices for `smart.unhealthy`, or the rule's mount, interface or sensor
- **Alerts on custom source metrics** — threshold rules accept `custom.<source>.<metric>`, and the TUI alert form gets a Services category when custom sources are configured
- **`bewitch rules export` and `bewitch rules import [-dry-run]`** — copy alert rules between hosts as JSON. Import matches rules by name, updates them in place, and never deletes rules missing from the file
- **`[daemon] mock_scenario = "incident"`** — mock mode is now one consistent simulated host, and can play a scripted incident that fires and resolves two alerts

### Changed

- **Alerts resolve only after a clear period** — `[alerts] resolve_after` (default 2m; `"0s"` resolves immediately as before), so a value hovering around a threshold no longer sends a fire/resolve pair every cycle
- **Website**: redesigned landing page and docs, and the homepage plays a recorded demo instead of the interactive one

### Fixed

- **Go 1.26.10** — fixes a standard-library vulnerability in `crypto/x509` (GO-2026-6809) reachable from the API's TLS listener
- **Lower daemon memory on many-core hosts** — DuckDB runs a worker thread per core and glibc gave each its own malloc arena, so memory freed after archiving and compaction stayed fragmented. On a 16-core host RSS settled around 650 MB with about 200 MB in use. The daemon now caps malloc arenas at 2 (set `MALLOC_ARENA_MAX` to override); in testing RSS stayed around 250 MB
- **Alerts no longer resolve when a rule has no data** — a vanished mount or sensor, or the gap between SMART refreshes, sent a false "condition cleared". The alert now holds its state, and a rule with no data for 15 minutes logs a warning
- **Alert and rule ids no longer repeat after compaction** — sequences restarted at 1, so new alerts reused existing ids and selecting or clearing them in the TUI hit the wrong alert
- Editing a firing rule's severity now updates the active alert and its all-clear
- Threshold messages no longer round a breach into "85.0 > 85.0"
- Process history charts drop to zero where a process wasn't running, instead of drawing a line across the gap
- TUI: fired-alert times are shown in local time (they were UTC), the active-alert count is the same on every view, the dashboard CPU sparkline no longer dips where history meets live data, and history charts no longer clip the top Y-axis label ("00%")

## 0.9.1

2026-10-09

### Fixed

- **Go 1.26.9** — fixes standard-library vulnerabilities in `net/http`, `net/textproto` and `crypto/tls` that were published after 0.9.0 was built
- **Release builds verify the Go toolchain's checksum** — the download check had been silently skipped. Checksums are now pinned in the build, and the build fails if they don't match

## 0.9.0

2026-10-09

### Added

- **A sandboxed NVMe SMART helper** (`bewitch-smart.timer`) — recent kernels need `CAP_SYS_ADMIN` for the NVMe health log; the helper holds it so the daemon doesn't. Enabled automatically
- **`[custom_source.tls]`** for self-signed HTTPS services (certificate fingerprint pin, CA file, or skip-verify)
- **Proxmox VE support** — a "Running on Proxmox VE" docs page, an example Proxmox API source file (guests, LVM-thin usage, quorum), and `/etc/pve` excluded from disks by default
- **ZFS support** — datasets (including a ZFS root) are listed as disks with space and I/O, and SMART is read from each pool's disks. They were previously missing entirely

### Changed

- **Go 1.26.8** (fixes standard-library vulnerabilities), **DuckDB 1.5.6**, dependency updates, and CI actions moved off the deprecated Node 20
- **Docs site**: `/docs/` now shows the latest stable release, development docs live at `/docs/dev/`, and each release has a frozen copy at `/docs/v<version>/`
- **Tarball installer**: systemd units now point at `/usr/local/bin`, where it installs the binaries

### Fixed

- **Compaction no longer breaks restarts** — compaction dropped the database's schema-version record, so the next start replayed migrations and refused to start ("database is dirty"). Migrations are now safe to re-run, and a database already in that state repairs itself on upgrade
- **Writes made during compaction are no longer lost** — rule changes, alert acknowledgements, preferences and fired or resolved alerts recorded while compaction was copying went to the database file being replaced. They now wait for the swap. Scheduled and manual compactions also no longer drop the `all_*` archive views
- **Archiving no longer stalls after upgrades** — Parquet files written before a schema change made every later archive run fail (silently, for months on affected hosts). Columns now match by name across all archive reads, merges, views, snapshots and unarchive
- **Power monitoring works under the packaged service** — it previously recorded nothing, because RAPL powercap counters are root-only since kernel 5.10. It now reads them through perf events using `CAP_PERFMON`
- **SMART works on Ubuntu 22.04 and other older-systemd hosts** — the service's `ProtectClock` implied a device allowlist that blocked every disk
- **Disk I/O on LVM, LUKS and `/dev/disk/by-*` mounts** no longer always reads 0 (#3)
- **NVMe SMART no longer shows a fake "healthy" all-zero reading** when the health log can't be read, and neither do USB flash drives without SMART (#3)
- **History charts on non-UTC hosts** — memory, disk, network, temperature, power, GPU and process windows were shifted by the host's UTC offset (on UTC+1, the last hour of memory was empty)
- **Process history ranks by total CPU per process name** — one-off bursts used to outrank steady processes, and processes sharing a name produced duplicate points
- **Email alerts with `use_mail_cmd` work under the packaged service** — they're delivered to the local MTA over SMTP on `127.0.0.1:25`, because `NoNewPrivileges` blocks Postfix's setgid `postdrop`
- **Notifier commands no longer leak child processes or hang** after their timeout
- **No more phantom `/var/lib/bewitch` and `/var/tmp` disks** from the service's sandbox mounts
- **Mounts that aren't block devices** (e.g. Proxmox's `/etc/pve` on `/dev/fuse`) are no longer probed for SMART (#3)
- **ZFS ARC counts as cache, not used memory** — the kernel leaves it out of available memory, so ZFS hosts showed most of RAM as used

## 0.8.0

2026-06-11

### Added

- **Custom HTTP data sources** — a new "Services" tab that polls local services (Pi-hole, Home Assistant, Docker, etc.) and surfaces chosen numeric metrics and status badges, with history charts and Prometheus export
- **Per-process disk I/O** (read/write bytes-per-second) and **per-process network I/O** via eBPF (TCP rx/tx bytes-per-second, toggleable via config)
- **Tool-free AMD GPU backend** reading `amdgpu` sysfs directly (no external tool required)
- **ECC memory alerting** with ECC presence detection
- **`cpu.steal` alert metric** — per-core steal time is now persisted and alertable
- Notification send-failure count in daemon self-metrics

### Changed

- **Redesigned the process tab** as a bounded, scrolling table over an always-visible chart, with coloured process states and pin/lightweight row markers
- **Fired-alert multi-select clear** (`DELETE /api/alerts/{id}`); the alerts footer now shows only the focused panel's shortcuts; clear rebound to `c` (`x` stays the screenshot key)
- Process pin patterns now match against the full cmdline, not just `comm`
- Chart-range help pinned to a fixed footer for CPU/Memory/Disk views
- **Security hardening** of the local API surface, packaging, and CI
- Client config falls back to defaults silently and supports a per-user config file
- Floored the scheduler tick to avoid runaway wakeups on coprime collector intervals
- Cached the runtime-pins preference read off the collection path

### Fixed

- Services chart no longer blanks on metric (re)select; long Services metric names no longer wrap the list
- Client lockout caused by the config/socket-dir tightening

## 0.7.0

2026-06-07

### Added

- **Prometheus `/metrics` endpoint** — exposes hardware/ECC/power/SMART/GPU metrics in OpenMetrics format for scraping into an existing Prometheus/Grafana stack (honours bearer auth on TCP)
- **Shoutrrr notifications** — Discord, Telegram, ntfy, Slack, Gotify, webhook and more from a single `shoutrrr_urls` config list
- **SMART history & alerting** — SMART data is now persisted to a `smart_metrics` table and alertable via `smart.reallocated`, `smart.pending`, `smart.uncorrectable`, `smart.percent_used` (NVMe wear) and `smart.unhealthy`, with a "Disk health (SMART)" category in the alert form
- **Daemon self-metrics** — write-queue depth, dropped batches, process-info cache size, heap/RSS, goroutines and per-collector backoff state on both `GET /api/stats` and `/metrics` (`bewitch_self_*`); `bewitch stats` gains a "Daemon health" section
- **Stateful alert lifecycle** — alerts fire on the rising edge, suppress while breaching, and send a recovery/all-clear notification when they resolve, plus a **dead-man's-switch** alert that fires when metric collection stalls
- **Per-rule threshold aggregate** (avg/max/min) so a rule can catch a transient spike or a sustained floor, not just the average
- New collectors: **system load average** (1/5/15 min), **per-NIC dropped packets** (rx/tx), and **filesystem inode usage**
- "Daemon unreachable" indicator in the TUI status bar

### Changed

- **Hardened the TCP API** — multi-statement SQL is rejected, a plaintext (non-TLS) listener with no auth token is now a fatal startup error, request bodies are capped, and slow-loris timeouts are set
- `cpu.aggregate` alerts now use true utilization (`100 - idle`, including steal) rather than just user+system of core 0
- The alert form only offers hardware categories (SMART/GPU/temperature) the host actually reports, so unfireable rules can't be created
- Per-view keyboard shortcuts render in a fixed footer that stays visible as content scrolls
- A missing config file is no longer fatal — the daemon starts with defaults

### Fixed

- The four process/threshold/predictive/variance alert rules that advertised behaviour the engine didn't implement (sustained `process_down`, target force-enrichment, honest threshold wording, predictive already-breached firing) now work as described
- RAPL power counters no longer vanish on counter wrap, and duplicate power zones discovered via flat powercap symlinks are deduped
- The alert form's threshold hint is now metric-aware (previously showed a stale CPU label for SMART rules)
- The variance rule is guarded to memory-only metrics instead of silently running under another label
- Database compaction is now reader- and restart-safe
- The query API no longer swallows row scan/iteration errors
- Rune-safe truncation in TUI and REPL table rendering
- TUI viewport content is rendered once per message instead of twice

## 0.6.0

2026-06-04

### Added

- Active alerts are now surfaced in the TUI status bar
- Alert rules can be edited in place — `e` in the alerts view, or `PUT /api/alert-rules/{id}` — instead of delete-and-recreate
- Alerts view now shows a full rule detail pane, delete confirmation, and surfaced create/update errors

### Changed

- DuckDB memory is capped via a configurable `[daemon] db_memory_limit` (default `512MB`) with spill-to-disk, instead of DuckDB's ~80%-of-RAM default that could exhaust low-memory hosts
- Parquet archival now runs incrementally (per-day, resumable) and no longer pauses the daemon for the whole run
- Alert rule names must now be unique, enforced by a database index; any pre-existing duplicates are auto-renamed on upgrade

### Fixed

- Alert rules created via the API or TUI never fired — the type-specific config row was linked with `rule_id=0` (the DuckDB driver has no `LastInsertId()`), so the engine's join never matched. Rules created before this fix must be recreated.
- Deleting an alert rule now also clears its fired alerts, instead of leaving orphaned, undismissable "active" alerts
- `bewitchd` memory leak that could OOM-kill small/low-RAM hosts — the process-info cache is now bounded by an always-on eviction sweep regardless of retention settings
- Process `rss_bytes` was stored 1024× too large (≈1 TB reported for a ~1 GB process); now correct for new samples
- Enabling Parquet archival no longer freezes the daemon on large databases

## 0.5.2

2026-05-26

### Fixed

- Unbounded `process_info` cache growth on hosts with high process churn
- Background goroutines (scheduled jobs, checkpoint loop) now stop cleanly on daemon shutdown instead of running against a closing DB
- Notification sends bounded by an 8-slot semaphore
- Intel GPU reader accumulation buffer capped at 1MB

## 0.5.1

2026-04-28

### Added

- `bewitch stats` subcommand for at-a-glance system footprint
- Auto-generated API reference docs page
- Uninstall script (`uninstall.sh`) supporting both APT and tarball installs, with `KEEP_DATA=1` to preserve the database
- Documented `b` keybinding (bits/bytes toggle) on the network view

### Changed

- Installer auto-starts `bewitchd` after install — quick start reduced from 4 steps to 2
- Internal refactors to consolidate duplicated plumbing across collectors, API handlers, REPL, and TUI client

## 0.5.0

2026-04-02

### Added

- Screen capture to PNG via `x` key with configurable `[tui.capture]` settings
- `capture-views` subcommand for batch screenshot capture
- Dev docs channel with automatic publishing for pre-release versions

### Changed

- Restart bewitchd automatically on package upgrade via `dh_installsystemd`

### Fixed

- DuckDB WAL replay crash by checkpointing after migrations
- History chart flicker on tab switch via per-view chart cache
- Empty history charts when switching hardware sub-tabs
- Docs version dropdown not showing latest stable release

## 0.4.0

2026-03-30

### Added

- GPU collector with Intel iGPU (`intel_gpu_top`) and NVIDIA (`nvidia-smi`) support
- Actionable hints in GPU view when monitoring tools are missing
- Per-collector API cache push for immediate data freshness
- Load live data and hardware history immediately on startup
- Show enriched processes above the fold in process view
- Copy-to-clipboard button on docs code blocks
- E2E installation testing workflow

### Fixed

- Stale history chart shown on view switch cache miss
- Maintainer email in Debian packaging
- Dev version ordering (full timestamp instead of git SHA)

### Changed

- Enhanced installer with optional dependency prompts, dev channel, and version stamping

## 0.3.1

2026-03-16

### Fixed

- Memory history chart empty on systems without swap
- Disk NULL handling in history scan
- Removed unnecessary `-config` flag from docs site command examples

## 0.3.0

2026-03-14

### Changed

- Renamed Go module from `github.com/ross` to `github.com/duggan`
- Deduplicated schema definitions using runtime introspection
- Removed webhook, ntfy, and gotify notifiers in favour of simpler notification channels

### Fixed

- Sequence references breaking after compaction

### Added

- Local `mail` command support for email notifications (postfix/sendmail, no SMTP config needed)
- Version pulled from `VERSION` file for install script and docs

## 0.2.0

2026-03-14

### Added

- Braille charts with unified chart rendering across all views
- Hardware tab consolidating temperature, power, and ECC sub-sections
- Versioned docs for tagged releases
- Dev build pipeline for bleeding-edge apt channel

### Fixed

- Nil map panic in `updateNetSparklines`
- Archive error when metric tables have no matching rows
- Various Cloudflare Pages Functions deployment issues

## 0.1.2

2026-03-13

### Added

- Initial public release
- Metric collectors: CPU, memory, disk, network, ECC, temperature, power, process
- DuckDB storage with schema migrations
- TUI with dashboard, per-metric views, and historical charts
- Alert engine with threshold, predictive, and variance rules
- SQL REPL with dot-commands and data export
- Remote access with TLS (TOFU) and bearer token auth
- Parquet archival and data pruning
- Debian packaging with systemd service
- APT repository with signed metadata
