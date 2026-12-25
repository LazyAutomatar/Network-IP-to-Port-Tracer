<img src="Assets/app_64.png" alt="Network IP to Port Tracer" width="64">

# Network IP to Port Tracer

[![Version](https://img.shields.io/badge/version-2.4.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-8.0%20self--contained-512BD4.svg)](#system-requirements)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#author)

---

Find the exact switch port behind an IP or MAC address. Give the app a seed switch, a list of targets and read-only CLI credentials; it resolves each address through ARP, follows the MAC address table across CDP and LLDP uplinks, and stops at the **access port, VLAN, port description and connected endpoint**, with a hop-by-hop timeline and a CSV you can hand to the field team.

[Download](#download) · [First trace](#quick-start) · [Feature guide](#feature-guide) · [How a trace works](#how-a-trace-works) · [Results](#results) · [Credentials](#credentials) · [Updates](#updates) · [FAQ](#faq) · [Support](#support)

![Port Tracer workspace in dark mode with the target list and seed switch on the left and three traced endpoints in the results table](Assets/screenshots/tracer-dark.png)

*The **Port Tracer** workspace in v2.4.0 with synthetic results. Two endpoints resolved to `Gi1/0/18` and `Gi1/0/22` on an access switch one hop from the seed; the third address had no ARP entry, so the row says why the trace stopped instead of guessing a port.*

<a id="whats-new-in-v240"></a>

> [!NOTE]
> **What's New in v2.4.0**
> - **First public Linux version**: packages for x64 and ARM64 PCs. `./install.sh` installs for your own user, without `sudo`. Earlier public releases had Windows files only.
> - **Targets checked as you type**: a line under the box counts the targets and names invalid lines; **Remove invalid** drops only those.
> - **Clearer failures and Retry Failed**: a row says whether the login was rejected, the switch was unreachable or timed out, or the address was not found. Retry only what failed and keep the rest.
> - **One login check first**: a wrong password or unreachable seed switch gives one message instead of a failed row per target.
> - **More to hand over**: copy rows into a spreadsheet, and a CSV with the full path, seed switch, time and number of MACs on the port.
> - **Tidier window**: the menu button sits in the title bar, and long switch names are no longer cut off in the results.
>
> See the full [Changelog](CHANGELOG.md) for every change.

## Highlights

| | What it gives you |
| :--- | :--- |
| **No walking from switch to switch** | IP mode reads ARP on the seed switch and pings only when the address is missing; MAC mode skips straight to the MAC address table. Each target ends at a switch, port, VLAN and description. |
| **Multi-hop walk** | Follows CDP and LLDP neighbors across trunks and EtherChannels, hop by hop, with loop protection and a configurable hop limit. |
| **Batch tracing** | Paste addresses, ranges or whole subnets, or import a `.txt`/`.csv` list. Up to 32 targets trace in parallel. |
| **Endpoint awareness** | Recognizes IP phones, access points, printers, cameras and servers on the far side of a port and stops there instead of treating them as switches. |
| **Evidence you can check** | Every target keeps a hop timeline and a secret-redacted session log. Results export to CSV or copy into a spreadsheet. |
| **Read-only by design** | Only `ping` and `show` commands plus paging setup are sent. Nothing is written to device configuration. |
| **Local and private** | No cloud account and no telemetry. Saved logins live in a local AES-256-GCM vault. |

<a id="feature-guide"></a>

## Feature guide

| If you want to… | Open this part of the app | What to look for |
| :--- | :--- | :--- |
| Find the port behind one or many IP addresses | **Port Tracer → IP Address** | [Target formats](#target-formats) and [the first trace](#quick-start) |
| Find the port for a MAC address from a DHCP or NAC log | **Port Tracer → MAC Address** | Any common MAC notation is accepted |
| See every switch a trace passed through | **Hop Timeline** | [Reading the timeline](#hop-timeline) |
| Check what the app sent and what the switch answered | **Trace Logs** | [Session logs](#trace-logs) |
| Try the unresolved targets again | **Port Tracer → Retry Failed** | [Read the results](#results) |
| Hand the results to someone else | **Port Tracer → Export CSV** | [CSV columns](#csv-export) |
| Reuse logins across switches with different accounts | **Credentials** | [Credential vault](#credentials) |
| Change timeouts, hop limit or parallel traces | **Settings → Tracer Engine & Concurrency** | [Settings](#settings) |
| Change theme or interface size | **Settings → Appearance & Display Scaling**, or the title bar | [Display and themes](#display-and-themes) |
| Check the installed version or update | **About** | [Updates](#updates) |

<a id="screenshots"></a>

## Screenshots

Every screen ships in Dark (default) and Light themes. All addresses and hostnames shown are synthetic.

| Dark | Light |
| :---: | :---: |
| ![Port Tracer, dark theme](Assets/screenshots/tracer-dark.png) | ![Port Tracer, light theme](Assets/screenshots/tracer-light.png) |

<details>
<summary><b>Hop Timeline</b>: every switch, port, VLAN and next hop for one target</summary>

![Hop Timeline in dark theme showing a two-hop path from CORE-DIST-01 over Po12 to ACC-FL2-SW04 port Gi1/0/18](Assets/screenshots/timeline-dark.png)

![Hop Timeline in light theme](Assets/screenshots/timeline-light.png)

</details>

<details>
<summary><b>Settings</b>: theme, interface scale, timeouts, hop limit and parallel traces</summary>

![Settings in dark theme](Assets/screenshots/settings-dark.png)

![Settings in light theme](Assets/screenshots/settings-light.png)

</details>

<details>
<summary><b>About</b>: version, update check, changelog and developer details</summary>

![About in dark theme](Assets/screenshots/about-dark.png)

![About in light theme](Assets/screenshots/about-light.png)

</details>

<a id="system-requirements"></a>

## System requirements

| Item | Requirement |
| :--- | :--- |
| **Operating system** | Windows 10 or 11 (x64), or a current 64-bit Linux desktop (x64 or ARM64). There is no macOS package. |
| **Runtime** | None. Every package is self-contained and includes the .NET 8 runtime. |
| **Display** | 1280 × 720 or larger is comfortable; smaller windows scroll, and the navigation pane folds to icons. |
| **Network** | The computer running the app must reach the seed switch, and each switch along the path, on TCP 22 (SSH) or TCP 23 (Telnet). |
| **Switch account** | A login that can run `ping` and `show` commands. An enable secret is used when the switch requires it. |
| **Disk** | About 150 MB free for the application, plus a few MB for settings, logs and the vault. |

<a id="download"></a>

## Download and install

Choose the package for the computer **running the traces**. No extra runtime installation is needed.

| Platform | Architecture | Package | How to start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (installer) | `Network_Port_Tracer_Setup_v2.4.0.exe` | Run the setup wizard, then open **Network IP to Port Tracer** from Start. Installs per user, no administrator rights needed. |
| **Windows** | x64 (portable) | `Network_Port_Tracer-win-x64.zip` or `Network_Port_Tracer.exe` | Extract the ZIP and run `Network_Port_Tracer.exe`, or run the standalone executable. |
| **Linux** | x64 | `Network_Port_Tracer-linux-x64.tar.gz` | Extract and run `./install.sh` ([steps below](#install-on-linux)). |
| **Linux** | ARM64 | `Network_Port_Tracer-linux-arm64.tar.gz` | Extract and run `./install.sh` ([steps below](#install-on-linux)). |

[All release packages and SHA-256 checksums](https://github.com/LazyAutomatar/Network-IP-to-Port-Tracer/releases)

### Install on Linux

Version 2.4.0 is the first public release with Linux packages.

1. Download `Network_Port_Tracer-linux-x64.tar.gz` from the releases page. On an ARM64 PC take `Network_Port_Tracer-linux-arm64.tar.gz` and use `linux-arm64` below.
2. Extract the archive and run the installer (no `sudo` required):
   ```bash
   tar -xzf Network_Port_Tracer-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
3. Start the app by running `network-port-tracer` (or `~/.local/bin/network-port-tracer` if `~/.local/bin` is not in your `PATH`), or launch **Network IP to Port Tracer** from your applications menu.
4. To update, extract the newer archive and run `./install.sh` again; your saved settings, logs, and credentials remain untouched.
5. To uninstall without removing your saved data, run `~/.local/share/network-ip-to-port-tracer/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

<details>
<summary><b>Run without installing, or install for every user</b></summary>

To start the app straight from the extracted folder:

```sh
tar -xzf Network_Port_Tracer-linux-x64.tar.gz
cd linux-x64
./Network_Port_Tracer
```

For a system-wide install, run `sudo ./install.sh` from the extracted directory. It places the app under `/opt/networkporttracer`, adds a `network-port-tracer` launcher and creates an application-menu entry. `sudo ./uninstall.sh` removes them.

</details>

<details>
<summary><b>Windows SmartScreen and checking a download</b></summary>

The Windows files are not signed with a publisher certificate, so Windows may show SmartScreen or an Unknown Publisher prompt. To confirm the installer is the published one, compare its hash with `SHA256SUMS.txt` from the same release:

```powershell
Get-FileHash .\Network_Port_Tracer_Setup_v2.4.0.exe -Algorithm SHA256
```

On Linux, run `sha256sum Network_Port_Tracer-linux-x64.tar.gz` and compare the result in the same way.

</details>

<a id="updates"></a>

## Stay up to date

| When | What happens |
| :--- | :--- |
| **At startup** | The app quietly checks the latest release in the background. If a newer version exists, an **Update** pill appears in the title bar. Nothing downloads on its own. |
| **About → Check for Updates** | Shows the published version and its release notes next to the installed changelog. |
| **About → Review Update → Download & Install** (Windows) | Downloads the installer from the official release, verifies its SHA-256 and executable header, closes the app, upgrades silently and relaunches it. Your settings, vault and logs are kept. |
| **About → Open Release Downloads** (Linux) | Opens the release page so you can download the matching package. |

Export any CSV results you want to keep before installing an update. Updates only come from `github.com/LazyAutomatar/Network-IP-to-Port-Tracer` over HTTPS; a download with a different origin or checksum is rejected.

<a id="quick-start"></a>

## Run your first trace

```text
┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│ 1. Resolve           │ ──► │ 2. Locate            │ ──► │ 3. Walk              │ ──► │ 4. Report            │
│ ARP (+ ping) on seed │     │ MAC address table    │     │ CDP / LLDP uplinks,  │     │ switch, port, VLAN,  │
│ IP -> MAC            │     │ MAC -> port, VLAN    │     │ EtherChannel members │     │ endpoint, timeline   │
└──────────────────────┘     └──────────────────────┘     └──────────────────────┘     └──────────────────────┘
```

The example traces a desk phone at `10.10.20.55` from the core switch `10.10.1.1`. Use addresses from a network you administer.

1. Open **Port Tracer** and keep **IP Address** selected. Enter `10.10.20.55` under **Targets (IPs, CIDR /24, Ranges, or MACs)**.
2. Enter `10.10.1.1` under **Seed Core Switch IP / Hostname**. Use the switch that routes the target's VLAN, so its ARP table knows the address.
3. Enter **Username** and **Password**, and an **Enable Secret** if the switch asks for one. To pick a saved login instead, tick **Use unlocked vault fallback** and choose a profile under **Quick-Fill Saved Profile**.
4. Click **Start Port Trace** (or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>). The app checks the login on the seed switch once, then the counters and the stage badge update as each target moves through ARP, MAC lookup and neighbor checks. <kbd>Esc</kbd> or **Stop Trace** stops the run; unfinished targets become `Cancelled`.
5. Read the row: `Gi1/0/18` on `ACC-FL2-SW04`, VLAN `20`, endpoint `Desk-204 (IP Phone: CP-8845)`. Click the timeline button in **Actions** to see each hop, or **Export CSV** to save the table.

<a id="target-formats"></a>

### Target formats

| Input | Example | What the tracer does |
| :--- | :--- | :--- |
| Single IPv4 address | `10.10.20.55` | Traces one address. One target per line keeps the list easy to review. |
| CIDR subnet | `10.10.20.0/29` | Expands to the usable hosts (`.1` to `.6`). Prefixes `/20` to `/32` are accepted; `/31` includes both addresses. |
| Short range | `10.10.20.50-60` | Expands the last octet from `.50` to `.60`. |
| Full range | `10.10.20.10-10.10.20.20` | Expands every address between the two ends. |
| Comments and separators | `10.10.20.55  # lobby phone` | Text after `#` is ignored. Lines, commas and semicolons all separate targets; duplicates are removed. |
| MAC address (MAC mode) | `00:1A:2B:3C:4D:5E`, `00-1a-2b-3c-4d-5e`, `001A2B3C4D5E`, `001a.2b3c.4d5e` | Normalized to Cisco dotted form and looked up directly in the MAC address table. |
| **Import** | A `.txt` or `.csv` file | Takes the address from each row, skips header and note lines and says how many. Asks whether to add to or replace the current targets. |

A line under the box shows how many targets the entries expand to and which lines are invalid; hover for the reason. **Remove invalid** drops only those entries.

<a id="how-a-trace-works"></a>

## How a trace works

The tracer opens an SSH session (TCP 22) to each switch on the path and falls back to Telnet (TCP 23) when SSH is unavailable. It identifies the platform, turns off paging, then runs only the read-only commands below.

| Stage | Commands sent | What the tracer takes from the output |
| :--- | :--- | :--- |
| **Session setup** | `terminal length 0` or `terminal datadump`, `terminal width 0`, `show version` | Platform family and paging behaviour |
| **ARP (IP mode, seed only)** | `show ip arp <target>`, fallbacks `show arp` and `show ip arp`; when there is no entry, `ping <target>` in the syntax of that switch, then ARP again | The MAC address behind the IP |
| **MAC lookup** | `show mac address-table address <mac>`, fallbacks `show mac-address-table …` and the full table | Learned interface and VLAN |
| **EtherChannel** | `show etherchannel <n> summary`, `show etherchannel summary`, `show port-channel summary` (NX-OS), `show interface <Po>` | Physical member links behind a Port-channel |
| **Neighbors** | `show cdp neighbors detail`, `show cdp entry *`, `show cdp entry <name>`, `show cdp neighbors`, `show cdp protocols`, `show cdp entry * protocol`, `show lldp neighbors detail`, `show lldp neighbors` | The next switch, its management IP, or an endpoint on the port |
| **Access port** | `show interface <port> description`, `show interface <port>`, `show mac address-table interface <port>` | Port description, and how many MACs the port has learned |

```text
ACC-FL2-SW04#show mac address-table address aabb.ccdd.eeff
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  20    aabb.ccdd.eeff    DYNAMIC     Gi1/0/18
Total Mac Addresses for this criterion: 1
```

When the learned port leads to another switch, the tracer connects to that neighbor and repeats the lookup. When it leads to an endpoint, or to a port with no infrastructure neighbor, the trace ends there. A switch already visited on the same trace ends it with **Loop detected**; reaching the hop limit ends it with a clear error rather than a guessed port.

> [!IMPORTANT]
> Run traces from the switch that routes the target's subnet. A seed without an ARP entry for the address reports **Not found (no ARP)**; in that case trace the MAC address instead, taken from DHCP, NAC or the endpoint itself.

### Supported switches

| Platform family | Paging command | Notes |
| :--- | :--- | :--- |
| **Cisco IOS / IOS-XE** (Catalyst) | `terminal length 0` | Full ARP, MAC table, CDP, LLDP and EtherChannel support |
| **Cisco Nexus NX-OS** | `terminal length 0` | Uses `show port-channel summary`; NX-OS LLDP headers handled |
| **Cisco Small Business** (`SG`, `SF`, `CBS`) | `terminal datadump` | Multi-line CDP tables and `show cdp entry *` fallback |
| **Arista EOS** | `terminal length 0` | LLDP neighbors |
| **Aruba AOS-CX, Aruba / HP ProVision** | `no page` | LLDP neighbors |
| **Dell SmartFabric OS10, PowerConnect / OS6** | `terminal length 0` | LLDP neighbors |
| **Extreme EXOS** | not sent by the app | LLDP neighbors. Run `disable clipaging` on the switch first, or long answers can time out. |

Mixed networks work as long as each hop advertises its neighbor through CDP or LLDP with a reachable management address.

<a id="endpoints"></a>

### Endpoint recognition

A trace stops at a port when the neighbor on it is an endpoint rather than a switch. The endpoint type is added to the description.

| Endpoint type | Recognized from |
| :--- | :--- |
| **IP Phone** | Cisco `SEP…` device IDs, and Cisco, Polycom, Yealink and other VoIP platforms or phone capabilities |
| **Access Point** | Aironet, Catalyst 9100, Meraki MR, Aruba, Ruckus and UniFi platforms or WLAN capabilities |
| **Printer** | HP, Xerox, Canon, Ricoh, Lexmark, Kyocera, Brother, Epson and Zebra platforms |
| **Camera / Media Device** | Axis, Hikvision, Dahua, Hanwha and Pelco cameras, and TelePresence / Webex room codecs |
| **Host / Server** | VMware ESXi, Hyper-V, Proxmox, Linux and Windows hosts, PowerEdge and ProLiant servers |

<a id="results"></a>

## Read the results

The four counters show **Targets Queued**, **Ports Located**, **Active Traces** and **Unresolved / Failed**. Click one to show only those rows, and again to show all. The stage badge and progress bar follow the batch. Type an IP, switch, port or VLAN in **Filter results...** to narrow the table.

| Column | Shows |
| :--- | :--- |
| **Target** | The IP or MAC you entered, with the resolved MAC underneath |
| **Switch** | The access switch hostname, with its management IP underneath |
| **Port** | The access port in compact form (`Gi1/0/18`); hover for the full interface name |
| **VLAN** | The VLAN the MAC was learned on |
| **Endpoint** | Port description and any recognized endpoint, with a note when the port has learned three or more MACs (often an unmanaged switch or hub). For an unresolved target: why the trace stopped and where the target was last seen. |
| **Status** | `Complete`, or the reason the trace stopped |
| **Actions** | Open the hop timeline, copy a one-line summary, or trace an unresolved target again |

| Status | What to check next |
| :--- | :--- |
| `Complete` | Nothing. The port, VLAN and description are in the row. |
| `Not found (no ARP)` | The seed switch has no ARP entry, even after a ping. Use a seed that routes the subnet, or trace by MAC. |
| `Not found (MAC table)` | A switch on the path has not learned the MAC. The endpoint may be idle; ping it and retry. |
| `No path` | The trace could not go on to the next switch, or used every allowed hop. The row gives the reason. Check the CDP/LLDP management address, or raise **Maximum L2 Switch Hops**. |
| `Loop detected` | The path returned to a switch already visited. Review CDP/LLDP on the looping links. |
| `Login rejected` | Check the username, password and enable secret, or whether the account needs a password change. |
| `Unreachable` | The switch did not answer on SSH (22) or Telnet (23), or its name could not be resolved. Check routing and access lists. |
| `Timed out` | A command did not finish in time. Raise **CLI Command Timeout** if the switch is slow. |
| `Connection dropped` / `Error` | The session ended during the trace. **Trace Logs** has the details. |
| `Invalid input` | The entry is not a valid IPv4 or MAC address. |
| `Cancelled` | You stopped the run before this target finished. |

**Retry Failed** traces every unresolved target again and keeps the located ones. **Copy** (<kbd>Ctrl</kbd> + <kbd>C</kbd>) copies the selected rows, or all shown rows, as a table that pastes into a spreadsheet.

<a id="hop-timeline"></a>

### Hop Timeline

Pick a target from the drop-down (or use the timeline button in a result row). The summary card shows **Target / MAC**, **Final Switch**, **Access Port**, **VLAN** and **Status / Duration**. The table lists every hop: **Switch** and its IP, **Egress / Access** port, **VLAN**, **Role** (`Uplink Switch` or `Access Port (End Device)`), the login **Protocol** (SSH or Telnet), **Next Hop** and **Notes**. **Copy Path** puts the whole path on the clipboard for a ticket.

<a id="trace-logs"></a>

### Trace Logs

**Trace Logs** lists every session event with its **Timestamp**, **Target** and **Event Message**. Passwords, enable secrets, keys and SNMP communities are replaced before they are displayed or written to disk. Type in **Filter by target or log text...** to narrow the list, **Copy** to take it into a ticket, **Open File** for the full log, or **Clear** to empty the view.

<a id="csv-export"></a>

### CSV export

**Export CSV** saves `Trace_Results_<date>_<time>.csv` with these columns, in this order:

`Target, Resolved MAC, Result, Status, Switch Hostname, Switch IP, Port, Port Description, VLAN, MACs on Port, Hops, Path, Seed Switch, Traced At, Duration, Error`

The CSV keeps full interface names (`GigabitEthernet1/0/18`) so it can be sorted and matched against other inventories.

<a id="credentials"></a>

## Save and reuse credentials

For a one-off trace, type the login on **Port Tracer**. To reuse logins, open **Credentials**.

| Vault control | When to use it |
| :--- | :--- |
| **Unlock / Create Vault** | Create the vault with a master password of at least 10 characters, or unlock an existing one. There is no recovery for a lost master password. |
| **Add or Update Profile → Save Encrypted Profile** | Store a **Profile Name**, **Username**, **Password** and optional **Enable Secret**. |
| **Use** | Copy a saved profile into the active trace fields. |
| **Use unlocked vault fallback** (Port Tracer) | When the typed login is rejected on a hop, try the other saved profiles in turn. Useful when access switches and the core use different accounts. |
| **Lock Vault & Wipe Session Key** | Clears the decrypted key from memory. The vault also locks when the app closes. |
| **Forgot Password? Reset Vault** | Erases a vault you can no longer open and starts a clean one. |

The vault is a single encrypted file in your user profile (`%APPDATA%\PortTracer\Credentials\vault.json` on Windows, `~/.config/PortTracer/Credentials/vault.json` on Linux). Copy it to another computer and unlock it with the same master password to move your profiles.

<a id="settings"></a>

## Settings

| Setting | Default | Range | Effect |
| :--- | :---: | :---: | :--- |
| **SSH/Telnet Connect Timeout (s)** | 12 | 3–60 | How long to wait for a switch to answer the connection |
| **CLI Command Timeout (s)** | 15 | 5–60 | How long to wait for one command's output |
| **Maximum L2 Switch Hops** | 15 | 1–50 | Longest path a single trace may walk |
| **Parallel Trace Workers** | 10 | 1–32 | Targets traced at the same time |

Click **Save Settings** to keep changes, or **Reset Defaults** to return to the values above. **Manage Vault** opens **Credentials**.

<a id="display-and-themes"></a>

### Display and themes

- **Theme**: choose **Follow System Default**, **Dark Mode (Default)** or **Light Mode** in Settings, or click the theme pill in the title bar. Both stay in sync.
- **Interface scale**: **Auto** adapts to 125%, 150% and 175% displays. Fixed presets run from 75% to 125%. Use the `- | 100% | +` pill in the title bar, or <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd> and <kbd>Ctrl</kbd> + <kbd>0</kbd> (reset to Auto).
- **Navigation**: the side pane shows labels at normal widths, folds to icons on narrower windows and to a menu button on very small ones.
- **Wide tables**: hold <kbd>Shift</kbd> and turn the mouse wheel, or scroll over the horizontal bar, to move sideways.

<a id="security"></a>

## Security and privacy

- **Read-only on the network.** The app sends `ping`, `show` and paging commands only. It never enters configuration mode or saves configuration.
- **Encrypted credentials.** Saved profiles use AES-256-GCM with a key derived from your master password through PBKDF2-SHA256 (600,000 iterations). Key material is wiped from memory when the vault locks. On Linux the vault file is readable by your account only.
- **Redacted logs.** Passwords, secrets, keys and SNMP communities are removed from the on-screen log and from log files.
- **Nothing leaves your computer.** No account, no telemetry, no analytics. The only outbound request the app makes on its own is the update check to the official GitHub release.
- **Verified updates.** Update downloads must come from the official release over HTTPS and match the published SHA-256 before they run.
- **Telnet is clear text.** Telnet fallback sends credentials unencrypted. Use it only on a trusted management network, or ensure switches accept SSH.

| Stored item | Location (Windows / Linux) |
| :--- | :--- |
| Settings | `%APPDATA%\PortTracer\settings.json` / `~/.config/PortTracer/settings.json` |
| Logs | `%APPDATA%\PortTracer\Logs` / `~/.config/PortTracer/Logs` |
| Credential vault | `%APPDATA%\PortTracer\Credentials\vault.json` / `~/.config/PortTracer/Credentials/vault.json` |

<a id="faq"></a>

## Troubleshooting and FAQ

<details>
<summary><b>The app says the seed switch rejected the login or is not reachable</b></summary>

Check that the computer reaches the seed on TCP 22 or 23, that the login works in a terminal, and that **SSH/Telnet Connect Timeout** is long enough for slow links. No target is traced until the seed switch accepts the login.

</details>

<details>
<summary><b>A trace stops partway along the path</b></summary>

The tracer connects to each next switch through the management IP its neighbor advertises over CDP or LLDP. When no address is advertised it looks up the neighbor's name in DNS; if that fails too, the row ends with `No path` and the reason. Enable CDP or LLDP management-address advertisement on that switch, or start a new trace with it as the seed.

</details>

<details>
<summary><b>The result shows a Port-channel instead of a physical port</b></summary>

The tracer expands EtherChannels and checks the member links for a CDP or LLDP switch neighbor. When no member leads to another switch, for example a bundle to a server or hypervisor, the Port-channel itself is the access port and is reported that way.

</details>

<details>
<summary><b>Different switches need different logins</b></summary>

Save each login as a profile in **Credentials**, unlock the vault and tick **Use unlocked vault fallback** on **Port Tracer**. A rejected login on any hop then tries the other saved profiles.

</details>

<details>
<summary><b>The window is too small or text is too large</b></summary>

Use <kbd>Ctrl</kbd> + <kbd>-</kbd> or pick **85% — Laptop Compact** under **Settings → UI Scale & Laptop Density**. <kbd>Ctrl</kbd> + <kbd>0</kbd> returns to Auto.

</details>

<details>
<summary><b>Does the app change anything on my switches?</b></summary>

No. It reads ARP, MAC, neighbor and interface tables. Besides `show` and `ping`, the only commands are the session's paging and width settings, which apply to that login session only.

</details>

<a id="changelog"></a>

## Changelog

The full release history is in [CHANGELOG.md](CHANGELOG.md) and inside the app under **About → Release Changelog & History**, which works offline.

<a id="support"></a>

## Get help

For a bug report, include the app version (from **About**), your operating system, the switch model and software version, the target status, and the relevant lines from **Trace Logs**. **About → Open Logs Folder** opens the local log files. Logs are redacted, but review them for internal addresses and hostnames before posting.

- [Report a bug or request a feature](https://github.com/LazyAutomatar/Network-IP-to-Port-Tracer/issues)
- [Releases and checksums](https://github.com/LazyAutomatar/Network-IP-to-Port-Tracer/releases)

<a id="author"></a>
<a id="license"></a>

## Author and license

Designed and engineered by **Yash Nalawde**, independent developer. Network IP to Port Tracer is closed-source freeware for personal and commercial use under its [EULA](EULA.txt) and [License](LICENSE.md). Redistribution of unmodified official packages requires the accompanying EULA and attribution.

> [!TIP]
> **Want to contribute or need something specific?** Reach Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) or through [LazyAutomatar on GitHub](https://github.com/LazyAutomatar).
>
> **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

[License agreement](EULA.txt) · [License](LICENSE.md) · [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

Cisco, Catalyst, Nexus and related names are trademarks of Cisco Systems, Inc. Other product names belong to their owners. This independent project has no affiliation with any switch vendor. Review the commands above against your change-control policy before running traces on production equipment.
