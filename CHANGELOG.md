# Changelog

All notable changes to the **Network IP to Port Tracer** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.4.0] - 2026-12-25

### Added
- First public Linux version, for x64 and ARM64. `./install.sh` installs for your own user without `sudo`, a newer package updates it, and `uninstall.sh` removes the app and keeps your settings, logs and saved logins. `sudo ./install.sh` installs for every user.
- The targets box is checked as you type: a line under it shows how many targets the entries expand to and which lines are invalid (hover for the reason), and **Remove invalid** drops only the bad entries, keeping ranges and comments as typed.
- The seed switch login is checked once before any target is queued; a wrong password or unreachable seed gives one clear message instead of a failed row per target.
- Summary cards filter the results grid (click again to show all). The Unresolved card splits "not found" from errors.
- **Retry Failed** in the toolbar and a per-row retry button re-trace only the unresolved targets and keep the located ones.
- Copy the selected rows (Ctrl+C) or every shown row as a table that pastes into a spreadsheet.
- Ctrl+Enter starts a trace and Esc stops it.
- The final access port reports how many MACs it has learned and warns at three or more (likely an unmanaged switch or hub behind it).
- CSV export adds Result, MACs on Port, hop Path, Seed Switch and Traced At columns.

### Changed
- Each row shows a coloured state marker, and the Endpoint column shows why a trace stopped and where the target was last seen. The Timeline shows the same.
- Failures name their cause: login rejected, unreachable (SSH and Telnet), timed out, not found in ARP or MAC table, loop, or no path.
- Logins are shared per switch for the whole run (at most three at once), the credential that worked is tried first on the next switch, and a switch that refused or did not answer is not retried for every target. CDP/LLDP and port-channel data is read once per switch.
- IP targets are looked up in ARP first and pinged only when missing, using the ping syntax of the switch's OS (IOS, NX-OS, Small Business, others).
- Importing a list takes the address from each row of a CSV, skips header and note lines (and says how many), keeps ranges compact, and asks whether to add to or replace the current targets.
- A new trace or Clear asks before discarding results that have not been exported.
- New app logo in the window, the applications menu and the installer.
- The menu button moved into the title bar, so pages no longer leave an empty strip beside it.
- Long answers, such as a full MAC address table, take less work to read: only the end of the text is searched for the switch prompt.
- `trace_debug.log` moved from the install folder to `%AppData%\PortTracer\Logs` and rotates at 10 MB.

### Fixed
- At 1280 pixels wide the status text no longer runs under the filter box, and the first-start steps are no longer cut off.
- Addresses and switch names are no longer cut off in the results table. In a small window the table scrolls sideways, and below about 1340 pixels the side pane folds to icons to give it room.
- A switch prompt or a "--More--" line that arrives in two pieces is recognised.
- Stop now marks running and queued targets as Cancelled (previously "Connection Error" or stuck on "Pending") and interrupts a running switch command at once.
- A command that times out is reported as a timeout; its partial output is no longer read as "MAC not found".
- A next switch with no management IP in CDP/LLDP is resolved through DNS, or the trace stops with a clear reason.
- A port-channel with no CDP/LLDP neighbour is labelled as such, not as a plain access port.
- Rows update in place, so the grid keeps its selection and scroll position during a run.
- MAC targets written in different formats are de-duplicated; IP entries such as `10` or `10.1` are rejected, not traced.
- Spreadsheet formulas in switch-supplied text (port descriptions) are neutralised in CSV and copied tables.

---

## [2.3.0] - 2026-12-07

### Added
- **Cross-Platform Halvonia Interface (Avalonia UI 11 + FluentAvalonia)**:
  - Migrated desktop experience to native cross-platform Avalonia UI 11 supporting Windows, macOS, and Linux from one unified interface.
  - Added custom extend-client-area titlebar with platform-safe window control clearances, live trace activity progress bar, UI scale zoom controls (`- | % | +` and `Ctrl +/-/0`), developer badge, and theme pill toggle.
  - Added automatic DPI scaling adaptation (`125%`, `150%`, `175%`+) and responsive compact navigation mode for smaller laptop viewports.
  - Synchronized 3-way theme switching across System Default, Dark Mode, and Light Mode between the titlebar toggle and Settings screen.
- **Background Auto-Updater & Embedded Changelog**:
  - Added non-intrusive startup update detection with a titlebar `Update v...` pill linking to inline release-note preview, download progress bar, and verified installer launch.
  - Hardened release verification enforcing HTTPS, official GitHub origin locks (`LazyAutomatar/Network-IP-to-Port-Tracer`), mandatory SHA-256 verification, atomic `.part` staging, and executable header validation.
  - Added About & System screen featuring runtime details, log directory launcher, expandable changelog history, and Buy Me a Coffee attribution.
- **Hardened Switch Traversal, Dialects & Security**:
  - Added keyboard-interactive SSH authentication alongside password authentication and stateful Telnet IAC protocol decoding for legacy devices.
  - Added switch OS family recognition (`IOS`/`IOS-XE`, `NX-OS`, `Cisco Small Business / CBS`, `Arista EOS`, `Aruba`) with dialect-specific CLI paging disable commands (`terminal datadump` on Small Business switches, `terminal length 0` on IOS/NX-OS).
  - Expanded CDP and LLDP parsers to handle unseparated detail blocks, Small Business multi-line tables, NX-OS `Local Port id` headers, and protocol IP enrichment.
  - Added full CIDR subnet expansion (`/20`–`/32`), full IPv4 start–end range expansion, canonical hostname loop protection, and automated secret redaction across diagnostic logs.
  - Hardened local AES-256-GCM credential vault with contended lock retries, Unix owner-only file permissions on macOS/Linux, and in-place master password rotation.

---

## [2.2.0] - 2026-11-24

### Added
- **Encrypted Credential Vault (AES-GCM 256-bit)**:
  - Added portable AES-GCM 256-bit authenticated credential storage using PBKDF2-SHA256 key derivation with 600,000 iterations, file-level concurrency locking, and secure memory wiping.
  - Integrated saved vault profile selection into the Tracer Configuration card with automatic credential population and multi-profile fallback authentication.
- **Universal End-Device Detection (IP Phones, APs, Printers, Servers, Cameras)**:
  - Categorizes downstream CDP and LLDP endpoints (Cisco/Polycom/Yealink IP phones, Catalyst/Aironet/Aruba/UniFi access points, enterprise printers, ESXi/Linux/Windows hosts, and IP cameras) so discovery terminates cleanly at the access switchport without futile SSH attempts.
- **Refreshed Layout & High-Contrast Controls**:
  - Expanded the live results table across full viewport width with zero-row-header spacing, high-contrast semantic accents, and clickable Hop Timeline navigation.
- **Official Release Channel Alignment**:
  - Standardized release distribution, update manifest feeds, and installer packaging on `LazyAutomatar/Network-IP-to-Port-Tracer`.

---

## [2.1.0] - 2026-11-18

### Added
- **LLDP Neighbor Discovery Fallback**: Added LLDP detail parsing so links with CDP disabled seamlessly fall back to LLDP discovery.
- **Access Switchport Description & Resolved MAC Tracking**:
  - Automatically queries and records the final physical interface description and normalized Cisco dotted MAC format in results, Hop Timeline, and CSV exports.
- **Flexible Target Input, IPv4 Range Expansion & File Import**:
  - Added comma/semicolon delimiters, inline `#` comments, IPv4 last-octet range expansion, and `.txt`/`.csv` file import.
- **Persistent User & Engine Preferences**:
  - Added automatic persistence of active theme, SSH/Telnet timeouts, hop limits, thread concurrency, and last-used seed switch IP and username.
- **Multi-Gigabit Interface Normalization**: Added support for 5GbE (`FiveGigabitEthernet`) and `AppGigabitEthernet` interface names alongside 25GbE, 40GbE, and 100GbE uplinks.

---

## [2.0.0] - 2026-10-25

### Added
- **Native .NET 8 Desktop Rewrite**: Rebuilt from legacy Python into a high-performance native .NET 8 application with parallel multi-target tracing and CSV reporting.
- **Automated Telnet Fallback & NX-OS Support**: Added SSH-to-Telnet fallback when port 22 is closed or unavailable, plus Cisco Nexus (`NX-OS`) port-channel and MAC table support.
- **Topology Loop Detection & Progressive Trace Telemetry**: Added early cycle abortion across visited switch IPs/hostnames and live 4-stage execution progress tracking.

---

## [1.0.0] - 2026-07-26
- Initial GUI release for single and batch IP/MAC switch port discovery.
